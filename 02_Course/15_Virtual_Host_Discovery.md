# 15 - Virtual Host Discovery

> **FFUF Master Academy — Course 15**

## 1. Introduction

Web servers can host multiple websites or applications using a single server infrastructure. This configuration is commonly known as virtual hosting.

A single IP address may serve several websites. The web server determines which website should handle a request based on information such as the requested hostname.

During web application reconnaissance, discovering virtual hosts can reveal applications and resources that are not immediately visible through ordinary directory discovery or public DNS records.

FFUF supports virtual host discovery by fuzzing the HTTP `Host` header.

In this lesson, we will explore virtual hosting, HTTP hostname resolution, the `Host` header, virtual host fuzzing, and response analysis.

## 2. Understanding Virtual Hosting

Virtual hosting allows a web server to host multiple websites using shared infrastructure.

For example, a single server may host:

```text
example.com
admin.example.com
dev.example.com
api.example.com
```

All these hostnames may resolve to the same IP address.

However, the web server can return different content depending on which hostname is requested.

### 2.1 How Virtual Hosting Works

Consider the following architecture:

```text
                 Client
                   |
                   v
             Server IP
             192.0.2.10
                   |
          HTTP Host Header
                   |
                   v
             Web Server
                   |
          Hostname Routing
                   |
       +-----------+-----------+
       |           |           |
       v           v           v
  example.com  admin.example  api.example
       |           |           |
       v           v           v
   Main Site   Admin Panel   API Service
```

The web server examines the requested hostname and selects the corresponding virtual host configuration.

### 2.2 Why Virtual Hosts Matter

Virtual hosts may expose different applications and environments.

| Virtual Host | Possible Purpose |
| ------------ | ---------------- |
| `www.example.com` | Main website |
| `admin.example.com` | Administrative interface |
| `dev.example.com` | Development environment |
| `staging.example.com` | Staging application |
| `api.example.com` | API service |
| `mail.example.com` | Mail-related web interface |

These are illustrative examples. Actual hostnames and their functions depend on the target environment.

Discovering additional virtual hosts can expand the understanding of an application's attack surface.

## 3. Understanding the HTTP Host Header

The HTTP `Host` header identifies the hostname targeted by an HTTP/1.1 request.

Example:

```http
GET / HTTP/1.1
Host: example.com
```

The server can use this value to determine which virtual host should process the request.

Consider another request:

```http
GET / HTTP/1.1
Host: admin.example.com
```

Although both requests may connect to the same IP address, the server can return different websites.

### 3.1 Host Header Components

| Component | Description |
| --------- | ----------- |
| `Host` | HTTP request header name |
| `example.com` | Requested hostname |
| `:8080` | Optional port information |

Example:

```http
Host: example.com:8080
```

The hostname and port together identify the requested authority for an HTTP/1.1 request.

### 3.2 Host Header vs URL Hostname

Consider this URL:

```text
http://example.com/
```

The hostname is part of the URL.

The HTTP request also contains:

```http
Host: example.com
```

Normally, the HTTP client derives the Host header from the URL.

However, the header can be explicitly supplied or overridden.

This distinction is important for virtual host discovery because FFUF can connect to one server address while testing different hostnames through the `Host` header.

## 4. Understanding DNS and Virtual Hosts

DNS and virtual hosting are related but different concepts.

DNS translates domain names into network addresses.

Virtual hosting determines which website or application the web server should return for a particular hostname.

### 4.1 DNS Resolution

A simplified DNS resolution process:

```text
example.com
     |
     v
 DNS Resolver
     |
     v
192.0.2.10
```

Several hostnames can resolve to the same IP address.

### 4.2 Virtual Host Routing

After the connection reaches the server, the requested hostname can influence which virtual host handles the request.

```text
admin.example.com
         |
         v
    Server IP
         |
         v
    Web Server
         |
         v
 Virtual Host Selection
         |
         v
 Administrative Website
```

### 4.3 DNS Enumeration vs Virtual Host Discovery

| Technique | Main Objective |
| --------- | -------------- |
| DNS enumeration | Identify hostnames through DNS information |
| Subdomain discovery | Find possible subdomains |
| Virtual host discovery | Identify hostnames recognized by the web server |

A hostname may be configured on the web server without having a publicly available DNS record.

This is one reason virtual host discovery can complement DNS enumeration.

## 5. Understanding Virtual Host Fuzzing

Virtual host fuzzing tests different hostname values by replacing the `FUZZ` keyword inside the HTTP `Host` header.

FFUF sends requests using the supplied wordlist and allows the server to respond to each hostname.

General structure:

```bash
ffuf -w vhosts.txt \
-u http://TARGET_IP/ \
-H "Host: FUZZ"
```

| Component | Description |
| --------- | ----------- |
| `-w vhosts.txt` | Candidate hostname wordlist |
| `-u` | Target server URL |
| `-H` | Defines an HTTP header |
| `Host: FUZZ` | Fuzzing location |
| `FUZZ` | Replaced with each wordlist entry |

Example wordlist:

```text
admin.example.com
dev.example.com
staging.example.com
api.example.com
test.example.com
```

FFUF sends a request for each candidate hostname.

## 6. Basic Virtual Host Discovery

The official FFUF usage examples demonstrate virtual host discovery by fuzzing the `Host` header and filtering the default virtual host response.

Example:

```bash
ffuf -w vhosts.txt \
-u http://192.0.2.10/ \
-H "Host: FUZZ" \
-fs 4242
```

In this example:

- FFUF connects to `192.0.2.10`.
- The `Host` header changes for each wordlist entry.
- Responses with a size of `4242` bytes are filtered out.

The value `4242` is only an illustrative example. It must be replaced with the actual baseline response size observed in the target environment.

### 6.1 Why Filter the Default Response?

A web server may return the same default website when it receives an unknown hostname.

For example:

```text
unknown.example.com
random.example.com
invalid.example.com
```

These hostnames may all return an identical default response.

If this behavior is not accounted for, the output can contain many uninteresting results.

Filtering the baseline response helps reduce this noise.

## 7. Establishing a Baseline Response

Before starting a virtual host scan, determine how the server responds to an unknown hostname.

A baseline request can use a deliberately invalid hostname.

Example:

```bash
curl -i \
-H "Host: nonexistent.example.com" \
http://192.0.2.10/
```

Record the response characteristics.

| Characteristic | Example |
| -------------- | ------- |
| Status code | `200` |
| Response size | `4242` |
| Word count | `500` |
| Line count | `80` |
| Response content | Default website |

These values are examples, not expected universal results.

The actual response may vary depending on the web server and virtual host configuration.

### 7.1 Comparing Baseline Responses

Test more than one invalid hostname if necessary.

Example:

```bash
curl -s \
-H "Host: invalid-one.example.com" \
http://192.0.2.10/ | wc -c
```

```bash
curl -s \
-H "Host: invalid-two.example.com" \
http://192.0.2.10/ | wc -c
```

If the responses are identical, they may represent the server's default virtual host behavior.

However, response size alone is not sufficient to establish that two responses are equivalent. Compare their content and other response characteristics as well.

## 8. Fuzzing Subdomain Prefixes

Sometimes the target hostname is known, but the complete virtual host is not.

For example, the main domain is:

```text
example.com
```

Potential virtual hosts may include:

```text
admin.example.com
dev.example.com
api.example.com
```

Instead of storing complete hostnames in the wordlist, you can fuzz only the prefix.

Example wordlist:

```text
admin
dev
staging
api
test
```

FFUF command:

```bash
ffuf -w subdomains.txt \
-u http://192.0.2.10/ \
-H "Host: FUZZ.example.com"
```

FFUF generates requests using:

```http
Host: admin.example.com
```

```http
Host: dev.example.com
```

```http
Host: staging.example.com
```

```http
Host: api.example.com
```

This approach is useful when testing candidate subdomain names against a known domain.

## 9. Using Matchers and Filters

Virtual host discovery often produces many responses that look similar.

FFUF provides matchers and filters to help identify meaningful differences.

### 9.1 Response Size Filtering

The `-fs` option filters responses by size.

Example:

```bash
ffuf -w subdomains.txt \
-u http://192.0.2.10/ \
-H "Host: FUZZ.example.com" \
-fs 4242
```

This excludes responses whose size is exactly `4242` bytes.

### 9.2 Status Code Filtering

The `-fc` option filters responses by HTTP status code.

Example:

```bash
ffuf -w subdomains.txt \
-u http://192.0.2.10/ \
-H "Host: FUZZ.example.com" \
-fc 404
```

This excludes responses returning HTTP `404`.

### 9.3 Matching Specific Status Codes

The `-mc` option selects which HTTP status codes should be displayed.

Example:

```bash
ffuf -w subdomains.txt \
-u http://192.0.2.10/ \
-H "Host: FUZZ.example.com" \
-mc 200,301,302,403
```

This matches the specified status codes.

### 9.4 Choosing the Correct Filter

| Option | Function |
| ------ | -------- |
| `-mc` | Matches response status codes |
| `-fc` | Filters response status codes |
| `-ms` | Matches response sizes |
| `-fs` | Filters response sizes |
| `-mr` | Matches response text using a regular expression |
| `-fr` | Filters response text using a regular expression |

Do not select filters without first understanding the target's baseline behavior.

A legitimate virtual host might return `403`, `301`, or another status instead of `200`.

## 10. Understanding Response Differences

A virtual host may produce different responses even when the HTTP status code remains the same.

Example:

```text
admin.example.com     [Status: 200, Size: 3500]
dev.example.com       [Status: 200, Size: 5200]
staging.example.com   [Status: 200, Size: 3500]
api.example.com       [Status: 403, Size: 250]
```

The different response sizes may indicate different virtual host configurations.

However, a response difference does not automatically prove that a valid virtual host exists.

Investigate the following characteristics:

| Characteristic | What to Examine |
| -------------- | --------------- |
| Status code | Does the server return a different status? |
| Response size | Is the response different from the baseline? |
| Page title | Does the returned page identify another application? |
| Headers | Are there different server or application headers? |
| Redirect location | Does the server redirect to another hostname? |
| Response content | Does the body contain application-specific information? |

Interesting results should be verified with additional requests.

## 11. Virtual Host Discovery and HTTPS

HTTPS introduces another hostname-related mechanism: Server Name Indication (SNI).

SNI is a TLS extension that allows a client to indicate the hostname it wants to reach during the TLS handshake.

This information can help a server select the appropriate TLS certificate.

### 11.1 Host Header and SNI Are Different

Consider an HTTPS request:

```text
https://example.com/
```

Two separate hostname-related mechanisms may be involved:

| Mechanism | Purpose |
| --------- | ------- |
| SNI | Identifies the requested hostname during TLS negotiation |
| HTTP Host header | Identifies the requested hostname in the HTTP request |

Changing the HTTP `Host` header does not necessarily change the SNI hostname.

This distinction matters when testing HTTPS virtual hosts.

For example:

```bash
ffuf -w subdomains.txt \
-u https://example.com/ \
-H "Host: FUZZ.example.com"
```

The URL hostname remains `example.com`, while the HTTP Host header changes.

The TLS connection is still initiated using the URL hostname for SNI.

If a target requires a different SNI hostname, simply changing the HTTP Host header may not be sufficient.

### 11.2 HTTPS Verification Considerations

When testing HTTPS virtual hosts, consider:

- Whether the target certificate is valid.
- Which hostname is used for SNI.
- Whether the certificate covers the requested hostname.
- Whether the web server uses different TLS configurations.
- Whether the HTTP Host header matches the intended virtual host.

The `-k` option can disable TLS certificate verification, but it does not change the SNI hostname.

Use this option only when appropriate for an authorized test environment.

## 12. Virtual Host Discovery Workflow

The following workflow combines the techniques covered in this lesson.

### Step 1 — Identify the Target

Determine the authorized target IP address and known domain.

Example:

```text
Target IP: 192.0.2.10
Domain: example.com
```

### Step 2 — Establish the Baseline

Send a request using an invalid hostname:

```bash
curl -i \
-H "Host: invalid.example.com" \
http://192.0.2.10/
```

Record the status code, response size, and content.

### Step 3 — Create a Wordlist

Create a file named `subdomains.txt`:

```text
admin
dev
staging
api
test
mail
portal
```

### Step 4 — Run Virtual Host Fuzzing

```bash
ffuf -w subdomains.txt \
-u http://192.0.2.10/ \
-H "Host: FUZZ.example.com"
```

### Step 5 — Reduce Response Noise

If invalid hostnames return a consistent response size, filter that baseline.

Example:

```bash
ffuf -w subdomains.txt \
-u http://192.0.2.10/ \
-H "Host: FUZZ.example.com" \
-fs 4242
```

Replace `4242` with the measured baseline size.

### Step 6 — Analyze Interesting Results

Inspect:

- Status codes.
- Response sizes.
- Page titles.
- Response headers.
- Redirect locations.
- Application content.

### Step 7 — Verify Discovered Hostnames

Send a direct request using the candidate hostname.

Example:

```bash
curl -i \
-H "Host: admin.example.com" \
http://192.0.2.10/
```

Compare it with the baseline response.

### Step 8 — Document Findings

Record each verified hostname, its response behavior, and the evidence supporting the discovery.

## 13. Common Mistakes

| Mistake | Why It Is a Problem | Solution |
| ------- | ------------------ | -------- |
| Fuzzing the URL instead of the Host header | Tests paths rather than virtual host routing | Place `FUZZ` inside `Host` |
| Ignoring the default response | Produces many false positives | Establish a baseline first |
| Using an arbitrary response size filter | May hide legitimate results | Measure the actual baseline |
| Assuming every different response is a valid host | Response differences can have other causes | Verify the hostname manually |
| Confusing DNS enumeration with vhost discovery | They test different mechanisms | Understand their individual purposes |
| Ignoring redirects | A virtual host may redirect to another hostname | Inspect redirect locations |
| Assuming Host changes SNI | TLS negotiation happens before the HTTP request | Understand the difference between SNI and Host |
| Using an irrelevant wordlist | Candidate hostnames may not match the target | Select domain-relevant entries |
| Ignoring response content | Different applications may have similar response sizes | Inspect page content and headers |

## 14. Practical Exercise

Complete the following exercises using an authorized local virtual hosting lab.

**Exercise 1 — Understanding Virtual Hosting**

Explain how one web server can host multiple websites using a single IP address.

Identify the role of the HTTP `Host` header.

**Exercise 2 — Basic Host Header Fuzzing**

Create a wordlist containing:

```text
admin.example.com
dev.example.com
staging.example.com
api.example.com
test.example.com
```

Construct an FFUF command that tests these hostnames against:

```text
http://192.0.2.10/
```

**Exercise 3 — Subdomain Prefix Fuzzing**

Create a wordlist containing:

```text
admin
dev
staging
api
portal
```

Construct a command that places each entry before:

```text
.example.com
```

**Exercise 4 — Baseline Analysis**

Send requests using two invalid hostnames.

Compare:

- HTTP status.
- Response size.
- Response content.
- Redirect behavior.

Determine whether the server returns a consistent default response.

**Exercise 5 — Response Filtering**

Assume the default response size is `4242` bytes.

Construct an FFUF command that filters responses of this size using `-fs`.

**Exercise 6 — HTTPS and SNI**

Explain the difference between:

- The hostname used by the HTTPS URL.
- The hostname supplied through the HTTP `Host` header.
- The hostname indicated through SNI.

Explain why changing only the Host header may not be sufficient for every HTTPS virtual host test.

**Exercise 7 — Result Verification**

Choose an interesting result from your lab scan.

Send a direct request using the candidate hostname and compare it with the baseline.

Explain why the result should be manually verified.

## 15. Key Takeaways

- Virtual hosting allows multiple websites to share server infrastructure.
- The HTTP `Host` header identifies the hostname requested by an HTTP/1.1 client.
- Different hostnames can return different applications from the same IP address.
- DNS enumeration and virtual host discovery are related but different techniques.
- FFUF can discover virtual hosts by placing `FUZZ` inside the `Host` header.
- The `-H` option supplies the custom Host header.
- The `-fs` option can filter responses matching a known default response size.
- Response status, size, headers, redirects, and content should be analyzed together.
- HTTPS introduces SNI, which is separate from the HTTP Host header.
- Discovered hostnames should be verified manually before being documented as valid virtual hosts.

## 16. Next Lesson

**Lesson 16 — Parameter Name Fuzzing**

In the next lesson, we will explore how web applications process URL parameters, how to discover unknown parameter names, and how FFUF can automate parameter name discovery through systematic fuzzing.

## References

- [FFUF Official GitHub Repository — Virtual Host Discovery](https://github.com/ffuf/ffuf)
- [FFUF Official Usage Examples](https://github.com/ffuf/ffuf#usage)
- [FFUF CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9113 — HTTP/2](https://www.rfc-editor.org/rfc/rfc9113)
- [RFC 6066 — TLS Extensions and Server Name Indication](https://www.rfc-editor.org/rfc/rfc6066)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>