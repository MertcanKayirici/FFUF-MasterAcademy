# 18 - Virtual Host Fuzzing

> **FFUF Master Academy — Part 03: Core Concepts**

## 1. Introduction

A single web server can host multiple websites using the same IP address.

This is commonly achieved through **virtual hosting**.

Instead of assigning a separate IP address to every website, a server can use the requested hostname to determine which website or application should handle an HTTP request.

Virtual host fuzzing is the process of testing candidate hostnames to identify additional websites hosted on a target server.

FFUF supports this technique by allowing the `FUZZ` keyword to be placed inside the HTTP `Host` header.

This lesson explores virtual hosting, the Host header, hostname discovery, response analysis, and practical testing workflows.

All examples use local environments or systems explicitly authorized for testing.

## 2. Understanding Virtual Hosting

Virtual hosting allows multiple websites to operate on the same server.

Consider a server with the following websites:

```text
example.local
admin.example.local
dev.example.local
api.example.local
```

All four hostnames may resolve to the same IP address.

However, the web server can return different content depending on the hostname included in the HTTP request.

### 2.1 Why Virtual Hosting Exists

Virtual hosting helps organizations:

- Host multiple websites on one server.
- Reduce infrastructure costs.
- Separate applications by hostname.
- Organize development and production environments.
- Provide different services through one IP address.

### 2.2 Name-Based Virtual Hosting

Name-based virtual hosting uses the requested hostname to select the appropriate website.

For example:

```http
GET / HTTP/1.1
Host: example.local
```

The server receives the hostname `example.local` and selects the corresponding virtual host configuration.

A different hostname may produce a completely different response:

```http
GET / HTTP/1.1
Host: admin.example.local
```

The IP address can remain unchanged while the returned website changes.

## 3. Understanding the HTTP Host Header

The `Host` header identifies the hostname targeted by an HTTP/1.1 request.

Example:

```http
GET / HTTP/1.1
Host: example.local
User-Agent: Mozilla/5.0
Accept: text/html
```

The important component is:

```http
Host: example.local
```

When testing virtual hosts, the hostname in this header is the primary fuzzing position.

### 3.1 Hostname Versus IP Address

Consider:

```text
http://192.0.2.10/
```

The URL identifies the server by IP address.

However, the application may expect a particular hostname to select the correct virtual host.

A request with the appropriate Host header can reach a different website without changing the destination IP.

### 3.2 Host Header and DNS

DNS and virtual hosting are related but separate mechanisms.

DNS resolves a hostname to an IP address.

Virtual hosting allows the web server to select a website based on the requested hostname.

A hostname can therefore be tested against a known server IP even when that hostname is not independently resolvable through DNS, provided the network connection and server configuration allow it.

## 4. What Is Virtual Host Fuzzing?

Virtual host fuzzing tests multiple candidate hostnames against a web server.

The objective is to identify hostnames that produce responses distinguishable from the default website.

For example, a server may host:

```text
example.local
admin.example.local
dev.example.local
staging.example.local
```

A tester may know only the server IP and the primary website.

A hostname wordlist can be used to test additional candidates.

### 4.1 Basic Concept

Suppose the target server is:

```text
http://192.0.2.10/
```

The Host header can contain a fuzzing keyword:

```http
Host: FUZZ.example.local
```

FFUF replaces `FUZZ` with each candidate from the wordlist.

Possible generated hostnames:

```text
admin.example.local
dev.example.local
staging.example.local
api.example.local
```

The server's responses can then be compared to identify interesting candidates.

## 5. Basic Virtual Host Fuzzing with FFUF

FFUF uses the `-H` option to define HTTP headers.

The basic command is:

```bash
ffuf \
  -w subdomains.txt \
  -u http://192.0.2.10/ \
  -H "Host: FUZZ.example.local"
```

Example `subdomains.txt`:

```text
admin
dev
staging
api
test
mail
```

For each wordlist entry, FFUF changes the Host header.

Conceptually, the generated requests include:

```http
GET / HTTP/1.1
Host: admin.example.local
```

```http
GET / HTTP/1.1
Host: dev.example.local
```

```http
GET / HTTP/1.1
Host: staging.example.local
```

The URL determines the network destination, while the Host header identifies the virtual host being tested.

## 6. Understanding the Fuzzing Target

Virtual host fuzzing requires distinguishing between the destination server and the hostname being tested.

Consider:

```bash
ffuf \
  -w subdomains.txt \
  -u http://192.0.2.10/ \
  -H "Host: FUZZ.example.local"
```

There are two important values:

| Component | Value | Purpose |
|---|---|---|
| URL hostname/IP | `192.0.2.10` | Identifies the destination server |
| Host header | `FUZZ.example.local` | Selects the requested virtual host |

This distinction is fundamental.

If the URL itself contains the fuzzing hostname, FFUF may attempt to connect to different hostnames instead of testing different virtual hosts on one known server.

The Host header approach allows the destination to remain constant.

## 7. Working with Hostname Wordlists

A wordlist contains possible hostname prefixes or complete hostname candidates.

Example:

```text
admin
administrator
api
app
dev
development
internal
mail
portal
staging
test
testing
```

For the command:

```bash
-H "Host: FUZZ.example.local"
```

the wordlist entries are treated as prefixes.

For example:

```text
admin
```

becomes:

```text
admin.example.local
```

### 7.1 Choosing Relevant Wordlists

Useful hostname candidates often relate to common application roles:

| Category | Examples |
|---|---|
| Administration | `admin`, `administrator` |
| Development | `dev`, `development` |
| Testing | `test`, `testing` |
| Staging | `staging`, `stage` |
| APIs | `api`, `api-v1` |
| Applications | `app`, `portal` |
| Internal services | `internal`, `intranet` |

Wordlist quality is important.

A relevant wordlist can produce more useful results with fewer requests.

## 8. Analyzing Virtual Host Responses

Not every response indicates a valid virtual host.

A server may return the same default website for unknown hostnames.

Therefore, response analysis is essential.

### 8.1 HTTP Status Codes

Different virtual hosts may produce different status codes.

Example:

| Candidate | Status | Possible Interpretation |
|---|---:|---|
| `admin.example.local` | 200 | Potentially distinct website |
| `dev.example.local` | 200 | Potentially distinct website |
| `unknown.example.local` | 404 | Possibly default response |
| `test.example.local` | 403 | Potentially restricted virtual host |

These results are only initial indicators.

A status code alone cannot confirm that a hostname is valid.

### 8.2 Response Size

Response size is another useful characteristic.

Example:

| Candidate | Status | Response Size |
|---|---:|---:|
| `admin.example.local` | 200 | 4520 |
| `dev.example.local` | 200 | 3890 |
| `staging.example.local` | 200 | 4520 |
| `unknown.example.local` | 200 | 4520 |

If unknown hostnames consistently produce a response of 4520 bytes, that size may represent the default virtual host response.

The `dev` response is different and deserves further investigation.

### 8.3 Response Content

Response content can reveal more than status codes or sizes.

Look for:

- Different page titles.
- Different application names.
- Different redirect destinations.
- Different server-generated messages.
- Different application branding.
- Different authentication pages.

A candidate should be manually verified before being reported as a discovered virtual host.

### 8.4 Response Time

Response time may also vary.

However, timing differences can result from network conditions, caching, server load, or application processing.

Do not treat timing alone as proof of a valid virtual host.

## 9. Filtering Default Responses

A web server may respond identically to unknown hostnames.

This can generate many uninteresting results.

FFUF provides filters that help reduce this noise.

### 9.1 Filtering by Status Code

Use `-fc` to exclude specific status codes:

```bash
ffuf \
  -w subdomains.txt \
  -u http://192.0.2.10/ \
  -H "Host: FUZZ.example.local" \
  -fc 404
```

### 9.2 Filtering by Response Size

Use `-fs` to exclude a known response size:

```bash
ffuf \
  -w subdomains.txt \
  -u http://192.0.2.10/ \
  -H "Host: FUZZ.example.local" \
  -fs 4520
```

Only use this filter after identifying the default response size.

### 9.3 Using Multiple Filters

FFUF supports combining different filters.

Example:

```bash
ffuf \
  -w subdomains.txt \
  -u http://192.0.2.10/ \
  -H "Host: FUZZ.example.local" \
  -fc 404 \
  -fs 4520
```

Filtering should be based on an observed baseline rather than arbitrary assumptions.

## 10. Establishing a Baseline

Before running a large fuzzing operation, determine how the server responds to an unknown hostname.

For example:

```bash
curl -i \
  -H "Host: nonexistent.example.local" \
  http://192.0.2.10/
```

Record:

- HTTP status code.
- Response size.
- Response headers.
- Response content.
- Redirect behavior.

This provides a baseline for comparison.

You can also test the primary hostname:

```bash
curl -i \
  -H "Host: example.local" \
  http://192.0.2.10/
```

Compare the two responses.

A baseline helps distinguish the default virtual host from potentially interesting responses.

## 11. Virtual Host Fuzzing Versus Subdomain Enumeration

These techniques are related but not identical.

### 11.1 Subdomain Enumeration

Subdomain enumeration attempts to discover hostnames associated with a domain.

It may use:

- DNS queries.
- Certificate transparency records.
- Search engines.
- Passive reconnaissance.
- Active DNS enumeration.

### 11.2 Virtual Host Fuzzing

Virtual host fuzzing sends HTTP requests to a known server while changing the Host header.

It tests how the web server responds to different requested hostnames.

### 11.3 Comparison

| Feature | Subdomain Enumeration | Virtual Host Fuzzing |
|---|---|---|
| Main objective | Discover hostnames | Identify configured virtual hosts |
| Common mechanism | DNS and external data sources | HTTP Host header |
| Requires DNS resolution | Depends on technique | Not necessarily |
| Changes HTTP Host header | Not inherently | Yes |
| Can identify non-DNS virtual hosts | Not directly | Potentially |

A hostname discovered through virtual host fuzzing may not resolve through public DNS.

This is one reason the techniques complement each other.

## 12. Common Mistakes

### 12.1 Fuzzing the URL Instead of the Host Header

For virtual host discovery, the destination should normally remain fixed.

Incorrect approach for this purpose:

```bash
ffuf \
  -w subdomains.txt \
  -u http://FUZZ.example.local/
```

This attempts to use different hostnames as URL destinations.

The Host header approach is:

```bash
ffuf \
  -w subdomains.txt \
  -u http://192.0.2.10/ \
  -H "Host: FUZZ.example.local"
```

### 12.2 Ignoring the Default Virtual Host

Unknown hostnames may all return the same default website.

Without a baseline, these responses can be mistaken for valid virtual hosts.

### 12.3 Filtering Without Understanding the Responses

Filtering a response size before understanding what it represents can hide meaningful results.

Establish a baseline first.

### 12.4 Using an Incorrect Domain Suffix

If the target domain is `example.local`, testing:

```text
admin.example.com
```

does not test the intended hostname pattern.

Use the correct domain suffix for the authorized environment.

### 12.5 Treating Every Different Response as a Discovery

A response difference may be caused by:

- Default server behavior.
- Application errors.
- Redirects.
- Request validation.
- Network instability.

Manually verify interesting candidates.

### 12.6 Ignoring HTTPS

HTTPS introduces additional considerations.

TLS can use Server Name Indication (SNI) to identify the requested hostname during the TLS handshake.

Changing only the HTTP Host header does not necessarily change the hostname sent through SNI.

For HTTPS virtual host testing, understand how the connection hostname and HTTP Host header interact.

Do not assume that changing the Host header alone reproduces every browser request.

## 13. Practical Lab

Use a local web server configured with multiple virtual hosts.

The lab should provide:

- One server IP.
- A primary hostname.
- At least two additional virtual hostnames.
- A default response for unknown hostnames.

### Task 1 — Understand the Host Header

Send a request using curl:

```bash
curl -i \
  -H "Host: example.local" \
  http://127.0.0.1:8000/
```

Answer:

1. What does the Host header identify?
2. Does the destination IP change?
3. Why can the response differ when the Host header changes?

### Task 2 — Establish a Baseline

Send a request with an unknown hostname:

```bash
curl -i \
  -H "Host: nonexistent.example.local" \
  http://127.0.0.1:8000/
```

Record:

- Status code.
- Response size.
- Response headers.
- Response content.

Answer:

1. What is the default response?
2. How will you use this response during fuzzing?
3. Why is a baseline important?

### Task 3 — Prepare a Hostname Wordlist

Create `subdomains.txt`:

```text
admin
dev
staging
api
test
portal
```

Answer:

1. What does each word represent?
2. How does FFUF construct the complete hostname?
3. Why should the wordlist contain relevant candidates?

### Task 4 — Run Virtual Host Fuzzing

Run:

```bash
ffuf \
  -w subdomains.txt \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ.example.local"
```

Answer:

1. Which part of the request changes?
2. Which part remains constant?
3. What response differences did you observe?

### Task 5 — Apply Response Filtering

After establishing the default response size, use:

```bash
ffuf \
  -w subdomains.txt \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ.example.local" \
  -fs 4520
```

Replace `4520` with the actual baseline size observed in your lab.

Answer:

1. What does `-fs` filter?
2. Why should the baseline be established first?
3. Can response-size filtering hide meaningful results?

### Task 6 — Verify a Candidate

Select a candidate that produced a different response.

Send a direct request:

```bash
curl -i \
  -H "Host: admin.example.local" \
  http://127.0.0.1:8000/
```

Replace the hostname with an actual candidate from your lab.

Answer:

1. Does the response remain different?
2. Is the hostname associated with a distinct application?
3. What evidence supports your conclusion?

### Task 7 — Compare DNS and Virtual Host Discovery

For a hostname discovered in the lab:

1. Check whether it resolves through DNS.
2. Compare that result with the Host header test.
3. Explain why a virtual host may respond even when public DNS resolution is unavailable.

Use only your controlled lab environment.

### Task 8 — Write a Virtual Host Discovery Report

Include:

- Target IP.
- Primary hostname.
- Hostname wordlist.
- FFUF command.
- Baseline response.
- Interesting candidates.
- Response comparisons.
- Manual verification.
- Final observations.

## 14. Key Takeaways

- Virtual hosting allows multiple websites to share one server or IP address.
- Name-based virtual hosting uses the requested hostname to select a website.
- The HTTP Host header identifies the hostname requested by the client.
- FFUF can fuzz Host header values using `-H`.
- The URL can remain fixed while the Host header changes.
- Hostname wordlists provide candidate virtual hostnames.
- Response status, size, content, and timing can help identify differences.
- A baseline is essential for distinguishing default responses.
- `-fc` filters status codes.
- `-fs` filters response sizes.
- Virtual host fuzzing and DNS-based subdomain enumeration are different techniques.
- HTTPS testing can involve both HTTP Host and TLS SNI behavior.
- Interesting candidates must be manually verified.

## 15. Next Lesson

In the next lesson, we will explore **API and JSON Fuzzing**.

Topics will include:

- Understanding API endpoints.
- REST API request structures.
- JSON request and response formats.
- Fuzzing JSON properties.
- Testing API input values.
- API response analysis.
- Practical API fuzzing workflows.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official README](https://github.com/ffuf/ffuf/blob/master/README.md)
- [FFUF Official Wiki — CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9112 — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112)
- [RFC 6066 — TLS Extensions and Server Name Indication](https://www.rfc-editor.org/rfc/rfc6066)
- [MDN — Host Header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Host)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>