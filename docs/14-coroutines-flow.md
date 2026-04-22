# 14 — Coroutines & Flow

Kotlin [coroutines](glossary.md#coroutine) are the standard concurrency primitive for modern Android. They let you write asynchronous code sequentially, cancel cleanly, and compose easily. `Flow` is a [cold](glossary.md#cold-flow), coroutine-based reactive stream built on the same machinery.

> Terms you'll see below — [coroutine](glossary.md#coroutine), [suspend](glossary.md#suspend-function), [structured concurrency](glossary.md#structured-concurrency), [dispatcher](glossary.md#dispatcher), [cold flow](glossary.md#cold-flow), [hot flow](glossary.md#hot-flow), [backpressure](glossary.md#backpressure), [CAS](glossary.md#cas-compare-and-swap) — each has a short entry in the [glossary](glossary.md).

## Why coroutines?

- **Lightweight**: a coroutine is a suspendable computation, not an OS thread. A single thread can host thousands.
- **[Structured concurrency](glossary.md#structured-concurrency)**: child coroutines are tied to a parent scope; cancelling the parent cancels children automatically. No leaked work.
- **Cancellation by design**: `suspend` points are cancellation-check points.
- **Main-safe by convention**: switch [dispatchers](glossary.md#dispatcher) with `withContext(Dispatchers.IO)` and go back to main automatically.

## Suspend functions

A function marked `suspend` can pause without blocking its thread. It can only be called from another `suspend` function or a coroutine builder.

```kotlin
suspend fun loadUser(id: String): User = withContext(Dispatchers.IO) {
    api.getUser(id)
}
```

Convention (the "main-safety" rule): every `suspend` function should be safe to call from the main thread. If it does blocking I/O, wrap internally with `withContext(Dispatchers.IO)` — callers shouldn't need to know.

## Dispatchers

- **`Dispatchers.Main`** — the Android UI thread. All UI updates.
- **`Dispatchers.IO`** — blocking I/O (disk, network). Large thread pool.
- **`Dispatchers.Default`** — CPU-intensive work. Pool size = #cores.
- **`Dispatchers.Unconfined`** — for tests/tricks; don't use in production.

`Dispatchers.Main.immediate` runs immediately if already on main, else dispatches.

## Scopes — who owns the coroutine

Never use `GlobalScope`. Use a scope tied to a lifecycle:

| Scope | Lifetime |
|---|---|
| `viewModelScope` | ViewModel (cancelled in `onCleared`) |
| `lifecycleScope` | Activity/Fragment lifecycle |
| `viewLifecycleOwner.lifecycleScope` | Fragment's view |
| Your own `CoroutineScope(Job() + Dispatchers.Main)` | Anywhere you own the lifetime (remember to cancel) |

## Launch vs async

```kotlin
// Fire-and-forget; returns a Job
viewModelScope.launch { doWork() }

// Returns a Deferred<T>; awaited
val a = async { loadA() }
val b = async { loadB() }
val combined = a.await() + b.await()
```

## Structured concurrency

All children of a scope live under its `Job`. Cancel the scope → cancel all children. **Exceptions propagate up by default.**

```kotlin
coroutineScope {
    // Waits for all children. If any child fails, cancels the rest and rethrows.
    launch { taskA() }
    launch { taskB() }
}
```

`supervisorScope` is like `coroutineScope` except a failing child does **not** cancel its siblings — useful when child failures are independent.

## SupervisorJob vs Job

- **`Job()`** — failure of one child cancels all siblings.
- **`SupervisorJob()`** — each child's failure is isolated.

## Cancellation

Cancellation is **cooperative** — a coroutine must reach a `suspend` point (or check `isActive`) to notice.

```kotlin
// If doing a CPU loop, cooperate:
while (isActive) { computeChunk() }
// or: ensureActive() / yield()
```

Cleanup with `try/finally`; `withContext(NonCancellable) { close() }` if you need a few more ms.

Catch `CancellationException` **carefully** — if you swallow it, the parent still cancels but logs break. Usually rethrow.

## Exception handling

- `try/catch` around a `suspend` call works.
- For a root `launch`, install a `CoroutineExceptionHandler` on the scope.
- `async`: exception is thrown at `await()`, not at launch time.

```kotlin
val handler = CoroutineExceptionHandler { _, e -> Timber.e(e) }
viewModelScope.launch(handler) { ... }
```

## Timeouts

```kotlin
withTimeout(5_000) { api.slowCall() }     // throws TimeoutCancellationException
withTimeoutOrNull(5_000) { api.slowCall() } // returns null
```

---

## Flow — cold reactive streams

`Flow<T>` is a cold, asynchronous sequence of values. "Cold" = nothing happens until someone collects.

```kotlin
fun heartbeats(): Flow<Int> = flow {
    var i = 0
    while (true) {
        emit(i++)
        delay(1_000)
    }
}

// Collect
scope.launch { heartbeats().collect { beat -> println(beat) } }
```

### Operators with real examples

Flow operators fall into a few categories. Operators are **intermediate** (return a new Flow, lazy until collected) or **terminal** (actually run the pipeline).

#### Transformation

**`map`** — transform each emission:
```kotlin
api.userIds()
    .map { id -> api.fetchUser(id) }   // Flow<Int> → Flow<User>
    .collect(::render)
```

**`filter`** — drop emissions that don't match:
```kotlin
clicks.filter { it.button == Button.PRIMARY }
```

**`take(n)`** — collect only the first *n* emissions then complete:
```kotlin
ticks.take(3).collect { println(it) }   // prints 3 values, then completes
```

**`distinctUntilChanged`** — skip consecutive duplicates. Essential after `map`ping when the projection collapses many upstream values to the same downstream one:
```kotlin
searchBar.textFlow
    .map { it.trim() }
    .distinctUntilChanged()       // don't re-fire search when user types then backspaces
```

**`scan`** — emit a running accumulation:
```kotlin
keyPresses.scan(0) { count, _ -> count + 1 }  // 0, 1, 2, 3, …
```

**`onEach`** — peek at each emission without changing it (logging, side effects):
```kotlin
flow.onEach { Timber.d("saw $it") }.collect { render(it) }
```

#### Combining streams

**`combine`** — whenever *either* upstream emits, emit the latest (a, b). Great for UI state that depends on multiple independent sources:
```kotlin
val uiState: Flow<ProfileState> = combine(userFlow, permissionsFlow) { user, perms ->
    ProfileState(user, canEdit = perms.contains("EDIT"))
}
```

**`zip`** — pair emissions one-to-one. Waits for both sides before emitting. Use when the two streams produce a parallel sequence:
```kotlin
requestFlow.zip(responseFlow) { req, resp -> Pair(req, resp) }
```

**`merge`** — flatten multiple flows into one; emits in the order they arrive:
```kotlin
merge(pushFlow, pollingFlow).collect { handleUpdate(it) }
```

**`flatMapLatest`** — cancel the previous inner flow whenever a new outer value arrives. The **search-as-you-type** operator:
```kotlin
queryFlow
    .debounce(300)
    .distinctUntilChanged()
    .flatMapLatest { q -> searchRepo.search(q) }  // stale searches are cancelled
    .collect { showResults(it) }
```

**`flatMapConcat`** — wait for each inner flow to finish before starting the next (sequential). Use when order matters:
```kotlin
uploadRequests.flatMapConcat { req -> api.upload(req) }
```

**`flatMapMerge`** — run inner flows concurrently; merge results as they arrive. Bounded concurrency via the `concurrency` param:
```kotlin
urls.asFlow().flatMapMerge(concurrency = 4) { url -> api.fetchFlow(url) }
```

> Mnemonic: **`Concat`** = sequential & strict; **`Merge`** = parallel; **`Latest`** = cancel & replace.

#### Context / dispatcher

**`flowOn(dispatcher)`** — changes the dispatcher for *upstream* operators. Downstream (after `flowOn`) runs on whatever dispatcher collected it.

```kotlin
fun users(): Flow<List<User>> = flow {
    emit(api.getUsers())        // suspending blocking call — needs IO
}
.map { list -> list.sortedBy { it.name } }   // runs on IO thanks to flowOn below
.flowOn(Dispatchers.IO)                      // everything above runs on IO
.onEach { Timber.d("got ${it.size} users") } // runs on collector dispatcher
```

This is why we say `flowOn` applies "upstream only" — everything *above* it shifts, everything *below* keeps the collector's context.

#### Buffering & conflation (backpressure)

**`buffer(capacity)`** — decouple collector from producer with a buffer. Producer keeps emitting without waiting for slow collector:
```kotlin
slowCollector = { delay(1_000); render(it) }
fastProducer.buffer(100).collect(slowCollector)
```

**`conflate()`** — when the collector is slow, skip intermediate values; always deliver the latest. Equivalent to `buffer(CONFLATED)`:
```kotlin
highFrequencySensor.conflate().collect { render(it) }
```

**`sample(period)`** — emit the latest value seen once every `period`, dropping anything in between:
```kotlin
cursorPositions.sample(100.milliseconds)
```

**`debounce(timeout)`** — wait for a pause before emitting. Classic for search inputs:
```kotlin
input.debounce(300).collect { query(it) }
```

#### Errors

**`catch { }`** — handle exceptions that occur *upstream*. Does NOT catch downstream errors (that's what `try/catch` around `collect` is for):
```kotlin
api.stream()
    .map { parse(it) }
    .catch { e -> emit(Result.Error(e)) }   // upstream threw? emit an error item
    .collect(::render)
```

**`retry { cause -> cause is IOException }`** — retry upstream when the predicate is true. Combine with `retryWhen` for backoff:
```kotlin
api.stream()
    .retryWhen { cause, attempt ->
        if (cause is IOException && attempt < 3) {
            delay(1000L * (attempt + 1))
            true
        } else false
    }
```

**`onCompletion { cause -> }`** — run when the flow finishes (normally, with error, or cancelled):
```kotlin
flow.onCompletion { cause ->
    if (cause == null) Timber.d("completed") else Timber.w(cause, "failed")
}
```

#### Terminal operators

- **`collect { }`** — the workhorse. Runs the pipeline, calls the block per emission. Suspends until the flow completes or is cancelled.
- **`toList()` / `toSet()`** — collect into a collection (flow must be finite).
- **`first()`** — get the first emission and cancel the rest. `firstOrNull()` for empty flows.
- **`single()`** — assert exactly one emission; throws otherwise.
- **`fold(initial) { acc, v -> … }`** — classic reduce.
- **`launchIn(scope)`** — shortcut for `scope.launch { flow.collect { } }`, usually combined with `onEach`:
  ```kotlin
  viewModel.events.onEach(::handle).launchIn(viewModelScope)
  ```

### Further reading on Flow operators
- [Kotlin Flow — official documentation](https://kotlinlang.org/docs/flow.html)
- [Flow on Android — developer.android.com](https://developer.android.com/kotlin/flow)
- [Flattening flow: flatMapConcat, flatMapMerge and flatMapLatest (kt.academy)](https://kt.academy/article/cc-flatmap)
- [flatMapMerge / Concat / Latest — internal working (Sahil Thakar, Medium)](https://codeint.medium.com/flatmapconcat-flatmapmerge-and-flatmaplatest-internal-working-de1a7c3e0c63)
- [Difference Between flatMapMerge, flatMapConcat and flatMapLatest (Baeldung)](https://www.baeldung.com/kotlin/flows-advanced-flattening)

## StateFlow & SharedFlow — hot flows

Regular `Flow` is **cold** — each collector starts its own production. `StateFlow` and `SharedFlow` are **hot** — one shared producer, multiple collectors. This is the right shape for UI state and events: the source of truth is produced once, and any number of UI observers can read it.

| | StateFlow | SharedFlow |
|---|---|---|
| Initial value | Required | None (or via `replay`) |
| Current value available | `.value` property | No (must collect) |
| Conflates equal values | Yes (via `equals`) | Configurable via `replay` & `extraBufferCapacity` |
| Multi-subscriber | Yes | Yes |
| Good for | UI state | One-shot events |

### StateFlow — the new LiveData

`StateFlow<T>` is a `SharedFlow<T>` with replay=1 and conflation. It **always has a current value**, and collectors immediately receive it when they subscribe.

```kotlin
class ProfileViewModel(repo: UserRepo) : ViewModel() {
    private val _ui = MutableStateFlow(ProfileUiState())   // needs initial value
    val ui: StateFlow<ProfileUiState> = _ui.asStateFlow()  // public read-only

    init {
        viewModelScope.launch {
            val user = repo.current()
            _ui.update { it.copy(user = user, loading = false) }   // atomic CAS update
        }
    }

    fun setBio(bio: String) {
        _ui.update { it.copy(user = it.user.copy(bio = bio)) }
    }
}
```

**Why `update { }` and not `_ui.value = newValue`?**
`update` is a compare-and-swap loop — safe if two coroutines race to modify state. Plain assignment can lose a concurrent write.

**Conflation gotcha:**
`StateFlow` only emits when the new value is **not equal** to the previous one (`equals` check). If you emit the same `data class` twice, collectors see only the first emission. This is usually what you want — but if you need every emission (even duplicates), use `SharedFlow` or a `Channel`.

### SharedFlow — events

`SharedFlow<T>` is fully configurable: `replay` (how many past values a new collector gets), `extraBufferCapacity` (buffer for slow collectors), `onBufferOverflow` (drop oldest/latest/suspend).

```kotlin
class CartViewModel : ViewModel() {
    private val _events = MutableSharedFlow<CartEvent>(
        replay = 0,                       // no replay — fresh subscribers don't see past events
        extraBufferCapacity = 16,         // buffer for tryEmit
    )
    val events: SharedFlow<CartEvent> = _events.asSharedFlow()

    fun checkout() {
        viewModelScope.launch {
            if (api.checkout().isSuccess) _events.emit(CartEvent.Success)
            else _events.emit(CartEvent.Error("Payment failed"))
        }
    }
}
```

**Why `replay = 0` for events?** If a user triggers "show snackbar", rotates the device, and a new collector subscribes, you don't want the snackbar to fire again. `replay = 0` makes events one-shot.

### Channel — the fourth option

`Channel<T>` is a coroutine queue — one emission, one consumer. Often the cleanest choice for **navigation events** and **one-shot UI events** because each event is delivered to exactly one collector:

```kotlin
class LoginViewModel : ViewModel() {
    private val _nav = Channel<Screen>(Channel.BUFFERED)
    val nav = _nav.receiveAsFlow()

    fun onLoggedIn() { viewModelScope.launch { _nav.send(Screen.Home) } }
}
```

Unlike `SharedFlow`, if two collectors exist and one event is sent, **only one** of them receives it — which is the right semantics for "navigate to next screen" (you don't want to navigate twice).

### When to pick which

- **UI state** (needs current value, conflates duplicates, survives rotation) → **StateFlow**
- **Broadcast events to multiple collectors** → **SharedFlow** (with `replay = 0` for events)
- **One-shot event to a single collector** (navigation, show snackbar) → **Channel**

### Further reading on StateFlow / SharedFlow
- [StateFlow and SharedFlow — official guide](https://developer.android.com/kotlin/flow/stateflow-and-sharedflow)
- [Complete Comparison: LiveData vs Flow vs StateFlow vs SharedFlow (Abhinay, Medium)](https://medium.com/codetodeploy/complete-comparison-livedata-vs-flow-vs-stateflow-vs-sharedflow-31cea206037a)
- [Mastering Flow, StateFlow, SharedFlow, and LiveData (Thejan Thrimanna, Medium)](https://medium.com/@thejan.dthrimanna/mastering-flow-stateflow-sharedflow-and-livedata-in-modern-android-development-ad29cbb5f898)
- [StateFlow vs SharedFlow vs LiveData: Choosing the Right State Holder (Jamshidbek Boynazarov, Medium)](https://jamshidbekboynazarov.medium.com/stateflow-vs-sharedflow-vs-livedata-choosing-the-right-state-holder-558decf8e2f5)

### Converting cold → hot: `stateIn` / `shareIn`

```kotlin
val users: StateFlow<List<User>> = repo.usersFlow()
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())
```

## Collecting in UI — safely

```kotlin
// Compose
val state by viewModel.state.collectAsStateWithLifecycle()

// Fragment / Activity with Views
viewLifecycleOwner.lifecycleScope.launch {
    viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.state.collect { render(it) }
    }
}
```

`repeatOnLifecycle(STARTED)` cancels collection when stopped, restarts when started — avoids hidden-screen work and view-state races.

## Bridging callbacks ↔ coroutines

### One-shot callback → suspend
```kotlin
suspend fun location(): Location = suspendCancellableCoroutine { cont ->
    val listener = LocationListener { loc -> cont.resume(loc) }
    client.requestLocation(listener)
    cont.invokeOnCancellation { client.removeListener(listener) }
}
```

### Continuous callback → Flow
```kotlin
fun locations(): Flow<Location> = callbackFlow {
    val listener = LocationListener { loc -> trySend(loc) }
    client.requestUpdates(listener)
    awaitClose { client.removeListener(listener) }
}
```

## Channels (briefly)

`Channel<T>` is a coroutine SPMC/MPMC queue. Useful for hand-off semantics; for most observable-state cases, prefer `StateFlow`/`SharedFlow`.

## Common pitfalls

- Using `GlobalScope` → leaks that outlive the UI.
- Swallowing `CancellationException` → breaks structured concurrency.
- `async {}` without `await()` → unhandled exception surfaced later.
- `collect` on a hot flow without `repeatOnLifecycle` → work while screen is gone.
- Heavy CPU work on `Dispatchers.IO` → use `Default`.
- Forgetting `flowOn` → upstream runs on the collector's dispatcher (often `Main`).
- Expecting `StateFlow` to replay distinct equal emissions — it conflates by `equals`.

## Interview questions

- What is structured concurrency and why does it matter?
- `launch` vs `async` — when and why?
- Difference between `Job` and `SupervisorJob`.
- Where does an exception in `async` surface?
- Cold vs hot flows. Give an example of each.
- `StateFlow` vs `SharedFlow` vs `Channel` for UI events.
- What does `flowOn` do? Where in the chain does it take effect?
- Why `repeatOnLifecycle(STARTED)` and not plain `collect`?
- Explain `flatMapLatest` with a real example.

## Sources

- Kotlin coroutines guide: https://kotlinlang.org/docs/coroutines-guide.html
- Coroutines on Android: https://developer.android.com/kotlin/coroutines
- Coroutines best practices: https://developer.android.com/kotlin/coroutines/coroutines-best-practices
- Exceptions in coroutines: https://kotlinlang.org/docs/exception-handling.html
- Kotlin Flow: https://kotlinlang.org/docs/flow.html
- StateFlow & SharedFlow: https://developer.android.com/kotlin/flow/stateflow-and-sharedflow
- `repeatOnLifecycle` explained: https://medium.com/androiddevelopers/a-safer-way-to-collect-flows-from-android-uis-23080b1f8bda
