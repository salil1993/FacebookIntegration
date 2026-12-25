<h1 align="center">🔐 FacebookIntegration</h1>

<p align="center">
  <strong>A minimal Android demo</strong> of "Log in with Facebook" using the Facebook Android SDK.
</p>

<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white">
  <img alt="Android" src="https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white">
  <img alt="Min SDK" src="https://img.shields.io/badge/minSdk-18-blue">
  <img alt="Facebook SDK" src="https://img.shields.io/badge/Facebook_SDK-4.42.0-1877F2?logo=facebook&logoColor=white">
</p>

> Demo / learning project (2024). It is not production code.

## Features

- Login screen with the Facebook SDK `LoginButton`.
- On successful login, navigates to a main screen showing a "Welcome" message and a Logout button.
- Shows a toast on cancelled login or login error.
- The main screen checks `AccessToken.getCurrentAccessToken()` and redirects to the login screen if there is no token.
- Logout calls `LoginManager.logOut()` and returns to the login screen.

## Tech Stack

| Area | Choice |
| --- | --- |
| Language | Java |
| Android | minSdk 18, targetSdk / compileSdk 29, Android Gradle Plugin 3.4.2 |
| Login | `com.facebook.android:facebook-android-sdk:4.42.0` |
| UI | `androidx.appcompat:appcompat:1.0.2`, `androidx.constraintlayout:constraintlayout:1.1.3` |

## Getting Started

1. Clone the repo.
2. Create an app at [developers.facebook.com](https://developers.facebook.com) and enable Facebook Login for Android with package name `com.example.facebookintegration` and your key hash.
3. In `app/src/main/res/values/strings.xml` set your own values (placeholders shown):

   ```xml
   <string name="facebook_app_id">YOUR_FACEBOOK_APP_ID</string>
   <string name="fb_login_protocol_scheme">fbYOUR_FACEBOOK_APP_ID</string>
   ```
4. Open the project in Android Studio, sync Gradle and run the `app` configuration on a device or emulator.

## Project Structure

```
app/src/main/java/com/example/facebookintegration/
  MainActivity.java   launcher; welcome screen and logout
  LoginActivity.java  Facebook LoginButton and callbacks
  Myapp.java          Application subclass calling AppEventsLogger.activateApp
app/src/main/res/layout/  activity_login.xml, activity_main.xml
```

## Known limitations

- Older build setup: Android Gradle Plugin 3.4.2 and `jcenter()` repositories, with an old Facebook SDK (4.42.0).
- `Myapp` is not registered as the `Application` class in the manifest, so its `AppEventsLogger.activateApp` call does not run.
- Demo project: not production code.

---

Built by **[Salil Samdarshy](https://github.com/salil1993)**
