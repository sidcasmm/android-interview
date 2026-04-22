# 05 — Views & Layouts

The classic Android UI system is a tree of `View` objects. A `ViewGroup` is a `View` that holds other views. Understanding this hierarchy — and the measure/layout/draw pipeline — unlocks custom views, performance debugging, and RecyclerView internals.

> Modern apps increasingly use Jetpack Compose (see [07](07-jetpack-compose.md)), but the View system underpins everything: `ComposeView`, `WebView`, `MapView`, and large swaths of existing code still live here.

## The view hierarchy

- **Root** (`DecorView`) → contains `android.R.id.content` → your activity's layout inflates into it.
- Each `ViewGroup` children are drawn after the parent (painter's algorithm).
- Every view has **LayoutParams** — rules for how the parent should lay it out.

## The rendering pipeline (measure → layout → draw)

Called on every frame that needs redrawing:

1. **Measure** — parent asks each child how big it wants to be, given constraints (`MeasureSpec` = mode + size).
   - `EXACTLY` — parent dictates the size.
   - `AT_MOST` — child can be up to that size.
   - `UNSPECIFIED` — child picks whatever it wants.
2. **Layout** — parent positions each child via `child.layout(left, top, right, bottom)`.
3. **Draw** — views draw themselves in order (background, children, foreground). Hardware-accelerated via Skia → GPU.

A frame budget is **~16ms at 60Hz** (or ~8ms at 120Hz). Overrunning = jank.

## Core layouts (ViewGroups)

| Layout | Strengths | Notes |
|---|---|---|
| **LinearLayout** | Simple rows/columns | `weight` can cause double measure passes; avoid nesting |
| **RelativeLayout** | Position relative to siblings/parent | Largely superseded by ConstraintLayout |
| **FrameLayout** | Stack children (z-order) | Common as a simple container |
| **ConstraintLayout** | Flat, flexible, powerful | **Preferred** — replaces deep hierarchies |
| **CoordinatorLayout** | Orchestrates child behaviors (scrolling toolbars, FABs) | Material design scaffolding |
| **ScrollView / NestedScrollView** | Scrollable single child | Use `NestedScrollView` for nested scrolling |

## ConstraintLayout — the modern default

Keeps the hierarchy flat (one level), which makes measure/layout faster.

```xml
<androidx.constraintlayout.widget.ConstraintLayout ...>
    <ImageView
        android:id="@+id/avatar"
        android:layout_width="48dp"
        android:layout_height="48dp"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"/>

    <TextView
        android:id="@+id/name"
        android:layout_width="0dp"   <!-- match constraints -->
        android:layout_height="wrap_content"
        app:layout_constraintStart_toEndOf="@id/avatar"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toTopOf="@id/avatar"/>
</androidx.constraintlayout.widget.ConstraintLayout>
```

Key tools:
- **Constraints** — each view needs at least one horizontal and one vertical constraint.
- **Chains** — distribute views along an axis (`spread`, `spread_inside`, `packed`).
- **Guidelines** — invisible anchors (percentage or fixed offset).
- **Barriers** — constrain to whichever sibling is widest/tallest.
- **`layout_width=0dp`** — "match constraints" (fill available space between constraints).

## Drawables

- **VectorDrawable** — XML-defined, resolution-independent. Smaller APK.
- **AnimatedVectorDrawable** — animate vector paths/properties.
- **ShapeDrawable / `<shape>`** — backgrounds, stroke, corner radii.
- **StateListDrawable / `<selector>`** — different drawables per state (pressed, focused, etc.).
- **LayerDrawable / `<layer-list>`** — composite drawables.
- **Nine-patch (`.9.png`)** — stretchable bitmap with defined areas.

## Resources & qualifiers

`res/` folders are selected based on the device configuration. The most common qualifiers:

- **`-sw600dp`** — smallest width ≥ 600dp (tablets)
- **`-land`/`-port`** — orientation
- **`-night`** — dark theme
- **`-v31`** — API 31+
- **`-hdpi/-xhdpi/-xxhdpi/-xxxhdpi`** — density
- **`-en`/`-es`** — locale

The system picks the best-matching qualified resource at runtime — no code needed.

## Touch & event handling

Touches flow down via `dispatchTouchEvent` → `onInterceptTouchEvent` (ViewGroup only) → `onTouchEvent`. Handlers return `true` to consume the event; unconsumed events bubble back up.

- **`GestureDetector`** — common gestures (tap, long press, fling, scroll).
- **`ScaleGestureDetector`** — pinch zoom.
- **`ViewConfiguration.getScaledTouchSlop()`** — the minimum distance to count as a "move".

## Custom views

Two approaches:
1. **Compose existing views** — subclass `LinearLayout`/`ConstraintLayout`; inflate an XML layout.
2. **Custom drawing** — subclass `View`; override `onMeasure`, `onDraw`.

```kotlin
class RingView @JvmOverloads constructor(
    context: Context, attrs: AttributeSet? = null, defStyle: Int = 0
) : View(context, attrs, defStyle) {

    private val paint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
        style = Paint.Style.STROKE
        strokeWidth = 8f
        color = Color.MAGENTA
    }

    override fun onDraw(canvas: Canvas) {
        val r = (minOf(width, height) / 2f) - paint.strokeWidth
        canvas.drawCircle(width / 2f, height / 2f, r, paint)
    }
}
```

Rules of thumb:
- **Don't allocate in `onDraw`** — pre-create paints, paths, rects.
- **Call `invalidate()`** to trigger redraw; **`requestLayout()`** to re-measure.
- **Expose custom attributes** via `res/values/attrs.xml` + `obtainStyledAttributes`.

## Common pitfalls

- **Deep view hierarchies** → slow measure/layout. Flatten with ConstraintLayout.
- **`wrap_content` inside `RecyclerView`** items with multi-line text → multiple layout passes.
- **Overdraw** (multiple backgrounds painted on top of each other) → use Developer Options → "Debug GPU overdraw".
- **Allocating in `onDraw`** → GC pauses on scroll.
- **Forgetting density** — always use `dp`/`sp`, never raw `px`.

## Debugging tools

- **Layout Inspector** (Android Studio) — live view hierarchy.
- **Profile GPU rendering** / **Perfetto** — frame times.
- **Developer options → "Show layout bounds"** — visualize all view boundaries.

## Interview questions

- Walk through measure / layout / draw.
- Why is ConstraintLayout preferred over nested LinearLayouts?
- What's the difference between `invalidate()` and `requestLayout()`?
- How does Android decide which drawable/resource to load at runtime?
- How would you debug a janky list scroll?
- When would you build a custom View vs compose existing ones?

## Sources

- Layouts overview: https://developer.android.com/develop/ui/views/layout/declaring-layout
- ConstraintLayout: https://developer.android.com/develop/ui/views/layout/constraint-layout
- Custom views: https://developer.android.com/develop/ui/views/layout/custom-views/custom-view-components
- Optimizing layouts: https://developer.android.com/topic/performance/rendering
- Drawable resources: https://developer.android.com/guide/topics/resources/drawable-resource
- App resources overview: https://developer.android.com/guide/topics/resources/providing-resources
- Layout Inspector: https://developer.android.com/studio/debug/layout-inspector
