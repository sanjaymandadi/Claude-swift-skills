# Privacy Manifest (PrivacyInfo.xcprivacy) Reference

Required since May 2024. Apple rejects apps that use "required reason APIs" without declaring
them. This file is a complete reference for every category and reason code.

---

## Required Reason API Categories

### 1. NSPrivacyAccessedAPICategoryUserDefaults
**APIs covered:** `UserDefaults`, `NSUserDefaults`

| Reason Code | When to use |
|---|---|
| `CA92.1` | Accessing defaults in the same app group as the app using the API |
| `1C8F.1` | Accessing defaults to read/write data only about the app itself (not user data) |
| `C56D.1` | The app is a custom keyboard; accessing defaults to read/write data about the current state of the keyboard |
| `AC6B.1` | Accessing defaults for the purpose of including that data in crash reports |

Most apps: use `CA92.1` if you store preferences, or `1C8F.1` for app configuration.

---

### 2. NSPrivacyAccessedAPICategoryFileTimestamp
**APIs covered:** `creationDate`, `contentModificationDate`, `attributesOfItem`, `fileModificationDate`

| Reason Code | When to use |
|---|---|
| `C617.1` | Accessing file timestamps to display them to the user |
| `3B52.1` | Accessing file timestamps to exclude user-installed apps from the results |
| `0A2A.1` | Declaring that you don't access file timestamps for tracking purposes |

---

### 3. NSPrivacyAccessedAPICategorySystemBootTime
**APIs covered:** `systemUptime`, `mach_absolute_time()` (when used to calculate time since boot)

| Reason Code | When to use |
|---|---|
| `35F9.1` | Accessing boot time to calculate the absolute system time for event ordering |
| `8FFB.1` | Accessing boot time to measure time on-device for non-tracking purposes |
| `3D61.1` | Accessing boot time to access the relative time for performance benchmarking |

---

### 4. NSPrivacyAccessedAPICategoryDiskSpace
**APIs covered:** `volumeAvailableCapacityKey`, `volumeTotalCapacityKey`, `systemFreeSize`, `systemSize`

| Reason Code | When to use |
|---|---|
| `85F4.1` | Checking disk space before performing an operation that requires a certain amount of space |
| `E174.1` | Displaying disk space to the user |
| `7D9E.1` | Providing details about disk space in a crash report |

---

### 5. NSPrivacyAccessedAPICategoryActiveKeyboards
**APIs covered:** `activeInputModes`

| Reason Code | When to use |
|---|---|
| `3EC4.1` | Accessing the list of active keyboards to implement a custom keyboard |
| `54BD.1` | Accessing the list of active keyboards to present appropriate emoji or internationalized content |

---

### 6. NSPrivacyAccessedAPICategoryFileTimestamp (NSFileManager)
**APIs covered:** `attributesOfItemAtPath:error:`, `attributesOfFileSystemForPath:error:`

Use the same reason codes as `NSPrivacyAccessedAPICategoryFileTimestamp` above.

---

## Data Collection Declarations

Beyond required reason APIs, declare every category of data your app collects:

```xml
<key>NSPrivacyCollectedDataTypes</key>
<array>
  <dict>
    <key>NSPrivacyCollectedDataType</key>
    <string>NSPrivacyCollectedDataTypeEmailAddress</string>
    <key>NSPrivacyCollectedDataTypeLinked</key>
    <true/>   <!-- Is this linked to the user's identity? -->
    <key>NSPrivacyCollectedDataTypeTracking</key>
    <false/>  <!-- Is this used for cross-app tracking? -->
    <key>NSPrivacyCollectedDataTypePurposes</key>
    <array>
      <string>NSPrivacyCollectedDataTypePurposeAppFunctionality</string>
    </array>
  </dict>
</array>
```

### Data Type Strings

| Data | String Value |
|---|---|
| Name | `NSPrivacyCollectedDataTypeName` |
| Email | `NSPrivacyCollectedDataTypeEmailAddress` |
| Phone | `NSPrivacyCollectedDataTypePhoneNumber` |
| User ID | `NSPrivacyCollectedDataTypeUserID` |
| Device ID | `NSPrivacyCollectedDataTypeDeviceID` |
| Crash data | `NSPrivacyCollectedDataTypeCrashData` |
| Performance data | `NSPrivacyCollectedDataTypePerformanceData` |
| Other diagnostic | `NSPrivacyCollectedDataTypeOtherDiagnosticData` |
| Photos/videos | `NSPrivacyCollectedDataTypePhotosorVideos` |
| Location (precise) | `NSPrivacyCollectedDataTypePreciseLocation` |
| Location (coarse) | `NSPrivacyCollectedDataTypeCoarseLocation` |
| Purchase history | `NSPrivacyCollectedDataTypePurchaseHistory` |
| Product interaction | `NSPrivacyCollectedDataTypeProductInteraction` |
| Browsing history | `NSPrivacyCollectedDataTypeBrowsingHistory` |
| Search history | `NSPrivacyCollectedDataTypeSearchHistory` |

### Purpose Strings

| Purpose | String Value |
|---|---|
| App functionality | `NSPrivacyCollectedDataTypePurposeAppFunctionality` |
| Analytics | `NSPrivacyCollectedDataTypePurposeAnalytics` |
| Developer's advertising | `NSPrivacyCollectedDataTypePurposeDeveloperAdvertising` |
| Third-party advertising | `NSPrivacyCollectedDataTypePurposeThirdPartyAdvertising` |
| Product personalization | `NSPrivacyCollectedDataTypePurposeProductPersonalization` |
| Other | `NSPrivacyCollectedDataTypePurposeOther` |

---

## Third-Party SDKs: Check These

These popular SDKs started requiring their own `PrivacyInfo.xcprivacy` in 2024. Make sure
you're on a version that includes it:

| SDK | Minimum version with manifest | Notes |
|---|---|---|
| Firebase iOS SDK | 10.25.0 | Use the Firebase-provided manifest; don't add Firebase APIs to your app manifest |
| Amplitude Analytics | 8.17.0+ | Includes manifest in SPM package |
| Mixpanel | 4.3.0+ | |
| Sentry | 8.23.0+ | |
| Crashlytics (via Firebase) | Covered by Firebase SDK | |
| Branch.io | 3.4.1+ | |
| AppsFlyer | 6.12.2+ | |
| Adjust | 4.38.0+ | |

**How to verify**: Check the SDK's GitHub releases for `PrivacyInfo.xcprivacy` in the package root or bundle.

---

## Verifying Your Manifest

After adding `PrivacyInfo.xcprivacy`, verify it's included in your archive:

```bash
# Build archive
xcodebuild archive -scheme MyApp -archivePath build/MyApp.xcarchive

# Inspect the PrivacyInfo in the archive
find build/MyApp.xcarchive -name "PrivacyInfo.xcprivacy" -exec cat {} \;
```

Xcode 15+ also shows a Privacy Report in the Organizer:
- **Organizer → Archive → Distribute App → (follow wizard)** → you'll see the privacy nutrition label preview

---

## Common Mistakes

- **Forgetting third-party SDK requirements**: Your app's manifest doesn't cover SDKs — each SDK needs its own.
- **Wrong reason code**: Read the reason code descriptions carefully; Apple's review checks that the code matches your actual use.
- **Missing from all targets**: If you have an app extension (Share Extension, Widget, etc.), it needs its own `PrivacyInfo.xcprivacy` too.
- **Not updating after adding a new SDK**: Each new SDK you add may introduce new required reason APIs.
