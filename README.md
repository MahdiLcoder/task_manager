# Task Manager

A Flutter app for organizing projects and tasks, coordinating with teammates, and keeping up with a daily schedule.

## Features

- Sign in with email and password, Google, or Apple
- Create projects and tasks, assign work, and track completion
- View a daily task schedule
- Invite teammates and chat privately or in groups
- Receive notifications and reminders

## Tech stack

- Flutter and Dart
- Firebase Authentication, Cloud Firestore, and Firebase Analytics
- Riverpod for state management
- Hive and shared preferences for local storage
- Dio for HTTP requests

## Requirements

- Flutter with a Dart SDK that satisfies `>=3.1.3 <4.0.0` (see `pubspec.yaml`)
- Android Studio or Xcode for the corresponding native platform toolchain
- CocoaPods for iOS dependencies

## Getting started

1. Clone the repository and install the Dart/Flutter dependencies:

   ```sh
   flutter pub get
   ```

2. Configure Firebase for the development flavor. Register the Android and iOS apps in your Firebase project, then add their client configuration files:

   - Android: `android/app/src/dev/google-services.json`
   - iOS: `ios/Runner/config/dev/GoogleService-Info.plist`

   The repository currently includes flavor-specific Firebase configuration. Replace it with configuration for a Firebase project you control before using the app. Restrict API keys to the required app identifiers and APIs. Never put service-account credentials or server-side access tokens in the app.

3. For iOS, install CocoaPods dependencies:

   ```sh
   cd ios
   pod install
   cd ..
   ```

4. Run the development flavor on a connected device or simulator:

   ```sh
   make run flavor=dev
   ```

   This runs `lib/main_dev.dart` with the `dev` flavor. The production entry point, `lib/main_prod.dart`, is currently empty, so the production flavor is not ready to run.

## Code generation

The project uses Freezed and `json_serializable` for generated model code. Regenerate it after changing annotated models:

```sh
make gen
```

## Tests

Run the Flutter test suite with:

```sh
flutter test
```

## Project structure

```text
lib/
  app/       App setup, configuration, services, and shared utilities
  features/  Authentication, projects/tasks, calendar, chat, and notifications
```

## License

Released under the [MIT License](LICENSE).

## Author

[Mahdi Labidi](https://github.com/MahdiLcoder)
