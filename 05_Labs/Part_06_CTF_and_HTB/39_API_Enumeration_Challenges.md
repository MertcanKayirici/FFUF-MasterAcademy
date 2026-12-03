# Lab 39 — API Enumeration Challenges

## 1. Lab Overview

Web APIs are common components of modern web applications. They expose application functionality through HTTP endpoints and often return structured data such as JSON.

In CTF environments, API endpoints may reveal application functionality, user information, resource identifiers, authentication requirements, or other useful clues.

Some endpoints are directly visible in application code or browser requests, while others must be discovered through systematic enumeration.

In this lab, you will learn how to discover API endpoints with FFUF, analyze API responses, test HTTP methods, and investigate parameter candidates.

### Learning Objectives

- Understand API enumeration in CTF environments.
- Identify API endpoint patterns.
- Discover API resources and version prefixes.
- Enumerate HTTP methods.
- Analyze JSON responses and error messages.
- Discover parameter candidates.
- Identify authentication-related API behavior.
- Reduce false positives.
- Verify API findings manually.
- Produce an API enumeration report.

**Target:** An authorized CTF API or the local training server.

**Authorization:** Only test API endpoints within the scope of your assigned challenge.

---

## 2. Understanding API Enumeration

An API exposes application functionality through endpoints.

For example:

```text
/api/status
/api/users
/api/products
/api/orders
/api/v1/users
/api/v2/products
```

Each endpoint may represent a different resource or operation.

### Common API Patterns

| Pattern | Example | Purpose |
|---|---|---|
| API prefix | `/api` | API entry point |
| Version prefix | `/api/v1` | API version |
| Collection | `/api/users` | User collection |
| Resource identifier | `/api/users/10` | Specific user |
| Nested resource | `/api/users/10/orders` | Related resource |
| Action endpoint | `/api/auth/login` | Application operation |

These are common conventions, not mandatory API structures.

### Enumeration Workflow

```text
       Initial Reconnaissance
                |
                v
       Identify API Prefixes
                |
                v
       Discover API Endpoints
                |
                v
       Identify Resources
                |
                v
       Test HTTP Methods
                |
                v
       Analyze Parameters
                |
                v
       Inspect JSON Responses
                |
                v
       Manual Verification
                |
                v
         Final Report
```

---

## 3. Prepare the Workspace

Create a dedicated results directory:

```bash
mkdir -p results/lab39/{reconnaissance,endpoints,methods,parameters,verification}
```

Use the existing wordlists from previous labs:

```text
wordlists/
├── api-endpoints.txt
├── api-endpoints-expanded.txt
├── api-prefixes.txt
├── api-versions.txt
├── api-nested-resources.txt
├── resource-ids.txt
├── parameters.txt
├── http-methods.txt
└── categories.txt
```

These wordlists were developed in earlier academy labs.

---

## 4. Stage 1 — Initial API Reconnaissance

Start by inspecting the application.

For local practice:

```bash
curl -i http://127.0.0.1:8000/
```

Check whether the application exposes API references through:

- HTML source code.
- JavaScript files.
- Browser developer tools.
- Network requests.
- Documentation links.
- `robots.txt`.
- `sitemap.xml`.

Inspect the known API status endpoint:

```bash
curl -i http://127.0.0.1:8000/api/status
```

If the endpoint returns JSON, inspect its structure.

Example:

```json
{
  "status": "ok",
  "service": "example-api"
}
```

This is an illustrative response. Actual output depends on the target.

### Record Initial Observations

Save:

```text
results/lab39/reconnaissance/initial-observations.md
```

Record:

- API base path.
- Known endpoints.
- Response content types.
- Authentication requirements.
- Visible API versions.
- Interesting application behavior.

---

## 5. Stage 2 — Discover API Prefixes

APIs commonly use prefixes such as:

```text
/api
/api/v1
/api/v2
/rest
/services
```

Use the existing prefix wordlist:

```bash
ffuf \
  -w wordlists/api-prefixes.txt \
  -u http://127.0.0.1:8000/FUZZ/ \
  -mc all \
  -o results/lab39/endpoints/api-prefixes.json \
  -of json
```

### Analyze the Results

Look for:

- Different response codes.
- JSON content types.
- Redirect behavior.
- Distinct response sizes.
- API-specific error messages.

A response from `/api/` may help identify the API base path, but a successful response does not guarantee that it is a functional API endpoint.

---

## 6. Stage 3 — API Version Discovery

Some applications maintain multiple API versions.

Examples:

```text
/api/v1/
/api/v2/
/api/v3/
```

Use the version wordlist:

```bash
ffuf \
  -w wordlists/api-versions.txt \
  -u http://127.0.0.1:8000/api/FUZZ/ \
  -mc all \
  -o results/lab39/endpoints/api-versions.json \
  -of json
```

### Why Test API Versions?

Different versions may expose:

- Different resources.
- Different response formats.
- Deprecated endpoints.
- Different authentication requirements.
- Different application behavior.

Do not assume that a version exists simply because the server returns HTTP 200.

Compare its response with an invalid version.

---

## 7. Stage 4 — API Endpoint Discovery

After identifying a likely API prefix, enumerate endpoints.

Use:

```bash
ffuf \
  -w wordlists/api-endpoints-expanded.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -mc all \
  -o results/lab39/endpoints/api-endpoints.json \
  -of json
```

Example endpoint candidates:

```text
/api/users
/api/products
/api/orders
/api/status
/api/health
/api/settings
/api/reports
```

### Verify Interesting Candidates

```bash
curl -i http://127.0.0.1:8000/api/users
```

```bash
curl -i http://127.0.0.1:8000/api/products
```

Inspect:

- HTTP status.
- Content type.
- Response body.
- JSON structure.
- Error messages.
- Redirect behavior.

A route that returns an HTML error page should not automatically be classified as a working JSON API endpoint.

---

## 8. Stage 5 — Resource and Nested Endpoint Discovery

APIs frequently organize resources into collections and nested paths.

For example:

```text
/api/users
/api/users/10
/api/users/10/orders
/api/products
/api/products/10
```

### Resource Identifier Fuzzing

Use the existing resource ID wordlist:

```bash
ffuf \
  -w wordlists/resource-ids.txt \
  -u http://127.0.0.1:8000/api/users/FUZZ \
  -mc all \
  -o results/lab39/endpoints/user-resources.json \
  -of json
```

### Nested Resource Discovery

Use:

```bash
ffuf \
  -w wordlists/api-nested-resources.txt \
  -u http://127.0.0.1:8000/api/users/10/FUZZ \
  -mc all \
  -o results/lab39/endpoints/nested-resources.json \
  -of json
```

Possible nested resource names:

```text
orders
profile
settings
activity
permissions
```

### Important

A response difference may indicate that a route exists, but it does not prove that the resource identifier is valid or that the requester is authorized to access it.

When testing resource identifiers, distinguish:

- Existing resources.
- Missing resources.
- Authentication errors.
- Authorization errors.
- Generic fallback responses.

Do not attempt to access other users' private information outside the challenge's explicit scope.

---

## 9. Stage 6 — HTTP Method Enumeration

An API may support different HTTP methods for the same endpoint.

Common methods:

| Method | Typical Purpose |
|---|---|
| GET | Retrieve a resource |
| POST | Submit or create data |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |
| OPTIONS | Discover communication options |
| HEAD | Retrieve response headers |

Use the existing method wordlist:

```bash
ffuf \
  -w wordlists/http-methods.txt \
  -X FUZZ \
  -u http://127.0.0.1:8000/api/users \
  -mc all \
  -o results/lab39/methods/http-methods.json \
  -of json
```

### Analyze the Results

Compare:

- Status codes.
- Response headers.
- Response body.
- `Allow` header.
- Error messages.

A `405 Method Not Allowed` response may include an `Allow` header describing supported methods.

### Manual Verification

```bash
curl -i -X OPTIONS http://127.0.0.1:8000/api/users
```

```bash
curl -i -X HEAD http://127.0.0.1:8000/api/users
```

Use state-changing methods only when explicitly authorized and when the challenge environment is designed for such testing.

Do not issue destructive requests against real application data.

---

## 10. Stage 7 — API Parameter Discovery

API endpoints often accept parameters that influence their responses.

Examples:

```text
/api/users?page=1
/api/products?category=electronics
/api/products?sort=price
/api/search?query=phone
```

Use the existing parameter wordlist:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u "http://127.0.0.1:8000/api/search?FUZZ=test" \
  -mc all \
  -o results/lab39/parameters/api-parameters.json \
  -of json
```

### Test Known Parameter Names

For a specific endpoint:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u "http://127.0.0.1:8000/api/products?category=FUZZ" \
  -mc all \
  -o results/lab39/parameters/category-values.json \
  -of json
```

### Analyze Parameter Behavior

Look for:

- Response changes.
- Different result counts.
- Validation messages.
- JSON structure changes.
- Error responses.
- Reflected parameter values.

A response change does not necessarily indicate a vulnerability.

The goal is to understand how the API processes input.

---

## 11. Stage 8 — JSON Response Analysis

JSON is a common API response format.

Example:

```json
{
  "id": 10,
  "name": "Example User",
  "role": "user",
  "active": true
}
```

Use curl to inspect a response:

```bash
curl -s http://127.0.0.1:8000/api/users
```

Format JSON output:

```bash
curl -s http://127.0.0.1:8000/api/users | python3 -m json.tool
```

### Important JSON Properties

| Property | Example | Meaning |
|---|---|---|
| String | `"name": "Alex"` | Text value |
| Number | `"id": 10` | Numeric value |
| Boolean | `"active": true` | True or false |
| Array | `"roles": []` | Collection of values |
| Object | `"profile": {}` | Nested structure |
| Null | `"email": null` | Missing or empty value |

### What to Investigate

- Does the endpoint return a JSON object or array?
- Are fields consistent across responses?
- Does an error response reveal useful information?
- Are identifiers exposed?
- Does the API return more information than expected?

Never assume that a field is sensitive or vulnerable without understanding the application's intended behavior and authorization model.

---

## 12. Stage 9 — Authentication-Related API Discovery

Some APIs expose authentication-related endpoints.

Common candidates include:

```text
/api/auth
/api/auth/login
/api/auth/logout
/api/auth/refresh
/api/token
/api/session
```

You can test candidate paths using the existing endpoint wordlist or create a dedicated list.

Example:

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u http://127.0.0.1:8000/api/auth/FUZZ \
  -mc all \
  -o results/lab39/endpoints/auth-endpoints.json \
  -of json
```

### Analyze Authentication Behavior

Look for:

- 401 Unauthorized responses.
- 403 Forbidden responses.
- Authentication-related error messages.
- Token-related response fields.
- Redirects to login pages.
- Required headers.

A 401 or 403 response may indicate that an endpoint exists but requires additional authorization.

Do not perform credential stuffing, brute-force attacks, or unauthorized token manipulation.

---

## 13. Stage 10 — Error Response Analysis

API errors can provide useful information about application behavior.

Common responses:

| Status | Possible Meaning |
|---|---|
| 400 | Invalid request |
| 401 | Authentication required |
| 403 | Access denied |
| 404 | Endpoint or resource not found |
| 405 | HTTP method not supported |
| 415 | Unsupported media type |
| 422 | Validation error |
| 429 | Rate limit exceeded |
| 500 | Internal server error |

Compare error responses with successful responses.

For example:

```bash
curl -i http://127.0.0.1:8000/api/unknown-resource
```

A useful error message may reveal:

- Expected input format.
- Required parameters.
- Supported methods.
- Authentication requirements.
- Resource naming conventions.

Do not intentionally overload the application to trigger errors.

---

## 14. Stage 11 — Filtering and False Positive Reduction

API enumeration can produce false positives when the application returns generic responses.

Use automatic calibration:

```bash
ffuf \
  -w wordlists/api-endpoints-expanded.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -mc all \
  -ac \
  -o results/lab39/endpoints/calibrated.json \
  -of json
```

You can also filter a known response size:

```bash
ffuf \
  -w wordlists/api-endpoints-expanded.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -mc all \
  -fs 1234 \
  -o results/lab39/endpoints/filtered.json \
  -of json
```

Replace `1234` with a value observed from your own baseline.

### Verification Principles

- Compare known and unknown endpoints.
- Inspect response content types.
- Compare JSON structures.
- Review redirects.
- Verify candidates manually.
- Avoid relying on a single response property.

---

## 15. Stage 12 — Controlled API Enumeration

Use conservative request settings:

```bash
ffuf \
  -w wordlists/api-endpoints-expanded.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -mc all \
  -rate 10 \
  -t 5 \
  -maxtime 120 \
  -o results/lab39/endpoints/controlled-scan.json \
  -of json
```

Monitor:

- Request volume.
- Response times.
- HTTP 429 responses.
- Server stability.
- Unexpected errors.

Stop scanning if the target becomes unstable or the challenge's permitted request limits are reached.

---

## 16. Stage 13 — Evidence Collection

Keep each discovery stage separate.

Recommended structure:

```text
results/lab39/
├── reconnaissance/
│   └── initial-observations.md
├── endpoints/
│   ├── api-prefixes.json
│   ├── api-versions.json
│   ├── api-endpoints.json
│   ├── user-resources.json
│   ├── nested-resources.json
│   ├── auth-endpoints.json
│   └── calibrated.json
├── methods/
│   └── http-methods.json
├── parameters/
│   ├── api-parameters.json
│   └── category-values.json
└── verification/
    └── findings.md
```

Review a result:

```bash
python3 -m json.tool results/lab39/endpoints/api-endpoints.json
```

Create `findings.md`:

```markdown
# Lab 39 — API Enumeration Findings

## Target

## API Prefixes

## API Versions

## Discovered Endpoints

## Resource Candidates

## Supported HTTP Methods

## Parameter Findings

## JSON Response Analysis

## Authentication Behavior

## False Positives

## Manual Verification

## Limitations

## Conclusion
```

Record the exact request and response behavior for each important finding.

Avoid copying tokens, passwords, or sensitive personal information into reports.

---

## 17. Practical Exercises

### Exercise 1 — API Reconnaissance

- Inspect the target.
- Identify known API paths.
- Review available documentation and application requests.
- Record response content types.

### Exercise 2 — Prefix and Version Discovery

- Enumerate API prefixes.
- Test API version candidates.
- Compare responses with invalid paths.
- Record meaningful differences.

### Exercise 3 — Endpoint Discovery

- Use the expanded API wordlist.
- Identify endpoint candidates.
- Verify responses manually.
- Save JSON output.

### Exercise 4 — Resource Enumeration

- Test resource identifiers.
- Test nested resource candidates.
- Compare existing and missing resource behavior.
- Record authorization-related responses.

### Exercise 5 — HTTP Method Analysis

- Fuzz HTTP methods.
- Inspect the `Allow` header.
- Compare method-specific responses.
- Avoid destructive operations.

### Exercise 6 — Parameter Discovery

- Test parameter names.
- Test selected parameter values.
- Compare JSON responses.
- Identify validation behavior.

### Exercise 7 — Error Analysis

- Request invalid endpoints.
- Inspect error responses.
- Identify useful API behavior clues.
- Distinguish generic errors from meaningful responses.

### Exercise 8 — Final Report

Create:

```text
results/lab39/report.md
```

Include API prefixes, endpoints, methods, parameters, response analysis, verified findings, and limitations.

---

## 18. Knowledge Check

1. What is an API endpoint?
2. Why do APIs use version prefixes?
3. What is the difference between a collection and a resource identifier?
4. Why should API prefixes be identified before endpoint enumeration?
5. How can FFUF discover API endpoints?
6. What does a 405 response indicate?
7. What information can the `Allow` header provide?
8. Why should JSON responses be inspected manually?
9. What is the difference between authentication and authorization?
10. What might a 401 response indicate?
11. Why should resource identifiers be tested carefully?
12. How can error messages help API enumeration?
13. Why can a generic API error create false positives?
14. Why should destructive HTTP methods be avoided without explicit authorization?
15. What evidence should be included in an API enumeration report?

---

## 19. Completion Checklist

- [ ] Performed initial API reconnaissance.
- [ ] Identified API prefix candidates.
- [ ] Tested API version candidates.
- [ ] Discovered endpoint candidates.
- [ ] Tested resource identifiers.
- [ ] Investigated nested resource candidates.
- [ ] Enumerated HTTP methods.
- [ ] Inspected the `Allow` header.
- [ ] Tested parameter candidates.
- [ ] Analyzed JSON responses.
- [ ] Investigated authentication-related behavior.
- [ ] Analyzed API error responses.
- [ ] Applied calibration and filtering.
- [ ] Verified interesting endpoints manually.
- [ ] Saved JSON evidence.
- [ ] Created a findings report.

---

## 20. Local Environment Limitations

The local training server provides a predefined set of API routes, including:

```text
/api/status
/api/users
/api/products
/api/search
```

It does not implement a complete production API.

The environment does not provide:

- Arbitrary API version routing.
- General-purpose nested resource handling.
- A complete authentication and authorization system.
- Comprehensive parameter validation.
- General-purpose JSON request-body processing.
- Realistic resource ownership and access control.

Some exercises therefore demonstrate FFUF request construction and response analysis rather than complete API behavior.

A candidate endpoint returning HTTP 200 is not automatically a confirmed API resource.

---

## 21. Related Labs

| Lab | Topic |
|---|---|
| Lab 10 | GET Parameter Discovery |
| Lab 11 | POST Parameter Discovery |
| Lab 15 | JSON Request Fuzzing |
| Lab 16 | HTTP Method Fuzzing |
| Lab 29 | API Endpoint Discovery |
| Lab 33 | Advanced Parameter Assessment |
| Lab 36 | Basic Web Enumeration |

---

## 22. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [OWASP API Security Project](https://owasp.org/www-project-api-security/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 39 — API Enumeration Challenges<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>