# 01 — Android Fundamentals

## Platform architecture (high level)

Android is a stack built on a Linux kernel. From bottom to top:

1. **Linux Kernel** — process management, memory, drivers ([Binder](glossary.md#binder), low-memory killer, [wake locks](glossary.md#wakelock)).
2. **Hardware Abstraction Layer ([HAL](glossary.md#hal-hardware-abstraction-layer))** — standard interfaces that expose device hardware to the higher-level Java API framework.
3. **Android Runtime ([ART](glossary.md#art))** — each app runs in its own process, in its own ART instance. Executes [DEX](glossary.md#dex) bytecode; uses [AOT](glossary.md#aot-ahead-of-time-compilation) + [JIT](glossary.md#jit-just-in-time-compilation) + [Profile-guided compilation](glossary.md#profile-guided-compilation-pgo).
4. **Native C/C++ Libraries** — OpenGL, [SQLite](glossary.md#sqlite), Skia, Bionic libc, Media framework.
5. **Java API Framework** — the APIs you write against: ActivityManager, PackageManager, View system, ContentResolvers, NotificationManager.
6. **System Apps** — Phone, Contacts, Settings, etc.

> Each Android app runs in a sandboxed Linux process with a unique [UID](glossary.md#uid--app-sandbox). Apps only see files they own unless they use explicit IPC (Intents, ContentProviders, Services with [Binder](glossary.md#binder), broadcasts).

> **New here?** Unfamiliar terms like [DEX](glossary.md#dex), [ART](glossary.md#art), [Binder](glossary.md#binder), [Zygote](glossary.md#zygote), [HAL](glossary.md#hal-hardware-abstraction-layer) each have a short plain-English entry in the [glossary](glossary.md).

## The four application components

Every Android app is built out of four kinds of components. Each is a distinct entry point the system can instantiate.

| Component | Purpose | Lifecycle owned by |
|---|---|---|
| **Activity** | A single screen with a UI | System (stack-based) |
| **Service** | Long-running background work with no UI | System |
| **BroadcastReceiver** | Respond to system-wide or app-wide events | System (short-lived) |
| **ContentProvider** | Share structured data across apps | System |

Each must be declared in the `AndroidManifest.xml` (except dynamically registered BroadcastReceivers).

## AndroidManifest.xml

The manifest is the blueprint of your app. It tells the Android system:

- **Package name** & app identity
- **Components** (activities, services, receivers, providers)
- **Permissions** the app needs (`<uses-permission>`) and permissions it enforces
- **Hardware/software features** required (`<uses-feature>`)
- **Minimum SDK**, target SDK (via [Gradle](glossary.md#gradle), merged into manifest via [manifest merger](glossary.md#manifest-merger))
- **[Intent filters](glossary.md#intent-filter)** — which implicit intents each component handles

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.INTERNET"/>

    <application
        android:name=".MyApp"
        android:label="@string/app_name"
        android:theme="@style/Theme.MyApp">

        <activity android:name=".MainActivity" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>
        </activity>
    </application>
</manifest>
```

> Since Android 12 (API 31), every component with an intent filter **must** declare `android:exported` explicitly — missing it will fail to install.

## Context — the most important abstract class in Android

[`Context`](glossary.md#context) is an interface to global info about the app environment. It lets you:

- Access resources (`getString`, `getDrawable`)
- Launch activities, services, broadcasts
- Get system services (`getSystemService(Context.CONNECTIVITY_SERVICE)`)
- Access app-private files & databases

### Types of Context

- **Application Context** — lives as long as the process. Use for singletons, long-running work, and anything that must not leak an Activity.
- **Activity Context** — tied to an activity's lifecycle. Use for UI: inflating views, starting activities, showing dialogs. Theming & window come from it.
- **Service Context** — like Activity but without UI theming.

### Rule of thumb
- **UI / theming** → Activity context.
- **Long-lived (singletons, databases, `WorkManager`)** → Application context.
- **Never** hold an Activity context beyond its lifecycle — that's a leak.

## Process & threading model

- One app = one process = one main ("UI") thread by default.
- **You must never block the main thread.** It dispatches UI events, drawing, and input. Blocking > ~5s = [ANR](glossary.md#anr-application-not-responding).
- Work on background threads (`Executors`, [coroutines](glossary.md#coroutine), `WorkManager`), then hop back to main to update UI.

## App launch sequence (simplified)

1. User taps launcher icon → ActivityManagerService handles the intent.
2. [Zygote](glossary.md#zygote) forks a new process for your app.
3. `Application.onCreate()` runs.
4. Target activity's `onCreate()` → `onStart()` → `onResume()`.
5. First frame drawn.

## Common interview questions

- Name the four application components and when you'd use each.
- What is `Context`? When do you use the application vs activity context?
- What happens between tapping the launcher icon and the first frame being drawn?
- Why is `android:exported` mandatory on Android 12+?
- Where are app-private files stored and how are they sandboxed?

## Sources

- Platform architecture: https://developer.android.com/guide/platform
- Application fundamentals: https://developer.android.com/guide/components/fundamentals
- App manifest overview: https://developer.android.com/guide/topics/manifest/manifest-intro
- Context reference: https://developer.android.com/reference/android/content/Context
- Android Runtime (ART): https://source.android.com/docs/core/runtime
- Processes and threads: https://developer.android.com/guide/components/processes-and-threads
