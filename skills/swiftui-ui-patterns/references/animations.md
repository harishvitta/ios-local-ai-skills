# Animations & Transitions

## Two ways to animate — pick the right one

```swift
// Implicit — animates whenever `value` changes, wherever this modifier sits
someView
    .animation(.default, value: isExpanded)

// Explicit — animates a specific state change and everything it triggers
withAnimation(.easeInOut(duration: 0.25)) {
    isExpanded.toggle()
}
```

Use `.animation(_:value:)` for a single property driving a single visual
effect. Use `withAnimation` when one state change should animate multiple,
possibly unrelated, views at once.

## Transitions for insert/remove

```swift
if isShowingBanner {
    BannerView()
        .transition(.move(edge: .top).combined(with: .opacity))
}
```

A `.transition` only takes effect when paired with a state change wrapped in
`withAnimation`, or when the parent already has an implicit `.animation`
modifier watching the condition driving `isShowingBanner`.

## Matched geometry effect

For "hero" transitions where one view morphs into another (e.g. a grid
thumbnail expanding into a detail view):

```swift
@Namespace private var heroNamespace

// Source
ThumbnailView(item: item)
    .matchedGeometryEffect(id: item.id, in: heroNamespace)

// Destination
DetailView(item: item)
    .matchedGeometryEffect(id: item.id, in: heroNamespace)
```

Both views must exist in the same view hierarchy update — typically inside
an `if/else` or `ZStack` switch driven by the same state, not across two
independently pushed navigation destinations.

## Common mistakes

- Wrapping the *state read* in `withAnimation` instead of the *state write*:
  ```swift
  // Wrong — reading state doesn't need animating, nothing changes here
  withAnimation { Text(isOn ? "On" : "Off") }

  // Right — animate the mutation that causes the change
  withAnimation { isOn.toggle() }
  ```
- Applying `.animation(_:value:)` without a `value:` argument (the
  value-less overload is deprecated and animates *everything*, often
  causing unrelated view changes to animate unintentionally).
- Expecting a `.transition` to animate without any `withAnimation` or
  ambient `.animation` modifier anywhere in the update — transitions need an
  animation context to actually interpolate.

## Performance note

Avoid driving continuous, high-frequency animations (e.g. following a drag
gesture) through `withAnimation` on every gesture update — use
`.gesture(DragGesture())` with a directly updated `@State` offset, and only
call `withAnimation` for the settling/snap-back animation at the end.
