&nbsp;

### 1. How does `NativeValue` relate to `AnimatedValue`?

When `NativeValue#animate` is called for the first time, the `NativeValue` creates an `AnimatedValue` and calls `AnimatedValue#addListener`.

`NativeValue` provides a couple helpers for working with the underlying `AnimatedValue`:

#### `animate(config: Object) -> Void`

Creates an `Animation` with the given config.

The config is parsed to determine whether a `TimingAnimation`, `SpringAnimation`, or `DecayAnimation` is wanted. 

Custom animation types are not yet supported.

#### `stopAnimation() -> Void`

Stop the active `Animation`, if one exists.

#### `isAnimating: Boolean`

A reactive value that is `true` when the underlying `AnimatedValue` has an active `Animation`.

#### `value: Any`

A reactive value that is always in sync with the underlying `AnimatedValue#__getValue`.

Setting this (eg: `nativeValue.value = 0`) will implicitly call `NativeValue#stopAnimation`.

&nbsp;

### 2. Why is `NativeValue` even needed?

Here are some reasons:

#### Its value is reactive.

Depending on `NativeValue#value` reactively is useful in many cases.

#### Reactions are supported as values.

`NativeValue` can act as the glue between a [`Reaction`](https://github.com/aleclarson/reaction) and `setNativeProps`.

```coffee
scrollY = NativeValue 100

top = NativeValue =>
  if scrollY.value < 0 then scrollY.value else 0

top.value # 0
```

#### Imperative updates can bypass `setState`.

With `NativeValue`, using `setState` is only necessary for:

A) **View hierarchy updates**

The `render` function is great for declaring hierarchies. Using `setState` to update dynamic props is less efficient than `setNativeProps`. You can avoid `shouldComponentUpdate` and other work that accompanies `render` calls.

B) **Swapping `NativeValue` props**

This allows you to replace an attached `NativeValue` with another `NativeValue`.

While this is rarely useful, it's good to know you can do it.

#### Manual interpolation helpers.

With `NativeValue`, you can easily synchronize with another `NativeValue` (or a `PanResponder` for example).

- `getProgress(config: Object) -> Number`
- `setProgress(config: Object) -> Void`
- `willProgress(config: Object) -> Void`
- `progress: Number { get, set }`

[Learn more about these helpers!]()

**Note:** These helpers only support `Number`-backed `NativeValue`s.
