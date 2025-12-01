# CLAUDE.md - AI Assistant Guide for SwiftApiClient

This document provides a comprehensive guide for AI assistants working with the SwiftApiClient codebase. It covers architecture, conventions, workflows, and best practices.

## Project Overview

**SwiftApiClient** is a modern, type-safe REST API client library for Swift, built on top of Apple's Combine framework. It provides a clean, generic interface for making HTTP requests with automatic JSON encoding/decoding, comprehensive error handling, and support for both Combine publishers and async/await patterns.

### Key Characteristics
- **Language**: Swift 5.9+
- **Platform**: iOS 14.0+
- **Package Manager**: Swift Package Manager
- **License**: GPL v3
- **Primary Framework**: Combine (reactive programming)
- **Repository**: https://github.com/mattevigo/SwiftApiClient

## Repository Structure

```
swift-api-client/
├── Sources/
│   └── SwiftApiClient/
│       ├── ApiClient.swift                    # Core client implementation
│       ├── ApiError.swift                     # Error types
│       ├── HttpMethod.swift                   # HTTP method enum
│       ├── ApiClientNetworkMonitor.swift      # Network monitoring protocol
│       ├── ApiClientSessionDelegate.swift     # Session management protocol
│       └── Utils/
│           ├── Publisher+Async.swift          # Async/await Combine bridge
│           └── Publisher+Type.swift           # Type inference helper
├── Tests/
│   └── SwiftApiClientTests/
│       └── SwiftApiClientTests.swift          # Test suite
├── Package.swift                              # Swift Package Manager manifest
├── README.md                                  # User documentation
├── LICENSE                                    # GPL v3 license
└── .gitignore                                 # Git ignore rules
```

## Core Architecture

### 1. ApiClient (Sources/SwiftApiClient/ApiClient.swift)

The central class that handles all network operations. Key responsibilities:

**Properties:**
- `baseUrl: URL` - Base URL for all API requests
- `defaultHeaders: HttpHeaders` - Headers applied to all requests
- `networkMonitor: ApiClientNetworkMonitor?` - Optional delegate for monitoring requests/responses
- `sessionDelegate: ApiClientSessionDelegate?` - Optional delegate for dynamic session headers
- `logger: Logger?` - Optional os.Logger for request/response logging
- `decoder: JSONDecoder` - Configured with ISO8601-like date format
- `encoder: JSONEncoder` - Configured with ISO8601-like date format

**Date Format:**
The client uses a standardized date format: `yyyy-MM-dd'T'HH:mm:ss.SSS'Z'`
This is configured in both the encoder and decoder during initialization.

**Core Methods:**

1. **Raw Data Call** (`call(_:method:queryParams:headers:bodyData:)`)
   - Returns: `AnyPublisher<Data, ApiError>`
   - Use: When you need raw data responses or custom encoding

2. **Request + Response Body** (`call<B: Encodable, T: Decodable>(_:method:queryParams:customHeaders:body:)`)
   - Returns: `AnyPublisher<T, ApiError>`
   - Use: POST/PUT with request body, expecting typed response

3. **Request Body Only** (`call<B: Encodable>(_:method:queryParams:customHeaders:body:)`)
   - Returns: `AnyPublisher<Void, ApiError>`
   - Use: POST/PUT with request body, no response expected

4. **Response Body Only** (`call<T: Decodable>(_:method:queryParams:customHeaders:)`)
   - Returns: `AnyPublisher<T, ApiError>`
   - Use: GET requests expecting typed response

**Header Merging Strategy:**
Headers are merged in this priority order (lowest to highest):
1. Standard headers (`apiClientStandardHeaders` - always includes `"Content-Type": "application/json; charset=utf-8"`)
2. Default headers (set during initialization)
3. Session headers (from `sessionDelegate`)
4. Custom headers (per-request)

**Path Validation:**
All API paths MUST start with `/`. The `pathIsValid(_:)` method checks this.

### 2. Error Handling (Sources/SwiftApiClient/ApiError.swift)

```swift
public enum ApiError: Error {
    case invalidPath              // Path doesn't start with '/'
    case invalidRequestBody       // Failed to encode request body
    case urlError(URLError)      // Network-level error (no connection, timeout, etc.)
    case authenticationRequired   // 401 response (not currently auto-detected)
    case apiThrottling           // 429 response (not currently auto-detected)
    case downForMaintenance      // 503 response (not currently auto-detected)
    case httpError(Int, Data)    // HTTP error with status code and response body
    case unreadableResponse      // Failed to decode response or invalid response type
    case unknownError(Error)     // Unexpected error type
}
```

**Important Note:** The specific HTTP status code cases (`authenticationRequired`, `apiThrottling`, `downForMaintenance`) are defined but not currently mapped in the implementation. The client delegates error handling to the `networkMonitor`.

### 3. HTTP Methods (Sources/SwiftApiClient/HttpMethod.swift)

```swift
public enum HttpMethod: String {
    case get = "GET"
    case post = "POST"
    case delete = "DELETE"
    case put = "PUT"
}
```

### 4. Protocols

#### ApiClientNetworkMonitor (Sources/SwiftApiClient/ApiClientNetworkMonitor.swift)

Monitors all network activity for a client instance. Useful for:
- Token refresh on 401 responses
- Analytics and logging
- Global error handling

```swift
public protocol ApiClientNetworkMonitor: AnyObject {
    func client(_ client: ApiClient, didReceiveResponse response: HTTPURLResponse, body: Data?)
    func client(_ client: ApiClient, didError error: ApiError)
}
```

**Key Points:**
- Called AFTER logging but during the Combine pipeline
- Both methods are called even if the request ultimately succeeds/fails
- Can be used to implement automatic token refresh

#### ApiClientSessionDelegate (Sources/SwiftApiClient/ApiClientSessionDelegate.swift)

Provides dynamic headers for each request. Useful for:
- Authentication tokens
- Session-specific headers
- Dynamic API keys

```swift
public protocol ApiClientSessionDelegate: AnyObject {
    func clientDidRequestSessionHeaders(_ client: ApiClient) -> HttpHeaders?
}
```

**Key Points:**
- Called for EVERY request
- Headers returned are merged with default and custom headers
- Should be lightweight (called synchronously)

### 5. Publisher Extensions (Sources/SwiftApiClient/Utils/)

#### Publisher+Async.swift

Bridges Combine publishers to Swift's async/await:

```swift
public func async() async throws -> Output
```

**Implementation Details:**
- Uses `withCheckedThrowingContinuation`
- Takes only the FIRST value from the publisher
- Properly cancels the subscription after receiving value
- Throws `AsyncError.finishedWithoutValue` if publisher completes without emitting

#### Publisher+Type.swift

Type inference helper:

```swift
public func setResultType<T>(to type: T.Type) -> AnyPublisher<T, Failure>
```

**Use Case:**
When the compiler can't infer the generic type, use this to explicitly specify it:
```swift
client.call("/endpoint")
    .setResultType(to: MyResponse.self)
    .sink(...)
```

## Development Conventions

### Code Style

1. **SwiftLint Integration**
   - The code includes swiftlint disable comments for specific cases
   - `// swiftlint:disable function_body_length` in ApiClient.swift:59
   - `// swiftlint:disable cyclomatic_complexity` in ApiClient.swift:60

2. **Access Control**
   - Public API is explicitly marked with `public`
   - Internal helpers use `internal` or `fileprivate`
   - Protocol types use `AnyObject` for class-only protocols

3. **Documentation**
   - Public APIs include doc comments with parameter descriptions
   - Use triple-slash comments (`///`) for public documentation
   - Double-slash comments (`//`) for implementation notes

4. **Naming Conventions**
   - Type aliases: `HttpHeaders`, `QueryParams` (camelCase, descriptive)
   - Methods: Overloaded `call()` methods with clear parameter names
   - Constants: `apiClientDefaultDateFormat`, `apiClientStandardHeaders` (camelCase with prefix)

### Testing

**Current State:**
- Test file exists at `Tests/SwiftApiClientTests/SwiftApiClientTests.swift`
- Contains only a placeholder test
- No actual test implementation yet

**When Adding Tests:**
- Import XCTest and use `@testable import SwiftApiClient`
- Test classes should inherit from `XCTestCase`
- Consider testing:
  - Path validation
  - Header merging logic
  - Error mapping
  - Publisher behavior
  - Async/await bridge
  - Mock network responses

### Building and Running

```bash
# Build the package
swift build

# Run tests
swift test

# Generate Xcode project (if needed)
swift package generate-xcodeproj
```

### Dependencies

**System Frameworks:**
- Foundation - Core Swift functionality
- Combine - Reactive programming framework
- os - Unified logging (Logger)

**No External Dependencies:** This package has zero third-party dependencies, making it lightweight and easy to integrate.

## Common Patterns and Use Cases

### 1. Basic GET Request

```swift
struct User: Decodable {
    let id: Int
    let name: String
}

let client = ApiClient(baseUrl: "https://api.example.com", defaultHeaders: [:])

// Combine approach
let publisher: AnyPublisher<User, ApiError> = client.call("/users/123")

// Async/await approach
let user: User = try await client.call("/users/123").async()
```

### 2. POST Request with Body and Response

```swift
struct CreateUserRequest: Encodable {
    let name: String
    let email: String
}

struct User: Decodable {
    let id: Int
    let name: String
    let email: String
}

// Returns AnyPublisher<User, ApiError>
let publisher: AnyPublisher<User, ApiError> = client.call(
    "/users",
    method: .post,
    body: CreateUserRequest(name: "John", email: "john@example.com")
)
```

### 3. DELETE Request (No Response Body)

```swift
// Returns AnyPublisher<Void, ApiError>
let publisher = client.call("/users/123", method: .delete, body: EmptyBody())

// Or with async/await
try await client.call("/users/123", method: .delete, body: EmptyBody()).async()
```

### 4. Adding Query Parameters

```swift
let params = ["page": "1", "limit": "20"]
let publisher: AnyPublisher<UserList, ApiError> = client.call(
    "/users",
    queryParams: params
)
```

### 5. Custom Headers per Request

```swift
let customHeaders = ["X-Custom-Header": "value"]
let publisher: AnyPublisher<Data, ApiError> = client.call(
    "/special-endpoint",
    headers: customHeaders,
    bodyData: nil
)
```

### 6. Implementing Session Management

```swift
class MySessionDelegate: ApiClientSessionDelegate {
    var authToken: String?

    func clientDidRequestSessionHeaders(_ client: ApiClient) -> HttpHeaders? {
        guard let token = authToken else { return nil }
        return ["Authorization": "Bearer \(token)"]
    }
}

let delegate = MySessionDelegate()
client.sessionDelegate = delegate
```

### 7. Monitoring Network Activity

```swift
class MyNetworkMonitor: ApiClientNetworkMonitor {
    func client(_ client: ApiClient, didReceiveResponse response: HTTPURLResponse, body: Data?) {
        // Handle token refresh on 401
        if response.statusCode == 401 {
            refreshAuthToken()
        }

        // Log analytics
        analytics.trackAPICall(path: response.url?.path, statusCode: response.statusCode)
    }

    func client(_ client: ApiClient, didError error: ApiError) {
        // Global error handling
        errorReporter.report(error)
    }
}

client.networkMonitor = MyNetworkMonitor()
```

### 8. Setting Up Logging

```swift
import os

let logger = Logger(subsystem: "com.example.app", category: "Network")
client.logger = logger

// The client will now log:
// - Request method, path, and body size (info level)
// - Request headers (debug level)
// - Response status codes (info level)
// - Errors (error level)
```

## Modification Guidelines for AI Assistants

### When Adding Features

1. **Maintain Backward Compatibility**
   - Don't change existing public API signatures
   - Add new overloads rather than modifying existing methods
   - Use default parameters for new optional features

2. **Follow Combine Patterns**
   - Return `AnyPublisher<T, ApiError>` for all async operations
   - Use `eraseToAnyPublisher()` to hide implementation details
   - Chain operators functionally (map, flatMap, catch, etc.)

3. **Preserve Type Safety**
   - Use generic constraints (`Encodable`, `Decodable`)
   - Avoid `Any` or force-casting
   - Let the compiler enforce correctness

4. **Error Handling**
   - Always convert errors to `ApiError`
   - Use `mapError` in publisher chains
   - Notify `networkMonitor` of errors
   - Log errors when `logger` is available

5. **Testing**
   - Add tests for new functionality
   - Use `@testable import SwiftApiClient` to access internals
   - Mock URLSession for network tests
   - Test both success and failure paths

### When Fixing Bugs

1. **Understand the Combine Pipeline**
   - Trace the data flow through publishers
   - Check error mapping at each stage
   - Verify cancellation behavior

2. **Check Header Merging**
   - Remember the priority order: standard → default → session → custom
   - Verify headers using debug logging

3. **Validate Date Handling**
   - The format is `yyyy-MM-dd'T'HH:mm:ss.SSS'Z'`
   - Both encoder and decoder must match
   - Test timezone handling

4. **Review Logging Calls**
   - Use appropriate log levels (info, debug, error, warning)
   - Only log when `logger` is non-nil
   - Don't log sensitive data (tokens, passwords)

### When Refactoring

1. **Minimize Breaking Changes**
   - Keep public API stable
   - Refactor internal helpers freely
   - Use deprecation warnings for API changes

2. **Maintain SwiftLint Compliance**
   - Keep existing disable comments where necessary
   - Don't introduce new violations
   - Run swiftlint before committing

3. **Update Documentation**
   - Update README.md for user-facing changes
   - Update this CLAUDE.md for architectural changes
   - Keep doc comments in sync with implementation

## Common Gotchas and Pitfalls

### 1. Path Validation

**Problem:** Forgetting that paths must start with `/`
```swift
// ❌ Will fail with .invalidPath
client.call("users")

// ✅ Correct
client.call("/users")
```

### 2. Generic Type Inference

**Problem:** Compiler can't infer the response type
```swift
// ❌ Won't compile - ambiguous type
client.call("/users").sink(...)

// ✅ Specify type explicitly
let publisher: AnyPublisher<User, ApiError> = client.call("/users")

// ✅ Or use the type helper
client.call("/users").setResultType(to: User.self).sink(...)
```

### 3. Empty Request Bodies

**Problem:** Need to send a request with a body but no data
```swift
// ❌ Can't use the no-body overload with .post
client.call("/action", method: .post)  // Wrong overload

// ✅ Create an empty encodable type
struct EmptyBody: Encodable {}
client.call("/action", method: .post, body: EmptyBody())
```

### 4. Response vs. No Response

**Problem:** Using the wrong method signature for the expected response
```swift
// If endpoint returns data:
let publisher: AnyPublisher<Response, ApiError> = client.call("/endpoint", method: .post, body: request)

// If endpoint returns nothing (204 No Content):
let publisher: AnyPublisher<Void, ApiError> = client.call("/endpoint", method: .post, body: request)
```

### 5. Header Merging Confusion

**Problem:** Headers aren't appearing as expected

**Solution:** Remember the merge order and that later sources win:
```swift
// Standard headers (Content-Type) < Default headers < Session headers < Custom headers
// Custom headers will OVERRIDE any previous headers with the same key
```

### 6. Async/Await with Multiple Values

**Problem:** Using `async()` with publishers that emit multiple values
```swift
// ❌ Only gets the first value
let value = try await multiValuePublisher.async()

// ✅ Use Combine's sink if you need all values
multiValuePublisher.sink { completion in ... } receiveValue: { value in ... }
```

### 7. Logger Must Be Set

**Problem:** Expecting logs but not seeing them
```swift
// ❌ No logs will appear
let client = ApiClient(baseUrl: url, defaultHeaders: [:])

// ✅ Set logger to see logs
client.logger = Logger(subsystem: "MyApp", category: "Network")
```

### 8. NetworkMonitor Timing

**Problem:** Assuming networkMonitor is called before other processing

**Reality:** The monitor is called during the Combine pipeline, after the response is received but during error/success handling. Don't rely on specific timing for state changes.

## Git Workflow

### Branch Strategy

- Use feature branches for new functionality
- Branch names should be descriptive: `feature/async-support`, `fix/header-merging`
- Follow the branch naming if specified by the user/automation

### Commit Messages

Good commit messages for this project:
```
Add support for custom timeout configuration
Fix header merging priority for session headers
Update README with async/await examples
Refactor request building logic for clarity
Add tests for path validation
```

Format: `<verb> <what> [context]`
- Use imperative mood ("Add" not "Added")
- Be specific but concise
- Reference issue numbers if applicable

### Pull Requests

When creating PRs:
1. Update README.md if user-facing changes
2. Update CLAUDE.md if architectural changes
3. Add tests for new functionality
4. Ensure existing tests pass
5. Check SwiftLint compliance
6. Update doc comments for public API changes

## Building Knowledge as an AI Assistant

### When First Approaching a Task

1. **Read the relevant source file(s)** - Don't guess implementation details
2. **Check README.md** - Understand user-facing behavior
3. **Review this CLAUDE.md** - Understand architecture and conventions
4. **Look at existing patterns** - Follow established code style
5. **Consider backward compatibility** - Don't break existing users

### Questions to Ask Yourself

- Does this change require updating README.md?
- Does this change require updating CLAUDE.md?
- Will this break existing code that uses the library?
- Is this change consistent with Combine patterns?
- Does this maintain type safety?
- Should this be tested?
- Does this require new documentation?

### Red Flags

- ❌ Force unwrapping (`!`) in public API
- ❌ Using `Any` or `AnyObject` where generics could be used
- ❌ Synchronous network calls
- ❌ Swallowing errors without logging
- ❌ Breaking existing public API
- ❌ Adding external dependencies
- ❌ Platform-specific code without guards
- ❌ Logging sensitive information

### Green Lights

- ✅ Generic, type-safe APIs
- ✅ Combine-based async operations
- ✅ Comprehensive error handling
- ✅ Optional parameters with sensible defaults
- ✅ Protocol-based design
- ✅ Clear, documented public APIs
- ✅ Internal helpers for code reuse
- ✅ Backward-compatible additions

## Additional Resources

### Apple Documentation References

- [Combine Framework](https://developer.apple.com/documentation/combine)
- [URLSession](https://developer.apple.com/documentation/foundation/urlsession)
- [JSONEncoder/JSONDecoder](https://developer.apple.com/documentation/foundation/archives_and_serialization/encoding_and_decoding_custom_types)
- [os.Logger](https://developer.apple.com/documentation/os/logger)
- [Swift Package Manager](https://swift.org/package-manager/)

### Project-Specific Resources

- **README.md** - User documentation with examples
- **Package.swift** - Package configuration and dependencies
- **LICENSE** - GPL v3 license terms

---

**Last Updated:** 2025-12-01

**Document Maintainer:** AI assistants should update this document when making architectural changes or establishing new conventions.
