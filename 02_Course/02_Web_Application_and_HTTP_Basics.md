# 02 — Web Application and HTTP Basics

> Understand how web applications communicate, how HTTP requests and responses work, and how these concepts form the foundation of web fuzzing with FFUF.

---

## 1. Introduction

Before using FFUF effectively, it is important to understand how web applications communicate with clients and servers.

FFUF operates by generating HTTP requests, sending them to web applications, and analyzing the responses.

Every fuzzing operation therefore depends on the behavior of the underlying HTTP communication.

For example, when FFUF tests a URL such as:

```text
https://example.com/FUZZ
```

It does not directly inspect the server's filesystem.

Instead, it generates HTTP requests containing different values in place of `FUZZ`, sends those requests to the web server, and evaluates the responses.

To understand this process, we first need to examine the technologies and concepts behind web communication.

This lesson covers:

- Web application fundamentals.
- Client-server architecture.
- Web servers and application servers.
- DNS and domain resolution.
- URLs and their components.
- HTTP and HTTPS.
- HTTP request structure.
- HTTP response structure.
- HTTP methods.
- HTTP headers.
- Cookies and sessions.
- HTTP status codes.
- HTTP versions.
- The relationship between HTTP and FFUF.

---

## 2. What Is a Web Application?

A web application is software that users access through a web browser or another HTTP-compatible client.

Unlike traditional desktop applications, web applications commonly rely on communication between a client and remote server infrastructure.

Examples include:

- Online banking systems.
- E-commerce platforms.
- Social networking applications.
- Content management systems.
- Online administration panels.
- Cloud-based productivity platforms.
- REST APIs.
- Web-based management interfaces.

A typical web application contains several components that work together.

### 2.1 Frontend

The frontend represents the user-facing part of an application.

It is responsible for presenting information and allowing users to interact with the application.

Common frontend technologies include:

| Technology | Purpose |
|---|---|
| HTML | Defines the structure of web pages. |
| CSS | Controls presentation and styling. |
| JavaScript | Implements client-side behavior. |
| React | Builds component-based user interfaces. |
| Angular | Provides a frontend application framework. |
| Vue.js | Builds interactive user interfaces. |

The frontend executes primarily within the user's browser.

### 2.2 Backend

The backend handles application logic and server-side operations.

Common responsibilities include:

- Authentication.
- Authorization.
- Database communication.
- Business logic.
- Session management.
- Data validation.
- API processing.
- File management.

Common backend technologies include:

| Technology | Description |
|---|---|
| ASP.NET Core | Microsoft's web application framework. |
| Node.js | JavaScript runtime commonly used for backend services. |
| Django | Python web framework. |
| Laravel | PHP web framework. |
| Spring Boot | Java application framework. |
| Express.js | Node.js web framework. |

### 2.3 Database

Databases store and organize application information.

Examples include:

- Microsoft SQL Server.
- PostgreSQL.
- MySQL.
- MongoDB.
- SQLite.

A web application may communicate with one or multiple databases depending on its architecture.

### 2.4 Web Application Architecture

A simplified web application architecture looks like this:

```mermaid
flowchart TD
    A["User"] --> B["Web Browser"]
    B --> C["HTTP / HTTPS"]
    C --> D["Web Server"]
    D --> E["Backend Application"]
    E --> F["Database"]
    F --> E
    E --> D
    D --> C
    C --> B
    B --> A
```

Each component performs a different responsibility.

FFUF interacts with the externally accessible HTTP interface rather than directly accessing the application's internal database or filesystem.

This distinction is important when interpreting fuzzing results.

---

## 3. Client-Server Architecture

The client-server model is one of the fundamental concepts of web communication.

A client initiates a request, and a server processes that request and returns a response.

### 3.1 Client

A client is an application or system that requests resources from a server.

Common examples include:

- Google Chrome.
- Mozilla Firefox.
- Microsoft Edge.
- curl.
- FFUF.
- Mobile applications.
- API testing tools.

In web communication, the client usually acts as the request initiator.

### 3.2 Server

A server is a system that receives requests and provides responses.

A web server may:

- Deliver static resources.
- Forward requests to backend applications.
- Process HTTP requests.
- Manage connections.
- Handle redirects.
- Enforce access restrictions.
- Return error responses.

Common web server software includes:

| Server | Description |
|---|---|
| Nginx | High-performance web server and reverse proxy. |
| Apache HTTP Server | Widely used open-source web server. |
| Microsoft IIS | Microsoft's web server platform. |
| Caddy | Web server with automated HTTPS capabilities. |

### 3.3 Client-Server Communication

Consider a user visiting:

```text
https://example.com
```

The browser sends a request to the server.

The server processes the request and returns a response containing information about the requested resource.

The browser then interprets that response and displays the resulting page.

The same fundamental communication pattern is used when FFUF sends requests.

The difference is that FFUF generates many requests automatically using supplied input values.

---

## 4. DNS and Domain Resolution

DNS stands for **Domain Name System**.

It translates human-readable domain names into IP addresses that network clients can use to communicate with servers.

For example:

```text
example.com
```

A DNS lookup may resolve the domain to an IPv4 address such as:

```text
93.184.216.34
```

The address above is an illustrative example.

### 4.1 Why DNS Is Necessary

Computers communicate across IP networks using IP addresses.

However, remembering numeric IP addresses for every website would be inconvenient.

DNS allows users to access services using domain names.

### 4.2 Common DNS Record Types

| Record | Purpose |
|---|---|
| A | Maps a hostname to an IPv4 address. |
| AAAA | Maps a hostname to an IPv6 address. |
| CNAME | Creates an alias for another hostname. |
| MX | Identifies mail exchange servers. |
| NS | Identifies authoritative name servers. |
| TXT | Stores text-based DNS information. |
| PTR | Supports reverse DNS lookups. |

### 4.3 Basic DNS Lookup

Using `nslookup`:

```bash
nslookup example.com
```

Using `dig`:

```bash
dig example.com
```

These commands help identify the IP addresses associated with a domain.

### 4.4 DNS and FFUF

FFUF generally operates against a target URL.

For example:

```bash
ffuf -w wordlist.txt -u https://example.com/FUZZ
```

The hostname must be resolvable or otherwise reachable through the configured network environment.

DNS resolution and HTTP fuzzing are separate operations.

FFUF does not need to discover the IP address itself when the target URL already identifies a reachable hostname.

---

## 5. Understanding URLs

URL stands for **Uniform Resource Locator**.

A URL identifies the location of a resource and specifies how a client can access it.

Example:

```text
https://example.com:443/products?id=25&category=books#details
```

A URL can contain several components.

### 5.1 URL Structure

```text
scheme://hostname:port/path?query#fragment
```

| Component | Example | Description |
|---|---|---|
| Scheme | `https` | Specifies the access scheme. |
| Hostname | `example.com` | Identifies the target host. |
| Port | `443` | Specifies the network service port. |
| Path | `/products` | Identifies the requested resource path. |
| Query | `id=25&category=books` | Contains query parameters. |
| Fragment | `#details` | Identifies a section within a resource. |

### 5.2 Scheme

Common schemes include:

| Scheme | Description |
|---|---|
| `http` | HTTP communication without TLS encryption. |
| `https` | HTTP communication protected by TLS. |

### 5.3 Hostname

The hostname identifies the server or virtual host being accessed.

Examples:

```text
example.com
api.example.com
admin.example.com
```

Different hostnames may point to the same IP address while serving different applications.

### 5.4 Port

A port identifies the network service endpoint.

Common web ports:

| Port | Common Service |
|---|---|
| 80 | HTTP |
| 443 | HTTPS |
| 8080 | Alternative HTTP |
| 8443 | Alternative HTTPS |

These are common conventions, not mandatory restrictions.

Web services can operate on other ports as well.

### 5.5 Path

The path identifies a resource within the application.

Examples:

```text
/
/login
/admin
/api/users
/products
```

The path is one of the most common fuzzing locations.

### 5.6 Query Parameters

Query parameters are values passed through the URL.

Example:

```text
https://example.com/products?id=25
```

Here:

```text
id=25
```

represents a query parameter.

Multiple parameters can be included using `&`:

```text
https://example.com/products?id=25&category=books
```

### 5.7 Fragment

A fragment identifies a location within a document.

Example:

```text
https://example.com/document#section-2
```

Fragments are generally processed by the client and are not included in the HTTP request target sent to the server.

This distinction matters when constructing fuzzing targets.

---

## 6. What Is HTTP?

HTTP stands for **Hypertext Transfer Protocol**.

It is an application-layer protocol used for communication between clients and servers.

HTTP is the foundation of traditional web communication and is also widely used by APIs and other network applications.

### 6.1 HTTP Characteristics

| Characteristic | Description |
|---|---|
| Client-Server | Clients initiate requests and servers return responses. |
| Stateless | Individual requests are independent at the protocol level. |
| Extensible | Headers and other mechanisms allow additional functionality. |
| Request-Response | Communication is based on requests and responses. |
| Application Layer | Operates at the application layer of the network stack. |

### 6.2 HTTP Is Stateless

HTTP is fundamentally stateless.

This means that the protocol does not automatically preserve application state between separate requests.

For example:

```text
Request 1: GET /login
Request 2: GET /dashboard
```

The second request does not automatically inherit authentication information from the first.

Applications commonly use cookies and other mechanisms to maintain session state.

### 6.3 HTTP Communication Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Web Server

    C->>S: HTTP Request
    S->>S: Process Request
    S-->>C: HTTP Response
    C->>C: Process Response
```

This is the fundamental request-response model used by web applications.

---

## 7. HTTP vs HTTPS

HTTPS stands for **Hypertext Transfer Protocol Secure**.

It uses HTTP over a connection protected by TLS (Transport Layer Security).

TLS provides encryption and authentication mechanisms that help protect communication between clients and servers.

### 7.1 Comparison

| Feature | HTTP | HTTPS |
|---|---|---|
| Encryption | No TLS encryption | TLS-protected communication |
| Default Port | 80 | 443 |
| Data Confidentiality | Not provided by HTTP itself | Provided through TLS |
| Server Authentication | No TLS certificate validation | TLS certificate validation |
| URL Scheme | `http://` | `https://` |

### 7.2 Why HTTPS Matters

HTTPS helps protect information exchanged between clients and servers.

Examples include:

- Authentication credentials.
- Session cookies.
- Personal information.
- API requests.
- Application data.

### 7.3 HTTPS and FFUF

FFUF supports HTTPS targets.

Example:

```bash
ffuf -w wordlist.txt \
-u https://example.com/FUZZ
```

For HTTPS communication, TLS negotiation occurs before the protected HTTP exchange.

FFUF also provides options for HTTP/2, client certificates, and TLS Server Name Indication.

These advanced options will be covered in the relevant lessons.

---

## 8. HTTP Requests

An HTTP request is a message sent by a client to a server.

It describes the resource being requested and may include additional information such as headers and a request body.

### 8.1 Basic HTTP Request Structure

An HTTP/1.1 request commonly contains:

1. Request line.
2. Request headers.
3. Empty line separating headers from the body.
4. Optional request body.

Example:

```http
GET /products?id=25 HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
Connection: keep-alive
```

### 8.2 Request Line

The request line contains three primary elements:

```text
METHOD PATH HTTP_VERSION
```

Example:

```http
GET /products?id=25 HTTP/1.1
```

| Element | Value | Description |
|---|---|---|
| Method | `GET` | Specifies the requested operation. |
| Path | `/products?id=25` | Identifies the requested resource. |
| Version | `HTTP/1.1` | Specifies the HTTP version. |

### 8.3 Request Headers

Headers provide additional information about the request.

Example:

```http
Host: example.com
User-Agent: Mozilla/5.0
Accept: application/json
Authorization: Bearer TOKEN
```

Headers may communicate:

- Requested content formats.
- Authentication information.
- Client characteristics.
- Cookies.
- Content types.
- Connection preferences.

### 8.4 Request Body

Some HTTP requests contain a body.

The body carries data submitted to the server.

For example:

```http
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 29

username=alice&password=test
```

The body contains the submitted form data.

### 8.5 Why Request Structure Matters for FFUF

FFUF can replace the `FUZZ` keyword in several request components.

For example:

```http
GET /FUZZ HTTP/1.1
```

Or:

```http
GET /search?q=FUZZ HTTP/1.1
```

Or:

```http
POST /search HTTP/1.1
Content-Type: application/x-www-form-urlencoded

query=FUZZ
```

Understanding request structure allows you to identify the correct location for fuzzing inputs.

---

## 9. HTTP Responses

An HTTP response is the message returned by a server after processing a request.

It contains information about the processing result and may include the requested resource.

### 9.1 Basic Response Structure

An HTTP/1.1 response commonly contains:

1. Status line.
2. Response headers.
3. Empty line.
4. Optional response body.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 125
Server: nginx

<html>
<body>
<h1>Welcome</h1>
</body>
</html>
```

### 9.2 Status Line

The status line contains:

```text
HTTP_VERSION STATUS_CODE REASON_PHRASE
```

Example:

```http
HTTP/1.1 200 OK
```

| Element | Value |
|---|---|
| HTTP Version | HTTP/1.1 |
| Status Code | 200 |
| Reason Phrase | OK |

The reason phrase is descriptive text. The numerical status code carries the protocol-level status classification.

### 9.3 Response Headers

Response headers provide metadata about the server's response.

Examples:

| Header | Purpose |
|---|---|
| `Content-Type` | Identifies the response media type. |
| `Content-Length` | Indicates the response body length when provided. |
| `Server` | May identify server software. |
| `Location` | Commonly identifies a redirect destination. |
| `Set-Cookie` | Instructs the client to store a cookie. |
| `Cache-Control` | Defines caching behavior. |
| `Content-Encoding` | Identifies content encoding. |

### 9.4 Response Body

The response body contains the actual returned content when one is present.

Examples include:

- HTML documents.
- JSON data.
- XML documents.
- Images.
- Text files.
- Error messages.

FFUF can use response characteristics to determine which responses should be displayed or filtered.

---

## 10. HTTP Methods

HTTP methods describe the intended operation of a request.

Different application endpoints may support different methods.

### 10.1 Common HTTP Methods

| Method | Description |
|---|---|
| GET | Requests a resource. |
| POST | Submits data for processing. |
| PUT | Creates or replaces a resource representation. |
| PATCH | Applies partial modifications. |
| DELETE | Requests removal of a resource. |
| HEAD | Requests response headers without the response body. |
| OPTIONS | Requests communication options for a resource. |
| TRACE | Performs a message loop-back diagnostic operation. |
| CONNECT | Establishes a tunnel to a server. |

### 10.2 GET

GET is commonly used to retrieve resources.

Example:

```http
GET /products HTTP/1.1
Host: example.com
```

### 10.3 POST

POST is commonly used to submit data.

Example:

```http
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded

username=alice&password=test
```

### 10.4 PUT and PATCH

These methods are commonly associated with resource modification.

Example:

```http
PUT /api/users/10 HTTP/1.1
Host: example.com
Content-Type: application/json

{"name":"Alice"}
```

```http
PATCH /api/users/10 HTTP/1.1
Host: example.com
Content-Type: application/json

{"name":"Alice Updated"}
```

### 10.5 DELETE

DELETE requests the removal of a resource.

Example:

```http
DELETE /api/users/10 HTTP/1.1
Host: example.com
```

**Operational warning:** Methods such as POST, PUT, PATCH, and DELETE can modify application data. Do not use them indiscriminately during fuzzing. Use a controlled lab or explicitly authorized test environment.

### 10.6 HTTP Methods and FFUF

FFUF allows the HTTP method to be configured using the `-X` option.

Example:

```bash
ffuf -w wordlist.txt \
-u https://example.com/api/FUZZ \
-X GET
```

The use of different HTTP methods will be explored in Lesson 10.

---

## 11. HTTP Headers

HTTP headers carry additional information about requests and responses.

They help clients and servers exchange metadata and control certain aspects of communication.

### 11.1 Common Request Headers

| Header | Description |
|---|---|
| Host | Identifies the target host in HTTP/1.1 requests. |
| User-Agent | Describes the requesting client. |
| Accept | Indicates acceptable response media types. |
| Accept-Language | Indicates preferred languages. |
| Content-Type | Describes the request body media type. |
| Content-Length | Indicates request body length when provided. |
| Authorization | Carries authentication credentials or tokens. |
| Cookie | Sends stored cookies to the server. |
| Referer | Identifies the referring resource when provided. |
| Origin | Identifies the origin associated with a request. |

### 11.2 Common Response Headers

| Header | Description |
|---|---|
| Server | May identify server software. |
| Date | Indicates the response date. |
| Content-Type | Identifies the returned media type. |
| Content-Length | Indicates response body length when provided. |
| Set-Cookie | Sends cookie instructions to the client. |
| Location | Identifies a redirect destination. |
| Cache-Control | Controls caching behavior. |
| Access-Control-Allow-Origin | Specifies permitted origins for CORS requests. |
| Strict-Transport-Security | Provides an HTTPS-related security policy. |
| X-Content-Type-Options | Controls MIME type sniffing behavior. |

### 11.3 Headers and FFUF

FFUF supports custom HTTP headers through the `-H` option.

Example:

```bash
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-H "User-Agent: AcademyScanner"
```

Multiple headers can be supplied by repeating the option.

Detailed header fuzzing will be covered in Lesson 11.

---

## 12. Cookies and Sessions

HTTP is stateless, but web applications frequently need to preserve user state across multiple requests.

Cookies and session management mechanisms help applications accomplish this.

### 12.1 What Is a Cookie?

A cookie is a small piece of data that a server can send to a client.

The browser may store that information and send it back in subsequent requests.

Example response:

```http
HTTP/1.1 200 OK
Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Lax
```

The browser may subsequently send:

```http
GET /dashboard HTTP/1.1
Host: example.com
Cookie: session_id=abc123
```

### 12.2 What Is a Session?

A session represents application state associated with a client or user.

A common implementation works as follows:

1. The user authenticates.
2. The server creates a session.
3. The server associates the session with a session identifier.
4. The client receives the identifier, commonly through a cookie.
5. The client sends the identifier with subsequent requests.
6. The server uses it to identify the session.

### 12.3 Important Cookie Attributes

| Attribute | Purpose |
|---|---|
| Secure | Restricts cookie transmission to secure connections. |
| HttpOnly | Prevents ordinary JavaScript access to the cookie. |
| SameSite | Controls cross-site cookie sending behavior. |
| Expires | Defines an expiration date. |
| Max-Age | Defines a maximum cookie lifetime. |
| Domain | Controls the cookie's domain scope. |
| Path | Controls the cookie's path scope. |

### 12.4 Cookies and FFUF

FFUF supports cookie data through the `-b` option.

Example:

```bash
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-b "session_id=YOUR_SESSION"
```

Session handling and authenticated fuzzing will be covered in Lessons 12 and 26.

---

## 13. HTTP Status Codes

HTTP status codes indicate the result of a request.

They are divided into five major categories.

### 13.1 Status Code Categories

| Range | Category | Description |
|---|---|---|
| 100–199 | Informational | Request processing information. |
| 200–299 | Successful | Request was successfully processed. |
| 300–399 | Redirection | Additional action or redirection is involved. |
| 400–499 | Client Error | The request has a client-side issue or cannot be fulfilled. |
| 500–599 | Server Error | The server encountered an error processing the request. |

### 13.2 Common Status Codes

| Status Code | Name | Description |
|---|---|---|
| 200 | OK | Request succeeded. |
| 201 | Created | Resource was created. |
| 202 | Accepted | Request was accepted for processing. |
| 204 | No Content | Request succeeded without response content. |
| 301 | Moved Permanently | Permanent redirection. |
| 302 | Found | Temporary redirection. |
| 304 | Not Modified | Cached representation can be reused. |
| 307 | Temporary Redirect | Temporary redirection preserving the request method. |
| 308 | Permanent Redirect | Permanent redirection preserving the request method. |
| 400 | Bad Request | Request could not be processed due to a client error. |
| 401 | Unauthorized | Valid authentication credentials are required. |
| 403 | Forbidden | Server refuses the request. |
| 404 | Not Found | Requested resource was not found. |
| 405 | Method Not Allowed | Request method is not supported for the resource. |
| 408 | Request Timeout | Server timed out waiting for the request. |
| 409 | Conflict | Request conflicts with the current resource state. |
| 418 | I'm a Teapot | Defined as an April Fools' joke status code. |
| 429 | Too Many Requests | Client sent too many requests. |
| 500 | Internal Server Error | Unexpected server-side error. |
| 501 | Not Implemented | Server does not support the required functionality. |
| 502 | Bad Gateway | Invalid response from an upstream server. |
| 503 | Service Unavailable | Server is temporarily unavailable. |
| 504 | Gateway Timeout | Upstream server did not respond in time. |

### 13.3 Why Status Codes Matter in FFUF

FFUF can use HTTP status codes to classify and filter responses.

For example:

```bash
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-mc 200,301,302,403
```

This command configures FFUF to match selected status codes.

However, a status code must be interpreted in context.

Consider these examples:

| Response | Possible Interpretation |
|---|---|
| 200 | Resource may exist, but could also be a generic application response. |
| 301 | Resource may redirect to another location. |
| 302 | Application may redirect to a login or another page. |
| 403 | Access is denied; resource existence is not always guaranteed. |
| 404 | Resource was not found according to the server's response. |
| 500 | Server encountered an internal error. |
| 429 | Request rate may have exceeded an application limit. |

**Important:** Never assume that a particular status code proves a resource exists or does not exist.

Response size, response body, redirects, and application behavior should also be investigated.

---

## 14. HTTP Versions

HTTP has evolved through several versions.

Each version preserves the fundamental request-response semantics while improving communication mechanisms and performance.

### 14.1 HTTP/1.0

HTTP/1.0 introduced several important capabilities beyond the earliest HTTP implementations.

It supported:

- HTTP headers.
- Different HTTP methods.
- Status codes.
- Request and response metadata.
- More flexible communication.

Historically, HTTP/1.0 commonly used a separate TCP connection for each request-response exchange.

### 14.2 HTTP/1.1

HTTP/1.1 introduced important improvements, including persistent connections.

Notable characteristics include:

- Persistent connections.
- Host header support.
- Improved caching mechanisms.
- Additional request methods.
- Chunked transfer encoding.
- More efficient connection handling.

The HTTP/1.1 message structure is particularly useful for learning because requests and responses can be understood in a readable textual form.

### 14.3 HTTP/2

HTTP/2 introduced a binary framing layer and several performance improvements.

Important features include:

- Binary framing.
- Multiplexing.
- Header compression.
- Stream prioritization mechanisms.
- More efficient use of connections.

The underlying HTTP semantics remain largely consistent with HTTP/1.1.

### 14.4 HTTP/3

HTTP/3 uses QUIC as its transport protocol instead of TCP.

Important characteristics include:

- QUIC transport.
- TLS 1.3 integration.
- Stream multiplexing.
- Reduced connection establishment overhead.
- Improved behavior under certain network conditions.

### 14.5 Comparison

| Feature | HTTP/1.0 | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|---|
| Message Model | Text-based | Text-based | Binary framing | Binary framing |
| Persistent Connections | Limited/default behavior | Supported | Supported | Supported |
| Multiplexing | No | No native multiplexing | Yes | Yes |
| Header Compression | No | No | HPACK | QPACK |
| Transport | TCP | TCP | TCP | QUIC |
| TLS | Optional | Optional | Commonly used | Integrated through QUIC |

### 14.6 FFUF and HTTP Versions

FFUF supports HTTP/2 through the `-http2` option.

Example:

```bash
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-http2
```

HTTP version compatibility depends on the target server and network configuration.

---

## 15. Proxies and Reverse Proxies

A proxy is an intermediary that forwards communication between clients and servers.

Proxies can perform several functions:

- Request forwarding.
- Traffic inspection.
- Caching.
- Filtering.
- Authentication.
- Load balancing.
- Logging.

### 15.1 Forward Proxy

A forward proxy acts on behalf of a client.

The client sends requests to the proxy, and the proxy forwards them to the destination server.

```mermaid
flowchart LR
    A["Client"] --> B["Forward Proxy"]
    B --> C["Web Server"]
    C --> B
    B --> A
```

### 15.2 Reverse Proxy

A reverse proxy sits in front of one or more backend servers.

Clients communicate with the reverse proxy, which forwards requests to the appropriate backend.

```mermaid
flowchart LR
    A["Client"] --> B["Reverse Proxy"]
    B --> C["Backend Server 1"]
    B --> D["Backend Server 2"]
    C --> B
    D --> B
    B --> A
```

### 15.3 Why Proxies Matter

The presence of proxies can influence:

- Response timing.
- HTTP headers.
- Redirect behavior.
- Authentication.
- Rate limiting.
- Response content.
- Server identification.

A reverse proxy may also serve multiple applications behind a single public endpoint.

### 15.4 Proxy Support in FFUF

FFUF provides proxy options that allow requests to be routed through HTTP or SOCKS5 proxies.

Example:

```bash
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-x http://127.0.0.1:8080
```

Detailed proxy configuration will be covered in Lesson 27.

---

## 16. How Web Applications Process Requests

Understanding the internal request-processing flow helps explain why different fuzzing inputs can produce different responses.

A simplified web application request lifecycle:

```mermaid
flowchart TD
    A["Incoming HTTP Request"] --> B["Web Server"]
    B --> C["Route Matching"]
    C --> D["Authentication"]
    D --> E["Authorization"]
    E --> F["Application Logic"]
    F --> G["Database / External Services"]
    G --> H["Response Generation"]
    H --> I["HTTP Response"]
```

Not every application follows this exact sequence.

Some applications perform authentication and authorization through middleware, gateways, or external identity providers.

However, the diagram represents a useful conceptual model.

### 16.1 Route Matching

The application identifies which handler or endpoint should process the request.

For example:

```text
GET /api/users
```

May be routed to a user listing endpoint.

### 16.2 Authentication

Authentication determines whether the requesting identity has been established.

Examples include:

- Username and password.
- Session cookies.
- Bearer tokens.
- Client certificates.

### 16.3 Authorization

Authorization determines whether the authenticated identity is allowed to perform a particular operation.

An authenticated user may still be denied access to administrative resources.

### 16.4 Application Logic

The backend processes the request according to its business rules.

It may:

- Validate parameters.
- Retrieve information.
- Update records.
- Call external services.
- Generate dynamic content.

### 16.5 Response Generation

The application or web server generates an HTTP response.

This response may contain:

- A successful resource.
- An authentication challenge.
- An authorization error.
- A redirect.
- An application error.
- A generic error page.

FFUF observes the externally visible response, not necessarily the internal reason that produced it.

---

## 17. Understanding Response Behavior During Fuzzing

One of the most important skills in web fuzzing is understanding how applications respond to different requests.

Two different requests may produce identical responses.

Conversely, two requests for resources that do not exist may produce different responses.

### 17.1 Normal Response

A server may return a conventional response:

```http
HTTP/1.1 404 Not Found
Content-Type: text/html

<h1>Not Found</h1>
```

### 17.2 Generic Application Response

Some applications return HTTP 200 even when the requested resource does not exist.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html

<h1>Application Page</h1>
<p>The requested resource could not be found.</p>
```

This behavior can create misleading fuzzing results.

### 17.3 Different Response Sizes

Consider these hypothetical responses:

| Request | Status | Response Size |
|---|---:|---:|
| `/admin` | 200 | 4500 |
| `/dashboard` | 200 | 4700 |
| `/random-path` | 200 | 4500 |
| `/backup` | 403 | 900 |

Although several requests return HTTP 200, their response characteristics are not identical.

The response size may help identify unusual results.

### 17.4 Baseline Response Analysis

Before performing large fuzzing operations, it is useful to understand how the target responds to:

- A known valid resource.
- A nonexistent resource.
- A restricted resource, when safely known.
- Different request methods.
- Requests without authentication.

This information helps establish a baseline for later response analysis.

### 17.5 Connection to FFUF Matchers and Filters

FFUF provides several response-analysis options.

| Option | Purpose |
|---|---|
| `-mc` | Match status codes. |
| `-ms` | Match response sizes. |
| `-mw` | Match response word counts. |
| `-ml` | Match response line counts. |
| `-mr` | Match response content using regular expressions. |
| `-fc` | Filter status codes. |
| `-fs` | Filter response sizes. |
| `-fw` | Filter response word counts. |
| `-fl` | Filter response line counts. |
| `-fr` | Filter responses using regular expressions. |

These options will be examined in detail in Lessons 20 and 21.

---

## 18. Practical HTTP Inspection Tools

Understanding HTTP becomes easier when requests and responses can be inspected directly.

Several tools are useful for this purpose.

### 18.1 Browser Developer Tools

Modern browsers include developer tools that allow users to inspect network activity.

In Chrome or Edge:

1. Open the browser.
2. Navigate to a website you are authorized to inspect.
3. Open Developer Tools.
4. Select the Network tab.
5. Reload the page.
6. Select an HTTP request.
7. Inspect its headers, payload, response, and timing.

The Network tab is especially useful for understanding how browser-generated requests differ from manually constructed requests.

### 18.2 curl

curl is a command-line tool for transferring data using URLs and supported network protocols.

It can be used to inspect HTTP communication.

Example:

```bash
curl -I https://example.com
```

This requests response headers.

To display detailed request and response information:

```bash
curl -v https://example.com
```

To send a POST request:

```bash
curl -X POST \
-H "Content-Type: application/json" \
-d '{"name":"Alice"}' \
https://example.com/api/users
```

### 18.3 Burp Suite

Burp Suite provides tools for intercepting, inspecting, and modifying HTTP traffic.

It can help security testers understand:

- HTTP requests.
- HTTP responses.
- Cookies.
- Authentication.
- Request parameters.
- Application behavior.

### 18.4 FFUF

FFUF can then automate repeated requests using the same concepts.

The tools have different purposes, but understanding traffic through a browser or HTTP inspection tool makes FFUF configuration easier.

---

## 19. HTTP Concepts and Their Relationship to FFUF

The following table summarizes how the concepts in this lesson relate to FFUF.

| HTTP Concept | Importance in FFUF |
|---|---|
| Client-Server Model | Explains how FFUF communicates with targets. |
| DNS | Helps resolve target hostnames. |
| URL Structure | Determines where the target resource is located. |
| HTTP Methods | Defines the operation performed by a request. |
| Request Headers | Allows customization of HTTP requests. |
| Request Body | Enables POST and API fuzzing. |
| Cookies | Supports session-based application access. |
| Status Codes | Helps classify HTTP responses. |
| Response Headers | Provides metadata for response analysis. |
| Response Body | Contains returned application content. |
| HTTPS | Provides encrypted HTTP communication. |
| HTTP Versions | Influences the communication protocol used. |
| Proxies | Allows requests to pass through intermediary systems. |
| Sessions | Helps maintain authenticated application context. |

---

## 20. Common HTTP Misconceptions

Several misunderstandings can lead to incorrect interpretations during web fuzzing.

| Misconception | Correct Understanding |
|---|---|
| HTTP 200 always means a resource exists. | Applications may return generic success responses. |
| HTTP 403 always confirms a resource exists. | A server or intermediary may deny access for other reasons. |
| HTTP 404 always means the resource is absent. | Applications can customize or manipulate error responses. |
| HTTPS means the application is secure. | HTTPS protects communication but does not guarantee application security. |
| GET requests cannot have any side effects. | Applications can implement side effects incorrectly or unexpectedly. |
| Every HTTP request is independent of authentication. | Cookies and other mechanisms can preserve session state. |
| All servers use port 80 or 443. | Web services can use other ports. |
| A hostname always represents a separate physical server. | Multiple virtual hosts can share infrastructure. |
| Response size alone proves resource validity. | Response characteristics require contextual analysis. |

Understanding these distinctions is essential for accurate security assessment.

---

## 21. Best Practices

When studying HTTP and preparing for FFUF usage:

- Understand the difference between clients and servers.
- Learn how DNS resolves domain names.
- Become familiar with URL components.
- Understand the HTTP request and response structure.
- Learn the purpose of common HTTP methods.
- Identify commonly used request and response headers.
- Understand cookies and session management.
- Learn the five HTTP status code categories.
- Distinguish HTTP from HTTPS.
- Understand the differences between HTTP/1.1, HTTP/2, and HTTP/3.
- Inspect real HTTP traffic using browser developer tools or curl.
- Establish baseline application responses before fuzzing.
- Never interpret a single status code as definitive proof of a discovery.
- Use non-destructive requests when learning and testing.

---

## 22. Learning Objectives

After completing this lesson, you should be able to:

- Explain how web applications are structured.
- Describe client-server communication.
- Understand the role of web servers and backend applications.
- Explain the purpose of DNS.
- Identify the components of a URL.
- Explain HTTP and HTTPS.
- Understand HTTP request structure.
- Understand HTTP response structure.
- Identify common HTTP methods.
- Recognize common request and response headers.
- Explain cookies and session management.
- Classify HTTP status codes.
- Understand the differences between major HTTP versions.
- Explain how proxies and reverse proxies work.
- Understand how web applications process HTTP requests.
- Explain how HTTP response behavior influences FFUF results.

---

## 23. Knowledge Check

Answer the following questions without referring to the lesson.

1. What is a web application?
2. What is the difference between a frontend and a backend?
3. What is the purpose of the client-server architecture?
4. What does DNS do?
5. What are the main components of a URL?
6. What is the difference between HTTP and HTTPS?
7. What are the four main components of an HTTP/1.1 request?
8. What information does an HTTP response contain?
9. What is the difference between GET and POST?
10. What is the purpose of an HTTP header?
11. Why are cookies important for session management?
12. What is the difference between HTTP 401 and HTTP 403?
13. What does HTTP 429 indicate?
14. What is the main difference between HTTP/2 and HTTP/3 at the transport level?
15. Why might an application return HTTP 200 for a nonexistent resource?
16. Why is baseline response analysis important before fuzzing?
17. What is the difference between a forward proxy and a reverse proxy?
18. How does FFUF use HTTP requests to perform fuzzing?

---

## 24. Practical Exercise

**Exercise: Inspect an HTTP Request and Response**

Use a browser's Developer Tools or curl to inspect a website that you own or are authorized to examine.

For example:

```bash
curl -v https://example.com
```

Identify the following information:

| Item | Your Observation |
|---|---|
| Target hostname | |
| URL scheme | |
| HTTP method | |
| HTTP version | |
| Response status code | |
| Content-Type | |
| Server header, if present | |
| Response body type | |
| Redirect behavior, if any | |

Next, inspect the following hypothetical request:

```http
POST /api/search HTTP/1.1
Host: example.com
Content-Type: application/json
Authorization: Bearer TEST_TOKEN

{
    "query": "FUZZ",
    "category": "books"
}
```

Answer:

1. What HTTP method is being used?
2. What is the requested resource path?
3. Which header identifies the request body format?
4. What is the purpose of the Authorization header?
5. Which part of the request could be used as a fuzzing location?
6. Why might this request require authentication?

The purpose of this exercise is to become comfortable reading and understanding HTTP messages before constructing them with FFUF.

---

## 25. Key Takeaways

- Web applications commonly use a client-server architecture.
- HTTP is the fundamental application-layer protocol used for web communication.
- DNS translates domain names into IP addresses.
- URLs identify resources and their locations.
- HTTP requests contain methods, paths, headers, and potentially a body.
- HTTP responses contain status codes, headers, and potentially a body.
- Cookies and sessions help applications maintain state.
- HTTPS protects HTTP communication using TLS.
- HTTP/2 and HTTP/3 improve communication mechanisms while retaining core HTTP semantics.
- Proxies can influence how HTTP requests and responses are handled.
- Applications may return unexpected or misleading responses.
- Understanding HTTP is essential for interpreting FFUF results correctly.

---

## 26. Further Reading

Official and educational resources:

- [MDN — Overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview)
- [MDN — HTTP Messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Messages)
- [MDN — HTTP Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)
- [MDN — HTTP Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
- [MDN — HTTP Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers)
- [MDN — HTTP Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)
- [MDN — How the Web Works](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works)
- [FFUF Official Repository](https://github.com/ffuf/ffuf)

---

## Next Lesson

**03 — FFUF Installation**

In the next lesson, we will explore how to install FFUF, identify supported installation methods, verify the installation, and prepare a working environment for the practical exercises in this academy.

---

**FFUF Master Academy**

**02_Course | Lesson 02 — Web Application and HTTP Basics**