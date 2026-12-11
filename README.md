# Loterias App 🎰

[![Flutter](https://img.shields.io/badge/Flutter-%2302569B.svg?style=flat&logo=Flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-%230175C2.svg?style=flat&logo=Dart&logoColor=white)](https://dart.dev)
[![Firebase](https://img.shields.io/badge/Firebase-%23039BE5.svg?style=flat&logo=Firebase&logoColor=white)](https://firebase.google.com)

A comprehensive multi-platform lottery management and sales application built with Flutter.

## 📖 Description

Loterias App is a cross-platform solution designed to handle lottery operations, ticket sales, monitoring, reporting, and administration. It supports web and mobile interfaces, integrating local database storage, real-time socket communication, Firebase Cloud Messaging notifications, and thermal printing capabilities.

## ✨ Features

- 🎟️ **Lottery Sales & Tickets:** Create transactions, process plays, and generate/print tickets (PDF and Bluetooth thermal printing).
- 📊 **Dashboards & Reporting:** Real-time data visualization with charts, historical sales tracking, pending payments, and detailed filtering options.
- 👥 **User & Role Management:** Secure authentication, session management, multi-role access control, and user profile handling.
- 🏢 **Branch (Banca) & Group Administration:** Manage banks, entities, groups, currency options, prize structures, and draw schedules.
- 🚫 **Blocking Control:** Restrict plays by combinations, lotteries, or branches dynamically.
- 🔔 **Push Notifications:** Integrated Firebase Messaging for critical updates and background alerts.

## 📚 Tech Stack

- **Framework:** Flutter (`>=2.7.0 <3.0.0`)
- **Language:** Dart
- **State Management & DI:** Provider, GetIt
- **Database / Storage:** Sembast, SQLite / Drift
- **Real-time & Network:** Socket.io Client, WebSockets, HTTP
- **Notifications:** Firebase Messaging, Flutter Local Notifications
- **Utilities:** PDF Generation, Printing, Syncfusion DatePicker, QR & Barcode Scanning

## 📁 Project Structure

```text
loterias/
├── android/                   # Android native configuration
├── ios/                       # iOS native configuration
├── web/                       # Web entry points and assets
├── test/                      # Unit and widget test files
└── lib/
    ├── locator.dart           # Dependency injection setup
    ├── main.dart              # Application entry point
    ├── core/
    │   ├── classes/           # Cross-platform helpers, singletons, and utilities
    │   ├── models/            # Data models and entities
    │   └── services/          # Business logic and API/database services
    └── ui/
        ├── router.dart        # Navigation router
        ├── login/             # Authentication screens
        ├── views/             # Feature modules (Dashboard, Bancas, Reportes, Sorteos, Usuarios, etc.)
        └── widgets/           # Reusable custom UI components
```

## 🚀 Installation

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd loteAppFlutter-master
   ```

2. **Install dependencies:**
   ```bash
   flutter pub get
   ```

3. **Run code generation (if applicable):**
   ```bash
   flutter pub run build_runner build --delete-conflicting-outputs
   ```

## ▶️ Usage

To run the application in development mode:

```bash
flutter run
```

To build for a specific target platform (e.g., web or release APK):

```bash
# Build for Web
flutter build web

# Build for Android Release
flutter build apk --release
```

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page if you want to contribute.

## 📝 License

No license file was detected in this project repository.