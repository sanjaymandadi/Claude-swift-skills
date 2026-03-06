# Swift Skills for Claude Code

A collection of 18 production-ready [Agent Skills](https://support.claude.com/en/articles/12512176-what-are-skills) that teach Claude iOS/macOS development best practices for **Swift 6 / iOS 18+**. Each skill encodes opinionated, battle-tested patterns so Claude produces correct, idiomatic Swift on the first try — with measurable improvements verified against no-skill baselines.

---

## Contents

- [What are Skills?](#what-are-skills)
- [Installation](#installation)
- [Skills](#skills)
- [Benchmarks](#benchmarks)
- [Feedback Loop](#feedback-loop)
- [Contributing](#contributing)
- [License](#license)

---

## What are Skills?

Skills are folders of instructions and resources that Claude loads dynamically when it detects a relevant task. A skill's `SKILL.md` contains:

- **Frontmatter** (`name`, `description`) — the description is what Claude uses to decide when to load the skill
- **Instructions** — patterns, code examples, checklists, and architectural guidance Claude follows when the skill is active

These Swift skills fire automatically when you ask Claude to write networking code, set up authentication, configure Xcode, write tests, or build SwiftUI screens — without needing to prompt Claude explicitly.

---

## Installation

### Claude Code

Add this repository as a plugin marketplace:

```bash
/plugin marketplace add sanjaymandadi/swift-skills
```

Then install:

```bash
/plugin install swift-skills
```

### Manual Installation

Clone and copy any skill folder into your Claude skills directory:

```bash
git clone https://github.com/sanjaymandadi/swift-skills
cp -r swift-skills/swift-networking ~/.claude/skills/
```

Or copy all skills at once:

```bash
cp -r swift-skills/swift-* ~/.claude/skills/
```

---

## Skills

All skills target **Swift 6 / iOS 18+** unless otherwise noted.

| Skill | What it covers |
|---|---|
| [swift-development](./swift-development) | Architecture, services, models, networking, concurrency, persistence — the baseline skill for all Swift code |
| [swift-ui](./swift-ui) | SwiftUI views, layouts, NavigationStack, sheets, TabView, animations, accessibility, Dark Mode |
| [swift-networking](./swift-networking) | URLSession + async/await, type-safe API clients, token refresh interceptors, retry with backoff, multipart uploads |
| [swift-auth](./swift-auth) | Sign in with Apple, OAuth 2.0 + PKCE, session management, Keychain storage, biometric re-auth |
| [swift-error-handling](./swift-error-handling) | Domain error types, ErrorSeverity routing, SwiftUI presentation patterns, retry logic, OSLog |
| [swift-swiftdata](./swift-swiftdata) | @Model, @Query, FetchDescriptor, schema migrations, CloudKit sync, in-memory containers for testing |
| [swift-concurrency](./swift-concurrency) | @MainActor, actor isolation, async let, TaskGroup, Sendable, cancellation, bridging callback APIs |
| [swift-testing](./swift-testing) | XCTest unit/integration tests, protocol-based mocks, async test patterns, XCUITest, snapshot testing |
| [swift-security](./swift-security) | Keychain storage, certificate pinning, data protection classes, biometric auth, ATS configuration |
| [swift-performance](./swift-performance) | Instruments, memory leak detection, CPU/GPU profiling, SwiftUI rendering, startup time, network efficiency |
| [swift-offline-sync](./swift-offline-sync) | Offline-first architecture, LWW/CRDT conflict resolution, background sync, optimistic UI, reachability |
| [swift-push-notifications](./swift-push-notifications) | APNs, rich notifications, notification content/service extensions, deep link from tap, background fetch |
| [swift-storekit](./swift-storekit) | StoreKit 2, product fetching, purchase flow, subscription management, server-side validation |
| [swift-deep-linking](./swift-deep-linking) | Universal Links, custom URL schemes, SwiftUI NavigationStack routing, scene restoration |
| [swift-widgets](./swift-widgets) | WidgetKit, timelines, static/dynamic configuration, interactive widgets, App Intents, Live Activities |
| [swift-xcode-setup](./swift-xcode-setup) | Project structure, build configurations, xcconfig files, SPM, code signing, entitlements, Info.plist |
| [swift-cicd](./swift-cicd) | Fastlane lanes, Xcode Cloud workflows, GitHub Actions pipelines for build/test/distribution |
| [swift-appstore](./swift-appstore) | App Store Connect, metadata, screenshots, App Review guidelines, privacy manifests, TestFlight |

---

## Benchmarks

Each skill was evaluated by running the same prompt through Claude **with the skill** and **without the skill**, then grading the output against objective assertions. Pass rates are averaged across 8 independent runs (2 eval prompts × 4 assertions each) per skill.

> **Methodology:** Eval prompts are realistic developer tasks (not toy examples). Assertions check for specific Swift patterns the skill teaches — patterns that are commonly missed without guidance. All runs were performed on `claude-sonnet-4-6`.

| Skill | With Skill | Without Skill | Delta | Key failure without skill |
|---|:---:|:---:|:---:|---|
| **swift-offline-sync** | 100% | 63% | **+38pp** | Missing CRDT conflict resolution; no background sync |
| **swift-xcode-setup** | 100% | 63% | **+38pp** | Target membership used for shared code (causes duplicate symbols); missing `Base.xcconfig` inheritance |
| **swift-security** | 100% | 75% | **+25pp** | Credentials stored in UserDefaults instead of Keychain; missing data protection class |
| **swift-error-handling** | 100% | 75% | **+25pp** | Raw HTTP status codes in user-facing error messages; no exponential backoff retry |
| **swift-performance** | 100% | 88% | **+13pp** | Missing Instruments workflow; optimization guesses without profiling first |
| **swift-swiftdata** | 100% | 88% | **+13pp** | Recommended lightweight migration where custom migration (with `didMigrate`) was required |
| **swift-auth** | 100% | 88% | **+13pp** | `client_secret` embedded client-side in PKCE flow (security vulnerability) |
| **swift-ui** | 100% | 88% | **+13pp** | `[Route]` typed array instead of `NavigationPath`; missing `@MainActor` on Router |
| **swift-testing** | 100% | 88% | **+13pp** | Non-standard test naming; `XCTestExpectation` used where `async throws` was cleaner |
| **swift-development** | 100% | 88% | **+13pp** | `@Observable` (iOS 17+) used instead of `@Published`/`ObservableObject` — newer but breaks injection contract |
| **swift-networking** | 100% | 100% | 0 | — |
| **swift-concurrency** | 100% | 100% | 0 | — |
| **swift-push-notifications** | 100% | 100% | 0 | — |
| **swift-storekit** | 100% | 100% | 0 | — |
| **swift-deep-linking** | 100% | 100% | 0 | — |
| **swift-widgets** | 100% | 100% | 0 | — |
| **swift-cicd** | 100% | 100% | 0 | — |
| **swift-appstore** | 100% | 100% | 0 | — |

**Overall (18 skills):** Skills passed 100% across all 144 assertions. Baseline without skills: 93.1% (134/144). Aggregate improvement: **+6.9pp**.

The delta varies significantly by domain. Skills covering security, project setup, and offline architecture show the largest gains — these are areas where best practice diverges most from "reasonable defaults."

---

## Feedback Loop

Each skill includes a `FEEDBACK.md` file for logging issues you discover during real app development. This creates a continuous improvement cycle:

```
# Feedback Log
## 2026-03-15 — SwiftData migration recommendation was wrong
**Type:** Incorrect guidance
**Context:** Adding a new non-optional property to an @Model
**What the skill said:** Use lightweight migration
**What was actually correct:** Custom migration with VersionedSchema was required
**Suggested fix:** Add guidance on when lightweight migration fails
```

**When you have 3+ entries**, ask Claude:

> "I've logged some issues in swift-swiftdata/FEEDBACK.md — can you consolidate them into improvements and re-run evals?"

Claude will update the skill and run a new iteration to verify the fixes. This turns production bugs into permanent skill improvements.

---

## Contributing

Contributions welcome. The most valuable contributions are:

1. **Real-world failures** — if a skill gives wrong guidance on an actual project, open an issue with the prompt and what the correct answer was
2. **New eval prompts** — realistic tasks that expose gaps in the skill's coverage (add to `evals/evals.json`)
3. **New skills** — follow the template below

### Skill Template

```markdown
---
name: swift-<domain>
description: >
  <What it does>. ALWAYS consult this skill when the user mentions
  <trigger phrases>. Covers <topics>. Does NOT cover <exclusions>.
---

# <Domain> Best Practices (Swift 6 / iOS 18+)

## Ask Clarifying Questions First
...

## Core Patterns
...

## Pre-Submit Checklist
- [ ] ...
```

### Running Evals

Evals require Claude Code with subagent support:

```bash
# Install skill-creator plugin
/plugin install skill-creator@anthropic-agent-skills

# Then ask Claude:
# "Run evals for swift-<skill-name>"
```

---

## License

Apache 2.0 — see [LICENSE](./LICENSE).

---

*Built with [Claude Code](https://claude.ai/download) using the [skill-creator](https://github.com/anthropics/skills) skill.*
