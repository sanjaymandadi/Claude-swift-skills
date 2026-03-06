---
name: swift-cicd
description: >
  iOS CI/CD automation for Swift 6 / iOS 18+ apps: Fastlane lanes, Xcode Cloud workflows,
  and GitHub Actions pipelines for build, test, and distribution. ALWAYS consult this skill
  whenever the user mentions CI/CD, automated builds, Fastlane, Xcode Cloud, GitHub Actions,
  TestFlight distribution, code signing in CI, or anything about automating the build-test-deploy
  pipeline. Triggers on requests like: "set up Fastlane for my app", "automate TestFlight uploads",
  "configure GitHub Actions for iOS", "set up Xcode Cloud", "my CI signing is broken",
  "automate my release process", "run tests on CI", "set up match for certificates",
  "build different schemes on CI", or "how do I ship to TestFlight automatically".
  Covers fastlane match, gym, pilot/deliver, Xcode Cloud workflow YAML, GitHub Actions with
  xcode-build-action, certificate management, environment secrets, and release automation.
---

# iOS CI/CD Automation (Swift 6 / iOS 18+)

This skill guides you through automating build, test, and distribution workflows for iOS apps.
Before recommending a specific setup, ask the clarifying questions below — the right tool
depends heavily on your team size, infrastructure, and existing tooling.

---

## Step 1: Ask Clarifying Questions First

**1. What CI platform do you want to use (or are already using)?**
> "Are you using Xcode Cloud, GitHub Actions, Bitrise, CircleCI, or self-hosted runners — or
> are you deciding right now?"
- **Xcode Cloud** — Apple-native, zero infra cost, tightly integrated with App Store Connect
- **GitHub Actions** — most flexible, good if you're already on GitHub, requires macOS runners (cost)
- **Fastlane standalone** — works with any CI; often paired with GHA or Bitrise
- **Undecided** — recommend Xcode Cloud for solo/small teams, GitHub Actions for teams needing more control

**2. How do you manage code signing?**
> "Are you using automatic signing, fastlane match, or manually managed certificates?"
- **Automatic signing** — works locally, but breaks in most CI environments
- **fastlane match** — recommended for CI; syncs certs/profiles from a git repo or S3
- **Manual** — manageable but fragile; match is usually worth the migration

**3. What do you want to automate?**
> "Just running tests, building and sending to TestFlight, full release to the App Store, or all of the above?"
- Scopes advice to what you actually need now; don't over-engineer upfront

Default assumptions if skipped: GitHub Actions, fastlane match, tests + TestFlight distribution.

---

## Platform Quick-Reference

| Platform | Best for | Monthly cost (builds) | Setup time |
|---|---|---|---|
| **Xcode Cloud** | Solo devs / small teams on GitHub or Bitbucket | Free tier: 25 compute hours | Low |
| **GitHub Actions** | Teams already on GitHub needing custom control | ~$0.08/min macOS runner | Medium |
| **Fastlane** | Automation layer on top of any CI or local machine | Free (bring your own runner) | Medium |
| **Bitrise** | Dedicated mobile CI with prebuilt integrations | Paid tiers | Low-Medium |

For detailed setup, read the relevant reference file:
- Fastlane → `references/fastlane.md`
- Xcode Cloud → `references/xcode-cloud.md`
- GitHub Actions → `references/github-actions.md`

---

## Certificate & Signing Strategy for CI

The single biggest source of CI failures is code signing. Get this right first.

### fastlane match (strongly recommended)

`match` stores your certificates and provisioning profiles encrypted in a git repo (or S3/GCS),
then fetches and installs them on any machine — your laptop or a CI runner — with one command.

```ruby
# Matchfile
git_url("https://github.com/your-org/ios-certs")
storage_mode("git")         # or "s3", "google_cloud"
type("appstore")            # "development", "adhoc", "appstore"
app_identifier("com.company.app")
username("ci@company.com")  # App Store Connect Apple ID
```

```bash
# First-time setup (run locally, commits to certs repo)
fastlane match appstore

# On CI (readonly = don't modify the remote, just install)
fastlane match appstore --readonly
```

**Never commit `.p12` or `.mobileprovision` files to your app repo.**
Store the match passphrase as a CI secret (`MATCH_PASSWORD`).

### Manual signing fallback (when match isn't an option)

1. Export the `.p12` certificate + private key, base64-encode it
2. Store as a CI secret (`CERTIFICATE_P12_BASE64`, `CERTIFICATE_PASSWORD`)
3. In CI, decode and import to a temporary keychain:

```bash
echo "$CERTIFICATE_P12_BASE64" | base64 --decode > cert.p12
security create-keychain -p "" build.keychain
security import cert.p12 -k build.keychain -P "$CERTIFICATE_PASSWORD" \
  -T /usr/bin/codesign -T /usr/bin/xcodebuild
security set-key-partition-list -S apple-tool:,apple: -s -k "" build.keychain
security list-keychains -d user -s build.keychain login.keychain
```

---

## App Store Connect API Key

Nearly all automated distribution tools need an App Store Connect API key instead of an
Apple ID + password (which requires 2FA and doesn't work headlessly).

1. **App Store Connect → Users and Access → Integrations → App Store Connect API**
2. Create a key with **App Manager** role (minimum for TestFlight uploads)
3. Download the `.p8` file — **you can only download it once**
4. Note the **Key ID** and **Issuer ID**
5. Store in CI secrets:
   - `APP_STORE_CONNECT_API_KEY_ID`
   - `APP_STORE_CONNECT_API_KEY_ISSUER_ID`
   - `APP_STORE_CONNECT_API_KEY_CONTENT` (base64-encoded `.p8` content)

```ruby
# In a Fastfile lane
app_store_connect_api_key(
  key_id: ENV["APP_STORE_CONNECT_API_KEY_ID"],
  issuer_id: ENV["APP_STORE_CONNECT_API_KEY_ISSUER_ID"],
  key_content: Base64.decode64(ENV["APP_STORE_CONNECT_API_KEY_CONTENT"])
)
```

---

## Core Automation Workflows

### Workflow 1: Test on every pull request

Run unit and UI tests on every PR so the main branch stays green.

What to automate:
- Check out the repo
- Install certificates (match --readonly or skip for simulator tests)
- Resolve SPM packages
- `xcodebuild test` targeting a simulator
- Report results (JUnit XML → GitHub annotations / Xcode Cloud built-in)

### Workflow 2: Nightly build → TestFlight

Run on a schedule or after merging to `main`/`develop`:
- Bump build number (use git commit count or CI build number)
- Sign with distribution certificate via match
- Archive with `xcodebuild archive` or `fastlane gym`
- Export `.ipa`
- Upload to TestFlight with `fastlane pilot` or `altool`

### Workflow 3: App Store release

Triggered manually or on a git tag (e.g., `v1.2.0`):
- All of Workflow 2, plus
- Submit for review via `fastlane deliver` or App Store Connect
- Tag the release in git
- Post a Slack notification

---

## Versioning Strategy

Xcode has two version numbers:
- **Marketing version** (`CFBundleShortVersionString`): user-visible (`1.4.2`). Increment manually.
- **Build number** (`CFBundleVersion`): must be unique per upload to App Store Connect.

### Auto-increment build number in CI

```bash
# Use the number of git commits as the build number (simple, monotonically increasing)
BUILD_NUMBER=$(git rev-list --count HEAD)
xcrun agvtool new-version -all $BUILD_NUMBER

# Or use the CI run number (GitHub Actions)
BUILD_NUMBER=${{ github.run_number }}
```

```ruby
# In Fastlane
lane :increment_build do
  build_number = sh("git rev-list --count HEAD").strip
  increment_build_number(build_number: build_number)
end
```

---

## Common CI Failures and Fixes

| Error | Cause | Fix |
|---|---|---|
| "No signing certificate found" | CI keychain missing cert | Run `match appstore --readonly` before build; check `MATCH_PASSWORD` secret |
| "Profile doesn't match bundle ID" | Bundle ID in Xcode ≠ provisioning profile | Sync bundle IDs; re-run match to recreate profiles |
| "Authentication credentials are missing" | Using Apple ID instead of API key | Switch to App Store Connect API key (see above) |
| SPM resolution timeout | Slow package resolution on first run | Cache `~/Library/Developer/Xcode/DerivedData` and `~/.swiftpm` |
| "xcodebuild: error: 'xxx.xcodeproj' requires OS X 10.x" | Wrong Xcode version | Pin Xcode version in Xcode Cloud settings or via `xcode-select` on self-hosted |
| Simulator not found | Wrong simulator runtime | Specify `-destination 'platform=iOS Simulator,name=iPhone 16,OS=18.0'` exactly |
| Build number rejected ("already exists") | Build number not incrementing | Use `git rev-list --count HEAD` or CI run number instead of fixed value |

---

## Pre-Flight Checklist

Before going live with your CI/CD pipeline:

- [ ] App Store Connect API key created and stored as CI secrets
- [ ] `fastlane match` set up; certs repo accessible from CI with read access
- [ ] `MATCH_PASSWORD` stored as a CI secret (not hardcoded)
- [ ] Build number increments automatically on every CI build
- [ ] Simulator destination string tested locally before using in CI
- [ ] Shared Xcode schemes committed to git (CI can't use unshared schemes)
- [ ] SPM `Package.resolved` committed (locks dependency versions)
- [ ] PR workflow runs tests on simulator (no signing needed)
- [ ] Distribution workflow uploads to TestFlight internal group first before external
- [ ] Slack/email notification wired up so the team knows when a build lands

---

## Reference Files

For platform-specific setup details:
- **`references/fastlane.md`** — Fastfile structure, lanes, gym/pilot/deliver configuration
- **`references/xcode-cloud.md`** — Workflow YAML, ci_scripts, environment variables, webhooks
- **`references/github-actions.md`** — Full workflow YAML, runner setup, caching, secrets
