# 17 — Architecture Patterns

Android apps have evolved through several UI architecture patterns. Interviewers usually want to hear that you understand the tradeoffs, not that you can recite definitions.

## Why bother with a pattern?

Without one, Activities/Fragments become "god objects" — holding UI, logic, data, and navigation. The result: untestable, fragile, hard to reason about on a team.

The common thread across patterns is **separation of concerns**:
- **UI layer** — render state, handle input.
- **Domain layer** (optional) — business rules.
- **Data layer** — network, database, cache; single source of truth.

## MVC — Model-View-Controller

Classic pattern. On Android, it's largely a cautionary tale:
- **View** — XML layouts (dumb).
- **Controller** — the Activity (does nearly everything).
- **Model** — data classes + repositories.

The Activity ends up as both view and controller. Bad boundaries, no tests.

## MVP — Model-View-Presenter

- **View** — Activity/Fragment; implements a "View" interface.
- **Presenter** — plain Kotlin class; owns logic; talks to the view via the interface.
- **Model** — repositories.

```kotlin
interface LoginView {
    fun showLoading()
    fun showError(message: String)
    fun goToHome()
}

class LoginPresenter(private val view: LoginView, private val repo: AuthRepository) {
    fun login(user: String, pass: String) {
        view.showLoading()
        CoroutineScope(Dispatchers.Main).launch {
            runCatching { repo.login(user, pass) }
                .onSuccess { view.goToHome() }
                .onFailure { view.showError(it.message ?: "?") }
        }
    }
}
```

- ✅ Testable (presenter has no Android deps).
- ❌ Lots of interface boilerplate.
- ❌ Presenter holds a view reference — can leak if not nulled on destroy.
- ❌ Doesn't naturally survive config changes.

## MVVM — Model-View-ViewModel (Android standard)

Google's recommended pattern, backed by Jetpack:
- **View** — Activity/Fragment/Composable; observes state.
- **ViewModel** — exposes observable state (`StateFlow`/`LiveData`) + actions; no Android framework dependencies.
- **Model** — repositories, data sources.

```kotlin
class LoginViewModel(private val repo: AuthRepository) : ViewModel() {
    private val _state = MutableStateFlow(LoginState())
    val state = _state.asStateFlow()

    fun login(u: String, p: String) {
        viewModelScope.launch {
            _state.update { it.copy(loading = true, error = null) }
            runCatching { repo.login(u, p) }
                .onSuccess { _state.update { it.copy(loading = false, loggedIn = true) } }
                .onFailure { _state.update { it.copy(loading = false, error = it.message) } }
        }
    }
}
```

- ✅ Survives config changes.
- ✅ No view references → no leaks.
- ✅ Easy to test (fake the repo, assert on `state`).
- ✅ Natural fit for Compose and for Flow-based repos.
- ❌ State synchronization across many fields can get complex — sometimes MVI helps.

## MVI — Model-View-Intent

The strictest form of unidirectional data flow. Three pieces, and only these pieces:

- **Model** — the current UI state as a single, immutable value (typically a `data class`).
- **View** — renders the model. Emits user actions (**Intents**) back up.
- **Intent** — a *data representation* of a user's intent to change state (NOT an `android.content.Intent`). "LoadUsers", "DeleteItem(id = 42)", etc.

The cycle:
```
  ┌──────────────┐
  │     View     │── Intent ──▶
  └──────▲───────┘              │
         │                      │
         │   State              ▼
         │               ┌──────────────┐
         └───────────────│  ViewModel   │
                         │  (Reducer)   │
                         └──────────────┘
```

Every state change goes through the reducer; every UI update is a fresh render of the new state. There's **no** "partial update" path — if a field changes, a new state with that field is produced.

### Full MVI example

```kotlin
// 1. Intent — everything a user can do
sealed interface ProductIntent {
    data object LoadAll : ProductIntent
    data class Search(val query: String) : ProductIntent
    data class AddToCart(val id: String) : ProductIntent
    data object Retry : ProductIntent
}

// 2. State — everything the screen needs to render
data class ProductState(
    val items: List<Product> = emptyList(),
    val query: String = "",
    val loading: Boolean = false,
    val error: String? = null,
    val cartCount: Int = 0,
)

// 3. One-shot side effects — navigation, snackbars (don't fit in state)
sealed interface ProductEffect {
    data class ShowSnackbar(val message: String) : ProductEffect
    data object NavigateToCart : ProductEffect
}

// 4. ViewModel acts as reducer + effect dispatcher
class ProductViewModel(
    private val repo: ProductRepository,
) : ViewModel() {

    private val _state = MutableStateFlow(ProductState())
    val state: StateFlow<ProductState> = _state.asStateFlow()

    private val _effects = Channel<ProductEffect>(Channel.BUFFERED)
    val effects = _effects.receiveAsFlow()

    fun dispatch(intent: ProductIntent) {
        when (intent) {
            ProductIntent.LoadAll, ProductIntent.Retry -> load()
            is ProductIntent.Search -> search(intent.query)
            is ProductIntent.AddToCart -> addToCart(intent.id)
        }
    }

    private fun load() = viewModelScope.launch {
        _state.update { it.copy(loading = true, error = null) }
        runCatching { repo.fetchAll() }
            .onSuccess { items -> _state.update { it.copy(loading = false, items = items) } }
            .onFailure { e -> _state.update { it.copy(loading = false, error = e.message) } }
    }

    private fun search(query: String) {
        _state.update { it.copy(query = query) }
        // debounced search handled elsewhere via snapshotFlow or Flow on query
    }

    private fun addToCart(id: String) = viewModelScope.launch {
        repo.addToCart(id)
        _state.update { it.copy(cartCount = it.cartCount + 1) }
        _effects.send(ProductEffect.ShowSnackbar("Added to cart"))
    }
}

// 5. UI — pure render from state + dispatches intents
@Composable
fun ProductScreen(viewModel: ProductViewModel) {
    val state by viewModel.state.collectAsStateWithLifecycle()
    val snackbar = remember { SnackbarHostState() }

    LaunchedEffect(Unit) {
        viewModel.effects.collect { effect ->
            when (effect) {
                is ProductEffect.ShowSnackbar -> snackbar.showSnackbar(effect.message)
                ProductEffect.NavigateToCart -> { /* navigate */ }
            }
        }
    }

    LaunchedEffect(Unit) { viewModel.dispatch(ProductIntent.LoadAll) }

    Scaffold(snackbarHost = { SnackbarHost(snackbar) }) {
        when {
            state.loading -> LoadingIndicator()
            state.error != null -> ErrorScreen(
                message = state.error!!,
                onRetry = { viewModel.dispatch(ProductIntent.Retry) },
            )
            else -> ProductList(
                products = state.items,
                query = state.query,
                onQueryChange = { viewModel.dispatch(ProductIntent.Search(it)) },
                onAddToCart = { viewModel.dispatch(ProductIntent.AddToCart(it)) },
            )
        }
    }
}
```

### What MVI buys you

- **Predictability** — one path for all state changes (`dispatch → reduce → emit`). No partial mutations scattered through the ViewModel.
- **Easy testing** — `dispatch(intent)`, assert on `state`. No mocking required for pure reducers.
- **Time-travel debugging** — log every intent + state; replay to reproduce bugs.
- **Compose-friendly** — the entire UI is `f(state)`, which is what Compose expects anyway.

### What it costs

- **Boilerplate** on small screens — three sealed types + a dispatch method for what could be two functions.
- **Events** (snackbar, navigation) don't fit state naturally — you need a side channel (`Channel`/`SharedFlow`) as shown above.
- **State explosion** — complex screens can grow a massive `State` class. Break it up with nested data classes or slice into sub-states.

### MVI vs MVVM

MVI is basically "MVVM with stricter rules." You can build MVI in ViewModels you've been writing as MVVM — just enforce: one `StateFlow<State>`, all mutations via a single `dispatch`. The line between them is philosophical more than technical.

### Further reading on MVI
- [App architecture guide — UI layer (official)](https://developer.android.com/topic/architecture/ui-layer)
- [MVI Architecture Pattern in Android (Mohammed Khudair, Medium)](https://medium.com/@mohammedkhudair57/mvi-architecture-pattern-in-android-0046bf9b8a2e)
- [MVI architecture implementation with Kotlin flow (Meet Janani, Medium)](https://medium.com/@meetjanani47/mvi-architecture-implementation-with-kotlin-flow-android-ae094fa83bff)
- [Understanding MVI Architecture in Android — A Practical Guide with Kotlin (Medium)](https://medium.com/@swapnilksh08/understanding-mvi-architecture-in-android-a-practical-guide-with-kotlin-4289093fa1a3)
- [Introduction to MVI Architecture Pattern in Android (Jyoti Sheoran, Getir / Medium)](https://medium.com/getir/mvi-in-android-1113beff41fd)
- [MVI Architecture — Android Tutorial for Beginners (MindOrks)](https://blog.mindorks.com/mvi-architecture-android-tutorial-for-beginners-step-by-step-guide/)

## Clean Architecture (Uncle Bob)

A layered philosophy, often combined with MVVM/MVI:

```
  ┌───────────────────────────┐
  │    Presentation (UI)      │  Activities, Composables, ViewModels
  ├───────────────────────────┤
  │        Domain             │  Use-cases, entities, business rules
  │  (pure Kotlin, no Android)│
  ├───────────────────────────┤
  │         Data              │  Repositories, DTOs, API, DB
  └───────────────────────────┘
```

- **Dependencies point inward.** Domain knows nothing of the outside.
- **Use-case / Interactor** — small class with one public method; encapsulates a single business action.
- Usually a multi-module Gradle setup: `:app`, `:feature:login`, `:core:domain`, `:core:data`, etc.

Minimal use-case:
```kotlin
class LoginUseCase @Inject constructor(private val repo: AuthRepository) {
    suspend operator fun invoke(user: String, pass: String): Result<AuthToken> =
        repo.login(user, pass)
}
```

- ✅ Testable, scalable, team-friendly.
- ✅ Domain is reusable across platforms (KMP).
- ❌ Over-engineering for small apps.
- ❌ Use-cases can become pass-through noise — skip them when a repo call has zero logic.

## Android's official recommendation

Google's [App Architecture Guide](https://developer.android.com/topic/architecture) prescribes:

- **UI layer** — Composables/Views + ViewModel. ViewModel exposes `StateFlow<UiState>`.
- **Data layer** — Repositories per domain concept; each is the single source of truth. Repos return `Flow<T>` from the backing store and coordinate network + DB.
- **Domain layer** (optional) — use-cases when logic is reused across ViewModels or is non-trivial.

### UDF (Unidirectional Data Flow)
State flows **down**, events flow **up**. UI renders the state from the ViewModel; UI actions are forwarded to the ViewModel, which updates the state.

## Modularization

Splitting into modules pays off when the app grows:

- **Faster builds** — Gradle parallelizes and caches per-module.
- **Clear APIs** — module boundaries force intentional exports.
- **Feature isolation** — teams can work in parallel.
- **Instant apps / Play Feature Delivery** — needs modules.

Common structure:
- `:app` — wiring.
- `:core:*` — cross-cutting (network, database, ui-design-system).
- `:feature:*` — one module per feature.

## Picking a pattern

| Project size | Recommendation |
|---|---|
| Tiny app / prototype | Activity + ViewModel + repo (no use-cases) |
| Most real apps | MVVM + unidirectional state + optional use-cases |
| Complex screens (wizards, editors) | MVI within the VM layer |
| Multi-team / large codebase | Clean Architecture + modularization |

## Common pitfalls

- Making everything a use-case "because Clean Architecture".
- ViewModel with Android framework references (`Context`, `Resources`).
- No single source of truth — multiple caches drifting apart.
- Using `LiveData` *and* `StateFlow` *and* callbacks in the same module.
- Fragments doing I/O directly.
- Modularizing too early — premature isolation costs more than it saves until build times start hurting.

## Interview questions

- Compare MVC, MVP, MVVM, MVI on testability and boilerplate.
- Why is MVVM Google's recommendation for Android?
- What does "unidirectional data flow" mean in practice?
- In Clean Architecture, why can't the domain layer depend on Android?
- What's a use-case / interactor? When should you skip them?
- What's a "single source of truth" and where does it live in a typical MVVM app?
- When is modularization worth it?

## Sources

- Guide to app architecture: https://developer.android.com/topic/architecture
- UI layer: https://developer.android.com/topic/architecture/ui-layer
- Data layer: https://developer.android.com/topic/architecture/data-layer
- Domain layer: https://developer.android.com/topic/architecture/domain-layer
- Modularization guide: https://developer.android.com/topic/modularization
- Now in Android app (canonical sample): https://github.com/android/nowinandroid
- Architecture recommendations: https://developer.android.com/topic/architecture/recommendations
