Development

## Build System

This project uses Gradle with Kotlin DSL.

Key build files include:

- `build.gradle.kts`
- `settings.gradle.kts`
- `app/build.gradle.kts`

## Dependencies

The app includes dependencies for:

- Compose UI and Material 3
- Firebase
- Hilt
- CameraX
- Navigation
- Lifecycle and ViewModel
- Room
- Retrofit / OkHttp / Moshi
- Coroutines

## Suggested Development Workflow

1. Open the project in Android Studio
2. Sync Gradle
3. Run the app on a simulator or device
4. Work within the `ui` package for screen changes
5. Update domain and data layers as required
6. Validate navigation and behavior changes through runtime testing

## Project Notes

- App namespace is set to `com.google.refereeschedule`
- The project uses Compose-enabled Android configuration
- Firebase configuration is included in the app module
- The application targets modern Android SDK features and uses Material 3 UI patterns

## Contribution Guidance

When modifying the project:

- keep package responsibilities clear
- prefer view models for stateful screen logic
- maintain navigation consistency
- ensure role checks are preserved in administrative flows
- validate Jetpack Compose UI changes in a running app