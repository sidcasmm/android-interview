# 26 — Notifications & Push (FCM)

Notifications are how apps talk to users when they're elsewhere. Two topics here: **local notifications** (posted from your app's process) and **push notifications** via Firebase Cloud Messaging (FCM), which deliver data from your server to the device.

## Local notifications

### Notification channels (API 26+)

Every notification on Android 8+ must belong to a **channel**. Channels group notifications by category and let the user control them (importance, sound, vibration, DND behavior) *per channel*, not per app.

```kotlin
// Create once, idempotent — safe to call on every app start
val channel = NotificationChannel(
    "messages",                                   // id
    "Direct messages",                            // user-facing name
    NotificationManager.IMPORTANCE_HIGH,          // heads-up, sound, peek
).apply {
    description = "New message notifications"
    enableVibration(true)
}

val manager = context.getSystemService(NotificationManager::class.java)
manager.createNotificationChannel(channel)
```

Importance levels:
- `IMPORTANCE_NONE` — blocked.
- `IMPORTANCE_MIN` — silent, collapsed.
- `IMPORTANCE_LOW` — no sound.
- `IMPORTANCE_DEFAULT` — sound but no heads-up.
- `IMPORTANCE_HIGH` — heads-up card.

### Android 13 (API 33) — `POST_NOTIFICATIONS` runtime permission

```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>
```

Request at runtime like any dangerous permission:
```kotlin
val launcher = registerForActivityResult(ActivityResultContracts.RequestPermission()) { /* ... */ }
if (Build.VERSION.SDK_INT >= 33) launcher.launch(Manifest.permission.POST_NOTIFICATIONS)
```

Without it, `notify()` **silently fails** on 13+. Existing apps targeting older SDKs get a compatibility grant at first post.

### Build & post

```kotlin
val notif = NotificationCompat.Builder(context, "messages")
    .setSmallIcon(R.drawable.ic_notif)
    .setContentTitle("New message from Ada")
    .setContentText("Are we still on for 5pm?")
    .setPriority(NotificationCompat.PRIORITY_HIGH)    // pre-O fallback
    .setAutoCancel(true)
    .setContentIntent(buildOpenIntent())
    .addAction(R.drawable.ic_reply, "Reply", buildReplyIntent())
    .build()

NotificationManagerCompat.from(context).notify(notificationId, notif)
```

### PendingIntents for tap & actions

```kotlin
fun buildOpenIntent(): PendingIntent {
    val intent = Intent(context, MainActivity::class.java).apply {
        flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TASK
        putExtra("conversationId", "abc")
    }
    return PendingIntent.getActivity(
        context, requestCode, intent,
        PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_UPDATE_CURRENT,
    )
}
```

- **`FLAG_IMMUTABLE` is required** on API 31+ unless you explicitly need mutability (inline reply).
- Use a **stable request code** if you want `FLAG_UPDATE_CURRENT` to actually update.
- For deep-linking: use `TaskStackBuilder` or NavDeepLinkBuilder to synthesize a back stack, so Back goes to Home.

### Notification styles

- **BigTextStyle** — expanded long text.
- **BigPictureStyle** — hero image.
- **InboxStyle** — multi-line summary.
- **MessagingStyle** — chat threads; use this for any messaging app (proper avatars, names, replies).
- **MediaStyle** — media controls; integrate with `MediaSession`.
- **DecoratedCustomViewStyle** — custom layout while keeping system chrome.

### Inline reply (direct reply action)

```kotlin
val remoteInput = RemoteInput.Builder("reply_text")
    .setLabel("Reply…")
    .build()

val replyIntent = PendingIntent.getBroadcast(
    context, reqCode, Intent(context, ReplyReceiver::class.java),
    PendingIntent.FLAG_MUTABLE or PendingIntent.FLAG_UPDATE_CURRENT,
)

val action = NotificationCompat.Action.Builder(R.drawable.ic_reply, "Reply", replyIntent)
    .addRemoteInput(remoteInput)
    .build()
```

The receiver reads the reply: `RemoteInput.getResultsFromIntent(intent)?.getCharSequence("reply_text")`. Note this requires `FLAG_MUTABLE` (the system fills in the input).

### Grouping & summary

```kotlin
val group = "messages_from_ada"
val child = NotificationCompat.Builder(context, "messages")
    .setGroup(group)
    // ...
    .build()

val summary = NotificationCompat.Builder(context, "messages")
    .setGroup(group)
    .setGroupSummary(true)
    .setStyle(NotificationCompat.InboxStyle()
        .addLine("Are we still on for 5pm?")
        .setSummaryText("3 new messages"))
    .setSmallIcon(R.drawable.ic_notif)
    .build()
```

### Ongoing / foreground service notifications
- `setOngoing(true)` — can't be swiped away.
- Foreground services post a notification via `startForeground(id, notification)`; see [11](11-services.md).

### Notification badges & conversations
- Conversation shortcuts (API 30+) — bubble the conversation in the Conversations section of Settings. Requires a `ShortcutInfo` and `MessagingStyle`.

---

## Push notifications — Firebase Cloud Messaging (FCM)

FCM lets a backend server push messages to specific devices (by token), topics, or device groups.

### Architecture
```
Your server → FCM → device → your FirebaseMessagingService
```

### Setup
1. Create a Firebase project, add your app package, download `google-services.json` → `app/`.
2. Add the Google Services plugin + `firebase-messaging` dependency.
3. Add a service:

```xml
<service
    android:name=".MyMessagingService"
    android:exported="false">
    <intent-filter>
        <action android:name="com.google.firebase.MESSAGING_EVENT"/>
    </intent-filter>
</service>
```

### Token lifecycle

Each install gets a token identifying the device/app pair.

```kotlin
class MyMessagingService : FirebaseMessagingService() {
    override fun onNewToken(token: String) {
        // Send to your server. The token can rotate anytime — don't cache indefinitely.
        scope.launch { api.registerToken(token) }
    }

    override fun onMessageReceived(message: RemoteMessage) {
        // handle payload
    }
}
```

Token refreshes happen when the app is restored from backup, uninstalled/reinstalled, cleared data, or Firebase invalidates it. **Always send the current token on login + on every `onNewToken` callback.**

### Two kinds of FCM messages

| Type | Behavior | App ownership |
|---|---|---|
| **Notification message** | FCM auto-displays a system notification if app is in the background. `onMessageReceived` only called when app is in foreground. | Server controls title/body/icon via the `notification` payload. |
| **Data message** | Always delivered to `onMessageReceived`, background or foreground. Your app decides what to do. | You build and post the notification. |

**Recommendation: use data messages** for full control, deep-link routing, and ability to refresh state in the background.

```json
{
  "to": "<token>",
  "data": {
    "type": "new_message",
    "conversationId": "abc",
    "preview": "Are we on?"
  }
}
```

### Running code when a push arrives

`onMessageReceived` runs on a **background thread** with a ~10-second wall-clock limit (like a BroadcastReceiver). For longer work, enqueue `WorkManager`:

```kotlin
override fun onMessageReceived(msg: RemoteMessage) {
    val workRequest = OneTimeWorkRequestBuilder<SyncWorker>()
        .setInputData(workDataOf("conversationId" to msg.data["conversationId"]))
        .build()
    WorkManager.getInstance(applicationContext).enqueue(workRequest)
}
```

### Priority & background delivery

- `normal` priority (default) — may be throttled / delayed when device is in Doze.
- `high` priority — wakes device for user-visible message. Use sparingly; Android's battery systems police this.
- **Android 9+ Adaptive Battery / App Standby Buckets** affect delivery; apps the user hasn't opened recently may see delays.

### Topics

Subscribe many devices to a named channel:
```kotlin
FirebaseMessaging.getInstance().subscribeToTopic("weather_us")
```
Great for broadcast content; not for targeted user messaging (no personalization).

### Notification taps → your app

Put deep-link info in the `data` payload; handle in an activity:
```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    intent.extras?.getString("conversationId")?.let { navigateToConversation(it) }
}
```

If FCM auto-displayed the notification (notification message), the extras are automatically attached to the intent that launches the activity.

## Common pitfalls

- **Shipping to Android 13+ without `POST_NOTIFICATIONS`** → silent failures.
- **Using `notification` payload + expecting `onMessageReceived` to fire in background** — it won't; the system handles it.
- **Same notification id reused across users** → one overwrites the next; namespace the id.
- **Heavy work inside `onMessageReceived`** → dropped after 10s. Delegate to WorkManager.
- **Caching FCM tokens forever** — they rotate.
- **`FLAG_MUTABLE` everywhere** — security smell. Use `FLAG_IMMUTABLE` unless inline reply or similar.
- **Ignoring notification channels** on 8+ → system uses a default channel, user can't customize per-category.
- **Abusing `HIGH` importance** — users disable notifications entirely.

## Testing

- **Local**: manually `notify()` from a debug action.
- **FCM**: use the Firebase Console "Cloud Messaging" section to send test messages to a token.
- **Notification inspection** — Android Studio's notification logs.
- **Doze testing**: `adb shell dumpsys deviceidle force-idle` / `... unforce`.

## Interview questions

- What's a notification channel, and when was it introduced?
- What's the Android 13 change for notifications?
- Difference between FCM notification messages and data messages.
- How do FCM tokens behave — when do they rotate?
- How do you run a sync task in response to a push, reliably?
- Why is `FLAG_IMMUTABLE` on PendingIntents required on modern Android?
- How do you deliver a notification that deep-links into a specific screen with the right back stack?
- When does the system throttle FCM delivery?

## Sources

- Notifications overview: https://developer.android.com/develop/ui/views/notifications
- Create a notification: https://developer.android.com/develop/ui/views/notifications/build-notification
- Notification channels: https://developer.android.com/develop/ui/views/notifications/channels
- Notification runtime permission (API 33): https://developer.android.com/develop/ui/views/notifications/notification-permission
- Notification styles: https://developer.android.com/develop/ui/views/notifications/styles
- Conversations & bubbles: https://developer.android.com/develop/ui/views/notifications/conversations
- FCM overview: https://firebase.google.com/docs/cloud-messaging
- FCM on Android client: https://firebase.google.com/docs/cloud-messaging/android/client
- FCM message types: https://firebase.google.com/docs/cloud-messaging/concept-options
- Background restrictions & FCM: https://firebase.google.com/docs/cloud-messaging/android/receive
