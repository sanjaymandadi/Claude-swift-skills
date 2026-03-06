---
name: swift-error-handling
description: >
  Structured error handling for Swift 6 / iOS 18+ apps: defining domain error types,
  user-facing error presentation in SwiftUI (alerts, inline banners, error states),
  distinguishing recoverable from fatal errors, retry patterns, error propagation in
  async/await, and logging without leaking sensitive data. ALWAYS consult this skill
  when the user asks about error handling, showing errors to users, error types, retry
  logic, error states in UI, error propagation, or error logging. Triggers on: "handle
  errors", "show error", "error message", "error state", "error alert", "retry", "recoverable
  error", "error type", "domain error", "LocalizedError", "error banner", "empty state",
  "failure state", or "error logging".
---

# Error Handling (Swift 6 / iOS 18+)

Good error handling has two goals: give users enough information to take action, and give
developers enough information to fix problems. These require different representations of the
same underlying error.

The key principle: **errors have two audiences**. The user sees a short, actionable message.
The developer sees the full technical context. Never conflate them.

---

## Clarifying Questions

1. Where do errors originate? (network, SwiftData, business logic, third-party SDKs?)
2. How should errors surface? (alert, inline banner, full-screen error state, toast?)
3. Is retry possible, and if so, is it automatic or user-initiated?
4. Do you have a crash/error reporting service? (Sentry, Firebase Crashlytics, etc.)

---

## 1. Define Domain Error Types

Each module owns its own error type. Don't use a single app-wide error enum — it becomes a
kitchen sink that's hard to maintain and adds unnecessary coupling between layers.

```swift
// Networking layer
enum NetworkError: LocalizedError {
    case unauthorized           // 401 — session expired
    case notFound               // 404
    case serverError(Int)       // 5xx
    case decodingError(Error)
    case offline                // NWPathMonitor says no connectivity
    case timeout

    var errorDescription: String? {
        switch self {
        case .unauthorized:  return "Your session has expired. Please sign in again."
        case .notFound:      return "The requested content was not found."
        case .serverError:   return "Our servers are having trouble. Please try again."
        case .offline:       return "No internet connection."
        case .timeout:       return "The request timed out. Please try again."
        case .decodingError: return "Received unexpected data from the server."
        }
    }

    // Separate developer-facing context from user-facing message
    var technicalDescription: String {
        switch self {
        case .serverError(let code):   return "HTTP \(code)"
        case .decodingError(let e):    return "Decoding: \(e)"
        default:                       return String(describing: self)
        }
    }
}

// Business logic layer
enum OrderError: LocalizedError {
    case insufficientInventory(itemName: String, available: Int)
    case paymentDeclined(reason: String?)
    case orderAlreadyCancelled

    var errorDescription: String? {
        switch self {
        case .insufficientInventory(let name, let qty):
            return qty == 0 ? "\(name) is out of stock." : "Only \(qty) of \(name) remaining."
        case .paymentDeclined(let reason):
            return reason ?? "Payment was declined. Please check your payment method."
        case .orderAlreadyCancelled:
            return "This order has already been cancelled."
        }
    }

    // Is retrying the same action likely to help?
    var isRetryable: Bool {
        switch self {
        case .paymentDeclined: return true  // User can update payment method and retry
        case .insufficientInventory, .orderAlreadyCancelled: return false
        }
    }
}
```

**Why `LocalizedError`?** SwiftUI's `.alert(isPresented:error:)` uses `localizedDescription`,
which reads from `LocalizedError.errorDescription` when available. Conforming to `LocalizedError`
means your error types plug into SwiftUI alerts with no extra glue.

---

## 2. Classify Errors Before Surfacing

Not every error needs user attention. Classify before deciding what to show:

```swift
enum ErrorSeverity {
    case silent      // Log only — user action was non-critical, failure is non-blocking
    case recoverable // Show with retry option (network timeout, server error)
    case actionable  // Show with a specific action (sign in again, update payment)
    case fatal       // Show full-screen, user cannot continue (data corruption, forced upgrade)
}

extension Error {
    var severity: ErrorSeverity {
        switch self {
        case let e as NetworkError:
            switch e {
            case .unauthorized:           return .actionable
            case .offline, .timeout, .serverError: return .recoverable
            case .notFound, .decodingError: return .silent  // Log; show empty state instead
            }
        case let e as OrderError:
            return e.isRetryable ? .recoverable : .actionable
        default:
            return .recoverable
        }
    }
}
```

---

## 3. SwiftUI Error Presentation Patterns

### Alert (for blocking errors the user must acknowledge)

```swift
struct OrderView: View {
    @StateObject private var vm = OrderViewModel()

    var body: some View {
        OrderContent(vm: vm)
            .alert("Something went wrong",
                   isPresented: Binding(
                       get: { vm.alertError != nil },
                       set: { if !$0 { vm.alertError = nil } }
                   ),
                   presenting: vm.alertError) { error in
                // Offer retry only if the error is retryable
                if (error as? OrderError)?.isRetryable == true {
                    Button("Try Again") { Task { await vm.retry() } }
                }
                Button("OK", role: .cancel) { vm.alertError = nil }
            } message: { error in
                Text(error.localizedDescription)
            }
    }
}
```

### Inline error banner (non-blocking, dismissible)

```swift
struct ErrorBanner: View {
    let error: Error
    let onDismiss: () -> Void
    let onRetry: (() -> Void)?

    var body: some View {
        HStack(spacing: 12) {
            Image(systemName: "exclamationmark.triangle.fill")
                .foregroundStyle(.yellow)
            Text(error.localizedDescription)
                .font(.subheadline)
            Spacer()
            if let retry = onRetry {
                Button("Retry", action: retry)
                    .buttonStyle(.bordered)
            }
            Button(action: onDismiss) {
                Image(systemName: "xmark")
            }
        }
        .padding()
        .background(.regularMaterial, in: RoundedRectangle(cornerRadius: 12))
        .padding(.horizontal)
    }
}
```

### Full-screen error state (when content cannot be shown at all)

```swift
struct ErrorStateView: View {
    let error: Error
    let retry: (() async -> Void)?

    var body: some View {
        ContentUnavailableView {
            Label("Something went wrong", systemImage: "exclamationmark.circle")
        } description: {
            Text(error.localizedDescription)
        } actions: {
            if let retry {
                Button("Try Again") {
                    Task { await retry() }
                }
                .buttonStyle(.borderedProminent)
            }
        }
    }
}
```

---

## 4. ViewModel Error State Pattern

ViewModels should hold error state as a dedicated property, not mixed into other state:

```swift
@MainActor
final class OrderViewModel: ObservableObject {
    enum LoadState {
        case idle
        case loading
        case loaded([Order])
        case failed(Error)
    }

    @Published private(set) var loadState: LoadState = .idle
    @Published var alertError: Error?      // For blocking alerts
    @Published var bannerError: Error?     // For non-blocking banners

    private let apiClient: APIClient

    func loadOrders() async {
        loadState = .loading
        do {
            let orders = try await apiClient.send(.listOrders())
            loadState = .loaded(orders)
        } catch {
            switch error.severity {
            case .recoverable:
                loadState = .failed(error)  // Show retry in content area
            case .actionable, .fatal:
                alertError = error          // Show alert
                loadState = .idle
            case .silent:
                loadState = .loaded([])     // Show empty state, log error
                AppLogger.error(error)
            }
        }
    }

    func retry() async {
        await loadOrders()
    }
}
```

The view observes `loadState` and renders accordingly:

```swift
var body: some View {
    switch vm.loadState {
    case .idle:          Color.clear
    case .loading:       ProgressView()
    case .loaded(let orders): OrderList(orders: orders)
    case .failed(let error):
        ErrorStateView(error: error, retry: { await vm.retry() })
    }
}
```

---

## 5. Retry with Backoff

For transient errors (network, server 5xx), retry automatically with exponential backoff before
surfacing to the user:

```swift
func withRetry<T>(
    maxAttempts: Int = 3,
    operation: () async throws -> T
) async throws -> T {
    var lastError: Error?
    for attempt in 0..<maxAttempts {
        do {
            return try try await operation()
        } catch let error as NetworkError {
            // Only retry transient errors
            guard case .serverError = error else { throw error }
            lastError = error
            if attempt < maxAttempts - 1 {
                try await Task.sleep(for: .seconds(pow(2.0, Double(attempt))))  // 1s, 2s, 4s
            }
        }
    }
    throw lastError!
}

// Usage:
let orders = try await withRetry { try await apiClient.send(.listOrders()) }
```

---

## 6. Error Propagation in Async Contexts

Don't swallow errors with `try?` unless you've consciously decided failure is acceptable:

```swift
// BAD — hides errors completely
let orders = try? await apiClient.send(.listOrders())

// BETTER — only swallow specific expected failures
let orders: [Order]
do {
    orders = try await apiClient.send(.listOrders())
} catch NetworkError.notFound {
    orders = []  // Expected — new user has no orders
} catch {
    throw error  // Unexpected — propagate up
}

// For Tasks that run fire-and-forget, capture errors explicitly
Task {
    do {
        try await syncEngine.push()
    } catch {
        await MainActor.run { vm.bannerError = error }
    }
}
```

---

## 7. Error Logging

Log the full technical context for developers; never log PII or tokens:

```swift
import OSLog

enum AppLogger {
    private static let networking = Logger(subsystem: Bundle.main.bundleIdentifier!,
                                           category: "networking")
    private static let business   = Logger(subsystem: Bundle.main.bundleIdentifier!,
                                           category: "business")

    static func error(_ error: Error, file: String = #file, line: Int = #line) {
        let location = "\(URL(fileURLWithPath: file).lastPathComponent):\(line)"
        switch error {
        case let e as NetworkError:
            networking.error("[\(location)] \(e.technicalDescription)")
        default:
            business.error("[\(location)] \(String(describing: error))")
        }
        // Also send to Crashlytics/Sentry in production:
        // Crashlytics.crashlytics().record(error: error)
    }
}

// What NOT to log:
// - error.localizedDescription for NetworkError.unauthorized (may contain token fragments)
// - User emails, IDs, or any request body content
// - Full stack traces in user-visible UI
```

OSLog output is visible in Xcode's console and Console.app. In production, errors appear in
Xcode Organizer's crash reports automatically.

---

## Checklist

- [ ] Each module has its own `LocalizedError` type — no single god-enum
- [ ] `errorDescription` is user-readable — no Swift type names or HTTP status codes
- [ ] Technical details logged separately from user-facing message
- [ ] Errors classified by severity before deciding how to surface
- [ ] Retry offered for transient errors (network timeout, 5xx) — not for 4xx or business errors
- [ ] `try?` used only for genuinely ignorable failures, not to suppress noise
- [ ] Fire-and-forget `Task { }` blocks have `catch` — errors don't silently vanish
- [ ] No PII logged — user IDs, emails, tokens must never appear in logs
- [ ] SwiftUI error surfaces use `localizedDescription` — not `String(describing:)`
