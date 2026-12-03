# Lab 13 — Cookie Fuzzing

## 1. Lab Overview

In this lab, you will learn how to fuzz HTTP cookies using FFUF.

Cookies are small pieces of data stored by a browser and sent to a web server through HTTP requests.

Web applications commonly use cookies to maintain session state, remember user preferences, identify clients, and support application functionality.

For example:

```http
GET /dashboard HTTP/1.1
Host: example.com
Cookie: session=abc123; theme=dark
```

The `Cookie` header contains two cookie values:

| Cookie | Value |
|---|---|
| `session` | `abc123` |
| `theme` | `dark` |

FFUF can replace cookie values using the `FUZZ` keyword.

This allows you to investigate how an application responds to different cookie values without manually sending every request.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand HTTP cookies.
- Distinguish cookies from HTTP request headers.
- Understand session-related cookies.
- Use FFUF's `-b` option.
- Fuzz individual cookie values.
- Fuzz multiple cookie values.
- Work with custom keywords.
- Establish response baselines.
- Recognize misleading response differences.
- Verify candidate behavior using curl.
- Save and document results.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| Wordlist | `wordlists/output-lab.txt` |
| HTTP method | GET |
| Fuzzing location | Cookie header |
| Target type | Local training application |

**Authorization requirement:** Perform these exercises only against systems you own or have explicit permission to assess. Use synthetic cookie values and never test against real users' sessions.

---

## 2. Understanding HTTP Cookies

Cookies allow a web application to store information on a client and receive that information in subsequent requests.

A server can send a cookie through the `Set-Cookie` response header.

Example:

```http
HTTP/1.1 200 OK
Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Lax
```

The browser may subsequently include the cookie in requests:

```http
GET /dashboard HTTP/1.1
Host: example.com
Cookie: session=abc123
```

### Cookie Lifecycle

A simplified cookie lifecycle:

1. The client sends an HTTP request.
2. The server responds with a `Set-Cookie` header.
3. The browser stores the cookie according to its attributes.
4. The browser sends the cookie in applicable subsequent requests.
5. The server processes the cookie value.

### Cookie-Related Headers

| Header | Direction | Purpose |
|---|---|---|
| `Set-Cookie` | Server to client | Instructs the client to store a cookie. |
| `Cookie` | Client to server | Sends stored cookie values. |

**Important:** FFUF's cookie fuzzing changes the request-side `Cookie` header. It does not automatically create a browser session or reproduce a complete authentication workflow.

---

## 3. Common Cookie Types

Web applications use cookies for different purposes.

| Cookie Type | Typical Purpose |
|---|---|
| Session Cookie | Associates requests with a session. |
| Authentication Cookie | Represents an authenticated state or credential. |
| Preference Cookie | Stores user preferences. |
| Tracking Cookie | Supports analytics or tracking. |
| CSRF-Related Cookie | May participate in cross-site request forgery defenses. |
| Language Cookie | Stores a preferred language. |

Examples:

```http
Cookie: session=abc123
```

```http
Cookie: theme=dark
```

```http
Cookie: language=en
```

```http
Cookie: tracking_id=xyz789
```

These examples illustrate cookie formats. Their actual behavior depends on the application.

### Cookie Attributes

Attributes are generally supplied through `Set-Cookie`.

| Attribute | Purpose |
|---|---|
| `Secure` | Restricts cookie transmission to secure connections. |
| `HttpOnly` | Prevents ordinary JavaScript access through `document.cookie`. |
| `SameSite` | Controls cross-site cookie sending behavior. |
| `Domain` | Defines the domain scope. |
| `Path` | Defines the URL path scope. |
| `Expires` | Specifies an expiration date. |
| `Max-Age` | Specifies a lifetime in seconds. |

These attributes are important when assessing cookie security, but this lab focuses on fuzzing cookie values.

---

## 4. Understanding FFUF Cookie Fuzzing

FFUF provides the `-b` option to specify cookies.

Basic syntax:

```bash
ffuf \
  -w wordlists/output-lab.txt \
  -u http://127.0.0.1:8000/ \
  -b "session=FUZZ"
```

FFUF replaces `FUZZ` with each wordlist entry.

### Command Breakdown

| Option | Description |
|---|---|
| `-w` | Specifies the wordlist. |
| `-u` | Defines the target URL. |
| `-b` | Specifies the Cookie header. |
| `FUZZ` | Identifies the cookie value insertion point. |

Suppose the wordlist contains:

```text
admin
dashboard
api
login
unknown
```

FFUF generates requests similar to:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8000
Cookie: session=admin
```

```http
GET / HTTP/1.1
Host: 127.0.0.1:8000
Cookie: session=dashboard
```

Only the session cookie value changes.

### Alternative: Using the Header Option

You can also provide a Cookie header through `-H`:

```bash
ffuf \
  -w wordlists/output-lab.txt \
  -u http://127.0.0.1:8000/ \
  -H "Cookie: session=FUZZ"
```

Both approaches can define the request cookie.

For cookie-specific exercises, `-b` makes the command easier to read.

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

For cookie-specific exercises, create a dedicated wordlist:

```text
wordlists/cookie-values.txt
```

Example contents:

```text
admin
user
guest
test
invalid
```

These are synthetic values for local testing. They are not real session credentials.

---

## 6. Inspecting Cookie Behavior Manually

Before fuzzing cookies, inspect the application's normal response.

Run:

```bash
curl -i http://127.0.0.1:8000/
```

Look for:

- `Set-Cookie` response headers.
- HTTP status code.
- Response size.
- Response body.
- Redirect behavior.

If the application does not issue cookies, that is an important observation.

### Sending a Custom Cookie

Use curl to send a synthetic cookie:

```bash
curl -i \
  -b "session=academy-test" \
  http://127.0.0.1:8000/
```

Alternatively:

```bash
curl -i \
  -H "Cookie: session=academy-test" \
  http://127.0.0.1:8000/
```

Compare the result with the request that does not contain a cookie.

### What Should You Observe?

- Does the status code change?
- Does the response body change?
- Does the server return a redirect?
- Does the application issue another cookie?
- Does the response remain identical?

A cookie being sent does not prove that the application recognizes it.

---

## 7. Establishing a Baseline

A baseline helps determine how the application responds to an ordinary or invalid cookie value.

Send a request with an obviously synthetic value:

```bash
curl -i \
  -b "session=invalid-session-98765" \
  http://127.0.0.1:8000/
```

Record:

- HTTP status.
- Response size.
- Response body.
- Response headers.
- Redirect behavior.

Now test another value:

```bash
curl -i \
  -b "session=admin" \
  http://127.0.0.1:8000/
```

Compare both responses.

### Why Is This Important?

Suppose both requests return:

```text
Status: 200
Size: 1200
```

This does not establish that `session=admin` is valid.

The application may ignore the cookie entirely.

A meaningful cookie discovery requires evidence that the application processes the cookie differently.

**Local environment limitation:** The training server does not implement a complete authentication or session-management system. These tests demonstrate cookie request construction and response comparison, not successful session identification.

---

## 8. Basic Cookie Value Fuzzing

Now use FFUF to test multiple cookie values.

Run:

```bash
ffuf \
  -w wordlists/cookie-values.txt \
  -u http://127.0.0.1:8000/ \
  -b "session=FUZZ"
```

### Understanding the Request

The cookie name remains constant:

```text
session
```

The value changes:

```text
admin
user
guest
test
invalid
```

FFUF generates a separate request for each candidate.

### Inspecting Results

Compare:

- Status codes.
- Response sizes.
- Word counts.
- Line counts.
- Redirect behavior.
- Response bodies.

Do not treat a response difference as proof of an authenticated session.

A different response may have another explanation, such as application errors or dynamic content.

---

## 9. Fuzzing Preference Cookies

Not all cookies are related to authentication.

Applications may use cookies to store preferences.

For example:

```http
Cookie: theme=dark
```

You can fuzz a preference cookie:

```bash
ffuf \
  -w wordlists/cookie-values.txt \
  -u http://127.0.0.1:8000/ \
  -b "theme=FUZZ"
```

### Example Values

```text
dark
light
default
user
guest
```

### What Should You Investigate?

- Does the response content change?
- Does the application return a different page?
- Does the response include different preference information?
- Does the application ignore the cookie?

This exercise demonstrates that cookie fuzzing is not limited to authentication-related values.

---

## 10. Fuzzing Multiple Cookies

A request can contain multiple cookies.

Example:

```http
Cookie: session=abc123; theme=dark
```

FFUF can fuzz more than one cookie value by using custom keywords.

Example:

```bash
ffuf \
  -w wordlists/cookie-values.txt:SESSION \
  -w wordlists/cookie-values.txt:THEME \
  -u http://127.0.0.1:8000/ \
  -b "session=SESSION; theme=THEME"
```

### Understanding the Command

| Keyword | Cookie | Purpose |
|---|---|---|
| `SESSION` | `session` | Changes the session value. |
| `THEME` | `theme` | Changes the preference value. |

FFUF uses clusterbomb mode by default when multiple wordlists are provided.

If each wordlist contains five entries, the total number of combinations is:

\[
5 \times 5 = 25
\]

Start with small wordlists to avoid generating unnecessary requests.

### Important

Changing two cookie values at once makes it harder to identify which value caused a response difference.

For initial analysis, fuzz one cookie at a time. Use multiple insertion points only when you have a specific reason to investigate their interaction.

---

## 11. Combining Cookies with Other Headers

Cookies can be tested alongside other request headers.

For example:

```bash
ffuf \
  -w wordlists/cookie-values.txt:COOKIE \
  -w wordlists/user-agents.txt:AGENT \
  -u http://127.0.0.1:8000/ \
  -b "session=COOKIE" \
  -H "User-Agent: AGENT"
```

This command changes:

- The session cookie value.
- The User-Agent value.

### Why Test Multiple Components?

Some applications may behave differently depending on multiple request properties.

However, testing several variables simultaneously makes results harder to interpret.

A better initial workflow is:

1. Test the cookie independently.
2. Establish its baseline.
3. Test the other header independently.
4. Compare the results.
5. Combine them only if there is a clear reason.

---

## 12. Cookie Fuzzing and Response Filtering

Suppose every invalid cookie produces a response size of 1200 bytes.

You can filter that response size:

```bash
ffuf \
  -w wordlists/cookie-values.txt \
  -u http://127.0.0.1:8000/ \
  -b "session=FUZZ" \
  -fs 1200
```

The size is illustrative. Measure the actual baseline before applying the filter.

### Matching All Status Codes

```bash
ffuf \
  -w wordlists/cookie-values.txt \
  -u http://127.0.0.1:8000/ \
  -b "session=FUZZ" \
  -mc all
```

### Combining Matching and Filtering

```bash
ffuf \
  -w wordlists/cookie-values.txt \
  -u http://127.0.0.1:8000/ \
  -b "session=FUZZ" \
  -mc all \
  -fs 1200
```

### Important Considerations

- A cookie may produce the same response size but different content.
- Dynamic content can change response sizes.
- A filtered response is not necessarily uninteresting.
- A response that survives filtering is not automatically valid.

Use response filtering to reduce noise, not as a substitute for verification.

---

## 13. Manual Verification with curl

Suppose FFUF reports an interesting response for:

```text
session=admin
```

Repeat the request manually:

```bash
curl -i \
  -b "session=admin" \
  http://127.0.0.1:8000/
```

Compare it with an invalid value:

```bash
curl -i \
  -b "session=invalid-session-98765" \
  http://127.0.0.1:8000/
```

### Verification Checklist

1. Is the response difference reproducible?
2. Does the application return different content?
3. Does the response indicate a different application state?
4. Is the difference caused by the cookie or another request property?
5. Does the application issue a new cookie?
6. Can the behavior be explained by the application's implementation?

### Important Distinction

A cookie value appearing in an HTTP request does not prove that the cookie is valid.

A response difference does not automatically prove authentication bypass or session manipulation.

Verification must be based on the application's actual behavior.

---

## 14. Saving Cookie Fuzzing Results

Save the results in JSON format:

```bash
ffuf \
  -w wordlists/cookie-values.txt \
  -u http://127.0.0.1:8000/ \
  -b "session=FUZZ" \
  -o results/cookie-fuzzing.json \
  -of json
```

Inspect the output.

**Linux:**

```bash
cat results/cookie-fuzzing.json
```

**Windows PowerShell:**

```powershell
Get-Content results/cookie-fuzzing.json
```

### Documenting Findings

| Cookie Name | Tested Value | Status | Response Size | Observation |
|---|---|---|---|---|
| `session` | `admin` | Actual value | Actual value | Record behavior |
| `session` | `guest` | Actual value | Actual value | Record behavior |
| `theme` | `dark` | Actual value | Actual value | Record behavior |

Replace example values with your actual observations.

Do not store real session tokens or authentication cookies in public repositories, screenshots, or training reports.

---

## 15. Common Mistakes

| Mistake | Why It Is a Problem | Recommended Action |
|---|---|---|
| Forgetting `-b` | The cookie is not supplied through the cookie option. | Use `-b` or an explicit Cookie header. |
| Fuzzing the cookie name instead of its value | The wrong insertion point is tested. | Identify the intended cookie field. |
| Assuming a cookie is valid | The application may ignore it. | Compare against an invalid-cookie baseline. |
| Treating HTTP 200 as authentication success | The application may return the same page to everyone. | Verify actual application state. |
| Fuzzing many cookies simultaneously | It becomes difficult to isolate the cause of a response change. | Start with one cookie at a time. |
| Ignoring cookie attributes | Cookie behavior may depend on scope and security attributes. | Inspect `Set-Cookie` headers. |
| Using real session credentials | Sensitive sessions may be exposed or misused. | Use synthetic test values. |
| Filtering without measuring | Interesting results may be removed. | Establish a baseline first. |
| Skipping manual verification | False positives may be reported as discoveries. | Reproduce candidate requests with curl. |
| Assuming the local server has authentication | The training application lacks a complete session system. | Treat exercises as request-construction practice. |

---

## 16. Practical Exercises

Complete these exercises using the local training environment.

### Exercise 1 — Inspect Response Cookies

Run:

```bash
curl -i http://127.0.0.1:8000/
```

Tasks:

- Inspect the response headers.
- Look for `Set-Cookie`.
- Record whether the server issues cookies.
- Explain the difference between `Set-Cookie` and `Cookie`.

### Exercise 2 — Send a Synthetic Cookie

Run:

```bash
curl -i \
  -b "session=academy-test" \
  http://127.0.0.1:8000/
```

Tasks:

- Identify the cookie name.
- Identify the cookie value.
- Compare the response with the request that contains no cookie.

### Exercise 3 — Establish an Invalid-Cookie Baseline

Run:

```bash
curl -i \
  -b "session=invalid-session-98765" \
  http://127.0.0.1:8000/
```

Tasks:

- Record the status code.
- Record the response size.
- Inspect the response body.
- Explain why this value is useful as a baseline.

### Exercise 4 — Perform Basic Cookie Fuzzing

Run:

```bash
ffuf \
  -w wordlists/cookie-values.txt \
  -u http://127.0.0.1:8000/ \
  -b "session=FUZZ"
```

Tasks:

- Identify the insertion point.
- Record response characteristics.
- Compare the results with the baseline.
- Explain why an HTTP 200 response is insufficient confirmation.

### Exercise 5 — Fuzz a Preference Cookie

Run:

```bash
ffuf \
  -w wordlists/cookie-values.txt \
  -u http://127.0.0.1:8000/ \
  -b "theme=FUZZ"
```

Tasks:

- Explain why preference cookies can also be fuzzed.
- Record any response differences.
- Determine whether the application appears to process the cookie.

### Exercise 6 — Fuzz Multiple Cookies

Run:

```bash
ffuf \
  -w wordlists/cookie-values.txt:SESSION \
  -w wordlists/cookie-values.txt:THEME \
  -u http://127.0.0.1:8000/ \
  -b "session=SESSION; theme=THEME"
```

Tasks:

- Identify both custom keywords.
- Explain which cookie each keyword changes.
- Calculate the number of combinations.
- Explain why changing one cookie at a time is easier to analyze.

### Exercise 7 — Apply Response Filtering

Assume your baseline response size is 1200 bytes.

Run:

```bash
ffuf \
  -w wordlists/cookie-values.txt \
  -u http://127.0.0.1:8000/ \
  -b "session=FUZZ" \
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
  -w wordlists/cookie-values.txt \
  -u http://127.0.0.1:8000/ \
  -b "session=FUZZ" \
  -o results/cookie-fuzzing.json \
  -of json
```

Tasks:

- Verify that the JSON file was created.
- Inspect the results.
- Record candidate response differences.
- Document which observations were manually verified.

---

## 17. Knowledge Check

Answer these questions before continuing.

**Q1.** What is the purpose of HTTP cookies?

**Q2.** What is the difference between `Cookie` and `Set-Cookie`?

**Q3.** Which FFUF option specifies cookie data?

**Q4.** Where should `FUZZ` be placed when fuzzing a cookie value?

**Q5.** What is the difference between a session cookie and a preference cookie?

**Q6.** Why should you establish an invalid-cookie baseline?

**Q7.** Why is an HTTP 200 response insufficient to confirm that a session cookie is valid?

**Q8.** How can you fuzz multiple cookie values in one request?

**Q9.** Why is it useful to test one cookie at a time?

**Q10.** Why should real session cookies never be stored in public training reports?

---

## 18. Completion Checklist

- [ ] Started the local training server.
- [ ] Verified the target URL.
- [ ] Inspected response headers.
- [ ] Understood the Cookie header.
- [ ] Understood the Set-Cookie header.
- [ ] Reviewed common cookie types.
- [ ] Used FFUF's `-b` option.
- [ ] Sent synthetic cookies with curl.
- [ ] Established an invalid-cookie baseline.
- [ ] Performed basic cookie value fuzzing.
- [ ] Tested preference cookie values.
- [ ] Tested multiple cookie insertion points.
- [ ] Compared responses against the baseline.
- [ ] Applied response filtering.
- [ ] Verified candidate behavior manually.
- [ ] Saved JSON output.
- [ ] Documented observations.
- [ ] Completed the practical exercises.
- [ ] Completed the knowledge check.

---

## 19. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 09 | Virtual Host Discovery | Introduces Host-header fuzzing. |
| Lab 11 | POST Parameter Discovery | Demonstrates request-body parameter fuzzing. |
| Lab 12 | Header Fuzzing | Covers general HTTP header fuzzing. |
| Lab 14 | POST Body Fuzzing | Develops request-body fuzzing techniques. |
| Lab 15 | JSON Request Fuzzing | Explores JSON request structures. |
| Lab 17 | Authentication Fuzzing | Focuses on authentication-related request behavior. |
| Lab 22 | Advanced Matching and Filtering | Develops response comparison techniques. |

---

## 20. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [MDN — HTTP Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)
- [RFC 6265 — HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 13 — Cookie Fuzzing<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>