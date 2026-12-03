# 09 - HTTP Request and Response

> **FFUF Master Academy — Part 03: Core Concepts**

## 1. Introduction

FFUF is an HTTP fuzzing tool. Its primary purpose is to generate HTTP requests, send them to a web application, and analyze the responses.

To understand how FFUF works, you must first understand HTTP communication.

HTTP defines how clients and servers exchange information.

When you open a website, your browser sends an HTTP request to a server. The server processes that request and returns an HTTP response.

FFUF performs a similar operation, but instead of relying on manual browsing, it automates the process and inserts different payloads into selected request positions.

This lesson covers the fundamentals of HTTP requests and responses, providing the foundation for the upcoming fuzzing techniques.

## 2. What Is HTTP?

HTTP stands for **Hypertext Transfer Protocol**.

It is an application-layer protocol used for communication between clients and servers.

A simplified communication model looks like this:

```text
       HTTP CLIENT
      (Browser / FFUF)
             |
             | HTTP Request
             v
       WEB SERVER
             |
             | Process Request
             v
       APPLICATION
             |
             | HTTP Response
             v
       HTTP CLIENT
```

The client initiates communication by sending a request.

The server processes the request and returns a response.

### 2.1 HTTP and HTTPS

HTTP communication can be unencrypted.

HTTPS uses HTTP over TLS, providing encryption and server authentication, along with integrity protection for the communication.

| Protocol | Description |
|---|---|
| HTTP | Application-layer communication without TLS protection |
| HTTPS | HTTP communication protected by TLS |

Example HTTP URL:

```text
http://lab.local/
```

Example HTTPS URL:

```text
https://lab.local/
```

FFUF supports both HTTP and HTTPS targets.

## 3. Understanding an HTTP Request

An HTTP request is a message sent by a client to a server.

A traditional HTTP/1.1 request can contain:

1. Request line.
2. Headers.
3. Empty line.
4. Optional message body.

Example:

```http
GET /products HTTP/1.1
Host: lab.local
User-Agent: Mozilla/5.0
Accept: text/html
Connection: close
```

Let's examine each component.

### 3.1 Request Line

The request line identifies the HTTP method, request target, and HTTP version.

```http
GET /products HTTP/1.1
```

| Component | Value | Meaning |
|---|---|---|
| Method | GET | Requested operation |
| Request Target | /products | Resource being requested |
| HTTP Version | HTTP/1.1 | Protocol version |

### 3.2 Request Headers

Headers provide additional information about the request.

Example:

```http
Host: lab.local
User-Agent: Mozilla/5.0
Accept: text/html
Connection: close
```

Common request headers include:

| Header | Purpose |
|---|---|
| Host | Identifies the target host |
| User-Agent | Identifies the client software |
| Accept | Indicates acceptable response media types |
| Content-Type | Describes the request body format |
| Content-Length | Indicates the message body length |
| Authorization | Carries authentication credentials |
| Cookie | Sends cookies to the server |
| Referer | Identifies the referring resource |
| Origin | Identifies the origin of a request |

Headers are especially important in FFUF because they provide additional locations for fuzzing payloads.

### 3.3 Empty Line

In HTTP/1.1 message syntax, an empty line separates the headers from the message body.

Example:

```http
POST /login HTTP/1.1
Host: lab.local
Content-Type: application/x-www-form-urlencoded

username=admin&password=example
```

The empty line separates the header section from the request body.

### 3.4 Request Body

The request body contains data sent to the server.

It is commonly used with methods such as POST and PUT.

Example:

```http
POST /login HTTP/1.1
Host: lab.local
Content-Type: application/x-www-form-urlencoded

username=admin&password=example
```

The body contains two form fields:

```text
username=admin
password=example
```

A JSON request body may look like this:

```http
POST /api/users HTTP/1.1
Host: lab.local
Content-Type: application/json

{
  "username": "admin",
  "role": "user"
}
```

FFUF can insert payloads into request bodies using fuzzing keywords.

## 4. HTTP Methods

HTTP methods describe the intended operation for a request.

Common methods include:

| Method | General Purpose |
|---|---|
| GET | Retrieve a resource |
| POST | Submit data or request processing |
| PUT | Create or replace a resource at a target URI |
| PATCH | Apply partial modifications |
| DELETE | Request resource deletion |
| HEAD | Retrieve response headers without the response body |
| OPTIONS | Discover communication options supported by a resource |
| TRACE | Perform a message loop-back diagnostic |

The actual behavior depends on the application and server implementation.

### 4.1 GET Example

```http
GET /products HTTP/1.1
Host: lab.local
```

This requests the `/products` resource.

### 4.2 POST Example

```http
POST /login HTTP/1.1
Host: lab.local
Content-Type: application/x-www-form-urlencoded

username=admin&password=example
```

This submits form data to the application.

### 4.3 PUT Example

```http
PUT /api/products/10 HTTP/1.1
Host: lab.local
Content-Type: application/json

{
  "name": "Keyboard"
}
```

This requests creation or replacement of the resource representation at the specified URI, depending on the application's behavior.

### 4.4 PATCH Example

```http
PATCH /api/products/10 HTTP/1.1
Host: lab.local
Content-Type: application/json

{
  "name": "Updated Keyboard"
}
```

This requests a partial modification.

### 4.5 DELETE Example

```http
DELETE /api/products/10 HTTP/1.1
Host: lab.local
```

This requests deletion of the specified resource.

**Important:** HTTP methods do not guarantee what an application will actually do. Application behavior and authorization rules determine the result.

## 5. Understanding an HTTP Response

After receiving a request, the server returns an HTTP response.

An HTTP/1.1 response generally contains:

1. Status line.
2. Response headers.
3. Empty line.
4. Optional response body.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 45

<h1>Welcome to the application</h1>
```

Let's examine each component.

### 5.1 Status Line

The status line contains the HTTP version, status code, and reason phrase.

```http
HTTP/1.1 200 OK
```

| Component | Value |
|---|---|
| HTTP Version | HTTP/1.1 |
| Status Code | 200 |
| Reason Phrase | OK |

The status code communicates the result of processing the request.

### 5.2 Response Headers

Response headers provide additional information about the server's response.

Example:

```http
Content-Type: text/html
Content-Length: 45
Server: nginx
```

Common response headers include:

| Header | Purpose |
|---|---|
| Content-Type | Describes the response body format |
| Content-Length | Indicates the message body length |
| Server | Identifies server software when provided |
| Set-Cookie | Instructs the client to store cookies |
| Location | Identifies a redirect destination |
| Cache-Control | Defines caching behavior |
| Content-Encoding | Indicates content encoding |

Response headers can provide useful information during web application analysis.

### 5.3 Response Body

The response body contains the content returned by the server.

Example HTML response:

```html
<html>
  <body>
    <h1>Dashboard</h1>
    <p>Welcome, admin.</p>
  </body>
</html>
```

Example JSON response:

```json
{
  "status": "success",
  "user": "admin"
}
```

The body may contain HTML, JSON, text, binary data, or other content.

FFUF uses response information to evaluate the results of its fuzzing operations.

## 6. HTTP Status Codes

HTTP status codes indicate the general outcome of a request.

They are divided into five classes.

| Class | Range | General Meaning |
|---|---|---|
| 1xx | 100–199 | Informational |
| 2xx | 200–299 | Successful |
| 3xx | 300–399 | Redirection |
| 4xx | 400–499 | Client error |
| 5xx | 500–599 | Server error |

### 6.1 Informational Responses — 1xx

These responses indicate that the request has been received and that processing may continue.

Example:

```http
HTTP/1.1 100 Continue
```

### 6.2 Successful Responses — 2xx

These responses indicate that the request was successfully received, understood, and accepted.

Common examples:

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 202 | Accepted |
| 204 | No Content |

Example:

```http
HTTP/1.1 200 OK
```

### 6.3 Redirection Responses — 3xx

These responses indicate that additional action is needed to complete the request, commonly involving another location.

Common examples:

| Code | Meaning |
|---|---|
| 301 | Moved Permanently |
| 302 | Found |
| 303 | See Other |
| 304 | Not Modified |
| 307 | Temporary Redirect |
| 308 | Permanent Redirect |

Example:

```http
HTTP/1.1 302 Found
Location: /login
```

The application redirects the client to `/login`.

### 6.4 Client Error Responses — 4xx

These responses indicate that the server cannot or will not process a request because of a perceived client-side problem.

Common examples:

| Code | Meaning |
|---|---|
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 409 | Conflict |
| 429 | Too Many Requests |

Example:

```http
HTTP/1.1 403 Forbidden
```

The server refuses to fulfill the request.

A 403 response does not necessarily mean that the resource is nonexistent. It may indicate that access is restricted.

### 6.5 Server Error Responses — 5xx

These responses indicate that the server encountered an error or cannot fulfill an otherwise valid request.

Common examples:

| Code | Meaning |
|---|---|
| 500 | Internal Server Error |
| 501 | Not Implemented |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

Example:

```http
HTTP/1.1 500 Internal Server Error
```

The server encountered an unexpected condition.

## 7. Cookies and Sessions

Cookies are small pieces of data that a server can ask a client to store and send with subsequent requests.

They are commonly used for:

- Session management.
- Authentication state.
- User preferences.
- Application-specific information.

### 7.1 Setting a Cookie

A server can send a cookie using the `Set-Cookie` response header.

Example:

```http
HTTP/1.1 200 OK
Set-Cookie: session=abc123; HttpOnly; Secure
```

The client stores the cookie according to its attributes and applicable browser rules.

### 7.2 Sending a Cookie

A client can send the stored cookie in a later request.

Example:

```http
GET /dashboard HTTP/1.1
Host: lab.local
Cookie: session=abc123
```

The server may use the session value to identify the client.

### 7.3 Cookie Attributes

| Attribute | Purpose |
|---|---|
| Secure | Restricts cookie transmission to secure connections |
| HttpOnly | Prevents access through ordinary client-side JavaScript APIs |
| SameSite | Controls cross-site cookie sending behavior |
| Domain | Defines the cookie's applicable domain |
| Path | Defines the cookie's applicable URL path |
| Max-Age | Specifies a lifetime in seconds |
| Expires | Specifies an expiration date |

Cookies are important for FFUF because some application endpoints require a valid session.

## 8. Content Types

The `Content-Type` header describes the media type of a message body.

It is important when sending data to web applications.

Common content types include:

| Content-Type | Typical Usage |
|---|---|
| `application/json` | JSON data |
| `application/x-www-form-urlencoded` | URL-encoded form data |
| `multipart/form-data` | Form submissions containing multiple parts, often files |
| `text/plain` | Plain text |
| `text/html` | HTML content |
| `application/xml` | XML data |

### 8.1 JSON Example

```http
POST /api/users HTTP/1.1
Host: lab.local
Content-Type: application/json

{
  "username": "admin"
}
```

### 8.2 URL-Encoded Form Example

```http
POST /login HTTP/1.1
Host: lab.local
Content-Type: application/x-www-form-urlencoded

username=admin&password=example
```

### 8.3 Multipart Form Example

```http
POST /upload HTTP/1.1
Host: lab.local
Content-Type: multipart/form-data; boundary=----ExampleBoundary

------ExampleBoundary
Content-Disposition: form-data; name="username"

admin
------ExampleBoundary--
```

Understanding content types helps you construct requests that the target application can interpret correctly.

## 9. How FFUF Uses HTTP Requests

FFUF allows a fuzzing keyword to be placed in different parts of an HTTP request.

The following examples demonstrate the relationship between HTTP structure and FFUF.

### 9.1 URL Fuzzing

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ
```

The payload replaces `FUZZ` in the URL path.

### 9.2 Header Fuzzing

```bash
ffuf \
  -w values.txt \
  -u https://lab.local/ \
  -H "X-Custom-Header: FUZZ"
```

The payload is inserted into a custom request header.

### 9.3 Cookie Fuzzing

```bash
ffuf \
  -w sessions.txt \
  -u https://lab.local/profile \
  -b "session=FUZZ"
```

The payload is inserted into the cookie value.

### 9.4 Request Body Fuzzing

```bash
ffuf \
  -w usernames.txt \
  -X POST \
  -d "username=FUZZ" \
  -u https://lab.local/login
```

The payload is inserted into the POST request body.

### 9.5 JSON Body Fuzzing

```bash
ffuf \
  -w ids.txt \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"id":"FUZZ"}' \
  -u https://lab.local/api/items
```

The payload is inserted into a JSON field.

These examples illustrate why understanding HTTP structure is essential for using FFUF effectively.

## 10. HTTP/1.1, HTTP/2, and HTTP/3

HTTP has evolved over time.

The major versions include:

| Version | Main Characteristics |
|---|---|
| HTTP/1.1 | Text-based message format and persistent connections |
| HTTP/2 | Binary framing, multiplexing, and header compression |
| HTTP/3 | Uses QUIC over UDP and improves transport behavior |

### 10.1 HTTP/1.1

HTTP/1.1 uses a textual message format for requests and responses.

It is commonly encountered in examples and debugging tools.

### 10.2 HTTP/2

HTTP/2 introduces binary framing and multiplexing.

Multiple request and response streams can share a single connection.

It also uses HPACK header compression.

### 10.3 HTTP/3

HTTP/3 uses QUIC, which operates over UDP.

It uses QPACK for header compression and provides transport features designed to improve connection behavior.

**FFUF consideration:** The HTTP protocol version and transport behavior can affect request execution. FFUF's available protocol support and behavior depend on its HTTP client implementation and configuration.

## 11. Practical Exercise

For this exercise, use a local web application or another target you are authorized to test.

### Task 1 — Analyze an HTTP Request

Examine:

```http
POST /api/login HTTP/1.1
Host: lab.local
Content-Type: application/json
Accept: application/json

{
  "username": "admin",
  "password": "example"
}
```

Identify:

1. HTTP method.
2. Request target.
3. HTTP version.
4. Host header.
5. Content-Type.
6. Accept header.
7. Request body.

### Task 2 — Analyze an HTTP Response

Examine:

```http
HTTP/1.1 302 Found
Content-Type: text/html
Location: /dashboard
Set-Cookie: session=abc123; HttpOnly; Secure
Content-Length: 0
```

Identify:

1. Status code.
2. Reason phrase.
3. Content-Type.
4. Redirect destination.
5. Cookie information.
6. Content-Length.

### Task 3 — Understand Status Codes

Explain the difference between:

- 200 OK.
- 301 Moved Permanently.
- 302 Found.
- 401 Unauthorized.
- 403 Forbidden.
- 404 Not Found.
- 429 Too Many Requests.
- 500 Internal Server Error.

### Task 4 — Connect HTTP with FFUF

For each example, identify where the fuzzing payload is inserted.

**Example A:**

```bash
ffuf -w words.txt -u https://lab.local/FUZZ
```

**Example B:**

```bash
ffuf -w words.txt -u https://lab.local/ -H "X-Test: FUZZ"
```

**Example C:**

```bash
ffuf -w words.txt -u https://lab.local/profile -b "session=FUZZ"
```

**Example D:**

```bash
ffuf -w words.txt -X POST -d "username=FUZZ" -u https://lab.local/login
```

### Task 5 — Think Like a Tester

An application returns HTTP 403 for a requested path.

Why should a tester avoid immediately assuming that the resource does not exist?

Explain how authentication, authorization, and application behavior can influence the response.

## 12. Key Takeaways

- HTTP is an application-layer protocol used for client-server communication.
- HTTPS protects HTTP communication using TLS.
- HTTP requests contain a request line, headers, and an optional body.
- HTTP responses contain a status line, headers, and an optional body.
- HTTP methods describe the intended operation.
- Status codes are grouped into five classes.
- Headers provide metadata about requests and responses.
- Cookies are commonly used for session management.
- Content-Type identifies the media type of a message body.
- HTTP/1.1, HTTP/2, and HTTP/3 use different communication mechanisms.
- FFUF can insert payloads into URLs, headers, cookies, and request bodies.
- Understanding HTTP is essential for constructing accurate fuzzing requests.

## 13. Next Lesson

In the next lesson, we will examine **FUZZ Keyword and Payload Injection**.

We will focus on:

- What the `FUZZ` keyword represents.
- How payload substitution works.
- Where fuzzing keywords can be placed.
- How custom keywords work.
- How multiple input sources are used.
- Common mistakes when placing fuzzing keywords.

This will establish the foundation for using FFUF's input and payload mechanisms effectively.

## References

- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9112 — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112)
- [RFC 9113 — HTTP/2](https://www.rfc-editor.org/rfc/rfc9113)
- [RFC 9114 — HTTP/3](https://www.rfc-editor.org/rfc/rfc9114)
- [MDN — HTTP Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
- [MDN — HTTP Messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Messages)
- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>