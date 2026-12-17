<div align="center">

<img src="docs/media/activitytracker-runner.svg" width="82" alt="ActivityTracker running person icon">

# ActivityTracker

**Make every activity count.**<br>
An offline-first Android activity tracker with streaks, reminders, statistics and optional social features.

[![CI](https://github.com/Mirac61/activitytracker/actions/workflows/deploy.yml/badge.svg)](https://github.com/Mirac61/activitytracker/actions/workflows/deploy.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-2A4F2A.svg)](LICENSE)
![Android · Kotlin · Spring Boot](https://img.shields.io/badge/Android%20%C2%B7%20Kotlin%20%C2%B7%20Spring%20Boot-2A4F2A)

[Highlights](#highlights) · [Get started](#get-started) · [Develop](#develop) · [Project layout](#project-layout)

<img src="docs/media/activitytracker-overview.gif" alt="ActivityTracker workflow: add an activity, review statistics and open settings" width="420">

<sub>Captured from the running Android app: add an activity, review statistics, then open settings.</sub>

</div>

## Why ActivityTracker

ActivityTracker helps you keep a simple record of the things you do and see how consistently you do them. Activities are stored on-device first; when a backend is available, pending entries can sync in the background. The project includes an Android client and a Spring Boot API.

ActivityTracker was developed as a university project by a team of five students at Esslingen University of Applied Sciences.

There is **no hosted server at the moment**. Sign-in, social features and server sync need a backend that you run yourself; the local activity tracker and its tests do not depend on a public deployment.

## Highlights

| Feature | What it does |
|---|---|
| Activity log | Add, edit and review activities by date, with a calendar strip for navigation |
| Streaks | Track consecutive activity days and your longest streak |
| Statistics | Explore activity totals and averages by weekday and month |
| Reminders | Schedule recurring or one-off activity reminders |
| Offline-first sync | Save activity entries locally and sync them when a network connection is available |
| Friends | Connect with other users using friend codes |
| Home-screen widgets | See your streak or quickly add an activity from an Android widget |
| Accounts | Sign in with email or Google through the backend's Keycloak integration |

## Get started

### Requirements

- Android Studio with Android SDK 36 and JDK 21
- JDK 25 to build and test the backend
- Docker Compose, plus local PostgreSQL and Keycloak settings, if you want to run backend-dependent features

### Build the Android app

Open the `android/` directory in Android Studio and select the `localDebug` build variant, or build it from a terminal:

```sh
cd android
./gradlew testLocalDebugUnitTest assembleLocalDebug
```

The APK is written to `app/build/outputs/apk/local/debug/app-local-debug.apk`. The local flavor targets `10.0.2.2:8080`, the Android emulator's route to the host machine. Point it at a reachable local backend to use sign-in, friends and sync.

### Run the backend locally

The API listens on `localhost:8080` and expects PostgreSQL at `localhost:5432` and Keycloak at `localhost:8081` by default. Configure the variables listed in `.env.example`, start those services locally, then export the variables before running the API:

```sh
cd backend/backend
cp .env.example .env
# Set POSTGRES_DB=activitytracker and fill in local credentials/settings.
docker compose up -d db keycloak
set -a
. ./.env
set +a
./mvnw spring-boot:run
```

See [application.properties](backend/backend/src/main/resources/application.properties) for the expected local configuration. Keep credentials in your local `.env` file and never commit them.

## Develop

The CI workflow runs backend verification and Android local-flavor unit tests/builds on pushes and pull requests. It does not publish a container image, create a release, or deploy to a server, and requires no deployment secrets. The old server deployment is retained as commented-out YAML in the workflow; the old APK release workflow is retained, disabled, at `.github/workflows/release-apk.yml.disabled`.

| Area | Stack |
|---|---|
| Android | Kotlin, Jetpack Compose, Room, WorkManager |
| Backend | Spring Boot, Java/Kotlin, PostgreSQL, Keycloak |
| Tests | JUnit and Spring test suites; Android local-flavor unit tests |

Run the same checks locally:

```sh
cd backend/backend
./mvnw --batch-mode --no-transfer-progress verify

cd ../../android
./gradlew --no-daemon testLocalDebugUnitTest assembleLocalDebug
```

## Project layout

| Path | Contents |
|---|---|
| `android/` | Android app, local build flavor and unit/instrumentation tests |
| `backend/backend/` | Spring Boot API, Maven wrapper, local configuration and tests |
| `backend/backend/keycloak-config/` | Keycloak realm import used by the backend setup |
| `docs/` | Project documentation |
| `.github/workflows/deploy.yml` | Test-only GitHub Actions workflow; former server CD is commented out |
| `.github/workflows/release-apk.yml.disabled` | Disabled former APK release workflow |

## License

This project is distributed under the [MIT License](LICENSE).
