# List, ForEach & Identity

## The #1 bug: unstable identity

`ForEach` uses its `id` to decide which rows are "the same" across updates —
get this wrong and animations, focus state, and `@State` inside a row all
break in subtle ways.

```swift
// Correct — model conforms to Identifiable, or an explicit stable key path
ForEach(items) { item in RowView(item: item) }
ForEach(items, id: \.serverID) { item in RowView(item: item) }

// Wrong — index as id. Breaks the moment the array is inserted into,
// deleted from, or reordered; SwiftUI thinks rows changed identity
// rather than just moved, causing wrong/no animation and state leaking
// between rows.
ForEach(0..<items.count, id: \.self) { i in RowView(item: items[i]) }
```

If you need the index for display (e.g. "Row 3"), keep the identity-based
`ForEach` and derive the index from `items.firstIndex(of:)` or zip the
array with its indices before iterating, rather than iterating a range.

## `List` vs `ScrollView` + `LazyVStack`

- Use `List` when you want built-in swipe actions, section headers, and the
  platform's native list chrome (grouped/inset styles, separators).
- Use `ScrollView { LazyVStack { ... } }` when you need custom row spacing,
  non-uniform layouts, or you're building something that doesn't look like
  a settings-style list at all.
- Both lazily render — don't reach for pagination tricks purely for
  performance unless profiling shows a real problem.

## Avoiding expensive work in `body`

```swift
// Wrong — filtering/sorting runs on every re-render, including ones
// unrelated to `items`
var body: some View {
    List(items.filter { $0.isActive }.sorted { $0.name < $1.name }) { ... }
}

// Better — compute once, store as @State, or use a computed property that's
// covered by a `.task` when its inputs actually change
```

For a list backed by an `@Observable` model, prefer exposing an already
computed/sorted array from the model rather than transforming raw data
inline in `body`.

## Row-level state

Row-local `@State` (e.g. "is this row expanded") is safe as long as
identity is stable. If identity breaks (see above), expanded/collapsed state
can appear to jump to the wrong row after a reorder — this is almost always
an identity bug, not a state bug.

## Swipe actions & context menus

```swift
List {
    ForEach(items) { item in
        RowView(item: item)
            .swipeActions(edge: .trailing) {
                Button(role: .destructive) { delete(item) } label: {
                    Label("Delete", systemImage: "trash")
                }
            }
            .contextMenu {
                Button("Duplicate") { duplicate(item) }
            }
    }
}
```

## Diagnosing "janky" scrolling

Check in this order:
1. Is there a stable `id`? (see above — most common cause)
2. Is expensive work (filtering, date formatting, image decoding) happening
   inline in each row's `body` instead of being precomputed or cached?
3. Are images loaded synchronously instead of via `AsyncImage` or a caching
   image loader?
4. Is the row view itself deeply nested — consider extracting and marking
   subviews so SwiftUI can diff smaller pieces independently.
