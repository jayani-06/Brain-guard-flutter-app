# BrainGuard

A Flutter app for tracking your AI and app usage, staying focused, and understanding your digital habits. Built for Android, with a web target and partial iOS scaffold.

I built this because I wanted to see how much time I was actually spending on AI tools like ChatGPT and Claude — and whether that was hurting or helping my focus. It turned into a bigger project than I expected.

---

## What it does

- **App usage tracking** — uses Android's UsageStats API via a foreground background service to automatically log time spent per app
- **Manual session logging** — on mobile (where OS sandboxing limits automatic tracking), you can log sessions manually; browser sessions can flow in automatically via a Chrome extension + cloud sync
- **AI usage goals** — set a daily limit for AI tool time and track your progress against it
- **Focus mode + Pomodoro timer** — start a timed focus block or a full Pomodoro cycle (with short/long break rotation) 
- **Weekly trends and heatmaps** — built with fl_chart; see which apps and categories are eating your time
- **Cloud sync** — Supabase backend with Last-Write-Wins conflict resolution; fully optional, app works offline by default
- **Privacy controls** — analytics and crash reporting default to off; you can export or wipe local data from settings

---

## Tech stack

| Layer | Choice |
|---|---|
| Framework | Flutter / Dart |
| State management | Provider |
| Local storage | SharedPreferences (main data), Drift ORM + SQLite (background event log) |
| Cloud backend | Supabase (Auth + Postgres realtime) |
| Observability | Firebase Crashlytics + Analytics (optional, consent-gated) |
| Background tasks | flutter_background_service + app_usage |
| ML (scaffolded) | tflite_flutter — infrastructure is in place, heuristic fallback for now |

---

## Architecture

The app follows a layered structure with clear separation between domain models, data access, application logic, and UI.

```
presentation  →  application  →  data  →  external
                             →  domain
core (shared infrastructure across all layers)
```

- `lib/features/tracking/domain/` — immutable models: `DayStats`, `AppSettings`, `PomodoroState`, `StreakData`
- `lib/features/tracking/data/` — `LocalTrackingStore` (SharedPreferences) and `SupabaseTrackingRepository`
- `lib/features/tracking/application/` — `BrainGuardController` delegates to `StatsController`, `FocusPomodoroController`, and `SyncController`
- `lib/features/analytics/` — Drift ORM schema + `AnalyticsEngine` for background event aggregation
- `lib/features/insights/` — `MLInsightsEngine` with heuristic fallback; TFLite infrastructure ready for a trained model
- `lib/core/` — `AppConfig`, `AppLogger`, `ObservabilityService`, shared utilities

---

## ML note

The TFLite integration is scaffolded — the inference engine and model-loading infrastructure exist, but the current implementation uses a rule-based heuristic (checks social app usage over the past 7 days). To enable real predictions, drop a trained `.tflite` model into `assets/` and wire it into `TFLiteInferenceEngine`. Training a model is the next thing I want to work on.

---

## Setup

**Prerequisites:** Flutter SDK ≥ 3.0.0, Android Studio

```bash
# 1. Install dependencies
flutter pub get

# 2. Generate Drift database code
dart run build_runner build --delete-conflicting-outputs

# 3. Run (offline mode works without any credentials)
flutter run
```

**To enable cloud sync**, create a `.env` file with your Supabase credentials:
```
SUPABASE_URL=your_project_url
SUPABASE_ANON_KEY=your_anon_key
```
Then pass them at build time: `flutter run --dart-define=SUPABASE_URL=... --dart-define=SUPABASE_ANON_KEY=...`

**To enable Firebase observability:**
```bash
flutterfire configure
```

**iOS:** The iOS scaffold is incomplete — only `Runner/Info.plist` is included. Regenerate it on a Mac with:
```bash
flutter create --platforms=ios .
```
Automatic usage tracking is Android-only. iOS builds will stub the UsageStats calls.

---

## Tests

```bash
flutter test
```

Covers model serialization, edge cases, Pomodoro phase transitions (including the long-break-at-4 rule), settings persistence across restarts, and provider state.

---

## Known limitations

- iOS is Android-first; full iOS tracking would require Apple Screen Time API entitlements
- ML insights are heuristic until a trained model is provided
- Browser extension (for automatic web session ingestion) is a separate repo

---

## License

MIT
