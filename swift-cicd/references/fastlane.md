# Fastlane Reference

Fastlane is a Ruby-based automation toolkit for iOS (and Android). It runs locally or on any
CI runner. The core tools relevant for iOS: `match` (certificates), `gym` (build), `pilot`
(TestFlight), and `deliver` (App Store submission).

---

## Installation

```bash
# Recommended: use Bundler to lock the fastlane version
gem install bundler
bundle init
echo 'gem "fastlane"' >> Gemfile
bundle install

# Run fastlane via Bundler (always)
bundle exec fastlane <lane>
```

Commit `Gemfile` and `Gemfile.lock` so CI uses the exact same version.

---

## Project Structure

```
MyApp/
├── fastlane/
│   ├── Fastfile          # Lane definitions
│   ├── Matchfile         # match configuration
│   ├── Appfile           # App ID and Apple ID defaults
│   └── Deliverfile       # (optional) deliver metadata defaults
├── Gemfile
└── Gemfile.lock
```

---

## Appfile

```ruby
app_identifier("com.company.app")
apple_id("dev@company.com")            # Your Apple ID or CI service account
itc_team_id("123456789")              # App Store Connect team ID
team_id("ABCDE12345")                 # Apple Developer team ID
```

Find `itc_team_id` and `team_id` in App Store Connect → Users → your account.

---

## Fastfile Structure

```ruby
# fastlane/Fastfile

default_platform(:ios)

platform :ios do

  before_all do
    # Runs before every lane
    ensure_git_status_clean  # fail fast if there are uncommitted changes
  end

  # ── Tests ──────────────────────────────────────────────────────────────────

  desc "Run unit and UI tests on the simulator"
  lane :test do
    run_tests(
      scheme: "MyApp",
      devices: ["iPhone 16"],
      result_bundle: true,
      output_directory: "fastlane/test_output",
      output_files: "report.junit"
    )
  end

  # ── TestFlight ─────────────────────────────────────────────────────────────

  desc "Build and upload to TestFlight"
  lane :beta do
    setup_ci if ENV["CI"]          # Configures keychain for CI environments

    api_key = app_store_connect_api_key(
      key_id: ENV["APP_STORE_CONNECT_API_KEY_ID"],
      issuer_id: ENV["APP_STORE_CONNECT_API_KEY_ISSUER_ID"],
      key_content: Base64.decode64(ENV["APP_STORE_CONNECT_API_KEY_CONTENT"])
    )

    match(type: "appstore", readonly: true, api_key: api_key)

    increment_build_number(
      build_number: sh("git rev-list --count HEAD").strip
    )

    gym(
      scheme: "MyApp",
      configuration: "Release",
      export_method: "app-store",
      output_directory: "build",
      output_name: "MyApp.ipa"
    )

    pilot(
      api_key: api_key,
      ipa: "build/MyApp.ipa",
      skip_waiting_for_build_processing: true,   # Don't wait (saves CI time)
      distribute_external: false,                # Internal testers only first
      notify_external_testers: false
    )
  end

  # ── App Store ──────────────────────────────────────────────────────────────

  desc "Submit to App Store for review"
  lane :release do |options|
    beta                  # Reuse the beta lane for build + upload

    deliver(
      submit_for_review: true,
      automatic_release: false,         # Manual release after approval
      force: true,                      # Skip HTML preview
      skip_screenshots: true,           # Manage screenshots in ASC manually
      skip_metadata: options[:skip_metadata] || false,
      submission_information: {
        add_id_info_uses_idfa: false
      }
    )

    # Tag the release
    version = get_version_number(xcodeproj: "MyApp.xcodeproj")
    build   = get_build_number(xcodeproj: "MyApp.xcodeproj")
    add_git_tag(tag: "v#{version}(#{build})")
    push_git_tags
  end

  # ── Utilities ──────────────────────────────────────────────────────────────

  after_all do |lane|
    slack(
      message: "#{lane} completed successfully!",
      slack_url: ENV["SLACK_WEBHOOK_URL"]
    ) if ENV["SLACK_WEBHOOK_URL"]
  end

  error do |lane, exception|
    slack(
      message: "#{lane} failed: #{exception.message}",
      success: false,
      slack_url: ENV["SLACK_WEBHOOK_URL"]
    ) if ENV["SLACK_WEBHOOK_URL"]
  end

end
```

---

## fastlane match

### Initial Setup

```bash
# Interactive setup — only run once, stores config in Matchfile
bundle exec fastlane match init

# Generate and store certificates (run locally, commits to certs repo)
bundle exec fastlane match development
bundle exec fastlane match appstore
```

### Matchfile

```ruby
git_url("https://github.com/your-org/ios-certs")
storage_mode("git")
type("appstore")
app_identifier(["com.company.app", "com.company.app.staging"])  # multiple bundle IDs
username("ci@company.com")
```

### CI usage

```ruby
# In Fastfile (CI reads certs, doesn't push new ones)
match(type: "appstore", readonly: true)
```

CI needs:
- `MATCH_PASSWORD` — the passphrase used when running `match init`
- Read access to the certs repo (GitHub deploy key or personal access token)

### Nuke and re-create (if certs are broken)

```bash
# Revoke all certs + profiles of a type and re-create
bundle exec fastlane match nuke appstore
bundle exec fastlane match appstore
```

Only do this if you're sure no other apps are using those certificates.

---

## gym (build)

Key options:

| Option | Description |
|---|---|
| `scheme` | Xcode scheme name |
| `configuration` | `Debug`, `Staging`, `Release` |
| `export_method` | `app-store`, `ad-hoc`, `development`, `enterprise` |
| `xcargs` | Extra xcodebuild arguments |
| `clean` | Clean before build (slower but reliable on CI) |
| `output_directory` | Where to put the `.ipa` and `.dSYM` |
| `include_symbols` | Include dSYM for crash symbolication |

```ruby
gym(
  scheme: "MyApp",
  configuration: "Release",
  export_method: "app-store",
  clean: true,
  include_symbols: true,
  output_directory: "build",
  xcargs: "SWIFT_STRICT_CONCURRENCY=complete"
)
```

---

## pilot (TestFlight)

Key options:

| Option | Description |
|---|---|
| `skip_waiting_for_build_processing` | Don't wait for Apple's processing (recommended for CI) |
| `distribute_external` | Whether to distribute to external testers automatically |
| `groups` | TestFlight group names to distribute to |
| `changelog` | What's new text (shown in TestFlight) |
| `beta_app_feedback_email` | Email for feedback |

```ruby
pilot(
  api_key: api_key,
  changelog: sh("git log -1 --pretty=%B").strip,
  groups: ["Internal QA"],
  distribute_external: true,
  notify_external_testers: true
)
```

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `bundle exec` not found | `gem install bundler` |
| match fails with "No certificate found" | Run `match appstore` locally to create; push to certs repo |
| "Your password has incorrect format" | Use App Store Connect API key instead of Apple ID |
| gym fails with "Code signing error" | Ensure `match --readonly` ran before gym; check `MATCH_PASSWORD` |
| "Two-factor auth required" | Apple ID auth won't work headlessly; use API key for all distribution actions |
| Keychain prompt appears on CI | Add `setup_ci` call before match; creates a temporary keychain |
