---
name: swift-testing
description: >
  Swift 6 / iOS 18+ testing: unit tests, integration tests, UI tests (XCUITest), and snapshot
  tests. ALWAYS consult this skill before writing any test code for a Swift iOS app — whether the
  user asks to "write tests for X", "add unit tests", "mock a service", "write a spy", "test this
  ViewModel", "set up XCUITest", "add snapshot testing", "write integration tests", or "how do I
  test async code". Covers XCTest, protocol-based mocks/stubs/spies/fakes, async test patterns,
  XCUITest screen flows, and SnapshotTesting. Always checks existing protocols and architecture
  before writing mocks — use alongside the swift-development skill for maximum effectiveness.
---

# Swift Testing Best Practices (Swift 6 / iOS 18+)

This skill guides the implementation of maintainable, fast, trustworthy tests at every layer of an
iOS app. Before writing any test code, always gather context with the clarifying questions below.

---

## Step 1: Ask Clarifying Questions Before Writing Tests

Ask these questions before writing anything. If the user says "just write it", use the defaults
and state your assumptions.

**1. What already exists?**
> "Does the code you want to test already have protocols/interfaces defined, or do we need to
> design those as part of making it testable?"
- Tests should be written against protocols, not concrete types. If the target code doesn't have
  protocols yet, suggest adding them first (using the swift-development skill).

**2. What kind of test?**
> "Are you looking for unit tests (isolated, fast), integration tests (multiple real components),
> UI tests (full app flow), or snapshot tests (visual regression)?"
- Affects test target, tooling, and how much real infrastructure gets involved.

**3. Async behaviour?**
> "Does the code under test use async/await, Combine publishers, or callbacks?"
- Drives which async testing pattern to use (`async throws`, `XCTestExpectation`, `values`).

Default assumptions if skipped: unit tests, protocols exist, async/await.

---

## Core Philosophy

**Tests are first-class code.** Apply the same quality bar as production code — clear naming,
single responsibility, no duplication. A flaky or hard-to-read test is worse than no test.

**Test behaviour, not implementation.** Tests should survive refactoring. If a test breaks when
you rename a private method without changing observable behaviour, the test is wrong.

**Fast and isolated.** Unit tests must never touch the network, disk, or clock. Inject all
external dependencies so tests can substitute fakes. Integration tests may use real components
but should still avoid real network calls.

**The testing pyramid:**
- **Unit tests** — the bulk; fast, isolated, run on every build
- **Integration tests** — fewer; verify component contracts work together
- **UI tests** — fewest; cover critical user journeys only (slow, brittle)
- **Snapshot tests** — targeted; catch accidental visual regressions

---

## Unit Testing

### Test Structure: Arrange / Act / Assert

```swift
final class OrderViewModelTests: XCTestCase {

    // MARK: - System Under Test
    private var sut: OrderViewModel!
    private var mockService: MockOrderService!

    override func setUp() {
        super.setUp()
        mockService = MockOrderService()
        sut = OrderViewModel(service: mockService)   // always inject via init
    }

    override func tearDown() {
        sut = nil
        mockService = nil
        super.tearDown()
    }

    // MARK: - Tests

    func test_loadOrders_success_populatesOrders() async throws {
        // Arrange
        let expected = [Order.fixture(), Order.fixture()]
        mockService.stubbedOrders = expected

        // Act
        await sut.loadOrders()

        // Assert
        XCTAssertEqual(sut.orders.count, 2)
        XCTAssertEqual(sut.orders, expected)
        XCTAssertFalse(sut.isLoading)
        XCTAssertNil(sut.error)
    }

    func test_loadOrders_failure_setsError() async {
        // Arrange
        mockService.stubbedError = NetworkError.unauthorized

        // Act
        await sut.loadOrders()

        // Assert
        XCTAssertNotNil(sut.error)
        XCTAssertTrue(sut.orders.isEmpty)
    }
}
```

**Naming:** `test_<method>_<condition>_<expectedResult>` — descriptive enough to understand
the failure without reading the body.

**One assertion cluster per test.** Multiple `XCTAssert` calls that verify the same outcome are
fine. A test that verifies both the happy path and the error path is not.

### Test Fixtures

Add `static func fixture(...)` to your domain models for concise, readable test data:

```swift
extension Order {
    static func fixture(
        id: UUID = UUID(),
        status: OrderStatus = .pending,
        total: Decimal = 49.99
    ) -> Order {
        Order(id: id, status: status, total: total)
    }
}
```

---

## Test Doubles: Mocks, Stubs, Spies, Fakes

Understanding which double to use prevents over-engineering.

| Double | What it does | Use when |
|--------|-------------|----------|
| **Stub** | Returns fixed data, no verification | You just need the dependency to not crash |
| **Mock** | Records calls + verifiable expectations | You need to assert the dependency was called correctly |
| **Spy** | Wraps real implementation, records calls | You want real behaviour + call verification |
| **Fake** | Lightweight real implementation (e.g. in-memory store) | Integration tests needing realistic behaviour |

### Protocol-Based Mock (most common)

Always implement test doubles against a protocol, never by subclassing a concrete type.

```swift
// Production protocol (defined in the main target)
protocol OrderServiceProtocol: Sendable {
    func fetchOrders(for userID: UUID) async throws -> [Order]
    func cancelOrder(id: UUID) async throws
}

// Mock in the test target
final class MockOrderService: OrderServiceProtocol {
    // Stubs — configure in each test
    var stubbedOrders: [Order] = []
    var stubbedError: Error?

    // Spy — call tracking
    private(set) var fetchCallCount = 0
    private(set) var fetchCalledWithUserID: UUID?
    private(set) var cancelledOrderIDs: [UUID] = []

    func fetchOrders(for userID: UUID) async throws -> [Order] {
        fetchCallCount += 1
        fetchCalledWithUserID = userID
        if let error = stubbedError { throw error }
        return stubbedOrders
    }

    func cancelOrder(id: UUID) async throws {
        cancelledOrderIDs.append(id)
        if let error = stubbedError { throw error }
    }
}
```

### Async Mock with Controllable Timing

For testing cancellation, debounce, or race conditions:

```swift
final class SlowMockUserService: UserServiceProtocol {
    var delay: Duration = .milliseconds(100)
    var stubbedUser: User = .fixture()

    func fetchUser(id: UUID) async throws -> User {
        try await Task.sleep(for: delay)
        return stubbedUser
    }
}
```

### In-Memory Fake (for integration tests)

```swift
// A real implementation that stores data in memory instead of a database
final class InMemoryOrderRepository: OrderRepositoryProtocol {
    private var store: [UUID: Order] = [:]

    func save(_ order: Order) async throws {
        store[order.id] = order
    }

    func fetchAll() async throws -> [Order] {
        Array(store.values)
    }

    func delete(id: UUID) async throws {
        store.removeValue(forKey: id)
    }
}
```

---

## Testing Async / Concurrency

### async throws tests (preferred)

```swift
func test_fetchUser_returnsCorrectUser() async throws {
    mockService.stubbedUser = .fixture(name: "Alice")
    let user = try await sut.fetchUser(id: UUID())
    XCTAssertEqual(user.name, "Alice")
}
```

### Testing @Published / @Observable state

Use `XCTExpectation` or `values` on `AsyncPublisher` to observe state changes:

```swift
func test_loadOrders_setsLoadingState() async throws {
    let expectation = expectation(description: "isLoading becomes true then false")
    expectation.expectedFulfillmentCount = 2

    var loadingStates: [Bool] = []
    let cancellable = sut.$isLoading.sink { isLoading in
        loadingStates.append(isLoading)
        if loadingStates.count == 2 { expectation.fulfill() }  // true → false
    }

    await sut.loadOrders()
    await fulfillment(of: [expectation], timeout: 2)
    XCTAssertEqual(loadingStates, [true, false])
    cancellable.cancel()
}
```

### Testing Task cancellation

```swift
func test_search_cancellsPreviousTask() async throws {
    let slow = SlowMockSearchService(delay: .seconds(10))
    let vm = SearchViewModel(service: slow)

    // Start a search then immediately cancel it
    let task = Task { await vm.search(query: "hello") }
    task.cancel()

    await Task.yield()   // let the task observe cancellation

    XCTAssertTrue(vm.results.isEmpty)
}
```

---

## Integration Testing

Integration tests verify that two or more real components work correctly together. Use real
implementations where safe (in-memory fakes, real parsers) and mock only true external boundaries
(network, disk, clock).

```swift
final class OrderFlowIntegrationTests: XCTestCase {

    func test_placeOrder_persistsAndReturnsOrder() async throws {
        // Real components wired together
        let repository = InMemoryOrderRepository()
        let service = OrderService(repository: repository)   // real service
        let useCase = PlaceOrderUseCase(service: service)

        let result = try await useCase.execute(cart: .fixture())

        // Verify the full flow: use case → service → repository → back
        let saved = try await repository.fetchAll()
        XCTAssertEqual(saved.count, 1)
        XCTAssertEqual(saved.first?.id, result.id)
    }
}
```

**When to write integration tests:**
- At repository / use case boundaries
- When two components have a non-obvious contract
- When a unit test would require so many mocks it tests nothing real

---

## UI Testing (XCUITest)

UI tests are slow and brittle — keep them focused on critical user journeys, not every screen.

### Page Object Pattern

Encapsulate screen interactions in a page object so tests read like user stories and survive
layout changes without rewriting assertions.

```swift
// Page object for the login screen
struct LoginScreen {
    let app: XCUIApplication

    var emailField: XCUIElement { app.textFields["login_email"] }
    var passwordField: XCUIElement { app.secureTextFields["login_password"] }
    var loginButton: XCUIElement { app.buttons["login_submit"] }
    var errorLabel: XCUIElement { app.staticTexts["login_error"] }

    @discardableResult
    func login(email: String, password: String) -> Self {
        emailField.tap()
        emailField.typeText(email)
        passwordField.tap()
        passwordField.typeText(password)
        loginButton.tap()
        return self
    }
}

// Test reads like a user story
func test_login_withValidCredentials_navigatesToHome() {
    let app = XCUIApplication()
    app.launchArguments = ["--uitesting", "--mock-auth-success"]
    app.launch()

    LoginScreen(app: app)
        .login(email: "alice@example.com", password: "password123")

    XCTAssertTrue(app.navigationBars["Home"].waitForExistence(timeout: 3))
}
```

### Accessibility Identifiers

Set `.accessibilityIdentifier` on interactive elements — never rely on display text for UI test
selectors, as it breaks with localization.

```swift
// In the view
Button("Log In") { viewModel.login() }
    .accessibilityIdentifier("login_submit")

// In the test
app.buttons["login_submit"].tap()
```

### Launch Arguments for Test Environments

Inject test state via launch arguments to avoid real network calls:

```swift
// In AppDelegate / App struct
if CommandLine.arguments.contains("--uitesting") {
    // Swap real services for fakes
    container.register(AuthServiceProtocol.self) { _ in MockAuthService() }
}

if CommandLine.arguments.contains("--mock-auth-success") {
    MockAuthService.shouldSucceed = true
}
```

---

## Snapshot Testing

Use [swift-snapshot-testing](https://github.com/pointfreeco/swift-snapshot-testing) for visual
regression testing. Snapshots catch accidental layout/style changes that unit tests miss.

```swift
import SnapshotTesting

final class ProductCardSnapshotTests: XCTestCase {

    func test_productCard_defaultState() {
        let view = ProductCardView(product: .fixture())
        assertSnapshot(of: view, as: .image(on: .iPhone15Pro))
    }

    func test_productCard_soldOut() {
        let view = ProductCardView(product: .fixture(isAvailable: false))
        assertSnapshot(of: view, as: .image(on: .iPhone15Pro))
    }

    func test_productCard_longTitle_wrapsCorrectly() {
        let product = Product.fixture(name: "Very Long Product Name That Should Wrap")
        let view = ProductCardView(product: product)
        assertSnapshot(of: view, as: .image(on: .iPhone15Pro))
    }
}
```

**When to use snapshots:**
- Reusable UI components that many screens share
- Complex layouts where pixel-level correctness matters
- After a design system change — run snapshots to surface all affected views

**When NOT to use:**
- Screens that are mostly data-driven (unit test the ViewModel instead)
- Anything with animations or timers (snapshots are static)

**Record vs verify:** First run with `isRecording = true` to generate reference images, then
remove it. Store snapshot files in source control.

---

## Test Organisation

```
App/
  Features/
    OrderHistory/
      ViewModels/
        OrderHistoryViewModel.swift
Tests/
  Unit/
    Features/
      OrderHistoryViewModelTests.swift   // mirrors feature structure
    Core/
      NetworkClientTests.swift
  Integration/
    OrderFlowIntegrationTests.swift
  UI/
    Flows/
      LoginFlowUITests.swift
      CheckoutFlowUITests.swift
  Snapshots/
    Components/
      ProductCardSnapshotTests.swift
  Helpers/
    Mocks/
      MockOrderService.swift            // shared across test targets
    Fixtures/
      Order+Fixture.swift
      User+Fixture.swift
```

Shared test helpers (`Mocks/`, `Fixtures/`) belong in a `Tests/Helpers/` group — not duplicated
across test targets. Add them to the right test targets in Xcode.

---

## Pre-Submit Checklist

Before finishing any test implementation:

- [ ] Tests target a protocol, not a concrete type
- [ ] All dependencies injected via initializer — no singletons accessed directly
- [ ] Each test has exactly one logical scenario (arrange/act/assert)
- [ ] Test names follow `test_<method>_<condition>_<expectedResult>` convention
- [ ] `setUp`/`tearDown` nil out all properties to prevent state bleed between tests
- [ ] Async tests use `async throws` — no `XCTestExpectation` unless truly necessary
- [ ] UI tests use page objects and `.accessibilityIdentifier` selectors
- [ ] Fixtures defined on model types (`static func fixture(...)`)
- [ ] No real network/disk/clock access in unit tests
- [ ] Snapshot tests have reference images committed to source control
