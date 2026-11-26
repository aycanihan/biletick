# Biletick

Event ticketing app with QR-code tickets and organizer/attendee roles, built with Flutter and Firebase as a university project.

## Screenshots

<table>
  <tr>
    <td align="center"><img src="screenshots/login.png" width="250" alt="Login"><br><sub>Login</sub></td>
    <td align="center"><img src="screenshots/register.png" width="250" alt="Register with role selection"><br><sub>Register with role selection</sub></td>
    <td align="center"><img src="screenshots/discover.png" width="250" alt="Discover"><br><sub>Discover</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/event-detail.png" width="250" alt="Event detail and ticket types"><br><sub>Event detail and ticket types</sub></td>
    <td align="center"><img src="screenshots/my-tickets.png" width="250" alt="My Tickets with QR codes"><br><sub>My Tickets with QR codes</sub></td>
    <td align="center"><img src="screenshots/profile.png" width="250" alt="Profile"><br><sub>Profile</sub></td>
  </tr>
</table>

## Features

- **Email sign-up and login** with Firebase Authentication. On registration the user picks a role: attendee or organizer.
- **Discover screen** listing events from Firestore, with featured events shown first and category filter chips.
- **Event detail page** showing image, category, date, time, venue, description and ticket options.
- **Ticket purchase flow** with three ticket types (VIP at 2x, Standard at 1x, Student at 0.65x the base price) and a quantity selector (1 to 10).
- **My Tickets** screen where each ticket is rendered with a QR code generated from its ticket ID.
- **Profile screen** showing the user's role, number of tickets and total amount spent, plus logout.
- **Organizer panel**, visible only to users with the organizer role, for publishing new events (title, category, date, time, venue, city, price, description, featured flag).
- **Activity logging**: ticket purchases and event creations are written to a `logs` collection.
- Splash screen that routes signed-in users straight to Discover and everyone else to Login.

The app UI is in Turkish.

## Tech stack

- **Flutter / Dart** (Material, dark custom theme)
- **Firebase**: Authentication, Cloud Firestore
- **go_router** for navigation, including a shell route for the bottom navigation bar
- **qr_flutter** for ticket QR codes
- **cached_network_image** for event images
- **Python** helper scripts (`firebase-admin`) for updating event images in Firestore

## How to run

1. Install [Flutter](https://docs.flutter.dev/get-started/install) (Dart SDK 3.x).
2. Clone the repo and install packages:
   ```bash
   git clone https://github.com/aycanihan/biletick.git
   cd biletick
   flutter pub get
   ```
3. **Add your own Firebase config.** The Firebase config files are not included in this repo. Create a Firebase project, enable **Email/Password** sign-in in Authentication and create a **Cloud Firestore** database. Then generate the config with the FlutterFire CLI:
   ```bash
   dart pub global activate flutterfire_cli
   flutterfire configure
   ```
   This creates `lib/firebase_options.dart` and `android/app/google-services.json` (both are gitignored) and updates `firebase.json`.
4. Add some events. The app reads from the `events` collection. `lib/main.dart` contains a `seedEvents()` helper with sample events that you can call once from `main()`, or you can create events from the organizer panel.
5. Run the app:
   ```bash
   flutter run
   ```

Optional: the scripts in `scripts/` update event images in Firestore. They need a Firebase service account key saved as `scripts/serviceAccountKey.json` (gitignored, never commit it). Install dependencies with `pip install firebase-admin requests`, then run with `--dry-run` first.

### Firestore collections

| Collection | Purpose |
|---|---|
| `users` | Profile data and `role` (`user` for attendees, `organizer` for organizers) |
| `events` | Event listings |
| `tickets` | Purchased tickets, linked to `userId` and `eventId` |
| `logs` | Purchase and event creation activity |

## Project structure

```
lib/
  main.dart          App entry, router, and most screens (auth, event detail,
                     purchase, tickets, profile, organizer panel)
  assets/logo.svg    App logo
  features/discover/ Discover screen
  core/theme/        Colors and theme used by the Discover screen
  core/router/, shared/, other features/ folders:
                     started feature-based refactor, not wired in yet
scripts/             Python scripts that update event images in Firestore
screenshots/         App screenshots used in this README
```

## What I learned

- Modeling an app around **Firestore collections** and wiring screens to them with real-time `StreamBuilder` queries.
- **Role-based UI** driven by a user document, so organizers and attendees see different options.
- **Declarative routing** with go_router, including path parameters (`/event/:id`, `/buy/:id`) and a shell route for persistent bottom navigation.
- Generating **QR codes** for tickets and designing a ticket-style UI.
- Writing small **admin scripts** with the Firebase Admin SDK, and keeping service account keys and Firebase config out of version control.
