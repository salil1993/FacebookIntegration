# FacebookIntegration

A minimal Android demo of "Log in with Facebook" using the Facebook Android SDK.

> Demo / learning project (2024). It is not production code.

## Features

- Login screen with the Facebook SDK `LoginButton`.
- On successful login, navigates to a main screen showing a "Welcome" message and a Logout button.
- Shows a toast on cancelled login or login error.
- The main screen checks `AccessToken.getCurrentAccessToken()` and redirects to the login screen if there is no token.
- Logout calls `LoginManager.logOut()` and returns to the login screen.

## Tech stack

- Language: Java
- minSdk 18, targetSdk / compileSdk 29, Android Gradle Plugin 3.4.2
- `com.facebook.android:facebook-android-sdk:4.42.0`
- `androidx.appcompat:appcompat:1.0.2`, `androidx.constraintlayout:constraintlayout:1.1.3`

## Build and run

1. Create an app at https://developers.facebook.com and enable Facebook Login for Android with package name `com.example.facebookintegration` and your key hash.
2. In `app/src/main/res/values/strings.xml` set your own values (placeholders shown):

   ```xml
   <string name="facebook_app_id">YOUR_FACEBOOK_APP_ID</string>
   <string name="fb_login_protocol_scheme">fbYOUR_FACEBOOK_APP_ID</string>
   ```
3. Open the project in Android Studio, sync Gradle and run the `app` configuration on a device or emulator.

## Project structure

```
app/src/main/java/com/example/facebookintegration/
  MainActivity.java   launcher; welcome screen and logout
  LoginActivity.java  Facebook LoginButton and callbacks
  Myapp.java          Application subclass calling AppEventsLogger.activateApp
app/src/main/res/layout/  activity_login.xml, activity_main.xml
```

## Author

Salil Samdarshy - https://github.com/salil1993
