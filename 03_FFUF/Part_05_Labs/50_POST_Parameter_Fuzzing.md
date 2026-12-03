# 50 - POST Parameter Fuzzing

> **FFUF Master Academy — Part 05: Practical Labs**

## 1. Introduction

Web applications frequently use HTTP POST requests to submit data to servers.

Unlike GET requests, which commonly place parameters in the URL query string, POST requests usually carry submitted data in the request body.

Example:

```http
POST /login HTTP/1.1
Host: example.local
Content-Type: application/x-www-form-urlencoded

username=admin&password=test
```

POST parameter fuzzing uses FFUF to replace selected values in a request body and observe how the application responds.

In this lesson, you will learn how to:

- Understand POST request parameters.
- Distinguish GET parameters from POST parameters.
- Fuzz form-encoded request bodies.
- Discover and test multiple POST fields.
- Use named wordlists.
- Apply Clusterbomb and Pitchfork modes.
- Analyze response differences.
- Understand the limitations of the academy lab.

All practical exercises use the local academy environment and must be performed against systems you own or have explicit authorization to test.

## 2. Understanding POST Requests

A POST request sends data to a server through the HTTP request body.

Example:

```http
POST /login HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/x-www-form-urlencoded

username=admin&password=secret
```

The request contains:

| Component | Value |
|---|---|
| Method | POST |
| Endpoint | `/login` |
| Parameter 1 | `username` |
| Value 1 | `admin` |
| Parameter 2 | `password` |
| Value 2 | `secret` |
| Content-Type | `application/x-www-form-urlencoded` |

The server receives the submitted values and processes them according to its application logic.

POST does not automatically mean that the submitted data is private, authenticated, or securely validated.

## 3. GET vs. POST Parameter Fuzzing

| Feature | GET | POST |
|---|---|---|
| Common input location | URL query string | Request body |
| Typical format | Query parameters | Form data or JSON |
| FFUF fuzzing position | URL | Request body |
| Common example | `?id=FUZZ` | `id=FUZZ` |

GET example:

```text
/search?q=FUZZ
```

POST example:

```text
username=FUZZ&password=test
```

The main difference is where the fuzzing keyword is placed.

## 4. Understanding Form-Encoded Data

One common POST body format is:

```text
application/x-www-form-urlencoded
```

Example:

```text
username=admin&password=secret&remember=true
```

The fields are separated by `&`, and each field contains a name and value separated by `=`.

The corresponding HTTP header is:

```http
Content-Type: application/x-www-form-urlencoded
```

This format is commonly used by HTML forms.

## 5. Preparing the Lab

Start the academy server:

```bash
python targets/lab_server.py
```

Verify the login route:

```bash
curl -i http://127.0.0.1:8000/login
```

Send a basic POST request:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=test&password=test" \
  http://127.0.0.1:8000/login
```

Observe the response.

**Important lab limitation:** The academy server's `/login` route is a simplified demonstration. It does not implement a real authentication system or validate submitted credentials.

The exercises below teach request construction and FFUF parameter substitution. They do not demonstrate successful login attempts or credential validation.

## 6. Creating Wordlists

Create:

```text
wordlists/post-usernames.txt
```

Example:

```text
guest
user
admin
operator
test
```

Create:

```text
wordlists/post-passwords.txt
```

Example:

```text
test
password
example
demo
sample
```

These are synthetic training values for the local lab.

Keep wordlists small and focused so that the results remain manageable.

## 7. Fuzzing a Single POST Parameter

Suppose you want to test the `username` field while keeping the password constant.

Request body:

```text
username=FUZZ&password=test
```

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/post-usernames.txt \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=FUZZ&password=test"
```

The `-d` option supplies the request body.

FFUF uses POST by default when `-d` is supplied, unless an explicit `-X` option overrides the method.

Conceptual generated bodies:

```text
username=guest&password=test
username=user&password=test
username=admin&password=test
username=operator&password=test
```

Only the username changes between requests.

## 8. Fuzzing a Password Field

You can also keep the username constant and fuzz the password field.

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/post-passwords.txt \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=test&password=FUZZ"
```

FFUF replaces the password value for each request.

This exercise demonstrates how to target an individual POST field.

The academy server does not validate credentials, so response differences should not be interpreted as evidence of authentication success.

## 9. Fuzzing Multiple POST Parameters

Sometimes you need to test more than one input field.

Example request body:

```text
username=USER&password=PASSWORD
```

Use named wordlists:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/post-usernames.txt:USER \
  -w wordlists/post-passwords.txt:PASSWORD \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=USER&password=PASSWORD" \
  -mode clusterbomb
```

Clusterbomb tests every combination.

If the username wordlist contains 5 entries and the password wordlist contains 5 entries:

\[
N = 5 \times 5 = 25
\]

The scan generates 25 combinations.

For a small training exercise, this is manageable.

## 10. Understanding Pitchfork Mode

Pitchfork pairs entries from multiple wordlists by position.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/post-usernames.txt:USER \
  -w wordlists/post-passwords.txt:PASSWORD \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=USER&password=PASSWORD" \
  -mode pitchfork
```

Conceptual pairing:

| Position | Username | Password |
|---:|---|---|
| 1 | guest | test |
| 2 | user | password |
| 3 | admin | example |
| 4 | operator | demo |
| 5 | test | sample |

Pitchfork is useful when entries are intentionally paired.

The total number of requests is determined by the longest wordlist. Shorter wordlists cycle through their entries.

## 11. Fuzzing Additional POST Fields

POST requests can contain more than username and password fields.

Example:

```text
username=test&role=user&active=true
```

You can fuzz the `role` field:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/json-roles.txt \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=test&role=FUZZ&active=true"
```

Although the wordlist is named `json-roles.txt`, its contents are plain text values and can also be used for form-encoded requests.

For clarity, you may create a dedicated file:

```text
wordlists/post-roles.txt
```

Example:

```text
user
admin
editor
viewer
guest
```

The important distinction is that the body format is form-encoded, not JSON.

## 12. Discovering Potential POST Parameter Names

Sometimes you know the endpoint but do not know which fields it recognizes.

You can test candidate parameter names.

Example:

```text
FUZZ=test
```

Create a wordlist:

```text
wordlists/post-parameters.txt
```

Example contents:

```text
username
password
email
role
token
id
action
debug
```

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/post-parameters.txt \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "FUZZ=test"
```

FFUF generates bodies such as:

```text
username=test
password=test
email=test
role=test
```

A response difference may indicate that the server handles a candidate field differently.

However, the academy `/login` route does not implement meaningful field validation.

This exercise demonstrates the technique, not actual parameter discovery.

## 13. Establishing a Baseline

Before interpreting fuzzing results, send a baseline request.

Example:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=baseline&password=baseline" \
  http://127.0.0.1:8000/login
```

Record:

- HTTP status code.
- Response size.
- Response body.
- Content-Type.
- Redirect behavior.

Now compare it with a different request:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=admin&password=test" \
  http://127.0.0.1:8000/login
```

If both responses are identical, the application may not be processing the submitted values differently.

The academy server is expected to demonstrate this limitation.

## 14. Matchers and Filters

Matchers and filters can help identify response differences.

### Matchers

| Option | Purpose |
|---|---|
| `-mc` | Match HTTP status codes |
| `-ms` | Match response size |
| `-mw` | Match word count |
| `-ml` | Match line count |
| `-mr` | Match response regular expression |
| `-mt` | Match response time |

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/post-usernames.txt \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=FUZZ&password=test" \
  -mc 200
```

### Filters

| Option | Purpose |
|---|---|
| `-fc` | Filter HTTP status codes |
| `-fs` | Filter response size |
| `-fw` | Filter word count |
| `-fl` | Filter line count |
| `-fr` | Filter response regular expression |
| `-ft` | Filter response time |

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/post-usernames.txt \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=FUZZ&password=test" \
  -fc 404
```

Choose matchers and filters based on observed baseline behavior.

## 15. Understanding POST Body Encoding

Form-encoded data and JSON are different request formats.

Form-encoded example:

```http
Content-Type: application/x-www-form-urlencoded

username=admin&active=true
```

JSON example:

```http
Content-Type: application/json

{
  "username": "admin",
  "active": true
}
```

For form-encoded requests, fields are represented as key-value pairs.

For JSON requests, fields follow JSON syntax and data types.

FFUF can fuzz both formats by placing `FUZZ` in the appropriate request body position.

Do not use a JSON Content-Type header for a form-encoded body or vice versa.

## 16. Saving Results

Save the scan output:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/post-usernames.txt \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=FUZZ&password=test" \
  -o results/post-parameter-fuzzing.json \
  -of json
```

Inspect the output:

```bash
python -m json.tool results/post-parameter-fuzzing.json
```

Document:

- Endpoint.
- HTTP method.
- Content-Type.
- Request body.
- Fuzzing position.
- Wordlists.
- Number of requests.
- Response codes.
- Response differences.
- Manual validation results.

## 17. Practical Lab Exercises

### Exercise 1 — Send a Basic POST Request

Run:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=test&password=test" \
  http://127.0.0.1:8000/login
```

Identify the method, endpoint, headers, and body fields.

### Exercise 2 — Fuzz the Username

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/post-usernames.txt \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=FUZZ&password=test"
```

Record the response codes and sizes.

### Exercise 3 — Fuzz the Password

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/post-passwords.txt \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=test&password=FUZZ"
```

Identify the field being replaced.

### Exercise 4 — Test Clusterbomb

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/post-usernames.txt:USER \
  -w wordlists/post-passwords.txt:PASSWORD \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=USER&password=PASSWORD" \
  -mode clusterbomb
```

Calculate the total number of requests.

### Exercise 5 — Test Pitchfork

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/post-usernames.txt:USER \
  -w wordlists/post-passwords.txt:PASSWORD \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=USER&password=PASSWORD" \
  -mode pitchfork
```

Explain how the pairing differs from Clusterbomb.

### Exercise 6 — Test Parameter Names

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/post-parameters.txt \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "FUZZ=test"
```

Explain what is being fuzzed.

### Exercise 7 — Establish a Baseline

Send the baseline request using `curl`.

Compare its response with the FFUF results.

Explain why identical responses are expected from the academy server.

### Exercise 8 — Export Results

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/post-usernames.txt \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=FUZZ&password=test" \
  -o results/post-parameter-exercise.json \
  -of json
```

Inspect the generated file.

## 18. Lab Report

Create:

```text
reports/post-parameter-fuzzing.md
```

Use this template:

```markdown
# POST Parameter Fuzzing Report

## 1. Environment
- Target:
- FFUF version:
- Operating system:

## 2. Request Configuration
- Endpoint:
- HTTP method:
- Content-Type:
- Request body format:

## 3. Fuzzing Objective
- Parameter name or value:
- Target field:
- Expected input type:

## 4. Wordlists
- Username wordlist:
- Password wordlist:
- Additional wordlists:

## 5. Scan Configuration
- FFUF command:
- Input mode:
- Matchers:
- Filters:

## 6. Baseline
- Status code:
- Response size:
- Response body:

## 7. Results
- Total requests:
- Displayed responses:
- Status codes:
- Response differences:

## 8. Manual Validation
- Baseline request:
- Modified request:
- Observed behavior:

## 9. Lab Limitations
- Does the endpoint validate submitted fields?
- Were meaningful differences observed?
- What additional application logic would be needed?

## 10. Conclusion
- What did the scan demonstrate?
- Which observations require further validation?
```

## 19. Common Mistakes

### Mistake 1 — Forgetting the Content-Type Header

For form-encoded requests, use:

```http
Content-Type: application/x-www-form-urlencoded
```

### Mistake 2 — Placing FUZZ in the Wrong Location

The following examples test different inputs:

```text
username=FUZZ&password=test
```

```text
FUZZ=test
```

The first fuzzes a value. The second fuzzes a parameter name.

### Mistake 3 — Assuming POST Automatically Means JSON

POST is an HTTP method, not a data format.

The body can contain form-encoded data, JSON, or another supported format.

### Mistake 4 — Forgetting That -d Implies POST

FFUF uses POST when `-d` is supplied unless `-X` explicitly overrides the method.

### Mistake 5 — Choosing the Wrong Input Mode

Clusterbomb tests all combinations.

Pitchfork pairs values by position.

### Mistake 6 — Ignoring the Baseline

A normal response may appear interesting without a reference point.

### Mistake 7 — Assuming HTTP 200 Means Successful Processing

The server may return HTTP 200 even when submitted values are ignored.

### Mistake 8 — Treating the Academy Login Route as Real Authentication

The current `/login` implementation does not validate credentials.

Do not interpret its responses as evidence of authentication success or failure.

## 20. Knowledge Check

1. What is a POST request?
2. Where are POST parameters commonly located?
3. What is `application/x-www-form-urlencoded`?
4. How does POST parameter fuzzing differ from GET parameter fuzzing?
5. How can you fuzz a single POST field?
6. How can you fuzz parameter names?
7. What is the purpose of named wordlists?
8. How does Clusterbomb combine POST inputs?
9. How does Pitchfork pair POST inputs?
10. What does FFUF do when `-d` is supplied?
11. Why is Content-Type important?
12. Why should a baseline request be established?
13. Does an HTTP 200 response prove that submitted data was processed?
14. What limitation does the academy `/login` route have?

## 21. Key Takeaways

- POST requests commonly carry submitted data in the request body.
- Form-encoded data uses key-value pairs separated by `&`.
- `FUZZ` can replace individual POST parameter values.
- Parameter names can also be tested.
- Named wordlists support multiple input positions.
- Clusterbomb tests every combination.
- Pitchfork pairs values by position.
- `-d` implies POST unless `-X` explicitly overrides it.
- Form-encoded data and JSON require different Content-Type headers.
- Baseline comparison and manual validation are essential.
- The academy login route does not implement credential validation.

## 22. Next Lesson

**51 - Multiple Wordlist Operations**

In the next lesson, you will combine multiple wordlists in practical FFUF workflows.

You will learn how to:

- Assign custom keywords to wordlists.
- Combine multiple input sources.
- Choose between Clusterbomb and Pitchfork.
- Calculate request counts.
- Control input combinations.
- Analyze multi-input fuzzing results.

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>