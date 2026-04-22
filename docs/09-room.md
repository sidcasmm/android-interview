# 09 — Room Database

Room is Jetpack's SQLite abstraction library. It gives you compile-time-checked SQL, annotation-based DAOs, and first-class coroutines/Flow support. It's the default on-device relational store for Android.

## Why Room (vs raw SQLite)

- **Compile-time SQL validation** — `@Query("SELECT * FROM users WHERE id = :id")` is parsed and checked against your schema.
- **No boilerplate cursors** — DAO methods return typed entities, lists, `Flow<T>`, or `PagingSource`.
- **Migrations supported** with tests.
- **Coroutine-first** — `suspend` DAO functions run off the main thread automatically; `Flow<T>` emits on change.

## The three components

```kotlin
@Entity(tableName = "users")
data class User(
    @PrimaryKey val id: String,
    val name: String,
    val email: String,
)

@Dao
interface UserDao {
    @Query("SELECT * FROM users ORDER BY name")
    fun observeAll(): Flow<List<User>>

    @Query("SELECT * FROM users WHERE id = :id")
    suspend fun findById(id: String): User?

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun upsertAll(users: List<User>)

    @Delete
    suspend fun delete(user: User)
}

@Database(entities = [User::class], version = 1, exportSchema = true)
abstract class AppDatabase : RoomDatabase() {
    abstract fun userDao(): UserDao
}
```

### Build the singleton
```kotlin
val db = Room.databaseBuilder(appContext, AppDatabase::class.java, "app.db")
    .fallbackToDestructiveMigrationOnDowngrade()
    .build()
```

**Always singleton** — creating multiple instances per-DB-name blows through connections and hits consistency issues.

## Entities

- Class = table, field = column. Table name defaults to class name; override with `@Entity(tableName = "...")`.
- **`@PrimaryKey`** required. Use `autoGenerate = true` for auto-increment Long IDs.
- **`@ColumnInfo(name = "...")`** to rename columns.
- **`@Ignore`** to skip a field.
- **`@Embedded`** — flatten a nested object's fields into the same table.
- **Indices**: `@Entity(indices = [Index(value = ["email"], unique = true)])`.

## Type converters

Room only stores primitives + `String` + `ByteArray` + `Boolean`. For anything else, supply a `@TypeConverter`:

```kotlin
class Converters {
    @TypeConverter fun toInstant(epoch: Long?): Instant? = epoch?.let(Instant::ofEpochMilli)
    @TypeConverter fun fromInstant(i: Instant?): Long? = i?.toEpochMilli()
}

@Database(... )
@TypeConverters(Converters::class)
abstract class AppDatabase : RoomDatabase()
```

## Relations

### One-to-many (e.g., User → Posts)
```kotlin
data class UserWithPosts(
    @Embedded val user: User,
    @Relation(parentColumn = "id", entityColumn = "userId")
    val posts: List<Post>,
)

@Query("SELECT * FROM users WHERE id = :userId")
@Transaction
suspend fun getUserWithPosts(userId: String): UserWithPosts
```

### Many-to-many
Use an associative table and `@Junction`.

> **Always annotate relation queries with `@Transaction`** — Room runs multiple queries under the hood; a single transaction makes the result consistent.

## Queries — what a DAO can return

Room looks at the return type of each DAO method and chooses how to run it. Pick the type that matches your use case:

**One-shot suspending read** — you want the value right now, don't care about changes:
```kotlin
@Query("SELECT * FROM users WHERE id = :id")
suspend fun findById(id: String): User?    // null if no row
```
- Runs on Room's query executor automatically. Safe to call from the main thread.
- Return `T?` to handle "not found"; otherwise `NullPointerException` on missing rows.

**Observable flow** — re-emits whenever any table referenced in the query changes:
```kotlin
@Query("SELECT * FROM users ORDER BY name")
fun observeAll(): Flow<List<User>>         // NOT suspend; cold flow
```
This is how you turn Room into a reactive source of truth. The UI observes, and any insert/update/delete elsewhere automatically flows through. No manual invalidation.

**LiveData** — same idea, legacy API:
```kotlin
@Query("SELECT * FROM users")
fun observeAllLive(): LiveData<List<User>>
```
Prefer `Flow` in new code.

**Single-shot (blocking)** — for cases where you really need it synchronously (rare; usually in migrations or tests):
```kotlin
@Query("SELECT COUNT(*) FROM users")
fun countBlocking(): Int                   // will crash if called on main thread
```

**PagingSource** for Paging 3:
```kotlin
@Query("SELECT * FROM users ORDER BY name")
fun pagingSource(): PagingSource<Int, User>
```
The offset-keyed variant; use with a `Pager` (see [27](27-paging3.md)).

**Nullable lists vs empty lists.** A `List<User>` return type is never null — Room returns an empty list if no rows match. Only nullable for a single-entity return.

**Multi-value return types** — you can return `Map<K, V>`, `Map<K, List<V>>`, arrays, `Array<User>`, or even tuples via `data class` projections:
```kotlin
data class UserSummary(val id: String, val name: String)

@Query("SELECT id, name FROM users")
suspend fun summaries(): List<UserSummary>    // Room populates by column name
```
Great for avoiding fetching full rows when you only need two fields.

**Queries that don't match any of these return types** run synchronously on the calling thread, and Room will **crash** if that's the main thread — this is a design feature to prevent accidental main-thread I/O.

## Transactions

A **transaction** means all the queries inside it succeed together or not at all. Room gives you two ways to mark one:

**Wrap a block with `db.withTransaction { }`** when the logic spans multiple DAOs or includes plain code between queries:
```kotlin
db.withTransaction {
    userDao.upsert(user)
    postDao.insertAll(newPosts)
    analyticsDao.log("user-synced")
}
```
- If any block call throws, every change is rolled back.
- Suspending; runs on Room's query executor.

**Annotate a DAO method with `@Transaction`** when the whole method should be atomic. Essential in two cases:

1. **Multi-step write operations** declared on the DAO:
   ```kotlin
   @Dao
   interface WalletDao {
       @Query("UPDATE accounts SET balance = balance - :amount WHERE id = :from")
       suspend fun debit(from: String, amount: Long)

       @Query("UPDATE accounts SET balance = balance + :amount WHERE id = :to")
       suspend fun credit(to: String, amount: Long)

       @Transaction
       suspend fun transfer(from: String, to: String, amount: Long) {
           debit(from, amount)
           credit(to, amount)          // if this fails, debit is rolled back
       }
   }
   ```

2. **`@Relation` queries** — Room silently runs multiple underlying queries (one for the parent, one per relation), so without `@Transaction` the results can drift between them:
   ```kotlin
   @Dao
   interface UserDao {
       @Transaction                    // ← MUST be here
       @Query("SELECT * FROM users WHERE id = :id")
       suspend fun getUserWithPosts(id: String): UserWithPosts?
   }
   ```
   Forgetting `@Transaction` on an `@Relation` query is a common source of subtle bugs in tests that check "user had 3 posts, but we got 2."

**Don't nest transactions.** SQLite's transaction model is flat — the outermost wins. If you call a `@Transaction` method from inside `withTransaction { }`, you get one big transaction, which is fine; but be explicit in your mental model.

**Transactions run serially** — they block other writes. Keep them short. Don't call the network or suspend on non-DB work inside `withTransaction`.

## Migrations

Bump `version` + supply a `Migration`:

```kotlin
val MIGRATION_1_2 = object : Migration(1, 2) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL("ALTER TABLE users ADD COLUMN avatar_url TEXT")
    }
}

Room.databaseBuilder(...)
    .addMigrations(MIGRATION_1_2)
    .build()
```

### AutoMigrations (Room 2.4+)
For simple schema changes, let Room generate the migration:
```kotlin
@Database(
    entities = [User::class], version = 2,
    autoMigrations = [AutoMigration(from = 1, to = 2)]
)
```
Complex changes (rename column) need a `@RenameColumn` / `@DeleteColumn` spec or a manual migration.

### Schema tests
Set `exportSchema = true` and put the exported JSON under version control. Write migration tests with `MigrationTestHelper` — **do not skip these** for any non-trivial app.

## Room with coroutines & Flow

- **Observability comes free**: `Flow<T>`-returning DAO methods re-emit whenever any table referenced in the query changes. No manual invalidation.
- Coroutine DAO methods dispatch on Room's query executor; no need to wrap in `withContext(Dispatchers.IO)`.

## Pre-packaged databases

Ship a prefilled `.db` asset:
```kotlin
Room.databaseBuilder(ctx, AppDatabase::class.java, "app.db")
    .createFromAsset("prepopulated.db")
    .build()
```

## SQLCipher (encryption at rest)

Room doesn't encrypt by default. For sensitive data use **SQLCipher for Android** + `SupportFactory(passphrase)`. Key management goes through the Android Keystore (see [20](20-security.md)).

## Common pitfalls

- Running DB calls on the main thread (not using `suspend`/`Flow`) → runtime crash.
- Forgetting `@Transaction` on `@Relation` queries → torn reads.
- Missing migrations → `IllegalStateException: Migration didn't properly handle`. Don't ship `fallbackToDestructiveMigration()` in production — it erases user data.
- Not exporting schema → can't write migration tests.
- Holding a `Flow<List<Huge>>` in a UI you forgot to scope — leaks a big collection.

## Interview questions

- Why use Room over raw SQLite?
- How does Room know to re-emit a `Flow` when data changes?
- Explain how migrations work. What's an AutoMigration?
- When do you need a `TypeConverter`?
- What does `@Transaction` actually guarantee?
- How does Room interact with coroutines' dispatchers?
- What's the role of `exportSchema` and the schema JSON files?

## Sources

- Room overview: https://developer.android.com/training/data-storage/room
- Defining data with Room entities: https://developer.android.com/training/data-storage/room/defining-data
- Accessing data using Room DAOs: https://developer.android.com/training/data-storage/room/accessing-data
- Room relationships: https://developer.android.com/training/data-storage/room/relationships
- Room migrations: https://developer.android.com/training/data-storage/room/migrating-db-versions
- AutoMigrations: https://developer.android.com/reference/androidx/room/AutoMigration
- Room + Kotlin coroutines: https://developer.android.com/training/data-storage/room/async-queries
- Testing migrations: https://developer.android.com/training/data-storage/room/migrating-db-versions#test

### Further reading
- [Database relations with Room (Florina Muntenescu, Android Developers / Medium)](https://medium.com/androiddevelopers/database-relations-with-room-544ab95e4542)
- [Room Database Relationships Explained (ProAndroidDev)](https://proandroiddev.com/room-database-relationships-explained-729d3c705fd9)
- [Room In Depth — Embedded, Transactions, Upsert, Indexes, Relations (Tung Doan, Medium)](https://medium.com/@doanthanhtungnk123/room-in-depth-the-ultimate-guide-to-embedded-transactions-upsert-indexes-relations-and-8d11e9317ca6)
- [Entity Relationship in Room (MindOrks)](https://blog.mindorks.com/entity-relationship-in-room/)
- [Transactions and Room (CommonsWare)](https://commonsware.com/Room/pages/chap-dao-005)
