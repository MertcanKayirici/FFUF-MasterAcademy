# 33 - Authentication and Session Management

> **FFUF Master Academy — Part 04: Advanced Features**

## 1. Introduction

Modern web applications frequently restrict access to authenticated users.

An endpoint may return different responses depending on whether the request contains valid authentication information.

For example:

- An unauthenticated request may receive `401 Unauthorized`.
- An authenticated request may receive `200 OK`.
- An authenticated user without sufficient permissions may receive `403 Forbidden`.
- An expired session may redirect the user to a login page.

These differences are important during web fuzzing.

If FFUF sends requests without the authentication information required by the application, the results may not represent the application's actual behavior for authenticated users.

FFUF supports several mechanisms for working with authentication and session information.

This lesson covers:

- HTTP authentication headers.
- Session cookies.
- Bearer tokens.
- Client certificates.
- Preflight and postflight requests.
- Session expiration.
- Authentication-aware fuzzing workflows.

All exercises must use dedicated lab accounts and authorized applications.

## 2. Understanding Authentication and Authorization

Authentication and authorization are related but different concepts.

### 2.1 Authentication

Authentication answers:

**Who are you?**

It verifies the identity of a user or client.

Common mechanisms include:

- Username and password.
- Session cookies.
- Bearer tokens.
- API keys.
- Client certificates.

### 2.2 Authorization

Authorization answers:

**What are you allowed to access?**

It determines whether an authenticated identity has permission to perform a particular operation.

For example:

| User | Permission |
|---|---|
| Anonymous | Public pages |
| Viewer | Read-only resources |
| Editor | Read and modify resources |
| Administrator | Administrative resources |

An authenticated request does not automatically have permission to access every endpoint.

### 2.3 Why This Matters for FFUF

Consider a protected endpoint:

```text
GET /api/admin/users
```

An unauthenticated request may return:

```http
HTTP/1.1 401 Unauthorized
```

An authenticated request may return:

```http
HTTP/1.1 200 OK
```

If FFUF does not include the required authentication information, it may only discover the unauthenticated response behavior.

Authentication must therefore be considered when planning the fuzzing workflow.

## 3. Authentication Through HTTP Headers

HTTP headers are commonly used to transmit authentication information.

The most familiar example is the `Authorization` header.

Example:

```http
Authorization: Bearer LAB_ACCESS_TOKEN
```

FFUF supports custom headers through the `-H` option.

### 3.1 Using a Bearer Token

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/FUZZ \
  -w endpoints.txt \
  -H "Authorization: Bearer LAB_ACCESS_TOKEN"
```

The same token is included in each generated request.

This is useful when testing endpoints that require a fixed lab access token.

### 3.2 Using Multiple Headers

An application may require more than one header.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/FUZZ \
  -w endpoints.txt \
  -H "Authorization: Bearer LAB_ACCESS_TOKEN" \
  -H "Accept: application/json" \
  -H "X-Client-Type: academy-lab"
```

Each header is included in the request.

### 3.3 Important Considerations

- Use valid credentials belonging to your lab account.
- Do not place production secrets directly in shared command history.
- Confirm that the token has not expired.
- Verify the required authorization scheme.
- Do not assume every application uses Bearer authentication.

## 4. Session-Based Authentication

Some applications use server-managed sessions.

After a successful login, the application sends a session cookie to the browser.

Example response:

```http
HTTP/1.1 200 OK
Set-Cookie: session=LAB_SESSION_VALUE; HttpOnly; Path=/
```

The browser sends the cookie with subsequent requests.

Example:

```http
GET /dashboard HTTP/1.1
Host: 127.0.0.1:8000
Cookie: session=LAB_SESSION_VALUE
```

FFUF can include cookies using the `-b` option.

### 4.1 Using `-b`

Syntax:

```text
-b COOKIE_VALUE
```

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/dashboard/FUZZ \
  -w paths.txt \
  -b "session=LAB_SESSION_VALUE"
```

The session cookie is included in each generated request.

### 4.2 Multiple Cookies

An application may use several cookies.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/FUZZ \
  -w endpoints.txt \
  -b "session=LAB_SESSION_VALUE; preferences=dark"
```

The cookie string should follow normal HTTP cookie formatting.

### 4.3 Cookie Header Alternative

You can also provide cookies through the `Cookie` header.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/FUZZ \
  -w endpoints.txt \
  -H "Cookie: session=LAB_SESSION_VALUE"
```

The `-b` option is specifically intended for cookie configuration.

Avoid unnecessarily defining the same cookie through multiple mechanisms.

## 5. Understanding Session Expiration

Sessions are not necessarily permanent.

A session may expire because:

- Its configured lifetime has ended.
- The user logged out.
- The server invalidated the session.
- The application rotated its session identifier.
- The account's security state changed.
- An administrator revoked access.

An expired session may produce:

```http
HTTP/1.1 401 Unauthorized
```

Or:

```http
HTTP/1.1 302 Found
Location: /login
```

Some applications may instead return an ordinary HTML login page with status `200`.

This means status codes alone may not be sufficient to identify an expired session.

### 5.1 Detecting an Expired Session

Compare a known authenticated response with a response generated using the suspected expired session.

Inspect:

- HTTP status.
- Response size.
- Redirect location.
- Response body.
- Authentication-related headers.
- Application logs, when available.

### 5.2 Practical Recommendation

Before a long fuzzing operation:

1. Obtain a valid lab session.
2. Test one known protected endpoint.
3. Confirm the expected authenticated response.
4. Start with a small fuzzing run.
5. Check whether the session remains valid.
6. Repeat validation when results become inconsistent.

FFUF does not automatically guarantee that a static cookie remains valid throughout a long operation.

## 6. Basic Authentication

HTTP Basic Authentication sends credentials through the `Authorization` header using Base64 encoding.

The general structure is:

```text
Authorization: Basic BASE64(username:password)
```

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/protected/FUZZ \
  -w paths.txt \
  -H "Authorization: Basic BASE64_LAB_CREDENTIALS"
```

FFUF can also use a precomputed Basic authentication value.

The important point is that Basic Authentication is still transmitted through an HTTP header.

### 6.1 Security Considerations

Base64 is an encoding, not encryption.

Basic Authentication should be used over HTTPS outside isolated local labs.

Never assume that Base64-encoded credentials are protected from interception.

## 7. Client Certificate Authentication

Some applications require a client certificate before allowing access.

This mechanism is commonly associated with mutual TLS (mTLS).

During a mutual TLS connection:

1. The client connects to the server.
2. The server requests a client certificate.
3. The client presents its certificate.
4. The server validates the certificate.
5. The connection proceeds if authentication succeeds.

FFUF provides certificate-related options.

| Option | Purpose |
|---|---|
| `-cc` | Client certificate file |
| `-ck` | Client key file |

### 7.1 Example

```bash
ffuf \
  -u https://127.0.0.1:8443/api/FUZZ \
  -w endpoints.txt \
  -cc client.crt \
  -ck client.key
```

The certificate and private key must belong to the authorized testing environment.

### 7.2 Certificate Validation

A client certificate is not the same as server certificate verification.

Do not confuse:

- Client authentication.
- Server identity verification.
- TLS encryption.

Each serves a different purpose.

## 8. Preflight Requests

Some applications require an initial request before the main operation.

For example, a session may need to be initialized before a protected endpoint can be accessed.

FFUF provides preflight request options:

| Option | Purpose |
|---|---|
| `-ach` | Enable per-host autocalibration |
| `-acc` | Add a custom autocalibration string |
| `-acs` | Configure autocalibration strategies |

These options belong to the autocalibration functionality, not to application login workflows.

For authentication-related request sequencing, FFUF also provides preflight and postflight request options in supported versions.

### 8.1 Understanding Preflight Requests

A preflight request is executed before the main fuzzing request.

It can be used in a workflow where an initial request must establish or prepare application state.

Conceptual sequence:

```text
Preflight Request
       |
       v
Application Preparation
       |
       v
Main FFUF Requests
```

### 8.2 Configuration

The relevant CLI options are:

- `-pre`
- `-pre-url`

Consult the installed FFUF version's CLI help for the exact syntax and supported request configuration.

A preflight request is not a universal authentication solution. It does not automatically understand every application's login flow or extract arbitrary tokens from responses.

## 9. Postflight Requests

A postflight request runs after the main fuzzing workflow.

It can be useful when an application requires a follow-up operation.

Conceptual sequence:

```text
Preflight Request
       |
       v
Main Fuzzing Requests
       |
       v
Postflight Request
```

The relevant option is:

```text
-post
```

Check the installed version's CLI documentation for the exact syntax.

### 9.1 Important Limitation

Do not assume that postflight requests automatically perform cleanup, invalidate sessions, or reverse changes made by the main operation.

Those behaviors depend on the application and the configured request.

Design cleanup operations explicitly for the lab environment.

## 10. Authentication with Raw HTTP Requests

Authentication information can also be included in raw HTTP request templates.

Example:

```http
GET /api/profile HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer LAB_ACCESS_TOKEN
Accept: application/json
Connection: close
```

Save the request as `authenticated-request.txt`.

Execute:

```bash
ffuf \
  -request authenticated-request.txt \
  -request-proto http \
  -w endpoints.txt
```

This approach is useful when the request requires several application-specific headers.

### 10.1 Session Cookie in a Raw Request

```http
GET /dashboard/FUZZ HTTP/1.1
Host: 127.0.0.1:8000
Cookie: session=LAB_SESSION_VALUE
Accept: text/html
Connection: close
```

Command:

```bash
ffuf \
  -request authenticated-request.txt \
  -w paths.txt
```

The authentication information is preserved in the request template.

## 11. Authentication-Aware Fuzzing Workflow

A reliable authentication-aware workflow should validate the session before and during testing.

### Stage 1 — Understand the Authentication Mechanism

Determine whether the application uses:

- Basic Authentication.
- Bearer tokens.
- Session cookies.
- API keys.
- Client certificates.
- Another application-specific mechanism.

### Stage 2 — Obtain Valid Lab Credentials

Authenticate through the normal application workflow.

Use a dedicated test account.

### Stage 3 — Prepare the Request

Configure the necessary headers, cookies, or certificate files.

### Stage 4 — Validate Authentication

Send a request to an endpoint that should be accessible to the test account.

Confirm that the response is consistent with the expected authenticated state.

### Stage 5 — Configure FFUF

Select the appropriate input source and fuzzing position.

Add the authentication configuration.

### Stage 6 — Execute a Controlled Test

Begin with a small input dataset and conservative request settings.

### Stage 7 — Monitor Session Validity

Watch for redirects, authentication failures, and unexpected response changes.

### Stage 8 — Analyze and Document

Separate genuine application findings from authentication-related failures.

Workflow:

```text
Identify Authentication
         |
         v
Obtain Lab Credentials
         |
         v
Prepare HTTP Request
         |
         v
Validate Session
         |
         v
Configure FFUF
         |
         v
Execute Controlled Fuzzing
         |
         v
Monitor Authentication
         |
         v
Analyze Results
```

## 12. Common Authentication Problems

| Symptom | Possible explanation |
|---|---|
| `401 Unauthorized` | Missing or invalid credentials |
| `403 Forbidden` | Authenticated identity lacks permission |
| `302 Found` to login | Session may be missing or expired |
| Repeated login page responses | Authentication information may not be accepted |
| Inconsistent responses | Session state or application state may have changed |
| TLS connection failure | Certificate or TLS configuration issue |
| Successful login but failed endpoint | Authorization or endpoint-specific requirements |

### 12.1 Incorrect Authorization Scheme

An application expecting:

```http
Authorization: Bearer TOKEN
```

may reject:

```http
Authorization: Basic TOKEN
```

The scheme must match the application's authentication mechanism.

### 12.2 Missing CSRF Token

Some applications require a CSRF token in addition to a valid session cookie.

For example:

```http
Cookie: session=LAB_SESSION_VALUE
X-CSRF-Token: LAB_CSRF_TOKEN
```

A request containing only the session cookie may be rejected.

### 12.3 Incorrect Cookie Name

The application may expect:

```http
Cookie: app_session=VALUE
```

rather than:

```http
Cookie: session=VALUE
```

Cookie names are application-specific.

### 12.4 Insufficient Permissions

A valid token may belong to a user who cannot access the requested endpoint.

Authentication success does not prove authorization success.

## 13. Security and Operational Considerations

Authentication data is sensitive.

A fuzzing workflow must protect it.

### 13.1 Protect Tokens and Cookies

Avoid:

- Publishing tokens in public repositories.
- Sharing raw request files containing active sessions.
- Committing private certificates.
- Including credentials in screenshots.
- Leaving secrets in shared logs.

### 13.2 Use Dedicated Test Accounts

Use accounts created specifically for the lab.

Assign only the permissions required for the exercise.

### 13.3 Avoid Unnecessary Privileged Testing

Do not use administrator credentials when a normal test account is sufficient.

### 13.4 Control Session Lifetime

Keep testing sessions short-lived where possible.

Revalidate authentication when results become inconsistent.

### 13.5 Protect Client Private Keys

Client private keys should remain private and should not be included in academy repositories.

## 14. Practical Lab

### Lab Environment

Use a local application that provides:

- A login endpoint.
- A protected profile endpoint.
- A protected API endpoint.
- At least two test roles.
- A session-based authentication mechanism.

Target:

```text
http://127.0.0.1:8000
```

Use only synthetic credentials and sessions.

### Task 1 — Identify Authentication Behavior

Send a request without authentication:

```bash
curl -i http://127.0.0.1:8000/api/profile
```

Record:

- Status code.
- Response headers.
- Response body.
- Redirect behavior.

Then authenticate through the normal lab login process and repeat the request with valid credentials.

Compare the responses.

### Task 2 — Use a Bearer Token

Create a lab token through the application's normal authentication workflow.

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/FUZZ \
  -w endpoints.txt \
  -H "Authorization: Bearer LAB_ACCESS_TOKEN"
```

Questions:

1. What does the Authorization header contain?
2. Why does the token need to be valid?
3. What response might an expired token produce?

### Task 3 — Use a Session Cookie

Obtain a dedicated lab session.

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/dashboard/FUZZ \
  -w paths.txt \
  -b "session=LAB_SESSION_VALUE"
```

Questions:

1. What is a session cookie?
2. How does `-b` help?
3. What happens when the session expires?

### Task 4 — Compare Authentication Methods

Test the same protected endpoint using:

- No authentication.
- Bearer token.
- Session cookie.

Record the differences.

Explain which authentication mechanism the application accepts.

### Task 5 — Use Multiple Headers

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/FUZZ \
  -w endpoints.txt \
  -H "Authorization: Bearer LAB_ACCESS_TOKEN" \
  -H "Accept: application/json" \
  -H "X-Client-Type: academy-lab"
```

Questions:

1. How many custom headers are included?
2. Why might an application require additional headers?
3. How can you verify which headers were received?

### Task 6 — Test an Authenticated Raw Request

Create `auth-request.txt`:

```http
GET /api/profile HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer LAB_ACCESS_TOKEN
Accept: application/json
Connection: close
```

Execute:

```bash
ffuf \
  -request auth-request.txt \
  -request-proto http \
  -w endpoints.txt
```

Document the request structure and response behavior.

### Task 7 — Investigate Session Expiration

Use a lab session with a short configured lifetime.

1. Authenticate.
2. Confirm access to the protected endpoint.
3. Wait for the session to expire.
4. Repeat the request.
5. Compare the responses.

Document how session expiration affects the fuzzing workflow.

### Task 8 — Compare Authentication and Authorization

Create or use two lab accounts:

- Viewer.
- Administrator.

Test an endpoint that requires administrator permissions.

Compare:

- Unauthenticated response.
- Viewer response.
- Administrator response.

Explain the difference between authentication and authorization.

### Task 9 — Investigate Client Certificate Authentication

If your lab supports mutual TLS:

1. Obtain the lab client certificate.
2. Obtain its corresponding private key.
3. Test the endpoint without the certificate.
4. Test with the certificate.
5. Compare the connection behavior.

Use:

```bash
ffuf \
  -u https://127.0.0.1:8443/api/FUZZ \
  -w endpoints.txt \
  -cc client.crt \
  -ck client.key
```

Do not use private certificates from real production environments.

### Task 10 — Build an Authentication-Aware Workflow

Create a complete testing workflow that includes:

- Authentication mechanism identification.
- Lab credential acquisition.
- Request preparation.
- Session validation.
- FFUF configuration.
- Controlled fuzzing.
- Session monitoring.
- Result analysis.

### Task 11 — Write a Technical Report

Include:

- Authentication mechanism.
- Authorization model.
- Request headers.
- Cookie configuration.
- Token behavior.
- Session expiration observations.
- HTTP response differences.
- FFUF configuration.
- Errors encountered.
- Final conclusions.

## 15. Key Takeaways

- Authentication verifies identity; authorization determines permissions.
- FFUF can include authentication headers through `-H`.
- The `-b` option supplies cookies.
- Bearer tokens are commonly transmitted through the Authorization header.
- Basic Authentication also uses the Authorization header.
- Client certificate authentication is supported through `-cc` and `-ck`.
- Raw HTTP request files can preserve authentication headers and cookies.
- Session information may expire or become invalid.
- A valid session does not guarantee access to every endpoint.
- CSRF tokens and application-specific headers may be required.
- Preflight and postflight request functionality should be configured according to the installed FFUF version.
- Authentication failures must be distinguished from genuine endpoint discovery results.
- Dedicated test accounts and protected credentials are essential for safe testing.

## 16. Next Lesson

The next lesson explores:

**34 - Proxy and Replay Proxy**

Topics will include:

- Understanding HTTP proxies.
- Configuring FFUF with `-x`.
- Working with interception proxies.
- Understanding replay proxy behavior.
- Using `-replay-proxy`.
- Inspecting matched requests.
- Comparing proxy and replay proxy workflows.
- Practical proxy-based fuzzing.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki — CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [MDN — HTTP Authentication](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Authentication)
- [OWASP — Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [OWASP — Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>