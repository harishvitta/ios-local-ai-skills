# State Management

## Decision table

| Need | Use |
|---|---|
| Local, view-owned value that doesn't need to be shared | `@State` |
| Pass a value down and let a child mutate the parent's copy | `@Binding` |
| A reference type holding shared, observable state (iOS 17+) | `@Observable` class, injected via `@Environment` or passed directly |
| A reference type holding shared, observable state (iOS 16 and earlier) | `ObservableObject` + `@Published`, injected via `@StateObject` / `@ObservedObject` |
| App-wide singletons/services (network client, auth state) | `@Environment` (custom `EnvironmentKey` or `@Observable` type) |
| Value that's purely derived from a parent and never mutated | Plain `let` property — don't reach for `@Binding` unless the child writes back |

## `@Observable` basics (iOS 17+)

```swift
@Observable
class CartModel {
    var items: [Item] = []
    var total: Decimal { items.reduce(0) { $0 + $1.price } }
}

struct CartView: View {
    @Environment(CartModel.self) private var cart

    var body: some View {
        List(cart.items) { item in Text(item.name) }
    }
}
```

- No `@Published` needed — every stored property is tracked automatically.
- SwiftUI only re-renders views that actually read a changed property, so
  `@Observable` is strictly more efficient than `ObservableObject` for
  partial view updates.
- To create and own an `@Observable` instance in a view, use plain `@State`,
  not `@StateObject`:
  ```swift
  @State private var cart = CartModel()
  ```

## `@State` ownership rules

- Own state at the lowest common ancestor of the views that need it — don't
  default to hoisting everything to the root view.
- `@State` is only for value types or `@Observable` reference types owned by
  the view. Never mark a plain `class` (non-`@Observable`) with `@State` and
  expect updates to propagate.

## `@Binding` for two-way child mutation

```swift
struct ToggleRow: View {
    @Binding var isOn: Bool
    var body: some View { Toggle("Enabled", isOn: $isOn) }
}

struct ParentView: View {
    @State private var enabled = false
    var body: some View { ToggleRow(isOn: $enabled) }
}
```

Only introduce a `@Binding` when the child genuinely needs to write back. A
child that only reads a value should take a plain, non-binding parameter.

## Environment for cross-cutting state

```swift
@Observable
class AppSettings {
    var isDarkMode = false
}

// At the root:
ContentView()
    .environment(AppSettings())

// Anywhere in the tree:
@Environment(AppSettings.self) private var settings
```

Prefer `@Environment` over threading a value through every initializer when
many unrelated views in a subtree need read access to the same state.

## Common mistakes

- Wrapping an `@Observable` type in `@StateObject` — unnecessary and can
  produce a compiler warning; use `@State` instead.
- Mixing `ObservableObject` and `@Observable` in the same object graph
  without a clear migration boundary — pick one per module during a
  transition rather than nesting them arbitrarily.
- Marking every property in an `@Observable` class as `@ObservationIgnored`
  "just in case" — this silently breaks reactivity for that property.
