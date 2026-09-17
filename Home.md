Welcome to the MyApplication wiki!

# My Application

Welcome to the official wiki for My Application, an Android application built with Kotlin and Jetpack Compose.

## Overview

My Application is a modern Android app designed to support referee scheduling, administration, reporting, user workflows, and communication. The project is organized around a role-based user experience and includes dashboards for admins, system administrators, and regular users.

## Project Type

- Platform: Android
- Language: Kotlin
- UI Framework: Jetpack Compose
- Dependency Injection: Hilt
- Navigation: Navigation 3
- Backend/Cloud Services: Firebase
- Database: Room
- Architecture: MVVM-style app structure with modular package separation

## Core Features

- User authentication and onboarding
- Role-based access for admins and users
- Dashboard views for different user types
- Scheduler and game management
- Match reporting and match chat
- Team, division, and admin management
- Messaging inbox and communication hub
- Print template management
- Resources and refresher quiz flow
- Offline mode support

## Repository

- GitHub: https://github.com/randygraham93561-star/MyApplication

## Technologies Used

- Kotlin
- Jetpack Compose
- Material 3
- Hilt
- Firebase Authentication
- Firebase Firestore
- Firebase Cloud Messaging
- Firebase Storage
- Room
- Coroutines and Flow
- Retrofit / OkHttp / Moshi
- CameraX
- Navigation 3

## Application Flow

The app starts in the main activity and directs users through onboarding, authentication, and role-based dashboard navigation. Depending on the user state, the app may redirect users to login, onboarding, quiz flow, or a relevant dashboard.

## Project Status

This project is currently structured as a production-style mobile application and includes both app logic and admin management features.

---

For more details, see:
- [Getting Started](Getting-Started)
- [Features](Features)
- [Architecture](Architecture)
- [Development](Development)