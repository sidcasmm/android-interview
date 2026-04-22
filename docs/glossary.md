# Glossary

Short, plain-English definitions of the jargon used across the rest of this repo. Every entry links out to the authoritative source if you want depth.

Use the in-file anchor links (e.g. `[DEX](glossary.md#dex)`) from the other docs to jump straight to a term.

---

## Platform & runtime

### DEX
**Dalvik Executable** — the bytecode format Android runs. When you compile Kotlin/Java, the `.class` files are converted ("dexed") into `.dex` files, which are packed into the APK/AAB. ART (below) executes this bytecode.
[Source: Android bytecode — source.android.com](https://source.android.com/docs/core/runtime/dalvik-bytecode)

### ART
**Android Runtime** — the managed runtime every Android app runs inside, one ART instance per app process. Replaced Dalvik in Android 5.0 (Lollipop). ART reads DEX bytecode and can compile it to native code via AOT, JIT, or profile-guided strategies.
[Source: ART and Dalvik — source.android.com](https://source.android.com/docs/core/runtime)

### Dalvik
The predecessor to ART (pre-Android 5.0). Historical; mentioned because "DEX" is still named after it.
[Source: ART and Dalvik — source.android.com](https://source.android.com/docs/core/runtime)

### AOT (Ahead-of-Time compilation)
Compiling bytecode to native machine code **before** the app runs. ART does this at install time (or via Play Store streaming) so startup is fast. Trade-off: takes install time + disk space.
[Source: Configuring ART — source.android.com](https://source.android.com/docs/core/runtime/configure)

### JIT (Just-in-Time compilation)
Compiling bytecode to native code **while the app runs**, based on what methods are hot. ART combines JIT with AOT: the first runs of a method may be interpreted, then hot methods get JIT-compiled, and the JIT profile feeds back into AOT for subsequent launches.
[Source: ART — implementing ART JIT — source.android.com](https://source.android.com/docs/core/runtime/jit-compiler)

### Profile-guided compilation (PGO)
ART records which methods actually run in real usage, stores a profile, and uses it to drive smarter AOT on later launches. **Baseline Profiles** (below) let app authors ship their own profile so users get the speedup on day one.
[Source: Baseline Profiles — developer.android.com](https://developer.android.com/topic/performance/baselineprofiles/overview)

### Zygote
A special long-running system process that pre-loads common framework classes at boot. When your app is launched, the OS **forks** Zygote instead of starting a fresh JVM — saves hundreds of ms of class-loading.
[Source: Zygote & app launch — source.android.com](https://source.android.com/docs/core/runtime/zygote)

### HAL (Hardware Abstraction Layer)
The layer of standard C/C++ interfaces that lets the Android framework talk to device-specific hardware (camera, sensors, Bluetooth) without knowing the vendor details.
[Source: HAL — source.android.com](https://source.android.com/docs/core/architecture/hal)

### Binder
Android's in-kernel IPC (inter-process communication) mechanism. Every cross-process call in Android — `ContentProvider`, `Service`, `ActivityManager`, AIDL — travels over Binder.
[Source: Binder IPC — source.android.com](https://source.android.com/docs/core/architecture/hidl-cpp/binder-ipc)

### AIDL
**Android Interface Definition Language** — a small IDL for generating Binder stubs so you can do type-safe RPC between processes.
[Source: AIDL — developer.android.com](https://developer.android.com/develop/background-work/services/aidl)

### Zygote fork
See [Zygote](#zygote). "Forking Zygote" = OS creates a new process by copy-on-write duplicating the Zygote, giving the new app a fast-warm JVM.

### UID / app sandbox
Every installed Android app gets a unique Linux user ID (UID). The filesystem and memory are isolated per UID — one app cannot read another app's private files. Cross-app access requires explicit IPC (Intents, ContentProviders, etc.).
[Source: Application sandbox — source.android.com](https://source.android.com/docs/security/app-sandbox)

### SELinux
**Security-Enhanced Linux** — mandatory access control enforced by the kernel on top of the UID sandbox. Android uses it to restrict what apps and system services can do.
[Source: SELinux for Android — source.android.com](https://source.android.com/docs/security/features/selinux)

### ANR (Application Not Responding)
The system dialog (or silent crash report) that appears when your main thread blocks for ≥5 s on input, a BroadcastReceiver's `onReceive` exceeds ~10 s, etc. Always a sign of misplaced I/O or deadlocks.
[Source: ANRs — developer.android.com](https://developer.android.com/topic/performance/vitals/anr)

### Doze mode
A low-power state Android enters when the device has been stationary and unplugged for a while. Background work, alarms, and network access are heavily throttled. `WorkManager` respects it automatically.
[Source: Doze and App Standby — developer.android.com](https://developer.android.com/training/monitoring-device-state/doze-standby)

### App Standby
A per-app throttling state entered after a user hasn't interacted with an app for some time. Fewer network opportunities, fewer wake-ups. Partner to Doze.
[Source: Doze and App Standby — developer.android.com](https://developer.android.com/training/monitoring-device-state/doze-standby)

### WakeLock
An API (`PowerManager.WakeLock`) that prevents the CPU or screen from sleeping. Historically abused, now mostly handled for you by `WorkManager` and foreground services.
[Source: PowerManager — developer.android.com](https://developer.android.com/reference/android/os/PowerManager)

### Looper / Handler / MessageQueue
Android's main-thread message pump. A `Looper` loops over a `MessageQueue`; `Handler` enqueues `Runnable`s/`Message`s. The "main thread" is literally the main `Looper` dispatching UI events.
[Source: Looper — developer.android.com](https://developer.android.com/reference/android/os/Looper)

---

## Build, packaging, tooling

### APK
**Android Package** — the compiled, signed, installable archive for a single device configuration. Contains DEX, resources, native libs, and the manifest.
[Source: APK format — developer.android.com](https://developer.android.com/guide/app-bundle/app-bundle-format)

### AAB (Android App Bundle)
The publish format that replaces a single APK. You upload one `.aab`; Google Play generates and serves per-device-optimized APKs (right density, right ABI, right locales).
[Source: App Bundles — developer.android.com](https://developer.android.com/guide/app-bundle)

### Gradle
The build system Android uses. Declares dependencies, tasks, and variants. Android-specific behavior is added by the **Android Gradle Plugin (AGP)**.
[Source: Configure your build — developer.android.com](https://developer.android.com/build)

### AGP (Android Gradle Plugin)
The Gradle plugin that knows how to build an Android app — manifest merging, resource processing, R8, build variants.
[Source: AGP release notes — developer.android.com](https://developer.android.com/build/releases/gradle-plugin)

### R8
The successor to ProGuard. Combines shrinking (removes unused classes/methods), optimization (inlining, constant propagation), and obfuscation (renaming) in one pass. Enabled by `minifyEnabled true`.
[Source: Shrink, obfuscate, optimize — developer.android.com](https://developer.android.com/build/shrink-code)

### ProGuard
R8's predecessor. Same three jobs (shrink/optimize/obfuscate), retained only for legacy.
[Source: Shrink, obfuscate, optimize — developer.android.com](https://developer.android.com/build/shrink-code)

### KSP (Kotlin Symbol Processing)
A fast Kotlin-native code-generation framework. Replacement for `kapt` in most annotation processors (Room, Moshi, Hilt). Same feature, much faster builds.
[Source: KSP — kotlinlang.org](https://kotlinlang.org/docs/ksp-overview.html)

### kapt
**Kotlin Annotation Processing Tool** — runs Java-style annotation processors by generating Java stubs and handing them to `javac`. Slow. Being replaced by KSP.
[Source: kapt — kotlinlang.org](https://kotlinlang.org/docs/kapt.html)

### BOM (Bill of Materials)
A coordinated version set for a group of related libraries. You pin the BOM version; the individual dependencies get their versions from it. Compose uses this heavily.
[Source: Compose BOM — developer.android.com](https://developer.android.com/develop/ui/compose/bom)

### Manifest merger
Gradle merges the `AndroidManifest.xml` from your app, every library, and every flavor into a single manifest. Conflicts fail the build unless resolved with `tools:replace`, `tools:remove`.
[Source: Manifest merging — developer.android.com](https://developer.android.com/build/manage-manifests)

### Baseline Profile
A text file (`baseline-prof.txt`) shipped in your APK/AAB that lists the classes/methods that should be AOT-compiled at install time. Typical gains: 15–30% faster startup and smoother scrolling.
[Source: Baseline Profiles — developer.android.com](https://developer.android.com/topic/performance/baselineprofiles/overview)

### Macrobenchmark
A Jetpack testing library that measures app-level things (startup, frame timing) on a real device — used to generate baseline profiles and to guard against regressions.
[Source: Macrobenchmark — developer.android.com](https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview)

### Microbenchmark
A Jetpack library for measuring very small bits of code (function-level) on a device. Sibling to Macrobenchmark for different granularity.
[Source: Microbenchmark — developer.android.com](https://developer.android.com/topic/performance/benchmarking/microbenchmark-overview)

---

## Kotlin & concurrency

### Coroutine
A suspendable computation — lighter than a thread (thousands per thread). Declared with `suspend` or launched inside a `CoroutineScope`. Enables writing asynchronous code sequentially.
[Source: Kotlin coroutines — kotlinlang.org](https://kotlinlang.org/docs/coroutines-overview.html)

### suspend function
A function that can pause without blocking the underlying thread. It can only be called from another `suspend` function or a coroutine builder (`launch`, `async`).
[Source: Coroutine basics — kotlinlang.org](https://kotlinlang.org/docs/coroutines-basics.html)

### Structured concurrency
The principle that every coroutine has a parent scope; cancelling the parent cancels all children. No leaked work, no orphan threads. Kotlin coroutines enforce it by design.
[Source: Cancellation & structured concurrency — kotlinlang.org](https://kotlinlang.org/docs/cancellation-and-timeouts.html)

### Dispatcher
The "which thread pool" a coroutine runs on. `Dispatchers.Main` = UI thread, `Dispatchers.IO` = blocking I/O pool, `Dispatchers.Default` = CPU-bound pool.
[Source: Coroutine context and dispatchers — kotlinlang.org](https://kotlinlang.org/docs/coroutine-context-and-dispatchers.html)

### Cold flow
A `Flow<T>` that does nothing until someone calls `collect`. Each collector starts a fresh production. Normal `flow { ... }` is cold.
[Source: Kotlin Flow — kotlinlang.org](https://kotlinlang.org/docs/flow.html)

### Hot flow
A flow whose production runs regardless of collectors, and whose emissions are shared between multiple collectors. `StateFlow` and `SharedFlow` are hot.
[Source: StateFlow & SharedFlow — developer.android.com](https://developer.android.com/kotlin/flow/stateflow-and-sharedflow)

### Backpressure
When a producer emits faster than a consumer can process. Flow handles it via suspension (the producer suspends until the consumer catches up) or explicit operators like `buffer`, `conflate`, `sample`, `debounce`.
[Source: Flow — buffering — kotlinlang.org](https://kotlinlang.org/docs/flow.html#buffering)

### reified
A `reified` generic parameter (only valid on `inline` functions) gives you runtime access to the type. Used by `filterIsInstance<T>()`, `getSystemService<LocationManager>()`, etc.
[Source: Inline functions — kotlinlang.org](https://kotlinlang.org/docs/inline-functions.html#reified-type-parameters)

### Variance (in / out)
Rules for substituting generic types. `out T` (covariance): `List<Dog>` can be used as `List<out Animal>`. `in T` (contravariance): `Comparable<Animal>` can be used as `Comparable<in Dog>`. Default: invariant.
[Source: Generics — kotlinlang.org](https://kotlinlang.org/docs/generics.html)

### CAS (compare-and-swap)
An atomic primitive: "replace the value with X only if it's currently Y." `MutableStateFlow.update { }` uses CAS so two coroutines can safely race to update state.
[Source: StateFlow reference — kotlinlang.org](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-mutable-state-flow/)

---

## Android framework APIs

### Context
An abstract class that's the handle to everything "environmental" in an app — resources, system services, file paths. Activities and the Application are the most common Context instances.
[Source: Context reference — developer.android.com](https://developer.android.com/reference/android/content/Context)

### ViewModelStore
The holder that keeps a ViewModel alive across configuration changes. Each Activity/Fragment has one; the ViewModel lives there, not tied to the Activity instance.
[Source: ViewModel overview — developer.android.com](https://developer.android.com/topic/libraries/architecture/viewmodel)

### SavedStateHandle
A `Map`-like object injected into a ViewModel whose contents survive **process death** (system-initiated killing of the backgrounded app). Backed by the same mechanism as `onSaveInstanceState`.
[Source: Saved state for ViewModel — developer.android.com](https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-savedstate)

### Lifecycle
A Jetpack abstraction representing the state (`INITIALIZED`, `CREATED`, `STARTED`, `RESUMED`, `DESTROYED`) of an Android component. `LifecycleObserver`s can react to transitions.
[Source: Lifecycle-aware components — developer.android.com](https://developer.android.com/topic/libraries/architecture/lifecycle)

### Intent filter
A manifest declaration that says "my component can handle intents matching this action/data/category." How implicit intents find a target.
[Source: Intents and intent filters — developer.android.com](https://developer.android.com/guide/components/intents-filters)

### PendingIntent
A token you hand to another component (or the system) granting them permission to fire your intent *with your app's identity*. Used by notifications, alarms, widgets.
[Source: PendingIntent reference — developer.android.com](https://developer.android.com/reference/android/app/PendingIntent)

### FileProvider
A built-in `ContentProvider` that exposes app-private files as `content://` URIs so you can share them with other apps (required since Android 7 banned `file://`).
[Source: FileProvider — developer.android.com](https://developer.android.com/reference/androidx/core/content/FileProvider)

### ContentResolver
The client API for talking to a `ContentProvider`. Lives on `Context`. Provides `query`/`insert`/`update`/`delete` + `registerContentObserver`.
[Source: ContentResolver — developer.android.com](https://developer.android.com/reference/android/content/ContentResolver)

### Scoped storage
Android 10+ policy that restricts apps from reading/writing arbitrary external storage by path. Apps use app-specific directories, `MediaStore`, or the Storage Access Framework instead.
[Source: Scoped storage — developer.android.com](https://developer.android.com/training/data-storage#scoped-storage)

### SAF (Storage Access Framework)
The system UI for picking files / directories the user authorizes your app to access. Invoked via `ACTION_OPEN_DOCUMENT`, `ACTION_CREATE_DOCUMENT`, `ACTION_OPEN_DOCUMENT_TREE`.
[Source: Storage Access Framework — developer.android.com](https://developer.android.com/guide/topics/providers/document-provider)

---

## Architecture terms

### MVVM
**Model-View-ViewModel.** UI observes a `ViewModel` that holds state; the `ViewModel` talks to repositories. Google's recommended pattern for Android.
[Source: App architecture guide — developer.android.com](https://developer.android.com/topic/architecture)

### MVI
**Model-View-Intent.** Strict unidirectional flow: UI sends Intents, ViewModel reduces them into a new State, UI renders the state. See [17](17-architecture-patterns.md#mvi--model-view-intent).

### MVP
**Model-View-Presenter.** Pre-MVVM pattern. The Presenter (plain Kotlin) talks to the View through an interface. Verbose; largely replaced by MVVM.

### Clean Architecture
Layered approach: UI → domain (use-cases) → data (repositories). Dependencies point inward; domain has no Android deps.
[Source: Domain layer — developer.android.com](https://developer.android.com/topic/architecture/domain-layer)

### Repository pattern
A class that's the single source of truth for a domain concept. Combines/selects between data sources (network, DB, cache) so the ViewModel has one clean API.
[Source: Data layer — developer.android.com](https://developer.android.com/topic/architecture/data-layer)

### UDF (Unidirectional Data Flow)
State flows down, events flow up. Popularized by Redux; adopted by Compose + MVI. Makes UI predictable.
[Source: UI layer — developer.android.com](https://developer.android.com/topic/architecture/ui-layer)

### Source of truth
The single location in the app that "owns" a piece of data. Typically the database; everything else is a derived view. Prevents caches from diverging.
[Source: Data layer — developer.android.com](https://developer.android.com/topic/architecture/data-layer)

---

## Networking

### HTTP/2
A binary, multiplexed, header-compressed evolution of HTTP/1. Multiple requests share one TCP connection. OkHttp speaks it automatically when the server supports it.
[Source: HTTP/2 — httpwg.org](https://httpwg.org/specs/rfc7540.html)

### TLS
**Transport Layer Security** — encrypts HTTP → HTTPS. The modern version is TLS 1.3. Android manages root certificates via the system trust store.
[Source: Security with HTTPS and SSL — developer.android.com](https://developer.android.com/privacy-and-security/security-ssl)

### Certificate pinning
Restricting your app to accept only specific server certificates (by public-key hash), rather than any cert the system trust store allows. Defends against MITM through rogue CAs. Must rotate carefully.
[Source: Network security config — developer.android.com](https://developer.android.com/privacy-and-security/security-config#CertificatePinning)

### HSTS
**HTTP Strict Transport Security** — a response header that tells clients "only ever talk to me over HTTPS." Prevents SSL-stripping attacks.
[Source: Network security config — developer.android.com](https://developer.android.com/privacy-and-security/security-config)

### WebSocket
A persistent, bi-directional TCP connection over the HTTP upgrade mechanism. Used for chat, live feeds. OkHttp has `newWebSocket()`.
[Source: OkHttp WebSockets — square.github.io](https://square.github.io/okhttp/recipes/#websockets)

### FCM (Firebase Cloud Messaging)
Google's managed push-notification service. Your server sends a message to FCM; FCM delivers it to the right device; your `FirebaseMessagingService` handles it.
[Source: FCM — firebase.google.com](https://firebase.google.com/docs/cloud-messaging)

---

## Performance & graphics

### Jank
A visible stutter caused by a missed frame. At 60 Hz, every frame has a ~16.6 ms budget. Overrunning the budget = one frame is dropped = stutter.
[Source: Rendering performance — developer.android.com](https://developer.android.com/topic/performance/vitals/render)

### Overdraw
Painting the same pixel multiple times in one frame (e.g., stacked opaque backgrounds). Wastes GPU. Debug via "Show GPU overdraw" in Developer options.
[Source: Reducing overdraw — developer.android.com](https://developer.android.com/topic/performance/rendering/overdraw)

### Frame budget
Time available per rendered frame to stay smooth. 16.6 ms at 60 Hz, 8.3 ms at 120 Hz. Includes input, measure, layout, draw, compose.
[Source: Slow rendering — developer.android.com](https://developer.android.com/topic/performance/vitals/render)

### PSS (Proportional Set Size)
A memory metric: your app's private memory + shared memory divided proportionally. The number Android Studio reports. More representative than "resident set size" on Android.
[Source: Manage memory — developer.android.com](https://developer.android.com/topic/performance/memory-overview)

### GC (Garbage Collection)
The JVM/ART mechanism that reclaims memory. Pauses the app briefly. Allocation-heavy code (e.g., in `onDraw`) forces frequent GC pauses — a common source of jank.
[Source: Manage memory — developer.android.com](https://developer.android.com/topic/performance/memory)

### OOM (Out of Memory)
The runtime throws `OutOfMemoryError` when the heap is exhausted. Classic culprits: decoding huge bitmaps at full size, leaking activities.
[Source: Manage bitmap memory — developer.android.com](https://developer.android.com/topic/performance/graphics/manage-memory)

### Systrace / Perfetto
System-wide tracing tools. Systrace is the older name; **Perfetto** is the modern replacement. Both produce interactive timelines showing exactly where time goes during a frame.
[Source: Perfetto — perfetto.dev](https://perfetto.dev/)

### Hardware bitmap
A bitmap (`Bitmap.Config.HARDWARE`) stored directly in GPU memory rather than the Java heap. Read-only, no Java-heap pressure. Great for read-once images in lists.
[Source: Bitmap.Config — developer.android.com](https://developer.android.com/reference/android/graphics/Bitmap.Config#HARDWARE)

### LRU cache
**Least-Recently-Used** cache. Android's `LruCache<K, V>` evicts the least recently accessed entry when the cache is full. Used in image libraries, Compose's remember cache, etc.
[Source: LruCache reference — developer.android.com](https://developer.android.com/reference/android/util/LruCache)

---

## Storage & data

### SQLite
The on-device relational database that ships with Android. Room sits on top of it. Single-file, zero-config, embedded.
[Source: SQLite — sqlite.org](https://www.sqlite.org/about.html)

### Cursor
The legacy API for iterating SQLite query results. Room hides it from you; `ContentProvider` callers still use it.
[Source: Cursor reference — developer.android.com](https://developer.android.com/reference/android/database/Cursor)

### DataStore
Jetpack's replacement for `SharedPreferences`. Coroutine-first, async-by-default, survives concurrent writes safely. Two flavors: Preferences (key-value) and Proto (typed schema).
[Source: DataStore — developer.android.com](https://developer.android.com/topic/libraries/architecture/datastore)

### Protobuf (Protocol Buffers)
Google's compact, schema-defined, binary serialization format. Used by Proto DataStore for typed on-device settings, by gRPC for networking.
[Source: Protocol Buffers — protobuf.dev](https://protobuf.dev/)

---

## UI & Compose

### Composable
A function annotated `@Composable` that emits UI by calling other `@Composable` functions. Returns `Unit`; can only be called from other composables or from `setContent { }`.
[Source: Thinking in Compose — developer.android.com](https://developer.android.com/develop/ui/compose/mental-model)

### Recomposition
Re-running a `@Composable` function because an observed state it reads has changed. Compose skips composables whose inputs are unchanged *and* stable.
[Source: Lifecycle of composables — developer.android.com](https://developer.android.com/develop/ui/compose/lifecycle)

### Side effect (Compose)
Anything a composable does that isn't describing UI — launching coroutines, registering listeners, firing analytics. Requires a dedicated API (`LaunchedEffect`, `DisposableEffect`, etc.).
[Source: Side effects in Compose — developer.android.com](https://developer.android.com/develop/ui/compose/side-effects)

### State hoisting
Compose's "lift state up" pattern: a composable is stateless; its state lives in the nearest common ancestor that needs it. Makes composables reusable and testable.
[Source: State in Compose — developer.android.com](https://developer.android.com/develop/ui/compose/state-hoisting)

### Stability (Compose)
A property of types that lets the Compose compiler skip unchanged inputs during recomposition. Primitives and immutable `data class`es are stable; `var` properties and stdlib `List` are not.
[Source: Compose stability — developer.android.com](https://developer.android.com/develop/ui/compose/performance/stability)

### ViewHolder
A small class in `RecyclerView` that caches `findViewById` lookups for one list row, so binding data is a cheap property set rather than a view-tree search.
[Source: RecyclerView — developer.android.com](https://developer.android.com/develop/ui/views/layout/recyclerview)

### DiffUtil
A utility that computes the minimal set of `notifyItem*` changes between two lists using Myers' diff algorithm. Powers `ListAdapter`/`PagingDataAdapter`.
[Source: DiffUtil reference — developer.android.com](https://developer.android.com/reference/androidx/recyclerview/widget/DiffUtil)

---

## Android versions (quick reference)

Most behavior changes in Android map to **API levels**. Targeting a higher API level (`targetSdk`) enables you to ship the latest UX — and subjects you to the latest restrictions.

| Version | API | Notable changes |
|---|---|---|
| Oreo | 26 | Background execution limits, notification channels |
| Pie | 28 | Cleartext HTTP off by default, foreground service permission |
| 10 | 29 | Scoped storage, system dark theme |
| 11 | 30 | Package visibility, one-time permissions |
| 12 | 31 | PendingIntent mutability flag, splash screen, approximate location |
| 13 | 33 | `POST_NOTIFICATIONS`, themed app icons, per-app language |
| 14 | 34 | Foreground service types required, partial photo access |
| 15 | 35 | Edge-to-edge by default, 16 KB page size support |

[Source: Platform release notes — developer.android.com](https://developer.android.com/about/versions)
