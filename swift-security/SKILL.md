---
name: swift-security
description: >
  iOS security best practices for Swift 6 / iOS 18+ apps: Keychain storage, certificate pinning,
  data protection classes, biometric authentication, secure coding patterns, and App Transport
  Security. ALWAYS consult this skill before storing credentials or sensitive data, implementing
  login/biometrics, making network requests that need pinning, handling encryption, or asking about
  security review. Triggers on: "store token securely", "use Face ID / Touch ID", "add certificate
  pinning", "keychain access", "data protection", "encrypt user data", "secure my API calls",
  "biometric authentication", "SecureEnclave", "prevent jailbreak detection bypass", or any
  question about iOS security or secure coding.
---

# iOS Security (Swift 6 / iOS 18+)

This skill covers the security primitives every iOS app should use correctly: Keychain, data
protection, biometrics, certificate pinning, and defensive secure-coding patterns. Poor choices
here cause real-world data breaches; the guidance below reflects Apple's current recommendations
and the iOS security model.

---

## Clarifying Questions

Before giving specific advice, ask:
1. What kind of data needs protecting? (tokens, passwords, PII, health data, payment info)
2. What iOS deployment target? (some APIs require iOS 16+/17+)
3. Is this a new implementation or auditing existing code?

---

## Keychain Storage

The Keychain is the **only** correct place to store secrets (tokens, passwords, private keys).
Never store secrets in `UserDefaults`, files, or Core Data without additional encryption.

### Recommended Keychain Attributes

```swift
import Security

struct KeychainItem {
    static func save(_ data: Data, service: String, account: String) throws {
        let query: [CFString: Any] = [
            kSecClass: kSecClassGenericPassword,
            kSecAttrService: service,
            kSecAttrAccount: account,
            kSecValueData: data,
            // Accessible only when device is unlocked; not backed up to iCloud
            kSecAttrAccessible: kSecAttrAccessibleWhenUnlockedThisDeviceOnly
        ]
        let status = SecItemAdd(query as CFDictionary, nil)
        if status == errSecDuplicateItem {
            try update(data, service: service, account: account)
        } else if status != errSecSuccess {
            throw KeychainError.unhandledError(status: status)
        }
    }

    static func load(service: String, account: String) throws -> Data {
        let query: [CFString: Any] = [
            kSecClass: kSecClassGenericPassword,
            kSecAttrService: service,
            kSecAttrAccount: account,
            kSecReturnData: true,
            kSecMatchLimit: kSecMatchLimitOne
        ]
        var result: AnyObject?
        let status = SecItemCopyMatching(query as CFDictionary, &result)
        guard status == errSecSuccess, let data = result as? Data else {
            throw KeychainError.itemNotFound
        }
        return data
    }

    static func delete(service: String, account: String) throws {
        let query: [CFString: Any] = [
            kSecClass: kSecClassGenericPassword,
            kSecAttrService: service,
            kSecAttrAccount: account
        ]
        let status = SecItemDelete(query as CFDictionary)
        guard status == errSecSuccess || status == errSecItemNotFound else {
            throw KeychainError.unhandledError(status: status)
        }
    }
}

enum KeychainError: Error {
    case itemNotFound
    case unhandledError(status: OSStatus)
}
```

### Keychain Accessibility Values (choose carefully)

| Value | When accessible | iCloud backup |
|---|---|---|
| `kSecAttrAccessibleWhenUnlockedThisDeviceOnly` | Only when unlocked | No — **prefer this** |
| `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` | After first unlock (good for background tasks) | No |
| `kSecAttrAccessibleWhenPasscodeSetThisDeviceOnly` | Only when device has passcode | No |
| `kSecAttrAccessibleAlways` | Always | Yes — **avoid** |

Never use `kSecAttrAccessibleAlways` or any non-`ThisDeviceOnly` variant for sensitive data.

---

## Data Protection Classes

iOS encrypts files using hardware keys tied to the device passcode. Set the correct protection
class on any file containing sensitive data:

```swift
// When creating a file
let attributes: [FileAttributeKey: Any] = [
    .protectionKey: FileProtectionType.completeUnlessOpen
]
try FileManager.default.setAttributes(attributes, ofItemAtPath: path)
```

| Class | When readable | Use for |
|---|---|---|
| `.complete` | Only when unlocked | Most sensitive files |
| `.completeUnlessOpen` | Unlocked + files already open when locked | Files written in background |
| `.completeUntilFirstUserAuthentication` | After first unlock | Background-accessible data |
| `.none` | Always | Non-sensitive only |

For Core Data, set the store's file protection in the persistent store description:
```swift
description.setOption(FileProtectionType.complete as NSObject,
                      forKey: NSPersistentStoreFileProtectionKey)
```

---

## Biometric Authentication (Face ID / Touch ID)

Use `LocalAuthentication` for biometric gates. Store the actual secret in Keychain; biometrics
just control access to it.

```swift
import LocalAuthentication

func authenticateWithBiometrics() async throws {
    let context = LAContext()
    var error: NSError?

    guard context.canEvaluatePolicy(.deviceOwnerAuthenticationWithBiometrics,
                                    error: &error) else {
        throw AuthError.biometricsUnavailable(error)
    }

    try await context.evaluatePolicy(
        .deviceOwnerAuthenticationWithBiometrics,
        localizedReason: "Authenticate to access your account"
    )
}
```

**Keychain + Biometrics (SecureEnclave-backed):**
```swift
let access = SecAccessControlCreateWithFlags(
    nil,
    kSecAttrAccessibleWhenUnlockedThisDeviceOnly,
    [.biometryCurrentSet, .privateKeyUsage],  // Invalidates if biometrics change
    nil
)!

let query: [CFString: Any] = [
    kSecClass: kSecClassGenericPassword,
    kSecAttrAccessControl: access,
    kSecUseAuthenticationContext: LAContext(),
    // ...
]
```

Use `.biometryCurrentSet` (not `.biometryAny`) so the key is invalidated if the user adds new
biometrics — this prevents a new fingerprint from unlocking existing secrets.

**Info.plist:** Add `NSFaceIDUsageDescription` with a user-visible reason.

---

## Certificate Pinning

Pinning protects against rogue CAs and MITM attacks. Use URLSession's challenge-based delegate.
Pin the **public key** (not the full certificate) so you survive certificate renewals.

```swift
final class PinnedSessionDelegate: NSObject, URLSessionDelegate {
    // SHA-256 of the server's SubjectPublicKeyInfo (DER-encoded)
    private let pinnedPublicKeyHash = "base64-encoded-sha256-hash-here"

    func urlSession(
        _ session: URLSession,
        didReceive challenge: URLAuthenticationChallenge,
        completionHandler: @escaping (URLSession.AuthChallengeDisposition, URLCredential?) -> Void
    ) {
        guard challenge.protectionSpace.authenticationMethod == NSURLAuthenticationMethodServerTrust,
              let serverTrust = challenge.protectionSpace.serverTrust,
              let certificate = SecTrustCopyCertificateChain(serverTrust)?
                  .first as? SecCertificate else {
            completionHandler(.cancelAuthenticationChallenge, nil)
            return
        }

        // Extract public key and hash it
        if let publicKey = SecCertificateCopyKey(certificate),
           let publicKeyData = SecKeyCopyExternalRepresentation(publicKey, nil) as Data?,
           publicKeyData.sha256Base64() == pinnedPublicKeyHash {
            completionHandler(.useCredential, URLCredential(trust: serverTrust))
        } else {
            completionHandler(.cancelAuthenticationChallenge, nil)
        }
    }
}

extension Data {
    func sha256Base64() -> String {
        import CryptoKit
        return Data(SHA256.hash(data: self)).base64EncodedString()
    }
}
```

**Best practices:**
- Pin at least 2 public keys (primary + backup) to avoid bricking users during key rotation
- Consider `TrustKit` for production apps — it handles backup pins, reporting, and expiry
- Never pin in development builds (breaks Charles/Proxyman)

---

## App Transport Security (ATS)

ATS is on by default. Don't disable it globally. If you need exceptions (e.g., for a third-party
SDK that uses HTTP), add per-domain exceptions in Info.plist:

```xml
<key>NSAppTransportSecurity</key>
<dict>
    <!-- Never do this in production: -->
    <!-- <key>NSAllowsArbitraryLoads</key><true/> -->

    <!-- Per-domain exception instead: -->
    <key>NSExceptionDomains</key>
    <dict>
        <key>legacy-api.example.com</key>
        <dict>
            <key>NSExceptionAllowsInsecureHTTPLoads</key>
            <true/>
            <key>NSIncludesSubdomains</key>
            <false/>
        </dict>
    </dict>
</dict>
```

App Review scrutinizes `NSAllowsArbitraryLoads` — expect questions if you use it.

---

## Secure Coding Patterns

### Never log sensitive data
```swift
// Bad
print("Token: \(authToken)")
Logger().debug("User password: \(password)")

// Good — use privacy labels
Logger().debug("Auth succeeded for user: \(userID, privacy: .public)")
Logger().debug("Token value: \(authToken, privacy: .private)")
```

### Clear sensitive data from memory
Swift strings and Data are value types (copy-on-write), making them hard to reliably zero.
For truly sensitive values (encryption keys, passwords before hashing):
```swift
// Use CryptoKit's SymmetricKey — it zeroes memory on deinit
let key = SymmetricKey(size: .bits256)
```

### Protect against screenshot / screen recording
```swift
// In SceneDelegate or WindowGroup body:
func sceneWillResignActive(_ scene: UIScene) {
    window?.isHidden = true  // Prevents app switcher screenshots
}
func sceneDidBecomeActive(_ scene: UIScene) {
    window?.isHidden = false
}
```

### Validate deep link / URL scheme inputs
```swift
// Never trust incoming URL parameters without validation
func handle(url: URL) {
    guard let components = URLComponents(url: url, resolvingAgainstBaseURL: false),
          let path = components.path.addingPercentEncoding(
              withAllowedCharacters: .urlPathAllowed),
          allowedPaths.contains(path) else {
        return  // Reject unexpected URLs
    }
    // ...
}
```

### Avoid storing sensitive data in `UserDefaults`
UserDefaults are stored as a plaintext plist in the app sandbox — readable if the device is
jailbroken. Use Keychain for anything that must stay secret.

---

## Jailbreak / Debug Detection (Optional)

If your app handles high-value transactions (banking, payments), you may want to detect
jailbroken or debugged environments. Be aware this is defense-in-depth, not a guarantee:

```swift
func isEnvironmentCompromised() -> Bool {
    #if targetEnvironment(simulator)
    return false  // Always false in simulator
    #else
    let suspiciousPaths = ["/Applications/Cydia.app", "/usr/sbin/sshd", "/bin/bash"]
    return suspiciousPaths.contains(where: { FileManager.default.fileExists(atPath: $0) })
    #endif
}
```

---

## Security Checklist

- [ ] Secrets stored in Keychain with `ThisDeviceOnly` accessibility
- [ ] Sensitive files use `.complete` or `.completeUnlessOpen` data protection
- [ ] Biometric auth uses `.biometryCurrentSet` (not `.biometryAny`)
- [ ] Certificate pinning in place (or TrustKit configured)
- [ ] No `NSAllowsArbitraryLoads` in ATS config
- [ ] No sensitive values in logs (use `privacy: .private`)
- [ ] `NSFaceIDUsageDescription` in Info.plist
- [ ] Deep link / URL inputs validated before use
- [ ] Screen content hidden in app switcher if needed
