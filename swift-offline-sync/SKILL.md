---
name: swift-offline-sync
description: >
  Offline-first architecture for Swift 6 / iOS 18+ apps: local-first data storage, sync
  strategies (last-write-wins, CRDTs, operational transforms), conflict resolution, background
  sync with URLSession background transfers and BGTaskScheduler, optimistic UI updates,
  and handling connectivity changes. ALWAYS consult this skill when the user asks about offline
  support, sync, local-first architecture, conflict resolution, background sync, optimistic
  updates, or working without network connectivity. Triggers on: "offline mode", "sync data",
  "work offline", "conflict resolution", "background refresh", "optimistic UI", "local-first",
  "sync when back online", "handle no internet", "BGTaskScheduler", or "background URLSession".
---

# Offline-First & Data Sync (Swift 6 / iOS 18+)

Offline-first means the app is fully functional without a network connection. Data is always
written locally first; sync to the server happens opportunistically. The core challenge is
**conflict resolution** when the same data changes in multiple places.

---

## Clarifying Questions

1. What data needs to work offline? (all data vs. specific features)
2. How many devices per user? (single device simplifies things significantly)
3. What's the conflict resolution strategy? (last-write-wins, user-resolves, CRDT)
4. Is there an existing backend sync API, or are we designing it from scratch?

---

## 1. Architecture Overview

```
UI Layer
  ↓ reads from / writes to
Local Store (Core Data / SwiftData / SQLite)
  ↓ synced by
Sync Engine
  ↓ over network
Server API
```

The key principle: **the UI only talks to the local store**. The sync engine works in the
background. This gives you instant UI responses and a single source of truth on device.

---

## 2. Local Store with Sync Metadata

Every syncable entity needs metadata fields the sync engine uses:

```swift
// SwiftData model
import SwiftData

@Model
final class Order {
    @Attribute(.unique) var id: UUID
    var status: String
    var updatedAt: Date
    var createdAt: Date

    // Sync metadata
    var serverID: String?          // nil until first sync
    var syncedAt: Date?            // nil if pending sync
    var isTombstoned: Bool = false // soft delete — never hard delete before syncing
    var localVersion: Int = 0      // increment on every local change
    var serverVersion: Int?        // last known server version

    init(status: String) {
        self.id = UUID()
        self.status = status
        self.createdAt = .now
        self.updatedAt = .now
    }
}
```

**Soft deletes are essential**: hard-deleting a record before the server knows about it means
the server will never receive the delete. Mark as tombstoned and let the sync engine handle
actual deletion after acknowledgment.

---

## 3. Optimistic UI Updates

Write locally and update the UI immediately. If the sync fails, roll back or surface an error.

```swift
@MainActor
final class OrderViewModel: ObservableObject {
    @Published private(set) var orders: [Order] = []
    private let localStore: LocalOrderStore
    private let syncEngine: SyncEngine

    func createOrder(status: String) async {
        // 1. Write locally — instant
        let order = Order(status: status)
        await localStore.insert(order)
        await refreshOrders()

        // 2. Queue for sync (non-blocking)
        Task.detached(priority: .background) {
            await self.syncEngine.enqueue(.create(order))
        }
    }

    func updateStatus(order: Order, newStatus: String) async {
        // 1. Optimistic update
        order.status = newStatus
        order.updatedAt = .now
        order.localVersion += 1
        order.syncedAt = nil  // Mark as pending sync
        await localStore.save(order)
        await refreshOrders()

        // 2. Sync in background
        Task.detached(priority: .background) {
            await self.syncEngine.enqueue(.update(order.id))
        }
    }

    func deleteOrder(_ order: Order) async {
        // Soft delete — keep the record until server confirms
        order.isTombstoned = true
        order.updatedAt = .now
        order.syncedAt = nil
        await localStore.save(order)
        await refreshOrders()

        Task.detached(priority: .background) {
            await self.syncEngine.enqueue(.delete(order.id))
        }
    }
}
```

---

## 4. Sync Engine

The sync engine processes a queue of pending changes and pulls server updates.

```swift
actor SyncEngine {
    private var pendingOperations: [SyncOperation] = []
    private let apiClient: APIClient
    private let localStore: LocalOrderStore

    enum SyncOperation {
        case create(Order)
        case update(UUID)
        case delete(UUID)
    }

    func enqueue(_ operation: SyncOperation) async {
        pendingOperations.append(operation)
        await processPendingIfConnected()
    }

    func fullSync() async {
        await push()   // Local changes → server
        await pull()   // Server changes → local
    }

    private func push() async {
        let pending = await localStore.fetchPendingSync()
        for order in pending {
            do {
                if order.isTombstoned {
                    try await apiClient.deleteOrder(serverID: order.serverID!)
                    await localStore.hardDelete(order)
                } else if order.serverID == nil {
                    let serverOrder = try await apiClient.createOrder(order)
                    order.serverID = serverOrder.id
                    order.serverVersion = serverOrder.version
                    order.syncedAt = .now
                    await localStore.save(order)
                } else {
                    let serverOrder = try await apiClient.updateOrder(order)
                    order.serverVersion = serverOrder.version
                    order.syncedAt = .now
                    await localStore.save(order)
                }
            } catch let error as SyncConflict {
                await resolveConflict(local: order, conflict: error)
            } catch {
                // Network error — leave as pending, retry later
                print("Push failed for \(order.id): \(error)")
            }
        }
    }

    private func pull() async {
        guard let lastPull = UserDefaults.standard.object(forKey: "lastPullDate") as? Date else {
            await fullPull()
            return
        }
        do {
            let serverChanges = try await apiClient.changes(since: lastPull)
            for serverOrder in serverChanges {
                await mergeServerChange(serverOrder)
            }
            UserDefaults.standard.set(Date(), forKey: "lastPullDate")
        } catch {
            print("Pull failed: \(error)")
        }
    }

    private func mergeServerChange(_ serverOrder: ServerOrder) async {
        if let local = await localStore.fetch(serverID: serverOrder.id) {
            if local.syncedAt != nil {
                // No local changes — safe to overwrite
                local.status = serverOrder.status
                local.serverVersion = serverOrder.version
                local.updatedAt = serverOrder.updatedAt
                await localStore.save(local)
            } else {
                // Both sides changed — conflict!
                await resolveConflict(local: local, server: serverOrder)
            }
        } else {
            // New record from server
            await localStore.insert(Order(from: serverOrder))
        }
    }

    private func resolveConflict(local: Order, server: ServerOrder) async {
        // Last-write-wins: whichever was updated most recently wins
        if local.updatedAt >= server.updatedAt {
            // Local wins — local change will be pushed
        } else {
            // Server wins — overwrite local
            local.status = server.status
            local.serverVersion = server.version
            local.syncedAt = .now
            await localStore.save(local)
        }
    }
}
```

---

## 5. Conflict Resolution Strategies

| Strategy | How it works | Best for |
|---|---|---|
| **Last-write-wins** | Compare `updatedAt` timestamps; newer value wins | Simple data, low collision probability |
| **Server-wins** | Server always wins conflicts | Settings, configuration |
| **Client-wins** | Local always wins conflicts | User-owned personal data |
| **Field-level merge** | Merge non-conflicting fields, prompt for conflicts | Complex documents |
| **CRDT** | Data structure that merges automatically (counters, sets) | Collaborative editing, counters |

For most apps, **last-write-wins on field-level** is the right choice: compare timestamps per
field, not per record, to minimize data loss.

---

## 6. Connectivity Monitoring

```swift
import Network

@MainActor
final class ConnectivityMonitor: ObservableObject {
    static let shared = ConnectivityMonitor()
    @Published private(set) var isConnected = true

    private let monitor = NWPathMonitor()
    private let queue = DispatchQueue(label: "connectivity")

    init() {
        monitor.pathUpdateHandler = { [weak self] path in
            Task { @MainActor in
                let wasConnected = self?.isConnected ?? true
                self?.isConnected = path.status == .satisfied

                // Trigger sync when connectivity is restored
                if !wasConnected && path.status == .satisfied {
                    await SyncEngine.shared.fullSync()
                }
            }
        }
        monitor.start(queue: queue)
    }
}
```

---

## 7. Background Sync

### BGTaskScheduler (periodic background sync)

```swift
import BackgroundTasks

// In AppDelegate.application(_:didFinishLaunchingWithOptions:):
BGTaskScheduler.shared.register(
    forTaskWithIdentifier: "com.example.app.sync",
    using: nil
) { task in
    task.expirationHandler = { task.setTaskCompleted(success: false) }
    Task {
        await SyncEngine.shared.fullSync()
        task.setTaskCompleted(success: true)
        scheduleBackgroundSync()  // Reschedule
    }
}

func scheduleBackgroundSync() {
    let request = BGProcessingTaskRequest(identifier: "com.example.app.sync")
    request.requiresNetworkConnectivity = true
    request.requiresExternalPower = false
    request.earliestBeginDate = Date(timeIntervalSinceNow: 15 * 60)
    try? BGTaskScheduler.shared.submit(request)
}
```

Add `com.example.app.sync` to `Info.plist` under `BGTaskSchedulerPermittedIdentifiers`.
Background processing tasks get up to 30 seconds of runtime.

### Background URLSession (large uploads/downloads)

For transferring files that must survive app termination:

```swift
let config = URLSessionConfiguration.background(withIdentifier: "com.example.app.bg-transfer")
config.isDiscretionary = false  // true = OS chooses timing (good for large, non-urgent transfers)
config.sessionSendsLaunchEvents = true  // Relaunches app when transfer completes

let session = URLSession(configuration: config, delegate: self, delegateQueue: nil)

// Handle completion after relaunch:
func application(_ application: UIApplication,
                 handleEventsForBackgroundURLSession identifier: String,
                 completionHandler: @escaping () -> Void) {
    backgroundSessionCompletionHandler = completionHandler
}
```

---

## 8. Handling the "Pending Changes" Badge

Surface pending sync status in the UI so users know their data hasn't been lost:

```swift
struct SyncStatusView: View {
    @StateObject private var connectivity = ConnectivityMonitor.shared
    let pendingCount: Int

    var body: some View {
        if !connectivity.isConnected && pendingCount > 0 {
            Label("\(pendingCount) change\(pendingCount == 1 ? "" : "s") pending sync",
                  systemImage: "icloud.slash")
                .font(.caption)
                .foregroundStyle(.secondary)
        }
    }
}
```

---

## Checklist

- [ ] Local store is the single source of truth for the UI
- [ ] Every syncable entity has `updatedAt`, `syncedAt`, `serverVersion`, `isTombstoned`
- [ ] Soft deletes used — never hard delete before server confirmation
- [ ] Sync triggered on connectivity restore via `NWPathMonitor`
- [ ] Background sync scheduled with `BGTaskScheduler`
- [ ] Conflict resolution strategy chosen and documented
- [ ] Pending changes visible in UI when offline
- [ ] Push before pull in full sync (avoids overwriting local unsent changes)
