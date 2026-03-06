# GitHub Actions Reference for iOS

GitHub Actions runs iOS workflows on GitHub-hosted macOS runners or self-hosted Mac minis.
This reference covers the two most common workflows: running tests on PRs and distributing
to TestFlight on merges to main.

---

## Runner Costs

GitHub-hosted macOS runners (required for Xcode): ~$0.08/minute.
A 10-minute test run ≈ $0.80. A 20-minute archive+upload ≈ $1.60.

To reduce costs:
- Only run the expensive archive workflow on merges, not every push
- Cache SPM packages and DerivedData to shave 3-5 minutes off each run
- Use self-hosted runners (Mac mini) if you run many builds per day

---

## Directory Structure

```
.github/
└── workflows/
    ├── pr-tests.yml          # Run tests on every pull request
    └── testflight.yml        # Build and ship to TestFlight on merge to main
```

---

## Workflow 1: PR Tests

```yaml
# .github/workflows/pr-tests.yml
name: PR Tests

on:
  pull_request:
    branches: [main, develop]

jobs:
  test:
    name: Run Unit & UI Tests
    runs-on: macos-15          # Pin macOS version; "latest" changes without notice

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Select Xcode version
        run: sudo xcode-select -s /Applications/Xcode_16.2.app

      - name: Cache SPM packages
        uses: actions/cache@v4
        with:
          path: |
            ~/Library/Developer/Xcode/DerivedData
            ~/.swiftpm
          key: ${{ runner.os }}-spm-${{ hashFiles('**/Package.resolved') }}
          restore-keys: |
            ${{ runner.os }}-spm-

      - name: Run tests
        run: |
          xcodebuild test \
            -scheme "MyApp" \
            -destination "platform=iOS Simulator,name=iPhone 16,OS=18.2" \
            -resultBundlePath TestResults.xcresult \
            -parallel-testing-enabled YES \
            | xcbeautify --report junit --report-path test-results/

      - name: Upload test results
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: test-results
          path: test-results/
```

---

## Workflow 2: TestFlight Distribution

```yaml
# .github/workflows/testflight.yml
name: TestFlight Distribution

on:
  push:
    branches: [main]
  workflow_dispatch:            # Allow manual trigger from GitHub UI

jobs:
  distribute:
    name: Build & Upload to TestFlight
    runs-on: macos-15

    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0        # Full history needed for git rev-list build number

      - name: Select Xcode version
        run: sudo xcode-select -s /Applications/Xcode_16.2.app

      - name: Install Ruby dependencies
        run: |
          gem install bundler
          bundle install

      - name: Set up SSH for match certs repo
        uses: webfactory/ssh-agent@v0.9.0
        with:
          ssh-private-key: ${{ secrets.MATCH_SSH_PRIVATE_KEY }}

      - name: Cache SPM packages
        uses: actions/cache@v4
        with:
          path: |
            ~/Library/Developer/Xcode/DerivedData
            ~/.swiftpm
          key: ${{ runner.os }}-spm-${{ hashFiles('**/Package.resolved') }}

      - name: Run Fastlane beta lane
        env:
          MATCH_PASSWORD: ${{ secrets.MATCH_PASSWORD }}
          APP_STORE_CONNECT_API_KEY_ID: ${{ secrets.APP_STORE_CONNECT_API_KEY_ID }}
          APP_STORE_CONNECT_API_KEY_ISSUER_ID: ${{ secrets.APP_STORE_CONNECT_API_KEY_ISSUER_ID }}
          APP_STORE_CONNECT_API_KEY_CONTENT: ${{ secrets.APP_STORE_CONNECT_API_KEY_CONTENT }}
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
        run: bundle exec fastlane beta
```

---

## Required Secrets

Add these in **GitHub → repository → Settings → Secrets and variables → Actions**:

| Secret | Description |
|---|---|
| `MATCH_PASSWORD` | Passphrase used when setting up fastlane match |
| `MATCH_SSH_PRIVATE_KEY` | SSH private key with read access to your certs repo |
| `APP_STORE_CONNECT_API_KEY_ID` | Key ID from App Store Connect |
| `APP_STORE_CONNECT_API_KEY_ISSUER_ID` | Issuer ID from App Store Connect |
| `APP_STORE_CONNECT_API_KEY_CONTENT` | Base64-encoded content of the `.p8` API key file |
| `SLACK_WEBHOOK_URL` | (optional) Slack incoming webhook URL for notifications |

To base64-encode the `.p8` key:
```bash
base64 -i AuthKey_XXXXXXXXXX.p8 | pbcopy  # macOS: copies to clipboard
```

---

## Without Fastlane (pure xcodebuild)

If you prefer not to use Fastlane, here's the equivalent using xcodebuild + xcrun:

```yaml
- name: Import certificate to keychain
  env:
    CERTIFICATE_P12_BASE64: ${{ secrets.CERTIFICATE_P12_BASE64 }}
    CERTIFICATE_PASSWORD: ${{ secrets.CERTIFICATE_PASSWORD }}
  run: |
    echo "$CERTIFICATE_P12_BASE64" | base64 --decode > cert.p12
    security create-keychain -p "ci" build.keychain
    security default-keychain -s build.keychain
    security unlock-keychain -p "ci" build.keychain
    security import cert.p12 -k build.keychain -P "$CERTIFICATE_PASSWORD" \
      -T /usr/bin/codesign -T /usr/bin/xcodebuild
    security set-key-partition-list -S apple-tool:,apple: -s -k "ci" build.keychain

- name: Install provisioning profile
  env:
    PROVISIONING_PROFILE_BASE64: ${{ secrets.PROVISIONING_PROFILE_BASE64 }}
  run: |
    mkdir -p ~/Library/MobileDevice/Provisioning\ Profiles
    echo "$PROVISIONING_PROFILE_BASE64" | base64 --decode \
      > ~/Library/MobileDevice/Provisioning\ Profiles/profile.mobileprovision

- name: Increment build number
  run: |
    BUILD_NUMBER=${{ github.run_number }}
    xcrun agvtool new-version -all $BUILD_NUMBER

- name: Archive
  run: |
    xcodebuild archive \
      -scheme "MyApp" \
      -configuration Release \
      -archivePath build/MyApp.xcarchive \
      CODE_SIGN_STYLE=Manual \
      PROVISIONING_PROFILE_SPECIFIER="MyApp Distribution"

- name: Export IPA
  run: |
    xcodebuild -exportArchive \
      -archivePath build/MyApp.xcarchive \
      -exportPath build \
      -exportOptionsPlist ExportOptions.plist

- name: Upload to TestFlight
  env:
    APP_STORE_CONNECT_API_KEY_ID: ${{ secrets.APP_STORE_CONNECT_API_KEY_ID }}
    APP_STORE_CONNECT_API_KEY_ISSUER_ID: ${{ secrets.APP_STORE_CONNECT_API_KEY_ISSUER_ID }}
  run: |
    xcrun altool --upload-app \
      --type ios \
      --file build/MyApp.ipa \
      --apiKey "$APP_STORE_CONNECT_API_KEY_ID" \
      --apiIssuer "$APP_STORE_CONNECT_API_KEY_ISSUER_ID"
```

`ExportOptions.plist` (commit this to your repo):
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "...">
<plist version="1.0">
<dict>
    <key>method</key>
    <string>app-store</string>
    <key>signingStyle</key>
    <string>manual</string>
    <key>provisioningProfiles</key>
    <dict>
        <key>com.company.app</key>
        <string>MyApp Distribution</string>
    </dict>
</dict>
</plist>
```

---

## Pinning Xcode Version

Never use `macos-latest` or `Xcode Latest Release` — both change silently and can break builds.

Check available Xcode versions per macOS runner:
- https://github.com/actions/runner-images (look for macOS images)

```yaml
# Preferred: select a specific Xcode version
- run: sudo xcode-select -s /Applications/Xcode_16.2.app

# Also available (for exact version control)
- uses: maxim-lobanov/setup-xcode@v1
  with:
    xcode-version: '16.2'
```

---

## Caching Strategy

A cold SPM resolution can take 3-8 minutes. Caching saves most of that on subsequent runs.

```yaml
- name: Cache Swift packages
  uses: actions/cache@v4
  with:
    path: |
      ~/Library/Developer/Xcode/DerivedData/**/SourcePackages
      ~/.swiftpm/cache
    key: ${{ runner.os }}-spm-${{ hashFiles('**/Package.resolved') }}
    restore-keys: |
      ${{ runner.os }}-spm-
```

Cache invalidates when `Package.resolved` changes (new or updated dependencies).

---

## Troubleshooting

| Problem | Fix |
|---|---|
| "No such file or directory: /Applications/Xcode_16.x.app" | Check available Xcode paths with `ls /Applications/Xcode*` or use `maxim-lobanov/setup-xcode` action |
| "Signing certificate expired" | Re-run `fastlane match appstore` locally to renew; match auto-renews if cert is in the certs repo |
| "No profile for bundle ID" | Run `fastlane match appstore` locally with the affected bundle ID; push to certs repo |
| SSH key not working for match repo | Ensure `MATCH_SSH_PRIVATE_KEY` is the private key (not public); add public key as deploy key to certs repo |
| Slow builds (no cache hit) | Ensure `Package.resolved` is committed; verify cache key includes `hashFiles('**/Package.resolved')` |
| "Keychain not found" / keychain errors | Explicitly unlock the keychain after creating it; `security unlock-keychain -p "" build.keychain` |
| `xcbeautify` not found | Add `brew install xcbeautify` step before running tests |
| Build number conflicts in App Store Connect | Use `github.run_number` instead of commit count — it's always unique per repo |
