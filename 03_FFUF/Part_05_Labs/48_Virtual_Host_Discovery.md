# 48 - Virtual Host Discovery

> **FFUF Master Academy — Part 05: Practical Labs**

## 1. Introduction

A single web server can host multiple websites or applications under the same IP address.

This is commonly achieved through **virtual hosting**.

For example, the following hostnames may resolve to the same server:

```text
example.local
admin.example.local
dev.example.local
api.example.local
```

Although they share an IP address, the server may return different content depending on the hostname requested.

FFUF can automate the testing of candidate hostnames by fuzzing the HTTP `Host` header.

In this lesson, you will learn how to:

- Understand virtual hosting.
- Identify the role of the HTTP Host header.
- Distinguish DNS discovery from virtual host discovery.
- Build hostname wordlists.
- Use FFUF to fuzz virtual host candidates.
- Compare HTTP responses.
- Identify false positives.
- Validate potential virtual hosts.

All practical exercises must be performed against systems you own or have explicit authorization to test.

## 2. Understanding Virtual Hosting

Virtual hosting allows one web server to serve multiple websites or applications.

A simplified example:

```text
                    Web Server
                  192.0.2.10
                       |
          +------------+------------+
          |            |            |
       example      admin         api
       .local       .local       .local
          |            |            |
       Website      Admin         API
                    Panel       Application
```

The server examines the requested hostname and determines which virtual host should handle the request.

This means that accessing the same IP address with different hostnames can produce different responses.

## 3. Understanding the Host Header

The HTTP `Host` header identifies the hostname requested by the client.

Example:

```http
GET / HTTP/1.1
Host: example.local
```

Another request:

```http
GET / HTTP/1.1
Host: admin.example.local
```

Both requests can reach the same IP address, but the web server may route them to different applications.

This is the key concept behind virtual host discovery.

## 4. Virtual Host Discovery vs. DNS Discovery

These techniques are related but not identical.

| Technique | What it tests |
|---|---|
| DNS discovery | Whether a hostname resolves through DNS |
| Virtual host discovery | Whether a server responds differently to a requested hostname |

A hostname can be configured as a virtual host without having a publicly accessible DNS record.

Similarly, a hostname may resolve through DNS but not correspond to a configured website.

FFUF's Host-header fuzzing tests server behavior rather than directly querying DNS.

## 5. Preparing the Lab

The existing academy server runs at:

```text
http://127.0.0.1:8000
```

First, verify that it responds:

```bash
curl -i http://127.0.0.1:8000/
```

Now send a request with a custom Host header:

```bash
curl -i \
  -H "Host: example.local" \
  http://127.0.0.1:8000/
```

Try another hostname:

```bash
curl -i \
  -H "Host: admin.example.local" \
  http://127.0.0.1:8000/
```

Observe the responses.

**Important lab limitation:** The existing academy Python server does not implement separate virtual-host routing. These requests demonstrate how the Host header is transmitted, but they will not establish real virtual hosts or produce meaningful hostname-specific discoveries.

The following FFUF exercises therefore demonstrate the testing workflow. Identical responses are expected from this server.

## 6. Creating a Hostname Wordlist

Create:

```text
wordlists/vhosts.txt
```

Add the following candidate names:

```text
example.local
admin.example.local
dev.example.local
test.example.local
api.example.local
staging.example.local
portal.example.local
dashboard.example.local
```

A hostname wordlist contains candidate virtual hostnames to test.

For a real authorized assessment, candidates should be relevant to the target environment and its naming conventions.

## 7. Basic Virtual Host Fuzzing

The primary technique is placing `FUZZ` inside the Host header.

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/vhosts.txt \
  -H "Host: FUZZ"
```

FFUF replaces `FUZZ` with each hostname.

For example, it sends requests containing:

```http
Host: example.local
```

```http
Host: admin.example.local
```

```http
Host: dev.example.local
```

The destination URL remains unchanged:

```text
http://127.0.0.1:8000/
```

Only the Host header changes.

## 8. Understanding the Results

When reviewing virtual host fuzzing results, examine:

- HTTP status code.
- Response size.
- Word count.
- Line count.
- Redirect destination.
- Response body.
- Server behavior.

Example of a hypothetical result:

```text
admin.example.local     [Status: 200, Size: 2450]
dev.example.local       [Status: 403, Size: 820]
api.example.local       [Status: 200, Size: 640]
```

These differences may indicate that the server handles the hostnames differently.

However, a response difference is not automatically proof of a valid virtual host.

The server may return different responses because of:

- Unknown-host handling.
- Application-level routing.
- Default virtual host configuration.
- Redirect behavior.
- Proxy configuration.
- Request validation.

Always investigate the actual response.

## 9. Identifying Baseline Responses

A baseline response is the reference response used to compare candidate inputs.

Send a request using an intentionally unrelated hostname:

```bash
curl -i \
  -H "Host: invalid-baseline.local" \
  http://127.0.0.1:8000/
```

Record:

- Status code.
- Response size.
- Response body.
- Redirect behavior.

Now compare candidate hostnames against this baseline.

If every candidate produces the same response, there may be no useful hostname-specific distinction in the current environment.

A baseline is especially important because default virtual hosts can respond successfully even when the requested hostname is unknown.

## 10. Filtering Common Responses

Suppose an authorized target returns the same response size for every unknown hostname.

You can filter that size:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/vhosts.txt \
  -H "Host: FUZZ" \
  -fs 2450
```

Replace `2450` with the actual baseline size observed in your environment.

Other useful filters include:

| Option | Purpose |
|---|---|
| `-fc` | Filter by HTTP status code |
| `-fs` | Filter by response size |
| `-fw` | Filter by word count |
| `-fl` | Filter by line count |
| `-fr` | Filter by response regular expression |

Do not blindly filter all common responses. A legitimate virtual host can return the same status code or response size as the default website.

## 11. Using Matchers

Matchers select responses according to specified conditions.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/vhosts.txt \
  -H "Host: FUZZ" \
  -mc 200
```

This displays responses with HTTP status code `200`.

You can combine matchers and filters to narrow the results.

Remember:

- Matchers determine which responses are included.
- Filters determine which responses are excluded.
- Neither mechanism confirms that a hostname represents a distinct application.

## 12. Testing a Specific Application Path

Virtual hosts may behave differently depending on the requested path.

For example:

```bash
ffuf \
  -u http://127.0.0.1:8000/admin \
  -w wordlists/vhosts.txt \
  -H "Host: FUZZ"
```

This tests candidate hostnames while requesting `/admin`.

Compare the results with a scan of `/`.

A virtual host may expose different routes or application behavior, but this must be validated against the target's actual configuration.

The academy server has a simple `/admin` route and does not associate it with individual hostnames.

## 13. Common Virtual Host Discovery Challenges

### 13.1 Default Virtual Hosts

A web server may send every unknown hostname to a default website.

This can cause many false positives.

Compare candidate responses against an unknown-host baseline.

### 13.2 Wildcard DNS

Some environments resolve many or all subdomains to the same IP address.

DNS resolution alone does not prove that every hostname is configured as a separate virtual host.

### 13.3 Reverse Proxies

A reverse proxy may route requests according to the Host header before forwarding them to an application.

The response may therefore be generated by a proxy, an application server, or another component.

### 13.4 Redirects

A hostname may redirect to another hostname.

Inspect the `Location` header and follow redirects manually when appropriate.

### 13.5 Authentication and Access Restrictions

A virtual host may exist but require authentication or restrict access.

A `401` or `403` response does not necessarily mean the hostname is invalid.

## 14. Saving Results

Save the FFUF output:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/vhosts.txt \
  -H "Host: FUZZ" \
  -o results/vhost-discovery.json \
  -of json
```

Inspect the result:

```bash
python -m json.tool results/vhost-discovery.json
```

Keep the output together with your baseline observations.

A useful report should distinguish:

- Candidate hostname.
- Observed response.
- Difference from baseline.
- Manual validation result.
- Confidence in the finding.

## 15. Practical Lab Exercises

### Exercise 1 — Inspect the Host Header

Send two requests:

```bash
curl -i \
  -H "Host: example.local" \
  http://127.0.0.1:8000/
```

```bash
curl -i \
  -H "Host: admin.example.local" \
  http://127.0.0.1:8000/
```

Explain which part of the HTTP request changes.

### Exercise 2 — Create a Hostname Wordlist

Create `wordlists/vhosts.txt` with at least eight candidate hostnames.

Explain why a wordlist should contain relevant candidates rather than arbitrary values.

### Exercise 3 — Run a Basic FFUF Scan

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/vhosts.txt \
  -H "Host: FUZZ"
```

Record the response codes and sizes.

### Exercise 4 — Establish a Baseline

Send:

```bash
curl -i \
  -H "Host: invalid-baseline.local" \
  http://127.0.0.1:8000/
```

Compare this response with the FFUF results.

### Exercise 5 — Test a Different Path

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/admin \
  -w wordlists/vhosts.txt \
  -H "Host: FUZZ"
```

Compare the results with the scan of `/`.

### Exercise 6 — Apply a Filter

Use the actual baseline response size:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/vhosts.txt \
  -H "Host: FUZZ" \
  -fs 2450
```

Replace `2450` with the measured size.

Explain what filtering changes and what information it may hide.

### Exercise 7 — Export Results

Run the scan with JSON output:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -w wordlists/vhosts.txt \
  -H "Host: FUZZ" \
  -o results/vhost-exercise.json \
  -of json
```

Inspect the generated file.

### Exercise 8 — Analyze the Lab Limitation

The academy server does not implement virtual-host routing.

Explain:

1. Why the requests still contain different Host headers.
2. Why the responses may remain identical.
3. What additional server configuration would be needed for a realistic virtual-host lab.
4. Why identical results do not prove that virtual hosting is absent on other servers.

## 16. Lab Report

Create:

```text
reports/virtual-host-discovery.md
```

Use this template:

```markdown
# Virtual Host Discovery Report

## 1. Environment
- Target:
- FFUF version:
- Operating system:

## 2. Wordlist
- File:
- Number of candidates:
- Candidate naming strategy:

## 3. Request Configuration
- URL:
- Host header:
- Requested path:

## 4. Baseline
- Baseline hostname:
- HTTP status:
- Response size:
- Redirect behavior:

## 5. FFUF Results
- Total requests:
- Displayed responses:
- Status codes:
- Response differences:

## 6. Filtering
- Applied filters:
- Reason for filtering:
- Potential information loss:

## 7. Manual Validation
- Candidate hostname:
- Manual request:
- Observed behavior:
- Validation result:

## 8. Limitations
- Does the lab implement virtual-host routing?
- Were hostname-specific responses observed?
- What additional setup is required?

## 9. Conclusion
- What did the scan demonstrate?
- Which results require further investigation?
```

## 17. Common Mistakes

### Mistake 1 — Confusing DNS and Virtual Hosting

DNS resolution and HTTP virtual-host routing are separate mechanisms.

### Mistake 2 — Fuzzing the URL Instead of the Host Header

For this technique, the candidate hostname belongs in:

```http
Host: FUZZ
```

### Mistake 3 — Ignoring the Default Host

Unknown hostnames may receive the default website response.

Always establish a baseline.

### Mistake 4 — Filtering Too Aggressively

A valid virtual host may share response characteristics with the default website.

Review filters carefully.

### Mistake 5 — Assuming HTTP 200 Means Success

A successful HTTP response does not prove that a distinct virtual host exists.

### Mistake 6 — Ignoring Redirects

Redirect destinations may reveal important routing behavior.

### Mistake 7 — Treating the Academy Server as a Full Virtual Host Environment

The current Python server does not implement hostname-based routing.

Use its results to practice request construction, not to claim actual virtual-host discoveries.

## 18. Knowledge Check

1. What is virtual hosting?
2. What is the purpose of the HTTP Host header?
3. How does virtual host discovery differ from DNS discovery?
4. Where should `FUZZ` be placed when testing hostnames?
5. Why is a baseline response important?
6. What is a default virtual host?
7. How can wildcard DNS affect discovery?
8. Why should redirects be inspected?
9. Does HTTP 200 prove that a virtual host exists?
10. Why can filtering hide useful results?
11. Does the academy server implement virtual-host routing?
12. What additional configuration would make the lab more realistic?

## 19. Key Takeaways

- Virtual hosting allows multiple websites to share a server.
- The HTTP Host header identifies the requested hostname.
- FFUF can test candidate hostnames by fuzzing this header.
- DNS discovery and virtual host discovery are different techniques.
- Baseline comparisons help identify meaningful response differences.
- Default virtual hosts and wildcard DNS can produce misleading results.
- Matchers and filters help organize responses but require careful configuration.
- Manual validation is essential.
- The current academy server demonstrates Host-header fuzzing but does not implement virtual-host routing.

## 20. Next Lesson

**49 - GET Parameter Fuzzing**

In the next lesson, you will explore GET parameter fuzzing.

You will learn how to:

- Identify query parameters.
- Understand URL query strings.
- Fuzz parameter names and values.
- Use FFUF with parameter wordlists.
- Analyze response differences.
- Recognize false positives and validate findings.

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>