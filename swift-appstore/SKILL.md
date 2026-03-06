---
name: swift-appstore
description: >
  App Store submission and management for Swift 6 / iOS 18+ apps: App Store Connect setup,
  metadata and screenshots, App Review guidelines, privacy manifests, phased releases, and
  TestFlight management. ALWAYS consult this skill whenever the user mentions submitting to
  the App Store, App Store Connect, App Review, writing App Store metadata, setting up
  TestFlight groups, managing screenshots, privacy manifest (PrivacyInfo.xcprivacy), phased
  release, rejected builds, app versioning, or anything about getting an app into the store.
  Triggers on requests like: "how do I submit my app to the App Store", "my app got rejected",
  "set up TestFlight for external testers", "write my App Store description", "what screenshots
  do I need", "add a privacy manifest to my app", "how does phased release work",
  "set up in-app purchases", "my app is stuck in review", "create an app record in App Store Connect",
  or "automate metadata updates with fastlane deliver".
  Covers App Store Connect setup, app records, bundle ID / capabilities, metadata localization,
  screenshot requirements, App Review common rejections, PrivacyInfo.xcprivacy, phased releases,
  TestFlight internal/external groups, and fastlane deliver automation.
---

# App Store Submission & Management (Swift 6 / iOS 18+)

This skill covers everything between "my app builds" and "users can download it" — creating an
app record, preparing metadata and screenshots, navigating App Review, and managing releases.

---

## Step 1: Ask Clarifying Questions First

**1. Where are you in the submission process?**
> "Is this your first submission, an update to an existing app, or a TestFlight-only release?"
- **First submission** — need to create app record, complete all metadata, screenshots, privacy details
- **Update** — version + build number bump; metadata optional unless something changed
- **TestFlight only** — no App Review for internal; external testing still requires review

**2. Are you automating metadata/screenshots or doing it manually?**
> "Are you using fastlane deliver/Snapshot, or managing metadata through App Store Connect web UI?"
- **Manual (App Store Connect UI)** — fine for infrequent releases; tedious at scale
- **fastlane deliver** — manages metadata, screenshots, and submission from CLI; great for teams
- **fastlane snapshot** — automates screenshot capture using UI tests

**3. Is this a brand-new app or an update, and does it use any privacy-sensitive APIs?**
> "Does your app use location, camera, microphone, contacts, tracking, or any required reason APIs
> like UserDefaults, NSFileManager, or system boot time?"
- Any of these require a `PrivacyInfo.xcprivacy` privacy manifest (required since May 2024)
- Third-party SDKs (Firebase, Amplitude, etc.) may also require their own manifests

Default assumptions if skipped: first-time submission, manual UI workflow, privacy manifest needed.

---

## App Store Connect: First-Time Setup

### 1. Create the App Record

1. **App Store Connect → My Apps → +** → New App
2. Fill in:
   - **Platform**: iOS
   - **Name**: Your app's display name (can't be changed easily later — choose carefully)
   - **Primary language**: matches your primary locale
   - **Bundle ID**: must match `CFBundleIdentifier` in Xcode exactly
   - **SKU**: any unique string you choose (internal reference, never shown to users)
   - **User Access**: Full Access (unless you have team roles set up)

### 2. Capabilities and Entitlements

Make sure all Xcode capabilities are reflected in App Store Connect:

| Capability | What to check in App Store Connect |
|---|---|
| Push Notifications | App ID must have push enabled; use APNs key or certificate |
| In-App Purchases | Set up in Monetization → In-App Purchases |
| iCloud | App ID must have iCloud enabled; choose CloudKit or iCloud documents |
| Sign in with Apple | Enabled automatically when capability is added in Xcode |
| HealthKit | Additional data use justification required in metadata |
| HomeKit | Enabled in App ID |

**Mismatch between Xcode entitlements and App ID capabilities** is a common rejection reason — always sync these before submitting.

---

## Metadata: What You Need

### Required for Every Submission

| Field | Limit | Notes |
|---|---|---|
| **App Name** | 30 chars | Appears below icon on home screen |
| **Subtitle** | 30 chars | Shown in search results; use keywords here |
| **Description** | 4000 chars | First 3 lines shown without "More"; front-load key features |
| **Keywords** | 100 chars total | Comma-separated; no spaces after commas; don't repeat words in name |
| **What's New** | 4000 chars | Required for updates; describe changes clearly |
| **Support URL** | — | Must be a live URL; reviewer will check it |
| **Privacy Policy URL** | — | Required for any app that collects data (even device identifiers) |
| **Category** | — | Primary + optional secondary |
| **Age Rating** | — | Complete the questionnaire accurately; inconsistencies cause rejection |

### Screenshot Requirements (2024)

Screenshots are the biggest driver of conversion — invest here.

| Device | Sizes Required | Notes |
|---|---|---|
| **iPhone 6.7"** (iPhone 15 Pro Max) | Required | Covers all modern iPhone sizes via scaling |
| **iPhone 6.5"** (iPhone 14 Plus) | Required | Still required separately; different aspect ratio |
| **iPad Pro 12.9"** (6th gen) | Required if iPad supported | |
| **iPad Pro 12.9"** (2nd gen) | Required if iPad supported | Different aspect ratio than 6th gen |

- Maximum 10 screenshots per device size
- Videos (app previews): up to 3 per locale, 15–30 seconds, must show actual app UI
- **Do not show prices, promotions, or features you don't ship** — reviewers compare screenshots to the live app

### Localization

Each locale gets its own metadata. If you support multiple languages:
- Name, subtitle, description, keywords, screenshots can all vary by locale
- `fastlane deliver` stores localizations as files in `fastlane/metadata/<locale>/`
- At minimum, localize your primary store listing; screenshots with localized text boost conversion significantly

---

## Privacy Manifest (Required since May 2024)

Any app that uses "required reason APIs" must include a `PrivacyInfo.xcprivacy` file. Apps submitted without one for covered APIs will be rejected.

### APIs that require a privacy manifest

- `UserDefaults` / `NSUserDefaults`
- `NSFileManager` (some methods)
- File timestamps
- System boot time
- Active keyboard list
- Disk space APIs

### Creating PrivacyInfo.xcprivacy

In Xcode: **File → New → File → App Privacy**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" ...>
<plist version="1.0">
<dict>
  <!-- Declare the APIs you use and why -->
  <key>NSPrivacyAccessedAPITypes</key>
  <array>
    <dict>
      <key>NSPrivacyAccessedAPIType</key>
      <string>NSPrivacyAccessedAPICategoryUserDefaults</string>
      <key>NSPrivacyAccessedAPITypeReasons</key>
      <array>
        <!-- CA92.1: Accessing defaults in the same app group -->
        <string>CA92.1</string>
      </array>
    </dict>
  </array>

  <!-- Declare what data you collect -->
  <key>NSPrivacyCollectedDataTypes</key>
  <array>
    <!-- Add entries for each data type your app collects -->
  </array>

  <!-- Does your app use data for tracking? -->
  <key>NSPrivacyTracking</key>
  <false/>

  <!-- List tracking domains if NSPrivacyTracking is true -->
  <key>NSPrivacyTrackingDomains</key>
  <array/>
</dict>
</plist>
```

**Check your third-party SDKs**: Firebase, Amplitude, Mixpanel, Sentry, and most analytics SDKs ship their own `PrivacyInfo.xcprivacy`. Make sure you're on a version that includes it — old SDK versions will cause rejection.

Read `references/privacy-manifest.md` for the full list of required reason API categories and reason codes.

---

## TestFlight

### Internal Testing (no App Review required)

- Up to 100 internal testers (App Store Connect users on your team)
- Builds available within minutes of upload
- Expires after 90 days

```bash
# Upload a build (fastlane pilot)
fastlane pilot upload --ipa "build/MyApp.ipa" --skip_waiting_for_build_processing
```

### External Testing (requires App Review)

- Up to 10,000 testers per group
- Requires at least a Beta App Review (faster than full review, ~24-48h)
- Tester receives a TestFlight invite link

**Managing groups:**
1. App Store Connect → TestFlight → External Testing → Create Group
2. Add builds to the group; builds require review before distribution
3. Testers install TestFlight app, accept invite, download

### Feedback and Crash Reports

- Testers can submit feedback with screenshots directly from the TestFlight app
- Crash reports appear in App Store Connect → TestFlight → Crashes
- For symbolication, make sure `dSYM` files are uploaded (Xcode does this automatically for archive builds)

---

## App Review

### Submission Checklist

Before submitting for review:
- [ ] All metadata fields complete (name, subtitle, description, keywords, URLs)
- [ ] Screenshots uploaded for all required device sizes
- [ ] Privacy policy URL live and accessible
- [ ] `PrivacyInfo.xcprivacy` included (if any required reason APIs used)
- [ ] Age rating questionnaire completed honestly
- [ ] "Sign in with Apple" implemented if any other social login is offered
- [ ] All capabilities in Xcode match App ID entitlements in App Store Connect
- [ ] Demo account credentials provided if the app requires login (in Notes to Reviewer)
- [ ] If app uses background modes, explain the use case in Notes to Reviewer
- [ ] Build number is unique and higher than the previous accepted build

### Common Rejection Reasons and Fixes

| Rejection | Guideline | Fix |
|---|---|---|
| App crashes on launch | 2.1 | Test on a real device (not just simulator); check for missing Info.plist keys |
| Missing privacy policy | 5.1.1 | Add a live URL; must describe what data is collected and how |
| Sign in with Apple missing | 4.8 | If you offer Google/Facebook login, you must also offer Sign in with Apple |
| Broken links or placeholder content | 2.1 | Review every URL and placeholder text before submitting |
| Misleading screenshots | 2.3.1 | Screenshots must match the actual app; no fake UI or features you don't ship |
| Privacy manifest missing / incomplete | 5.1 | Add `PrivacyInfo.xcprivacy`; check all third-party SDKs are updated |
| Entitlements mismatch | 2.1 | Sync Xcode entitlements with App ID capabilities in Developer portal |
| In-app purchase not implemented | 3.1.1 | If you mention paid features, they must use StoreKit; no directing to web payments |
| Insufficient demo account | 2.1 | Provide working credentials; reviewer can't test the app if they can't log in |
| UI doesn't adapt to all screen sizes | 2.3.4 | Test on iPad if you claim universal support; use adaptive layouts |
| App is a duplicate / low quality | 4.3 | Explain differentiation in Notes to Reviewer; add unique value |

### Notes to Reviewer (Use This)

The Notes to Reviewer field is underutilized. Use it to:
- Provide demo account credentials (username/password)
- Explain non-obvious features or flows
- Clarify why you need a sensitive permission
- Describe sandbox/test mode behavior (e.g., for StoreKit or payments)

---

## Phased Release

Phased release rolls out an update gradually to reduce blast radius from bugs.

**Schedule**: 1% → 2% → 5% → 10% → 20% → 50% → 100% (over 7 days)

- Enable in App Store Connect → App Store → Version → Phased Release
- You can pause or halt rollout at any time if you see crashes spike
- Users can always manually update from the App Store even during a phased rollout
- Phased release only applies to automatic updates; manual updates are unaffected

**When to use phased release:**
- Any update that touches networking, data migration, or payments
- When you don't have great crash monitoring (add Firebase Crashlytics or Sentry first!)
- When your user base is large enough that even 1% is meaningful traffic

---

## Automating Metadata with fastlane deliver

For teams managing multiple apps or frequent releases, `fastlane deliver` keeps metadata in version control:

```bash
# Initialize (generates fastlane/metadata/ directory structure)
fastlane deliver init

# Directory structure created:
# fastlane/
#   metadata/
#     en-US/
#       name.txt
#       subtitle.txt
#       description.txt
#       keywords.txt
#       release_notes.txt
#       support_url.txt
#       privacy_url.txt
#     de-DE/
#       ... (localized versions)
#   screenshots/
#     en-US/
#       iPhone67/  (6.7" screenshots)
#       iPhone65/  (6.5" screenshots)
```

```ruby
# Fastfile lane for App Store release
lane :release do
  # Build
  gym(scheme: "MyApp", export_method: "app-store")

  # Upload metadata + binary
  deliver(
    force: true,              # Skip HTML preview
    submit_for_review: true,
    automatic_release: false, # Set to true to auto-release after approval
    phased_release: true,
    submission_information: {
      add_id_info_uses_idfa: false
    }
  )
end
```

Read `references/fastlane-deliver.md` for the full `deliver` and `snapshot` configuration.

---

## Versioning for App Store Submissions

The App Store has strict rules about version numbers:

- **Marketing version** (`CFBundleShortVersionString`): must increase for each App Store release
  - Format: `MAJOR.MINOR.PATCH` (e.g., `1.4.2`)
  - Can't submit `1.4.0` after `1.4.1` has been accepted
- **Build number** (`CFBundleVersion`): must be unique across all builds for a given version
  - Common pattern: use git commit count or CI run number
  - TestFlight and App Store share the same build number namespace

```ruby
# In Fastfile — bump marketing version before App Store release
lane :bump_version do |options|
  increment_version_number(bump_type: options[:type]) # :patch, :minor, :major
  increment_build_number(build_number: sh("git rev-list --count HEAD").strip)
end
```

---

## Reference Files

For deeper reference on specific topics:
- **`references/privacy-manifest.md`** — Full list of required reason API categories, reason codes, and third-party SDK manifest requirements
- **`references/fastlane-deliver.md`** — Complete `deliver` and `snapshot` configuration, screenshot automation with UI tests, metadata file structure
- **`references/app-review-guidelines.md`** — Expanded rejection reasons, appeal process, expedited review criteria, common edge cases by app category
