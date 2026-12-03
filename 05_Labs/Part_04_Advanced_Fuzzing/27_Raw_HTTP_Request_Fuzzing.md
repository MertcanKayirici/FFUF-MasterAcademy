# Lab 27 — Raw HTTP Request Fuzzing

## 1. Lab Overview

In this lab, you will learn how to perform fuzzing with raw HTTP requests using FFUF.

So far, most of the labs have constructed HTTP requests directly through command-line options:

```bash
-u
-X
-H
-d
-b
```

However, real-world web applications can use complex HTTP requests containing:

- Multiple headers.
- Authentication cookies.
- Custom request methods.
- JSON or form-encoded request bodies.
- Specific paths and query parameters.
- Application-specific request metadata.

Building these requests manually through command-line arguments can become difficult.

FFUF supports raw HTTP request files through the `-request` option.

This allows you to save an HTTP request in a file and use that file as the foundation for fuzzing.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand raw HTTP requests.
- Capture and inspect HTTP requests.
- Create raw request files.
- Use the `-request` option.
- Configure the request protocol with `-request-proto`.
- Place fuzzing keywords inside raw requests.
- Fuzz request paths, headers, cookies, and bodies.
- Understand how FFUF handles request metadata.
- Analyze raw-request fuzzing results.
- Troubleshoot malformed request files.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| Main option | `-request` |
| Protocol option | `-request-proto` |
| Input source | Wordlists |
| Request format | Raw HTTP request |
| Target type | Local training application |

**Authorization requirement:** Use raw HTTP request fuzzing only against systems you own or have explicit permission to assess.

---

## 2. Understanding Raw HTTP Requests

An HTTP request contains several components.

Consider this example:

```http
GET /search?q=admin HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: FFUF-Lab
Accept: application/json
Connection: close
```

This request contains:

| Component | Example | Purpose |
|---|---|---|
| Method | `GET` | Defines the HTTP operation. |
| Path | `/search` | Identifies the requested resource. |
| Query string | `q=admin` | Sends URL parameters. |
| Protocol version | `HTTP/1.1` | Defines the HTTP version. |
| Host | `127.0.0.1:8000` | Identifies the target host. |
| User-Agent | `FFUF-Lab` | Identifies the client. |
| Accept | `application/json` | Describes acceptable response formats. |

A request body can also be included.

For example:

```http
POST /api/search HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json
Accept: application/json
Connection: close

{"query":"admin"}
```

Notice the empty line between the headers and the request body.

This separation is important.

### Raw HTTP Request Structure

```text
Request line
     |
     v
HTTP headers
     |
     v
Empty line
     |
     v
Optional request body
```

A raw request file preserves this structure.

---

## 3. Why Use Raw HTTP Requests?

Raw request files are useful when an application requires a specific request structure.

Consider a request containing:

```http
POST /api/search HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: Mozilla/5.0
Accept: application/json
Content-Type: application/json
Cookie: session=example-session
X-Requested-With: XMLHttpRequest

{"query":"admin","page":1}
```

Reconstructing this request through multiple command-line arguments can become difficult.

A raw request file makes it easier to preserve and reuse the request.

### Comparison

| Feature | Command-Line Request | Raw Request File |
|---|---|---|
| URL | `-u` | Request line |
| HTTP method | `-X` | Request line |
| Headers | `-H` | Header section |
| Cookies | `-b` or `-H` | Cookie header |
| Request body | `-d` | Body section |
| Request structure | Built through options | Stored in a file |
| Reusability | Command history or scripts | Reusable request file |

### When Should You Use Raw Requests?

Use raw request files when:

- A request contains many headers.
- You need to preserve a captured request.
- The application requires a specific body structure.
- You want to fuzz an existing request without rebuilding it.
- You need a reproducible request template.

---

## 4. Preparing the Environment

Start the local training server.

Navigate to:

```bash
cd ffuf-lab/server
```

Start the server.

**Linux:**

```bash
python3 server.py
```

**Windows:**

```powershell
python server.py
```

Open another terminal and verify connectivity:

```bash
curl -i http://127.0.0.1:8000/
```

Return to the workspace:

```bash
cd ffuf-lab
```

Create a directory for raw requests:

```text
ffuf-lab/
├── server/
├── wordlists/
├── requests/
│   └── search-request.txt
├── results/
└── README.md
```

The `requests/` directory will contain reusable HTTP request templates.

---

## 5. Creating Your First Raw HTTP Request

Create:

```text
requests/search-request.txt
```

Add the following request:

```http
GET /search?q=FUZZ HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: FFUF-Master-Academy
Accept: */*
Connection: close
```

### Understanding the Request

| Component | Value |
|---|---|
| Method | GET |
| Path | `/search` |
| Query parameter | `q` |
| Fuzzing keyword | `FUZZ` |
| Host | `127.0.0.1:8000` |
| User-Agent | `FFUF-Master-Academy` |

The `FUZZ` keyword identifies the position that FFUF will replace with input values.

### Important Formatting Rules

A raw HTTP request must have:

1. A valid request line.
2. Correctly formatted headers.
3. A blank line separating headers from the body.
4. An optional request body after the blank line.

Avoid adding unrelated text before or after the request.

---

## 6. Using the `-request` Option

FFUF loads a raw HTTP request file through:

```bash
-request requests/search-request.txt
```

### First Raw Request Fuzzing Scan

Run:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -request requests/search-request.txt \
  -request-proto http \
  -mc all \
  -o results/raw-search.json \
  -of json
```

### Command Breakdown

| Option | Description |
|---|---|
| `-w` | Loads the input wordlist. |
| `-request` | Loads the raw HTTP request file. |
| `-request-proto` | Defines the protocol used by the request. |
| `-mc all` | Matches all HTTP status codes. |
| `-o` | Saves the results. |
| `-of json` | Selects JSON output. |

### Understanding `-request-proto`

A raw HTTP request file does not specify whether the connection should use HTTP or HTTPS.

FFUF therefore needs a protocol setting.

The default protocol is HTTPS.

For the local training server, explicitly use:

```bash
-request-proto http
```

For an HTTPS target, use:

```bash
-request-proto https
```

### Important

The protocol is not determined by the request line's `HTTP/1.1` version.

HTTP version and transport protocol are different concepts.

---

## 7. Fuzzing the Request Path

You can place a fuzzing keyword in the request path.

Create:

```text
requests/path-request.txt
```

Example:

```http
GET /FUZZ HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: FFUF-Master-Academy
Accept: */*
Connection: close
```

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -request requests/path-request.txt \
  -request-proto http \
  -mc all
```

### Example Transformation

Original request:

```http
GET /FUZZ HTTP/1.1
```

Generated request:

```http
GET /admin HTTP/1.1
```

Another generated request:

```http
GET /dashboard HTTP/1.1
```

### What Are You Testing?

You are testing different paths while preserving the rest of the request structure.

This is useful when a target requires specific headers or other request metadata even during basic directory enumeration.

---

## 8. Fuzzing Query Parameters

Raw request files can also contain fuzzing keywords in query parameters.

Create:

```text
requests/query-request.txt
```

Example:

```http
GET /search?q=FUZZ HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: FFUF-Master-Academy
Accept: */*
Connection: close
```

Run:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -request requests/query-request.txt \
  -request-proto http \
  -mc all \
  -o results/raw-query.json \
  -of json
```

### Example Transformation

Input:

```text
admin
```

Generated request:

```http
GET /search?q=admin HTTP/1.1
```

Input:

```text
dashboard
```

Generated request:

```http
GET /search?q=dashboard HTTP/1.1
```

### Multiple Query Parameters

You can also use custom keywords.

Create:

```text
requests/multiple-query-request.txt
```

```http
GET /search?category=CATEGORY&page=PAGE HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: FFUF-Master-Academy
Accept: */*
Connection: close
```

Run:

```bash
ffuf \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -request requests/multiple-query-request.txt \
  -request-proto http \
  -mode clusterbomb \
  -mc all
```

The default multiple-wordlist mode is Clusterbomb.

If the first wordlist contains 5 entries and the second contains 5 entries, the theoretical combination count is:

\[
5 \times 5 = 25
\]

Use the actual number of entries in your wordlists when calculating the request count.

---

## 9. Fuzzing HTTP Headers

Headers can contain fuzzing keywords.

Create:

```text
requests/header-request.txt
```

Example:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: FUZZ
Accept: */*
Connection: close
```

Run:

```bash
ffuf \
  -w wordlists/user-agents.txt \
  -request requests/header-request.txt \
  -request-proto http \
  -mc all
```

### Example Transformation

Original header:

```http
User-Agent: FUZZ
```

Generated header:

```http
User-Agent: Mozilla/5.0
```

Another generated header:

```http
User-Agent: FFUF-Test-Client
```

### Custom Header Names

You can also fuzz a header value while keeping the header name fixed.

Example:

```http
X-Custom-Header: FUZZ
```

Or use a custom keyword in the header name:

```http
FUZZ: test-value
```

### Important Considerations

- Header names and values have different syntax requirements.
- Invalid header values may cause request errors.
- Header fuzzing does not guarantee that the application uses the supplied header.
- A response difference should be investigated rather than automatically treated as a security finding.

The local training server does not implement comprehensive custom-header behavior. These examples demonstrate request construction and response comparison.

---

## 10. Fuzzing Cookies

Cookies are sent through the `Cookie` request header.

Create:

```text
requests/cookie-request.txt
```

Example:

```http
GET /dashboard HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: FFUF-Master-Academy
Cookie: session=FUZZ
Accept: */*
Connection: close
```

Run:

```bash
ffuf \
  -w wordlists/cookie-values.txt \
  -request requests/cookie-request.txt \
  -request-proto http \
  -mc all
```

### Example Transformation

Original:

```http
Cookie: session=FUZZ
```

Generated:

```http
Cookie: session=test-session
```

### Multiple Cookies

A request can contain multiple cookies:

```http
Cookie: session=FUZZ; role=user; theme=dark
```

You can also define multiple custom keywords:

```http
Cookie: session=SESSION; role=ROLE
```

Run:

```bash
ffuf \
  -w wordlists/session-values.txt:SESSION \
  -w wordlists/roles.txt:ROLE \
  -request requests/cookie-request.txt \
  -request-proto http \
  -mode clusterbomb \
  -mc all
```

### Important Limitation

The local training server does not implement a complete authentication or session-management system.

Do not interpret a response as proof that a session value or role has been accepted.

Use synthetic cookie values and authorized test environments.

---

## 11. Fuzzing POST Request Bodies

Raw request files can contain a request body.

Create:

```text
requests/post-request.txt
```

Example:

```http
POST /api/search HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: FFUF-Master-Academy
Content-Type: application/x-www-form-urlencoded
Accept: */*
Connection: close

query=FUZZ
```

Run:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -request requests/post-request.txt \
  -request-proto http \
  -mc all \
  -o results/raw-post.json \
  -of json
```

### Understanding the Request

| Component | Value |
|---|---|
| Method | POST |
| Endpoint | `/api/search` |
| Content-Type | `application/x-www-form-urlencoded` |
| Body parameter | `query` |
| Fuzzing keyword | `FUZZ` |

### Example Transformation

Original body:

```text
query=FUZZ
```

Generated body:

```text
query=admin
```

### Why Use a Raw Request?

You can preserve the complete POST request structure while changing only the intended body value.

### Important

FFUF does not automatically determine the appropriate `Content-Type` from the request body.

You must specify the correct header yourself.

The local training server does not implement general-purpose POST parameter processing. These exercises focus on request construction and response analysis.

---

## 12. Fuzzing JSON Request Bodies

Raw requests are also useful for JSON-based APIs.

Create:

```text
requests/json-request.txt
```

Example:

```http
POST /api/search HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: FFUF-Master-Academy
Content-Type: application/json
Accept: application/json
Connection: close

{"query":"FUZZ","page":1}
```

Run:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -request requests/json-request.txt \
  -request-proto http \
  -mc all \
  -o results/raw-json.json \
  -of json
```

### Example Transformation

Original:

```json
{"query":"FUZZ","page":1}
```

Generated:

```json
{"query":"admin","page":1}
```

### Fuzzing Multiple JSON Fields

You can use custom keywords.

Example request body:

```json
{"query":"QUERY","category":"CATEGORY"}
```

Run:

```bash
ffuf \
  -w wordlists/query-values.txt:QUERY \
  -w wordlists/categories.txt:CATEGORY \
  -request requests/json-request.txt \
  -request-proto http \
  -mode clusterbomb \
  -mc all
```

Make sure the request file contains the corresponding custom keywords.

### Important Considerations

- The JSON structure must remain valid.
- String values must be correctly quoted.
- Numeric and Boolean values must use the appropriate JSON types.
- The Content-Type header must match the request format.
- A successful HTTP response does not prove that the application processed the JSON body.

The local training server does not provide general-purpose JSON body processing.

---

## 13. Capturing Requests from a Browser or Proxy

One of the most practical uses of raw HTTP request fuzzing is reusing requests captured during application assessment.

A common workflow is:

```text
Browser
   |
   v
Web Application
   |
   v
Intercepting Proxy
   |
   v
Captured HTTP Request
   |
   v
Save Request to File
   |
   v
Replace Selected Value with FUZZ
   |
   v
FFUF
```

### Example Workflow with an Intercepting Proxy

Tools such as Burp Suite or OWASP ZAP can capture HTTP requests.

General steps:

1. Open the authorized test application.
2. Configure the browser to use your intercepting proxy.
3. Navigate to the feature you want to assess.
4. Capture the relevant HTTP request.
5. Send or export the request using the proxy's available functionality.
6. Save the request as a raw HTTP request file.
7. Inspect the request line, headers, cookies, and body.
8. Replace the intended test value with `FUZZ`.
9. Save the modified request.
10. Execute FFUF against the authorized target.

### Example Captured Request

```http
POST /api/search HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: Mozilla/5.0
Accept: application/json
Content-Type: application/json
Cookie: session=example-session

{"query":"original-value","page":1}
```

Modify only the intended value:

```http
POST /api/search HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: Mozilla/5.0
Accept: application/json
Content-Type: application/json
Cookie: session=example-session

{"query":"FUZZ","page":1}
```

Then run:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -request requests/captured-request.txt \
  -request-proto http \
  -mc all
```

### Security Considerations

Captured requests may contain:

- Session cookies.
- Authentication tokens.
- Personal information.
- API keys.
- CSRF tokens.
- Internal application data.

Do not commit sensitive captured requests to a public repository.

Replace real credentials and tokens with synthetic test values before storing example files.

---

## 14. Understanding Request Metadata

Raw requests can contain headers that affect how a server interprets the request.

Some headers require particular attention.

| Header | Purpose |
|---|---|
| `Host` | Identifies the requested host. |
| `User-Agent` | Identifies the client application. |
| `Accept` | Describes acceptable response media types. |
| `Content-Type` | Describes the request body format. |
| `Cookie` | Sends cookie data. |
| `Authorization` | Sends authentication credentials. |
| `Origin` | Identifies the request origin. |
| `Referer` | Indicates the referring resource. |
| `X-Requested-With` | Commonly used to identify AJAX-style requests. |

### Important Request Considerations

**Content-Type**

A JSON body should normally use:

```http
Content-Type: application/json
```

A form-encoded body should normally use:

```http
Content-Type: application/x-www-form-urlencoded
```

**Authorization**

A captured request may contain:

```http
Authorization: Bearer example-token
```

Do not expose real tokens in shared request files.

**Cookies**

A captured request may contain:

```http
Cookie: session=example-session
```

Session values should be treated as sensitive.

**Host**

The Host header should correspond to the intended target.

Changing the Host header does not automatically change the destination to which FFUF connects.

---

## 15. Request Files and Command-Line Options

FFUF supports both raw request files and additional command-line request options.

For example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -request requests/search-request.txt \
  -request-proto http \
  -H "X-Test-Header: Academy" \
  -mc all
```

This provides a way to add request configuration through command-line options.

However, avoid defining conflicting values in multiple places without understanding how the resulting request is constructed.

### Important Rules

- `-request` supplies the raw HTTP request.
- `-request-proto` selects HTTP or HTTPS.
- `-H` adds or configures headers.
- `-X` specifies an HTTP method.
- `-b` provides cookie data.
- `-w` supplies fuzzing input.
- `FUZZ` or custom keywords identify replacement positions.

Use the official request documentation and inspect the resulting behavior when combining request sources.

---

## 16. Troubleshooting Raw HTTP Requests

Malformed request files can prevent FFUF from sending the intended request.

### Common Problems

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Request parsing error | Invalid request line | Check method, path, and HTTP version. |
| Unexpected HTTP/HTTPS behavior | Incorrect protocol option | Set `-request-proto` explicitly. |
| Missing request body | Missing blank line or incorrect file formatting | Check the header/body separator. |
| Invalid JSON | Incorrect quotation or escaping | Validate the JSON structure. |
| Unexpected response | Incorrect Host or path | Compare the request with a known-good request. |
| Missing content | Incorrect Content-Type | Use the appropriate media type. |
| Fuzzing does not occur | Missing or misspelled keyword | Verify `FUZZ` or the custom keyword. |
| Empty or malformed payload | Incorrect wordlist or request template | Inspect the source and request file. |
| Authentication failure | Expired or invalid credentials | Use a valid authorized test session. |
| Different behavior from browser | Missing headers, cookies, or tokens | Compare the captured request with the raw file. |

### Recommended Troubleshooting Workflow

1. Inspect the raw request file.
2. Verify the request line.
3. Verify the Host header.
4. Check the blank line between headers and body.
5. Validate the body format.
6. Confirm the protocol.
7. Confirm the fuzzing keyword.
8. Test the equivalent request with a suitable HTTP client.
9. Run FFUF with a small wordlist.
10. Compare the resulting responses.

---

## 17. Saving and Analyzing Results

Raw-request scans can produce the same output formats as other FFUF scans.

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -request requests/search-request.txt \
  -request-proto http \
  -mc all \
  -o results/raw-request-results.json \
  -of json
```

Inspect the result file.

**Linux:**

```bash
cat results/raw-request-results.json
```

**Windows PowerShell:**

```powershell
Get-Content results/raw-request-results.json
```

### Suggested Assessment Notes

| Field | Description |
|---|---|
| Target | Authorized application |
| Request file | Raw HTTP request used |
| HTTP method | Method in the request |
| Input source | Wordlist or custom source |
| Fuzzing position | Path, header, cookie, or body |
| Protocol | HTTP or HTTPS |
| Matchers | Configured response matchers |
| Filters | Configured response filters |
| Result count | Actual number of recorded results |
| Verification | Manual verification outcome |

### Important

A matching status code is not sufficient evidence that a request produced a meaningful application result.

Inspect response size, content, headers, and application behavior before drawing conclusions.

---

## 18. Practical Exercises

Complete these exercises using the local training environment.

### Exercise 1 — Create a Raw GET Request

Create:

```text
requests/search-request.txt
```

Use:

```http
GET /search?q=FUZZ HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: FFUF-Master-Academy
Accept: */*
Connection: close
```

Tasks:

- Identify the request method.
- Identify the request path.
- Identify the query parameter.
- Identify the fuzzing keyword.
- Explain the blank-line requirement.

### Exercise 2 — Run Your First Raw Request Scan

Run:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -request requests/search-request.txt \
  -request-proto http \
  -mc all
```

Tasks:

- Explain the role of `-request`.
- Explain the role of `-request-proto`.
- Record the actual response status codes.
- Compare the results with a command-line URL fuzzing scan.

### Exercise 3 — Fuzz the Request Path

Create:

```text
requests/path-request.txt
```

Use:

```http
GET /FUZZ HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: FFUF-Master-Academy
Accept: */*
Connection: close
```

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -request requests/path-request.txt \
  -request-proto http \
  -mc all
```

Tasks:

- Identify which part of the request changes.
- Record discovered paths.
- Verify interesting paths manually.

### Exercise 4 — Fuzz HTTP Headers

Create a raw request containing:

```http
User-Agent: FUZZ
```

Run:

```bash
ffuf \
  -w wordlists/user-agents.txt \
  -request requests/header-request.txt \
  -request-proto http \
  -mc all
```

Tasks:

- Explain how the header value is replaced.
- Compare the request structure between iterations.
- Document any response differences.

### Exercise 5 — Fuzz Cookies

Create a raw request containing:

```http
Cookie: session=FUZZ
```

Run:

```bash
ffuf \
  -w wordlists/cookie-values.txt \
  -request requests/cookie-request.txt \
  -request-proto http \
  -mc all
```

Tasks:

- Explain how the cookie value is fuzzed.
- Identify why cookies may affect application behavior.
- Document the local server's session limitation.

### Exercise 6 — Fuzz a POST Body

Create:

```text
requests/post-request.txt
```

Use:

```http
POST /api/search HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/x-www-form-urlencoded
Accept: */*
Connection: close

query=FUZZ
```

Run:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -request requests/post-request.txt \
  -request-proto http \
  -mc all
```

Tasks:

- Identify the request body.
- Explain the role of Content-Type.
- Inspect the generated requests.
- Explain the local POST-processing limitation.

### Exercise 7 — Fuzz a JSON Request

Create:

```text
requests/json-request.txt
```

Use:

```http
POST /api/search HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json
Accept: application/json
Connection: close

{"query":"FUZZ","page":1}
```

Run:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -request requests/json-request.txt \
  -request-proto http \
  -mc all
```

Tasks:

- Explain the JSON request structure.
- Identify the fuzzing position.
- Validate the JSON body.
- Explain why the response does not prove JSON processing.

### Exercise 8 — Capture and Reuse a Request

Use an intercepting proxy with an authorized test application.

Tasks:

- Capture a request.
- Save it to a file.
- Identify sensitive request data.
- Replace a selected value with `FUZZ`.
- Save the modified request.
- Execute FFUF with a small wordlist.
- Compare the captured request with the modified request.

### Exercise 9 — Create a Multiple-Keyword Raw Request

Create a request containing:

```text
category=CATEGORY&page=PAGE
```

Use:

```bash
ffuf \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -request requests/multiple-query-request.txt \
  -request-proto http \
  -mode clusterbomb \
  -mc all
```

Tasks:

- Identify both custom keywords.
- Calculate the expected combination count.
- Explain the selected fuzzing mode.
- Document the actual results.

### Exercise 10 — Build a Complete Raw Request Workflow

Prepare a reusable raw request template for an authorized test application.

Your workflow must include:

- A raw HTTP request file.
- A clearly identified fuzzing position.
- An appropriate input wordlist.
- An explicit protocol.
- Suitable matchers or filters.
- JSON output.
- Manual response verification.

Document the complete workflow and explain each decision.

---

## 19. Knowledge Check

Answer these questions before continuing.

**Q1.** What is a raw HTTP request?

**Q2.** What are the main components of an HTTP request?

**Q3.** What does the `-request` option do?

**Q4.** What does `-request-proto` control?

**Q5.** Why is the protocol not determined by the HTTP version in the request line?

**Q6.** Where can a fuzzing keyword be placed inside a raw request?

**Q7.** Why is the blank line between headers and body important?

**Q8.** What is the purpose of the Host header?

**Q9.** What is the purpose of Content-Type?

**Q10.** How can you fuzz a cookie value?

**Q11.** How can you fuzz a JSON request body?

**Q12.** Why might a captured request behave differently when replayed?

**Q13.** Why should captured authentication tokens be treated as sensitive?

**Q14.** Does changing the Host header automatically change the network destination?

**Q15.** Why should raw requests be inspected before large fuzzing scans?

---

## 20. Completion Checklist

- [ ] Understood raw HTTP request structure.
- [ ] Created a raw HTTP request file.
- [ ] Used the `-request` option.
- [ ] Configured `-request-proto`.
- [ ] Fuzzed a request path.
- [ ] Fuzzed a query parameter.
- [ ] Fuzzed an HTTP header.
- [ ] Fuzzed a cookie value.
- [ ] Fuzzed a POST request body.
- [ ] Fuzzed a JSON request body.
- [ ] Used multiple custom keywords.
- [ ] Captured and reused an HTTP request.
- [ ] Identified sensitive request data.
- [ ] Saved results in JSON format.
- [ ] Verified interesting responses manually.
- [ ] Completed practical exercises.
- [ ] Completed the knowledge check.

---

## 21. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 11 | POST Parameter Discovery | Introduces POST parameter testing. |
| Lab 12 | Header Fuzzing | Explores HTTP header manipulation. |
| Lab 13 | Cookie Fuzzing | Explores cookie values. |
| Lab 14 | POST Body Fuzzing | Explores request body fuzzing. |
| Lab 15 | JSON Request Fuzzing | Introduces JSON request construction. |
| Lab 16 | HTTP Method Fuzzing | Explores HTTP methods. |
| Lab 17 | Authentication Fuzzing | Explores authentication-related requests. |
| Lab 25 | Encoding and Payload Transformation | Transforms request payloads. |
| Lab 26 | Custom Input Sources | Generates custom request inputs. |

---

## 22. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki — Request Configuration](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Request Options](https://github.com/ffuf/ffuf/wiki/Request-options)
- [Burp Suite Documentation](https://portswigger.net/burp/documentation)
- [OWASP ZAP Documentation](https://www.zaproxy.org/docs/)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 27 — Raw HTTP Request Fuzzing<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>