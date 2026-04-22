# 18 — Testing

Android testing splits into three buckets: **unit tests** (JVM-only, fast), **instrumented tests** (on-device or emulator), and **UI tests** (Espresso or Compose). A healthy test suite follows the pyramid: many unit tests, some integration, few UI.

## Where tests live

```
app/
├── src/main/          ← production code
├── src/test/          ← JVM unit tests (fast)
└── src/androidTest/   ← instrumented tests (need device/emulator)
```

## JVM unit tests

Fast — milliseconds. Run on the JVM, no Android framework.

### Basic test
```kotlin
class UserRepositoryTest {

    private val api = FakeUserApi()
    private val repo = UserRepository(api)

    @Test
    fun `fetchUsers returns list from api`() = runTest {
        api.queueResponse(listOf(User("1", "Ada")))

        val users = repo.fetchUsers()

        assertEquals(listOf(User("1", "Ada")), users)
    }
}
```

### Testing coroutines

Use `kotlinx-coroutines-test`:

- **`runTest { ... }`** — runs a test body with a test dispatcher; `delay()` is skipped.
- **`StandardTestDispatcher`** — explicit scheduler; use `advanceTimeBy`, `runCurrent`.
- **`UnconfinedTestDispatcher`** — eager execution; good for simple cases.

```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
class LoginViewModelTest {

    private val dispatcher = UnconfinedTestDispatcher()

    @Before fun setup() { Dispatchers.setMain(dispatcher) }
    @After  fun tearDown() { Dispatchers.resetMain() }

    @Test
    fun loginUpdatesState() = runTest {
        val vm = LoginViewModel(FakeAuthRepo())
        vm.login("a", "b")
        assertTrue(vm.state.value.loggedIn)
    }
}
```

Why `Dispatchers.setMain`? `viewModelScope` uses `Dispatchers.Main`, which doesn't exist on the JVM — the test dispatcher provides it.

### Testing Flows

**Turbine** is the canonical library:
```kotlin
@Test
fun stateEmitsLoadingThenLoaded() = runTest {
    viewModel.state.test {
        assertEquals(UiState.Loading, awaitItem())
        viewModel.load()
        assertEquals(UiState.Loaded(data), awaitItem())
        cancelAndIgnoreRemainingEvents()
    }
}
```

### Mocking vs fakes

- **Fakes** — hand-written simple implementations (`FakeUserApi`). **Preferred** — readable, no framework overhead.
- **Mocks** (MockK, Mockito) — auto-generated stubs. Handy for interfaces with many methods, but easy to overspecify.
- Don't mock what you don't own if you can help it; wrap third-party APIs in your own abstraction and fake that instead.

Kotlin-specific: prefer **MockK** over Mockito — first-class support for `final` classes, coroutines, and extension functions.

## Instrumented tests (`androidTest`)

Need a device/emulator. Slower. Used for:
- Testing Android-framework-dependent code (DB, SharedPreferences, system services).
- End-to-end UI flows.

### Room database test
```kotlin
@RunWith(AndroidJUnit4::class)
class UserDaoTest {
    private lateinit var db: AppDatabase
    private lateinit var dao: UserDao

    @Before fun setup() {
        val ctx = ApplicationProvider.getApplicationContext<Context>()
        db = Room.inMemoryDatabaseBuilder(ctx, AppDatabase::class.java)
            .allowMainThreadQueries()
            .build()
        dao = db.userDao()
    }

    @After fun tearDown() { db.close() }

    @Test fun insertAndRead() = runTest {
        dao.upsert(User("1", "Ada"))
        assertEquals("Ada", dao.findById("1")?.name)
    }
}
```

## Espresso — UI testing for View-based UI

```kotlin
@Test fun loginFlow() {
    ActivityScenario.launch(LoginActivity::class.java)

    onView(withId(R.id.email)).perform(typeText("a@b.com"))
    onView(withId(R.id.password)).perform(typeText("pw"), closeSoftKeyboard())
    onView(withId(R.id.submit)).perform(click())

    onView(withId(R.id.welcome)).check(matches(isDisplayed()))
}
```

### IdlingResources
Espresso waits for the app to be idle. For async work (network, coroutines), register an `IdlingResource` so Espresso knows when to proceed. Coroutines don't need this automatically — use a `TestDispatcher` or `CountingIdlingResource` around network calls.

## Compose UI testing

```kotlin
@get:Rule val composeRule = createAndroidComposeRule<MainActivity>()

@Test
fun submitEnabledWhenValid() {
    composeRule.onNodeWithTag("email").performTextInput("a@b.com")
    composeRule.onNodeWithTag("password").performTextInput("secret1")

    composeRule.onNodeWithText("Submit")
        .assertIsEnabled()
        .performClick()

    composeRule.onNodeWithText("Welcome").assertIsDisplayed()
}
```

- **Semantics tree** is the API surface — use `testTag`, `contentDescription`, or text for finders.
- Assert state with `assertIsDisplayed`, `assertTextEquals`, `assertIsEnabled`, etc.
- **`composeRule.waitUntil { ... }`** for async assertions.

## Hilt in tests

See [15](15-dependency-injection.md#testing-with-hilt). Key tools: `HiltAndroidRule`, `@UninstallModules`, `@BindValue`, `@TestInstallIn`.

## Test doubles: patterns

### Dispatcher injection
Make dispatchers injectable so you can swap them in tests:
```kotlin
class Repo(private val io: CoroutineDispatcher = Dispatchers.IO) {
    suspend fun load() = withContext(io) { /*...*/ }
}
```

### Fake repository with a seedable state
```kotlin
class FakeUserRepo : UserRepository {
    var users = listOf<User>()
    override suspend fun fetchUsers() = users
}
```

### `TestObserver` / `Turbine` for Flow assertions
Prefer Turbine — simple, thorough, handles cancellation.

## Screenshot testing

- **Paparazzi** (Square) — JVM screenshot tests that render Android views without a device. Very fast.
- **Roborazzi** — screenshot testing with Robolectric.
- **Compose Preview Screenshot Testing** — official Android Studio feature.

## What to test vs what not to test

- ✅ ViewModels, use-cases, repos, DAOs, mappers, complex UI logic.
- ✅ Critical happy-path flows with instrumented/Espresso.
- ❌ Framework behavior itself (you don't need to test that Room inserts).
- ❌ Private implementation details — tests should survive refactors.
- ❌ Getter/setter trivia.

## Common pitfalls

- Forgetting `Dispatchers.setMain(testDispatcher)` in a ViewModel test → `NPE` or tests that hang.
- Using real network in unit tests → flaky.
- Testing Compose UIs by finding by exact text including punctuation → fragile; prefer `testTag`.
- Over-mocking → tests that pass but hide real bugs. Prefer fakes.
- Running instrumented tests for logic that could be unit-tested → slow pipelines.
- Leaking state between tests (shared singletons, in-memory DB not closed).

## Interview questions

- When do you use a unit test vs an instrumented test?
- How do you test code that uses `viewModelScope`?
- What does `Dispatchers.setMain` do?
- Fakes vs mocks — when and why?
- How do you assert on a `StateFlow`/`Flow`?
- How does Compose UI testing find nodes?
- What's an `IdlingResource`? When do you still need one?
- How do you swap a Hilt binding in a test?

## Sources

- Android testing guide: https://developer.android.com/training/testing
- Fundamentals of testing: https://developer.android.com/training/testing/fundamentals
- Testing Kotlin coroutines on Android: https://developer.android.com/kotlin/coroutines/test
- Espresso: https://developer.android.com/training/testing/espresso
- Compose testing: https://developer.android.com/develop/ui/compose/testing
- Hilt testing guide: https://developer.android.com/training/dependency-injection/hilt-testing
- Turbine (Cash App): https://github.com/cashapp/turbine
- MockK: https://mockk.io/
- Paparazzi: https://github.com/cashapp/paparazzi
