# Lab 38 — Virtual Host Challenges

## 1. Lab Overview

Virtual hosts allow a web server to host multiple websites or applications using the same IP address.

In CTF environments, different applications may be accessible through different hostnames even when they share the same server.

A challenge may provide one hostname while additional virtual hosts remain undisclosed.

In this lab, you will learn how to discover virtual host candidates using FFUF, analyze Host header responses, and verify potential findings.

### Learning Objectives

- Understand virtual hosting.
- Distinguish virtual hosts from DNS subdomains.
- Understand the HTTP Host header.
- Perform Host-header-based discovery with FFUF.
- Establish unknown-host baselines.
- Analyze response differences.
- Investigate candidate hostnames.
- Verify virtual host behavior manually.
- Document virtual host findings.

**Target:** An authorized CTF target or the local training server.

**Authorization:** Only test assigned CTF targets or systems you are explicitly authorized to assess.

---

## 2. Understanding Virtual Hosts

A web server can host multiple websites on a single IP address.

For example:

```text
192.0.2.10
    |
    +-- www.example.test
    |
    +-- admin.example.test
    |
    +-- dev.example.test
    |
    +-- portal.example.test
```

The server uses the requested hostname to determine which website or application should handle the request.

### The HTTP Host Header

An HTTP request may contain:

```http
GET / HTTP/1.1
Host: admin.example.test
```

The `Host` header identifies the requested hostname.

Changing this header can cause the server to return a different application or response.

### Virtual Hosts vs. DNS Subdomains

These concepts are related but different.

| Concept | Purpose |
|---|---|
| DNS subdomain | Resolves a hostname through DNS |
| Virtual host | Selects an application or website based on the requested hostname |
| HTTP Host header | Communicates the requested hostname in an HTTP request |

A hostname may be configured as a virtual host even when it is not publicly discoverable through DNS.

---

## 3. Prepare the Environment

Create a dedicated results directory:

```bash
mkdir -p results/lab38/{reconnaissance,discovery,verification}
```

Use the existing wordlist:

```text
wordlists/vhosts.txt
```

Example entries:

```text
www
admin
api
dev
development
test
testing
staging
portal
dashboard
mail
internal
intranet
support
```

The wordlist contains candidate names, not confirmed virtual hosts.

For this lab, use:

```text
example.test
```

as a placeholder domain in command examples. Replace it with the domain assigned by your CTF platform when working on an actual challenge.

---

## 4. Stage 1 — Initial Reconnaissance

Start by inspecting the assigned target.

For a placeholder local example:

```bash
curl -i http://127.0.0.1:8000/
```

Record:

- Target IP address.
- Target hostname.
- HTTP response status.
- Response headers.
- Redirect behavior.
- Application content.

If the CTF provides a hostname, preserve it in your notes.

Do not replace the target hostname with an IP address without considering how the application handles virtual hosting.

---

## 5. Stage 2 — Establish a Host Header Baseline

Before running a virtual host scan, determine how the server responds to different hostnames.

Send a request using the expected hostname:

```bash
curl -i \
  -H "Host: example.test" \
  http://127.0.0.1:8000/
```

Now send a request using an unknown hostname:

```bash
curl -i \
  -H "Host: unknown.example.test" \
  http://127.0.0.1:8000/
```

Compare:

| Property | Expected Host | Unknown Host |
|---|---|---|
| Status code | Record | Record |
| Response size | Record | Record |
| Content type | Record | Record |
| Response body | Inspect | Inspect |
| Redirect | Record | Record |

### Why Is This Important?

Some servers return the default website for unknown hostnames.

If every hostname produces the same response, a virtual host scan may generate many false positives.

The unknown-host response provides a reference for identifying meaningful differences.

Save your observations:

```text
results/lab38/reconnaissance/host-baseline.md
```

---

## 6. Stage 3 — Basic Virtual Host Discovery

Use FFUF to test candidate hostnames through the HTTP Host header.

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -H "Host: FUZZ.example.test" \
  -u http://127.0.0.1:8000/ \
  -mc all \
  -o results/lab38/discovery/vhosts.json \
  -of json
```

FFUF replaces `FUZZ` with each wordlist entry.

For example:

```text
www.example.test
admin.example.test
dev.example.test
staging.example.test
```

The request is sent to the same target address, but the Host header changes for each candidate.

### Analyze the Results

Look for differences in:

- HTTP status codes.
- Response sizes.
- Word counts.
- Redirect destinations.
- Page titles.
- Application-specific content.

Do not classify a hostname as valid based only on its status code.

---

## 7. Stage 4 — Filter and Compare Responses

If the unknown-host baseline produces a consistent response, filtering may help reduce noise.

For example:

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -H "Host: FUZZ.example.test" \
  -u http://127.0.0.1:8000/ \
  -mc all \
  -fs 1234 \
  -o results/lab38/discovery/filtered-vhosts.json \
  -of json
```

The size value is illustrative. Replace it with the response size observed in your own baseline.

You can also use automatic calibration:

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -H "Host: FUZZ.example.test" \
  -u http://127.0.0.1:8000/ \
  -mc all \
  -ac \
  -o results/lab38/discovery/calibrated-vhosts.json \
  -of json
```

### Important Considerations

- A response size difference is an observation, not proof.
- Redirects may reveal hostname-specific behavior.
- A 403 response may indicate a restricted virtual host.
- A generic default page may produce misleading results.
- Calibration does not replace manual verification.

---

## 8. Stage 5 — Test Alternative Hostname Patterns

Virtual host naming conventions vary between applications.

Examples include:

```text
admin.example.test
admin-dev.example.test
dev-admin.example.test
staging.example.test
portal.example.test
```

You can use a dedicated wordlist containing complete candidate hostnames.

For example, create:

```text
wordlists/vhost-names.txt
```

Example contents:

```text
admin.example.test
dev.example.test
staging.example.test
portal.example.test
internal.example.test
```

Run:

```bash
ffuf \
  -w wordlists/vhost-names.txt \
  -H "Host: FUZZ" \
  -u http://127.0.0.1:8000/ \
  -mc all \
  -o results/lab38/discovery/full-hostnames.json \
  -of json
```

This approach is useful when you already have hostname candidates from CTF instructions or authorized reconnaissance.

---

## 9. Stage 6 — Investigate Discovered Virtual Hosts

If a candidate produces a meaningful response difference, investigate it manually.

For example:

```bash
curl -i \
  -H "Host: admin.example.test" \
  http://127.0.0.1:8000/
```

Compare it against the unknown-host response.

Investigate:

1. Does the response contain different application content?
2. Does the server redirect to another hostname?
3. Does the candidate expose a different page?
4. Does it return an authentication-related response?
5. Is the behavior reproducible?

### Follow-Up Path Enumeration

If a virtual host is confirmed, test its paths using the same Host header:

```bash
ffuf \
  -w wordlists/directories.txt \
  -H "Host: admin.example.test" \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab38/discovery/admin-paths.json \
  -of json
```

This combines virtual host discovery with directory enumeration.

Only perform this follow-up against an authorized target.

---

## 10. Stage 7 — Verify Hostname Resolution

In some CTF environments, a discovered hostname must resolve to the target IP address before it can be accessed normally.

The `curl --resolve` option can map a hostname to an IP address for a request.

Example:

```bash
curl --resolve admin.example.test:80:127.0.0.1 \
  http://admin.example.test/
```

This preserves the hostname in the URL while directing the connection to the specified IP address.

### Why Use `--resolve`?

It is useful when:

- The hostname is not registered in public DNS.
- The CTF provides a hostname that must point to a specific target IP.
- You want to test hostname-based routing.
- You need the hostname to remain in the HTTP request.

For HTTPS, using the hostname in the URL also allows curl to use that hostname for TLS Server Name Indication (SNI).

### Host Header vs. TLS SNI

These are different mechanisms:

| Mechanism | Layer | Purpose |
|---|---|---|
| HTTP Host header | HTTP | Identifies the requested hostname |
| TLS SNI | TLS handshake | Identifies the requested hostname during TLS negotiation |
| DNS resolution | DNS | Resolves a hostname to an IP address |

Changing only the HTTP Host header does not change the TLS SNI value.

---

## 11. Stage 8 — DNS-Based Subdomain Enumeration

Virtual host discovery and DNS subdomain enumeration should not be confused.

DNS enumeration searches for hostnames that resolve through DNS.

Virtual host fuzzing tests how a web server responds to different hostnames in HTTP requests.

A hostname may be:

- Registered in DNS and configured as a virtual host.
- Registered in DNS but not configured as a virtual host.
- Configured as a virtual host but absent from public DNS.
- Neither registered nor configured.

In a CTF, the challenge may provide a domain and target IP while expecting you to identify additional virtual hosts.

Follow the challenge's scope and rules when performing DNS-related testing.

---

## 12. Stage 9 — Common Virtual Host Enumeration Mistakes

| Mistake | Why It Matters |
|---|---|
| No unknown-host baseline | Generic responses may appear valid |
| Using only status codes | Different hosts can return identical status codes |
| Ignoring redirects | Redirects may reveal hostname-specific behavior |
| Using an unrelated domain | Candidate hostnames may not match the challenge domain |
| Ignoring TLS SNI | HTTPS behavior may differ from HTTP behavior |
| Assuming DNS resolution is required | A virtual host can exist without public DNS |
| Skipping manual verification | False positives may be reported as findings |

A reliable assessment uses multiple response properties and reproducible evidence.

---

## 13. Stage 10 — Controlled Scanning

Use conservative request settings:

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -H "Host: FUZZ.example.test" \
  -u http://127.0.0.1:8000/ \
  -mc all \
  -rate 10 \
  -t 5 \
  -maxtime 120 \
  -o results/lab38/discovery/controlled-scan.json \
  -of json
```

Important options:

| Option | Purpose |
|---|---|
| `-rate` | Limits requests per second |
| `-t` | Controls concurrent threads |
| `-maxtime` | Limits total scan duration |
| `-o` | Saves scan output |
| `-of` | Selects output format |

Monitor the target and stop if the application becomes unstable.

---

## 14. Stage 11 — Evidence Collection

Keep discovery and verification evidence separate.

Recommended structure:

```text
results/lab38/
├── reconnaissance/
│   └── host-baseline.md
├── discovery/
│   ├── vhosts.json
│   ├── filtered-vhosts.json
│   ├── calibrated-vhosts.json
│   ├── full-hostnames.json
│   └── admin-paths.json
└── verification/
    └── findings.md
```

Review JSON output:

```bash
python3 -m json.tool results/lab38/discovery/vhosts.json
```

Create `findings.md`:

```markdown
# Lab 38 — Virtual Host Findings

## Target

## Host Header Baseline

## Unknown Host Behavior

## Candidate Hostnames

## Response Differences

## Manual Verification

## False Positives

## Confirmed Virtual Hosts

## Limitations

## Conclusion
```

Preserve original scan output and record the exact request used to verify each finding.

---

## 15. Practical Exercises

### Exercise 1 — Understand the Host Header

- Inspect a normal HTTP request.
- Send requests with different Host headers.
- Compare the responses.
- Explain the role of the Host header.

### Exercise 2 — Establish a Baseline

- Test the expected hostname.
- Test an unknown hostname.
- Record response sizes and status codes.
- Identify generic server behavior.

### Exercise 3 — Virtual Host Discovery

- Run FFUF using `vhosts.txt`.
- Save the JSON output.
- Identify candidate hostnames.
- Compare each result against the baseline.

### Exercise 4 — Alternative Hostname Patterns

- Create a list of complete hostname candidates.
- Run FFUF using the custom list.
- Analyze the response differences.
- Document the results.

### Exercise 5 — Manual Verification

- Select interesting candidates.
- Verify them with curl.
- Investigate redirects and response content.
- Classify the results.

### Exercise 6 — Follow-Up Enumeration

- Select a verified virtual host.
- Run directory enumeration using its Host header.
- Save the results separately.
- Explain how the discovery guided the next stage.

### Exercise 7 — Reporting

Create:

```text
results/lab38/report.md
```

Include the target, baseline, candidate hostnames, verified findings, false positives, and limitations.

---

## 16. Knowledge Check

1. What is a virtual host?
2. What is the purpose of the HTTP Host header?
3. How does a virtual host differ from a DNS subdomain?
4. Why should an unknown-host baseline be established?
5. How does FFUF perform Host-header fuzzing?
6. Why can response size differences be useful?
7. What is the purpose of `-ac` during virtual host discovery?
8. Why should candidate hostnames be manually verified?
9. What does `curl --resolve` do?
10. What is the difference between HTTP Host and TLS SNI?
11. Can a virtual host exist without public DNS resolution?
12. How can directory enumeration be combined with virtual host discovery?

---

## 17. Completion Checklist

- [ ] Understood virtual hosting.
- [ ] Distinguished virtual hosts from DNS subdomains.
- [ ] Inspected the target.
- [ ] Established an expected-host baseline.
- [ ] Established an unknown-host baseline.
- [ ] Performed Host-header fuzzing.
- [ ] Tested alternative hostname patterns.
- [ ] Applied matching or filtering where appropriate.
- [ ] Used automatic calibration.
- [ ] Investigated candidate hostnames.
- [ ] Verified interesting responses manually.
- [ ] Understood `curl --resolve`.
- [ ] Reviewed TLS SNI considerations.
- [ ] Saved JSON evidence.
- [ ] Created a findings report.

---

## 18. Local Environment Limitations

The local training server does not implement meaningful Host-header-based virtual hosting.

Consequently:

- Different Host headers may return the same application.
- Candidate hostnames cannot be treated as confirmed virtual hosts.
- Host-specific directory discovery may not produce meaningful results.
- DNS and TLS behavior are not fully simulated by the local environment.

Use the local server to practice request construction, FFUF syntax, baseline comparison, and evidence collection.

For actual virtual host discovery, use an authorized CTF environment that supports hostname-based routing.

---

## 19. Related Labs

| Lab | Topic |
|---|---|
| Lab 09 | Virtual Host Discovery |
| Lab 31 | Virtual Host Assessment |
| Lab 34 | Multi-Stage Web Enumeration |
| Lab 36 | Basic Web Enumeration |
| Lab 37 | Directory and File Discovery |

---

## 20. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 6066 — TLS Extensions and Server Name Indication](https://www.rfc-editor.org/rfc/rfc6066)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 38 — Virtual Host Challenges<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>