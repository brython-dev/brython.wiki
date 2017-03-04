With Brython you can write applications in Python that run in modern browsers, including most of smartphones browsers. But you can also write native Android applications, using the concept of WebView.

The first step is to install the latest version of Android Studio, and create a new application by following the instructions. 

## 1. Initializing the application

In this post, we suppose that you have entered :

    application name  : NewBrythonApp
    company domain : brython

For the Form factor : select Phone and Tablet, and the minimum SDK required (API 15 is ok).

In "Add an Activity to Mobile" select "Empty activity".

In "Customize the Activity" keep the default names and click "Finish".

Android Studio starts building the project and presents a window like this one : 

![](http://brython.info/android/images/snapshot1.png)

## 2. Customize settings

### 2.1 activity_main.xml

Edit the file `activity_main.xml` and replace its content by

    <FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
         xmlns:tools="http://schemas.android.com/tools"
         android:id="@+id/container"
         android:layout_width="match_parent"
         android:layout_height="match_parent"
         tools:context=".MainActivity">
         tools:ignore="MergeRootFrame">
         
             <WebView
             android:id="@+id/activity_main_webview"
             android:layout_width="match_parent"
             android:layout_height="match_parent" />
    </FrameLayout>

