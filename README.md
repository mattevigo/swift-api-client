# SwiftApiClient

A flexible, type-safe REST API client for Swift built on Combine.

SwiftApiClient is a modern, generic REST client written in Swift for interacting with APIs. It leverages Apple's Combine framework for reactive programming, making it easy to manage asynchronous network calls, JSON encoding/decoding, and HTTP request handling. This package provides a simple, unified API to seamlessly integrate RESTful communication into your Swift projects.

## Requirements

- iOS 14.0+
- Swift 5.9+
- Xcode 14.0+

## Features

- **Combine Integration**  
  Fully built with Combine, allowing you to work with publishers and subscribers for reactive network calls.

- **Generic Network Calls**  
  Perform HTTP requests (GET, POST, PUT, DELETE, etc.) using a unified API that returns Combine publishers.

- **JSON Encoding & Decoding**  
  Automatically handles JSON encoding/decoding using customizable `JSONEncoder` and `JSONDecoder` instances. Uses the standard date format (`yyyy-MM-dd'T'HH:mm:ss.SSS'Z'`).

- **Customizable Headers & Query Parameters**  
  Easily merge default headers with custom headers and add query parameters to each request.

- **Logging**  
  Integrates with Apple's `os.Logger` for detailed logging at various levels (info, debug, error).

- **Delegate Support**
  Supports delegates (`ApiClientNetworkMonitor` and `ApiClientSessionDelegate`) for custom session behavior and for receiving notifications on responses and errors.

- **Async/Await Support**
  Includes Publisher extensions for seamless integration with Swift's async/await syntax.

- **Type Safety**
  Leverages Swift's type system with generic methods for type-safe request and response handling.

## Installation

Add SwiftApiClient to your project using the Swift Package Manager. In your `Package.swift`, add:

```swift
dependencies: [
    .package(url: "https://github.com/mattevigo/SwiftApiClient.git", from: "1.0.0")
]
```

## Usage

### Basic Setup

Initialize the client and optionally configure a logger:

```swift
// Initialize the ApiClient with a base URL and default headers
self.client = ApiClient(baseUrl: "https://rickandmortyapi.com/api", defaultHeaders: [:])

// Assign a logger to capture detailed logs
self.client.logger = Logger(subsystem: "SwiftApiClient", category: "DemoApp")
```

### Making API Calls

SwiftApiClient allows you to simply define your domain types and call the API with type inference for the response.
For example, you can create a simple method to get all the characters returned by the rickandmortyapi:

```swift
struct Response: Decodable {
    let info: Info
}

struct Info: Decodable {
    let count: Int
    let pages: Int

    // All other properties...
}
```

Define a method that calls the API:

```swift
func getCharacters() -> AnyPublisher<Response, ApiError> {
    self.client.call("/character")
}
```

### Using Combine Publishers

Below is an example demonstrating how to perform a network call using Combine:

```swift
// Make a network call using Combine to fetch characters
self.cancellable = self.getCharacters()
    .print("getCharacters")
    .sink(receiveCompletion: { completion in
        switch completion {
        case .finished:
            print("Request completed successfully")
        case .failure(let error):
            print("Request failed with error: \(error)")
        }
    }, receiveValue: { response in
        // Process the received response
        print("Received response: \(response)")
    })
```

Alternatively, you can use the `setResultType(to:)` utility method to explicitly specify the expected return type:

```swift
// Specify the type returned
self.client.call("/character")
    .setResultType(to: Response.self)
    .print("Direct call")
    .sink(receiveCompletion: { completion in
        // Handle completion
    }, receiveValue: { response in
        print(response)
    })
    .store(in: &self.cancellables)
```

### Using Async/Await

You can use the `async()` method to call the API in an asynchronous context:

```swift
Task {
    do {
        let response: Response = try await self.client.call("/character").async()
        print("Received response: \(response)")
    } catch {
        print("Request failed: \(error)")
    }
}
```

## API Overview

The main functionality of SwiftApiClient is implemented in the `ApiClient` class. Key methods include:

### Core Methods

#### `call(_:method:queryParams:headers:bodyData:)`
Performs a generic network call and returns a publisher emitting raw `Data` or an `ApiError`.

```swift
func call(_ path: String,
          method: HttpMethod = .get,
          queryParams: QueryParams? = nil,
          headers: HttpHeaders? = nil,
          bodyData: Data?) -> AnyPublisher<Data, ApiError>
```

#### `call<B: Encodable, T: Decodable>(_:method:queryParams:customHeaders:body:)`
Sends an encodable body and decodes the response into a specified type.

```swift
func call<B: Encodable, T: Decodable>(_ path: String,
                                       method: HttpMethod = .get,
                                       queryParams: QueryParams? = nil,
                                       customHeaders: HttpHeaders? = nil,
                                       body: B) -> AnyPublisher<T, ApiError>
```

#### `call<B: Encodable>(_:method:queryParams:customHeaders:body:)`
Sends an encodable body when no response body is expected.

```swift
func call<B: Encodable>(_ path: String,
                         method: HttpMethod = .get,
                         queryParams: QueryParams? = nil,
                         customHeaders: HttpHeaders? = nil,
                         body: B) -> AnyPublisher<Void, ApiError>
```

#### `call<T: Decodable>(_:method:queryParams:customHeaders:)`
Executes a call without a request body but expects a decoded response.

```swift
func call<T: Decodable>(_ path: String,
                         method: HttpMethod = .get,
                         queryParams: QueryParams? = nil,
                         customHeaders: HttpHeaders? = nil) -> AnyPublisher<T, ApiError>
```

### HTTP Methods

SwiftApiClient supports the following HTTP methods via the `HttpMethod` enum:

- `GET` - Retrieve data
- `POST` - Create new resources
- `PUT` - Update existing resources
- `DELETE` - Remove resources

### Error Handling

SwiftApiClient provides comprehensive error handling through the `ApiError` enum:

```swift
public enum ApiError: Error {
    case invalidPath              // The request path is invalid
    case invalidRequestBody       // Failed to encode the request body
    case urlError(URLError)      // Network-level error
    case authenticationRequired   // Authentication is required
    case apiThrottling           // API rate limiting
    case downForMaintenance      // Service is down
    case httpError(Int, Data)    // HTTP error with status code and response data
    case unreadableResponse      // Failed to decode the response
    case unknownError(Error)     // Unexpected error
}
```

## Advanced Features

### Session Delegate

You can specify a custom `ApiClientSessionDelegate` to provide session-related headers dynamically:

```swift
public protocol ApiClientSessionDelegate: AnyObject {
    func clientDidRequestSessionHeaders(_ client: ApiClient) -> HttpHeaders?
}
```

Example implementation:

```swift
class MySessionDelegate: ApiClientSessionDelegate {
    func clientDidRequestSessionHeaders(_ client: ApiClient) -> HttpHeaders? {
        return ["Authorization": "Bearer \(getAccessToken())"]
    }
}

// Set the delegate
client.sessionDelegate = mySessionDelegate
```

The headers returned will be automatically included in all network calls.

### Network Monitor

You can implement the `ApiClientNetworkMonitor` protocol to monitor all network calls made by an `ApiClient`. This is useful for handling session tokens, refresh tokens, analytics, or custom logging:

```swift
public protocol ApiClientNetworkMonitor: AnyObject {
    func client(_ client: ApiClient, didReceiveResponse response: HTTPURLResponse, body: Data?)
    func client(_ client: ApiClient, didError error: ApiError)
}
```

Example implementation:

```swift
class MyNetworkMonitor: ApiClientNetworkMonitor {
    func client(_ client: ApiClient, didReceiveResponse response: HTTPURLResponse, body: Data?) {
        print("Received response with status code: \(response.statusCode)")

        // Handle token refresh if needed
        if response.statusCode == 401 {
            // Refresh authentication token
        }
    }

    func client(_ client: ApiClient, didError error: ApiError) {
        print("Network error occurred: \(error)")
    }
}

// Set the monitor
client.networkMonitor = myNetworkMonitor
```

### Publisher Extensions

#### Async/Await Integration

SwiftApiClient extends the Combine `Publisher` with the `async()` method, allowing you to use async/await to obtain the first emitted value from a publisher:

```swift
public extension Publisher {
    func async() async throws -> Output
}
```

Example usage:

```swift
Task {
    do {
        let data = try await client.call("/endpoint").async()
        print("Received data: \(data)")
    } catch {
        print("Error: \(error)")
    }
}
```

#### Type Specification

The `setResultType(to:)` method helps with type inference by explicitly specifying the expected output type:

```swift
public extension Publisher {
    func setResultType<T>(to type: T.Type) -> AnyPublisher<T, Failure> where Output == T
}
```

This is particularly useful when the compiler cannot infer the type automatically.

## Complete Example

Here's a complete example demonstrating POST request with request and response bodies:

```swift
import SwiftApiClient
import Combine
import os

// Define your models
struct CreateUserRequest: Encodable {
    let name: String
    let email: String
}

struct User: Decodable {
    let id: Int
    let name: String
    let email: String
    let createdAt: Date
}

class UserService {
    private let client: ApiClient
    private var cancellables = Set<AnyCancellable>()

    init() {
        // Initialize client
        self.client = ApiClient(
            baseUrl: "https://api.example.com",
            defaultHeaders: ["X-API-Key": "your-api-key"]
        )

        // Configure logger
        self.client.logger = Logger(subsystem: "com.example.app", category: "UserService")
    }

    // Using Combine
    func createUser(name: String, email: String) {
        let request = CreateUserRequest(name: name, email: email)

        let publisher: AnyPublisher<User, ApiError> = client.call(
            "/users",
            method: .post,
            body: request
        )

        publisher
            .sink(receiveCompletion: { completion in
                switch completion {
                case .finished:
                    print("User created successfully")
                case .failure(let error):
                    print("Failed to create user: \(error)")
                }
            }, receiveValue: { user in
                print("Created user: \(user.name) with ID: \(user.id)")
            })
            .store(in: &cancellables)
    }

    // Using async/await
    func createUserAsync(name: String, email: String) async throws -> User {
        let request = CreateUserRequest(name: name, email: email)

        let user: User = try await client.call(
            "/users",
            method: .post,
            body: request
        ).async()

        return user
    }
}
```

## Date Formatting

SwiftApiClient uses a standard date format for JSON encoding and decoding:

```
yyyy-MM-dd'T'HH:mm:ss.SSS'Z'
```

This format is automatically applied to all `Date` properties in your `Codable` types. You can customize this by providing your own `JSONEncoder` and `JSONDecoder` instances if needed.

## Logging

SwiftApiClient integrates with Apple's unified logging system (`os.Logger`). When you assign a logger to your client, you'll receive detailed information about:

- HTTP method and path for each request
- Request body size (in bytes)
- Request headers (at debug level)
- Response status codes
- Errors and failures

Example log output:
```
[info] ---> GET /character - body: empty
[debug] headers: ["Content-Type": "application/json; charset=utf-8"]
[info] <--- GET /character - 200
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is available under the MIT license or similar open-source license. Please check the repository for specific license details.

## Author

Matteo Vigoni - [@mattevigo](https://github.com/mattevigo)

## Acknowledgments

- Built with Apple's [Combine](https://developer.apple.com/documentation/combine) framework
- Uses Apple's [os.Logger](https://developer.apple.com/documentation/os/logger) for logging
