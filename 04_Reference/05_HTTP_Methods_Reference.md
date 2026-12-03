# 05 — HTTP Methods Reference

## 1. Overview

HTTP methods define the intended action of an HTTP request.

When testing web applications with FFUF, changing the HTTP method can affect:

- Which application route handles the request.
- Whether request data is expected.
- How the server processes the request.
- Which authorization rules are applied.
- What kind of response is returned.

FFUF supports specifying an HTTP method through the `-X` option.

Basic syntax:

```bash
ffuf -X METHOD -w wordlist.txt -u URL
```

Example:

```bash
ffuf \
  -X GET \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

**Default behavior:** FFUF uses `GET` when no alternative HTTP method is specified.

---

## 2. HTTP Method Reference

The following table summarizes commonly encountered HTTP methods.

| Method | General purpose | Typical usage |
|---|---|---|
| GET | Retrieve a resource | Reading pages and API data |
| POST | Submit data or initiate processing | Form submissions and resource creation |
| PUT | Create or replace a resource | Updating a resource |
| PATCH | Apply a partial update | Modifying selected fields |
| DELETE | Request resource deletion | Removing a resource |
| HEAD | Retrieve response headers without the response body | Checking resource metadata |
| OPTIONS | Discover communication options | Inspecting supported methods |
| TRACE | Diagnostic request tracing | HTTP protocol diagnostics |
| CONNECT | Establish a tunnel | Proxy and tunnel communication |

The actual behavior of a method depends on the server and application implementation.

### 2.1 GET

GET requests are commonly used to retrieve resources.

Example:

```bash
ffuf \
  -X GET \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Typical use cases:

- Directory discovery.
- File discovery.
- API endpoint discovery.
- Query parameter testing.
- Resource enumeration.

GET requests commonly place parameters in the URL.

Example:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u 'http://127.0.0.1:8000/search?FUZZ=test'
```

### 2.2 POST

POST requests commonly submit data to an application.

Example:

```bash
ffuf \
  -X POST \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/search \
  -d 'query=FUZZ' \
  -H 'Content-Type: application/x-www-form-urlencoded'
```

Typical use cases:

- Form submission.
- API request bodies.
- Authentication request testing.
- Application input validation.
- Testing accepted request formats.

POST is also the method FFUF associates with `-d` by default unless an explicit method overrides it.

### 2.3 PUT

PUT is commonly used to create or replace a resource at a specified location.

Example:

```bash
ffuf \
  -X PUT \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/api/test \
  -H 'Content-Type: application/json' \
  -d '{"name":"FUZZ"}'
```

Potential testing objectives:

- Determine whether a route accepts PUT.
- Examine authorization requirements.
- Check request validation.
- Observe how the application handles resource replacement.

Do not assume that a successful response means the resource was actually created or modified.

### 2.4 PATCH

PATCH is commonly used for partial resource updates.

Example:

```bash
ffuf \
  -X PATCH \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/api/test \
  -H 'Content-Type: application/json' \
  -d '{"status":"FUZZ"}'
```

Typical testing objectives:

- Inspect accepted fields.
- Examine validation behavior.
- Compare authorization behavior.
- Observe partial-update handling.

The server must implement PATCH for the operation to have an effect.

### 2.5 DELETE

DELETE requests are intended to request the removal of a resource.

Example:

```bash
ffuf \
  -X DELETE \
  -w wordlists/api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ
```

**Safety warning:** DELETE requests can modify or destroy data. Do not run destructive fuzzing against production systems or resources outside an explicitly authorized test scope.

For learning, use a disposable local environment with test data.

### 2.6 HEAD

HEAD is similar to GET, but the server returns response headers without a response body.

Example:

```bash
ffuf \
  -X HEAD \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Potential uses:

- Checking whether resources respond.
- Comparing status codes.
- Examining response headers.
- Reducing response-body transfer.

Some servers handle HEAD differently from GET. A HEAD response should not automatically be treated as proof that a corresponding GET request will behave identically.

### 2.7 OPTIONS

OPTIONS requests ask the server about communication options for a resource.

Example:

```bash
ffuf \
  -X OPTIONS \
  -w wordlists/api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ
```

A server may include an `Allow` header listing supported methods.

Example response header:

```http
Allow: GET, POST, OPTIONS
```

This is an example only. Actual method support must be confirmed from the target's response.

OPTIONS is also relevant to CORS behavior, but an ordinary OPTIONS request is not necessarily a CORS preflight request.

### 2.8 TRACE

TRACE is an HTTP diagnostic method.

Example:

```bash
ffuf \
  -X TRACE \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

TRACE may be disabled by servers or intermediaries.

Its behavior should be examined only in authorized environments.

### 2.9 CONNECT

CONNECT is primarily associated with establishing a tunnel through an HTTP proxy.

Example syntax:

```bash
ffuf \
  -X CONNECT \
  -w wordlists/custom.txt \
  -u http://127.0.0.1:8000/FUZZ
```

CONNECT is not a normal substitute for GET or POST in application endpoint testing. Its behavior depends on the HTTP server and proxy configuration.

---

## 3. The `-X` Option

The `-X` option specifies the HTTP method used by FFUF.

Syntax:

```bash
-X METHOD
```

Examples:

```bash
-X GET
-X POST
-X PUT
-X PATCH
-X DELETE
-X HEAD
-X OPTIONS
```

Example:

```bash
ffuf \
  -X PATCH \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/api/test
```

### 3.1 Method Selection

Choose the method based on the operation being tested.

| Objective | Suggested method |
|---|---|
| Discover directories | GET |
| Discover files | GET or HEAD |
| Test query parameters | GET |
| Test submitted form data | POST |
| Examine resource replacement | PUT |
| Examine partial updates | PATCH |
| Inspect deletion handling | DELETE |
| Inspect advertised methods | OPTIONS |

These are common testing patterns, not universal requirements.

---

## 4. Request Body and HTTP Methods

FFUF uses `-d` to provide request body data.

Syntax:

```bash
-d 'REQUEST_BODY'
```

Example:

```bash
ffuf \
  -X POST \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/api/test \
  -d '{"name":"FUZZ"}' \
  -H 'Content-Type: application/json'
```

### 4.1 Important Behavior

Providing `-d` causes FFUF to use POST by default.

An explicit `-X` option can override that method.

For example:

```bash
ffuf \
  -X PUT \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/api/test \
  -d '{"name":"FUZZ"}'
```

This sends the body using PUT rather than relying on the default POST behavior.

### 4.2 Content-Type

FFUF does not automatically choose a suitable `Content-Type` header based on the body.

You must specify the appropriate header when the application expects one.

Common examples:

| Content-Type | Purpose |
|---|---|
| `application/json` | JSON request body |
| `application/x-www-form-urlencoded` | URL-encoded form data |
| `multipart/form-data` | Multipart form submissions |
| `text/plain` | Plain-text request body |
| `application/xml` | XML request body |

JSON example:

```bash
ffuf \
  -X POST \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/api/test \
  -H 'Content-Type: application/json' \
  -d '{"query":"FUZZ"}'
```

Form example:

```bash
ffuf \
  -X POST \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/search \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'query=FUZZ'
```

---

## 5. Fuzzing Different Request Locations

FFUF supports placing the `FUZZ` keyword in different parts of an HTTP request.

### 5.1 URL Path

```bash
ffuf \
  -X GET \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

### 5.2 Query Parameter Name

```bash
ffuf \
  -X GET \
  -w wordlists/parameters.txt \
  -u 'http://127.0.0.1:8000/search?FUZZ=test'
```

### 5.3 Query Parameter Value

```bash
ffuf \
  -X GET \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=FUZZ'
```

### 5.4 Request Body

```bash
ffuf \
  -X POST \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/search \
  -d 'query=FUZZ'
```

### 5.5 HTTP Header Value

```bash
ffuf \
  -X GET \
  -w wordlists/custom.txt \
  -u http://127.0.0.1:8000/ \
  -H 'X-Custom-Header: FUZZ'
```

### 5.6 HTTP Header Name

```bash
ffuf \
  -X GET \
  -w wordlists/custom.txt \
  -u http://127.0.0.1:8000/ \
  -H 'FUZZ: test'
```

For additional keyword behavior, see `03_FUZZ_Keyword_Reference.md`.

---

## 6. Raw HTTP Requests

FFUF can read a complete HTTP request from a file using `-request`.

This is useful when a request contains:

- Multiple headers.
- Cookies.
- A request body.
- A specific HTTP method.
- Application-specific request formatting.

Example request file:

```http
POST /search HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/x-www-form-urlencoded

query=FUZZ
```

Execute it:

```bash
ffuf \
  -request raw-request.txt \
  -request-proto http \
  -w wordlists/query-values.txt
```

The raw request file supplies the request method, path, headers, and body.

The protocol is supplied separately through `-request-proto`.

### 6.1 When to Use Raw Requests

Use raw requests when:

- Reproducing a request captured from an application.
- Testing complex request bodies.
- Working with multiple custom headers.
- Preserving a particular request structure.

Review the request file before running the fuzzing operation.

---

## 7. Method Comparison

Different HTTP methods can produce different responses for the same endpoint.

Example test matrix:

| Method | Example objective | What to examine |
|---|---|---|
| GET | Retrieve resource | Status, body, headers |
| POST | Submit data | Validation and processing |
| PUT | Replace resource | Authorization and update behavior |
| PATCH | Modify selected fields | Field validation |
| DELETE | Request deletion | Authorization and resource state |
| HEAD | Retrieve metadata | Status and headers |
| OPTIONS | Inspect supported methods | `Allow` and CORS headers |

A method returning `405 Method Not Allowed` may indicate that the server does not allow that method for the requested resource.

However, status codes alone do not always reveal the complete application behavior.

---

## 8. Common HTTP Method Issues

### 8.1 Incorrect Method

**Symptom:** The request returns an unexpected response.

Possible causes:

- The endpoint does not support the selected method.
- The application expects a different request structure.
- The route is not implemented.
- A proxy or middleware changes request handling.

Check the endpoint's documented behavior and compare it with a known-good request.

### 8.2 Missing Content-Type

**Symptom:** A JSON or form request is rejected or processed incorrectly.

Possible cause:

- The request body is present, but its content type is missing or incorrect.

Example correction:

```bash
-H 'Content-Type: application/json'
```

### 8.3 Missing Request Body

**Symptom:** POST, PUT, or PATCH requests fail validation.

Possible causes:

- Required fields are missing.
- The body format is incorrect.
- The application expects additional values.

### 8.4 Method Not Allowed

**Symptom:** The server returns `405 Method Not Allowed`.

Possible explanations:

- The route does not support the selected method.
- The application has method restrictions.
- A reverse proxy or web server rejects the request.

Inspect the `Allow` header when present.

### 8.5 Redirects Affect Results

By default, FFUF reports redirect responses without following them.

The `-r` option enables redirect following.

```bash
ffuf \
  -X GET \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -r
```

When redirects are followed, the final response may have a different status code. Consider response size, word count, and content when interpreting results.

---

## 9. Responsible Testing

HTTP methods do not all have the same operational impact.

Some methods may change application state or affect stored data.

Before testing:

- Confirm authorization for the target.
- Understand the behavior of the selected method.
- Use disposable test resources.
- Avoid destructive requests against production data.
- Keep request rates appropriate.
- Monitor application stability.
- Record the test configuration.

For learning, use the local FFUF lab environment at `127.0.0.1:8000`.

The lab may not implement every method or process every request body. An unsupported method or identical response is not necessarily a problem with FFUF.

---

## 10. Quick Reference

| Option | Description |
|---|---|
| `-X GET` | Send GET requests |
| `-X POST` | Send POST requests |
| `-X PUT` | Send PUT requests |
| `-X PATCH` | Send PATCH requests |
| `-X DELETE` | Send DELETE requests |
| `-X HEAD` | Send HEAD requests |
| `-X OPTIONS` | Send OPTIONS requests |
| `-d` | Provide request body data |
| `-H` | Add HTTP headers |
| `-request` | Load a raw HTTP request |
| `-request-proto` | Set protocol for a raw request |
| `-r` | Follow redirects |

---

## 11. Practical Examples

All examples below use the local training environment.

### Example 1 — GET Directory Discovery

```bash
ffuf \
  -X GET \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

**Objective:** Discover candidate directory paths.

### Example 2 — HEAD File Checks

```bash
ffuf \
  -X HEAD \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ
```

**Objective:** Compare status codes and response headers without downloading response bodies.

### Example 3 — POST Parameter Values

```bash
ffuf \
  -X POST \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/search \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'query=FUZZ'
```

**Objective:** Test different values in a form-style request body.

### Example 4 — OPTIONS Endpoint Inspection

```bash
ffuf \
  -X OPTIONS \
  -w wordlists/api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ
```

**Objective:** Observe how the application responds to OPTIONS requests.

### Example 5 — JSON Request Body

```bash
ffuf \
  -X POST \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -H 'Content-Type: application/json' \
  -d '{"query":"FUZZ"}'
```

**Objective:** Construct a JSON request with a fuzzing keyword.

The local lab may not parse JSON request bodies. This example demonstrates FFUF request construction rather than guaranteed application-level functionality.

---

## 12. Related References

| File | Description |
|---|---|
| `01_FFUF_Commands.md` | General FFUF command reference. |
| `02_FFUF_CLI_Flags.md` | Command-line options. |
| `03_FUZZ_Keyword_Reference.md` | Fuzzing keyword placement. |
| `04_Wordlist_Reference.md` | Wordlist preparation and usage. |
| `06_Matchers_Reference.md` | Response matching options. |
| `07_Filters_Reference.md` | Response filtering options. |
| `11_Input_Options_Reference.md` | Input and request configuration. |
| `12_Request_Options_Reference.md` | Additional HTTP request options. |

---

## 13. Official Resources

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Wiki — Home](https://github.com/ffuf/ffuf/wiki)
- [FFUF Wiki — CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Wiki — Request Options](https://github.com/ffuf/ffuf/wiki/Request-options)
- [MDN — HTTP Request Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  HTTP Methods Reference<br>
  Learn • Practice • Understand
</p>