---
name: swift-push-notifications
description: >
  APNs push notifications for Swift 6 / iOS 18+ apps: remote and local notifications, rich
  notifications with media attachments, notification content extensions, notification service
  extensions, deep link handling from notification taps, background fetch triggered by silent
  pushes, and notification permissions. ALWAYS consult this skill when the user asks about push
  notifications, APNs, local notifications, UNUserNotificationCenter, notification extensions,
  rich notifications, silent push, background push, or notification deep links. Triggers on:
  "add push notifications", "send local notification", "handle notification tap", "rich
  notification with image", "notification service extension", "silent push background fetch",
  "APNs token", "register for push", or "notification permission".
---

# Push Notifications (Swift 6 / iOS 18+)

This skill covers the full push notification stack: requesting permission, registering with APNs,
handling foreground/background delivery, rich notifications, and navigating to the right screen
when a user taps a notification.

---

## Clarifying Questions

1. Remote (APNs) or local notifications — or both?
2. Do you need rich notifications (image/video/audio)?
3. Do you need silent/background push for data sync?
4. What deep link behavior should tapping a notification trigger?

---

## 1. Permissions and Registration

Request permission early, but after a user action that makes the reason obvious (not on cold
launch). iOS 18+ users must opt in; don't assume the answer is yes.

```swift
import UserNotifications

final class NotificationService {
    static let shared = NotificationService()

    func requestPermission() async -> Bool {
        let center = UNUserNotificationCenter.current()
        let settings = await center.notificationSettings()

        switch settings.authorizationStatus {
        case .notDetermined:
            return (try? await center.requestAuthorization(
                options: [.alert, .badge, .sound]
            )) ?? false
        case .authorized, .provisional, .ephemeral:
            return true
        case .denied:
            return false
        @unknown default:
            return false
        }
    }

    @MainActor
    func registerForRemotePush() {
        UIApplication.shared.registerForRemoteNotifications()
    }
}
```

**App entry point:**
```swift
@main
struct MyApp: App {
    @UIApplicationDelegateAdaptor(AppDelegate.self) var appDelegate
    var body: some Scene { WindowGroup { ContentView() } }
}

class AppDelegate: NSObject, UIApplicationDelegate {
    func application(
        _ application: UIApplication,
        didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data
    ) {
        // Convert to hex string and send to your server
        let token = deviceToken.map { String(format: "%02hhx", $0) }.joined()
        Task { await PushTokenRepository.shared.upload(token: token) }
    }

    func application(
        _ application: UIApplication,
        didFailToRegisterForRemoteNotificationsWithError error: Error
    ) {
        print("APNs registration failed: \(error)")
    }
}
```

---

## 2. Handling Incoming Notifications

Implement `UNUserNotificationCenterDelegate` to control foreground presentation and handle taps.

```swift
extension AppDelegate: UNUserNotificationCenterDelegate {
    func application(_ application: UIApplication,
                     didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        UNUserNotificationCenter.current().delegate = self
        return true
    }

    // Show notification banner even when app is foregrounded
    func userNotificationCenter(
        _ center: UNUserNotificationCenter,
        willPresent notification: UNNotification
    ) async -> UNNotificationPresentationOptions {
        return [.banner, .sound, .badge]
    }

    // User tapped a notification
    func userNotificationCenter(
        _ center: UNUserNotificationCenter,
        didReceive response: UNNotificationResponse
    ) async {
        let userInfo = response.notification.request.content.userInfo
        await DeepLinkRouter.shared.handle(notificationPayload: userInfo)
    }
}
```

---

## 3. Local Notifications

Local notifications are useful for reminders, timers, and scheduled alerts — no server needed.

```swift
func scheduleReminder(title: String, body: String, date: Date) async throws {
    let content = UNMutableNotificationContent()
    content.title = title
    content.body = body
    content.sound = .default
    // Custom data for deep linking
    content.userInfo = ["screen": "reminder", "id": "123"]

    let components = Calendar.current.dateComponents([.year, .month, .day, .hour, .minute],
                                                      from: date)
    let trigger = UNCalendarNotificationTrigger(dateMatching: components, repeats: false)

    let request = UNNotificationRequest(
        identifier: UUID().uuidString,
        content: content,
        trigger: trigger
    )
    try await UNUserNotificationCenter.current().add(request)
}
```

---

## 4. Silent Push (Background Data Sync)

Silent pushes wake your app in the background to fetch data. The payload must have
`content-available: 1` and no `alert`. Enable **Background Modes → Remote notifications** in
Xcode capabilities.

```swift
// AppDelegate:
func application(
    _ application: UIApplication,
    didReceiveRemoteNotification userInfo: [AnyHashable: Any]
) async -> UIBackgroundFetchResult {
    guard let type = userInfo["type"] as? String else { return .noData }
    do {
        try await DataSyncService.shared.sync(type: type)
        return .newData
    } catch {
        return .failed
    }
}
```

**Payload from server:**
```json
{
    "aps": {
        "content-available": 1
    },
    "type": "messages"
}
```

iOS throttles background wakeups — don't rely on silent push for time-critical delivery.

---

## 5. Rich Notifications (Image / Video / Audio)

Rich notifications require a **Notification Service Extension** to download and attach media
before the notification is displayed.

### Add the extension

In Xcode: File → New → Target → Notification Service Extension. Name it `NotificationServiceExtension`.

```swift
// NotificationService.swift (inside the extension target)
class NotificationService: UNNotificationServiceExtension {
    var contentHandler: ((UNNotificationContent) -> Void)?
    var bestAttemptContent: UNMutableNotificationContent?

    override func didReceive(
        _ request: UNNotificationRequest,
        withContentHandler contentHandler: @escaping (UNNotificationContent) -> Void
    ) {
        self.contentHandler = contentHandler
        bestAttemptContent = (request.content.mutableCopy() as? UNMutableNotificationContent)

        guard let content = bestAttemptContent,
              let urlString = content.userInfo["media-url"] as? String,
              let url = URL(string: urlString) else {
            contentHandler(request.content)
            return
        }

        Task {
            do {
                let attachment = try await downloadAttachment(from: url)
                content.attachments = [attachment]
            } catch {
                // Fall through and deliver without attachment
            }
            contentHandler(content)
        }
    }

    private func downloadAttachment(from url: URL) async throws -> UNNotificationAttachment {
        let (localURL, _) = try await URLSession.shared.download(from: url)
        // Move to a location the extension can access
        let tmpURL = URL(fileURLWithPath: NSTemporaryDirectory())
            .appendingPathComponent(url.lastPathComponent)
        try FileManager.default.moveItem(at: localURL, to: tmpURL)
        return try UNNotificationAttachment(identifier: UUID().uuidString, url: tmpURL)
    }

    override func serviceExtensionTimeWillExpire() {
        // Called when time runs out — deliver best attempt
        if let contentHandler, let bestAttemptContent {
            contentHandler(bestAttemptContent)
        }
    }
}
```

**Payload from server:**
```json
{
    "aps": {
        "alert": { "title": "New photo", "body": "Alice shared a photo" },
        "mutable-content": 1
    },
    "media-url": "https://example.com/photo.jpg"
}
```

---

## 6. Notification Content Extension (Custom UI)

A Notification Content Extension renders a custom SwiftUI/UIKit view in the expanded
notification — useful for interactive previews (e.g., map, image gallery).

Add target: File → New → Target → Notification Content Extension.

```swift
// NotificationViewController.swift
import UserNotificationsUI

class NotificationViewController: UIViewController, UNNotificationContentExtension {
    @IBOutlet weak var imageView: UIImageView!

    func didReceive(_ notification: UNNotification) {
        guard let attachment = notification.request.content.attachments.first else { return }
        if attachment.url.startAccessingSecurityScopedResource() {
            imageView.image = UIImage(contentsOfFile: attachment.url.path)
            attachment.url.stopAccessingSecurityScopedResource()
        }
    }
}
```

In the extension's `Info.plist`, set `UNNotificationExtensionCategory` to match the category
string in your notification payload.

---

## 7. Deep Linking from Notification Taps

Route the user to the correct screen based on notification payload. Use a centralized router
that your `UNUserNotificationCenterDelegate` calls.

```swift
@MainActor
final class DeepLinkRouter {
    static let shared = DeepLinkRouter()

    // Published so SwiftUI NavigationStack can react
    @Published var pendingDestination: AppDestination?

    func handle(notificationPayload userInfo: [AnyHashable: Any]) async {
        guard let screen = userInfo["screen"] as? String else { return }
        switch screen {
        case "order":
            if let id = userInfo["order_id"] as? String {
                pendingDestination = .orderDetail(id: id)
            }
        case "chat":
            pendingDestination = .chat
        default:
            break
        }
    }
}

enum AppDestination: Hashable {
    case orderDetail(id: String)
    case chat
}
```

---

## APNs Payload Reference

```json
{
    "aps": {
        "alert": {
            "title": "Order shipped",
            "subtitle": "Your package is on its way",
            "body": "Estimated delivery: tomorrow"
        },
        "badge": 1,
        "sound": "default",
        "content-available": 1,   // Silent push
        "mutable-content": 1,     // Service extension
        "category": "ORDER_UPDATE",
        "thread-id": "orders"     // Groups notifications in Notification Center
    },
    "order_id": "abc123",
    "screen": "order"
}
```

---

## Checklist

- [ ] `NSUserNotificationUsageDescription` removed (not needed — replace with UNUserNotificationCenter)
- [ ] Push capability enabled in Xcode (Signing & Capabilities → Push Notifications)
- [ ] Background Modes → Remote notifications enabled (for silent push)
- [ ] `UNUserNotificationCenterDelegate` set before app finishes launching
- [ ] Device token forwarded to your server on every launch (token can rotate)
- [ ] Notification taps route to the correct screen
- [ ] Service extension handles `serviceExtensionTimeWillExpire` gracefully
- [ ] `mutable-content: 1` in payload when using service extension
