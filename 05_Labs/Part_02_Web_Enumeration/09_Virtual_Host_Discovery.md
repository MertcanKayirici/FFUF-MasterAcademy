# Lab 09 — Virtual Host Discovery

## 1. Lab Overview

In this lab, you will learn how to discover virtual hosts using FFUF.

A web server can host multiple websites or applications on the same IP address. These applications may be selected based on the HTTP `Host` header sent by the client.

Virtual Host (VHost) discovery involves testing different hostnames against a web server to identify applications or resources that are not visible through the default hostname.

In previous labs, you focused on discovering directories and files through URL path fuzzing. This lab introduces a different approach: fuzzing HTTP headers.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand virtual hosting.
- Distinguish virtual host discovery from DNS subdomain enumeration.
- Understand the role of the HTTP `Host` header.
- Use FFUF to fuzz HTTP headers.
- Build and select hostname wordlists.
- Identify differences between default and virtual host responses.
- Establish a response baseline.
- Filter common virtual host responses.
- Verify candidate virtual hosts manually.
- Understand the limitations of local virtual host testing.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| Wordlist | `wordlists/vhosts.txt` |
| HTTP method | GET |
| Fuzzing location | HTTP `Host` header |
| Target type | Local training application |

**Authorization requirement:** Perform these exercises only against systems you own or have explicit permission to assess.

---

## 2. Understanding Virtual Hosts

A virtual host allows a web server to serve multiple websites or applications using the same IP address.

For example, one server might host:

```text
example.com
admin.example.com
dev.example.com
api.example.com
```

All these hostnames could resolve to the same IP address.

However, the web server may return different content depending on the hostname included in the HTTP request.

### Example

A request to the default website:

```http
GET / HTTP/1.1
Host: example.com
```

A request to another virtual host:

```http
GET / HTTP/1.1
Host: admin.example.com
```

The server can use the `Host` header to determine which website or application should handle the request.

### Why Virtual Host Discovery Matters

Virtual host discovery can help identify:

- Development applications.
- Administrative interfaces.
- Internal application portals.
- Alternative website versions.
- API services.
- Staging environments.
- Applications that are not linked from the main website.

A discovered virtual host is not automatically vulnerable. Its purpose and access controls must be investigated separately.

---

## 3. Understanding the HTTP Host Header

The HTTP `Host` header identifies the hostname requested by the client.

Example:

```http
GET / HTTP/1.1
Host: example.com
User-Agent: curl/8.0
Accept: */*
```

The server can use this value to select the appropriate virtual host.

### Host Header Components

| Component | Example | Purpose |
|---|---|---|
| HTTP method | `GET` | Defines the request method. |
| Request path | `/` | Identifies the requested resource. |
| Host header | `example.com` | Identifies the requested hostname. |
| User-Agent | `curl/8.0` | Identifies the client software. |
| Accept | `*/*` | Describes acceptable response content. |

### Important Distinction

The destination IP address and the HTTP `Host` header are not necessarily the same thing.

For example:

```text
Destination IP: 192.0.2.10
Host header:    admin.example.com
```

The connection reaches the specified IP address, while the HTTP request identifies the hostname that the server should handle.

This behavior makes virtual host discovery possible without creating DNS records for every candidate hostname.

---

## 4. Virtual Host Discovery vs. Subdomain Enumeration

These techniques are related, but they are not identical.

### DNS Subdomain Enumeration

DNS enumeration attempts to discover subdomains through DNS records.

For example:

```text
example.com
admin.example.com
dev.example.com
api.example.com
```

A DNS query determines whether a hostname has a corresponding DNS record.

### Virtual Host Discovery

VHost discovery tests different hostnames through HTTP requests.

Instead of changing the destination IP, the scanner changes the HTTP `Host` header.

Example:

```http
Host: admin.example.com
```

The server may recognize this hostname even when it does not have a publicly resolvable DNS record.

### Comparison

| Feature | DNS Subdomain Enumeration | Virtual Host Discovery |
|---|---|---|
| Primary technique | DNS queries | HTTP requests |
| Main target | DNS records | Web server virtual hosts |
| Tested value | Hostname | HTTP `Host` header |
| Requires DNS resolution | Yes, for DNS-based discovery | No separate DNS record is required for each candidate |
| Can identify private VHosts | Not through public DNS enumeration alone | Potentially, if the web server recognizes the hostname |
| Typical tools | DNS enumeration tools | FFUF and other HTTP fuzzers |

### Example

A hostname might be:

```text
dev.example.com
```

A DNS lookup may fail because there is no public DNS record.

However, the web server might still recognize:

```http
Host: dev.example.com
```

This is one reason VHost discovery is useful during authorized web assessments.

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

Return to the lab workspace:

```bash
cd ffuf-lab
```

Create a hostname wordlist:

```text
wordlists/vhosts.txt
```

Example contents:

```text
admin
dev
development
test
staging
api
portal
internal
mail
support
```

These entries represent possible hostname labels.

They are examples for the exercise, not confirmed virtual hosts on the local server.

---

## 6. Inspecting the Default Host Response

Before fuzzing virtual hosts, inspect the default response.

Run:

```bash
curl -i http://127.0.0.1:8000/
```

Record:

- HTTP status code.
- Response size.
- Response body.
- Content-Type header.
- Server response headers.

This response provides a reference point for later comparisons.

### Test an Alternative Host Header

Use curl to manually change the `Host` header:

```bash
curl -i \
  -H "Host: admin.example.test" \
  http://127.0.0.1:8000/
```

Then test another hostname:

```bash
curl -i \
  -H "Host: dev.example.test" \
  http://127.0.0.1:8000/
```

Compare the responses.

### What Are You Looking For?

Possible differences include:

- Different response status codes.
- Different response sizes.
- Different page titles.
- Different application content.
- Different redirects.
- Different response headers.

If every hostname returns the same response, the server may not implement hostname-based virtual hosting.

**Lab limitation:** The current local training server does not provide meaningful Host-header-based virtual host routing. These commands demonstrate request construction and response comparison; they do not guarantee discovery of a separate local application.

---

## 7. Basic Virtual Host Discovery with FFUF

FFUF can place the `FUZZ` keyword inside an HTTP header.

The `-H` option defines custom HTTP headers.

Basic syntax:

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ.example.test"
```

### Command Breakdown

| Option | Description |
|---|---|
| `-w` | Specifies the hostname wordlist. |
| `-u` | Defines the destination URL. |
| `-H` | Adds a custom HTTP header. |
| `Host:` | Identifies the HTTP hostname header. |
| `FUZZ` | Marks the value to be replaced. |

If the wordlist contains:

```text
admin
dev
test
```

FFUF generates requests similar to:

```http
GET / HTTP/1.1
Host: admin.example.test
```

```http
GET / HTTP/1.1
Host: dev.example.test
```

```http
GET / HTTP/1.1
Host: test.example.test
```

The destination URL remains:

```text
http://127.0.0.1:8000/
```

Only the HTTP `Host` header changes.

### Important

Replace `example.test` with the authorized domain being assessed when working in a real lab.

The `.test` domain is reserved for testing and is used here as an example.

---

## 8. Understanding Default Virtual Host Responses

A web server may return the same default website for hostnames it does not recognize.

For example:

```http
GET / HTTP/1.1
Host: unknown.example.test
```

The server might respond:

```http
HTTP/1.1 200 OK
Content-Length: 1500
```

Another unknown hostname might produce an identical response.

This creates a problem: a large number of candidate hostnames may appear valid even when the server does not recognize them.

### Example

Illustrative results:

```text
admin       [Status: 200, Size: 1500]
dev         [Status: 200, Size: 1500]
test        [Status: 200, Size: 1500]
staging     [Status: 200, Size: 1500]
```

If all responses are identical to the default website, these results do not establish that the server recognizes those virtual hosts.

You need a baseline.

---

## 9. Establishing a Baseline

A baseline represents the response behavior of an unknown or default hostname.

Before filtering results, test a hostname that should not be configured.

For example:

```bash
curl -i \
  -H "Host: definitely-invalid-98765.example.test" \
  http://127.0.0.1:8000/
```

Record the response.

Then compare it with candidate hostnames.

### Useful Comparison Fields

| Field | What to Compare |
|---|---|
| Status | Does the HTTP status differ? |
| Size | Is the response length different? |
| Words | Does the response contain different text? |
| Lines | Is the response structure different? |
| Headers | Are there meaningful header differences? |
| Body | Does the server return a different application? |
| Redirect | Does the hostname lead to another location? |

### Why This Matters

Suppose an invalid hostname returns:

```text
Status: 200
Size: 1500
```

And `admin.example.test` returns:

```text
Status: 200
Size: 2300
```

The response size difference may indicate different content.

However, size alone is not proof. Inspect the response body and headers before making a conclusion.

---

## 10. Filtering Default Responses

Once you understand the default response, you can filter it during enumeration.

Suppose unknown hostnames consistently return responses with a size of 1500 bytes.

Run:

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ.example.test" \
  -fs 1500
```

### Command Breakdown

| Option | Description |
|---|---|
| `-w` | Supplies candidate hostnames. |
| `-u` | Defines the destination URL. |
| `-H` | Changes the HTTP Host header. |
| `-fs 1500` | Filters responses with a size of 1500 bytes. |

The size is illustrative. Measure the actual baseline before using this filter.

### Matching All Status Codes

You can also inspect all HTTP response codes:

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ.example.test" \
  -mc all \
  -fs 1500
```

This can help identify candidate hosts whose responses differ from the default response, regardless of status code.

### Important Consideration

A single response-size filter may not remove every default response.

Some applications generate dynamic content, timestamps, request identifiers, or other changing values.

In those situations, compare multiple response characteristics and inspect the actual content.

---

## 11. Using Autocalibration

FFUF supports response autocalibration through the `-ac` option.

Autocalibration helps identify common response patterns that can be filtered during fuzzing.

Example:

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ.example.test" \
  -ac
```

### Per-Host Calibration

When fuzzing different hosts, a single global response filter may not be appropriate.

FFUF also provides `-ach`, which enables calibration separately for each host.

Example:

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ.example.test" \
  -ach
```

### When to Use Autocalibration

Autocalibration can be useful when:

- Unknown hostnames return similar responses.
- Manual filtering is difficult.
- Different hosts produce different default responses.
- You need to reduce repetitive response patterns.

### Important Limitation

Autocalibration is not a guarantee that every false positive will be removed.

Always verify interesting results manually.

---

## 12. Manual Verification of Candidate Virtual Hosts

Suppose FFUF identifies:

```text
admin
```

Do not immediately assume that `admin.example.test` is a valid virtual host.

Verify it with curl:

```bash
curl -i \
  -H "Host: admin.example.test" \
  http://127.0.0.1:8000/
```

Compare it with an invalid hostname:

```bash
curl -i \
  -H "Host: invalid-98765.example.test" \
  http://127.0.0.1:8000/
```

### Verification Checklist

For every candidate:

1. Does the response differ from the default hostname?
2. Is the response body meaningfully different?
3. Does the server return a different page title?
4. Are there different response headers?
5. Does the hostname redirect to another location?
6. Does the response represent a separate application?
7. Can the result be reproduced?

### Inspecting a Specific Path

You can also test a candidate virtual host with a known path:

```bash
curl -i \
  -H "Host: admin.example.test" \
  http://127.0.0.1:8000/login
```

This can help determine whether the hostname serves a separate application or simply returns the default response.

---

## 13. Virtual Host Discovery vs. URL-Based Subdomain Fuzzing

It is important to understand that changing the HTTP `Host` header is different from changing the hostname in the URL.

### Host Header Fuzzing

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ.example.test"
```

The connection destination remains the same.

Only the HTTP `Host` header changes.

### URL-Based Hostname Fuzzing

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -u http://FUZZ.example.test/
```

Here, the hostname in the URL changes.

The client may need to resolve each hostname through DNS before it can connect.

### Comparison

| Feature | Host Header Fuzzing | URL-Based Hostname Fuzzing |
|---|---|---|
| Fuzzing location | HTTP `Host` header | URL hostname |
| Destination IP | Can remain constant | Depends on DNS resolution |
| DNS resolution | Not required for every candidate hostname | Usually required |
| Main purpose | Discover server-recognized virtual hosts | Discover hostnames that resolve |
| Example | `Host: FUZZ.example.test` | `http://FUZZ.example.test/` |

These methods can complement each other during an authorized assessment.

---

## 14. Saving Virtual Host Discovery Results

Save your results in JSON format:

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ.example.test" \
  -o results/vhost-enumeration.json \
  -of json
```

Inspect the output:

**Linux:**

```bash
cat results/vhost-enumeration.json
```

**Windows PowerShell:**

```powershell
Get-Content results/vhost-enumeration.json
```

### Recording Findings

Maintain a structured record:

| Candidate Host | Status | Response Size | Observation | Verification |
|---|---|---|---|---|
| `admin.example.test` | Actual value | Actual value | Candidate administrative host | Pending |
| `dev.example.test` | Actual value | Actual value | Candidate development host | Pending |
| `api.example.test` | Actual value | Actual value | Candidate API host | Pending |

Replace the example values with your actual results.

Do not record a candidate as a confirmed virtual host until you have verified its behavior.

---

## 15. Common Mistakes

| Mistake | Why It Is a Problem | Recommended Action |
|---|---|---|
| Confusing VHost discovery with DNS enumeration | These techniques test different mechanisms. | Understand the difference between DNS and HTTP Host headers. |
| Fuzzing the URL instead of the Host header | May require DNS resolution for every candidate. | Use `-H "Host: FUZZ.domain"` for VHost discovery. |
| Ignoring the default response | Unknown hostnames may all return the same page. | Establish a baseline first. |
| Assuming HTTP 200 confirms a VHost | Default virtual hosts can return 200 responses. | Compare response characteristics. |
| Filtering without measuring the baseline | Useful results may be removed. | Measure unknown-host behavior first. |
| Treating response size as definitive proof | Different resources can have similar sizes. | Inspect response bodies and headers. |
| Assuming the local server supports VHosts | The training server has no meaningful Host-based routing. | Use the exercises to understand request construction. |
| Failing to verify candidates | False positives may be reported as findings. | Reproduce interesting results manually. |
| Forgetting to save results | Findings may be difficult to reproduce. | Save JSON output and document observations. |

---

## 16. Practical Exercises

Complete these exercises using the local training environment.

### Exercise 1 — Inspect the Default Host

Run:

```bash
curl -i http://127.0.0.1:8000/
```

Tasks:

- Record the status code.
- Record the response size.
- Inspect the response headers.
- Read the response body.

### Exercise 2 — Manually Change the Host Header

Run:

```bash
curl -i \
  -H "Host: admin.example.test" \
  http://127.0.0.1:8000/
```

Then:

```bash
curl -i \
  -H "Host: dev.example.test" \
  http://127.0.0.1:8000/
```

Tasks:

- Compare the responses.
- Identify any differences.
- Explain why changing the Host header can affect server behavior.

### Exercise 3 — Basic VHost Fuzzing

Inspect your wordlist:

```bash
cat wordlists/vhosts.txt
```

Run:

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ.example.test"
```

Tasks:

- Explain where FFUF inserts each wordlist entry.
- Identify the destination URL.
- Explain which part of the HTTP request changes.

### Exercise 4 — Establish an Invalid-Host Baseline

Run:

```bash
curl -i \
  -H "Host: invalid-98765.example.test" \
  http://127.0.0.1:8000/
```

Tasks:

- Record the response characteristics.
- Compare them with `admin.example.test`.
- Explain why the invalid hostname is useful as a baseline.

### Exercise 5 — Filter Default Responses

Assume your baseline response size is 1500 bytes.

Run:

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ.example.test" \
  -mc all \
  -fs 1500
```

Tasks:

- Explain the purpose of `-mc all`.
- Explain the purpose of `-fs`.
- Why must the example size be replaced with the actual baseline?

### Exercise 6 — Test Autocalibration

Run:

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ.example.test" \
  -ac
```

Tasks:

- Explain what autocalibration attempts to do.
- Compare the results with the previous exercise.
- Explain why manual verification remains necessary.

### Exercise 7 — Save Your Results

Run:

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ.example.test" \
  -o results/vhost-enumeration.json \
  -of json
```

Tasks:

- Verify that the JSON file was created.
- Record candidate hostnames.
- Document response characteristics.
- Mark which candidates were manually verified.

---

## 17. Knowledge Check

Answer these questions before continuing.

**Q1.** What is a virtual host?

**Q2.** What is the purpose of the HTTP `Host` header?

**Q3.** What is the difference between DNS subdomain enumeration and VHost discovery?

**Q4.** Which FFUF option allows you to define a custom HTTP header?

**Q5.** What does the following command test?

```bash
-H "Host: FUZZ.example.test"
```

**Q6.** Why should you establish a default-host response baseline?

**Q7.** Why can a `200 OK` response be misleading during VHost discovery?

**Q8.** What does the `-fs` option do?

**Q9.** What is the purpose of FFUF's `-ac` option?

**Q10.** Why should candidate virtual hosts be manually verified?

---

## 18. Completion Checklist

- [ ] Started the local training server.
- [ ] Verified the target URL.
- [ ] Created a hostname wordlist.
- [ ] Inspected the default Host response.
- [ ] Manually changed the HTTP Host header.
- [ ] Understood virtual hosting.
- [ ] Distinguished VHost discovery from DNS enumeration.
- [ ] Performed basic Host-header fuzzing.
- [ ] Established an invalid-host baseline.
- [ ] Tested response filtering.
- [ ] Explored autocalibration.
- [ ] Verified candidate responses manually.
- [ ] Saved results in JSON format.
- [ ] Documented findings.
- [ ] Completed the knowledge check.

---

## 19. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 06 | Directory Enumeration | Introduces structured path discovery. |
| Lab 07 | File Enumeration | Covers file discovery. |
| Lab 08 | Extension Enumeration | Explores file extension discovery. |
| Lab 10 | GET Parameter Discovery | Moves to HTTP parameter enumeration. |
| Lab 12 | Header Fuzzing | Develops HTTP header fuzzing techniques. |
| Lab 22 | Advanced Matching and Filtering | Covers response analysis and filtering. |
| Lab 23 | Autocalibration | Explores response calibration in more detail. |

---

## 20. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF Virtual Host Discovery Example](https://github.com/ffuf/ffuf)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Autocalibration Documentation](https://github.com/ffuf/ffuf/wiki/Autocalibration)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 09 — Virtual Host Discovery<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>