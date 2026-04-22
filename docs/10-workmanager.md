# 10 — WorkManager

`WorkManager` is the **recommended API for deferrable, guaranteed background work**. "Deferrable" means the system can run it when conditions are best; "guaranteed" means it will run even if the app is killed or the device reboots.

## When to use WorkManager

Use it for work that **must eventually complete** but doesn't need to happen at an exact moment:

- Uploading logs, analytics, crash reports
- Syncing data with a server
- Periodic data refresh
- Applying filters or processing images off-thread

**Don't** use it for:
- Instantaneous background tasks tied to the current screen — use a coroutine/`viewModelScope`.
- Exact-time alarms — use `AlarmManager` + `setExact...`.
- Long-running user-perceived work (media playback, navigation) — use a **foreground service**.
- Network operations that must run when data arrives via push — use FCM (Firebase Cloud Messaging).

## How it works under the hood

WorkManager picks the best underlying API available:

- API 23+: `JobScheduler`
- API 14–22: `AlarmManager` + `BroadcastReceiver`

It persists work in a SQLite DB, so it survives reboots and process death.

## Core concepts

- **`Worker`** / **`CoroutineWorker`** — your unit of work. Implement `doWork()`.
- **`WorkRequest`** — scheduled instance: `OneTimeWorkRequest` or `PeriodicWorkRequest`.
- **`Constraints`** — conditions required before running (network, charging, idle, storage).
- **`WorkManager.getInstance(ctx)`** — singleton; enqueue and observe work.
- **Results**: `Result.success(data)`, `Result.retry()`, `Result.failure(data)`.

## A minimal example

```kotlin
class UploadLogsWorker(
    ctx: Context, params: WorkerParameters
) : CoroutineWorker(ctx, params) {

    override suspend fun doWork(): Result = try {
        val path = inputData.getString("path") ?: return Result.failure()
        api.uploadLogs(File(path))
        Result.success()
    } catch (e: IOException) {
        if (runAttemptCount < 3) Result.retry() else Result.failure()
    }
}

// Enqueue
val request = OneTimeWorkRequestBuilder<UploadLogsWorker>()
    .setConstraints(
        Constraints.Builder()
            .setRequiredNetworkType(NetworkType.UNMETERED)
            .setRequiresBatteryNotLow(true)
            .build()
    )
    .setInputData(workDataOf("path" to file.absolutePath))
    .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 30, TimeUnit.SECONDS)
    .build()

WorkManager.getInstance(context).enqueue(request)
```

## Periodic work

- Minimum interval: **15 minutes**.
- No exact-time guarantees — the system bundles periodic work with other jobs.

```kotlin
val sync = PeriodicWorkRequestBuilder<SyncWorker>(
    repeatInterval = 6, repeatIntervalTimeUnit = TimeUnit.HOURS,
    flexTimeInterval = 30, flexTimeIntervalUnit = TimeUnit.MINUTES, // run in last 30 min of window
).setConstraints(unmeteredNetwork).build()

WorkManager.getInstance(ctx).enqueueUniquePeriodicWork(
    "daily-sync",
    ExistingPeriodicWorkPolicy.KEEP,
    sync,
)
```

## Unique work

To avoid enqueuing duplicates:
```kotlin
WorkManager.getInstance(ctx).enqueueUniqueWork(
    "upload-$userId",
    ExistingWorkPolicy.REPLACE,  // or KEEP / APPEND / APPEND_OR_REPLACE
    request,
)
```

## Chaining

Run work in a sequence or parallel with dependencies:
```kotlin
WorkManager.getInstance(ctx)
    .beginWith(listOf(filterA, filterB))   // parallel
    .then(compress)
    .then(upload)
    .enqueue()
```
Output of one worker flows into the next via `Data`.

## Observing work

```kotlin
WorkManager.getInstance(ctx)
    .getWorkInfoByIdLiveData(request.id)
    .observe(this) { info ->
        when (info.state) {
            WorkInfo.State.SUCCEEDED -> { val out = info.outputData }
            WorkInfo.State.FAILED, WorkInfo.State.CANCELLED -> {}
            else -> {}
        }
    }

// Or: getWorkInfoByIdFlow / getWorkInfosByTagFlow
```

## Long-running / expedited work

- **Expedited work** (API 31+ opt-in): runs ASAP with foreground-service-level priority; quota-limited.
  ```kotlin
  OneTimeWorkRequestBuilder<MyWorker>()
      .setExpedited(OutOfQuotaPolicy.RUN_AS_NON_EXPEDITED_WORK_REQUEST)
      .build()
  ```
- **Foreground work** for long jobs: override `getForegroundInfo()` in your Worker to show a notification.

## Input / Output `Data`

`Data` is a typed Bundle with a **10 KB size cap**. For larger payloads, pass a URI/path and read the file inside the worker.

## Custom `WorkerFactory` (DI with Hilt)

Hilt has first-class support:
```kotlin
@HiltWorker
class SyncWorker @AssistedInject constructor(
    @Assisted ctx: Context,
    @Assisted params: WorkerParameters,
    private val repo: Repository,
) : CoroutineWorker(ctx, params) { ... }
```

And in `Application`:
```kotlin
@HiltAndroidApp
class App : Application(), Configuration.Provider {
    @Inject lateinit var workerFactory: HiltWorkerFactory
    override val workManagerConfiguration: Configuration
        get() = Configuration.Builder().setWorkerFactory(workerFactory).build()
}
```

## Testing

- **`WorkManagerTestInitHelper`** — synchronously run workers with fake driver.
- **`TestListenableWorkerBuilder`** — construct a worker in isolation, then call `.startWork().get()`.

## Common pitfalls

- Using WorkManager for "must run **now**" tasks — that's not what it's for.
- Exceeding 10 KB `Data` — use file paths + a content URI.
- Not setting a `BackoffPolicy` — default retries are aggressive.
- Scheduling duplicates instead of using `enqueueUnique...`.
- Assuming periodic work fires at exact intervals — it doesn't.
- Doing heavy work in the constructor/`getForegroundInfo` — keep them fast.

## Interview questions

- WorkManager vs `AlarmManager` vs a plain coroutine — when is each appropriate?
- How does WorkManager survive process death and reboots?
- Explain `OneTimeWorkRequest`, `PeriodicWorkRequest`, chaining.
- What's the difference between `KEEP`, `REPLACE`, `APPEND` policies?
- How do expedited jobs differ from regular ones?
- How do you pass data into and out of a `Worker`? What's the size limit?
- How do you inject dependencies into a Worker with Hilt?

## Sources

- WorkManager guide: https://developer.android.com/topic/libraries/architecture/workmanager
- Define work requests: https://developer.android.com/topic/libraries/architecture/workmanager/how-to/define-work
- Chained work: https://developer.android.com/topic/libraries/architecture/workmanager/how-to/chain-work
- Long-running / expedited work: https://developer.android.com/topic/libraries/architecture/workmanager/how-to/long-running
- WorkManager + Hilt: https://developer.android.com/training/dependency-injection/hilt-jetpack#workmanager
- Testing WorkManager: https://developer.android.com/topic/libraries/architecture/workmanager/how-to/testing-worker-impl
- Guide to background work: https://developer.android.com/guide/background
