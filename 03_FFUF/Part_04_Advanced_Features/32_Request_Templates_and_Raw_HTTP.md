# 32 - Request Templates and Raw HTTP

> **FFUF Master Academy — Part 04: Advanced Features**

## 1. Introduction

Most FFUF examples use a URL and command-line options to construct HTTP requests.

For simple fuzzing tasks, this approach is sufficient.

However, real-world web applications often require more complex requests involving:

- Custom HTTP methods.
- Multiple request headers.
- Authentication cookies.
- JSON request bodies.
- Form-encoded data.
- Specific content types.
- Application-specific request structures.
- Browser-generated request details.

Reconstructing these requests manually through command-line arguments can become difficult.

FFUF supports raw HTTP request files through the `-request` option.

This feature allows you to provide an HTTP request template and specify where fuzzing should occur.

This lesson explores how raw requests work, how FFUF processes request templates, and how to build reliable fuzzing workflows.

All practical examples must be performed against owned lab applications or explicitly authorized targets.

## 2. Understanding Raw HTTP Requests

An HTTP request is composed of several parts:

1. Request line.
2. Request headers.
3. Empty line separating headers from the body.
4. Optional request body.

Example:

```http
POST /api/users HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json
Accept: application/json
Connection: close

{"username":"admin","role":"user"}
```

This request contains:

| Component | Value |
|---|---|
| Method | POST |
| Path | `/api/users` |
| HTTP version | HTTP/1.1 |
| Host | `127.0.0.1:8000` |
| Content-Type | `application/json` |
| Accept | `application/json` |
| Body | JSON data |

Raw HTTP request files preserve this structure in a reusable format.

Instead of reconstructing every component through command-line options, you can store the request in a file.

## 3. Understanding Request Templates

A request template is a reusable HTTP request containing one or more fuzzing positions.

FFUF uses the `FUZZ` keyword to identify where payloads should be inserted.

Example:

```http
GET /users/FUZZ HTTP/1.1
Host: 127.0.0.1:8000
Connection: close
```

If the wordlist contains:

```text
admin
guest
manager
```

FFUF generates requests equivalent to:

```http
GET /users/admin HTTP/1.1
Host: 127.0.0.1:8000
Connection: close
```

```http
GET /users/guest HTTP/1.1
Host: 127.0.0.1:8000
Connection: close
```

```http
GET /users/manager HTTP/1.1
Host: 127.0.0.1:8000
Connection: close
```

The template remains the same while the fuzzing position changes.

## 4. Understanding the `-request` Option

The `-request` option tells FFUF to load an HTTP request from a file.

Syntax:

```text
-request REQUEST_FILE
```

Example:

```bash
ffuf \
  -request request.txt \
  -w words.txt
```

The request file contains the HTTP request template.

The wordlist supplies the payloads.

FFUF combines these two inputs to generate the requests.

### 4.1 Basic Request File

Create a file named `request.txt`:

```http
GET /FUZZ HTTP/1.1
Host: 127.0.0.1:8000
Connection: close
```

Create `words.txt`:

```text
admin
dashboard
api
settings
```

Execute:

```bash
ffuf \
  -request request.txt \
  -w words.txt
```

FFUF inserts each wordlist entry into the `FUZZ` position.

### 4.2 Important Consideration

When using `-request`, the request file becomes the primary source of HTTP request structure.

Do not assume that URL-based options and request-file options are interchangeable.

The request template determines the method, path, headers, and body represented in the file.

Use the appropriate options for request-specific configuration.

## 5. Understanding the `-request-proto` Option

Raw request files commonly contain an HTTP/1.1 request line.

FFUF also needs to know which protocol to use when communicating with the target.

The `-request-proto` option specifies the protocol used for the request.

Syntax:

```text
-request-proto PROTOCOL
```

Example:

```bash
ffuf \
  -request request.txt \
  -request-proto http \
  -w words.txt
```

For a local HTTP lab, `http` is appropriate.

For a target using TLS, use:

```bash
ffuf \
  -request request.txt \
  -request-proto https \
  -w words.txt
```

The protocol and the request's `Host` header serve different purposes:

| Component | Purpose |
|---|---|
| Request protocol | Determines how FFUF connects |
| Host header | Identifies the requested virtual host |
| Request path | Identifies the requested resource |

Do not confuse the protocol with the HTTP method or HTTP version.

## 6. Fuzzing Different Request Components

A raw request template can contain the `FUZZ` keyword in different request locations.

This makes it possible to test multiple application input points without changing the overall request structure.

### 6.1 URL Path Fuzzing

Request:

```http
GET /FUZZ HTTP/1.1
Host: 127.0.0.1:8000
Connection: close
```

Command:

```bash
ffuf \
  -request request.txt \
  -w paths.txt
```

This tests different path values.

### 6.2 Header Fuzzing

Request:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8000
X-Test-Value: FUZZ
Connection: close
```

Command:

```bash
ffuf \
  -request request.txt \
  -w values.txt
```

This changes the value of `X-Test-Value`.

### 6.3 Cookie Fuzzing

Request:

```http
GET /profile HTTP/1.1
Host: 127.0.0.1:8000
Cookie: session=FUZZ
Connection: close
```

Command:

```bash
ffuf \
  -request request.txt \
  -w session-values.txt
```

This tests different session values in an authorized test environment.

### 6.4 Request Body Fuzzing

Request:

```http
POST /api/search HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json
Connection: close

{"query":"FUZZ"}
```

Command:

```bash
ffuf \
  -request request.txt \
  -w search-values.txt
```

The request body remains JSON while the value of `query` changes.

### 6.5 Multiple Fuzzing Positions

A raw request can contain multiple fuzzing positions.

For example:

```http
POST /api/users/FUZZ HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json
Connection: close

{"role":"FUZZ"}
```

When multiple input positions are used, configure the appropriate multiple-wordlist operation.

The available modes include:

- Clusterbomb.
- Pitchfork.
- Sniper.

The selected mode determines how the inputs are combined and how fuzzing positions are processed.

Refer to the previous lessons on multiple wordlists and fuzzing modes before configuring complex request templates.

## 7. Capturing Requests from a Browser or Proxy

A practical way to create raw request templates is to capture an existing HTTP request.

A browser or HTTP interception proxy can provide the complete request structure.

Typical workflow:

```text
Browser
   |
   v
Application Request
   |
   v
Interception Proxy
   |
   v
Captured HTTP Request
   |
   v
Save Request to File
   |
   v
Replace Input with FUZZ
   |
   v
FFUF
```

### 7.1 Capturing a Request

In an authorized lab:

1. Open the application in a browser.
2. Navigate to the functionality you want to test.
3. Capture the request using an interception proxy.
4. Inspect the method, path, headers, and body.
5. Save the request in raw HTTP format.
6. Replace the intended input value with `FUZZ`.
7. Use the request file with FFUF.

### 7.2 Why Capture Instead of Reconstruct?

Modern applications may depend on headers, cookies, and request-body formats that are easy to overlook.

Capturing the request preserves the structure that the application actually receives.

However, captured requests may contain temporary or sensitive values.

Review the request before using it.

## 8. Authentication and Session Information

Some application endpoints require an authenticated session.

A captured request may contain:

```http
Cookie: session=example-session-value
```

Or an authorization header:

```http
Authorization: Bearer example-token
```

These values may be necessary for the request to reach the intended application functionality.

### 8.1 Static Authentication Values

Example:

```http
GET /api/profile HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer LAB_ACCESS_TOKEN
Connection: close
```

The request uses a fixed authorization value.

This is useful for controlled testing with a dedicated lab account.

### 8.2 Session Expiration

Captured authentication information may expire.

If FFUF begins receiving authentication failures, investigate:

- Whether the token is still valid.
- Whether the session cookie has expired.
- Whether the application requires a CSRF token.
- Whether the request needs additional headers.
- Whether the endpoint requires a different authentication mechanism.

A raw request file does not automatically refresh expired credentials.

## 9. Content-Type and Request Body Compatibility

The `Content-Type` header identifies the format of the request body.

Common examples include:

| Content-Type | Typical purpose |
|---|---|
| `application/json` | JSON request body |
| `application/x-www-form-urlencoded` | Form-encoded data |
| `multipart/form-data` | Multipart form submissions |
| `text/plain` | Plain-text request body |
| `application/xml` | XML request body |

### 9.1 JSON Example

```http
POST /api/search HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json
Connection: close

{"search":"FUZZ"}
```

### 9.2 Form-Encoded Example

```http
POST /login HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/x-www-form-urlencoded
Connection: close

username=FUZZ&password=lab-password
```

### 9.3 Why Content-Type Matters

An application may process the same data differently depending on the content type.

For example, a JSON endpoint may expect a JSON object rather than form-encoded parameters.

If the content type is incorrect, the application may reject the request or interpret the body differently.

Always preserve the expected request format.

## 10. Request Formatting and Common Mistakes

Raw HTTP requests are sensitive to formatting.

Several mistakes can cause requests to behave differently from the original captured request.

### 10.1 Missing Empty Line

Incorrect:

```http
POST /api/search HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json
{"query":"FUZZ"}
```

Correct:

```http
POST /api/search HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json

{"query":"FUZZ"}
```

The empty line separates headers from the body.

### 10.2 Incorrect Host Header

Incorrect:

```http
GET /api HTTP/1.1
Host: example.invalid
```

If the intended target is the local lab, use the correct host value.

### 10.3 Missing Required Headers

Some applications depend on headers such as:

- `Content-Type`
- `Accept`
- `Authorization`
- `Origin`
- `Referer`
- `Cookie`

Missing required headers can cause an otherwise valid request to fail.

### 10.4 Stale Session Values

A captured session may no longer be valid.

Refresh the session through the normal authorized application workflow.

### 10.5 Incorrect Request Body

The body must match the format expected by the endpoint.

For JSON requests, preserve valid JSON syntax while placing `FUZZ` at the intended value.

## 11. Raw Requests and Custom Wordlists

Raw request templates work with the input methods covered in previous lessons.

For example, a request template can be combined with a conventional wordlist:

```bash
ffuf \
  -request request.txt \
  -w values.txt
```

Named wordlists can also be useful when the request contains multiple distinct input positions.

Example request:

```http
POST /api/users/FUZZ_USER HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json

{"role":"FUZZ_ROLE"}
```

Example command:

```bash
ffuf \
  -request request.txt \
  -w users.txt:FUZZ_USER \
  -w roles.txt:FUZZ_ROLE \
  -mode clusterbomb
```

This example combines the user and role inputs using Clusterbomb mode.

The number of generated requests depends on the sizes of the two wordlists.

For a review of input combinations, see:

- Lesson 21 — Multiple Wordlist Operations.
- Lesson 22 — Clusterbomb Mode.
- Lesson 23 — Pitchfork Mode.
- Lesson 24 — Sniper Mode.

## 12. Debugging Raw HTTP Requests

When a raw request does not behave as expected, investigate the request before changing the fuzzing configuration.

A useful troubleshooting sequence is:

1. Inspect the request file.
2. Confirm the request method.
3. Verify the request path.
4. Check the Host header.
5. Verify the request protocol.
6. Inspect all required headers.
7. Check the body format.
8. Confirm authentication values.
9. Verify the location of `FUZZ`.
10. Test the request against the local application without fuzzing.

### 12.1 Common Problems

| Problem | Possible explanation |
|---|---|
| 400 Bad Request | Invalid request syntax or body |
| 401 Unauthorized | Missing or invalid authentication |
| 403 Forbidden | Authorization or application access restriction |
| 404 Not Found | Incorrect path or unavailable resource |
| 415 Unsupported Media Type | Incorrect Content-Type |
| Unexpected response size | Request structure differs from expected format |
| No useful results | Incorrect fuzzing position or input dataset |

These are diagnostic possibilities, not definitive explanations. Inspect the application's response and logs before drawing conclusions.

## 13. Performance and Request Reliability

Raw request templates do not eliminate the normal performance considerations of FFUF.

The following options remain relevant:

| Option | Purpose |
|---|---|
| `-t` | Controls the number of concurrent threads |
| `-rate` | Limits requests per second |
| `-p` | Adds a delay between requests |
| `-timeout` | Sets the request timeout |
| `-maxtime` | Limits total execution time |
| `-maxtime-job` | Limits execution time for an individual job |

For applications with session state or rate limits, uncontrolled concurrency can create unreliable results.

Start with a small request count and conservative rate.

Increase execution intensity only when the lab environment can safely handle it.

## 14. Raw HTTP Request Workflow

A reliable workflow for raw HTTP fuzzing can be divided into six stages.

### Stage 1 — Capture

Capture a valid request from the authorized application.

### Stage 2 — Inspect

Identify:

- Method.
- Path.
- Host.
- Headers.
- Authentication.
- Request body.
- Content type.

### Stage 3 — Prepare

Save the request into a file.

Replace the intended input with `FUZZ`.

### Stage 4 — Validate

Confirm that the request structure is correct and that the endpoint responds as expected.

### Stage 5 — Fuzz

Execute FFUF with the request template and an appropriate input source.

### Stage 6 — Analyze

Review response status codes, sizes, word counts, line counts, and other relevant output.

Workflow diagram:

```text
Capture Request
      |
      v
Inspect HTTP Structure
      |
      v
Save Request Template
      |
      v
Insert FUZZ Keyword
      |
      v
Validate Request
      |
      v
Execute FFUF
      |
      v
Analyze Responses
      |
      v
Document Findings
```

## 15. Practical Lab

### Lab Environment

Use a local web application that exposes test endpoints.

Target:

```text
http://127.0.0.1:8000
```

Create a working directory:

```bash
mkdir ffuf-raw-http-lab
cd ffuf-raw-http-lab
```

### Task 1 — Create a Basic Request Template

Create `request.txt`:

```http
GET /FUZZ HTTP/1.1
Host: 127.0.0.1:8000
Connection: close
```

Create `paths.txt`:

```text
admin
dashboard
api
settings
```

Execute:

```bash
ffuf \
  -request request.txt \
  -request-proto http \
  -w paths.txt
```

Questions:

1. What does `-request` specify?
2. What does `FUZZ` represent?
3. Why is the Host header required?

### Task 2 — Fuzz a JSON Request Body

Create `json-request.txt`:

```http
POST /api/search HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json
Accept: application/json
Connection: close

{"query":"FUZZ"}
```

Create `search-values.txt`:

```text
alpha
beta
gamma
delta
```

Execute:

```bash
ffuf \
  -request json-request.txt \
  -request-proto http \
  -w search-values.txt
```

Questions:

1. Which part of the request changes?
2. Why is the content type important?
3. What would happen if the body contained invalid JSON?

### Task 3 — Fuzz a Custom Header

Create `header-request.txt`:

```http
GET /api/test HTTP/1.1
Host: 127.0.0.1:8000
X-Test-Value: FUZZ
Connection: close
```

Create `header-values.txt`:

```text
alpha
beta
gamma
```

Execute:

```bash
ffuf \
  -request header-request.txt \
  -w header-values.txt
```

Questions:

1. Which header contains the fuzzing position?
2. Does the request path change?
3. How could server-side logs help verify the received header?

### Task 4 — Fuzz a Cookie Value

Create `cookie-request.txt`:

```http
GET /profile HTTP/1.1
Host: 127.0.0.1:8000
Cookie: lab_session=FUZZ
Connection: close
```

Create `cookie-values.txt`:

```text
session-a
session-b
session-c
```

Execute:

```bash
ffuf \
  -request cookie-request.txt \
  -w cookie-values.txt
```

Use only synthetic session values created for the lab.

Questions:

1. Which part of the request changes?
2. Why might session values expire?
3. How can an invalid session affect the response?

### Task 5 — Use a Captured Request

Using an interception proxy:

1. Open the local application.
2. Perform a normal application action.
3. Capture the corresponding HTTP request.
4. Save it as `captured-request.txt`.
5. Identify the parameter you want to test.
6. Replace its value with `FUZZ`.
7. Run FFUF with an appropriate lab wordlist.

Document:

- Original request method.
- Original request path.
- Relevant headers.
- Request body.
- Selected fuzzing position.
- Response differences.

### Task 6 — Use Multiple Fuzzing Positions

Create `multi-request.txt`:

```http
POST /api/users/FUZZ_USER HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json
Connection: close

{"role":"FUZZ_ROLE"}
```

Create `users.txt`:

```text
alice
bob
charlie
```

Create `roles.txt`:

```text
viewer
editor
```

Execute:

```bash
ffuf \
  -request multi-request.txt \
  -w users.txt:FUZZ_USER \
  -w roles.txt:FUZZ_ROLE \
  -mode clusterbomb
```

Questions:

1. How many combinations are generated?
2. What is the purpose of named wordlists?
3. How would Pitchfork change the input pairing?

### Task 7 — Diagnose an Invalid Request

Create a request file with an intentionally incorrect content type or malformed body.

Run the request against the local lab.

Observe the response.

Then correct the request and execute it again.

Document:

- Original request problem.
- Observed response.
- Corrected request.
- Difference in application behavior.

### Task 8 — Build a Complete Raw HTTP Workflow

Create a complete workflow using a captured local request.

Your workflow must include:

- Request capture.
- Request file preparation.
- FUZZ placement.
- Input source selection.
- Protocol configuration.
- Controlled execution.
- Response analysis.
- Findings documentation.

### Task 9 — Write a Technical Report

Include:

- Raw request structure.
- Request template.
- Fuzzing position.
- Input source.
- HTTP method.
- Protocol.
- Relevant headers.
- Request body.
- Response observations.
- Errors encountered.
- Troubleshooting steps.
- Final conclusions.

## 16. Key Takeaways

- Raw HTTP request files allow FFUF to reuse complete request structures.
- `-request` loads a request template from a file.
- `-request-proto` specifies the protocol used for the request.
- The `FUZZ` keyword identifies the position where payloads are inserted.
- Fuzzing can occur in paths, headers, cookies, and request bodies.
- Captured browser or proxy requests can provide realistic templates.
- Authentication values and session cookies may expire.
- Content-Type must match the expected request-body format.
- Multiple fuzzing positions can be combined with the appropriate input mode.
- Raw request formatting matters, especially the empty line separating headers and body.
- Always validate a request before starting a large fuzzing operation.
- Use conservative execution settings when testing stateful applications.

## 17. Next Lesson

The next lesson explores:

**33 - Authentication and Session Management**

Topics will include:

- Authentication workflows.
- Session cookies.
- Bearer tokens.
- Cookie handling.
- Client certificates.
- Preflight and postflight requests.
- Session expiration.
- Authentication-aware fuzzing workflows.
- Practical authentication testing.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki — CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Official Wiki — Request Configuration](https://github.com/ffuf/ffuf/wiki)
- [MDN — HTTP Messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Messages)
- [MDN — HTTP Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>