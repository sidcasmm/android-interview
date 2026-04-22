# 29 — Animations

Android has three mostly-separate animation systems:

1. **Property animators** (`ObjectAnimator`, `ValueAnimator`) — animate *any* property over time. Modern and flexible.
2. **Transitions & MotionLayout** — scene-to-scene animations for View-based UI.
3. **Compose animations** — state-driven, declarative, part of the composition model.

There's also legacy **view animations** (`Animation`, `AnimationUtils`) — they animate drawing only (the view's actual position doesn't change). Skip for new code.

---

## Property animators (`android.animation`)

### ObjectAnimator
Animates a named property on an object, reflecting via `setXxx()`:
```kotlin
ObjectAnimator.ofFloat(view, "translationX", 0f, 200f).apply {
    duration = 300
    interpolator = AccelerateDecelerateInterpolator()
    start()
}
```

### ValueAnimator
Emits values; you apply them yourself. Good for non-View properties.
```kotlin
ValueAnimator.ofInt(0, 100).apply {
    duration = 500
    addUpdateListener { progress.progress = it.animatedValue as Int }
    start()
}
```

### AnimatorSet
Sequence or combine multiple animators:
```kotlin
AnimatorSet().apply {
    playTogether(
        ObjectAnimator.ofFloat(view, "alpha", 0f, 1f),
        ObjectAnimator.ofFloat(view, "translationY", 200f, 0f),
    )
    duration = 300
    start()
}
```

### ViewPropertyAnimator — the shortcut

For common view properties, `ViewPropertyAnimator` is concise and slightly more efficient:
```kotlin
view.animate()
    .alpha(1f)
    .translationYBy(-40f)
    .setDuration(300)
    .setInterpolator(DecelerateInterpolator())
    .withEndAction { /* ... */ }
    .start()
```

### Interpolators

Control the rate of change:
- `LinearInterpolator` — constant.
- `AccelerateInterpolator` / `DecelerateInterpolator` — ease in / out.
- `AccelerateDecelerateInterpolator` — default on most animators.
- `OvershootInterpolator` — overshoots and settles back.
- `AnticipateOvershootInterpolator` — backs up, then overshoots.
- `PathInterpolator` — arbitrary curve (material motion uses custom paths).

---

## Drawable animations

### VectorDrawable animation
`AnimatedVectorDrawable` animates properties of a vector path — strokes, fills, trim path (for check-mark / draw-in effects).
```xml
<!-- res/drawable/avd_check.xml -->
<animated-vector xmlns:android="http://schemas.android.com/apk/res/android"
    android:drawable="@drawable/vd_check">
    <target android:name="check_path" android:animation="@animator/draw_check"/>
</animated-vector>
```

```kotlin
(imageView.drawable as AnimatedVectorDrawable).start()
```

### Frame animations
Sequence of drawables (`<animation-list>`) — old-school, mostly replaced by AVD and Lottie.

### Lottie
Third-party: render After Effects JSON as animations. Standard when designers hand you motion mockups.

---

## Transitions & Scenes

The `androidx.transition` library animates between view-hierarchy states.

### TransitionManager
```kotlin
TransitionManager.beginDelayedTransition(rootView, Fade())
// Any changes made to the view hierarchy in this frame will be animated
titleView.isVisible = false
detailView.isVisible = true
```

Built-in transitions: `Fade`, `Slide`, `ChangeBounds`, `Explode`, `AutoTransition`, `ChangeTransform`, `ChangeImageTransform`, `ChangeClipBounds`.

### Shared element transitions

Move an element between two activities/fragments — e.g., a thumbnail expanding into a detail image:

```kotlin
// Source
val options = ActivityOptionsCompat.makeSceneTransitionAnimation(
    activity, imageView, "hero_image"
)
startActivity(Intent(this, DetailActivity::class.java), options.toBundle())

// Manifest / XML: android:transitionName="hero_image" on both source & target
```

For Fragment Navigation component: set `sharedElementEnterTransition` / `sharedElementReturnTransition` + `FragmentNavigatorExtras`.

### MotionLayout

A subclass of `ConstraintLayout` that lets you describe complex, reversible animations as transitions between `ConstraintSet`s (states). Great for collapsing toolbars, parallax, bottom sheets, onboarding.

```xml
<!-- res/xml/motion_scene.xml -->
<MotionScene>
    <Transition app:constraintSetStart="@id/start" app:constraintSetEnd="@id/end" app:duration="300"/>
    <ConstraintSet android:id="@+id/start">...</ConstraintSet>
    <ConstraintSet android:id="@+id/end">...</ConstraintSet>
</MotionScene>
```

```xml
<androidx.constraintlayout.motion.widget.MotionLayout
    app:layoutDescription="@xml/motion_scene"
    .../>
```

Drive it programmatically with `setProgress(0f..1f)` or `transitionToEnd()`.

---

## Compose animations

Compose has a focused animation API that integrates with the state model.

### High-level state-based

**`animateXxxAsState`** — animate a single value when state changes:
```kotlin
val size by animateDpAsState(if (expanded) 200.dp else 100.dp, label = "size")
Box(Modifier.size(size)) { ... }
```

Variants: `animateFloatAsState`, `animateColorAsState`, `animateIntAsState`, etc.

### Show / hide: `AnimatedVisibility`
```kotlin
AnimatedVisibility(
    visible = expanded,
    enter = fadeIn() + expandVertically(),
    exit = fadeOut() + shrinkVertically(),
) {
    Text("Details…")
}
```

### Content switch: `AnimatedContent` & `Crossfade`
```kotlin
AnimatedContent(targetState = screen, label = "screen") { target ->
    when (target) {
        Screen.Home -> HomeContent()
        Screen.Detail -> DetailContent()
    }
}
```

### Coordinated: `updateTransition`
Animate multiple values driven by the same state change:
```kotlin
val transition = updateTransition(state, label = "card")
val corner by transition.animateDp(label = "corner") { if (it == Expanded) 0.dp else 12.dp }
val color  by transition.animateColor(label = "color") { if (it == Expanded) Color.Black else Color.Gray }
```

### Low-level: `Animatable`
Imperative, coroutine-driven animations. Use for gestures (fling, spring-to-rest):
```kotlin
val offset = remember { Animatable(0f) }

Modifier.pointerInput(Unit) {
    detectDragGestures(
        onDrag = { _, d -> scope.launch { offset.snapTo(offset.value + d.x) } },
        onDragEnd = { scope.launch { offset.animateTo(0f, spring()) } },
    )
}
```

### Infinite: `rememberInfiniteTransition`
For loading spinners, pulsing icons.

### Animation specs
- `tween(durationMs, easing)` — classic timed animation.
- `spring(dampingRatio, stiffness)` — physics-based; feels natural for gestures.
- `keyframes { ... }` — explicit values at specific times.
- `snap()` — no animation, just jump.

### Gestures
Compose has first-class pointer/drag/gesture APIs (`detectDragGestures`, `detectTransformGestures`) that pair naturally with `Animatable`.

---

## Material motion

Material 3 ships a motion system with recommended durations, easings, and transition patterns (container transform, shared axis, fade through, fade). On Compose, see `androidx.compose.material3` motion tokens; on Views, see the Material Components transitions.

---

## Performance

### The rules
- Prefer **transforms** (`translationX/Y`, `scaleX/Y`, `alpha`, `rotation`) that Android can do on the GPU.
- **Avoid animating `layout_width`/`layout_height`** — triggers layout every frame. Use `scale` or a MotionLayout.
- **Don't allocate during animation updates** — preallocate paint/paths.
- **Use `setHasTransientState(true)`** on views mid-animation inside a RecyclerView so they aren't recycled.
- **Profile with Profile GPU rendering / Systrace** when an animation drops frames.

### Compose specifics
- `animateXxxAsState` defers work efficiently; don't wrap primitives in `Modifier.graphicsLayer` unless transforms change per frame.
- Reads of animated state should happen inside a lambda modifier (e.g., `Modifier.offset { IntOffset(x.value.toInt(), 0) }`) so recomposition isn't triggered every frame.
- `derivedStateOf` around expensive reads of animated values.

---

## Accessibility

- Respect **"Remove animations"** / **"Reduce motion"** settings. Check `AccessibilityManager.isTouchExplorationEnabled()` or `AccessibilityManager.getAnimationScale(...)`.
- Make purely decorative animations skippable.
- Don't use animation as the only signal for state (color, icon, label should convey it too).

---

## Common pitfalls

- Animating `MarginLayoutParams` manually → sluggish; use MotionLayout or `translationX/Y`.
- Re-creating animators on every bind in RecyclerView → animations stutter on scroll.
- `ViewPropertyAnimator.cancel()` is necessary when restarting, or animations stack.
- In Compose, reading animated state in composition instead of the draw/layout phase.
- Chaining 10 sequential `tween`s when a single `AnimatorSet` or `keyframes` is simpler.
- Ignoring reduce-motion a11y setting.

## Interview questions

- Property animation vs view animation — what's the difference?
- When does `TransitionManager.beginDelayedTransition` actually run the animation?
- What's MotionLayout for, and how does it relate to ConstraintLayout?
- In Compose, when do you use `animate*AsState` vs `Animatable` vs `updateTransition`?
- What properties are cheap to animate and which are expensive?
- How do shared element transitions work across activities?
- How do you respect the user's reduce-motion setting?

## Sources

- Property animation overview: https://developer.android.com/develop/ui/views/animations/prop-animation
- Transitions: https://developer.android.com/training/transitions
- MotionLayout: https://developer.android.com/develop/ui/views/animations/motionlayout
- Shared element transitions: https://developer.android.com/guide/fragments/animate#shared
- Compose animation: https://developer.android.com/develop/ui/compose/animation/introduction
- Animation modifiers & composables: https://developer.android.com/develop/ui/compose/animation/composables-modifiers
- Compose quick-guide to animations: https://developer.android.com/develop/ui/compose/animation/quick-guide
- Material motion: https://m3.material.io/styles/motion/overview
- Animation performance: https://developer.android.com/topic/performance/vitals/render
- Lottie for Android: https://airbnb.io/lottie/#/android
