# App Review Guidelines Reference

Expanded details on common rejection reasons, appeals, expedited review, and category-specific rules.

---

## The Review Process

1. **Submit** — Build is uploaded; metadata is saved; you click "Submit for Review"
2. **Waiting for Review** — Typically 24–48 hours; can be 1–3 days for first-time submissions
3. **In Review** — A reviewer is actively examining your app (usually 1–4 hours in this state)
4. **Approved / Rejected** — You get an email; rejections include the guideline violated

**Average review time** (2024): ~24 hours for updates, ~48 hours for new apps. Holiday periods are slower.

---

## Guideline 2: Performance

### 2.1 App Completeness
The most common rejection. Apps must be fully functional — no placeholder content, broken features, or links to pages that don't exist.

- **Demo accounts**: If login is required, provide working demo credentials in the Notes to Reviewer field. If you can't share credentials (e.g., healthcare), explain why and show what the reviewer can test.
- **Beta/test indicators**: Remove any "beta", "test", or "debug" UI elements before submitting.
- **Crash on launch**: Test on a physical device with the exact build you're submitting. Simulator behavior can differ.

### 2.3 Accurate Metadata
Screenshots and descriptions must match what's actually in the app at submission time.

- Don't show features you haven't shipped yet
- Don't show a different UI in screenshots than what's in the build
- App previews (videos) must show the app's actual UI, not animated mockups
- Don't include competitor names in keywords or description (except honest comparisons)

---

## Guideline 3: Business

### 3.1 Payments
This is Apple's most enforced area:

- **Digital goods** (subscriptions, unlockable features, virtual currency, premium content) **must** use StoreKit in-app purchases
- **Physical goods** and **real-world services** (taxi, food delivery, booking) can use any payment method
- **Web links to purchase**: You cannot link to a website to purchase what could be an in-app purchase, even in a "more affordable" context. Exception: US apps can link to external purchase options after the Epic v. Apple ruling (check latest App Store guidelines for current status)
- **Consumable IAP**: Must be used within the app; can't be a workaround for subscriptions

### 3.1.1 In-App Purchase
- All IAP must be described accurately in the App Store listing
- Free trials must clearly disclose when billing starts and the price
- Subscriptions must show price, duration, and cancellation terms before purchase

---

## Guideline 4: Design

### 4.2 Minimum Functionality
Apps that are too simple (e.g., just a website wrapper, a single image, or a static HTML page) get rejected as having "limited functionality."

- Web view wrappers: Fine if the app adds mobile-specific value (offline, notifications, native UI). A pure web view with no other functionality will be rejected.
- Static content: Acceptable if there's enough content and it's well-organized. Single-page "card" apps are borderline.

### 4.3 Spam
Submitting many near-identical apps is rejected as spam. If you have a templated product for multiple clients, each must have genuinely different content/functionality.

### 4.8 Sign in with Apple
**Required if**: Your app offers any third-party sign-in (Google, Facebook, Twitter, etc.).
Not required for: Apps using the company's own authentication system (email + password), enterprise apps, or apps that don't support user accounts.

The Sign in with Apple implementation must:
- Be equally prominent to other login options (same visual weight button)
- Not be hidden or presented as less desirable than other options
- Work correctly — reviewers test it

---

## Guideline 5: Legal

### 5.1.1 Privacy Policy
Required for any app that collects any data — even if it's just device identifiers for crash reporting. The URL must:
- Be live and accessible during review
- Actually describe what data is collected and how it's used
- Be in the same language as the app's primary language

### 5.1.2 Data Collection and Storage
- Request only the permissions you actually use
- Request permissions contextually (at the moment you need them, not on launch)
- If you collect data, explain it in your privacy manifest and NSUsageDescription strings

### 5.3 Gaming, Gambling, and Lotteries
- Real-money gambling requires special approval and geographic restrictions
- "Prize" features (win real money, gift cards, etc.) have extra requirements
- Even simulated gambling (casino games with no real money) requires age rating 17+

---

## Expedited Review

Available for:
- Bug fixes that affect all users
- Critical security vulnerabilities
- Legal orders requiring urgent changes
- Significant user impact issues

How to request:
1. App Store Connect → Contact Us → App Review → Request Expedited Review
2. Explain clearly why it's urgent — be specific about user impact
3. Don't abuse this; excessive requests get denied

Expedited reviews typically complete within 24 hours, sometimes same day.

---

## Appealing a Rejection

If you believe the rejection is wrong:

1. **Resolution Center** (App Store Connect → App → App Review → Resolution Center)
   - Reply directly to the reviewer with your explanation
   - Attach screenshots or videos if your feature works correctly
   - Keep it factual and professional; don't argue the guideline, explain your implementation

2. **App Review Board** (for escalations)
   - After a back-and-forth that isn't resolving, you can escalate
   - App Store Connect → Contact Us → App Review → Request for App Review Board
   - Takes longer (up to a week); use for genuine disagreements on guideline interpretation

3. **What works:**
   - Clear, concise explanations with evidence (screen recordings)
   - Referencing the specific guideline and explaining how you comply
   - Asking clarifying questions if the rejection is vague

4. **What doesn't work:**
   - Arguing that competitors do the same thing
   - Repeatedly resubmitting without making changes
   - Threatening legal action (it just slows things down)

---

## Category-Specific Rules

### Healthcare & Medical
- Apps making medical claims or providing diagnosis need FDA clearance in the US
- Apps that "claim to treat" anything get rejected without clinical evidence
- HealthKit integration requires a clear health purpose
- Mental health apps: cannot claim to replace licensed therapy

### Finance
- Apps involving real money transfer need appropriate licenses
- Cryptocurrency apps: can display prices and allow portfolio tracking; actual exchange/trading requires approval
- Lending apps: must disclose APR, fees, and terms clearly (especially in certain regions)

### Kids (Age Rating 0–5 or 6–8)
- No behavioral advertising
- No third-party analytics that collect data
- No social features
- No external links without parental gate
- Stricter content review

### VPN / Network Extensions
- Must have a clear privacy policy about what data is transmitted
- Must declare what the VPN is for (privacy, security, corporate, parental controls)
- Cannot be used for ad injection

### Social Networking
- Must have robust content moderation and reporting mechanisms
- Must not aggregate contact lists without explicit permission
- Minimum functionality requirement is stricter (must provide real community value)

---

## Notes to Reviewer: Templates

### For apps requiring login:
```
Demo Account:
Username: reviewer@example.com
Password: AppReview2024!

Steps to test core features:
1. Log in with the credentials above
2. Tap the "+" button to create a new entry
3. The main feature is on the "Dashboard" tab
```

### For apps with in-app purchases:
```
This app uses StoreKit sandbox. To test purchases:
1. Use the sandbox test account: sandbox@example.com / TestPass123!
2. All purchases in sandbox are free and can be tested without charge
3. Subscription renews every 5 minutes in sandbox (vs. monthly in production)
```

### For apps with hardware dependencies:
```
This app connects to Bluetooth devices. If a device is not available during review,
all core features are accessible in demo mode — tap "Continue without device" on the
pairing screen. The full feature set requires the companion hardware (Model XYZ).
```

### For apps using sensitive permissions:
```
Camera permission is required for the document scanning feature (the "Scan" button
on the main screen). The app does not store or transmit photos — they are processed
locally for OCR only.
```
