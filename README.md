# SalonHub

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-000000?style=for-the-badge&logo=apple&logoColor=white)
![Neovim](https://img.shields.io/badge/Neovim-57A143?style=for-the-badge&logo=neovim&logoColor=white)
![NvChad](https://img.shields.io/badge/NvChad-0F111A?style=for-the-badge&logo=neovim&logoColor=57A143)
![Kitty](https://img.shields.io/badge/Kitty_Terminal-111111?style=for-the-badge&logo=kitty&logoColor=white)

SalonHub is a Flutter-based barbershop and salon booking app. The app supports customer, barbershop owner, and superadmin flows, with Firebase as the main backend.

## Key Features

- Login, register, forgot password, and role-based routing.
- User roles: `user`, `admin`, and `superadmin`.
- Barbershop search, favorites, booking, booking history, and user profile.
- Admin dashboard for managing the barbershop profile, services, stylists, bookings, and reports.
- Superadmin dashboard for monitoring users, barbershops, analytics, and platform data.
- Firebase Auth, Cloud Firestore, Storage, Messaging, Analytics, and Crashlytics integration.
- Project structure built with a clean architecture approach.

## Tech Stack

| Part | Technology |
| --- | --- |
| Framework | Flutter |
| Language | Dart |
| State management | GetX |
| Backend | Firebase |
| Database | Cloud Firestore |
| Storage | Firebase Storage |
| Notification | Firebase Cloud Messaging |
| Payment ready | Midtrans SDK |
| Editor | Neovim / NvChad |
| Terminal | Kitty |

## Project Structure

```text
lib/
├── core/
│   ├── constants/
│   ├── theme/
│   └── utils/
├── data/
│   ├── models/
│   ├── repositories/
│   ├── seed/
│   └── services/
├── presentation/
│   ├── controllers/
│   ├── helpers/
│   ├── pages/
│   │   ├── admin/
│   │   ├── auth/
│   │   ├── superadmin/
│   │   └── user/
│   └── widgets/
└── routes/
```

## Development Setup

Make sure you have:

- A Flutter SDK matching the version in `pubspec.yaml`.
- A Dart SDK compatible with Flutter.
- A Firebase project.
- Android Studio, Xcode for iOS, or whichever platform toolchain you want to use.
- Neovim/NvChad and Kitty are optional, but are the editor/terminal setup used for this project.

## Installation

```bash
git clone <repository-url>
cd project_salonhub_windsurf
flutter pub get
```

## Firebase Configuration

The public project does not include Firebase configuration files or local credentials. Create your own configuration from the Firebase Console.

1. Create a project in the Firebase Console.
2. Enable Authentication with the Email/Password provider.
3. Enable Cloud Firestore, Firebase Storage, Firebase Messaging, Analytics, and Crashlytics as needed.
4. Add the Android and iOS apps in Firebase.
5. Save the local configuration files:
   - Android: `android/app/google-services.json`
   - iOS: `ios/Runner/GoogleService-Info.plist`
6. Run `flutter pub get` again.

Firebase configuration files, `.env`, signing keys, and test credentials are already in `.gitignore` so they do not get published.

## Running the App

```bash
flutter run
```

To pick a specific device:

```bash
flutter devices
flutter run -d <device-id>
```

Android release build:

```bash
flutter build apk --release
```

## App Usage Guide

### User

1. Register or log in as a user.
2. Find a barbershop/salon from the home or search page.
3. Open the barbershop details, then choose a service and stylist.
4. Create a booking for an available date and time.
5. Track bookings from the history page.
6. Save favorite barbershops and manage profile data.

### Admin

1. Log in with the barbershop admin account.
2. Complete the barbershop profile.
3. Add or edit the available services.
4. Add stylists and their supporting data.
5. Manage incoming bookings from customers.
6. Monitor the performance summary and reports.

### Superadmin

1. Log in with the superadmin account.
2. Monitor platform statistics from the analytics dashboard.
3. Manage user data.
4. Manage barbershop data.
5. Check platform health and activity.

## Security Notes Before Going Public

- Do not commit `google-services.json`, `GoogleService-Info.plist`, `firebase_options.dart`, `.env`, signing keys, or test account files.
- If a secret file has already been committed in the private repo, remove it from Git tracking and rotate the key/credential before making the repository public.
- Use strict Firebase Security Rules for the `user`, `admin`, and `superadmin` roles.
- Avoid putting test passwords in a public README.

## Useful Commands

```bash
flutter pub get
flutter analyze
flutter test
flutter clean
flutter run
```

## Platform Status

| Platform | Status |
| --- | --- |
| Android | Supported |
| iOS | Supported with matching Firebase/iOS configuration |
| Web | Experimental |
| Desktop | Experimental |

## License

Use a license that fits the repository's needs. If the repository is made public, add a `LICENSE` file so the project's usage terms are clear.
