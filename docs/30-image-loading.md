# 30 — Image Loading

Image loading is one of those "solved problems" you should never re-solve. Use a library — **Coil** (Kotlin-first, coroutine-based) or **Glide** (mature, fast). But interviewers love probing the *internals* because it packs memory management, caching, threading, and lifecycle into one question.

## What an image library has to do

1. **Load** bytes from a source: URL, file, content URI, resource, raw `ByteArray`.
2. **Decode** at a target size (not the full 4K photo for a 200dp thumbnail).
3. **Transform** (circle crop, rounded corners, blur, color filters).
4. **Cache** in memory and on disk.
5. **Hand back to the UI thread** to set the bitmap.
6. **Cancel/clean up** when the view or composition goes away.
7. **Deduplicate** concurrent identical requests.

Doing this correctly by hand is a lot of code; the stakes are OOM on low-end devices and jank on scroll.

---

## Coil (recommended for new Kotlin/Compose apps)

- Kotlin-first, coroutines, OkHttp, Jetpack-friendly.
- Small footprint; pairs naturally with Compose.
- Extension-based: plugins for GIF, SVG, video frames.

### Setup
```groovy
implementation("io.coil-kt:coil-compose:2.6.0")
```

### Compose
```kotlin
AsyncImage(
    model = user.avatarUrl,
    contentDescription = user.name,
    modifier = Modifier.size(48.dp).clip(CircleShape),
    placeholder = painterResource(R.drawable.avatar_placeholder),
    error = painterResource(R.drawable.avatar_error),
)
```

Full control via `rememberAsyncImagePainter` or `SubcomposeAsyncImage` (per-state slots for `Loading`, `Success`, `Error`).

### Views
```kotlin
imageView.load("https://…/pic.jpg") {
    crossfade(true)
    placeholder(R.drawable.placeholder)
    transformations(CircleCropTransformation())
    listener(
        onError = { _, result -> Timber.e(result.throwable) },
    )
}
```

### Custom `ImageLoader`
Share one per app, configure cache / OkHttp / dispatcher:
```kotlin
val loader = ImageLoader.Builder(context)
    .memoryCache { MemoryCache.Builder(context).maxSizePercent(0.25).build() }
    .diskCache { DiskCache.Builder().directory(context.cacheDir.resolve("images")).maxSizeBytes(50L * 1024 * 1024).build() }
    .okHttpClient(okHttp)     // share with API client for header auth
    .crossfade(true)
    .build()
```

---

## Glide

- Mature, widely deployed, Java-friendly.
- Advanced bitmap pooling (reuses bitmap memory — reduces GC pressure).
- Rich transformation ecosystem.

### Setup
```groovy
implementation("com.github.bumptech.glide:glide:4.16.0")
ksp("com.github.bumptech.glide:ksp:4.16.0")   // or kapt
```

### Basic usage
```kotlin
Glide.with(imageView)
    .load(url)
    .placeholder(R.drawable.placeholder)
    .error(R.drawable.error)
    .transform(CircleCrop())
    .transition(DrawableTransitionOptions.withCrossFade())
    .into(imageView)
```

### Compose
Use the `glide-compose` artifact:
```kotlin
GlideImage(model = url, contentDescription = null)
```

### Generated API
With the Glide annotation processor, define a `@GlideModule` and get a type-safe `GlideApp` with custom options.

---

## What happens under the hood

Pick your favorite library — the pipeline is broadly the same:

```
request(url, target, size)
  └─ cancel previous request tied to the same target/binding
  └─ memory cache lookup (key = url + size + transformations)
      └ hit: set bitmap, return
  └─ disk cache lookup
      └ hit: decode at target size → memory cache → set
  └─ network fetch (OkHttp, connection-pooled)
      └ write to disk cache
      └ decode at target size → memory cache → set
  └─ set on main thread (or onto Compose state)
  └─ target detached? cancel everything cleanly
```

## Memory cache sizing

- Default to ~**1/8 to 1/4 of the app heap** for the in-memory LRU.
- A typical 256-item grid of 200dp thumbnails on ARGB_8888: 256 × 200 × 200 × 4 bytes ≈ 40 MB. Scale the cache to the screen.
- Use `Bitmap.Config.RGB_565` for opaque images to halve memory.
- Use **hardware bitmaps** (`Bitmap.Config.HARDWARE`) for read-only images on API 26+ — the bitmap lives in the GPU; no Java-heap pressure.

## Disk cache

- Default: libraries cache responses in app cache dir.
- OkHttp's HTTP cache vs the library's own on-disk cache: they're different layers. Coil/Glide have their own disk cache that caches *decoded* or *raw* bytes by key; HTTP cache is transparent based on `Cache-Control` headers.
- Size ~50–100 MB typical, but respect user storage — the cache dir can be evicted by the system.

## Decoding at target size

Naive `BitmapFactory.decodeFile(path)` decodes the full image. For a 4000×3000 JPEG on a 200dp view:

```kotlin
val options = BitmapFactory.Options().apply {
    inJustDecodeBounds = true
    BitmapFactory.decodeFile(path, this)

    // Compute inSampleSize as the largest power of 2 that keeps >= required size
    inSampleSize = calculateInSampleSize(this, reqWidth = 200, reqHeight = 200)
    inJustDecodeBounds = false
}
val bitmap = BitmapFactory.decodeFile(path, options)
```

Image libraries do this automatically based on the target `ImageView`/`AsyncImage` size.

## Lifecycle & cancellation

A scrolling list issues and cancels hundreds of requests per second. Libraries hook into:
- `View`'s attach/detach (`View.addOnAttachStateChangeListener`).
- Compose's `DisposableEffect` or composition scope.
- `LifecycleOwner` — pause loading when the owner stops.

This is why handing the library a `Lifecycle`/`View` — not just a `Context` — matters.

## Transformations

Libraries run transforms on the decoded bitmap before caching. Use built-ins (circle crop, rounded corners, blur) when available — they're already cache-key-aware so cached results are reused.

Custom transformation:
```kotlin
class GrayscaleTransformation : Transformation {
    override val cacheKey = "grayscale"
    override suspend fun transform(input: Bitmap, size: Size): Bitmap {
        val out = input.copy(input.config ?: Bitmap.Config.ARGB_8888, true)
        val canvas = Canvas(out)
        val paint = Paint().apply {
            colorFilter = ColorMatrixColorFilter(ColorMatrix().apply { setSaturation(0f) })
        }
        canvas.drawBitmap(out, 0f, 0f, paint)
        return out
    }
}
```

## RecyclerView specifics

- Library cancels the previous request when the ViewHolder is rebound — happens automatically if you call `load(...)` on the same `ImageView`.
- Set a **placeholder** so the previous image doesn't bleed into the next cell on slow devices.
- If you prefetch before binding, use **Coil's `enqueue` with a plain target** or Glide's `preload`.

## Scrolling jank — signs that your image loading is the issue

- `imageView.setImageBitmap(...)` on the main thread **is fast**; the decoding is what's expensive. Let the library handle threading.
- Decoding should happen on background dispatchers; the library configures this.
- Watch for synchronous HTTP cache misses on the main thread (shouldn't happen if the library is set up correctly).

## Progressive & placeholder strategies

- **Blurred low-res placeholder (BlurHash, ThumbHash)** — server gives a tiny hash; client decodes instantly while the real image loads.
- **Color placeholder** — server returns dominant color; show as background.
- **Shimmer** — animated gradient where the image will go.

## GIF & video-frame thumbnails

Coil: `coil-gif`, `coil-video` modules. Glide: bundled decoders. Both can render the first frame of a video for a thumbnail.

## Common pitfalls

- Using `ImageView.setImageBitmap(BitmapFactory.decodeFile(...))` directly → main-thread disk I/O + OOM.
- Loading into views without a size constraint → the library can't pick a sensible decode size.
- Different cache keys per transformation option order → silent cache misses. Libraries hash consistently; don't roll your own keys badly.
- Holding `Bitmap` references in a long-lived static → GC retention; massive leaks.
- Not configuring a disk cache → every network image re-downloads on next launch.
- Pinning `ARGB_8888` when `RGB_565` would do (no alpha) → wasted memory.

## Interview questions

- Coil vs Glide vs Picasso — when would you pick each?
- How does an image library decide on decode size?
- What are the two cache layers? How do they differ?
- What are hardware bitmaps and when do you use them?
- How do scrolling lists avoid the wrong image landing in a recycled cell?
- What cancels an in-flight request when a composable leaves the composition?
- How would you render an 8 MP image into a 48dp avatar efficiently?
- Signs that image loading is causing your scroll jank?

## Sources

- Coil documentation: https://coil-kt.github.io/coil/
- Coil in Compose: https://coil-kt.github.io/coil/compose/
- Glide documentation: https://bumptech.github.io/glide/
- Glide in Compose: https://bumptech.github.io/glide/int/compose.html
- Picasso: https://square.github.io/picasso/
- Load large bitmaps efficiently: https://developer.android.com/topic/performance/graphics/load-bitmap
- Manage bitmap memory: https://developer.android.com/topic/performance/graphics/manage-memory
- Cache bitmaps: https://developer.android.com/topic/performance/graphics/cache-bitmap
- Hardware bitmaps (`Bitmap.Config.HARDWARE`): https://developer.android.com/reference/android/graphics/Bitmap.Config#HARDWARE
- BlurHash: https://blurha.sh/ — ThumbHash: https://evanw.github.io/thumbhash/
