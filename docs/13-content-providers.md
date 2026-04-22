# 13 — ContentProviders

A **ContentProvider** exposes structured data to other apps (or to your own app's other components) through a standardized `content://` URI API. It's the fourth Android application component and the canonical way to share data across process boundaries.

## When you actually need one

You need a ContentProvider if:
- Other apps must read/write your app's data (Contacts, MediaStore, Calendar).
- You need to share files securely via `content://` URIs (`FileProvider`).
- You integrate with framework features that query URIs (autofill, share sheet, search, document picker).

If you're only reading/writing your own app's data, a Repository + Room/DataStore is simpler — don't add a provider for internal-only use.

## The URI model

Every provider defines a base URI:
```
content://<authority>/<path>[/<id>]
```

Example: `content://com.example.app.provider/users/42`

- **Authority** — globally unique, usually your package + `.provider`.
- **Path** — analogous to a table (or resource type).
- **ID** — optional row identifier.

`UriMatcher` maps URI patterns to internal codes in your provider.

## Skeleton

```kotlin
class UserProvider : ContentProvider() {

    companion object {
        const val AUTHORITY = "com.example.app.provider"
        private const val CODE_USERS = 1
        private const val CODE_USER_ID = 2
        val CONTENT_URI: Uri = Uri.parse("content://$AUTHORITY/users")
    }

    private lateinit var db: AppDatabase
    private val matcher = UriMatcher(UriMatcher.NO_MATCH).apply {
        addURI(AUTHORITY, "users", CODE_USERS)
        addURI(AUTHORITY, "users/#", CODE_USER_ID)
    }

    override fun onCreate(): Boolean {
        db = Room.databaseBuilder(context!!, AppDatabase::class.java, "app.db").build()
        return true
    }

    override fun query(
        uri: Uri, projection: Array<String>?, selection: String?,
        selectionArgs: Array<String>?, sortOrder: String?
    ): Cursor? = when (matcher.match(uri)) {
        CODE_USERS -> db.userDao().queryCursor(selection, selectionArgs, sortOrder)
        CODE_USER_ID -> db.userDao().queryByIdCursor(ContentUris.parseId(uri))
        else -> throw IllegalArgumentException("Unknown URI: $uri")
    }?.also { cursor ->
        cursor.setNotificationUri(context!!.contentResolver, uri)
    }

    override fun getType(uri: Uri): String? = when (matcher.match(uri)) {
        CODE_USERS -> "vnd.android.cursor.dir/vnd.$AUTHORITY.users"
        CODE_USER_ID -> "vnd.android.cursor.item/vnd.$AUTHORITY.users"
        else -> null
    }

    override fun insert(uri: Uri, values: ContentValues?): Uri? { /* ... */ return null }
    override fun update(...): Int = 0
    override fun delete(...): Int = 0
}
```

Register in the manifest:
```xml
<provider
    android:name=".UserProvider"
    android:authorities="com.example.app.provider"
    android:exported="true"
    android:grantUriPermissions="true"
    android:readPermission="com.example.permission.READ_USERS"
    android:writePermission="com.example.permission.WRITE_USERS"/>
```

## Consuming a ContentProvider — `ContentResolver`

Clients use `ContentResolver` (from `context.contentResolver`) — not the provider class directly.

```kotlin
val cursor = contentResolver.query(
    UserProvider.CONTENT_URI,
    arrayOf("id", "name"),
    null, null, "name ASC"
)
cursor?.use {
    while (it.moveToNext()) {
        val id = it.getLong(0)
        val name = it.getString(1)
    }
}
```

## Change notifications

Call `cursor.setNotificationUri(resolver, uri)` inside `query()`, then `resolver.notifyChange(uri, null)` after writes. Consumers can register:
```kotlin
resolver.registerContentObserver(uri, /*descendants*/ true, observer)
```

## Permissions & security

- **`android:exported="true"`** makes the provider visible to other apps (must be explicit on API 31+).
- **Read/write permissions** control access.
- **`android:grantUriPermissions="true"`** + `Intent.FLAG_GRANT_READ_URI_PERMISSION` when sharing a single URI.
- **Always use parameterized queries** (`selection = "id = ?"`, `selectionArgs = arrayOf(id)`) — building SQL from untrusted input is a SQL-injection vector.
- **Validate incoming URIs** — never trust a caller to not poke at paths you didn't plan for.

## FileProvider — the most common provider you'll write

Sharing files directly via `file://` URIs has been banned since Android 7 (`FileUriExposedException`). Use `FileProvider`:

```xml
<provider
    android:name="androidx.core.content.FileProvider"
    android:authorities="${applicationId}.fileprovider"
    android:exported="false"
    android:grantUriPermissions="true">
    <meta-data
        android:name="android.support.FILE_PROVIDER_PATHS"
        android:resource="@xml/file_paths"/>
</provider>
```

`res/xml/file_paths.xml`:
```xml
<paths>
    <cache-path name="shared" path="images/"/>
</paths>
```

Usage:
```kotlin
val uri = FileProvider.getUriForFile(context, "${packageName}.fileprovider", file)
val share = Intent(Intent.ACTION_SEND).apply {
    type = "image/jpeg"
    putExtra(Intent.EXTRA_STREAM, uri)
    addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
}
startActivity(Intent.createChooser(share, null))
```

## Built-in system providers worth knowing

- **`ContactsContract`** — contacts.
- **`MediaStore`** — images, audio, video on external storage (the scoped-storage-friendly way).
- **`CalendarContract`** — calendar events.
- **`DocumentsContract`** / Storage Access Framework — the user-driven file picker model.

## Package visibility (API 30+)

To query an external provider's authority you don't own, declare it in `<queries>`:
```xml
<queries>
    <provider android:authorities="com.other.app.provider"/>
</queries>
```

## Common pitfalls

- Putting slow work synchronously in `query()` — it blocks the caller's binder thread.
- Forgetting `setNotificationUri` / `notifyChange` → observers never fire.
- Exposing a provider by accident (`exported="true"` with no permissions).
- SQL injection via concatenated selection strings.
- Sharing a `file://` URI directly → `FileUriExposedException`.
- Missing `FLAG_GRANT_READ_URI_PERMISSION` when sharing → `SecurityException` in the receiver.

## Interview questions

- Why does Android have ContentProviders at all — isn't a Repository enough?
- How does a URI map to a provider, then to a row?
- How do you protect your provider from other apps? From SQL injection?
- What's `FileProvider` and why is it required for sharing files?
- What's the difference between `ContentResolver` and `ContentProvider`?
- How do clients observe changes to a provider?
- How did Android 11's package visibility affect providers?

## Sources

- Content provider basics: https://developer.android.com/guide/topics/providers/content-provider-basics
- Creating a content provider: https://developer.android.com/guide/topics/providers/content-provider-creating
- ContentResolver reference: https://developer.android.com/reference/android/content/ContentResolver
- FileProvider: https://developer.android.com/reference/androidx/core/content/FileProvider
- MediaStore: https://developer.android.com/reference/android/provider/MediaStore
- Storage Access Framework / DocumentsProvider: https://developer.android.com/guide/topics/providers/document-provider
- Package visibility: https://developer.android.com/training/package-visibility
