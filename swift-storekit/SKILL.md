---
name: swift-storekit
description: >
  In-app purchases and subscriptions using StoreKit 2 for Swift 6 / iOS 18+ apps: product
  fetching, purchase flow, subscription management, entitlement verification, transaction
  observer, receipt-less server-side validation with App Store Server API, and handling edge
  cases like refunds, billing retry, and family sharing. ALWAYS consult this skill when the user
  asks about in-app purchases, subscriptions, StoreKit, consumables, non-consumables, auto-renewable
  subscriptions, free trials, promotional offers, entitlements, or App Store Server Notifications.
  Triggers on: "add in-app purchases", "implement subscriptions", "StoreKit 2", "verify purchase",
  "check entitlement", "handle refund", "restore purchases", "promotional offer", "introductory
  price", or "subscription status".
---

# StoreKit 2 / In-App Purchases (Swift 6 / iOS 18+)

StoreKit 2 (iOS 15+) replaces the old receipt-based system with a modern `async/await` API and
signed JWS transactions. This skill covers the full purchase lifecycle with StoreKit 2.

---

## Clarifying Questions

1. What product types? (consumable, non-consumable, auto-renewable subscription)
2. Do you need server-side validation (App Store Server API)?
3. Do you need App Store Server Notifications for server-driven entitlement updates?
4. Is family sharing needed?

---

## 1. Configure Products in App Store Connect

Before writing code, create products in App Store Connect → In-App Purchases. You'll need:
- **Product ID**: reverse-DNS string (e.g., `com.example.app.premium_monthly`)
- **Type**: Consumable / Non-consumable / Auto-renewable subscription
- **Pricing and localized display name / description**

For local testing, create a `Products.storekit` configuration file (Xcode → File → New → StoreKit
Configuration File) and select it in your scheme's Options tab.

---

## 2. Fetch Products

```swift
import StoreKit

@MainActor
final class StoreViewModel: ObservableObject {
    @Published private(set) var products: [Product] = []
    @Published private(set) var purchasedProductIDs: Set<String> = []

    private let productIDs: [String] = [
        "com.example.app.premium_monthly",
        "com.example.app.premium_annual",
        "com.example.app.coins_100"
    ]

    func loadProducts() async {
        do {
            products = try await Product.products(for: productIDs)
            // Sort subscriptions by price for display
            products.sort { $0.price < $1.price }
        } catch {
            print("Failed to load products: \(error)")
        }
    }
}
```

---

## 3. Purchase Flow

```swift
extension StoreViewModel {
    func purchase(_ product: Product) async throws -> Transaction? {
        let result = try await product.purchase()

        switch result {
        case .success(let verification):
            // Verify the transaction signature
            let transaction = try checkVerified(verification)
            // Update local entitlements
            await updateEntitlements()
            // IMPORTANT: always finish transactions
            await transaction.finish()
            return transaction

        case .userCancelled:
            return nil

        case .pending:
            // Ask Mum / parental approval flow — show "waiting" UI
            return nil

        @unknown default:
            return nil
        }
    }

    private func checkVerified<T>(_ result: VerificationResult<T>) throws -> T {
        switch result {
        case .verified(let value):
            return value
        case .unverified(_, let error):
            // The transaction signature is invalid — don't grant entitlement
            throw StoreError.failedVerification(error)
        }
    }
}

enum StoreError: Error {
    case failedVerification(Error)
}
```

**Important:** Always call `transaction.finish()` once you've processed and stored the entitlement.
Unfinished transactions are re-delivered to your `Transaction.updates` listener.

---

## 4. Transaction Listener (Required)

You must listen for transactions at app launch — StoreKit delivers pending/interrupted
transactions through this listener, including:
- Purchases completed on another device
- Subscription renewals
- Refunds / revocations
- Ask-to-buy approvals

```swift
@main
struct MyApp: App {
    @StateObject private var store = StoreViewModel()

    var body: some Scene {
        WindowGroup {
            ContentView()
                .environmentObject(store)
                .task {
                    await store.listenForTransactions()
                    await store.loadProducts()
                    await store.updateEntitlements()
                }
        }
    }
}

extension StoreViewModel {
    func listenForTransactions() async {
        for await result in Transaction.updates {
            do {
                let transaction = try checkVerified(result)
                await updateEntitlements()
                await transaction.finish()
            } catch {
                print("Transaction verification failed: \(error)")
            }
        }
    }
}
```

---

## 5. Checking Entitlements

Never trust local state alone — always recheck `Transaction.currentEntitlements` on launch and
after purchases. This handles subscription lapses, refunds, and cross-device purchases.

```swift
extension StoreViewModel {
    func updateEntitlements() async {
        var newEntitlements: Set<String> = []

        for await result in Transaction.currentEntitlements {
            do {
                let transaction = try checkVerified(result)

                // Only grant if not revoked
                if transaction.revocationDate == nil {
                    newEntitlements.insert(transaction.productID)
                }
            } catch {
                print("Entitlement verification failed: \(error)")
            }
        }

        purchasedProductIDs = newEntitlements
    }

    var hasPremium: Bool {
        purchasedProductIDs.contains("com.example.app.premium_monthly") ||
        purchasedProductIDs.contains("com.example.app.premium_annual")
    }
}
```

---

## 6. Subscription Status and Renewal Info

For subscriptions, check `Product.SubscriptionInfo.Status` to surface detailed state to the user:

```swift
func subscriptionStatus(for product: Product) async -> String {
    guard let subscription = product.subscription else { return "Not a subscription" }

    let statuses = try? await subscription.status
    guard let status = statuses?.first else { return "Not subscribed" }

    switch status.state {
    case .subscribed:
        return "Active"
    case .expired:
        let info = try? status.renewalInfo.payloadValue
        return "Expired — \(info?.expirationReason?.localizedDescription ?? "unknown reason")"
    case .inBillingRetryPeriod:
        return "Payment issue — please update payment method"
    case .inGracePeriod:
        return "Grace period — service continues briefly"
    case .revoked:
        return "Revoked"
    @unknown default:
        return "Unknown"
    }
}
```

---

## 7. Restore Purchases

With StoreKit 2, restoring purchases re-populates `Transaction.currentEntitlements`.
No explicit "restore" button is required for auto-renewable subscriptions (App Review guideline
3.1.1 requires one for non-consumables and non-renewing subscriptions).

```swift
func restorePurchases() async {
    do {
        try await AppStore.sync()  // Forces a refresh from the App Store
        await updateEntitlements()
    } catch {
        print("Restore failed: \(error)")
    }
}
```

---

## 8. Introductory and Promotional Offers

```swift
func isEligibleForIntroductoryOffer(product: Product) async -> Bool {
    return await product.subscription?.isEligibleForIntroOffer ?? false
}

// Display introductory offer in UI
if let intro = product.subscription?.introductoryOffer {
    switch intro.paymentMode {
    case .freeTrial:
        Text("Free for \(intro.period.localizedDescription)")
    case .payAsYouGo:
        Text("\(intro.price) for \(intro.period.localizedDescription)")
    case .payUpFront:
        Text("\(intro.price) upfront then \(product.displayPrice)/month")
    @unknown default:
        break
    }
}
```

---

## 9. Server-Side Validation (App Store Server API)

For high-value apps, validate transactions server-side using the App Store Server API — this
gives you a source of truth independent of the client.

**Flow:**
1. Client sends `transaction.id` (or `appAccountToken` you set at purchase time) to your server
2. Server calls `GET https://api.storekit.itunes.apple.com/inApps/v1/transactions/{transactionId}`
   with a signed JWT (using your App Store Connect API key)
3. Server grants entitlement based on the verified response

**Set `appAccountToken` at purchase time to link transactions to your users:**
```swift
let options: Set<Product.PurchaseOption> = [
    .appAccountToken(userUUID)  // UUID you generate for the user
]
let result = try await product.purchase(options: options)
```

---

## 10. App Store Server Notifications (Webhooks)

Configure a server URL in App Store Connect → App Information → App Store Server Notifications.
Apple sends signed JWS payloads for:
- `SUBSCRIBED`, `DID_RENEW`, `EXPIRED`, `REFUND`, `REVOKE`, etc.

This is the most reliable way to keep server-side entitlements current — client-driven updates
can be delayed or missed.

---

## StoreKit Testing

```swift
// In unit tests, use StoreKitTest framework
import StoreKitTest

class PurchaseTests: XCTestCase {
    var session: SKTestSession!

    override func setUp() async throws {
        session = try SKTestSession(configurationFileNamed: "Products")
        session.resetToDefaultState()
        session.disableDialogs = true  // No confirmation dialogs in tests
    }

    func test_purchase_grantsEntitlement() async throws {
        let store = StoreViewModel()
        await store.loadProducts()
        let product = try XCTUnwrap(store.products.first)

        try await store.purchase(product)
        await store.updateEntitlements()

        XCTAssertTrue(store.hasPremium)
    }
}
```

---

## Checklist

- [ ] `Transaction.updates` listener started at app launch (before any UI)
- [ ] `transaction.finish()` called after processing every transaction
- [ ] Entitlements checked via `Transaction.currentEntitlements`, not local cache alone
- [ ] `revocationDate` checked before granting entitlement
- [ ] Restore Purchases button present for non-consumables/non-renewing subscriptions
- [ ] Introductory offer eligibility checked before showing trial messaging
- [ ] `appAccountToken` set at purchase time for server-side user linking
- [ ] StoreKit configuration file added for local testing
- [ ] App Store Server Notifications webhook configured for subscription events
