# Flutter Starter Template (Bloc + Clean Architecture + Responsive UI)

A production-ready Flutter starter template built using **Bloc**, **Clean Architecture**, and a **Responsive UI** layout that supports **Android**, **iOS**, and **Web** platforms.

This project provides a scalable base for new Flutter applications that require structure, performance, and flexibility across multiple platforms.

---

## ✨ Key Features

- ✅ **Clean Architecture** — Clear separation of concerns
- ✅ **Bloc State Management** — Predictable, testable, and scalable
- ✅ **Responsive Layout** — Supports Mobile, Tablet, Desktop (Web)
- ✅ **Cross-Platform** — Android, iOS, Web ready
- ✅ **Named Routing** — Centralized route management
- ✅ **Modular Structure** — Easy to scale and maintain
- ✅ **Service & Repository Layers** — Abstracted business logic and APIs

---

## ⚙️ Getting Started

### Prerequisites

- Flutter 3.16.0 or above
- Dart 3.2.0 or above
- Android Studio or VS Code
- Chrome (for Web testing)
- Xcode (for iOS builds)

---

### Installation

```bash
git clone https://github.com/ashwanisng/Flutter-Starter-Bloc.git
cd Flutter-Starter-Bloc
flutter pub get
```

### Running the app

```bash
flutter run -d android   # Android
flutter run -d ios       # iOS
flutter run -d chrome    # Web
```

---

## Project Structure

```text
lib/
├── data/
│   ├── repository/
│   │   └── common_repository.dart   # Shared repository layer
│   └── response/
│       └── response.dart            # API response wrapper
├── model/
│   └── services/
│       └── network_service.dart     # Network calls (Dio)
├── utils/
│   ├── helper/
│   │   ├── debounce.dart
│   │   └── exception_handler.dart
│   ├── theme/
│   │   ├── app_colors.dart
│   │   ├── app_theme.dart
│   │   └── styles.dart
│   ├── values/
│   │   ├── constants.dart
│   │   ├── env.dart
│   │   ├── strings.dart
│   │   └── url.dart
│   └── widgets/
│       ├── custom_app_bar.dart
│       └── error_widget.dart
├── view/
│   └── module/
│       ├── home/
│       │   └── home_view.dart
│       └── splash/
│           └── splash_view.dart
├── app.dart                         # MaterialApp and Bloc providers
└── main.dart                        # App entry point
```
