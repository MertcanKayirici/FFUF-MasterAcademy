# 14 - JSON and API Fuzzing

> **FFUF Master Academy — Course 14**

## 1. Introduction

Modern web applications frequently communicate through APIs. These interfaces allow frontend applications, mobile clients, and external services to exchange structured data with backend systems.

JSON (JavaScript Object Notation) is one of the most common formats used for API communication.

APIs may expose endpoints for authentication, user management, products, orders, search operations, and other application functionality.

FFUF can test API endpoints by placing the `FUZZ` keyword inside URLs, headers, query parameters, and request bodies.

In this lesson, we will explore API fundamentals, JSON structures, endpoint discovery, JSON parameter fuzzing, and practical API fuzzing workflows.

## 2. Understanding APIs

An API (Application Programming Interface) defines how different software components communicate with each other.

A web API commonly receives HTTP requests and returns HTTP responses.

For example:

```text
Frontend Application
        |
        | HTTP Request
        v
    Web API
        |
        v
   Backend Logic
        |
        v
    Database
        |
        v
   API Response
        |
        v
Frontend Application
```

A frontend application might request user information from an API:

```http
GET /api/users/1 HTTP/1.1
Host: 127.0.0.1:8080
Accept: application/json
```

The server may return:

```json
{
  "id": 1,
  "username": "admin",
  "status": "active"
}
```

The API response contains structured data that the frontend can process.

### 2.1 Common API Operations

| Operation | Example Endpoint | Purpose |
| --------- | ---------------- | ------- |
| Retrieve users | `/api/users` | Returns user information |
| Retrieve a user | `/api/users/1` | Returns a specific user |
| Create a user | `/api/users` | Creates a new user |
| Update a user | `/api/users/1` | Updates user information |
| Delete a user | `/api/users/1` | Deletes a user |
| Retrieve products | `/api/products` | Returns product information |

The HTTP method and endpoint determine how the API processes a request.

## 3. Understanding JSON

JSON is a lightweight data-interchange format based on key-value pairs and structured collections.

Example:

```json
{
  "username": "admin",
  "email": "admin@example.com",
  "active": true,
  "id": 1
}
```

JSON supports several data types:

| Data Type | Example |
| --------- | ------- |
| String | `"admin"` |
| Number | `25` |
| Boolean | `true` |
| Null | `null` |
| Object | `{"id": 1}` |
| Array | `["admin", "user"]` |

### 3.1 JSON Objects

A JSON object contains key-value pairs surrounded by curly braces.

```json
{
  "username": "admin",
  "role": "user"
}
```

In this example:

- `username` is a key.
- `admin` is its value.
- `role` is another key.
- `user` is its value.

### 3.2 JSON Arrays

A JSON array contains an ordered collection of values.

```json
{
  "roles": [
    "admin",
    "user",
    "guest"
  ]
}
```

Arrays can contain strings, numbers, objects, and other supported JSON values.

### 3.3 Nested JSON Objects

JSON objects can contain other objects.

```json
{
  "user": {
    "id": 1,
    "username": "admin"
  },
  "permissions": {
    "read": true,
    "write": false
  }
}
```

When fuzzing APIs, understanding the structure of the JSON body is important because the application may process nested properties differently.

## 4. Understanding API Request Structure

A typical JSON API request contains:

1. HTTP method.
2. Target URL.
3. Request headers.
4. Request body, when required.

Example:

```http
POST /api/users HTTP/1.1
Host: 127.0.0.1:8080
Content-Type: application/json
Accept: application/json

{
  "username": "testuser",
  "email": "test@example.com",
  "active": true
}
```

Important headers:

| Header | Purpose |
| ------ | ------- |
| `Content-Type` | Describes the submitted body format |
| `Accept` | Specifies acceptable response formats |
| `Authorization` | Provides authentication credentials |
| `Cookie` | Sends cookie data |
| `User-Agent` | Identifies the client |

The API may require additional headers depending on its implementation.

## 5. Discovering API Endpoints

API endpoint discovery is the process of identifying available API paths.

Applications may expose endpoints such as:

```text
/api
/api/v1
/api/v1/users
/api/v1/products
/api/v1/orders
/api/v2
```

Some endpoints may not be linked from the frontend interface.

FFUF can test possible API paths using a wordlist.

### 5.1 Basic API Endpoint Discovery

Example:

```bash
ffuf -w api-endpoints.txt \
-u http://127.0.0.1:8080/FUZZ
```

Example wordlist:

```text
api
api/v1
api/v2
api/users
api/products
api/orders
```

FFUF replaces `FUZZ` with each wordlist entry.

### 5.2 Discovering Resources Inside an API

Suppose `/api/v1` has already been identified.

You can investigate possible resources:

```bash
ffuf -w api-resources.txt \
-u http://127.0.0.1:8080/api/v1/FUZZ
```

Example wordlist:

```text
users
products
orders
categories
settings
```

This helps identify possible API resource paths.

**Important:** A discovered endpoint does not automatically indicate that it is accessible or vulnerable. Verify its behavior using appropriate HTTP requests.

## 6. Fuzzing JSON Values

One of the most common API fuzzing techniques is testing different values inside a JSON object.

FFUF supports this through the `-d` option.

Example:

```bash
ffuf -w values.txt \
-u http://127.0.0.1:8080/api/users \
-X POST \
-H "Content-Type: application/json" \
-d '{"username":"FUZZ","role":"user"}'
```

Example wordlist:

```text
admin
guest
testuser
developer
```

Generated request bodies:

```json
{"username":"admin","role":"user"}
```

```json
{"username":"guest","role":"user"}
```

```json
{"username":"testuser","role":"user"}
```

```json
{"username":"developer","role":"user"}
```

This tests how the API processes different username values.

### 6.1 Fuzzing Numeric Values

APIs frequently use numeric values for identifiers, quantities, and pagination.

Example:

```bash
ffuf -w ids.txt \
-u http://127.0.0.1:8080/api/users/FUZZ
```

Example wordlist:

```text
1
2
3
4
5
```

This tests different user resource identifiers.

You can also fuzz numeric values inside JSON:

```bash
ffuf -w quantities.txt \
-u http://127.0.0.1:8080/api/orders \
-X POST \
-H "Content-Type: application/json" \
-d '{"productId":1,"quantity":FUZZ}'
```

The application may respond differently depending on the submitted quantity.

## 7. Fuzzing JSON Parameter Names

JSON property names determine which fields the API receives.

FFUF can test possible property names by placing `FUZZ` inside a JSON key.

Example:

```bash
ffuf -w json-keys.txt \
-u http://127.0.0.1:8080/api/profile \
-X POST \
-H "Content-Type: application/json" \
-d '{"FUZZ":"test"}'
```

Example wordlist:

```text
username
email
role
status
name
id
```

Generated JSON examples:

```json
{"username":"test"}
```

```json
{"email":"test"}
```

```json
{"role":"test"}
```

```json
{"status":"test"}
```

This technique can help identify properties recognized by an API.

A response difference may indicate that a particular property is processed differently, but it does not independently prove that the property is accepted or has a security impact.

## 8. Fuzzing Nested JSON Properties

Some APIs use nested objects to organize request data.

Example:

```json
{
  "user": {
    "username": "admin",
    "email": "admin@example.com"
  },
  "settings": {
    "language": "en",
    "theme": "dark"
  }
}
```

You can fuzz a value inside a nested object.

Example:

```bash
ffuf -w languages.txt \
-u http://127.0.0.1:8080/api/settings \
-X POST \
-H "Content-Type: application/json" \
-d '{"user":{"username":"admin"},"settings":{"language":"FUZZ","theme":"dark"}}'
```

Example wordlist:

```text
en
tr
de
fr
```

This tests different language values while keeping the remaining JSON structure constant.

The same principle can be applied to other nested properties.

## 9. Fuzzing JSON Arrays

JSON arrays are frequently used when APIs accept lists of values.

Example request body:

```json
{
  "roles": [
    "user",
    "guest"
  ]
}
```

FFUF can fuzz an array element:

```bash
ffuf -w roles.txt \
-u http://127.0.0.1:8080/api/permissions \
-X POST \
-H "Content-Type: application/json" \
-d '{"roles":["FUZZ","guest"]}'
```

Example wordlist:

```text
user
admin
manager
support
```

Each request tests a different first array element.

When testing arrays, pay attention to:

- Array structure.
- Element data types.
- Number of elements.
- Application validation behavior.
- Differences in the returned response.

## 10. Fuzzing Multiple JSON Locations

An API request can contain multiple fields that need to be tested.

FFUF supports multiple wordlists with custom keywords.

Example:

```bash
ffuf -w usernames.txt:USER \
-w roles.txt:ROLE \
-u http://127.0.0.1:8080/api/users \
-X POST \
-H "Content-Type: application/json" \
-d '{"username":"USER","role":"ROLE"}'
```

In this command:

| Keyword | Location | Wordlist |
| ------- | -------- | -------- |
| `USER` | JSON username value | `usernames.txt` |
| `ROLE` | JSON role value | `roles.txt` |

The default multi-wordlist mode is `clusterbomb`.

### 10.1 Clusterbomb Mode

Clusterbomb tests every possible combination of the supplied wordlists.

Suppose:

```text
usernames.txt:
admin
guest
```

```text
roles.txt:
user
manager
```

The generated combinations are:

| Username | Role |
| -------- | ---- |
| admin | user |
| admin | manager |
| guest | user |
| guest | manager |

The total number of combinations is:

\[
N = W_1 \times W_2
\]

Where:

- \(W_1\) is the number of entries in the first wordlist.
- \(W_2\) is the number of entries in the second wordlist.

For larger wordlists, the number of requests can increase rapidly.

### 10.2 Pitchfork Mode

Pitchfork processes multiple wordlists in parallel, using entries at matching positions.

Example:

```bash
ffuf -mode pitchfork \
-w usernames.txt:USER \
-w roles.txt:ROLE \
-u http://127.0.0.1:8080/api/users \
-X POST \
-H "Content-Type: application/json" \
-d '{"username":"USER","role":"ROLE"}'
```

If both wordlists contain:

```text
admin
guest
```

and:

```text
manager
user
```

The requests are paired by position:

| Request | Username | Role |
| ------- | -------- | ---- |
| 1 | admin | manager |
| 2 | guest | user |

Pitchfork is useful when multiple input lists contain related values that should be tested together.

## 11. Fuzzing API Query Parameters

Not every API uses a JSON request body.

Many APIs accept parameters through the URL query string.

Example:

```http
GET /api/products?category=electronics&limit=10 HTTP/1.1
Host: 127.0.0.1:8080
```

You can fuzz a query parameter value:

```bash
ffuf -w categories.txt \
-u "http://127.0.0.1:8080/api/products?category=FUZZ&limit=10"
```

You can also fuzz parameter names:

```bash
ffuf -w parameter-names.txt \
-u "http://127.0.0.1:8080/api/products?FUZZ=electronics"
```

This allows you to investigate how an API responds to different query parameters.

## 12. Authentication and API Requests

Many APIs require authentication before returning protected resources.

Authentication may be provided through:

- Bearer tokens.
- API keys.
- Session cookies.
- Basic authentication.
- Client certificates.

### 12.1 Bearer Token Authentication

A common API authentication format is:

```http
Authorization: Bearer YOUR_TEST_TOKEN
```

FFUF can include this header in API requests.

Example:

```bash
ffuf -w endpoints.txt \
-u http://127.0.0.1:8080/api/FUZZ \
-H "Authorization: Bearer YOUR_TEST_TOKEN" \
-H "Accept: application/json"
```

The same token is sent with each generated request.

### 12.2 Cookie-Based API Authentication

An API may use a session cookie instead of a bearer token.

Example:

```bash
ffuf -w endpoints.txt \
-u http://127.0.0.1:8080/api/FUZZ \
-b "sessionid=YOUR_TEST_SESSION" \
-H "Accept: application/json"
```

Use valid credentials and tokens from an authorized test environment.

Do not include real secrets in public command examples, source control, or reports.

## 13. Understanding API Response Analysis

API responses often contain structured JSON rather than HTML pages.

Example successful response:

```json
{
  "success": true,
  "data": {
    "id": 1,
    "username": "admin"
  }
}
```

Example error response:

```json
{
  "success": false,
  "error": "Resource not found"
}
```

When analyzing FFUF results, inspect more than the HTTP status code.

| Field | What to Investigate |
| ----- | ------------------- |
| Status | Did the API return a different HTTP status? |
| Size | Did the response body size change? |
| Words | Did the response contain a different number of words? |
| Content | Did the JSON response structure change? |
| Error message | Did the API return a different error? |
| Redirect | Did the request redirect to another endpoint? |

### 13.1 Understanding Common API Status Codes

| Status Code | Meaning | Possible Interpretation |
| ----------- | ------- | ----------------------- |
| `200` | OK | Request processed successfully |
| `201` | Created | A resource was created |
| `202` | Accepted | Request accepted for processing |
| `204` | No Content | Successful response without a body |
| `400` | Bad Request | Invalid request data |
| `401` | Unauthorized | Authentication is required or invalid |
| `403` | Forbidden | Access is not permitted |
| `404` | Not Found | Resource or endpoint was not found |
| `405` | Method Not Allowed | HTTP method is not supported |
| `415` | Unsupported Media Type | Request content type is not supported |
| `422` | Unprocessable Content | Request content could not be processed |
| `500` | Internal Server Error | Server encountered an error |

A response code alone does not explain the complete API behavior. Always inspect the returned JSON content when possible.

## 14. Practical API Fuzzing Workflow

The following workflow combines the techniques covered in this lesson.

### Step 1 — Identify the API Base Path

Start by identifying the API root.

Example:

```text
http://127.0.0.1:8080/api
```

### Step 2 — Discover Possible Endpoints

Create a wordlist named `api-endpoints.txt`:

```text
users
products
orders
categories
settings
```

Run:

```bash
ffuf -w api-endpoints.txt \
-u http://127.0.0.1:8080/api/FUZZ \
-H "Accept: application/json"
```

### Step 3 — Identify the Request Structure

Inspect an authorized API request.

Determine:

- HTTP method.
- Endpoint.
- Content-Type.
- Required headers.
- JSON properties.
- Authentication requirements.

### Step 4 — Create a JSON Request

Example:

```json
{
  "username": "admin",
  "role": "user"
}
```

### Step 5 — Fuzz a JSON Value

Create `values.txt`:

```text
admin
guest
testuser
developer
```

Run:

```bash
ffuf -w values.txt \
-u http://127.0.0.1:8080/api/users \
-X POST \
-H "Content-Type: application/json" \
-H "Accept: application/json" \
-d '{"username":"FUZZ","role":"user"}'
```

### Step 6 — Analyze the Responses

Compare:

- HTTP status codes.
- Response sizes.
- JSON structures.
- Error messages.
- Returned data.

### Step 7 — Verify Interesting Results

Reproduce interesting requests manually using `curl` or an HTTP interception tool.

Document the endpoint, request structure, tested input, and observed response.

## 15. Common Mistakes

| Mistake | Why It Is a Problem | Solution |
| ------- | ------------------ | -------- |
| Using the wrong Content-Type | The API may reject or misinterpret the request body | Set the expected content type |
| Breaking JSON syntax | The API may return parsing errors | Keep the JSON structure valid |
| Confusing JSON keys with values | The wrong input location is tested | Identify the intended fuzzing position |
| Ignoring nested objects | Relevant properties may be missed | Inspect the complete JSON structure |
| Using an incorrect HTTP method | The endpoint may reject the request | Verify the expected method |
| Forgetting authentication | Protected endpoints may return authorization errors | Supply valid test credentials |
| Using unrelated wordlists | Inputs may not match the API context | Build relevant wordlists |
| Ignoring response content | Different API behaviors may be overlooked | Inspect JSON responses |
| Running excessive combinations | The request count may grow rapidly | Estimate the workload before scanning |
| Assuming every `200` response is meaningful | The API may return generic or empty data | Verify the returned content |

## 16. Practical Exercise

Complete the following exercises using a local API lab.

**Exercise 1 — API Endpoint Discovery**

Create a wordlist containing:

```text
users
products
orders
categories
settings
```

Construct an FFUF command that discovers possible endpoints under:

```text
http://127.0.0.1:8080/api/FUZZ
```

**Exercise 2 — JSON Value Fuzzing**

Create a wordlist containing:

```text
admin
guest
testuser
developer
```

Construct a POST request that fuzzes the `username` value in:

```json
{
  "username": "FUZZ",
  "role": "user"
}
```

**Exercise 3 — JSON Key Fuzzing**

Create a wordlist containing:

```text
username
email
role
status
id
```

Construct an FFUF command that fuzzes the JSON property name.

**Exercise 4 — Nested JSON Fuzzing**

Construct a request containing:

```json
{
  "user": {
    "username": "admin"
  },
  "settings": {
    "language": "FUZZ"
  }
}
```

Use a wordlist to test different language values.

**Exercise 5 — Multiple Wordlists**

Create two wordlists:

`usernames.txt`:

```text
admin
guest
```

`roles.txt`:

```text
manager
user
```

Construct:

1. A clusterbomb command.
2. A pitchfork command.

Explain the difference between their input combinations.

**Exercise 6 — API Authentication**

Construct an FFUF command that sends:

```http
Authorization: Bearer YOUR_TEST_TOKEN
Accept: application/json
```

Use an endpoint wordlist to discover protected API resources in your local lab.

**Exercise 7 — Response Analysis**

Compare successful and unsuccessful API responses.

Identify differences in:

- Status codes.
- JSON structure.
- Error messages.
- Response sizes.

Explain why response content is important when analyzing API fuzzing results.

## 17. Key Takeaways

- APIs allow different software components to communicate through defined interfaces.
- JSON is a common format for structured API requests and responses.
- FFUF can discover API endpoints using wordlists.
- The `-d` option allows JSON request bodies to be fuzzed.
- The `FUZZ` keyword can be placed inside JSON values and property names.
- Nested JSON objects and arrays can also contain fuzzing locations.
- API query parameters can be fuzzed through the target URL.
- Authentication headers and cookies can be included in API requests.
- Multiple wordlists support more complex input combinations.
- Clusterbomb tests every combination, while pitchfork pairs entries by position.
- API response content should be inspected alongside status codes and response sizes.
- Interesting results should be verified manually in an authorized environment.

## 18. Next Lesson

**Lesson 15 — Virtual Host Discovery**

In the next lesson, we will examine virtual hosting, understand how the HTTP `Host` header influences server routing, and explore how FFUF can discover virtual hosts through systematic fuzzing.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Documentation](https://github.com/ffuf/ffuf/wiki)
- [FFUF Official Usage Examples](https://github.com/ffuf/ffuf#usage)
- [FFUF Multiple Wordlists](https://github.com/ffuf/ffuf/wiki)
- [FFUF Request Options](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [JSON Official Website](https://www.json.org/json-en.html)
- [MDN — HTTP Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>