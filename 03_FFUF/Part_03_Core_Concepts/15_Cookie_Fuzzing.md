# 15 - Cookie Fuzzing

> **FFUF Master Academy — Part 03: Core Concepts**

## 1. Introduction

Cookies are small pieces of data stored by web browsers and sent to servers through HTTP requests.

Web applications commonly use cookies to maintain session information, remember preferences, and support application functionality.

Examples include:

- Session identifiers.
- Authentication-related state.
- Language preferences.
- User interface settings.
- Shopping cart identifiers.
- Application-specific tracking values.

Cookie fuzzing involves testing different cookie values and observing how the application responds.

FFUF supports cookie manipulation through the `-b` option and can inject wordlist values into cookie fields using the `FUZZ` keyword.

This lesson explores cookie fundamentals, request cookie structure, FFUF cookie configuration, and practical testing workflows.

All examples use local or explicitly authorized applications. Never use real users' session cookies or credentials without explicit authorization.

## 2. Understanding HTTP Cookies

An HTTP cookie is a name-value pair associated with a website.

Example:

```http
Cookie: sessionid=abc123
```

In this example:

| Component | Value |
|---|---|
| Cookie name | `sessionid` |
| Cookie value | `abc123` |

The browser sends cookies to the server through the `Cookie` request header.

Example HTTP request:

```http
GET /dashboard HTTP/1.1
Host: example.local
Cookie: sessionid=abc123
User-Agent: Mozilla/5.0
```

The server can use the cookie to identify or maintain application state.

## 3. Common Cookie Types

Cookies can serve different purposes depending on the application.

### 3.1 Session Cookies

Session cookies are commonly used to associate requests with an application session.

Example:

```http
Cookie: sessionid=abc123
```

The server may use the value to retrieve session-related information.

### 3.2 Authentication-Related Cookies

Some applications use cookies to maintain authentication state.

Example:

```http
Cookie: auth_token=example-token
```

The actual security properties depend on how the application generates, validates, stores, and expires the token.

### 3.3 Preference Cookies

Preference cookies can store user interface settings.

Example:

```http
Cookie: language=en
```

Other examples include:

```http
Cookie: theme=dark
```

### 3.4 Application-Specific Cookies

Applications can define custom cookies for their own functionality.

Example:

```http
Cookie: cart_id=cart-1001
```

There is no universal naming convention for application-specific cookies.

## 4. Cookie Structure

A request can contain multiple cookies in the same `Cookie` header.

Example:

```http
Cookie: sessionid=abc123; language=en; theme=dark
```

The general structure is:

```text
Cookie: name1=value1; name2=value2; name3=value3
```

Each cookie is separated by a semicolon.

It is important to distinguish between the request `Cookie` header and the response `Set-Cookie` header.

### 4.1 Cookie Request Header

The browser sends stored cookies to the server:

```http
Cookie: sessionid=abc123
```

### 4.2 Set-Cookie Response Header

The server can instruct the browser to store or update a cookie:

```http
Set-Cookie: sessionid=abc123; HttpOnly; Secure; SameSite=Lax
```

Common cookie attributes include:

| Attribute | Purpose |
|---|---|
| `Expires` | Specifies an expiration date |
| `Max-Age` | Specifies a maximum lifetime |
| `Domain` | Controls the cookie's domain scope |
| `Path` | Controls the cookie's path scope |
| `Secure` | Restricts transmission to secure connections |
| `HttpOnly` | Prevents access through ordinary browser JavaScript APIs |
| `SameSite` | Controls cross-site cookie sending behavior |

These attributes are generally supplied through `Set-Cookie`. They are not sent as attributes in the ordinary request `Cookie` header.

## 5. What Is Cookie Fuzzing?

Cookie fuzzing tests different values inside HTTP request cookies.

Instead of changing the URL or a request header such as `User-Agent`, the tester changes a cookie value.

Consider:

```http
GET /dashboard HTTP/1.1
Host: example.local
Cookie: sessionid=FUZZ
```

The `FUZZ` keyword represents the injection point.

Example wordlist:

```text
abc123
test-session
guest-session
invalid-session
```

FFUF substitutes each value into the cookie.

Conceptually, the generated requests include:

```http
Cookie: sessionid=abc123
```

```http
Cookie: sessionid=test-session
```

```http
Cookie: sessionid=guest-session
```

The objective is to observe how the application responds to different cookie values.

## 6. The -b Option

FFUF provides the `-b` option to specify cookies.

Basic syntax:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/dashboard \
  -b "cookie_name=cookie_value"
```

Example:

```bash
ffuf \
  -w sessions.txt \
  -u http://127.0.0.1:8000/dashboard \
  -b "sessionid=FUZZ"
```

Example `sessions.txt`:

```text
session-a
session-b
session-c
invalid-session
```

FFUF uses each wordlist entry as the value of `sessionid`.

### 6.1 Fuzzing a Single Cookie

Example:

```bash
ffuf \
  -w values.txt \
  -u http://127.0.0.1:8000/ \
  -b "theme=FUZZ"
```

This tests different values for the `theme` cookie.

### 6.2 Keeping Other Cookies Fixed

A request can contain multiple cookies.

Example:

```bash
ffuf \
  -w sessions.txt \
  -u http://127.0.0.1:8000/dashboard \
  -b "sessionid=FUZZ; language=en; theme=dark"
```

Only the `sessionid` value changes. The other cookie values remain fixed.

This is useful when investigating one cookie while keeping the rest of the request consistent.

## 7. Fuzzing Multiple Cookies

Multiple cookie values can be tested using named input sources.

Example:

```bash
ffuf \
  -w sessions.txt:SESSION \
  -w languages.txt:LANG \
  -u http://127.0.0.1:8000/dashboard \
  -b "sessionid=SESSION; language=LANG"
```

Example `sessions.txt`:

```text
session-a
session-b
session-c
```

Example `languages.txt`:

```text
en
tr
de
```

The input sources are associated with their respective cookie fields.

| Input Source | Keyword | Cookie |
|---|---|---|
| `sessions.txt` | `SESSION` | `sessionid` |
| `languages.txt` | `LANG` | `language` |

The selected multiple-wordlist mode determines how the inputs are combined.

Clusterbomb, Pitchfork, and Sniper are covered in Part 04.

## 8. Cookie Fuzzing and Application Behavior

Applications may use cookies to control different behaviors.

For example, consider a preference cookie:

```http
Cookie: theme=dark
```

Changing the value may influence the returned interface.

Possible responses:

| Cookie Value | Possible Behavior |
|---|---|
| `dark` | Dark interface |
| `light` | Light interface |
| `system` | Follow system preference |
| `unknown` | Default behavior |

A session cookie may produce different behavior:

| Cookie Value | Possible Behavior |
|---|---|
| Valid session | Authenticated session |
| Expired session | Session expiration |
| Invalid session | Authentication failure |
| Missing session | Unauthenticated access |

These are illustrative examples. Actual behavior depends on the application's implementation.

## 9. Analyzing Cookie Fuzzing Results

Cookie fuzzing should focus on differences in application behavior.

Useful response characteristics include:

- HTTP status code.
- Response size.
- Response words.
- Response lines.
- Response time.
- Redirect behavior.
- Response headers.

Example:

| Cookie Value | Status | Size |
|---|---:|---:|
| `invalid-a` | 302 | 180 |
| `invalid-b` | 302 | 180 |
| `guest-session` | 200 | 1450 |
| `expired-session` | 302 | 180 |

The different response from `guest-session` may indicate different application behavior.

It should be investigated further.

### 9.1 Status Code Differences

Use `-mc` to match selected status codes:

```bash
ffuf \
  -w sessions.txt \
  -u http://127.0.0.1:8000/dashboard \
  -b "sessionid=FUZZ" \
  -mc 200,302,401,403
```

### 9.2 Filtering Status Codes

Use `-fc` to filter specific status codes:

```bash
ffuf \
  -w sessions.txt \
  -u http://127.0.0.1:8000/dashboard \
  -b "sessionid=FUZZ" \
  -fc 302
```

### 9.3 Filtering by Response Size

Use `-fs` to filter responses with a particular size:

```bash
ffuf \
  -w sessions.txt \
  -u http://127.0.0.1:8000/dashboard \
  -b "sessionid=FUZZ" \
  -fs 180
```

Matchers and filters are explored in detail in Part 04.

## 10. Cookie Security Attributes

Cookie security attributes are important when evaluating application session management.

### 10.1 Secure

The `Secure` attribute restricts the cookie to secure transport.

Example:

```http
Set-Cookie: sessionid=abc123; Secure
```

### 10.2 HttpOnly

The `HttpOnly` attribute prevents ordinary client-side JavaScript from reading the cookie through browser cookie APIs.

Example:

```http
Set-Cookie: sessionid=abc123; HttpOnly
```

### 10.3 SameSite

The `SameSite` attribute controls when browsers send cookies in cross-site contexts.

Common values:

- `Strict`
- `Lax`
- `None`

Example:

```http
Set-Cookie: sessionid=abc123; Secure; HttpOnly; SameSite=Lax
```

### 10.4 Important Distinction

FFUF cookie fuzzing changes values sent in requests.

It does not automatically evaluate whether the server sets appropriate cookie security attributes.

To inspect those attributes, examine the application's response headers.

## 11. A Structured Cookie Fuzzing Workflow

A practical workflow can be divided into stages.

### Stage 1 — Identify the Cookie

Determine which cookie is relevant to the authorized testing objective.

Example:

```text
sessionid
```

### Stage 2 — Prepare an Input Wordlist

Create `sessions.txt`:

```text
session-a
session-b
guest-session
invalid-session
```

Use test values created specifically for the lab.

### Stage 3 — Define the Injection Point

Use:

```bash
-b "sessionid=FUZZ"
```

### Stage 4 — Execute the Test

```bash
ffuf \
  -w sessions.txt \
  -u http://127.0.0.1:8000/dashboard \
  -b "sessionid=FUZZ"
```

### Stage 5 — Analyze Responses

Compare status codes, response sizes, redirects, and other available information.

### Stage 6 — Verify the Behavior

Investigate meaningful differences using the authorized application and test accounts.

### Stage 7 — Document Findings

Record the cookie name, tested values, observed responses, and verification status.

Never include real session identifiers or authentication tokens in public reports.

## 12. Common Mistakes

### 12.1 Confusing -b with -H

FFUF provides dedicated cookie handling through `-b`.

Cookie option:

```bash
-b "sessionid=FUZZ"
```

Equivalent request-header concept:

```bash
-H "Cookie: sessionid=FUZZ"
```

For ordinary cookie fuzzing, using `-b` makes the intention clearer.

### 12.2 Forgetting the Cookie Name

Incorrect:

```bash
-b "FUZZ"
```

Correct:

```bash
-b "sessionid=FUZZ"
```

The cookie must have a name and value.

### 12.3 Replacing the Wrong Cookie

When a request contains several cookies, ensure that the intended cookie contains the fuzzing keyword.

Example:

```bash
-b "sessionid=FUZZ; language=en"
```

### 12.4 Treating Every Different Response as a Vulnerability

Different cookie values may produce different application behavior without indicating a security issue.

Verify the behavior before drawing conclusions.

### 12.5 Using Real Session Cookies in Wordlists

Real session identifiers are sensitive authentication material.

Do not place real users' session tokens in wordlists, commit them to repositories, or expose them in reports.

Use controlled test sessions.

### 12.6 Ignoring Cookie Expiration

A cookie value may represent an expired session.

A redirect or authentication failure may be expected behavior rather than an application defect.

## 13. Practical Lab

Use a local application with test accounts and controlled session cookies.

### Task 1 — Basic Cookie Fuzzing

Create `sessions.txt`:

```text
session-a
session-b
guest-session
invalid-session
```

Run:

```bash
ffuf \
  -w sessions.txt \
  -u http://127.0.0.1:8000/dashboard \
  -b "sessionid=FUZZ"
```

Answer:

1. What does `-b` specify?
2. What does `FUZZ` represent?
3. Which cookie value is changed?
4. Which response characteristics differ?

### Task 2 — Preference Cookie Fuzzing

Create `themes.txt`:

```text
dark
light
system
unknown
```

Run:

```bash
ffuf \
  -w themes.txt \
  -u http://127.0.0.1:8000/ \
  -b "theme=FUZZ"
```

Answer:

1. What does the `theme` cookie represent?
2. Does the application respond differently?
3. Which response characteristics help identify changes?

### Task 3 — Multiple Cookies

Create `languages.txt`:

```text
en
tr
de
```

Run:

```bash
ffuf \
  -w sessions.txt:SESSION \
  -w languages.txt:LANG \
  -u http://127.0.0.1:8000/dashboard \
  -b "sessionid=SESSION; language=LANG"
```

Answer:

1. Which wordlist controls the session cookie?
2. Which wordlist controls the language cookie?
3. Why are named keywords useful?
4. Which multiple-wordlist modes can be used?

### Task 4 — Response Filtering

Run:

```bash
ffuf \
  -w sessions.txt \
  -u http://127.0.0.1:8000/dashboard \
  -b "sessionid=FUZZ" \
  -fc 302
```

Answer:

1. What does `-fc` do?
2. Which responses are excluded?
3. Why should the baseline response be understood before filtering?

### Task 5 — Inspect Cookie Security Attributes

Using your local application, inspect a response containing `Set-Cookie`.

Example:

```http
Set-Cookie: sessionid=example; Secure; HttpOnly; SameSite=Lax
```

Identify:

1. Whether `Secure` is present.
2. Whether `HttpOnly` is present.
3. Which `SameSite` value is configured.
4. What each attribute contributes.

### Task 6 — Write a Cookie Testing Report

Document:

- Testing objective.
- Cookie name.
- Input wordlist.
- FFUF command.
- Response differences.
- Cookie security attributes.
- Verification results.

Use only synthetic or lab-generated cookie values.

## 14. Key Takeaways

- Cookies are used to maintain application state and store client-related information.
- The browser sends cookies through the HTTP `Cookie` request header.
- The server can create cookies using the `Set-Cookie` response header.
- FFUF provides the `-b` option for cookie configuration.
- The `FUZZ` keyword can be inserted into a cookie value.
- Multiple cookies can be included in one request.
- Multiple input sources can control different cookie values.
- Response differences can reveal application-specific behavior.
- `Secure`, `HttpOnly`, and `SameSite` are important cookie security attributes.
- Cookie fuzzing does not automatically evaluate cookie security configuration.
- Real session identifiers must be treated as sensitive authentication material.
- All testing should use controlled sessions and authorized targets.

## 15. Next Lesson

In the next lesson, we will examine **Request Body Fuzzing**.

Topics will include:

- HTTP request bodies.
- GET and POST request differences.
- Form-encoded data.
- JSON request bodies.
- The `-d` option.
- Content-Type considerations.
- Practical request body fuzzing workflows.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official README](https://github.com/ffuf/ffuf/blob/master/README.md)
- [FFUF Official Wiki — CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [RFC 6265 — HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265)
- [RFC 6265bis — Cookies: HTTP State Management Mechanism](https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/)
- [MDN — HTTP Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>