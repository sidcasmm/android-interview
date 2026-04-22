# 08 — ViewModel, LiveData & StateFlow

These three are the standard **UI state holders** of modern Android. Together they answer: *where does UI state live, and how does the UI observe it reactively?*

## ViewModel

A `ViewModel` is a class that **outlives configuration changes**. Its lifetime is tied to a `ViewModelStore` — usually the Activity's or Fragment's — so a rotation doesn't destroy it.

```kotlin
class HomeViewModel(
    private val repo: UserRepository,
) : ViewModel() {

    private val _state = MutableStateFlow(HomeUiState.Loading)
    val state: StateFlow<HomeUiState> = _state.asStateFlow()

    init {
        viewModelScope.launch {
            _state.value = HomeUiState.Loaded(repo.fetchUsers())
        }
    }

    override fun onCleared() {
        // final cleanup; viewModelScope is auto-cancelled
    }
}
```

### Key properties
- **`viewModelScope`** — a coroutine scope that's automatically cancelled in `onCleared()`. Use it for all async work owned by the ViewModel.
- **Survives config changes** (rotation, theme, locale, night mode, etc.).
- **Does NOT survive process death** — use `SavedStateHandle` for that.
- **Must NOT hold a reference to a View, Activity, Fragment, or their Context.** Use `Application` context (via `AndroidViewModel`) if absolutely needed.

### Getting a ViewModel
```kotlin
// In Activity
private val viewModel: HomeViewModel by viewModels()

// In Fragment — fragment-scoped
private val viewModel: HomeViewModel by viewModels()

// In Fragment — activity-scoped (shared between fragments)
private val viewModel: SharedViewModel by activityViewModels()

// In Compose
val viewModel: HomeViewModel = viewModel()  // or hiltViewModel() with Hilt
```

### SavedStateHandle — surviving process death

```kotlin
class SearchViewModel(
    private val state: SavedStateHandle
) : ViewModel() {
    val query: StateFlow<String> = state.getStateFlow("q", "")
    fun setQuery(q: String) { state["q"] = q }
}
```

Values stored in `SavedStateHandle` are persisted by the system when the process is killed, and restored when the activity is recreated.

## LiveData

`LiveData` is an observable, lifecycle-aware data holder. Observers only receive updates while in at least `STARTED` state — no manual unsubscribe needed.

```kotlin
class ProfileViewModel : ViewModel() {
    private val _user = MutableLiveData<User>()
    val user: LiveData<User> = _user

    fun load(id: String) {
        viewModelScope.launch {
            _user.value = api.getUser(id)   // value setter — main thread only
            // or postValue(...) from background threads
        }
    }
}

// In Activity/Fragment:
viewModel.user.observe(viewLifecycleOwner) { user ->
    binding.name.text = user.name
}
```

- **`setValue`** — main thread only, synchronous.
- **`postValue`** — any thread; posts to main. Coalesces rapid calls (only the latest is delivered).
- **`MediatorLiveData`** — combine multiple `LiveData` sources.
- **`Transformations.map` / `switchMap`** — derive new `LiveData` from another.

### LiveData vs StateFlow — when to pick which

LiveData was Jetpack's original observable; StateFlow is Kotlin Coroutines' equivalent and the modern default. Both solve the same problem (UI observes state holder), but with different mechanics.

**Go with LiveData when:**
- You're in a Java codebase or mixing with lots of legacy Java.
- You want automatic lifecycle-aware observation (`observe(viewLifecycleOwner) { … }` automatically pauses while stopped).
- The rest of the codebase already uses it — consistency over migration churn.

**Go with StateFlow when:**
- You're in Kotlin + coroutines — which is almost all new Android code.
- You want access to the full Flow operator suite (`map`, `combine`, `debounce`, `flatMapLatest`).
- You need Jetpack Compose integration (`collectAsStateWithLifecycle()`).
- You want testability without `InstantTaskExecutorRule` gymnastics — `StateFlow` plays nicely with `TestDispatcher` and `Turbine`.
- You want type-safe non-null state (`MutableStateFlow(initialValue)` forces a default).

**Subtle behavioral differences:**

| Behavior | LiveData | StateFlow |
|---|---|---|
| Initial value | Optional — starts with `null` | Required — must pass one |
| Lifecycle awareness | ✅ Built-in via `observe(owner)` | ❌ You handle it via `repeatOnLifecycle` or `collectAsStateWithLifecycle` |
| Threading for writes | `setValue` (main), `postValue` (any, coalesced) | Any thread; `.value =` or `update { }` is atomic |
| Dedupes equal values | ❌ (fires every `setValue`) | ✅ (skips emission if `equals` to current) |
| Operator set | 4 (`map`, `switchMap`, `distinctUntilChanged`, `MediatorLiveData`) | Full Flow API |
| Compose collector | `observeAsState()` | `collectAsStateWithLifecycle()` (recommended) |

**Migration pattern** — if you're converting from LiveData:

```kotlin
// Before
private val _user = MutableLiveData<User>()
val user: LiveData<User> = _user
fun load() { viewModelScope.launch { _user.value = api.get() } }

// After
private val _user = MutableStateFlow<User?>(null)
val user: StateFlow<User?> = _user.asStateFlow()
fun load() { viewModelScope.launch { _user.value = api.get() } }
```

The observer side changes more:
```kotlin
// LiveData
viewModel.user.observe(viewLifecycleOwner) { render(it) }

// StateFlow
viewLifecycleOwner.lifecycleScope.launch {
    viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.user.collect { render(it) }
    }
}
```

### Further reading on state holders
- [StateFlow and SharedFlow — official guide](https://developer.android.com/kotlin/flow/stateflow-and-sharedflow)
- [LiveData overview — official guide](https://developer.android.com/topic/libraries/architecture/livedata)
- [A safer way to collect flows from Android UIs (Manuel Vivo, Android Developers)](https://medium.com/androiddevelopers/a-safer-way-to-collect-flows-from-android-uis-23080b1f8bda)
- [SharedFlow vs StateFlow vs LiveData — The Simplest Explanation (Amit Dogra, Medium)](https://medium.com/@amitdogra70512/sharedflow-vs-stateflow-vs-livedata-the-simplest-explanation-for-android-developers-f7b39976ed39)
- [Android LiveData vs Flow (Rootstrap)](https://www.rootstrap.com/blog/android-livedata-vs-flow)

## StateFlow & SharedFlow (preview — full coverage in [14](14-coroutines-flow.md))

| | StateFlow | SharedFlow | LiveData |
|---|---|---|---|
| Initial value required | ✅ | ❌ | ❌ |
| Always has current value | ✅ | ❌ | mostly ✅ |
| Conflates equal values | ✅ | configurable | ❌ |
| Lifecycle-aware | ❌ (use `repeatOnLifecycle`) | ❌ | ✅ |
| Kotlin-native | ✅ | ✅ | ❌ (Java) |
| Good for | UI state | events | legacy UI |

### UI collecting StateFlow the safe way

```kotlin
// Compose
val state by viewModel.state.collectAsStateWithLifecycle()

// Fragment with Views
viewLifecycleOwner.lifecycleScope.launch {
    viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.state.collect { render(it) }
    }
}
```

**Why `repeatOnLifecycle`?** A plain `.collect` keeps running while stopped (battery, wasted work). `repeatOnLifecycle` cancels collection when the lifecycle falls below `STARTED` and restarts it when it comes back.

## UI state modeling — one sealed type, one StateFlow

A common interview-friendly pattern:

```kotlin
sealed interface HomeUiState {
    data object Loading : HomeUiState
    data class Loaded(val users: List<User>) : HomeUiState
    data class Error(val message: String) : HomeUiState
}

class HomeViewModel(repo: UserRepository) : ViewModel() {
    val state: StateFlow<HomeUiState> = repo.usersFlow
        .map<List<User>, HomeUiState> { HomeUiState.Loaded(it) }
        .catch { emit(HomeUiState.Error(it.message ?: "unknown")) }
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5_000),
            initialValue = HomeUiState.Loading,
        )
}
```

### `SharingStarted.WhileSubscribed(5_000)` — why 5 seconds?

This keeps the upstream flow active only while there's an active collector, **plus a 5-second grace period**. On rotation, the old collector disappears and the new one resubscribes within those 5 seconds, avoiding a full reload. 5000ms is the canonical value Google's samples use.

## One-shot events (vs state)

A toast, snackbar, or navigation command should fire **once**, not replay on every observer attachment. Use a `Channel` (collected as `receiveAsFlow()`) or `SharedFlow` with replay = 0:

```kotlin
private val _events = Channel<UiEvent>(Channel.BUFFERED)
val events = _events.receiveAsFlow()

fun onSaveClicked() {
    viewModelScope.launch { _events.send(UiEvent.ShowSaved) }
}
```

## Common pitfalls

- **Passing `this` as lifecycle owner in a Fragment** — use `viewLifecycleOwner`.
- **Holding Context/View in a ViewModel** — guaranteed leak on config change.
- **Two-way binding with a single `MutableStateFlow` from UI event callbacks** — OK for simple fields, but be careful not to create loops.
- **Using `postValue` when you need ordering** — it coalesces.
- **Forgetting `.stateIn(...)`** when exposing a cold flow → the upstream runs once per collector.
- **Treating one-shot events as state** → toasts that keep replaying on rotation.

## Interview questions

- How does ViewModel survive config changes? What's a `ViewModelStore`?
- Why can't a ViewModel hold an Activity reference?
- Difference between `setValue` and `postValue` on LiveData.
- StateFlow vs LiveData — when would you still use LiveData?
- Why `repeatOnLifecycle(STARTED)` over plain `collect`?
- How do you model a one-shot event (e.g., navigation) differently from UI state?
- What's `SavedStateHandle` for — and why isn't ViewModel alone enough?
- Explain `stateIn(..., WhileSubscribed(5000), ...)`.

## Sources

- ViewModel overview: https://developer.android.com/topic/libraries/architecture/viewmodel
- Saved state in ViewModel: https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-savedstate
- LiveData overview: https://developer.android.com/topic/libraries/architecture/livedata
- StateFlow & SharedFlow: https://developer.android.com/kotlin/flow/stateflow-and-sharedflow
- UI layer guide: https://developer.android.com/topic/architecture/ui-layer
- A safer way to collect flows: https://medium.com/androiddevelopers/a-safer-way-to-collect-flows-from-android-uis-23080b1f8bda
