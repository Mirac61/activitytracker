<div align="center">

<img src="docs/media/activitytracker-runner.svg" width="82" alt="ActivityTracker running person icon">

# ActivityTracker

**Make every activity count.**<br>
An offline-first Android activity tracker with streaks, reminders, statistics, and optional social features.

[![CI](https://github.com/Mirac61/activitytracker/actions/workflows/ci.yml/badge.svg)](https://github.com/Mirac61/activitytracker/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-2A4F2A.svg)](LICENSE)
![Android · Kotlin · Spring Boot](https://img.shields.io/badge/Android%20%C2%B7%20Kotlin%20%C2%B7%20Spring%20Boot-2A4F2A)

[Highlights](#highlights) · [Architecture](#architecture) · [Get started](#get-started) · [Develop](#develop) · [Project layout](#project-layout)

<img src="docs/media/activitytracker-overview.gif" alt="ActivityTracker workflow: add an activity, review statistics and open settings" width="380">

<sub>Captured from the running Android app: add an activity, review statistics, then open settings.</sub>

</div>

## Overview

ActivityTracker records daily activities on-device first so the app works reliably without a network connection. Whenever a backend is reachable, pending entries synchronize in the background via Android WorkManager.

Built as a **5-student university team project** at Hochschule Esslingen (University of Applied Sciences).

> [!NOTE]
> There is **no public hosted server** running at the moment. Local tracking, streaks, statistics, reminders, widgets, and all automated tests work out of the box; sign-in, friends, and server sync require running the local Docker Compose backend below.

## Highlights

| Feature | What it does |
|---|---|
| **Activity log** | Add, edit, and review activities by date with a calendar strip |
| **Streaks** | Track consecutive activity days and longest streak |
| **Statistics** | Totals and averages broken down by weekday and month |
| **Reminders** | Recurring or one-off activity notifications |
| **Offline-first sync** | Local Room database with background sync via WorkManager |
| **Friends** | Connect with other users via friend codes |
| **Home-screen widgets** | View your current streak or quick-add an activity |
| **Accounts** | Email or Google sign-in backed by Keycloak |

## Architecture

```mermaid
flowchart LR
  UI["Android App (Kotlin · Jetpack Compose)"] --> Room[("Room Local DB")]
  Room <--> WM["WorkManager Sync"]
  WM -->|REST + JWT| API["Spring Boot API (:8080)"]
  API --> PG[("PostgreSQL (:5432)")]
  API <--> KC["Keycloak (:8081)"]
```

## Get started

### Prerequisites

- **Android Studio** with Android SDK 36 and **JDK 21**
- **JDK 25** to build and test the Spring Boot backend
- **Docker Compose** (only needed if you want to run PostgreSQL, Keycloak, and the backend locally)

### Build & test the Android app

Open `android/` in Android Studio and select the `localDebug` build variant, or run from a terminal:

```sh
cd android
./gradlew testLocalDebugUnitTest assembleLocalDebug
```

The APK is written to `android/app/build/outputs/apk/local/debug/app-local-debug.apk`. The `local` flavor targets `10.0.2.2:8080` (the Android emulator's alias for host `localhost`).

### Run the backend locally

The API listens on `localhost:8080` and expects PostgreSQL on `:5432` and Keycloak on `:8081`.

```sh
cd backend/backend
cp .env.example .env
# Fill in POSTGRES_DB=activitytracker, Postgres/Keycloak credentials, and optional weatherapi_* values.
docker compose up -d db keycloak
set -a && . ./.env && set +a
./mvnw spring-boot:run
```

See [`application.properties`](backend/backend/src/main/resources/application.properties) for all configuration keys. Never commit your local `.env` file.

## Develop

| Layer | Stack |
|---|---|
| **Android** | Kotlin, Jetpack Compose, Room, WorkManager |
| **Backend** | Spring Boot, Java/Kotlin, PostgreSQL, Keycloak |
| **Tests** | JUnit 5, Spring Boot test suite, Android local-flavor unit tests |

CI runs backend verification and Android `localDebug` unit tests/builds on every push and pull request. Run the same checks locally:

```sh
(cd backend/backend && ./mvnw --batch-mode --no-transfer-progress verify)
(cd android && ./gradlew --no-daemon testLocalDebugUnitTest assembleLocalDebug)
```

## Project layout

| Path | Contents |
|---|---|
| `android/` | Android app, `local` build flavor, unit & instrumentation tests |
| `backend/backend/` | Spring Boot API, Maven wrapper, Docker Compose setup, tests |
| `backend/backend/keycloak-config/` | Keycloak realm import for local development |
| `docs/` | Project documentation |
| `.github/workflows/` | GitHub Actions CI workflow |

## License

Distributed under the [MIT License](LICENSE).
