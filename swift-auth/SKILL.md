---
name: swift-auth
description: >
  Authentication flows for Swift 6 / iOS 18+ apps: Sign in with Apple (required by App Store
  when offering any third-party login), OAuth 2.0 with PKCE via ASWebAuthenticationSession,
  session management with token storage in Keychain, biometric re-authentication gate,
  sign-out and token revocation, and auth-gated SwiftUI navigation. ALWAYS consult this skill
  when the user asks about login, authentication, Sign in with Apple, OAuth, social login,
  session management, token storage, biometric auth gate, sign-out, or protecting routes behind
  auth. Triggers on: "sign in with Apple", "OAuth", "login flow", "auth flow", "social login",
  "session", "sign out", "token storage", "biometric gate", "protect route", "authenticated user",
  "ASWebAuthenticationSession", or "PKCE".
---

# Authentication (Swift 6 / iOS 18+)

Auth in iOS apps has three distinct concerns: **identity** (who is the user?), **session**
(proving identity on each request), and **navigation** (gating UI behind auth state). Keep them
in separate layers so each can evolve independently.

**App Store rule**: If your app supports any third-party or social login (Google, Facebook, etc.),
you *must* also offer Sign in with Apple. Omitting it is a rejection reason (Guideline 4.8).

---

## Clarifying Questions

1. Which identity providers do you need? (Apple only, Apple + Google/social, custom email/password?)
2. Does the backend issue its own JWT/session token after identity verification, or does it accept
   Apple/OAuth tokens directly?
3. Is biometric re-auth needed for sensitive actions (payments, settings)?
4. Single device or multi-device session? (affects token refresh strategy)

---

## 1. Auth State Model

Centralize auth state in one place. Everything else observes it.

```swift
@MainActor
final class AuthStore: ObservableObject {
    enum State {
        case unknown          // App just launched, checking Keychain
        case unauthenticated
        case authenticated(User)
    }

    @Published private(set) var state: State = .unknown

    private let keychain: KeychainStore  // See swift-security skill
    private let apiClient: APIClient     // See swift-networking skill

    init(keychain: KeychainStore, apiClient: APIClient) {
        self.keychain = keychain
        self.apiClient = apiClient
    }

    func restoreSession() async {
        guard let token = await keychain.accessToken else {
            state = .unauthenticated
            return
        }
        do {
            let user = try await apiClient.send(.currentUser())
            state = .authenticated(user)
        } catch {
            await signOut()  // Token invalid or expired beyond refresh
        }
    }

    func signOut() async {
        await keychain.clearAll()
        state = .unauthenticated
    }
}
```

---

## 2. Sign in with Apple

Apple generates a one-time `identityToken` (JWT) on first sign-in. Send it to your backend to
create or retrieve the user account. **Never** use Apple's user ID as a stable identifier
client-side — only your backend should store the mapping.

```swift
import AuthenticationServices

@MainActor
final class AppleSignInCoordinator: NSObject, ASAuthorizationControllerDelegate,
                                    ASAuthorizationControllerPresentationContextProviding {
    private let authStore: AuthStore
    private let window: UIWindow

    init(authStore: AuthStore, window: UIWindow) {
        self.authStore = authStore
        self.window = window
    }

    func signIn() {
        let provider = ASAuthorizationAppleIDProvider()
        let request = provider.createRequest()
        request.requestedScopes = [.fullName, .email]

        let controller = ASAuthorizationController(authorizationRequests: [request])
        controller.delegate = self
        controller.presentationContextProvider = self
        controller.performRequests()
    }

    // MARK: - Delegate

    func authorizationController(controller: ASAuthorizationController,
                                 didCompleteWithAuthorization authorization: ASAuthorization) {
        guard let credential = authorization.credential as? ASAuthorizationAppleIDCredential,
              let tokenData = credential.identityToken,
              let identityToken = String(data: tokenData, encoding: .utf8) else { return }

        Task {
            do {
                // Send the identity token to YOUR backend — it verifies with Apple and returns
                // your app's own access/refresh tokens
                let session = try await authStore.apiClient.send(
                    .signInWithApple(identityToken: identityToken,
                                     fullName: credential.fullName)
                )
                await authStore.keychain.save(accessToken: session.accessToken,
                                               refreshToken: session.refreshToken)
                await authStore.restoreSession()
            } catch {
                // Surface to user — see swift-error-handling skill
            }
        }
    }

    func authorizationController(controller: ASAuthorizationController,
                                 didCompleteWithError error: Error) {
        // ASAuthorizationError.canceled (code 1001) means user dismissed — don't show an error
        guard (error as? ASAuthorizationError)?.code != .canceled else { return }
        // Surface other errors
    }

    func presentationAnchor(for controller: ASAuthorizationController) -> ASPresentationAnchor {
        window
    }
}
```

**On subsequent launches**, verify the credential is still valid before trusting Keychain tokens:

```swift
func checkAppleCredentialState(userID: String) async -> Bool {
    let state = try? await ASAuthorizationAppleIDProvider()
        .credentialState(forUserID: userID)
    return state == .authorized
}
```

---

## 3. OAuth 2.0 + PKCE (Google, GitHub, custom providers)

Use `ASWebAuthenticationSession` — it shares the system browser's cookie jar (so users already
logged in to Google don't have to re-enter credentials) and is the only App Store-approved
mechanism for OAuth on iOS.

```swift
import AuthenticationServices

func startOAuthFlow(provider: OAuthProvider) async throws -> OAuthTokens {
    // PKCE: generate verifier and challenge
    let verifier = PKCEVerifier()

    var components = URLComponents(string: provider.authorizationURL)!
    components.queryItems = [
        URLQueryItem(name: "client_id", value: provider.clientID),
        URLQueryItem(name: "redirect_uri", value: provider.redirectURI),
        URLQueryItem(name: "response_type", value: "code"),
        URLQueryItem(name: "scope", value: provider.scopes.joined(separator: " ")),
        URLQueryItem(name: "code_challenge", value: verifier.challenge),
        URLQueryItem(name: "code_challenge_method", value: "S256"),
        URLQueryItem(name: "state", value: verifier.state),
    ]

    let authURL = components.url!
    let callbackScheme = URL(string: provider.redirectURI)!.scheme!

    // Launch system browser — returns when the redirect fires
    let callbackURL: URL = try await withCheckedThrowingContinuation { continuation in
        let session = ASWebAuthenticationSession(url: authURL,
                                                  callbackURLScheme: callbackScheme) { url, error in
            if let error { continuation.resume(throwing: error); return }
            guard let url else { continuation.resume(throwing: AuthError.missingCallback); return }
            continuation.resume(returning: url)
        }
        session.prefersEphemeralWebBrowserSession = false  // true = no shared cookies (incognito)
        session.start()
    }

    // Extract code and verify state
    let components2 = URLComponents(url: callbackURL, resolvingAgainstBaseURL: false)!
    guard let code = components2.queryItems?.first(where: { $0.name == "code" })?.value,
          components2.queryItems?.first(where: { $0.name == "state" })?.value == verifier.state
    else { throw AuthError.invalidCallback }

    // Exchange code for tokens (on YOUR backend, not client-side)
    return try await apiClient.send(.exchangeOAuthCode(code: code,
                                                        verifier: verifier.verifier,
                                                        provider: provider))
}

// PKCE helper
struct PKCEVerifier {
    let verifier: String
    let challenge: String
    let state: String

    init() {
        var bytes = [UInt8](repeating: 0, count: 32)
        _ = SecRandomCopyBytes(kSecRandomDefault, bytes.count, &bytes)
        verifier = Data(bytes).base64URLEncoded

        let challengeData = SHA256.hash(data: Data(verifier.utf8))
        challenge = Data(challengeData).base64URLEncoded

        var stateBytes = [UInt8](repeating: 0, count: 16)
        _ = SecRandomCopyBytes(kSecRandomDefault, stateBytes.count, &stateBytes)
        state = Data(stateBytes).base64URLEncoded
    }
}

extension Data {
    var base64URLEncoded: String {
        base64EncodedString()
            .replacingOccurrences(of: "+", with: "-")
            .replacingOccurrences(of: "/", with: "_")
            .replacingOccurrences(of: "=", with: "")
    }
}
```

---

## 4. Auth-Gated SwiftUI Navigation

Gate at the root level — don't try to protect individual views:

```swift
@main
struct MyApp: App {
    @StateObject private var authStore = AuthStore(
        keychain: KeychainStore(),
        apiClient: APIClient(baseURL: Config.apiURL)
    )

    var body: some Scene {
        WindowGroup {
            Group {
                switch authStore.state {
                case .unknown:
                    ProgressView()  // Splash while checking Keychain
                        .task { await authStore.restoreSession() }
                case .unauthenticated:
                    LoginView()
                case .authenticated(let user):
                    MainTabView(user: user)
                }
            }
            .environmentObject(authStore)
        }
    }
}
```

Pass `authStore` as an environment object so any view can call `authStore.signOut()`.

---

## 5. Biometric Re-Authentication Gate

Use biometrics to protect sensitive actions *within* an already-authenticated session (e.g.,
viewing payment details, changing email). This is different from biometric login — the user is
already signed in, you just want to re-verify before showing sensitive data.

```swift
import LocalAuthentication

func requireBiometric(reason: String) async throws {
    let context = LAContext()
    var error: NSError?
    guard context.canEvaluatePolicy(.deviceOwnerAuthenticationWithBiometrics, error: &error) else {
        throw AuthError.biometricsUnavailable(error)
    }
    let success = try await context.evaluatePolicy(
        .deviceOwnerAuthenticationWithBiometrics,
        localizedReason: reason
    )
    guard success else { throw AuthError.biometricsFailed }
}

// Usage in a view:
struct PaymentDetailView: View {
    @State private var isUnlocked = false
    @State private var biometricError: Error?

    var body: some View {
        Group {
            if isUnlocked {
                SensitiveContentView()
            } else {
                Button("Unlock with Face ID") {
                    Task {
                        do {
                            try await requireBiometric(reason: "View payment details")
                            isUnlocked = true
                        } catch {
                            biometricError = error
                        }
                    }
                }
            }
        }
        .task {
            // Attempt automatically on appear
            try? await requireBiometric(reason: "View payment details")
            isUnlocked = true
        }
    }
}
```

---

## 6. Sign Out and Token Revocation

```swift
extension AuthStore {
    func signOut() async {
        // 1. Revoke Apple credential (if Sign in with Apple was used)
        if let appleUserID = await keychain.appleUserID {
            let provider = ASAuthorizationAppleIDProvider()
            // iOS 16+: revoke the token on Apple's servers
            // Requires sending the refresh token to Apple's revocation endpoint via backend
        }

        // 2. Invalidate session on your backend
        try? await apiClient.send(.signOut())

        // 3. Clear local tokens — do this even if the network call fails
        await keychain.clearAll()
        state = .unauthenticated
    }
}
```

Always clear local tokens regardless of whether the server call succeeds — the user's intent
is to be signed out on this device.

---

## Error Types

```swift
enum AuthError: LocalizedError {
    case missingCallback
    case invalidCallback       // state mismatch — possible CSRF
    case biometricsUnavailable(Error?)
    case biometricsFailed
    case credentialRevoked     // Apple credential no longer valid

    var errorDescription: String? {
        switch self {
        case .biometricsUnavailable: return "Biometrics not available on this device"
        case .biometricsFailed:      return "Authentication failed"
        case .credentialRevoked:     return "Your sign-in has been revoked. Please sign in again."
        default:                     return "Authentication failed. Please try again."
        }
    }
}
```

---

## Checklist

- [ ] Sign in with Apple offered whenever any third-party login is available (App Store 4.8)
- [ ] Apple `identityToken` sent to backend for verification — never trusted client-side
- [ ] OAuth uses PKCE — no `client_secret` in the app bundle
- [ ] `ASWebAuthenticationSession` used for OAuth (not `SFSafariViewController` or `WKWebView`)
- [ ] `state` parameter verified after OAuth callback (CSRF protection)
- [ ] Tokens stored in Keychain with `kSecAttrAccessibleWhenUnlockedThisDeviceOnly`
- [ ] Auth state checked via `credentialState(forUserID:)` on each launch (Apple)
- [ ] Sign-out clears Keychain even if server call fails
- [ ] Biometric gate used for sensitive actions, not as the only auth mechanism
