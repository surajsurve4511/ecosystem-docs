# GrowBox — Complete Project Specification for Resume

---

## 1. Project Overview

| Field | Detail |
|---|---|
| **Project Name** | GrowBox — Smart Gardening & Plant Care Companion |
| **Type** | Production-grade Cross-Platform Mobile App + Web Admin Panel |
| **Role** | Solo Full-Stack Developer (Design → Dev → DevOps → Deployment) |
| **Platforms** | Android (primary, Android 15 edge-to-edge), iOS (secondary) |
| **Current Version** | `v1.0.2+13` |
| **Codebase** | ~39,000+ lines (Flutter + SQL + Python + YAML) across 2 repositories |
| **Live Users** | **382 registered users**, 216 active gardens, 429 AI diagnoses, 263 scheduled reminders, 130 credit consumption records |
| **Package Name** | `com.growbox.app` |
| **Repositories** | GitLab (CI/CD integrated), 2 repos: Mobile App, Admin Web Panel |

---

## 2. System Architecture

```mermaid
graph TB
    subgraph "Mobile App (Flutter/Dart)"
        A[Flutter App v1.0.2] --> B[16 Service Classes]
        B --> C[21 Screen Modules]
        B --> D[Reusable Widgets]
    end

    subgraph "Backend (Supabase BaaS)"
        E[Supabase Auth] --> F[PostgreSQL DB]
        F --> G[Row Level Security]
        F --> H[Server-Side RPC Functions]
        I[Supabase Storage]
    end

    subgraph "Admin Panel (Next.js 16)"
        J[Next.js 16 + React 19] --> K[Server Actions]
        K --> F
        J --> L[Recharts Analytics]
    end

    subgraph "External APIs"
        M[Google Gemini 2.5 Flash-Lite]
        N[PlantNet API]
        O[OpenWeatherMap API]
        P[Paystack Payment Gateway]
        Q[Google AdMob]
    end

    A --> E
    A --> F
    A --> I
    A --> M
    A --> N
    A --> O
    A --> P
    A --> Q

    style A fill:#0D47A1,color:#fff
    style J fill:#1B5E20,color:#fff
    style F fill:#FF6F00,color:#fff
```

---

## 3. Tech Stack — Detailed

### 3.1 Mobile Application

| Layer | Technology | Version |
|---|---|---|
| **Framework** | Flutter | SDK ^3.10.4 |
| **Language** | Dart | 3.10+ |
| **Auth** | Supabase Auth + Google Sign-In | supabase_flutter ^2.8.0 |
| **Database** | Supabase PostgreSQL (PostgREST) | supabase_flutter ^2.8.0 |
| **AI/ML** | Google Gemini 2.5 Flash-Lite (Vision API) | REST via `http` ^1.2.0 |
| **Plant ID** | PlantNet API | REST via `http` ^1.2.0 |
| **Weather** | OpenWeatherMap API | REST via `http` ^1.2.0 |
| **Payments** | Paystack | flutter_paystack_plus ^2.5.0 |
| **Ads** | Google AdMob | google_mobile_ads ^5.3.0 |
| **Notifications** | Local Push Notifications | flutter_local_notifications ^18.0.1 |
| **Camera** | Native Camera + Image Picker | camera ^0.11.1, image_picker ^1.0.0 |
| **Location** | GPS Geolocation | geolocator ^13.0.2 |
| **Timezone** | Device Timezone Detection | flutter_timezone ^4.1.1, timezone ^0.10.0 |
| **Storage** | Shared Preferences | shared_preferences ^2.5.4 |
| **Deep Linking** | Custom URI Scheme | `io.supabase.growbox://` |
| **Typography** | Google Fonts | google_fonts ^6.3.3 |

### 3.2 Admin Web Panel

| Layer | Technology | Version |
|---|---|---|
| **Framework** | Next.js (App Router) | ^16.2.1 |
| **UI Library** | React | 19.2.3 |
| **Styling** | Tailwind CSS | v4 |
| **Charts** | Recharts | ^3.7.0 |
| **Backend Client** | Supabase SSR | @supabase/ssr ^0.8.0 |
| **Compiler** | React Compiler (Babel Plugin) | 1.0.0 |
| **TypeScript** | Full TypeScript Config | ^5 |
| **Deployment** | Vercel | vercel.json configured |

### 3.3 Backend & Infrastructure

| Component | Technology |
|---|---|
| **BaaS** | Supabase (Auth, Postgres, Storage, RPC) |
| **Database** | PostgreSQL with Row Level Security (15 tables, all RLS-enabled) |
| **Auth Providers** | Email/Password, Google OAuth (signInWithIdToken), Guest Mode |
| **Server-Side Functions** | PL/pgSQL RPC (security definer) for account deletion cascade |
| **CI/CD** | GitLab CI/CD (4-stage pipeline: Analyze → Test → Build → Deploy) |
| **App Distribution** | Fastlane → Google Play Store (Internal + Production tracks) |
| **Version Control** | Git (GitLab, branching strategy: dev/feature/master) |

---

## 4. Feature Inventory (Detailed)

### 4.1 🔐 Authentication & User Management
- **Email + Password** sign-up/sign-in with Supabase Auth
- **Google OAuth** via native `signInWithIdToken` pattern (Web Client ID + Server Client ID)
- **Guest Mode** — Apple App Store Guideline 5.1.1 compliant browse-only access
- **Custom Deep Linking** (`io.supabase.growbox://login-callback`, `io.supabase.growbox://reset-callback`) for magic links and password resets
- **Password Reset** flow with platform-aware redirect URLs
- **Full Account Deletion** — 13-step cascading delete (client-side + server-side PL/pgSQL RPC with `security definer`) destroying data across 9 tables + `auth.users`
- **Session Management** — automatic refresh, state listener for sign-in/sign-out/password-recovery events
- **State Cache Clearing** — on logout, all in-memory caches (Subscription, Credit, Config services) are explicitly reset to prevent data leaks between users

### 4.2 🌿 Plant Catalog & Garden Management
- **406-plant reference database** seeded from CSV with enriched botanical data (scientific names, growth stages, care instructions, water/fertilizer/sunlight requirements, soil types, difficulty levels)
- **5 plant categories** with display ordering
- **8 climate zones** with temperature ranges
- **14 documented plant problems** (diseases, pests, deficiencies) with symptoms, causes, treatments, and prevention
- **36 care tips** curated by category and difficulty
- **"My Garden"** — users add plants with nicknames, custom photos, garden locations, indoor/outdoor classification, growth stage tracking, health status monitoring
- **Plant search** with ILIKE pattern matching on name and scientific name
- **Soft-delete/archive** pattern for garden plants (preserves history)
- **Full CRUD** on user plants, care logs, and reminders

### 4.3 🤖 AI-Powered Plant Diagnosis
- **Dual AI Engine Architecture**:
  - **Google Gemini 2.5 Flash-Lite** — primary disease detection via Vision API with structured JSON output (health score 0–100, disease identification, confidence probability, treatment recommendations)
  - **PlantNet API** — secondary plant species identification from leaves, flowers, fruit, bark
- **In-app camera** with native camera controller for plant photo capture
- **Image-to-Base64 pipeline** for API submission
- **Diagnosis History** — full JSONB storage of AI results with user feedback loop (`was_helpful`, `user_feedback`)
- **Service selector screen** — user chooses between Gemini (health) and PlantNet (identification)
- **Rate limiting awareness** — graceful handling of 429 responses with user-friendly messaging
- **API key security** — sensitive credentials stored in Supabase `app_config` table, fetched at runtime (never bundled in APK)

### 4.4 💧 Smart Reminders & Task Management
- **Automated watering schedule** — auto-created when plants are added, interval calculated from plant's `water_requirement` (High=2d, Medium=3d, Low=7d)
- **Full reminder CRUD** — create, update, complete, delete reminders for watering, fertilizing, pruning, repotting
- **Timezone-aware scheduling** — device timezone detected via `FlutterTimezone`, all notifications scheduled as `TZDateTime`
- **4 notification channels** (Android): Watering Reminders, Streak Reminders, Weather Alerts, General
- **Exact alarm scheduling** with Android 12+ fallback to inexact mode
- **Reminder sync engine** — `syncFutureNotifications()` restores all pending alarms after app restart
- **Task views** — Today's tasks, Upcoming, Overdue, Completed history, and per-plant reminders

### 4.5 🏆 Gamification Engine
- **Watering Streak System** — consecutive-day tracking with auto-detection of streak continuation/break
- **Progressive Points Algorithm**:
  - Days 1–7: `10 + (day × 2)` points (12–24)
  - Days 8–30: `30 + (day - 7)` points (31–53)
  - Day 30+: `50 + weekly bonuses`
- **27 Badges** across 4 categories: Streak (3d, 7d, 14d, 30d, 100d), Points (100, 500, 1K, 5K), Milestone (First Seed, Plant Doctor), Collection (Cactus King)
- **Automated badge awarding** — checked after every watering action
- **Global Leaderboard** — ranked by total points, shows display name, avatar, current streak
- **User rank calculation** — count-based ranking query
- **Badge celebration notifications** — system notification on badge earned

### 4.6 🌦️ Weather Guard — Location-Based Alerts
- **OpenWeatherMap integration** — current weather + 5-day forecast
- **5 Alert Types**: Frost, Heat, Storm, Wind, Rain
- **3 Severity Levels**: Info, Warning, Critical
- **Configurable thresholds**: Frost (≤4°C warning, ≤0°C critical), Heat (≥35°C warning, ≥40°C critical), Wind (≥36 km/h warning, ≥61 km/h critical)
- **Forecast-aware alerts** — scans next 24 hours for upcoming threats
- **Gardening Conditions Assessment** — `isGoodForWatering`, `isGoodForPlanting`, `isGoodForPruning` computed from live weather
- **Actionable recommendations** — e.g., "Skip watering today — nature's got it covered! 🌧️"

### 4.7 💳 Monetization — Freemium Model
- **Tiered Subscription**: Free vs Premium
- **Paystack Payment Gateway** — live payment processing with reference tracking
- **Daily Credit System** — Free users get 3 AI scan credits/day, tracked in `user_credits` table with `UNIQUE(user_id, date)` constraint
- **Credit restoration** — mechanism for ad-watch or promotional credit top-ups
- **Google AdMob** — banner ads served to free-tier users, hidden for premium
- **Premium bypass** — unlimited credits, ad-free experience
- **Payment state persisted** — `subscription_tier`, `payment_id`, `subscription_updated_at` stored on user profile

### 4.8 📊 Admin Analytics Dashboard (Next.js)
- **Real-time KPI dashboard** with auto-refresh (30s stats, 60s charts)
- **8 live stat cards**: Total Users, Active Today, Total Plants, Care Logs Today, AI Scans Today, Avg Confidence, Avg Streak, Credits Used Today
- **9 chart/visualization types**: User Growth (line), Subscription Distribution (pie), Care Activity (bar), Diagnosis Trends (line), Top Plants (table), Top Problems (bar), Health Status (donut), Experience Levels (bar), Recent Users (table)
- **13 admin modules**: Analytics, Users, Plants, Categories, Subscriptions, Badges, Gamification, Care Tips, Growth, Notifications, Diagnosis History, Plant Problems, System Health, Settings
- **Server Actions pattern** — all data fetching via Next.js Server Actions with Supabase SSR client
- **Live indicator** — pulse animation with "LIVE" badge

---

## 5. Database Schema

### 5.1 Tables (15 tables, all RLS-enabled)

| Table | Rows | Description |
|---|---|---|
| `user_profiles` | 382 | User accounts with subscription tier, climate zone, experience level |
| `plants` | 406 | Reference plant catalog with 31 columns (botanical data, growth stages, images) |
| `user_plants` | 216 | User's garden — plants they own with health tracking |
| `diagnosis_history` | 429 | AI diagnosis results with JSONB result storage and user feedback |
| `user_reminders` | 263 | Scheduled care tasks with repeat intervals |
| `user_credits` | 130 | Daily AI scan credit tracking (FK → auth.users) |
| `care_tips` | 36 | Curated plant care articles |
| `badges` | 27 | Achievement definitions across 4 categories |
| `plant_problems` | 14 | Disease/pest reference data with treatments |
| `user_plant_care_logs` | 9 | Timestamped care action history |
| `climate_zones` | 8 | Temperature-based growing regions |
| `app_config` | 8 | Secure API key storage (fetched at runtime) |
| `categories` | 5 | Plant classification groups |
| `user_badges` | — | Junction: users ↔ earned badges |
| `user_streaks` | — | Watering streak tracking per user |

### 5.2 Key Database Design Decisions
- **Dual-ID pattern**: `user_profiles.auth_uid` (FK → `auth.users.id`) for auth, `user_profiles.id` (UUID) for all application-level FKs
- **RLS on all tables** — Supabase Row Level Security enforced
- **Soft-delete** pattern on `user_plants` (via `is_active` + `archived_at`)
- **JSONB** for flexible AI diagnosis results (`diagnosis_result`)
- **Composite unique constraint** on `user_credits(user_id, date)` for idempotent upserts
- **Cascading delete** via server-side PL/pgSQL RPC function (`security definer`)
- **Runtime config** — API keys stored in `app_config` table, not in APK bundles
- **GIN indexes** proposed for full-text search on plants and problems
- **Materialized views** proposed for aggregated plant summaries
- **Audit logging** table designed for critical operation tracking

---

## 6. CI/CD Pipeline (GitLab)

```mermaid
graph LR
    A[Commit/Push] --> B[Stage 1: Analyze]
    B --> C[Stage 2: Test]
    C --> D1[Build: Debug APK]
    C --> D2[Build: Release APK]
    C --> D3[Build: Release AAB]
    C --> D4[Build: iOS Simulator]
    D3 --> E1[Deploy: Play Store Internal]
    D3 --> E2[Deploy: Play Store Production]

    style B fill:#2196F3,color:#fff
    style C fill:#4CAF50,color:#fff
    style D2 fill:#FF9800,color:#fff
    style E2 fill:#F44336,color:#fff
```

| Stage | Jobs | Details |
|---|---|---|
| **Analyze** | `flutter analyze` | Code quality lint, no fatal warnings |
| **Test** | `flutter test --coverage` | Unit/widget tests with coverage reporting |
| **Build (Debug)** | Debug APK | Triggered on `dev` and `feature/*` branches |
| **Build (Release)** | Release APK + AAB | Triggered on `master`/`main` and tags, keystore-signed |
| **Build (iOS)** | iOS Simulator `.zip` | macOS M1 runner, CocoaPods, optional |
| **Deploy (Internal)** | Fastlane → Play Store Internal Track | Feature-flag gated (`ENABLE_PLAYSTORE_DEPLOY`), manual trigger |
| **Deploy (Production)** | Fastlane → Play Store Production Track | Feature-flag gated, manual trigger, tag-only |

- **Caching** — Flutter `.pub-cache`, `.dart_tool/`, `build/` cached by branch slug
- **Artifact retention** — Debug: 7 days, Release: 90 days
- **Env injection** — `.env` created from CI/CD variables at build time
- **Keystore management** — Base64-encoded keystore in CI variables

---

## 7. Security & Compliance

| Aspect | Implementation |
|---|---|
| **Authentication** | Supabase Auth (JWT-based), Google OAuth via ID Token |
| **Authorization** | Row Level Security (RLS) on all 15 tables |
| **API Key Security** | Sensitive keys stored in DB `app_config` table, fetched at runtime |
| **Account Deletion** | Apple Guideline 5.1.1 compliant — 13-step cascade + PL/pgSQL RPC |
| **Data Privacy** | Complete user data destruction (9 tables + auth.users) on account deletion |
| **Session Security** | State cache reset on logout to prevent cross-user data leaks |
| **Deep Link Security** | Custom URI scheme with platform-specific redirect URLs |
| **Payment Security** | Paystack handles PCI compliance; only references stored |
| **Guest Access** | Apple App Store compliant — browse without account creation |

---

## 8. Data Pipeline & Migration

- **Plant database** seeded from cleaned CSV (154KB) via Python migration scripts
- **488KB SQL migration file** for bulk data insertion
- **Python tooling**: `run_migration.py`, `cleanup_data.py` (21KB), `analyze_tables.py`, `verify_migration.py`, `add_images.py`
- **Image enrichment pipeline** — automated missing image detection and URL updates (24KB SQL update script)
- **Gamification schema** — separate SQL migration (`create_gamification_tables.sql`, 5KB)

---

## 9. Codebase Metrics

| Metric | Value |
|---|---|
| **Total Lines of Code** | ~39,000+ |
| **Flutter/Dart LOC** | ~19,500 |
| **Service Layer** | 16 service classes (~150KB) |
| **Screen Modules** | 21 screens (~450KB) |
| **Reusable Widgets** | 4 shared widget components |
| **Admin Panel Modules** | 13 route pages with Server Actions |
| **SQL Migrations** | ~530KB total |
| **Python Scripts** | 8 data pipeline scripts |
| **CI/CD Config** | 292-line multi-stage pipeline |

---

## 10. Resume-Ready Bullet Points

### Option A: Concise (2–3 bullets)

> **GrowBox — Smart Gardening Companion** | Flutter, Dart, Supabase, Next.js | *Solo Developer*
> - Engineered a production cross-platform mobile app with **382 users**, integrating **Google Gemini 2.5 Vision API** for AI plant disease diagnosis (429 diagnoses served), real-time weather-based care alerts (OpenWeatherMap), and a gamification engine with streaks, badges, and leaderboards.
> - Architected a **15-table PostgreSQL schema** with Row Level Security, built a Next.js 16 admin dashboard with 9 live analytics visualizations, and implemented a 4-stage GitLab CI/CD pipeline with Fastlane-automated Play Store deployment.
> - Integrated **Paystack payments** and a daily credit-metering system for a freemium monetization model alongside Google AdMob, achieving Apple App Store Guideline 5.1.1 compliance for guest access and account deletion.

### Option B: Detailed (4–5 bullets)

> **GrowBox — Smart Gardening & Plant Care Companion** | Flutter, Supabase, PostgreSQL, Next.js 16, Google Gemini API | *Solo Full-Stack Developer*
> - Built a **production-grade Flutter application** (v1.0.2, 39K+ LOC) serving 382 users with a 406-plant reference database, personal garden management, and AI-powered plant health diagnosis using **Google Gemini 2.5 Flash-Lite Vision API** and **PlantNet API** — delivering structured disease identification with treatment recommendations.
> - Designed and implemented a **15-table PostgreSQL schema** on Supabase with Row Level Security on all tables, a dual-ID user pattern, JSONB-based AI result storage, and a PL/pgSQL `security definer` RPC function for compliant 13-step cascading account deletion.
> - Developed a **gamification engine** featuring watering streaks with a progressive points algorithm, 27 badges across 4 achievement categories, a global leaderboard, and automated badge celebrations — driving user retention.
> - Integrated **OpenWeatherMap** for location-based frost, heat, and storm alerts with configurable severity thresholds, **Paystack** for live payment processing, **Google AdMob** for ad monetization, and a daily credit-metering system (3 free AI scans/day) implementing the freemium model.
> - Built a **Next.js 16 admin dashboard** (React 19, Recharts) with 8 live KPI stat cards, 9 chart types, and 13 management modules; deployed a **4-stage GitLab CI/CD pipeline** (Analyze → Test → Build → Deploy) with Fastlane-automated Play Store distribution and keystore-signed APK/AAB builds.

### Option C: Skills Section Keywords

```
Flutter | Dart | Supabase | PostgreSQL | Next.js 16 | React 19 | TypeScript |
Google Gemini API | REST APIs | OAuth 2.0 | Row Level Security | PL/pgSQL |
GitLab CI/CD | Fastlane | Google Play Store | Paystack | Google AdMob |
Recharts | Tailwind CSS | Deep Linking | Push Notifications | Geolocation |
Freemium Monetization | App Store Compliance | Data Migration | Python Scripting
```

---

## 11. Talking Points for Interviews

1. **"Walk me through the architecture"** → Flutter frontend → Supabase BaaS (Auth + Postgres + Storage) → External APIs (Gemini, PlantNet, OpenWeatherMap) → Next.js Admin Panel. All API keys stored server-side, RLS on every table.

2. **"Hardest technical challenge?"** → Account deletion cascade across 9 tables with dual-ID references (auth.users vs user_profiles), requiring a PL/pgSQL `security definer` function to access auth schema. Also, Android 12+ exact alarm permission fallback for notifications.

3. **"How do you handle security?"** → RLS on all 15 tables, runtime API key fetching (not bundled), session cache clearing on logout to prevent cross-user state leaks, Supabase JWT-based auth with Google OAuth via signInWithIdToken.

4. **"What about monetization?"** → Freemium with daily credit metering (3 free AI scans/day), upsert with composite unique constraint for idempotent tracking, Paystack for live payments, AdMob for non-premium users.

5. **"CI/CD?"** → 4-stage GitLab pipeline, branch-aware builds (debug for dev/feature, release for master/tags), env injection from CI variables, Fastlane for automated Play Store uploads, feature-flag gated deployment.
