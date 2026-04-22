# 21 — Kotlin Essentials (for Android interviews)

Most senior Android interviews open with 15–30 minutes of pure Kotlin. Interviewers probe language features not because they're exotic, but because they separate "wrote a tutorial app" from "understands the tool."

## Null safety

Kotlin separates `T` (non-null) from `T?` (nullable) at the type level.

```kotlin
val name: String = "Ada"      // never null
val name: String? = null       // may be null

name?.length                   // safe call — null if name is null
name?.length ?: 0              // Elvis — default value
name!!.length                  // force unwrap — throws NPE if null
name?.let { println(it) }      // run only if non-null
```

- **Platform types** (`String!`) come from Java — no nullability info. Always assert at the boundary.
- **`lateinit var`** — non-null, initialized later. Crashes if read before assigned. Use for DI fields / view bindings.
- **`by lazy { ... }`** — val, computed on first access, thread-safe by default.

### Smart casts
```kotlin
if (x is String) x.length  // x is smart-cast to String
```
Doesn't work on `var` properties from other modules (could change between null check and use) — assign to a local `val` first.

## Data classes

```kotlin
data class User(val id: String, val name: String)
```
Auto-generates `equals`, `hashCode`, `toString`, `copy`, `componentN`. Great for DTOs, immutable models, UI state.

**Rules**: `val`/`var` in primary constructor, cannot be `abstract`/`open`/`sealed`/`inner`.

**`copy`** — non-destructive updates:
```kotlin
val updated = user.copy(name = "Bea")
```

**Careful**: data classes inherit `equals` only from the primary constructor — properties declared in the body are ignored.

## Sealed classes & sealed interfaces

Finite, exhaustive type hierarchies. The compiler knows all subclasses, so `when` doesn't need an `else`.

```kotlin
sealed interface Result<out T> {
    data class Success<T>(val data: T) : Result<T>
    data class Error(val cause: Throwable) : Result<Nothing>
    data object Loading : Result<Nothing>
}

fun <T> handle(r: Result<T>) = when (r) {
    is Result.Success -> show(r.data)
    is Result.Error -> showError(r.cause)
    Result.Loading -> showSpinner()
}
```

Prefer `sealed interface` over `sealed class` when you don't need shared state — more flexible (multiple inheritance of interfaces).

## Scope functions: `let`, `run`, `with`, `apply`, `also`

| Fn | Receiver | Returns | Common use |
|---|---|---|---|
| `let` | `it` | Block result | Null-guarded transforms |
| `run` | `this` | Block result | Compute a value given an object |
| `with` | `this` | Block result | Group calls on one target |
| `apply` | `this` | The object | Configure an object (builders) |
| `also` | `it` | The object | Side effects (logging) without breaking chain |

```kotlin
val user = User().apply {   // returns User, `this` inside
    id = "1"
    name = "Ada"
}.also {                    // returns User, `it` inside
    Timber.d("built $it")
}

val nameLen = user.name.let { it.length }   // transform
```

Rule of thumb: if you need the object back → `apply`/`also`. If you need a new value → `let`/`run`.

## Higher-order functions & lambdas

Functions are first-class: take them as parameters, return them, store them.

```kotlin
fun <T, R> List<T>.mapBy(block: (T) -> R): List<R> = map(block)

val lengths = listOf("a", "bb", "ccc").mapBy { it.length }
```

**Last-lambda rule**: when the last parameter is a lambda, you can put it outside the parens (`mapBy { it.length }` above).

## `inline` / `noinline` / `crossinline` / `reified`

### `inline`
The compiler copies the function body (and its lambda arguments) into the call site. Used to **avoid lambda allocation** and to enable non-local returns and `reified` types.

```kotlin
inline fun <T> measure(block: () -> T): T {
    val start = System.nanoTime()
    return block().also { println("${System.nanoTime() - start}ns") }
}
```

Inline sparingly — inlining a large function into many call sites bloats code.

### `noinline`
Excludes a specific lambda from inlining (when you need to pass it as a value):
```kotlin
inline fun foo(crossInline a: () -> Unit, noinline b: () -> Unit) {
    val captured = b   // requires noinline — would be illegal on an inlined lambda
}
```

### `crossinline`
The lambda **can't do non-local returns**. Useful when the lambda is invoked from another context (e.g., inside a nested object/Runnable).

### `reified`
Access a generic type's class at runtime — only available in `inline` functions.

```kotlin
inline fun <reified T> Bundle.getArg(key: String): T? = when (T::class) {
    Int::class -> getInt(key) as T
    String::class -> getString(key) as T?
    else -> null
}

val id: Int? = intent.extras?.getArg("id")
```

## Generics & variance

By default, generics are **invariant**: `List<Dog>` is NOT a `List<Animal>`.

- **`out T`** (covariant) — `T` only appears in **output** positions (returns). `List<Dog>` **is** a `List<out Animal>`.
- **`in T`** (contravariant) — `T` only appears in **input** positions. `Comparable<Animal>` **is** a `Comparable<in Dog>`.
- **`*`** (star-projection) — unknown type, read-only.

Mnemonic: **out = producer, in = consumer** (PECS from Java).

```kotlin
interface Source<out T> { fun next(): T }
interface Sink<in T> { fun accept(t: T) }
```

## Delegation

### Interface delegation (`by`)
Compose behavior without inheritance:
```kotlin
class LoggingList<T>(val wrapped: MutableList<T>) : MutableList<T> by wrapped {
    override fun add(element: T): Boolean {
        println("add $element")
        return wrapped.add(element)
    }
}
```

### Property delegation
`by lazy`, `by Delegates.observable`, `by Delegates.notNull()`, and custom delegates via `getValue`/`setValue`.

```kotlin
var count by Delegates.observable(0) { _, old, new ->
    println("$old -> $new")
}
```

Android-specific: `by viewModels()`, `by activityViewModels()`, `by hiltNavGraphViewModels()`.

## Extension functions

Add functions to existing types without inheriting:
```kotlin
fun String.toTitleCase(): String =
    split(" ").joinToString(" ") { it.replaceFirstChar(Char::uppercaseChar) }

"hello world".toTitleCase()  // "Hello World"
```

**They're static dispatch under the hood** — the receiver type is resolved at compile time, not runtime. No polymorphism.

## `object` and `companion object`

- **`object` declaration** — singleton.
- **`companion object`** — a singleton nested inside a class; replaces Java's `static`.

```kotlin
class User(val id: String) {
    companion object {
        fun empty() = User("")
    }
}
User.empty()  // called without instance
```

Add `@JvmStatic` to companion members when you need them to be real static methods in Java interop.

## Collections: eager vs lazy

- **`List`, `Map`, `Set`** — eager. Each operator creates an intermediate collection.
- **`Sequence`** — lazy. Operators are fused into a pipeline; nothing runs until a terminal op.

```kotlin
val big = list.asSequence()
    .filter { it.active }
    .map { it.name }
    .take(10)           // short-circuit
    .toList()
```

Use `Sequence` for large datasets or early-termination pipelines. For small collections, eager is faster (no overhead).

## Immutable vs mutable

- `List<T>` is read-only (not truly immutable). `MutableList<T>` is read-write.
- Prefer `listOf`, `mapOf`, `setOf` when you can. Exposes less surface, prevents accidental mutation.
- For true immutability use `kotlinx.collections.immutable`.

## `equals` / `hashCode` contract

- If `a == b`, then `a.hashCode() == b.hashCode()`.
- Equal objects that differ in hashCode → `HashMap`/`HashSet` bugs.
- Data classes generate both correctly from primary-constructor fields.

## Type aliases

```kotlin
typealias UserId = String
typealias Handler<T> = (T) -> Unit
```
Readability only — no new type at runtime.

## `value class` (inline class)

```kotlin
@JvmInline value class UserId(val raw: String)
```
A type-safe wrapper with zero runtime allocation (the compiler unwraps to the underlying primitive where possible). Great for making API signatures self-documenting.

## Coroutines tie-in

See [14](14-coroutines-flow.md) for depth. Interview flashcards:
- `suspend` = potentially suspending — doesn't block the thread.
- Structured concurrency — children live under a parent `Job`.
- `Flow` = cold reactive stream; `StateFlow`/`SharedFlow` = hot.
- `CancellationException` is special — rethrow, don't swallow.

## Java interop nuggets

- `@JvmStatic`, `@JvmField`, `@JvmOverloads`, `@JvmName`.
- Annotate companion fields with `@JvmField` to expose as real static fields.
- Kotlin `fun` types compile to `Function0`/`Function1`/… interfaces in Java.
- Nullability flows from Java as platform types (`String!`) — don't trust them implicitly.

## Common interview questions (Kotlin)

- Difference between `val` and `var`; `const val`, `lateinit`, `by lazy`.
- Data class vs regular class vs value class.
- When to use sealed class vs enum vs interface?
- Walk me through all five scope functions.
- What does `inline` actually do? When does it help vs hurt?
- What's `reified`? Why does it require `inline`?
- Explain `in`/`out`/`*` variance with a real example.
- Extension functions — how are they dispatched?
- `companion object` vs `object` vs Java `static`.
- Eager list operations vs sequences — when to pick which?
- How do `==` and `===` differ?

## Sources

- Kotlin language documentation: https://kotlinlang.org/docs/home.html
- Null safety: https://kotlinlang.org/docs/null-safety.html
- Data classes: https://kotlinlang.org/docs/data-classes.html
- Sealed classes: https://kotlinlang.org/docs/sealed-classes.html
- Scope functions: https://kotlinlang.org/docs/scope-functions.html
- Generics (variance): https://kotlinlang.org/docs/generics.html
- Delegation: https://kotlinlang.org/docs/delegation.html
- Inline functions: https://kotlinlang.org/docs/inline-functions.html
- Collections overview: https://kotlinlang.org/docs/collections-overview.html
- Sequences: https://kotlinlang.org/docs/sequences.html
- Java interop: https://kotlinlang.org/docs/java-interop.html
- Kotlin style guide (Android): https://developer.android.com/kotlin/style-guide
