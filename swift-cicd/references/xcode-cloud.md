# Xcode Cloud Reference

Xcode Cloud is Apple's built-in CI/CD system, managed entirely from Xcode and App Store Connect.
No external runner infrastructure needed. Free tier: 25 compute hours/month. Integrates natively
with TestFlight, App Store, and Xcode's build system.

---

## When to choose Xcode Cloud

Good fit when:
- You're a solo dev or small team without existing CI infrastructure
- Your project uses GitHub, GitLab, or Bitbucket (all supported)
- You want zero infrastructure maintenance
- You're fine with Apple's fixed macOS/Xcode environment (no custom toolchains)

Not a great fit when:
- You need custom CI steps not expressible in `ci_scripts` shell scripts
- You have non-iOS targets (Android, backend) that must share the same pipeline
- You need runs faster than Xcode Cloud's queuing allows at peak times
- You require on-prem or self-hosted runners for compliance reasons

---

## Setting Up Xcode Cloud

### In Xcode

1. **Product menu → Xcode Cloud → Create Workflow**
2. Sign in with your Apple ID (must have App Store Connect access)
3. Grant Xcode Cloud access to your source code repository
4. Configure the workflow (see below)

### First workflow: test on PR

Xcode Cloud creates a default workflow. Customize it:

- **Name**: "PR Tests"
- **Restrictions**: Run on any branch change, or restrict to pull requests
- **Environment**: Choose Xcode version (always pin a specific version, not "Latest Release" — it changes)
- **Actions**: Add → Test → select your scheme → choose simulators
- **Post-actions**: None for PR workflows (keep them fast)

---

## Workflow Configuration

Workflows are configured in App Store Connect (appstoreconnect.apple.com → Xcode Cloud) or
from within Xcode (Product → Xcode Cloud → Manage Workflows).

### Recommended workflows

**1. PR Test Workflow**
- Trigger: Branch changes on any branch with an open PR (or use "Start condition: Pull Request")
- Actions: Test (unit + UI)
- No archive, no distribution

**2. Nightly Beta**
- Trigger: Schedule (nightly) on `main` or `develop`
- Actions: Build → Archive → TestFlight (internal group)
- Post-action: Notify via Slack webhook (via `ci_post_xcodebuild.sh`)

**3. Release**
- Trigger: Tag matching `v*.*.*`
- Actions: Archive → App Store (submit for review)
- Requires manual trigger confirmation if set to manual

---

## ci_scripts — Custom Build Steps

Xcode Cloud runs shell scripts at defined lifecycle points. Place them in `ci_scripts/` at the
repo root (alongside `.xcodeproj`).

```
MyApp/
├── MyApp.xcodeproj
├── ci_scripts/
│   ├── ci_pre_xcodebuild.sh    # Runs before every build action
│   ├── ci_post_xcodebuild.sh   # Runs after every build action
│   └── ci_post_clone.sh        # Runs once after repo clone (install tools)
└── ...
```

Each script must be executable:
```bash
chmod +x ci_scripts/ci_pre_xcodebuild.sh
```

### ci_post_clone.sh — Install dependencies

```bash
#!/bin/zsh
set -e

# Install Homebrew packages (Xcode Cloud runners have Homebrew available)
brew install swiftlint

# Install Ruby gems via Bundler (if using Fastlane for some steps)
gem install bundler
bundle install
```

### ci_pre_xcodebuild.sh — Set build number

```bash
#!/bin/zsh
set -e

# Use CI_BUILD_NUMBER provided by Xcode Cloud
BUILD_NUMBER=$CI_BUILD_NUMBER
xcrun agvtool new-version -all $BUILD_NUMBER
echo "Build number set to $BUILD_NUMBER"
```

### ci_post_xcodebuild.sh — Slack notification

```bash
#!/bin/zsh
set -e

# Only notify on successful TestFlight distribution
if [[ "$CI_XCODEBUILD_ACTION" == "archive" && "$CI_XCODEBUILD_EXIT_CODE" == "0" ]]; then
  VERSION=$(xcrun agvtool mvers -terse1)
  BUILD=$CI_BUILD_NUMBER
  curl -s -X POST "$SLACK_WEBHOOK_URL" \
    -H 'Content-type: application/json' \
    --data "{\"text\":\"New build uploaded to TestFlight: v${VERSION} (${BUILD})\"}"
fi
```

---

## Environment Variables

### Built-in variables (always available)

| Variable | Description |
|---|---|
| `CI` | Set to `TRUE` in all CI environments |
| `CI_PRODUCT` | Product name |
| `CI_WORKSPACE` | Path to the workspace |
| `CI_SCHEME` | Active scheme |
| `CI_XCODE_PROJECT` | Path to `.xcodeproj` |
| `CI_BUILD_NUMBER` | Unique monotonically increasing build number |
| `CI_BRANCH` | Branch name |
| `CI_TAG` | Tag name (if triggered by tag) |
| `CI_PULL_REQUEST_NUMBER` | PR number (if triggered by PR) |
| `CI_XCODEBUILD_ACTION` | Current action: `build`, `test`, `archive` |
| `CI_XCODEBUILD_EXIT_CODE` | Exit code of the xcodebuild action |
| `CI_TESTFLIGHT_BUILD_NUMBER` | Build number after TestFlight upload |

### Custom secrets

Add secrets in **App Store Connect → Xcode Cloud → your workflow → Environment → Environment Variables**.

Mark them as "Secret" to encrypt them at rest and hide them from logs.

Access in scripts like any environment variable: `$MY_SECRET_KEY`

**Common secrets to configure:**
- `SLACK_WEBHOOK_URL` — for build notifications
- `SENTRY_AUTH_TOKEN` — for uploading dSYMs to Sentry
- `DATADOG_API_KEY` — for any monitoring integrations

Note: Xcode Cloud handles code signing automatically using App Store Connect. You don't need
`MATCH_PASSWORD` or manual certificates — it manages provisioning profiles natively.

---

## Code Signing in Xcode Cloud

Xcode Cloud integrates directly with App Store Connect to manage signing:

1. It automatically creates development and distribution certificates
2. Provisioning profiles are created/refreshed automatically
3. No `fastlane match` needed

**Requirements:**
- Your App Store Connect account must have "App Manager" or "Admin" role
- All bundle IDs used by your app must be registered in App Store Connect
- Capabilities that require portal registration (push notifications, associated domains) must be
  enabled on the App ID before Xcode Cloud can build

If you're getting signing failures in Xcode Cloud:
1. Check that bundle IDs match exactly (including staging/debug suffixes)
2. Ensure all capabilities are enabled on the App ID in the developer portal
3. Re-run the workflow — Xcode Cloud sometimes needs a second attempt after portal changes

---

## TestFlight Distribution

In a workflow's post-action:
1. Add **TestFlight Internal Testing** post-action → select an internal group
2. (Optional) Add **TestFlight External Testing** → triggers external review process
3. (Optional) Add **App Store** → submits directly for review

Xcode Cloud handles the upload automatically after a successful archive action.

---

## Webhook Integration

Notify external services (Slack, Jira, etc.) when a build completes:

1. App Store Connect → Xcode Cloud → Settings → Webhooks
2. Add webhook URL — Xcode Cloud will POST a JSON payload on each build event
3. Or use `ci_post_xcodebuild.sh` for more fine-grained control

---

## Troubleshooting

| Problem | Fix |
|---|---|
| "Unable to access source code repository" | Re-grant access in Xcode Cloud settings; check repo permissions |
| Build uses wrong Xcode version | Pin the Xcode version in workflow settings; don't use "Latest Release" |
| Signing fails with "No matching provisioning profile" | Ensure bundle ID is registered in portal; enable required capabilities on App ID |
| `ci_scripts` not running | Check file is executable (`chmod +x`); verify it's in `ci_scripts/` at repo root |
| Environment variable not found | Secret marked as "Secret" — confirm the name matches exactly (case-sensitive) |
| "Maximum compute hours exceeded" | Free tier is 25 hours/month; upgrade or reduce workflow frequency |
| Tests time out | Increase timeout in workflow settings; split UI tests into separate workflow |
