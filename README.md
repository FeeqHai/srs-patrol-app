# iRonda – SRS Digital Patrol System

A Flutter app that replaces the paper logbooks used by Malaysia's volunteer neighbourhood patrols (Skim Rondaan Sukarela, run by Rukun Tetangga committees). It covers the whole shift: proving the patroller was on site, tracking equipment, reporting incidents, raising SOS alerts, and producing the monthly report for JPNIN, the government department that oversees the patrols.

Final year project, Universiti Teknikal Malaysia Melaka (UTeM), 2026. Built solo by Mohamad Rafeeq Haiqal.

- **This repo:** the Flutter app (Android and web)
- **Backend:** [srs-api-backend](https://github.com/FeeqHai/srs-api-backend), a PHP REST API with a MySQL database

## The problem

Patrols follow the JPNIN RT 01 procedure, which uses three paper forms:

| Form | Paper version | In iRonda |
| --- | --- | --- |
| C1 | Attendance book, signed by hand | QR sign-in checked by time and GPS location |
| C2 | Equipment log | Equipment taken at sign-in and returned automatically at sign-out |
| C3 | Daily findings notebook | Incident reports with photos and location, plus the automatic monthly report |

## Features

- **Anti-cheat QR attendance.** The leader's phone shows a QR code with its GPS position and the time, and it refreshes every 60 seconds. The server accepts a scan only if the code is fresh and the patroller is within 100 m of the leader.
- **Equipment tracking.** Patrollers choose the items they take when signing in (vest, baton, torch, walkie-talkie), and the items are marked as returned when they sign out.
- **Incident reporting.** 24 official JPNIN categories, several camera photos, the location filled in from GPS, the agency it was reported to, and a PDF for each incident.
- **SOS alerts.** One large button raises an emergency. Other users get a vibration, a notification and an "Open in Maps" link within about 10 seconds.
- **Analytics dashboard.** Weekly and monthly incident trends, a breakdown by category, a comparison across zones, and a live list of who is on patrol.
- **Monthly report (Lampiran 6).** The JPNIN summary by category and agency, at district or state level, exported as a PDF in the official layout.
- **Squads and schedules.** Create squads, assign members and schedule shifts.
- **Bilingual and accessible.** Malay and English, high contrast and large tap targets for older volunteers on night patrols.

## Who uses it

| Role | Who | Layout | Platform |
| --- | --- | --- | --- |
| `ketua_krt` | KRT chairman (admin) | `AdminShell`: analytics, QR generator, incident reports, squads and schedules, user approval | Web and mobile |
| `ketua_peronda` | Squad leader | `KetuaMobileLayout`: dashboard, incidents, attendance, SOS | Mobile |
| `peronda` | Patroller | `MainShell`: dashboard, incidents, attendance, SOS | Mobile |

New patrollers register, then wait in `pending` status until the chairman approves them.

## Architecture

```
Flutter app  ──HTTP + JSON, Bearer JWT──▶  PHP 8 REST API  ──mysqli──▶  MySQL / MariaDB
(this repo)                                (srs-api-backend)            (8 tables)
```

The app is organised by feature. Each feature has its own views, a provider for state, and services. All HTTP calls go through one `ApiClient`.

```
lib/
├── main.dart              App entry, providers, theme, role-based router
├── core/
│   ├── constants/         API base URL and endpoints
│   ├── network/           ApiClient (shared HTTP wrapper)
│   ├── providers/         Settings and Malay/English translations
│   ├── services/          SOS alert polling
│   └── widgets/           App shells, responsive layout, image viewer
└── features/
    ├── auth/              Login, register, profile
    ├── attendance/        QR scan, clock in/out, equipment checkout
    ├── incident/          Report, list, detail, Lampiran 6
    ├── tracking/          SOS
    ├── dashboard/         Patroller dashboard
    └── post/              Admin: analytics, QR generator, squads, members, equipment
```

Main packages: `provider`, `http`, `shared_preferences`, `mobile_scanner`, `qr_flutter`, `geolocator`, `geocoding`, `image_picker`, `fl_chart`, `pdf`, `printing` and `flutter_local_notifications`.

## Security

- Login returns a JWT (HS256, 7-day expiry) holding the user's ID, role and zone. The app sends it as `Authorization: Bearer <token>` on every request.
- Every endpoint except login and register checks the token. Admin-only endpoints also check the role.
- Passwords are hashed with bcrypt, and queries with user input use prepared statements.
- The JWT signing key and database password are kept out of the code, in the backend's git-ignored `config/secrets.php` or in environment variables.

## Getting started

### 1. Backend

Set up [srs-api-backend](https://github.com/FeeqHai/srs-api-backend) on XAMPP (Apache, PHP 8 and MariaDB) by following its README.

### 2. App

Requires the Flutter SDK (Dart `^3.11.0`).

```bash
git clone https://github.com/FeeqHai/srs-patrol-app.git
cd srs-patrol-app
flutter pub get
```

Point the app at your backend in `lib/core/constants/api_constants.dart`:

```dart
// Android emulator talking to XAMPP on the same PC:
static const String baseUrl = "http://10.0.2.2/srs_api/";
// Physical phone on the same Wi-Fi: use your PC's LAN IP instead.
```

Then run it:

```bash
flutter run            # Android device or emulator
flutter run -d chrome  # web
```

## Documentation

More detail is in [`docs/`](docs/), including:

- [CONTEXT.md](docs/CONTEXT.md): full technical reference, with the database schema, API endpoints and feature catalogue
- [PRODUCT.md](docs/PRODUCT.md): users, purpose and design principles
- [DESIGN.md](docs/DESIGN.md): design system
- [MILESTONE_PROGRESS.md](docs/MILESTONE_PROGRESS.md): change log and progress

## Roadmap

- Move the API base URL to build-time config, and host the backend in Docker with demo data
- Automated unit and API tests, with GitHub Actions CI
- Push notifications for SOS instead of polling every 10 seconds
- Restrict CORS before going to production

## Author

**Mohamad Rafeeq Haiqal**, Bachelor of Computer Science (Software Development), UTeM · [GitHub @FeeqHai](https://github.com/FeeqHai)
