# 47 - JSON API Fuzzing

> **FFUF Master Academy — Part 05: Practical Labs**

## 1. Introduction

Modern web applications frequently communicate through APIs that exchange data in JSON format.

JSON (JavaScript Object Notation) is a lightweight data-interchange format commonly used to represent structured information.

API fuzzing uses FFUF to test different input values in API requests and observe how the application responds.

In this lesson, you will learn how to:

- Understand JSON request and response structures.
- Identify API endpoints suitable for testing.
- Place `FUZZ` inside JSON request bodies.
- Test string, numeric, and boolean values.
- Fuzz multiple JSON fields.
- Understand nested JSON structures.
- Analyze API responses and identify meaningful differences.
- Save and document your results.

All exercises use the local academy environment:

```text
http://127.0.0.1:8000
```

Only perform these tests against systems you own or have explicit authorization to assess.

## 2. Understanding JSON

JSON represents structured data using key-value pairs.

Example:

```json
{
  "username": "admin",
  "role": "user",
  "active": true,
  "id": 10
}
```

JSON supports several data types:

| Type | Example |
|---|---|
| String | `"admin"` |
| Number | `10` |
| Boolean | `true` |
| Null | `null` |
| Object | `{"id": 10}` |
| Array | `["user", "admin"]` |

Understanding these types is important when fuzzing JSON request bodies.

A string value must be enclosed in quotation marks, while numbers and booleans are not.

## 3. Understanding JSON APIs

An API endpoint is a URL through which an application exposes a particular operation or resource.

Examples from the academy lab:

```text
/api/status
/api/users
/api/products
/api/search
```

An API request may contain:

- An HTTP method.
- A URL.
- Request headers.
- A JSON request body.
- Authentication information.

Example:

```http
POST /api/users HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json

{
  "username": "test",
  "role": "user"
}
```

The server processes the request according to its implementation.

Not every API endpoint accepts a request body. Some endpoints only respond to particular HTTP methods.

## 4. Preparing the Lab

Start the local server:

```bash
python targets/lab_server.py
```

Verify that it is available:

```bash
curl -i http://127.0.0.1:8000/api/status
```

Inspect another endpoint:

```bash
curl -i http://127.0.0.1:8000/api/users
```

The sample server provides several API-style routes, including status, users, and products.

It does not implement a complete production API with validation, authentication, or database-backed JSON operations.

The exercises therefore focus on FFUF request construction and input substitution.

## 5. Understanding JSON Body Fuzzing

Consider the following request body:

```json
{
  "username": "FUZZ",
  "role": "user"
}
```

FFUF replaces `FUZZ` with each candidate from a wordlist.

For example:

```json
{
  "username": "guest",
  "role": "user"
}
```

```json
{
  "username": "admin",
  "role": "user"
}
```

```json
{
  "username": "operator",
  "role": "user"
}
```

Only the username changes.

This makes it possible to test one input variable while keeping the rest of the request constant.

## 6. Creating JSON Wordlists

Create:

```text
wordlists/json-usernames.txt
```

Example contents:

```text
guest
user
admin
operator
anonymous
test
```

Create another file:

```text
wordlists/json-roles.txt
```

Example contents:

```text
user
admin
editor
viewer
guest
```

You can also create a numeric wordlist:

```text
wordlists/json-ids.txt
```

Example contents:

```text
1
2
5
10
25
50
```

Keep each wordlist focused on one input type and testing objective.

## 7. Fuzzing a JSON String Field

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/users \
  -w wordlists/json-usernames.txt \
  -H "Content-Type: application/json" \
  -d '{"username":"FUZZ","role":"user"}'
```

The `FUZZ` keyword is located inside the JSON string value.

FFUF generates a different username for each request.

Observe:

- HTTP status codes.
- Response sizes.
- Word counts.
- Line counts.
- Response body differences.

The sample `/api/users` route does not implement this JSON processing behavior.

Do not interpret the response as evidence that a username was created or accepted.

## 8. Fuzzing Numeric JSON Fields

Numeric fields should be represented as numbers rather than strings when the API expects numeric input.

Example:

```json
{
  "id": 10,
  "limit": 20
}
```

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/users \
  -w wordlists/json-ids.txt \
  -H "Content-Type: application/json" \
  -d '{"id":FUZZ,"limit":20}'
```

FFUF inserts each candidate directly into the numeric position.

For example:

```json
{"id":1,"limit":20}
```

```json
{"id":10,"limit":20}
```

This is different from:

```json
{"id":"10","limit":20}
```

The second example represents `id` as a string.

The expected data type depends on the API's schema.

## 9. Fuzzing Boolean Fields

JSON supports two boolean values:

```text
true
false
```

Create:

```text
wordlists/boolean-values.txt
```

Contents:

```text
true
false
```

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/users \
  -w wordlists/boolean-values.txt \
  -H "Content-Type: application/json" \
  -d '{"username":"test","active":FUZZ}'
```

The resulting request bodies contain:

```json
{"username":"test","active":true}
```

And:

```json
{"username":"test","active":false}
```

This exercise demonstrates how FFUF can test boolean input positions.

## 10. Fuzzing Multiple JSON Fields

You can place multiple fuzzing positions inside one JSON body.

Example:

```json
{
  "username": "USER",
  "role": "ROLE"
}
```

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/users \
  -w wordlists/json-usernames.txt:USER \
  -w wordlists/json-roles.txt:ROLE \
  -H "Content-Type: application/json" \
  -d '{"username":"USER","role":"ROLE"}' \
  -mode clusterbomb
```

Clusterbomb tests every combination.

If the first wordlist contains 6 values and the second contains 5:

\[
N = 6 \times 5 = 30
\]

This produces 30 combinations.

Use a smaller dataset when experimenting with multiple JSON fields.

## 11. Understanding Pitchfork for JSON Inputs

Pitchfork pairs values from multiple wordlists by position.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/users \
  -w wordlists/json-usernames.txt:USER \
  -w wordlists/json-roles.txt:ROLE \
  -H "Content-Type: application/json" \
  -d '{"username":"USER","role":"ROLE"}' \
  -mode pitchfork
```

Conceptual pairing:

| Position | Username | Role |
|---:|---|---|
| 1 | guest | user |
| 2 | user | admin |
| 3 | admin | editor |
| 4 | operator | viewer |
| 5 | anonymous | guest |

The total number of requests is determined by the longest wordlist. Shorter lists cycle through their entries.

Use Pitchfork when input values are intended to correspond by position.

## 12. Understanding Nested JSON

JSON objects can contain other objects.

Example:

```json
{
  "user": {
    "username": "admin",
    "profile": {
      "role": "user",
      "active": true
    }
  }
}
```

FFUF can replace a value at a nested position.

For example:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/users \
  -w wordlists/json-roles.txt \
  -H "Content-Type: application/json" \
  -d '{"user":{"username":"test","profile":{"role":"FUZZ","active":true}}}'
```

The fuzzing position is nested inside the `user.profile` object.

This does not require a special nested JSON option. The keyword is simply placed at the desired location in the request body.

## 13. Fuzzing JSON Arrays

JSON arrays contain ordered collections of values.

Example:

```json
{
  "roles": ["user", "editor"],
  "active": true
}
```

You can fuzz an array element:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/users \
  -w wordlists/json-roles.txt \
  -H "Content-Type: application/json" \
  -d '{"roles":["FUZZ","editor"],"active":true}'
```

FFUF replaces the first array element.

The array structure remains unchanged.

## 14. Comparing API Responses

Establish a baseline request:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"username":"test","role":"user"}' \
  http://127.0.0.1:8000/api/users
```

Then send a request with different values:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","role":"editor"}' \
  http://127.0.0.1:8000/api/users
```

Compare:

- HTTP status.
- Response body.
- Response size.
- Content-Type.
- Error messages.
- Redirect behavior.

The sample server does not implement this POST-based JSON processing workflow.

A method error or identical response is therefore possible.

This exercise is about understanding how JSON requests are constructed, not confirming API functionality.

## 15. Matchers and Filters

You can use FFUF matchers to select specific responses.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/users \
  -w wordlists/json-usernames.txt \
  -H "Content-Type: application/json" \
  -d '{"username":"FUZZ","role":"user"}' \
  -mc 200
```

Exclude HTTP 404 responses:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/users \
  -w wordlists/json-usernames.txt \
  -H "Content-Type: application/json" \
  -d '{"username":"FUZZ","role":"user"}' \
  -fc 404
```

You can also use response size, word count, and line count conditions.

Remember:

- Matchers select responses.
- Filters exclude responses.
- A selected response does not prove that the API accepted or processed the JSON data.

## 16. Saving JSON API Fuzzing Results

Save the scan output:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/users \
  -w wordlists/json-usernames.txt \
  -H "Content-Type: application/json" \
  -d '{"username":"FUZZ","role":"user"}' \
  -o results/json-api-fuzzing.json \
  -of json
```

Inspect the output:

```bash
python -m json.tool results/json-api-fuzzing.json
```

Record:

- Target endpoint.
- HTTP method.
- Content-Type.
- JSON body structure.
- Fuzzing position.
- Wordlists.
- Response status codes.
- Response sizes.
- Interesting response differences.

## 17. Practical Lab Exercises

Complete these exercises in order.

### Exercise 1 — Fuzz a JSON String

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/users \
  -w wordlists/json-usernames.txt \
  -H "Content-Type: application/json" \
  -d '{"username":"FUZZ","role":"user"}'
```

Identify the JSON field that changes.

### Exercise 2 — Fuzz a Numeric Field

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/users \
  -w wordlists/json-ids.txt \
  -H "Content-Type: application/json" \
  -d '{"id":FUZZ,"limit":20}'
```

Explain why the numeric value is not enclosed in quotation marks.

### Exercise 3 — Fuzz a Boolean Field

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/users \
  -w wordlists/boolean-values.txt \
  -H "Content-Type: application/json" \
  -d '{"username":"test","active":FUZZ}'
```

Observe the generated JSON bodies.

### Exercise 4 — Clusterbomb with JSON

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/users \
  -w wordlists/json-usernames.txt:USER \
  -w wordlists/json-roles.txt:ROLE \
  -H "Content-Type: application/json" \
  -d '{"username":"USER","role":"ROLE"}' \
  -mode clusterbomb
```

Calculate the expected request count.

### Exercise 5 — Pitchfork with JSON

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/users \
  -w wordlists/json-usernames.txt:USER \
  -w wordlists/json-roles.txt:ROLE \
  -H "Content-Type: application/json" \
  -d '{"username":"USER","role":"ROLE"}' \
  -mode pitchfork
```

Compare the generated pairs with Clusterbomb.

### Exercise 6 — Nested JSON Fuzzing

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/users \
  -w wordlists/json-roles.txt \
  -H "Content-Type: application/json" \
  -d '{"user":{"username":"test","profile":{"role":"FUZZ","active":true}}}'
```

Identify the nested field being tested.

### Exercise 7 — JSON Array Fuzzing

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/users \
  -w wordlists/json-roles.txt \
  -H "Content-Type: application/json" \
  -d '{"roles":["FUZZ","editor"],"active":true}'
```

Explain how the array changes between requests.

### Exercise 8 — Save Results

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/users \
  -w wordlists/json-usernames.txt \
  -H "Content-Type: application/json" \
  -d '{"username":"FUZZ","role":"user"}' \
  -o results/json-api-exercise.json \
  -of json
```

Inspect the JSON output.

## 18. Lab Report

Create:

```text
reports/json-api-fuzzing.md
```

Use this structure:

```markdown
# JSON API Fuzzing Report

## 1. Environment
- Target:
- FFUF version:
- Operating system:

## 2. API Configuration
- Endpoint:
- HTTP method:
- Content-Type:

## 3. JSON Structure
- Request body:
- Data types:
- Fuzzing positions:

## 4. Wordlists
- String values:
- Numeric values:
- Boolean values:
- Other inputs:

## 5. Scan Configuration
- Input mode:
- Matcher:
- Filters:
- Number of candidates:

## 6. Results
- Responses displayed:
- Status codes:
- Response differences:
- Interesting observations:

## 7. Manual Validation
- Baseline request:
- Modified request:
- Important differences:

## 8. Conclusion
- Which JSON fields were tested?
- Which input modes were used?
- What did the responses demonstrate?
- What additional validation would be necessary?
```

## 19. Common Mistakes

### Mistake 1 — Invalid JSON Formatting

Incorrect quotation marks or missing separators can produce malformed JSON.

Check the request body before running a scan.

### Mistake 2 — Confusing Strings and Numbers

These values are different JSON types:

```json
{"id":10}
```

```json
{"id":"10"}
```

Use the type expected by the API.

### Mistake 3 — Forgetting Content-Type

For JSON request bodies, specify:

```http
Content-Type: application/json
```

### Mistake 4 — Ignoring Nested Structures

The fuzzing position can be inside nested objects and arrays.

Understand the JSON structure before constructing the request.

### Mistake 5 — Using the Wrong Input Mode

Clusterbomb tests all combinations.

Pitchfork pairs values by position.

### Mistake 6 — Assuming Every API Accepts POST

An API endpoint may support only GET, or another method.

Check the endpoint's intended behavior and HTTP method requirements.

### Mistake 7 — Treating a Response Difference as Proof

A different response does not automatically establish that a JSON value was accepted or that a vulnerability exists.

Validate the behavior independently.

## 20. Knowledge Check

1. What is JSON?
2. What data types does JSON support?
3. Why is Content-Type important for JSON requests?
4. How can FFUF fuzz a string field inside JSON?
5. How should numeric values be represented?
6. How can boolean values be fuzzed?
7. Can FFUF fuzz values inside nested JSON objects?
8. How can an array element be fuzzed?
9. What is the difference between Clusterbomb and Pitchfork?
10. Why should you establish a baseline API response?
11. Does a different HTTP response prove that an API accepted the input?
12. Why is manual validation important?

## 21. Key Takeaways

- JSON is a structured data format commonly used by APIs.
- FFUF can replace values inside JSON request bodies.
- String, numeric, and boolean fields require correct JSON types.
- Named wordlists support multiple JSON input positions.
- Nested objects and arrays can contain fuzzing positions.
- Clusterbomb tests every combination.
- Pitchfork pairs values by position.
- Content-Type identifies the request body format.
- API endpoints may support different HTTP methods.
- Matchers and filters help organize response results.
- Manual validation is necessary before drawing security conclusions.

## 22. Next Lesson

**48 - Virtual Host Discovery**

In the next lesson, you will explore virtual host discovery.

You will learn how to:

- Understand HTTP virtual hosting.
- Identify the role of the Host header.
- Use FFUF to test candidate hostnames.
- Build hostname wordlists.
- Compare responses from different virtual hosts.
- Analyze potential discoveries and false positives.

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>