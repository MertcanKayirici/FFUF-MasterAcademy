# 46 - POST and Request Body Fuzzing

> **FFUF Master Academy — Part 05: Practical Labs**

## 1. Introduction

HTTP request bodies carry data from a client to a server.

They are commonly used when submitting forms, authenticating users, creating resources, updating records, and interacting with APIs.

Request body fuzzing uses FFUF to insert candidate values into the body of an HTTP request and observe how the application responds.

In this lesson, you will learn how to:

- Understand POST requests and request bodies.
- Use FFUF's `-d` option.
- Place the `FUZZ` keyword inside form data.
- Test different request body values.
- Understand the relationship between `Content-Type` and request bodies.
- Analyze response differences.
- Save and validate scan results.

All exercises use the local academy environment:

```text
http://127.0.0.1:8000
```

Only perform these tests against systems you own or have explicit authorization to assess.

## 2. Understanding HTTP POST Requests

HTTP defines several request methods.

`GET` is commonly used to retrieve resources, while `POST` is commonly used to submit data for processing.

Example POST request:

```http
POST /login HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/x-www-form-urlencoded

username=admin&password=test123
```

The request contains:

- A request method.
- A target path.
- HTTP headers.
- A blank line separating headers from the body.
- A request body containing submitted data.

The body carries the submitted values:

```text
username=admin&password=test123
```

An application may process these values to perform an operation.

## 3. Understanding Request Body Fuzzing

Request body fuzzing tests candidate values inside the HTTP request body.

Consider:

```text
username=FUZZ&password=test123
```

FFUF replaces `FUZZ` with each candidate from the wordlist.

For example:

```text
username=guest&password=test123
username=user&password=test123
username=admin&password=test123
```

The password remains fixed while the username changes.

This allows you to observe how the application responds to different submitted values.

## 4. Preparing the Lab

Start the local server:

```bash
python targets/lab_server.py
```

In another terminal, navigate to the academy directory.

Verify that the server is available:

```bash
curl -i http://127.0.0.1:8000/
```

Inspect the login route:

```bash
curl -i http://127.0.0.1:8000/login
```

The sample server provides a simple `/login` route, but it does not implement a complete authentication workflow.

This lab focuses on request construction and response analysis rather than real authentication testing.

## 5. Understanding the `-d` Option

FFUF uses `-d` to specify request body data.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/parameters.txt \
  -d "username=FUZZ&password=test123"
```

When `-d` is supplied, FFUF uses POST by default unless an explicit request method is provided with `-X`.

The command sends requests containing different username values.

### 5.1 Understanding the Command

| Argument | Purpose |
|---|---|
| `-u` | Specifies the target URL |
| `-w` | Specifies the wordlist |
| `-d` | Defines request body data |
| `FUZZ` | Marks the value to replace |

The body is:

```text
username=FUZZ&password=test123
```

The username changes with each candidate, while the password remains constant.

## 6. Creating a POST Wordlist

Create:

```text
wordlists/usernames.txt
```

Example contents:

```text
guest
user
admin
test
operator
anonymous
```

This wordlist contains candidate usernames for the local exercise.

You can also create:

```text
wordlists/passwords.txt
```

Example contents:

```text
test123
password
demo
sample
```

These are synthetic lab values, not real credentials.

Keep wordlists focused on the objective of the exercise.

## 7. Fuzzing a Single POST Parameter

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/usernames.txt \
  -d "username=FUZZ&password=test123"
```

Observe:

- HTTP status codes.
- Response sizes.
- Word counts.
- Line counts.
- Any response differences.

The sample server does not validate submitted usernames and passwords.

Therefore, different values may produce identical responses.

This is expected.

## 8. Setting the Content-Type Header

The `Content-Type` header describes the media type of the request body.

For standard URL-encoded form data, use:

```http
Content-Type: application/x-www-form-urlencoded
```

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/usernames.txt \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=FUZZ&password=test123"
```

The body contains key-value pairs separated by `&`.

Example:

```text
username=admin&password=test123
```

The server uses the Content-Type header to understand how the body should be interpreted.

## 9. Fuzzing Multiple POST Parameters

A request body can contain multiple fuzzing positions.

For example:

```text
username=USER&password=PASS
```

Create two wordlists:

```text
wordlists/usernames.txt
wordlists/passwords.txt
```

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/usernames.txt:USER \
  -w wordlists/passwords.txt:PASS \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=USER&password=PASS" \
  -mode clusterbomb
```

Clusterbomb tests every combination of username and password values.

If the username wordlist contains 6 values and the password wordlist contains 4 values:

\[
N = 6 \times 4 = 24
\]

This produces 24 combinations.

Use a small dataset in the lab so that the request count remains predictable.

## 10. Understanding Pitchfork Mode

Pitchfork pairs values from multiple wordlists in sequence.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/usernames.txt:USER \
  -w wordlists/passwords.txt:PASS \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=USER&password=PASS" \
  -mode pitchfork
```

Unlike Clusterbomb, Pitchfork does not test every possible combination.

It pairs corresponding positions in the wordlists.

For example:

| Position | Username | Password |
|---:|---|---|
| 1 | guest | test123 |
| 2 | user | password |
| 3 | admin | demo |

The total number of requests is determined by the longest input list. Shorter lists cycle through their values.

Use Pitchfork when the values are intended to be tested as corresponding pairs.

## 11. Testing JSON Request Bodies

Not all request bodies use URL-encoded form data.

APIs commonly accept JSON.

Example:

```json
{
  "username": "admin",
  "role": "user"
}
```

Create:

```text
wordlists/roles.txt
```

Example contents:

```text
user
editor
admin
viewer
```

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/status \
  -w wordlists/roles.txt \
  -H "Content-Type: application/json" \
  -d '{"username":"test","role":"FUZZ"}'
```

FFUF replaces `FUZZ` inside the JSON body.

The Content-Type header identifies the body as JSON.

The sample `/api/status` route does not implement role-based processing. Therefore, the response may remain unchanged.

## 12. Fuzzing Numeric Body Values

Request bodies often contain numeric fields.

For example:

```json
{
  "id": 1,
  "limit": 10
}
```

Create:

```text
wordlists/numbers.txt
```

Example contents:

```text
1
2
5
10
25
50
100
```

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/status \
  -w wordlists/numbers.txt \
  -H "Content-Type: application/json" \
  -d '{"id":FUZZ,"limit":10}'
```

Observe how the candidate number is inserted into the request body.

Because the values are numeric, they are not enclosed in quotation marks in this JSON example.

The local sample endpoint does not validate these fields, so this exercise focuses on input placement and request construction.

## 13. Comparing Responses

Before analyzing fuzzing results, establish a baseline.

Send a normal POST request:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=test&password=test123" \
  http://127.0.0.1:8000/login
```

Then send another request with different values:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=admin&password=demo" \
  http://127.0.0.1:8000/login
```

Compare:

- HTTP status.
- Response body.
- Response size.
- Response headers.
- Redirect behavior.

The sample server does not perform credential validation, so identical responses are expected.

A response difference is an observation that requires investigation, not proof of authentication success or a vulnerability.

## 14. Matchers and Filters

Matchers and filters can help organize POST fuzzing results.

Select HTTP 200 responses:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/usernames.txt \
  -d "username=FUZZ&password=test123" \
  -mc 200
```

Exclude HTTP 404 responses:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/usernames.txt \
  -d "username=FUZZ&password=test123" \
  -fc 404
```

You can also use response size, word count, and line count conditions.

Remember:

- Matchers select responses.
- Filters exclude responses.
- Response selection does not establish whether submitted data was accepted by the application.

## 15. Saving POST Fuzzing Results

Save the results as JSON:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/usernames.txt \
  -d "username=FUZZ&password=test123" \
  -o results/post-body-fuzzing.json \
  -of json
```

Inspect the output:

```bash
python -m json.tool results/post-body-fuzzing.json
```

Record:

- Target URL.
- HTTP method.
- Content-Type.
- Request body structure.
- Wordlist.
- Candidate values.
- Response status codes.
- Response sizes.
- Interesting response differences.

Do not save real passwords, authentication tokens, or private user data in public reports.

## 16. Practical Lab Exercises

Complete these exercises in order.

### Exercise 1 — Basic POST Body Fuzzing

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/usernames.txt \
  -d "username=FUZZ&password=test123"
```

Identify which request body value changes.

### Exercise 2 — Explicit Content-Type

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/usernames.txt \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=FUZZ&password=test123"
```

Explain the purpose of the Content-Type header.

### Exercise 3 — Clusterbomb Mode

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/usernames.txt:USER \
  -w wordlists/passwords.txt:PASS \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=USER&password=PASS" \
  -mode clusterbomb
```

Calculate the total number of combinations.

### Exercise 4 — Pitchfork Mode

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/usernames.txt:USER \
  -w wordlists/passwords.txt:PASS \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=USER&password=PASS" \
  -mode pitchfork
```

Compare the generated pairs with Exercise 3.

### Exercise 5 — JSON Body Fuzzing

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/status \
  -w wordlists/roles.txt \
  -H "Content-Type: application/json" \
  -d '{"username":"test","role":"FUZZ"}'
```

Explain where the fuzzing value is inserted.

### Exercise 6 — Numeric Value Fuzzing

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/status \
  -w wordlists/numbers.txt \
  -H "Content-Type: application/json" \
  -d '{"id":FUZZ,"limit":10}'
```

Observe the generated numeric values.

### Exercise 7 — Compare with curl

Send a baseline request and a modified request using curl.

Record their response differences.

### Exercise 8 — Save Results

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/usernames.txt \
  -d "username=FUZZ&password=test123" \
  -o results/post-body-exercise.json \
  -of json
```

Inspect the JSON output.

## 17. Lab Report

Create:

```text
reports/post-and-request-body-fuzzing.md
```

Use this structure:

```markdown
# POST and Request Body Fuzzing Report

## 1. Environment
- Target:
- FFUF version:
- Operating system:

## 2. Request Configuration
- HTTP method:
- Target URL:
- Content-Type:
- Request body:

## 3. Wordlists
- Username wordlist:
- Password wordlist:
- Other input sources:

## 4. Scan Configuration
- Input mode:
- Matcher:
- Filters:
- Number of candidates:

## 5. Results
- Responses displayed:
- Status codes:
- Response differences:
- Interesting observations:

## 6. Manual Validation
- Baseline request:
- Modified request:
- Response comparison:

## 7. Conclusion
- Which body values were tested?
- Which input mode was used?
- What did the responses demonstrate?
- What additional validation would be necessary?
```

## 18. Common Mistakes

### Mistake 1 — Forgetting the Request Body

The `-d` option defines the request body.

Without it, the intended body fuzzing exercise is not being performed.

### Mistake 2 — Assuming `-d` Always Requires `-X POST`

FFUF uses POST by default when `-d` is supplied, unless an explicit method is set using `-X`.

### Mistake 3 — Using the Wrong Content-Type

The server needs to understand the format of the submitted body.

Use a Content-Type appropriate to the data format.

### Mistake 4 — Incorrect JSON Formatting

JSON strings require quotation marks, while numeric values do not.

For example:

```json
{"name":"FUZZ","id":10}
```

And:

```json
{"name":"test","id":FUZZ}
```

The second example inserts a numeric candidate.

### Mistake 5 — Confusing Clusterbomb and Pitchfork

Clusterbomb tests all combinations.

Pitchfork pairs values by position.

Choose the mode according to the testing objective.

### Mistake 6 — Assuming Different Inputs Must Produce Different Responses

The application may ignore the submitted values.

Identical responses are valid observations.

### Mistake 7 — Treating a Response Difference as Proof of Success

A response difference does not establish that authentication, authorization, or another application operation succeeded.

Validate the behavior independently.

## 19. Knowledge Check

1. What is an HTTP request body?
2. What does the `-d` option do?
3. Which HTTP method does FFUF use by default when `-d` is supplied?
4. What is the purpose of Content-Type?
5. What is the difference between form-encoded data and JSON?
6. How can you fuzz a single POST parameter?
7. How can named wordlists be used in request bodies?
8. What is the difference between Clusterbomb and Pitchfork?
9. Why should JSON numeric values not be surrounded by quotation marks when testing numeric fields?
10. Why might different POST values produce identical responses?
11. Why should you establish a baseline before analyzing results?
12. Why is manual validation necessary?

## 20. Key Takeaways

- POST requests commonly carry submitted data in their request bodies.
- FFUF uses `-d` to define request body data.
- Supplying `-d` selects POST by default unless `-X` overrides it.
- The `FUZZ` keyword can be placed inside form data or JSON.
- Content-Type describes the format of the request body.
- Named wordlists support multiple fuzzing positions.
- Clusterbomb tests all combinations.
- Pitchfork pairs corresponding input values.
- Matchers and filters help organize responses.
- Identical responses can be valid experimental results.
- JSON output supports later analysis and reporting.
- Manual validation is necessary before drawing security conclusions.

## 21. Next Lesson

**47 - JSON API Fuzzing**

In the next lesson, you will focus specifically on JSON-based API testing.

You will learn how to:

- Understand JSON request structures.
- Fuzz nested JSON values.
- Test multiple JSON fields.
- Work with API endpoints.
- Analyze response behavior.
- Validate and document API fuzzing results.

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>