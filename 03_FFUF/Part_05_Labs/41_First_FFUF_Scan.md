# 41 - First FFUF Scan

> **FFUF Master Academy — Part 05: Practical Labs**

## 1. Introduction

In the previous lesson, you prepared the FFUF lab environment and configured a local web application.

Now it is time to perform your first complete fuzzing operation.

This lesson introduces the fundamental scanning workflow:

- Understanding the target URL.
- Selecting a wordlist.
- Using the `FUZZ` keyword.
- Executing a basic scan.
- Reading terminal output.
- Interpreting HTTP responses.
- Saving scan results.
- Reviewing discovered resources.

The objective is to understand every part of a basic FFUF scan before moving on to more advanced techniques.

All exercises use the local lab application:

```text
http://127.0.0.1:8000
```

## 2. Lab Preparation

Before starting, make sure the local application from Lesson 40 is running.

Start the server:

```bash
python targets/lab_server.py
```

Open a second terminal and navigate to the academy directory:

```bash
cd ffuf-master-academy
```

Verify that the application is reachable:

```bash
curl -i http://127.0.0.1:8000/
```

Expected response:

```http
HTTP/1.0 200 OK
Content-Type: text/html

<h1>FFUF Academy Lab</h1>
```

Verify that FFUF is available:

```bash
ffuf -V
```

Check that the directory wordlist exists:

```bash
cat wordlists/directories.txt
```

The environment is ready when the server responds and FFUF can access the wordlist.

## 3. Understanding the First FFUF Command

A basic FFUF command has three essential components:

1. The target URL.
2. The `FUZZ` keyword.
3. The input wordlist.

Example:

```bash
ffuf -u http://127.0.0.1:8000/FUZZ -w wordlists/directories.txt
```

Let's examine each component.

### 3.1 The `ffuf` Command

```bash
ffuf
```

Starts the FFUF application.

### 3.2 The `-u` Option

```bash
-u http://127.0.0.1:8000/FUZZ
```

Specifies the target URL.

The URL contains the `FUZZ` keyword, which identifies where FFUF should insert each candidate value.

### 3.3 The `-w` Option

```bash
-w wordlists/directories.txt
```

Specifies the wordlist.

FFUF reads candidate values from this file and uses them to generate requests.

### 3.4 The Complete Command

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt
```

The backslashes allow the command to span multiple lines in Unix-like shells.

You can also execute it as a single line:

```bash
ffuf -u http://127.0.0.1:8000/FUZZ -w wordlists/directories.txt
```

## 4. Understanding the FUZZ Replacement Process

The `FUZZ` keyword is a placeholder.

FFUF replaces it with each value from the wordlist.

Consider this wordlist:

```text
admin
dashboard
api
login
uploads
```

The target URL is:

```text
http://127.0.0.1:8000/FUZZ
```

FFUF generates requests conceptually equivalent to:

```text
http://127.0.0.1:8000/admin
http://127.0.0.1:8000/dashboard
http://127.0.0.1:8000/api
http://127.0.0.1:8000/login
http://127.0.0.1:8000/uploads
```

Each candidate value is tested against the target.

### 4.1 Request Generation

```text
Wordlist
   |
   v
+-------------+
| admin       |
| dashboard   |
| api         |
| login       |
| uploads     |
+-------------+
   |
   v
FUZZ Replacement
   |
   v
HTTP Requests
   |
   v
Target Application
   |
   v
HTTP Responses
   |
   v
FFUF Results
```

This is the fundamental mechanism behind wordlist-based fuzzing.

## 5. Execute Your First Scan

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt
```

Observe the terminal output.

FFUF displays information about the current operation, including:

- Target URL.
- Wordlist.
- HTTP method.
- Thread count.
- Matcher configuration.
- Progress.
- Response results.

### 5.1 Expected Discoveries

The sample lab application contains these paths:

```text
/admin
/dashboard
/api
/login
/robots.txt
```

Your directory wordlist contains several of them.

You should see successful responses for paths that exist in the sample application.

However, the `uploads` directory and other candidate paths may return 404 responses and therefore may not appear in the default result output.

This is expected behavior.

## 6. Understanding FFUF Terminal Output

A result line generally contains information similar to:

```text
admin   [Status: 200, Size: 25, Words: 4, Lines: 1, Duration: 2ms]
```

The exact values depend on the response body and execution environment.

### 6.1 Output Fields

| Field | Meaning |
|---|---|
| Input | Candidate value from the wordlist |
| Status | HTTP response status code |
| Size | Response body size |
| Words | Number of words in the response |
| Lines | Number of lines in the response |
| Duration | Time taken for the request |

### 6.2 Input

Example:

```text
admin
```

This is the candidate value that FFUF inserted into the `FUZZ` position.

### 6.3 Status

Example:

```text
Status: 200
```

The application returned HTTP 200.

This usually indicates a successful HTTP response, but it does not automatically establish that the discovered resource is meaningful.

### 6.4 Size

Example:

```text
Size: 25
```

This represents the response body size reported by FFUF.

Response size can help distinguish different application behaviors.

### 6.5 Words and Lines

These fields provide additional response characteristics.

They can be useful when several paths return similar HTTP status codes.

### 6.6 Duration

Example:

```text
Duration: 2ms
```

This indicates how long the request took according to FFUF's measurement.

Network conditions, server load, and application processing can affect this value.

## 7. Understanding HTTP Status Codes

FFUF displays HTTP status codes to help interpret responses.

Some common codes:

| Status | Meaning | Possible interpretation |
|---|---|---|
| 200 | OK | Resource returned successfully |
| 201 | Created | Resource created |
| 204 | No Content | Successful response without a response body |
| 301 | Moved Permanently | Permanent redirect |
| 302 | Found | Temporary redirect |
| 400 | Bad Request | Request was rejected |
| 401 | Unauthorized | Authentication required |
| 403 | Forbidden | Access denied |
| 404 | Not Found | Resource not found |
| 405 | Method Not Allowed | HTTP method not supported |
| 429 | Too Many Requests | Rate limit encountered |
| 500 | Internal Server Error | Server-side failure |

### 7.1 Important Distinction

A status code is only one part of the response.

For example:

- A 200 response may contain an application error page.
- A 403 response may indicate a real resource with restricted access.
- A 404 response may be generated by a custom application handler.
- A 302 response may redirect to an authentication page.

Always inspect interesting responses manually.

## 8. Understanding the Baseline Response

A baseline response is the response produced by a known test input.

For this lab, request a path that does not exist:

```bash
curl -i http://127.0.0.1:8000/not-a-real-resource
```

Expected status:

```text
404 Not Found
```

This gives you a reference point for later comparisons.

### 8.1 Why Baselines Matter

Some applications return the same status code for:

- Existing resources.
- Nonexistent resources.
- Application-level errors.
- Authentication failures.

Comparing response characteristics helps identify meaningful differences.

### 8.2 Compare Two Responses

Existing resource:

```bash
curl -i http://127.0.0.1:8000/admin
```

Nonexistent resource:

```bash
curl -i http://127.0.0.1:8000/not-a-real-resource
```

Compare:

- Status code.
- Response body.
- Response size.
- Headers.
- Redirect behavior.

This is the foundation for later matcher and filter exercises.

## 9. Controlling Result Output

By default, FFUF applies its configured matcher behavior.

You can explicitly select status codes using `-mc`.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -mc 200
```

This selects responses with HTTP status 200.

You can select several status codes:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -mc 200,301,302,403
```

This is useful when the testing objective includes redirects or restricted resources.

### 9.1 Filter a Known Response

You can exclude responses with a particular status code using `-fc`.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -fc 404
```

This excludes 404 responses.

The detailed behavior of matchers and filters is covered in the earlier lessons on matcher and filter logic.

## 10. Saving Your First Results

A useful scan should preserve its output.

FFUF supports several output formats.

For this exercise, use JSON.

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -o results/first-scan.json \
  -of json
```

### 10.1 Understanding the Output Options

| Option | Purpose |
|---|---|
| `-o` | Specifies the output file |
| `-of` | Specifies the output format |

### 10.2 Inspect the JSON File

Use:

```bash
cat results/first-scan.json
```

Or format the JSON:

```bash
python -m json.tool results/first-scan.json
```

The JSON output contains structured information about the scan and its results.

### 10.3 Why JSON?

JSON is useful because it can be:

- Processed with Python.
- Imported into other tools.
- Compared with previous scans.
- Used for reporting.
- Stored for future analysis.

## 11. Comparing Different Wordlists

The input wordlist has a direct effect on what FFUF can discover.

A small wordlist is useful for learning, but it may miss resources that are not represented in its entries.

### 11.1 Directory Wordlist

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt
```

### 11.2 File Wordlist

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/files.txt
```

### 11.3 Compare the Results

Ask yourself:

- Which resources appeared in both scans?
- Which resources appeared only in one scan?
- Did the wordlists contain the same candidate values?
- How did the selected inputs affect the results?

A scan cannot discover a candidate path that its input source never tests.

## 12. Performance Settings

Even a simple scan can use execution controls.

### 12.1 Thread Count

Use `-t` to control the number of concurrent threads.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -t 10
```

### 12.2 Request Rate

Use `-rate` to limit requests per second.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -rate 5
```

For this local lab, a small wordlist and conservative settings are sufficient.

Avoid increasing concurrency without a specific reason.

## 13. Practical Exercises

Complete the following exercises using the local lab server.

### Exercise 1 — Basic Directory Discovery

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt
```

Record:

- Number of candidates in the wordlist.
- Number of displayed results.
- Discovered paths.
- Status codes.

### Exercise 2 — File Discovery

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/files.txt \
  -e .txt,.html
```

Record which files are discovered.

### Exercise 3 — API Discovery

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/FUZZ \
  -w wordlists/api-endpoints.txt
```

Identify the endpoints that return useful responses.

### Exercise 4 — Status Code Selection

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -mc 200
```

Compare the results with your first scan.

### Exercise 5 — Save Results

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -o results/exercise-5.json \
  -of json
```

Open the generated file and identify its structure.

### Exercise 6 — Manual Validation

Choose one discovered path and inspect it using curl.

Example:

```bash
curl -i http://127.0.0.1:8000/admin
```

Then compare it with a nonexistent path.

Explain why the two responses are different.

## 14. Lab Report

Create:

```text
reports/first-scan-report.md
```

Use the following structure:

```markdown
# First FFUF Scan Report

## 1. Environment
- FFUF version:
- Operating system:
- Target:

## 2. Scan Configuration
- URL:
- Wordlist:
- HTTP method:
- Matcher configuration:

## 3. Results
- Candidates tested:
- Results displayed:
- Interesting paths:

## 4. Response Analysis
- Status codes:
- Response sizes:
- Baseline response:
- Notable differences:

## 5. Validation
- Manually inspected paths:
- Confirmed resources:
- Uncertain results:

## 6. Conclusion
- What was discovered?
- What did the scan miss?
- What would you test next?
```

The report should distinguish confirmed resources from unverified candidates.

## 15. Common Beginner Mistakes

### Mistake 1 — Forgetting the FUZZ Keyword

Incorrect:

```bash
ffuf -u http://127.0.0.1:8000/admin -w wordlists/directories.txt
```

Correct:

```bash
ffuf -u http://127.0.0.1:8000/FUZZ -w wordlists/directories.txt
```

### Mistake 2 — Using the Wrong Wordlist Path

Check that the file exists:

```bash
ls wordlists/
```

### Mistake 3 — Assuming Every Result Is a Valid Resource

A matching response is not proof of a meaningful endpoint.

Inspect interesting results manually.

### Mistake 4 — Ignoring Baseline Responses

Without a baseline, it can be difficult to distinguish genuine application behavior from generic responses.

### Mistake 5 — Confusing Status Codes With Vulnerabilities

A 200, 403, or 500 response does not automatically indicate a security vulnerability.

Further investigation is required.

### Mistake 6 — Not Saving Results

Preserve useful scan output so that you can compare and analyze it later.

## 16. Knowledge Check

Answer these questions before moving to the next lesson.

1. What are the three essential components of a basic FFUF command?
2. What does the `-u` option specify?
3. What does the `-w` option specify?
4. What is the purpose of the `FUZZ` keyword?
5. What happens when FFUF reads a candidate from a wordlist?
6. What information does the Status field represent?
7. What is the difference between response size and word count?
8. Why is a baseline response important?
9. What does the `-mc` option control?
10. What does the `-fc` option do?
11. Why should interesting results be manually validated?
12. Why is JSON useful for preserving scan results?

## 17. Key Takeaways

- A basic FFUF scan requires a target URL, a `FUZZ` keyword, and an input wordlist.
- FFUF replaces `FUZZ` with candidate values.
- Each candidate generates a separate HTTP request.
- Terminal output contains useful response information.
- HTTP status codes must be interpreted in context.
- Baseline responses help distinguish meaningful results.
- Matchers and filters control result selection.
- JSON output preserves structured scan information.
- Wordlist selection determines which candidate values are tested.
- Manual validation is essential before drawing conclusions.

## 18. Next Lesson

**42 - Basic Directory Fuzzing**

In the next lesson, you will focus specifically on directory discovery.

You will learn how to:

- Build directory-focused wordlists.
- Perform targeted directory fuzzing.
- Interpret different HTTP responses.
- Compare baseline and discovered paths.
- Identify interesting directories.
- Improve result analysis.

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>