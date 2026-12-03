# Lab 28 — Web Application Assessment

## 1. Lab Overview

A web application assessment involves examining an application's exposed functionality, identifying accessible resources, and understanding how the application handles HTTP requests.

FFUF can support this process by automating controlled discovery across multiple application components.

In previous sections, you learned individual FFUF techniques. In this lab, you will combine those techniques into a structured assessment workflow.

You will examine:

- Application entry points.
- Directories and files.
- API endpoints.
- HTTP methods.
- Query parameters.
- Request headers.
- Cookies and authentication-related inputs.
- Response behavior.
- Potentially interesting application resources.

The objective is not simply to generate a large number of requests. It is to identify meaningful differences in application behavior and verify the results.

### Learning Objectives

By the end of this lab, you should be able to:

- Establish an assessment scope.
- Perform initial web application reconnaissance.
- Build a baseline response profile.
- Enumerate directories and files.
- Discover API endpoints.
- Identify potentially interesting parameters.
- Test selected HTTP methods.
- Examine headers and cookies.
- Use appropriate matchers and filters.
- Save and analyze FFUF results.
- Verify interesting findings manually.
- Document an assessment systematically.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| Assessment type | Web application assessment |
| Input sources | Wordlists and custom values |
| Output | JSON |
| Target type | Local training application |

**Authorization requirement:** Perform these exercises only against the supplied local training application or another system you own or have explicit permission to assess.

---

## 2. Understanding a Web Application Assessment

A web application assessment is a structured examination of an application's externally accessible behavior.

It can include several activities:

| Assessment Area | Objective |
|---|---|
| Application discovery | Understand the application's exposed entry points. |
| Directory enumeration | Identify accessible paths. |
| File enumeration | Discover potentially relevant files. |
| API discovery | Identify exposed API routes. |
| Parameter discovery | Examine accepted query and request parameters. |
| HTTP method assessment | Observe how endpoints respond to different methods. |
| Header assessment | Examine how requests containing different headers are handled. |
| Cookie assessment | Understand cookie-related request behavior. |
| Authentication assessment | Examine authentication-related request structures. |
| Response analysis | Identify unusual or potentially meaningful responses. |

FFUF automates request generation and response comparison.

It does not independently determine whether a discovered resource represents a vulnerability.

### Assessment Workflow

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
Directory and File Discovery
     |
     v
API and Parameter Discovery
     |
     v
Request and Method Assessment
     |
     v
Response Analysis
     |
     v
Manual Verification
     |
     v
Assessment Report
```

Each stage should produce observations that inform the next stage.

---

## 3. Define the Assessment Scope

Before running FFUF, establish exactly what you are allowed to test.

For this lab, the authorized target is:

```text
http://127.0.0.1:8000
```

The assessment is restricted to the local training application.

### Scope Definition

| Item | Value |
|---|---|
| Target host | `127.0.0.1` |
| Target port | `8000` |
| Protocol | HTTP |
| Application | Local training application |
| Allowed activity | Controlled enumeration and request analysis |
| External targets | Out of scope |

### Verify the Target

Run:

```bash
curl -i http://127.0.0.1:8000/
```

Check:

- Whether the server responds.
- The HTTP status code.
- The response headers.
- The response body.
- Whether the response contains application information.

### Important

Do not expand the assessment to external systems simply because the application references another hostname, URL, or API.

Keep all requests within the authorized scope.

---

## 4. Initial Reconnaissance

Begin by understanding the application's known entry points.

The local training application contains several predefined routes.

| Route | Assessment Interest |
|---|---|
| `/` | Application root |
| `/admin` | Administrative route |
| `/dashboard` | Dashboard route |
| `/login` | Login route |
| `/robots.txt` | Robots file |
| `/api/status` | API status |
| `/api/users` | User endpoint |
| `/api/products` | Product endpoint |
| `/search` | Search functionality |
| `/api/search` | API search functionality |

### Inspect the Application Root

```bash
curl -i http://127.0.0.1:8000/
```

### Inspect the Robots File

```bash
curl -i http://127.0.0.1:8000/robots.txt
```

### Inspect Known API Routes

```bash
curl -i http://127.0.0.1:8000/api/status
```

```bash
curl -i http://127.0.0.1:8000/api/users
```

```bash
curl -i http://127.0.0.1:8000/api/products
```

### What Should You Record?

For each request, record:

- Requested path.
- HTTP method.
- Status code.
- Response size.
- Relevant response headers.
- Response body characteristics.
- Any redirect behavior.

Do not assume that a route is sensitive simply because its name contains `admin`, `backup`, or `config`.

Verify what the endpoint actually exposes.

---

## 5. Establish a Baseline

A baseline is a reference response used to compare the behavior of later requests.

Without a baseline, it is difficult to distinguish interesting responses from normal application behavior.

### Inspect a Known Route

```bash
curl -i http://127.0.0.1:8000/search
```

Record its response characteristics.

### Inspect a Random Path

```bash
curl -i http://127.0.0.1:8000/this-path-should-not-exist
```

Compare the two responses.

### Baseline Comparison

| Attribute | Known Route | Random Path |
|---|---|---|
| Status code | Record observation | Record observation |
| Response size | Record observation | Record observation |
| Word count | Record observation | Record observation |
| Line count | Record observation | Record observation |
| Response body | Record observation | Record observation |

### Why Is This Important?

Some applications return the same status code for existing and nonexistent paths.

For example:

```text
GET /existing-path
HTTP/1.1 200 OK
```

and:

```text
GET /random-path
HTTP/1.1 200 OK
```

The status code alone cannot distinguish the responses.

Response size, content, redirects, and other characteristics may provide additional information.

### Your Task

Create a baseline record before starting enumeration.

Do not copy example response values from another environment. Record the values returned by your own server.

---

## 6. Directory Enumeration

Directory enumeration is one of the first practical discovery activities.

Use the existing directory wordlist.

### Basic Directory Scan

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab28-directories.json \
  -of json
```

### Command Breakdown

| Option | Purpose |
|---|---|
| `-w` | Loads the directory wordlist. |
| `-u` | Defines the target URL. |
| `FUZZ` | Marks the directory position. |
| `-mc all` | Includes all HTTP status codes for analysis. |
| `-o` | Saves the results. |
| `-of json` | Selects JSON output. |

### Analyze the Results

Pay attention to:

- Status codes.
- Response sizes.
- Redirect locations.
- Word counts.
- Line counts.
- Differences from the baseline.

### Verify Interesting Paths

If FFUF reports an interesting path, verify it manually.

For example:

```bash
curl -i http://127.0.0.1:8000/admin
```

Then compare it with the baseline response.

### Important

A response that matches your configured filters is not automatically an accessible or meaningful resource.

Inspect the actual response.

---

## 7. File Enumeration

After identifying application paths, perform targeted file discovery.

Use the existing file wordlist.

### Basic File Enumeration

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab28-files.json \
  -of json
```

### Extension Discovery

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.txt,.json \
  -mc all \
  -o results/lab28-extensions.json \
  -of json
```

### Targeted Discovery

You can also examine a specific application prefix.

For example:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -mc all \
  -o results/lab28-api-files.json \
  -of json
```

### What Should You Look For?

Potentially relevant resources include:

- Documentation.
- Status files.
- Configuration-related paths.
- Public metadata.
- API descriptions.
- Backup-related filenames.

These are discovery candidates, not confirmed security findings.

The local training server does not expose every example filename or extension.

---

## 8. API Endpoint Discovery

APIs often expose routes that are not linked directly from the application's interface.

Use the existing API endpoint wordlist.

### API Enumeration

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -mc all \
  -o results/lab28-api-endpoints.json \
  -of json
```

### Inspect Known API Routes

```bash
curl -i http://127.0.0.1:8000/api/status
```

```bash
curl -i http://127.0.0.1:8000/api/users
```

```bash
curl -i http://127.0.0.1:8000/api/products
```

### Analyze API Responses

Record:

- HTTP status code.
- Content-Type.
- Response size.
- JSON structure, if present.
- Error messages.
- Redirect behavior.
- Differences between known and unknown routes.

### Important Distinction

An API route returning HTTP 200 does not prove that it exposes sensitive data.

Inspect the response body and determine what the endpoint actually returns.

---

## 9. GET Parameter Discovery

Query parameters can change how an application processes requests.

FFUF can help identify potentially relevant parameter names.

### Parameter Name Discovery

Use the existing parameter wordlist.

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u "http://127.0.0.1:8000/search?FUZZ=test" \
  -mc all \
  -o results/lab28-get-parameters.json \
  -of json
```

### What Is Being Tested?

Each wordlist entry replaces `FUZZ`.

For example:

```text
/search?id=test
/search?page=test
/search?query=test
/search?category=test
```

### Parameter Value Discovery

You can also test values for a known parameter.

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -mc all \
  -o results/lab28-get-values.json \
  -of json
```

### Compare Responses

Record:

- Status code.
- Response size.
- Word count.
- Line count.
- Reflected input.
- Response body differences.

### Important

The local training application has limited parameter handling.

This exercise demonstrates parameter discovery and response comparison. It does not guarantee that every discovered parameter is recognized or processed by the application.

---

## 10. HTTP Method Assessment

Different HTTP methods can produce different behavior on the same endpoint.

Common methods include:

| Method | General Purpose |
|---|---|
| GET | Retrieve a resource. |
| HEAD | Retrieve response headers without the response body. |
| POST | Submit data. |
| PUT | Replace a resource. |
| PATCH | Partially modify a resource. |
| DELETE | Delete a resource. |
| OPTIONS | Discover supported communication options. |

### Prepare a Method Wordlist

Create:

```text
wordlists/http-methods.txt
```

Add:

```text
GET
HEAD
POST
OPTIONS
PUT
PATCH
DELETE
TRACE
```

### Run Method Fuzzing

```bash
ffuf \
  -w wordlists/http-methods.txt:METHOD \
  -u http://127.0.0.1:8000/api/status \
  -X METHOD \
  -mc all \
  -o results/lab28-methods.json \
  -of json
```

### Analyze the Responses

Pay attention to:

- Status codes.
- `Allow` response headers.
- Differences between methods.
- Error responses.
- Whether the response body changes.

### Verify OPTIONS

```bash
curl -i -X OPTIONS http://127.0.0.1:8000/api/status
```

### Important Safety Note

Do not use destructive methods such as DELETE or PUT against real application resources without explicit authorization and a controlled test plan.

The local application has predefined routes and does not behave like a complete production REST API.

---

## 11. Header Assessment

HTTP headers provide information about request preferences, client identity, authentication, and application behavior.

FFUF can fuzz header values using `-H`.

### User-Agent Fuzzing

Create:

```text
wordlists/user-agents.txt
```

Add several synthetic User-Agent values.

Run:

```bash
ffuf \
  -w wordlists/user-agents.txt \
  -u http://127.0.0.1:8000/ \
  -H "User-Agent: FUZZ" \
  -mc all \
  -o results/lab28-user-agents.json \
  -of json
```

### Custom Header Fuzzing

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/ \
  -H "X-Test-Header: FUZZ" \
  -mc all \
  -o results/lab28-custom-header.json \
  -of json
```

### What Should You Observe?

- Whether response status changes.
- Whether response size changes.
- Whether input values are reflected.
- Whether the server returns different headers.
- Whether errors appear.

### Important

The training server does not implement comprehensive custom-header behavior.

Do not interpret a response difference as proof of a security issue without additional evidence.

---

## 12. Cookie Assessment

Cookies can carry session identifiers, preferences, and application state.

FFUF supports cookie values through the `-b` option or a Cookie header.

### Create a Cookie Value Wordlist

Create:

```text
wordlists/cookie-values.txt
```

Use synthetic values such as:

```text
test-session
guest-session
invalid-session
anonymous-session
```

### Fuzz a Cookie Value

```bash
ffuf \
  -w wordlists/cookie-values.txt \
  -u http://127.0.0.1:8000/dashboard \
  -b "session=FUZZ" \
  -mc all \
  -o results/lab28-cookies.json \
  -of json
```

### Analyze the Results

Observe:

- Status code.
- Response size.
- Redirect behavior.
- Response headers.
- Differences between cookie values.

### Important

The local application does not implement a complete session-management system.

These tests demonstrate cookie request construction and response comparison. They do not validate real session security.

Never place real session tokens or private credentials in shared wordlists or public output files.

---

## 13. Authentication-Related Request Assessment

Authentication-related endpoints should be examined carefully.

For this lab, use synthetic values only.

### Inspect the Login Route

```bash
curl -i http://127.0.0.1:8000/login
```

### Prepare Synthetic Test Values

Use the existing wordlists:

```text
wordlists/auth-usernames.txt
wordlists/auth-passwords.txt
```

### Construct a POST Request

```bash
ffuf \
  -w wordlists/auth-usernames.txt:USER \
  -w wordlists/auth-passwords.txt:PASS \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=USER&password=PASS" \
  -mode pitchfork \
  -mc all \
  -o results/lab28-auth-requests.json \
  -of json
```

### Why Use Synthetic Values?

This exercise is intended to examine:

- Request structure.
- Multiple input positions.
- HTTP response comparison.
- Authentication-related parameter placement.

It is not intended to guess real user credentials.

### Important Limitation

The local `/login` route does not implement a complete authentication, session, token, or CSRF workflow.

A response difference does not establish successful authentication.

---

## 14. Advanced Response Matching and Filtering

A web assessment can produce many responses that are not useful.

Use matchers and filters to make results easier to analyze.

### Match All Responses

```bash
-mc all
```

### Filter Not Found Responses

```bash
-fc 404
```

### Filter a Known Response Size

First, identify the baseline size.

Then use:

```bash
-fs SIZE
```

Replace `SIZE` with the actual value observed in your environment.

### Filter by Word Count

```bash
-fw WORD_COUNT
```

Replace `WORD_COUNT` with the measured baseline word count.

### Match a Response Pattern

```bash
-mr "pattern"
```

### Filter a Response Pattern

```bash
-fr "pattern"
```

### Combine Conditions

FFUF supports matcher and filter modes:

```bash
-mmode and
```

```bash
-fmode and
```

By default, multiple matcher conditions and multiple filter conditions use OR behavior.

Use AND when every configured condition must be satisfied.

### Example

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200,301,403 \
  -o results/lab28-filtered.json \
  -of json
```

### Important

Filters can hide useful responses if they are configured incorrectly.

Always understand the baseline before excluding results.

---

## 15. Using Automatic Calibration

Automatic calibration can help identify common response patterns.

Use:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ac \
  -o results/lab28-calibrated.json \
  -of json
```

### Per-Host Calibration

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ach \
  -o results/lab28-per-host-calibration.json \
  -of json
```

### What Does Calibration Do?

FFUF sends calibration requests and uses the resulting response characteristics to configure filters.

This can help reduce noise from applications that return similar responses for different paths.

### Important

Calibration does not guarantee that every false positive will be removed.

It also does not prove that a remaining response represents a valid resource.

Compare calibrated and uncalibrated results when investigating unexpected behavior.

---

## 16. Recursive Discovery

Recursive fuzzing can discover additional paths below identified directories.

### Basic Recursive Scan

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -o results/lab28-recursive.json \
  -of json
```

### Greedy Recursion

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy greedy \
  -recursion-depth 2 \
  -o results/lab28-recursive-greedy.json \
  -of json
```

### Considerations

Recursive scans can increase request volume significantly.

Before running them, consider:

- Wordlist size.
- Recursion depth.
- Number of discovered directories.
- Response time.
- Request rate.

### Local Environment Limitation

The training application does not provide a realistic nested directory structure.

The exercise demonstrates recursive scan configuration and behavior. It does not guarantee that nested resources will be discovered.

---

## 17. Save and Analyze Assessment Results

A proper assessment should preserve its output.

Use separate files for different stages.

Recommended results structure:

```text
results/
├── lab28-baseline.txt
├── lab28-directories.json
├── lab28-files.json
├── lab28-extensions.json
├── lab28-api-endpoints.json
├── lab28-get-parameters.json
├── lab28-get-values.json
├── lab28-methods.json
├── lab28-user-agents.json
├── lab28-custom-header.json
├── lab28-cookies.json
├── lab28-auth-requests.json
├── lab28-filtered.json
├── lab28-calibrated.json
└── lab28-recursive.json
```

Some files are created during the exercises.

### JSON Output

A typical command uses:

```bash
-o results/scan.json -of json
```

### Inspect Results

You can inspect JSON output using:

```bash
cat results/lab28-directories.json
```

With Python:

```bash
python3 -m json.tool results/lab28-directories.json
```

### What Should You Extract?

For each interesting result, record:

- URL.
- HTTP method.
- Status code.
- Response size.
- Word count.
- Line count.
- Redirect location, if present.
- Reason for further investigation.

### Keep Raw Results

Do not overwrite your original scan results when experimenting with filters.

Save separate output files so you can compare different configurations.

---

## 18. Manual Verification

FFUF identifies responses that match your configured conditions.

Manual verification determines whether those responses are meaningful.

For every interesting result:

1. Identify the exact request.
2. Reproduce it using `curl`.
3. Compare it with the baseline.
4. Inspect the response body.
5. Inspect relevant response headers.
6. Check redirect behavior.
7. Confirm whether the resource or behavior is actually present.
8. Document the evidence.

### Example

Suppose FFUF reports:

```text
/admin
```

Verify it:

```bash
curl -i http://127.0.0.1:8000/admin
```

Then compare it with:

```bash
curl -i http://127.0.0.1:8000/this-path-should-not-exist
```

A different status code, response size, or body may justify further investigation.

It does not automatically establish an authorization issue.

### Finding vs Observation

| Observation | What It Establishes |
|---|---|
| HTTP 200 response | The server returned a successful status code. |
| Different response size | The response differs in size. |
| Redirect | The server returned a redirect response. |
| HTTP 403 | The server denied the request. |
| Different response body | The returned content differs. |
| Verified sensitive information exposure | Evidence of an actual information disclosure, subject to context. |

Avoid reporting assumptions as confirmed findings.

---

## 19. Practical Exercises

Complete the following exercises using the local training environment.

### Exercise 1 — Establish a Baseline

Inspect:

```bash
curl -i http://127.0.0.1:8000/
```

Then inspect:

```bash
curl -i http://127.0.0.1:8000/random-test-path
```

Tasks:

- Record both status codes.
- Record response sizes.
- Compare response bodies.
- Explain why baseline collection is necessary.

### Exercise 2 — Perform Directory Enumeration

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab28-directories.json \
  -of json
```

Tasks:

- Record the reported paths.
- Identify responses that differ from the baseline.
- Verify interesting paths with `curl`.
- Document possible false positives.

### Exercise 3 — Perform File Enumeration

Run:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.txt,.json \
  -mc all \
  -o results/lab28-files.json \
  -of json
```

Tasks:

- Record interesting file candidates.
- Compare response characteristics.
- Verify candidates manually.
- Explain why a filename in a wordlist does not prove that the file exists.

### Exercise 4 — Discover API Endpoints

Run:

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -mc all \
  -o results/lab28-api.json \
  -of json
```

Tasks:

- Record reported API paths.
- Inspect known API endpoints.
- Compare their response structures.
- Explain why HTTP 200 is insufficient evidence of meaningful API functionality.

### Exercise 5 — Discover GET Parameters

Run:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u "http://127.0.0.1:8000/search?FUZZ=test" \
  -mc all \
  -o results/lab28-parameters.json \
  -of json
```

Tasks:

- Record tested parameter names.
- Compare response sizes and bodies.
- Identify potentially interesting differences.
- Explain the limitations of the local application's parameter handling.

### Exercise 6 — Test HTTP Methods

Run:

```bash
ffuf \
  -w wordlists/http-methods.txt:METHOD \
  -u http://127.0.0.1:8000/api/status \
  -X METHOD \
  -mc all \
  -o results/lab28-methods.json \
  -of json
```

Tasks:

- Record the response for each method.
- Identify any `Allow` response header.
- Compare GET, HEAD, POST, and OPTIONS.
- Explain why method behavior must be verified against application functionality.

### Exercise 7 — Examine Headers

Create or reuse:

```text
wordlists/user-agents.txt
```

Run:

```bash
ffuf \
  -w wordlists/user-agents.txt \
  -u http://127.0.0.1:8000/ \
  -H "User-Agent: FUZZ" \
  -mc all \
  -o results/lab28-headers.json \
  -of json
```

Tasks:

- Record response differences.
- Identify whether any input is reflected.
- Explain why header fuzzing does not automatically establish a vulnerability.

### Exercise 8 — Examine Cookies

Create or reuse:

```text
wordlists/cookie-values.txt
```

Run:

```bash
ffuf \
  -w wordlists/cookie-values.txt \
  -u http://127.0.0.1:8000/dashboard \
  -b "session=FUZZ" \
  -mc all \
  -o results/lab28-cookies.json \
  -of json
```

Tasks:

- Record response characteristics.
- Compare synthetic cookie values.
- Explain why this local exercise cannot validate real session management.

### Exercise 9 — Compare Calibration

Run one scan without calibration:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab28-uncalibrated.json \
  -of json
```

Run another with calibration:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ac \
  -o results/lab28-calibrated.json \
  -of json
```

Tasks:

- Compare both result sets.
- Explain what calibration changes.
- Identify any responses that require manual verification.

### Exercise 10 — Build a Mini Assessment Report

Use your previous results to create:

```text
results/lab28-assessment-report.md
```

Include:

- Assessment scope.
- Target information.
- Baseline observations.
- Directory discovery results.
- File discovery results.
- API discovery results.
- Parameter observations.
- HTTP method observations.
- Header and cookie observations.
- False-positive considerations.
- Manual verification evidence.
- Environment limitations.
- Final conclusions.

Clearly distinguish confirmed observations from assumptions.

---

## 20. Knowledge Check

Answer these questions before continuing.

**Q1.** What is the purpose of a web application assessment?

**Q2.** Why should you define the assessment scope before scanning?

**Q3.** What is a baseline response?

**Q4.** Why should random paths be compared with known routes?

**Q5.** What is the difference between directory enumeration and file enumeration?

**Q6.** Why are API endpoints important during application discovery?

**Q7.** How does FFUF discover GET parameter names?

**Q8.** Why should HTTP methods be examined individually?

**Q9.** What does the `-H` option allow you to do?

**Q10.** What is the purpose of the `-b` option?

**Q11.** Why should synthetic credentials be used in this lab?

**Q12.** How do matchers and filters differ?

**Q13.** What is the purpose of automatic calibration?

**Q14.** Why can recursive fuzzing increase request volume?

**Q15.** Why should JSON output be preserved?

**Q16.** Why is manual verification necessary?

**Q17.** Does an HTTP 200 response prove that a resource exists?

**Q18.** What is the difference between an observation and a confirmed security finding?

---

## 21. Completion Checklist

### Scope and Reconnaissance

- [ ] Defined the assessment scope.
- [ ] Verified the local target.
- [ ] Inspected the application root.
- [ ] Inspected known application routes.
- [ ] Established a baseline.

### Discovery

- [ ] Performed directory enumeration.
- [ ] Performed file enumeration.
- [ ] Tested file extensions.
- [ ] Enumerated API endpoints.
- [ ] Tested GET parameter names.
- [ ] Tested GET parameter values.

### Request Assessment

- [ ] Tested HTTP methods.
- [ ] Examined request headers.
- [ ] Examined cookie values.
- [ ] Constructed authentication-related requests.
- [ ] Used synthetic test values.

### Analysis

- [ ] Applied matchers and filters.
- [ ] Compared calibrated and uncalibrated results.
- [ ] Tested recursive discovery.
- [ ] Saved JSON output.
- [ ] Verified interesting responses manually.
- [ ] Distinguished observations from confirmed findings.

### Reporting

- [ ] Documented the assessment scope.
- [ ] Recorded baseline characteristics.
- [ ] Preserved scan results.
- [ ] Documented environment limitations.
- [ ] Created an assessment report.
- [ ] Completed the knowledge check.

---

## 22. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 06 | Directory Enumeration | Initial path discovery. |
| Lab 07 | File Enumeration | File and resource discovery. |
| Lab 09 | Virtual Host Discovery | Host-header assessment concepts. |
| Lab 10 | GET Parameter Discovery | Query parameter enumeration. |
| Lab 11 | POST Parameter Discovery | Request body testing. |
| Lab 12 | Header Fuzzing | Header assessment. |
| Lab 13 | Cookie Fuzzing | Cookie-related requests. |
| Lab 16 | HTTP Method Fuzzing | Method behavior analysis. |
| Lab 17 | Authentication Fuzzing | Authentication-related request construction. |
| Lab 22 | Advanced Matching and Filtering | Response analysis. |
| Lab 23 | Autocalibration | Baseline noise reduction. |
| Lab 24 | Recursive Fuzzing | Recursive resource discovery. |
| Lab 27 | Raw HTTP Request Fuzzing | Reusing complete HTTP requests. |

---

## 23. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Matching and Filtering](https://github.com/ffuf/ffuf/wiki)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP Web Security Testing Guide — Information Gathering](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/README)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 28 — Web Application Assessment<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>