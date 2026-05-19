Here is the completely clean, enterprise-grade `README.md` without any emojis. You can copy and paste this directly into your repository:

```markdown
# BrainGuard

<div align="center">
  <h3>Enterprise-Grade Focus and Productivity Companion</h3>
  <p>Track your digital footprint, predict productivity with ML, and master your focus.</p>
</div>

---

## Overview
BrainGuard is a cross-platform productivity application designed to seamlessly track your digital habits, block distractions, and help you regain focus. Built with Flutter, it combines powerful native background tracking, on-device Machine Learning scaffolding, and cloud synchronization to provide unparalleled insights into your workflow.

## Features

- **Deep Usage Tracking:** Automatically monitors app usage using Android's native UsageStats API via a hardened foreground background service.
- **TFLite ML Insights (Scaffolding):** Contains the infrastructure for an on-device TensorFlow Lite engine to predict productivity scores. **Note:** The current implementation uses a heuristic fallback. A trained `.tflite` model must be provided by the developer and placed in the assets directory to enable true ML predictions.
- **Real-time Cloud Sync:** Supabase-powered backend with real-time browser extension telemetry ingestion and Last-Write-Wins (LWW) conflict resolution.
- **Advanced Analytics:** Built with Drift ORM for type-safe SQLite querying (used primarily for raw background event logging), featuring fl_chart data visualizations, weekly trends, and app category heatmaps.
- **Firebase Observability:** Fully integrated with Firebase Crashlytics, Analytics, and Remote Config for dynamic app categorization and production-level monitoring.
- **Privacy First:** Strict local-first architecture. Dedicated privacy settings allow for full telemetry opt-out, data export, and local database nuking.

---

## Tech Stack

- **Framework:** Flutter / Dart
- **State Management:** Provider
- **Local Database:** Drift ORM (Prepared for SQLCipher encryption) for analytics, SharedPreferences for main data layer.
- **Cloud Backend:** Supabase (Auth and Postgres real-time streams)
- **Machine Learning:** TensorFlow Lite (tflite_flutter)
- **Observability:** Firebase Core and Crashlytics
- **Background Tasks:** flutter_background_service and app_usage

---

## Setup and Installation

### Prerequisites
- Flutter SDK (>=3.0.0)
- Android Studio / Xcode
- Firebase CLI (flutterfire_cli)

### 1. Install Dependencies
```bash
flutter pub get
```

### 2. Generate Drift Database Mappings
Because BrainGuard uses Drift ORM, you must run the code generator before compiling:
```bash
dart run build_runner build --delete-conflicting-outputs
```

### 3. Firebase Configuration
To enable observability and dynamic Remote Config categorization, link the app to your Firebase project:
```bash
flutterfire configure
```

### 4. Supabase Configuration
Create a `.env` file (or manage via your secure environment variables) containing your Supabase credentials:
```
SUPABASE_URL=your_project_url
SUPABASE_ANON_KEY=your_anon_key
```

### 5. iOS Platform Scaffold
The current repository does not contain the full generated Xcode project files for iOS. To build for iOS, you must regenerate the scaffold locally on a Mac:
```bash
flutter create --platforms=ios .
```

### 6. Run the App
```bash
flutter run
```
> **Note for iOS:** Deep usage tracking is an Android-first feature. iOS builds will gracefully stub the UsageStats functionality. For full iOS tracking, Apple Screen Time API entitlements are required.

---

## Architecture Highlights

* `lib/features/analytics/`: Contains the Drift ORM definitions and dynamic categorization engine.
* `lib/features/insights/`: Houses the TensorFlow Lite infrastructure and heuristic fallback algorithms.
* `lib/features/tracking/services/`: The hardened Android background service utilizing WakeLocks and Doze-mode bypass strategies.

## License
MIT License. See LICENSE for more information.
```
