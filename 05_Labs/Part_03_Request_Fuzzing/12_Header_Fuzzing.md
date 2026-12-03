# Lab 12 — Header Fuzzing

## 1. Lab Overview

In this lab, you will learn how to fuzz HTTP headers using FFUF.

HTTP headers carry important information about a request and influence how web servers and applications process incoming traffic.

Headers can communicate:

- The requested hostname.
- The accepted response formats.
- The client application.
- Authentication credentials.
- Content types.
- Application-specific metadata.
- Proxy-related information.

FFUF allows you to replace values inside HTTP headers using the `FUZZ` keyword.

Instead of testing URL paths or request parameters, this lab focuses on identifying how an application responds to different HTTP header values.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand HTTP request headers.
- Distinguish request headers from response headers.
- Use FFUF's `-H` option.
- Fuzz individual header values.
- Fuzz custom headers.
- Test multiple header insertion points.
- Understand authentication-related headers.
- Establish response baselines.
- Identify misleading response differences.
- Verify candidate behavior using curl.
- Save and document results.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| Wordlist | `wordlists/output-lab.txt` |
| HTTP method | GET |
| Fuzzing location | HTTP request headers |
| Target type | Local training application |

**Authorization requirement:** Perform these exercises only against systems you own or have explicit permission to assess.

---

## 2. Understanding HTTP Headers

HTTP headers are fields transmitted as part of HTTP requests and responses.

They provide additional information about the communication between a client and a server.

Consider this request:

```http
GET / HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
Connection: keep-alive
```

The request contains several headers.

| Header | Purpose |
|---|---|
| `Host` | Identifies the requested hostname. |
| `User-Agent` | Describes the client software. |
| `Accept` | Indicates acceptable response media types. |
| `Connection` | Provides connection-management information. |

Headers can influence server behavior, but their meaning depends on the application and server configuration.

### Request Headers vs. Response Headers

**Request headers** are sent by the client.

Example:

```http
GET / HTTP/1.1
Host: example.com
User-Agent: curl/8.0
Accept: */*
```

**Response headers** are returned by the server.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1200
Server: ExampleServer
```

The distinction is important because this lab focuses on modifying request headers and observing the resulting responses.

---

## 3. Common HTTP Request Headers

The following headers are useful to understand before beginning fuzzing.

| Header | Typical Purpose |
|---|---|
| `Host` | Identifies the requested hostname. |
| `User-Agent` | Identifies the client application. |
| `Accept` | Specifies acceptable response formats. |
| `Accept-Language` | Indicates preferred languages. |
| `Accept-Encoding` | Indicates supported content encodings. |
| `Content-Type` | Describes the format of the request body. |
| `Authorization` | Carries authentication credentials or tokens. |
| `Cookie` | Sends stored cookies to the server. |
| `Origin` | Identifies the origin associated with a request. |
| `Referer` | Identifies the referring URL. |
| `X-Forwarded-For` | Commonly used to communicate an original client IP through proxies. |
| `X-Requested-With` | Commonly used by applications to identify certain AJAX requests. |

Not every application uses every header.

A header's presence does not guarantee that the server trusts or processes its value.

---

## 4. Understanding FFUF Header Fuzzing

FFUF uses the `-H` option to define HTTP request headers.

Basic syntax:

```bash
ffuf \
  -w wordlists/output-lab.txt \
  -u http://127.0.0.1:8000/ \
  -H "User-Agent: FUZZ"
```

In this example, FFUF replaces `FUZZ` with each entry in the wordlist.

Suppose the wordlist contains:

```text
Mozilla/5.0
curl/8.0
Firefox
Chrome
```

FFUF generates requests with different User-Agent values.

### Command Breakdown

| Option | Description |
|---|---|
| `-w` | Specifies the wordlist. |
| `-u` | Defines the target URL. |
| `-H` | Adds an HTTP request header. |
| `FUZZ` | Identifies the insertion point. |

### Example Generated Requests

First request:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: Mozilla/5.0
```

Second request:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: curl/8.0
```

Only the User-Agent value changes.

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

Inspect the available wordlist:

```bash
cat wordlists/output-lab.txt
```

Windows PowerShell:

```powershell
Get-Content wordlists/output-lab.txt
```

The existing wordlist can be used to understand how FFUF substitutes values into headers.

For header-specific testing, you may also create a dedicated wordlist:

```text
wordlists/user-agents.txt
```

Example contents:

```text
Mozilla/5.0
curl/8.0
Firefox
Chrome
Safari
```

These are illustrative test values, not a complete collection of real browser User-Agent strings.

---

## 6. Establishing a Baseline

Before fuzzing headers, inspect the target's normal response.

Run:

```bash
curl -i http://127.0.0.1:8000/
```

Record:

- HTTP status code.
- Response size.
- Response headers.
- Response body.
- Redirect behavior.

Next, send a request with a custom User-Agent:

```bash
curl -i \
  -H "User-Agent: Academy-Test-Agent" \
  http://127.0.0.1:8000/
```

Compare the two responses.

### Why Is a Baseline Important?

A web application may ignore a particular header entirely.

For example, changing the User-Agent may produce exactly the same response.

Without a baseline, you might incorrectly interpret every result as meaningful.

A baseline gives you a reference for identifying response differences.

---

## 7. User-Agent Header Fuzzing

The User-Agent header identifies the client software making an HTTP request.

Some applications use it for:

- Browser compatibility.
- Analytics.
- Device-specific responses.
- Client-specific behavior.
- Logging and monitoring.

### Basic User-Agent Fuzzing

Run:

```bash
ffuf \
  -w wordlists/user-agents.txt \
  -u http://127.0.0.1:8000/ \
  -H "User-Agent: FUZZ"
```

### Inspecting the Results

Compare:

- HTTP status codes.
- Response sizes.
- Response bodies.
- Response headers.
- Redirect behavior.

If all responses are identical, the application may not behave differently based on User-Agent.

### Manual Verification

Test one value using curl:

```bash
curl -i \
  -H "User-Agent: Mozilla/5.0" \
  http://127.0.0.1:8000/
```

Then compare it with:

```bash
curl -i \
  -H "User-Agent: Academy-Test-Agent" \
  http://127.0.0.1:8000/
```

Do not assume that a different User-Agent automatically changes application behavior.

---

## 8. Accept Header Fuzzing

The `Accept` header indicates which response media types the client can process.

For example:

```http
Accept: text/html
```

```http
Accept: application/json
```

```http
Accept: */*
```

An application may return different response formats depending on this header.

### Basic Accept Header Fuzzing

Create a wordlist:

```text
wordlists/accept-types.txt
```

Example contents:

```text
text/html
application/json
text/plain
application/xml
*/*
```

Run:

```bash
ffuf \
  -w wordlists/accept-types.txt \
  -u http://127.0.0.1:8000/api/status \
  -H "Accept: FUZZ"
```

### What Should You Observe?

Look for:

- Different Content-Type response headers.
- Different response bodies.
- Different status codes.
- Different error messages.

### Manual Verification

```bash
curl -i \
  -H "Accept: application/json" \
  http://127.0.0.1:8000/api/status
```

Compare:

```bash
curl -i \
  -H "Accept: text/html" \
  http://127.0.0.1:8000/api/status
```

The local application may not implement content negotiation. Treat these commands as controlled tests of request construction and response comparison.

---

## 9. Custom Header Fuzzing

Applications sometimes use custom HTTP headers for application-specific behavior.

Examples include:

```http
X-Requested-With: XMLHttpRequest
```

```http
X-Forwarded-For: 192.0.2.10
```

```http
X-Custom-Header: test
```

FFUF can fuzz values in any header you define.

### Example: Custom Header Value Fuzzing

```bash
ffuf \
  -w wordlists/output-lab.txt \
  -u http://127.0.0.1:8000/ \
  -H "X-Custom-Header: FUZZ"
```

This sends a series of requests with different values for `X-Custom-Header`.

### Example: X-Requested-With

```bash
ffuf \
  -w wordlists/output-lab.txt \
  -u http://127.0.0.1:8000/api/status \
  -H "X-Requested-With: FUZZ"
```

### Important Consideration

A custom header has no special meaning merely because its name begins with `X-`.

The application must explicitly implement behavior associated with that header.

Do not assume that a header is trusted, recognized, or security-relevant without verification.

---

## 10. Testing X-Forwarded-For

The `X-Forwarded-For` header is commonly used by proxies to communicate the original client IP address.

Example:

```http
X-Forwarded-For: 192.0.2.10
```

Some applications or infrastructure components may use this value for logging, routing, or access-control decisions.

However, the header can also be supplied by a client and should not automatically be trusted.

### Basic Header Fuzzing

Create a wordlist:

```text
wordlists/ip-values.txt
```

Example contents:

```text
127.0.0.1
192.0.2.10
198.51.100.10
203.0.113.10
```

These addresses belong to documentation or testing ranges, except for the loopback address.

Run:

```bash
ffuf \
  -w wordlists/ip-values.txt \
  -u http://127.0.0.1:8000/ \
  -H "X-Forwarded-For: FUZZ"
```

### Manual Comparison

```bash
curl -i \
  -H "X-Forwarded-For: 192.0.2.10" \
  http://127.0.0.1:8000/
```

Compare the response with a request that does not contain the header.

**Security note:** Do not use client-controlled forwarding headers to bypass access controls or impersonate other users. This exercise is limited to understanding request behavior in an authorized environment.

---

## 11. Fuzzing Multiple Header Values

FFUF supports multiple wordlists and custom keywords.

For example, create two wordlists:

```text
wordlists/header-names.txt
wordlists/header-values.txt
```

Example `header-names.txt`:

```text
User-Agent
Accept
X-Requested-With
X-Custom-Header
```

Example `header-values.txt`:

```text
Mozilla/5.0
application/json
XMLHttpRequest
test
```

You can associate each wordlist with a custom keyword:

```bash
ffuf \
  -w wordlists/header-names.txt:HEADER \
  -w wordlists/header-values.txt:VALUE \
  -u http://127.0.0.1:8000/ \
  -H "HEADER: VALUE"
```

This example demonstrates custom keyword placement.

### Understanding the Combination

The first wordlist supplies the header name.

The second wordlist supplies the header value.

FFUF uses clusterbomb mode by default when multiple wordlists are provided.

If the first wordlist contains four entries and the second contains four entries, the total number of combinations is:

\[
4 \times 4 = 16
\]

This can produce many requests. Begin with small wordlists and inspect the generated behavior carefully.

**Important:** Header names and values have different syntax and semantics. This exercise demonstrates combinations, not a guarantee that every generated header is meaningful or valid.

---

## 12. Using Multiple Fuzzing Positions

You can place multiple custom keywords inside a request.

Example:

```bash
ffuf \
  -w wordlists/user-agents.txt:AGENT \
  -w wordlists/accept-types.txt:FORMAT \
  -u http://127.0.0.1:8000/api/status \
  -H "User-Agent: AGENT" \
  -H "Accept: FORMAT"
```

In this example:

- `AGENT` changes the User-Agent.
- `FORMAT` changes the Accept header.

FFUF generates combinations from both wordlists.

### When Is This Useful?

Multiple insertion points can help investigate:

- Different client identification values.
- Different accepted response formats.
- Header-dependent application behavior.
- Interactions between request headers.

Keep the test scope small enough that you can interpret the results.

---

## 13. Filtering Header Fuzzing Results

A header may have no effect on the application's response.

For example, every User-Agent value might return the same status code and response size.

Suppose your baseline response size is 1200 bytes.

You can filter that response size:

```bash
ffuf \
  -w wordlists/user-agents.txt \
  -u http://127.0.0.1:8000/ \
  -H "User-Agent: FUZZ" \
  -fs 1200
```

The value `1200` is illustrative. Measure your actual baseline first.

### Matching All Status Codes

```bash
ffuf \
  -w wordlists/user-agents.txt \
  -u http://127.0.0.1:8000/ \
  -H "User-Agent: FUZZ" \
  -mc all
```

### Combining Matchers and Filters

```bash
ffuf \
  -w wordlists/user-agents.txt \
  -u http://127.0.0.1:8000/ \
  -H "User-Agent: FUZZ" \
  -mc all \
  -fs 1200
```

### Important

Filtering is useful for reducing repetitive results, but it can also hide interesting responses if the baseline is inaccurate.

Always compare filtered results with the original output and manually inspect candidate responses.

---

## 14. Saving Header Fuzzing Results

You can save FFUF results in JSON format.

Example:

```bash
ffuf \
  -w wordlists/user-agents.txt \
  -u http://127.0.0.1:8000/ \
  -H "User-Agent: FUZZ" \
  -o results/user-agent-fuzzing.json \
  -of json
```

Inspect the file.

**Linux:**

```bash
cat results/user-agent-fuzzing.json
```

**Windows PowerShell:**

```powershell
Get-Content results/user-agent-fuzzing.json
```

### Suggested Findings Table

| Header | Tested Value | Status | Response Size | Observation |
|---|---|---|---|---|
| User-Agent | `Mozilla/5.0` | Actual value | Actual value | Record behavior |
| Accept | `application/json` | Actual value | Actual value | Record behavior |
| X-Requested-With | `XMLHttpRequest` | Actual value | Actual value | Record behavior |
| X-Forwarded-For | `192.0.2.10` | Actual value | Actual value | Record behavior |

Replace example values with your actual observations.

Do not mark a header as influential merely because it was included in a request.

---

## 15. Common Mistakes

| Mistake | Why It Is a Problem | Recommended Action |
|---|---|---|
| Forgetting `-H` | The intended custom header is not supplied. | Use `-H` to define request headers. |
| Placing `FUZZ` incorrectly | The wrong part of the header may be replaced. | Check the insertion point carefully. |
| Confusing request and response headers | You may analyze the wrong side of the HTTP exchange. | Inspect the request construction and returned response separately. |
| Assuming every header affects the application | Many headers are ignored. | Compare against a baseline. |
| Treating `X-Forwarded-For` as trustworthy | Client-supplied values may be untrusted. | Understand the proxy and application trust model. |
| Using oversized wordlists | Unnecessary requests increase target load. | Start with small, targeted lists. |
| Ignoring Content-Type | The server may interpret a request body incorrectly. | Use the expected content type when sending body data. |
| Treating HTTP 200 as confirmation | A successful response may be identical for every input. | Inspect the response body and headers. |
| Filtering without measuring | Useful results may disappear. | Establish a baseline first. |
| Skipping manual verification | False positives may be reported as findings. | Reproduce candidate requests using curl. |

---

## 16. Practical Exercises

Complete these exercises using the local training environment.

### Exercise 1 — Inspect Default Request Behavior

Run:

```bash
curl -i http://127.0.0.1:8000/
```

Tasks:

- Record the HTTP status.
- Inspect the response headers.
- Record the response size.
- Identify the Content-Type.

### Exercise 2 — Change the User-Agent

Run:

```bash
curl -i \
  -H "User-Agent: Academy-Test-Agent" \
  http://127.0.0.1:8000/
```

Tasks:

- Identify the modified request header.
- Compare the response with the default request.
- Explain whether the response changed meaningfully.

### Exercise 3 — Perform User-Agent Fuzzing

Run:

```bash
ffuf \
  -w wordlists/user-agents.txt \
  -u http://127.0.0.1:8000/ \
  -H "User-Agent: FUZZ"
```

Tasks:

- Identify where each wordlist entry is inserted.
- Record the response characteristics.
- Determine whether different values produce different responses.

### Exercise 4 — Test Accept Header Values

Run:

```bash
ffuf \
  -w wordlists/accept-types.txt \
  -u http://127.0.0.1:8000/api/status \
  -H "Accept: FUZZ"
```

Tasks:

- Compare the response headers.
- Inspect the returned Content-Type.
- Determine whether the application implements content negotiation.

### Exercise 5 — Test a Custom Header

Run:

```bash
ffuf \
  -w wordlists/output-lab.txt \
  -u http://127.0.0.1:8000/ \
  -H "X-Custom-Header: FUZZ"
```

Tasks:

- Explain the purpose of the custom header.
- Compare the response characteristics.
- Determine whether the application appears to use the header.

### Exercise 6 — Test X-Forwarded-For

Run:

```bash
ffuf \
  -w wordlists/ip-values.txt \
  -u http://127.0.0.1:8000/ \
  -H "X-Forwarded-For: FUZZ"
```

Tasks:

- Explain the common purpose of X-Forwarded-For.
- Compare the responses.
- Explain why the header should not automatically be trusted.

### Exercise 7 — Use Multiple Fuzzing Positions

Run:

```bash
ffuf \
  -w wordlists/user-agents.txt:AGENT \
  -w wordlists/accept-types.txt:FORMAT \
  -u http://127.0.0.1:8000/api/status \
  -H "User-Agent: AGENT" \
  -H "Accept: FORMAT"
```

Tasks:

- Identify both custom keywords.
- Explain which wordlist supplies each header.
- Calculate the number of combinations.
- Explain why large combinations should be avoided during initial testing.

### Exercise 8 — Save Results

Run:

```bash
ffuf \
  -w wordlists/user-agents.txt \
  -u http://127.0.0.1:8000/ \
  -H "User-Agent: FUZZ" \
  -o results/header-fuzzing.json \
  -of json
```

Tasks:

- Verify that the output file was created.
- Inspect the JSON results.
- Record candidate response differences.
- Document your findings.

---

## 17. Knowledge Check

Answer these questions before continuing.

**Q1.** What is the purpose of HTTP request headers?

**Q2.** What is the difference between request headers and response headers?

**Q3.** Which FFUF option defines a custom HTTP header?

**Q4.** How does FFUF replace a value inside a header?

**Q5.** What information does the User-Agent header commonly communicate?

**Q6.** What is the purpose of the Accept header?

**Q7.** What is X-Forwarded-For commonly used for?

**Q8.** Why should client-supplied forwarding headers not automatically be trusted?

**Q9.** How can multiple header values be fuzzed in one request?

**Q10.** Why should header fuzzing results be compared with a baseline?

---

## 18. Completion Checklist

- [ ] Started the local training server.
- [ ] Verified the target URL.
- [ ] Inspected the default HTTP response.
- [ ] Reviewed common HTTP request headers.
- [ ] Distinguished request headers from response headers.
- [ ] Used FFUF's `-H` option.
- [ ] Performed User-Agent fuzzing.
- [ ] Tested Accept header values.
- [ ] Tested a custom HTTP header.
- [ ] Explored X-Forwarded-For.
- [ ] Used multiple custom keywords.
- [ ] Established a response baseline.
- [ ] Applied response filtering.
- [ ] Verified candidate behavior using curl.
- [ ] Saved JSON output.
- [ ] Documented observations.
- [ ] Completed the practical exercises.
- [ ] Completed the knowledge check.

---

## 19. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 09 | Virtual Host Discovery | Introduces HTTP Host-header fuzzing. |
| Lab 11 | POST Parameter Discovery | Demonstrates request-body fuzzing. |
| Lab 13 | Cookie Fuzzing | Moves to HTTP cookie values. |
| Lab 14 | POST Body Fuzzing | Explores request-body insertion points. |
| Lab 15 | JSON Request Fuzzing | Focuses on JSON payloads. |
| Lab 17 | Authentication Fuzzing | Explores authentication-related request behavior. |
| Lab 22 | Advanced Matching and Filtering | Develops response analysis techniques. |

---

## 20. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Request Options](https://github.com/ffuf/ffuf/wiki/Request-options)
- [MDN — HTTP Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 12 — Header Fuzzing<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>