# 23 — Design Patterns on Android

Interviewers use pattern questions to probe: "can you recognize a problem and name a standard solution?" The goal isn't to memorize UML — it's to know which patterns fit which Android problem, and why.

Patterns group into three families (GoF): **creational**, **structural**, **behavioral**. Here we focus on the ones Android developers actually use.

---

## Creational

### Singleton
One instance, global access.

**Kotlin idiom**:
```kotlin
object AnalyticsLogger {
    fun log(event: String) { /* ... */ }
}
```
`object` is thread-safe and lazy by default — the JVM guarantees init-on-first-access.

**Android examples**: `WorkManager.getInstance(ctx)`, `Room.databaseBuilder(...)`, OkHttp client.

**Interview gotchas**:
- Singletons hold state for the process lifetime — be careful with `Context`; store **application context only**.
- Singletons that depend on other things → use DI (Hilt `@Singleton`) instead of hand-rolled.
- Testability: hand-rolled singletons are hard to fake; DI bindings are easy.

### Factory
Encapsulate object creation so callers don't know the concrete type.

```kotlin
interface Animal { fun sound(): String }
class Dog : Animal { override fun sound() = "woof" }
class Cat : Animal { override fun sound() = "meow" }

object AnimalFactory {
    fun create(kind: String): Animal = when (kind) {
        "dog" -> Dog(); "cat" -> Cat()
        else -> error("unknown $kind")
    }
}
```

**Android examples**: `ViewModelProvider.Factory`, `Fragment.Factory`, `WorkerFactory`, `Retrofit.create(...)`.

### Builder
Step-by-step construction of a complex object; optional params, immutable result.

**Kotlin idiom**: named/default args usually replace builders:
```kotlin
data class Request(
    val url: String,
    val method: String = "GET",
    val timeoutMs: Long = 10_000,
)
```

But builders shine when:
- Crossing the Java boundary (named args don't exist in Java).
- You need `apply`/DSL-style construction.
- The object has many mutually exclusive options.

**Android examples**: `AlertDialog.Builder`, `NotificationCompat.Builder`, `Retrofit.Builder`, `OkHttpClient.Builder`, `WorkRequest.Builder`.

### Dependency Injection (Service Locator / Inversion of Control)
See [15](15-dependency-injection.md). Hilt is the de-facto answer.

---

## Structural

### Adapter
Convert one interface into another that a client expects.

**Android examples**:
- `RecyclerView.Adapter` — turns a data list into views (literal name-match).
- Retrofit **call adapters** — convert `Call<T>` to `Flow<T>`, `suspend T`, `Deferred<T>`.
- `PagingDataAdapter` — adapts `PagingData<T>` for RecyclerView.

### Decorator
Wrap an object to add behavior without modifying it.

**Android examples**:
- **OkHttp interceptors** — each wraps the next to add logging, auth, caching.
- **`InputStream` / `OutputStream`** wrappers: `BufferedInputStream(FileInputStream(file))`.

```kotlin
class LoggingRepo(private val wrapped: UserRepo) : UserRepo {
    override suspend fun get(id: String): User {
        Timber.d("get($id)")
        return wrapped.get(id).also { Timber.d("got $it") }
    }
}
```

### Facade
Single simple entrypoint that hides a complex subsystem.

**Android examples**:
- Repository — one API hiding network + DB + mappers.
- `NotificationManagerCompat` — one surface over channels, notifications, compat quirks.

### Composite
Treat a tree of objects uniformly with leaf objects.

**Android example**: `ViewGroup` (composite) ↔ `View` (leaf). Both respond to `measure`, `layout`, `draw`.

### Proxy
A stand-in that controls access to another object.

**Android examples**:
- Retrofit's generated interface implementation is a proxy to the real HTTP call.
- `Binder` — a proxy in the client process that marshals calls across IPC.

---

## Behavioral

### Observer
Subscribers get notified of changes in a subject.

**Android**: **everywhere**.
- `LiveData.observe()`, `Flow.collect()`, `StateFlow.collect()`.
- `BroadcastReceiver` — OS-level observer.
- `ContentObserver` — observe `ContentProvider` changes.
- Compose's state is itself observer-based.

```kotlin
// The subject publishes; observers react. Here's the minimum shape:
class Stock {
    private val _price = MutableStateFlow(0.0)
    val price: StateFlow<Double> = _price.asStateFlow()
    fun update(new: Double) { _price.value = new }
}

// Subscribe — standard Observer pattern
viewModelScope.launch {
    stock.price.collect { newPrice -> chart.update(newPrice) }
}
```

### Strategy
Interchangeable algorithms selected at runtime.

**Android examples**:
- `LayoutManager` in RecyclerView — swap `Linear`/`Grid`/`Staggered` with same adapter.
- `Interpolator` in animations — `AccelerateInterpolator`, `LinearInterpolator`, etc.
- `BackoffPolicy` in WorkManager — linear vs exponential.

```kotlin
// The classic example: pluggable sort strategies.
fun interface SortStrategy<T> {
    fun sort(items: List<T>): List<T>
}

class ListScreen(private var strategy: SortStrategy<Item>) {
    fun render(items: List<Item>) = strategy.sort(items).forEach(::draw)
    fun setStrategy(newStrategy: SortStrategy<Item>) { strategy = newStrategy }
}

// Real-world Android version — same idea:
recyclerView.layoutManager = if (showAsGrid) GridLayoutManager(ctx, 2) else LinearLayoutManager(ctx)
```

### Command
Encapsulate an action as an object; queue / undo / log it.

**Android examples**:
- `PendingIntent` — a future intent bundled with permission to fire it.
- `Runnable` posted to a `Handler`.
- WorkManager's `WorkRequest` itself is a command.

```kotlin
// Encapsulating an action lets you queue, log, or defer it:
sealed interface Command { suspend fun execute() }
class UploadPhoto(private val file: File) : Command {
    override suspend fun execute() { api.upload(file) }
}
class DeletePhoto(private val id: String) : Command {
    override suspend fun execute() { api.delete(id) }
}

// Queue for offline, replay on reconnect:
val queue = Channel<Command>(Channel.UNLIMITED)
launch { for (cmd in queue) cmd.execute() }
```

### State
An object's behavior changes as its internal state changes. Classic example: a media player whose `play()`/`pause()` methods do different things in different states.

**Android examples**:
- Activity lifecycle (`Created`, `Started`, `Resumed`).
- `CoroutineScope.isActive` gating behavior.
- Modern MVI reducers — state is explicit and drives UI branches.

```kotlin
// Model the state as a sealed type; pattern-match behaviors:
sealed interface PlayerState {
    data object Idle : PlayerState
    data class Playing(val track: Track, val position: Long) : PlayerState
    data class Paused(val track: Track, val position: Long) : PlayerState
}

class Player {
    var state: PlayerState = PlayerState.Idle; private set

    fun togglePlay() {
        state = when (val s = state) {
            is PlayerState.Playing -> PlayerState.Paused(s.track, currentPos())
            is PlayerState.Paused  -> PlayerState.Playing(s.track, s.position).also { seek(s.position) }
            PlayerState.Idle -> return
        }
    }
}
```

### Mediator
A central coordinator that decouples peers.

**Android**: **shared `ViewModel`** between fragments is this pattern.

```kotlin
// Two fragments in the same activity — instead of talking to each other, both
// go through the shared ViewModel.
class SharedVm : ViewModel() {
    private val _selected = MutableStateFlow<Item?>(null)
    val selected = _selected.asStateFlow()
    fun select(item: Item) { _selected.value = item }
}

// ListFragment                              // DetailFragment
viewModel.select(item)                       // viewModel.selected.collect { render(it) }
```

### Chain of Responsibility
Pass a request through a chain until someone handles it.

**Android examples**:
- **Touch events** — `dispatchTouchEvent` → parent → child → `onTouchEvent`, each returning `true` to consume.
- **OkHttp interceptors** — the chain proceeds until one returns a response.

```kotlin
// Each handler decides: handle, or pass along.
fun interface InputHandler {
    fun handle(event: InputEvent, next: (InputEvent) -> Boolean): Boolean
}

val chain: List<InputHandler> = listOf(
    InputHandler { e, next -> if (e.isBackButton) { finish(); true } else next(e) },
    InputHandler { e, next -> if (e.isKeyboardShortcut) { runShortcut(e); true } else next(e) },
    InputHandler { _, _ -> false },   // default: unhandled
)

fun dispatch(event: InputEvent): Boolean {
    fun step(i: Int): (InputEvent) -> Boolean = { e ->
        if (i >= chain.size) false else chain[i].handle(e) { next -> step(i + 1)(next) }
    }
    return step(0)(event)
}
```

### Template Method
A base class defines the skeleton; subclasses fill in steps.

**Android examples**:
- `Activity.onCreate` → `onStart` → `onResume` is essentially a template.
- `RecyclerView.Adapter` — you override `onCreateViewHolder`, `onBindViewHolder`; the library runs the skeleton.

### Iterator
Traverse a collection without exposing its internal structure.

**Kotlin**: `Iterable<T>` / `Iterator<T>` built-in. `Sequence<T>` adds lazy traversal.

### Memento
Capture state so it can be restored.

**Android example**: `onSaveInstanceState(Bundle)` → `onRestoreInstanceState` is textbook memento.

---

## Android-specific "patterns" that come up in interviews

### Repository
A mediator between the ViewModel and data sources (network + DB). **Single source of truth**. Foundation of modern Android architecture (see [17](17-architecture-patterns.md)).

### Use-case / Interactor
Single-purpose class representing one business action. Called from ViewModel. Part of Clean Architecture.

### Unidirectional Data Flow (UDF)
State flows down, events flow up. Popularized by Redux; adopted by Compose + MVI.

### Observer-of-observable (Lifecycle)
`LifecycleObserver` implementations respond to owner state transitions — not a GoF pattern but specific to Android's lifecycle model.

### Service Locator (anti-pattern-ish)
A global registry you pull dependencies from. Used to be common with `Koin`. It's runtime DI, trades compile safety for simplicity.

---

## Choosing patterns in interviews

Interviewers rarely ask "implement Singleton" — they ask:

> "You need to log every HTTP request with latency. How?"

The right answer names a pattern **and** the Android way to do it: *"Decorator via an OkHttp interceptor."*

> "You need a different caching strategy per build type."

*"Strategy pattern — inject a `Cache` interface; swap impls by build flavor."*

> "UI should update when the DB changes."

*"Observer — have Room expose `Flow<List<T>>`, ViewModel maps to `StateFlow`."*

## Common pitfalls

- **Singleton everywhere** — things end up coupled, untestable, leak-prone.
- **Over-engineering** with patterns on small code paths. YAGNI.
- **Confusing Adapter (convert interface) with Decorator (add behavior)** — both wrap.
- **Using a pattern name without understanding** — interviewers poke at definitions.
- **Making ViewModels `Observable`** via Java/ReactiveStreams instead of StateFlow in Kotlin code.

## Interview questions

- Where does Android use the Observer pattern? Name 3.
- Adapter vs Decorator — give an Android example of each.
- How is `OkHttp.Interceptor` a chain of responsibility?
- Why is `object` the idiomatic Singleton in Kotlin?
- What pattern does `PendingIntent` embody?
- `LayoutManager` is which pattern, and what does swapping do?
- Explain the repository pattern. Where does it sit in the architecture?
- What patterns appear in Compose's side-effect APIs?

## Sources

- Design Patterns (Gang of Four reference): https://en.wikipedia.org/wiki/Design_Patterns
- Android App Architecture — layered patterns: https://developer.android.com/topic/architecture
- OkHttp interceptors (chain): https://square.github.io/okhttp/features/interceptors/
- RecyclerView.Adapter: https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView.Adapter
- Kotlin `object` declarations: https://kotlinlang.org/docs/object-declarations.html
- Refactoring.guru — patterns with Kotlin examples: https://refactoring.guru/design-patterns

### Further reading
- [Understanding Design Patterns in Android — Observer, Factory, Builder, Singleton (Animesh, Medium)](https://medium.com/@droiddev5911/understanding-design-patterns-in-android-development-observer-factory-builder-and-singleton-3d7e9ca5da88)
- [Android Design Patterns: MVVM, MVP, Singleton, Observer, Builder, Factory, DI (Huawei Developers, Medium)](https://medium.com/huawei-developers/android-design-patterns-mvvm-mvp-singleton-observer-builder-factory-dependency-injection-f7a3d6fa6e43)
- [Understanding design patterns in Kotlin (LogRocket)](https://blog.logrocket.com/understanding-kotlin-design-patterns/)
- [Creating the Creational Design Patterns in Kotlin (Raghav Aggarwal, ProAndroidDev)](https://proandroiddev.com/creating-the-creational-design-patterns-in-kotlin-319d08fdf9b6)
- [Design Patterns in Android with Kotlin (GeeksforGeeks)](https://www.geeksforgeeks.org/kotlin/design-patterns-in-android-with-kotlin/)
- [Design Patterns implemented in Kotlin (GitHub — dbacinski)](https://github.com/dbacinski/Design-Patterns-In-Kotlin) — runnable Kotlin examples of every GoF pattern
