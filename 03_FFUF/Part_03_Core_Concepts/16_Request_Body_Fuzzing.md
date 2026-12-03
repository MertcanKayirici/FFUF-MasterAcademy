# 16 - Request Body Fuzzing

> **FFUF Master Academy — Part 03: Core Concepts**

## 1. Introduction

HTTP requests can carry data in addition to their URL and headers.

This data is commonly transmitted through the request body.

Web applications use request bodies for operations such as:

- User authentication.
- Form submissions.
- Search requests.
- Data creation.
- Profile updates.
- API operations.
- File uploads.

Request body fuzzing involves inserting different candidate values into the body of an HTTP request and analyzing how the application responds.

FFUF supports request body fuzzing through the `-d` option.

This lesson explores HTTP request bodies, common data formats, POST requests, the `FUZZ` keyword, and practical testing workflows.

All examples use local or explicitly authorized applications.

## 2. Understanding HTTP Request Bodies

An HTTP request can contain a body that carries additional information to the server.

Consider the following request:

```http
POST /login HTTP/1.1
Host: example.local
Content-Type: application/x-www-form-urlencoded
Content-Length: 27

username=admin&password=test
```

The request contains:

| Component | Description |
|---|---|
| Method | `POST` |
| Path | `/login` |
| Host | `example.local` |
| Content-Type | Form-encoded data |
| Body | `username=admin&password=test` |

The body contains the information submitted by the client.

Unlike URL path fuzzing, request body fuzzing changes values inside this data.

## 3. Common Request Body Formats

Web applications use different formats depending on their architecture and requirements.

### 3.1 Form-URL-Encoded Data

This format is commonly used by HTML forms.

Example:

```text
username=admin&password=test
```

A corresponding HTTP header is:

```http
Content-Type: application/x-www-form-urlencoded
```

Fields are generally represented as key-value pairs separated by `&`.

Example:

```text
username=admin
password=test
remember=true
```

### 3.2 JSON Request Bodies

JSON is widely used by modern web applications and APIs.

Example:

```json
{
  "username": "admin",
  "password": "test"
}
```

The corresponding content type is:

```http
Content-Type: application/json
```

JSON objects contain properties and values.

### 3.3 XML Request Bodies

Some applications use XML to exchange structured data.

Example:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<user>
    <username>admin</username>
    <role>viewer</role>
</user>
```

The content type may be:

```http
Content-Type: application/xml
```

### 3.4 Plain Text Request Bodies

An application may also accept plain text.

Example:

```text
search=inventory
```

A corresponding content type is:

```http
Content-Type: text/plain
```

The correct format depends on the application's endpoint and API contract.

## 4. The -d Option

FFUF provides the `-d` option to specify request body data.

Basic syntax:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/endpoint \
  -d "parameter=FUZZ"
```

Example:

```bash
ffuf \
  -w usernames.txt \
  -u http://127.0.0.1:8000/login \
  -d "username=FUZZ&password=test"
```

Example `usernames.txt`:

```text
admin
guest
operator
support
```

FFUF replaces `FUZZ` with each wordlist entry.

Conceptually, the generated request bodies include:

```text
username=admin&password=test
```

```text
username=guest&password=test
```

```text
username=operator&password=test
```

The remaining request data stays unchanged.

## 5. HTTP Method Behavior

Request methods determine how an HTTP request is intended to interact with a resource.

Common methods include:

| Method | General Purpose |
|---|---|
| GET | Retrieve a resource |
| POST | Submit data or request processing |
| PUT | Create or replace a resource representation |
| PATCH | Partially modify a resource |
| DELETE | Request resource deletion |

### 5.1 How FFUF Handles -d

When `-d` is supplied, FFUF uses POST by default unless an explicit method is specified with `-X`.

Example:

```bash
ffuf \
  -w values.txt \
  -u http://127.0.0.1:8000/search \
  -d "query=FUZZ"
```

This sends POST requests.

### 5.2 Explicitly Selecting a Method

The `-X` option specifies an HTTP method.

Example:

```bash
ffuf \
  -w values.txt \
  -u http://127.0.0.1:8000/search \
  -X POST \
  -d "query=FUZZ"
```

An explicit method can override the default method selection.

Always verify that the method matches the endpoint's expected behavior.

## 6. Form-URL-Encoded Body Fuzzing

Form-encoded bodies are commonly used by traditional web applications.

Example request:

```http
POST /search HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/x-www-form-urlencoded

query=FUZZ
```

FFUF command:

```bash
ffuf \
  -w search-terms.txt \
  -u http://127.0.0.1:8000/search \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "query=FUZZ"
```

Example wordlist:

```text
laptop
keyboard
monitor
mouse
```

This tests different values in the `query` field.

### 6.1 Multiple Form Fields

A request body can contain multiple fields.

Example:

```text
username=FUZZ&role=viewer&active=true
```

Command:

```bash
ffuf \
  -w usernames.txt \
  -u http://127.0.0.1:8000/users \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=FUZZ&role=viewer&active=true"
```

Only the username value changes.

The other fields remain constant.

## 7. JSON Body Fuzzing

JSON APIs frequently accept structured request bodies.

Example:

```json
{
  "product": "FUZZ",
  "quantity": 1
}
```

FFUF command:

```bash
ffuf \
  -w products.txt \
  -u http://127.0.0.1:8000/api/products/search \
  -H "Content-Type: application/json" \
  -d '{"product":"FUZZ","quantity":1}'
```

Example `products.txt`:

```text
laptop
keyboard
monitor
mouse
```

FFUF inserts each candidate into the JSON value.

### 7.1 Fuzzing Different JSON Properties

Consider:

```json
{
  "username": "admin",
  "role": "FUZZ",
  "active": true
}
```

Command:

```bash
ffuf \
  -w roles.txt \
  -u http://127.0.0.1:8000/api/users \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","role":"FUZZ","active":true}'
```

Example wordlist:

```text
viewer
editor
manager
operator
```

This tests different values for the `role` property.

Only use test accounts and values permitted by the lab scope.

### 7.2 JSON Formatting Matters

The request body must be valid JSON when the endpoint expects JSON.

For example, this is valid:

```json
{
  "username": "admin",
  "active": true
}
```

This is not valid JSON:

```text
username=admin&active=true
```

The body format and `Content-Type` should match the endpoint's requirements.

## 8. Combining Request Bodies with Headers

Request body fuzzing often requires additional headers.

For example:

```bash
ffuf \
  -w values.txt \
  -u http://127.0.0.1:8000/api/search \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"query":"FUZZ"}'
```

The headers describe the request format and expected response format.

Common headers used with request body fuzzing include:

| Header | Purpose |
|---|---|
| `Content-Type` | Describes the request body format |
| `Accept` | Specifies acceptable response formats |
| `Authorization` | Provides authentication credentials |
| `Cookie` | Sends application cookies |

FFUF can combine body fuzzing with other input positions, including headers and cookies.

## 9. Multiple Input Sources in Request Bodies

A request body can contain multiple fuzzing positions.

FFUF supports named input keywords to associate wordlists with different fields.

Example:

```bash
ffuf \
  -w products.txt:PRODUCT \
  -w quantities.txt:QUANTITY \
  -u http://127.0.0.1:8000/api/orders \
  -H "Content-Type: application/json" \
  -d '{"product":"PRODUCT","quantity":"QUANTITY"}'
```

Example `products.txt`:

```text
laptop
keyboard
monitor
```

Example `quantities.txt`:

```text
1
2
5
```

The inputs are mapped as follows:

| Input Source | Keyword | JSON Property |
|---|---|---|
| `products.txt` | `PRODUCT` | `product` |
| `quantities.txt` | `QUANTITY` | `quantity` |

The selected multiple-wordlist mode determines how these inputs are combined.

The detailed behavior of Clusterbomb, Pitchfork, and Sniper is covered in Part 04.

## 10. Understanding Response Behavior

Request body fuzzing can produce different application responses.

Consider a search endpoint:

```json
{
  "query": "FUZZ"
}
```

Different values may produce:

- Matching records.
- Empty search results.
- Validation errors.
- Unsupported input errors.
- Authentication responses.
- Server-side errors.

Example:

| Input | Status | Possible Result |
|---|---:|---|
| `laptop` | 200 | Matching products |
| `keyboard` | 200 | Matching products |
| `unknown-item` | 200 | Empty result |
| Empty value | 400 | Validation error |
| Invalid format | 400 | Parsing error |

The exact behavior depends on the application.

### 10.1 Response Metrics

Useful response characteristics include:

- HTTP status code.
- Response size.
- Word count.
- Line count.
- Response time.
- Response content.

Compare these characteristics to identify meaningful differences.

### 10.2 Matching Specific Responses

Use `-mc` to select status codes:

```bash
ffuf \
  -w values.txt \
  -u http://127.0.0.1:8000/api/search \
  -H "Content-Type: application/json" \
  -d '{"query":"FUZZ"}' \
  -mc 200,400,403
```

### 10.3 Filtering Responses

Use `-fc` to filter status codes:

```bash
ffuf \
  -w values.txt \
  -u http://127.0.0.1:8000/api/search \
  -H "Content-Type: application/json" \
  -d '{"query":"FUZZ"}' \
  -fc 404
```

Use `-fs` to filter responses by size:

```bash
ffuf \
  -w values.txt \
  -u http://127.0.0.1:8000/api/search \
  -H "Content-Type: application/json" \
  -d '{"query":"FUZZ"}' \
  -fs 150
```

Matchers and filters are explored in detail in Part 04.

## 11. A Structured Request Body Fuzzing Workflow

A practical workflow can be divided into stages.

### Stage 1 — Identify the Endpoint

Determine which endpoint accepts request body data.

Example:

```text
http://127.0.0.1:8000/api/search
```

### Stage 2 — Understand the Expected Format

Inspect the endpoint documentation or a known valid request.

Determine whether the endpoint expects:

- Form-encoded data.
- JSON.
- XML.
- Plain text.

### Stage 3 — Identify the Input Field

Example JSON body:

```json
{
  "query": "FUZZ"
}
```

### Stage 4 — Prepare a Wordlist

Create `search-terms.txt`:

```text
laptop
keyboard
monitor
mouse
```

### Stage 5 — Execute the Fuzzing Operation

```bash
ffuf \
  -w search-terms.txt \
  -u http://127.0.0.1:8000/api/search \
  -H "Content-Type: application/json" \
  -d '{"query":"FUZZ"}'
```

### Stage 6 — Analyze Responses

Compare status codes, response sizes, and returned content.

### Stage 7 — Document Observations

Record the input values, request format, response behavior, and verification status.

## 12. Common Mistakes

### 12.1 Forgetting the Content-Type Header

An endpoint expecting JSON may reject form-encoded data.

For JSON requests, use:

```bash
-H "Content-Type: application/json"
```

For form-encoded requests, use:

```bash
-H "Content-Type: application/x-www-form-urlencoded"
```

### 12.2 Invalid JSON Formatting

Incorrect:

```bash
-d '{"username":FUZZ}'
```

If the input is a string, the value needs quotation marks:

```bash
-d '{"username":"FUZZ"}'
```

### 12.3 Forgetting the Fuzzing Keyword

A fixed body does not create a dynamic input position.

Incorrect:

```bash
-d '{"query":"laptop"}'
```

Fuzzable:

```bash
-d '{"query":"FUZZ"}'
```

### 12.4 Assuming -d Always Uses POST

`-d` selects POST by default, but an explicitly specified method through `-X` can override that behavior.

### 12.5 Mixing Data Formats

Do not send form-encoded data to an endpoint expecting JSON without understanding how the application handles it.

### 12.6 Ignoring Server Validation

A validation error may indicate that the application correctly rejected an invalid request.

It should not automatically be classified as a vulnerability.

### 12.7 Using Uncontrolled Input Values

Use a relevant wordlist and avoid unnecessary requests.

For state-changing endpoints, understand the consequences before testing.

## 13. Practical Lab

Use a local application that you control.

### Task 1 — Basic POST Body Fuzzing

Create `search-terms.txt`:

```text
laptop
keyboard
monitor
mouse
```

Run:

```bash
ffuf \
  -w search-terms.txt \
  -u http://127.0.0.1:8000/search \
  -d "query=FUZZ"
```

Answer:

1. What does `-d` specify?
2. Which HTTP method is used by default?
3. Which part of the body changes?
4. Which parts remain unchanged?

### Task 2 — Form-Encoded Data

Run:

```bash
ffuf \
  -w search-terms.txt \
  -u http://127.0.0.1:8000/search \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "query=FUZZ"
```

Answer:

1. What does the Content-Type header describe?
2. How are form fields separated?
3. How does this request differ from a JSON request?

### Task 3 — JSON Body Fuzzing

Run:

```bash
ffuf \
  -w search-terms.txt \
  -u http://127.0.0.1:8000/api/search \
  -H "Content-Type: application/json" \
  -d '{"query":"FUZZ"}'
```

Answer:

1. What makes the body JSON?
2. Why are quotation marks important?
3. What happens if the body is malformed?

### Task 4 — Fuzz a Different JSON Property

Create `roles.txt`:

```text
viewer
editor
manager
operator
```

Run:

```bash
ffuf \
  -w roles.txt \
  -u http://127.0.0.1:8000/api/users \
  -H "Content-Type: application/json" \
  -d '{"username":"test-user","role":"FUZZ"}'
```

Answer:

1. Which JSON property is being fuzzed?
2. Which property remains constant?
3. Why is changing one field at a time useful?

### Task 5 — Multiple Input Sources

Create:

`products.txt`:

```text
laptop
keyboard
monitor
```

`quantities.txt`:

```text
1
2
5
```

Run:

```bash
ffuf \
  -w products.txt:PRODUCT \
  -w quantities.txt:QUANTITY \
  -u http://127.0.0.1:8000/api/orders \
  -H "Content-Type: application/json" \
  -d '{"product":"PRODUCT","quantity":"QUANTITY"}'
```

Answer:

1. Which input source controls the product?
2. Which input source controls the quantity?
3. Why are named keywords useful?
4. Which multiple-wordlist modes are available?

### Task 6 — Response Analysis

Run a controlled test with several search values.

Record:

- Input value.
- HTTP status.
- Response size.
- Response time.
- Response content.

Explain which values produced different application behavior.

### Task 7 — Write a Request Body Testing Report

Include:

- Testing objective.
- Endpoint.
- HTTP method.
- Content-Type.
- Request body.
- Wordlist.
- FFUF command.
- Response observations.
- Final interpretation.

Only test endpoints and operations within your authorized scope.

## 14. Key Takeaways

- HTTP request bodies carry data submitted to web applications.
- Common body formats include form-encoded data, JSON, XML, and plain text.
- The `-d` option specifies request body data.
- FFUF uses POST by default when `-d` is supplied, unless an explicit method overrides it.
- The `FUZZ` keyword identifies the injection point inside the body.
- `Content-Type` describes the request body's media type.
- Multiple fields can be included in one request body.
- Multiple wordlists can control different body fields.
- Response metrics help identify differences in application behavior.
- Invalid input may produce expected validation errors.
- State-changing operations require additional care during testing.

## 15. Next Lesson

In the next lesson, we will examine **Parameter Fuzzing**.

Topics will include:

- URL query parameters.
- Parameter names and values.
- GET parameter fuzzing.
- POST parameter fuzzing.
- Parameter discovery.
- The difference between parameter-name and parameter-value fuzzing.
- Practical parameter fuzzing workflows.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official README](https://github.com/ffuf/ffuf/blob/master/README.md)
- [FFUF Official Wiki — CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 8259 — The JSON Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259)
- [MDN — HTTP Request Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>