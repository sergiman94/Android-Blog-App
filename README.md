# BlogApp

An Android blog application built with Kotlin and Firebase, created for personal educational purposes. The app provides user authentication (login and registration) with profile photo upload, powered by Firebase Authentication and Firebase Storage.

## Features

- **User Registration** -- Create an account with email, password, username, and a profile photo selected from the device gallery.
- **User Login** -- Sign in with email and password using Firebase Authentication.
- **Profile Photo Upload** -- Upload a profile picture to Firebase Storage during registration.
- **Auto-Login** -- Users who are already authenticated are automatically redirected to the home screen.
- **Input Validation** -- Basic field validation and password confirmation on registration.
- **Runtime Permissions** -- Handles external storage permission requests for accessing the gallery on Android 6.0+.

## Tech Stack

- **Language:** Kotlin
- **Min SDK:** 16 (Android 4.1 Jelly Bean)
- **Target SDK:** 29 (Android 10)
- **Build System:** Gradle with Android Gradle Plugin 3.6.1
- **Firebase Services:**
  - Firebase Authentication (`firebase-auth:19.3.0`)
  - Firebase Storage (`firebase-storage-ktx:19.1.1`)
  - Firebase Analytics (`firebase-analytics:17.2.2`)
- **AndroidX Libraries:**
  - AppCompat
  - Core KTX
  - ConstraintLayout
- **Testing:**
  - JUnit 4
  - Espresso
  - AndroidX Test

## Project Structure

```
Android-Blog-App/
├── app/
│   ├── build.gradle                          # App-level build configuration
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml            # App manifest with permissions
│       │   ├── java/com/sergiomanrique/blogapp/
│       │   │   └── Activities/Activities/
│       │   │       ├── LoginActivity.kt       # Login screen with Firebase Auth
│       │   │       ├── RegisterActivity.kt    # Registration with photo upload
│       │   │       └── HomeActivity.kt        # Home screen (post-login)
│       │   └── res/
│       │       ├── layout/
│       │       │   ├── activity_login.xml     # Login UI layout
│       │       │   ├── activity_register.xml  # Registration UI layout
│       │       │   └── activity_home.xml      # Home UI layout
│       │       ├── drawable/                  # Custom styles and icons
│       │       └── values/                    # Colors, strings, styles
│       ├── test/                              # Unit tests
│       └── androidTest/                       # Instrumented tests
├── build.gradle                              # Project-level build configuration
├── settings.gradle                           # Gradle settings
├── gradle.properties                         # Gradle properties
└── gradlew / gradlew.bat                     # Gradle wrapper scripts
```

## Prerequisites

- Android Studio 3.6 or later
- JDK 8+
- A Firebase project with Authentication and Storage enabled

## Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/Android-Blog-App.git
   ```

2. **Open in Android Studio:**
   Open the project directory in Android Studio and let Gradle sync complete.

3. **Configure Firebase:**
   - Create a new project in the [Firebase Console](https://console.firebase.google.com/).
   - Enable **Email/Password** sign-in under Authentication > Sign-in method.
   - Enable **Firebase Storage** for profile photo uploads.
   - Download the `google-services.json` file and place it in the `app/` directory.

4. **Build and Run:**
   - Connect an Android device or start an emulator (API 16+).
   - Click **Run** in Android Studio or use:
     ```bash
     ./gradlew installDebug
     ```

## How It Works

1. The app launches on `LoginActivity`. If the user is already authenticated, they are redirected to `HomeActivity` automatically.
2. New users tap the image on the login screen to navigate to `RegisterActivity`, where they provide their name, email, password, and a profile photo.
3. On registration, the profile photo is uploaded to Firebase Storage, and the user profile is updated with a display name and photo URL.
4. After successful login or registration, users land on `HomeActivity`.

## License

This project is for educational purposes.
