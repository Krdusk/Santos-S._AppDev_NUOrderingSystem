# NUorderingsystem

Android Studio project for Laboratory Activity 3.1, based on the login-screen reference in the provided laboratory PDF.

## Project configuration

- Project name: `NUorderingsystem`
- Package/application ID: `com.gojo.nuorderingsystem`
- Language: Java
- Minimum SDK: API 24
- UI: XML layout

## Features

- NU logo from the professor's expected-output page.
- NU Ordering System title and welcome text.
- Username and password fields.
- Navy LOGIN button.
- Required-field validation and a confirmation Toast.

The login button currently validates that both fields are filled. It does not authenticate against a server because no backend or account database was provided.

## Build the APK in Android Studio

1. Extract this project ZIP.
2. Open Android Studio and choose **Open**.
3. Select the `NUorderingsystem` folder.
4. Allow Gradle Sync to finish.
5. Connect an Android phone with USB debugging enabled, or create an emulator.
6. To create an APK, choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
7. Android Studio will show a notification with **Locate**. The APK is normally at `app/build/outputs/apk/debug/app-debug.apk`.
8. Transfer the APK to your phone and tap it to install. If prompted, allow installation from that source.

## GitHub Actions

The included workflow builds a debug APK whenever the project is pushed to GitHub. Download the generated APK from the workflow run's **Artifacts** section.
