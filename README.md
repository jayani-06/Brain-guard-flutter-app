#  BrainGuard — Flutter App

A pixel-retro AI usage tracker & focus app, faithfully ported from the BrainGuard Chrome extension to Flutter with Supabase cloud sync.

---

##  Features

| Feature | Description |
|---|---|
|  **Today dashboard** | Screen time + AI time with pixel progress bars |
|  **AI usage tracking** | Per-site breakdown, prompts counted, goal tracking |
|  **Streaks** | Current and best streak for staying under your goal |
|  **7-day history** | Pixel bar chart + daily breakdown |
|  **Focus mode** | 15/25/45/90 min sessions, AI-site blocking |
|  **Pomodoro timer** | Configurable work/break/long-break cycles |
|  **Settings** | Goal, nudge threshold, intensity, blocklist, custom nudges |
|  **Supabase sync** | Cloud backup, multi-device sync, auth |
|  **Offline-first** | Full local storage, sync when connected |

---

##  Design

The app faithfully replicates the extension's retro pixel aesthetic:

- **Press Start 2P** font for headers and values  
- **VT323** for body text and labels  
- **Pixelify Sans** for UI elements  
- `#F7E7D4` warm parchment background  
- `#E89651` amber accent  
- `#2A1D14` dark border with pixel drop shadows  
- Diagonal crosshatch pattern background  
- All buttons have pixel press animations  

---

##  Quick Start

### 1. Install Flutter
```bash
# Follow: https://docs.flutter.dev/get-started/install
flutter doctor  # Verify installation
```

### 2. Set up Supabase (optional — app works offline without it)

1. Create a project at [app.supabase.com](https://app.supabase.com)
2. Run this SQL in the Supabase SQL Editor:

```sql
-- Stats table
CREATE TABLE brainguard_stats (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid REFERENCES auth.users(id) ON DELETE CASCADE,
  date TEXT NOT NULL,
  total_seconds INT DEFAULT 0,
  ai_seconds INT DEFAULT 0,
  ai_prompts INT DEFAULT 0,
  per_site JSONB DEFAULT '{}',
  prompt_categories JSONB DEFAULT '{}',
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now(),
  UNIQUE(user_id, date)
);

-- Settings + streak table
CREATE TABLE brainguard_settings (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid REFERENCES auth.users(id) ON DELETE CASCADE UNIQUE,
  settings JSONB DEFAULT '{}',
  streak JSONB DEFAULT '{}',
  updated_at TIMESTAMPTZ DEFAULT now()
);

-- Enable Row Level Security
ALTER TABLE brainguard_stats ENABLE ROW LEVEL SECURITY;
ALTER TABLE brainguard_settings ENABLE ROW LEVEL SECURITY;

-- Policies: users only see their own data
CREATE POLICY "Users own their stats"
  ON brainguard_stats FOR ALL USING (auth.uid() = user_id);

CREATE POLICY "Users own their settings"
  ON brainguard_settings FOR ALL USING (auth.uid() = user_id);
```

3. Copy your credentials from **Project Settings → API** and paste into `lib/main.dart`:

```dart
await Supabase.initialize(
  url: 'https://YOUR_PROJECT_REF.supabase.co',  // ← paste here
  anonKey: 'YOUR_ANON_KEY_HERE',                // ← paste here
);
```

### 3. Run the app

```bash
cd brainguard_flutter
flutter pub get
flutter run
```

---

##  Project Structure

```
lib/
├── main.dart                   # Entry point + Supabase init
├── models/
│   └── models.dart             # DayStats, AppSettings, StreakData, etc.
├── providers/
│   └── brainguard_provider.dart # ChangeNotifier — all state + business logic
├── screens/
│   ├── home_screen.dart        # Shell with tab bar
│   ├── today_tab.dart          # Dashboard tab
│   ├── history_tab.dart        # 7-day chart + list
│   ├── focus_tab.dart          # Focus + Pomodoro
│   └── settings_screen.dart   # Settings + auth
├── services/
│   └── supabase_service.dart   # All Supabase API calls
├── theme/
│   └── app_theme.dart          # Colors, fonts, pixel box helper
├── utils/
│   └── formatters.dart         # Time formatters, date helpers
└── widgets/
    └── pixel_widgets.dart      # Reusable retro widgets
```

---

##  Key Dependencies

| Package | Purpose |
|---|---|
| `supabase_flutter` | Cloud sync + auth |
| `provider` | State management |
| `shared_preferences` | Local storage (offline-first) |
| `google_fonts` | Press Start 2P, VT323, Pixelify Sans |
| `fl_chart` | (Available for enhanced charts) |

---

##  Platforms

- Android
-  iOS  
-  macOS
-  Web (with minor adjustments)

---

##  Customization

- **AI sites list**: Edit `kAiHosts` in `lib/models/models.dart`
- **Category colors**: Edit `kCategoryMeta` in `lib/models/models.dart`
- **Theme colors**: Edit `AppColors` in `lib/theme/app_theme.dart`

---

## 🗃 Data model

All data is stored locally in `SharedPreferences` and optionally synced to Supabase:

```
stats:<YYYY-MM-DD>  →  DayStats JSON
settings            →  AppSettings JSON
streak              →  StreakData JSON
```

Cloud sync happens every minute while a session is active, and on settings save.

---

*BrainGuard Flutter v2.0 — Track your brain, not just your screen.*
