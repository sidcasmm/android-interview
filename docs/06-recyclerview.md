# 06 — RecyclerView

`RecyclerView` is a flexible, efficient container for large data sets. It reuses ("recycles") off-screen views to render potentially unbounded lists with a bounded number of view objects. Interviewers probe this heavily because it exposes your understanding of view performance, adapters, and diffing.

## Core components

| Piece | Role |
|---|---|
| **RecyclerView** | The scrollable container |
| **Adapter** | Turns data items into bound views |
| **ViewHolder** | Holds references to a single item's views (cached `findViewById`) |
| **LayoutManager** | Positions items: Linear, Grid, Staggered, custom |
| **ItemAnimator** | Animates add/remove/move (default: `DefaultItemAnimator`) |
| **ItemDecoration** | Draw dividers/offsets around items |

## The ViewHolder pattern

The key optimization: inflating views and running `findViewById` is expensive. A `ViewHolder` caches those references so `onBindViewHolder` is just a property update.

```kotlin
class UserAdapter(
    private val onClick: (User) -> Unit
) : ListAdapter<User, UserAdapter.VH>(UserDiff) {

    inner class VH(val binding: ItemUserBinding) : RecyclerView.ViewHolder(binding.root) {
        fun bind(user: User) {
            binding.name.text = user.name
            binding.avatar.load(user.avatarUrl)
            binding.root.setOnClickListener { onClick(user) }
        }
    }

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): VH {
        val binding = ItemUserBinding.inflate(
            LayoutInflater.from(parent.context), parent, false
        )
        return VH(binding)
    }

    override fun onBindViewHolder(holder: VH, position: Int) {
        holder.bind(getItem(position))
    }
}

object UserDiff : DiffUtil.ItemCallback<User>() {
    override fun areItemsTheSame(a: User, b: User) = a.id == b.id
    override fun areContentsTheSame(a: User, b: User) = a == b
}
```

## How recycling works — the four-layer lookup

When `RecyclerView` needs a ViewHolder for a given position, it searches **four caches in order**. Each one is faster than the next because it requires less work:

```
┌──────────────────────────────────────────────────────────────┐
│  LayoutManager asks Recycler.getViewForPosition(position)    │
└────────────────────────┬─────────────────────────────────────┘
                         │
                         ▼
   ┌──────────────────────────────────┐
   │ 1. Attached Scrap / Changed Scrap│   same position, still bound
   │    (views in current layout pass)│   → skip create & bind
   └────────────┬─────────────────────┘
                │  miss
                ▼
   ┌──────────────────────────────────┐
   │ 2. mCachedViews (default 2)      │   recently off-screen,
   │    keyed by position + id        │   STILL BOUND
   └────────────┬─────────────────────┘   → skip create & bind
                │  miss
                ▼
   ┌──────────────────────────────────┐
   │ 3. ViewCacheExtension            │   custom hook (rare)
   └────────────┬─────────────────────┘
                │  miss
                ▼
   ┌──────────────────────────────────┐
   │ 4. RecycledViewPool              │   keyed by viewType only
   │    (shared pool, UNBOUND views)  │   → skip create, run onBindViewHolder
   └────────────┬─────────────────────┘
                │  miss
                ▼
       onCreateViewHolder + onBindViewHolder    ← the expensive path
```

### What each layer actually caches

**1. Attached scrap** (`mAttachedScrap` + `mChangedScrap`)
- Views currently on screen at the start of a layout pass.
- Used **within a single layout pass** when items change slightly — e.g., `notifyItemChanged(3)` lets the LayoutManager grab the existing view at position 3 from scrap, apply the update, and reattach.
- Keyed by **adapter position** — a hit means the view is still displaying the right data, no rebind needed.

**2. mCachedViews** (the cache, default size 2)
- Views that just scrolled off-screen. **Still bound** to their data.
- Hits when the user scrolls a few pixels, then scrolls back — the view pops right back with no `onBindViewHolder`.
- Tuned via `setItemViewCacheSize(n)`. Increase for short lists users scroll back over; don't increase for long feeds (wastes memory).

**3. ViewCacheExtension**
- Custom plug-in point. Implement your own `ViewCacheExtension.getViewForPositionAndType(...)` to short-circuit the default lookup. Rare in app code; used for advanced recycling strategies (e.g., preloading views from a worker thread).

**4. RecycledViewPool** (the actual pool)
- Holds views that have been **unbound** (their data is no longer valid for the current position).
- Keyed by **viewType only** — any position can reuse any view of the same type.
- Requires `onBindViewHolder` to rebind the new data.
- Default capacity: 5 per viewType. Tune with `setMaxRecycledViews(viewType, n)` for dense grids / heterogeneous feeds.

### The key distinction — cache vs pool

The search results sum this up well: **"Cache deals with position; pool deals with viewType."**
- A view in the **cache** still belongs to its old position → immediate reuse with no binding.
- A view in the **pool** is just "a view of type X" → must be rebound before display.

### Sharing a pool across nested RecyclerViews

When you have nested RecyclerViews with the same item types (e.g., a vertically-scrolling feed of horizontally-scrolling carousels), every inner RecyclerView inflates its own ViewHolders by default. Share one pool across all of them and the total inflation count drops dramatically:

```kotlin
val sharedPool = RecyclerView.RecycledViewPool()
outerAdapter.onCreateViewHolder = { parent, viewType ->
    val inner = RecyclerView(parent.context)
    inner.setRecycledViewPool(sharedPool)        // ← share
    inner.adapter = InnerAdapter()
    OuterVH(inner)
}
```

Set `sharedPool.setMaxRecycledViews(viewType, n)` to something reasonable (e.g., total items visible across all carousels).

### Further reading on RecyclerView internals
- [RecyclerView reference — official](https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView)
- [How RecyclerView works internally (Niharika Arora, Tata 1mg / Medium)](https://medium.com/1mgofficial/how-recyclerview-works-internally-71290de5d2c4)
- [Deep Dive Into the RecyclerView (Naveen Goyal, Medium)](https://medium.com/@naveengoyal87/deep-dive-into-the-recyclerview-73868f3b38ed)
- [Anatomy of RecyclerView: a Search for a ViewHolder (Pavel Shmakov, AndroidPub)](https://medium.com/android-news/anatomy-of-recyclerview-part-1-a-search-for-a-viewholder-404ba3453714)
- [ScrapViews and View Cache — the 2-level caching (Dhruvam, Medium)](https://medium.com/@dhruvamsharma/what-happens-when-a-recyclerview-ask-for-a-new-view-c97f02f9652)
- [Reduce ViewHolder inflation with shared RecycledViewPool (Takeshi Hagikura)](https://medium.com/@thagikura/reduce-the-number-of-inflation-of-viewholders-drastically-by-sharing-a-viewpool-across-multiple-249d5fc6d28)

## LayoutManagers

- **`LinearLayoutManager`** — vertical or horizontal list.
- **`GridLayoutManager`** — grid with fixed column count.
- **`StaggeredGridLayoutManager`** — variable-height items (Pinterest-style).
- **Custom** — override `onLayoutChildren`, `generateDefaultLayoutParams`, `scrollVerticallyBy`.

## DiffUtil & ListAdapter — the correct way to update data

Don't call `notifyDataSetChanged()`. It's a sledgehammer: recomputes everything, kills animations, and scrolls jump. Instead, diff the list and emit precise `notifyItem*` events.

- **`DiffUtil`** — computes the delta between two lists using Myers' algorithm.
- **`ListAdapter<T, VH>`** — a RecyclerView adapter that runs `DiffUtil` on a background thread for you. Just call `submitList(newList)`.

`DiffUtil.ItemCallback` has two methods:
- `areItemsTheSame(a, b)` — do they represent the same logical item? (usually check IDs)
- `areContentsTheSame(a, b)` — is the visible content identical? (determines whether to rebind)

For large lists where diffing is slow, use **`AsyncListDiffer`** or **Paging 3** (see below).

## Item types (heterogeneous lists)

Override `getItemViewType(position)` and handle each type in `onCreateViewHolder`. Common pattern for feeds with headers, sections, ads.

## Payloads — partial rebinds

When only part of an item changes (e.g., "like count"), you can avoid rebinding the whole view:

```kotlin
override fun onBindViewHolder(holder: VH, position: Int, payloads: List<Any>) {
    if (payloads.isEmpty()) {
        super.onBindViewHolder(holder, position, payloads)
    } else {
        holder.updateLikeCount(getItem(position).likes)
    }
}
```

`DiffUtil.ItemCallback.getChangePayload(old, new)` tells the adapter what changed.

## Scrolling & performance

- **`setHasFixedSize(true)`** if the RecyclerView's own size never changes with data — skips remeasure passes.
- **`setItemViewCacheSize(n)`** — tune how many views are cached outside the pool.
- **Image loading**: use Coil/Glide with `RecyclerView` scroll-listener pause/resume.
- **Prefetch**: enabled by default; keeps off-screen items ready.
- **Nested RecyclerViews**: share a `RecycledViewPool` via `setRecycledViewPool()`.
- **Avoid heavy work in `onBindViewHolder`** — it runs on the main thread for every item.

## Paging 3 — for large/remote data

When data is too large to hold in memory (network-backed feeds), use [Paging 3](https://developer.android.com/topic/libraries/architecture/paging/v3-overview): `PagingSource` + `Pager` → `PagingData` → `PagingDataAdapter`. Handles loading states, placeholders, retries, and DB+network combined via `RemoteMediator`.

## Swipe, drag, selection

- **`ItemTouchHelper`** — swipe-to-dismiss and drag-to-reorder.
- **`SelectionTracker`** (recyclerview-selection library) — multi-select with contextual action bar.

## Common pitfalls

- Calling `notifyDataSetChanged()` instead of using `DiffUtil`.
- Holding `position` inside a click listener — it becomes stale when items move. Use `bindingAdapterPosition` **at click time**.
- Heavy work in `onBindViewHolder` (image decode, JSON parsing).
- Mutable data passed to `submitList` then mutated in place — DiffUtil sees no difference. Submit a **new list** of immutable items.
- Forgetting `setHasStableIds(true)` + overriding `getItemId()` when you want animation continuity across full refreshes.

## Interview questions

- How does RecyclerView recycle views? What caches are involved?
- What does ViewHolder solve that plain ListView didn't?
- Why is `notifyDataSetChanged()` considered bad?
- Explain `DiffUtil.ItemCallback`. What's the difference between the two methods?
- How would you build a list with multiple item types?
- How do you detect the current item position inside a click listener safely?
- How does Paging 3 differ from an in-memory RecyclerView?

## Sources

- RecyclerView guide: https://developer.android.com/develop/ui/views/layout/recyclerview
- RecyclerView reference: https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView
- ListAdapter + DiffUtil: https://developer.android.com/reference/androidx/recyclerview/widget/ListAdapter
- DiffUtil reference: https://developer.android.com/reference/androidx/recyclerview/widget/DiffUtil
- Paging 3: https://developer.android.com/topic/libraries/architecture/paging/v3-overview
- ItemTouchHelper: https://developer.android.com/reference/androidx/recyclerview/widget/ItemTouchHelper
