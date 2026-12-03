# 19 - API and JSON Fuzzing

> **FFUF Master Academy — Part 03: Core Concepts**

## 1. Introduction

Modern web applications frequently communicate through APIs.

Instead of generating every page directly on the server, an application may send HTTP requests to API endpoints and receive structured responses.

JSON is one of the most common formats used for this communication.

API and JSON fuzzing involves testing different input values, property names, and request structures to observe how an API behaves.

FFUF can perform these tests by inserting wordlist entries into URLs, HTTP headers, and request bodies.

This lesson explores API request structures, JSON formatting, endpoint testing, JSON property fuzzing, response analysis, and practical workflows.

All examples use local applications or systems explicitly authorized for testing.

## 2. Understanding APIs

An Application Programming Interface (API) defines how software components communicate.

A web API commonly receives HTTP requests and returns HTTP responses.

For example, an application may provide these endpoints:

| Endpoint | Purpose |
|---|---|
| `/api/products` | Retrieve products |
| `/api/users` | Retrieve user information |
| `/api/orders` | Manage orders |
| `/api/categories` | Retrieve categories |
| `/api/auth/login` | Authenticate users |

An API endpoint can accept different HTTP methods depending on its implementation.

Example:

```http
GET /api/products HTTP/1.1
Host: 127.0.0.1:8000
Accept: application/json
```

Possible response:

```json
{
  "products": [
    {
      "id": 1,
      "name": "Laptop"
    },
    {
      "id": 2,
      "name": "Keyboard"
    }
  ]
}
```

The response contains structured data rather than a complete HTML page.

## 3. Understanding REST API Requests

REST-style APIs commonly use HTTP methods to interact with resources.

| Method | Typical Purpose |
|---|---|
| GET | Retrieve resources |
| POST | Submit data or create resources |
| PUT | Replace a resource representation |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |

Example endpoints:

```text
GET    /api/products
GET    /api/products/10
POST   /api/products
PUT    /api/products/10
PATCH  /api/products/10
DELETE /api/products/10
```

The exact behavior depends on the API implementation.

FFUF can test different inputs against endpoints that accept these requests.

## 4. Understanding JSON

JSON stands for JavaScript Object Notation.

It is a lightweight data-interchange format commonly used by web APIs.

Example:

```json
{
  "username": "test-user",
  "role": "viewer",
  "active": true,
  "age": 25
}
```

JSON supports several value types:

| Type | Example |
|---|---|
| String | `"admin"` |
| Number | `25` |
| Boolean | `true` |
| Null | `null` |
| Array | `["red", "blue"]` |
| Object | `{"name":"test"}` |

JSON objects contain key-value pairs.

For example:

```json
{
  "username": "admin"
}
```

Here:

- `username` is the property name.
- `admin` is the property value.

Understanding this structure is important when selecting JSON fuzzing positions.

## 5. JSON Content-Type

An API generally expects a specific request body format.

For JSON requests, the commonly used header is:

```http
Content-Type: application/json
```

Example:

```http
POST /api/users HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json

{"username":"test-user","role":"viewer"}
```

In FFUF:

```bash
ffuf \
  -w usernames.txt \
  -u http://127.0.0.1:8000/api/users \
  -H "Content-Type: application/json" \
  -d '{"username":"FUZZ","role":"viewer"}'
```

The `-d` option provides the request body.

When `-d` is supplied, FFUF uses POST by default unless an explicit method is specified through `-X`.

## 6. API Endpoint Fuzzing

Before testing JSON properties, an endpoint must be identified.

An API may expose documented or undocumented routes.

Example endpoint structure:

```text
/api/
/api/v1/
/api/v1/users
/api/v1/products
/api/v1/orders
```

FFUF can test candidate paths by placing `FUZZ` in the URL.

Example wordlist:

```text
users
products
orders
categories
settings
reports
```

Command:

```bash
ffuf \
  -w api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ
```

Possible generated paths:

```text
/api/users
/api/products
/api/orders
/api/categories
```

The responses can help identify available endpoints.

### 6.1 Endpoint Response Analysis

An endpoint may return:

- JSON data.
- An empty response.
- An authentication error.
- A validation error.
- A not-found response.
- A method-not-allowed response.

A response should be interpreted according to the API's expected behavior.

A `405 Method Not Allowed` response, for example, may indicate that the route exists but does not accept the requested HTTP method.

It is not sufficient evidence on its own to establish that an endpoint is accessible or functional.

## 7. JSON Value Fuzzing

JSON value fuzzing tests different values inside an existing JSON property.

Consider:

```json
{
  "category": "FUZZ",
  "limit": 10
}
```

The `category` property remains constant while its value changes.

Create `categories.txt`:

```text
electronics
clothing
books
furniture
```

Command:

```bash
ffuf \
  -w categories.txt \
  -u http://127.0.0.1:8000/api/products/search \
  -H "Content-Type: application/json" \
  -d '{"category":"FUZZ","limit":10}'
```

FFUF generates requests containing different category values.

This can help identify:

- Accepted input values.
- Application validation rules.
- Different response conditions.
- Search behavior.
- Data filtering behavior.

## 8. JSON Property Name Fuzzing

Some APIs accept properties that are not immediately visible in their documentation.

JSON property-name fuzzing tests possible property names.

Consider:

```json
{
  "FUZZ": "test"
}
```

Create `json-properties.txt`:

```text
username
email
category
search
filter
limit
offset
sort
```

Command:

```bash
ffuf \
  -w json-properties.txt \
  -u http://127.0.0.1:8000/api/search \
  -H "Content-Type: application/json" \
  -d '{"FUZZ":"test"}'
```

Possible generated request bodies:

```json
{"username":"test"}
```

```json
{"email":"test"}
```

```json
{"category":"test"}
```

The API may:

- Recognize the property.
- Ignore unknown properties.
- Reject unexpected properties.
- Return a validation error.
- Produce a different response.

Further verification is necessary before concluding that a property is supported.

## 9. Testing Multiple JSON Properties

A JSON body can contain several properties.

Example:

```json
{
  "username": "FUZZ",
  "role": "viewer",
  "active": true
}
```

Command:

```bash
ffuf \
  -w usernames.txt \
  -u http://127.0.0.1:8000/api/users \
  -H "Content-Type: application/json" \
  -d '{"username":"FUZZ","role":"viewer","active":true}'
```

Only the username value changes.

### 9.1 Testing Multiple Input Positions

FFUF supports named keywords for multiple wordlists.

Example:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/api/users \
  -H "Content-Type: application/json" \
  -d '{"username":"USER","role":"ROLE"}'
```

The input sources are mapped to different JSON properties.

The multiple-wordlist mode determines how candidate values are combined.

Clusterbomb, Pitchfork, and Sniper are covered in Part 04.

## 10. JSON Data Types and Input Validity

JSON values have different data types.

For example:

```json
{
  "username": "admin",
  "age": 25,
  "active": true,
  "metadata": null
}
```

A string and a number are not interchangeable.

Consider:

```json
{
  "age": "25"
}
```

and:

```json
{
  "age": 25
}
```

The first uses a string.

The second uses a number.

An API may validate these values differently.

### 10.1 String Inputs

Example:

```json
{
  "username": "FUZZ"
}
```

This is suitable for testing string candidates.

### 10.2 Numeric Inputs

Example:

```json
{
  "quantity": FUZZ
}
```

A numeric wordlist can provide values such as:

```text
1
2
5
10
```

The resulting JSON must remain valid.

### 10.3 Boolean Inputs

Example:

```json
{
  "active": FUZZ
}
```

Possible values:

```text
true
false
```

JSON booleans are not enclosed in quotation marks.

### 10.4 Arrays and Objects

JSON also supports nested structures.

Array example:

```json
{
  "tags": ["FUZZ"]
}
```

Object example:

```json
{
  "user": {
    "name": "FUZZ"
  }
}
```

The fuzzing position can be placed inside these structures as long as the resulting JSON remains valid for the intended test.

## 11. API Response Analysis

API responses often contain structured information.

Example:

```json
{
  "status": "success",
  "data": {
    "id": 10,
    "name": "Laptop"
  }
}
```

Useful response characteristics include:

- HTTP status code.
- Response size.
- JSON properties.
- Returned values.
- Error messages.
- Response time.
- Redirect behavior.

### 11.1 Comparing JSON Responses

Consider two responses.

Response A:

```json
{
  "status": "success",
  "results": []
}
```

Response B:

```json
{
  "status": "success",
  "results": [
    {
      "id": 10,
      "name": "Laptop"
    }
  ]
}
```

Both responses may return HTTP 200.

However, their JSON contents are different.

This demonstrates why status codes alone are not sufficient for API response analysis.

### 11.2 Validation Errors

An API may return:

```json
{
  "error": "Invalid request",
  "details": "The quantity field must be numeric."
}
```

This response provides information about the application's validation behavior.

A validation error is not automatically a vulnerability.

### 11.3 Matching and Filtering Responses

Use `-mc` to select status codes:

```bash
ffuf \
  -w categories.txt \
  -u http://127.0.0.1:8000/api/products/search \
  -H "Content-Type: application/json" \
  -d '{"category":"FUZZ"}' \
  -mc 200
```

Use `-fc` to exclude a status code:

```bash
ffuf \
  -w categories.txt \
  -u http://127.0.0.1:8000/api/products/search \
  -H "Content-Type: application/json" \
  -d '{"category":"FUZZ"}' \
  -fc 404
```

Use `-fs` to exclude responses with a specific size:

```bash
ffuf \
  -w categories.txt \
  -u http://127.0.0.1:8000/api/products/search \
  -H "Content-Type: application/json" \
  -d '{"category":"FUZZ"}' \
  -fs 120
```

These options help reduce repetitive results.

## 12. Authentication and API Requests

Some APIs require authentication before processing requests.

For example, an API may expect a bearer token:

```http
Authorization: Bearer YOUR_TEST_TOKEN
```

FFUF can include this header:

```bash
ffuf \
  -w categories.txt \
  -u http://127.0.0.1:8000/api/products/search \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TEST_TOKEN" \
  -d '{"category":"FUZZ"}'
```

Use only authorized test credentials.

Authentication and session management are explored in more detail in Part 04.

Never place real credentials in shared reports or public repositories.

## 13. Common API Fuzzing Mistakes

### 13.1 Incorrect Content-Type

An API expecting JSON may reject a request without the appropriate content type.

Use:

```http
Content-Type: application/json
```

### 13.2 Invalid JSON

Incorrect:

```json
{
  "username": FUZZ
}
```

If the input is intended to be a string, use:

```json
{
  "username": "FUZZ"
}
```

### 13.3 Incorrect JSON Data Types

A numeric property may reject a string.

Always consider the expected data type.

### 13.4 Ignoring the HTTP Method

An endpoint may accept POST but reject GET.

Select the method that matches the endpoint's expected behavior.

### 13.5 Assuming HTTP 200 Means Success

An API may return an application-level error inside an HTTP 200 response.

Inspect the JSON content rather than relying only on the status code.

### 13.6 Ignoring the Baseline

Send a normal request before fuzzing.

Record the expected response so that unusual behavior can be identified.

### 13.7 Testing State-Changing Operations Without Preparation

POST, PUT, PATCH, and DELETE requests may modify application data.

Use isolated test records and understand the endpoint's behavior before sending automated requests.

## 14. Structured API Fuzzing Workflow

A repeatable workflow improves the reliability of API testing.

### Stage 1 — Identify the API Endpoint

Determine the endpoint and its intended purpose.

Example:

```text
http://127.0.0.1:8000/api/products/search
```

### Stage 2 — Identify the HTTP Method

Determine whether the endpoint expects GET, POST, PUT, PATCH, or another method.

### Stage 3 — Inspect a Valid Request

Use API documentation, a test client, or an existing authorized request.

Identify:

- Required headers.
- Request body format.
- JSON properties.
- Expected data types.
- Authentication requirements.

### Stage 4 — Establish a Baseline

Send a valid request and record the response.

### Stage 5 — Select a Fuzzing Objective

Choose one:

- Endpoint discovery.
- JSON property-name discovery.
- JSON value fuzzing.
- Multiple-property testing.
- Response behavior analysis.

### Stage 6 — Prepare Wordlists

Create focused wordlists containing relevant candidates.

### Stage 7 — Construct the FFUF Command

Place `FUZZ` in the intended URL, header, or JSON body position.

### Stage 8 — Execute the Test

Run FFUF against the authorized endpoint.

### Stage 9 — Analyze and Verify

Compare responses and manually verify interesting results.

### Stage 10 — Document Findings

Record the request structure, test inputs, observations, and conclusions.

## 15. Practical Lab

Use a local API that you control.

The lab should provide endpoints for product searches, user records, and JSON-based requests.

### Task 1 — Identify API Endpoints

Create `api-endpoints.txt`:

```text
users
products
orders
categories
settings
reports
```

Run:

```bash
ffuf \
  -w api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ
```

Answer:

1. What is an API endpoint?
2. Which part of the URL changes?
3. What does a 405 response potentially indicate?
4. Why should interesting endpoints be verified?

### Task 2 — JSON Value Fuzzing

Create `categories.txt`:

```text
electronics
clothing
books
furniture
```

Run:

```bash
ffuf \
  -w categories.txt \
  -u http://127.0.0.1:8000/api/products/search \
  -H "Content-Type: application/json" \
  -d '{"category":"FUZZ"}'
```

Answer:

1. Which JSON property is being tested?
2. Which part of the request remains unchanged?
3. How can you compare the responses?

### Task 3 — JSON Property Name Discovery

Create `json-properties.txt`:

```text
username
email
category
search
filter
limit
offset
sort
```

Run:

```bash
ffuf \
  -w json-properties.txt \
  -u http://127.0.0.1:8000/api/search \
  -H "Content-Type: application/json" \
  -d '{"FUZZ":"test"}'
```

Answer:

1. What does `FUZZ` represent?
2. Why might the API ignore unknown properties?
3. How would you verify a candidate property?

### Task 4 — Test Different JSON Data Types

Create separate wordlists for strings, numbers, and booleans.

Example numeric input:

```text
1
2
5
10
```

Example boolean input:

```text
true
false
```

Run a controlled test:

```bash
ffuf \
  -w quantities.txt \
  -u http://127.0.0.1:8000/api/orders/validate \
  -H "Content-Type: application/json" \
  -d '{"quantity":FUZZ}'
```

Answer:

1. Why are numbers not enclosed in quotation marks here?
2. What happens when the input is not a valid JSON number?
3. Why does data type matter to API validation?

### Task 5 — Multiple JSON Properties

Create:

`usernames.txt`:

```text
test-user
demo-user
guest-user
```

`roles.txt`:

```text
viewer
editor
manager
```

Run:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/api/users/validate \
  -H "Content-Type: application/json" \
  -d '{"username":"USER","role":"ROLE"}'
```

Answer:

1. How are the wordlists mapped to JSON properties?
2. Why are named keywords useful?
3. Which multiple-wordlist modes are available?

### Task 6 — Analyze API Responses

Run a controlled fuzzing operation and record:

| Field | Observation |
|---|---|
| Input | Candidate value |
| Status | HTTP status code |
| Size | Response size |
| Content | JSON response |
| Time | Response time |
| Interpretation | Your analysis |

Answer:

1. Which inputs produced different responses?
2. Did the HTTP status code change?
3. Did the JSON structure change?
4. Which results require manual verification?

### Task 7 — Compare Baseline and Fuzzed Responses

Send a normal request first.

Then run a fuzzing operation with several candidate values.

Compare:

- HTTP status.
- Response size.
- JSON properties.
- Error messages.
- Returned records.

Explain why baseline comparison is important.

### Task 8 — Write an API Fuzzing Report

Include:

- API endpoint.
- HTTP method.
- Content-Type.
- Authentication requirements.
- Request body.
- Fuzzing objective.
- Wordlist.
- FFUF command.
- Baseline response.
- Interesting responses.
- Verification steps.
- Final observations.

Only test authorized APIs and avoid unintended data changes.

## 16. Key Takeaways

- APIs allow software components to communicate through defined interfaces.
- REST-style APIs commonly use HTTP methods to interact with resources.
- JSON is a widely used format for API requests and responses.
- The `Content-Type: application/json` header identifies JSON request bodies.
- FFUF can discover API endpoints by fuzzing URL paths.
- JSON value fuzzing tests different values inside existing properties.
- JSON property-name fuzzing tests possible property names.
- JSON data types must remain valid for the intended request.
- Named keywords support multiple input sources.
- HTTP status codes alone do not establish application-level success.
- Response content and structure are important during API analysis.
- Baseline comparison helps identify meaningful differences.
- State-changing API operations require controlled testing.

## 17. Next Lesson

In the next lesson, we will explore **HTTP Method Fuzzing**.

Topics will include:

- Understanding HTTP methods.
- Method discovery.
- Testing supported methods.
- Using FFUF with the `-X` option.
- Comparing method responses.
- Method-related response codes.
- Practical HTTP method testing.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official README](https://github.com/ffuf/ffuf/blob/master/README.md)
- [FFUF Official Wiki — CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 8259 — The JSON Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259)
- [MDN — HTTP Request Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)
- [MDN — Content-Type Header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Type)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>