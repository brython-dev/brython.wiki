With Brython you can write applications in Python that run in modern browsers, including most of smartphones browsers. But you can also write native Android applications, using the concept of WebView.

The first step is to install the latest version of [Android Studio](https://developer.android.com/studio/index.html). 

## 1. Initializing the application

Follow the instructions to create a new application in Android Studio. In this post, we suppose that you have entered :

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

### 2.2 MainActivity.java

The content of this file may vary with the kind of application you want to use. The setting must at least allow the use of Javascript ; in the example below, geolocation is also enabled.

Keep the first line of the script (with the package name) and replace the rest with : 

    import android.content.Context;
    import android.support.v7.app.AppCompatActivity;
    import android.os.Bundle;
    import android.webkit.WebChromeClient;
    import android.webkit.WebSettings;
    import android.webkit.WebView;
    import android.webkit.GeolocationPermissions;
    
    public class MainActivity extends AppCompatActivity {
    
        private WebView mWebView;
    
        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_main);
    
            mWebView = (WebView) findViewById(R.id.activity_main_webview);
    
            WebSettings webSettings = mWebView.getSettings();
            // Enable Javascript
            webSettings.setJavaScriptEnabled(true);
            // Enable geolocation
            webSettings.setGeolocationEnabled(true);
            webSettings.setJavaScriptCanOpenWindowsAutomatically(true);
    
            mWebView.setWebChromeClient(new WebChromeClient() {
                // always accept geolocation
                public void onGeolocationPermissionsShowPrompt(String origin, GeolocationPermissions.Callback callback) {
                    callback.invoke(origin, true, false);
                }
            });
            Context context = getApplicationContext();
            mWebView.getSettings().setGeolocationDatabasePath( context.getFilesDir().getPath() );
            mWebView.loadUrl("file:///android_asset/www/index.html");
        }
    
    }

### 2.3 AndroidManifest.xml

In the left menu, unfold `app/manifest` and double click on `AndroidManifest.xml`. Replace the content of the `<manifest>` tag by : 

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="Brython Application"
        android:supportsRtl="true"
        android:theme="@style/NoTitleBar">
        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />

### 2.4 styles.xml

The application uses a style, `NoTitleBar`, that must be defined in a file 
`styles.xml`, accessible by unfolding `app/res/values`. We add the theme by
adding a new `<style>` tag : 

    <resources>
    
        <!-- Base application theme. -->
        <style name="AppTheme" parent="Theme.AppCompat.Light.DarkActionBar">
            <!-- Customize your theme here. -->
            <item name="colorPrimary">@color/colorPrimary</item>
            <item name="colorPrimaryDark">@color/colorPrimaryDark</item>
            <item name="colorAccent">@color/colorAccent</item>
        </style>
    
        <!-- Theme with no title. -->
        *<style name="NoTitleBar" parent="Theme.AppCompat.NoActionBar">
        </style>*
    
    </resources>
