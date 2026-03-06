# fastlane deliver & snapshot Reference

`deliver` uploads metadata, screenshots, and binaries to App Store Connect.
`snapshot` automates screenshot capture using XCUITest.

---

## deliver Setup

```bash
# Install (if not using Bundler)
gem install fastlane

# Initialize in your project root (creates fastlane/metadata/ structure)
cd MyApp/
fastlane deliver init
```

### Generated directory structure

```
fastlane/
├── Appfile
├── Fastfile
├── Deliverfile          # deliver configuration
├── metadata/
│   ├── en-US/
│   │   ├── name.txt                 # App name (30 chars max)
│   │   ├── subtitle.txt             # Subtitle (30 chars max)
│   │   ├── description.txt          # Full description (4000 chars max)
│   │   ├── keywords.txt             # Keywords (100 chars, comma-separated)
│   │   ├── release_notes.txt        # What's New (4000 chars max)
│   │   ├── support_url.txt
│   │   ├── marketing_url.txt        # Optional
│   │   └── privacy_url.txt
│   ├── de-DE/
│   │   └── ...                      # Localized versions of same files
│   ├── review_information/
│   │   ├── first_name.txt
│   │   ├── last_name.txt
│   │   ├── phone_number.txt
│   │   ├── email_address.txt
│   │   ├── demo_user.txt            # Demo account username
│   │   ├── demo_password.txt        # Demo account password
│   │   └── notes.txt                # Notes to reviewer
│   └── trade_representative_contact_information/
│       └── ...                      # Required for Korean App Store
└── screenshots/
    ├── en-US/
    │   ├── iPhone67/                # 6.7" iPhone (required)
    │   ├── iPhone65/                # 6.5" iPhone (required)
    │   ├── iPadPro129/              # 12.9" iPad Pro (required if iPad)
    │   └── iPadPro129-2/            # 12.9" iPad Pro 2nd gen (required if iPad)
    └── de-DE/
        └── ...
```

---

## Deliverfile Configuration

```ruby
# fastlane/Deliverfile

app_identifier "com.company.myapp"
username "ci@company.com"

# Use App Store Connect API key (preferred over Apple ID)
api_key_path "fastlane/api_key.json"

# Version to submit (leave blank to use current project version)
# app_version "1.4.2"

# Metadata
metadata_path "./fastlane/metadata"
screenshots_path "./fastlane/screenshots"

# Submission options
submit_for_review true
automatic_release false     # true = release immediately after approval
phased_release true

# Skip options (useful for CI)
skip_html_report_file true  # Don't open preview in browser

# Skip uploading if you only want to update binary
# skip_metadata true
# skip_screenshots true

# Binary
ipa "./build/MyApp.ipa"

# Submission information
submission_information({
  add_id_info_uses_idfa: false,
  content_rights_has_rights: true,
  content_rights_contains_third_party_content: false,
  export_compliance_encryption_updated: false,
  export_compliance_uses_encryption: false
})
```

---

## Fastfile lanes using deliver

```ruby
# fastlane/Fastfile

platform :ios do

  desc "Submit new build to App Store"
  lane :release do |options|
    # Ensure we're on a clean git state
    ensure_git_status_clean

    # Bump version if specified
    if options[:bump]
      increment_version_number(bump_type: options[:bump]) # :patch, :minor, :major
    end

    # Auto-increment build number
    increment_build_number(build_number: sh("git rev-list --count HEAD").strip)

    # Build
    match(type: "appstore", readonly: true)
    gym(
      scheme: "MyApp",
      configuration: "Release",
      export_method: "app-store",
      output_directory: "./build",
      output_name: "MyApp.ipa"
    )

    # Upload to App Store Connect
    deliver(
      ipa: "./build/MyApp.ipa",
      force: true,
      submit_for_review: true,
      automatic_release: false,
      phased_release: true
    )

    # Tag the release
    version = get_version_number
    build = get_build_number
    add_git_tag(tag: "v#{version}-#{build}")
    push_git_tags

    # Notify team
    slack(
      message: "#{version} (#{build}) submitted to App Store",
      channel: "#releases"
    )
  end

  desc "Upload metadata and screenshots only (no binary)"
  lane :upload_metadata do
    deliver(
      skip_binary_upload: true,
      skip_screenshots: false,
      force: true
    )
  end

  desc "Upload screenshots only"
  lane :upload_screenshots do
    deliver(
      skip_binary_upload: true,
      skip_metadata: true,
      force: true
    )
  end

end
```

---

## App Store Connect API Key for deliver

Instead of an Apple ID + password (which requires 2FA), use an API key:

```bash
# Generate key JSON file (store securely, don't commit to git)
cat > fastlane/api_key.json << 'EOF'
{
  "key_id": "XXXXXXXXXX",
  "issuer_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "key": "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----",
  "in_house": false
}
EOF
```

Or use environment variables:
```ruby
app_store_connect_api_key(
  key_id: ENV["APP_STORE_CONNECT_KEY_ID"],
  issuer_id: ENV["APP_STORE_CONNECT_ISSUER_ID"],
  key_content: Base64.decode64(ENV["APP_STORE_CONNECT_KEY_CONTENT"])
)
```

---

## snapshot: Automated Screenshots

`snapshot` drives the iOS Simulator via XCUITest and captures screenshots.

### Setup

```bash
fastlane snapshot init
# Creates: fastlane/Snapfile and fastlane/SnapshotHelper.swift
```

### Snapfile

```ruby
# fastlane/Snapfile

devices([
  "iPhone 16 Pro Max",  # 6.7" — required
  "iPhone 14 Plus",     # 6.5" — required
  "iPad Pro (12.9-inch) (6th generation)",
  "iPad Pro (12.9-inch) (2nd generation)"
])

languages([
  "en-US",
  "de-DE",
  "ja-JP"
])

scheme "MyAppUITests"
output_directory "./fastlane/screenshots"
clear_previous_screenshots true
override_status_bar true          # Show clean status bar (9:41 AM, full signal)
erase_simulator true              # Start fresh each run
```

### Adding screenshot triggers in UI tests

```swift
// Import SnapshotHelper at top of your UI test file
// (copy fastlane/SnapshotHelper.swift into your UITests target)

class ScreenshotTests: XCTestCase {

    override func setUpWithError() throws {
        continueAfterFailure = false
        let app = XCUIApplication()
        setupSnapshot(app)
        app.launch()
    }

    func testScreenshots() throws {
        let app = XCUIApplication()

        // Home screen
        snapshot("01_Home")

        // Navigate to detail
        app.tables.cells.firstMatch.tap()
        snapshot("02_Detail")

        // Settings
        app.tabBars.buttons["Settings"].tap()
        snapshot("03_Settings")
    }
}
```

### Running snapshot

```bash
# Capture screenshots for all devices and languages
fastlane snapshot

# Or as a lane
fastlane run snapshot
```

### Snapshot + deliver together

```ruby
lane :screenshots do
  snapshot          # Capture screenshots
  frame_screenshots # Optionally frame in device bezels (requires frameit)
  deliver(
    skip_binary_upload: true,
    skip_metadata: true
  )
end
```

---

## Screenshot Framing with frameit

```bash
# Install frameit
gem install frameit

# Frame screenshots
cd fastlane/screenshots
fastlane frameit silver  # or "black" for dark device frames
```

`frameit` can overlay your screenshots in device frames and add title text and background colors.
Requires ImageMagick: `brew install imagemagick`.

---

## Common deliver Errors

| Error | Fix |
|---|---|
| "No app found with bundle ID" | Bundle ID in Deliverfile must match App Store Connect exactly |
| "The specified filename... is not valid" | Screenshot filename must end in `.png` or `.jpg` |
| "Authentication required" | Use API key, not Apple ID; or ensure 2FA session is active |
| "Missing required metadata" | Fill all required fields in `metadata/en-US/`; check `description.txt`, `keywords.txt` |
| "Screenshots are required for iPhone 6.7-inch" | Add screenshots to `screenshots/en-US/iPhone67/` |
| "Review screenshot dimensions" | Use exact pixel dimensions; don't resize after capture |
| "Invalid binary" | Run `gym` with `export_method: "app-store"`, not `"development"` |
| "Ambiguous credentials" | Remove `username` from Deliverfile if using API key; they conflict |
