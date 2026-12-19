# Onepoint-app-showcase
A brief showcase of a casual game app on Google Play
<div align="center">

<img src="assets/feature%20graphic.png" alt="1Point Banner" width="100%" />

# 1Point — Cross-Platform Precision Arcade Game

A shipped, full-stack precision-timing arcade game built with **Flutter**, **Firebase (Realtime Database, Cloud Functions Gen 2, Auth, Hosting, FCM, Crashlytics)**, and multi-platform monetization—live on **Google Play**, **Apple App Store**, and **Windows (MSIX)**.

[![Dart](https://img.shields.io/badge/Dart-%5E3.8.1-0175C2?style=flat-square&logo=dart&logoColor=white)](pubspec.yaml)
[![Flutter](https://img.shields.io/badge/Flutter-Cross--Platform-02569B?style=flat-square&logo=flutter&logoColor=white)](pubspec.yaml)
[![Firebase Functions](https://img.shields.io/badge/Cloud%20Functions%20Gen%202-Node.js%2022-FFCA28?style=flat-square&logo=firebase&logoColor=black)](functions/package.json)
[![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20iOS%20%7C%20Windows%20%7C%20Web-00E5FF?style=flat-square)](#tech-stack)
[![Localization](https://img.shields.io/badge/Localization-6%20Languages-FFB300?style=flat-square)](assets/lang)

[![Google Play](https://img.shields.io/badge/Google%20Play-Download-34A853?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.ftvmzc.onepoint)
[![App Store](https://img.shields.io/badge/Apple%20App%20Store-Download-0D96F6?style=for-the-badge&logo=app-store&logoColor=white)]()
coming soon
</div>

---

## Project Overview & Production Scope

**1Point** challenges players to stop a climbing score bar at **exactly `1.00`** across escalating single-player rulesets, real-time party rooms, and asynchronous head-to-head battles. Beyond the core arcade loop, this repository houses the complete production ecosystem: a multi-platform Flutter client, a server-authoritative Firebase backend, automated receipt verification across three payment providers, and a companion web suite for deep linking, LiveOps administration, live event scoreboards, and OBS broadcast overlays.

| Dimension | Production Scope |
| :--- | :--- |
| **Release Version** | `3.0.10+41` (`com.ftvmzc.onepoint`) |
| **Client Codebase** | 79 Dart modules in [`lib/`](lib) targeting Android (`minSdk 26`, `targetSdk 36`, `googlePlay` flavor), iOS, Windows Desktop (MSIX + `window_manager`), and Web |
| **Serverless Backend** | 74 exported Firebase Cloud Functions (Gen 2, Node.js 22) in [`functions/index.js`](functions/index.js) backed by [`database.rules.json`](database.rules.json) and [`storage.rules`](storage.rules) |
| **Companion Web Suite** | Firebase Hosting site in [`public/`](public) serving the Deep-Link Landing Router, Admin & Event Dashboards, Live Scoreboard, OBS Overlay, and Community Voting |
| **Internationalization** | 6 locales (`en`, `th`, `ja`, `es`, `pt`, `tr`) in [`assets/lang/`](assets/lang) |
| **Automated Tests** | 14 Flutter unit and widget test suites in [`test/`](test) |

---

## System Architecture

```mermaid
flowchart TB
  subgraph Client["Multi-Platform Client (lib/)"]
    C1["Flutter UI & Precision Game Loop"]
    C2["Flame Particles & Audio Engine"]
    C3["GameState (ValueNotifiers & Offline Grace Guard)"]
    C4["PopupQueueService (FIFO Coordinator)"]
    C5["StartupLoaderService & DeepLinkParser"]
    C6["IAPService & BattleService"]
  end

  subgraph Web["Companion Web Suite (public/ via Firebase Hosting)"]
    W1["Deep-Link Landing Router (/)"]
    W2["Admin & LiveOps Dashboards (/admin, /Eventdashboard)"]
    W3["Live Scoreboard (/scoreboard) & OBS Overlay (/overlay)"]
    W4["Community Voting Portal (/vote)"]
  end

  subgraph Backend["Firebase Serverless Backend"]
    B1["Firebase Auth (Google, Facebook, WebView, Custom Token)"]
    B2["Realtime Database (asia-southeast1 + Security Rules)"]
    B3["Cloud Functions Gen 2 (74 Functions in functions/index.js)"]
    B4["FCM Push Notifications & Crashlytics"]
  end

  subgraph External["External Platform Services"]
    E1["Google Play Billing & Play Games Services v2"]
    E2["Apple App Store IAP & Game Center"]
    E3["Stripe Checkout & Webhooks"]
    E4["Google Mobile Ads (AdMob)"]
  end

  Client --> B1
  Client --> B2
  Client --> B3
  Client --> B4
  Web --> B1
  Web --> B2
  Web --> B3
  Client --> E1
  Client --> E2
  Client --> E4
  B3 --> E1
  B3 --> E2
  B3 --> E3
```

---

## Key Engineering Highlights

### 1. Server-Authoritative Economy & Anti-Tamper Security
* **Strict RTDB Write Guards ([`database.rules.json`](database.rules.json)):** Client writes are explicitly blocked (`.write: false` or `.validate: false`) on leaderboards, battle points, win streaks, referral codes, friend graphs, and special-offer cooldown timestamps (`startedAt`, `expiresAt`, `cooldownUntil`). All economy mutations run through Cloud Functions (`submitScore`, `useLife`, `checkAndRefillLives`, `evaluateSpecialOffer`, `claimStepUpFreeTier`, etc.).
* **Hybrid Offline Entitlement Guard ([`lib/game_state.dart`](lib/game_state.dart)):** All-Access VIP entitlements support up to a 7-day offline grace window (`maxOfflineGracePeriodMs`) paired with monotonic clock-tamper detection (`_lastServerSyncTime`, `_lastKnownTime`, `_isClockTampered`).
* **Scalable Read Indexing:** Public player discovery is separated from private user nodes via `public_profiles` (indexed on `name`, `nameLower`, `lastNameLower`, `status`, `lastActive`) with sharded counters (`public_profiles_count_shards`).

### 2. Centralized FIFO Popup & Interruption Orchestrator
* **Zero-Overlap Modal Coordination ([`lib/services/popup_queue_service.dart`](lib/services/popup_queue_service.dart)):** Startup announcements, update prompts, flash sales, step-up offers, daily check-ins, and reward dialogs are serialized through a deduplicated async FIFO queue rather than ad-hoc timers.
* **Gameplay Protection & FIAM Suppression:** Evaluates `GameState.instance.isGameInProgress` and active route state before displaying queued dialogs, and dynamically toggles `FirebaseInAppMessaging.instance.setMessagesSuppressed(...)` so external campaigns never interrupt a live precision attempt.

### 3. Multi-Platform Monetization & Idempotent Receipt Verification
* **Unified Storefront ([`lib/iap_service.dart`](lib/iap_service.dart)):** Supports consumables (lives, mode tickets, votes), permanent mode unlocks, time-limited promo bundles, and recurring subscriptions across Google Play Billing, Apple App Store, and Stripe Checkout.
* **Server-Side Verification & Webhooks ([`functions/index.js`](functions/index.js)):** Purchases are verified and granted idempotently via `verifyAndDeliverPurchase` and `verifyGooglePlayPurchase`, with lifecycle synchronization through `googlePlayWebhook`, `appleAppStoreWebhook`, and `stripeWebhook`.

### 4. Real-Time & Asynchronous Multiplayer + Deep Linking
* **Multiple Competitive Formats:**
  * **Live Party Rooms ([`lib/services/battle_service.dart`](lib/services/battle_service.dart), [`lib/party_room_screen.dart`](lib/party_room_screen.dart)):** Synchronized multi-player rooms settled server-side via `settlePartyRoomResult` and `onPartyRoomUpdated`.
  * **Async Battles & Quick Match:** Shareable match challenges (`matches`, `onMatchCompleted`) with automated expiry reminders (`battleExpiryReminder`) and ticket refunds (`checkAndRefundExpiredMatches`).
* **Deep-Link & QR Routing ([`lib/services/deep_link_parser.dart`](lib/services/deep_link_parser.dart)):** Pure, unit-tested parser handling custom URI schemes (`onepoint://app/battle`, `onepoint://app/invite`, `onepoint://app/store`) and HTTPS links alongside in-app QR generation and scanning (`qr_flutter`, `mobile_scanner`).

### 5. Cross-Platform Desktop & Mobile Adaptation
* **Windows Desktop Support ([`lib/main.dart`](lib/main.dart), [`pubspec.yaml`](pubspec.yaml)):** Packaged for Microsoft Store distribution via `msix`, using `window_manager` for configurable aspect ratios (default `9:16`), `desktop_webview_auth` for OAuth flows, and Firebase REST API fallbacks where mobile-only plugins are absent.
* **Deterministic Startup Pipeline ([`lib/services/startup_loader_service.dart`](lib/services/startup_loader_service.dart)):** Preloads visual and audio assets while synchronizing auth state, player data, and LiveOps events with real-time progress reporting.

### 6. Production Maintenance & SDK Migration Readiness
* **Google Play Console Compliance Case Study ([`docs/play_console_sdk_migration_case_study.md`](docs/play_console_sdk_migration_case_study.md)):** Documents release-artifact dependency auditing (`dependencies.pb` inspection) verifying that the production Android build bundles Play Games Services v2 (`com.google.android.gms:play-services-games-v2:21.0.0`) with zero legacy v1 artifacts, plus a 7-step Playbook for handling Play Console SDK deprecation notices.

---

## Game Modes & LiveOps Features

| Feature / Mode | Description | Key Modules |
| :--- | :--- | :--- |
| **Endless Mode** | Stop the climbing bar at `1.00` to score; overshooting costs a life. At score >= 20, random lightning blackouts obscure the screen to test muscle memory. | [`lib/endlessmode.dart`](lib/endlessmode.dart) |
| **Challenge Mode** | Bar speed increases after every `1.00` hit; any early or late stop triggers an immediate Game Over. | [`lib/challengemode.dart`](lib/challengemode.dart) |
| **Blind Mode** | Full-screen blackout during the attempt—rely purely on internal rhythm and timing to stop at `1.00`. | [`lib/blindmode.dart`](lib/blindmode.dart) |
| **Practice Mode** | Free-play calibration arena for dialing in timing without consuming lives or tickets. | [`lib/practice_mode.dart`](lib/practice_mode.dart) |
| **Battle & Party Modes** | Quick Match, Async 1v1/Group Battles, Live Party Rooms, Local Pass-and-Play, plus Battle Shop cosmetics and sharable Winner Certificates. | [`lib/multiplayer_lobby.dart`](lib/multiplayer_lobby.dart), [`lib/quick_match_screen.dart`](lib/quick_match_screen.dart), [`lib/battle_shop_screen.dart`](lib/battle_shop_screen.dart) |
| **LiveOps & Retention** | 1Point Event challenges, Standard & Premium Rewards Wheel, 7-day Daily Check-In streak, Invite/Referral milestones, Friends & Nudges, Live Ticker Marquee, and Community Voting. | [`lib/rewards_wheel.dart`](lib/rewards_wheel.dart), [`lib/screens/step_up_offer_screen.dart`](lib/screens/step_up_offer_screen.dart), [`lib/services/invite_event_service.dart`](lib/services/invite_event_service.dart) |

---

## Tech Stack

| Layer | Technologies & Packages |
| :--- | :--- |
| **Frontend & Game UI** | Flutter, Dart (`^3.8.1`), Flame (`flame`, `flame_audio`), `audioplayers`, `showcaseview`, `webview_flutter` |
| **State & Architecture** | Singleton `ValueNotifier` reactive state (`GameState`), `SharedPreferences`, `app_links`, `window_manager`, `intl` (6 locales) |
| **Backend & Database** | Firebase Auth, Firebase Realtime Database (`asia-southeast1`), Cloud Functions for Firebase Gen 2 (Node.js 22), Firebase Hosting, FCM, Crashlytics, In-App Messaging |
| **Monetization & Platform SDKs** | `in_app_purchase` / `in_app_purchase_android`, `stripe` (Node.js SDK + Checkout/Webhooks), `googleapis` (Play Developer API), `google_mobile_ads`, `games_services` (Play Games v2 & Game Center) |
| **Companion Web Platform** | Static HTML/JS/CSS portals hosted on Firebase Hosting (`index.html`, `admin.html`, `Eventdashboard.html`, `scoreboard.html`, `overlay.html`, `vote.html`) |
| **Testing & Quality** | `flutter_test` (14 unit & widget suites), `flutter_lints`, ESLint (`eslint-config-google`) |

---

## Repository Structure

```text
onepoint/
├── lib/                        # Flutter application source (79 Dart files)
│   ├── main.dart               # App entry point, platform init, auth & deep-link routing
│   ├── game_state.dart         # Centralized ValueNotifier state & offline grace guard
│   ├── iap_service.dart        # Cross-platform IAP & subscription orchestration
│   ├── endlessmode.dart        # Endless, Challenge, Blind, Practice & Multiplayer screens
│   ├── dialogs/                # Invite, Event rules/rewards & Special Offer dialogs
│   ├── screens/                # Splash, Maintenance, Event Game, Step-Up Offer & Debug
│   ├── services/               # PopupQueue, Battle, StartupLoader, DeepLinkParser, BGM, Update
│   └── widgets/                # Reusable HUD widgets, Floating Badges, Marquee, Cosmetics
├── functions/                  # Firebase Cloud Functions Gen 2 (Node.js 22)
│   ├── index.js                # 74 callable, trigger, webhook & scheduled functions
│   ├── package.json            # Backend dependencies (firebase-admin, stripe, googleapis)
│   └── .env.example            # Template for Stripe sandbox/production secrets
├── public/                     # Firebase Hosting web suite
│   ├── index.html              # Store landing & deep-link redirector
│   ├── admin.html              # General Admin Dashboard
│   ├── Eventdashboard.html     # LiveOps & Event Management Dashboard
│   ├── scoreboard.html         # Live Tournament Scoreboard
│   ├── overlay.html            # OBS Broadcast Overlay
│   └── vote.html               # Community Voting Portal
├── assets/lang/                # Multi-language JSON translations (en, th, ja, es, pt, tr)
├── test/                       # 14 Flutter unit & widget test suites
├── docs/                       # Engineering case studies (Play Games v2 migration)
├── database.rules.json         # Firebase Realtime Database security rules & indexes
├── storage.rules               # Firebase Storage security rules
├── firebase.json               # Firebase Hosting rewrites, RTDB, Storage & Functions config
└── pubspec.yaml                # Flutter dependencies, assets, fonts & MSIX config
```

---

## Getting Started & Local Development

### Prerequisites
* **Flutter SDK** compatible with Dart `^3.8.1`
* **Node.js 22** & **npm** (for Cloud Functions)
* **Firebase CLI** (`npm install -g firebase-tools`)

### 1. Clone & Install Dependencies

```bash
git clone https://github.com/fourtytv446/onepoint.git
cd onepoint
flutter pub get
```

### 2. Configure Firebase & Environment Variables
1. Connect your own Firebase project (or emulator suite) using `flutterfire configure` to regenerate `lib/firebase_options.dart`, `android/app/google-services.json`, and iOS `GoogleService-Info.plist`.
2. Set up Cloud Functions environment secrets from the example template:

```bash
cd functions
cp .env.example .env
# Edit functions/.env with your Stripe test keys (STRIPE_SECRET_KEY, STRIPE_WEBHOOK_SECRET)
npm install
```

### 3. Run the Client App

```bash
# Android (uses the googlePlay product flavor defined in android/app/build.gradle.kts)
flutter run --flavor googlePlay

# Windows Desktop
flutter run -d windows

# Web
flutter run -d chrome
```

### 4. Run Firebase Emulators & Tests

```bash
# Start local Cloud Functions emulator
cd functions
npm run serve

# Run all Flutter unit and widget tests (from repo root)
flutter test

# Run static analysis and backend linter
flutter analyze
cd functions && npm run lint
```

---

## Author & Links

* **Developer:** [@fourtytv446](https://github.com/fourtytv446)
* **Google Play:** [1Point on Google Play](https://play.google.com/store/apps/details?id=com.ftvmzc.onepoint)
* **App Store:** [coming soon!]
