# 07 — Jetpack Compose

Jetpack Compose is Android's **modern, declarative UI toolkit**. Instead of describing a static tree of mutable `View` objects and mutating them, you write [composable](glossary.md#composable) functions that describe UI as a function of state. When state changes, Compose re-runs only the affected functions ([recomposition](glossary.md#recomposition)).

> Unfamiliar terms like [composable](glossary.md#composable), [recomposition](glossary.md#recomposition), [side effect](glossary.md#side-effect-compose), [state hoisting](glossary.md#state-hoisting), and [stability](glossary.md#stability-compose) each have a short entry in the [glossary](glossary.md).

## Mental model

**Classic Views**: imperative. `textView.setText("hi")`. You own the tree; you mutate it.

**Compose**: declarative. `Text(state.greeting)`. You describe what the UI should look like for the current state; Compose diffs and updates efficiently.

```kotlin
@Composable
fun Greeting(name: String) {
    Text("Hello, $name!")
}
```

## Composable functions

- Annotated with `@Composable`.
- Return `Unit` and emit UI by calling other composables.
- Can only be called from other composables (or from `setContent { ... }`).
- Should be **idempotent and side-effect-free** during composition — calling a composable with the same inputs produces the same UI.

## State

State is **any value that can change over time**. For Compose to recompose when state changes, the state must be **observable**.

```kotlin
@Composable
fun Counter() {
    var count by remember { mutableStateOf(0) }
    Button(onClick = { count++ }) {
        Text("Clicked $count times")
    }
}
```

- **`mutableStateOf(x)`** — creates an observable `MutableState<T>`.
- **`remember { ... }`** — caches a value across recompositions (but not across config changes).
- **`rememberSaveable { ... }`** — same, and survives config changes + process death via the saved state registry.

### State hoisting

Keep composables stateless where possible. Hoist state up to the nearest common ancestor that needs it.

```kotlin
@Composable
fun NameField(name: String, onNameChange: (String) -> Unit) {
    TextField(value = name, onValueChange = onNameChange)
}

// Caller owns state:
@Composable
fun Screen() {
    var name by rememberSaveable { mutableStateOf("") }
    NameField(name = name, onNameChange = { name = it })
}
```

This is the Compose version of "lifting state up." Makes composables reusable, testable, and previewable.

## Recomposition — the core concept

When an observed state changes, Compose re-invokes only the composables that **read** that state. Functions with unchanged inputs and skippable parameters are skipped.

Rules that make recomposition correct:
1. **Composables should be pure** (no side effects during composition).
2. **Composition order is not a reliable signal** — Compose may skip, reorder, or run in parallel.
3. **Don't mutate captured variables from composition** — use `remember`.
4. **Make parameters stable** — immutable types with `equals` Compose understands skip recomposition when unchanged.

### Stability — the feature that makes recomposition fast

Compose generates code that can **skip** a composable when it's recomposed with the same inputs. But it can only do this when it knows the inputs are "stable" — i.e., their equality doesn't silently change under its feet.

A type is **stable** when:
1. Two instances with equal values always compare `equals`.
2. Any public property's change will notify Compose (via `State`, or immutability).
3. All public properties are themselves stable.

The compiler's stability inference:

| Type | Stable? | Why |
|---|---|---|
| `Int`, `Long`, `Boolean`, `Float`, `String` | ✅ | Built-in primitives/immutable |
| `data class` with all-`val` stable fields | ✅ | Inferred automatically |
| `data class` with any `var` field | ❌ | Could be mutated without notifying Compose |
| `List<T>`, `Map<K, V>`, `Set<T>` from stdlib | ❌ | The interface could be backed by a mutable impl |
| `MutableState<T>` | ✅ | Compose's own observable — notifies on change |
| Function types (lambdas) with stable captures | ✅ | Compiler tracks captures |
| Third-party types (Retrofit models, etc.) | ❌ by default | Compiler has no visibility |

**Why this matters in practice:**

```kotlin
@Composable
fun UserList(users: List<User>) {    // List<User> is UNSTABLE
    users.forEach { UserRow(it) }    // UserList can't be skipped, even if list unchanged
}
```

Every time `UserList` recomposes, `UserRow` recomposes for every item — even when nothing changed. On large lists, this kills scroll performance.

**Fixes:**

1. Use **`ImmutableList`** / **`PersistentList`** from `kotlinx-collections-immutable`:
   ```kotlin
   @Composable
   fun UserList(users: ImmutableList<User>) { /* now stable */ }
   ```

2. Mark your own types explicitly:
   ```kotlin
   @Immutable
   data class Address(val city: String, val zip: String)   // compiler trusts you
   ```
   - `@Immutable` — all fields are `val` and never change after construction.
   - `@Stable` — can change, but changes are observable (via `State` or similar).

3. Inspect what's unstable with the **Compose Compiler Metrics** — add `kotlinCompilerArgs` to generate reports showing every composable and every unstable parameter.

### Further reading on stability
- [Compose stability explained (Android Developers)](https://developer.android.com/develop/ui/compose/performance/stability)
- [Jetpack Compose Stability Explained (Ben Trengrove, Medium)](https://medium.com/androiddevelopers/jetpack-compose-stability-explained-79c10db270c8)
- [Compose Compiler Metrics — how to read them](https://developer.android.com/develop/ui/compose/performance/stability/diagnose)

## Side effects — the right way to do non-pure work

Composable functions should be **pure** — same inputs, same output, no external mutation. Anything that *isn't* describing UI (starting a coroutine, registering a listener, firing analytics, showing a snackbar, bridging to non-Compose code) is a **side effect**, and needs one of Compose's dedicated APIs. Why?

- **Composition may run more or less often than you think.** A composable can recompose many times per second (or not at all after skipping). Firing a network call or registering a listener directly in the body means you'd do it hundreds of times, or leak it.
- **Composition can be cancelled.** Compose may abandon a composition midway; your effect must either not start or cleanly unwind.
- **Lifecycle integration.** Effects need to stop when the composable leaves composition (screen gone, user navigated away).

The side-effect APIs below all exist to give your non-pure work a predictable start/stop tied to composition.

### `LaunchedEffect(key1, key2, …) { … }` — run a coroutine tied to composition

Launches a coroutine when the composable enters composition. If any key changes across recompositions, the previous coroutine is **cancelled** and a new one is launched. When the composable leaves composition, the coroutine is cancelled.

Use when: loading data, starting animations, showing a one-time snackbar, any suspending work tied to the screen being on.

```kotlin
@Composable
fun ProfileScreen(
    userId: String,
    viewModel: ProfileViewModel = hiltViewModel(),
    snackbarHostState: SnackbarHostState,
) {
    // Re-runs whenever userId changes; cancels in-flight load if user navigates
    LaunchedEffect(userId) {
        viewModel.load(userId)
    }

    // One-shot events from ViewModel → snackbar
    LaunchedEffect(Unit) {
        viewModel.events.collect { event ->
            snackbarHostState.showSnackbar(event.message)
        }
    }
}
```

**Key-choice rules:**
- `Unit` or `true` → fires once, never re-runs. Use for "do this exactly once for the lifetime of this composable."
- A value → re-runs when that value changes. Common for IDs, filters, or derived config.
- **Don't** pass frequently-changing state as keys unless you *want* the effect to restart; it's a common source of infinite reload loops.

### `rememberCoroutineScope()` — launch coroutines from event handlers

`LaunchedEffect` starts a coroutine **during composition**. But a button click handler is *not* in composition — it runs after recomposition in response to user input. For those, grab a scope you can launch from imperatively:

```kotlin
@Composable
fun LoginScreen(viewModel: LoginViewModel) {
    val scope = rememberCoroutineScope()

    Button(onClick = {
        scope.launch {
            viewModel.login()                  // suspending call
            snackbar.showSnackbar("Logged in")
        }
    }) { Text("Log in") }
}
```

The scope lives as long as the composable is in composition; leaving it cancels anything still running.

**When to use which:**
- Automatic / reactive work that restarts with inputs → `LaunchedEffect`.
- Work triggered by a user event (click, gesture) → `rememberCoroutineScope`.

### `DisposableEffect(key) { … ; onDispose { … } }` — effects that need cleanup

For non-suspending side effects that register a resource and must unregister it — listeners, callbacks, observers, back handlers, broadcast receivers:

```kotlin
@Composable
fun LifecycleLogger() {
    val lifecycleOwner = LocalLifecycleOwner.current
    DisposableEffect(lifecycleOwner) {
        val observer = LifecycleEventObserver { _, event ->
            Log.d("Lifecycle", event.toString())
        }
        lifecycleOwner.lifecycle.addObserver(observer)

        onDispose {
            lifecycleOwner.lifecycle.removeObserver(observer)
        }
    }
}
```

The `onDispose` block runs when the composable leaves composition **or** when a key changes (re-running the effect). If you forget it, you leak the listener — a subtle memory/CPU problem that's easy to miss.

### `SideEffect { … }` — publish Compose state to non-Compose code

Runs **after** every successful recomposition. Use it to push Compose state into something that lives outside Compose (an analytics tracker, a legacy MVP view, a View-based library):

```kotlin
@Composable
fun ScreenView(analytics: Analytics, screenName: String) {
    SideEffect {
        analytics.setCurrentScreen(screenName)
    }
}
```

**Don't** launch coroutines in `SideEffect` — it isn't a coroutine scope and has no cancellation. It's meant for fire-and-forget sync calls.

### `produceState` — turn a non-Compose source into Compose `State`

When you have a `Flow`, an RxJava stream, or a callback-based API and want to expose it as Compose state:

```kotlin
@Composable
fun latestStock(symbol: String, ticker: StockTicker): State<Price?> =
    produceState<Price?>(initialValue = null, symbol) {
        val subscription = ticker.subscribe(symbol) { price ->
            value = price    // writing `value` updates the State
        }
        awaitDispose { subscription.cancel() }   // cleanup, like DisposableEffect
    }

@Composable
fun StockRow(symbol: String, ticker: StockTicker) {
    val price by latestStock(symbol, ticker)
    Text("$symbol: ${price ?: "…"}")
}
```

`produceState` is really a `LaunchedEffect` + `mutableStateOf` wrapper with optional disposal. Prefer `collectAsStateWithLifecycle()` when the source is already a `Flow` — it's simpler and lifecycle-aware.

### `derivedStateOf` — compute state without re-triggering

When one piece of state is a derivation of others, and you want recomposition to fire only when the **derived value** changes, not on every change of the upstream:

```kotlin
@Composable
fun UserList(users: List<User>, query: String) {
    // Without derivedStateOf: this runs on every recomposition (i.e., every keystroke)
    // With: only recomputes when `query` or `users` actually changes AND the result differs
    val filtered by remember(users) {
        derivedStateOf { users.filter { it.name.contains(query, ignoreCase = true) } }
    }

    LazyColumn { items(filtered) { UserRow(it) } }
}
```

Classic use: "is the LazyList scrolled past the first item?" — a boolean derived from continuous scroll offset. Without `derivedStateOf`, composables reading that boolean would recompose every scroll pixel; with it, only when it flips from `false` to `true`.

### `snapshotFlow { … }` — convert Compose state to a `Flow`

The inverse of `produceState`. Observes Compose `State` reads inside the block and emits whenever any read value changes:

```kotlin
@Composable
fun ScrollTracker(listState: LazyListState) {
    LaunchedEffect(listState) {
        snapshotFlow { listState.firstVisibleItemIndex }
            .distinctUntilChanged()
            .filter { it >= 10 }
            .collect { analytics.logScrolledTo(it) }
    }
}
```

Useful when you want to apply Flow operators (`debounce`, `distinctUntilChanged`, `filter`) to Compose state changes.

### Decision flowchart

- Suspending work tied to composition lifetime → **`LaunchedEffect`**
- Suspending work triggered by a user action → **`rememberCoroutineScope` + `launch`**
- Non-suspending setup + cleanup → **`DisposableEffect`**
- Publish state to non-Compose sync code on every successful recomposition → **`SideEffect`**
- Wrap a callback/stream as Compose state → **`produceState`** (or `collectAsStateWithLifecycle` if it's a Flow)
- Expensive derived value you read from composition → **`derivedStateOf`**
- Apply Flow operators to Compose state → **`snapshotFlow`**

### Further reading on side effects
- [Side effects in Compose — official guide](https://developer.android.com/develop/ui/compose/side-effects)
- [Advanced State and Side Effects in Jetpack Compose — codelab](https://developer.android.com/codelabs/jetpack-compose-advanced-state-side-effects)
- [Managing Side Effects in Jetpack Compose: A Comprehensive Analysis (Shambuchandrannair, Medium)](https://medium.com/@shambuchandrannair/managing-side-effects-in-jetpack-compose-a-comprehensive-analysis-of-all-side-effects-apis-dd69c71fa454)
- [The simplest way to understand side effects in Compose (ProAndroidDev)](https://proandroiddev.com/the-simplest-way-to-understand-side-effects-in-compose-e82f470b88af)
- [Jetpack Compose Side Effects in Details (Morty, Medium)](https://medium.com/@mortitech/exploring-side-effects-in-compose-f2e8a8da946b)
- [Mastering DisposableEffect in Jetpack Compose (droidcon)](https://www.droidcon.com/2024/11/07/mastering-disposableeffect-in-jetpack-compose-managing-side-effects-effectively/)

## Layouts

- **`Row`, `Column`, `Box`** — primary layout primitives.
- **`LazyColumn`, `LazyRow`, `LazyVerticalGrid`** — the Compose equivalent of RecyclerView.
- **`Modifier`** — chainable decorations: `.padding`, `.size`, `.clickable`, `.background`. **Order matters.**

```kotlin
Column(modifier = Modifier.fillMaxSize().padding(16.dp)) {
    Text("Header", style = MaterialTheme.typography.headlineMedium)
    LazyColumn {
        items(users, key = { it.id }) { user ->
            UserRow(user)
        }
    }
}
```

## Material components & theming

- **`MaterialTheme`** provides color, typography, and shape via `CompositionLocal`.
- Use `Scaffold`, `TopAppBar`, `Button`, `Card` from `androidx.compose.material3`.
- **`CompositionLocal`** — dependency-like values passed implicitly down the tree (e.g., `LocalContext.current`, `LocalDensity.current`).

## Navigation (Compose)

```kotlin
val navController = rememberNavController()
NavHost(navController, startDestination = "home") {
    composable("home") { HomeScreen(onUserClick = { navController.navigate("user/$it") }) }
    composable("user/{id}", arguments = listOf(navArgument("id") { type = NavType.StringType })) {
        UserScreen(userId = it.arguments!!.getString("id")!!)
    }
}
```

## Interop — Compose ↔ Views

- **View in Compose**: `AndroidView(factory = { MapView(it) })`.
- **Compose in View**: `ComposeView` in XML; call `.setContent { ... }` in code.
- Common during migration.

## Performance essentials

- **Read state as late as possible** — prefer lambda `Modifier.offset { IntOffset(x, y) }` over `.offset(x.dp, y.dp)` when `x/y` change often, because the lambda version reads state during layout/draw, not composition.
- **Use `key` in `LazyColumn`** items — stabilizes keys across insertions, just like DiffUtil.
- **Check Layout Inspector's "Recomposition Counts"** to spot over-recomposing nodes.
- **`derivedStateOf`** when one piece of state is a transformation of another you don't want to recompose on every change.
- **Avoid creating lambdas with changing captures** in tight loops — they're unstable.

## Testing

Compose UI tests use `createComposeRule()` or `createAndroidComposeRule<Activity>()`:

```kotlin
@get:Rule val composeRule = createComposeRule()

@Test fun clicksIncrement() {
    composeRule.setContent { Counter() }
    composeRule.onNodeWithText("Clicked 0 times").performClick()
    composeRule.onNodeWithText("Clicked 1 times").assertIsDisplayed()
}
```

## Common pitfalls

- Reading `Flow` without `collectAsStateWithLifecycle()` → you collect while not visible.
- Mutating state inside a composable without `remember` → resets every recomposition.
- Passing unstable types → unnecessary recompositions. Inspect with the Compose Compiler metrics.
- Not using `rememberSaveable` → losing UI state on rotation.
- Wrong `LaunchedEffect` key → effect re-runs too often (or not enough).

## Interview questions

- What is recomposition? When does it happen, and what makes a composable skippable?
- Explain `remember` vs `rememberSaveable`.
- When do you reach for `LaunchedEffect` vs `rememberCoroutineScope` vs `DisposableEffect`?
- What is state hoisting and why does it matter?
- What are stable/immutable types and why do they affect performance?
- How do `Modifier` order and chaining work?
- How do you interop between Compose and the View system?

## Sources

- Compose documentation: https://developer.android.com/develop/ui/compose/documentation
- Thinking in Compose: https://developer.android.com/develop/ui/compose/mental-model
- State and Compose: https://developer.android.com/develop/ui/compose/state
- Side effects: https://developer.android.com/develop/ui/compose/side-effects
- Lifecycle of composables: https://developer.android.com/develop/ui/compose/lifecycle
- Compose performance: https://developer.android.com/develop/ui/compose/performance
- Navigation Compose: https://developer.android.com/develop/ui/compose/navigation
- Compose testing: https://developer.android.com/develop/ui/compose/testing
