# 13 — Authentication Reference

## 1. Overview

Authentication is the process of verifying the identity of a user, client, or system before granting access to protected resources.

Many web applications restrict access to certain endpoints based on authentication state.

FFUF can send authenticated HTTP requests by configuring headers, cookies, client certificates, and request sequences.

Authentication-related testing may involve:

- HTTP Basic Authentication
- Bearer token authentication
- API keys
- Cookie-based authentication
- Session management
- CSRF tokens
- Mutual TLS authentication
- Dynamic authentication workflows
- Preflight and postflight requests

This reference explains how to configure these mechanisms when using FFUF.

---

## 2. Authentication Options Overview

FFUF does not provide a separate universal authentication engine. Authentication is primarily configured through HTTP request options.

| Mechanism | FFUF Option | Description |
|---|---|---|
| Basic Authentication | `-H` | Supply an Authorization header. |
| Bearer Authentication | `-H` | Supply a Bearer token. |
| API Key | `-H` | Send an API key through a header. |
| Cookie Authentication | `-b` | Send session cookies. |
| Custom Authentication | `-H` | Configure application-specific headers. |
| Client Certificate | `-cc` | Provide a client certificate. |
| Client Private Key | `-ck` | Provide the corresponding private key. |
| Raw Authenticated Request | `-request` | Load a request containing authentication data. |
| Dynamic Authentication | `-preflight` | Execute setup requests before fuzzing. |
| Dynamic Token Extraction | `-preflight-var` | Extract values from preflight responses. |

---

## 3. HTTP Basic Authentication

HTTP Basic Authentication is an authentication scheme that sends a Base64-encoded username and password.

The encoded value is transmitted through the HTTP `Authorization` header.

Header format:

```http
Authorization: Basic BASE64_ENCODED_CREDENTIALS
```

### 3.1 Understanding the Format

Basic Authentication uses the following structure:

```text
username:password
```

The resulting string is Base64-encoded.

Example credentials:

```text
admin:password123
```

Generate the encoded value:

```bash
echo -n 'admin:password123' | base64
```

Example output:

```text
YWRtaW46cGFzc3dvcmQxMjM=
```

The resulting header is:

```http
Authorization: Basic YWRtaW46cGFzc3dvcmQxMjM=
```

Base64 is an encoding format, not encryption. Basic Authentication should be used over HTTPS.

### 3.2 Using Basic Authentication with FFUF

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://example.local/FUZZ \
  -H 'Authorization: Basic YWRtaW46cGFzc3dvcmQxMjM='
```

### 3.3 Testing an Authorized Environment

When testing an application you own, provide the credentials issued for the test account.

Do not place real production credentials in public command examples or repository documentation.

---

## 4. HTTP Bearer Token Authentication

Bearer Authentication is commonly used by APIs and applications that rely on access tokens.

The token is supplied through the `Authorization` header.

Header format:

```http
Authorization: Bearer ACCESS_TOKEN
```

### 4.1 Basic FFUF Example

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u https://example.local/api/FUZZ \
  -H 'Authorization: Bearer YOUR_ACCESS_TOKEN'
```

### 4.2 Bearer Token in a Custom Header

Some applications use non-standard authentication headers.

Example:

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u https://example.local/api/FUZZ \
  -H 'X-Access-Token: YOUR_ACCESS_TOKEN'
```

### 4.3 Token Expiration

Access tokens may expire during a fuzzing operation.

Possible symptoms include:

- HTTP 401 Unauthorized responses
- HTTP 403 Forbidden responses
- Redirects to a login page
- Unexpected response sizes
- Changes in application behavior

Before interpreting results, verify that the token remains valid.

### 4.4 JWT Authentication

JSON Web Tokens are commonly used as Bearer tokens.

A JWT generally consists of three Base64URL-encoded components:

```text
HEADER.PAYLOAD.SIGNATURE
```

Example request:

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u https://example.local/api/FUZZ \
  -H 'Authorization: Bearer YOUR_JWT'
```

FFUF does not automatically generate, sign, refresh, or validate JWTs.

You must provide a valid token or implement an appropriate authentication workflow.

---

## 5. API Key Authentication

APIs may use API keys to identify and authorize clients.

The key can be transmitted through an HTTP header or a query parameter, depending on the application's design.

### 5.1 API Key in a Header

Example:

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u https://example.local/api/FUZZ \
  -H 'X-API-Key: YOUR_API_KEY'
```

### 5.2 API Key in Authorization

Some services use a custom Authorization scheme.

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u https://example.local/api/FUZZ \
  -H 'Authorization: ApiKey YOUR_API_KEY'
```

### 5.3 API Key in a Query Parameter

Some applications accept API keys through query parameters.

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u 'https://example.local/api/FUZZ?api_key=YOUR_API_KEY'
```

### 5.4 Important Considerations

API keys should be handled as secrets.

Avoid:

- Committing API keys to Git repositories.
- Sharing authenticated terminal screenshots.
- Publishing command histories containing credentials.
- Writing credentials directly into public documentation.

---

## 6. Cookie-Based Authentication

Many web applications use cookies to maintain authenticated sessions.

A typical authenticated session may contain a cookie such as:

```http
Cookie: session=SESSION_VALUE
```

FFUF provides the `-b` option for sending cookie data.

### 6.1 Basic Cookie Authentication

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://example.local/FUZZ \
  -b 'session=YOUR_SESSION_VALUE'
```

### 6.2 Multiple Cookies

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://example.local/FUZZ \
  -b 'session=SESSION_VALUE; role=user; language=en'
```

### 6.3 Cookie Header Alternative

Cookie information can also be supplied through `-H`.

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://example.local/FUZZ \
  -H 'Cookie: session=YOUR_SESSION_VALUE'
```

Both approaches can be used to send cookie data.

### 6.4 Using Browser Sessions

An authenticated browser request can be useful when reproducing an application's behavior.

A typical workflow:

1. Authenticate to the application using an authorized test account.
2. Inspect the request in browser developer tools or an intercepting proxy.
3. Identify the required cookies.
4. Supply the cookie values to FFUF.
5. Verify that the application recognizes the authenticated session.

### 6.5 Session Expiration

Session cookies may become invalid because of:

- Expiration
- Logout
- Session rotation
- Password changes
- Server-side session invalidation
- Security policy enforcement

Do not assume that a cookie remains valid throughout a long-running scan.

---

## 7. CSRF Token Authentication

Cross-Site Request Forgery protection is commonly used by web applications to validate state-changing requests.

A CSRF token is often generated when a session or form is initialized.

The application expects the token to be included in subsequent requests.

Common locations include:

```http
X-CSRF-Token: TOKEN_VALUE
```

or:

```text
csrf_token=TOKEN_VALUE
```

### 7.1 Static CSRF Token

If the application uses a token that remains valid during the scan, it can be supplied directly.

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u https://example.local/api/search \
  -X POST \
  -H 'Content-Type: application/json' \
  -H 'X-CSRF-Token: YOUR_CSRF_TOKEN' \
  -b 'session=YOUR_SESSION_VALUE' \
  -d '{"query":"FUZZ"}'
```

### 7.2 Dynamic CSRF Tokens

Some applications generate a new CSRF token for each request or session.

A static token may therefore stop working.

FFUF provides preflight requests and variable extraction to support workflows that require fresh values.

See Section 10 for details.

---

## 8. Raw Authenticated HTTP Requests

The `-request` option can load a complete HTTP request containing authentication information.

This is useful when an application requires several headers, cookies, or a specific request structure.

### 8.1 Example Request File

Create `authenticated-request.txt`:

```http
GET /api/FUZZ HTTP/1.1
Host: example.local
User-Agent: FFUF-Master-Academy
Accept: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN
Cookie: session=YOUR_SESSION_VALUE
```

### 8.2 Execute the Request

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -request authenticated-request.txt \
  -request-proto https
```

### 8.3 Advantages

Raw request files are particularly useful when:

- Reproducing browser requests
- Testing authenticated API endpoints
- Working with complex headers
- Maintaining a reusable request template
- Debugging request formatting

For complete request-file behavior, see:

`12_Request_Options_Reference.md`

---

## 9. Mutual TLS Authentication

Mutual TLS (mTLS) is an authentication mechanism in which both the client and server authenticate themselves using certificates.

FFUF supports client certificate authentication through:

- `-cc`: Client certificate
- `-ck`: Client private key

Both options must be supplied together.

### 9.1 Example

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u https://example.local/api/FUZZ \
  -cc client.pem \
  -ck client.key
```

### 9.2 Requirements

Before using client certificates, verify that:

- The certificate is valid.
- The private key matches the certificate.
- The target accepts the certificate's issuing authority.
- The certificate is authorized for the application.

### 9.3 Security Considerations

Client private keys are sensitive authentication material.

Never commit private keys to public repositories or include them in screenshots and shared logs.

For more information, see:

`12_Request_Options_Reference.md`

---

## 10. Dynamic Authentication with Preflight Requests

Some applications require an authentication or initialization request before the main fuzzing request.

Examples include:

- Fetching a CSRF token
- Creating a session
- Logging in
- Obtaining a temporary authorization value
- Initializing an application workflow

FFUF supports preflight and postflight requests in recent versions.

These features are particularly useful when authentication values must be extracted dynamically.

### 10.1 Preflight Overview

A preflight request is executed before a fuzzing request.

FFUF can extract a value from the preflight response using a regular expression and inject it into the main request.

The relevant options are:

| Option | Description |
|---|---|
| `-preflight` | Specify a raw HTTP request file executed before fuzzing requests. |
| `-preflight-var` | Extract a variable from a preflight response using a regular expression. |
| `-preflight-mode` | Choose between `per-request` and `per-thread`. |
| `-preflight-error` | Define how FFUF handles preflight failures. |

### 10.2 Example: Fetching a CSRF Token

Suppose an application returns a CSRF token from:

```http
GET /login HTTP/1.1
Host: example.local
```

Create a file named `login.txt`:

```http
GET /login HTTP/1.1
Host: example.local
```

Assume the response contains:

```text
csrf_token=abc123def456
```

The token can be extracted using:

```bash
-preflight-var 'CSRFTOKEN:csrf_token=([a-zA-Z0-9]+)'
```

The first regular-expression capture group becomes the value of `CSRFTOKEN`.

### 10.3 Main FFUF Command

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://example.local/FUZZ \
  -preflight login.txt \
  -preflight-var 'CSRFTOKEN:csrf_token=([a-zA-Z0-9]+)' \
  -H 'X-CSRF-Token: CSRFTOKEN'
```

Conceptual workflow:

1. FFUF sends the preflight request.
2. The application returns a response containing the CSRF token.
3. FFUF extracts the token using the regular expression.
4. The extracted value is assigned to `CSRFTOKEN`.
5. FFUF substitutes the value into the main request.
6. The fuzzing request is transmitted.

### 10.4 Variable Naming

Choose distinctive variable names.

For example:

```text
CSRFTOKEN
SESSIONTOKEN
AUTHVALUE
```

Preflight variables use text substitution.

A short or common variable name can unintentionally match other parts of the request.

### 10.5 Multiple Preflight Requests

Multiple preflight requests can be chained.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://example.local/FUZZ \
  -preflight login.txt \
  -preflight-var 'SESSION:sid=([a-zA-Z0-9]+)' \
  -preflight token.txt \
  -preflight-var 'CSRF:token=([a-zA-Z0-9]+)' \
  -H 'Cookie: session=SESSION' \
  -H 'X-CSRF-Token: CSRF'
```

Variables extracted from earlier preflight responses can be used in subsequent requests.

### 10.6 Preflight Execution Modes

FFUF supports two preflight modes.

| Mode | Behavior |
|---|---|
| `per-request` | Executes the preflight chain before every fuzzing request. |
| `per-thread` | Executes the preflight chain once per worker thread and reuses extracted values. |

The default mode is:

```text
per-request
```

Example:

```bash
-preflight-mode per-thread
```

**per-request**

Advantages:

- Obtains fresh values frequently.
- Useful when tokens change between requests.
- Reduces the risk of using expired values.

Disadvantages:

- Increases the total number of requests.
- Can create additional server load.
- May significantly increase scan duration.

**per-thread**

Advantages:

- Reduces repeated authentication requests.
- Can improve efficiency.
- Useful when tokens remain valid throughout the scan.

Disadvantages:

- Captured values are not automatically refreshed.
- Expired tokens may cause subsequent requests to fail.
- Each worker thread maintains its own preflight state.

### 10.7 Handling Preflight Errors

The `-preflight-error` option controls what happens when a preflight request fails or its extraction expression does not match.

Available values:

| Value | Behavior |
|---|---|
| `abort` | Fail the associated request. |
| `ignore` | Continue without the extracted variable. |

The default is:

```text
abort
```

Example:

```bash
-preflight-error abort
```

When authentication is mandatory, `abort` is generally safer because it prevents requests from silently proceeding with missing authentication values.

With `ignore`, an unavailable variable may remain as literal text in the outgoing request.

### 10.8 Preflight Rate Limiting

Preflight and postflight requests count toward FFUF's configured request rate and delay settings.

For example, `per-request` authentication may increase the total request volume substantially.

Account for this when configuring:

- `-rate`
- `-p`
- `-t`
- `-timeout`

See:

`17_Performance_Options_Reference.md`

---

## 11. Postflight Requests

A postflight request is executed after a fuzzing request.

It can be used for:

- Cleanup operations
- Workflow completion
- Session-related cleanup
- Logging
- Resetting application state

Relevant options:

| Option | Description |
|---|---|
| `-postflight` | Specify a raw HTTP request file executed after fuzzing requests. |
| `-postflight-var` | Extract a variable from a postflight response. |

Postflight requests are not a replacement for authentication.

They are useful when an application requires a follow-up operation after each test request.

### 11.1 Important Behavior

A postflight failure does not discard the result of the main fuzzing request.

The main response is still recorded, while the postflight error is logged.

---

## 12. Authentication Troubleshooting

Authentication failures can make fuzzing results misleading.

A protected endpoint may return an authentication error even when the requested path exists.

Before interpreting results, verify that the authentication mechanism works.

### 12.1 HTTP 401 Unauthorized

Possible causes:

- Missing credentials
- Invalid password
- Expired access token
- Incorrect Authorization scheme
- Invalid session

Recommended checks:

- Verify the Authorization header.
- Confirm the token is valid.
- Check the authentication scheme.
- Test the request independently.

### 12.2 HTTP 403 Forbidden

Possible causes:

- Insufficient permissions
- Invalid CSRF token
- Access policy restrictions
- Missing required headers
- Expired or invalid session

A 403 response does not automatically mean authentication failed. The user may be authenticated but lack permission.

### 12.3 Redirect to Login Page

Some applications redirect unauthenticated users to a login page.

Example:

```http
HTTP/1.1 302 Found
Location: /login
```

Possible checks:

- Confirm that the session cookie is present.
- Verify that the token has not expired.
- Inspect the redirect destination.
- Compare authenticated and unauthenticated requests.

### 12.4 Authentication State Changes

If results change during a scan, investigate:

- Session expiration
- Token rotation
- Rate limiting
- Account lockout
- CSRF token renewal
- Application-side security controls

### 12.5 Avoid False Conclusions

An HTTP 200 response does not prove that authentication succeeded.

Some applications return login pages with HTTP 200.

Likewise, an HTTP 403 response does not prove that a path does not exist.

Use multiple response characteristics when interpreting results.

See:

- `06_Matchers_Reference.md`
- `07_Filters_Reference.md`

---

## 13. Authentication Security Best Practices

### 13.1 Protect Credentials

Never commit real credentials to Git repositories.

Use placeholders in documentation:

```text
YOUR_ACCESS_TOKEN
YOUR_SESSION_VALUE
YOUR_API_KEY
```

### 13.2 Prefer HTTPS

Authentication credentials should be transmitted over encrypted connections.

Avoid sending real credentials over unencrypted HTTP.

### 13.3 Use Dedicated Test Accounts

Use accounts specifically created for authorized security testing.

Avoid using personal or production administrator accounts.

### 13.4 Minimize Permissions

Use the minimum permissions required for the test.

This reduces the potential impact of accidental destructive requests.

### 13.5 Monitor Authentication State

For long-running scans, periodically verify that authentication remains valid.

A scan that continues after token expiration may generate misleading results.

### 13.6 Protect Raw Request Files

Raw request files may contain:

- Session cookies
- Authorization headers
- API keys
- CSRF tokens
- Personal information

Treat these files as sensitive data.

Do not publish them without sanitizing their contents.

---

## 14. Practical Examples

The following commands demonstrate authentication configuration. Replace placeholders with credentials from an authorized test environment.

### Example 1 — Basic Authentication

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://example.local/FUZZ \
  -H 'Authorization: Basic YOUR_BASE64_CREDENTIALS'
```

**Objective:** Send HTTP Basic Authentication credentials.

### Example 2 — Bearer Token

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u https://example.local/api/FUZZ \
  -H 'Authorization: Bearer YOUR_ACCESS_TOKEN'
```

**Objective:** Authenticate API requests using a Bearer token.

### Example 3 — API Key

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u https://example.local/api/FUZZ \
  -H 'X-API-Key: YOUR_API_KEY'
```

**Objective:** Send an API key through a custom header.

### Example 4 — Session Cookie

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://example.local/FUZZ \
  -b 'session=YOUR_SESSION_VALUE'
```

**Objective:** Reuse an authorized authenticated session.

### Example 5 — Authenticated JSON Request

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u https://example.local/api/search \
  -X POST \
  -H 'Authorization: Bearer YOUR_ACCESS_TOKEN' \
  -H 'Content-Type: application/json' \
  -d '{"query":"FUZZ"}'
```

**Objective:** Fuzz a JSON request while supplying authentication credentials.

### Example 6 — Mutual TLS

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u https://example.local/api/FUZZ \
  -cc client.pem \
  -ck client.key
```

**Objective:** Authenticate using a client certificate and private key.

### Example 7 — Dynamic CSRF Token

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://example.local/FUZZ \
  -preflight login.txt \
  -preflight-var 'CSRFTOKEN:csrf_token=([a-zA-Z0-9]+)' \
  -H 'X-CSRF-Token: CSRFTOKEN'
```

**Objective:** Obtain a CSRF token before each fuzzing request.

---

## 15. Quick Reference

| Authentication Type | FFUF Configuration |
|---|---|
| HTTP Basic | `-H 'Authorization: Basic VALUE'` |
| Bearer Token | `-H 'Authorization: Bearer TOKEN'` |
| API Key | `-H 'X-API-Key: KEY'` |
| Custom Authorization | `-H 'Authorization: SCHEME VALUE'` |
| Session Cookie | `-b 'session=VALUE'` |
| Custom Cookie | `-H 'Cookie: name=value'` |
| Client Certificate | `-cc client.pem -ck client.key` |
| Raw Authenticated Request | `-request request.txt` |
| Preflight Request | `-preflight login.txt` |
| Dynamic Token Extraction | `-preflight-var 'NAME:REGEX'` |
| Preflight Execution Mode | `-preflight-mode per-request` |
| Preflight Error Handling | `-preflight-error abort` |
| Postflight Request | `-postflight cleanup.txt` |

---

## 16. Related References

| File | Description |
|---|---|
| `02_FFUF_CLI_Flags.md` | Complete CLI flag reference. |
| `03_FUZZ_Keyword_Reference.md` | Keyword placement and substitution. |
| `05_HTTP_Methods_Reference.md` | HTTP method reference. |
| `06_Matchers_Reference.md` | Response matching behavior. |
| `07_Filters_Reference.md` | Response filtering behavior. |
| `09_Encoders_Reference.md` | Payload encoding and transformations. |
| `12_Request_Options_Reference.md` | HTTP request configuration. |
| `14_Proxy_Reference.md` | Proxy configuration. |
| `17_Performance_Options_Reference.md` | Request rate and performance controls. |

---

## 17. Official Resources

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Wiki — Request Options](https://github.com/ffuf/ffuf/wiki/Request-options)
- [FFUF Wiki — Preflight and Postflight](https://github.com/ffuf/ffuf/wiki/Preflight-and-postflight)
- [FFUF CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Scripts — Basic Authentication Helper](https://github.com/ffuf/ffuf-scripts)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Authentication Reference<br>
  Learn • Practice • Understand
</p>