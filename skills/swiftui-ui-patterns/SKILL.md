---
name: swiftui-ui-patterns
description: >
  SwiftUI and iOS UI guidance for iOS 17/18, SwiftUI 5/6. Use this skill when
  writing, reviewing, or refactoring SwiftUI views; choosing between @State,
  @Binding, @Observable, and @Environment; building navigation with
  NavigationStack, sheets, or fullScreenCover; working with List, ForEach, or
  LazyVStack; adding animations or transitions; or building reusable view
  components, ViewModifiers, or custom styles. Trigger on requests like
  "build me a view", "why is my list slow/janky", "how do I animate this",
  "how should I structure this screen", or any pasted SwiftUI code.
---

# SwiftUI & UI Patterns — iOS 17/18, SwiftUI 5/6

Scope: correctness, performance, and current API usage for SwiftUI screens
and components. Not opinionated about app-wide architecture (MVVM, TCA,
etc.) — suggest separating business logic from views for testability without
mandating a specific pattern.

## Ground Rules

- Prefer native SwiftUI APIs over UIKit bridging (`UIViewRepresentable`)
  unless the UIKit capability has no SwiftUI equivalent
- Default to `@Observable` (iOS 17+) over `ObservableObject` /
  `@Published` for new code
- Gate any API newer than the project's deployment target with `#available`
  or `@available`
- Never use array index as a `ForEach` id when the array can mutate
- Treat performance suggestions as suggestions, not blocking issues, unless
  they fix an actual bug (e.g. wrong animation from unstable identity)

## Topic Router

| Task | Reference file |
|---|---|
| `@State`, `@Binding`, `@Observable`, data flow between views | `references/state-management.md` |
| `NavigationStack`, sheets, deep links, programmatic navigation | `references/navigation.md` |
| `List`, `ForEach`, lazy stacks, identity, diffing bugs | `references/lists-foreach.md` |
| `withAnimation`, transitions, matched geometry effects | `references/animations.md` |
| Checking whether an API/pattern is outdated | `references/deprecated-apis.md` |

Check `references/deprecated-apis.md` before confirming any pattern is
"correct" — it's the fastest way to avoid a local model reinforcing an old
training-data pattern.

## Quick Defaults

### Property wrapper choice
```swift
// Local, view-owned UI state
@State private var isExpanded = false

// iOS 17+: model type observed by the view
@Observable class ViewModel { var items: [Item] = [] }
// Inject via @Environment or pass directly — no @ObservedObject wrapper needed

// App-wide shared state
@Environment(AppModel.self) private var appModel
```

### View extraction
```swift
// Extract subviews once body logic branches or nests more than ~2 levels
struct ProductRow: View {
    let product: Product
    var body: some View { /* ... */ }
}
```

### ForEach identity (most common bug)
```swift
// Correct — stable id from the model
ForEach(items) { item in RowView(item: item) }        // Identifiable
ForEach(items, id: \.id) { item in RowView(item: item) }

// Wrong — index breaks identity across insert/delete/reorder
ForEach(0..<items.count, id: \.self) { i in RowView(item: items[i]) }
```

### Sheet presentation
```swift
// Single .sheet driven by an optional Identifiable enum
@State private var destination: Destination?

enum Destination: Identifiable {
    case detail(Item)
    case settings
    var id: String {
        switch self {
        case .detail(let item): return item.id.uuidString
        case .settings: return "settings"
        }
    }
}

.sheet(item: $destination) { dest in
    switch dest {
    case .detail(let item): DetailView(item: item)
    case .settings: SettingsView()
    }
}
// Avoid multiple separate .sheet(isPresented:) modifiers on one view —
// only the last one attached actually fires.
```

## Code Review Checklist

When reviewing SwiftUI code, check in this order:

1. **Identity** — stable, unique `ForEach` ids?
2. **State ownership** — owned at the right level, not lifted higher than needed?
3. **Observation** — `@Observable` used instead of `ObservableObject` where target OS allows?
4. **Deprecated APIs** — any `NavigationView`, `@StateObject` on a new type, `.onChange(of:perform:)`?
5. **Body complexity** — can a large `body` split into named subviews?
6. **Animation** — do state-driven transitions have `withAnimation` or `.animation(_:value:)`?
7. **List/lazy stack performance** — any expensive work inline in `body` that belongs in `.task`?

## When to Read Reference Files

- A full screen or feature is shared → read every relevant reference file
- A targeted question ("why is my list janky?") → read just `lists-foreach.md`
- A specific API name is mentioned → check `deprecated-apis.md` first, then the matching topic file
- Building something new from scratch → read the matching topic file(s) before writing code
