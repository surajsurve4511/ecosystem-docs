# 📄 Resume Project Details — Full Specifications

---

## Project 1: GrowBox — AI-Powered Smart Gardening Platform

### One-Liner (for Resume Header)
> **GrowBox** — A production-ready, AI-powered smart gardening companion (Flutter + Supabase + Next.js) with plant disease diagnosis, gamification, push notifications, in-app payments, and a full-featured admin dashboard.

---

### Resume Bullet Points (Pick 4–6)

- Architected and built a **cross-platform mobile app** (Flutter/Dart, 17,900+ LOC across 41 files) with **Supabase** as the serverless backend (Auth, Postgres, Edge Functions, Storage)
- Integrated **Plant.id AI API** for real-time plant disease diagnosis via camera capture, delivering treatment plans with confidence scoring
- Implemented **Google OAuth + Email/Password auth** with deep linking (`io.supabase.growbox://`), guest mode, and Apple-compliant account deletion via Supabase RPC
- Built a full **Next.js 16 admin dashboard** (13 modules, 40 source files) with Server Actions, Recharts analytics, user management, gamification controls, and system health monitoring
- Engineered a **gamification engine** with care streaks, achievement badges, tiered credits, and community challenges—driving user retention through behavioral incentives
- Set up **CI/CD pipeline** via GitLab CI with 4-stage workflow (analyze → test → build → deploy), automated APK/AAB builds, keystore management, and Play Store deployment via Fastlane
- Integrated **Paystack** payment gateway for premium subscriptions and **Google AdMob** for freemium monetization with smart ad placement
- Implemented **scheduled local push notifications** with timezone-aware reminders for watering, fertilizing, and pruning tasks using `flutter_local_notifications`

---

### Tech Stack

| Layer | Technologies |
|---|---|
| **Mobile App** | Flutter 3.x, Dart 3.10, Material Design 3 |
| **Backend** | Supabase (Auth, PostgreSQL, Edge Functions, Storage, Realtime, RLS) |
| **Admin Panel** | Next.js 16 (App Router, Server Actions), React 19, TypeScript, Tailwind CSS 4, Recharts |
| **AI/ML** | Plant.id API (disease diagnosis, species identification) |
| **Payments** | Paystack (in-app subscriptions), Google AdMob (banner ads) |
| **Auth** | Supabase Auth (Email/Password, Google OAuth, Magic Links, Deep Linking) |
| **Notifications** | flutter_local_notifications, timezone-aware scheduling |
| **Location** | Geolocator, Flutter Timezone, weather-responsive care suggestions |
| **CI/CD** | GitLab CI/CD, Fastlane (Play Store), automated APK/AAB signing |
| **Version Control** | Git, GitLab |

---

### Architecture

```
┌──────────────────────────────────────────────────────────┐
│                    GrowBox Platform                      │
├───────────────┬────────────────────┬─────────────────────┤
│  Flutter App  │  Next.js Admin     │   Supabase Cloud    │
│  (Android/iOS)│  Dashboard         │   (BaaS)            │
│               │                    │                     │
│ • 20 Screens  │ • 13 Admin Modules │ • PostgreSQL DB     │
│ • 16 Services │ • Server Actions   │ • Auth (OAuth/Email)│
│ • 4 Widgets   │ • Recharts Charts  │ • Edge Functions    │
│ • Camera/AI   │ • Real-time Data   │ • Storage (CDN)     │
│ • Paystack    │ • Gamification Mgmt│ • Row-Level Security│
│ • AdMob       │ • System Health    │ • Realtime Pub/Sub  │
└───────┬───────┴────────┬───────────┴──────────┬──────────┘
        │                │                      │
        └────────────────┴──── Supabase SDK ────┘
```

---

### Mobile App Screens (20 screens)

| Screen | Description |
|---|---|
| Splash / Onboarding | Animated welcome with feature highlights |
| Auth (Login/Signup) | Email, Google OAuth, Guest Mode, Password Reset |
| Home Dashboard | Garden stats, today's tasks, weather, care tips, RSS feed |
| My Garden | Grid/list of user's plants with health indicators |
| Plant Detail | Full plant profile with care logs, timeline, reminders |
| Add Plant | Searchable catalog, custom plant support, auto-reminders |
| Plant Diagnosis | Camera capture → AI diagnosis → treatment plan |
| AI Service Selector | Choose diagnosis provider (Plant.id) |
| In-App Camera | Native camera with overlay for plant scanning |
| Plant History | Diagnosis history with confidence scores |
| Plant Timeline | Visual care log timeline per plant |
| Task Management | Today / Upcoming / Overdue reminders with CRUD |
| Profile & Settings | Account info, experience level, notifications toggle |
| Edit Account | Update display name, avatar, garden preferences |
| Subscription | Premium tier comparison, Paystack checkout |
| Learn More | Plant care encyclopedia and detailed guides |
| Recommendation | Personalized plant suggestions |
| Set New Password | Deep-link triggered password reset form |
| Capture Plant | Photo capture flow for adding plants |

---

### Admin Dashboard Modules (13 modules)

| Module | Key Features |
|---|---|
| **Dashboard** | KPI cards, user growth charts, activity metrics |
| **Users** | User list, search, profile details, subscription status |
| **Plants** | Plant catalog CRUD (name, scientific name, category, difficulty, water/sun/soil) |
| **Categories** | Plant category management |
| **Gamification** | Streak leaderboard, challenge CRUD (streak/seasonal/special), reward points, completion tracking |
| **Badges** | Achievement badge creation and assignment |
| **Notifications** | Push notification management |
| **Subscriptions** | Plan management, subscriber analytics |
| **Care Tips** | Content management for plant care tips |
| **Plant Problems** | Disease/pest database management |
| **Diagnosis History** | AI diagnosis logs and accuracy metrics |
| **Growth Analytics** | User engagement, retention, revenue charts (Recharts) |
| **System Health** | Service status, error rates (7-day chart), incident tracker, API/AI/upload metrics |

---

### Database Schema (Supabase PostgreSQL)

| Table | Purpose |
|---|---|
| `user_profiles` | Auth-linked profiles (display_name, avatar, experience_level, subscription_tier) |
| `categories` | Plant categories with display ordering |
| `plants` | Master plant catalog (50+ fields: scientific name, difficulty, water/sun/soil, care instructions) |
| `user_plants` | User's garden (nickname, health_status, current_stage, is_indoor, garden_location) |
| `user_plant_care_logs` | Care activity history (watering, fertilizing, pruning, with amounts) |
| `diagnosis_history` | AI diagnosis results (image_urls, confidence_score, detected_problems, treatment) |
| `user_reminders` | Scheduled care tasks (repeat_interval, is_completed, notification sync) |
| `user_streaks` | Gamification streaks (current_streak, longest_streak) |
| `user_badges` | Achievement badges earned by users |
| `user_credits` | Credit system for premium features |
| `care_tips` | Admin-managed care tip content |
| `plant_problems` | Disease/pest reference database |
| `challenges` | Community challenges (type, duration, reward_points, participants, completions) |

---

### Key Engineering Challenges Solved

| Challenge | Solution |
|---|---|
| **Apple App Store Guideline 5.1.1** (Account Deletion) | Built a 13-step cascading deletion flow that cleans all user data across 10+ tables, then calls a Supabase RPC (`delete_user`) to remove from `auth.users` |
| **Cross-platform Deep Linking** | Configured custom URL scheme (`io.supabase.growbox://`) for magic links and password reset callbacks across Android and iOS |
| **State Leakage Between Users** | Implemented explicit cache clearing on logout for SubscriptionService, CreditService, and ConfigService to prevent premium status bleeding between accounts |
| **Timezone-aware Notifications** | Built notification sync engine (`syncFutureNotifications`) that reconciles database reminders with OS-level scheduled notifications after app restart |
| **Freemium Monetization** | Integrated dual revenue streams: Paystack for subscriptions + AdMob for banner ads, with service-level tier gating via `GardenLimitsService` |
| **CI/CD for Mobile** | 4-stage GitLab pipeline with Flutter Docker image, automatic keystore injection, APK/AAB artifact generation, and gated Play Store deployment via Fastlane |

---

### Quantifiable Metrics

| Metric | Value |
|---|---|
| Flutter Source Files | 41 Dart files |
| Flutter Lines of Code | 17,900+ |
| Admin Panel Source Files | 40 (JSX/TSX/JS/TS) |
| Mobile App Screens | 20 |
| Admin Dashboard Modules | 13 |
| Service Layer Classes | 16 (auth, database, AI, payments, ads, notifications, weather, etc.) |
| Database Tables | 13+ |
| CI/CD Pipeline Stages | 4 (analyze → test → build → deploy) |
| API Integrations | 5 (Supabase, Plant.id, Paystack, Google AdMob, Google OAuth) |
| Target Platforms | Android (primary), iOS (secondary) |

---
---

## Project 2: MessMaster Pro (HospitalityOS) — Full-Stack Restaurant & Mess Management SaaS

### One-Liner (for Resume Header)
> **MessMaster Pro** — An enterprise-grade, multi-tenant SaaS platform (React 19/TypeScript + Node.js/Express + PostgreSQL) for managing mess, canteen, and restaurant operations — featuring POS, KDS, QR ordering, inventory with recipe-engine auto-deduction, workforce management, and multi-branch analytics.

---

### Resume Bullet Points (Pick 4–6)

- Designed and built a **full-stack SaaS platform** with 21 frontend pages, 21 REST API modules, and a **36-table relational database** supporting multi-tenant organizations
- Engineered a **Recipe Engine** that auto-deducts ingredients from mess inventory on every POS order using `dish_ingredients` junction mapping, with full audit trail via `inventory_txns`
- Built a complete **Restaurant Mode** with table management, QR code ordering (public `/m/:messId` endpoint), Kitchen Display System (KDS) with real-time ticket queue, and order state machine with audit logs
- Implemented **multi-tenant data isolation** using JWT-scoped `org_id` filtering across all 21 API route modules, ensuring zero cross-organization data leakage
- Architected a **dual inventory system** (Central Store + per-mess local stock) with reorder threshold alerts, stock-in/out/waste transactions, and dispatch variance tracking
- Built financial modules including **auto-generated monthly invoices** with attendance-based billing, payment recording, and multi-dimensional revenue analytics
- Developed an **order state machine** with `order_status_log` audit table, Supabase Realtime publishing, and role-based transition controls (staff/kitchen/system/customer)
- Implemented **Supabase RLS policies** for restaurant tables, enabling secure customer-facing QR ordering without exposing internal business data

---

### Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19, TypeScript, Vite 7, Tailwind CSS 4, Zustand (state), React Router v7, TanStack React Query |
| **Backend** | Node.js, Express 4, PostgreSQL (pg driver), JWT (jsonwebtoken), bcrypt.js, multer, Pino (logging), PDFKit |
| **Database** | PostgreSQL 18 (local) / Supabase PostgreSQL (production), 36 tables, uuid-ossp + pgcrypto |
| **Real-time** | Supabase Realtime (order status, KDS tickets) |
| **Security** | JWT auth (7-day expiry), bcrypt (12 rounds), RLS policies, express-rate-limit |
| **Deployment** | Vercel (frontend), Standalone Node.js (API) |
| **Icons/UI** | Lucide React, react-hot-toast, date-fns |

---

### Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                       MessMaster Pro Platform                       │
├──────────────────┬──────────────────────┬───────────────────────────┤
│  React Frontend  │  Express REST API    │  PostgreSQL Database      │
│  (Vite 7 + TS)   │  (Node.js)           │  (36 Tables)              │
│                  │                      │                           │
│ MESS MODE        │ 21 API Route Modules │ • Organizations           │
│ • Dashboard      │ • /api/auth          │ • Profiles + Roles        │
│ • Menu Planner   │ • /api/dishes        │ • Messes + Workers        │
│ • Dish Library   │ • /api/menu          │ • Dishes + Ingredients    │
│ • Inventory      │ • /api/inventory     │ • Menu Weeks + Slots      │
│ • Subscribers    │ • /api/subscribers   │ • Subscribers + Plans     │
│ • Workers/Payroll│ • /api/workers       │ • Invoices + Payments     │
│ • Task Board     │ • /api/tasks         │ • POS Orders + Items      │
│ • POS System     │ • /api/pos           │ • Inventory + Txn Log     │
│ • KDS            │ • /api/kds           │ • Tasks + Comments        │
│ • Finance        │ • /api/billing       │ • Dispatch + Variances    │
│ • Analytics      │ • /api/analytics     │ • Audit Logs              │
│ • Transport      │ • /api/transport     │ • Notifications           │
│ • Global HQ      │ • /api/global        │                           │
│                  │                      │                           │
│ RESTAURANT MODE  │ Restaurant Routes    │ Restaurant Tables         │
│ • Orders         │ • /api/hotel/        │ • restaurant_orders       │
│ • Tables/QR      │ • /api/hotel/publicQR│ • restaurant_order_items  │
│ • KDS            │                      │ • restaurant_tables       │
│ • Customers      │ 13 Migration Files   │ • table_sessions          │
│ • Reservations   │                      │ • order_status_log        │
│ • Finance        │                      │ • dish_variants           │
│ • Expenses       │                      │ • modifier_groups         │
│ • Audit Logs     │                      │                           │
│                  │                      │                           │
│ PUBLIC QR MENU   │ Public Endpoints     │                           │
│ • /m/:messId     │ • /api/public        │                           │
│ • Customer Order │ • No auth required   │                           │
└──────────────────┴──────────────────────┴───────────────────────────┘
```

---

### Feature Modules (31 frontend pages)

#### Mess Management Mode (21 pages)

| Page | Description |
|---|---|
| Dashboard | Real-time greeting, live meal banner, KPI cards, quick actions |
| Messes | Multi-branch CRUD with capacity, address, timezone |
| Menu Planner | 7-day × 4-meal weekly grid, draft/publish workflow |
| Dish Library | Full CRUD with image upload, recipe engine, cost estimation |
| Ingredients | Master catalog with category and central/local classification |
| Inventory (Central) | Org-level bulk stock with reorder thresholds |
| Inventory (Mess) | Per-mess local stock tracking |
| Subscribers | Registration, plan management, lifecycle (active→paused→cancelled→expired) |
| Attendance | Subscriber check-in (per-meal) + worker attendance (check-in/out) |
| Workers | Registration, shift scheduling, salary configuration |
| Task Board | Kanban-style with priority, assignment, comments, linked entities |
| My Tasks | Individual task view |
| POS | Walk-in order builder with recipe-engine inventory deduction |
| KDS | Real-time kitchen ticket display (preparing→ready→completed) |
| Running Tabs | Room service / table-based tab tracking |
| Finance | Invoice generation, payment recording, summary stats |
| Transport | Dispatch orders with multi-stop routing and variance tracking |
| Analytics | Revenue, attendance, inventory usage charts |
| Global HQ | Multi-branch overview for admins/owners |
| Settings | Profile, password, account deletion, org config |
| Public QR Menu | Customer-facing menu at `/m/:messId` |

#### Restaurant Mode (10 pages)

| Page | Description |
|---|---|
| Restaurant Dashboard | Restaurant-specific KPIs and order flow |
| Orders | Full order management with state machine transitions |
| Tables | Table layout management with QR code generation |
| KDS (Restaurant) | Kitchen display with KOT (Kitchen Order Ticket) system |
| Customers | Customer database with order history |
| Reservations | Table reservation management |
| Finance | Restaurant revenue and payment tracking |
| Expenses | Expense tracking and categorization |
| Audit Log | Order status transition history |
| Login | Restaurant-specific authentication |

#### Customer-Facing (1 page)

| Page | Description |
|---|---|
| QR Menu | Public ordering page for customers scanning table QR codes |

---

### Database Architecture (36+ Tables)

```
organizations ─── profiles ─── roles ─── user_mess_roles
      │                │
      ├── messes ──────┼── workers ── worker_attendance ── worker_salary_records
      │                │
      ├── dishes ──────┼── dish_ingredients ── ingredients
      │                │    ├── dish_variants
      │                │    └── modifier_groups
      ├── menu_weeks ──┤── menu_slots
      │                │
      ├── subscription_plans ── subscribers ── subscriber_attendance
      │                                  │
      │                                  ├── invoices ── payments
      │                                  └── subscriber_feedback
      │
      ├── central_store ── inventory_txns
      ├── mess_inventory
      │
      ├── suppliers ── central_purchase_orders
      │             └── local_purchase_requests
      │
      ├── dispatch_orders ── dispatch_stops ── dispatch_variances
      │
      ├── pos_orders ── pos_order_items
      │
      ├── restaurant_orders ── restaurant_order_items ── order_status_log
      ├── restaurant_tables ── table_sessions
      │
      ├── tasks ── task_comments ── task_credits
      ├── inspection_visits
      ├── notifications
      └── audit_logs
```

**Key Design Decisions:**
- UUID primary keys (uuid-ossp + pgcrypto)
- Cascading deletes for referential integrity
- JSONB columns for flexible nested data (dish arrays, permissions, order items)
- 12 performance indexes on high-query columns
- Timestamptz for timezone-aware timestamps
- Supabase Realtime enabled on order tables
- RLS policies for customer-facing endpoints

---

### API Architecture (21+ Route Modules)

| Route | Auth | Description |
|---|---|---|
| `/api/auth` | ❌ | Register, login, profile, password, account deletion |
| `/api/public` | ❌ | QR menu for customers |
| `/api/hotel/publicQR` | ❌ | Restaurant QR ordering |
| `/api/dashboard` | ✅ | Dashboard statistics |
| `/api/messes` | ✅ | Mess CRUD |
| `/api/dishes` | ✅ | Dish library with variants and modifiers |
| `/api/ingredients` | ✅ | Ingredient catalog |
| `/api/menu` | ✅ | Menu week/slot management |
| `/api/tasks` | ✅ | Task board + comments |
| `/api/workers` | ✅ | Workforce management + salary records |
| `/api/upload` | ✅ | Image uploads (multer) |
| `/api/inventory` | ✅ | Central + mess inventory |
| `/api/suppliers` | ✅ | Supplier management |
| `/api/subscribers` | ✅ | Subscriber CRUD + plans |
| `/api/attendance` | ✅ | Subscriber + worker attendance |
| `/api/billing` | ✅ | Invoices + payments |
| `/api/analytics` | ✅ | Revenue, attendance, inventory analytics |
| `/api/pos` | ✅ | Point of sale with recipe engine |
| `/api/kds` | ✅ | Kitchen display system |
| `/api/tabs` | ✅ | Running tabs |
| `/api/global` | ✅ | Global HQ analytics |
| `/api/transport` | ✅ | Dispatch & logistics |
| `/api/hotel/restaurant` | ✅ | Restaurant mode (40KB route file) |

---

### Key Engineering Challenges Solved

| Challenge | Solution |
|---|---|
| **Automated Inventory Deduction (Recipe Engine)** | On every POS order, the system looks up `dish_ingredients`, calculates `qty_per_portion × order_qty`, updates `mess_inventory`, and logs each transaction in `inventory_txns` for a complete audit trail |
| **Multi-Tenant Data Isolation** | Every API query is scoped by `org_id` extracted from JWT. All 21 route modules enforce organization-level filtering |
| **Account Deletion Cascade** | Transactional deletion using `BEGIN/COMMIT/ROLLBACK` across 36 tables. Org owners trigger full cascade. Demo account protected |
| **Order State Machine** | Built `order_status_log` audit table with from/to status, change source (staff/kitchen/system/customer), reason tracking, and Supabase Realtime publishing |
| **QR Code Customer Ordering** | Public endpoints serve menu data without auth. Customer-side QR pages submit orders via unauthenticated API with RLS policies protecting business data |
| **Dual Inventory System** | Central Store (org-level bulk) + Mess Inventory (per-location) with dispatch variance tracking for supply chain visibility |
| **Database Connection Robustness** | Smart `createPoolConfig()` with graceful fallback chain: `DATABASE_URL` → `PGPASSWORD` → `DB_PASSWORD`, with SSL auto-detection |

---

### Quantifiable Metrics

| Metric | Value |
|---|---|
| Frontend Pages | 31 (21 mess + 10 restaurant + 1 customer QR) |
| API Route Modules | 21+ |
| Database Tables | 36+ |
| Migration Files | 13 |
| Server Routes Total Size | 240KB+ of backend logic |
| Frontend Total Size | 600KB+ of component logic |
| TypeScript Types | 18+ |
| Performance Indexes | 12 |
| Design Tokens (CSS) | 60+ |
| Supported Payment Methods | 3 (Cash, UPI, Card) |
| Attendance Modes | 2 (Subscriber per-meal, Worker daily check-in/out) |

---
---

## How to Present on Resume

### Format Option A: Concise (2–3 lines each)

```
GrowBox — AI-Powered Smart Gardening Platform              Jan 2026 – Present
Flutter · Supabase · Next.js · Plant.id AI · Paystack · GitLab CI/CD
• Built cross-platform mobile app (17,900+ LOC) with AI plant diagnosis, gamification engine,
  in-app payments, and push notifications; plus a 13-module Next.js admin dashboard
• Engineered CI/CD pipeline with GitLab CI + Fastlane for automated Play Store deployment

MessMaster Pro (HospitalityOS) — Restaurant & Mess SaaS    Jan 2026 – Present
React 19 · TypeScript · Node.js · Express · PostgreSQL · Supabase Realtime
• Architected multi-tenant SaaS with 31 pages, 21 API modules, 36-table database;
  includes POS with recipe-engine auto-deduction, KDS, QR ordering, and workforce payroll
• Designed order state machine with audit logging and Supabase Realtime for live KDS updates
```

### Format Option B: Detailed (4–6 bullets each)

```
GrowBox — AI-Powered Smart Gardening Platform              Jan 2026 – Present
Solo Developer | Flutter · Dart · Supabase · Next.js · TypeScript · Tailwind CSS

• Architected a cross-platform mobile app (Flutter, 17,900+ LOC) with Supabase BaaS
  (Auth, PostgreSQL, Edge Functions, Storage, RLS) serving as the complete serverless backend
• Integrated Plant.id AI for real-time plant disease diagnosis via in-app camera, delivering
  treatment plans with confidence scoring and diagnosis history tracking
• Built 13-module admin dashboard (Next.js 16, Server Actions, Recharts) for user management,
  gamification controls, plant catalog CRUD, analytics, and system health monitoring
• Implemented gamification engine (streaks, badges, credits, community challenges) to drive
  user retention; integrated Paystack payments and Google AdMob for dual-revenue monetization
• Configured CI/CD (GitLab CI, 4-stage pipeline, Fastlane) with automated APK/AAB builds,
  keystore management, and gated Google Play Store deployment

MessMaster Pro — Enterprise Hospitality Management SaaS    Jan 2026 – Present
Solo Developer | React 19 · TypeScript · Node.js · Express · PostgreSQL · Supabase

• Designed and built a full-stack multi-tenant SaaS platform with 31 frontend pages,
  21 REST API route modules, and a 36-table PostgreSQL schema with UUID PKs and cascading FK
• Engineered a Recipe Engine that auto-deducts ingredients from inventory on every POS order,
  with full audit trail via inventory_txns and reorder-threshold alerting
• Built Restaurant Mode with table management, QR-code customer ordering (public endpoints +
  RLS), Kitchen Display System (real-time ticket queue), and order state machine with audit log
• Implemented multi-tenant isolation (JWT org_id scoping), dual inventory system (Central Store
  + per-mess stock), dispatch logistics with variance tracking, and automated monthly invoicing
• Developed workforce module with shift scheduling, daily attendance tracking, and
  auto-calculated payroll with payment recording
```

---

> [!TIP]
> **For maximum impact**, lead with the **quantifiable metrics** (17,900+ LOC, 36 tables, 21 API modules, etc.) and **unique engineering challenges** (Recipe Engine, AI diagnosis, order state machine). These are the details that stand out to recruiters and hiring managers.
