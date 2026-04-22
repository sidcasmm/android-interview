# 11 — Services

A **Service** is an application component that runs in the background **without a UI**. It's used for long-running operations or IPC. Over the last several Android versions, services have been heavily restricted to preserve battery — understanding modern constraints is crucial.

## Three kinds of services

| Type | How it runs | Lifetime tied to |
|---|---|---|
| **Started service** | `startService(intent)` / `startForegroundService(intent)` | Until `stopSelf()` or `stopService()` |
| **Bound service** | `bindService(intent, conn, flags)` | Until no clients are bound |
| **Foreground service** | A started service that calls `startForeground(...)` | Same, but with an ongoing notification |

A service can be both started and bound.

## Service lifecycle

```
Started:
  onCreate() → onStartCommand() → (running) → onDestroy()

Bound:
  onCreate() → onBind() → (bound) → onUnbind() → onDestroy()
```

- `onStartCommand` returns a flag:
  - `START_STICKY` — recreate without redelivering intent (media player style).
  - `START_NOT_STICKY` — don't recreate (most jobs).
  - `START_REDELIVER_INTENT` — recreate and redeliver the last intent (uploads).

## Services still run on the main thread

**This surprises people.** A plain `Service` runs on the main thread. You must spawn your own thread/coroutine inside it. If you don't, you'll ANR.

## Background execution limits (Android 8.0+)

- Background apps can't start regular services freely. Attempting `startService()` from the background → `IllegalStateException` (on 8.0+).
- Use **`startForegroundService()`** + call `startForeground()` within **5 seconds**. Failure → ANR + crash.
- Or use `WorkManager` for deferrable work.

### Android 12 (API 31) — foreground service launch restrictions
You can't start a foreground service from the background, with limited exceptions (widgets, Bluetooth device connections, etc.). Check the [exemption list](https://developer.android.com/about/versions/12/foreground-services).

### Android 14 (API 34) — foreground service types
You **must** declare a `foregroundServiceType` for each foreground service in the manifest, and request the corresponding permission:

```xml
<uses-permission android:name="android.permission.FOREGROUND_SERVICE"/>
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_DATA_SYNC"/>

<service
    android:name=".UploadService"
    android:foregroundServiceType="dataSync"
    android:exported="false"/>
```

Types: `camera`, `connectedDevice`, `dataSync`, `health`, `location`, `mediaPlayback`, `mediaProjection`, `microphone`, `phoneCall`, `remoteMessaging`, `shortService`, `specialUse`, `systemExempted`.

## Foreground service example

```kotlin
class UploadService : Service() {

    private val scope = CoroutineScope(SupervisorJob() + Dispatchers.IO)

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        startForeground(NOTIFICATION_ID, buildNotification())
        scope.launch {
            try { uploader.upload() } finally { stopSelf() }
        }
        return START_REDELIVER_INTENT
    }

    override fun onBind(intent: Intent?): IBinder? = null

    override fun onDestroy() {
        scope.cancel()
        super.onDestroy()
    }

    private fun buildNotification(): Notification {
        val channel = NotificationChannel(CHANNEL_ID, "Uploads", NotificationManager.IMPORTANCE_LOW)
        getSystemService(NotificationManager::class.java).createNotificationChannel(channel)
        return NotificationCompat.Builder(this, CHANNEL_ID)
            .setContentTitle("Uploading…")
            .setSmallIcon(R.drawable.ic_upload)
            .setOngoing(true)
            .build()
    }
}
```

Start it from an activity or app context:
```kotlin
ContextCompat.startForegroundService(
    context, Intent(context, UploadService::class.java)
)
```

## Bound services

Used when other components (activities, other services, other apps) need to talk to the service.

### Local binding (same process)
```kotlin
class CounterService : Service() {
    private val binder = LocalBinder()
    inner class LocalBinder : Binder() { fun service(): CounterService = this@CounterService }
    override fun onBind(intent: Intent?): IBinder = binder
    var count = 0; private set
    fun inc() { count++ }
}

// Client:
private val conn = object : ServiceConnection {
    override fun onServiceConnected(name: ComponentName?, binder: IBinder?) {
        val service = (binder as CounterService.LocalBinder).service()
    }
    override fun onServiceDisconnected(name: ComponentName?) {}
}
bindService(Intent(this, CounterService::class.java), conn, Context.BIND_AUTO_CREATE)
```

### Cross-process (IPC)
- **Messenger** — simpler; queue of `Message` objects.
- **AIDL** (Android Interface Definition Language) — full RPC with custom parcelable types.
- **Binder** — the underlying IPC mechanism for everything.

## IntentService is deprecated

`IntentService` was removed in API 30+. Replace with:
- **`JobIntentService`** (short-term migration)
- **`WorkManager`** (recommended for most cases)
- **Foreground service** if the user should see it happening

## Services vs WorkManager vs Coroutine

| Need | Use |
|---|---|
| Quick async work tied to a screen | Coroutine in ViewModel |
| Deferrable, guaranteed work | WorkManager |
| User-visible ongoing operation (music, navigation, upload) | Foreground service |
| Exact-time alarm | `AlarmManager` |
| Respond to push | FCM + WorkManager |
| IPC between processes | Bound service + AIDL |

## Common pitfalls

- Starting a foreground service without calling `startForeground()` within 5 seconds → crash + ANR.
- Missing `foregroundServiceType` on API 34+.
- Missing the required foreground-service permission for the type you declare.
- Doing work directly on the service's main thread → ANR.
- Using a service for something WorkManager would do better.
- Forgetting to stop the service (`stopSelf()` or `stopService()`) → drains battery.

## Interview questions

- Compare started, bound, and foreground services.
- Why does a Service run on the main thread?
- How did Oreo/Android 8 change background services?
- What does `startForegroundService()` require within 5 seconds — and what happens if you don't?
- What are foreground service types (API 34+)?
- When would you use an AIDL-backed service?
- Why is `IntentService` deprecated, and what replaces it?

## Sources

- Services overview: https://developer.android.com/develop/background-work/services
- Foreground services: https://developer.android.com/develop/background-work/services/fgs
- Foreground service types (API 34+): https://developer.android.com/about/versions/14/changes/fgs-types-required
- Bound services: https://developer.android.com/develop/background-work/services/bound-services
- AIDL: https://developer.android.com/develop/background-work/services/aidl
- Background execution limits: https://developer.android.com/about/versions/oreo/background
- Foreground service launch restrictions (API 31): https://developer.android.com/about/versions/12/foreground-services
- Guide to background work: https://developer.android.com/guide/background
