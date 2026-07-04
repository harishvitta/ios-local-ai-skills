# Deprecated / Outdated Patterns

Local coding models are often trained on older SwiftUI examples. Check
generated or reviewed code against this list before calling it correct.

| Outdated | Current replacement | Since |
|---|---|---|
| `NavigationView` | `NavigationStack` | iOS 16 |
| `ObservableObject` + `@Published` for new types | `@Observable` macro | iOS 17 |
| `@StateObject` wrapping an `@Observable` type | `@State` | iOS 17 |
| `.onChange(of:perform:)` (single-parameter closure) | `.onChange(of:initial:_:)` with `(oldValue, newValue)` or zero-arg closure | iOS 17 |
| `NavigationLink(destination:isActive:)` | `NavigationLink(value:)` + `.navigationDestination(for:)` | iOS 16 |
| `.alert(isPresented:content:)` (older two-arg form) | `.alert(_:isPresented:actions:)` / `.alert(_:isPresented:presenting:actions:)` | iOS 15 |
| Manually managing `UIApplication.shared.windows` for window-level UI | `.presentationDetents`, `WindowGroup` scenes, `@Environment(\.dismiss)` | varies |
| `GeometryReader` as a default layout tool | `containerRelativeFrame`, `.overlay(alignment:)`, custom `Layout` protocol | iOS 16/17 |
| `UIScreen.main` | `GeometryReader` / `.containerRelativeFrame` / `@Environment(\.displayScale)` | iOS 16+ (main deprecated iOS 16) |

## How to use this table

- If generated code uses anything in the "Outdated" column, flag it and
  suggest the replacement — don't silently "fix" it without noting why, so
  the person learns the boundary too.
- If the project's deployment target is older than the "Since" version for
  a replacement, the outdated API may still be the *correct* choice — check
  the deployment target before flagging.
- This table is not exhaustive. When unsure whether an API is current,
  prefer verifying against the latest platform documentation rather than
  guessing from training data alone.
