---
name: swift-deep-linking
description: >
  Deep linking and universal links for Swift 6 / iOS 18+ apps: Universal Links (HTTPS-based,
  requires apple-app-site-association file), custom URL schemes, SwiftUI NavigationStack-based
  routing, scene restoration, handling links from notifications/widgets/Spotlight, and testing
  deep links. ALWAYS consult this skill when the user asks about deep links, universal links,
  URL schemes, app routing, opening the app to a specific screen, or handling links from
  notifications, widgets, or external apps. Triggers on: "add deep linking", "universal links",
  "URL scheme", "open app to specific screen", "handle link from notification", "app routing",
  "AASA file", "apple-app-site-association", "scene restoration", or "link from widget".
---

# Deep Linking & Universal Links (Swift 6 / iOS 18+)

Deep links let the OS open your app to a specific screen from Safari, other apps, notifications,
widgets, and Spotlight. There are two mechanisms: **Universal Links** (HTTPS URLs your domain
owns) and **Custom URL Schemes** (e.g., `myapp://`). Use Universal Links for anything
user-facing — they're more secure and fall back gracefully to the web if the app isn't installed.

---

## Clarifying Questions

1. Do you control a web domain? (Required for Universal Links)
2. What screens need to be deep-linkable?
3. Where should links come from? (notifications, widgets, Safari, other apps, Spotlight)
4. Is scene restoration needed (app was killed while on that screen, relaunched via link)?

---

## 1. Universal Links Setup

### apple-app-site-association (AASA) File

Host at `https://yourdomain.com/.well-known/apple-app-site-association` (no `.json` extension).
Apple CDN fetches it at install time.

```json
{
    "applinks": {
        "details": [
            {
                "appIDs": ["TEAMID.com.example.myapp"],
                "components": [
                    { "/": "/orders/*",     "comment": "Order detail pages" },
                    { "/": "/products/*",   "comment": "Product pages" },
                    { "/": "/invite/*",     "comment": "Invite links" },
                    { "/": "/reset-password", "comment": "Password reset" }
                ]
            }
        ]
    }
}
```

**Serve with:**
- `Content-Type: application/json`
- HTTPS (no redirects for the AASA URL itself)
- Publicly accessible (Apple's CDN fetches it, not your users)

### Xcode Capability

Signing & Capabilities → Associated Domains. Add:
```
applinks:yourdomain.com
```

For multiple domains, add one entry per domain.

---

## 2. Custom URL Scheme (Fallback / Internal Use)

In `Info.plist`:
```xml
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>myapp</string>
        </array>
        <key>CFBundleURLName</key>
        <string>com.example.myapp</string>
    </dict>
</array>
```

Custom URL schemes can be hijacked by malicious apps — never use them to transfer sensitive
data like auth tokens. Use Universal Links for security-sensitive flows.

---

## 3. Centralized Router

Define all linkable destinations in one place. This makes the routing logic testable and
keeps the SwiftUI navigation stack clean.

```swift
// All screens the app can navigate to from a link
enum AppDestination: Hashable {
    case orderDetail(id: String)
    case productDetail(id: String)
    case invite(code: String)
    case resetPassword(token: String)
    case chat
}

@MainActor
final class DeepLinkRouter: ObservableObject {
    static let shared = DeepLinkRouter()

    @Published var path = NavigationPath()  // Drive the NavigationStack

    func handle(url: URL) {
        guard let destination = destination(from: url) else { return }
        navigate(to: destination)
    }

    private func destination(from url: URL) -> AppDestination? {
        // Universal Links: https://yourdomain.com/orders/abc123
        if let host = url.host, host.hasSuffix("yourdomain.com") {
            return parseWebURL(url)
        }
        // Custom scheme: myapp://orders/abc123
        if url.scheme == "myapp" {
            return parseSchemeURL(url)
        }
        return nil
    }

    private func parseWebURL(_ url: URL) -> AppDestination? {
        let components = url.pathComponents.filter { $0 != "/" }
        guard let first = components.first else { return nil }
        switch first {
        case "orders":
            return components.dropFirst().first.map { .orderDetail(id: $0) }
        case "products":
            return components.dropFirst().first.map { .productDetail(id: $0) }
        case "invite":
            return components.dropFirst().first.map { .invite(code: $0) }
        case "reset-password":
            let token = URLComponents(url: url, resolvingAgainstBaseURL: false)?
                .queryItems?.first(where: { $0.name == "token" })?.value
            return token.map { .resetPassword(token: $0) }
        default:
            return nil
        }
    }

    private func parseSchemeURL(_ url: URL) -> AppDestination? {
        // myapp://chat → .chat
        guard url.host == "chat" else { return parseWebURL(url) }
        return .chat
    }

    func navigate(to destination: AppDestination) {
        path.append(destination)
    }
}
```

---

## 4. SwiftUI NavigationStack Integration

```swift
@main
struct MyApp: App {
    @StateObject private var router = DeepLinkRouter.shared

    var body: some Scene {
        WindowGroup {
            NavigationStack(path: $router.path) {
                HomeView()
                    .navigationDestination(for: AppDestination.self) { destination in
                        switch destination {
                        case .orderDetail(let id):
                            OrderDetailView(orderID: id)
                        case .productDetail(let id):
                            ProductDetailView(productID: id)
                        case .invite(let code):
                            InviteView(code: code)
                        case .resetPassword(let token):
                            ResetPasswordView(token: token)
                        case .chat:
                            ChatView()
                        }
                    }
            }
            // Universal Links
            .onOpenURL { url in
                router.handle(url: url)
            }
        }
    }
}
```

The `.onOpenURL` modifier handles both cold launches (app not running) and warm launches (app
already running). SwiftUI calls it after the view hierarchy is ready.

---

## 5. Handling Links from Notifications

Route from `UNUserNotificationCenterDelegate`:

```swift
extension AppDelegate: UNUserNotificationCenterDelegate {
    func userNotificationCenter(
        _ center: UNUserNotificationCenter,
        didReceive response: UNNotificationResponse
    ) async {
        let userInfo = response.notification.request.content.userInfo
        // Build a URL from the notification payload, then route it
        if let urlString = userInfo["deep_link"] as? String,
           let url = URL(string: urlString) {
            await MainActor.run { DeepLinkRouter.shared.handle(url: url) }
        }
    }
}
```

**Notification payload:**
```json
{
    "aps": { "alert": { "title": "Order shipped" } },
    "deep_link": "https://yourdomain.com/orders/abc123"
}
```

---

## 6. Handling Links from Widgets

In your widget's `Link` or `widgetURL`:

```swift
// In your widget view:
Link(destination: URL(string: "https://yourdomain.com/orders/\(order.id)")!) {
    OrderWidgetRow(order: order)
}

// Or for the whole widget:
.widgetURL(URL(string: "https://yourdomain.com/orders/\(order.id)"))
```

The `.onOpenURL` in the main app receives the URL when the user taps.

---

## 7. Scene Restoration

If the user deep-links to a screen, kills the app, then relaunches, they should return to that
same screen. Store the navigation path using `SceneStorage`:

```swift
struct RootView: View {
    @StateObject private var router = DeepLinkRouter.shared
    @SceneStorage("navigationPath") private var pathData: Data?

    var body: some View {
        NavigationStack(path: $router.path) {
            HomeView()
                .navigationDestination(for: AppDestination.self) { ... }
        }
        .onAppear {
            if let data = pathData,
               let decoded = try? JSONDecoder().decode(NavigationPath.CodableRepresentation.self,
                                                       from: data) {
                router.path = NavigationPath(decoded)
            }
        }
        .onChange(of: router.path) { _, newPath in
            pathData = try? JSONEncoder().encode(newPath.codable)
        }
    }
}
```

Note: `AppDestination` must conform to `Codable` for `SceneStorage` to persist it.

---

## 8. Validating Incoming URLs (Security)

Never trust data from URLs without validation — deep links are a potential injection vector.

```swift
private func parseWebURL(_ url: URL) -> AppDestination? {
    // Only accept known hosts
    guard let host = url.host,
          ["yourdomain.com", "www.yourdomain.com"].contains(host) else { return nil }

    // Sanitize path components — reject unexpected characters
    let components = url.pathComponents
        .filter { $0 != "/" }
        .map { $0.addingPercentEncoding(withAllowedCharacters: .urlPathAllowed) ?? "" }

    // Only allow known IDs (alphanumeric + hyphens)
    let validID = #/^[a-zA-Z0-9\-]{1,64}$/#
    guard let id = components.dropFirst().first, id.wholeMatch(of: validID) != nil else {
        return nil
    }
    // ...
}
```

---

## 9. Testing Deep Links

**From Terminal:**
```bash
# Simulator
xcrun simctl openurl booted "https://yourdomain.com/orders/abc123"
xcrun simctl openurl booted "myapp://chat"

# Real device (requires device UDID)
xcrun devicectl device process launch --device <UDID> com.example.myapp
```

**Validate your AASA file:**
```bash
curl -s https://yourdomain.com/.well-known/apple-app-site-association | python3 -m json.tool
```

Apple's [AASA Validator](https://developer.apple.com/documentation/bundleresources/entitlements/com_apple_developer_associated-domains) tool in App Store Connect also checks the file.

---

## Checklist

- [ ] AASA file hosted at `/.well-known/apple-app-site-association` with correct `Content-Type`
- [ ] Associated Domains capability added in Xcode
- [ ] `onOpenURL` handles both Universal Links and custom scheme URLs
- [ ] All linkable destinations enumerated in `AppDestination`
- [ ] Incoming URL path components sanitized before use
- [ ] Notification, widget, and Spotlight link payloads all routed through the same router
- [ ] `SceneStorage` persists navigation path for scene restoration
- [ ] Deep links tested in Simulator via `xcrun simctl openurl`
