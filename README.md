# AGRIMAN

Agricultural management Android application by BMB.

## Current milestone
This repository contains the first Flutter application foundation:
- Home dashboard with crop, livestock, poultry and aquaculture sectors
- Farm tools/modules index
- English/French interface toggle
- AI assistant interface placeholder (not yet connected to an AI service)
- Profile/settings screen
- GitHub Actions workflow to build a debug APK

## Requirements
- Flutter stable (Dart SDK >= 3.3)
- Android SDK / Android Studio for local Android builds

## Run locally
```bash
flutter pub get
flutter run
```

## Build APK locally
```bash
flutter build apk --debug
```
APK output: `build/app/outputs/flutter-apk/app-debug.apk`

## Build using GitHub Actions
Push this project to the `main` branch. Open the **Actions** tab and run the
`Build Android APK` workflow. When it finishes, download the `agriman-debug-apk`
artifact from the workflow run.

## Important
This is the first working Flutter foundation, not yet a production release.
Authentication, cloud database, farm data persistence, AI backend, marketplace
transactions, payments, notifications, privacy policy and production signing
must be implemented and tested before Play Store publication.
