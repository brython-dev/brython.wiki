Translation from Python to Javascript
-------------------------------------

A typical Brython-powered HTML page looks like this :

```
<html>

<head>
<script src="/path/to/brython.js"></script>
</head>

<body onload="brython()">
<script type="text/python">
...
</script>
</body>

</html>
```

__brython.js__ is the minified concatenation of individual scripts that
handle specific tasks, either at compile time (generation of Javascript code
from Python source : done in __py2js.js__) or at run time (for instance, 
implementation of all Python built-in objects, eg in __py_list.js__ for 
`list` and `tuple`, __py_string.js__ for `str`, etc). The development is 
done on the individual scripts, not on __brython.js__.

__brython.js__ exposes 2 names in the global Javascript namespace : `brython`
(the function called on page load) and `__BRYTHON__`, an object that holds all
internal objects needed to run Python scripts.

The function `brython()` inspects all the scripts in the page ; for those that
have the type `text/python`, it reads the Python source code, translates it to
Javascript, and runs this script by a Javascript `eval()`.

If the `<script>` tag has an attribute `src`, an Ajax call is performed to
get the content of the file at the specified url, and its source is converted
and executed as above.

The translation to Javascript takes the following steps :
- a tokenizer reads the tokens in the source code and passes them to an automat
  that builds an astract tree for the code, or raises `SyntaxError` or
  `IndentationError`.
- this tree is transformed (nodes are added or modified) to translate some
  single Python statements in a number of Javascript statements.
- if the debug level is set, additional nodes are added to update an internal
  object that is set to the current script name and line number.
- the transformed tree supports a method `to_js()` that returns the Javascript
  code.

All this is done in the script __py2js.js__ :
- function `brython()` is the last one in the script
- translation is done by function `py2js()`
- this function calls the tokeniser : function `tokenize()`
- the tokenizer builds a tree made of instances of the class `$Node`
- an instance of `$Node` is created for each new statement, and a context is
  created for the node
- new tokens generally change the state of the context by a call such as
```javascript
context = transition(context, token_type, token_value)
```
- `context` is an instance of one of the classes defined in the script, whose
  name starts with `$` and ends with `Ctx` : for instance, when the tokenizer
  encounters the keyword `try`, the function `transition()` retuns an instance
  of `$TryCtx`

Builtin objects
---------------

`__BRYTHON__` has an attribute `builtins` that stores all the built-in 
Python names (classes, functions, exceptions, objects), usually with the 
same name : for instance, the built-in class `int` is stored as 
`__BRYTHON__.builtins.int`. Only names that conflict with Javascript naming 
rules must be changed, eg `super()` is implemented as `__BRYTHON__.$$super`.

Implementation of Python objects
--------------------------------

#### Objects implemented as native Javascript objects

Python strings are implemented as Javascript strings.

Python lists and tuples are implemented as Javascript arrays.

Python integers are implemented as Javascript numbers if they are in the range
of Javascript "safe integers", ie [-(2^53-1), 2^53-1] ; outside of this range 
they are implemented with an internal class.

Python floats are implemented as instances of the Javascript `Number` class.

#### Other types

All other Python classes (builtin or user-defined) are implemented with 2
Javascript objects :
- a _factory function_ to create instances of the class
- a _class dictionary_, ie an object that holds the class attributes and methods

The objects are distinct in Brython code for clarity, but each one references
the other : the class dictionary is the attribute `$dict` of the factory function,
the factory function is the attribute `$factory` of the class dictionary.

A minimal implementation of a class is done by such code, which returns the 
factory function : 

    $B.make_class = function(class_obj){
        // class_obj has at least an attribute "name", and possibly an attribute
        // init
    
        function factory(){
            var res = {__class__: factory.$dict}
            if(class_obj.init){
                class_obj.init.apply(null, 
                    [res].concat(Array.prototype.slice.call(arguments)))
            }
            return res
        }
    
        factory.__class__ = $B.$factory
    
        factory.$dict = {
            $factory: factory,
            __class__: $B.type,
            __name__: class_obj.name
        }
        factory.$dict.__mro__ = [factory.$dict, object.$dict]
    
        return factory
    }

Each object in this code has an attribute `__class__` :

- factory functions all have the same `__class__` attribute, 
`__BRYTHON__.$factory`, defined in _py_type.js_
- class dictionaries all have the same `__class__` attribute, 
`__BRYTHON__.$type`, also defined in _py_type.js_
- instances of a class have `__class__` set to the class dictionary (see
the first line of the function `factory()` above)

The class dictionary has an attribute `__mro__`, a list of the classes 
used for attribute resolution on instances of the class.

Functions
---------

Python functions are implemented as Javascript functions, but there are many differences, both with function definition and function calls. 

To define a Python function, its parameters can be specified in many ways : named parameters, eg `def f(x):`; with default values : `def f(x=1):`; holders for additional positional and keyword arguments : `def f(*x, **y):`

A Python function can be called with positional arguments :  `f(2)`, keyword arguments : `f(y=1)`, packed iterables : `f(*args)` and packed dictionaries : `f(**kw)`.

Javascript also has a variety of ways to handle parameters : named parameters : `function f(x)`, and a way to handle arguments with the object `arguments` that can be used inside the function, more or less like a list : `function f(){var x=arguments[0]}`. Function calls can be done with named arguments : `f(x)`, or with the methods `call` and `apply`.

For function calls, the arguments passed to the Python function are translated this way :

- positional arguments are kept unmodified
- packed tuples are unpacked and added to the positional arguments
- all keyword arguments (including packed dictionaries) are grouped in a single argument put at the end of the argument list. It is a Javascript object with 2 keys: `$nat` set to `"kw"` and `kw` set to an object indexed by the keyword arguments keys

For instance, the call 

```python
f(1, *t, x=2, **d)
```
where `t=['a', 'b']` and `d = {'z': 99}` is translated to 

```javascript
f(1, 'a', 'b', {$nat: 'kw', kw: {x: 2, z: 99}})
```

Python function definitions are translated to a Javascript function definition that takes no significant parameters ; the arguments values are set at the beginning of the function body, using the object `argument` and the function `$B.args` defined in __py_utils.js__. This function takes the following parameters, initialised from the Python function parameters :

```javascript
$B.args = function($fname, argcount, slots, var_names, $args, $dobj,
    extra_pos_args, extra_kw_args)
```

- `$fname` is the function name
- `argcount` is the number of named parameters expected by the function, not counting the holders for extra positional or keyword arguments
- `slots` is a Javascript object indexed by the expected named parameters, with value set to "null"
- `var_names` is a list of expected named parameters. It is the equivalent of `Object.keys(slots)`, but for performance reasons the list is explicitely created in the function body, instead of being created at each function call
- `$args` is the iterable holding the arguments passed to the function, generally set to the Javascript built-in `arguments`
- `$dobj` is a Javascript dictionary for the named arguments that take default values ; set to `{}` if no default value is specified
- `extra_pos_args` is the name of the holder for extra positional arguments, or `null`
- `extra_kw_args` is the name of the holder for extra keyword arguments, or `null`

A few examples :

for `def f(x):` the Javascript function starts with

```javascript
var $ns = $B.args("f", 1, {x:null}, ['x'], arguments, {}, null, null)
```

for `def f(x, y=1):`

```javascript
var $ns = $B.args("f", 2, {x:null: y:null}, ['x', 'y'], arguments, 
    {y: 2}, null, null)
```

for `def f(x, *t)`:

```javascript
var $ns = $B.args("f", 1, {x:null}, ['x'], arguments, {}, "t", null)
```

for `def f(x, y=1, *t, **d)`:

```javascript
var $ns = $B.args("f", 2, {x:null, y:null}, ['x', 'y'], arguments, 
    {y: 2}, "t", "d")
```

`$B.args` checks the arguments passed to the function and raises 
exceptions if there are missing or unexpected arguments. Otherwise, the
object returned is indexed by the name of the arguments passed and, if
specified, the name of the holders for extra arguments.

For instance, in the last example above, `$ns` will have the keys `x, y,
t` and `d`.

Name resolution
---------------

A Python program is divided in blocks : modules, functions, classes. For each
block, Brython defines a Javascript variable that will hold all the names
bound in the block (we call it the "block names object").

Based on lexical analysis, including the `global` and `nonlocal` keywords, it
is generally possible to know in which block a name is bound. It is translated
as the attribute of the same name of the block names object.

When the name is _referenced_ (eg `print(x)`) and not _bound_ (eg `x = 1`), the translation
is actually a call to a function : `check('a', X['a'])` where `X` is the block names
object. `check(name, obj)` is a function that checks if `obj` is undefined, and
if so, throws a `NameError` or `UnboundLocalError` for the name. This is done
because if a name is bound somewhere in a block, it may not have yet been bound 
when it it referenced, for instance in examples like : 

```python
# example 1 : raises NameError
def f():
    a
a = f()

# example 2 : raises NameError
class A:
    def __init__(self):
        a
a = A()

# example 3 : raises NameError
if False:
    a = 0
a

# example 4 : raises UnboundLocalError
def f():
    if False:
        a = 9
    a
f()
```

The only case when the block can't be determined is when the program imports
names by `from some_module import *`. In this case :
- it is impossible to know if a name like `range` referenced in the script is
  the built-in class `range` or if it was among the names imported from
  `some_module`
- if a name which is not explicitely bound in the script is referenced,
  lexical analysis can't determine if it should raise a `NameError`

In this case, the name is translated to a call to a function that will select
at run time the value based on the names actually imported by the module, or
raise a `NameError`.

Execution frames
----------------

Brython handles the execution frames in a stack. Each time the program enters
a new module or a new function (including lambdas and comprehensions),
information about the global and local environment is placed on top of the
stack ; when the function or module exits, the element on top of the stack
is removed.

This is done by inserting calls to the internal functions `enter_frame()` and
`leave_frame()` in the generated Javascript code.

The stack is used for instance by built-in functions `globals()` and
`locals()`, and to build the traceback information in case an exception is
raised.