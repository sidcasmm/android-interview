# 02 — Activity Lifecycle

An **Activity** is a single, focused thing the user can do — essentially one screen. The system drives its lifecycle as the user navigates, the device rotates, or resources run low. Getting this right is foundational to Android.

## The six core callbacks

```
onCreate() ──► onStart() ──► onResume() ──► [RUNNING]
                 ▲             │
                 │             ▼
              onRestart()   onPause() ──► onStop() ──► onDestroy()
```

| Callback | When it fires | Typical work |
|---|---|---|
| `onCreate(Bundle?)` | Activity first created | Inflate layout, bind views, observe ViewModel, one-time init |
| `onStart()` | Activity becoming visible | Start UI-related updates you'd pause in `onStop` |
| `onResume()` | Activity in foreground, has focus | Start animations, camera, sensors, exclusive resources |
| `onPause()` | Losing focus but still partially visible | Pause animations; save ephemeral state; **keep it lightweight — the next activity can't start until this returns** |
| `onStop()` | No longer visible | Release expensive resources; commit DB writes |
| `onDestroy()` | Activity being destroyed (finished or recreated) | Final cleanup |
| `onRestart()` | Coming back to foreground from stopped | Re-initialize anything released in `onStop` |

### What actually goes in each callback

**`onCreate(savedInstanceState)`** — fires once per instance. Everything that must exist before the user sees anything:
```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    binding = ActivityMainBinding.inflate(layoutInflater)
    setContentView(binding.root)
    setupToolbar()
    setupRecyclerView()               // adapter, layout manager, listeners

    // Observe ViewModel — collection is lifecycle-scoped so it's safe here
    lifecycleScope.launch {
        repeatOnLifecycle(Lifecycle.State.STARTED) {
            viewModel.uiState.collect(::render)
        }
    }
}
```
Rules:
- **No heavy I/O.** Don't read from disk, DB, or network synchronously — you'll block the first frame.
- **`savedInstanceState`** is non-null when the activity is recreated (rotation, process death). Use it to restore ephemeral UI like scroll position.
- **Avoid `findViewById`** repeatedly — cache in `onCreate`, either via view binding or manual lookup.

**`onStart()`** — activity is now visible but not yet interactive. Runs every time the activity transitions from stopped → visible (not just the first time):
```kotlin
override fun onStart() {
    super.onStart()
    locationClient.requestUpdates(listener)   // visible → start location
    registerReceiver(networkReceiver, filter)
}
```

**`onResume()`** — activity has input focus and is fully interactive. The place for exclusive resources (camera, sensors, media) and "running" work:
```kotlin
override fun onResume() {
    super.onResume()
    cameraPreview.start()         // exclusive hardware
    sensorManager.registerListener(sensorListener, gyro, SENSOR_DELAY_GAME)
    analytics.logScreenView("home")
}
```
Remember: a translucent dialog on top sends you to `onPause` but *not* `onStop` — the activity is still visible. If you're holding the camera hardware, you'd release it in `onPause`, not wait for `onStop`.

**`onPause()`** — the "next activity is starting" signal. Must return **fast** — the next screen can't start until it does:
```kotlin
override fun onPause() {
    super.onPause()
    cameraPreview.stop()          // release exclusive hardware
    sensorManager.unregisterListener(sensorListener)
    // DO NOT: expensive DB writes, network flushes, analytics batching
}
```
Common bug: doing disk I/O or analytics flushes here makes the app feel slow when switching screens.

**`onStop()`** — no longer visible. Heavy cleanup goes here:
```kotlin
override fun onStop() {
    super.onStop()
    locationClient.removeUpdates(listener)
    unregisterReceiver(networkReceiver)
    if (binding.form.isDirty) viewModel.saveDraft()   // safe to do heavier writes now
}
```

**`onDestroy()`** — last chance. Runs only if `isFinishing()` or the activity is being recreated. **Not guaranteed** if the system kills the process. Use it for final teardown of things that survived `onStop`:
```kotlin
override fun onDestroy() {
    if (isFinishing) {
        analytics.flushAll()
    }
    super.onDestroy()
}
```

**`onRestart()`** — called before `onStart` when returning from stopped (the user came back). Rarely overridden; most "come back alive" code belongs in `onStart`.

### Example: end-to-end scenarios

**User opens app, rotates phone, presses home, comes back, finishes activity:**
```
onCreate → onStart → onResume                     # app open
[ROTATE]
onPause → onStop → onDestroy                      # old instance destroyed
onCreate(saved) → onStart → onResume              # new instance with savedInstanceState
[HOME]
onPause → onStop                                  # backgrounded, instance kept
[OPEN FROM RECENTS]
onRestart → onStart → onResume                    # instance resumed
[BACK / finish()]
onPause → onStop → onDestroy                      # gone
```

**User in activity, a translucent dialog opens:**
```
onPause                                           # loses focus but still visible
[DIALOG DISMISSED]
onResume                                          # NO onStart — never stopped
```

## States

- **Resumed (running)** — in foreground, receiving input.
- **Paused** — partially obscured (dialog, translucent activity). Still alive, not interactive.
- **Stopped** — completely hidden. Instance preserved, but may be killed by the system.
- **Destroyed** — gone. Must be recreated from scratch.

## Configuration changes

By default, Android **destroys and recreates** the activity on config change (rotation, locale, theme, night mode, display size). The entire lifecycle reruns: `onPause → onStop → onDestroy → onCreate → onStart → onResume`.

### Three strategies for surviving config changes

1. **`onSaveInstanceState(Bundle)`** — for small UI state (text in fields, scroll position). Restored in `onCreate` or `onRestoreInstanceState`.
2. **`ViewModel`** — the correct home for non-trivial UI data. Outlives config changes because it's scoped to the `ViewModelStore`, not the activity instance. (See [08](08-viewmodel-livedata.md).)
3. **`android:configChanges` in manifest** — tells the system *you* will handle specific changes. `onConfigurationChanged()` fires instead of recreation. **Use sparingly** — easy to get wrong (resource qualifiers don't re-apply automatically).

```kotlin
override fun onSaveInstanceState(outState: Bundle) {
    super.onSaveInstanceState(outState)
    outState.putInt("scroll_y", recyclerView.computeVerticalScrollOffset())
}

override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    val scrollY = savedInstanceState?.getInt("scroll_y") ?: 0
    // restore
}
```

> `onSaveInstanceState` also runs when the system may kill the process (backgrounding under memory pressure) — not just on rotation.

## Process death

When your app is in the background, the system may **kill the process** to reclaim memory. On return:

1. A fresh process is started.
2. Your activity is recreated with the saved `Bundle` from `onSaveInstanceState`.
3. `ViewModel` is **NOT** restored (it's in-memory); use **`SavedStateHandle`** to survive process death.

```kotlin
class MyViewModel(private val state: SavedStateHandle) : ViewModel() {
    val query: StateFlow<String> = state.getStateFlow("query", "")
    fun setQuery(q: String) { state["query"] = q }
}
```

## Lifecycle-aware components

Instead of manually wiring callbacks, observe the activity's lifecycle:

```kotlin
class MyLocationObserver(
    private val context: Context
) : DefaultLifecycleObserver {
    override fun onStart(owner: LifecycleOwner) { /* start updates */ }
    override fun onStop(owner: LifecycleOwner) { /* stop updates */ }
}

// In Activity:
lifecycle.addObserver(MyLocationObserver(this))
```

`lifecycleScope.launch {}` / `repeatOnLifecycle(Lifecycle.State.STARTED) {}` are the modern, safe ways to collect flows in UI — they auto-cancel when the lifecycle falls below the specified state.

## `onPause` vs `onStop` — a common confusion

- `onPause`: still visible (e.g., a dialog is on top). Keep it **fast**.
- `onStop`: no longer visible. Do heavier cleanup here.

## Finish vs. back button vs. recents

- **Back button** → `onPause → onStop → onDestroy`; activity popped off the stack.
- **Home / recents** → `onPause → onStop` (instance kept). Coming back: `onRestart → onStart → onResume`.
- **`finish()`** → same as back for the current activity.

## Common pitfalls

- **Using `onPause` for heavy writes** — blocks the next activity's launch.
- **Keeping Activity references in singletons** — classic leak.
- **Forgetting `super.onCreate(savedInstanceState)`** → crash.
- **Relying on `onDestroy`** — not guaranteed to run if the process is killed.
- **Not using `repeatOnLifecycle`** when collecting hot flows — you'll leak coroutines or miss updates.

## Interview questions

- Draw and explain the activity lifecycle.
- What's the difference between `onPause` and `onStop`?
- How do you survive a configuration change? A process death?
- When is `onDestroy` not called?
- What's `SavedStateHandle` for — and why isn't `ViewModel` enough?
- What happens if you put a long network call in `onCreate`?

## Sources

- Activity lifecycle guide: https://developer.android.com/guide/components/activities/activity-lifecycle
- Handling configuration changes: https://developer.android.com/guide/topics/resources/runtime-changes
- Saving UI states: https://developer.android.com/topic/libraries/architecture/saving-states
- Lifecycle-aware components: https://developer.android.com/topic/libraries/architecture/lifecycle
- `repeatOnLifecycle` deep dive: https://medium.com/androiddevelopers/a-safer-way-to-collect-flows-from-android-uis-23080b1f8bda

### Further reading
- [Understanding onCreate, onStart, and onResume (Srushti Shitole, Medium)](https://medium.com/@srushtishitole52/understanding-oncreate-onstart-and-onresume-in-the-android-activity-lifecycle-d1bde184a300)
- [Activity Lifecycle and Various Scenarios (Ramadan Sayed, Medium)](https://medium.com/@ramadan123sayed/understanding-android-activities-lifecycle-and-various-scenarios-bd573f61b5e8)
- [Understanding Activity Lifecycle for Beginners (Richa Sharma, Globant / Medium)](https://medium.com/globant/android-understanding-activity-lifecycle-for-beginners-part-1-dfa4adae715f)
- [Android Activity Lifecycle (MindOrks)](https://blog.mindorks.com/android-activity-lifecycle/)
- [Stages of the Activity lifecycle — codelab](https://developer.android.com/codelabs/basic-android-kotlin-compose-activity-lifecycle)
