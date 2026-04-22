# 04 — Intents & Intent Filters

An **Intent** is a messaging object used to request an action from another component — inside your app or across apps. It's the glue for Android's loosely coupled component model.

## Two flavors

### Explicit intent
You name the exact target component.
```kotlin
val intent = Intent(this, DetailActivity::class.java).apply {
    putExtra("item_id", 42)
}
startActivity(intent)
```
Use for **internal navigation** — clear, compile-time checked.

### Implicit intent
You describe an action + optional data + categories. The system finds a component that can handle it.
```kotlin
val share = Intent(Intent.ACTION_SEND).apply {
    type = "text/plain"
    putExtra(Intent.EXTRA_TEXT, "Check this out!")
}
startActivity(Intent.createChooser(share, "Share via"))
```

## Intent filters

To **receive** an implicit intent, a component declares `<intent-filter>` in the manifest:

```xml
<activity android:name=".ShareReceiverActivity" android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.SEND"/>
        <category android:name="android.intent.category.DEFAULT"/>
        <data android:mimeType="text/plain"/>
    </intent-filter>
</activity>
```

A filter matches when **action + category + data** all match the incoming intent. Multiple filters = the component can handle several patterns.

## Intent components

- **Action** — what to do (`ACTION_VIEW`, `ACTION_SEND`, `ACTION_DIAL`).
- **Data** — URI the action operates on (`tel:`, `mailto:`, `https://...`).
- **Category** — extra info about handling (`CATEGORY_LAUNCHER`, `CATEGORY_BROWSABLE`).
- **Type** — MIME type of the data.
- **Extras** — key/value payload (`Bundle`).
- **Flags** — how the system should launch the component (`FLAG_ACTIVITY_NEW_TASK`, etc.).

## Common built-in actions

| Action | Use |
|---|---|
| `ACTION_VIEW` | Open a URL, map, file |
| `ACTION_SEND` | Share content |
| `ACTION_DIAL` / `ACTION_CALL` | Phone dialer / direct call |
| `ACTION_PICK` | Pick contact, image, etc. |
| `ACTION_GET_CONTENT` | Let user select a file |

## Deep links & App Links

### Deep link
An implicit intent your app claims via an intent filter with `ACTION_VIEW` + `CATEGORY_BROWSABLE`:

```xml
<intent-filter>
    <action android:name="android.intent.action.VIEW"/>
    <category android:name="android.intent.category.DEFAULT"/>
    <category android:name="android.intent.category.BROWSABLE"/>
    <data android:scheme="https" android:host="example.com" android:pathPrefix="/product"/>
</intent-filter>
```

### Android App Links (verified)
Same as above, plus `android:autoVerify="true"` and a matching `assetlinks.json` at `https://example.com/.well-known/assetlinks.json`. Verified links open **directly** in your app with no disambiguation chooser.

## Package visibility (API 30+)

Since Android 11, apps can't see all installed apps by default. If you use `queryIntentActivities()` or try to start an activity you don't own, declare `<queries>` in your manifest:

```xml
<queries>
    <intent>
        <action android:name="android.intent.action.SEND"/>
        <data android:mimeType="text/plain"/>
    </intent>
</queries>
```
Otherwise `resolveActivity()` returns null even when a matching app is installed.

## PendingIntent

A `PendingIntent` is a token giving another app (or the system) permission to fire your intent, **with your app's identity and permissions**. Used for notifications, alarms, widgets, and broadcasts back into your app.

```kotlin
val pending = PendingIntent.getActivity(
    context,
    requestCode,
    Intent(context, MainActivity::class.java),
    PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_UPDATE_CURRENT
)
```

**Android 12+ requires one of `FLAG_IMMUTABLE` or `FLAG_MUTABLE`.** Prefer `FLAG_IMMUTABLE` unless you specifically need to modify the intent (e.g., inline reply actions in notifications).

## Result APIs — getting data back

The old `startActivityForResult` is deprecated. Use **Activity Result API**:

```kotlin
private val pickImage = registerForActivityResult(
    ActivityResultContracts.GetContent()
) { uri: Uri? ->
    uri?.let { /* use image */ }
}

// later
pickImage.launch("image/*")
```

Built-in contracts exist for common flows: `GetContent`, `PickContact`, `TakePicture`, `RequestPermission`, `StartActivityForResult`.

## Flags worth knowing

- `FLAG_ACTIVITY_NEW_TASK` — start activity in a new task.
- `FLAG_ACTIVITY_CLEAR_TOP` — if target is already in the stack, pop everything above it.
- `FLAG_ACTIVITY_SINGLE_TOP` — don't start a new instance if it's already on top.
- `FLAG_GRANT_READ_URI_PERMISSION` — temporarily grant content URI access to the recipient.

## Common pitfalls

- **Missing `android:exported`** on Android 12+ → install fail.
- **Using `FLAG_MUTABLE` without reason** → security smell.
- **Forgetting `<queries>`** on API 30+ → silent failures when resolving intents.
- **Sharing a file URI directly** — use `FileProvider` + `content://` URIs with URI permissions.
- **Assuming an implicit intent will be handled** — always check with `resolveActivity()` or catch `ActivityNotFoundException`.

## Interview questions

- Explicit vs implicit intent — when do you use each?
- What's an intent filter and how does the system match it?
- Explain deep links vs App Links.
- What is a `PendingIntent`? What's the Android 12 flag requirement and why?
- How do you return a result to the caller activity today (post `startActivityForResult`)?
- What's package visibility and how do `<queries>` work?

## Sources

- Intents and intent filters: https://developer.android.com/guide/components/intents-filters
- Common intents: https://developer.android.com/guide/components/intents-common
- Deep links: https://developer.android.com/training/app-links/deep-linking
- Android App Links: https://developer.android.com/training/app-links
- PendingIntent reference: https://developer.android.com/reference/android/app/PendingIntent
- Activity Result APIs: https://developer.android.com/training/basics/intents/result
- Package visibility: https://developer.android.com/training/package-visibility
- FileProvider: https://developer.android.com/reference/androidx/core/content/FileProvider
