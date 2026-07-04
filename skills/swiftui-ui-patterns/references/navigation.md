# Navigation

## Use `NavigationStack`, not `NavigationView`

`NavigationView` is deprecated. All new navigation should use
`NavigationStack`, optionally with a typed path for programmatic control.

```swift
struct RootView: View {
    @State private var path: [Route] = []

    var body: some View {
        NavigationStack(path: $path) {
            HomeView()
                .navigationDestination(for: Route.self) { route in
                    switch route {
                    case .detail(let id): DetailView(id: id)
                    case .settings: SettingsView()
                    }
                }
        }
    }
}

enum Route: Hashable {
    case detail(UUID)
    case settings
}
```

Pushing a new screen is then just:
```swift
path.append(Route.detail(item.id))
```

Popping to root:
```swift
path.removeLast(path.count)
```

## Deep linking

Because the path is just `[Route]`, deep links become "parse the URL into a
`[Route]` and assign it directly" rather than manual pop/push choreography:

```swift
func handleDeepLink(_ url: URL) {
    path = DeepLinkParser.route(for: url)
}
```

## Sheets and full-screen covers

Use one `.sheet(item:)` per distinct presentation surface, driven by an
optional `Identifiable` enum (see `SKILL.md` Quick Defaults). Avoid:

- Multiple `.sheet(isPresented:)` modifiers stacked on the same view — only
  the last one attached will actually present.
- Driving a sheet from two different boolean flags that could both become
  true — this produces racing/undefined presentation behavior.

`fullScreenCover(item:)` follows the identical pattern to `.sheet(item:)`
when the presented content should not be dismissible by a swipe gesture.

## Passing data back from a pushed/presented screen

Prefer a closure or binding over notification-style patterns:

```swift
DetailView(item: item, onSave: { updated in
    items[items.firstIndex(of: item)!] = updated
    path.removeLast()
})
```

For sheets, a `@Binding` into the presenting view's state is usually
cleaner than a completion closure if the child needs live updates.

## Tab-based apps

`TabView` composes with `NavigationStack` per tab — give each tab its own
stack and path so switching tabs doesn't collapse the other tabs'
navigation history:

```swift
TabView {
    NavigationStack(path: $homePath) { HomeView() }
        .tabItem { Label("Home", systemImage: "house") }
    NavigationStack(path: $profilePath) { ProfileView() }
        .tabItem { Label("Profile", systemImage: "person") }
}
```
