# 24 — Navigation Component (Views + Compose)

The **Jetpack Navigation component** standardizes how you move between screens, pass arguments, and handle back stacks — in both the View system (with `NavGraph` XML + Fragments) and in Compose.

## Why use it?

- Centralized graph → you can **see** the app's navigation structure.
- Typed arguments via **Safe Args** (no `Bundle` string-typing).
- Back-stack management handled for you.
- First-class **deep-link** integration.
- Built-in **animations** / shared-element transitions.
- Scoped `ViewModel` per destination or per nested graph.

---

## Navigation with Fragments (View system)

### 1. Add the graph (`res/navigation/nav_graph.xml`)
```xml
<navigation xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/nav_graph"
    app:startDestination="@id/homeFragment">

    <fragment
        android:id="@+id/homeFragment"
        android:name="com.ex.HomeFragment">
        <action
            android:id="@+id/action_home_to_detail"
            app:destination="@id/detailFragment"/>
    </fragment>

    <fragment
        android:id="@+id/detailFragment"
        android:name="com.ex.DetailFragment">
        <argument
            android:name="itemId"
            app:argType="string"/>
    </fragment>
</navigation>
```

### 2. Host with `NavHostFragment`
```xml
<androidx.fragment.app.FragmentContainerView
    android:id="@+id/nav_host"
    android:name="androidx.navigation.fragment.NavHostFragment"
    app:navGraph="@navigation/nav_graph"
    app:defaultNavHost="true"
    .../>
```

### 3. Navigate
```kotlin
// With Safe Args (recommended):
val action = HomeFragmentDirections.actionHomeToDetail(itemId = "42")
findNavController().navigate(action)

// Without Safe Args:
findNavController().navigate(
    R.id.action_home_to_detail,
    bundleOf("itemId" to "42")
)
```

### 4. Read arguments
```kotlin
// Safe Args:
private val args: DetailFragmentArgs by navArgs()
val id = args.itemId

// Plain:
val id = arguments?.getString("itemId")
```

### Enable Safe Args
In `build.gradle`:
```groovy
plugins { id 'androidx.navigation.safeargs.kotlin' }
```

## Nested graphs

Encapsulate a self-contained flow (e.g., checkout) inside its own `<navigation>` element. Useful for:
- Modularization (per-feature nav graphs).
- Scoping a `ViewModel` to the nested graph (`by hiltNavGraphViewModels(R.id.checkout_graph)`).
- Reusing a flow from multiple entry points.

## Deep links into the graph

Declare the link on a destination:
```xml
<fragment android:id="@+id/detailFragment" ...>
    <deepLink app:uri="https://example.com/items/{itemId}"/>
</fragment>
```
Navigation extracts `itemId` into the fragment args. Combined with **App Links** (`autoVerify="true"` + `assetlinks.json`), this lets a tapped URL land directly on the right screen with args populated.

To create a synthetic back stack from a deep link (so Back goes to Home, not out of the app):
```kotlin
NavDeepLinkBuilder(context)
    .setGraph(R.navigation.nav_graph)
    .setDestination(R.id.detailFragment)
    .setArguments(bundleOf("itemId" to "42"))
    .createPendingIntent()
```

## Popping & popUpTo

```xml
<action
    android:id="@+id/action_login_to_home"
    app:destination="@id/homeFragment"
    app:popUpTo="@id/loginFragment"
    app:popUpToInclusive="true"/>
```

- `popUpTo` — pop destinations off the back stack up to (and optionally including) the specified one.
- `popUpToInclusive="true"` + target = start destination → replaces the stack; often used after login.

## Single-top navigation

```xml
app:launchSingleTop="true"
```
Avoid stacking duplicates of the same destination (bottom-nav behavior).

## Animations & transitions

```xml
<action android:id="@+id/action_home_to_detail"
    app:destination="@id/detailFragment"
    app:enterAnim="@anim/slide_in_right"
    app:exitAnim="@anim/slide_out_left"
    app:popEnterAnim="@anim/slide_in_left"
    app:popExitAnim="@anim/slide_out_right"/>
```

For shared-element transitions, set a transition name on both source & target views and pass a `FragmentNavigator.Extras`.

## BottomNavigationView + NavController

```kotlin
val navController = findNavController(R.id.nav_host)
bottomNav.setupWithNavController(navController)
```

Handles item selection, back-stack per tab (via `NavigationUI.setupWithNavController` on Material 1.4+ with multiple back stacks enabled).

## Navigation in Hilt-enabled apps

- Destinations with `@AndroidEntryPoint` work seamlessly.
- `by hiltNavGraphViewModels(graphId)` — scope a ViewModel to a nested graph.

---

## Navigation in Compose

`androidx.navigation:navigation-compose` swaps XML + fragments for **composable destinations** using string routes.

### Setup
```kotlin
@Composable
fun AppNav() {
    val navController = rememberNavController()

    NavHost(navController, startDestination = "home") {
        composable("home") {
            HomeScreen(onItem = { id -> navController.navigate("detail/$id") })
        }
        composable(
            route = "detail/{itemId}",
            arguments = listOf(navArgument("itemId") { type = NavType.StringType }),
        ) { backStackEntry ->
            val id = backStackEntry.arguments!!.getString("itemId")!!
            DetailScreen(itemId = id)
        }
    }
}
```

### Navigating
```kotlin
navController.navigate("detail/42")

// with popUpTo:
navController.navigate("home") {
    popUpTo("home") { inclusive = true }
    launchSingleTop = true
}

// back:
navController.popBackStack()
```

### ViewModel scoped to the route
```kotlin
composable("detail/{id}") { 
    val vm: DetailViewModel = hiltViewModel()  // scoped to this destination
    DetailScreen(vm)
}
```

### ViewModel scoped to a nested graph
```kotlin
navigation(startDestination = "checkout/cart", route = "checkout") {
    composable("checkout/cart") {
        val vm: CheckoutViewModel = hiltViewModel(
            remember(it) { navController.getBackStackEntry("checkout") }
        )
        CartScreen(vm)
    }
    composable("checkout/pay") { /* same VM */ }
}
```

### Deep links in Compose
```kotlin
composable(
    route = "detail/{itemId}",
    deepLinks = listOf(navDeepLink { uriPattern = "https://example.com/items/{itemId}" }),
) { ... }
```

### Type-safe Navigation (Compose, modern)

Since Navigation 2.8, Compose supports **Kotlin Serialization-based typed routes** — no string URIs, no manual arg parsing:

```kotlin
@Serializable data class Detail(val itemId: String)

NavHost(navController, startDestination = Home) {
    composable<Home> { HomeScreen(onItem = { navController.navigate(Detail(it)) }) }
    composable<Detail> {
        val args = it.toRoute<Detail>()
        DetailScreen(args.itemId)
    }
}
```
Prefer this in new code. Requires `kotlinx-serialization` plugin.

---

## Choosing: Navigation component vs manual fragment transactions

Use the Navigation component when:
- You have multiple screens with back-stack semantics.
- You need deep linking.
- You want typed args.

Skip it when:
- You have 1 activity + 1 fragment.
- You use pure Compose and `when`-based state to switch screens (rare — Navigation Compose is still usually simpler).

## Result passing (Compose Navigation)

```kotlin
// From B back to A — set on the previous entry's SavedStateHandle
navController.previousBackStackEntry
    ?.savedStateHandle
    ?.set("result", pickedValue)
navController.popBackStack()

// In A — observe
val result = navController.currentBackStackEntry
    ?.savedStateHandle
    ?.getStateFlow<String?>("result", null)
    ?.collectAsStateWithLifecycle()
```

For Fragments, use the [Fragment Result API](03-fragments.md#1-shared-viewmodel-recommended).

## Common pitfalls

- **Duplicate navigation calls** on double-tap → use `launchSingleTop = true` or debounce clicks.
- **Back stack confusion** — `popUpTo` without `inclusive` keeps the target; add `inclusive = true` if you want it gone.
- **Args typed as nullable string for IDs** — use the typed args machinery.
- **Deep link pointing at a destination behind login** — synthesize a login redirect; save the intended target, resume after auth.
- **Storing navigation state in a ViewModel** — don't; `NavController`'s back-stack entry is the source of truth.
- **Using `findNavController()` from a Fragment's `onCreate`** — the `NavHostFragment` may not have attached the fragment yet; use `onViewCreated`.

## Interview questions

- What problems does the Navigation component solve over manual `FragmentTransaction`s?
- What are Safe Args and why do you want them?
- Explain `popUpTo` + `inclusive` with the post-login flow.
- How do deep links work through the Navigation graph?
- How do you scope a ViewModel to a nested graph / a Compose destination?
- How does Compose Navigation differ from the XML one? When would you mix?
- How do you pass a result back from a destination?

## Sources

- Navigation overview: https://developer.android.com/guide/navigation
- Get started with Navigation: https://developer.android.com/guide/navigation/get-started
- Safe Args: https://developer.android.com/guide/navigation/use-graph/safe-args
- Nested graphs: https://developer.android.com/guide/navigation/design/nested-graphs
- Deep links: https://developer.android.com/guide/navigation/design/deep-link
- Conditional navigation / login: https://developer.android.com/guide/navigation/use-graph/conditional
- Navigation Compose: https://developer.android.com/develop/ui/compose/navigation
- Type-safe Navigation in Compose: https://developer.android.com/guide/navigation/design/type-safety
- Multiple back stacks: https://developer.android.com/guide/navigation/backstack/multi-back-stacks
