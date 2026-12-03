# 45 - Cookie Fuzzing

> **FFUF Master Academy — Part 05: Practical Labs**

## 1. Introduction

HTTP cookies allow web applications to store and receive information associated with a client.

They are commonly used for:

- Session management.
- Authentication state.
- User preferences.
- Shopping cart information.
- Application-specific settings.
- Tracking and personalization.

Cookie fuzzing uses FFUF to test different cookie values and observe how an application responds.

In this lesson, you will learn how to:

- Understand the role of HTTP cookies.
- Use FFUF's `-b` option.
- Place the `FUZZ` keyword inside cookie values.
- Test different cookie values.
- Compare responses and identify behavioral differences.
- Save and analyze scan results.

All exercises use the local academy environment:

```text
http://127.0.0.1:8000
```

Only test systems you own or have explicit authorization to assess.

## 2. Understanding HTTP Cookies

A cookie is a small piece of data that a server can ask a browser to store.

The browser can send that cookie back to the server in subsequent requests.

Example response header:

```http
HTTP/1.1 200 OK
Set-Cookie: session_id=abc123; HttpOnly; Path=/
```

Example request header:

```http
GET /dashboard HTTP/1.1
Host: 127.0.0.1:8000
Cookie: session_id=abc123
```

The `Cookie` request header carries cookie names and values.

A server may use the supplied value to identify a session or retrieve application-specific state.

### 2.1 Cookie Structure

A cookie generally has a name and a value:

```text
session_id=abc123
```

Where:

| Component | Example | Meaning |
|---|---|---|
| Cookie name | `session_id` | Identifies the cookie |
| Cookie value | `abc123` | Contains the stored value |

A request can contain multiple cookies:

```http
Cookie: session_id=abc123; theme=dark; language=en
```

The browser sends them together in the Cookie header.

## 3. Understanding Cookie Fuzzing

Cookie fuzzing tests different values in a cookie while keeping the rest of the request controlled.

Consider:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8000
Cookie: session_id=FUZZ
```

FFUF replaces `FUZZ` with values from a wordlist.

For example:

```text
guest
user
admin
test
invalid
```

The resulting requests contain different cookie values.

The application may:

- Accept the cookie.
- Reject the cookie.
- Ignore the cookie.
- Return an authentication response.
- Change application behavior.

The exact result depends on how the target application implements cookie handling.

## 4. Preparing the Lab

Start the local server:

```bash
python targets/lab_server.py
```

Open another terminal and navigate to the academy directory.

Check connectivity:

```bash
curl -i http://127.0.0.1:8000/
```

Inspect the response headers:

```bash
curl -i http://127.0.0.1:8000/login
```

Look for `Set-Cookie` headers.

The academy sample server does not implement a complete authentication or session-management system. It is therefore suitable for learning request construction and input substitution, but it does not provide real session-validation behavior.

## 5. Creating a Cookie Wordlist

Create:

```text
wordlists/cookie-values.txt
```

Example contents:

```text
guest
user
admin
test
anonymous
invalid
```

These are controlled test values.

For a real authorized assessment, cookie candidates should be based on the application's documented behavior or test environment.

Do not use real users' session tokens as a fuzzing wordlist.

## 6. Using the `-b` Option

FFUF provides the `-b` option to specify cookies.

Basic syntax:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/cookie-values.txt \
  -b "session_id=FUZZ"
```

FFUF replaces `FUZZ` with each wordlist entry.

Conceptually, it sends requests containing:

```http
Cookie: session_id=guest
```

```http
Cookie: session_id=user
```

```http
Cookie: session_id=admin
```

The URL remains unchanged. The fuzzing position is inside the cookie value.

### 6.1 Understanding the Command

| Argument | Purpose |
|---|---|
| `-u` | Specifies the target URL |
| `-w` | Specifies the wordlist |
| `-b` | Defines the cookie |
| `FUZZ` | Marks the value to replace |

This is the basic pattern for cookie fuzzing.

## 7. Fuzzing Different Cookie Names

Applications may use different cookie names.

Examples:

```text
session_id
session
auth_token
user
language
theme
```

You can test a cookie name as a fixed part of the request while fuzzing its value.

For example:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/cookie-values.txt \
  -b "theme=FUZZ"
```

This tests different values for the `theme` cookie.

The sample server may ignore this cookie. Identical responses are therefore a valid result.

## 8. Using Named Wordlists

Named wordlists allow you to use a descriptive keyword instead of the default `FUZZ`.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/cookie-values.txt:COOKIE \
  -b "session_id=COOKIE"
```

The `COOKIE` keyword identifies the input position.

This becomes particularly useful when a request contains multiple fuzzing positions.

## 9. Testing Multiple Cookies

A request may contain multiple cookies.

Example:

```http
Cookie: session_id=abc123; theme=dark
```

You can fuzz one cookie while keeping the other fixed:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/cookie-values.txt \
  -b "session_id=FUZZ; theme=dark"
```

In this example:

- `session_id` changes with each candidate.
- `theme` remains `dark`.

This helps isolate the effect of one cookie value.

### 9.1 Fuzzing Two Cookie Values

You can also test two cookie values using named wordlists:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/cookie-values.txt:SESSION \
  -w wordlists/cookie-values.txt:THEME \
  -b "session_id=SESSION; theme=THEME" \
  -mode clusterbomb
```

Clusterbomb tests every combination.

If the first wordlist contains 6 entries and the second also contains 6 entries:

\[
N = 6 \times 6 = 36
\]

The request count grows as additional input sources are introduced.

Use this approach only when testing combinations is relevant to your objective.

## 10. Comparing Cookie Responses

Start with a request that does not include a cookie:

```bash
curl -i http://127.0.0.1:8000/
```

Then send a request with a custom cookie:

```bash
curl -i \
  -b "session_id=test" \
  http://127.0.0.1:8000/
```

Compare:

- HTTP status.
- Response body.
- Response size.
- Response headers.
- Redirect behavior.

The local academy server does not implement session validation for this exercise.

Therefore, the two responses may be identical.

This is expected and demonstrates an important principle: a request can contain a cookie without the application necessarily using it.

## 11. Understanding Authentication Cookies

Authentication cookies often contain session identifiers or tokens.

A typical session-based application may:

1. Authenticate a user.
2. Generate a session identifier.
3. Send the identifier in a `Set-Cookie` response header.
4. Receive the cookie in subsequent requests.
5. Validate the session on the server.
6. Associate the request with the authenticated user.

Cookie fuzzing can help examine how an authorized test application handles different cookie values.

However, changing a cookie does not automatically bypass authentication.

A valid security assessment requires understanding the application's session-validation process and verifying behavior in a controlled environment.

## 12. Important Cookie Security Attributes

Cookie attributes influence how browsers handle cookies.

| Attribute | Purpose |
|---|---|
| `Secure` | Restricts cookie transmission to secure connections |
| `HttpOnly` | Prevents ordinary JavaScript access through browser cookie APIs |
| `SameSite` | Controls cross-site cookie sending behavior |
| `Path` | Restricts the URL paths where a cookie is sent |
| `Domain` | Controls the hosts for which a cookie is valid |
| `Expires` | Defines an expiration date |
| `Max-Age` | Defines the cookie lifetime in seconds |

Example:

```http
Set-Cookie: session_id=abc123; Secure; HttpOnly; SameSite=Lax; Path=/
```

These attributes are part of cookie security analysis, although the `-b` option primarily supplies cookie values in requests.

## 13. Matchers and Filters

You can use FFUF matchers and filters during cookie fuzzing.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/cookie-values.txt \
  -b "session_id=FUZZ" \
  -mc 200
```

This selects HTTP 200 responses.

To exclude HTTP 404 responses:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/cookie-values.txt \
  -b "session_id=FUZZ" \
  -fc 404
```

Remember:

- Matchers select responses.
- Filters exclude responses.
- Neither option independently confirms that a cookie is valid.

## 14. Saving Cookie Fuzzing Results

Save the output in JSON format:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/cookie-values.txt \
  -b "session_id=FUZZ" \
  -o results/cookie-fuzzing.json \
  -of json
```

Inspect the result:

```bash
python -m json.tool results/cookie-fuzzing.json
```

Record:

- Target URL.
- Cookie name.
- Wordlist.
- Candidate values.
- HTTP status codes.
- Response sizes.
- Interesting response differences.

**Sensitive data warning:** Do not place real authentication cookies, session tokens, or private user data in public reports or repositories. Use synthetic lab values.

## 15. Practical Lab Exercises

Complete these exercises in order.

### Exercise 1 — Basic Cookie Fuzzing

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/cookie-values.txt \
  -b "session_id=FUZZ"
```

Observe the generated requests and responses.

### Exercise 2 — Fuzz a Different Cookie

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/cookie-values.txt \
  -b "theme=FUZZ"
```

Compare the results with Exercise 1.

### Exercise 3 — Use a Named Keyword

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/cookie-values.txt:COOKIE \
  -b "session_id=COOKIE"
```

Explain why a named keyword can be useful.

### Exercise 4 — Keep One Cookie Fixed

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/cookie-values.txt \
  -b "session_id=FUZZ; theme=dark"
```

Identify which cookie changes and which remains constant.

### Exercise 5 — Compare with curl

Send a request without a cookie:

```bash
curl -i http://127.0.0.1:8000/
```

Then send one with a cookie:

```bash
curl -i \
  -b "session_id=test" \
  http://127.0.0.1:8000/
```

Record the differences.

### Exercise 6 — Test Two Cookie Inputs

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/cookie-values.txt:SESSION \
  -w wordlists/cookie-values.txt:THEME \
  -b "session_id=SESSION; theme=THEME" \
  -mode clusterbomb
```

Calculate the expected request count.

### Exercise 7 — Save Results

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/cookie-values.txt \
  -b "session_id=FUZZ" \
  -o results/cookie-fuzzing-exercise.json \
  -of json
```

Inspect the JSON output.

## 16. Lab Report

Create:

```text
reports/cookie-fuzzing.md
```

Use this structure:

```markdown
# Cookie Fuzzing Report

## 1. Environment
- Target:
- FFUF version:
- Operating system:

## 2. Cookie Configuration
- Cookie name:
- Cookie purpose:
- Fuzzing position:

## 3. Wordlist
- Wordlist file:
- Number of candidates:
- Example values:

## 4. Scan Configuration
- Target URL:
- Input mode:
- Matcher:
- Filters:

## 5. Results
- Total candidates:
- Responses displayed:
- Status codes:
- Response differences:

## 6. Manual Validation
- Request without cookie:
- Request with cookie:
- Important observations:

## 7. Conclusion
- Which cookie values were tested?
- Did the application respond differently?
- What additional validation would be necessary?
```

## 17. Common Mistakes

### Mistake 1 — Using `-H` Instead of `-b` Without a Reason

The `-b` option provides a convenient way to define cookies.

Although cookies are transmitted through the Cookie request header, use the dedicated option when it fits the task.

### Mistake 2 — Forgetting the Cookie Name

A cookie requires a name and a value.

Correct:

```bash
-b "session_id=FUZZ"
```

### Mistake 3 — Fuzzing Multiple Cookies Without Understanding the Input Mode

When multiple positions are used, select the appropriate mode and calculate the request count.

### Mistake 4 — Assuming a Cookie Is an Authentication Token

Not every cookie represents an authenticated session.

Some cookies only store preferences or application settings.

### Mistake 5 — Treating Identical Responses as a Failed Lab

An application may ignore the tested cookie.

Identical responses are valid experimental observations.

### Mistake 6 — Exposing Real Session Values

Session identifiers and authentication tokens are sensitive.

Use synthetic values in lab exercises and keep real credentials out of reports and repositories.

## 18. Knowledge Check

1. What is an HTTP cookie?
2. What is the difference between a cookie name and its value?
3. What does the `-b` option do?
4. Can `FUZZ` be placed inside a cookie value?
5. Why might an application ignore a supplied cookie?
6. How can you fuzz one cookie while keeping another fixed?
7. What is the purpose of a session cookie?
8. What does the `HttpOnly` attribute do?
9. What does the `Secure` attribute do?
10. Why should real session tokens not be stored in public reports?
11. Does a changed response automatically prove authentication bypass?
12. Why is manual validation important?

## 19. Key Takeaways

- Cookies carry application-specific information between clients and servers.
- The `-b` option defines cookies in FFUF requests.
- The `FUZZ` keyword can be placed inside cookie values.
- Named wordlists support multiple cookie input positions.
- Fixed cookie values can be combined with fuzzed values.
- Applications may ignore cookies that they do not use.
- Session cookies can participate in authentication and session management.
- Cookie attributes influence browser behavior and security.
- Matchers and filters help organize response results.
- Real session tokens and authentication cookies must be protected.
- Manual validation is necessary before drawing security conclusions.

## 20. Next Lesson

**46 - POST and Request Body Fuzzing**

In the next lesson, you will explore fuzzing inside HTTP request bodies.

You will learn how to:

- Understand POST requests.
- Use the `-d` option.
- Place `FUZZ` inside request bodies.
- Test form-encoded data.
- Understand the relationship between request bodies and Content-Type.
- Analyze and save request-body fuzzing results.

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>