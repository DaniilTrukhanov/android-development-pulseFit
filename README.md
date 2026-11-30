# PulseFit
PulseFit is an Android workout logging application designed to help users record, organize, and review their workout sessions. The application is built using Kotlin and Jetpack Compose.

## Technology Stack
- Kotlin
- Jetpack Compose
- Android Studio
- Gradle
- Firebase Authentication (in development)
- Room Database (planned)
## Planned Functionality
1. **Create Workout** – Create workout sessions with an automatically selected date that can be changed manually.
2. **Edit Workout** – Modify existing workout sessions.
3. **Delete Workout** – Delete saved workouts after confirmation.
4. **Add Exercises** – Manually add exercises by entering their names.
5. **Edit and Remove Exercises** – Rename or remove exercises.
6. **Log Sets** – Record repetitions and weight for each individual set.
7. **Workout History** – View a list of completed workouts.
8. **Workout Details** – View detailed information about selected workouts.
9. **Local Data Storage** – Store workout information locally using Room Database.
10. **Workout Validation** – Validate user input before saving workouts.

```text
PulseFit/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/pulsefit/
│   │   │   │   ├── MainActivity.kt
│   │   │   │   ├── RegisterScreen.kt
│   │   │   │   └── ui/theme/
│   │   │   │       ├── Color.kt
│   │   │   │       ├── Theme.kt
│   │   │   │       └── Type.kt
│   │   │   ├── res/
│   │   │   └── AndroidManifest.xml
│   │   ├── androidTest/
│   │   └── test/
│   └── build.gradle.kts
├── gradle/
│   ├── wrapper/
│   └── libs.versions.toml
├── .gitignore
├── build.gradle.kts
├── gradle.properties
├── gradlew
├── gradlew.bat
├── settings.gradle.kts
└── README.md
```

## Build and Run
1. Clone the repository:
```bash
git clone https://github.com/DaniilTrukhanov/android-development-pulseFit.git
```
2. Open the project in Android Studio.
3. Configure Firebase and place the `google-services.json` file inside the `app/` directory.
4. Wait for Gradle synchronization.
5. Select an Android emulator or a physical Android device.
6. Click the Run button in Android Studio.

## Project Status

The project is currently in its initial development stage. The Android project scaffold and Firebase configuration have been created. The core workout logging functionality will be implemented during further development.