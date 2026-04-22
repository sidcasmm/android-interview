# 03 — Fragments

A **Fragment** is a reusable portion of UI inside an Activity. It has its own lifecycle, its own view hierarchy, and its own input events — but cannot exist independently of an Activity. Fragments are the standard way to build adaptive UI for phones vs tablets and to host destinations in the Navigation component.

## Why fragments exist

- **Reusability**: one fragment can be shown inside multiple activities or laid out differently on tablet vs phone.
- **Modularity**: separates a screen into logical UI chunks.
- **Navigation**: the [Navigation component](https://developer.android.com/guide/navigation) uses fragments as destinations by default.
- **Lighter than activities**: cheaper to create/destroy; easier to animate between.

## Fragment lifecycle

Fragments have **two lifecycles to track**: the fragment itself, and its view (since a fragment can be detached and its view destroyed while the fragment object survives — e.g., in a back stack).

```
onAttach(Context)
  ↓
onCreate(Bundle?)
  ↓
onCreateView(inflater, container, savedInstanceState) ──► returns View
  ↓
onViewCreated(view, savedInstanceState)      ← bind views here
  ↓
onViewStateRestored(Bundle?)
  ↓
onStart()
  ↓
onResume()   [RUNNING]
  ↓
onPause()
  ↓
onStop()
  ↓
onSaveInstanceState(Bundle)
  ↓
onDestroyView()                              ← clear view references here!
  ↓
onDestroy()
  ↓
onDetach()
```

### The critical distinction
- **Fragment lifecycle**: `onAttach → ... → onDetach`
- **Fragment VIEW lifecycle**: `onCreateView → ... → onDestroyView`

When a fragment is put on the back stack, its **view is destroyed** but the fragment instance is kept. When it comes back, `onCreateView` runs again — a fresh view. This is why you must **observe flows/LiveData with `viewLifecycleOwner`, not `this`** — otherwise you'll observe twice and leak the old view.

```kotlin
override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
    super.onViewCreated(view, savedInstanceState)
    viewLifecycleOwner.lifecycleScope.launch {
        viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
            viewModel.uiState.collect { render(it) }
        }
    }
}
```

## View binding and the `onDestroyView` leak

A classic bug: holding a `ViewBinding` property across `onDestroyView`.

```kotlin
// WRONG — leaks the old view
private lateinit var binding: FragmentHomeBinding

// CORRECT — reset in onDestroyView
private var _binding: FragmentHomeBinding? = null
private val binding get() = _binding!!

override fun onCreateView(...): View {
    _binding = FragmentHomeBinding.inflate(inflater, container, false)
    return binding.root
}

override fun onDestroyView() {
    super.onDestroyView()
    _binding = null
}
```

## FragmentManager and transactions

`FragmentManager` manages a stack of fragments within an activity (or another fragment).

```kotlin
supportFragmentManager.commit {
    setReorderingAllowed(true)
    replace<DetailFragment>(R.id.fragment_container, args = bundleOf("id" to 42))
    addToBackStack("detail")
}
```

- `add` vs `replace`: `add` stacks on top (previous view stays attached); `replace` removes the current one.
- `addToBackStack(name)` enables pressing Back to pop.
- `setReorderingAllowed(true)` is recommended — it allows the framework to optimize state transitions and is required for correct animation behavior.

## Fragment-to-fragment / fragment-to-activity communication

Modern patterns (in order of preference):

### 1. Shared ViewModel (recommended)
Scope a ViewModel to the activity or nav graph; both fragments observe it.
```kotlin
// In both fragments:
private val viewModel: SharedViewModel by activityViewModels()
```

### 2. Fragment Result API
Decoupled one-shot result — fragments don't need references to each other.
```kotlin
// Sender
setFragmentResult("pickColor", bundleOf("color" to 0xFF00FF))

// Receiver
setFragmentResultListener("pickColor") { _, bundle ->
    val color = bundle.getInt("color")
}
```

### 3. Navigation component with SafeArgs
Pass typed arguments between destinations:
```kotlin
findNavController().navigate(
    HomeFragmentDirections.actionHomeToDetail(itemId = 42)
)
```

### ❌ Don't use
- Direct references (`parentFragmentManager.findFragmentByTag(...)`) — tight coupling, fragile.
- Interface callbacks into the Activity — legacy pattern, replaced by shared ViewModel.

## DialogFragment, BottomSheetDialogFragment

Dialogs should be `DialogFragment` (or `BottomSheetDialogFragment` from Material) rather than raw `AlertDialog`, because they handle config changes correctly.

## Common pitfalls

- **Leaking views** by keeping `binding` past `onDestroyView`.
- **Observing with `this` instead of `viewLifecycleOwner`** — double observers after back-stack restore.
- **Using `getContext()` when detached** — returns null or crashes.
- **Holding a reference to a fragment in the parent** — they come and go.
- **Non-empty default constructor** — fragments MUST have a no-arg constructor; use `arguments` bundle or the Navigation component.

## Interview questions

- What's the difference between fragment lifecycle and view lifecycle?
- Why use `viewLifecycleOwner` for observing flows in a fragment?
- What's the difference between `add` and `replace`?
- Compare communication options: shared ViewModel vs Fragment Result API vs Navigation args.
- What happens to a fragment on the back stack when you rotate the device?
- Why is the binding reset-to-null pattern needed?

## Sources

- Fragments guide: https://developer.android.com/guide/fragments
- Fragment lifecycle: https://developer.android.com/guide/fragments/lifecycle
- Fragment transactions: https://developer.android.com/guide/fragments/transactions
- Communicating with fragments (Result API): https://developer.android.com/guide/fragments/communicate
- View binding: https://developer.android.com/topic/libraries/view-binding
- Navigation component: https://developer.android.com/guide/navigation
