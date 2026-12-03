# 44 - Header Fuzzing

> **FFUF Master Academy — Part 05: Practical Labs**

## 1. Introduction

HTTP headers carry additional information between clients and servers.

They can describe the requested content, provide authentication credentials, identify the client, influence application behavior, and communicate session information.

Header fuzzing uses FFUF to insert candidate values into HTTP request headers and observe how the application responds.

In this lesson, you will learn how to:

- Place the `FUZZ` keyword inside HTTP headers.
- Use FFUF's `-H` option.
- Test candidate header values.
- Compare responses with different header values.
- Identify response differences without assuming they prove a vulnerability.
- Save and analyze scan results.

All exercises use the local academy environment:

```text
http://127.0.0.1:8000
```

Only perform these tests against systems you own or have explicit authorization to assess.

## 2. Understanding HTTP Headers

An HTTP request consists of a request line, headers, an optional blank line, and sometimes a request body.

Example:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: Mozilla/5.0
Accept: text/html
Connection: keep-alive
```

Each header communicates information to the server.

Common examples:

| Header | Purpose |
|---|---|
| `Host` | Identifies the requested host |
| `User-Agent` | Describes the client |
| `Accept` | Describes acceptable response media types |
| `Content-Type` | Describes the request body format |
| `Authorization` | Carries authentication credentials |
| `Cookie` | Sends cookies to the server |
| `Referer` | Identifies the referring URL |
| `Origin` | Identifies the request origin |

Header fuzzing focuses on testing how an application responds when a header or its value changes.

## 3. Understanding Header Fuzzing

Consider this request:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: FUZZ
```

FFUF replaces `FUZZ` with each candidate value.

For example:

```text
Mozilla/5.0
curl/8.0
Python-urllib/3.0
CustomClient
```

The resulting requests contain different `User-Agent` values.

The application may respond identically or differently depending on its implementation.

A response difference is an observation that requires investigation, not automatic proof of a security issue.

## 4. Preparing the Lab

Start the local server:

```bash
python targets/lab_server.py
```

In another terminal, navigate to the academy directory.

Verify connectivity:

```bash
curl -i http://127.0.0.1:8000/
```

Inspect the response headers:

```bash
curl -I http://127.0.0.1:8000/
```

The `-I` option sends a HEAD request with curl.

Record the response status and available headers.

## 5. Creating a Header Wordlist

Create:

```text
wordlists/user-agents.txt
```

Example contents:

```text
Mozilla/5.0
curl/8.0
Python-urllib/3.0
FFUF-Master-Academy
CustomClient
TestAgent
```

This wordlist contains candidate `User-Agent` values.

You can create additional wordlists for other header-testing exercises.

For example:

```text
wordlists/content-types.txt
```

```text
application/json
application/xml
application/x-www-form-urlencoded
text/plain
```

A wordlist should contain values appropriate to the header being tested.

## 6. Using the `-H` Option

FFUF uses `-H` to specify an HTTP request header.

Basic syntax:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/user-agents.txt \
  -H "User-Agent: FUZZ"
```

FFUF replaces `FUZZ` with each wordlist entry.

Conceptually, it sends requests containing:

```http
User-Agent: Mozilla/5.0
```

```http
User-Agent: curl/8.0
```

```http
User-Agent: Python-urllib/3.0
```

The target receives a different header value in each request.

### 6.1 Understanding the Target URL

Notice that the target URL does not contain `FUZZ`:

```text
http://127.0.0.1:8000/
```

The fuzzing position is inside the header instead.

This is an important distinction.

FFUF does not require the fuzzing keyword to appear in the URL. It can also appear in headers, cookies, request bodies, and other supported input locations.

## 7. Fuzzing Different Header Values

You can use the same technique with other headers.

### 7.1 User-Agent Fuzzing

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/user-agents.txt \
  -H "User-Agent: FUZZ"
```

Objective:

- Observe whether the application responds differently to different client identifiers.
- Compare response status and size.
- Identify any application-specific behavior.

### 7.2 Content-Type Fuzzing

```bash
ffuf \
  -u http://127.0.0.1:8000/api/status \
  -w wordlists/content-types.txt \
  -H "Content-Type: FUZZ"
```

The `Content-Type` header describes the media type of a request body.

Because this exercise uses a GET request without a body, the application may ignore the header.

This is an important observation: changing a header does not guarantee that the server will behave differently.

### 7.3 Accept Header Fuzzing

Create:

```text
wordlists/accept-types.txt
```

Example:

```text
application/json
text/html
text/plain
application/xml
*/*
```

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/status \
  -w wordlists/accept-types.txt \
  -H "Accept: FUZZ"
```

The `Accept` header communicates which response media types the client can process.

Some applications use content negotiation to choose a response format.

The sample server may not implement content negotiation, so identical responses are expected.

## 8. Testing Multiple Headers

FFUF supports multiple request headers.

You can fuzz one header while keeping another fixed.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/user-agents.txt \
  -H "User-Agent: FUZZ" \
  -H "Accept: text/html"
```

In this command:

- `User-Agent` changes with each candidate.
- `Accept` remains constant.

This makes it easier to isolate the effect of one variable.

### 8.1 Multiple Fuzzing Positions

You can also fuzz multiple headers using named wordlists.

Create:

```text
wordlists/user-agents.txt
wordlists/accept-types.txt
```

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/user-agents.txt:AGENT \
  -w wordlists/accept-types.txt:ACCEPT \
  -H "User-Agent: AGENT" \
  -H "Accept: ACCEPT" \
  -mode clusterbomb
```

This tests combinations of User-Agent and Accept values.

The total number of combinations is:

\[
N = |AGENT| \times |ACCEPT|
\]

For example, 6 User-Agent values and 5 Accept values produce:

\[
N = 6 \times 5 = 30
\]

Use multiple input positions only when the testing objective requires them.

## 9. Understanding Header-Dependent Behavior

Applications can use request headers for different purposes.

Examples include:

- Content negotiation.
- Authentication.
- Session handling.
- Reverse proxy routing.
- Client identification.
- Application-specific feature selection.

A controlled header test can help identify whether a particular header influences application behavior.

However, a changed response does not automatically indicate a vulnerability.

You must understand the application's intended behavior and validate any suspected security issue independently.

## 10. Comparing Responses

Use curl to inspect a baseline request:

```bash
curl -i http://127.0.0.1:8000/
```

Then compare it with a request containing a custom header:

```bash
curl -i \
  -H "User-Agent: FFUF-Master-Academy" \
  http://127.0.0.1:8000/
```

Compare:

- HTTP status code.
- Response body.
- Response size.
- Content type.
- Response headers.
- Redirect behavior.

The local academy server does not intentionally implement special behavior for the tested User-Agent, Accept, or Content-Type values.

Therefore, identical responses are normal.

The purpose of this lab is to understand header placement, input substitution, and response analysis.

## 11. Matchers and Filters

You can apply matchers and filters to header fuzzing just as you would with URL fuzzing.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/user-agents.txt \
  -H "User-Agent: FUZZ" \
  -mc 200
```

This selects HTTP 200 responses.

You can exclude HTTP 404 responses with:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/user-agents.txt \
  -H "User-Agent: FUZZ" \
  -fc 404
```

Remember:

- Matchers select responses.
- Filters exclude responses.
- Neither one proves that a particular header caused a security issue.

## 12. Saving Header Fuzzing Results

Save your scan output as JSON:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/user-agents.txt \
  -H "User-Agent: FUZZ" \
  -o results/header-fuzzing.json \
  -of json
```

Inspect the output:

```bash
python -m json.tool results/header-fuzzing.json
```

Record:

- Target URL.
- Header being tested.
- Wordlist.
- Candidate values.
- Response status codes.
- Response sizes.
- Interesting response differences.

## 13. Practical Lab Exercises

Complete the following exercises in order.

### Exercise 1 — User-Agent Fuzzing

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/user-agents.txt \
  -H "User-Agent: FUZZ"
```

Record the number of displayed responses.

### Exercise 2 — Content-Type Fuzzing

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/status \
  -w wordlists/content-types.txt \
  -H "Content-Type: FUZZ"
```

Explain why the results may be identical.

### Exercise 3 — Accept Header Fuzzing

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/status \
  -w wordlists/accept-types.txt \
  -H "Accept: FUZZ"
```

Observe whether the response format changes.

### Exercise 4 — Fixed and Fuzzed Headers

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/user-agents.txt \
  -H "User-Agent: FUZZ" \
  -H "Accept: text/html"
```

Explain which header changes and which remains constant.

### Exercise 5 — Multiple Header Inputs

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/user-agents.txt:AGENT \
  -w wordlists/accept-types.txt:ACCEPT \
  -H "User-Agent: AGENT" \
  -H "Accept: ACCEPT" \
  -mode clusterbomb
```

Calculate the expected number of combinations.

### Exercise 6 — Compare with curl

Send two requests:

```bash
curl -i http://127.0.0.1:8000/
```

```bash
curl -i \
  -H "User-Agent: FFUF-Master-Academy" \
  http://127.0.0.1:8000/
```

Compare their responses.

### Exercise 7 — Save Results

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/user-agents.txt \
  -H "User-Agent: FUZZ" \
  -o results/header-fuzzing-exercise.json \
  -of json
```

Inspect the JSON file.

## 14. Lab Report

Create:

```text
reports/header-fuzzing.md
```

Use this structure:

```markdown
# Header Fuzzing Report

## 1. Environment
- Target:
- FFUF version:
- Operating system:

## 2. Headers Tested
- User-Agent:
- Content-Type:
- Accept:

## 3. Wordlists
- User-Agent wordlist:
- Content-Type wordlist:
- Accept wordlist:

## 4. Scan Configuration
- Target URL:
- Fuzzing positions:
- Matcher:
- Filters:
- Input mode:

## 5. Results
- Total candidates:
- Responses displayed:
- Status codes:
- Response differences:

## 6. Manual Validation
- Baseline response:
- Modified-header response:
- Important observations:

## 7. Conclusion
- Which headers were tested?
- Did any response behavior change?
- What additional validation would be necessary?
```

## 15. Common Mistakes

### Mistake 1 — Putting FUZZ in the Wrong Location

If you intend to fuzz a header value, place the keyword inside the header definition.

Correct:

```bash
-H "User-Agent: FUZZ"
```

### Mistake 2 — Forgetting the Header Name

A header requires a name and a value.

Correct:

```bash
-H "Accept: application/json"
```

### Mistake 3 — Changing Multiple Variables Without a Plan

If multiple headers change simultaneously, it can become difficult to determine which change caused a response difference.

Start with one variable at a time.

### Mistake 4 — Assuming Header Changes Must Affect Responses

Applications may ignore certain headers.

Identical responses are a valid experimental result.

### Mistake 5 — Misinterpreting Response Differences

A different response does not automatically prove a vulnerability.

Investigate the behavior and validate it against the application's intended design.

### Mistake 6 — Ignoring the Request Method and Body

Some headers only become meaningful in particular request contexts.

For example, `Content-Type` is especially relevant when a request contains a body.

## 16. Knowledge Check

1. What is HTTP header fuzzing?
2. What does the `-H` option do?
3. Can FFUF fuzz a header without placing `FUZZ` in the URL?
4. What information does the User-Agent header communicate?
5. What is the purpose of the Accept header?
6. What does Content-Type describe?
7. Why might changing a header produce identical responses?
8. How can you keep one header fixed while fuzzing another?
9. How can named wordlists be used to fuzz multiple headers?
10. Why should you compare responses with a baseline?
11. Does a changed response automatically prove a vulnerability?
12. Why is manual validation important?

## 17. Key Takeaways

- HTTP headers communicate additional request information.
- FFUF uses `-H` to define request headers.
- The `FUZZ` keyword can be placed inside a header value.
- Named wordlists support multiple header input positions.
- One header can be fuzzed while other headers remain fixed.
- Header behavior depends on the application's implementation.
- Identical responses are valid observations.
- Matchers and filters help organize response results.
- Response differences require investigation and validation.
- JSON output preserves results for later analysis.

## 18. Next Lesson

**45 - Cookie Fuzzing**

In the next lesson, you will explore cookie fuzzing.

You will learn how to:

- Understand HTTP cookies.
- Use the `-b` option.
- Place `FUZZ` inside cookie values.
- Test session-related cookie behavior in a local lab.
- Compare responses with different cookie values.
- Analyze and preserve scan results.

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>