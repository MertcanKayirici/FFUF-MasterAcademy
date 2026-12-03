# 12 - URL and Directory Fuzzing

> **FFUF Master Academy — Part 03: Core Concepts**

## 1. Introduction

URL and directory fuzzing is one of the most common applications of FFUF.

Web applications expose resources through URLs. These resources may include:

- Public pages.
- Administrative interfaces.
- API endpoints.
- Uploaded files.
- Static assets.
- Internal application paths.
- Development or staging resources.

However, not every resource is linked from the application's visible navigation.

Directory fuzzing helps identify candidate paths by sending HTTP requests with different values and analyzing the responses.

In this lesson, we will examine URL structure, path injection, directory discovery, nested paths, and recursive fuzzing.

All practical examples use local or explicitly authorized targets.

## 2. Understanding URL Structure

Before performing URL fuzzing, it is important to understand the basic structure of a URL.

Example:

```text
https://example.local:443/admin/dashboard?section=users#settings
```

A URL can contain several components:

| Component | Example | Description |
|---|---|---|
| Scheme | `https` | Communication protocol |
| Host | `example.local` | Target hostname |
| Port | `443` | Network service port |
| Path | `/admin/dashboard` | Requested resource path |
| Query | `section=users` | Additional request parameters |
| Fragment | `#settings` | Client-side resource reference |

For directory fuzzing, the path is particularly important.

Consider:

```text
https://example.local/FUZZ
```

The `FUZZ` keyword represents the position where FFUF inserts candidate values.

If the wordlist contains:

```text
admin
login
dashboard
api
```

FFUF constructs candidate URLs:

```text
https://example.local/admin
https://example.local/login
https://example.local/dashboard
https://example.local/api
```

## 3. What Is Directory Fuzzing?

Directory fuzzing is the process of testing candidate paths against a web application.

A web server receives each request and returns an HTTP response.

The response may indicate that:

- A resource exists.
- A resource is unavailable.
- Authentication is required.
- Access is forbidden.
- The application redirected the request.
- The server encountered an error.

The objective is to identify interesting differences between responses.

### 3.1 Example Application Structure

Imagine a web application with the following resources:

```text
/
├── index.html
├── login
├── dashboard
├── admin/
│   ├── users
│   └── settings
├── api/
│   └── products
└── assets/
    ├── css/
    └── images/
```

Some of these resources may not be directly linked from the homepage.

A directory wordlist can help identify candidate paths such as:

```text
admin
dashboard
api
assets
uploads
```

Finding a path does not automatically mean that its contents are accessible. Authentication and authorization controls may still apply.

## 4. Basic URL Fuzzing with FFUF

The basic directory fuzzing command uses two essential options:

- `-w`: Specifies the wordlist.
- `-u`: Specifies the target URL.

Example:

```bash
ffuf \
  -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Example wordlist:

```text
admin
login
dashboard
api
uploads
assets
```

FFUF replaces `FUZZ` with each candidate value.

### 4.1 Understanding the Request Pattern

For each wordlist entry, FFUF constructs a request.

Conceptually:

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:8000
```

Then:

```http
GET /login HTTP/1.1
Host: 127.0.0.1:8000
```

Then:

```http
GET /dashboard HTTP/1.1
Host: 127.0.0.1:8000
```

The process continues until the input collection has been processed or the operation is stopped.

## 5. Understanding Directory Paths

A directory path can contain multiple levels.

For example:

```text
/admin
/admin/users
/admin/settings
/api
/api/v1
/api/v1/products
```

Testing only the first level may not reveal all relevant application resources.

### 5.1 Root-Level Discovery

Root-level discovery tests paths directly beneath the application root.

Example:

```bash
ffuf \
  -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Candidate requests include:

```text
/admin
/login
/api
/uploads
```

### 5.2 Nested Path Discovery

After identifying a relevant directory, it can be tested separately.

For example, if `/admin/` is a confirmed directory:

```bash
ffuf \
  -w directories.txt \
  -u http://127.0.0.1:8000/admin/FUZZ
```

Candidate requests include:

```text
/admin/users
/admin/settings
/admin/reports
/admin/logs
```

This approach allows the tester to examine a specific path without immediately scanning the entire application recursively.

### 5.3 Multiple Path Levels

A structured investigation may look like this:

```text
Application Root
      |
      v
   /admin
      |
      +---- /users
      |
      +---- /settings
      |
      +---- /reports
```

Each discovered path can become the starting point for another authorized test.

## 6. Trailing Slashes

A trailing slash is the `/` character at the end of a URL path.

Compare:

```text
/admin
/admin/
```

These requests may produce different responses depending on the web server and application routing configuration.

For example:

```http
GET /admin HTTP/1.1
```

The server might return:

```http
HTTP/1.1 301 Moved Permanently
Location: /admin/
```

The redirected path is:

```text
/admin/
```

### 6.1 Why Trailing Slashes Matter

Some applications distinguish between:

- A directory-like route.
- A file-like route.
- A route that requires canonical URL formatting.

Other applications normalize both forms.

Do not assume that `/admin` and `/admin/` always behave identically.

### 6.2 Redirect Behavior

FFUF does not follow redirects by default.

The `-r` option enables redirect following.

Example:

```bash
ffuf \
  -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -r
```

When analyzing results, consider whether the displayed response represents the original request or the response after following a redirect.

## 7. Understanding HTTP Responses During Directory Fuzzing

The HTTP response provides information about how the application handled a candidate path.

Common status codes include:

| Status Code | Meaning | Possible Interpretation |
|---|---|---|
| 200 | OK | Resource returned successfully |
| 201 | Created | Resource created |
| 204 | No Content | Successful response without a body |
| 301 | Moved Permanently | Permanent redirection |
| 302 | Found | Temporary redirection |
| 307 | Temporary Redirect | Temporary redirect preserving the request method |
| 401 | Unauthorized | Authentication is required |
| 403 | Forbidden | Access is denied |
| 404 | Not Found | Resource was not found |
| 405 | Method Not Allowed | HTTP method is not supported |
| 500 | Internal Server Error | Server-side failure |

### 7.1 Status Code Interpretation

A `200` response may indicate that a resource exists, but it does not prove that the result is useful.

A `403` response can be interesting because the server may recognize the path while denying access.

A `401` response may indicate that authentication is required.

A `404` response usually indicates that the requested resource was not found, but application-specific behavior can complicate this interpretation.

### 7.2 Response Size

FFUF also displays response information such as:

- HTTP status code.
- Response size.
- Word count.
- Line count.
- Response time.

These values help compare candidate responses.

For example:

```text
Status: 200
Size: 1450
Words: 120
Lines: 35
```

A different candidate may return:

```text
Status: 403
Size: 210
Words: 18
Lines: 8
```

The difference may be worth investigating.

## 8. Matching and Filtering Results

Not every response is useful.

Web applications sometimes return similar responses for nonexistent paths. These are commonly called soft 404 responses.

For example, the application may return HTTP 200 for every unknown URL while displaying a custom error page.

FFUF provides matchers and filters to help analyze these situations.

### 8.1 Matching Specific Status Codes

Use `-mc` to select HTTP status codes.

Example:

```bash
ffuf \
  -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200,301,302,403
```

This keeps responses matching the specified status codes.

### 8.2 Filtering Specific Status Codes

Use `-fc` to exclude status codes.

Example:

```bash
ffuf \
  -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fc 404
```

This filters out responses with status code 404.

### 8.3 Filtering by Response Size

Use `-fs` to filter responses by size.

Example:

```bash
ffuf \
  -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fs 1200
```

Responses with the specified size are excluded.

### 8.4 Why Filtering Requires Care

Imagine that an application returns the following responses:

| Path | Status | Size |
|---|---:|---:|
| `/unknown1` | 200 | 1200 |
| `/unknown2` | 200 | 1200 |
| `/admin` | 200 | 2500 |
| `/login` | 200 | 1800 |

The repeated size of 1200 may indicate a common response for nonexistent paths.

Filtering that response size may make the interesting results easier to identify.

However, filtering should be based on observed response behavior, not arbitrary assumptions.

Matchers and filters are explored in greater detail in Part 04.

## 9. Recursive Directory Fuzzing

Recursive fuzzing allows FFUF to continue testing discovered directories automatically.

Without recursion, a tester may need to launch separate operations for every discovered directory.

With recursion enabled, FFUF can create additional fuzzing jobs.

### 9.1 Basic Recursive Fuzzing

Example:

```bash
ffuf \
  -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion
```

Important requirements:

- The URL must end with `FUZZ`.
- Only the default `FUZZ` keyword is supported for recursion.

### 9.2 Recursion Depth

The `-recursion-depth` option limits how deeply FFUF explores nested paths.

Example:

```bash
ffuf \
  -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2
```

This limits recursion to a maximum depth of two.

A depth limit is useful because unrestricted recursion can create a large number of additional requests.

### 9.3 Recursion Strategies

FFUF supports two recursion strategies.

| Strategy | Behavior |
|---|---|
| `default` | Recurses based on directory-style redirect behavior |
| `greedy` | Recurses into every matching result |

Default strategy:

```bash
ffuf \
  -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion
```

Greedy strategy:

```bash
ffuf \
  -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy greedy
```

The greedy strategy may discover paths that do not announce themselves through directory-style redirects, but it can also create significantly more requests.

Use it carefully and within an explicitly authorized scope.

## 10. A Structured Directory Fuzzing Workflow

A practical directory discovery workflow can be divided into stages.

### Stage 1 — Define the Target

Identify the application URL and confirm that the target is within the authorized testing scope.

Example:

```text
http://127.0.0.1:8000
```

### Stage 2 — Select a Wordlist

Choose a directory wordlist that matches the application.

Example:

```text
directories.txt
```

### Stage 3 — Perform Initial Discovery

Run a basic fuzzing operation:

```bash
ffuf \
  -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

### Stage 4 — Review Responses

Examine:

- Status codes.
- Response sizes.
- Redirect behavior.
- Response times.
- Potential soft 404 behavior.

### Stage 5 — Investigate Interesting Paths

If `/admin` is identified, test it separately:

```bash
ffuf \
  -w directories.txt \
  -u http://127.0.0.1:8000/admin/FUZZ
```

### Stage 6 — Apply Recursion When Appropriate

For a suitable target:

```bash
ffuf \
  -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2
```

### Stage 7 — Document Findings

Record relevant paths, response behavior, and observations.

A discovered path should be treated as a candidate finding until its behavior has been verified.

## 11. Common Mistakes

### 11.1 Forgetting the FUZZ Keyword

Incorrect:

```bash
ffuf -w directories.txt -u http://127.0.0.1:8000/admin
```

Correct:

```bash
ffuf -w directories.txt -u http://127.0.0.1:8000/FUZZ
```

The URL needs an injection point.

### 11.2 Using an Irrelevant Wordlist

A wordlist containing unrelated values can generate unnecessary requests.

Select input values that match the application.

### 11.3 Assuming Every 200 Response Is a Finding

An application may return the same HTTP 200 response for nonexistent paths.

Compare response characteristics before treating a result as meaningful.

### 11.4 Ignoring 403 Responses

A 403 response should not automatically be discarded.

It may indicate that the application recognizes the requested path but restricts access.

Do not attempt to bypass access controls unless that activity is explicitly included in the authorized test scope.

### 11.5 Enabling Recursion Without a Depth Limit

Recursive operations can generate many additional requests.

Use a reasonable depth limit and monitor the operation.

### 11.6 Ignoring Redirects

A redirect can reveal useful information about path normalization and application routing.

Inspect the `Location` header when a redirect occurs.

## 12. Practical Lab

Use a local web application that you control.

### Task 1 — Basic Directory Discovery

Create `directories.txt`:

```text
admin
login
dashboard
api
uploads
assets
```

Run:

```bash
ffuf \
  -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Answer:

1. How many candidate paths are generated?
2. Which status codes appear?
3. Which paths produce different response sizes?

### Task 2 — Nested Directory Discovery

Assume `/admin/` exists.

Run:

```bash
ffuf \
  -w directories.txt \
  -u http://127.0.0.1:8000/admin/FUZZ
```

Answer:

1. How does the URL differ from Task 1?
2. What does the new fuzzing operation investigate?
3. Why is targeted discovery useful?

### Task 3 — Response Filtering

Run:

```bash
ffuf \
  -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fc 404
```

Answer:

1. What does `-fc` control?
2. Which responses are excluded?
3. Why should filtering be based on observed behavior?

### Task 4 — Redirect Analysis

Compare requests to:

```text
http://127.0.0.1:8000/admin
http://127.0.0.1:8000/admin/
```

Answer:

1. Do they return the same response?
2. Does one redirect to the other?
3. What does the `Location` header reveal?

### Task 5 — Recursive Fuzzing

Run:

```bash
ffuf \
  -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2
```

Answer:

1. What does `-recursion` enable?
2. What does `-recursion-depth 2` limit?
3. Why can recursion increase the total number of requests?
4. What is the difference between the default and greedy strategies?

### Task 6 — Build a Discovery Report

Document at least three observations from your local testing.

For each observation, include:

- Requested path.
- HTTP status code.
- Response size.
- Redirect behavior.
- Your interpretation.

Do not classify a path as vulnerable simply because FFUF discovered it.

## 13. Key Takeaways

- URL fuzzing tests candidate values at specific URL positions.
- The `FUZZ` keyword defines the injection point.
- Directory fuzzing helps discover candidate application paths.
- Nested paths can be investigated through targeted fuzzing.
- Trailing slashes may change server behavior.
- HTTP status codes provide useful response information.
- Response size and other metrics help identify unusual results.
- Matchers and filters help reduce irrelevant output.
- Recursive fuzzing automatically creates additional directory jobs.
- `-recursion-depth` controls the maximum recursion depth.
- The default and greedy recursion strategies behave differently.
- A discovered path is not automatically a security vulnerability.

## 14. Next Lesson

In the next lesson, we will examine **File and Extension Fuzzing**.

Topics will include:

- File discovery.
- Extension discovery.
- The `-e` option.
- The `%EXT%` keyword.
- Backup and alternate file extensions.
- File-related response analysis.
- Practical file discovery workflows.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official README](https://github.com/ffuf/ffuf/blob/master/README.md)
- [FFUF Official Wiki — Recursion](https://github.com/ffuf/ffuf/wiki/Recursion)
- [FFUF Official Wiki — CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [SecLists — Discovery Wordlists](https://github.com/danielmiessler/SecLists)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>