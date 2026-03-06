---
name: swift-performance
description: >
  iOS performance profiling and optimization for Swift 6 / iOS 18+ apps: Instruments usage,
  memory leak detection, CPU/GPU profiling, SwiftUI rendering performance, startup time, and
  network efficiency. ALWAYS consult this skill when the user mentions performance, lag, jank,
  slow scrolling, high memory usage, CPU spikes, profiling, Instruments, Time Profiler, Allocations,
  Leaks, hangs, hitches, or wants to optimize any aspect of app performance. Triggers on:
  "my app is slow", "scrolling is janky", "high memory usage", "profile my app", "reduce launch
  time", "fix memory leak", "SwiftUI re-rendering too much", "CPU spike", "optimize network calls",
  "reduce battery usage", or "fix hang/hitch".
---

# iOS Performance (Swift 6 / iOS 18+)

Performance problems fall into a few categories: rendering hitches (UI jank), memory bloat/leaks,
CPU hangs, slow startup, and excessive network/battery usage. This skill gives you the diagnostic
workflow and the most impactful fixes for each.

---

## Clarifying Questions

Before diving in, ask:
1. What symptom does the user observe? (slow scroll, high memory, hang on launch, battery drain)
2. What device/iOS version shows the problem?
3. Have they run Instruments yet, or are they optimizing blind?

---

## Instruments Workflow

Always profile on a **real device** (not simulator) with a **Release build** (Debug has no
optimizations and gives misleading results).

### Most useful Instruments templates

| Template | Finds |
|---|---|
| **Time Profiler** | CPU hotspots, slow main-thread work |
| **Allocations** | Memory growth, retain cycles, large allocations |
| **Leaks** | Leaked objects (complement Allocations) |
| **SwiftUI** | View body re-renders, slow layout, redundant updates |
| **Hangs** | Main thread blocks > 250ms |
| **Network** | Request timing, payload sizes, unnecessary calls |
| **Core Data** | Slow fetches, faults, missing indexes |

### Profiling workflow
1. Product → Profile (⌘I) with Release configuration
2. Choose a template
3. Reproduce the slow path
4. Stop recording and look for the tallest bars / heaviest stack frames
5. Double-click a symbol to jump to source

---

## SwiftUI Rendering Performance

SwiftUI re-evaluates `body` whenever its observed state changes. Unnecessary re-renders are the
most common SwiftUI performance problem.

### Identify re-renders
```swift
// Temporary debugging: add a print in body to count renders
var body: some View {
    let _ = Self._printChanges()  // Prints which state changed (Debug only)
    // ... your view
}
```

### Split large views into smaller components
Each child view only re-renders when its own inputs change:
```swift
// Bad: one giant body that re-renders entirely when any state changes
struct FeedView: View {
    @StateObject var viewModel: FeedViewModel
    var body: some View {
        ScrollView {
            ForEach(viewModel.posts) { post in
                // Everything re-renders when viewModel changes
                VStack { ... }
            }
        }
    }
}

// Good: extracted row only re-renders when the post changes
struct PostRowView: View {
    let post: Post  // Value type — only re-renders if post changes
    var body: some View { ... }
}
```

### Use `Equatable` to skip redundant renders
```swift
struct PostRowView: View, Equatable {
    let post: Post
    static func == (lhs: Self, rhs: Self) -> Bool { lhs.post.id == rhs.post.id }
    var body: some View { ... }
}

// In parent:
EquatableView(content: PostRowView(post: post))
```

### Avoid heavy work in `body`
`body` can be called many times per second. Move expensive computations to the ViewModel:
```swift
// Bad: sorting inside body
var body: some View {
    List(items.sorted { $0.date > $1.date }) { ... }
}

// Good: sort in ViewModel, expose sorted array
@MainActor class FeedViewModel: ObservableObject {
    @Published private(set) var sortedPosts: [Post] = []
    func load() async { sortedPosts = await fetch().sorted { $0.date > $1.date } }
}
```

### `LazyVStack` / `LazyHStack` for long lists
Replace `VStack`/`HStack` inside `ScrollView` with lazy variants when rendering > ~20 items:
```swift
ScrollView {
    LazyVStack(spacing: 12) {  // Only renders visible + nearby rows
        ForEach(items) { PostRowView(post: $0) }
    }
}
```

### Image performance
```swift
// Resize images before displaying — never display a 4K image in a 100×100 thumbnail
AsyncImage(url: url) { image in
    image
        .resizable()
        .aspectRatio(contentMode: .fill)
        .frame(width: 100, height: 100)
        .clipped()
}

// For local images: use lower resolution assets, or downsample manually
extension UIImage {
    func downsampled(to size: CGSize, scale: CGFloat = UIScreen.main.scale) -> UIImage {
        let renderer = UIGraphicsImageRenderer(size: size)
        return renderer.image { _ in draw(in: CGRect(origin: .zero, size: size)) }
    }
}
```

---

## Memory: Leaks and Retain Cycles

### Detect with Instruments
1. Run **Allocations** instrument, reproduce the suspected leak, take a heap snapshot
2. Run **Leaks** instrument — it flags objects with no remaining strong references from roots

### Common retain cycle patterns

**Closures capturing `self`:**
```swift
// Bad: closure strongly captures self → retain cycle
viewModel.onUpdate = { [self] in
    self.label.text = viewModel.title
}

// Good: weak capture
viewModel.onUpdate = { [weak self] in
    self?.label.text = self?.viewModel.title
}
```

**Delegates:**
```swift
// Delegates should always be weak
protocol DataDelegate: AnyObject { func didUpdate() }
class DataService {
    weak var delegate: DataDelegate?  // weak, not strong
}
```

**Timer:**
```swift
// Timer strongly retains its target — use a block-based API
Timer.scheduledTimer(withTimeInterval: 1.0, repeats: true) { [weak self] _ in
    self?.tick()
}
```

### `@StateObject` vs `@ObservedObject`
- `@StateObject`: ViewModel is owned by this view — correct for root view
- `@ObservedObject`: ViewModel is passed in — correct for child views

Wrongly using `@ObservedObject` at the root means the ViewModel is recreated whenever the parent
re-renders, wasting memory and losing state.

---

## CPU: Main Thread and Background Work

The main thread must stay free for rendering. Any work taking > 16ms (60fps) or > 8ms (120fps)
causes a hitch.

### Move work off the main thread
```swift
// Good: fetch + parse on background, publish on main
@MainActor
func loadFeed() async {
    isLoading = true
    // `fetch` runs on a background executor (it's an actor method)
    let posts = await feedService.fetch()
    // Assignment to @Published happens on MainActor
    self.posts = posts
    isLoading = false
}
```

### Identify main thread hangs
Use the **Hangs** Instrument. Any synchronous work (file I/O, JSON parsing, image decoding,
Core Data fetches) on the main thread will show up here.

```swift
// Bad: synchronous file read on main thread
let data = try Data(contentsOf: url)

// Good: async
let data = try await URLSession.shared.data(from: url).0
```

### Task priorities
```swift
Task(priority: .userInitiated) { /* visible to user, run soon */ }
Task(priority: .background) { /* can be deferred */ }
```

---

## App Launch Time

Target: < 400ms to first frame (measured from process launch to first render).

### Diagnose with Instruments
Use **App Launch** template — it shows pre-main time (dylib loading, `+load`/`@objc initialize`)
and post-main time (first render).

### Reduce pre-main time
- Remove unused dynamic frameworks
- Replace `+load` methods with `+initialize` (called lazily)
- Use static libraries instead of dynamic where possible
- Enable dead code stripping: `DEAD_CODE_STRIPPING = YES`

### Defer post-launch work
```swift
@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
                .task {
                    // Defer non-critical setup
                    await analyticsService.configure()
                    await remoteConfigService.fetch()
                }
        }
    }
}
```

### Use `os_signpost` to instrument your own code
```swift
import os.signpost
let log = OSLog(subsystem: "com.example.app", category: .pointsOfInterest)

func loadFeed() async {
    os_signpost(.begin, log: log, name: "loadFeed")
    defer { os_signpost(.end, log: log, name: "loadFeed") }
    // ...
}
```
These appear in Instruments as labeled intervals — great for finding what's slow in your own code.

---

## Network Performance

```swift
// 1. Cache responses
let config = URLSessionConfiguration.default
config.urlCache = URLCache(memoryCapacity: 10_000_000,   // 10MB
                           diskCapacity: 100_000_000,    // 100MB
                           diskPath: nil)
config.requestCachePolicy = .returnCacheDataElseLoad

// 2. Request only what you need — use field masks / pagination in your API
// 3. Batch requests where possible
// 4. Compress large payloads (Brotli/gzip — URLSession handles decompression automatically)
// 5. Use HTTP/2 (URLSession default since iOS 9)
```

---

## Performance Checklist

- [ ] Profiling done on real device, Release build
- [ ] No expensive work in SwiftUI `body`
- [ ] Long lists use `LazyVStack` / `List` (not plain `VStack`)
- [ ] Images downsampled to display size
- [ ] No retain cycles (checked with Allocations / Leaks instrument)
- [ ] Delegates declared `weak`
- [ ] No blocking main-thread I/O (file, network, Core Data)
- [ ] App launch < 400ms (checked with App Launch instrument)
- [ ] `os_signpost` added to custom slow paths for traceability
