---
name: swift-swiftdata
description: >
  SwiftData persistence for Swift 6 / iOS 17+ apps: @Model definition, relationships,
  @Query and FetchDescriptor with predicates and sort descriptors, ModelContainer and
  ModelContext patterns, schema versioning and migrations, CloudKit sync, in-memory
  containers for testing, and performance best practices. ALWAYS consult this skill
  when the user asks about SwiftData, @Model, ModelContainer, @Query, FetchDescriptor,
  SwiftData migrations, CloudKit with SwiftData, or persisting data in an iOS app.
  Triggers on: "SwiftData", "@Model", "ModelContainer", "@Query", "FetchDescriptor",
  "SwiftData migration", "schema version", "CloudKit sync", "persistent data",
  "SwiftData predicate", or "SwiftData relationship".
---

# SwiftData (Swift 6 / iOS 17+)

SwiftData is a macro-based persistence framework that replaces Core Data for most use
cases. Models are plain Swift classes annotated with `@Model`. The `ModelContext` is the
unit of work — all inserts, deletes, and saves go through it. The `ModelContainer` is the
database — create it once at app startup and inject it via environment.

---

## Clarifying Questions

1. What iOS version is the minimum deployment target? (SwiftData requires iOS 17; migrations require 18)
2. Do you need CloudKit sync?
3. Are there relationships between models? (one-to-many, many-to-many)
4. Will the schema change over time? (do you need migrations)

---

## 1. Model Definition

```swift
import SwiftData

@Model
final class Order {
    // @Attribute(.unique) generates a UNIQUE constraint
    @Attribute(.unique) var id: UUID
    var status: String
    var total: Decimal
    var createdAt: Date

    // Relationships
    @Relationship(deleteRule: .cascade) var items: [OrderItem] = []
    var customer: Customer?

    // Transient — not persisted
    @Transient var displayName: String { "Order #\(id.uuidString.prefix(8))" }

    init(status: String, total: Decimal) {
        self.id = UUID()
        self.status = status
        self.total = total
        self.createdAt = .now
    }
}

@Model
final class OrderItem {
    var name: String
    var quantity: Int
    var unitPrice: Decimal
    var order: Order?   // Inverse relationship — SwiftData requires this

    init(name: String, quantity: Int, unitPrice: Decimal) {
        self.name = name
        self.quantity = quantity
        self.unitPrice = unitPrice
    }
}
```

**Delete rules:**
- `.nullify` (default) — sets the relationship to nil
- `.cascade` — deletes related objects when parent is deleted
- `.deny` — prevents deletion if related objects exist
- `.noAction` — no action (use carefully)

---

## 2. ModelContainer Setup

Create the container once in the `@main` App struct:

```swift
@main
struct MyApp: App {
    // Schema must list ALL model types
    let container: ModelContainer = {
        let schema = Schema([Order.self, OrderItem.self, Customer.self])
        let config = ModelConfiguration(
            schema: schema,
            isStoredInMemoryOnly: false,   // true for previews/tests
            cloudKitDatabase: .none        // or .automatic for CloudKit
        )
        return try! ModelContainer(for: schema, configurations: [config])
    }()

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
        .modelContainer(container)
    }
}
```

For CloudKit sync, replace `.none` with `.automatic`. The container must be initialized
before any views try to access it — the force-try is intentional here; a container failure
at startup is a programming error, not a recoverable runtime error.

---

## 3. @Query in Views

`@Query` is the SwiftUI binding that drives live-updating lists:

```swift
struct OrderListView: View {
    // Simple fetch — all orders
    @Query(sort: \Order.createdAt, order: .reverse)
    private var orders: [Order]

    // Filtered fetch — pending only
    @Query(
        filter: #Predicate<Order> { $0.status == "pending" },
        sort: \Order.createdAt, order: .reverse
    )
    private var pendingOrders: [Order]

    var body: some View {
        List(orders) { order in
            OrderRow(order: order)
        }
    }
}
```

For dynamic predicates (e.g., user-typed search), pass the predicate as an `init` parameter:

```swift
struct OrderListView: View {
    let statusFilter: String

    @Query private var orders: [Order]

    // Build query dynamically based on init argument
    init(statusFilter: String) {
        self.statusFilter = statusFilter
        let predicate = #Predicate<Order> { $0.status == statusFilter }
        _orders = Query(filter: predicate, sort: \Order.createdAt, order: .reverse)
    }
}
```

---

## 4. FetchDescriptor (Imperative Fetching)

For fetching outside of SwiftUI views — in services, view models, or background operations:

```swift
// Fetch all pending orders sorted by date
let descriptor = FetchDescriptor<Order>(
    predicate: #Predicate { $0.status == "pending" },
    sortBy: [SortDescriptor(\Order.createdAt, order: .reverse)]
)
let pendingOrders = try context.fetch(descriptor)

// Fetch with limit (e.g., most recent 10)
var recent = FetchDescriptor<Order>(sortBy: [SortDescriptor(\Order.createdAt, order: .reverse)])
recent.fetchLimit = 10
let recentOrders = try context.fetch(recent)

// Count without loading all objects (efficient)
let pendingCount = try context.fetchCount(FetchDescriptor<Order>(
    predicate: #Predicate { $0.status == "pending" }
))
```

---

## 5. Insert, Update, Delete

```swift
struct OrderViewModel {
    @Environment(\.modelContext) private var context

    func createOrder(status: String, total: Decimal) {
        let order = Order(status: status, total: total)
        context.insert(order)
        // context.save() is optional — SwiftData auto-saves on view update
        // Call explicitly when you need the save to happen right now
        try? context.save()
    }

    func updateStatus(order: Order, newStatus: String) {
        order.status = newStatus
        // No explicit save needed — SwiftData tracks changes automatically
    }

    func deleteOrder(_ order: Order) {
        context.delete(order)
    }

    func deleteAll() throws {
        try context.delete(model: Order.self)  // Bulk delete — efficient
    }
}
```

**Auto-save:** SwiftData saves automatically when a SwiftUI view updates. Call `context.save()`
explicitly only when you need immediate persistence (e.g., before a background task runs).

---

## 6. Relationships

```swift
// Creating related objects
let order = Order(status: "pending", total: 29.99)
let item = OrderItem(name: "Widget", quantity: 2, unitPrice: 14.99)
order.items.append(item)
item.order = order   // Set the inverse too
context.insert(order)  // items are inserted automatically via cascade

// Accessing relationships — lazy loaded, no explicit fetch needed
for item in order.items {
    print(item.name)
}

// Predicate across relationship
let descriptor = FetchDescriptor<Order>(
    predicate: #Predicate { order in
        order.items.contains { $0.name == "Widget" }
    }
)
```

---

## 7. Schema Migrations (iOS 18+)

Use `VersionedSchema` and `SchemaMigrationPlan` to evolve the schema without data loss:

```swift
// Step 1: Define versioned schemas
enum AppSchema: VersionedSchema {
    static var versionIdentifier = Schema.Version(1, 0, 0)
    static var models: [any PersistentModel.Type] { [Order.self] }

    @Model final class Order {
        var status: String
        var total: Decimal
        init(status: String, total: Decimal) { self.status = status; self.total = total }
    }
}

enum AppSchemaV2: VersionedSchema {
    static var versionIdentifier = Schema.Version(2, 0, 0)
    static var models: [any PersistentModel.Type] { [Order.self] }

    @Model final class Order {
        var status: String
        var total: Decimal
        var currency: String  // New field
        init(status: String, total: Decimal, currency: String = "USD") {
            self.status = status; self.total = total; self.currency = currency
        }
    }
}

// Step 2: Define the migration plan
enum AppMigrationPlan: SchemaMigrationPlan {
    static var schemas: [any VersionedSchema.Type] { [AppSchema.self, AppSchemaV2.self] }

    static var stages: [MigrationStage] {
        [
            // Lightweight: SwiftData handles adding the new nullable field automatically
            MigrationStage.lightweight(fromVersion: AppSchema.self, toVersion: AppSchemaV2.self)
        ]
    }
}

// Custom migration (when lightweight isn't enough):
MigrationStage.custom(
    fromVersion: AppSchema.self,
    toVersion: AppSchemaV2.self,
    willMigrate: nil,
    didMigrate: { context in
        // Set default currency on all existing orders
        let orders = try context.fetch(FetchDescriptor<AppSchemaV2.Order>())
        for order in orders { order.currency = "USD" }
        try context.save()
    }
)

// Step 3: Use the plan in ModelContainer
let container = try ModelContainer(
    for: AppSchemaV2.Order.self,
    migrationPlan: AppMigrationPlan.self,
    configurations: [ModelConfiguration(schema: Schema([AppSchemaV2.Order.self]))]
)
```

---

## 8. Testing with In-Memory Containers

```swift
@MainActor
final class OrderTests: XCTestCase {
    var container: ModelContainer!
    var context: ModelContext!

    override func setUp() async throws {
        container = try ModelContainer(
            for: Order.self, OrderItem.self,
            configurations: ModelConfiguration(isStoredInMemoryOnly: true)
        )
        context = container.mainContext
    }

    func test_createOrder_persistsToContext() throws {
        let order = Order(status: "pending", total: 29.99)
        context.insert(order)
        let fetched = try context.fetch(FetchDescriptor<Order>())
        XCTAssertEqual(fetched.count, 1)
        XCTAssertEqual(fetched.first?.status, "pending")
    }
}
```

---

## 9. Background Operations

For heavy work (importing large datasets), use a background context:

```swift
// Get a background context from the container
Task.detached(priority: .background) {
    let backgroundContext = ModelContext(container)
    backgroundContext.autosaveEnabled = false  // Manual saves for batch operations
    for item in importedItems {
        let order = Order(status: item.status, total: item.total)
        backgroundContext.insert(order)
    }
    try backgroundContext.save()
}
```

---

## Checklist

- [ ] All model types listed in `Schema([...])` at container creation
- [ ] Container created once in `@main` App, injected via `.modelContainer()`
- [ ] Inverse relationships set on both sides
- [ ] `deleteRule: .cascade` set where child objects should be deleted with parent
- [ ] `fetchCount` used instead of fetching all objects just to get a count
- [ ] `isStoredInMemoryOnly: true` for preview/test containers
- [ ] Versioned schemas defined before any migration is needed (add v1 from the start)
- [ ] `try context.save()` called explicitly before background tasks that need current data
