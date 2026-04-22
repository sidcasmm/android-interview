# 25 — DataStore & SharedPreferences

Persisting small amounts of app data (user prefs, flags, tokens) has two options on modern Android:

- **`SharedPreferences`** — the legacy API. Still works, still found in every codebase.
- **`DataStore`** — the Jetpack replacement. Coroutine-first, async-by-default, and comes in two flavors: `Preferences DataStore` (key-value) and `Proto DataStore` (typed schemas).

**Google's guidance: prefer DataStore for new code.**

---

## SharedPreferences — what it is and why it's aging badly

A file-backed `Map<String, ?>` read/written via `Context.getSharedPreferences(...)`.

```kotlin
val prefs = getSharedPreferences("settings", Context.MODE_PRIVATE)
prefs.edit().putString("name", "Ada").apply()
val name = prefs.getString("name", null)
```

### Problems
- **Synchronous reads**. `getString(...)` can **block the UI thread** on first access (reads the whole file). This is a classic source of jank and ANRs on slow storage.
- **`apply()` returns immediately** but disk-writes on a background thread; `commit()` blocks until done. Both write the entire file on every change.
- **No error signaling** — the write can fail and you'll never know.
- **Type-unsafe strings as keys**.
- **Not observable** in an ergonomic way (only listener callbacks with string keys).
- **Multi-process access is broken** (despite `MODE_MULTI_PROCESS`).

For secrets, `EncryptedSharedPreferences` exists (see [20](20-security.md)) — same API, adds AES encryption via Keystore.

---

## DataStore — the Jetpack answer

- Async only — all reads/writes are `suspend` or `Flow`.
- Safe: writes are atomic and transactional.
- Observable: changes naturally emit through `Flow`.
- No more "first access blocks the main thread."

Two flavors:

| | Preferences DataStore | Proto DataStore |
|---|---|---|
| Schema | None (key-value) | Typed (Protobuf) |
| Type safety | ❌ | ✅ |
| Migration | Manual | Structured |
| Setup | Trivial | Requires .proto file |

---

## Preferences DataStore (key-value)

### Setup
```groovy
implementation "androidx.datastore:datastore-preferences:1.1.1"
```

### Declare
Top-level delegate — exactly one instance per file name per process:
```kotlin
val Context.settings: DataStore<Preferences> by preferencesDataStore(name = "settings")

object Keys {
    val DARK_MODE = booleanPreferencesKey("dark_mode")
    val USER_NAME = stringPreferencesKey("user_name")
}
```

### Read (as a Flow)
```kotlin
val darkMode: Flow<Boolean> = context.settings.data
    .map { prefs -> prefs[Keys.DARK_MODE] ?: false }
    .catch { e ->
        if (e is IOException) emit(emptyPreferences()) else throw e
    }
```

### Write
```kotlin
suspend fun setDarkMode(on: Boolean) {
    context.settings.edit { prefs ->
        prefs[Keys.DARK_MODE] = on
    }
}
```

Edits run in a transaction; if the block throws, nothing is written.

### Migrate from SharedPreferences
Built-in migration — DataStore will read the old SharedPreferences file once and transfer all keys, then stop:
```kotlin
val Context.settings by preferencesDataStore(
    name = "settings",
    produceMigrations = { context ->
        listOf(SharedPreferencesMigration(context, "legacy_prefs_name"))
    }
)
```

---

## Proto DataStore (typed)

Define your schema in a `.proto` file:

```proto
// src/main/proto/settings.proto
syntax = "proto3";
option java_package = "com.example";
option java_multiple_files = true;

message Settings {
    bool dark_mode = 1;
    string user_name = 2;
    int32 refresh_interval_minutes = 3;
}
```

Provide a `Serializer`:
```kotlin
object SettingsSerializer : Serializer<Settings> {
    override val defaultValue: Settings = Settings.getDefaultInstance()
    override suspend fun readFrom(input: InputStream): Settings =
        try { Settings.parseFrom(input) } catch (e: InvalidProtocolBufferException) {
            throw CorruptionException("Settings proto corrupted", e)
        }
    override suspend fun writeTo(t: Settings, output: OutputStream) = t.writeTo(output)
}

val Context.settingsProto: DataStore<Settings> by dataStore(
    fileName = "settings.pb",
    serializer = SettingsSerializer,
)
```

Read & write:
```kotlin
val darkMode = context.settingsProto.data.map { it.darkMode }

suspend fun setDarkMode(on: Boolean) {
    context.settingsProto.updateData { current -> current.toBuilder().setDarkMode(on).build() }
}
```

### Benefits over Preferences DataStore
- **No string keys** — typed fields.
- **Refactor-safe** (field name change = compile error).
- **Evolvable**: add/remove fields with Protobuf rules; old data reads safely.
- **Nested types / lists / maps**.

### Cost
- Build setup (Protobuf plugin).
- Codegen in every module that touches the proto.

---

## When to use which

- **Tiny app / a few flags** → Preferences DataStore.
- **Complex settings object / nested types / multiple dev teams** → Proto DataStore.
- **Large structured data / relational queries** → Room (see [09](09-room.md)). DataStore is not a database.
- **Secrets / tokens** → `EncryptedSharedPreferences` or Keystore-wrapped DataStore. Don't store raw.

## Important rules

- **Single instance per file per process.** Creating two DataStores pointing at the same file deadlocks.
- **DataStore is NOT for cross-process IPC.** Use a ContentProvider (see [13](13-content-providers.md)) if two processes share state.
- **`data` is a `Flow`** — it replays the current value to each new collector.
- **Reads don't auto-refresh** unless you collect; use `.first()` for a one-shot read.

## Testing

```kotlin
@Test
fun writeRead() = runTest {
    val tmp = File.createTempFile("test", ".preferences_pb")
    val store = PreferenceDataStoreFactory.create(
        scope = this + UnconfinedTestDispatcher(testScheduler),
    ) { tmp }

    store.edit { it[Keys.DARK_MODE] = true }
    assertTrue(store.data.first()[Keys.DARK_MODE]!!)
}
```

Or inject a fake `DataStore<MyPrefs>` interface for most unit tests — don't hit disk from VM tests.

## Common pitfalls

- **Blocking on main thread** with old `SharedPreferences.get*` — trace with StrictMode.
- **Multiple DataStore instances** for the same file (often from copy-pasting `by preferencesDataStore` in different classes) → runtime crash.
- **Catching only `IOException`** — you need to rethrow everything else so real bugs aren't swallowed.
- **Using DataStore for data that's actually relational** — Room is right tool.
- **Mixing blocking calls (`runBlocking`) in production code** to paper over async APIs — defeats the point.
- **Forgetting to handle `.distinctUntilChanged()`** when only one key should drive UI — DataStore emits the whole snapshot.

## Migration strategy

For a large app migrating from SharedPreferences:

1. Introduce DataStore **in parallel**, with `SharedPreferencesMigration` pointed at the old file.
2. Route all reads/writes through a single `SettingsRepository` interface.
3. Swap the impl from SharedPreferences-backed to DataStore-backed behind the repository.
4. Test: run on a build with existing data; confirm values carry over.
5. Delete old `SharedPreferences` access after a release or two.

## Interview questions

- Why does Google recommend DataStore over SharedPreferences?
- Preferences DataStore vs Proto DataStore — tradeoffs?
- How do you migrate from SharedPreferences to DataStore safely?
- What happens if you instantiate two DataStores for the same file?
- How do you store sensitive data in DataStore?
- Why might `SharedPreferences.getString` block the main thread?
- When would you pick Room over either?

## Sources

- DataStore overview: https://developer.android.com/topic/libraries/architecture/datastore
- Preferences DataStore: https://developer.android.com/codelabs/android-preferences-datastore
- Proto DataStore: https://developer.android.com/codelabs/android-proto-datastore
- Migrate from SharedPreferences: https://developer.android.com/topic/libraries/architecture/datastore#sharedpreferences-datastore
- Testing DataStore: https://developer.android.com/topic/libraries/architecture/datastore#testing-datastore
- SharedPreferences reference: https://developer.android.com/reference/android/content/SharedPreferences
- EncryptedSharedPreferences: https://developer.android.com/reference/androidx/security/crypto/EncryptedSharedPreferences
