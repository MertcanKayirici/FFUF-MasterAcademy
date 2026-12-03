# Lab 31 — Virtual Host Assessment

## 1. Lab Overview

Web servers can host multiple websites or applications on a single IP address.

Virtual hosting allows a server to select an application or website based on the hostname supplied in an HTTP request.

For example, the same server might host:

```text
example.test
admin.example.test
api.example.test
dev.example.test
```

Although these hostnames may resolve to the same IP address, the server can return different content depending on the requested hostname.

Virtual Host (VHost) assessment is the process of identifying and examining these hostname-dependent responses.

In this lab, you will use FFUF to construct requests with different `Host` headers, compare server responses, and document potential virtual hosts.

The focus is on authorized hostname discovery and response analysis.

### Learning Objectives

By completing this lab, you will learn how to:

- Understand HTTP virtual hosting.
- Distinguish VHost discovery from DNS subdomain enumeration.
- Understand the HTTP Host header.
- Establish a baseline response.
- Discover candidate virtual hosts with FFUF.
- Use custom keywords in HTTP headers.
- Compare hostname-dependent responses.
- Use response matching and filtering.
- Understand automatic calibration.
- Verify candidate virtual hosts manually.
- Preserve and document assessment results.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| Assessment type | Virtual host discovery |
| Main input | Host header wordlist |
| Output format | JSON |

**Authorization requirement:** Perform these exercises only against systems you own or have explicit permission to assess.

---

## 2. Understanding Virtual Hosting

A web server can host multiple websites on the same IP address.

The server can use the HTTP Host header to determine which website should handle a request.

### Example Request

```http
GET / HTTP/1.1
Host: example.test
```

The server receives the request and can use `example.test` to select the appropriate virtual host.

A different request may use:

```http
GET / HTTP/1.1
Host: admin.example.test
```

The server may return a different application or website.

### Why Is This Important?

A virtual host might expose:

- An administration interface.
- A development application.
- An internal dashboard.
- An API.
- A staging website.
- An alternative application environment.

These are possible use cases, not guaranteed findings.

The purpose of assessment is to identify which hostnames are actually configured and how they behave.

---

## 3. VHost Discovery vs. Subdomain Enumeration

These techniques are related but different.

### DNS Subdomain Enumeration

DNS enumeration attempts to identify subdomains through DNS records.

For example:

```text
www.example.test
admin.example.test
api.example.test
dev.example.test
```

The goal is to discover hostnames associated with a domain.

### Virtual Host Discovery

VHost discovery sends HTTP requests with different Host header values.

Example:

```http
Host: admin.example.test
```

The goal is to determine whether the HTTP server responds differently for that hostname.

### Comparison

| Feature | DNS Enumeration | VHost Discovery |
|---|---|---|
| Primary mechanism | DNS queries | HTTP requests |
| Main target | DNS records | HTTP server |
| Input | Subdomain names | Hostname candidates |
| Main observation | DNS response | HTTP response |
| Typical tool | DNS enumeration tools | FFUF |
| Main question | Does this hostname resolve? | Does this hostname select a different web application? |

### Important

A hostname does not need to resolve through public DNS for you to test it as an HTTP Host header when you already know the server's IP address.

Likewise, a hostname resolving to an IP address does not prove that a corresponding virtual host is configured.

---

## 4. Understanding the Host Header

The Host header identifies the hostname requested by an HTTP client.

Example:

```http
GET / HTTP/1.1
Host: example.test
```

When testing VHosts, FFUF replaces a keyword inside this header.

Example:

```bash
-H "Host: FUZZ.example.test"
```

If the wordlist contains:

```text
admin
api
dev
staging
```

FFUF generates requests with:

```http
Host: admin.example.test
Host: api.example.test
Host: dev.example.test
Host: staging.example.test
```

The target URL can still point to the known IP address.

This allows you to test hostname-dependent behavior without changing the network destination.

---

## 5. Establish a Baseline

Before performing VHost discovery, establish how the target responds to different Host header values.

A baseline helps identify the default virtual host and common responses.

### Baseline 1 — Default Host

```bash
curl -i http://127.0.0.1:8000/
```

### Baseline 2 — Custom Host

```bash
curl -i \
  -H "Host: unknown.example.test" \
  http://127.0.0.1:8000/
```

### Baseline 3 — Candidate Host

```bash
curl -i \
  -H "Host: admin.example.test" \
  http://127.0.0.1:8000/
```

### Record Your Observations

| Attribute | Default Host | Unknown Host | Candidate Host |
|---|---|---|---|
| Status code | Record | Record | Record |
| Response size | Record | Record | Record |
| Content-Type | Record | Record | Record |
| Response body | Record | Record | Record |
| Redirect | Record | Record | Record |

### What Are You Looking For?

Compare:

- Status codes.
- Response sizes.
- Word counts.
- Line counts.
- Response body content.
- Redirect destinations.
- Server headers.
- Application-specific messages.

A meaningful difference may indicate hostname-dependent behavior.

However, a different response alone does not prove that a separate virtual host exists.

---

## 6. Prepare a VHost Wordlist

Create:

```text
wordlists/vhosts.txt
```

Add candidate hostnames:

```text
www
admin
api
dev
development
test
testing
staging
stage
portal
dashboard
mail
internal
intranet
support
```

These are common hostname candidates.

They are not guaranteed to exist on the local training server.

### Wordlist Design

A useful VHost wordlist should:

- Contain relevant hostname candidates.
- Include application-specific names.
- Avoid unnecessary duplicates.
- Use consistent naming.
- Be appropriate for the target's scope.

For a real authorized assessment, hostname candidates should be informed by the application's naming conventions and available documentation.

---

## 7. Basic Virtual Host Discovery

The basic VHost discovery command places `FUZZ` inside the Host header.

### FFUF Command

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ.example.test" \
  -mc all \
  -o results/lab31-vhosts-basic.json \
  -of json
```

### Command Breakdown

| Option | Purpose |
|---|---|
| `-w` | Loads the hostname wordlist. |
| `-u` | Defines the target URL. |
| `-H` | Adds a custom HTTP header. |
| `FUZZ` | Marks the hostname position. |
| `-mc all` | Includes all HTTP status codes. |
| `-o` | Saves the results. |
| `-of json` | Uses JSON output. |

### Example Requests

FFUF generates requests such as:

```http
GET / HTTP/1.1
Host: admin.example.test
```

```http
GET / HTTP/1.1
Host: api.example.test
```

```http
GET / HTTP/1.1
Host: dev.example.test
```

### Analyze the Results

Look for responses that differ from the baseline.

Pay attention to:

- Response size.
- Status code.
- Word count.
- Line count.
- Redirects.
- Response content.

### Important Local Environment Limitation

The local training server at `127.0.0.1:8000` does not implement meaningful Host-header-based virtual hosting.

You can execute the commands and observe how FFUF constructs requests, but you should not expect the local application to reveal separate virtual hosts.

This lab demonstrates the assessment workflow, not guaranteed VHost discoveries.

---

## 8. Understanding Response Filtering

A web server may return the same default response for every unknown hostname.

This creates noise during VHost discovery.

For example, several candidate hostnames might all return:

```text
Status: 200
Size: 1200
Words: 150
Lines: 40
```

These values are illustrative.

If the response is identical across candidates, the results may not represent separate virtual hosts.

### Identify the Baseline Response

Use a hostname that is unlikely to exist:

```bash
curl -i \
  -H "Host: nonexistent-987.example.test" \
  http://127.0.0.1:8000/
```

Record its response characteristics.

### Filter a Known Response Size

Suppose the baseline response size is 1200 bytes.

You can use:

```bash
-fs 1200
```

Replace `1200` with the actual baseline size from your target.

### Example Filtered Scan

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ.example.test" \
  -mc all \
  -fs SIZE \
  -o results/lab31-vhosts-filtered.json \
  -of json
```

### Important

Do not copy an example response size into your actual scan without measuring the baseline.

Response sizes can change because of:

- Dynamic content.
- Timestamps.
- Random identifiers.
- Different error pages.
- Server configuration.
- Application state.

A single response-size filter may also hide interesting results that happen to have the same size.

---

## 9. Advanced Matching and Filtering

FFUF provides several response matching and filtering options.

| Option | Purpose |
|---|---|
| `-mc` | Match HTTP status codes. |
| `-fc` | Filter HTTP status codes. |
| `-ms` | Match response sizes. |
| `-fs` | Filter response sizes. |
| `-mw` | Match word counts. |
| `-fw` | Filter word counts. |
| `-ml` | Match line counts. |
| `-fl` | Filter line counts. |
| `-mr` | Match response patterns. |
| `-fr` | Filter response patterns. |

### Match All Responses

```bash
-mc all
```

### Exclude Not Found Responses

```bash
-fc 404
```

### Match a Response Pattern

```bash
-mr "Welcome"
```

### Exclude a Known Error Pattern

```bash
-fr "Not Found"
```

### Example

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ.example.test" \
  -mc all \
  -fc 404 \
  -o results/lab31-vhosts-matched.json \
  -of json
```

### Important

Do not assume that HTTP 200 means a valid VHost.

Likewise, HTTP 403 may be worth investigating because it can indicate that a server recognizes a hostname but restricts access.

Always compare the response with your baseline.

---

## 10. Automatic Calibration

FFUF supports automatic response calibration.

Calibration helps identify common response patterns that may otherwise create noise.

### Enable Automatic Calibration

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ.example.test" \
  -ac \
  -o results/lab31-vhosts-calibrated.json \
  -of json
```

### What Does `-ac` Do?

The `-ac` option enables automatic calibration.

FFUF uses calibration requests to identify responses that should be treated as common baseline behavior.

### Per-Host Calibration

FFUF also provides:

```bash
-ach
```

This enables calibration per host.

Example:

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ.example.test" \
  -ac \
  -ach \
  -o results/lab31-vhosts-per-host.json \
  -of json
```

### Compare the Results

Compare:

- Uncalibrated output.
- Automatically calibrated output.
- Per-host calibrated output.

### Important

Calibration is not proof that a hostname exists.

It is a response-noise reduction technique.

Manual verification remains necessary.

---

## 11. Testing Different URL Paths

Virtual hosts may expose different content depending on the requested path.

Once a candidate hostname is identified, examine relevant paths.

### Example Candidate Host

```text
admin.example.test
```

### Inspect the Root Path

```bash
curl -i \
  -H "Host: admin.example.test" \
  http://127.0.0.1:8000/
```

### Inspect a Common Application Path

```bash
curl -i \
  -H "Host: admin.example.test" \
  http://127.0.0.1:8000/login
```

### Inspect an API Path

```bash
curl -i \
  -H "Host: admin.example.test" \
  http://127.0.0.1:8000/api/status
```

### What Should You Compare?

- Does the response change between paths?
- Are redirects present?
- Does the application expose different content?
- Are error responses consistent?
- Does the hostname affect the application response?

### Important

The local training server does not route requests to separate applications based on the Host header.

These examples demonstrate how to preserve a candidate hostname while testing different paths.

---

## 12. Fuzzing Hostnames and Paths Together

FFUF can use multiple wordlists in one request.

For example, you can combine:

- A hostname wordlist.
- A path wordlist.

### Prepare a Path Wordlist

The existing directory wordlist can be used:

```text
wordlists/directories.txt
```

### Clusterbomb Example

```bash
ffuf \
  -w wordlists/vhosts.txt:VHOST \
  -w wordlists/directories.txt:PATH \
  -u http://127.0.0.1:8000/PATH \
  -H "Host: VHOST.example.test" \
  -mode clusterbomb \
  -mc all \
  -o results/lab31-vhosts-paths.json \
  -of json
```

### Understanding the Combinations

Suppose:

- The VHost wordlist contains 15 entries.
- The directory wordlist contains 10 entries.

The expected number of requests is:

\[
15 \times 10 = 150
\]

Calculate the request count using the actual number of entries in your wordlists.

### What Does This Test?

It tests different paths under different Host header values.

This can be useful when assessing a real environment where multiple virtual hosts expose different applications.

### Local Environment Limitation

The local server does not provide meaningful hostname-dependent routing.

Do not interpret this exercise as evidence that the server contains 150 virtual-host/path combinations.

---

## 13. Hostname Variations

Applications may use different hostname conventions.

Examples:

```text
example.test
www.example.test
admin.example.test
api.example.test
dev.example.test
staging.example.test
```

### Common Naming Categories

| Category | Examples |
|---|---|
| Public | `www`, `web`, `portal` |
| Administration | `admin`, `manage`, `dashboard` |
| API | `api`, `rest`, `services` |
| Development | `dev`, `development`, `test` |
| Staging | `stage`, `staging`, `preprod` |
| Internal | `internal`, `intranet`, `private` |

### Assessment Approach

Build wordlists based on the target's naming patterns.

For example, an application that exposes a public API may use:

```text
api
api-dev
api-stage
api-v2
```

These are candidates only.

Do not assume that every common hostname is configured.

---

## 14. DNS Resolution and Host Header Testing

DNS resolution and Host header testing are separate operations.

A hostname can be tested against a known IP address without changing the target URL.

### Inspect DNS Resolution

On systems with `nslookup`:

```bash
nslookup example.test
```

Or:

```bash
dig example.test
```

### Test a Host Header Directly

```bash
curl -i \
  -H "Host: admin.example.test" \
  http://127.0.0.1:8000/
```

### Alternative Using Curl's Resolve Option

For an authorized hostname and a known target IP:

```bash
curl \
  --resolve admin.example.test:8000:127.0.0.1 \
  http://admin.example.test:8000/
```

`--resolve` tells curl to use the specified IP address for that hostname and port.

It also allows curl to construct the request using the hostname in the URL.

### Comparison

| Method | What It Changes |
|---|---|
| `-H "Host: ..."` | Explicitly changes the HTTP Host header. |
| `--resolve` | Controls hostname-to-IP resolution for curl. |
| DNS lookup | Queries DNS records. |

For HTTPS, hostname handling also involves TLS SNI and certificate validation. A Host header alone does not change the TLS server name sent during the handshake.

---

## 15. Inspecting Redirect Behavior

Virtual hosts may redirect requests to another hostname.

For example:

```http
HTTP/1.1 301 Moved Permanently
Location: https://www.example.test/
```

### Inspect Without Following Redirects

```bash
curl -i \
  -H "Host: www.example.test" \
  http://127.0.0.1:8000/
```

### Follow Redirects

```bash
curl -i -L \
  -H "Host: www.example.test" \
  http://127.0.0.1:8000/
```

### What Should You Record?

- Initial status code.
- Location header.
- Redirect destination.
- Final response status.
- Whether the destination hostname changes.

### Important

Do not automatically follow every redirect during initial discovery.

Inspect the redirect destination first, particularly when a redirect points outside the authorized assessment scope.

---

## 16. Saving and Analyzing Results

Save VHost discovery results in JSON format.

Recommended structure:

```text
results/
├── lab31-vhosts-basic.json
├── lab31-vhosts-filtered.json
├── lab31-vhosts-matched.json
├── lab31-vhosts-calibrated.json
├── lab31-vhosts-per-host.json
├── lab31-vhosts-paths.json
└── lab31-vhost-assessment-report.md
```

### Inspect JSON Output

```bash
python3 -m json.tool results/lab31-vhosts-basic.json
```

### What Should You Record?

| Field | Description |
|---|---|
| Hostname | Candidate hostname. |
| URL | Request destination. |
| HTTP method | Method used. |
| Status | HTTP response status. |
| Size | Response size. |
| Words | Response word count. |
| Lines | Response line count. |
| Redirect | Redirect destination, if present. |
| Observation | What makes the response interesting? |
| Verification | How the candidate was manually checked. |

### Report Template

Create:

```text
results/lab31-vhost-assessment-report.md
```

Use:

```markdown
# Virtual Host Assessment Report

## 1. Assessment Scope

## 2. Target Information

## 3. Baseline Responses

## 4. Hostname Wordlist

## 5. VHost Discovery Results

## 6. Response Comparison

## 7. Filtering and Calibration

## 8. Path Testing

## 9. DNS and Host Header Observations

## 10. Redirect Analysis

## 11. Manual Verification

## 12. False Positive Considerations

## 13. Environment Limitations

## 14. Final Conclusions
```

Separate confirmed behavior from unverified hostname candidates.

---

## 17. Practical Exercises

Complete these exercises using the local training environment.

### Exercise 1 — Understand the Host Header

Run:

```bash
curl -i \
  -H "Host: admin.example.test" \
  http://127.0.0.1:8000/
```

Tasks:

- Identify the request destination.
- Identify the Host header.
- Explain why the destination IP does not change.
- Record the response.

### Exercise 2 — Establish a Baseline

Run:

```bash
curl -i http://127.0.0.1:8000/
```

```bash
curl -i \
  -H "Host: unknown.example.test" \
  http://127.0.0.1:8000/
```

Tasks:

- Compare the two responses.
- Record status codes.
- Record response sizes.
- Explain what the baseline tells you.

### Exercise 3 — Prepare a VHost Wordlist

Create:

```text
wordlists/vhosts.txt
```

Include at least 15 hostname candidates.

Tasks:

- Organize candidates by category.
- Remove duplicate entries.
- Explain how naming conventions influence wordlist design.

### Exercise 4 — Run Basic VHost Discovery

Run:

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ.example.test" \
  -mc all \
  -o results/lab31-basic.json \
  -of json
```

Tasks:

- Record the tested hostnames.
- Compare responses with the baseline.
- Identify response differences.
- Explain why the local server cannot confirm separate VHosts.

### Exercise 5 — Measure the Baseline

Use an unlikely hostname:

```bash
curl -i \
  -H "Host: nonexistent-987.example.test" \
  http://127.0.0.1:8000/
```

Tasks:

- Record the response size.
- Record the status code.
- Compare the response with other hostname candidates.
- Explain how baseline measurements support filtering.

### Exercise 6 — Apply Response Filtering

Run:

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ.example.test" \
  -mc all \
  -fc 404 \
  -o results/lab31-filtered.json \
  -of json
```

Tasks:

- Compare the filtered output with the unfiltered output.
- Explain what was excluded.
- Discuss the risks of filtering too aggressively.

### Exercise 7 — Compare Automatic Calibration

Run one scan with `-ac` and another without it.

Tasks:

- Compare the JSON outputs.
- Identify differences.
- Explain how calibration can reduce noise.
- Explain why calibration is not proof of a valid VHost.

### Exercise 8 — Test Different Paths

Use the following paths:

```text
/
/login
/dashboard
/api/status
```

Test each path with a candidate Host header.

Tasks:

- Record the responses.
- Compare path behavior.
- Explain how different VHosts might expose different applications.
- Document the local server limitation.

### Exercise 9 — Combine Hostnames and Paths

Run:

```bash
ffuf \
  -w wordlists/vhosts.txt:VHOST \
  -w wordlists/directories.txt:PATH \
  -u http://127.0.0.1:8000/PATH \
  -H "Host: VHOST.example.test" \
  -mode clusterbomb \
  -mc all \
  -o results/lab31-host-paths.json \
  -of json
```

Tasks:

- Calculate the expected request count.
- Explain the Clusterbomb combinations.
- Compare the response patterns.
- Explain why the local server does not provide meaningful VHost routing.

### Exercise 10 — Compare Host Header and DNS Resolution

Run:

```bash
curl -i \
  -H "Host: admin.example.test" \
  http://127.0.0.1:8000/
```

If you have a suitable authorized hostname and target mapping, also examine curl's `--resolve` option.

Tasks:

- Explain the difference between the two methods.
- Explain why DNS resolution is not required for a direct Host header test.
- Describe how HTTPS introduces TLS SNI considerations.

### Exercise 11 — Inspect Redirects

Inspect responses with and without following redirects.

Tasks:

- Record the initial response.
- Identify any Location header.
- Record the final response if a redirect is followed.
- Explain why redirect destinations should be checked against the authorized scope.

### Exercise 12 — Build the Final Report

Create:

```text
results/lab31-vhost-assessment-report.md
```

Include:

- Scope.
- Baseline.
- Hostname wordlist.
- VHost discovery results.
- Response comparisons.
- Filtering and calibration.
- Path testing.
- DNS observations.
- Redirect observations.
- Manual verification.
- False-positive considerations.
- Local environment limitations.
- Final conclusions.

---

## 18. Knowledge Check

Answer these questions before continuing.

**Q1.** What is virtual hosting?

**Q2.** What is the purpose of the HTTP Host header?

**Q3.** What is the difference between DNS subdomain enumeration and VHost discovery?

**Q4.** Why can you test a hostname using a known IP address without changing the target URL?

**Q5.** How does FFUF replace the `FUZZ` keyword inside a Host header?

**Q6.** Why should you establish a baseline before VHost discovery?

**Q7.** What kinds of response differences may indicate hostname-dependent behavior?

**Q8.** Why does HTTP 200 not prove that a VHost exists?

**Q9.** How can response-size filtering reduce noise?

**Q10.** What does FFUF's `-ac` option do?

**Q11.** What is the purpose of `-ach`?

**Q12.** How can multiple wordlists be combined for hostname and path testing?

**Q13.** What is the purpose of curl's `--resolve` option?

**Q14.** What is TLS SNI, and why does it matter for HTTPS virtual hosting?

**Q15.** Why should redirects be inspected before following them?

**Q16.** What limitations does the local training server have for VHost assessment?

**Q17.** Why is manual verification necessary?

**Q18.** What should a VHost assessment report contain?

---

## 19. Completion Checklist

### Fundamentals

- [ ] Understand virtual hosting.
- [ ] Understand the HTTP Host header.
- [ ] Distinguish VHost discovery from DNS enumeration.
- [ ] Understand hostname-dependent responses.

### Discovery

- [ ] Established a baseline.
- [ ] Prepared a VHost wordlist.
- [ ] Performed basic VHost discovery.
- [ ] Compared candidate responses.
- [ ] Tested different URL paths.
- [ ] Combined hostname and path wordlists.

### Analysis

- [ ] Used response matchers and filters.
- [ ] Tested automatic calibration.
- [ ] Examined redirect behavior.
- [ ] Compared Host header testing with DNS resolution.
- [ ] Understood TLS SNI considerations.
- [ ] Verified interesting results manually.

### Reporting

- [ ] Saved JSON results.
- [ ] Documented hostname candidates.
- [ ] Recorded baseline measurements.
- [ ] Documented false positives.
- [ ] Recorded local environment limitations.
- [ ] Created the final assessment report.
- [ ] Completed the knowledge check.

---

## 20. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 06 | Directory Enumeration | General web path discovery. |
| Lab 09 | Virtual Host Discovery | Fundamental VHost fuzzing. |
| Lab 12 | Header Fuzzing | HTTP header manipulation. |
| Lab 18 | Multiple Wordlist Fuzzing | Multiple input sources. |
| Lab 22 | Advanced Matching and Filtering | Response comparison. |
| Lab 23 | Autocalibration | Baseline noise reduction. |
| Lab 24 | Recursive Fuzzing | Multi-level path discovery. |
| Lab 27 | Raw HTTP Request Fuzzing | Advanced request construction. |
| Lab 28 | Web Application Assessment | Integrated web assessment. |
| Lab 29 | API Endpoint Discovery | API path discovery. |

---

## 21. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [curl Documentation](https://curl.se/docs/)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 31 — Virtual Host Assessment<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>