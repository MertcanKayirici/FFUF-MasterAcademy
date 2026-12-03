# 11 - Header Fuzzing

> **FFUF Master Academy — Course 11**

## 1. Introduction

HTTP headers are an essential part of every HTTP request. They provide additional information about the client, requested resource, authentication state, accepted content types, and communication preferences.

Web applications may process headers differently depending on their values. Some applications use custom headers for access control, routing, authentication, or application behavior.

FFUF allows you to place the `FUZZ` keyword inside HTTP headers and test different values using a wordlist.

In this lesson, we will explore HTTP header fundamentals, header construction, header value fuzzing, virtual host discovery, and practical header fuzzing workflows.

## 2. Understanding HTTP Headers

HTTP headers are key-value pairs included in HTTP requests and responses.

A basic HTTP request may look like this:

```http
GET /dashboard HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
Authorization: Bearer example-token
Connection: keep-alive
```

Each header provides information that the server may use when processing the request.

### 2.1 Common Request Headers

| Header | Purpose |
| ------ | ------- |
| `Host` | Identifies the target host |
| `User-Agent` | Identifies the client application |
| `Accept` | Specifies acceptable response media types |
| `Content-Type` | Describes the request body format |
| `Authorization` | Carries authentication credentials |
| `Cookie` | Sends stored cookie data |
| `Referer` | Indicates the referring page |
| `Origin` | Identifies the origin of a request |
| `Accept-Language` | Specifies preferred response languages |
| `X-Forwarded-For` | Commonly used to communicate an original client IP through proxies |

Not every application uses every header. Their meaning and processing depend on the server, framework, proxy, and application configuration.

## 3. Understanding Header Fuzzing

Header fuzzing is the process of testing different values inside HTTP request headers.

Instead of changing the URL path or query parameters, FFUF replaces a keyword inside a header with entries from a wordlist.

For example:

```http
X-Custom-Header: FUZZ
```

If the wordlist contains:

```text
admin
user
guest
test
```

FFUF generates requests containing:

```http
X-Custom-Header: admin
```

```http
X-Custom-Header: user
```

```http
X-Custom-Header: guest
```

```http
X-Custom-Header: test
```

This technique can help identify application behavior that depends on specific header values.

## 4. Using the -H Option

The `-H` option defines an HTTP request header.

Its general syntax is:

```bash
-H "Header-Name: Header-Value"
```

Example:

```bash
ffuf -w values.txt -u http://127.0.0.1:8080/ -H "X-Custom-Header: FUZZ"
```

| Component | Description |
| --------- | ----------- |
| `-w values.txt` | Wordlist containing test values |
| `-u` | Target URL |
| `-H` | Defines an HTTP request header |
| `X-Custom-Header` | Header name |
| `FUZZ` | Header value injection point |

FFUF replaces `FUZZ` with each wordlist entry and sends the resulting requests.

### 4.1 Defining Multiple Headers

FFUF accepts multiple `-H` options in the same command.

Example:

```bash
ffuf -w values.txt \
-u http://127.0.0.1:8080/ \
-H "User-Agent: Mozilla/5.0" \
-H "Accept: text/html" \
-H "X-Custom-Header: FUZZ"
```

In this example:

- `User-Agent` remains constant.
- `Accept` remains constant.
- `X-Custom-Header` changes for each wordlist entry.

This is useful when the application requires specific headers while another header is being tested.

## 5. Fuzzing Header Values

One of the most common header fuzzing techniques is testing different values for a known header.

### 5.1 Custom Header Value Fuzzing

Applications sometimes implement custom headers for internal functionality.

For example:

```http
X-Application-Role: user
```

A test might examine how the application responds to different values.

Command:

```bash
ffuf -w roles.txt \
-u http://127.0.0.1:8080/ \
-H "X-Application-Role: FUZZ"
```

Example wordlist:

```text
user
admin
guest
manager
support
```

FFUF tests each value independently.

A different response may indicate that the application processes the header differently. It does not automatically prove that the value grants additional privileges.

### 5.2 Fuzzing User-Agent

The `User-Agent` header identifies the client making the request.

Some applications change their responses depending on the User-Agent value.

Example:

```bash
ffuf -w user-agents.txt \
-u http://127.0.0.1:8080/ \
-H "User-Agent: FUZZ"
```

Example wordlist:

```text
Mozilla/5.0
Googlebot
curl/8.0
CustomClient/1.0
```

This can help identify differences in application behavior based on client identification.

### 5.3 Fuzzing Other Header Values

The same technique can be applied to other headers.

Examples:

```bash
ffuf -w origins.txt -u http://127.0.0.1:8080/ -H "Origin: FUZZ"
```

```bash
ffuf -w referers.txt -u http://127.0.0.1:8080/ -H "Referer: FUZZ"
```

```bash
ffuf -w languages.txt -u http://127.0.0.1:8080/ -H "Accept-Language: FUZZ"
```

The objective is to observe whether the application produces different responses for different header values.

## 6. Fuzzing Header Names

FFUF also supports placing the fuzzing keyword inside the header name.

This allows you to test possible header names rather than only their values.

Example:

```bash
ffuf -w headers.txt \
-u http://127.0.0.1:8080/ \
-H "FUZZ: test-value"
```

Example wordlist:

```text
X-Custom-Header
X-Forwarded-For
X-Real-IP
X-Original-URL
X-Forwarded-Host
```

FFUF generates requests similar to:

```http
X-Custom-Header: test-value
```

```http
X-Forwarded-For: test-value
```

```http
X-Real-IP: test-value
```

This technique can help discover headers that influence application behavior.

**Important:** A header name being accepted by the HTTP server does not mean the application recognizes or trusts it. Verify the actual response behavior.

## 7. Virtual Host Discovery

Virtual hosting allows multiple websites or applications to be served from the same IP address.

The server may use the HTTP `Host` header to determine which website should handle a request.

For example, the same server might host:

```text
example.com
admin.example.com
dev.example.com
staging.example.com
```

These hostnames may resolve to the same IP address while serving different applications.

### 7.1 Understanding the Host Header

Consider this request:

```http
GET / HTTP/1.1
Host: example.com
```

The server receives the request and uses the host information when selecting the appropriate virtual host.

Changing the `Host` header may therefore produce a different response.

### 7.2 Basic Virtual Host Fuzzing

FFUF can test possible hostnames by placing `FUZZ` inside the `Host` header.

Command:

```bash
ffuf -w hosts.txt \
-u http://127.0.0.1:8080/ \
-H "Host: FUZZ"
```

Example wordlist:

```text
example.com
admin.example.com
dev.example.com
staging.example.com
api.example.com
```

Each wordlist entry is tested as a separate Host header value.

### 7.3 Filtering Default Responses

A server may return the same default website for unknown hostnames.

Suppose the baseline response has a body size of `4242` bytes.

You can filter responses with that size:

```bash
ffuf -w hosts.txt \
-u http://127.0.0.1:8080/ \
-H "Host: FUZZ" \
-fs 4242
```

The `-fs` option removes responses with the specified body size.

The example size is illustrative. Always establish the actual baseline response size for your authorized target before applying a filter.

### 7.4 Understanding Virtual Host Results

A different response size, status code, redirect, or page title may indicate that a hostname is handled differently.

However, response differences can also be caused by:

- Generic error pages.
- Default virtual host configuration.
- Redirect rules.
- Application-level routing.
- Reverse proxies.

A candidate hostname should be verified with additional requests before being recorded as a confirmed discovery.

## 8. Combining Header Fuzzing with Other Fuzzing Locations

FFUF supports placing keywords in multiple request locations.

For example, you can fuzz a URL path while also testing a header value.

```bash
ffuf -w paths.txt:PATH \
-w roles.txt:ROLE \
-u http://127.0.0.1:8080/PATH \
-H "X-Application-Role: ROLE"
```

Here:

| Keyword | Location | Wordlist |
| ------- | -------- | -------- |
| `PATH` | URL path | `paths.txt` |
| `ROLE` | HTTP header value | `roles.txt` |

FFUF uses the selected multi-wordlist mode to determine how the inputs are combined.

This allows you to investigate interactions between different request components.

For example, an application might respond differently to a particular endpoint depending on the supplied header value.

## 9. Analyzing Header Fuzzing Results

Header fuzzing results should be compared against a baseline request.

A baseline is a normal request sent without the experimental header value.

Example baseline:

```bash
curl -i http://127.0.0.1:8080/
```

Then compare it with a request containing the tested header:

```bash
curl -i \
-H "X-Application-Role: admin" \
http://127.0.0.1:8080/
```

When reviewing FFUF results, examine:

| Field | What to Investigate |
| ----- | ------------------- |
| Status | Did the HTTP status code change? |
| Size | Did the response body size change? |
| Words | Did the number of words change? |
| Lines | Did the response structure change? |
| Redirect | Did the server redirect to another location? |
| Content | Did the returned page or message change? |

A response difference is a starting point for investigation, not proof of a vulnerability.

## 10. Practical Header Fuzzing Workflow

The following workflow demonstrates how to organize header discovery.

### Step 1 — Establish a Baseline

Send a normal request:

```bash
curl -i http://127.0.0.1:8080/
```

Record the response status and other relevant characteristics.

### Step 2 — Create a Header Value Wordlist

Create a file named `header-values.txt`:

```text
admin
user
guest
test
internal
```

### Step 3 — Fuzz a Custom Header

```bash
ffuf -w header-values.txt \
-u http://127.0.0.1:8080/ \
-H "X-Application-Role: FUZZ"
```

### Step 4 — Test Header Names

Create a file named `headers.txt`:

```text
X-Custom-Header
X-Forwarded-For
X-Real-IP
X-Original-URL
X-Forwarded-Host
```

Run:

```bash
ffuf -w headers.txt \
-u http://127.0.0.1:8080/ \
-H "FUZZ: test-value"
```

### Step 5 — Perform Virtual Host Discovery

Create a hostname wordlist:

```text
admin.example.local
dev.example.local
staging.example.local
api.example.local
```

Run:

```bash
ffuf -w hosts.txt \
-u http://127.0.0.1:8080/ \
-H "Host: FUZZ"
```

### Step 6 — Compare and Verify

Review the results and investigate candidates that differ from the baseline.

Record:

- The tested header.
- The tested value.
- The response status.
- The response size.
- Any relevant response differences.
- Whether the behavior could be reproduced.

## 11. Common Mistakes

| Mistake | Why It Is a Problem | Solution |
| ------- | ------------------ | -------- |
| Forgetting the colon in the header definition | The header must use `Name: Value` syntax | Check the `-H` argument |
| Placing `FUZZ` outside the intended header | FFUF may fuzz a different request location | Verify the keyword placement |
| Using an unrelated wordlist | Test values may not match the objective | Build a relevant wordlist |
| Ignoring baseline responses | Normal server behavior may look interesting | Establish a baseline first |
| Treating every response difference as a vulnerability | Differences do not prove security impact | Verify the behavior |
| Using only one `-H` option when multiple headers are required | The application may reject or alter the request | Add the required headers separately |
| Filtering without checking response patterns | Relevant results may disappear | Compare raw and filtered output |
| Confusing virtual host discovery with DNS discovery | The techniques test different mechanisms | Understand the role of the Host header |

## 12. Practical Exercise

Complete the following exercises using a local lab application or an environment you are explicitly authorized to test.

**Exercise 1 — Basic Header Fuzzing**

Create a wordlist containing:

```text
admin
user
guest
test
```

Construct an FFUF command that fuzzes the value of:

```http
X-Custom-Header
```

**Exercise 2 — Multiple Headers**

Construct a command that sends:

```http
User-Agent: Mozilla/5.0
Accept: text/html
X-Custom-Header: FUZZ
```

Use a wordlist to test the custom header.

**Exercise 3 — Header Name Fuzzing**

Create a wordlist containing:

```text
X-Forwarded-For
X-Real-IP
X-Original-URL
X-Forwarded-Host
```

Construct a command that fuzzes the header name while keeping its value fixed.

**Exercise 4 — User-Agent Fuzzing**

Create a wordlist containing different User-Agent values.

Construct a command that tests each value against the local application.

**Exercise 5 — Virtual Host Discovery**

Create a hostname wordlist containing possible subdomains of your lab domain.

Construct a command that places `FUZZ` inside the `Host` header.

**Exercise 6 — Response Analysis**

Compare the responses from your header fuzzing exercises.

Identify:

- Different status codes.
- Different response sizes.
- Redirect behavior.
- Any changes in response content.

Explain which results require further investigation and why.

## 13. Key Takeaways

- HTTP headers provide additional information within HTTP requests.
- FFUF uses the `-H` option to define request headers.
- Multiple `-H` options can be used in one command.
- The `FUZZ` keyword can appear in either a header name or header value.
- Header value fuzzing tests how an application responds to different values.
- Header name fuzzing helps investigate custom or application-specific headers.
- Virtual host discovery can be performed by fuzzing the `Host` header.
- Baseline comparison is essential for identifying meaningful response differences.
- A different response does not independently prove a vulnerability.
- All testing should remain within an authorized scope.

## 14. Next Lesson

**Lesson 12 — Cookie and Session Fuzzing**

In the next lesson, we will examine how cookies and session data are included in HTTP requests, how FFUF can test cookie values, and how session-related application behavior can be investigated.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Usage and Header Examples](https://github.com/ffuf/ffuf#usage)
- [FFUF Official Documentation](https://github.com/ffuf/ffuf/wiki)
- [FFUF Request Options](https://github.com/ffuf/ffuf/wiki/Request-options)
- [FFUF Autocalibration](https://github.com/ffuf/ffuf/wiki/Autocalibration)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>