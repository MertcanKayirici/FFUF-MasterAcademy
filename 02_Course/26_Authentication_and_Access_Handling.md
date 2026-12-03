# 26 - Authentication and Access Handling

> **FFUF Master Academy — Course 26**

## 1. Introduction

Many web applications restrict access to certain resources through authentication and authorization mechanisms.

A user may need to log in before accessing:

- Administrative dashboards
- User profiles
- Internal APIs
- Account settings
- Protected documents
- Private application resources

When fuzzing an application, unauthenticated requests may only reveal publicly accessible resources.

To investigate protected areas, FFUF must send requests with the appropriate authentication information.

This lesson explores how to work with authentication headers, cookies, tokens, client certificates, and dynamic session values.

## 2. Understanding Authentication and Authorization

Authentication and authorization are related but different concepts.

**Authentication** determines who the user is.

**Authorization** determines what the authenticated user is allowed to access.

For example:

```text
User submits login credentials
          |
          v
Authentication
          |
          v
Session or access token
          |
          v
Authenticated HTTP request
          |
          v
Authorization check
          |
          v
Resource access
```

An application may authenticate a user successfully but still deny access to a particular resource.

### Authentication vs. Authorization

| Concept | Purpose | Example |
|---|---|---|
| Authentication | Verifies identity | Username and password |
| Authorization | Determines permissions | Admin-only dashboard |
| Session Management | Maintains authenticated state | Session cookie |
| Access Token | Represents authorization credentials | Bearer token |

Understanding these distinctions is important when interpreting FFUF results.

## 3. Understanding Authenticated HTTP Requests

Authentication information is commonly transmitted through HTTP headers, cookies, or request bodies.

Consider a normal request:

```http
GET /dashboard HTTP/1.1
Host: 127.0.0.1:8080
```

The server may respond:

```http
HTTP/1.1 401 Unauthorized
```

An authenticated request may include a session cookie:

```http
GET /dashboard HTTP/1.1
Host: 127.0.0.1:8080
Cookie: session=abc123
```

Or an authorization header:

```http
GET /dashboard HTTP/1.1
Host: 127.0.0.1:8080
Authorization: Bearer example-token
```

The server evaluates the supplied authentication information before deciding whether to provide access.

## 4. Authentication Through HTTP Headers

FFUF uses the `-H` option to add HTTP headers.

This allows you to provide authentication information through request headers.

### Basic Example — Authorization Header

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -H 'Authorization: Bearer example-token'
```

Every fuzzing request includes the specified authorization header.

### Multiple Headers

You can provide multiple headers by repeating `-H`.

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -H 'Authorization: Bearer example-token' \
  -H 'Accept: application/json' \
  -H 'X-Client: academy'
```

This is useful when an application requires several headers to process an authenticated request.

### Common Authentication Headers

| Header | Purpose |
|---|---|
| `Authorization` | Carries authentication credentials or tokens |
| `Cookie` | Sends session cookies |
| `X-API-Key` | Sends an API key when supported by the application |
| `X-CSRF-Token` | Sends a CSRF protection token |

The exact header names and requirements depend on the application.

## 5. HTTP Basic Authentication

HTTP Basic Authentication sends a username and password through the `Authorization` header.

The credentials are represented using Base64 encoding.

The general format is:

```text
Authorization: Basic BASE64_CREDENTIALS
```

The original credential format is:

```text
username:password
```

For example:

```text
admin:password123
```

Its Base64 representation is:

```text
YWRtaW46cGFzc3dvcmQxMjM=
```

### Using Basic Authentication with FFUF

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -H 'Authorization: Basic YWRtaW46cGFzc3dvcmQxMjM='
```

FFUF sends the credentials through the authorization header.

### Important Security Consideration

Base64 is not encryption.

Basic Authentication should be used over HTTPS to protect credentials during transmission.

## 6. Cookie-Based Authentication

Many web applications use cookies to maintain authenticated sessions.

After a successful login, the server may return a session cookie:

```http
HTTP/1.1 200 OK
Set-Cookie: session=abc123; HttpOnly; Secure
```

The browser stores the cookie and sends it with subsequent requests.

FFUF supports cookie transmission through the `-b` option.

### Basic Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -b 'session=abc123'
```

### Multiple Cookies

Multiple cookies can be supplied in the same argument.

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -b 'session=abc123; role=admin; language=en'
```

### Using the Cookie Header Directly

You can also use `-H`:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -H 'Cookie: session=abc123'
```

Both approaches send cookie data with the request.

The `-b` option provides a convenient way to supply cookies using curl-style syntax.

## 7. Bearer Token Authentication

Bearer tokens are commonly used by APIs and modern web applications.

A client sends the token through the `Authorization` header.

The general format is:

```http
Authorization: Bearer ACCESS_TOKEN
```

### Example

```bash
ffuf \
  -w endpoints.txt \
  -u http://127.0.0.1:8080/api/FUZZ \
  -H 'Authorization: Bearer example-access-token' \
  -H 'Accept: application/json'
```

This allows FFUF to test API endpoints using the supplied token.

### Understanding Token-Based Requests

```text
Client
  |
  | Authorization: Bearer TOKEN
  v
API Server
  |
  v
Token Validation
  |
  v
Authorization Check
  |
  v
API Response
```

A valid token does not necessarily provide access to every endpoint.

The token may have limited permissions, scopes, or an expiration time.

## 8. Fuzzing with Authenticated Sessions

Once authentication information has been obtained, it can be reused during fuzzing.

For example, suppose an authenticated application contains these paths:

```text
/dashboard
/profile
/settings
/admin
/api
```

You can use FFUF to discover additional resources.

### Example — Authenticated Directory Discovery

```bash
ffuf \
  -w directories.txt \
  -u https://example.local/FUZZ \
  -b 'session=YOUR_SESSION_VALUE' \
  -mc 200,301,302,403
```

### Example — Authenticated API Discovery

```bash
ffuf \
  -w endpoints.txt \
  -u https://example.local/api/FUZZ \
  -H 'Authorization: Bearer YOUR_ACCESS_TOKEN' \
  -H 'Accept: application/json' \
  -mc all
```

### Why Authentication Matters

Compare the following hypothetical responses:

| Request | Status Code | Interpretation |
|---|---:|---|
| `/admin` without authentication | 401 | Authentication required |
| `/admin` with a valid user session | 403 | Authenticated but insufficient permissions |
| `/admin` with an authorized session | 200 | Resource accessible |

The same endpoint can produce different responses depending on the supplied credentials and permissions.

## 9. Fuzzing Authentication-Related Values

Authentication-related parameters can also be fuzzed.

For example, an API may accept a token identifier through a query parameter.

```bash
ffuf \
  -w tokens.txt \
  -u 'https://example.local/api/resource?token=FUZZ' \
  -H 'Accept: application/json'
```

Another application may accept an API key through a header:

```bash
ffuf \
  -w api-keys.txt \
  -u https://example.local/api/FUZZ \
  -H 'X-API-Key: FUZZ'
```

The second example tests different API key values.

### Understanding the Difference

There are two different activities:

| Activity | Description |
|---|---|
| Authenticated discovery | Uses an existing valid session to discover resources |
| Authentication value fuzzing | Tests different values in an authentication-related input |

These activities should not be confused.

A valid session is generally more useful for discovering protected resources than randomly changing authentication values.

## 10. Handling Expired Sessions

Authentication sessions may expire during a long-running fuzzing operation.

For example:

```text
Initial Request:
Cookie: session=abc123

Server Response:
HTTP/1.1 200 OK
```

Later:

```text
Cookie: session=abc123

Server Response:
HTTP/1.1 401 Unauthorized
```

The session may have expired or become invalid.

### Common Causes

- Session expiration
- Token expiration
- Server-side session invalidation
- Account logout
- Authentication policy changes

### Recommended Approach

1. Verify that the session is still valid.
2. Obtain a fresh session through the application's normal authentication process.
3. Update the FFUF request configuration.
4. Repeat a small test before continuing the full scan.

Do not assume that every `401` response means the endpoint does not exist.

It may indicate an authentication problem rather than a missing resource.

## 11. Mutual TLS Authentication

Some applications require client certificates in addition to normal HTTPS server authentication.

This mechanism is known as **Mutual TLS (mTLS)**.

In mTLS:

- The client verifies the server certificate.
- The server verifies the client certificate.

FFUF supports client certificate authentication through two options:

| Option | Description |
|---|---|
| `-cc` | Client certificate file |
| `-ck` | Client private key file |

Both options are required together.

### Example

```bash
ffuf \
  -w wordlist.txt \
  -u https://example.local/FUZZ \
  -cc client.pem \
  -ck client.key
```

The certificate and private key allow FFUF to establish a client-authenticated TLS connection when the server requires it.

### Important Consideration

The client certificate is different from an application session cookie or bearer token.

mTLS authentication occurs during the TLS connection process, while cookies and authorization headers are part of HTTP requests.

## 12. Dynamic Authentication and Preflight Requests

Some applications use authentication values that change frequently.

For example:

- CSRF tokens
- Dynamic session identifiers
- One-time request tokens
- Form-generated authentication values

A static header or cookie may not be sufficient for these applications.

Recent FFUF versions provide **Preflight and Postflight Requests** to support workflows involving additional HTTP requests before and after fuzzing requests.

### Understanding Preflight Requests

A preflight request is an HTTP request that FFUF sends before a fuzzing request.

It can be used to obtain dynamic values from the application.

For example:

```text
Preflight Request
       |
       v
Application Response
       |
       v
Extract Dynamic Token
       |
       v
Insert Token into Fuzzing Request
       |
       v
Send Fuzzing Request
```

### Preflight Options

| Option | Description |
|---|---|
| `-preflight` | Specifies a raw HTTP request file to execute before fuzzing requests |
| `-preflight-var` | Extracts a value from a preflight response |
| `-preflight-mode` | Controls how preflight requests are executed |
| `-preflight-error` | Controls behavior when preflight requests fail |

### Example Request Structure

Suppose the application requires a CSRF token in a request header.

The preflight request retrieves the token:

```http
GET /login HTTP/1.1
Host: example.local
```

The response contains:

```http
HTTP/1.1 200 OK
Set-Cookie: session=abc123

<input type="hidden" name="csrf_token" value="a1b2c3d4">
```

A preflight variable can extract the token using a regular expression:

```bash
-preflight-var 'CSRFTOKEN:csrf_token=([a-zA-Z0-9]+)'
```

The extracted value can then be inserted into the main fuzzing request.

### Example Main Request

```http
POST /search HTTP/1.1
Host: example.local
Cookie: session=abc123
X-CSRF-Token: CSRFTOKEN
Content-Type: application/x-www-form-urlencoded

query=FUZZ
```

The keyword `CSRFTOKEN` is replaced with the extracted value.

### Important Considerations

- Preflight requests require raw HTTP request files.
- Variable extraction uses regular expressions.
- Preflight requests can inherit configured authentication headers and cookies.
- Preflight requests count toward FFUF's request rate limits.
- Dynamic values should be inserted only into appropriate request components.

This functionality is particularly useful when applications require fresh CSRF tokens or other changing values.

## 13. Preflight Execution Modes

FFUF provides different execution modes for preflight requests.

| Mode | Description |
|---|---|
| `per-request` | Executes the preflight request before every fuzzing request |
| `per-thread` | Executes the preflight request once per worker thread |

### Per-Request Mode

```bash
-preflight-mode per-request
```

This is useful when the application requires a fresh token for every request.

However, it increases the total number of HTTP requests.

### Per-Thread Mode

```bash
-preflight-mode per-thread
```

This can reduce additional requests when a token or value can be reused by a worker thread.

The appropriate mode depends on the application's session and token behavior.

## 14. Understanding Postflight Requests

A postflight request is executed after a fuzzing request.

FFUF provides:

| Option | Description |
|---|---|
| `-postflight` | Specifies a raw HTTP request file to execute after a fuzzing request |
| `-postflight-var` | Extracts a variable from a postflight response |

Postflight requests can be useful in workflows that require cleanup or additional actions after a test request.

For example, a controlled test application may require a follow-up request to reset test state.

Postflight requests should be used carefully because they can modify application state.

## 15. Authentication and Response Analysis

Authentication changes how an application responds.

Therefore, response analysis should consider authentication state.

### Common HTTP Status Codes

| Status Code | Meaning | Possible Interpretation |
|---|---|---|
| 200 | OK | Request processed successfully |
| 301 | Moved Permanently | Resource redirected |
| 302 | Found | Temporary redirect |
| 401 | Unauthorized | Authentication required or invalid |
| 403 | Forbidden | Access denied |
| 404 | Not Found | Resource not found |
| 500 | Internal Server Error | Server-side error |

### Important Distinctions

A `401` response does not automatically mean that a resource is unavailable.

A `403` response does not automatically mean that a resource is uninteresting.

A `200` response does not automatically prove that authentication succeeded.

Some applications return generic pages or redirect users to login pages.

Always compare responses and verify the actual application behavior.

## 16. Practical Workflow

A structured authentication workflow helps avoid misleading results.

### Step 1 — Test an Unauthenticated Request

```bash
ffuf \
  -w directories.txt \
  -u https://example.local/FUZZ \
  -mc all
```

Record the initial response behavior.

### Step 2 — Obtain a Valid Session

Log in through the application's normal authentication process.

Obtain the required session cookie or access token from an authorized test account.

### Step 3 — Test an Authenticated Request

Using a session cookie:

```bash
ffuf \
  -w directories.txt \
  -u https://example.local/FUZZ \
  -b 'session=YOUR_SESSION_VALUE' \
  -mc all
```

Or using a bearer token:

```bash
ffuf \
  -w endpoints.txt \
  -u https://example.local/api/FUZZ \
  -H 'Authorization: Bearer YOUR_ACCESS_TOKEN' \
  -mc all
```

### Step 4 — Compare Results

Compare the unauthenticated and authenticated responses.

Look for:

- New accessible paths
- Different status codes
- Different response sizes
- Login redirects
- Permission-related responses

### Step 5 — Verify Session Validity

Test a known protected endpoint periodically.

If the application starts returning authentication errors, verify the session before interpreting the remaining results.

### Step 6 — Use Dynamic Token Handling When Necessary

If the application requires changing tokens, investigate whether preflight requests can retrieve and insert those values.

## 17. Common Mistakes

| Mistake | Explanation | Solution |
|---|---|---|
| Using an expired session | The server rejects the supplied cookie or token | Obtain a valid session |
| Incorrect Authorization format | The server expects a specific authentication scheme | Verify the required header format |
| Confusing authentication with authorization | A logged-in user may still lack permissions | Check account privileges |
| Ignoring 401 responses | Authentication failures may be mistaken for missing resources | Verify the session |
| Ignoring 403 responses | Restricted resources may still exist | Investigate access behavior |
| Sending cookies incorrectly | Cookie names or values may be malformed | Verify the cookie syntax |
| Using static CSRF tokens | The token may change between requests | Consider preflight extraction |
| Exposing credentials in logs | Tokens and cookies may be sensitive | Protect logs and output files |
| Using mTLS without both files | Client certificate authentication requires a certificate and key | Supply `-cc` and `-ck` together |

## 18. Security Best Practices

Authentication data should be treated as sensitive information.

Follow these practices during authorized testing:

- Use dedicated test accounts.
- Avoid sharing session cookies or access tokens.
- Do not commit credentials to Git repositories.
- Use HTTPS when transmitting credentials.
- Store private keys securely.
- Avoid writing authentication values into public logs.
- Use tokens with limited permissions whenever possible.
- Respect account lockout and rate-limiting policies.
- Confirm that the target and test accounts are within the authorized scope.

A successful authenticated fuzzing workflow should not compromise the security of the account or application being tested.

## 19. Practical Exercise

Use a local test application or another explicitly authorized target.

### Task 1 — Unauthenticated Discovery

Run a directory scan without authentication.

Record the HTTP status codes returned by protected paths.

### Task 2 — Cookie Authentication

Run:

```bash
ffuf \
  -w directories.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -b 'session=YOUR_SESSION_VALUE' \
  -mc all
```

Compare the results with the unauthenticated scan.

### Task 3 — Bearer Token Authentication

Run:

```bash
ffuf \
  -w endpoints.txt \
  -u http://127.0.0.1:8080/api/FUZZ \
  -H 'Authorization: Bearer YOUR_ACCESS_TOKEN' \
  -mc all
```

Observe the API responses.

### Task 4 — Multiple Authentication Headers

Send an authorization header together with an additional application header.

Explain why an application may require multiple headers.

### Task 5 — Authentication State Analysis

Compare the responses from:

- An unauthenticated request
- An authenticated request
- An authenticated request with insufficient permissions
- An authenticated request with an expired session

Explain the differences.

### Task 6 — Dynamic Token Handling

Review FFUF's preflight functionality.

Identify:

1. How a preflight request is configured.
2. How `-preflight-var` extracts a value.
3. How the extracted value is inserted into a fuzzing request.
4. The difference between `per-request` and `per-thread`.

### Task 7 — Analysis

Answer these questions:

1. What is the difference between authentication and authorization?
2. How does FFUF send cookies?
3. How can a bearer token be included in a request?
4. What is HTTP Basic Authentication?
5. What do `-cc` and `-ck` do?
6. Why can a valid session still receive a 403 response?
7. What is the purpose of a preflight request?
8. What is the difference between preflight and postflight?
9. Why should authentication data be protected?

## 20. Key Takeaways

- Authentication verifies identity, while authorization determines access permissions.
- FFUF supports authentication through HTTP headers and cookies.
- `-H` can send authorization headers, bearer tokens, and API keys.
- `-b` provides a convenient way to send cookies.
- HTTP Basic Authentication uses Base64-encoded credentials.
- `-cc` and `-ck` support mutual TLS client authentication.
- Authenticated fuzzing can reveal resources unavailable to unauthenticated users.
- Session expiration can change the results of a long-running scan.
- Preflight requests can retrieve dynamic values before fuzzing requests.
- Postflight requests can perform follow-up actions.
- Authentication state must be considered during response analysis.
- Credentials, cookies, tokens, and private keys must be protected.

## 21. Next Lesson

In the next lesson, we will explore **Proxy and Replay Proxy**.

We will learn how to route FFUF traffic through HTTP and SOCKS5 proxies, inspect requests using interception tools, and replay matched requests through a separate proxy for further analysis.

## References

- [FFUF Official Documentation — Request Options](https://github.com/ffuf/ffuf/wiki/Request-options)
- [FFUF Official Documentation — Preflight and Postflight](https://github.com/ffuf/ffuf/wiki/Preflight-and-postflight)
- [FFUF Official CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Configuration Documentation](https://github.com/ffuf/ffuf/wiki/Configuration)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>