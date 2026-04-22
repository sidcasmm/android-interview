# 12 — BroadcastReceivers

A **BroadcastReceiver** lets an app respond to system-wide or app-wide event broadcasts. Think: "the device just connected to power," "airplane mode changed," "my app posted an internal event." Broadcasts are Android's publish-subscribe mechanism.

## Two categories

- **System broadcasts** — sent by Android: `ACTION_BOOT_COMPLETED`, `ACTION_POWER_CONNECTED`, `ACTION_TIMEZONE_CHANGED`, etc.
- **Custom broadcasts** — sent by your app (or others) via `sendBroadcast(intent)`.

Broadcasts are delivered **asynchronously** to all matching receivers. A receiver's `onReceive` runs on the **main thread**, briefly (10-second limit) — if you need more time, use `goAsync()` or schedule a `WorkManager` job.

## Two registration modes

### 1. Manifest-declared (static)
```xml
<receiver android:name=".MyReceiver" android:exported="false">
    <intent-filter>
        <action android:name="com.example.MY_CUSTOM_ACTION"/>
    </intent-filter>
</receiver>
```

Since **Android 8 (Oreo)**, most **implicit** system broadcasts cannot be declared in the manifest — the app must be running. Exceptions are listed in the [implicit broadcast exceptions](https://developer.android.com/guide/components/broadcast-exceptions) (boot completed, locale changed, a few others).

### 2. Context-registered (dynamic)
```kotlin
private val charging = object : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        val action = intent.action
        // handle
    }
}

override fun onStart() {
    super.onStart()
    val filter = IntentFilter().apply {
        addAction(Intent.ACTION_POWER_CONNECTED)
        addAction(Intent.ACTION_POWER_DISCONNECTED)
    }
    // Android 13+ requires RECEIVER_EXPORTED or RECEIVER_NOT_EXPORTED
    ContextCompat.registerReceiver(
        this, charging, filter, ContextCompat.RECEIVER_NOT_EXPORTED
    )
}

override fun onStop() {
    super.onStop()
    unregisterReceiver(charging)
}
```

### Android 13 (API 33) requirement
`registerReceiver()` for non-system broadcasts must pass **`RECEIVER_EXPORTED` or `RECEIVER_NOT_EXPORTED`** — forgetting this crashes on 33+. Use `ContextCompat.registerReceiver()` so the flag is applied correctly pre-33.

## Sending broadcasts

```kotlin
val intent = Intent("com.example.NEW_MESSAGE").apply {
    setPackage(packageName)   // keep it internal for safety
    putExtra("id", messageId)
}
sendBroadcast(intent)
```

- **`sendBroadcast`** — normal, async, unordered.
- **`sendOrderedBroadcast`** — delivered one at a time; each receiver can abort or modify.
- **`sendStickyBroadcast`** — deprecated (removed in API 21 for most cases).
- **`LocalBroadcastManager`** — **deprecated**; use `Flow`, `StateFlow`, or `LiveData` for in-process pub/sub.

## Security

- **`android:exported="false"`** unless you *intend* to accept external broadcasts. Required explicit on API 31+.
- **Signature-protected permissions** for broadcasts shared only between your apps:
  ```xml
  <permission android:name="com.example.permission.MY_RECEIVER" android:protectionLevel="signature"/>
  ```
  Then: `sendBroadcast(intent, "com.example.permission.MY_RECEIVER")`.
- **Scope with `setPackage(packageName)`** for internal broadcasts.
- Never trust `intent.extras` from an external broadcast without validation.

## `goAsync()` — more time in `onReceive`

Default: `onReceive` must finish within ~10 seconds. If you need longer:

```kotlin
override fun onReceive(context: Context, intent: Intent) {
    val pending = goAsync()
    CoroutineScope(Dispatchers.IO).launch {
        try { doWork() } finally { pending.finish() }
    }
}
```

Even then, the window is limited (~30s). For anything substantial, enqueue `WorkManager`.

## Common system actions

| Action | Delivered when |
|---|---|
| `ACTION_BOOT_COMPLETED` | Device finished booting (requires `RECEIVE_BOOT_COMPLETED`) |
| `ACTION_TIMEZONE_CHANGED` | Timezone changed |
| `ACTION_LOCALE_CHANGED` | Device locale changed |
| `ACTION_POWER_CONNECTED` / `ACTION_POWER_DISCONNECTED` | Charger plug/unplug |
| `ACTION_BATTERY_LOW` / `ACTION_BATTERY_OKAY` | Battery crosses threshold |
| `ACTION_AIRPLANE_MODE_CHANGED` | Airplane mode toggled |
| `ACTION_MY_PACKAGE_REPLACED` | Your app was updated |

### Deprecated / restricted
- **`CONNECTIVITY_CHANGE`** — unreliable for modern apps; use `ConnectivityManager.NetworkCallback`.

## Patterns: what receivers are good (and bad) for

- ✅ Waiting for boot → enqueue work.
- ✅ Widget updates.
- ✅ Cross-app messaging with signature permissions.
- ❌ General in-app events — use Flow/SharedFlow.
- ❌ Anything requiring low latency and guaranteed delivery — use Binder IPC or a proper message bus.

## Common pitfalls

- Doing heavy work in `onReceive` without `goAsync` → ANR.
- Forgetting to unregister a context-registered receiver → leak.
- Declaring an implicit system broadcast in the manifest on O+ → silently never fires (outside the exemption list).
- Missing `RECEIVER_EXPORTED`/`NOT_EXPORTED` on API 33+ → crash.
- Exporting a receiver by accident → security hole.
- Using `LocalBroadcastManager` in new code.

## Interview questions

- What's a BroadcastReceiver? Name the two registration modes.
- What changed in Oreo for manifest-declared broadcasts?
- What's `goAsync()` and when would you use it?
- How do you protect a custom broadcast from being received by other apps?
- Why is `LocalBroadcastManager` deprecated? What replaces it?
- How do ordered broadcasts differ from regular ones?
- What's the requirement for `registerReceiver` on Android 13+?

## Sources

- Broadcasts overview: https://developer.android.com/develop/background-work/background-tasks/broadcasts
- Implicit broadcast exceptions: https://developer.android.com/guide/components/broadcast-exceptions
- Behavior changes: Android 13 (receiver export flag): https://developer.android.com/about/versions/13/behavior-changes-13#runtime-receivers
- BroadcastReceiver reference: https://developer.android.com/reference/android/content/BroadcastReceiver
- Security tips — intents: https://developer.android.com/privacy-and-security/security-tips#IntentsAndBroadcasts
