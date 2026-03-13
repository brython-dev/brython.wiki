# NON BACKWARD COMPATIBLE CHANGES
- when using Javascript BigInt inside a Python program, adding it to an integer or a number no longer raises TypeError


# NEW TYPES IMPLEMENTATION

The Brython namespace is defined in the Javascript object `__BRYTHON__`, abbreviated as `$B` in Brython scripts.

Python built-ins are defined in the attribute `__BRYTHON__.builtins`, abbreviated as `_b_` in Brython scripts. For instance, the built-in type `bytearray` is stored as `_b_.bytearray`.

##  1. Initializing built-in types

The built-in types are all created in script **`init_builtin_types.js`** before their methods are defined in the rest of the scripts.

For instance, `set` is initialized as the Javascript object

```javascript
{
    tp_name: "set",
    tp_flags: 4216066,
    tp_base: _b_.object,
    tp_doc: `Build an unordered collection of unique elements.`,
    tp_bases: [_b_.object],
}
```

## 2. Types features

As in CPython, built-in types have attributes of different kinds:
- _slots_: the attributes defined for usual dunder methods; for instance, the slot for the dunder method `__new__` is `tp_new`. The dunder method exposed to Python programs is a wrapper around the slot. A complete list of type slots is available in the [documentation](https://docs.python.org/3/c-api/typeobj.html)
- _methods_: similar to regular methods in a user-defined class. `set.add()` is implemented as a method
- _classmethods_ and _staticmethods_: same for classmethods and staticmethods
- _members_: for attributes that are not stored in the instance dictionary, but directly on the instance itself
- _getset descriptors_: for the attributes of instances of the type that are computed using a function

## 3. Type features in Brython scripts

The features for a specific type are defined in Brython scripts. For instance, `type` is defined in **`py_type.js`**, `set` in **`py_set.js`**, etc.

For a given type `cls`, the features are defined in different ways:
- `cls.ob_type` is the type of `cls` (the result of `type(cls)` in Python)
- slots are implemented as attributes of `cls`: for instance slot `tp_init` is defined as `cls.tp_init`
- methods, classmethods and staticmethods are defined as attributes of an object `cls.tp_funcs`, aliased as `cls_funcs` in the scripts. For instance, method `int.to_bytes()` is implemented as `int_funcs.tp_bytes()`. The list of method names is stored in the attributes `cls.tp_methods`, `cls.classmethods` and  `cls.staticmethods`
- members are defined as a list `cls.tp_members` of 4-element lists, one for each member. For instance, the attributes `name` and `obj` of an `AttributeError` instance are defined by the list

```javascript
_b_.AttributeError.tp_members = [
    ["name", $B.TYPES.OBJECT, "name", 0],
    ["obj", $B.TYPES.OBJECT, "obj", 0]
]
```

- getset descriptors are implemented by 2 functions, one to get the attribute, one to set or delete it. For instance, the default values of a function are obtained by a function `__defaults_get(func)` and can be set / deleted by `__defaults___set(func, value)`. The list of getset descriptors is stored in `cls.tp_getset`

##  4. Finalizing builtin types

When all built-in types have been defined, the script **`finalize_builtin_types.js`** scans all the builtin types. It creates a dictionary for each type, and sets its keys / values.

For instance, if a type has an attribute `mp_length`, it defines `list.dict['__len__']` as a specific object, an instance of the internal class `$B.wrapper_descriptor`, which references the underlying function `_b_.list.mp_length`.



# OTHER CHANGES
- as before, "safe integers" (< 2 ** 53 - 1) are implemented as JS objects of type "number", but non-safe integers are implemented as JS objects of type "bigint" instead of being wrapped inside a JS object `{class: $B.long_int, value: <bigint>}`

