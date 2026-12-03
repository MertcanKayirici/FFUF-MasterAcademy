# Lab 06 — Directory Enumeration

## 1. Lab Overview

In this lab, you will learn how to perform structured directory enumeration using FFUF.

Directory enumeration is a fundamental web reconnaissance technique. It involves testing potential paths against a web application to identify accessible directories, application sections, and resources that may not be directly linked from the homepage.

In Part 01, you learned how to perform basic directory fuzzing. This lab builds on that knowledge by introducing a more systematic enumeration workflow.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand the directory enumeration workflow.
- Select appropriate directory wordlists.
- Perform targeted directory discovery.
- Interpret HTTP response codes and response characteristics.
- Identify potentially restricted directories.
- Verify discovered paths manually.
- Understand trailing slash behavior.
- Recognize false positives.
- Organize enumeration results for further investigation.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| Wordlist | `wordlists/directories.txt` |
| HTTP method | GET |
| Target type | Local training application |

**Authorization requirement:** Perform these exercises only against your own training environment or systems for which you have explicit permission.

---

## 2. Understanding Directory Enumeration

Directory enumeration is the process of discovering potential directories and application paths by sending HTTP requests with different path values.

Consider a web application with the following structure:

```text
/
├── admin/
├── dashboard/
├── api/
├── uploads/
├── assets/
├── reports/
└── documentation/
```

Not all these directories necessarily appear in the website's navigation.

A user might only see:

```text
/
├── Home
├── About
└── Contact
```

However, other paths may still be accessible through direct requests.

### Why Directory Enumeration Matters

Directory enumeration can help identify:

- Administrative application sections.
- API route prefixes.
- User dashboards.
- Upload locations.
- Documentation directories.
- Publicly accessible resources.
- Restricted application areas.
- Unexpected or forgotten application paths.

Finding a directory does not automatically indicate a vulnerability.

The purpose of enumeration is to identify resources that should be investigated further.

---

## 3. Directory Enumeration Workflow

A structured enumeration process is more useful than simply running a large wordlist against a target.

A typical workflow looks like this:

```text
Target Identification
        |
        v
Application Inspection
        |
        v
Wordlist Selection
        |
        v
Basic Directory Enumeration
        |
        v
Response Analysis
        |
        v
Manual Verification
        |
        v
Targeted Enumeration
        |
        v
Result Documentation
```

### Step 1 — Identify the Target

Determine the authorized application and its base URL.

For this laboratory:

```text
http://127.0.0.1:8000
```

### Step 2 — Select a Wordlist

Choose a wordlist containing directory names relevant to the target.

For this lab:

```text
wordlists/directories.txt
```

### Step 3 — Execute Enumeration

Use FFUF to test the potential directory names.

### Step 4 — Analyze Responses

Inspect:

- HTTP status codes.
- Response sizes.
- Word counts.
- Line counts.
- Redirect destinations.
- Response bodies.

### Step 5 — Verify Interesting Results

Use curl to inspect individual paths and compare their behavior with invalid paths.

### Step 6 — Document Findings

Record the discovered paths, response characteristics, and verification results.

---

## 4. Preparing the Environment

Start the local training server.

Navigate to the server directory:

```bash
cd ffuf-lab/server
```

Start the server:

**Linux:**

```bash
python3 server.py
```

**Windows:**

```powershell
python server.py
```

Open another terminal and verify that the server is responding:

```bash
curl -i http://127.0.0.1:8000/
```

Return to the lab workspace:

```bash
cd ffuf-lab
```

Inspect the directory wordlist:

```bash
cat wordlists/directories.txt
```

Windows PowerShell:

```powershell
Get-Content wordlists/directories.txt
```

Expected entries:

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
```

These entries will be used throughout the laboratory.

---

## 5. Basic Directory Enumeration

Start with a basic enumeration command:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

### Command Breakdown

| Option | Description |
|---|---|
| `-w` | Specifies the input wordlist. |
| `-u` | Defines the target URL. |
| `FUZZ` | Marks the location where each wordlist entry is inserted. |

FFUF generates requests such as:

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:8000
```

```http
GET /dashboard HTTP/1.1
Host: 127.0.0.1:8000
```

```http
GET /uploads HTTP/1.1
Host: 127.0.0.1:8000
```

Each response is evaluated according to the configured matchers and filters.

### Understanding the Results

Illustrative output:

```text
admin                   [Status: 200, Size: 1250, Words: 85, Lines: 40]
dashboard               [Status: 200, Size: 1840, Words: 120, Lines: 55]
api                     [Status: 200, Size: 420, Words: 32, Lines: 15]
```

The values are examples only. Actual results depend on the training server.

---

## 6. Understanding Directory Response Behavior

Different directories can produce different HTTP responses.

Understanding these responses helps you decide which paths deserve additional investigation.

### Common Response Codes

| Status | Meaning | Enumeration Consideration |
|---|---|---|
| `200` | OK | Inspect the returned content. |
| `301` | Moved Permanently | Investigate the redirect destination. |
| `302` | Found | Inspect the temporary redirect. |
| `401` | Unauthorized | The resource may require authentication. |
| `403` | Forbidden | Access was denied; investigate the response carefully. |
| `404` | Not Found | The server reports that the resource was not found. |
| `405` | Method Not Allowed | The requested HTTP method may not be supported. |
| `500` | Internal Server Error | The server encountered an error. |

### Why a 403 Response Can Be Interesting

Consider:

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:8000
```

The server responds:

```http
HTTP/1.1 403 Forbidden
```

This tells you that the request was refused.

Possible explanations include:

- An access-control rule.
- Authentication or authorization restrictions.
- Web server configuration.
- Application-level restrictions.
- A generic denial response.

A `403` response does not prove that a valid directory exists.

You must investigate the response and application behavior before drawing conclusions.

### Why a 404 Response Is Not Always Conclusive

Applications can implement custom error handling.

For example, an application might return a `404` status with a custom page, or a reverse proxy might produce its own response.

Therefore, response codes should be considered together with response content and other characteristics.

---

## 7. Investigating Trailing Slashes

Directories are commonly requested with a trailing slash.

For example:

```text
/admin
```

and:

```text
/admin/
```

These are different request paths.

A web server may redirect one to the other.

### Inspecting Both Paths

Run:

```bash
curl -i http://127.0.0.1:8000/admin
```

Then:

```bash
curl -i http://127.0.0.1:8000/admin/
```

Compare:

- Status codes.
- `Location` headers.
- Response bodies.
- Final destination.

### Example Redirect

An illustrative response might look like:

```http
HTTP/1.1 301 Moved Permanently
Location: /admin/
```

This indicates that the server is redirecting the request to the trailing-slash version.

### Why This Matters

Trailing slash behavior can help you understand how the web server handles directory-like paths.

It is also relevant to recursive enumeration, which will be covered in a later advanced lab.

**Important:** Not every application follows traditional directory URL conventions. Some applications use routing systems that handle both paths differently.

---

## 8. Targeted Directory Enumeration

A general wordlist is useful for initial discovery.

After identifying the application type or a specific area of interest, you can perform more targeted enumeration.

For example, consider these categories:

| Category | Example Directory Names |
|---|---|
| Administration | `admin`, `administrator`, `manage` |
| Application | `app`, `application`, `dashboard` |
| API | `api`, `v1`, `v2` |
| Uploads | `uploads`, `upload`, `media` |
| Documentation | `docs`, `documentation`, `help` |
| Configuration | `config`, `settings` |
| Reporting | `reports`, `reporting` |

### Creating a Targeted Wordlist

Create:

```text
wordlists/admin-directories.txt
```

Example contents:

```text
admin
administrator
manage
management
control
panel
dashboard
```

Run:

```bash
ffuf \
  -w wordlists/admin-directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

This approach allows you to focus on a particular category without repeatedly testing unrelated entries.

### When to Use Targeted Wordlists

Use them when:

- You have identified a likely application category.
- You want to investigate a particular section.
- Your initial scan produced a promising result.
- You want to reduce unnecessary requests.
- You need a more organized enumeration process.

A targeted wordlist does not guarantee better coverage. Its effectiveness depends on how well its entries match the target.

---

## 9. Enumerating Known Application Areas

After identifying a directory, you may want to investigate the paths associated with it.

For example, suppose your initial scan identifies:

```text
/api
```

You can test potential API paths using the existing endpoint wordlist:

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ
```

Expected wordlist entries:

```text
users
products
orders
status
health
settings
reports
```

The generated requests include:

```text
/api/users
/api/products
/api/orders
/api/status
/api/health
```

This is a more targeted form of enumeration.

### Important Distinction

There are two different operations here:

**Directory enumeration:**

```text
/FUZZ
```

**Enumeration under a known application prefix:**

```text
/api/FUZZ
```

The second technique assumes that you already know the application prefix.

This distinction becomes increasingly important when working with larger applications.

---

## 10. Analyzing False Positives

A false positive can make a nonexistent path appear valid.

This is especially important when an application returns similar responses for many different paths.

### Example: Generic Application Response

Imagine these requests:

```text
/admin
```

```text
/random-invalid-path
```

Both return:

```http
HTTP/1.1 200 OK
Content-Length: 1200
```

The matching status code and response size do not establish that both paths are valid.

The application may be returning the same fallback page.

### Establishing a Baseline

Before filtering results, request a path that should not exist:

```bash
curl -i http://127.0.0.1:8000/this-path-should-not-exist
```

Record its response characteristics.

Then compare those characteristics with interesting FFUF results.

### Useful Comparison Fields

| Field | What to Compare |
|---|---|
| Status | Is the HTTP response code different? |
| Size | Is the response length different? |
| Words | Does the response contain a different amount of text? |
| Lines | Is the body structurally different? |
| Headers | Are there different response headers? |
| Body | Does the content identify a real application resource? |
| Redirect | Does the path lead to another location? |

### Filtering a Known Response Size

If invalid paths consistently return 1200 bytes, you can test:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -fs 1200
```

Here:

- `-mc all` matches every response code.
- `-fs 1200` filters responses with a size of 1200 bytes.

The size is illustrative. Measure your actual baseline before using a filter.

---

## 11. Manual Verification with curl

FFUF is an enumeration tool, not a replacement for manual investigation.

Once you identify an interesting path, inspect it directly.

### Inspect Response Headers and Body

```bash
curl -i http://127.0.0.1:8000/admin
```

### Inspect Only Response Headers

```bash
curl -I http://127.0.0.1:8000/admin
```

Note that `-I` sends a HEAD request rather than a normal GET request. Some applications handle HEAD and GET differently.

### Follow Redirects

```bash
curl -i -L http://127.0.0.1:8000/admin
```

### Inspect a Known API Path

```bash
curl -i http://127.0.0.1:8000/api/status
```

### Verification Checklist

For every interesting result, ask:

1. Does the server return a meaningful response?
2. Is the response different from an invalid path?
3. Does the path redirect somewhere?
4. Is the resource publicly accessible?
5. Does the response contain useful application information?
6. Is the behavior expected for this application?

Do not classify a resource as vulnerable merely because it was discovered.

---

## 12. Organizing Enumeration Results

A structured record makes it easier to investigate findings later.

For example:

| Path | Status | Observation | Verification |
|---|---|---|---|
| `/admin` | Record actual value | Candidate administrative path | Inspect manually |
| `/dashboard` | Record actual value | Candidate application section | Inspect manually |
| `/api` | Record actual value | Potential API prefix | Test known endpoints |
| `/uploads` | Record actual value | Potential upload location | Inspect response |
| `/config` | Record actual value | Candidate configuration path | Verify access and content |

Replace the example observations with what you actually discover.

### Saving Results

Save your enumeration output:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results/directory-enumeration.json \
  -of json
```

Inspect the output:

**Linux:**

```bash
cat results/directory-enumeration.json
```

**Windows PowerShell:**

```powershell
Get-Content results/directory-enumeration.json
```

JSON output allows you to preserve scan results for later processing and reporting.

---

## 13. Common Mistakes

| Mistake | Why It Is a Problem | Recommended Action |
|---|---|---|
| Using only a generic wordlist | Relevant application-specific paths may be missed. | Create targeted wordlists. |
| Ignoring trailing slashes | Redirect behavior may be overlooked. | Compare both path forms. |
| Assuming 403 confirms a directory | Access denial does not establish resource existence. | Verify the response. |
| Treating 200 as proof of existence | Generic application responses may produce false positives. | Compare response bodies. |
| Filtering before understanding the baseline | Useful responses may be hidden. | Inspect invalid-path behavior first. |
| Ignoring response headers | Redirects and content types may be missed. | Inspect headers manually. |
| Running unnecessary large scans | Creates extra traffic without a clear objective. | Use focused wordlists. |
| Failing to document findings | Results become difficult to reproduce and investigate. | Save and record scan output. |
| Assuming the lab simulates a production server | Some application behaviors are not implemented. | Respect the documented lab limitations. |

---

## 14. Practical Exercises

Complete the following exercises using the local training server.

### Exercise 1 — Initial Directory Enumeration

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Tasks:

- Record the paths that produce responses.
- Record their status codes.
- Compare response sizes.
- Identify at least two paths for further investigation.

### Exercise 2 — Inspect Trailing Slash Behavior

Inspect:

```bash
curl -i http://127.0.0.1:8000/admin
```

Then:

```bash
curl -i http://127.0.0.1:8000/admin/
```

Tasks:

- Compare the status codes.
- Look for a `Location` header.
- Determine whether a redirect occurs.
- Explain how trailing slash behavior can help directory enumeration.

### Exercise 3 — Targeted Enumeration

Create:

```text
wordlists/admin-directories.txt
```

Add:

```text
admin
administrator
manage
management
control
panel
dashboard
```

Run:

```bash
ffuf \
  -w wordlists/admin-directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Tasks:

- Compare the targeted scan with the general scan.
- Explain why targeted wordlists can be useful.
- Record any differences in the responses.

### Exercise 4 — API Enumeration

Run:

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ
```

Tasks:

- Identify the API paths that return interesting responses.
- Compare them with the known training routes.
- Inspect `/api/status` using curl.
- Explain the difference between root-level and prefix-based enumeration.

### Exercise 5 — False-Positive Investigation

Request an invalid path:

```bash
curl -i http://127.0.0.1:8000/this-path-does-not-exist
```

Choose one interesting path from your scan and inspect it.

Tasks:

- Compare status codes.
- Compare response sizes.
- Compare response bodies.
- Determine whether the discovered path behaves differently.
- Explain why this comparison matters.

### Exercise 6 — Save and Document Results

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results/directory-enumeration.json \
  -of json
```

Tasks:

- Verify the JSON file.
- Record your interesting paths.
- Document their response characteristics.
- Mark which paths you manually verified.

---

## 15. Knowledge Check

Answer these questions before continuing.

**Q1.** What is the purpose of directory enumeration?

**Q2.** Why is a targeted wordlist sometimes more useful than a general wordlist?

**Q3.** What is the difference between `/admin` and `/admin/`?

**Q4.** Does a `403 Forbidden` response prove that a directory exists? Explain.

**Q5.** Why should you compare discovered responses with an invalid-path baseline?

**Q6.** Which FFUF option filters responses based on response size?

**Q7.** Why should interesting results be manually verified using curl?

**Q8.** What is the difference between `/FUZZ` and `/api/FUZZ`?

**Q9.** Why should enumeration findings be documented?

**Q10.** Does discovering an accessible directory automatically indicate a vulnerability?

---

## 16. Completion Checklist

- [ ] Started the local training server.
- [ ] Verified the target URL.
- [ ] Inspected the directory wordlist.
- [ ] Performed basic directory enumeration.
- [ ] Analyzed HTTP response codes.
- [ ] Investigated trailing slash behavior.
- [ ] Created a targeted wordlist.
- [ ] Performed API path enumeration.
- [ ] Established an invalid-path baseline.
- [ ] Investigated potential false positives.
- [ ] Verified interesting paths manually.
- [ ] Saved enumeration results.
- [ ] Documented findings.
- [ ] Completed the knowledge check.

---

## 17. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 03 | First Fuzzing Request | Introduces the basic FFUF workflow. |
| Lab 04 | Basic Directory Fuzzing | Covers the fundamentals of directory discovery. |
| Lab 05 | File and Extension Discovery | Introduces file and extension discovery. |
| Lab 07 | File Enumeration | Focuses on structured file discovery. |
| Lab 08 | Extension Enumeration | Develops extension enumeration techniques. |
| Lab 09 | Virtual Host Discovery | Introduces virtual host enumeration. |
| Lab 22 | Advanced Matching and Filtering | Covers advanced response analysis. |
| Lab 24 | Recursive Fuzzing | Explores automated recursive directory discovery. |

---

## 18. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Recursion Documentation](https://github.com/ffuf/ffuf/wiki/Recursion)
- [FFUF Matching and Filtering](https://github.com/ffuf/ffuf/wiki#matching-and-filtering)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 06 — Directory Enumeration<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>