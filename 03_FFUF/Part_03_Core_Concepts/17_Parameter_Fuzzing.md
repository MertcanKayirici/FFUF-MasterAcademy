# 17 - Parameter Fuzzing

> **FFUF Master Academy — Part 03: Core Concepts**

## 1. Introduction

Web applications frequently use parameters to receive information from users and clients.

Parameters can determine:

- Which resource should be retrieved.
- Which record should be displayed.
- How search results should be filtered.
- Which page should be loaded.
- What information an API should process.
- Which operation an application should perform.

Parameter fuzzing is the process of testing different parameter names or values and observing how an application responds.

FFUF can automate this process by injecting wordlist entries into parameter positions.

This lesson focuses on parameter discovery, parameter-value testing, GET and POST parameters, and practical workflows.

All examples should be performed against applications you own or are explicitly authorized to test.

## 2. Understanding HTTP Parameters

An HTTP parameter is a named input that an application receives as part of a request.

Consider this URL:

```text
http://127.0.0.1:8000/products?id=10&category=electronics
```

It contains two query parameters:

| Parameter | Value |
|---|---|
| `id` | `10` |
| `category` | `electronics` |

The `?` character separates the URL path from the query string.

The `&` character separates multiple parameters.

Each parameter generally follows this structure:

```text
name=value
```

For example:

```text
search=laptop
page=2
sort=price
```

Applications interpret these parameters according to their own implementation.

## 3. Types of Parameter Fuzzing

Parameter fuzzing can be divided into two primary approaches.

### 3.1 Parameter-Value Fuzzing

Parameter-value fuzzing tests different values for an existing parameter.

Example:

```text
http://127.0.0.1:8000/products?category=FUZZ
```

Possible values:

```text
electronics
clothing
books
furniture
```

The parameter name remains unchanged while its value changes.

This approach can help identify:

- Accepted input values.
- Application validation behavior.
- Different response conditions.
- Available categories or application options.

### 3.2 Parameter-Name Fuzzing

Parameter-name fuzzing tests possible parameter names.

Example:

```text
http://127.0.0.1:8000/products?FUZZ=test
```

Possible parameter names:

```text
id
category
search
page
sort
```

The value remains constant while the parameter name changes.

This approach can help identify undocumented or overlooked input fields.

### 3.3 Comparison

| Technique | Changes | Keeps Constant |
|---|---|---|
| Parameter-value fuzzing | Parameter value | Parameter name |
| Parameter-name fuzzing | Parameter name | Parameter value |

Understanding this distinction is essential when building FFUF commands.

## 4. GET Parameter Fuzzing

GET parameters are commonly transmitted through the URL query string.

Example:

```http
GET /products?category=electronics HTTP/1.1
Host: 127.0.0.1:8000
```

The parameter is:

```text
category=electronics
```

### 4.1 Fuzzing a GET Parameter Value

Suppose an application contains this endpoint:

```text
http://127.0.0.1:8000/products?category=electronics
```

To test different category values, replace the existing value with `FUZZ`.

Command:

```bash
ffuf \
  -w categories.txt \
  -u http://127.0.0.1:8000/products?category=FUZZ
```

Example `categories.txt`:

```text
electronics
clothing
books
furniture
```

FFUF generates requests such as:

```text
/products?category=electronics
/products?category=clothing
/products?category=books
/products?category=furniture
```

### 4.2 Fuzzing Multiple Existing Parameters

An application may accept multiple query parameters.

Example:

```text
/products?category=electronics&page=1
```

To fuzz the category while keeping the page constant:

```bash
ffuf \
  -w categories.txt \
  -u http://127.0.0.1:8000/products?category=FUZZ&page=1
```

Only the category value changes.

### 4.3 Fuzzing a Numeric Parameter

Consider:

```text
/products?id=FUZZ
```

Create `ids.txt`:

```text
1
2
3
4
5
10
20
50
```

Command:

```bash
ffuf \
  -w ids.txt \
  -u http://127.0.0.1:8000/products?id=FUZZ
```

This tests how the application responds to different identifiers.

A response difference does not automatically indicate a security issue. It must be interpreted in the context of the application's intended access controls and behavior.

## 5. GET Parameter Name Discovery

Sometimes an endpoint accepts undocumented parameters.

For example:

```text
http://127.0.0.1:8000/products?FUZZ=test
```

Create `parameter-names.txt`:

```text
id
category
search
page
sort
filter
limit
offset
```

Run:

```bash
ffuf \
  -w parameter-names.txt \
  -u http://127.0.0.1:8000/products?FUZZ=test
```

FFUF replaces `FUZZ` with each candidate parameter name.

Generated requests include:

```text
/products?id=test
/products?category=test
/products?search=test
/products?page=test
```

### 5.1 Interpreting Results

A parameter may produce a different response because:

- The application recognizes it.
- The application validates its value.
- The application changes its response.
- The application ignores unknown parameters.
- A backend component handles the input differently.

Response differences are useful clues, but they do not prove that a parameter is valid.

Further verification is required.

## 6. POST Parameter Fuzzing

POST requests commonly transmit parameters in the request body.

Consider a form submission:

```http
POST /search HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/x-www-form-urlencoded

query=laptop
```

The parameter is:

```text
query=laptop
```

### 6.1 POST Parameter-Value Fuzzing

To test different values:

```bash
ffuf \
  -w search-terms.txt \
  -u http://127.0.0.1:8000/search \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "query=FUZZ"
```

Example `search-terms.txt`:

```text
laptop
keyboard
monitor
mouse
```

The parameter name remains `query`.

Only its value changes.

### 6.2 POST Parameter-Name Discovery

To test possible parameter names:

```bash
ffuf \
  -w parameter-names.txt \
  -u http://127.0.0.1:8000/search \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "FUZZ=test"
```

Example wordlist:

```text
query
search
category
filter
page
sort
```

FFUF generates bodies such as:

```text
query=test
search=test
category=test
filter=test
```

This can help identify fields accepted by the application.

### 6.3 Multiple POST Parameters

A request body can contain several parameters:

```text
username=admin&role=viewer&active=true
```

To fuzz one value:

```bash
ffuf \
  -w roles.txt \
  -u http://127.0.0.1:8000/users \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=admin&role=FUZZ&active=true"
```

The other fields remain constant.

## 7. JSON Parameter Fuzzing

Modern APIs frequently receive parameters inside JSON objects.

Example:

```json
{
  "username": "test-user",
  "role": "viewer",
  "active": true
}
```

### 7.1 JSON Parameter-Value Fuzzing

To test different values for `role`:

```bash
ffuf \
  -w roles.txt \
  -u http://127.0.0.1:8000/api/users \
  -H "Content-Type: application/json" \
  -d '{"username":"test-user","role":"FUZZ","active":true}'
```

### 7.2 JSON Property Name Discovery

To test possible JSON property names:

```bash
ffuf \
  -w parameter-names.txt \
  -u http://127.0.0.1:8000/api/search \
  -H "Content-Type: application/json" \
  -d '{"FUZZ":"test"}'
```

Example candidates:

```text
query
search
filter
category
sort
limit
```

This tests whether different property names produce distinguishable responses.

The application may ignore unknown properties, reject them, or process them differently.

### 7.3 Important JSON Consideration

JSON property names and values must follow JSON syntax.

For example:

```json
{
  "query": "laptop"
}
```

is valid JSON.

The request must also use an appropriate content type:

```http
Content-Type: application/json
```

## 8. Parameter Locations

Parameters can appear in different parts of an HTTP request.

| Location | Example | Common FFUF Technique |
|---|---|---|
| URL query string | `?id=FUZZ` | `-u` |
| Form body | `id=FUZZ` | `-d` |
| JSON body | `{"id":"FUZZ"}` | `-d` |
| HTTP header | `X-User: FUZZ` | `-H` |
| Cookie | `session=FUZZ` | `-b` |

The location determines how the request is constructed.

FFUF supports fuzzing these different locations through its URL, header, cookie, and request-body options.

## 9. Response Analysis

Parameter fuzzing produces many requests, but not every response is meaningful.

The objective is to identify responses that differ from expected application behavior.

### 9.1 HTTP Status Codes

Common responses include:

| Status | General Meaning |
|---|---|
| 200 | Request succeeded |
| 301 | Resource redirected |
| 400 | Invalid request |
| 401 | Authentication required |
| 403 | Access forbidden |
| 404 | Resource not found |
| 405 | Method not allowed |
| 500 | Internal server error |

### 9.2 Response Size

Different parameter values may produce different response lengths.

For example:

| Parameter Value | Status | Response Size |
|---|---:|---:|
| `electronics` | 200 | 1250 |
| `clothing` | 200 | 1180 |
| `books` | 200 | 980 |
| `unknown` | 200 | 420 |

A smaller response might indicate that no matching records were found.

However, response size alone is not sufficient to establish the meaning of a result.

### 9.3 Using Matchers

Use `-mc` to select status codes:

```bash
ffuf \
  -w categories.txt \
  -u http://127.0.0.1:8000/products?category=FUZZ \
  -mc 200
```

### 9.4 Using Filters

Use `-fc` to exclude specific status codes:

```bash
ffuf \
  -w categories.txt \
  -u http://127.0.0.1:8000/products?category=FUZZ \
  -fc 404
```

Use `-fs` to exclude responses with a specific size:

```bash
ffuf \
  -w categories.txt \
  -u http://127.0.0.1:8000/products?category=FUZZ \
  -fs 420
```

Matchers and filters are covered in detail in Part 04.

## 10. Parameter Fuzzing Workflow

A structured approach helps produce reliable results.

### Stage 1 — Identify the Endpoint

Find an endpoint that accepts parameters.

Example:

```text
http://127.0.0.1:8000/products
```

### Stage 2 — Identify the Parameter Location

Determine whether the application receives input through:

- URL query parameters.
- Form-encoded request bodies.
- JSON request bodies.
- Headers.
- Cookies.

### Stage 3 — Determine the Testing Objective

Choose between:

- Parameter-name discovery.
- Parameter-value fuzzing.

### Stage 4 — Prepare a Wordlist

Use candidates relevant to the endpoint.

For example:

```text
id
category
search
page
sort
filter
```

### Stage 5 — Construct the Request

For parameter-name discovery:

```text
/products?FUZZ=test
```

For parameter-value fuzzing:

```text
/products?category=FUZZ
```

### Stage 6 — Execute FFUF

Run the appropriate command against the authorized target.

### Stage 7 — Analyze Responses

Compare status codes, response sizes, timing, and content.

### Stage 8 — Verify Interesting Results

Repeat promising tests and determine whether the observed behavior is consistent and meaningful.

### Stage 9 — Document Findings

Record the endpoint, parameter, input, response, and interpretation.

## 11. Common Mistakes

### 11.1 Confusing Parameter Names and Values

Parameter-name fuzzing:

```text
?FUZZ=test
```

Parameter-value fuzzing:

```text
?category=FUZZ
```

These test different things.

### 11.2 Using the Wrong Request Location

A parameter expected in the body may not be processed when placed in the URL.

Inspect the application's request format before testing.

### 11.3 Ignoring Content-Type

A JSON endpoint may reject form-encoded data.

Use the correct content type for the body format.

### 11.4 Assuming a Different Response Means a Valid Parameter

A response difference may result from validation, routing, middleware, or application errors.

Verify the behavior before drawing conclusions.

### 11.5 Using Irrelevant Wordlists

A parameter wordlist should be relevant to the application's functionality.

Large, unrelated wordlists can generate unnecessary traffic and make analysis harder.

### 11.6 Ignoring Application State

Some parameters change application data or trigger actions.

Avoid uncontrolled testing against state-changing endpoints.

### 11.7 Testing Without a Baseline

Before fuzzing, send a normal request and record its response.

A baseline helps distinguish expected behavior from meaningful differences.

## 12. Practical Lab

Use a local web application with test endpoints.

### Task 1 — GET Parameter-Value Fuzzing

Create `categories.txt`:

```text
electronics
clothing
books
furniture
unknown
```

Run:

```bash
ffuf \
  -w categories.txt \
  -u http://127.0.0.1:8000/products?category=FUZZ
```

Answer:

1. Which parameter is being tested?
2. Which part of the request changes?
3. Which values produce different responses?

### Task 2 — GET Parameter-Name Discovery

Create `parameter-names.txt`:

```text
id
category
search
page
sort
filter
limit
offset
```

Run:

```bash
ffuf \
  -w parameter-names.txt \
  -u http://127.0.0.1:8000/products?FUZZ=test
```

Answer:

1. What does `FUZZ` represent?
2. Which part of the query string remains constant?
3. How can you determine whether a candidate parameter is recognized?

### Task 3 — POST Parameter-Value Fuzzing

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
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "query=FUZZ"
```

Answer:

1. Where is the parameter located?
2. What does `-d` specify?
3. Which HTTP method is selected by default?

### Task 4 — POST Parameter-Name Discovery

Run:

```bash
ffuf \
  -w parameter-names.txt \
  -u http://127.0.0.1:8000/search \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "FUZZ=test"
```

Answer:

1. Which component is being fuzzed?
2. What remains constant?
3. Why might the application return the same response for several candidates?

### Task 5 — JSON Parameter-Value Fuzzing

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

1. Which JSON property is being tested?
2. Why is the Content-Type header important?
3. What might a validation error indicate?

### Task 6 — JSON Property Name Discovery

Run:

```bash
ffuf \
  -w parameter-names.txt \
  -u http://127.0.0.1:8000/api/search \
  -H "Content-Type: application/json" \
  -d '{"FUZZ":"test"}'
```

Answer:

1. What is being changed?
2. Why must the JSON remain syntactically valid?
3. How would you verify an interesting response?

### Task 7 — Compare Parameter Locations

Test the same input concept through:

- A GET query parameter.
- A form-encoded POST body.
- A JSON POST body.

Document the differences in request construction and application responses.

### Task 8 — Write a Parameter Fuzzing Report

Include:

- Target endpoint.
- Request method.
- Parameter location.
- Testing objective.
- Wordlist.
- FFUF command.
- Baseline response.
- Interesting responses.
- Verification steps.
- Final observations.

Only test authorized systems and avoid unintended state changes.

## 13. Key Takeaways

- Parameters provide input to web applications.
- Parameter-value fuzzing tests different values for an existing parameter.
- Parameter-name fuzzing tests possible parameter names.
- GET parameters are commonly transmitted through the URL query string.
- POST parameters are commonly transmitted through the request body.
- JSON properties can also be fuzzed.
- The `FUZZ` keyword identifies the injection position.
- The `-u` option is used for URL-based parameter fuzzing.
- The `-d` option is used for request body fuzzing.
- Headers and cookies provide additional input locations.
- Response differences require verification and contextual analysis.
- A baseline makes fuzzing results easier to interpret.

## 14. Next Lesson

In the next lesson, we will explore **Virtual Host Fuzzing**.

Topics will include:

- Understanding virtual hosts.
- Host headers.
- Name-based virtual hosting.
- Discovering virtual hostnames.
- Host header fuzzing with FFUF.
- Response analysis.
- Practical virtual host discovery workflows.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official README](https://github.com/ffuf/ffuf/blob/master/README.md)
- [FFUF Official Wiki — CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 3986 — Uniform Resource Identifier (URI): Generic Syntax](https://www.rfc-editor.org/rfc/rfc3986)
- [RFC 8259 — The JSON Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259)
- [MDN — HTTP Request Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>