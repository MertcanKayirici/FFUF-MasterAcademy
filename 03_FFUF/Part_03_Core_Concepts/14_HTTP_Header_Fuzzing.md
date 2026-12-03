# 14 - HTTP Header Fuzzing

> **FFUF Master Academy — Part 03: Core Concepts**

## 1. Introduction

HTTP headers are an essential part of HTTP communication.

They carry additional information about requests and responses, including:

- Host information.
- Accepted content types.
- Authentication credentials.
- Cookies.
- User-Agent identification.
- Content formats.
- Caching preferences.
- Forwarding information.

Web applications and servers use headers to determine how requests should be processed.

HTTP header fuzzing involves inserting different candidate values into HTTP request headers and observing how the application responds.

FFUF supports header manipulation through the `-H` option.

This lesson explores HTTP header fundamentals, custom header injection, header value fuzzing, and practical testing workflows.

All examples use local or explicitly authorized targets.

## 2. Understanding HTTP Headers

An HTTP request consists of several components:

1. Request line.
2. Request headers.
3. Optional request body.

Example:

```http
GET /dashboard HTTP/1.1
Host: example.local
User-Agent: Mozilla/5.0
Accept: text/html
Connection: keep-alive
```

Each header contains a field name and a corresponding value.

General structure:

```text
Header-Name: Header-Value
```

For example:

```http
Host: example.local
```

Here:

- `Host` is the header name.
- `example.local` is the header value.

Headers provide context that helps the server process the request.

## 3. Common HTTP Request Headers

| Header | Purpose |
|---|---|
| `Host` | Identifies the target host |
| `User-Agent` | Identifies the client software |
| `Accept` | Specifies acceptable response media types |
| `Accept-Language` | Indicates preferred response languages |
| `Content-Type` | Describes the request body's media type |
| `Authorization` | Carries authentication credentials |
| `Cookie` | Sends stored cookies |
| `Referer` | Identifies the referring resource |
| `Origin` | Identifies the origin of a request |
| `X-Forwarded-For` | Commonly used to convey client IP information through proxies |
| `Cache-Control` | Provides caching directives |

Header names are case-insensitive according to HTTP semantics.

For example, these refer to the same header field:

```http
User-Agent: ExampleClient
```

```http
user-agent: ExampleClient
```

## 4. What Is HTTP Header Fuzzing?

HTTP header fuzzing tests different values in request headers.

Instead of changing the URL path, the tester changes a selected header value.

Consider this request:

```http
GET /dashboard HTTP/1.1
Host: example.local
User-Agent: FUZZ
```

The `FUZZ` keyword represents the injection point.

If the wordlist contains:

```text
Mozilla/5.0
Chrome
Firefox
Safari
```

FFUF can test each value in the `User-Agent` header.

The URL remains unchanged while the header value changes.

This technique can help identify application behavior that depends on request headers.

## 5. The -H Option

The `-H` option adds a custom HTTP request header.

Basic syntax:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/ \
  -H "Header-Name: Header-Value"
```

Example:

```bash
ffuf \
  -w agents.txt \
  -u http://127.0.0.1:8000/ \
  -H "User-Agent: FUZZ"
```

Example `agents.txt`:

```text
Mozilla/5.0
Chrome
Firefox
Safari
```

FFUF replaces `FUZZ` with each wordlist entry.

Conceptually, the generated requests include:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: Mozilla/5.0
```

```http
GET / HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: Chrome
```

```http
GET / HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: Firefox
```

## 6. Fuzzing Different Header Types

Different headers can influence different parts of application behavior.

### 6.1 User-Agent Fuzzing

The `User-Agent` header identifies the client software.

Applications sometimes change their behavior based on this value.

Example wordlist:

`agents.txt`

```text
Mozilla/5.0
Chrome
Firefox
Safari
CustomClient
```

Command:

```bash
ffuf \
  -w agents.txt \
  -u http://127.0.0.1:8000/ \
  -H "User-Agent: FUZZ"
```

Possible testing objectives:

- Compare application responses.
- Identify client-dependent behavior.
- Examine compatibility-related logic.

A different response does not automatically indicate a security vulnerability.

### 6.2 Accept Header Fuzzing

The `Accept` header communicates which response media types the client can process.

Example values:

```text
text/html
application/json
application/xml
*/*
```

Command:

```bash
ffuf \
  -w accept-types.txt \
  -u http://127.0.0.1:8000/api/status \
  -H "Accept: FUZZ"
```

This can help examine content negotiation behavior.

### 6.3 Accept-Language Fuzzing

The `Accept-Language` header communicates language preferences.

Example wordlist:

```text
en-US
en
tr-TR
de-DE
fr-FR
```

Command:

```bash
ffuf \
  -w languages.txt \
  -u http://127.0.0.1:8000/ \
  -H "Accept-Language: FUZZ"
```

The application may return different language versions depending on the supplied value.

### 6.4 Origin Header Fuzzing

The `Origin` header identifies the origin associated with a request.

Example:

```bash
ffuf \
  -w origins.txt \
  -u http://127.0.0.1:8000/api/data \
  -H "Origin: FUZZ"
```

Example `origins.txt`:

```text
http://127.0.0.1:8000
http://localhost:8000
https://example.local
```

This can help examine how an application handles different origins.

When investigating cross-origin behavior, inspect the relevant response headers as well.

### 6.5 Custom Header Fuzzing

Applications may use custom headers for internal routing or application-specific behavior.

Example:

```http
X-Custom-Header: FUZZ
```

Command:

```bash
ffuf \
  -w values.txt \
  -u http://127.0.0.1:8000/ \
  -H "X-Custom-Header: FUZZ"
```

Custom header behavior depends on the application and its infrastructure.

## 7. Fuzzing Multiple Headers

FFUF supports multiple custom headers in a single request.

Each header can contain a different input keyword.

Example:

```bash
ffuf \
  -w agents.txt:AGENT \
  -w languages.txt:LANG \
  -u http://127.0.0.1:8000/ \
  -H "User-Agent: AGENT" \
  -H "Accept-Language: LANG"
```

Here:

| Input Source | Keyword | Header |
|---|---|---|
| `agents.txt` | `AGENT` | `User-Agent` |
| `languages.txt` | `LANG` | `Accept-Language` |

The selected multiple-wordlist mode determines how the input sources are combined.

The details of Clusterbomb, Pitchfork, and Sniper are covered in Part 04.

## 8. Understanding Host Header Behavior

The `Host` header identifies the requested host.

For example:

```http
GET / HTTP/1.1
Host: example.local
```

In virtual hosting environments, multiple websites may share the same server address.

The server can use the host value to determine which application should handle the request.

Example:

```bash
ffuf \
  -w hosts.txt \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ"
```

Example `hosts.txt`:

```text
example.local
admin.example.local
dev.example.local
staging.example.local
```

This tests different host values while keeping the destination URL unchanged.

**Important distinction:** Changing the `Host` header does not necessarily change the network destination. The URL still determines where FFUF connects.

Host header fuzzing is related to virtual host discovery, which is covered separately in Lesson 18.

## 9. Header Fuzzing and Response Analysis

The main objective is to identify differences in server behavior.

Useful response characteristics include:

- HTTP status code.
- Response size.
- Response words.
- Response lines.
- Response time.
- Response headers.
- Redirect behavior.

Example:

| User-Agent | Status | Size |
|---|---:|---:|
| Mozilla/5.0 | 200 | 1500 |
| Chrome | 200 | 1500 |
| Firefox | 200 | 1500 |
| CustomClient | 403 | 230 |

The different response from `CustomClient` may indicate that the application handles that value differently.

It should be investigated further before drawing conclusions.

### 9.1 Matching Responses

Use `-mc` to select status codes:

```bash
ffuf \
  -w agents.txt \
  -u http://127.0.0.1:8000/ \
  -H "User-Agent: FUZZ" \
  -mc 200,403
```

### 9.2 Filtering Responses

Use `-fc` to filter status codes:

```bash
ffuf \
  -w agents.txt \
  -u http://127.0.0.1:8000/ \
  -H "User-Agent: FUZZ" \
  -fc 404
```

Use `-fs` to filter responses by size:

```bash
ffuf \
  -w agents.txt \
  -u http://127.0.0.1:8000/ \
  -H "User-Agent: FUZZ" \
  -fs 1500
```

Matchers and filters are explored in detail in Part 04.

## 10. Practical Header Fuzzing Workflow

A structured workflow helps make header testing easier to understand.

### Stage 1 — Identify the Header

Choose a header relevant to the testing objective.

Example:

```text
User-Agent
```

### Stage 2 — Prepare a Wordlist

Create `agents.txt`:

```text
Mozilla/5.0
Chrome
Firefox
Safari
CustomClient
```

### Stage 3 — Define the Injection Point

Use `FUZZ` as the header value:

```bash
-H "User-Agent: FUZZ"
```

### Stage 4 — Execute the Test

```bash
ffuf \
  -w agents.txt \
  -u http://127.0.0.1:8000/ \
  -H "User-Agent: FUZZ"
```

### Stage 5 — Compare Responses

Review the returned status codes, response sizes, and other available metrics.

### Stage 6 — Investigate Differences

Repeat relevant tests when necessary and document the observed behavior.

## 11. Common Mistakes

### 11.1 Forgetting the FUZZ Keyword

Incorrect:

```bash
-H "User-Agent: Mozilla/5.0"
```

This sets a fixed value rather than creating a fuzzing position.

Correct:

```bash
-H "User-Agent: FUZZ"
```

### 11.2 Using an Incorrect Header Format

Incorrect:

```bash
-H "User-Agent FUZZ"
```

Correct:

```bash
-H "User-Agent: FUZZ"
```

The colon separates the header name from its value.

### 11.3 Confusing Host Header and URL Destination

Changing the `Host` header does not automatically change the connection destination.

Keep the distinction between the URL and the HTTP header clear.

### 11.4 Ignoring Response Headers

The response body is not the only useful source of information.

Response headers may reveal:

- Content type.
- Redirect destinations.
- Cache behavior.
- Server information.
- Cross-origin policy information.

### 11.5 Testing Unrelated Values

A large, irrelevant wordlist can make the results difficult to interpret.

Choose values that correspond to the selected header and application behavior.

### 11.6 Drawing Conclusions from a Single Response

One unusual response is not enough to establish a vulnerability.

Compare results and verify the behavior.

## 12. Practical Lab

Use a local web application that you control.

### Task 1 — Basic User-Agent Fuzzing

Create `agents.txt`:

```text
Mozilla/5.0
Chrome
Firefox
Safari
CustomClient
```

Run:

```bash
ffuf \
  -w agents.txt \
  -u http://127.0.0.1:8000/ \
  -H "User-Agent: FUZZ"
```

Answer:

1. What does `-H` do?
2. What does `FUZZ` represent?
3. Does changing the User-Agent affect the response?
4. Which response characteristics changed?

### Task 2 — Accept Header Fuzzing

Create `accept-types.txt`:

```text
text/html
application/json
application/xml
*/*
```

Run:

```bash
ffuf \
  -w accept-types.txt \
  -u http://127.0.0.1:8000/api/status \
  -H "Accept: FUZZ"
```

Answer:

1. What does the `Accept` header communicate?
2. Does the application return different content types?
3. Which response header helps identify the returned format?

### Task 3 — Accept-Language Fuzzing

Create `languages.txt`:

```text
en-US
en
tr-TR
de-DE
```

Run:

```bash
ffuf \
  -w languages.txt \
  -u http://127.0.0.1:8000/ \
  -H "Accept-Language: FUZZ"
```

Answer:

1. What does `Accept-Language` represent?
2. Does the application support multiple languages?
3. How can you verify a language change?

### Task 4 — Custom Header Fuzzing

Create `values.txt`:

```text
first
second
third
fourth
```

Run:

```bash
ffuf \
  -w values.txt \
  -u http://127.0.0.1:8000/ \
  -H "X-Custom-Header: FUZZ"
```

Answer:

1. What is a custom HTTP header?
2. Does the application react to the supplied values?
3. Why might different applications handle custom headers differently?

### Task 5 — Multiple Header Inputs

Run:

```bash
ffuf \
  -w agents.txt:AGENT \
  -w languages.txt:LANG \
  -u http://127.0.0.1:8000/ \
  -H "User-Agent: AGENT" \
  -H "Accept-Language: LANG"
```

Answer:

1. Which input source controls the User-Agent?
2. Which input source controls Accept-Language?
3. Why are named keywords useful?
4. Which multiple-wordlist mode is currently selected by default?

### Task 6 — Document Your Findings

Create a short report containing:

- Header tested.
- Input wordlist.
- FFUF command.
- Response differences.
- Relevant response headers.
- Interpretation.
- Verification status.

## 13. Key Takeaways

- HTTP headers carry additional information in HTTP requests and responses.
- Header fields use a name and value structure.
- The `-H` option adds custom request headers.
- The `FUZZ` keyword can be placed inside a header value.
- Different headers influence different aspects of application behavior.
- Multiple headers can be fuzzed in one operation.
- Named keywords help associate input sources with header positions.
- The `Host` header can influence virtual host selection.
- Changing the Host header does not necessarily change the network destination.
- Response headers are useful during analysis.
- Different responses require investigation before they can be considered security findings.

## 14. Next Lesson

In the next lesson, we will examine **Cookie Fuzzing**.

Topics will include:

- HTTP cookies.
- Cookie structure.
- The `Cookie` request header.
- FFUF's `-b` option.
- Cookie value fuzzing.
- Session-related behavior.
- Practical cookie fuzzing workflows.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official README](https://github.com/ffuf/ffuf/blob/master/README.md)
- [FFUF Official Wiki — CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9112 — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112)
- [MDN — HTTP Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>