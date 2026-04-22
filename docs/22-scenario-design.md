# 22 — Scenario & System Design

Senior-level Android interviews lean heavily on design prompts: "how would you build X?" or "users report Y — how do you investigate?" These test whether you can reason about real constraints (network, lifecycle, memory, offline, concurrency) — not just recite APIs.

## How to approach any Android design prompt

A loose 5-step script interviewers expect you to follow:

1. **Clarify requirements** — functional ("what does it do?") + non-functional ("offline? low-end devices? scale?"). Ask about traffic, cost, timeline.
2. **Sketch the architecture** — layers (UI → domain → data), key classes, data flow.
3. **Identify the hard problems** — usually: lifecycle, offline, concurrency, consistency, battery.
4. **Pick tradeoffs explicitly** — "I'd use Room + WorkManager because…" Interviewers score tradeoff reasoning, not the "correct" answer.
5. **Close the loop** — testing, monitoring, failure modes.

> Always say what you're deferring: "I'll ignore auth / analytics / A11y for now unless you want to go there."

---

## 1) Design an offline-first feed (news/social)

**Requirements to clarify**: read-only or writable? Pagination size? Stale data acceptable? Push updates?

### Architecture
```
 UI (Compose)
   ↓ StateFlow<PagingData<Post>>
 ViewModel
   ↓
 PostRepository  ──► Room (source of truth)
       │
       └──► Retrofit (remote) ──► RemoteMediator (prefetch/sync)
```

### Key decisions
- **Single source of truth = Room.** UI only reads from Room. Network writes into Room.
- **Paging 3 + RemoteMediator** — unified loading states across DB + network.
- **Conflict resolution**: last-write-wins on server; on the client, server response overwrites local.
- **Freshness**: a `last_fetched_at` per page; refresh when stale (pull-to-refresh or > N minutes old).
- **Background sync**: periodic `WorkManager` job with unmetered network constraint.
- **Push updates**: FCM data messages trigger a sync job; silently refresh affected pages.

### Failure modes
- Offline on first launch → show empty/error state with retry; no cached data yet.
- Server returns 500 on pagination → keep current list, surface error snackbar.
- Stale writes (user liked, went offline) → outbox table with pending mutations, retried by WorkManager.

### Interview red flags to avoid
- Caching in memory only.
- Letting UI hit the network directly.
- Using `GlobalScope` for "background sync".

---

## 2) Design an image downloader with disk + memory cache

Think: what Coil/Glide/Picasso do internally.

### Components
- **LRU memory cache** (`LruCache<Key, Bitmap>`) — size = ~⅛ of max heap.
- **Disk cache** (DiskLruCache or OkHttp cache) — size bounded; respects HTTP cache headers.
- **Decoder** — decode at target size (`inSampleSize`); avoid wasting RAM.
- **Request manager** — deduplicates concurrent requests for the same URL, cancels on detach.
- **Lifecycle-aware binding** — cancel when the `ImageView` is detached or activity stops.

### Key request flow
```
get(url, size)
  → memory cache hit? return bitmap
  → disk cache hit? decode at size → put in mem cache → return
  → network: download → write disk → decode → put in mem cache → return
```

### Tradeoffs
- **Bitmap pooling** to reduce GC pressure (Glide does this; Coil uses hardware bitmaps on newer APIs).
- **Hardware bitmaps** (`Bitmap.Config.HARDWARE`) for read-only views — less GPU upload cost, no mutation.
- **Target size matters** — decoding a 4K photo for a 200dp thumbnail wastes 50× memory. Use `inSampleSize` or resource-resolution libraries.

### Failure modes
- OOM on low-end devices → size cache proportionally to heap.
- Scroll jank: run decode off main; post to main only for `setImageBitmap`.
- Cache poisoning / wrong aspect ratio: key includes size + transformation.

---

## 3) Design a chat app (1:1, real-time)

### Components
- **Transport**: WebSocket (OkHttp/Scarlet) or gRPC streaming; fallback to FCM for offline receipt.
- **Local store**: Room — `messages`, `conversations`, `outbox`.
- **Outbox pattern** — user-sent messages go to `outbox` first; background coroutine streams to server; on ACK, mark delivered.
- **Paging**: load most recent N messages; page older on scroll.
- **Read receipts**: separate lightweight event stream.
- **Presence / typing**: transient; SharedFlow, don't persist.

### Consistency concerns
- Use **server-assigned IDs** for messages, but have a **client UUID** for deduplication (same message retried after network blip).
- Clock skew: show server-side timestamps, not client.
- Ordering: order by server sequence, not send-time.

### Lifecycle
- Foreground: open WS.
- Backgrounded: close WS after N seconds of idle, rely on FCM for incoming.
- Reconnect on app resume; fetch missed messages since last-known sequence.

### Failure modes
- WS drops mid-conversation → auto-reconnect with exponential backoff + jitter.
- User sends while offline → outbox queue; visible "sending…" state.
- Duplicate delivery → dedupe on client UUID.

---

## 4) Design pull-to-refresh paginated list

### Stack
- `LazyColumn` / `RecyclerView` + Paging 3.
- `SwipeRefreshLayout` (views) or `PullRefreshIndicator` (Compose).

### Flow
- `PagingData<Post>` collected into UI.
- Pull-to-refresh calls `pagingAdapter.refresh()` → `PagingSource.load(REFRESH)`.
- Loading states surfaced via `LoadState` (Loading / Error / NotLoading) to show inline spinners and retry chips.

### Subtle details
- **Preserve scroll position** on refresh: Paging 3 does this by default; `LazyColumn` needs stable keys (`items(posts, key = { it.id })`).
- **Empty states**: distinguish "loading", "empty result", "error" — three different UI branches.
- **Cold cache**: show previously cached items while refreshing; don't clear-then-load.

---

## 5) Users report the app is slow to start — diagnose

Structured walkthrough of your [performance](19-performance.md) toolkit:

1. **Distinguish cold / warm / hot start** from Play Console vitals or macrobenchmark.
2. **Reproduce locally** on a release build — `adb shell am start -W` gives TotalTime.
3. **Trace** with Android Studio Profiler → System Trace. Look for:
   - Time spent in `Application.onCreate` (library init).
   - Time in first Activity `onCreate`.
   - Layout inflation / first-frame measure.
4. **Fix candidates**:
   - Move non-critical init off main (App Startup + `Initializer`).
   - Remove synchronous DB/SharedPreferences reads.
   - Generate a **Baseline Profile** for the startup journey.
   - Lazy-load libraries you don't need on launcher start.
5. **Verify with macrobenchmark** on a target device.

---

## 6) App crashes or shows stale data on rotation — diagnose

Likely suspects, in order:

- **No `savedInstanceState` restoration** — scroll position resets, text fields empty.
- **ViewModel with config-changes-handled wrongly** — `android:configChanges` catches rotation but doesn't reapply resource qualifiers.
- **Leak**: activity reference held in a static/singleton; rotate = new instance added, old one leaks. Confirm with LeakCanary.
- **Fragment with `this` as lifecycle owner** instead of `viewLifecycleOwner` → double observers after rotation, stale data.
- **`lateinit var binding`** reused across `onDestroyView` → crash on re-create.
- **Process death** (if killed while backgrounded): missing `SavedStateHandle` → data loss.

---

## 7) Design offline write-sync (e.g., notes app)

### Pattern: outbox + pull-reconcile
1. User edits → write locally to Room with `is_dirty = true` and `updated_at = now()`.
2. Background `WorkManager` flushes dirty rows to server.
3. On success, clear `is_dirty` and update `server_version`.
4. On pull, compare server version vs local; if both changed → **conflict**.

### Conflict resolution options
- **Last-write-wins** — simple, risks data loss.
- **CRDT / operational transform** — complex, right for collab editing.
- **User-facing merge prompt** — safer for high-value data.

### Edge cases
- User creates while offline → client UUID; server assigns real ID on sync; update foreign keys locally.
- Delete + edit race → tombstones with timestamps.

---

## 8) Design in-app video playback

### Stack
- **ExoPlayer / Media3** (`androidx.media3`) — adaptive streaming (HLS/DASH), DRM, caching.
- **Lifecycle-aware player** — release in `onStop` (API 24+ picture-in-picture) or `onDestroy`.
- **Foreground service** for background playback (with `MediaSessionCompat` / `MediaSession`).

### Interview gotchas
- **Don't use** `VideoView` for anything non-trivial — no adaptive streaming, no buffering hooks.
- **ExoPlayer is NOT thread-safe** — always call from main.
- Handle audio focus changes (calls, notifications ducking).
- Preload next video for snappy scroll-to-play feeds.

---

## 9) Design a long-running upload (e.g., 2GB video to server)

- **Foreground service** with ongoing notification (Android 14+ needs `dataSync` type).
- **Resumable uploads** — chunk the file; checkpoint last uploaded byte; resume on failure.
- **Retry policy** — exponential backoff; cap retries; distinguish transient (network) from permanent (4xx).
- **Progress to UI** — StateFlow or LocalBroadcastManager replacement (shared repository).
- **User cancellation** — stop service + clean up partial uploads.
- **Don't use WorkManager alone** for foreground-visible progress — use foreground service for UX, but WorkManager's expedited work for quick ones.

---

## 10) Users complain the app drains battery

Systematic investigation:

- **Battery Historian** — when does usage spike?
- **Look for**:
  - Frequent wakelocks / `PowerManager` abuse.
  - `requestLocationUpdates` with `PRIORITY_HIGH_ACCURACY` in background.
  - Polling instead of push (FCM).
  - WakefulBroadcastReceiver legacy code.
  - Short `AlarmManager` intervals (< 15 min).
- **Fixes**:
  - `WorkManager` with constraints (network, charging, idle).
  - `FusedLocationProviderClient` with `BALANCED_POWER_ACCURACY` when possible.
  - Batch requests.
  - Stop foreground services when done.
  - Respect Doze and App Standby.

---

## 11) App feature needs to wait for user to be on Wi-Fi AND charging

Straight `WorkManager` constraints:
```kotlin
Constraints.Builder()
    .setRequiredNetworkType(NetworkType.UNMETERED)
    .setRequiresCharging(true)
    .setRequiresBatteryNotLow(true)
    .build()
```
If timing is opportunistic (once a day at most), add `setRequiresDeviceIdle(true)` so it runs during maintenance windows — maximum battery friendliness.

---

## 12) Real-time updates without WebSockets

Options by constraint:
- **Server-Sent Events (SSE)** — HTTP-based, unidirectional, cheap.
- **FCM data messages** → in-app refresh.
- **Polling** — simplest; exponential backoff when inactive.
- **Long-polling** — hang a request until data arrives; higher cost.

Answer usually: "FCM-triggered refresh + fallback periodic WorkManager sync, because it's battery-efficient and doesn't require always-on connection."

---

## 13) Designing for deep links into a detail screen

- Manifest intent-filter with `ACTION_VIEW` + `BROWSABLE` + `https` scheme.
- Use **App Links** (verified via `assetlinks.json`) so links open directly.
- Navigation component handles route parsing to the right destination; `SafeArgs` for typed params.
- **Authentication**: if user isn't logged in, route to login with the target URI as `SavedStateHandle`; resume after login.
- **Back stack**: deep-linking into detail usually wants a synthesized back stack (`TaskStackBuilder` or Navigation's `setStartDestination` logic).

---

## 14) Feature flagging / staged rollout

- **Remote Config (Firebase)** or **LaunchDarkly / Unleash**.
- Check flags at startup; cache defaults in-app; never block UI on a flag fetch.
- Keep flags **cleanable**: each flag has an owner and a kill date.
- For A/B tests, bucket by stable user ID; log assignment.

---

## 15) Mobile CI/CD considerations

- **Per-PR**: unit tests + lint + ktlint/detekt + instrumentation smoke.
- **Nightly**: full instrumented suite on Firebase Test Lab.
- **Release**: signed AAB → Play internal track → staged rollout (1%, 5%, 20%, 100%).
- **Crash gate**: automatic rollout halt if crash-free % drops.
- **Mapping files** uploaded on every release build (Play Console / Crashlytics).

---

## Scenario-question interview tips

- **Think out loud.** Silence reads as "stuck."
- **State your assumptions.** "Let me assume 100k DAU, 5 MB avatars, iOS and Android parity…"
- **Draw the architecture** (you'll usually have a whiteboard or shared doc).
- **Identify what you'd measure** — metrics show maturity.
- **Acknowledge limits** — "I'd need to look up the exact API here" beats inventing a wrong one.
- **Converge**: after exploring options, pick one and justify.

## Sources

- Guide to app architecture: https://developer.android.com/topic/architecture
- Now in Android sample app (canonical reference): https://github.com/android/nowinandroid
- Paging 3: https://developer.android.com/topic/libraries/architecture/paging/v3-overview
- Media3 / ExoPlayer: https://developer.android.com/media/media3
- WorkManager + connectivity: https://developer.android.com/topic/libraries/architecture/workmanager/how-to/define-work
- Handling data conflicts (sync): https://developer.android.com/training/data-storage/room/sync-files
- Firebase Cloud Messaging: https://firebase.google.com/docs/cloud-messaging
- Play Console app vitals: https://developer.android.com/quality
