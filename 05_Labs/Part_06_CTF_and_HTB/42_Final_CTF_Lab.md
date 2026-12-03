# Lab 42 — Final CTF Lab

## 1. Lab Overview

This is the final practical lab of Part 06 — CTF and HTB.

Throughout this part of the academy, you have practiced web enumeration in challenge-oriented environments. You have explored directories, files, virtual hosts, API endpoints, parameters, and complete workflows for platforms such as TryHackMe and Hack The Box.

This final lab combines those techniques into a single structured assessment.

You will work through a simulated CTF web enumeration scenario. Your objective is to investigate an authorized target, identify relevant web resources, follow evidence-based hypotheses, verify discoveries, and produce a professional enumeration report.

The goal is not to execute every FFUF technique regardless of context.

The goal is to choose the right technique at the right time, understand the responses, and explain why a finding matters.

### Learning Objectives

By completing this lab, you should be able to:

- Establish the scope of a CTF assessment.
- Perform initial web reconnaissance.
- Establish reliable response baselines.
- Select appropriate wordlists.
- Discover directories and files.
- Investigate hidden content.
- Perform virtual host discovery when relevant.
- Discover API endpoints.
- Investigate GET and POST parameters.
- Apply advanced matching and filtering.
- Use FFUF output for evidence collection.
- Verify findings manually.
- Distinguish confirmed findings from false positives.
- Build an evidence-based assessment report.
- Explain the limitations of automated enumeration.

**Target:** An authorized CTF environment or the academy's local training server.

**Authorization:** Only assess targets explicitly assigned to you or environments where you have permission to perform security testing.

---

## 2. Final Challenge Scenario

### Scenario: The Forgotten Application

You have been assigned a fictional CTF web application.

The application is accessible through an HTTP service. The initial page provides limited information, and the application's internal structure is unknown.

Your task is to conduct a systematic web enumeration assessment.

You are expected to discover relevant resources and document the application's observable behavior.

### Challenge Information

| Property | Value |
|---|---|
| Challenge | The Forgotten Application |
| Target | Assigned CTF target |
| Protocol | HTTP or HTTPS, as identified |
| Main Objective | Complete web enumeration |
| Tool | FFUF |
| Supporting Tools | curl, browser, Python |
| Evidence Format | JSON and Markdown |

For local practice, use:

```bash
TARGET="http://127.0.0.1:8000"
```

For an actual CTF, replace this value with the assigned target.

### Challenge Rules

1. Stay within the assigned target scope.
2. Establish a baseline before interpreting scan results.
3. Select wordlists based on observed evidence.
4. Keep scan rates controlled.
5. Verify interesting results manually.
6. Do not treat HTTP status codes as proof of vulnerabilities.
7. Do not perform destructive operations.
8. Preserve raw scan output.
9. Record inconclusive results honestly.
10. Explain the reasoning behind important decisions.

---

## 3. Assessment Workspace

Create a dedicated workspace:

```bash
mkdir -p results/lab42/{reconnaissance,directories,files,vhosts,api,parameters,verification,report}
```

Set the target:

```bash
TARGET="http://127.0.0.1:8000"
```

Create the following structure:

```text
results/lab42/
├── reconnaissance/
├── directories/
├── files/
├── vhosts/
├── api/
├── parameters/
├── verification/
└── report/
```

### Initial Notes

Create:

```text
results/lab42/reconnaissance/initial-notes.md
```

Use this template:

```markdown
# Lab 42 — Initial Reconnaissance

## Target

## Protocol

## Port

## Initial HTTP Status

## Server Headers

## Content Type

## Redirect Behavior

## Application Observations

## Initial Hypotheses

## Next Actions
```

Do not fill in observations before actually performing the corresponding requests.

---

## 4. Phase 1 — Initial Reconnaissance

Start by inspecting the root page.

```bash
curl -i "$TARGET/"
```

Inspect the response headers:

```bash
curl -I "$TARGET/"
```

Review the application in a browser.

### Investigation Points

Record:

- Page title.
- Visible application functionality.
- Navigation links.
- Login or search forms.
- Referenced JavaScript files.
- Referenced CSS files.
- Cookies.
- Redirects.
- Interesting response headers.
- Application-specific paths.

Inspect `robots.txt` if appropriate:

```bash
curl -i "$TARGET/robots.txt"
```

Check whether a sitemap is available:

```bash
curl -i "$TARGET/sitemap.xml"
```

These requests may reveal paths that should influence later enumeration.

### Phase 1 Deliverable

Save:

```text
results/lab42/reconnaissance/initial-notes.md
```

Include only observations supported by actual responses.

---

## 5. Phase 2 — Baseline Calibration

Before starting directory discovery, establish the application's behavior for an unknown path.

Request a path that is unlikely to exist:

```bash
curl -i "$TARGET/this-path-should-not-exist"
```

Compare it with the homepage:

```bash
curl -i "$TARGET/"
```

Record:

| Property | Homepage | Unknown Path |
|---|---|---|
| Status code | | |
| Response size | | |
| Content type | | |
| Redirect | | |
| Response body | | |

### Important Questions

- Does the application return HTTP 404 for unknown paths?
- Does it return HTTP 200 with a generic page?
- Does it redirect unknown paths?
- Does it return a consistent error page?
- Does the response size change between requests?

### Phase 2 Deliverable

Save:

```text
results/lab42/reconnaissance/baseline.md
```

This baseline will be used to interpret later FFUF results.

---

## 6. Phase 3 — Directory Discovery

Begin with a suitable directory wordlist.

```bash
ffuf \
  -w wordlists/directories.txt \
  -u "$TARGET/FUZZ" \
  -mc all \
  -o results/lab42/directories/directories.json \
  -of json
```

### Analyze the Results

Look for:

- Different status codes.
- Response sizes that differ from the baseline.
- Redirects.
- Application-specific responses.
- Authentication-related behavior.

Do not automatically classify every result as a valid directory.

### Manual Verification

For each interesting candidate:

```bash
curl -i "$TARGET/CANDIDATE"
```

Replace `CANDIDATE` with the actual path returned by FFUF.

Record the result and explain why it is interesting.

### Phase 3 Deliverable

Save:

```text
results/lab42/directories/findings.md
```

Use:

```markdown
# Directory Discovery

## Wordlist Used

## FFUF Command

## Interesting Candidates

## Manual Verification

## False Positives

## Conclusion
```

---

## 7. Phase 4 — File and Extension Discovery

Investigate common files and application-specific resources.

### File Enumeration

```bash
ffuf \
  -w wordlists/files.txt \
  -u "$TARGET/FUZZ" \
  -mc all \
  -o results/lab42/files/files.json \
  -of json
```

### Extension Enumeration

```bash
ffuf \
  -w wordlists/files.txt \
  -u "$TARGET/FUZZ" \
  -e .txt,.html,.php,.json \
  -mc all \
  -o results/lab42/files/extensions.json \
  -of json
```

### Investigation Points

Check whether any candidates reveal:

- Documentation.
- Application metadata.
- Backup-related resources.
- Configuration-related resources.
- Public API descriptions.
- Application-specific files.

Only record resources that you can verify.

Do not assume that a filename candidate represents an exposed physical file.

### Phase 4 Deliverable

Save:

```text
results/lab42/files/findings.md
```

Document the filename candidates, extension strategy, response characteristics, and manual verification.

---

## 8. Phase 5 — Evidence-Driven Enumeration

At this point, stop and review your observations.

Do not automatically run every remaining scan.

Use the evidence to decide which enumeration branch is relevant.

### Decision Table

| Observation | Possible Next Action |
|---|---|
| Application references an API | API endpoint discovery |
| Application uses a hostname pattern | Virtual host discovery |
| A search form is visible | GET parameter discovery |
| A form submits data | POST parameter discovery |
| A directory appears meaningful | Targeted directory enumeration |
| A generic response causes noise | Baseline comparison and filtering |
| A resource exposes documentation | Review documented paths |

### Hypothesis Template

Create:

```text
results/lab42/reconnaissance/hypotheses.md
```

```markdown
# Enumeration Hypotheses

## Hypothesis 1

### Observation

### Hypothesis

### Technique Selected

### Expected Evidence

### Actual Result

### Conclusion

## Hypothesis 2

### Observation

### Hypothesis

### Technique Selected

### Expected Evidence

### Actual Result

### Conclusion
```

A hypothesis is not a finding.

It becomes a finding only when supported by reproducible evidence.

---

## 9. Phase 6 — Virtual Host Discovery

Perform this phase only when the application or challenge provides a reasonable hostname hypothesis.

Example:

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -H "Host: FUZZ.example.htb" \
  -u http://10.10.10.10/ \
  -mc all \
  -o results/lab42/vhosts/vhosts.json \
  -of json
```

Replace the hostname suffix and target address with values appropriate to the assigned challenge.

### Establish a Baseline

```bash
curl -i \
  -H "Host: nonexistent.example.htb" \
  http://10.10.10.10/
```

### Verify Candidates

```bash
curl -i \
  -H "Host: candidate.example.htb" \
  http://10.10.10.10/
```

Compare:

- Response status.
- Response size.
- Application content.
- Redirects.
- Headers.
- Cookies.

### Phase 6 Deliverable

Save:

```text
results/lab42/vhosts/findings.md
```

If virtual host discovery is not relevant to the challenge, document why it was not performed.

---

## 10. Phase 7 — API Endpoint Discovery

Perform this phase if the application exposes evidence of API functionality.

Possible clues include:

- JavaScript references.
- Browser Network requests.
- API documentation.
- JSON responses.
- API-related application routes.

Example:

```bash
ffuf \
  -w wordlists/api-endpoints-expanded.txt \
  -u "$TARGET/api/FUZZ" \
  -mc all \
  -o results/lab42/api/endpoints.json \
  -of json
```

### Investigate Interesting Endpoints

```bash
curl -i "$TARGET/api/status"
```

If a candidate returns JSON:

```bash
curl -s "$TARGET/api/status" | python3 -m json.tool
```

Investigate:

- JSON structure.
- Resource names.
- Response headers.
- Authentication behavior.
- Error messages.
- Nested resource patterns.

### Phase 7 Deliverable

Save:

```text
results/lab42/api/findings.md
```

Include the API prefix, endpoint candidates, response characteristics, and manual verification.

---

## 11. Phase 8 — Parameter Discovery

If the application contains a search form or another parameterized feature, investigate its inputs.

### GET Parameter Discovery

Example:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u "$TARGET/search?FUZZ=test" \
  -mc all \
  -o results/lab42/parameters/get-parameters.json \
  -of json
```

### Parameter Value Testing

If a parameter is identified:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u "$TARGET/search?query=FUZZ" \
  -mc all \
  -o results/lab42/parameters/query-values.json \
  -of json
```

### POST Parameter Discovery

If the application exposes a compatible form endpoint:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -X POST \
  -d "FUZZ=test" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -u "$TARGET/login" \
  -mc all \
  -o results/lab42/parameters/post-parameters.json \
  -of json
```

Use the actual request format observed in the application.

### Phase 8 Deliverable

Save:

```text
results/lab42/parameters/findings.md
```

Document:

- Parameter names tested.
- Values tested.
- Response differences.
- Validation behavior.
- Manual verification.
- Limitations.

A response difference does not automatically indicate a security vulnerability.

---

## 12. Phase 9 — Advanced Filtering and Calibration

Review the baseline and existing results.

If generic responses are producing noise, use automatic calibration:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u "$TARGET/FUZZ" \
  -mc all \
  -ac \
  -o results/lab42/directories/calibrated.json \
  -of json
```

If you have identified a stable generic response size:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u "$TARGET/FUZZ" \
  -mc all \
  -fs 1234 \
  -o results/lab42/directories/filtered.json \
  -of json
```

Replace `1234` with the actual measured size.

### Filtering Review

Ask:

1. What response behavior is being filtered?
2. Was the baseline measured correctly?
3. Could a legitimate resource share the same response size?
4. Did calibration remove meaningful candidates?
5. Are the remaining results genuinely different?

Filtering should improve interpretation, not hide evidence indiscriminately.

---

## 13. Phase 10 — Final Manual Verification

Review all candidate findings.

For each candidate:

1. Reproduce the request.
2. Inspect the HTTP response.
3. Compare with the baseline.
4. Inspect the content type.
5. Review redirects.
6. Check whether the behavior is consistent.
7. Record the evidence.
8. Assign a confidence level.

### Finding Classification

| Classification | Description |
|---|---|
| Confirmed | Manually reproduced and supported by evidence |
| Candidate | Interesting response requiring further investigation |
| False Positive | Generic or misleading response |
| Inconclusive | Evidence is insufficient |

### Verification Template

Create:

```text
results/lab42/verification/final-verification.md
```

```markdown
# Final Verification

## Candidate 1

- URL:
- Discovery Technique:
- FFUF Result:
- Manual Request:
- Response Status:
- Content Type:
- Response Characteristics:
- Baseline Comparison:
- Classification:
- Evidence:

## Candidate 2

- URL:
- Discovery Technique:
- FFUF Result:
- Manual Request:
- Response Status:
- Content Type:
- Response Characteristics:
- Baseline Comparison:
- Classification:
- Evidence:

## False Positives

## Inconclusive Findings

## Final Assessment
```

Do not invent results to complete the template.

---

## 14. Phase 11 — Final CTF Assessment Report

Create:

```text
results/lab42/report/final-report.md
```

Use the following structure:

```markdown
# Final CTF Web Enumeration Report

## 1. Assessment Overview

- Challenge:
- Target:
- Scope:
- Assessment Date:

## 2. Methodology

Describe the enumeration workflow.

## 3. Initial Reconnaissance

Summarize the web application and initial observations.

## 4. Response Baseline

Describe known and unknown path behavior.

## 5. Directory Discovery

Document discovered directories and verification.

## 6. File Discovery

Document file and extension enumeration.

## 7. Virtual Host Discovery

Document the hostname hypothesis and results, if applicable.

## 8. API Enumeration

Document API prefixes, endpoints, and response analysis, if applicable.

## 9. Parameter Discovery

Document GET and POST parameter findings, if applicable.

## 10. Filtering and Calibration

Explain the filtering strategy.

## 11. Verified Findings

List only manually verified findings.

## 12. False Positives

Document misleading or generic responses.

## 13. Limitations

Explain what could not be established.

## 14. Conclusion

Summarize the assessment and its results.
```

### Reporting Principles

- Separate observations from conclusions.
- Include reproducible commands.
- Preserve relevant response evidence.
- Explain why a technique was selected.
- Identify false positives.
- Do not claim that a vulnerability exists without evidence.
- Do not claim machine compromise based on web enumeration alone.

A good report should allow another learner to understand and reproduce your findings.

---

## 15. Final Practical Challenge

Complete the following tasks against an authorized CTF target.

### Challenge A — Reconnaissance

- [ ] Identify the target and scope.
- [ ] Inspect the homepage.
- [ ] Identify relevant web services.
- [ ] Establish a baseline.
- [ ] Record initial hypotheses.

### Challenge B — Content Discovery

- [ ] Select an appropriate directory wordlist.
- [ ] Enumerate directories.
- [ ] Investigate file candidates.
- [ ] Test relevant extensions.
- [ ] Verify interesting resources.

### Challenge C — Specialized Enumeration

- [ ] Decide whether virtual host discovery is relevant.
- [ ] Decide whether API enumeration is relevant.
- [ ] Decide whether parameter discovery is relevant.
- [ ] Explain why each selected technique is appropriate.
- [ ] Document techniques that were not relevant.

### Challenge D — Response Analysis

- [ ] Compare responses with the baseline.
- [ ] Identify generic application responses.
- [ ] Apply filtering when justified.
- [ ] Review authentication-related responses.
- [ ] Verify candidates manually.

### Challenge E — Final Reporting

- [ ] Preserve raw JSON results.
- [ ] Record important requests.
- [ ] Classify findings.
- [ ] Document false positives.
- [ ] Explain limitations.
- [ ] Complete the final assessment report.

---

## 16. Knowledge Check

Answer these questions without looking at previous labs.

1. Why should an HTB assessment begin with scope identification?
2. What information should be collected during initial reconnaissance?
3. Why is a response baseline necessary?
4. How can a generic application response affect FFUF results?
5. How do you choose an appropriate wordlist?
6. When is targeted directory enumeration useful?
7. What is the purpose of extension discovery?
8. What evidence might justify virtual host enumeration?
9. How does virtual host discovery differ from ordinary directory discovery?
10. What clues might indicate that an application exposes an API?
11. Why should API responses be inspected manually?
12. What is the difference between GET and POST parameter discovery?
13. Why is a response difference not automatically a vulnerability?
14. When should automatic calibration be used?
15. Why can aggressive filtering hide meaningful findings?
16. What is the difference between a candidate and a confirmed finding?
17. Why should every important FFUF result be manually verified?
18. What information should be preserved in a final assessment report?
19. Why should false positives be documented?
20. Why does successful web enumeration not automatically mean that a machine has been compromised?

---

## 17. Final Completion Checklist

### Methodology

- [ ] Understood the assigned scope.
- [ ] Prepared the assessment workspace.
- [ ] Performed initial reconnaissance.
- [ ] Established response baselines.
- [ ] Created evidence-based hypotheses.

### FFUF Techniques

- [ ] Directory discovery.
- [ ] File discovery.
- [ ] Extension discovery.
- [ ] Virtual host discovery, when relevant.
- [ ] API endpoint discovery, when relevant.
- [ ] GET parameter discovery, when relevant.
- [ ] POST parameter discovery, when relevant.
- [ ] Response filtering.
- [ ] Automatic calibration.

### Verification

- [ ] Reproduced interesting requests.
- [ ] Compared responses with the baseline.
- [ ] Inspected response content.
- [ ] Classified findings.
- [ ] Identified false positives.
- [ ] Recorded inconclusive results.

### Reporting

- [ ] Preserved raw JSON output.
- [ ] Documented important commands.
- [ ] Recorded verified findings.
- [ ] Explained the methodology.
- [ ] Documented limitations.
- [ ] Completed the final report.

---

## 18. Local Environment Limitations

The academy's local training server is available at:

```text
http://127.0.0.1:8000
```

Its predefined routes include:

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

The local server is designed for practicing FFUF requests and basic response analysis.

It does not simulate a complete HTB machine.

In particular, it does not provide:

- A realistic multi-service target.
- Independently configured web applications on multiple ports.
- Meaningful virtual host routing.
- Arbitrary physical file discovery.
- A complete production API.
- General-purpose nested resource routing.
- A full authentication and authorization system.
- A complete CTF flag or machine completion process.

Some techniques in this lab must therefore be practiced against an authorized external CTF environment to experience their full behavior.

Do not interpret a local demonstration as proof that a real HTB target behaves the same way.

---

## 19. Part 06 Completion

You have reached the end of Part 06 — CTF and HTB.

The labs in this part covered:

| Lab | Topic |
|---|---|
| 36 | Basic Web Enumeration |
| 37 | Directory and File Discovery |
| 38 | Virtual Host Challenges |
| 39 | API Enumeration Challenges |
| 40 | TryHackMe FFUF Workflows |
| 41 | HTB Web Enumeration |
| 42 | Final CTF Lab |

### Skills Practiced

- CTF-oriented web reconnaissance.
- Directory and file discovery.
- Virtual host enumeration.
- API endpoint discovery.
- Parameter discovery.
- Response analysis.
- False positive reduction.
- Manual verification.
- Evidence collection.
- Structured reporting.

### Final Principle

FFUF does not replace analytical thinking.

It helps automate requests, but the quality of an assessment depends on your ability to interpret responses, form useful hypotheses, select appropriate techniques, and verify what you discover.

The objective is not to generate the largest number of results.

The objective is to produce reliable findings.

---

## 20. Official Resources

- [Hack The Box](https://www.hackthebox.com/)
- [HTB Academy](https://academy.hackthebox.com/)
- [TryHackMe](https://tryhackme.com/)
- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 42 — Final CTF Lab<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>