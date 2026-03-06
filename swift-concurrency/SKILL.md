---
name: swift-concurrency
description: >
  Swift 6 concurrency patterns: strict concurrency checking, actor isolation, @MainActor,
  structured concurrency with async let and TaskGroup, task cancellation, Sendable
  conformance, converting callback APIs to async/await, and avoiding common data races.
  ALWAYS consult this skill when the user asks about Swift concurrency, async/await,
  actors, @MainActor, data races, Sendable, task groups, task cancellation, or Swift 6
  concurrency warnings. Triggers on: "Swift concurrency", "async/await", "actor",
  "@MainActor", "data race", "Sendable", "TaskGroup", "task cancellation",
  "withCheckedContinuation", "nonisolated", "Swift 6 warnings", "strict concurrency",
  "concurrent code", or "background thread".
---

# Swift 6 Concurrency

Swift 6 enables **strict concurrency checking** by default — the compiler proves at build
time that your code has no data races. This is stricter than Swift 5 concurrency and
requires understanding actor isolation. The payoff: no more "purple thread sanitizer
explosions" at runtime.

---

## Clarifying Questions

1. Are you seeing specific Swift 6 concurrency compiler warnings or errors?
2. Is the code a UI layer (needs `@MainActor`), a service layer (needs `actor`), or shared data?
3. Are you wrapping a callback-based API or working with pure `async/await`?

---

## 1. The Core Mental Model

Every piece of mutable state belongs to exactly one **isolation domain**:

| Domain | How to declare | When to use |
|---|---|---|
| **Main actor** | `@MainActor` on class/func | All UI, `@Published`, `ObservableObject` |
| **Custom actor** | `actor MyThing {}` | Shared mutable state accessed from multiple tasks |
| **Sendable value type** | `struct` + `Sendable` | Data that crosses isolation boundaries |
| **No isolation** | `nonisolated func` | Pure functions, immutable data access |

The compiler error "sending ... risks causing data races" means you're passing
non-Sendable state across isolation boundaries — fix it by making the type `Sendable`
(usually a `struct`), confining it to one actor, or using `@unchecked Sendable` only
when you can prove safety manually.

---

## 2. @MainActor — UI and ViewModels

All SwiftUI views are implicitly `@MainActor`. ViewModels that publish to the UI should be too:

```swift
@MainActor
final class OrderViewModel: ObservableObject {
    @Published private(set) var orders: [Order] = []
    @Published private(set) var isLoading = false

    private let apiClient: APIClient  // actor — can be called from MainActor

    func loadOrders() async {
        isLoading = true
        defer { isLoading = false }
        do {
            // Calling an actor method from @MainActor is fine — awaits the hop
            orders = try await apiClient.send(.listOrders())
        } catch {
            print("Load failed: \(error)")
        }
    }
}
```

**Calling `@MainActor` code from a background context:**

```swift
Task.detached(priority: .background) {
    let result = heavyComputation()  // runs on background thread
    await MainActor.run {
        viewModel.orders = result    // hop back to main actor
    }
}
```

---

## 3. Actor — Shared Mutable State

Use `actor` for any service that maintains state and is called from multiple places:

```swift
actor TokenStore {
    private var accessToken: String?
    private var refreshToken: String?

    func save(access: String, refresh: String) {
        accessToken = access
        refreshToken = refresh
    }

    func getAccessToken() -> String? { accessToken }

    // nonisolated: read-only access to immutable let property — safe without hopping
    nonisolated let serviceName: String = "TokenStore"
}

// Calling an actor from anywhere:
let token = await tokenStore.getAccessToken()  // compiler enforces the await
```

**Key actor rules:**
- Properties and methods are only accessible with `await` from outside the actor
- Inside the actor, access is synchronous — no `await` needed
- `nonisolated` on a method opts it out of actor isolation (safe only for immutable access)
- Actors don't have `@Published` — observe actors from `@MainActor` by polling or using `AsyncStream`

---

## 4. Structured Concurrency

### async let — parallel independent work

```swift
func loadDashboard() async throws -> Dashboard {
    // These two requests run concurrently — total time ≈ max(t1, t2), not t1+t2
    async let orders = apiClient.send(.listOrders())
    async let user = apiClient.send(.getUser())
    // Both start immediately; we await both here
    return Dashboard(orders: try await orders, user: try await user)
}
```

### TaskGroup — dynamic number of concurrent tasks

```swift
func loadAllOrders(ids: [String]) async throws -> [Order] {
    try await withThrowingTaskGroup(of: Order.self) { group in
        for id in ids {
            group.addTask {
                try await apiClient.send(.getOrder(id: id))
            }
        }
        var results: [Order] = []
        for try await order in group {
            results.append(order)
        }
        return results
    }
}

// Limit concurrency (don't hammer the server with 500 simultaneous requests):
func loadLimited(ids: [String], maxConcurrency: Int = 5) async throws -> [Order] {
    try await withThrowingTaskGroup(of: Order.self) { group in
        var inFlight = 0
        var iterator = ids.makeIterator()
        var results: [Order] = []

        while inFlight < maxConcurrency, let id = iterator.next() {
            group.addTask { try await apiClient.send(.getOrder(id: id)) }
            inFlight += 1
        }
        for try await order in group {
            results.append(order)
            if let id = iterator.next() {
                group.addTask { try await apiClient.send(.getOrder(id: id)) }
            }
        }
        return results
    }
}
```

---

## 5. Task Cancellation

Structured tasks are automatically cancelled when their parent task is cancelled (e.g., when a SwiftUI view disappears). For long loops, check cancellation:

```swift
func processBatch(items: [Item]) async throws {
    for item in items {
        try Task.checkCancellation()  // throws CancellationError if cancelled
        await process(item)
    }
}

// withTaskCancellationHandler — clean up resources on cancel:
func streamUpdates() async throws -> [Update] {
    try await withTaskCancellationHandler {
        try await fetchUpdates()
    } onCancel: {
        // Called synchronously on cancel — must be nonisolated/Sendable
        updateStream.cancel()
    }
}
```

**In SwiftUI:**

```swift
struct OrderView: View {
    @StateObject private var vm = OrderViewModel()

    var body: some View {
        List(vm.orders) { ... }
            .task {
                // This task is automatically cancelled when the view disappears
                await vm.loadOrders()
            }
    }
}
```

Use `.task` instead of `onAppear` + `Task { }` — the `.task` modifier manages cancellation for you.

---

## 6. Converting Callback APIs to Async

```swift
// Old completion-handler API:
func fetchUser(id: String, completion: @escaping (Result<User, Error>) -> Void)

// Wrap it with withCheckedThrowingContinuation:
func fetchUser(id: String) async throws -> User {
    try await withCheckedThrowingContinuation { continuation in
        fetchUser(id: id) { result in
            continuation.resume(with: result)
        }
    }
}

// For delegate-based APIs, use AsyncStream:
func locationUpdates() -> AsyncStream<CLLocation> {
    AsyncStream { continuation in
        let manager = CLLocationManager()
        let delegate = LocationDelegate { location in
            continuation.yield(location)
        }
        manager.delegate = delegate
        manager.startUpdatingLocation()
        continuation.onTermination = { _ in
            manager.stopUpdatingLocation()
        }
    }
}
```

---

## 7. Sendable

`Sendable` means a type is safe to share across isolation boundaries.

- **Structs and enums** are automatically `Sendable` if all stored properties are `Sendable`
- **Actors** are automatically `Sendable`
- **Classes** must explicitly conform and are usually `@unchecked Sendable` if they manage their own locking

```swift
// This struct crosses actor boundaries — must be Sendable
struct OrderRequest: Sendable {
    let id: String
    let status: String
}

// @Sendable on a closure type — required when passing closures into tasks
func perform(work: @Sendable @escaping () async -> Void) {
    Task { await work() }
}

// @unchecked Sendable — only when you manually ensure thread safety
final class Cache: @unchecked Sendable {
    private let lock = NSLock()
    private var storage: [String: Any] = [:]
    func get(_ key: String) -> Any? { lock.withLock { storage[key] } }
    func set(_ key: String, value: Any) { lock.withLock { storage[key] = value } }
}
```

---

## 8. Common Pitfalls

**❌ Unstructured Task that leaks:**
```swift
// Don't do this in a ViewModel — the Task outlives the view
func onAppear() {
    Task { await loadData() }  // No cancellation, no lifecycle
}
```
**✓ Use `.task` modifier in the view instead — it cancels automatically.**

---

**❌ Blocking the main actor:**
```swift
@MainActor func bad() async {
    let result = try await URLSession.shared.data(from: url)  // OK — suspends, doesn't block
    let heavy = expensiveSync()  // BAD — runs synchronously on main thread
}
```
**✓ Detach CPU-heavy work:**
```swift
@MainActor func good() async {
    let heavy = await Task.detached(priority: .userInitiated) {
        expensiveSync()
    }.value
}
```

---

**❌ Actor reentrancy surprise:**
```swift
actor Counter {
    var value = 0
    func increment() async {
        let current = value
        await someAsyncWork()   // Actor can be reentered here by another caller!
        value = current + 1     // `value` may have changed — use value += 1 instead
    }
}
```
**✓ Don't read-compute-write across an await point. Do the mutation atomically.**

---

## Checklist

- [ ] ViewModels and `ObservableObject` classes annotated `@MainActor`
- [ ] Shared mutable services declared as `actor`, not `class`
- [ ] `async let` used for independent concurrent work instead of sequential `await`
- [ ] `.task` modifier used in SwiftUI instead of `onAppear` + `Task { }`
- [ ] Long loops call `try Task.checkCancellation()` at each iteration
- [ ] Callback APIs wrapped with `withCheckedThrowingContinuation`
- [ ] No synchronous CPU-heavy work on `@MainActor` — use `Task.detached`
- [ ] Types that cross actor boundaries conform to `Sendable`
