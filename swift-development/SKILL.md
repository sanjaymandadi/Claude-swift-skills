---
name: swift-development
description: >
  Swift 6 / iOS 18+ backend development: architecture, services, models, networking, concurrency,
  persistence, and testing. ALWAYS consult this skill before writing any Swift code — whether the
  user asks to write a service, protocol, ViewModel, data model, actor, async function, repository,
  unit test, or anything else implemented in Swift. Triggers on requests like: "write me an auth
  service", "set up SwiftData caching", "fix my Sendable warnings", "write a unit test for my
  ViewModel", "how do I run these API calls in parallel", "add typed throws", "design the data flow
  for X", or "what folder structure should I use". Does NOT apply to SwiftUI views, layout,
  animations, or anything primarily about visual UI — use the UI skill for those.
---

# Swift Development Best Practices (Swift 6 / iOS 18+)

This skill guides the implementation of clean, modular, testable Swift code. Before writing any
code, gather context by asking three required clarifying questions. Keep implementations
protocol-first and dependency-injected so they're easy to test and swap.

---

## Step 1: Ask Clarifying Questions Before Writing Code

Always ask these three questions before implementing anything. If the user seems in a hurry or
says "just write it", use the defaults below — but state your assumptions.

**1. Architecture**
> "Which architecture pattern is this project using?"
- **MVVM** — ViewModel + ObservableObject / `@Observable` (default if unsure)
- **Clean Architecture** — Use Cases, Repositories, domain Entities
- **TCA** — The Composable Architecture
- **MVC** — simpler/smaller projects
- Other — ask them to describe it

**2. Testing**
> "What level of test coverage do you need?"
- Full unit tests with mocks/stubs
- Basic unit tests for business logic only
- No tests (prototyping) — *default if not mentioned*

**3. Third-party packages (SPM)**
> "Can the project use external Swift packages, or is it standard library + Apple frameworks only?"
- Yes — ask which packages are already in use
- No — *default if not mentioned*

---

## Core Principles

### Modularity & Reusability
- One type per file; filename matches the type name
- Group by **feature**, not by layer (avoids cross-feature coupling)
- Use protocols to define interfaces; ViewModels and callers depend on protocols, not concrete types
- Prefer composition over inheritance; small focused types over large ones

### Swift 6 Strict Concurrency
Swift 6 enforces data-race safety at compile time. Design around this from the start.

- Enable **Strict Concurrency Checking** in build settings
- Use `@MainActor` for anything bound to the main thread (ViewModels, UI-facing state)
- Use `actor` for shared mutable state accessed from multiple tasks
- Mark all types crossing concurrency boundaries as `Sendable` (or use `@unchecked Sendable` with documented justification)
- Prefer `async/await` over Combine or callbacks for new code

```swift
// Good: actor-isolated service with async/await
actor NetworkService {
    func fetch<T: Decodable>(_ url: URL) async throws -> T {
        let (data, response) = try await URLSession.shared.data(from: url)
        guard let http = response as? HTTPURLResponse, (200...299).contains(http.statusCode) else {
            throw NetworkError.invalidResponse
        }
        return try JSONDecoder().decode(T.self, from: data)
    }
}
```

### Error Handling
- Define domain-specific error enums for each layer (network, persistence, domain)
- Use **typed throws** (Swift 6) when the error domain is well-known
- Never swallow errors silently; propagate or handle at the boundary where recovery makes sense

```swift
enum NetworkError: Error, Sendable {
    case invalidResponse
    case decodingFailed(underlying: Error)
    case unauthorized
    case serverError(statusCode: Int)
}

// Typed throws: callers know exactly what can fail
func loadUser(id: UUID) async throws(NetworkError) -> User { ... }
```

### Dependency Injection
Always inject dependencies through initializers. This is the single most important practice for
testability and modularity — it lets tests swap real implementations for mocks without any mocking
framework.

```swift
final class OrderViewModel: ObservableObject {
    private let orderService: any OrderServiceProtocol
    private let analytics: any AnalyticsProtocol

    init(orderService: any OrderServiceProtocol, analytics: any AnalyticsProtocol) {
        self.orderService = orderService
        self.analytics = analytics
    }
}
```

---

## Architecture Patterns

### MVVM (default recommendation)

**Folder structure:**
```
Features/
  OrderHistory/
    Models/
      Order.swift
    Services/
      OrderService.swift          // protocol
      LiveOrderService.swift      // production implementation
    ViewModels/
      OrderHistoryViewModel.swift
    Views/
      OrderHistoryView.swift      // UI skill handles this
```

**ViewModel pattern:**
```swift
// Protocol-first service
protocol OrderServiceProtocol: Sendable {
    func fetchOrders(for userID: UUID) async throws -> [Order]
}

// ViewModel is @MainActor — safe to publish to SwiftUI
@MainActor
final class OrderHistoryViewModel: ObservableObject {
    @Published private(set) var orders: [Order] = []
    @Published private(set) var isLoading = false
    @Published private(set) var error: Error?

    private let service: any OrderServiceProtocol

    init(service: any OrderServiceProtocol) {
        self.service = service
    }

    func load(userID: UUID) async {
        isLoading = true
        defer { isLoading = false }
        do {
            orders = try await service.fetchOrders(for: userID)
        } catch {
            self.error = error
        }
    }
}
```

### Clean Architecture (for larger/team projects)

```
Core/                       // No framework imports here
  Entities/                 // Pure domain models
  UseCases/                 // Business rules
  Repositories/             // Data access protocols
Data/
  Repositories/             // Concrete implementations
  Network/
  Persistence/
```

- Use cases depend only on entities and repository protocols
- The data layer imports frameworks (URLSession, SwiftData) — Core does not
- Map between domain entities and data models at the repository boundary

---

## Data Models

Prefer `struct` for value semantics. Conform to `Sendable` so models can cross actor boundaries
without compiler warnings.

```swift
struct User: Codable, Identifiable, Hashable, Sendable {
    let id: UUID
    let name: String
    let email: String
    var avatarURL: URL?

    private enum CodingKeys: String, CodingKey {
        case id, name, email
        case avatarURL = "avatar_url"
    }
}
```

- Use `@propertyWrapper` for reusable validation or transformation logic
- Keep models free of business logic; logic lives in use cases or services
- If a model needs mutability, use `class` with `@MainActor` or isolate to an actor

---

## Networking

Centralize request building and response decoding. Keep the HTTP layer thin — it should know
nothing about business rules.

```swift
// Endpoint describes a request, not the business intent
struct Endpoint {
    let path: String
    let method: HTTPMethod
    let queryItems: [URLQueryItem]?
    let body: (any Encodable)?

    func urlRequest(baseURL: URL) throws -> URLRequest { ... }
}

// APIClient is the single place where URLSession is called
struct APIClient: Sendable {
    private let session: URLSession
    private let decoder: JSONDecoder

    init(session: URLSession = .shared) {
        self.session = session
        self.decoder = JSONDecoder()
        self.decoder.keyDecodingStrategy = .convertFromSnakeCase
        self.decoder.dateDecodingStrategy = .iso8601
    }

    func request<T: Decodable>(_ endpoint: Endpoint) async throws -> T {
        let request = try endpoint.urlRequest(baseURL: AppConfig.baseURL)
        let (data, response) = try await session.data(for: request)
        try validate(response)
        return try decoder.decode(T.self, from: data)
    }

    private func validate(_ response: URLResponse) throws {
        guard let http = response as? HTTPURLResponse else {
            throw NetworkError.invalidResponse
        }
        switch http.statusCode {
        case 200...299: return
        case 401: throw NetworkError.unauthorized
        default: throw NetworkError.serverError(statusCode: http.statusCode)
        }
    }
}
```

---

## Persistence

### SwiftData (preferred for iOS 18+)

```swift
import SwiftData

// Persistence model — keep separate from domain entity
@Model
final class CachedUser {
    var id: UUID
    var name: String
    var email: String
    var cachedAt: Date

    init(from user: User) {
        self.id = user.id
        self.name = user.name
        self.email = user.email
        self.cachedAt = .now
    }

    func toDomain() -> User {
        User(id: id, name: name, email: email)
    }
}
```

- Always map between `@Model` types and domain entities in the repository layer
- Use `ModelContext` on `@MainActor` contexts or pass it carefully to background tasks
- Avoid putting business logic inside `@Model` classes

### CoreData (legacy / complex migrations)
- Use `NSPersistentContainer` with async loading
- Perform writes on a background `NSManagedObjectContext`; always save on the context's queue
- Prefer child contexts for scoped write operations

---

## Concurrency

```swift
// Task cancellation pattern — essential for search/debounce scenarios
@MainActor
final class SearchViewModel: ObservableObject {
    @Published private(set) var results: [SearchResult] = []
    private var searchTask: Task<Void, Never>?

    func search(query: String) {
        searchTask?.cancel()                    // cancel previous before starting
        searchTask = Task {
            try? await Task.sleep(for: .milliseconds(300))  // debounce
            guard !Task.isCancelled else { return }
            results = await performSearch(query: query)
        }
    }
}

// Parallel independent work with TaskGroup
func loadDashboard() async throws -> Dashboard {
    try await withThrowingTaskGroup(of: DashboardSection.self) { group in
        group.addTask { try await loadOrders() }
        group.addTask { try await loadNotifications() }
        group.addTask { try await loadRecommendations() }

        var sections: [DashboardSection] = []
        for try await section in group {
            sections.append(section)
        }
        return Dashboard(sections: sections)
    }
}
```

- Never use `DispatchQueue` in new code; use Swift Concurrency primitives
- Store `Task` references when you need cancellation; use `defer` to clean up
- Use `AsyncStream` for continuous event sources (e.g., notifications, websockets)

---

## Testing

Write tests against protocols, not concrete types. Constructor injection makes this natural.

**Mock pattern:**
```swift
final class MockOrderService: OrderServiceProtocol {
    var stubbedOrders: [Order] = []
    var fetchCallCount = 0
    var shouldThrow: Error?

    func fetchOrders(for userID: UUID) async throws -> [Order] {
        fetchCallCount += 1
        if let error = shouldThrow { throw error }
        return stubbedOrders
    }
}
```

**Test naming:** `test_<method>_<condition>_<expectedResult>`

```swift
final class OrderHistoryViewModelTests: XCTestCase {

    func test_load_success_populatesOrders() async throws {
        let mock = MockOrderService()
        mock.stubbedOrders = [.fixture(id: UUID())]
        let vm = await OrderHistoryViewModel(service: mock)

        await vm.load(userID: UUID())

        let orders = await vm.orders
        XCTAssertEqual(orders.count, 1)
        XCTAssertEqual(mock.fetchCallCount, 1)
    }

    func test_load_networkFailure_setsError() async throws {
        let mock = MockOrderService()
        mock.shouldThrow = NetworkError.invalidResponse
        let vm = await OrderHistoryViewModel(service: mock)

        await vm.load(userID: UUID())

        let error = await vm.error
        XCTAssertNotNil(error)
        XCTAssertTrue(await vm.orders.isEmpty)
    }
}
```

- Use `XCTestExpectation` only when testing callbacks; prefer `async` test methods
- Add test fixtures as `static func fixture(...)` on your model types
- Keep test files next to the feature they test, not in a separate top-level folder

---

## Project Structure

```
App/
  Features/
    <FeatureName>/
      Models/
      Services/         // Protocol + live implementation
      ViewModels/
      Views/            // Handled by UI skill
  Core/
    Network/            // APIClient, Endpoint, NetworkError
    Persistence/        // SwiftData container setup, CoreData stack
    Extensions/         // Foundation/Swift extensions
    Utilities/          // Shared helpers
  Resources/
Tests/
  <FeatureName>Tests/
  CoreTests/
```

---

## Pre-Submit Checklist

Before finishing any implementation, verify:

- [ ] All types crossing actor boundaries conform to `Sendable`
- [ ] All async operations use `async/await` (no `DispatchQueue`, no callbacks)
- [ ] Services are defined as protocols; callers depend on the protocol
- [ ] All dependencies injected via initializer (no singletons without justification)
- [ ] Error types are domain-specific enums, not `Error` or `NSError`
- [ ] No force-unwraps (`!`) in production code paths
- [ ] SwiftData/CoreData models are separate from domain entities
- [ ] Tests mock via protocol conformance; no `@testable import` hacks
- [ ] Files and types follow naming conventions (`<Type>+<Extension>.swift` for extensions)
