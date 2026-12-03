# 4 Kasım

**A private shared space for couples, friends, and groups — built natively for iPhone and iPad.**

**4 Kasım** is a free, Turkish-language iOS & iPadOS app (18+) designed around low-pressure daily connection, tabletop and card games, shared study sessions, and collaborative group tools. Rather than measuring relationships or tracking activity, it focuses on lighthearted conversation starters, server-protected mutual reveals, and tactile native interactions guided by **Gece**, the app's custom-drawn moon mascot.

<!-- [![Download on the App Store](https://img.shields.io/badge/App_Store-Coming_Soon-000000?style=for-the-badge&logo=apple&logoColor=white)](#status) -->

---

## Features

The app adapts dynamically between **paired mode** (unlocking the dedicated **Biz** tab alongside **Bugün**, **Oyunlar**, **Sosyal**, and **Ayarlar**) and **friends/groups mode**.

### Daily Rituals & Shared Space (`Bugün` & `Biz`)
- **Daily Question (*Günün sorusu*) — Answer-to-Unlock:** A daily lighthearted prompt shared between partners. Your partner's response remains locked on the server until you submit yours, preventing peeking at the database and API layers.
- **How Well Do You Know Me? (*Onu ne kadar tanıyorsun?*):** Self-answer and guessing sets across couples and friend rooms, with sequential set unlocking and answer-to-unlock protection.
- **Daily Photo & Shared Album (*Günün fotoğrafı* & *Fotoğraflarımız*):** Custom in-app 3:4 camera (preserving mirrored front-camera framing) with Polaroid-style cards, multi-recipient sharing across partner, friends, and groups, and a chronological shared gallery.
- **Shared Music (*Şarkılarımız*):** Collaborative playlist powered by **iTunes Search** and on-device **ShazamKit** microphone song recognition.
- **Watch Together (*Birlikte izle*):** Shared watchlist with platform search links and a synchronized 10-second start countdown via **Live Activities**.
- **Heartbeat (*Kalp atışı*):** Record a tactile tap rhythm or camera pulse and send it as animated beat beads.
- **Our Map (*Haritamız*):** Opt-in coarse location sharing (coordinates rounded to two decimal places, ~1 km precision; no background tracking) showing approximate distance between partners.
- **Streaks & Mascot Wardrobe (*Seriler* & *Dolap*):** Daily question, photo, and study streaks alongside shared friend/group streaks (*Birlikte gün*) with streak freezes and milestones. Completing streaks unlocks outfits and accessories for **Gece**, rendered natively with custom vector drawing.

### Games (`Oyunlar`)
Organized into three distinct venues:
- **Kahvehane (2–4 Player Online & Bot Matches):**
  - **Pişti** (classic Turkish card game)
  - **Eşli 101** (2v2 partnered Okey 101 with Gece and friend bots or real players)
  - **Tavla** (Backgammon with server-rolled dice and 3-tier AI bots)
  - **Boks** (simultaneous blind-move turn-based boxing)
- **Metro (Offline Single-Player):**
  - **Sudoku**, **Mayın** (Minesweeper), **Solitaire** (Klondike), **2048** (*Birleştir*), and **Blok** (block puzzle) — all playable offline with local persistence.
- **Ateş başı (In-Person Group Party Games):**
  - **Imposter** and **Vampir Köylü** (Mafia / Werewolf) — per-player server-filtered roles, clues, and voting over shared rooms without strict timers.

### Friends, Groups & Social Tools (`Sosyal`)
- **Friends & Group Rooms:** QR/code invitations, persistent groups, and group-less ad-hoc *circle* rooms created on the fly for any selected friends.
- **Study Together (*Ders*):** 25-minute focus ring timer and stopwatch with live study circles showing active friends/groups, optional Screen Time app locking, and Lock Screen / Dynamic Island Live Activities.
- **What Should We Do? (*Ne yapsak?*):** Tinder-style swipeable deck for food ideas and curated Istanbul/Ankara venues with anonymous match reveals.
- **Group Decision & Utility Tools:** Polls (*Sandık*), minimal-transfer expense splitting (*Fiş*), tabletop Decision Wheel / Dice / Coin Flip / Team Splitter, shared Quizzes, lighthearted Coffee Fortune (*Kahve falı*), and an opt-in anonymous **Nearby** (*Yakındakiler*) BLE counter that counts nearby app users without sharing identity or location.

### System Integrations (`WidgetKit`, `ActivityKit`, `AppIntents`)
- **Home Screen & Lock Screen Widgets:** Daily Question note, Streak path, Photo tape, Calendar leaf, and Study timer widgets.
- **Live Activities & Dynamic Island:** Live Study timer, Watch Together countdown, and turn/moment updates (game turns, photo moments, heartbeat).
- **iOS 18 Control Center & App Intents:** Quick actions and Siri/Shortcuts support.

---

## Screenshots

| Bugün — iPhone | Oyunlar — iPhone | Pişti Table — iPhone | Eşli 101 Table — iPad (Landscape) |
| :---: | :---: | :---: | :---: |
| <img src="gorseller/01-today-iphone.png" alt="Bugün screen on iPhone" width="210" /> | <img src="gorseller/02-games-iphone.png" alt="Oyunlar venues screen on iPhone" width="210" /> | <img src="gorseller/03-pisti-table-iphone.png" alt="Pişti game table on iPhone" width="210" /> | <img src="gorseller/04-okey101-ipad-landscape.png" alt="Eşli 101 table on iPad in landscape" width="320" /> |

| Sosyal — iPad | Biz — iPhone | Ders (Birlikte Halkası) — iPad (Landscape) | Günün Sorusu — iPhone |
| :---: | :---: | :---: | :---: |
| <img src="gorseller/05-social-ipad.png" alt="Sosyal screen on iPad" width="260" /> | <img src="gorseller/06-us-biz-iphone.png" alt="Biz screen on iPhone" width="210" /> | <img src="gorseller/07-study-together-ipad-landscape.png" alt="Study together screen on iPad in landscape" width="320" /> | <img src="gorseller/08-daily-question-iphone.png" alt="Daily Question answer-to-unlock screen on iPhone" width="210" /> |

---

## Architecture

```mermaid
flowchart LR
    subgraph Apple["Apple Client (iOS 17+ / iPadOS)"]
        App["SwiftUI App (iPhone & iPad)"]
        Ext["WidgetKit, Live Activities & Control Center"]
        Outbox["Offline Outbox & Response Cache"]
        App <--> Ext
        App <--> Outbox
    end

    subgraph Vercel["Backend on Vercel"]
        API["Next.js 15 Route Handlers (/api/v1)"]
        Cron["Vercel Cron (Daily, Weekly, Cleanup)"]
    end

    subgraph Supabase["Supabase Platform"]
        Auth["Supabase Auth"]
        DB["Postgres + RLS + SECURITY DEFINER RPCs"]
        Storage["Supabase Storage (Signed Photo URLs)"]
    end

    subgraph External["External Services"]
        APNs["Apple Push Notification service (APNs)"]
        Brevo["Brevo Transactional Email"]
        iTunes["Apple iTunes Search API"]
        Weather["Open-Meteo Forecast API"]
    end

    App -->|"HTTPS + Bearer JWT + Idempotency-Key"| API
    Outbox -->|"Retry with stable Idempotency-Key"| API
    App -->|"Direct client music lookup"| iTunes
    API --> Auth
    API --> DB
    API --> Storage
    API -->|"Alerts & Live Activity updates"| APNs
    API -->|"OTP & admin summaries"| Brevo
    Cron -->|"Scheduled jobs"| API
    Cron -->|"City-level morning weather"| Weather
    APNs -->|"Remote push & push-to-start"| Ext
```

---

## Engineering Highlights

- **Comprehensive Multi-Layer Test Coverage:**
  - **2,545 server & game-engine tests across 257 test files** verified via `npx vitest run` (covering API contracts, auth/account lifecycle, idempotency, date boundaries, notifications, Pişti, Eşli 101, Boks, and Tavla — including 1,000 seeded bot-vs-bot endurance games).
  - **36 PostgreSQL SQL test suites** verifying Row-Level Security (RLS) isolation, RPC authorization, and storage cleanup triggers.
  - **72 XCTest unit test files** and **79 XCUITest UI/smoke/performance test files** covering iOS state engines, offline queues, animations, and multi-device layouts.
- **Database-Level RLS Isolation:** All multi-tenant boundaries (`couple_id`, `room_id`, `group_id`, `friendships`, `user_blocks`) are enforced in PostgreSQL RLS policies and `SECURITY DEFINER` RPCs—cross-couple, cross-room, and blocked-user queries return empty or `not_found`.
- **Server-Enforced Answer-to-Unlock:** Neither the partner's daily answer nor locked room photos/guesses are shipped to the client before the user submits their own entry. Postgres RLS policies (using non-recursive `SECURITY DEFINER` predicates) and RPCs withhold locked payloads at query time.
- **Global Lock Ordering & Deadlock Prevention (Migration `075` Design):** To eliminate cross-feature deadlocks (e.g., concurrent expense edits, circle merges, group departures, and account deletions), design-stage migration `075` *(design & local verification only; not deployed to production)* defines a single deterministic lock hierarchy: advisory locks → groups → circle/couple/friend rooms → party sessions → child rows (by primary key) → profiles → `auth.users` (acquired last via `NOWAIT`), verified with a runtime lock-level guard in tests and bounded retries on `40P01`/`40001`.
- **Idempotency & Account-Scoped Offline Outbox:** Mutations queued while offline are persisted to disk in a user-scoped `Outbox` tagged with owner ID and session generation (preventing cross-account leakage on sign-out/switch). Every write carries a stable `Idempotency-Key` bound server-side to `(user_id, route, request_hash)` with `422` mismatch protection, differentiating permanent rejections (`429`, content filter) from transient `5xx`/network exponential backoff retries.
- **Strict `Europe/Istanbul` Day Boundaries:** All daily resets, streaks, daily question assignments, and morning weather windows compute dates explicitly in `Europe/Istanbul` on both the server and SQL layers, rejecting stale day tokens (`stale_day`) instead of silently shifting across UTC midnight.
- **Native iPad Adaptive Design:** Tailored regular-width layouts (`regular` horizontal size class) with iOS 18 adaptable sidebar/tab navigation, readable column constraints, side-by-side game/study views, and verified behavior across portrait, landscape, and iPad Split View widths (`320 pt`, `507 pt`, `694 pt`).
- **Accessibility First (Dynamic Type AX5, VoiceOver, Reduce Motion):** Layouts scale cleanly up to **AX5** (collapsing tilted card stacks, horizontal strips, and multi-column grids into single-column vertical flows without truncation), expose semantic **VoiceOver** labels/values/hints while hiding locked content and decorative glyphs, and respect **Reduce Motion** by replacing spring scales, mascot hops, and confetti bursts with subtle opacity fades.
- **OLED-First Dark Appearance:** Locked to a pure-black `#000000` canvas at the app root, paired with semantic trait tokens and five WCAG AA-compliant neon surfaces with black ink.

---

## Tech Stack

- **iOS / iPadOS Client:** Swift 5, SwiftUI, Observation, WidgetKit, ActivityKit (Live Activities), AppIntents, CoreHaptics, CoreLocation, CoreBluetooth, ShazamKit, AVFoundation, FamilyControls / ManagedSettings, MapKit, XCTest / XCUITest
- **Backend & API:** Next.js 15 (App Router), TypeScript, Zod, Vercel Serverless Functions & Vercel Cron
- **Database, Auth & Storage:** Supabase (PostgreSQL, Row-Level Security, PL/pgSQL RPCs, Supabase Auth, Supabase Storage)
- **Messaging & External APIs:** Apple Push Notification service (APNs HTTP/2 JWT), Brevo Transactional Email API, Apple iTunes Search API, Open-Meteo API
- **Testing & Quality:** Vitest, SQL RLS/RPC test suites, ESLint, Swift XCTest & XCUITest

---

## Status

**In development — App Store release coming soon**

---

## Note

Source code is private.
