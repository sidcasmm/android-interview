# Android Interview Prep — Basic to Advanced

A structured knowledge base of Android components and concepts, with detailed explanations and links to official sources. Designed for interview preparation and day-to-day reference.

Each topic file is self-contained: theory, code snippets, common pitfalls, typical interview questions, and source links.

## How to use this repo

1. Read top-down (Fundamentals → Architecture → Advanced) if you're starting fresh.
2. Jump to any file if you're brushing up on a specific topic.
3. Every file ends with a **Sources** section — follow those links for depth beyond the summary.
4. Stuck on a term? Check the [**Glossary**](docs/glossary.md) — short plain-English definitions for ~60 pieces of Android jargon (DEX, ART, AOT, JIT, Binder, ANR, Baseline Profiles, and so on) with links to authoritative docs.

---

## Contents

### I. Foundations
- [01 — Android Fundamentals](docs/01-fundamentals.md) — Platform architecture, 4 app components, manifest, Context
- [02 — Activity Lifecycle](docs/02-activity-lifecycle.md) — States, callbacks, config changes, `onSaveInstanceState`
- [03 — Fragments](docs/03-fragments.md) — Lifecycle, FragmentManager, communication patterns
- [04 — Intents & Intent Filters](docs/04-intents.md) — Explicit/implicit, deep links, PendingIntent
- [05 — Views & Layouts](docs/05-views-and-layouts.md) — View hierarchy, ConstraintLayout, measure/layout/draw
- [06 — RecyclerView](docs/06-recyclerview.md) — Adapters, ViewHolder pattern, DiffUtil, ListAdapter

### II. Modern UI
- [07 — Jetpack Compose](docs/07-jetpack-compose.md) — Composable functions, state, recomposition, side effects

### III. Architecture Components
- [08 — ViewModel, LiveData & StateFlow](docs/08-viewmodel-livedata.md) — UI state holders, observability
- [09 — Room Database](docs/09-room.md) — DAO, entities, relations, migrations
- [10 — WorkManager](docs/10-workmanager.md) — Deferrable guaranteed background work

### IV. App Components (Deep Dive)
- [11 — Services](docs/11-services.md) — Started, bound, foreground services
- [12 — BroadcastReceivers](docs/12-broadcast-receivers.md) — System/app broadcasts, registration
- [13 — ContentProviders](docs/13-content-providers.md) — Cross-app data sharing

### V. Concurrency & Data
- [14 — Coroutines & Flow](docs/14-coroutines-flow.md) — Structured concurrency, StateFlow, SharedFlow
- [15 — Dependency Injection (Hilt)](docs/15-dependency-injection.md) — Hilt, scopes, testing
- [16 — Networking](docs/16-networking.md) — Retrofit, OkHttp, interceptors, caching

### VI. Architecture & Quality
- [17 — Architecture Patterns](docs/17-architecture-patterns.md) — MVC/MVP/MVVM/MVI, Clean Architecture
- [18 — Testing](docs/18-testing.md) — Unit, instrumented, Espresso, Compose testing
- [19 — Performance](docs/19-performance.md) — Memory leaks, ANR, profiling, Baseline Profiles
- [20 — Security](docs/20-security.md) — Permissions, encryption, R8/ProGuard, Network Security Config

### VII. Language & Interview Prep
- [21 — Kotlin Essentials](docs/21-kotlin-essentials.md) — Null safety, sealed classes, scope functions, variance, inline/reified
- [22 — Scenario & System Design](docs/22-scenario-design.md) — 15 mobile design prompts with structured answers
- [23 — Design Patterns on Android](docs/23-design-patterns.md) — GoF patterns mapped to real Android APIs

### VIII. Jetpack & Feature Libraries
- [24 — Navigation (Views + Compose)](docs/24-navigation.md) — NavGraph, Safe Args, Compose navigation, deep links
- [25 — DataStore & SharedPreferences](docs/25-datastore-preferences.md) — Preferences/Proto DataStore, migration
- [26 — Notifications & FCM](docs/26-notifications-fcm.md) — Channels, styles, POST_NOTIFICATIONS, push
- [27 — Paging 3](docs/27-paging3.md) — PagingSource, RemoteMediator, offline-first lists

### IX. Build, Motion, Media
- [28 — Gradle & the Build System](docs/28-gradle-build.md) — Variants, flavors, version catalogs, KSP, R8, AAB
- [29 — Animations](docs/29-animations.md) — Property animators, MotionLayout, Compose animations
- [30 — Image Loading](docs/30-image-loading.md) — Coil, Glide, memory/disk cache, hardware bitmaps

### Reference
- [Glossary](docs/glossary.md) — ~60 pieces of Android jargon in plain English, with links to the authoritative source for each

---

## Canonical references (bookmark these)
- Official Android docs: https://developer.android.com/docs
- Android API reference: https://developer.android.com/reference
- Android Jetpack: https://developer.android.com/jetpack
- Kotlin docs: https://kotlinlang.org/docs/home.html
- Android Developers blog: https://android-developers.googleblog.com/
- Google Samples (GitHub): https://github.com/android

## Contributing

Each doc follows the same shape:
1. **What it is** — one-paragraph definition
2. **Why it matters** — when/why you'd use it
3. **Core concepts** — deeper mechanics
4. **Code examples** — Kotlin by default
5. **Common pitfalls** — what interviewers probe
6. **Interview questions** — typical prompts
7. **Sources** — official docs + canonical references
