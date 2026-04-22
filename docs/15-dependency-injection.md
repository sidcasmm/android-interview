# 15 — Dependency Injection (Hilt)

Dependency injection (DI) means giving a class its dependencies from the outside instead of constructing them internally. On Android, **Hilt** is Google's recommended DI library — a thin, opinionated layer over **Dagger** that removes most of the boilerplate.

## Why DI?

- **Testability**: swap real implementations for fakes.
- **Decoupling**: components depend on abstractions, not concrete classes.
- **Lifecycle correctness**: a container decides who lives where (app, activity, viewmodel).
- **No hand-written singletons**: fewer race conditions and leaks.

## Manual DI is valid for small apps

Before reaching for Hilt, remember you can just pass dependencies down:
```kotlin
class App : Application() {
    val repo by lazy { UserRepository(api = Retrofit.create(...)) }
}
```
For tiny apps this is enough. Hilt shines when the graph grows.

## Hilt in three steps

### 1. Plug in the runtime

```kotlin
@HiltAndroidApp
class MyApp : Application()
```

Manifest:
```xml
<application android:name=".MyApp" ...>
```

Annotate Android entry points you want injection in:
```kotlin
@AndroidEntryPoint class MainActivity : ComponentActivity()
@AndroidEntryPoint class HomeFragment : Fragment()
```

### 2. Declare how to build dependencies

#### Constructor injection (preferred)
```kotlin
class UserRepository @Inject constructor(
    private val api: UserApi,
    private val dao: UserDao,
)
```

#### `@Module` + `@Provides` for types you don't own
```kotlin
@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {
    @Provides @Singleton
    fun provideRetrofit(): Retrofit = Retrofit.Builder()
        .baseUrl("https://api.example.com/")
        .addConverterFactory(MoshiConverterFactory.create())
        .build()

    @Provides @Singleton
    fun provideUserApi(retrofit: Retrofit): UserApi = retrofit.create()
}
```

#### `@Binds` for interface → implementation
Cheaper than `@Provides` (the bound impl must already be `@Inject`-constructable):
```kotlin
@Module @InstallIn(SingletonComponent::class)
abstract class RepoModule {
    @Binds abstract fun bindUserRepository(impl: UserRepositoryImpl): UserRepository
}
```

### 3. Inject where needed

```kotlin
@AndroidEntryPoint
class MainActivity : ComponentActivity() {
    @Inject lateinit var repo: UserRepository
}

@HiltViewModel
class HomeViewModel @Inject constructor(
    private val repo: UserRepository,
    savedStateHandle: SavedStateHandle,
) : ViewModel()
```

## Components & scopes — where a binding lives

Hilt defines a hierarchy of components, each corresponding to a lifecycle:

| Component | Scope annotation | Lifetime |
|---|---|---|
| `SingletonComponent` | `@Singleton` | Application |
| `ActivityRetainedComponent` | `@ActivityRetainedScoped` | Across config changes |
| `ViewModelComponent` | `@ViewModelScoped` | Per ViewModel |
| `ActivityComponent` | `@ActivityScoped` | Per Activity instance |
| `FragmentComponent` | `@FragmentScoped` | Per Fragment |
| `ViewComponent` | `@ViewScoped` | Per View |
| `ServiceComponent` | `@ServiceScoped` | Per Service |

- Unscoped bindings → **new instance every injection point**.
- Scoped bindings → cached for the component's lifetime.

**Rule of thumb**: don't scope unless you need to. Most types are fine unscoped.

## Qualifiers — when two bindings have the same type

```kotlin
@Qualifier annotation class IoDispatcher
@Qualifier annotation class MainDispatcher

@Module @InstallIn(SingletonComponent::class)
object CoroutinesModule {
    @Provides @IoDispatcher fun io(): CoroutineDispatcher = Dispatchers.IO
    @Provides @MainDispatcher fun main(): CoroutineDispatcher = Dispatchers.Main
}

class Repo @Inject constructor(
    @IoDispatcher private val io: CoroutineDispatcher,
) { ... }
```

## Jetpack integrations

- **ViewModel**: `@HiltViewModel` + `@Inject` constructor. Retrieve with `hiltViewModel()` in Compose or `by viewModels()` in Activity/Fragment.
- **Navigation + SavedStateHandle**: injected by default into `@HiltViewModel`.
- **WorkManager**: `@HiltWorker` + `HiltWorkerFactory` (see [10](10-workmanager.md)).

## Multibindings

Inject a `Set<T>` or `Map<K, V>` assembled from multiple modules:
```kotlin
@Module @InstallIn(SingletonComponent::class)
abstract class AnalyticsModule {
    @Binds @IntoSet abstract fun bindFirebase(impl: FirebaseTracker): Tracker
    @Binds @IntoSet abstract fun bindAmplitude(impl: AmplitudeTracker): Tracker
}

class Analytics @Inject constructor(private val trackers: Set<@JvmSuppressWildcards Tracker>)
```

## Assisted injection — runtime parameters

For types that need both DI deps and a runtime arg:
```kotlin
class UserDetailPresenter @AssistedInject constructor(
    private val repo: UserRepository,
    @Assisted private val userId: String,
)

@AssistedFactory
interface UserDetailPresenterFactory {
    fun create(userId: String): UserDetailPresenter
}
```
Inject the factory, call `.create(...)`.

## Testing with Hilt

### Replace bindings in tests
```kotlin
@HiltAndroidTest
@UninstallModules(NetworkModule::class)
class UserRepositoryTest {

    @get:Rule val hiltRule = HiltAndroidRule(this)

    @BindValue @JvmField val fakeApi: UserApi = FakeUserApi()
}
```

- `@UninstallModules` — swap out a module for the test.
- `@BindValue` — inject a field value as a binding.
- `HiltAndroidRule` — performs injection at test setup.

### `@TestInstallIn`
Replace a module globally across all tests:
```kotlin
@Module
@TestInstallIn(components = [SingletonComponent::class], replaces = [NetworkModule::class])
object TestNetworkModule { ... }
```

## Hilt vs Dagger vs Koin

- **Hilt**: Dagger + Android conventions + codegen. Compile-time safe. Standard choice.
- **Dagger** (plain): Hilt's parent. More flexible, more boilerplate.
- **Koin**: runtime DI (service-locator style). No codegen, faster build. Errors at runtime, not compile time. Popular in Kotlin-only projects.

## Common pitfalls

- Forgetting `@AndroidEntryPoint` → `lateinit var` is never set.
- Scoping things unnecessarily → memory leaks.
- Depending on an Activity-scoped thing from a Singleton → compile error (that's Dagger protecting you).
- `@Singleton` on a stateful class that doesn't clean up → leaks.
- Using **field injection** into ViewModels — use constructor injection with `@HiltViewModel`.
- Building custom `Retrofit`/`OkHttpClient` instances in multiple places — add to a module so the singleton is shared.

## Interview questions

- What is dependency injection and what problems does it solve?
- Hilt vs Dagger vs Koin — tradeoffs.
- What's the difference between `@Provides` and `@Binds`?
- Explain Hilt's component hierarchy. Give a scope appropriate to each layer.
- What is a qualifier? When do you need one?
- How do you inject into a ViewModel with Hilt?
- How do you swap dependencies in instrumentation tests?
- What is assisted injection?

## Sources

- Hilt documentation: https://developer.android.com/training/dependency-injection/hilt-android
- Hilt + Jetpack: https://developer.android.com/training/dependency-injection/hilt-jetpack
- Hilt testing: https://developer.android.com/training/dependency-injection/hilt-testing
- Dagger docs: https://dagger.dev/
- Dependency injection on Android: https://developer.android.com/training/dependency-injection
- Hilt codelab: https://developer.android.com/codelabs/android-hilt
