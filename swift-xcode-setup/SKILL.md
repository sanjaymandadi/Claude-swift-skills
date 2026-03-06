---
name: swift-xcode-setup
description: >
  Xcode project setup and configuration for Swift 6 / iOS 18+ apps. ALWAYS consult this skill
  before configuring an Xcode project, adding Swift packages, setting up build configurations,
  managing signing and provisioning, or editing Info.plist and entitlements. Triggers on requests
  like: "set up my Xcode project", "add an SPM package", "configure Debug/Staging/Release schemes",
  "fix signing errors", "add a capability", "set up entitlements", "add a URL scheme",
  "configure build settings", "set up a new target", "add background modes", or "my provisioning
  profile is wrong". Covers project structure, build configurations, SPM, code signing,
  capabilities, Info.plist privacy keys, and entitlements.
---

# Xcode Project Setup & Configuration (Swift 6 / iOS 18+)

This skill guides Xcode project setup, build configuration, SPM dependency management, code
signing, and entitlements for iOS 18+ apps. Before giving specific advice, always gather context
with the clarifying questions below.

---

## Step 1: Ask Clarifying Questions First

Ask these before any configuration advice. The answers change the guidance significantly.

**1. Team and signing approach**
> "Are you a solo developer (personal Apple ID / free or paid individual account), or are you
> working on a team with an Apple Developer Organization account?"
- **Solo / individual**: Automatic signing with personal team, limited capabilities
- **Team / org**: Automatic or manual signing, full capabilities, possible fastlane/CI setup

**2. What environments does the app need?**
> "Do you need separate environments — e.g. a Staging build that points to a test server and a
> Release build for the App Store? Or just Debug and Release?"
- Drives how many build configurations and schemes to create
- Affects bundle ID strategy (`com.company.app` vs `com.company.app.staging`)

**3. What's the specific goal right now?**
> "What are you trying to configure — a new project from scratch, a new target/extension, a
> signing issue, SPM packages, or something else?"
- Keeps advice focused rather than overwhelming with everything at once

Default assumptions if skipped: individual developer, Debug + Release only, Automatic signing.

---

## Project Structure

A clean project layout reduces Xcode noise and makes navigation predictable.

```
MyApp/
├── MyApp.xcodeproj (or .xcworkspace if using CocoaPods)
├── MyApp/                      # Main app target sources
│   ├── App/
│   │   ├── MyAppApp.swift      # @main entry point
│   │   └── AppDelegate.swift   # (if needed for push notifications etc.)
│   ├── Features/               # Feature modules
│   ├── Core/                   # Shared networking, persistence, etc.
│   ├── Resources/
│   │   ├── Assets.xcassets
│   │   └── Localizable.xcstrings
│   ├── Info.plist
│   └── MyApp.entitlements
├── MyAppTests/                 # Unit + integration tests
├── MyAppUITests/               # XCUITest target
└── Packages/                   # Local Swift packages (optional)
```

**Key conventions:**
- One `.xcodeproj` per app; add targets for extensions, not separate projects
- Keep `Info.plist` and `.entitlements` at the target root, not buried in subfolders
- Use Xcode groups that mirror the filesystem — avoid "virtual" group/folder mismatches

---

## Build Configurations

By default Xcode creates `Debug` and `Release`. Add a `Staging` configuration when you need
a separate environment pointing at a test server with a distinct bundle ID.

### Adding a Staging Configuration

1. **Project navigator → project file → Info tab → Configurations**
2. Click `+` → Duplicate "Release" → rename to `Staging`
3. Set per-configuration values in Build Settings:

| Setting | Debug | Staging | Release |
|---|---|---|---|
| `Bundle Identifier` | `com.company.app.debug` | `com.company.app.staging` | `com.company.app` |
| `Display Name` | `MyApp (Dev)` | `MyApp (Staging)` | `MyApp` |
| `Swift Active Compilation Conditions` | `DEBUG` | `STAGING` | *(empty)* |
| `Optimization Level` | None | Fastest | Fastest |

### xcconfig Files (recommended for teams)

Instead of editing build settings in the GUI, use `.xcconfig` files — they're text-based,
diffable in git, and prevent accidental overrides.

```
Configurations/
├── Base.xcconfig          # Shared across all configs
├── Debug.xcconfig
├── Staging.xcconfig
└── Release.xcconfig
```

```xcconfig
// Base.xcconfig
PRODUCT_BUNDLE_IDENTIFIER = com.company.$(PRODUCT_NAME:lower)
SWIFT_VERSION = 6.0
IPHONEOS_DEPLOYMENT_TARGET = 18.0

// Staging.xcconfig
#include "Base.xcconfig"
PRODUCT_BUNDLE_IDENTIFIER = com.company.$(PRODUCT_NAME:lower).staging
DISPLAY_NAME = MyApp (Staging)
SWIFT_ACTIVE_COMPILATION_CONDITIONS = STAGING
```

Assign `.xcconfig` files in Project → Info → Configurations (click the arrow next to each
configuration).

### Schemes

Create one scheme per environment. Each scheme specifies which build configuration to use for
Run, Test, Profile, and Archive.

- `MyApp (Debug)` → Run: Debug, Test: Debug
- `MyApp (Staging)` → Run: Staging, Test: Staging, Archive: Staging
- `MyApp` → Run: Release, Archive: Release

Make schemes **shared** (Edit Scheme → Shared checkbox) so they're committed to git and
available to all team members and CI.

### Using Compilation Conditions in Code

```swift
enum AppEnvironment {
    static var baseURL: URL {
        #if DEBUG
        URL(string: "https://api-dev.example.com")!
        #elseif STAGING
        URL(string: "https://api-staging.example.com")!
        #else
        URL(string: "https://api.example.com")!
        #endif
    }
}
```

---

## Swift Package Manager (SPM)

SPM is the preferred dependency manager for new projects. Avoid CocoaPods for new work unless
a required library doesn't support SPM.

### Adding a Remote Package

1. **File → Add Package Dependencies**
2. Paste the repository URL
3. Select version rule — prefer **Up to Next Major** to get bug fixes without breaking changes
4. Choose which targets need the package

### Version Rules

| Rule | When to use |
|---|---|
| Up to Next Major `1.0.0 ..< 2.0.0` | Default — safe for most packages |
| Exact `1.2.3` | Lock to a specific version (security-sensitive deps) |
| Branch `main` | Only for in-development packages you own |

### Local Packages (for modularisation)

Break large apps into local Swift packages to enforce boundaries and improve build times.

```
MyApp/
├── MyApp.xcodeproj
├── MyApp/
└── Packages/
    ├── NetworkKit/          # Local package
    │   ├── Package.swift
    │   └── Sources/
    └── DesignSystem/
        ├── Package.swift
        └── Sources/
```

Add a local package: **File → Add Package Dependencies → Add Local** → select the folder.

```swift
// Package.swift for a local NetworkKit package
let package = Package(
    name: "NetworkKit",
    platforms: [.iOS(.v18)],
    products: [
        .library(name: "NetworkKit", targets: ["NetworkKit"]),
    ],
    targets: [
        .target(name: "NetworkKit"),
        .testTarget(name: "NetworkKitTests", dependencies: ["NetworkKit"]),
    ]
)
```

### Resolving Common SPM Issues

- **Package resolution failed**: Delete `Package.resolved` and re-resolve (File → Packages →
  Reset Package Caches)
- **Conflicting versions**: Two packages requiring incompatible versions of the same dependency —
  pin the shared dependency to a mutually compatible version in your app's `Package.swift` or
  open a PR upstream
- **Slow builds after adding packages**: Enable `Build Active Architecture Only` in Debug builds

---

## Code Signing & Provisioning

### Automatic Signing (recommended for most cases)

Turn on **Automatically manage signing** in the target's Signing & Capabilities tab. Xcode will
create and refresh certificates and provisioning profiles automatically.

Works well when:
- All developers are in the same Apple Developer team
- You don't need custom entitlements that require manual profiles
- CI uses Xcode Cloud or a tool like fastlane match

### Manual Signing (for CI / enterprise)

Use manual signing when:
- Your CI environment can't log into Apple ID interactively
- You use distribution certificates managed centrally (e.g., fastlane match)
- You have multiple signing identities for different configurations

Steps:
1. Create a Distribution certificate in Apple Developer portal (or use `fastlane cert`)
2. Create a provisioning profile for each bundle ID + environment
3. In Xcode: Signing & Capabilities → uncheck Automatic → select certificate and profile
4. Store certificates securely — never commit `.p12` files to git; use `fastlane match` or
   a secrets manager (GitHub Actions secrets, Xcode Cloud environment variables)

### Common Signing Errors

| Error | Cause | Fix |
|---|---|---|
| "No signing certificate found" | Certificate missing from keychain | Re-run `fastlane cert` or download from portal |
| "Profile doesn't match bundle ID" | Bundle ID mismatch between Xcode and portal | Sync bundle IDs exactly, including staging suffix |
| "Provisioning profile expired" | Profiles expire after 1 year (distribution) | Renew in portal or via `fastlane match nuke` + re-create |
| "Entitlement not in profile" | Capability added in Xcode but not enabled in portal | Enable capability in the App ID on developer.apple.com |

---

## Capabilities & Entitlements

Add capabilities in **Signing & Capabilities** tab — Xcode will update the `.entitlements` file
and (if using automatic signing) update the App ID on the portal automatically.

### Common Capabilities and What They Add

| Capability | Entitlement key | Use case |
|---|---|---|
| Push Notifications | `aps-environment` | Remote push notifications via APNs |
| Background Modes | `UIBackgroundModes` in Info.plist | Background fetch, audio, location |
| Keychain Sharing | `keychain-access-groups` | Share credentials across app + extensions |
| Associated Domains | `com.apple.developer.associated-domains` | Universal links, Sign in with Apple |
| Sign in with Apple | `com.apple.developer.applesignin` | Apple authentication |
| HealthKit | `com.apple.developer.healthkit` | Read/write health data |

### Entitlements File Structure

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "...">
<plist version="1.0">
<dict>
    <!-- Push notifications (production vs development set automatically by Xcode) -->
    <key>aps-environment</key>
    <string>development</string>

    <!-- Universal links -->
    <key>com.apple.developer.associated-domains</key>
    <array>
        <string>applinks:example.com</string>
        <string>webcredentials:example.com</string>
    </array>
</dict>
</plist>
```

Have separate entitlements files for Debug/Staging/Release if the values differ (e.g.,
`aps-environment` is `development` in debug and `production` in release).

---

## Info.plist

In Xcode 15+, `Info.plist` is managed via the target's **Info** tab for most keys. Keep a
source-controlled `Info.plist` file for keys that can't be set in the GUI.

### Required Privacy Usage Descriptions

Apple rejects apps that access sensitive APIs without a matching usage description key. Add
these to `Info.plist` before submitting — or even before testing on a device.

| API | Info.plist key |
|---|---|
| Camera | `NSCameraUsageDescription` |
| Photo Library (read) | `NSPhotoLibraryUsageDescription` |
| Photo Library (write) | `NSPhotoLibraryAddUsageDescription` |
| Microphone | `NSMicrophoneUsageDescription` |
| Location (when in use) | `NSLocationWhenInUseUsageDescription` |
| Location (always) | `NSLocationAlwaysAndWhenInUseUsageDescription` |
| Contacts | `NSContactsUsageDescription` |
| Bluetooth | `NSBluetoothAlwaysUsageDescription` |
| Face ID | `NSFaceIDUsageDescription` |
| Health (read) | `NSHealthShareUsageDescription` |
| Health (write) | `NSHealthUpdateUsageDescription` |

Write descriptions that explain the user benefit, not just what the app does:

```xml
<!-- Bad -->
<string>This app accesses your location.</string>

<!-- Good -->
<string>Your location is used to show nearby stores and estimated delivery times.</string>
```

### URL Schemes (for deep linking)

```xml
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleURLName</key>
        <string>com.company.app</string>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>myapp</string>   <!-- handles myapp://... links -->
        </array>
    </dict>
</array>
```

### Background Modes

```xml
<key>UIBackgroundModes</key>
<array>
    <string>fetch</string>           <!-- Background app refresh -->
    <string>remote-notification</string>  <!-- Silent push notifications -->
    <string>audio</string>           <!-- Background audio playback -->
    <string>location</string>        <!-- Background location updates -->
</array>
```

Only include modes the app actually uses — Apple reviews these carefully.

---

## Multi-Target Projects

When adding an extension (widget, share extension, notification extension):

1. **File → New → Target** → select extension type
2. Xcode creates a new target with its own bundle ID (`com.company.app.widget`)
3. Add shared code via a framework target or local Swift package — don't duplicate source files
4. Ensure the extension's deployment target matches or is higher than the containing app
5. Add any needed capabilities to the extension target specifically (not just the main app)

### Sharing Code Between Targets

```
App target  ──────────────────────────────┐
Widget target  ────────────────────────── ├──► SharedKit (local package or framework)
NotificationExtension target ─────────────┘
```

Add `SharedKit` as a dependency to each target that needs it. Never add source files to
multiple targets — it causes duplicate symbol errors and bloat.

---

## Pre-Submit Checklist

Before considering the project setup complete:

- [ ] Build configurations match environments (Debug / Staging / Release)
- [ ] Each environment has a distinct bundle ID and display name
- [ ] Schemes are shared and committed to git
- [ ] SPM packages use "Up to Next Major" version rules (not branch-based)
- [ ] `Package.resolved` is committed to git (locks versions for the team)
- [ ] Signing is Automatic (or Manual with certificates in a secrets manager)
- [ ] All required privacy usage description keys are in Info.plist
- [ ] Entitlements file matches capabilities enabled on the Apple Developer portal
- [ ] No `.p12` certificate files or API keys committed to git
- [ ] Extension targets share code via a package/framework, not duplicated source files
- [ ] Background modes declared in Info.plist match what the app actually does
