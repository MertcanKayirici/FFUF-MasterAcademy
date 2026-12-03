# 20 - HTTP Method Fuzzing

> **FFUF Master Academy — Part 03: Core Concepts**

## 1. Introduction

HTTP methods define the type of operation a client requests from a web server.

Different endpoints may support different HTTP methods. For example, an endpoint might allow GET requests but reject POST requests, while another endpoint may support PUT or DELETE.

HTTP method fuzzing involves testing different HTTP methods against an endpoint and observing how the server responds.

FFUF supports method selection through the `-X` option.

This lesson explores HTTP methods, method behavior, FFUF configuration, response analysis, and practical testing workflows.

All examples should be performed against local applications or systems explicitly authorized for testing.

## 2. Understanding HTTP Methods

An HTTP method describes the intended action associated with a request.

Common HTTP methods include:

| Method | General Purpose |
|---|---|
| GET | Retrieve a resource |
| HEAD | Retrieve response headers without the response body |
| POST | Submit data or request processing |
| PUT | Create or replace a resource representation |
| PATCH | Partially modify a resource |
| DELETE | Request resource deletion |
| OPTIONS | Discover communication options supported by a resource |
| TRACE | Perform a message loop-back test |
| CONNECT | Establish a tunnel to a destination |

The actual behavior depends on the server and application implementation.

### 2.1 GET

GET requests are commonly used to retrieve resources.

Example:

```http
GET /api/products HTTP/1.1
Host: 127.0.0.1:8000
```

### 2.2 POST

POST requests commonly submit data for processing.

Example:

```http
POST /api/products HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json

{"name":"Keyboard"}
```

### 2.3 PUT

PUT requests are generally used to create or replace a resource representation.

Example:

```http
PUT /api/products/10 HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json

{"name":"Updated Keyboard"}
```

### 2.4 PATCH

PATCH requests are used for partial modifications.

Example:

```http
PATCH /api/products/10 HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json

{"name":"New Keyboard"}
```

### 2.5 DELETE

DELETE requests ask the server to remove a resource.

Example:

```http
DELETE /api/products/10 HTTP/1.1
Host: 127.0.0.1:8000
```

**Important:** Methods such as POST, PUT, PATCH, and DELETE can change application state. Do not use them against production data without explicit authorization and a controlled testing plan.

## 3. What Is HTTP Method Fuzzing?

HTTP method fuzzing tests different methods against the same endpoint.

For example, consider:

```text
http://127.0.0.1:8000/api/products
```

A tester may want to understand how the endpoint responds to:

```text
GET
POST
PUT
PATCH
DELETE
OPTIONS
```

Instead of manually constructing every request, FFUF can automate the process using a wordlist.

The objective is to identify differences in:

- HTTP status codes.
- Response headers.
- Response bodies.
- Application behavior.
- Method-related error messages.

A different response does not automatically indicate a security vulnerability.

## 4. The -X Option

FFUF uses the `-X` option to specify the HTTP method.

Basic syntax:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/api/products \
  -X METHOD
```

Example:

```bash
ffuf \
  -w methods.txt \
  -u http://127.0.0.1:8000/api/products \
  -X GET
```

The `-X` option selects the method used for the requests.

### 4.1 Testing a Single Method

To test POST:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/api/products \
  -X POST
```

To test OPTIONS:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/api/products \
  -X OPTIONS
```

These commands send multiple requests using the selected method.

They do not automatically test every possible method.

## 5. Automating Method Tests with a Wordlist

To test several methods, create a wordlist.

Example `methods.txt`:

```text
GET
HEAD
POST
PUT
PATCH
DELETE
OPTIONS
```

A method wordlist can be useful when the method itself is the fuzzing position.

However, FFUF's `-X` option specifies a fixed method. It does not interpret `FUZZ` as a dynamic method value.

Therefore, a direct command such as:

```bash
ffuf \
  -w methods.txt \
  -u http://127.0.0.1:8000/api/products \
  -X FUZZ
```

should not be used to assume that FFUF will replace the HTTP method with each wordlist entry.

For method enumeration, use a controlled external loop that invokes FFUF once per method, or use a suitable HTTP client.

### 5.1 Example Shell Loop

The following Bash example runs one FFUF operation for each method:

```bash
for method in GET HEAD POST PUT PATCH DELETE OPTIONS
do
    echo "Testing method: $method"

    ffuf \
      -w test-inputs.txt \
      -u http://127.0.0.1:8000/api/products \
      -X "$method" \
      -mc all \
      -noninteractive
done
```

This approach keeps the method selection explicit.

The wordlist `test-inputs.txt` is used by FFUF for its input position. The method changes between executions.

For methods that do not need a fuzzed input, use an appropriate minimal input or a separate HTTP client workflow.

## 6. Understanding the Allow Header

A server may include an `Allow` response header to indicate the methods supported by a resource.

Example:

```http
HTTP/1.1 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
```

This header provides useful information about the endpoint's declared method support.

An OPTIONS request may help retrieve such information:

```bash
curl -i \
  -X OPTIONS \
  http://127.0.0.1:8000/api/products
```

Possible response:

```http
HTTP/1.1 204 No Content
Allow: GET, HEAD, OPTIONS
```

The `Allow` header is not a complete security assessment.

Actual method behavior should be verified through authorized testing.

## 7. Interpreting HTTP Method Responses

Different HTTP responses can indicate different server behaviors.

| Status Code | General Meaning |
|---|---|
| 200 | Request succeeded |
| 201 | Resource created |
| 204 | Request succeeded with no response content |
| 400 | Invalid request |
| 401 | Authentication required |
| 403 | Access forbidden |
| 404 | Resource not found |
| 405 | Method not allowed |
| 501 | Method not implemented |

### 7.1 405 Method Not Allowed

A `405 Method Not Allowed` response indicates that the server recognizes the method but does not allow it for the target resource.

The response should include an `Allow` header identifying the methods supported by the target resource.

### 7.2 501 Not Implemented

A `501 Not Implemented` response generally indicates that the server does not support the functionality required to fulfill the request.

This is different from a method that is implemented but disallowed for a particular resource.

### 7.3 403 Forbidden

A 403 response indicates that the server understood the request but refuses to fulfill it.

Possible reasons include:

- Authorization restrictions.
- Application-level access controls.
- Security middleware.
- Server configuration.

Do not assume that a 403 response proves a particular method is supported or unsupported.

### 7.4 404 Not Found

A 404 response may indicate that the requested resource was not found.

Some applications also use 404 responses to conceal resource existence.

Always consider the endpoint's normal behavior when interpreting results.

## 8. Combining HTTP Methods with Request Bodies

Some methods commonly carry request bodies.

For example:

- POST.
- PUT.
- PATCH.

FFUF can combine `-X` and `-d`.

Example:

```bash
ffuf \
  -w product-names.txt \
  -u http://127.0.0.1:8000/api/products \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"name":"FUZZ"}'
```

This sends POST requests containing JSON data.

For PUT:

```bash
ffuf \
  -w product-names.txt \
  -u http://127.0.0.1:8000/api/products/10 \
  -X PUT \
  -H "Content-Type: application/json" \
  -d '{"name":"FUZZ"}'
```

For PATCH:

```bash
ffuf \
  -w product-names.txt \
  -u http://127.0.0.1:8000/api/products/10 \
  -X PATCH \
  -H "Content-Type: application/json" \
  -d '{"name":"FUZZ"}'
```

These examples may modify application data.

Use disposable test records and reset the environment between tests.

## 9. Response Analysis with FFUF

FFUF provides matchers and filters for analyzing responses.

### 9.1 Match Specific Status Codes

Use `-mc` to select status codes.

Example:

```bash
ffuf \
  -w test-inputs.txt \
  -u http://127.0.0.1:8000/api/products \
  -X OPTIONS \
  -mc 200,204,405
```

### 9.2 Match All Status Codes

Use:

```bash
-mc all
```

Example:

```bash
ffuf \
  -w test-inputs.txt \
  -u http://127.0.0.1:8000/api/products \
  -X GET \
  -mc all
```

This allows responses with different status codes to remain visible.

### 9.3 Filter Specific Status Codes

Use `-fc` to exclude status codes.

Example:

```bash
ffuf \
  -w test-inputs.txt \
  -u http://127.0.0.1:8000/api/products \
  -X OPTIONS \
  -fc 404
```

### 9.4 Analyze Response Headers

Response headers may contain useful information, including:

- `Allow`
- `Content-Type`
- `Location`
- `Server`
- `Access-Control-Allow-Methods`

The last header is commonly associated with Cross-Origin Resource Sharing (CORS).

It describes methods allowed for cross-origin requests under the applicable CORS policy. It should not be confused with the `Allow` header, which describes methods supported by a resource.

## 10. HTTP Method Fuzzing and CORS

CORS controls how browsers allow scripts from one origin to interact with resources on another origin.

A server may return:

```http
Access-Control-Allow-Methods: GET, POST, OPTIONS
```

This header communicates which methods are permitted for cross-origin requests under the server's CORS configuration.

An OPTIONS request may be used during a CORS preflight.

Example:

```http
OPTIONS /api/products HTTP/1.1
Host: 127.0.0.1:8000
Origin: http://localhost:3000
Access-Control-Request-Method: POST
```

CORS method configuration and server-side method authorization are different concerns.

A method appearing in `Access-Control-Allow-Methods` does not prove that the application will authorize every request using that method.

## 11. Common Mistakes

### 11.1 Assuming FUZZ Works with -X

FFUF uses `-X` for a fixed HTTP method.

Do not assume that placing `FUZZ` in `-X` will enumerate methods.

Use a controlled loop or another suitable method-testing approach.

### 11.2 Ignoring the Allow Header

The `Allow` header can provide useful information after a 405 response.

Record it during analysis.

### 11.3 Confusing 405 and 501

These responses have different meanings.

- 405: The method is not allowed for the target resource.
- 501: The server does not implement the required functionality.

### 11.4 Testing State-Changing Methods Carelessly

POST, PUT, PATCH, and DELETE can modify or remove data.

Do not use them against real production records without explicit authorization.

### 11.5 Treating Every Successful Response as a Vulnerability

A 200 or 201 response does not automatically indicate a security weakness.

The method must be evaluated against the intended access controls and application behavior.

### 11.6 Ignoring Authentication

An endpoint may behave differently depending on whether the request is authenticated.

Record authentication conditions and use only authorized test credentials.

### 11.7 Ignoring CORS Semantics

`Access-Control-Allow-Methods` and `Allow` serve different purposes.

Do not interpret them as interchangeable headers.

## 12. Structured HTTP Method Testing Workflow

A reliable method-testing process includes the following stages.

### Stage 1 — Identify the Endpoint

Select an endpoint within the authorized testing scope.

Example:

```text
http://127.0.0.1:8000/api/products
```

### Stage 2 — Establish a Baseline

Send a normal request and record:

- Status code.
- Response headers.
- Response body.
- Authentication requirements.

### Stage 3 — Inspect OPTIONS Behavior

Send an OPTIONS request:

```bash
curl -i \
  -X OPTIONS \
  http://127.0.0.1:8000/api/products
```

Record the `Allow` header if present.

### Stage 4 — Select Methods to Test

Prepare a controlled list:

```text
GET
HEAD
POST
PUT
PATCH
DELETE
OPTIONS
```

Only include methods that are relevant to the endpoint and authorized testing scope.

### Stage 5 — Execute Controlled Tests

Run one method at a time.

Use FFUF where a wordlist-based input position is required.

For a simple method comparison, a dedicated HTTP client may be more appropriate.

### Stage 6 — Compare Responses

Compare:

- HTTP status codes.
- Response headers.
- Response bodies.
- Redirects.
- Application state.

### Stage 7 — Verify Interesting Results

Repeat tests against disposable records and determine whether the observed behavior is consistent.

### Stage 8 — Document Findings

Record the method, endpoint, authentication state, request details, response, and interpretation.

## 13. Practical Lab

Use a local API that you control.

The lab should contain a product endpoint with predictable responses for supported and unsupported methods.

### Task 1 — Inspect the Default Response

Run:

```bash
curl -i \
  http://127.0.0.1:8000/api/products
```

Answer:

1. Which HTTP method is used by default?
2. What status code is returned?
3. What headers are present?
4. What does the response body contain?

### Task 2 — Test OPTIONS

Run:

```bash
curl -i \
  -X OPTIONS \
  http://127.0.0.1:8000/api/products
```

Answer:

1. What is the purpose of OPTIONS?
2. Is an `Allow` header returned?
3. Which methods are listed?
4. Does this guarantee that every listed method will succeed?

### Task 3 — Test Individual Methods

Run controlled requests using:

```bash
curl -i -X GET \
  http://127.0.0.1:8000/api/products
```

```bash
curl -i -X HEAD \
  http://127.0.0.1:8000/api/products
```

```bash
curl -i -X OPTIONS \
  http://127.0.0.1:8000/api/products
```

Answer:

1. How do the responses differ?
2. Why does HEAD normally return no response body?
3. Why might OPTIONS return different headers?

### Task 4 — Compare Method Responses with FFUF

Create `test-inputs.txt`:

```text
test
demo
sample
```

Run:

```bash
ffuf \
  -w test-inputs.txt \
  -u http://127.0.0.1:8000/api/products \
  -X GET \
  -mc all
```

Repeat with OPTIONS:

```bash
ffuf \
  -w test-inputs.txt \
  -u http://127.0.0.1:8000/api/products \
  -X OPTIONS \
  -mc all
```

Answer:

1. What does `-X` control?
2. What does `-mc all` do?
3. Why is the method fixed during each FFUF execution?

### Task 5 — Compare 405 and 501

Use a controlled endpoint that can produce both response types.

Answer:

1. What does 405 indicate?
2. What does 501 indicate?
3. Why are they not interchangeable?
4. What information might the `Allow` header provide?

### Task 6 — Inspect CORS Headers

Send an OPTIONS request with preflight headers:

```bash
curl -i \
  -X OPTIONS \
  -H "Origin: http://localhost:3000" \
  -H "Access-Control-Request-Method: POST" \
  http://127.0.0.1:8000/api/products
```

Answer:

1. What does `Access-Control-Allow-Methods` describe?
2. How does it differ from `Allow`?
3. Does CORS configuration replace server-side authorization?

### Task 7 — Write an HTTP Method Testing Report

Include:

- Target endpoint.
- Baseline request.
- Methods tested.
- Authentication state.
- Status codes.
- Response headers.
- `Allow` header observations.
- CORS observations, if applicable.
- Verification steps.
- Final interpretation.

Do not perform uncontrolled state-changing operations. Use disposable records and reset the lab after testing.

## 14. Key Takeaways

- HTTP methods describe the intended operation of a request.
- Common methods include GET, HEAD, POST, PUT, PATCH, DELETE, OPTIONS, TRACE, and CONNECT.
- FFUF uses `-X` to specify a fixed HTTP method.
- A wordlist cannot be assumed to dynamically replace the method through `-X`.
- Method enumeration can be automated using a controlled external loop.
- The `Allow` header describes methods supported by a resource.
- A 405 response indicates that a method is not allowed for the resource.
- A 501 response indicates that the server does not implement the required functionality.
- CORS method headers and server-side method authorization are different concerns.
- Response headers and bodies are important during analysis.
- State-changing methods require careful testing and controlled data.
- A successful response does not automatically establish a vulnerability.

## 15. Next Lesson

Part 03 — Core Concepts is now complete.

The next section is:

**Part 04 — Advanced Features**

The first lesson will explore:

**21 - Multiple Wordlist Operations**

Topics will include:

- Multiple input wordlists.
- Named FUZZ keywords.
- Input position mapping.
- Combining different input sources.
- Understanding wordlist relationships.
- Preparing for Clusterbomb, Pitchfork, and Sniper modes.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official README](https://github.com/ffuf/ffuf/blob/master/README.md)
- [FFUF Official Wiki — CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [MDN — HTTP Request Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)
- [MDN — Allow Header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Allow)
- [MDN — Access-Control-Allow-Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Access-Control-Allow-Methods)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>