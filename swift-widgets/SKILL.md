---
name: swift-widgets
description: >
  WidgetKit and App Intents for Swift 6 / iOS 18+ apps: creating widget extensions, defining
  timelines, static and dynamic configuration, interactive widgets with App Intents, widget
  deep links, live activities, and sharing data between app and widget via App Groups. ALWAYS
  consult this skill when the user asks about widgets, WidgetKit, App Intents for widgets,
  interactive widgets, timelines, widget configuration, widget deep links, Lock Screen widgets,
  Home Screen widgets, or Live Activities. Triggers on: "add a widget", "create a WidgetKit
  extension", "widget timeline", "interactive widget button", "widget configuration", "App
  Intents", "Lock Screen widget", "Live Activity", "widget App Group", or "widget deep link".
---

# WidgetKit & App Intents (Swift 6 / iOS 18+)

Widgets run as separate processes. They can't make network calls on demand — they work from a
precomputed **timeline** of snapshots. App Intents power both widget configuration and
interactive buttons (iOS 17+). This skill covers the full widget lifecycle.

---

## Clarifying Questions

1. What data should the widget show? Static, user-configurable, or personalized?
2. Does the widget need interactive buttons (iOS 17+)?
3. Home Screen only, or also Lock Screen (iOS 16+) and Standby?
4. Does the app need to push timeline updates reactively (e.g., on new data)?

---

## 1. Add the Widget Extension Target

File → New → Target → Widget Extension. Check "Include Configuration App Intent" for
configurable widgets. Xcode creates:
- `MyWidget.swift` — main entry point
- `AppIntent.swift` — configuration intent (if selected)

The extension has its own **bundle ID** and **entitlements** — it's a separate process.

---

## 2. Widget Anatomy

```swift
import WidgetKit
import SwiftUI

// 1. Entry: the data snapshot for one point in time
struct OrderEntry: TimelineEntry {
    let date: Date
    let latestOrder: Order?
    let isPlaceholder: Bool
}

// 2. Provider: generates the timeline
struct OrderProvider: TimelineProvider {
    func placeholder(in context: Context) -> OrderEntry {
        OrderEntry(date: .now, latestOrder: .preview, isPlaceholder: true)
    }

    func getSnapshot(in context: Context, completion: @escaping (OrderEntry) -> Void) {
        // Called for widget gallery previews — return quickly
        completion(OrderEntry(date: .now, latestOrder: .preview, isPlaceholder: false))
    }

    func getTimeline(in context: Context, completion: @escaping (Timeline<OrderEntry>) -> Void) {
        Task {
            // Load from App Group shared store (not a live network call)
            let order = SharedDataStore.latestOrder
            let entry = OrderEntry(date: .now, latestOrder: order, isPlaceholder: false)

            // Refresh in 15 minutes
            let nextUpdate = Calendar.current.date(byAdding: .minute, value: 15, to: .now)!
            let timeline = Timeline(entries: [entry], policy: .after(nextUpdate))
            completion(timeline)
        }
    }
}

// 3. View: the SwiftUI body for each size
struct OrderWidgetView: View {
    let entry: OrderEntry
    @Environment(\.widgetFamily) var family

    var body: some View {
        if let order = entry.latestOrder {
            switch family {
            case .systemSmall:
                SmallOrderView(order: order)
            case .systemMedium:
                MediumOrderView(order: order)
            default:
                MediumOrderView(order: order)
            }
        } else {
            ContentUnavailableView("No Orders", systemImage: "bag")
        }
    }
}

// 4. Widget declaration
@main
struct OrderWidget: Widget {
    let kind = "OrderWidget"

    var body: some WidgetConfiguration {
        StaticConfiguration(kind: kind, provider: OrderProvider()) { entry in
            OrderWidgetView(entry: entry)
                .containerBackground(.fill.tertiary, for: .widget)
        }
        .configurationDisplayName("Latest Order")
        .description("Track your most recent order status.")
        .supportedFamilies([.systemSmall, .systemMedium, .accessoryCircular, .accessoryRectangular])
    }
}
```

---

## 3. Sharing Data Between App and Widget (App Groups)

The widget is a separate process and **cannot** read the main app's UserDefaults or files.
Use an **App Group** container.

**Xcode:** Signing & Capabilities → App Groups → add `group.com.example.myapp` to **both** the
main app target and the widget extension target.

```swift
// Shared data store — use from both app and widget
struct SharedDataStore {
    private static let suiteName = "group.com.example.myapp"
    private static let defaults = UserDefaults(suiteName: suiteName)!

    static var latestOrder: Order? {
        get {
            guard let data = defaults.data(forKey: "latestOrder") else { return nil }
            return try? JSONDecoder().decode(Order.self, from: data)
        }
        set {
            defaults.set(try? JSONEncoder().encode(newValue), forKey: "latestOrder")
        }
    }
}

// In the main app, after updating orders:
SharedDataStore.latestOrder = updatedOrder
WidgetCenter.shared.reloadTimelines(ofKind: "OrderWidget")
```

Call `WidgetCenter.shared.reloadTimelines(ofKind:)` whenever data changes in the app — this
tells WidgetKit to regenerate the timeline immediately.

---

## 4. Configurable Widgets (App Intents)

Allow users to pick which data to show (e.g., which account, which city for weather).

```swift
import AppIntents

// The user-selectable option
struct OrderFilterIntent: WidgetConfigurationIntent {
    static let title: LocalizedStringResource = "Filter Orders"
    static let description = IntentDescription("Choose which orders to show.")

    @Parameter(title: "Status", default: .all)
    var status: OrderStatus

    @Parameter(title: "Show quantity")
    var showQuantity: Bool
}

enum OrderStatus: String, AppEnum {
    case all, pending, shipped, delivered

    static let typeDisplayRepresentation = TypeDisplayRepresentation(name: "Order Status")
    static let caseDisplayRepresentations: [Self: DisplayRepresentation] = [
        .all: "All Orders",
        .pending: "Pending",
        .shipped: "Shipped",
        .delivered: "Delivered"
    ]
}

// Use AppIntentConfiguration instead of StaticConfiguration
struct OrderWidget: Widget {
    var body: some WidgetConfiguration {
        AppIntentConfiguration(
            kind: "OrderWidget",
            intent: OrderFilterIntent.self,
            provider: ConfigurableOrderProvider()
        ) { entry in
            OrderWidgetView(entry: entry)
                .containerBackground(.fill.tertiary, for: .widget)
        }
    }
}

// Provider with intent access
struct ConfigurableOrderProvider: AppIntentTimelineProvider {
    func getTimeline(for configuration: OrderFilterIntent,
                     in context: Context,
                     completion: @escaping (Timeline<OrderEntry>) -> Void) {
        let orders = SharedDataStore.orders(filter: configuration.status)
        let entry = OrderEntry(date: .now, orders: orders, showQuantity: configuration.showQuantity)
        completion(Timeline(entries: [entry], policy: .after(.now.addingTimeInterval(900))))
    }

    func placeholder(in context: Context) -> OrderEntry { .preview }
    func snapshot(for configuration: OrderFilterIntent, in context: Context) async -> OrderEntry { .preview }
}
```

---

## 5. Interactive Widgets (iOS 17+)

Add buttons and toggles that run App Intents directly from the widget — no app launch required.

```swift
// Define the action
struct MarkOrderReadyIntent: AppIntent {
    static let title: LocalizedStringResource = "Mark Order Ready"

    @Parameter(title: "Order ID")
    var orderID: String

    func perform() async throws -> some IntentResult {
        // This runs in the widget extension process — use App Group to communicate
        SharedDataStore.markReady(orderID: orderID)
        // Trigger a timeline refresh so the widget updates
        return .result()
    }
}

// In the widget view:
struct OrderRowView: View {
    let order: Order
    var body: some View {
        HStack {
            Text(order.name)
            Spacer()
            Button(intent: MarkOrderReadyIntent(orderID: order.id)) {
                Image(systemName: "checkmark.circle")
            }
            .tint(.green)
        }
    }
}
```

Constraints on interactive widgets:
- Only `Button` and `Toggle` with App Intents work (no gestures, no navigation)
- The intent runs in the widget extension process, not the main app
- Keep the intent fast (< 30 seconds)

---

## 6. Deep Links from Widgets

```swift
// Whole widget taps one link:
OrderWidgetView(entry: entry)
    .widgetURL(URL(string: "https://yourdomain.com/orders/\(entry.latestOrder?.id ?? "")")!)

// Per-row links in medium/large widgets:
Link(destination: URL(string: "https://yourdomain.com/orders/\(order.id)")!) {
    OrderRowView(order: order)
}
```

The main app's `.onOpenURL` or `scene(_:openURLContexts:)` receives the URL.

---

## 7. Timeline Reload Policies

| Policy | When to use |
|---|---|
| `.atEnd` | Reload when all entries are consumed (low-frequency data) |
| `.after(date)` | Reload at a specific future time |
| `.never` | Only reload when the app calls `WidgetCenter.reloadTimelines` |

Use `.never` + explicit `reloadTimelines` calls for real-time data (chat, live sports scores) —
this gives you precise control over refresh timing without unnecessary background wakeups.

---

## 8. Lock Screen and Standby Widgets (accessory families)

```swift
.supportedFamilies([
    .systemSmall,
    .systemMedium,
    .systemLarge,
    .accessoryCircular,      // Lock Screen / Watch complication style
    .accessoryRectangular,   // Lock Screen wide
    .accessoryInline,        // Lock Screen single line of text
])

// Check family in view and render appropriate content:
@Environment(\.widgetFamily) var family
// accessory widgets render in monochrome by default — use .widgetAccentable()
// to tint elements with the user's chosen accent color
Text(order.status)
    .widgetAccentable()
```

---

## Checklist

- [ ] App Group shared container used for all app ↔ widget data exchange
- [ ] `WidgetCenter.shared.reloadTimelines` called in app whenever data changes
- [ ] `placeholder` returns instantly with static preview data
- [ ] `.containerBackground` set (required iOS 17+)
- [ ] `supportedFamilies` declared; view adapts per `@Environment(\.widgetFamily)`
- [ ] Interactive widget intents are fast and write results to App Group
- [ ] Deep links use `widgetURL` or `Link` (not gestures)
- [ ] Tested in real widget preview and on device (not just canvas preview)
