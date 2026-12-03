# Lab 40 — TryHackMe FFUF Workflows

## 1. Lab Overview

TryHackMe provides guided cybersecurity training rooms where learners investigate intentionally vulnerable environments and practice security assessment techniques.

FFUF is useful in these environments because it can automate the discovery of directories, files, virtual hosts, parameters, and API endpoints.

However, successful enumeration is not simply a matter of running a large wordlist. You must understand the room's objective, identify the assigned target, interpret the available clues, select an appropriate fuzzing strategy, and verify your findings.

In this lab, you will build a repeatable FFUF workflow for TryHackMe-style exercises.

### Learning Objectives

By completing this lab, you will be able to:

- Understand how FFUF fits into a TryHackMe assessment workflow.
- Identify the target and permitted scope.
- Translate room clues into enumeration hypotheses.
- Select appropriate wordlists.
- Establish HTTP response baselines.
- Perform directory and file discovery.
- Investigate virtual hosts and API endpoints when relevant.
- Discover parameters using FFUF.
- Analyze and verify interesting responses.
- Organize evidence and document findings.
- Avoid common enumeration mistakes.

**Target:** An active TryHackMe room or an authorized local training target.

**Authorization:** Follow the room instructions and platform rules. Only scan the machine and services assigned to your active room.

---

## 2. Understanding the TryHackMe Workflow

TryHackMe rooms provide different environments and objectives.

A room may ask you to:

- Discover a hidden directory.
- Identify an exposed file.
- Find an API endpoint.
- Discover a virtual host.
- Identify a parameter.
- Investigate an application response.
- Locate information required to answer a room question.

The objective determines which FFUF technique should be used.

### Example Workflow

```text
       Read Room Instructions
                |
                v
       Identify Target and Scope
                |
                v
       Inspect the Web Application
                |
                v
       Establish a Baseline
                |
                v
       Interpret Room Clues
                |
                v
       Select Enumeration Method
                |
                v
       Run a Focused FFUF Scan
                |
                v
       Verify Interesting Results
                |
                v
       Answer Questions and Record
             Findings
```

Do not begin with every possible fuzzing technique. Start with the technique that best matches the room's objective.

---

## 3. Stage 1 — Read the Room Before Scanning

Before launching FFUF, review the room's instructions.

Identify:

- Room objective.
- Target machine address.
- Required services.
- Relevant ports.
- Provided credentials, if any.
- Required VPN or AttackBox environment.
- Scope restrictions.
- Any explicit rate or request limitations.

### Identify the Target

For example, a room may assign a target address:

```text
10.10.20.30
```

This is an illustrative address. Use the actual address assigned by your room.

Set a shell variable to avoid repeatedly typing the target:

```bash
TARGET="http://10.10.20.30"
```

If the room uses a different HTTP port:

```bash
TARGET="http://10.10.20.30:8080"
```

Use the correct protocol and port based on the room instructions and service discovery.

### Important

Do not assume that every TryHackMe target uses port 80.

The web service may be exposed through another port, HTTPS, or a different application path.

---

## 4. Stage 2 — Prepare Your Workspace

Create a dedicated directory for the room.

Example:

```bash
mkdir -p results/tryhackme-room/{reconnaissance,directories,files,vhosts,parameters,api,verification}
```

Set the target:

```bash
TARGET="http://10.10.20.30"
```

Use wordlists available in your environment.

For example:

```text
wordlists/
├── directories.txt
├── files.txt
├── extensions.txt
├── vhosts.txt
├── parameters.txt
├── api-endpoints.txt
└── api-endpoints-expanded.txt
```

You may also use suitable wordlists from installed collections such as SecLists, provided their use is permitted by the room.

### Record the Room Information

Create:

```text
results/tryhackme-room/room-notes.md
```

Use this template:

```markdown
# TryHackMe Room Notes

## Room Name

## Target Address

## Target Port

## Protocol

## Room Objective

## Scope Restrictions

## Initial Observations

## Enumeration Hypotheses

## Findings

## Answers and Evidence
```

Keep the room's target information and your results together.

---

## 5. Stage 3 — Initial Web Reconnaissance

Inspect the target manually before fuzzing.

```bash
curl -i "$TARGET/"
```

Review the response:

- HTTP status code.
- Server headers.
- Content type.
- Redirect behavior.
- Page title.
- Application content.
- Visible links.

Inspect response headers:

```bash
curl -I "$TARGET/"
```

If the target redirects to another location, inspect the redirect destination and determine whether it remains within the assigned scope.

### Browser Inspection

Open the target in your browser.

Check:

- Navigation links.
- Login pages.
- HTML source.
- JavaScript references.
- Forms.
- Visible API requests.
- Application-specific error messages.

Use browser developer tools to inspect the Network tab when the application makes requests in the background.

### Why This Matters

A room may provide a clue in the page source or a JavaScript file.

If an endpoint is already visible, targeted enumeration may be more useful than guessing unrelated paths.

---

## 6. Stage 4 — Establish a Response Baseline

A baseline is necessary to distinguish meaningful responses from generic application behavior.

Request a known path:

```bash
curl -i "$TARGET/"
```

Request an unlikely path:

```bash
curl -i "$TARGET/this-path-should-not-exist"
```

Compare:

| Property | Known Path | Unknown Path |
|---|---|---|
| Status code | Record | Record |
| Response size | Record | Record |
| Content type | Record | Record |
| Redirect behavior | Record | Record |
| Response body | Inspect | Inspect |

Some applications return the same page for nonexistent paths.

This can cause FFUF to report many false positives.

### Save the Baseline

```text
results/tryhackme-room/reconnaissance/baseline.md
```

Record the exact behavior observed rather than assuming how the target should respond.

---

## 7. Stage 5 — Translate Room Clues into Enumeration Hypotheses

Room descriptions and questions often provide useful context.

For example:

| Room Clue | Possible Enumeration Direction |
|---|---|
| "Find a hidden page" | Directory discovery |
| "Locate an exposed document" | File discovery |
| "Discover another hostname" | Virtual host discovery |
| "Find an undocumented API route" | API endpoint discovery |
| "Identify an application parameter" | Parameter discovery |
| "The application uses several versions" | API version discovery |

These clues guide your next step. They do not guarantee that a specific resource exists.

### Example

Suppose a room asks:

> Which hidden administrative page is available on the web server?

A reasonable hypothesis is that a common administrative path may exist.

You can test that hypothesis with directory enumeration.

Do not immediately run unrelated scans against every possible input location.

---

## 8. Stage 6 — Directory Discovery

Directory discovery is a common first enumeration technique.

Use a suitable directory wordlist:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u "$TARGET/FUZZ" \
  -mc all \
  -o results/tryhackme-room/directories/directories.json \
  -of json
```

### Analyze the Results

Look for candidates with:

- Distinct status codes.
- Different response sizes.
- Redirects.
- Application-specific content.
- Authentication-related responses.

Example candidates:

```text
/admin
/dashboard
/backup
/uploads
/dev
```

These are examples, not guaranteed findings.

### Manual Verification

If FFUF reports `/admin`:

```bash
curl -i "$TARGET/admin"
```

Compare the response with the baseline.

### Follow a Discovery

If a directory is verified, you may perform a targeted scan:

```bash
ffuf \
  -w wordlists/files.txt \
  -u "$TARGET/admin/FUZZ" \
  -mc all \
  -o results/tryhackme-room/directories/admin-files.json \
  -of json
```

Use targeted enumeration only when the discovery and room objective justify it.

---

## 9. Stage 7 — File and Extension Discovery

Some rooms require discovering a file rather than a directory.

Start with common filenames:

```bash
ffuf \
  -w wordlists/files.txt \
  -u "$TARGET/FUZZ" \
  -mc all \
  -o results/tryhackme-room/files/files.json \
  -of json
```

Test likely extensions:

```bash
ffuf \
  -w wordlists/files.txt \
  -u "$TARGET/FUZZ" \
  -e .txt,.html,.php,.json \
  -mc all \
  -o results/tryhackme-room/files/extensions.json \
  -of json
```

### Example File Candidates

```text
robots.txt
sitemap.xml
readme.txt
config.php
backup.zip
```

Treat these as candidate names.

A successful HTTP response does not prove that a physical file exists. Verify the content type and response body.

### Inspect a Candidate

```bash
curl -i "$TARGET/robots.txt"
```

If a response contains sensitive information, follow the room's rules and avoid unnecessarily copying secrets into your notes.

---

## 10. Stage 8 — Virtual Host Discovery

Some web servers host multiple applications on the same IP address.

A hostname may expose a different application when supplied through the HTTP Host header.

If the room provides a domain or hostname pattern, use it to guide virtual host enumeration.

Example:

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -H "Host: FUZZ.example.thm" \
  -u http://10.10.20.30/ \
  -mc all \
  -o results/tryhackme-room/vhosts/vhosts.json \
  -of json
```

Replace `example.thm` with the hostname pattern provided by the room.

### Important Considerations

Virtual host discovery differs from DNS subdomain discovery.

- DNS resolves hostnames to IP addresses.
- HTTP Host headers tell the web server which hostname is being requested.
- TLS SNI can influence which certificate or TLS virtual host is selected during HTTPS connections.

A Host header scan alone does not prove that a hostname exists in public DNS.

### Verify a Candidate

Use curl with an explicit Host header:

```bash
curl -i \
  -H "Host: candidate.example.thm" \
  http://10.10.20.30/
```

If the room requires a hostname to resolve locally, follow its instructions for configuring the appropriate mapping.

Do not assume that every candidate requires a hosts-file change.

---

## 11. Stage 9 — API Endpoint Discovery

If the application exposes an API, enumerate its likely endpoints.

Start with an observed API prefix:

```text
/api
```

Then run:

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u "$TARGET/api/FUZZ" \
  -mc all \
  -o results/tryhackme-room/api/api-endpoints.json \
  -of json
```

Potential endpoint candidates:

```text
/api/users
/api/products
/api/orders
/api/status
/api/settings
```

### Inspect a Candidate

```bash
curl -i "$TARGET/api/status"
```

If the endpoint returns JSON, format it:

```bash
curl -s "$TARGET/api/status" | python3 -m json.tool
```

### What to Investigate

- API response structure.
- Content type.
- Resource names.
- Error messages.
- Authentication requirements.
- Version patterns.
- Nested resources.

A route returning HTTP 200 is not automatically a valid API endpoint. Inspect its body and compare it with the unknown-path baseline.

---

## 12. Stage 10 — Parameter Discovery

Some room objectives require identifying parameters accepted by a web application.

For GET parameter discovery, use an existing parameter wordlist:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u "$TARGET/search?FUZZ=test" \
  -mc all \
  -o results/tryhackme-room/parameters/get-parameters.json \
  -of json
```

For a discovered parameter, test controlled values:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u "$TARGET/search?query=FUZZ" \
  -mc all \
  -o results/tryhackme-room/parameters/query-values.json \
  -of json
```

### Analyze Parameter Behavior

Look for:

- Response size changes.
- Different content.
- Validation messages.
- Redirects.
- Error responses.
- Reflected values.

A parameter name appearing in a response does not necessarily mean that the application processes it.

Verify whether changing the value actually changes application behavior.

### POST Parameter Discovery

If the room explicitly requires POST parameter testing and provides a suitable endpoint, use a controlled request:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -X POST \
  -d "FUZZ=test" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -u "$TARGET/login" \
  -mc all \
  -o results/tryhackme-room/parameters/post-parameters.json \
  -of json
```

Use only the request format appropriate to the target.

Do not assume that a POST endpoint accepts form-encoded data. It may require JSON or another content type.

---

## 13. Stage 11 — Match and Filter Results

A TryHackMe target may use custom error pages or generic responses.

Use automatic calibration:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u "$TARGET/FUZZ" \
  -mc all \
  -ac \
  -o results/tryhackme-room/directories/calibrated.json \
  -of json
```

If you identify a generic response size, filter it:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u "$TARGET/FUZZ" \
  -mc all \
  -fs 1234 \
  -o results/tryhackme-room/directories/filtered.json \
  -of json
```

Replace `1234` with the response size observed on your target.

### Common Status Codes

| Status | Meaning | Investigation Direction |
|---|---|---|
| 200 | OK | Inspect the response content |
| 301 | Moved Permanently | Inspect the redirect |
| 302 | Found | Inspect the destination |
| 401 | Unauthorized | Authentication may be required |
| 403 | Forbidden | Access may be restricted |
| 404 | Not Found | Compare with baseline |
| 405 | Method Not Allowed | Inspect supported methods |
| 429 | Too Many Requests | Stop or reduce request volume |
| 500 | Internal Server Error | Investigate cautiously |

Do not automatically discard 401 or 403 responses.

They may indicate an interesting resource that requires authorization.

---

## 14. Stage 12 — Manual Verification

FFUF identifies response candidates. You must determine what those responses actually mean.

For every interesting result:

1. Copy the exact URL.
2. Send a manual request.
3. Inspect response headers.
4. Inspect the response body.
5. Compare it with the baseline.
6. Repeat the request when appropriate.
7. Record the result and its limitations.

Example:

```bash
curl -i "$TARGET/admin"
```

### Finding Classification

| Classification | Meaning |
|---|---|
| Confirmed | Resource behavior manually verified |
| Candidate | Interesting result requiring further investigation |
| False Positive | Generic or misleading response |
| Inconclusive | Available evidence is insufficient |

Do not report a candidate as confirmed simply because FFUF returned it.

---

## 15. Stage 13 — Request Volume and Rate Control

Room environments may have limited resources.

Large wordlists and high concurrency can create unnecessary traffic.

Use conservative settings:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u "$TARGET/FUZZ" \
  -mc all \
  -rate 10 \
  -t 5 \
  -maxtime 120 \
  -o results/tryhackme-room/directories/controlled.json \
  -of json
```

Important options:

| Option | Purpose |
|---|---|
| `-rate` | Limits requests per second |
| `-t` | Controls concurrent threads |
| `-maxtime` | Limits total scan duration |
| `-p` | Adds a delay between requests |

If you receive HTTP 429 responses or observe instability:

- Stop the current scan.
- Review the room's instructions.
- Reduce the request rate.
- Use a smaller wordlist.
- Resume only when appropriate.

Do not attempt to bypass platform restrictions.

---

## 16. Stage 14 — Organize Evidence

Save each scan separately.

Recommended structure:

```text
results/tryhackme-room/
├── reconnaissance/
│   ├── baseline.md
│   └── initial-observations.md
├── directories/
│   ├── directories.json
│   ├── admin-files.json
│   └── calibrated.json
├── files/
│   ├── files.json
│   └── extensions.json
├── vhosts/
│   └── vhosts.json
├── parameters/
│   ├── get-parameters.json
│   ├── query-values.json
│   └── post-parameters.json
├── api/
│   └── api-endpoints.json
├── verification/
│   └── findings.md
├── room-notes.md
└── report.md
```

Not every room requires every directory. Keep only the evidence relevant to the actual exercise.

### Review JSON Results

```bash
python3 -m json.tool results/tryhackme-room/directories/directories.json
```

### Findings Template

Create:

```text
results/tryhackme-room/verification/findings.md
```

```markdown
# Enumeration Findings

## Finding 1

- Type:
- URL:
- Discovery Method:
- HTTP Status:
- Content Type:
- Response Characteristics:
- Verification:
- Confidence:

## Finding 2

- Type:
- URL:
- Discovery Method:
- HTTP Status:
- Content Type:
- Response Characteristics:
- Verification:
- Confidence:

## False Positives

## Remaining Questions
```

Preserve the original FFUF output and keep your interpretation separate.

---

## 17. Complete TryHackMe-Style Exercise

This exercise combines the techniques from earlier stages.

### Scenario

You are assigned a training web application.

The room objective states:

> Investigate the web application and identify an exposed resource that is not directly linked from the homepage.

You are given:

```text
Target: http://127.0.0.1:8000
```

This is the academy's local training target, not a real TryHackMe machine.

### Task 1 — Reconnaissance

Inspect the homepage:

```bash
curl -i http://127.0.0.1:8000/
```

Inspect an unknown path:

```bash
curl -i http://127.0.0.1:8000/not-a-real-resource
```

Record the baseline.

### Task 2 — Directory Enumeration

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/tryhackme-room/directories/exercise.json \
  -of json
```

### Task 3 — Candidate Verification

Select interesting candidates from the output.

Manually inspect them:

```bash
curl -i http://127.0.0.1:8000/admin
```

```bash
curl -i http://127.0.0.1:8000/dashboard
```

These are known local training routes. Their presence does not represent a hidden discovery in a real TryHackMe challenge.

### Task 4 — API Investigation

Inspect the local API status route:

```bash
curl -i http://127.0.0.1:8000/api/status
```

Inspect the API users route:

```bash
curl -i http://127.0.0.1:8000/api/users
```

Record response status, content type, and body characteristics.

### Task 5 — Report

Create:

```text
results/tryhackme-room/report.md
```

Explain:

- What you inspected.
- Which enumeration technique you selected.
- Which candidates FFUF returned.
- Which candidates you manually verified.
- Which results were false positives.
- What evidence supports your conclusions.

---

## 18. Practical Exercises

### Exercise 1 — Room Preparation

- Read a TryHackMe room's instructions.
- Identify the assigned target.
- Record the permitted scope.
- Create a dedicated results directory.

### Exercise 2 — Baseline Analysis

- Inspect the homepage.
- Request an unknown path.
- Compare the responses.
- Record the baseline.

### Exercise 3 — Clue-Based Enumeration

- Select a room objective.
- Translate it into an enumeration hypothesis.
- Choose a suitable wordlist.
- Explain why the selected technique is relevant.

### Exercise 4 — Directory and File Discovery

- Run a focused directory scan.
- Test likely file extensions.
- Verify interesting candidates.
- Save JSON output.

### Exercise 5 — Specialized Enumeration

Choose one technique based on the room:

- Virtual host discovery.
- API endpoint discovery.
- GET parameter discovery.
- POST parameter discovery.

Perform the relevant scan and document the results.

### Exercise 6 — False Positive Analysis

- Identify a generic response.
- Compare it with a candidate response.
- Apply an appropriate filter.
- Explain whether the candidate is meaningful.

### Exercise 7 — Reporting

Create a final report with:

- Target and scope.
- Methodology.
- Commands used.
- Candidate results.
- Manual verification.
- Limitations.
- Conclusion.

---

## 19. Common Mistakes

### 19.1 Scanning Before Reading the Room

Starting a large scan without understanding the objective wastes time and can create unnecessary traffic.

**Better approach:** Read the room, identify the target, and form a focused hypothesis.

### 19.2 Using an Unrelated Wordlist

A directory wordlist is not always useful for API parameter discovery.

**Better approach:** Match the wordlist to the expected input location.

### 19.3 Ignoring the Baseline

A generic response may make every candidate appear valid.

**Better approach:** Compare candidates with known and unknown response behavior.

### 19.4 Treating HTTP 200 as Confirmation

An application may return HTTP 200 for an error page or fallback route.

**Better approach:** Inspect the response body and content type.

### 19.5 Ignoring Redirects

A redirect may reveal a login page, canonical hostname, or another application path.

**Better approach:** Inspect the `Location` header and verify the destination.

### 19.6 Running Every Technique Against Every Target

Not every room requires virtual host, API, parameter, and directory fuzzing.

**Better approach:** Use the room objective to select the next technique.

### 19.7 Using Excessive Concurrency

High request volume can degrade the target or violate room restrictions.

**Better approach:** Use controlled request rates and stop when limits are reached.

### 19.8 Failing to Preserve Evidence

Without raw output, it becomes difficult to reproduce or explain findings.

**Better approach:** Save JSON results and maintain separate notes.

---

## 20. Knowledge Check

1. Why should you read a TryHackMe room's instructions before using FFUF?
2. What information should you record before scanning?
3. Why is a response baseline important?
4. How can a room clue guide wordlist selection?
5. When should you use directory enumeration?
6. What is the difference between directory discovery and virtual host discovery?
7. How can you identify a possible API endpoint?
8. Why should an HTTP 200 response be manually verified?
9. What does a 429 response suggest?
10. Why should request volume be controlled?
11. What information should be preserved in FFUF JSON output?
12. Why is it important to separate candidates from confirmed findings?
13. Should every TryHackMe room receive the same enumeration workflow? Explain.
14. What should you do if a room's instructions restrict scanning behavior?

---

## 21. Completion Checklist

- [ ] Read the room instructions.
- [ ] Identified the target and permitted scope.
- [ ] Prepared a dedicated workspace.
- [ ] Inspected the web application.
- [ ] Established a response baseline.
- [ ] Converted room clues into enumeration hypotheses.
- [ ] Selected an appropriate wordlist.
- [ ] Performed focused FFUF enumeration.
- [ ] Verified interesting candidates manually.
- [ ] Investigated relevant API, parameter, or virtual host behavior.
- [ ] Applied filtering when appropriate.
- [ ] Controlled request volume.
- [ ] Saved JSON evidence.
- [ ] Documented false positives.
- [ ] Created a final report.

---

## 22. Local Environment Limitations

The academy's local training server runs at:

```text
http://127.0.0.1:8000
```

It contains predefined routes, including:

```text
/
/admin
/dashboard
/login
/robots.txt
/api/status
/api/users
/api/products
/search
/api/search
```

It is not a full TryHackMe environment.

The local server does not provide:

- A complete CTF challenge.
- Challenge-specific flags.
- Arbitrary hidden resources.
- A full authentication and authorization system.
- General-purpose nested API routing.
- Realistic virtual host routing.
- Comprehensive parameter processing.

Use it to practice command construction, response analysis, and evidence collection.

For actual room objectives, use the target assigned by TryHackMe and follow its instructions.

---

## 23. Related Labs

| Lab | Topic |
|---|---|
| Lab 01 | Lab Environment |
| Lab 04 | Basic Directory Fuzzing |
| Lab 05 | File and Extension Discovery |
| Lab 09 | Virtual Host Discovery |
| Lab 10 | GET Parameter Discovery |
| Lab 11 | POST Parameter Discovery |
| Lab 22 | Advanced Matching and Filtering |
| Lab 29 | API Endpoint Discovery |
| Lab 36 | Basic Web Enumeration |
| Lab 37 | Directory and File Discovery |
| Lab 38 | Virtual Host Challenges |
| Lab 39 | API Enumeration Challenges |

---

## 24. Official Resources

- [TryHackMe](https://tryhackme.com/)
- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 40 — TryHackMe FFUF Workflows<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>