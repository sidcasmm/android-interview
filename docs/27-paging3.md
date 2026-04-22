# 27 — Paging 3

Paging 3 is the Jetpack library for **incrementally loading large, possibly infinite data sets** into a list UI — whether the data lives in memory, Room, a network API, or a combination. It handles the fiddly parts: triggering loads, tracking state (`Loading`/`Error`/`NotLoading`), retrying, placeholders, config changes, and deduplication.

## When to use it

- Feeds, search results, chat history — lists you can't fit in memory.
- Items come in pages from an API or a large local DB.
- You want built-in load indicators and retries in the UI.

Skip it for small in-memory lists — a plain `RecyclerView` + `ListAdapter` is simpler.

## Core pieces

| Piece | Role |
|---|---|
| `PagingSource<Key, Value>` | Loads one page at a time, given a key (offset, cursor, page number) |
| `Pager` | Configures page size, prefetch; emits `Flow<PagingData<Value>>` |
| `PagingData<T>` | A snapshot stream of pages; UI-consumable |
| `PagingDataAdapter<T, VH>` | RecyclerView adapter that accepts `PagingData` |
| `LazyPagingItems<T>` | Compose-side equivalent |
| `RemoteMediator` | Coordinates network fetches into a local DB (offline-first) |

---

## Minimal flow — network-only

### 1. PagingSource
```kotlin
class UsersPagingSource(
    private val api: UserApi,
) : PagingSource<Int, User>() {

    override suspend fun load(params: LoadParams<Int>): LoadResult<Int, User> = try {
        val page = params.key ?: 1
        val response = api.users(page = page, size = params.loadSize)
        LoadResult.Page(
            data = response.users,
            prevKey = if (page == 1) null else page - 1,
            nextKey = if (response.users.isEmpty()) null else page + 1,
        )
    } catch (e: IOException) { LoadResult.Error(e) }
      catch (e: HttpException) { LoadResult.Error(e) }

    override fun getRefreshKey(state: PagingState<Int, User>): Int? =
        state.anchorPosition?.let { pos ->
            state.closestPageToPosition(pos)?.prevKey?.plus(1)
                ?: state.closestPageToPosition(pos)?.nextKey?.minus(1)
        }
}
```

- `LoadParams.key` is the page token you return from the previous page (`null` on the first load).
- `loadSize` is `PagingConfig.pageSize` + optional prefetch.
- `getRefreshKey` tells Paging where to resume after a `refresh()` — preserves scroll position.

### 2. Pager + ViewModel
```kotlin
class UsersViewModel(api: UserApi) : ViewModel() {
    val users: Flow<PagingData<User>> = Pager(
        config = PagingConfig(pageSize = 20, prefetchDistance = 5),
        pagingSourceFactory = { UsersPagingSource(api) },
    ).flow.cachedIn(viewModelScope)
}
```

- **`cachedIn(scope)`** — critical. It keeps the stream multicast across configuration changes (otherwise every collect creates a fresh `PagingSource`).

### 3. Collect in UI (RecyclerView)

```kotlin
class UserAdapter : PagingDataAdapter<User, UserVH>(UserDiff) { /* same as ListAdapter */ }

lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.users.collectLatest { adapter.submitData(it) }
    }
}
```

### 4. Collect in UI (Compose)
```kotlin
val lazyItems = viewModel.users.collectAsLazyPagingItems()

LazyColumn {
    items(lazyItems.itemCount, key = lazyItems.itemKey { it.id }) { i ->
        val user = lazyItems[i] ?: return@items   // placeholder
        UserRow(user)
    }
}
```

### 5. Load state UI

```kotlin
// RecyclerView
adapter.addLoadStateListener { states ->
    progressBar.isVisible = states.refresh is LoadState.Loading
    retryButton.isVisible = states.refresh is LoadState.Error
}

// Or via ConcatAdapter + LoadStateAdapter (footer/header for append/prepend state):
recyclerView.adapter = adapter.withLoadStateHeaderAndFooter(
    header = UserLoadStateAdapter { adapter.retry() },
    footer = UserLoadStateAdapter { adapter.retry() },
)

// Compose:
when (val state = lazyItems.loadState.refresh) {
    is LoadState.Loading -> FullScreenSpinner()
    is LoadState.Error -> ErrorState(onRetry = lazyItems::retry)
    else -> Unit
}
```

---

## PagingConfig — what the knobs do

```kotlin
PagingConfig(
    pageSize = 20,              // items per load
    prefetchDistance = 5,       // trigger load when within N items of the edge
    initialLoadSize = 40,       // bigger first load for snappier launch
    enablePlaceholders = true,  // show null items for unloaded positions
    maxSize = 200,              // drop pages beyond this to save memory (default: unbounded)
)
```

- **Placeholders** — you render "skeletons" at known unloaded positions. Requires the source to know the total count.
- **`maxSize`** — a sliding window. Enable when lists can grow huge and you don't need random-scroll-back without re-fetch.

---

## Offline-first with `RemoteMediator`

Pair a **Room-backed** `PagingSource` (your source of truth) with a `RemoteMediator` that fills the DB from the network as the user scrolls.

### Diagram
```
UI ← PagingData ← Pager(pagingSource = room.usersPagingSource())
                                         ↑
                           RemoteMediator — fetches + inserts into Room
```

### Skeleton
```kotlin
@OptIn(ExperimentalPagingApi::class)
class UserRemoteMediator(
    private val db: AppDatabase,
    private val api: UserApi,
) : RemoteMediator<Int, User>() {

    override suspend fun load(
        loadType: LoadType,
        state: PagingState<Int, User>,
    ): MediatorResult = try {
        val page = when (loadType) {
            LoadType.REFRESH -> 1
            LoadType.PREPEND -> return MediatorResult.Success(endOfPaginationReached = true)
            LoadType.APPEND -> {
                val last = state.lastItemOrNull() ?: return MediatorResult.Success(true)
                db.userDao().getNextPage(last.id)
            }
        }
        val response = api.users(page, state.config.pageSize)
        db.withTransaction {
            if (loadType == LoadType.REFRESH) db.userDao().clear()
            db.userDao().upsertAll(response.users)
        }
        MediatorResult.Success(endOfPaginationReached = response.users.isEmpty())
    } catch (e: Exception) { MediatorResult.Error(e) }
}

val pager = Pager(
    config = PagingConfig(pageSize = 20),
    remoteMediator = UserRemoteMediator(db, api),
    pagingSourceFactory = { db.userDao().pagingSource() },
)
```

### Handling refresh triggers
- Pull-to-refresh → `adapter.refresh()` or `lazyItems.refresh()`.
- Background sync → invalidate the `PagingSource` (Room does this automatically when the table changes).

---

## Transformations

`PagingData` supports operators, but they run per-item on the UI-facing flow:

```kotlin
val uiItems: Flow<PagingData<UiUser>> = repo.users()
    .map { pagingData ->
        pagingData
            .map { user -> user.toUi() }                 // model → UI mapping
            .insertSeparators { a, b ->                  // section headers
                when {
                    a == null -> null
                    b == null -> null
                    a.name.first() != b.name.first() -> HeaderItem(b.name.first())
                    else -> null
                }
            }
    }
    .cachedIn(viewModelScope)
```

Operators available: `map`, `filter`, `insertSeparators`, `insertHeaderItem`, `insertFooterItem`.

---

## Testing

### PagingSource directly
```kotlin
@Test
fun firstPage() = runTest {
    val source = UsersPagingSource(FakeApi(users = (1..20).map { User(it.toString(), "u$it") }))
    val result = source.load(PagingSource.LoadParams.Refresh(null, 20, false))
    assertEquals(20, (result as PagingSource.LoadResult.Page).data.size)
}
```

### PagingDataAdapter integration
`AsyncPagingDataDiffer` + a `TestListUpdateCallback` lets you verify adapter behavior without a RecyclerView.

---

## Common pitfalls

- **Forgetting `cachedIn(scope)`** → fresh `PagingSource` on every collect, lost state on rotation.
- **Unstable keys** in `getRefreshKey` → scroll jumps on refresh.
- **Using `PagingSource` for mutable data** — Room-backed is the right answer when items change, because Room invalidates the source.
- **Blocking or long work in `load`** — it's `suspend`, but still runs on a coroutine. Wrap network properly; respect cancellation.
- **Not propagating `HttpException` / `IOException`** — returning `LoadResult.Page(emptyList(), ...)` on failure hides errors from the UI.
- **Heavy transforms per item** — they run on the main dispatcher unless you use `.flowOn(...)` before `.map`.
- **Compose: missing `key`** in `items(...)` → excessive re-composition; use `lazyItems.itemKey { ... }`.

## Interview questions

- What's `PagingSource`? What does `getRefreshKey` do?
- What's `cachedIn` and why do you need it?
- How do you implement offline-first with Paging 3?
- Difference between `PagingData`, `PagingState`, and `LoadState`.
- How does scroll position survive rotation in Paging 3?
- How do you add a section header without mutating your data model?
- When would you NOT use Paging 3?

## Sources

- Paging 3 overview: https://developer.android.com/topic/libraries/architecture/paging/v3-overview
- Load and display paged data: https://developer.android.com/topic/libraries/architecture/paging/v3-paged-data
- Network + database paging (RemoteMediator): https://developer.android.com/topic/libraries/architecture/paging/v3-network-db
- Transform paging streams: https://developer.android.com/topic/libraries/architecture/paging/v3-transform
- Paging with Compose: https://developer.android.com/develop/ui/compose/lists#large-datasets
- Testing Paging: https://developer.android.com/topic/libraries/architecture/paging/test
