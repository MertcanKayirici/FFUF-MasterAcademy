# Lab 29 — API Endpoint Discovery

## 1. Lab Overview

Modern web applications frequently expose functionality through Application Programming Interfaces (APIs).

An API may provide access to:

- User information.
- Product catalogs.
- Application settings.
- Authentication services.
- Search functionality.
- Reporting features.
- Administrative operations.
- Internal application resources.

API endpoint discovery is the process of identifying accessible API routes and examining how they respond to different requests.

In this lab, you will use FFUF to discover API endpoints systematically, compare their responses, and identify routes that deserve further investigation.

The focus is on endpoint discovery and response analysis, not exploiting vulnerabilities.

### Learning Objectives

By completing this lab, you will learn how to:

- Understand API endpoint structures.
- Identify API versioning patterns.
- Build API-specific wordlists.
- Discover API routes using FFUF.
- Enumerate endpoints under different prefixes.
- Examine REST-style resource patterns.
- Discover potentially relevant API methods.
- Analyze JSON responses.
- Investigate API error behavior.
- Use multiple wordlists for endpoint and resource discovery.
- Preserve and analyze JSON scan results.
- Verify discovered endpoints manually.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| Assessment type | API endpoint discovery |
| Input sources | API wordlists |
| Output format | JSON |
| Target type | Local training application |

**Authorization requirement:** Perform these exercises only against the supplied local training application or API systems you own or have explicit permission to assess.

---

## 2. Understanding API Endpoints

An API endpoint is a URL through which an application exposes a particular operation or resource.

Consider:

```text
http://127.0.0.1:8000/api/users
```

Its components are:

| Component | Value | Description |
|---|---|---|
| Protocol | `http` | Communication protocol. |
| Host | `127.0.0.1` | Target host. |
| Port | `8000` | Target service port. |
| Prefix | `/api` | API route prefix. |
| Resource | `/users` | Resource endpoint. |

An API can expose multiple resources beneath a common prefix.

For example:

```text
/api/users
/api/products
/api/orders
/api/settings
/api/reports
```

These routes may represent different application functions.

However, a route name alone does not establish its actual behavior or security impact.

### Common API Structures

| Structure | Example |
|---|---|
| API root | `/api` |
| Versioned API | `/api/v1` |
| Collection | `/api/users` |
| Individual resource | `/api/users/1` |
| Nested resource | `/api/users/1/orders` |
| Search endpoint | `/api/search` |
| Health endpoint | `/api/health` |
| Status endpoint | `/api/status` |

Not every application follows these conventions.

The purpose of enumeration is to discover the structure actually exposed by the target.

---

## 3. Inspect the Existing API

Before running FFUF, inspect the known API routes in the local training application.

Known routes include:

| Endpoint | Purpose |
|---|---|
| `/api/status` | API status |
| `/api/users` | User endpoint |
| `/api/products` | Product endpoint |
| `/api/search` | API search |

### Inspect the API Status Endpoint

```bash
curl -i http://127.0.0.1:8000/api/status
```

### Inspect the Users Endpoint

```bash
curl -i http://127.0.0.1:8000/api/users
```

### Inspect the Products Endpoint

```bash
curl -i http://127.0.0.1:8000/api/products
```

### Inspect the Search Endpoint

```bash
curl -i http://127.0.0.1:8000/api/search
```

### What Should You Record?

For each endpoint, record:

- HTTP status code.
- Content-Type.
- Response body.
- Response size.
- JSON structure, if present.
- Relevant response headers.
- Error messages.
- Redirect behavior.

### Example JSON Structure

An API might return a response similar to:

```json
{
  "status": "success",
  "data": {
    "message": "API is running"
  }
}
```

This is an illustrative response structure, not a guaranteed response from the local server.

Always inspect your actual response.

---

## 4. Establish an API Baseline

Before enumeration, determine how the application responds to known and unknown API paths.

### Known Endpoint

```bash
curl -i http://127.0.0.1:8000/api/status
```

### Unknown Endpoint

```bash
curl -i http://127.0.0.1:8000/api/this-endpoint-does-not-exist
```

Compare both responses.

| Attribute | Known Endpoint | Unknown Endpoint |
|---|---|---|
| Status code | Record observation | Record observation |
| Response size | Record observation | Record observation |
| Content-Type | Record observation | Record observation |
| Response body | Record observation | Record observation |
| Error behavior | Record observation | Record observation |

### Why Is This Important?

Some applications return identical responses for valid and invalid API paths.

Others return:

- HTTP 404 for unknown routes.
- HTTP 401 for unauthenticated requests.
- HTTP 403 for denied requests.
- HTTP 405 for unsupported methods.
- HTTP 200 with an application-level error object.

A status code alone is not enough to determine whether an endpoint is meaningful.

You must compare the complete response behavior.

---

## 5. Prepare an API Wordlist

API discovery works best with inputs relevant to the target application.

Use the existing wordlist:

```text
wordlists/api-endpoints.txt
```

Its known entries include:

```text
users
products
orders
status
health
settings
reports
```

### Expand Your Wordlist

Create:

```text
wordlists/api-endpoints-expanded.txt
```

Add additional common API resource names:

```text
accounts
auth
authentication
profile
profiles
sessions
notifications
search
categories
inventory
payments
documents
files
analytics
metrics
version
```

These are candidate names for testing, not claims that the local application implements those routes.

### Wordlist Design Principles

A useful API wordlist should:

- Reflect the application's likely functionality.
- Include singular and plural resource names.
- Include common API naming conventions.
- Include relevant application-specific terminology.
- Avoid unnecessary duplicate entries.
- Be organized for repeatable testing.

Large wordlists are not automatically better.

A targeted wordlist often produces more useful results with fewer requests.

---

## 6. Basic API Endpoint Discovery

Start by fuzzing the known API prefix.

### Basic FFUF Scan

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -mc all \
  -o results/lab29-api-basic.json \
  -of json
```

### Command Breakdown

| Option | Purpose |
|---|---|
| `-w` | Loads the API endpoint wordlist. |
| `-u` | Defines the target URL. |
| `FUZZ` | Marks the endpoint position. |
| `-mc all` | Includes all status codes for analysis. |
| `-o` | Saves scan results. |
| `-of json` | Uses JSON output. |

### Example Requests

FFUF generates requests such as:

```text
GET /api/users
GET /api/products
GET /api/orders
GET /api/status
GET /api/health
```

### Analyze the Results

Look for:

- Different status codes.
- Different response sizes.
- Different Content-Type values.
- JSON responses.
- Redirects.
- Distinct error messages.

### Verify Interesting Results

For example:

```bash
curl -i http://127.0.0.1:8000/api/users
```

Compare the response with the baseline.

Do not assume every result reported by FFUF is a valid API endpoint.

---

## 7. Enumerate Multiple API Prefixes

Applications sometimes expose APIs under different prefixes.

Common examples include:

```text
/api/
/api/v1/
/api/v2/
/rest/
/services/
/backend/
```

These are conventions, not guaranteed application routes.

### Prepare a Prefix Wordlist

Create:

```text
wordlists/api-prefixes.txt
```

Add:

```text
api
api/v1
api/v2
rest
services
backend
```

### Fuzz API Prefixes

```bash
ffuf \
  -w wordlists/api-prefixes.txt:PREFIX \
  -w wordlists/api-endpoints.txt:ENDPOINT \
  -u http://127.0.0.1:8000/PREFIX/ENDPOINT \
  -mode clusterbomb \
  -mc all \
  -o results/lab29-api-prefixes.json \
  -of json
```

### Understanding the Request Combinations

This command uses two wordlists:

- `PREFIX` represents the API prefix.
- `ENDPOINT` represents the resource name.

Clusterbomb tests the Cartesian product of the two lists.

If the first list contains 6 entries and the second contains 7 entries:

\[
6 \times 7 = 42
\]

FFUF generates 42 combinations.

The actual number depends on the number of entries in your wordlists.

### Important

The local training server exposes a limited set of predefined routes.

This exercise demonstrates prefix and endpoint combinations. It does not guarantee that all candidate prefixes or routes exist.

---

## 8. API Version Discovery

API versioning allows applications to expose different API contracts.

Common patterns include:

```text
/api/v1/users
/api/v2/users
/api/v3/users
```

Other applications may use:

```text
/v1/api/users
/api/users/v1
```

### Prepare a Version Wordlist

Create:

```text
wordlists/api-versions.txt
```

Add:

```text
v1
v2
v3
v4
```

### Version Enumeration

```bash
ffuf \
  -w wordlists/api-versions.txt:VERSION \
  -u http://127.0.0.1:8000/api/VERSION/users \
  -mc all \
  -o results/lab29-api-versions.json \
  -of json
```

### What Should You Examine?

- Which versions return different responses?
- Do unknown versions return consistent errors?
- Does the response structure differ?
- Are redirects present?
- Does the application expose version information elsewhere?

### Verify Manually

```bash
curl -i http://127.0.0.1:8000/api/v1/users
```

```bash
curl -i http://127.0.0.1:8000/api/v2/users
```

These are candidate paths. The local application does not guarantee that versioned API routes exist.

### Important

Do not assume an older API version is vulnerable merely because it exists.

Version discovery identifies possible interfaces for further assessment.

---

## 9. REST Resource Discovery

REST-style APIs commonly expose collections and individual resources.

For example:

```text
/api/users
/api/users/1
/api/users/2
/api/users/3
```

The collection endpoint and individual resource endpoints may behave differently.

### Discover Collection Endpoints

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -mc all \
  -o results/lab29-api-collections.json \
  -of json
```

### Prepare an Identifier Wordlist

Create:

```text
wordlists/resource-ids.txt
```

Add a small set of synthetic identifiers:

```text
1
2
3
4
5
10
100
999
```

### Test Individual Resource Paths

```bash
ffuf \
  -w wordlists/resource-ids.txt:ID \
  -u http://127.0.0.1:8000/api/users/ID \
  -mc all \
  -o results/lab29-user-resources.json \
  -of json
```

### Analyze the Responses

Compare:

- Collection response.
- Individual resource response.
- Unknown identifier response.
- Status codes.
- Response body structure.
- Error messages.
- Response sizes.

### Important Security Distinction

Finding an individual resource endpoint does not prove that access control is missing.

A proper authorization assessment requires controlled test accounts and explicit permission to compare access to resources.

This lab focuses on endpoint discovery, not unauthorized resource access.

The local training application does not implement a complete resource-management API.

---

## 10. Nested API Endpoint Discovery

Some APIs expose resources beneath other resources.

Examples:

```text
/api/users/1/orders
/api/users/1/profile
/api/products/1/reviews
/api/products/1/categories
```

These paths are examples of common API structures.

### Prepare a Nested Resource Wordlist

Create:

```text
wordlists/api-nested-resources.txt
```

Add:

```text
orders
profile
settings
permissions
activity
history
reviews
categories
```

### Fuzz Nested Resources

```bash
ffuf \
  -w wordlists/api-nested-resources.txt \
  -u http://127.0.0.1:8000/api/users/1/FUZZ \
  -mc all \
  -o results/lab29-nested-resources.json \
  -of json
```

### What Should You Investigate?

- Does the response differ from the unknown-route baseline?
- Does the endpoint return JSON?
- Does it expose a collection or an individual object?
- Does it return an application-level error?
- Is the response consistent across different candidates?

### Local Environment Limitation

The training server does not implement a comprehensive nested API structure.

Treat these requests as endpoint-discovery exercises rather than expected successful discoveries.

---

## 11. HTTP Method Discovery for APIs

API endpoints may behave differently depending on the HTTP method.

For example:

| Method | Typical API Use |
|---|---|
| GET | Retrieve a resource. |
| POST | Create or submit data. |
| PUT | Replace a resource. |
| PATCH | Partially update a resource. |
| DELETE | Delete a resource. |
| OPTIONS | Inspect communication options. |
| HEAD | Inspect response headers. |

### Prepare a Method Wordlist

Use the existing:

```text
wordlists/http-methods.txt
```

### Test a Known Endpoint

```bash
ffuf \
  -w wordlists/http-methods.txt:METHOD \
  -u http://127.0.0.1:8000/api/status \
  -X METHOD \
  -mc all \
  -o results/lab29-api-methods.json \
  -of json
```

### Inspect OPTIONS

```bash
curl -i -X OPTIONS http://127.0.0.1:8000/api/status
```

### Analyze the Results

Record:

- Status code for each method.
- Presence of an `Allow` header.
- Response body differences.
- Error behavior.
- Whether the method appears supported.

### Important

A method returning HTTP 200 does not necessarily mean the application performs the expected operation.

Do not test destructive methods against real resources without explicit authorization and a safe test plan.

---

## 12. JSON Response Analysis

Many APIs return JSON responses.

Understanding the response structure is important when determining whether an endpoint is meaningful.

### Example JSON Response

```json
{
  "id": 1,
  "username": "demo",
  "role": "user",
  "active": true
}
```

This is an illustrative example, not a guaranteed response from the local training application.

### Inspect Content-Type

```bash
curl -i http://127.0.0.1:8000/api/users
```

Look for:

```text
Content-Type: application/json
```

The exact value depends on the server.

### Save a Response Body

```bash
curl -s http://127.0.0.1:8000/api/users -o results/api-users-response.json
```

### Format JSON

```bash
python3 -m json.tool results/api-users-response.json
```

### What Should You Examine?

- Top-level object or array.
- Field names.
- Nested objects.
- Nested arrays.
- Error fields.
- Empty responses.
- Data types.
- Differences between endpoints.

### Important

A response with `Content-Type: application/json` is not automatically a valid business resource.

Inspect its content and context.

---

## 13. API Error Response Discovery

Error responses can reveal information about how an API handles requests.

Common HTTP status codes include:

| Status | General Meaning |
|---|---|
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 415 | Unsupported Media Type |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |

### Inspect an Unknown Endpoint

```bash
curl -i http://127.0.0.1:8000/api/unknown-resource
```

### Inspect a Known Endpoint

```bash
curl -i http://127.0.0.1:8000/api/status
```

Compare the responses.

### Error Analysis Questions

- Does the API return a consistent error structure?
- Does it reveal internal implementation details?
- Does it expose stack traces?
- Does it disclose filesystem paths?
- Does it return different status codes for different conditions?
- Does it include a useful error identifier?

### Responsible Handling

Do not deliberately trigger destructive operations or overload an API to produce errors.

Use normal, controlled requests within the authorized environment.

The local training application may not implement all of the error behaviors listed above.

---

## 14. API Authentication Headers

Some APIs require authentication headers.

A common example is a Bearer token:

```text
Authorization: Bearer TOKEN
```

Other applications may use API keys or session cookies.

### Construct a Synthetic Authorization Header

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/api/users \
  -H "Authorization: Bearer FUZZ" \
  -mc all \
  -o results/lab29-auth-headers.json \
  -of json
```

This exercise demonstrates how to place a fuzzing keyword inside an Authorization header.

### What Should You Observe?

- Status code.
- Response size.
- Error messages.
- Response body differences.
- Authentication-related headers.

### Important

Use only synthetic token values.

The local training server does not implement a complete Bearer token validation system.

Do not interpret a response difference as proof that a token is valid.

---

## 15. API Parameter Discovery

API endpoints may accept query parameters that change their behavior.

Common examples include:

```text
/api/users?page=1
/api/users?limit=10
/api/products?category=books
/api/search?query=test
```

### Discover Query Parameter Names

Use the existing parameter wordlist.

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u "http://127.0.0.1:8000/api/search?FUZZ=test" \
  -mc all \
  -o results/lab29-api-parameters.json \
  -of json
```

### Discover Parameter Values

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u "http://127.0.0.1:8000/api/search?query=FUZZ" \
  -mc all \
  -o results/lab29-api-parameter-values.json \
  -of json
```

### Test Multiple Parameters

```bash
ffuf \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -u "http://127.0.0.1:8000/api/search?category=CATEGORY&page=PAGE" \
  -mode clusterbomb \
  -mc all \
  -o results/lab29-api-multiple-parameters.json \
  -of json
```

### Analyze the Results

Compare:

- Response status.
- Response size.
- JSON fields.
- Error messages.
- Reflected input.
- Response consistency.

### Important

The local `/api/search` route has limited parameter handling.

This lab demonstrates API parameter fuzzing and response comparison, not comprehensive API validation.

---

## 16. Advanced Response Filtering

API enumeration can generate many repetitive responses.

Use matchers and filters to focus on relevant results.

### Match All Responses

```bash
-mc all
```

### Exclude Not Found Responses

```bash
-fc 404
```

### Exclude a Known Response Size

```bash
-fs SIZE
```

Replace `SIZE` with a value measured from your baseline.

### Exclude a Known Response Pattern

```bash
-fr "error"
```

### Match a Specific Pattern

```bash
-mr "success"
```

### Example API Scan

```bash
ffuf \
  -w wordlists/api-endpoints-expanded.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -mc all \
  -fc 404 \
  -o results/lab29-api-filtered.json \
  -of json
```

### Important

Do not blindly filter all error responses.

Some APIs intentionally return useful information in error responses.

Compare the baseline first, then choose filters that preserve meaningful differences.

---

## 17. Automatic Calibration

Automatic calibration can help identify common response patterns.

### Run API Enumeration with Calibration

```bash
ffuf \
  -w wordlists/api-endpoints-expanded.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -ac \
  -o results/lab29-api-calibrated.json \
  -of json
```

### Compare with an Uncalibrated Scan

```bash
ffuf \
  -w wordlists/api-endpoints-expanded.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -mc all \
  -o results/lab29-api-uncalibrated.json \
  -of json
```

### Compare the Results

Observe:

- Which responses were excluded?
- Did response sizes influence filtering?
- Did calibration reduce repetitive results?
- Are any potentially interesting responses missing?

Calibration is a noise-reduction technique, not a validity check.

Always verify interesting results manually.

---

## 18. Saving and Organizing API Discovery Results

Preserve results from each stage of the assessment.

Recommended structure:

```text
results/
├── lab29-api-basic.json
├── lab29-api-prefixes.json
├── lab29-api-versions.json
├── lab29-api-collections.json
├── lab29-user-resources.json
├── lab29-nested-resources.json
├── lab29-api-methods.json
├── lab29-auth-headers.json
├── lab29-api-parameters.json
├── lab29-api-parameter-values.json
├── lab29-api-filtered.json
├── lab29-api-calibrated.json
└── lab29-api-uncalibrated.json
```

### Inspect JSON Results

```bash
python3 -m json.tool results/lab29-api-basic.json
```

### Store Matched Responses

FFUF also supports saving matched response bodies using `-od`.

Example:

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -mc all \
  -od results/lab29-response-bodies \
  -o results/lab29-api-with-bodies.json \
  -of json
```

This can help preserve response content for later inspection.

### What Should You Document?

For every interesting endpoint, record:

| Field | Description |
|---|---|
| Endpoint | Discovered API path. |
| Method | HTTP method used. |
| Status | HTTP response status. |
| Content-Type | Response content type. |
| Size | Response size. |
| Response structure | JSON object, array, text, or other. |
| Observation | What makes the response interesting? |
| Verification | How was the result manually checked? |

---

## 19. Practical Exercises

Complete the exercises using the local training application.

### Exercise 1 — Inspect Existing API Routes

Inspect:

```bash
curl -i http://127.0.0.1:8000/api/status
```

```bash
curl -i http://127.0.0.1:8000/api/users
```

```bash
curl -i http://127.0.0.1:8000/api/products
```

Tasks:

- Record status codes.
- Record Content-Type values.
- Inspect response bodies.
- Identify JSON structures.
- Compare the endpoints.

### Exercise 2 — Establish an API Baseline

Inspect:

```bash
curl -i http://127.0.0.1:8000/api/unknown-resource
```

Tasks:

- Record the unknown-route response.
- Compare it with `/api/status`.
- Compare response sizes.
- Explain why baseline comparison matters.

### Exercise 3 — Basic Endpoint Discovery

Run:

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -mc all \
  -o results/lab29-basic.json \
  -of json
```

Tasks:

- Record discovered candidates.
- Identify responses that differ from the baseline.
- Verify interesting endpoints using `curl`.
- Document false positives.

### Exercise 4 — Expand the API Wordlist

Create:

```text
wordlists/api-endpoints-expanded.txt
```

Add at least 15 candidate resource names.

Tasks:

- Organize the names logically.
- Remove duplicates.
- Explain why targeted wordlists are useful.
- Run another API discovery scan.

### Exercise 5 — Discover API Prefixes

Create:

```text
wordlists/api-prefixes.txt
```

Add:

```text
api
api/v1
api/v2
rest
services
backend
```

Run:

```bash
ffuf \
  -w wordlists/api-prefixes.txt:PREFIX \
  -w wordlists/api-endpoints.txt:ENDPOINT \
  -u http://127.0.0.1:8000/PREFIX/ENDPOINT \
  -mode clusterbomb \
  -mc all \
  -o results/lab29-prefixes.json \
  -of json
```

Tasks:

- Calculate the expected request count.
- Compare candidate prefixes.
- Record interesting response differences.
- Explain why a response difference does not prove a valid API.

### Exercise 6 — Test API Version Patterns

Create:

```text
wordlists/api-versions.txt
```

Run:

```bash
ffuf \
  -w wordlists/api-versions.txt \
  -u http://127.0.0.1:8000/api/FUZZ/users \
  -mc all \
  -o results/lab29-versions.json \
  -of json
```

Tasks:

- Record tested versions.
- Compare responses.
- Explain common API versioning patterns.
- Identify the limitations of this local exercise.

### Exercise 7 — Discover Individual Resources

Create:

```text
wordlists/resource-ids.txt
```

Run:

```bash
ffuf \
  -w wordlists/resource-ids.txt:ID \
  -u http://127.0.0.1:8000/api/users/ID \
  -mc all \
  -o results/lab29-resource-ids.json \
  -of json
```

Tasks:

- Compare candidate identifiers.
- Record response differences.
- Compare individual resource paths with the collection endpoint.
- Explain why this exercise does not establish an authorization vulnerability.

### Exercise 8 — Discover Nested Resources

Create:

```text
wordlists/api-nested-resources.txt
```

Run:

```bash
ffuf \
  -w wordlists/api-nested-resources.txt \
  -u http://127.0.0.1:8000/api/users/1/FUZZ \
  -mc all \
  -o results/lab29-nested.json \
  -of json
```

Tasks:

- Record candidate paths.
- Compare them with the unknown-route baseline.
- Explain the purpose of nested API resources.
- Document the local server's limitations.

### Exercise 9 — Test HTTP Methods

Run:

```bash
ffuf \
  -w wordlists/http-methods.txt:METHOD \
  -u http://127.0.0.1:8000/api/status \
  -X METHOD \
  -mc all \
  -o results/lab29-methods.json \
  -of json
```

Tasks:

- Record the response for each method.
- Inspect any `Allow` header.
- Compare GET, HEAD, POST, and OPTIONS.
- Explain why method support requires manual verification.

### Exercise 10 — Examine API Parameters

Run:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u "http://127.0.0.1:8000/api/search?FUZZ=test" \
  -mc all \
  -o results/lab29-parameters.json \
  -of json
```

Tasks:

- Record tested parameter names.
- Compare response behavior.
- Identify potentially relevant differences.
- Explain the limitations of the local API implementation.

### Exercise 11 — Compare Calibration

Run one scan with calibration and one without it.

Tasks:

- Compare the two JSON files.
- Identify differences in reported results.
- Explain how calibration can reduce noise.
- Verify interesting responses manually.

### Exercise 12 — Build an API Discovery Report

Create:

```text
results/lab29-api-discovery-report.md
```

Include:

- Assessment scope.
- API baseline.
- Known API routes.
- Discovered endpoint candidates.
- API prefix observations.
- Versioning observations.
- Collection and resource observations.
- Nested resource observations.
- HTTP method observations.
- Parameter observations.
- Response analysis.
- False-positive considerations.
- Manual verification.
- Environment limitations.
- Final conclusions.

Clearly separate confirmed observations from unverified candidates.

---

## 20. Knowledge Check

Answer these questions before continuing.

**Q1.** What is an API endpoint?

**Q2.** What is the difference between an API prefix and a resource path?

**Q3.** Why should you establish a baseline before API enumeration?

**Q4.** What is API versioning?

**Q5.** What is the difference between a collection endpoint and an individual resource endpoint?

**Q6.** How can FFUF discover API endpoint candidates?

**Q7.** Why might an API return HTTP 200 for an invalid endpoint?

**Q8.** What does the Content-Type header tell you?

**Q9.** Why should JSON response bodies be inspected?

**Q10.** What is the purpose of an `Allow` response header?

**Q11.** How can multiple wordlists be used for API discovery?

**Q12.** What is the difference between API endpoint discovery and API vulnerability testing?

**Q13.** Why should synthetic authentication values be used in this lab?

**Q14.** How can automatic calibration help API enumeration?

**Q15.** Why is manual verification necessary?

**Q16.** Does discovering `/api/users/1` prove that the endpoint is accessible without authorization?

**Q17.** Why should scan results be preserved in JSON format?

**Q18.** What information should an API discovery report contain?

---

## 21. Completion Checklist

### API Fundamentals

- [ ] Understand API endpoint structures.
- [ ] Identify common API prefixes.
- [ ] Understand API versioning.
- [ ] Understand collection and individual resource paths.

### Discovery

- [ ] Inspected known API routes.
- [ ] Established an API baseline.
- [ ] Prepared an API-specific wordlist.
- [ ] Performed basic endpoint discovery.
- [ ] Tested multiple API prefixes.
- [ ] Tested API version patterns.
- [ ] Examined collection endpoints.
- [ ] Examined individual resource paths.
- [ ] Tested nested resource patterns.

### Request Analysis

- [ ] Examined HTTP methods.
- [ ] Inspected JSON responses.
- [ ] Examined error responses.
- [ ] Constructed synthetic authorization headers.
- [ ] Tested query parameter discovery.
- [ ] Used matchers and filters.
- [ ] Compared calibrated and uncalibrated results.

### Reporting

- [ ] Saved JSON scan results.
- [ ] Preserved interesting response bodies.
- [ ] Verified endpoint candidates manually.
- [ ] Documented false-positive considerations.
- [ ] Recorded environment limitations.
- [ ] Created an API discovery report.
- [ ] Completed the knowledge check.

---

## 22. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 06 | Directory Enumeration | General path discovery. |
| Lab 07 | File Enumeration | Resource and file discovery. |
| Lab 10 | GET Parameter Discovery | Query parameter enumeration. |
| Lab 11 | POST Parameter Discovery | Request body testing. |
| Lab 12 | Header Fuzzing | API header assessment. |
| Lab 13 | Cookie Fuzzing | Cookie-related requests. |
| Lab 15 | JSON Request Fuzzing | JSON request construction. |
| Lab 16 | HTTP Method Fuzzing | Method discovery. |
| Lab 17 | Authentication Fuzzing | Authentication-related requests. |
| Lab 18 | Multiple Wordlist Fuzzing | Multiple input sources. |
| Lab 22 | Advanced Matching and Filtering | Response analysis. |
| Lab 23 | Autocalibration | Baseline noise reduction. |
| Lab 27 | Raw HTTP Request Fuzzing | Complete API request templates. |
| Lab 28 | Web Application Assessment | Combined assessment workflow. |

---

## 23. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP API Security Project](https://owasp.org/www-project-api-security/)
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 29 — API Endpoint Discovery<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>