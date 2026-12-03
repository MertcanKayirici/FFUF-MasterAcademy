# 42 - Basic Directory Fuzzing

> **FFUF Master Academy — Part 05: Practical Labs**

## 1. Introduction

Directory fuzzing is one of the most common applications of FFUF.

Web applications often contain directories that are not directly linked from their main pages. These directories may contain:

- Administrative interfaces.
- Application dashboards.
- API resources.
- Uploaded files.
- Documentation.
- Static assets.
- Development resources.

Directory fuzzing tests candidate paths against a web application and analyzes the responses.

In this lesson, you will learn how to perform structured directory discovery using FFUF.

The exercises use the local lab application:

```text
http://127.0.0.1:8000
```

All testing must remain within the authorized lab environment.

## 2. Understanding Directory Fuzzing

Directory fuzzing is the process of testing candidate directory names against a target URL.

Consider the following target:

```text
http://127.0.0.1:8000/FUZZ
```

And this wordlist:

```text
admin
dashboard
api
uploads
assets
reports
```

FFUF replaces `FUZZ` with each candidate.

Conceptually, it generates:

```text
http://127.0.0.1:8000/admin
http://127.0.0.1:8000/dashboard
http://127.0.0.1:8000/api
http://127.0.0.1:8000/uploads
http://127.0.0.1:8000/assets
http://127.0.0.1:8000/reports
```

The application responds to each request.

FFUF collects response information and displays results according to its matcher and filter configuration.

## 3. Preparing the Lab

Make sure the local server is running:

```bash
python targets/lab_server.py
```

Open another terminal and navigate to the academy directory.

Verify the target:

```bash
curl -i http://127.0.0.1:8000/
```

Verify the wordlist:

```bash
cat wordlists/directories.txt
```

The lab application should respond on port `8000`.

## 4. Creating a Directory-Focused Wordlist

A directory wordlist should contain candidate directory names.

For this exercise, create:

```text
wordlists/basic-directories.txt
```

Example contents:

```text
admin
dashboard
api
login
uploads
assets
backup
config
docs
reports
images
static
```

### 4.1 Wordlist Quality

A useful wordlist should be:

- Relevant to the target application.
- Free from unnecessary duplicate entries.
- Organized according to the testing objective.
- Small enough for controlled initial exercises.

A larger wordlist does not automatically produce better results.

The quality of candidate values matters.

## 5. Performing Your First Directory Scan

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/basic-directories.txt
```

FFUF will test every candidate against the local application.

### 5.1 Expected Results

The sample application includes:

```text
/admin
/dashboard
/api
/login
```

These paths should produce successful HTTP responses.

Other candidates may return 404.

The default result selection may hide responses that do not match the configured criteria.

### 5.2 Record the Results

Create a simple table:

| Candidate | HTTP status | Interpretation |
|---|---:|---|
| admin | 200 | Existing lab route |
| dashboard | 200 | Existing lab route |
| api | 404 | No matching route in the sample server |
| login | 200 | Existing lab route |
| uploads | 404 | No matching route |
| assets | 404 | No matching route |

The sample server defines `/api/status`, `/api/users`, and `/api/products`, but not a standalone `/api` route. This distinction is important when interpreting results.

## 6. Understanding Directory Responses

Not every response indicates the same application behavior.

### 6.1 HTTP 200

A successful response may indicate that a resource exists.

However, inspect the response body before treating it as a confirmed discovery.

### 6.2 HTTP 301 and 302

Redirect responses may indicate that the application redirects a path to another location.

Inspect the `Location` header.

Example:

```bash
curl -i http://127.0.0.1:8000/example
```

### 6.3 HTTP 401

An authentication challenge may indicate that a resource requires credentials.

### 6.4 HTTP 403

The server refuses access.

A 403 response can be interesting, but it does not prove that the path is a valid directory.

### 6.5 HTTP 404

The requested resource was not found according to the application's response.

### 6.6 HTTP 500

An internal server error may indicate an application-side problem.

Do not assume that it represents a discovered directory.

## 7. Comparing Baseline Responses

Before interpreting results, establish how the application responds to an unknown path.

Run:

```bash
curl -i http://127.0.0.1:8000/does-not-exist
```

Record:

- Status code.
- Response size.
- Response body.
- Response headers.

Then inspect an existing route:

```bash
curl -i http://127.0.0.1:8000/admin
```

Compare the responses.

### 7.1 Why Baselines Matter

Some applications return generic pages for unknown paths.

Others return HTTP 200 even when the requested resource does not exist.

Comparing baseline responses helps identify differences that deserve further investigation.

## 8. Selecting Status Codes with Matchers

You can explicitly select response status codes using `-mc`.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/basic-directories.txt \
  -mc 200
```

This selects responses with HTTP 200.

To include additional response codes:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/basic-directories.txt \
  -mc 200,301,302,401,403
```

Choose status codes according to the testing objective.

Do not automatically assume that every selected response represents an existing directory.

## 9. Filtering Unwanted Responses

Filters exclude responses from the result set.

For example, exclude HTTP 404:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/basic-directories.txt \
  -fc 404
```

You can also filter by response size.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/basic-directories.txt \
  -fs 0
```

This excludes responses with a body size of zero.

### 9.1 Matcher and Filter Differences

| Option | Purpose |
|---|---|
| `-mc` | Select status codes |
| `-fc` | Exclude status codes |
| `-ms` | Select response sizes |
| `-fs` | Exclude response sizes |
| `-mw` | Select word counts |
| `-fw` | Exclude word counts |
| `-ml` | Select line counts |
| `-fl` | Exclude line counts |

Use the smallest set of conditions that produces meaningful results.

## 10. Directory-Specific Testing

After discovering a directory, you can focus subsequent testing on that location.

For example, if `/admin` exists, test candidate paths beneath it:

```bash
ffuf \
  -u http://127.0.0.1:8000/admin/FUZZ \
  -w wordlists/files.txt
```

The sample application does not define nested administrative resources, so this exercise may return no matching results.

That is acceptable: the objective is to understand how the target URL changes.

### 10.1 Why Focused Testing Helps

Focused testing can:

- Reduce unnecessary requests.
- Use more relevant wordlists.
- Organize discoveries by application area.
- Make results easier to analyze.

## 11. Testing Trailing Slash Behavior

Some applications distinguish between:

```text
/admin
```

and:

```text
/admin/
```

You can compare both requests manually:

```bash
curl -i http://127.0.0.1:8000/admin
```

```bash
curl -i http://127.0.0.1:8000/admin/
```

The sample server does not explicitly implement redirect behavior for trailing slashes.

Use this exercise to observe how the application handles different paths.

Do not assume that every server treats trailing slashes identically.

## 12. Saving Directory Scan Results

Preserve your results in JSON format.

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/basic-directories.txt \
  -o results/basic-directory-scan.json \
  -of json
```

Inspect the output:

```bash
python -m json.tool results/basic-directory-scan.json
```

Record:

- Target URL.
- Wordlist.
- Candidate count.
- Selected responses.
- Interesting paths.
- Scan configuration.

## 13. Performance and Request Control

Directory fuzzing can produce a large number of requests.

For this lab, use conservative settings.

### 13.1 Thread Count

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/basic-directories.txt \
  -t 10
```

### 13.2 Request Rate

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/basic-directories.txt \
  -rate 5
```

### 13.3 Why Control Performance?

Controlled execution helps:

- Avoid unnecessary server load.
- Keep lab behavior predictable.
- Make timing comparisons easier.
- Reduce the chance of overwhelming an application.

## 14. Practical Lab Exercises

Complete each exercise and record your observations.

### Exercise 1 — Basic Directory Discovery

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/basic-directories.txt
```

Record the displayed results.

### Exercise 2 — Select HTTP 200 Responses

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/basic-directories.txt \
  -mc 200
```

Compare the results with Exercise 1.

### Exercise 3 — Exclude HTTP 404

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/basic-directories.txt \
  -fc 404
```

Explain how the output changes.

### Exercise 4 — Compare Baseline Responses

Inspect:

```bash
curl -i http://127.0.0.1:8000/admin
```

And:

```bash
curl -i http://127.0.0.1:8000/not-a-real-path
```

Document the differences.

### Exercise 5 — Test a Known Directory

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/admin/FUZZ \
  -w wordlists/files.txt
```

Explain why the result may be different from the root-level scan.

### Exercise 6 — Save Results

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/basic-directories.txt \
  -o results/directory-exercise.json \
  -of json
```

Inspect the JSON file.

### Exercise 7 — Validate a Discovery

Choose one interesting result and inspect it manually.

Record whether the response confirms the discovery.

## 15. Lab Report

Create:

```text
reports/basic-directory-fuzzing.md
```

Use this structure:

```markdown
# Basic Directory Fuzzing Report

## 1. Environment
- Target:
- FFUF version:
- Operating system:

## 2. Wordlist
- File:
- Number of candidates:
- Candidate examples:

## 3. Scan Configuration
- Target URL:
- Matcher:
- Filters:
- Threads:
- Request rate:

## 4. Results
- Responses displayed:
- Interesting paths:
- Status codes:

## 5. Baseline Comparison
- Existing resource response:
- Nonexistent resource response:
- Important differences:

## 6. Manual Validation
- Confirmed resources:
- Uncertain responses:

## 7. Conclusion
- What did the scan discover?
- What limitations did the wordlist have?
- What would you investigate next?
```

## 16. Common Mistakes

### Mistake 1 — Using an Unrelated Wordlist

A wordlist containing unrelated values may generate unnecessary requests without improving discovery.

Use candidate values appropriate to the application.

### Mistake 2 — Treating Every 200 Response as a Discovery

An HTTP 200 response may contain a generic error page.

Inspect the body and compare it with the baseline.

### Mistake 3 — Ignoring Redirects

Redirects may provide useful information.

Inspect the `Location` header before excluding them.

### Mistake 4 — Filtering Too Aggressively

Incorrect filters can hide potentially useful responses.

Understand the baseline before applying size or word-count filters.

### Mistake 5 — Ignoring Nested Paths

A discovered directory may require additional focused testing.

### Mistake 6 — Not Recording the Configuration

Without recording the wordlist and command, reproducing the scan becomes difficult.

## 17. Knowledge Check

1. What is directory fuzzing?
2. How does FFUF generate candidate directory requests?
3. Why is wordlist selection important?
4. What does HTTP 403 indicate?
5. Why should HTTP 200 responses be inspected manually?
6. What is a baseline response?
7. What does `-mc` do?
8. What does `-fc` do?
9. Why might a discovered directory require additional testing?
10. Why should scan results be saved?
11. What is the difference between `/admin` and `/admin/` testing?
12. Why is aggressive filtering potentially dangerous for result analysis?

## 18. Key Takeaways

- Directory fuzzing tests candidate paths against a web application.
- The `FUZZ` keyword identifies where candidate values are inserted.
- Wordlist quality directly affects discovery coverage.
- HTTP status codes provide useful but incomplete information.
- Baseline comparison helps identify meaningful response differences.
- Matchers select responses while filters exclude them.
- Discovered directories can guide focused follow-up tests.
- Trailing slash behavior depends on the application.
- JSON output helps preserve results.
- Manual validation is necessary before confirming discoveries.
- Controlled request rates and thread counts help keep testing predictable.

## 19. Next Lesson

**43 - File and Extension Discovery**

In the next lesson, you will investigate file discovery and extension fuzzing.

You will learn how to:

- Build file-focused wordlists.
- Test common file extensions.
- Use FFUF's `-e` option.
- Understand `%EXT%` placeholders.
- Compare extension-based responses.
- Save and validate discovered files.

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>