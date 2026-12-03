# Lab 35 — Complete Web Assessment

## 1. Lab Overview

A complete web assessment combines reconnaissance, content discovery, API enumeration, parameter testing, authentication analysis, virtual host testing, response analysis, and evidence collection.

In this lab, you will conduct an end-to-end assessment of the local training environment using FFUF.

### Learning Objectives

By completing this lab, you will be able to:

- Plan and execute a structured web assessment.
- Establish response baselines.
- Perform directory, file, and API discovery.
- Assess GET, POST, and JSON parameter candidates.
- Construct authentication and session-related requests.
- Test virtual host candidates.
- Identify hidden content candidates.
- Analyze responses and eliminate false positives.
- Produce a structured technical assessment report.

**Target:** `http://127.0.0.1:8000`

**Authorization:** Perform these activities only against systems you own or have explicit permission to test.

---

## 2. Assessment Methodology

A complete assessment should follow a repeatable process.

```text
             Define Scope
                  |
                  v
          Initial Reconnaissance
                  |
                  v
           Baseline Collection
                  |
                  v
          Content Discovery
                  |
                  v
           API Enumeration
                  |
                  v
         Parameter Assessment
                  |
                  v
       Authentication Assessment
                  |
                  v
          Virtual Host Testing
                  |
                  v
           Response Analysis
                  |
                  v
          Manual Verification
                  |
                  v
           Evidence Collection
                  |
                  v
             Final Report
```

The objective is not to generate the largest number of HTTP responses. It is to identify meaningful resources and behaviors while maintaining reliable evidence.

---

## 3. Prepare the Assessment Workspace

Use the existing project structure:

```text
ffuf-lab/
├── wordlists/
├── results/
└── server/
```

Create a dedicated directory:

```bash
mkdir -p results/lab35
```

Organize the assessment evidence:

```text
results/lab35/
├── reconnaissance/
├── content/
├── api/
├── parameters/
├── authentication/
├── vhosts/
├── verification/
└── report/
```

Create the directories:

```bash
mkdir -p results/lab35/{reconnaissance,content,api,parameters,authentication,vhosts,verification,report}
```

### Existing Wordlists

Use wordlists developed in previous labs:

| Wordlist | Purpose |
|---|---|
| `directories.txt` | Directory discovery |
| `files.txt` | File discovery |
| `api-endpoints.txt` | API endpoint discovery |
| `parameters.txt` | Parameter name discovery |
| `query-values.txt` | Query value testing |
| `categories.txt` | Category value testing |
| `http-methods.txt` | HTTP method testing |
| `vhosts.txt` | Virtual host candidates |
| `auth-usernames.txt` | Synthetic username candidates |
| `auth-passwords.txt` | Synthetic password candidates |
| `auth-parameter-names.txt` | Authentication parameter names |
| `auth-password-parameters.txt` | Password parameter names |
| `hidden-files.txt` | Hidden file candidates |
| `backup-files.txt` | Backup filename candidates |
| `config-files.txt` | Configuration filename candidates |
| `extensions.txt` | File extension candidates |

Use only the wordlists required for each assessment stage.

---

## 4. Stage 1 — Define Scope and Collect Reconnaissance

Before fuzzing, establish the target and identify the application's visible behavior.

Check the homepage:

```bash
curl -i http://127.0.0.1:8000/
```

Inspect known resources:

```bash
curl -i http://127.0.0.1:8000/robots.txt
curl -i http://127.0.0.1:8000/login
curl -i http://127.0.0.1:8000/dashboard
curl -i http://127.0.0.1:8000/api/status
```

Record:

- Target URL.
- Accessible resources.
- HTTP status codes.
- Response content types.
- Redirect locations.
- Server response behavior.
- Potential assessment entry points.

Save the observations:

```text
results/lab35/reconnaissance/initial-notes.md
```

### Scope Definition

Document:

```markdown
# Assessment Scope

Target: http://127.0.0.1:8000

Included:
- Web content discovery
- API endpoint enumeration
- Parameter assessment
- Request construction
- Response analysis

Excluded:
- Destructive testing
- Denial-of-service testing
- Unauthorized credential attacks
- Access to real sensitive information
```

---

## 5. Stage 2 — Establish Response Baselines

A baseline helps distinguish meaningful responses from generic application behavior.

Send requests to known and intentionally unknown paths:

```bash
curl -i http://127.0.0.1:8000/
curl -i http://127.0.0.1:8000/admin
curl -i http://127.0.0.1:8000/nonexistent-lab35-resource
```

Compare:

- Status code.
- Content length.
- Word count.
- Response body.
- Redirect behavior.
- Content type.

A useful baseline should include at least one known resource and one unknown resource.

### Why Baselines Matter

Some applications return the same response for nonexistent paths and valid-looking candidates.

For example, an application may return HTTP 200 for every requested path. In this situation, status-code matching alone is insufficient.

Use response content and manual verification to distinguish real resources from fallback pages.

---

## 6. Stage 3 — Directory Discovery

Enumerate common directories:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab35/content/directories.json \
  -of json
```

Review interesting candidates manually:

```bash
curl -i http://127.0.0.1:8000/admin
curl -i http://127.0.0.1:8000/dashboard
curl -i http://127.0.0.1:8000/api
```

### Follow-Up Discovery

If a directory is confirmed, use it as a starting point for targeted enumeration.

For example:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/admin/FUZZ \
  -mc all \
  -o results/lab35/content/admin-files.json \
  -of json
```

Do not assume that a candidate is valid simply because it returns a successful HTTP status.

---

## 7. Stage 4 — File and Hidden Content Discovery

Search for common files:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .html,.txt,.json,.php \
  -mc all \
  -o results/lab35/content/files.json \
  -of json
```

Search for backup filename candidates:

```bash
ffuf \
  -w wordlists/backup-files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab35/content/backups.json \
  -of json
```

Search for configuration filename candidates:

```bash
ffuf \
  -w wordlists/config-files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab35/content/configurations.json \
  -of json
```

### Assessment Considerations

When a candidate appears interesting:

1. Compare it against the baseline.
2. Inspect its response headers.
3. Check whether the response is reproducible.
4. Determine whether it is a real resource or a generic fallback.
5. Record the evidence without exposing sensitive content.

Do not download or inspect potentially sensitive backup files without explicit authorization.

---

## 8. Stage 5 — API Endpoint Enumeration

Enumerate API endpoint candidates:

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -mc all \
  -o results/lab35/api/endpoints.json \
  -of json
```

Verify known resources:

```bash
curl -i http://127.0.0.1:8000/api/status
curl -i http://127.0.0.1:8000/api/users
curl -i http://127.0.0.1:8000/api/products
```

### API Parameter Discovery

Use the parameter wordlist against an identified search endpoint:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u "http://127.0.0.1:8000/api/search?FUZZ=test" \
  -mc all \
  -o results/lab35/api/parameters.json \
  -of json
```

Compare the results with the application's baseline behavior.

### API Assessment Questions

- Which endpoints are confirmed?
- Which endpoints return structured data?
- Are there authentication-related responses?
- Do different endpoints behave differently?
- Are unknown endpoints handled consistently?

A response code does not establish that an API operation is functional or vulnerable.

---

## 9. Stage 6 — Parameter Assessment

Parameter assessment examines how an application responds to different parameter names and values.

### GET Parameter Names

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u "http://127.0.0.1:8000/search?FUZZ=test" \
  -mc all \
  -o results/lab35/parameters/get-names.json \
  -of json
```

### GET Parameter Values

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u "http://127.0.0.1:8000/search?query=FUZZ" \
  -mc all \
  -o results/lab35/parameters/get-values.json \
  -of json
```

### Category Values

```bash
ffuf \
  -w wordlists/categories.txt \
  -u "http://127.0.0.1:8000/api/search?category=FUZZ" \
  -mc all \
  -o results/lab35/parameters/category-values.json \
  -of json
```

### POST Request Construction

Test a controlled POST request:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -X POST \
  -d "username=FUZZ&password=training-value" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -u http://127.0.0.1:8000/login \
  -mc all \
  -o results/lab35/parameters/post-values.json \
  -of json
```

### JSON Request Construction

```bash
ffuf \
  -w wordlists/query-values.txt \
  -X POST \
  -d '{"query":"FUZZ"}' \
  -H "Content-Type: application/json" \
  -u http://127.0.0.1:8000/api/search \
  -mc all \
  -o results/lab35/parameters/json-values.json \
  -of json
```

These requests demonstrate parameter fuzzing and request construction. They do not guarantee that the local application processes POST or JSON bodies.

---

## 10. Stage 7 — Authentication and Session Assessment

Authentication assessment examines the application's authentication-related endpoints and request behavior.

It is important to distinguish:

- Authentication: determining who a user is.
- Authorization: determining what an authenticated user can access.
- Session management: maintaining authenticated state across requests.

### Authentication Endpoint Discovery

Use the existing authentication-related wordlists or the endpoint wordlist to identify candidates.

Example:

```bash
ffuf \
  -w wordlists/auth-usernames.txt \
  -X POST \
  -d "username=FUZZ&password=training-value" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -u http://127.0.0.1:8000/login \
  -mc all \
  -o results/lab35/authentication/username-tests.json \
  -of json
```

### Cookie Request Construction

```bash
ffuf \
  -w wordlists/cookie-values.txt \
  -H "Cookie: session=FUZZ" \
  -u http://127.0.0.1:8000/dashboard \
  -mc all \
  -o results/lab35/authentication/cookie-tests.json \
  -of json
```

### Authorization Header Construction

```bash
ffuf \
  -w wordlists/auth-usernames.txt \
  -H "Authorization: Bearer FUZZ" \
  -u http://127.0.0.1:8000/api/users \
  -mc all \
  -o results/lab35/authentication/bearer-tests.json \
  -of json
```

### Important Assessment Rules

- Use synthetic test values.
- Do not perform credential stuffing.
- Do not attempt unauthorized account access.
- Do not assume a different response proves successful authentication.
- Do not treat a cookie value as a valid session without verification.

The local training application does not implement a complete authentication or session system. These exercises demonstrate request construction and response comparison.

---

## 11. Stage 8 — Virtual Host Assessment

Virtual host testing examines whether a server responds differently to different HTTP Host headers.

Run:

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -H "Host: FUZZ.example.test" \
  -u http://127.0.0.1:8000/ \
  -mc all \
  -o results/lab35/vhosts/host-discovery.json \
  -of json
```

Compare the results against an unknown hostname baseline:

```bash
curl -i \
  -H "Host: unknown.example.test" \
  http://127.0.0.1:8000/
```

### Interpretation

A meaningful virtual host candidate should produce a reproducible response difference that can be explained by server behavior.

The local training server does not implement meaningful Host-header-based routing. Therefore, this stage demonstrates the testing method rather than actual virtual host discovery.

---

## 12. Stage 9 — Advanced Response Analysis

A complete assessment should not rely on HTTP status codes alone.

Review the following response properties:

| Property | What to Examine |
|---|---|
| Status code | Success, redirect, client error, server error |
| Content length | Response size differences |
| Word count | Changes in response structure |
| Content type | HTML, JSON, text, other |
| Redirect | Destination and consistency |
| Response body | Meaningful application content |
| Headers | Server and application behavior |

### Automatic Calibration

Use automatic calibration to help identify common response patterns:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -ac \
  -rate 10 \
  -t 5 \
  -o results/lab35/content/calibrated.json \
  -of json
```

Calibration is useful, but it does not replace manual analysis.

### Filtering

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -fs 1234 \
  -o results/lab35/content/filtered.json \
  -of json
```

The size value is illustrative. Determine the appropriate filter from your own baseline.

Be careful with filters. Responses such as 401, 403, and 405 may reveal useful application behavior.

---

## 13. Stage 10 — Controlled Scanning and Operational Safety

A complete assessment should minimize unnecessary traffic.

Use conservative settings:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -rate 10 \
  -t 5 \
  -maxtime 120 \
  -o results/lab35/content/controlled-scan.json \
  -of json
```

Important options:

| Option | Purpose |
|---|---|
| `-rate` | Maximum requests per second |
| `-t` | Number of concurrent threads |
| `-maxtime` | Maximum duration of the entire scan |
| `-maxtime-job` | Maximum duration of an individual job |
| `-p` | Delay between requests |
| `-o` | Output file |
| `-of` | Output format |

Before running a scan:

1. Confirm the target is in scope.
2. Select an appropriate wordlist.
3. Estimate the request volume.
4. Use a conservative rate.
5. Monitor server behavior.
6. Stop if the application becomes unstable.

Do not use aggressive scanning settings against systems without explicit authorization.

---

## 14. Stage 11 — Manual Verification

Automated results are candidates, not final findings.

For every interesting result:

1. Reproduce the request.
2. Compare it against the baseline.
3. Inspect the response body.
4. Examine headers and redirects.
5. Confirm the result is consistent.
6. Record the evidence.

Example:

```bash
curl -i http://127.0.0.1:8000/admin
```

Example API verification:

```bash
curl -i http://127.0.0.1:8000/api/users
```

Example parameter verification:

```bash
curl -i "http://127.0.0.1:8000/search?query=test"
```

### Finding Classification

| Classification | Description |
|---|---|
| Confirmed | Manually verified behavior or resource |
| Candidate | Interesting response requiring further investigation |
| False Positive | Generic or misleading response |
| Inconclusive | Insufficient evidence |
| Not Reproducible | Previously observed behavior cannot be repeated |

Never report an unverified candidate as a confirmed vulnerability.

---

## 15. Stage 12 — Evidence Collection and JSON Processing

Keep the output of each assessment stage separate.

FFUF JSON files can be reviewed with:

```bash
python3 -m json.tool results/lab35/api/endpoints.json
```

List available evidence:

```bash
find results/lab35 -type f
```

For easier analysis, preserve:

- Original FFUF JSON output.
- Manual verification requests.
- Relevant response observations.
- Baseline comparisons.
- Assessment notes.

Do not modify original evidence files after collection. If analysis requires transformations, save the processed data separately.

Avoid storing passwords, tokens, session cookies, or other secrets in reports.

---

## 16. Stage 13 — Final Assessment Report

Create:

```text
results/lab35/report/final-assessment.md
```

Use the following report structure:

```markdown
# Complete Web Assessment Report

## 1. Executive Summary

Briefly describe the assessment and its results.

## 2. Scope and Authorization

Document the target and approved testing boundaries.

## 3. Assessment Environment

Record the tools, target, and relevant configuration.

## 4. Reconnaissance

Summarize initial observations and baseline responses.

## 5. Content Discovery

Document confirmed directories, files, and candidates.

## 6. API Enumeration

Summarize API endpoints and response behavior.

## 7. Parameter Assessment

Document tested parameter names and values.

## 8. Authentication Assessment

Describe authentication-related observations and limitations.

## 9. Virtual Host Assessment

Document Host-header tests and verified behavior.

## 10. Response Analysis

Explain matching, filtering, calibration, and false positives.

## 11. Verified Findings

List only findings supported by reproducible evidence.

## 12. Unverified Candidates

Document interesting results requiring further investigation.

## 13. Limitations

Describe technical and environmental limitations.

## 14. Conclusion

Summarize the assessment and recommended next steps.

## 15. Evidence Index

Reference the relevant JSON files and verification notes.
```

### Example Finding Format

```markdown
### Finding: [Finding Title]

**Classification:** Confirmed / Candidate / Inconclusive

**Affected Resource:** /example

**Evidence:**
- HTTP response:
- Response behavior:
- Supporting JSON file:

**Verification:**
Describe how the result was manually reproduced.

**Impact:**
Explain the verified security or operational impact.

**Recommendation:**
Provide an appropriate remediation or follow-up action.
```

Do not invent impact or severity when the evidence does not support it.

---

## 17. Final Practical Challenge

Complete the following assessment independently.

### Challenge A — Reconnaissance

- Define the target scope.
- Inspect the homepage and known routes.
- Establish known and unknown response baselines.

### Challenge B — Content Discovery

- Enumerate directories.
- Enumerate files and extensions.
- Test selected hidden content candidates.
- Compare results against baseline responses.

### Challenge C — API Assessment

- Discover API endpoint candidates.
- Verify known API resources.
- Test parameter names and values.
- Record response differences.

### Challenge D — Request Assessment

- Construct GET requests.
- Construct POST requests.
- Construct JSON requests.
- Test authentication-related headers and cookies using synthetic values.

### Challenge E — Virtual Host Testing

- Run a Host-header assessment.
- Compare candidate responses with the unknown-host baseline.
- Document whether meaningful routing exists.

### Challenge F — Analysis

- Review JSON output.
- Identify false positives.
- Manually verify interesting candidates.
- Classify every result.

### Challenge G — Reporting

- Produce the final assessment report.
- Include supporting evidence.
- Document limitations.
- Separate confirmed findings from candidates.

---

## 18. Knowledge Check

1. Why is defining the assessment scope necessary?
2. What is the purpose of a response baseline?
3. Why should directory discovery guide later enumeration stages?
4. How can a generic application response create false positives?
5. What is the difference between API endpoint discovery and API security testing?
6. Why should GET, POST, and JSON requests be assessed separately?
7. What is the difference between authentication and authorization?
8. Why does a different cookie response not automatically prove a valid session?
9. Why should virtual host candidates be compared against an unknown-host baseline?
10. What is the purpose of automatic calibration?
11. Why can aggressive filtering hide useful responses?
12. Why should automated findings be manually verified?
13. What information should be preserved as assessment evidence?
14. Why should confirmed findings and candidates be reported separately?
15. What makes a technical assessment report reproducible?

---

## 19. Completion Checklist

- [ ] Defined assessment scope and authorization.
- [ ] Prepared the assessment workspace.
- [ ] Completed initial reconnaissance.
- [ ] Established known and unknown response baselines.
- [ ] Performed directory discovery.
- [ ] Performed file and hidden content discovery.
- [ ] Enumerated API endpoints.
- [ ] Assessed GET parameter candidates.
- [ ] Constructed POST and JSON requests.
- [ ] Examined authentication-related requests.
- [ ] Tested virtual host candidates.
- [ ] Used response matching and filtering.
- [ ] Applied controlled scanning settings.
- [ ] Reviewed JSON evidence.
- [ ] Manually verified interesting results.
- [ ] Classified findings and false positives.
- [ ] Produced the final assessment report.
- [ ] Documented environmental limitations.

---

## 20. Local Environment Limitations

The training server is intentionally limited. It provides predefined routes for practicing FFUF workflows, but it is not a complete production web application.

The environment does not provide:

- Meaningful Host-header-based virtual hosting.
- A complete authentication and session management system.
- Comprehensive parameter validation.
- General-purpose POST and JSON body processing.
- Arbitrary nested API resources.
- A realistic physical file hierarchy.
- A complete authorization model.

Consequently, some exercises demonstrate HTTP request construction, candidate discovery, and response analysis rather than full application functionality.

A successful HTTP response does not independently prove that a resource exists, that authentication succeeded, or that a vulnerability is present.

---

## 21. Related Labs

| Lab | Topic |
|---|---|
| 28 | Web Application Assessment |
| 29 | API Endpoint Discovery |
| 30 | Authentication and Session Assessment |
| 31 | Virtual Host Assessment |
| 32 | Hidden Content Discovery |
| 33 | Advanced Parameter Assessment |
| 34 | Multi-Stage Web Enumeration |
| 35 | Complete Web Assessment |

---

## 22. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP API Security Project](https://owasp.org/www-project-api-security/)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 35 — Complete Web Assessment<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>