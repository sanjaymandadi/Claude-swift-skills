---
name: swift-networking
description: >
  Networking layer for Swift 6 / iOS 18+ apps: URLSession with async/await, generic
  type-safe API clients, authentication with token refresh interceptors, retry logic
  with exponential backoff, multipart uploads, download progress tracking, error
  handling, and request cancellation. ALWAYS consult this skill when the user asks
  about networking, API calls, URLSession, HTTP requests, REST clients, authentication
  headers, token refresh, retry logic, upload/download, or network error handling.
  Triggers on: "make an API call", "URLSession", "REST client", "network layer",
  "auth token", "refresh token", "retry request", "upload file", "download progress",
  "network error", "HTTP client", "JSON decoding", or "API client".
---

# Networking (Swift 6 / iOS 18+)

The goal is a single `APIClient` that handles auth, retries, and decoding uniformly.
All networking uses `async/await`. Never use `URLSession.shared` in production — create
a configured session so you control caching, timeouts, and background behavior.

---

## Clarifying Questions

1. Does the API use token-based auth? (Bearer, API key, OAuth?)
2. Does the access token expire and need silent refresh with a refresh token?
3. Are there file uploads or background downloads?
4. What's the base URL strategy? (single server, multiple environments, staging vs prod)

---

## 1. Network Error Type

Define errors once and handle them everywhere:

```swift
enum NetworkError: Error, LocalizedError {
    case invalidURL
    case httpError(statusCode: Int, data: Data)
    case decodingError(Error)
    case unauthorized          // 401 — triggers token refresh
    case notFound              // 404
    case serverError(Int)      // 5xx
    case cancelled
    case unknown(Error)

    var errorDescription: String? {
        switch self {
        case .httpError(let code, _): return "HTTP \(code)"
        case .unauthorized: return "Session expired"
        case .notFound: return "Not found"
        case .serverError(let code): return "Server error \(code)"
        default: return localizedDescription
        }
    }
}
```

---

## 2. Request Definition

Encode all request details in a `Request` struct to keep the client generic:

```swift
struct Request<Response: Decodable> {
    var method: HTTPMethod
    var path: String
    var query: [String: String] = [:]
    var body: (any Encodable)? = nil
    var headers: [String: String] = [:]
    var requiresAuth: Bool = true
    var decoder: JSONDecoder = .default

    enum HTTPMethod: String { case get = "GET", post = "POST", put = "PUT",
                                   patch = "PATCH", delete = "DELETE" }
}

extension JSONDecoder {
    static let `default`: JSONDecoder = {
        let d = JSONDecoder()
        d.keyDecodingStrategy = .convertFromSnakeCase
        d.dateDecodingStrategy = .iso8601
        return d
    }()
}
```

---

## 3. APIClient

```swift
actor APIClient {
    private let baseURL: URL
    private let session: URLSession
    private let tokenStore: TokenStore  // your Keychain wrapper

    init(baseURL: URL, tokenStore: TokenStore) {
        self.baseURL = baseURL
        self.tokenStore = tokenStore
        let config = URLSessionConfiguration.default
        config.timeoutIntervalForRequest = 30
        config.timeoutIntervalForResource = 300
        self.session = URLSession(configuration: config)
    }

    func send<R: Decodable>(_ request: Request<R>) async throws -> R {
        let urlRequest = try buildURLRequest(from: request)
        let data = try await execute(urlRequest, retries: 3)
        do {
            return try request.decoder.decode(R.self, from: data)
        } catch {
            throw NetworkError.decodingError(error)
        }
    }

    // For requests with no response body (204 No Content etc.)
    func send(_ request: Request<EmptyResponse>) async throws {
        let urlRequest = try buildURLRequest(from: request)
        _ = try await execute(urlRequest, retries: 3)
    }

    private func execute(_ request: URLRequest, retries: Int) async throws -> Data {
        var attempt = 0
        var lastError: Error = NetworkError.unknown(URLError(.unknown))
        while attempt <= retries {
            if attempt > 0 {
                let delay = pow(2.0, Double(attempt - 1))  // 1s, 2s, 4s
                try await Task.sleep(for: .seconds(delay))
            }
            do {
                let (data, response) = try await session.data(for: request)
                return try validate(data: data, response: response)
            } catch NetworkError.unauthorized {
                // Try token refresh once, then give up
                try await refreshAccessToken()
                // Rebuild request with new token and retry once without counting
                var refreshed = request
                if let token = await tokenStore.accessToken {
                    refreshed.setValue("Bearer \(token)", forHTTPHeaderField: "Authorization")
                }
                let (data, response) = try await session.data(for: refreshed)
                return try validate(data: data, response: response)
            } catch NetworkError.serverError {
                lastError = NetworkError.serverError(500)
                attempt += 1
            } catch {
                throw error  // Don't retry client errors (4xx, decoding, etc.)
            }
        }
        throw lastError
    }

    private func validate(data: Data, response: URLResponse) throws -> Data {
        guard let http = response as? HTTPURLResponse else { throw NetworkError.unknown(URLError(.badServerResponse)) }
        switch http.statusCode {
        case 200..<300: return data
        case 401: throw NetworkError.unauthorized
        case 404: throw NetworkError.notFound
        case 400..<500: throw NetworkError.httpError(statusCode: http.statusCode, data: data)
        default: throw NetworkError.serverError(http.statusCode)
        }
    }

    private func buildURLRequest<R>(from request: Request<R>) throws -> URLRequest {
        var components = URLComponents(url: baseURL.appendingPathComponent(request.path),
                                       resolvingAgainstBaseURL: false)
        if !request.query.isEmpty {
            components?.queryItems = request.query.map { URLQueryItem(name: $0.key, value: $0.value) }
        }
        guard let url = components?.url else { throw NetworkError.invalidURL }
        var urlRequest = URLRequest(url: url)
        urlRequest.httpMethod = request.method.rawValue
        urlRequest.setValue("application/json", forHTTPHeaderField: "Content-Type")
        if request.requiresAuth, let token = await tokenStore.accessToken {
            urlRequest.setValue("Bearer \(token)", forHTTPHeaderField: "Authorization")
        }
        request.headers.forEach { urlRequest.setValue($0.value, forHTTPHeaderField: $0.key) }
        if let body = request.body {
            urlRequest.httpBody = try JSONEncoder().encode(body)
        }
        return urlRequest
    }
}

struct EmptyResponse: Decodable {}
```

---

## 4. Token Refresh

Prevent concurrent refresh calls using a stored `Task`:

```swift
extension APIClient {
    private var refreshTask: Task<Void, Error>?

    private func refreshAccessToken() async throws {
        // Coalesce concurrent refreshes — only one in-flight at a time
        if let existing = refreshTask {
            try await existing.value
            return
        }
        let task = Task<Void, Error> {
            guard let refreshToken = await tokenStore.refreshToken else {
                throw NetworkError.unauthorized
            }
            let request = Request<TokenResponse>(method: .post, path: "/auth/refresh",
                                                  body: RefreshBody(refreshToken: refreshToken),
                                                  requiresAuth: false)
            let urlRequest = try buildURLRequest(from: request)
            let (data, response) = try await session.data(for: urlRequest)
            let validated = try validate(data: data, response: response)
            let tokens = try JSONDecoder.default.decode(TokenResponse.self, from: validated)
            await tokenStore.save(accessToken: tokens.accessToken,
                                   refreshToken: tokens.refreshToken)
        }
        refreshTask = task
        defer { refreshTask = nil }
        try await task.value
    }
}
```

---

## 5. Defining Endpoints

Group endpoints by resource, not by HTTP verb:

```swift
extension Request {
    // Orders
    static func listOrders(status: String? = nil) -> Request<[Order]> {
        var query: [String: String] = [:]
        if let status { query["status"] = status }
        return Request(method: .get, path: "/orders", query: query)
    }

    static func createOrder(_ body: CreateOrderBody) -> Request<Order> {
        Request(method: .post, path: "/orders", body: body)
    }

    static func updateOrder(id: String, body: UpdateOrderBody) -> Request<Order> {
        Request(method: .patch, path: "/orders/\(id)", body: body)
    }

    static func deleteOrder(id: String) -> Request<EmptyResponse> {
        Request(method: .delete, path: "/orders/\(id)")
    }
}

// Usage in a ViewModel:
let orders = try await apiClient.send(.listOrders(status: "pending"))
```

---

## 6. Multipart Upload

```swift
func uploadImage(_ image: UIImage, path: String) async throws -> UploadResponse {
    let boundary = UUID().uuidString
    var body = Data()
    let imageData = image.jpegData(compressionQuality: 0.85)!
    body.append("--\(boundary)\r\n".data(using: .utf8)!)
    body.append("Content-Disposition: form-data; name=\"file\"; filename=\"image.jpg\"\r\n".data(using: .utf8)!)
    body.append("Content-Type: image/jpeg\r\n\r\n".data(using: .utf8)!)
    body.append(imageData)
    body.append("\r\n--\(boundary)--\r\n".data(using: .utf8)!)

    var request = URLRequest(url: baseURL.appendingPathComponent(path))
    request.httpMethod = "POST"
    request.setValue("multipart/form-data; boundary=\(boundary)", forHTTPHeaderField: "Content-Type")
    if let token = await tokenStore.accessToken {
        request.setValue("Bearer \(token)", forHTTPHeaderField: "Authorization")
    }

    let (data, response) = try await session.upload(for: request, from: body)
    let validated = try validate(data: data, response: response)
    return try JSONDecoder.default.decode(UploadResponse.self, from: validated)
}
```

---

## 7. Download with Progress

```swift
func download(from url: URL) -> (stream: AsyncThrowingStream<Double, Error>, task: Task<URL, Error>) {
    var continuation: AsyncThrowingStream<Double, Error>.Continuation!
    let stream = AsyncThrowingStream<Double, Error> { continuation = $0 }
    let downloadTask = Task<URL, Error> {
        let (localURL, _) = try await session.download(from: url, delegate: ProgressDelegate { progress in
            continuation.yield(progress)
        })
        continuation.finish()
        return localURL
    }
    return (stream, downloadTask)
}

// URLSessionTaskDelegate for progress:
class ProgressDelegate: NSObject, URLSessionTaskDelegate {
    let onProgress: (Double) -> Void
    init(onProgress: @escaping (Double) -> Void) { self.onProgress = onProgress }
    func urlSession(_ session: URLSession, didReceive challenge: URLAuthenticationChallenge,
                   completionHandler: @escaping (URLSession.AuthChallengeDisposition, URLCredential?) -> Void) {
        completionHandler(.performDefaultHandling, nil)
    }
}
```

---

## Checklist

- [ ] `URLSession` created with explicit configuration (not `.shared`)
- [ ] All requests go through a single `APIClient` — no scattered `URLSession` calls
- [ ] 401 triggers token refresh exactly once per request (no infinite loops)
- [ ] Concurrent refresh calls coalesced via a stored `Task`
- [ ] Retry only on 5xx — not on 4xx or decoding errors
- [ ] `keyDecodingStrategy = .convertFromSnakeCase` set globally on decoder
- [ ] Endpoints defined as static `Request` factories, not ad-hoc string construction
- [ ] Cancellation propagates naturally via Swift structured concurrency (no explicit cancel needed for most cases)
