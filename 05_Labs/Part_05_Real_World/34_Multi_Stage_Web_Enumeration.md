# Lab 34 — Multi-Stage Web Enumeration

## 1. Lab Overview

Real-world web enumeration is rarely a single-step process. It usually involves multiple discovery stages, where findings from one stage guide the next.

In this lab, you will combine FFUF techniques into a structured workflow.

### Learning Objectives

- Build a multi-stage enumeration workflow.
- Discover directories and files.
- Identify API endpoints and virtual hosts.
- Perform parameter discovery.
- Use targeted wordlists.
- Analyze and verify responses.
- Combine results into an assessment report.

**Target:** `http://127.0.0.1:8000`

**Authorization:** Only test systems you own or are authorized to assess.

---

## 2. Multi-Stage Enumeration Workflow

The assessment follows this sequence:

```text
Initial Reconnaissance
        |
        v
Baseline Analysis
        |
        v
Directory Discovery
        |
        v
File Discovery
        |
        v
API Enumeration
        |
        v
Parameter Assessment
        |
        v
Virtual Host Testing
        |
        v
Manual Verification
        |
        v
Final Report
```

Each stage should use observations from previous stages.

For example, discovering `/api` provides a useful starting point for API endpoint enumeration.

---

## 3. Prepare the Workspace

Use the existing workspace:

```text
ffuf-lab/
├── wordlists/
├── results/
└── server/
```

Existing wordlists used in this lab:

```text
directories.txt
files.txt
api-endpoints.txt
parameters.txt
query-values.txt
categories.txt
http-methods.txt
vhosts.txt
```

Create a dedicated results directory:

```bash
mkdir -p results/lab34
```

---

## 4. Stage 1 — Initial Reconnaissance

Check the target:

```bash
curl -i http://127.0.0.1:8000/
```

Inspect known routes:

```bash
curl -i http://127.0.0.1:8000/robots.txt
curl -i http://127.0.0.1:8000/login
curl -i http://127.0.0.1:8000/dashboard
curl -i http://127.0.0.1:8000/api/status
```

Record:

- HTTP status codes.
- Response sizes.
- Content types.
- Redirect behavior.
- Interesting response content.

### Stage Output

Create:

```text
results/lab34/recon-notes.md
```

Record the target and baseline observations.

---

## 5. Stage 2 — Directory Discovery

Use the existing directory wordlist:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab34/directories.json \
  -of json
```

Investigate interesting candidates manually:

```bash
curl -i http://127.0.0.1:8000/admin
curl -i http://127.0.0.1:8000/api
```

Record confirmed routes separately from unverified candidates.

---

## 6. Stage 3 — File Discovery

Enumerate common files:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .html,.txt,.json,.php \
  -mc all \
  -o results/lab34/files.json \
  -of json
```

Check known metadata:

```bash
curl -i http://127.0.0.1:8000/robots.txt
```

Compare file candidates against the baseline.

Do not assume that a successful response represents a physical file.

---

## 7. Stage 4 — API Enumeration

Use the API endpoint wordlist:

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -mc all \
  -o results/lab34/api-endpoints.json \
  -of json
```

Verify known API routes:

```bash
curl -i http://127.0.0.1:8000/api/status
curl -i http://127.0.0.1:8000/api/users
curl -i http://127.0.0.1:8000/api/products
```

### Follow-Up

If an API endpoint is confirmed, examine its query parameter candidates.

For example:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u "http://127.0.0.1:8000/api/search?FUZZ=test" \
  -mc all \
  -o results/lab34/api-parameters.json \
  -of json
```

---

## 8. Stage 5 — Parameter Assessment

Test candidate values against the search endpoint:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u "http://127.0.0.1:8000/search?query=FUZZ" \
  -mc all \
  -o results/lab34/query-values.json \
  -of json
```

Test categories:

```bash
ffuf \
  -w wordlists/categories.txt \
  -u "http://127.0.0.1:8000/api/search?category=FUZZ" \
  -mc all \
  -o results/lab34/categories.json \
  -of json
```

Compare response status, size, and body.

A response difference is an observation, not proof of a vulnerability.

---

## 9. Stage 6 — Virtual Host Assessment

Use the existing virtual host wordlist:

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -H "Host: FUZZ.example.test" \
  -u http://127.0.0.1:8000/ \
  -mc all \
  -o results/lab34/vhosts.json \
  -of json
```

Compare results against a baseline request using an unknown hostname.

### Important

The local training server does not implement meaningful Host-header-based virtual hosting.

This stage demonstrates request construction and response comparison, not guaranteed virtual host discovery.

---

## 10. Stage 7 — Response Analysis

Review the JSON results:

```bash
python3 -m json.tool results/lab34/directories.json
```

Useful FFUF options:

| Option | Purpose |
|---|---|
| `-mc` | Match status codes |
| `-fc` | Filter status codes |
| `-fs` | Filter response sizes |
| `-fw` | Filter word counts |
| `-fr` | Filter response patterns |
| `-ac` | Automatic calibration |
| `-rate` | Limit requests per second |
| `-t` | Set concurrent threads |

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -ac \
  -rate 10 \
  -t 5 \
  -o results/lab34/calibrated-directories.json \
  -of json
```

Do not apply filters blindly. A 401, 403, or 405 response may contain useful information.

---

## 11. Stage 8 — Manual Verification

Verify interesting candidates using curl.

Example:

```bash
curl -i http://127.0.0.1:8000/admin
```

For API resources:

```bash
curl -i http://127.0.0.1:8000/api/users
```

For query parameters:

```bash
curl -i "http://127.0.0.1:8000/search?query=test"
```

Check whether the behavior is reproducible.

Classify results:

| Classification | Meaning |
|---|---|
| Confirmed | Manually verified resource |
| Candidate | Interesting response requiring more investigation |
| False positive | Generic or misleading response |
| Inconclusive | Insufficient evidence |

---

## 12. Stage 9 — Consolidate Findings

Create:

```text
results/lab34/final-report.md
```

Use this structure:

```markdown
# Multi-Stage Web Enumeration Report

## 1. Assessment Scope

## 2. Target Information

## 3. Initial Reconnaissance

## 4. Directory Discovery

## 5. File Discovery

## 6. API Enumeration

## 7. Parameter Assessment

## 8. Virtual Host Assessment

## 9. Response Analysis

## 10. Manual Verification

## 11. False Positives

## 12. Environment Limitations

## 13. Final Conclusions
```

Include the JSON output files as supporting evidence.

Clearly separate confirmed findings from unverified candidates.

---

## 13. Practical Exercises

### Exercise 1 — Initial Reconnaissance

- Inspect the homepage.
- Check the known routes.
- Record baseline responses.

### Exercise 2 — Directory and File Discovery

- Run directory enumeration.
- Run file enumeration.
- Compare the results.

### Exercise 3 — API Enumeration

- Discover API endpoint candidates.
- Verify known endpoints.
- Test parameter names.

### Exercise 4 — Parameter Assessment

- Test query values.
- Test category values.
- Compare response behavior.

### Exercise 5 — Virtual Host Assessment

- Run a Host-header scan.
- Compare responses against an unknown hostname.
- Document the local server limitation.

### Exercise 6 — Response Analysis

- Inspect JSON results.
- Identify false positives.
- Verify interesting candidates manually.

### Exercise 7 — Final Report

- Consolidate all findings.
- Include scan evidence.
- Separate confirmed resources from candidates.
- Document limitations.

---

## 14. Knowledge Check

1. What is multi-stage web enumeration?
2. Why should reconnaissance come before fuzzing?
3. How can directory discoveries guide API enumeration?
4. Why should file discovery follow directory discovery?
5. How can parameter testing build on API enumeration?
6. What is the purpose of a response baseline?
7. Why is manual verification necessary?
8. What is the difference between a confirmed finding and a candidate?
9. Why should virtual host results be compared against a baseline?
10. Why should scan results be saved separately?
11. What are common sources of false positives?
12. Why should request rates be controlled?

---

## 15. Completion Checklist

- [ ] Completed initial reconnaissance.
- [ ] Established response baselines.
- [ ] Performed directory discovery.
- [ ] Performed file discovery.
- [ ] Enumerated API endpoints.
- [ ] Tested parameter candidates.
- [ ] Performed virtual host testing.
- [ ] Analyzed JSON output.
- [ ] Verified interesting responses.
- [ ] Identified false positives.
- [ ] Created the final report.

---

## 16. Local Environment Limitations

The local training server has predefined routes and limited application behavior.

It does not provide:

- Meaningful Host-header-based virtual hosting.
- Comprehensive parameter validation.
- General-purpose POST and JSON processing.
- Real authentication and session management.
- Arbitrary nested API resources.
- A realistic physical file hierarchy.

Some exercises therefore demonstrate FFUF workflows and HTTP request construction rather than guaranteed discoveries.

Do not report an unverified candidate as a confirmed vulnerability.

---

## 17. Related Labs

| Lab | Topic |
|---|---|
| Lab 28 | Web Application Assessment |
| Lab 29 | API Endpoint Discovery |
| Lab 30 | Authentication and Session Assessment |
| Lab 31 | Virtual Host Assessment |
| Lab 32 | Hidden Content Discovery |
| Lab 33 | Advanced Parameter Assessment |

---

## 18. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP API Security Project](https://owasp.org/www-project-api-security/)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 34 — Multi-Stage Web Enumeration<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>