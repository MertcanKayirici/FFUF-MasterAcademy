# Lab 04 — Basic Directory Fuzzing

## 1. Lab Overview

In this lab, you will learn how to perform basic directory discovery using FFUF.

Directory fuzzing is a web content discovery technique that tests potential directory names against a target application. It helps identify publicly accessible resources and locations that are not directly linked from the website's main pages.

You will use a wordlist to test possible directory paths and analyze the HTTP responses returned by the training server.

### Learning Objectives

By the end of this lab, you should be able to:

- Explain how directory fuzzing works.
- Perform directory discovery with FFUF.
- Identify potentially interesting HTTP responses.
- Understand the difference between `200`, `301`, `302`, `401`, and `403` responses.
- Recognize false positives and misleading results.
- Use basic matching and filtering options.
- Verify discovered paths manually.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| Input | `wordlists/directories.txt` |
| Target type | Local training application |
| HTTP method | GET |

**Important:** Only perform fuzzing against systems you own or have explicit permission to test.

---

## 2. Understanding Directory Fuzzing

Web applications often contain directories that are not visible through normal navigation.

For example, a website might contain:

```text
/
├── admin/
├── dashboard/
├── api/
├── uploads/
├── assets/
└── reports/
```

A visitor may only see the homepage, but other paths may still be accessible through direct HTTP requests.

Directory fuzzing automates the process of testing potential paths.

### How It Works

FFUF takes entries from a wordlist and replaces the `FUZZ` keyword in the target URL.

For example, consider this wordlist:

```text
admin
dashboard
api
uploads
backup
config
```

The following command:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Generates requests similar to:

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:8000
```

```http
GET /dashboard HTTP/1.1
Host: 127.0.0.1:8000
```

```http
GET /api HTTP/1.1
Host: 127.0.0.1:8000
```

FFUF sends these requests and analyzes the responses.

The basic workflow is:

1. Read a wordlist entry.
2. Replace `FUZZ` with that entry.
3. Send an HTTP request.
4. Receive the server response.
5. Evaluate the response against configured matchers and filters.
6. Display matching results.

---

## 3. Preparing the Lab Environment

Before starting, make sure the local training server is running.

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

The training application should be available at:

```text
http://127.0.0.1:8000
```

Open another terminal and verify connectivity:

```bash
curl http://127.0.0.1:8000/
```

If the server responds, continue to the next section.

---

## 4. Inspecting the Directory Wordlist

Navigate to your lab workspace:

```bash
cd ffuf-lab
```

Inspect the directory wordlist:

```bash
cat wordlists/directories.txt
```

On Windows PowerShell:

```powershell
Get-Content wordlists/directories.txt
```

The expected wordlist contains:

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

Each entry represents a potential directory path.

For example:

| Wordlist Entry | Tested Path |
|---|---|
| `admin` | `/admin` |
| `dashboard` | `/dashboard` |
| `api` | `/api` |
| `login` | `/login` |
| `uploads` | `/uploads` |
| `assets` | `/assets` |
| `backup` | `/backup` |
| `config` | `/config` |
| `docs` | `/docs` |
| `reports` | `/reports` |

**Remember:** A wordlist is only a collection of guesses. An entry does not prove that a resource exists.

---

## 5. Performing Your First Directory Scan

Run the following command from the `ffuf-lab` directory:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

### Command Breakdown

| Option | Description |
|---|---|
| `ffuf` | Starts the FFUF application. |
| `-w` | Specifies the wordlist. |
| `wordlists/directories.txt` | Provides potential directory names. |
| `-u` | Specifies the target URL. |
| `FUZZ` | Indicates where each wordlist entry is inserted. |

FFUF will test every entry against the local server.

### Understanding the Output

Your output may look similar to this illustrative example:

```text
admin                   [Status: 200, Size: 1250, Words: 85, Lines: 40]
dashboard               [Status: 200, Size: 1840, Words: 120, Lines: 55]
api                     [Status: 200, Size: 420, Words: 32, Lines: 15]
login                   [Status: 200, Size: 980, Words: 65, Lines: 30]
```

The values above are examples, not guaranteed output from your training server.

### Important Output Fields

| Field | Meaning |
|---|---|
| Input | The tested wordlist entry. |
| Status | HTTP response status code. |
| Size | Response size in bytes. |
| Words | Number of words in the response. |
| Lines | Number of lines in the response. |

These fields help you identify responses that deserve further investigation.

---

## 6. Understanding HTTP Status Codes

HTTP status codes provide useful information about how a server handled a request.

However, a status code alone does not prove that a directory is useful, accessible, or vulnerable.

### Common Status Codes

| Status | Meaning | Interpretation |
|---|---|---|
| `200 OK` | Successful response | The server returned a successful response. Inspect its content. |
| `301 Moved Permanently` | Permanent redirect | The requested path redirects elsewhere. |
| `302 Found` | Temporary redirect | The server temporarily redirects the request. |
| `401 Unauthorized` | Authentication required | The resource may require authentication. |
| `403 Forbidden` | Access forbidden | The server refused access to the requested resource. |
| `404 Not Found` | Resource not found | The server reports that the resource does not exist. |
| `500 Internal Server Error` | Server error | The server encountered an internal problem. |

### Why Are 401 and 403 Interesting?

A `401` response may indicate that a resource requires authentication.

A `403` response may indicate that a resource exists but access is restricted.

Neither response guarantees that the path is a valid directory. Applications, proxies, and access-control systems can produce similar responses for other reasons.

**Investigation rule:** Do not automatically discard `401` and `403` responses. Record and investigate them.

---

## 7. Inspecting Discovered Paths Manually

FFUF identifies interesting responses, but you must verify their meaning.

Use `curl` to inspect individual paths.

For example:

```bash
curl -i http://127.0.0.1:8000/admin
```

Inspect another path:

```bash
curl -i http://127.0.0.1:8000/dashboard
```

Inspect the API route:

```bash
curl -i http://127.0.0.1:8000/api
```

The `-i` option displays response headers along with the response body.

Pay attention to:

- HTTP status code.
- `Location` response header.
- `Content-Type`.
- Response body.
- Redirect behavior.
- Differences between successful and unsuccessful requests.

### Following Redirects

If a path returns a redirect, you can inspect the destination using:

```bash
curl -i -L http://127.0.0.1:8000/admin
```

The `-L` option instructs curl to follow redirects.

You can also ask FFUF to follow redirects:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -r
```

Use redirect following carefully. The final response may hide useful information about the original redirect.

---

## 8. Filtering Unwanted Responses

Not every response displayed by FFUF is useful.

For example, a server may return `404` for nonexistent paths. You can exclude those responses with `-fc`.

### Filtering HTTP Status Codes

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fc 404
```

The `-fc` option filters responses based on HTTP status codes.

You can filter multiple codes:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fc 404,500
```

**Warning:** Filtering a status code can hide information worth investigating. For example, filtering `403` may remove potentially interesting restricted resources.

### Matching Specific Status Codes

Instead of excluding responses, you can explicitly select which status codes should be displayed.

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200,301,302,401,403
```

The `-mc` option defines the response status codes to match.

### Matching All Responses

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all
```

This is useful when you want to inspect the complete response distribution.

The official FFUF documentation describes matchers and filters as separate stages: matching determines which responses are retained, while filtering removes responses that meet unwanted criteria.

---

## 9. Understanding False Positives

One of the most important parts of directory discovery is recognizing false positives.

A false positive occurs when a response looks interesting but does not represent the resource you intended to discover.

### Example: Custom 404 Pages

Some applications return the same HTTP status code for both existing and nonexistent paths.

For example:

```http
GET /admin HTTP/1.1
```

```http
HTTP/1.1 200 OK
Content-Length: 1500
```

A nonexistent path might return:

```http
GET /random-invalid-path HTTP/1.1
```

```http
HTTP/1.1 200 OK
Content-Length: 1500
```

Both responses have the same status code and response size.

Therefore, `200 OK` does not necessarily mean that the requested resource exists.

### Comparing Response Sizes

You can use `-fs` to filter responses with a specific size.

For example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -fs 1500
```

In this illustrative example, responses with a size of 1500 bytes are excluded.

**Important:** Never assume that `1500` is the correct filter value for your server. First inspect responses from known invalid paths and compare their characteristics.

### Other Useful Filters

| Option | Function |
|---|---|
| `-fc` | Filters HTTP status codes. |
| `-fs` | Filters response sizes. |
| `-fw` | Filters response word counts. |
| `-fl` | Filters response line counts. |
| `-fr` | Filters responses matching a regular expression. |

You will study advanced matching and filtering in a later lab.

---

## 10. Performing API Directory Discovery

Directory discovery is not limited to the root of a website.

You can also test paths under a known application prefix.

The local training server includes API routes such as:

```text
/api/status
/api/users
/api/products
```

Use the API endpoint wordlist:

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ
```

### Command Breakdown

| Component | Description |
|---|---|
| `-w wordlists/api-endpoints.txt` | Uses potential API endpoint names. |
| `-u` | Specifies the API base path. |
| `/api/` | Defines the known API prefix. |
| `FUZZ` | Marks the endpoint discovery position. |

FFUF will test paths such as:

```text
/api/users
/api/products
/api/orders
/api/status
/api/health
```

Compare the results with the known routes from Lab 01.

**Note:** The training server uses predefined routes. An unsuccessful result does not imply that the same endpoint would be unavailable in another application.

---

## 11. Saving Scan Results

You can save FFUF output for later analysis.

For example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results/directory-scan.json \
  -of json
```

This command:

- Runs directory discovery.
- Saves the results to `results/directory-scan.json`.
- Uses JSON as the output format.

Make sure the `results/` directory exists before running the command.

JSON output will be covered in more detail in the automation section of this academy.

---

## 12. Common Mistakes

| Mistake | Why It Is a Problem | Recommended Action |
|---|---|---|
| Forgetting `FUZZ` | FFUF has no insertion point. | Include `FUZZ` in the URL. |
| Using the wrong wordlist path | FFUF cannot read the input file. | Verify the file location. |
| Ignoring 403 responses | Potentially useful restricted paths may be missed. | Inspect them manually. |
| Treating every 200 as valid | Custom error pages may return 200. | Compare response bodies and sizes. |
| Filtering too aggressively | Useful responses may disappear. | Start with minimal filtering. |
| Ignoring redirects | The destination may contain useful information. | Inspect the `Location` header. |
| Using an unavailable server | Requests fail before discovery begins. | Verify the local server first. |
| Assuming a path is a directory | A matching response does not establish its resource type. | Inspect the response and application behavior. |

---

## 13. Practical Exercises

Complete these exercises using only the local training server.

### Exercise 1 — Basic Directory Discovery

Run a directory scan using:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Tasks:

- Identify the paths that produce responses.
- Record their HTTP status codes.
- Compare response sizes.
- Identify which paths deserve manual inspection.

### Exercise 2 — Inspect a Discovered Resource

Choose one interesting path from your scan.

Use:

```bash
curl -i http://127.0.0.1:8000/PATH
```

Replace `PATH` with the path you want to inspect.

Tasks:

- Identify the HTTP status code.
- Inspect the response headers.
- Read the response body.
- Determine whether the response represents a useful resource.

### Exercise 3 — Filter HTTP Responses

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fc 404
```

Tasks:

- Compare the output with Exercise 1.
- Identify which responses were removed.
- Explain why filtering can be useful.
- Explain why excessive filtering can be dangerous.

### Exercise 4 — API Endpoint Discovery

Run:

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ
```

Tasks:

- Identify the discovered API paths.
- Compare them with the known routes from Lab 01.
- Inspect at least one API response using curl.
- Explain why API endpoint discovery is useful.

### Exercise 5 — Save Your Results

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results/directory-scan.json \
  -of json
```

Tasks:

- Verify that the JSON file was created.
- Open the file.
- Identify the stored response information.

---

## 14. Knowledge Check

Answer these questions before continuing.

**Q1.** What does the `FUZZ` keyword represent in a directory discovery command?

**Q2.** Which FFUF option specifies the wordlist?

**Q3.** What does an HTTP `403 Forbidden` response indicate?

**Q4.** Why should you not assume that every `200 OK` response represents an existing resource?

**Q5.** Which option filters HTTP status codes?

**Q6.** Which option filters responses based on response size?

**Q7.** Why is manual verification important after a directory scan?

**Q8.** How can you perform endpoint discovery under `/api/`?

---

## 15. Completion Checklist

- [ ] Started the local training server.
- [ ] Verified connectivity to `127.0.0.1:8000`.
- [ ] Inspected `directories.txt`.
- [ ] Executed a basic directory fuzzing command.
- [ ] Understood the FFUF output fields.
- [ ] Identified common HTTP status codes.
- [ ] Inspected discovered paths using curl.
- [ ] Tested HTTP status code filtering.
- [ ] Understood false positives.
- [ ] Performed API endpoint discovery.
- [ ] Saved scan results as JSON.
- [ ] Completed the knowledge check.

---

## 16. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 01 | Lab Environment | Provides the training server and workspace. |
| Lab 02 | FFUF Installation | Covers installing and verifying FFUF. |
| Lab 03 | First Fuzzing Request | Introduces the basic fuzzing workflow. |
| Lab 05 | File and Extension Discovery | Expands content discovery beyond directory names. |
| Lab 06 | Directory Enumeration | Develops more advanced directory enumeration techniques. |
| Lab 22 | Advanced Matching and Filtering | Explores response analysis in greater depth. |

---

## 17. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF Matching and Filtering Documentation](https://github.com/ffuf/ffuf/wiki#matching-and-filtering)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 04 — Basic Directory Fuzzing<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>