# Lab 15 — JSON Request Fuzzing

## 1. Lab Overview

In this lab, you will learn how to fuzz JSON request bodies using FFUF.

JSON (JavaScript Object Notation) is a lightweight data format commonly used by modern web applications and REST APIs.

Applications frequently accept JSON data for:

- Authentication requests.
- API queries.
- User registration.
- Resource creation.
- Configuration updates.
- Search operations.
- Data exchange between services.

Example JSON request:

```http
POST /api/search HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json

{
  "query": "admin",
  "category": "users"
}
```

FFUF can replace values inside JSON request bodies using the `FUZZ` keyword.

This allows you to test different JSON values and analyze how an application responds.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand JSON request structures.
- Identify JSON objects, keys, and values.
- Send JSON requests using FFUF.
- Fuzz individual JSON values.
- Fuzz JSON keys.
- Use custom keywords.
- Fuzz multiple JSON fields.
- Understand JSON syntax and escaping.
- Establish response baselines.
- Analyze and filter responses.
- Verify candidate behavior with curl.
- Save and document JSON fuzzing results.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| HTTP Method | POST |
| Content-Type | `application/json` |
| Main Option | `-d` |
| Target Type | Local training application |

**Authorization requirement:** Perform these exercises only against systems you own or have explicit permission to assess. Use synthetic training data and avoid sending real credentials or personal information.

---

## 2. Understanding JSON

JSON is a structured data format based on key-value pairs and arrays.

Example:

```json
{
  "username": "admin",
  "role": "guest",
  "active": true,
  "id": 10
}
```

### JSON Structure

| Element | Example | Description |
|---|---|---|
| Object | `{}` | Contains key-value pairs. |
| Key | `"username"` | Identifies a value. |
| String | `"admin"` | Text value enclosed in double quotes. |
| Number | `10` | Numeric value. |
| Boolean | `true` | Boolean value. |
| Array | `["admin", "guest"]` | Ordered collection of values. |
| Null | `null` | Represents an empty or absent value. |

### Nested JSON Objects

JSON can contain nested objects:

```json
{
  "user": {
    "username": "admin",
    "role": "guest"
  },
  "settings": {
    "theme": "dark"
  }
}
```

### JSON Arrays

JSON can also contain arrays:

```json
{
  "users": [
    "admin",
    "guest",
    "user"
  ]
}
```

Understanding these structures is important before fuzzing JSON requests.

---

## 3. JSON Request Headers

A server needs to understand the format of the submitted request body.

For JSON requests, the common Content-Type header is:

```http
Content-Type: application/json
```

Example:

```http
POST /api/search HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json

{"query":"admin"}
```

### Important Headers

| Header | Purpose |
|---|---|
| `Content-Type` | Defines the request body format. |
| `Accept` | Indicates acceptable response formats. |
| `Authorization` | Carries authentication credentials or tokens. |
| `User-Agent` | Identifies the client software. |

A request body containing valid JSON should use the appropriate Content-Type when the endpoint expects JSON.

**Important:** A valid JSON document does not guarantee that the target endpoint supports JSON requests.

---

## 4. Understanding FFUF JSON Fuzzing

FFUF uses `-d` to define the request body.

Basic syntax:

```bash
ffuf \
  -w wordlists/output-lab.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"FUZZ"}'
```

### Command Breakdown

| Option | Description |
|---|---|
| `-w` | Specifies the wordlist. |
| `-u` | Defines the target URL. |
| `-X POST` | Sets the HTTP method. |
| `-H` | Adds an HTTP header. |
| `-d` | Defines the request body. |
| `FUZZ` | Identifies the insertion point. |

FFUF replaces `FUZZ` with each wordlist entry.

For example, the request body may become:

```json
{"query":"admin"}
```

```json
{"query":"dashboard"}
```

```json
{"query":"api"}
```

Only the value of `query` changes.

---

## 5. Preparing the Environment

Start the local training server.

Navigate to:

```bash
cd ffuf-lab/server
```

Start the server.

**Linux:**

```bash
python3 server.py
```

**Windows:**

```powershell
python server.py
```

Open another terminal and verify connectivity:

```bash
curl -i http://127.0.0.1:8000/
```

Return to the workspace:

```bash
cd ffuf-lab
```

Inspect the existing wordlist:

```bash
cat wordlists/output-lab.txt
```

Windows PowerShell:

```powershell
Get-Content wordlists/output-lab.txt
```

For the exercises, create a dedicated wordlist:

```text
wordlists/json-values.txt
```

Example contents:

```text
admin
guest
user
test
invalid
```

These are synthetic training values.

---

## 6. Sending a JSON Request with curl

Before fuzzing, send a JSON request manually.

Run:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"admin"}' \
  http://127.0.0.1:8000/api/search
```

### What Should You Observe?

- Does the endpoint respond?
- What status code is returned?
- Does the server return an error?
- Does the response body contain useful information?
- Does the server appear to process JSON?
- Is the response different from a GET request?

Record the response.

### Testing a More Complex JSON Body

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"admin","category":"users"}' \
  http://127.0.0.1:8000/api/search
```

Compare the two responses.

**Local environment limitation:** The training server does not implement general-purpose JSON request-body processing. These commands demonstrate request construction and response inspection. Do not assume that the endpoint processes the submitted JSON fields.

---

## 7. Establishing a Baseline

Before fuzzing, establish a baseline using a synthetic value.

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"invalid-test-value"}' \
  http://127.0.0.1:8000/api/search
```

Record the following:

| Metric | Observation |
|---|---|
| HTTP Status | Record actual value |
| Response Size | Record actual value |
| Word Count | Record actual value |
| Line Count | Record actual value |
| Redirect | Record actual behavior |
| Response Body | Record relevant content |

### Why Is a Baseline Important?

A baseline provides a reference point for later requests.

Suppose the following requests return identical responses:

```json
{"query":"admin"}
```

```json
{"query":"guest"}
```

```json
{"query":"invalid-test-value"}
```

This may indicate that the application ignores the submitted JSON body.

A response difference deserves investigation, but it is not automatically proof that a value was accepted.

---

## 8. Basic JSON Value Fuzzing

Create a JSON request with a single fuzzing position:

```json
{
  "query": "FUZZ"
}
```

Run FFUF:

```bash
ffuf \
  -w wordlists/json-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"FUZZ"}'
```

### Understanding the Request

The JSON structure remains constant.

Only the `query` value changes.

| Request | JSON Key | Value |
|---|---|---|
| 1 | `query` | `admin` |
| 2 | `query` | `guest` |
| 3 | `query` | `user` |
| 4 | `query` | `test` |
| 5 | `query` | `invalid` |

### Analyze the Results

Observe:

- HTTP status codes.
- Response sizes.
- Word counts.
- Line counts.
- Redirect behavior.
- Response content.

Compare each result with your baseline.

---

## 9. Fuzzing Multiple JSON Values

JSON objects can contain multiple fields.

Example:

```json
{
  "username": "admin",
  "role": "guest",
  "active": true
}
```

You can choose which value to fuzz.

### Fuzzing the Username

```bash
ffuf \
  -w wordlists/json-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"username":"FUZZ","role":"guest"}'
```

### Fuzzing the Role

```bash
ffuf \
  -w wordlists/json-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","role":"FUZZ"}'
```

### Fuzzing a Search Category

```bash
ffuf \
  -w wordlists/json-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"admin","category":"FUZZ"}'
```

These examples demonstrate different JSON insertion points.

Whether the application recognizes these fields depends on its API implementation.

---

## 10. Fuzzing JSON Keys

JSON keys can also be tested.

Consider this request:

```json
{
  "FUZZ": "admin"
}
```

Create a dedicated wordlist:

```text
wordlists/json-keys.txt
```

Example contents:

```text
query
username
category
search
filter
```

Run:

```bash
ffuf \
  -w wordlists/json-keys.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"FUZZ":"admin"}'
```

### What Is Being Tested?

The JSON key changes while the value remains constant.

| Request | Key | Value |
|---|---|---|
| 1 | `query` | `admin` |
| 2 | `username` | `admin` |
| 3 | `category` | `admin` |
| 4 | `search` | `admin` |
| 5 | `filter` | `admin` |

### Why Is Key Fuzzing Useful?

Applications may accept specific JSON fields and ignore unknown fields.

Key fuzzing can help investigate which field names are recognized by an application.

However, a different response alone does not prove that a field is supported.

**Important:** This technique demonstrates request construction. The local training server does not provide comprehensive JSON key validation.

---

## 11. Using Custom Keywords

Custom keywords allow you to define multiple fuzzing positions.

Example:

```bash
ffuf \
  -w wordlists/json-values.txt:QUERY \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"QUERY"}'
```

Here, `QUERY` is the custom keyword.

### Multiple Custom Keywords

```bash
ffuf \
  -w wordlists/json-values.txt:QUERY \
  -w wordlists/json-values.txt:CATEGORY \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"QUERY","category":"CATEGORY"}'
```

FFUF uses clusterbomb mode by default when multiple wordlists are provided.

If each wordlist contains five entries:

\[
5 \times 5 = 25
\]

This generates 25 combinations.

### Practical Considerations

- Use small wordlists during initial testing.
- Start with one insertion point.
- Record the baseline before combining fields.
- Avoid changing unrelated request properties simultaneously.

Advanced multiple-wordlist operations are covered in Part 04.

---

## 12. JSON Data Types and Fuzzing

JSON supports multiple data types.

Not every JSON value should be treated as a string.

### String Value

```json
{
  "username": "admin"
}
```

FFUF example:

```bash
-d '{"username":"FUZZ"}'
```

### Numeric Value

```json
{
  "id": 10
}
```

FFUF example:

```bash
-d '{"id":FUZZ}'
```

The wordlist must contain valid JSON numbers:

```text
1
2
10
100
```

### Boolean Value

```json
{
  "active": true
}
```

FFUF example:

```bash
-d '{"active":FUZZ}'
```

The wordlist must contain valid JSON boolean values:

```text
true
false
```

### Null Value

```json
{
  "value": null
}
```

FFUF example:

```bash
-d '{"value":FUZZ}'
```

The corresponding input is:

```text
null
```

### Important Difference

These JSON values are not equivalent:

```json
{"id":10}
```

```json
{"id":"10"}
```

The first contains a number. The second contains a string.

Similarly:

```json
{"active":true}
```

is different from:

```json
{"active":"true"}
```

When fuzzing JSON, ensure that the resulting body remains valid JSON if the target expects valid JSON.

---

## 13. JSON Syntax and Escaping

JSON requires specific syntax.

Common mistakes include:

- Missing double quotes.
- Missing commas.
- Incorrect quotation marks.
- Invalid escape sequences.
- Unquoted string values.
- Incorrect braces.

Invalid JSON:

```json
{
  username: "admin"
}
```

Valid JSON:

```json
{
  "username": "admin"
}
```

### Escaping Special Characters

JSON strings use escape sequences.

| Character | JSON Representation |
|---|---|
| Double quote | `\"` |
| Backslash | `\\` |
| Newline | `\n` |
| Tab | `\t` |

Example:

```json
{
  "message": "Hello \"admin\""
}
```

### Why Does This Matter?

An invalid JSON body may be rejected before the application processes its fields.

Therefore, a response difference may indicate a parsing error rather than a meaningful application behavior.

---

## 14. Response Matching and Filtering

JSON fuzzing can generate many similar responses.

FFUF matching and filtering options help reduce output noise.

### Match All Status Codes

```bash
ffuf \
  -w wordlists/json-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"FUZZ"}' \
  -mc all
```

### Filter a Known Response Size

Suppose your baseline response size is 1200 bytes.

```bash
ffuf \
  -w wordlists/json-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"FUZZ"}' \
  -fs 1200
```

The response size is illustrative. Measure the actual baseline first.

### Filter by Status Code

```bash
ffuf \
  -w wordlists/json-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"FUZZ"}' \
  -fc 404
```

### Important Considerations

- HTTP 200 does not confirm that a JSON value was processed.
- A different response size may indicate a parsing error.
- Dynamic API responses can affect comparisons.
- Filtering may hide interesting responses.
- Always inspect candidate responses manually.

---

## 15. Manual Verification with curl

Suppose FFUF reports an interesting response for:

```json
{"query":"admin"}
```

Repeat the request manually:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"admin"}' \
  http://127.0.0.1:8000/api/search
```

Compare it with the baseline:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"invalid-test-value"}' \
  http://127.0.0.1:8000/api/search
```

### Verification Checklist

1. Is the response difference reproducible?
2. Does the response body contain different information?
3. Is the JSON accepted by the endpoint?
4. Does the application appear to process the field?
5. Is the difference caused by the JSON value?
6. Could the response difference be caused by a parsing error?

A valid HTTP response does not necessarily mean that the application accepted or used the submitted JSON value.

---

## 16. Saving JSON Fuzzing Results

Save the results in JSON format:

```bash
ffuf \
  -w wordlists/json-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"FUZZ"}' \
  -o results/json-request-fuzzing.json \
  -of json
```

Inspect the output.

**Linux:**

```bash
cat results/json-request-fuzzing.json
```

**Windows PowerShell:**

```powershell
Get-Content results/json-request-fuzzing.json
```

### Documenting Findings

| JSON Field | Tested Value | Status | Response Size | Observation |
|---|---|---|---|---|
| `query` | `admin` | Actual value | Actual value | Record behavior |
| `query` | `guest` | Actual value | Actual value | Record behavior |
| `category` | `users` | Actual value | Actual value | Record behavior |

Replace example values with your actual observations.

Do not publish sensitive request bodies, authentication tokens, or personal information.

---

## 17. Common Mistakes

| Mistake | Why It Is a Problem | Recommended Action |
|---|---|---|
| Missing Content-Type | The server may interpret the request incorrectly. | Use `application/json`. |
| Invalid JSON syntax | The server may reject the body. | Validate the JSON structure. |
| Incorrect quotation marks | JSON strings require double quotes. | Use valid JSON syntax. |
| Fuzzing a numeric field with strings | The resulting body may be invalid or have the wrong type. | Use a type-appropriate wordlist. |
| Fuzzing the wrong JSON field | The intended field is not being tested. | Verify the insertion point. |
| Ignoring nested objects | The request structure may not match the API schema. | Understand the JSON hierarchy. |
| Assuming HTTP 200 means success | The application may ignore the submitted value. | Establish a baseline and verify behavior. |
| Ignoring parsing errors | Invalid JSON may produce misleading differences. | Inspect response bodies and error messages. |
| Combining too many insertion points | It becomes difficult to identify the cause of a difference. | Start with one insertion point. |
| Skipping manual verification | False positives may be reported as discoveries. | Reproduce candidate requests with curl. |

---

## 18. Practical Exercises

Complete these exercises using the local training environment.

### Exercise 1 — Inspect a JSON Request

Run:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"admin"}' \
  http://127.0.0.1:8000/api/search
```

Tasks:

- Identify the HTTP method.
- Identify the Content-Type.
- Identify the JSON key.
- Identify the JSON value.
- Record the server response.

### Exercise 2 — Establish a Baseline

Run:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"invalid-test-value"}' \
  http://127.0.0.1:8000/api/search
```

Tasks:

- Record the response status.
- Record the response size.
- Inspect the response body.
- Explain why this response is useful as a baseline.

### Exercise 3 — Perform Basic JSON Value Fuzzing

Run:

```bash
ffuf \
  -w wordlists/json-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"FUZZ"}'
```

Tasks:

- Identify the insertion point.
- Explain which JSON field changes.
- Record response characteristics.
- Compare results with the baseline.

### Exercise 4 — Fuzz JSON Keys

Create:

```text
wordlists/json-keys.txt
```

Example contents:

```text
query
username
category
search
filter
```

Run:

```bash
ffuf \
  -w wordlists/json-keys.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"FUZZ":"admin"}'
```

Tasks:

- Explain the difference between key fuzzing and value fuzzing.
- Record response characteristics.
- Explain why a response difference does not prove that a key is supported.

### Exercise 5 — Fuzz Multiple JSON Fields

Run:

```bash
ffuf \
  -w wordlists/json-values.txt:QUERY \
  -w wordlists/json-values.txt:CATEGORY \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"QUERY","category":"CATEGORY"}'
```

Tasks:

- Identify both custom keywords.
- Explain which field each keyword changes.
- Calculate the number of combinations.
- Explain why single-field testing is easier to interpret.

### Exercise 6 — Test JSON Data Types

Create a wordlist:

```text
wordlists/json-booleans.txt
```

Contents:

```text
true
false
```

Run:

```bash
ffuf \
  -w wordlists/json-booleans.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"active":FUZZ}'
```

Tasks:

- Explain why the values are not enclosed in quotation marks.
- Compare JSON booleans with JSON strings.
- Explain why the data type matters.

### Exercise 7 — Apply Response Filtering

Assume your baseline response size is 1200 bytes.

Run:

```bash
ffuf \
  -w wordlists/json-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"FUZZ"}' \
  -mc all \
  -fs 1200
```

Tasks:

- Explain the purpose of `-mc all`.
- Explain the purpose of `-fs`.
- Replace the example size with your measured baseline.
- Compare filtered and unfiltered output.

### Exercise 8 — Save Results

Run:

```bash
ffuf \
  -w wordlists/json-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"FUZZ"}' \
  -o results/json-request-fuzzing.json \
  -of json
```

Tasks:

- Verify that the JSON output file was created.
- Inspect the results.
- Identify response differences.
- Document manually verified observations.

---

## 19. Knowledge Check

Answer these questions before continuing.

**Q1.** What is JSON?

**Q2.** What is the difference between a JSON key and a JSON value?

**Q3.** Which Content-Type is commonly used for JSON requests?

**Q4.** Which FFUF option defines the request body?

**Q5.** How do you fuzz a JSON string value?

**Q6.** How do you fuzz a JSON key?

**Q7.** What is the difference between a JSON number and a numeric string?

**Q8.** Why must JSON syntax remain valid when the target expects JSON?

**Q9.** What are custom keywords?

**Q10.** Why should you establish a baseline before fuzzing?

**Q11.** Why can a JSON parsing error create misleading response differences?

**Q12.** Why is HTTP 200 insufficient to confirm that an API processed a submitted value?

---

## 20. Completion Checklist

- [ ] Started the local training server.
- [ ] Verified the target URL.
- [ ] Reviewed JSON structure.
- [ ] Identified JSON objects, keys, and values.
- [ ] Reviewed common JSON data types.
- [ ] Understood the JSON Content-Type header.
- [ ] Created `wordlists/json-values.txt`.
- [ ] Sent a JSON request using curl.
- [ ] Established a response baseline.
- [ ] Performed basic JSON value fuzzing.
- [ ] Tested different JSON fields.
- [ ] Performed JSON key fuzzing.
- [ ] Used custom keywords.
- [ ] Tested multiple insertion points.
- [ ] Reviewed JSON data types.
- [ ] Practiced JSON escaping.
- [ ] Applied response matching and filtering.
- [ ] Verified candidate behavior with curl.
- [ ] Saved JSON output.
- [ ] Documented observations.
- [ ] Completed practical exercises.
- [ ] Completed the knowledge check.

---

## 21. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 10 | GET Parameter Discovery | Introduces query parameter fuzzing. |
| Lab 11 | POST Parameter Discovery | Introduces POST parameter discovery. |
| Lab 12 | Header Fuzzing | Covers HTTP header fuzzing. |
| Lab 13 | Cookie Fuzzing | Covers cookie value fuzzing. |
| Lab 14 | POST Body Fuzzing | Introduces general POST body fuzzing. |
| Lab 16 | HTTP Method Fuzzing | Explores HTTP method behavior. |
| Lab 22 | Advanced Matching and Filtering | Develops response analysis techniques. |

---

## 22. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [JSON Official Website](https://www.json.org/json-en.html)
- [MDN — Working with JSON](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/JSON)
- [RFC 8259 — The JSON Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 15 — JSON Request Fuzzing<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>