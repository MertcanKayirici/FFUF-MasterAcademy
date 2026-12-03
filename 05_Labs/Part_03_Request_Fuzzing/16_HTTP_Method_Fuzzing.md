# Lab 16 — HTTP Method Fuzzing

## 1. Lab Overview

In this lab, you will learn how to investigate HTTP methods using FFUF.

HTTP methods define the intended action of a request. Web applications and APIs use different methods to retrieve, submit, update, or delete resources.

Common HTTP methods include:

- GET
- POST
- PUT
- PATCH
- DELETE
- HEAD
- OPTIONS
- TRACE

An application may support different methods on different endpoints.

For example:

```http
GET /api/users HTTP/1.1
Host: example.com
```

And:

```http
POST /api/users HTTP/1.1
Host: example.com
Content-Type: application/json

{"username":"test"}
```

HTTP method fuzzing helps identify how an endpoint responds to different request methods.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand common HTTP methods.
- Distinguish safe and unsafe HTTP methods.
- Understand method-specific application behavior.
- Use FFUF to fuzz HTTP methods.
- Use custom keywords for method fuzzing.
- Interpret HTTP status codes.
- Understand the `Allow` response header.
- Establish response baselines.
- Identify misleading method responses.
- Verify findings with curl.
- Save and document results.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| Main option | `-X` |
| Wordlist | `wordlists/http-methods.txt` |
| Target type | Local training application |

**Authorization requirement:** Perform these exercises only against systems you own or have explicit permission to assess. Use non-destructive requests and avoid methods that could modify or delete real data.

---

## 2. Understanding HTTP Methods

An HTTP method indicates the intended action associated with a request.

Different methods have different semantics.

| Method | Purpose |
|---|---|
| GET | Retrieves a resource. |
| HEAD | Retrieves response headers without the response body. |
| POST | Submits data for processing. |
| PUT | Creates or replaces a resource at a target URI. |
| PATCH | Applies partial modifications to a resource. |
| DELETE | Requests deletion of a resource. |
| OPTIONS | Requests communication options for a resource. |
| TRACE | Performs a message loop-back test. |
| CONNECT | Establishes a tunnel to the target server. |

Not every application supports every method.

A method may also be supported on one endpoint but not another.

### Safe and Idempotent Methods

HTTP method semantics include properties such as safety and idempotency.

| Property | Meaning |
|---|---|
| Safe | The method is intended not to change server state. |
| Idempotent | Repeating the same request has the same intended effect as sending it once. |

Common examples:

| Method | Safe | Idempotent |
|---|---|---|
| GET | Yes | Yes |
| HEAD | Yes | Yes |
| OPTIONS | Yes | Yes |
| TRACE | Yes | Yes |
| PUT | No | Yes |
| DELETE | No | Yes |
| POST | No | Not necessarily |
| PATCH | No | Not necessarily |

These properties describe HTTP semantics, not a guarantee about how every application is implemented.

An incorrectly implemented GET endpoint can still change server state.

---

## 3. Why Perform HTTP Method Fuzzing?

Applications sometimes expose methods that are not immediately obvious from their user interface.

Method testing can help investigate:

- Which methods an endpoint accepts.
- Whether an endpoint handles methods differently.
- Whether an API supports additional operations.
- Whether an endpoint responds with method-related errors.
- Whether an application exposes an unexpected method.
- Whether method restrictions are consistently enforced.

For example, an endpoint might respond differently to:

```http
GET /api/users HTTP/1.1
```

```http
POST /api/users HTTP/1.1
```

```http
OPTIONS /api/users HTTP/1.1
```

However, a response difference alone does not prove that an operation is supported or authorized.

---

## 4. Understanding HTTP Method Responses

HTTP status codes provide useful clues about method handling.

| Status Code | Meaning | Possible Interpretation |
|---|---|---|
| 200 | OK | Request was successfully handled. |
| 201 | Created | A resource was created. |
| 204 | No Content | Request succeeded without response content. |
| 301 | Moved Permanently | Resource has a permanent redirect. |
| 302 | Found | Resource has a temporary redirect. |
| 400 | Bad Request | Request was malformed or invalid. |
| 401 | Unauthorized | Authentication is required or invalid. |
| 403 | Forbidden | The server refuses the request. |
| 404 | Not Found | Resource was not found or is intentionally hidden. |
| 405 | Method Not Allowed | Method is not supported for the target resource. |
| 501 | Not Implemented | Server does not support the requested functionality. |

### The 405 Status Code

A particularly important response is:

```http
HTTP/1.1 405 Method Not Allowed
Allow: GET, HEAD, OPTIONS
```

The `Allow` header indicates methods supported by the target resource according to the server's response.

### Important Distinction

- `405 Method Not Allowed` indicates that the method is not allowed for the target resource.
- `501 Not Implemented` indicates that the server does not support the requested functionality.
- `403 Forbidden` does not necessarily mean the method is unsupported.
- `404 Not Found` does not establish whether the method itself is supported.

Always interpret status codes together with headers and response content.

---

## 5. Preparing the Environment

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

Create a dedicated wordlist:

```text
wordlists/http-methods.txt
```

Example contents:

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

These methods are included for controlled testing. Destructive methods will not be used against real data in this lab.

---

## 6. Inspecting Methods Manually with curl

Before using FFUF, inspect the endpoint manually.

### Testing GET

```bash
curl -i -X GET http://127.0.0.1:8000/api/status
```

### Testing HEAD

```bash
curl -I http://127.0.0.1:8000/api/status
```

The `-I` option sends a HEAD request and displays response headers.

### Testing OPTIONS

```bash
curl -i -X OPTIONS http://127.0.0.1:8000/api/status
```

Inspect the response for:

```http
Allow: GET, HEAD, OPTIONS
```

The server may or may not return an `Allow` header.

### What Should You Record?

- HTTP status code.
- Response headers.
- Response body.
- Redirect behavior.
- Presence of an `Allow` header.

Do not assume that the methods shown in an example are the methods supported by your local server. Record the actual response.

---

## 7. Establishing a Baseline

Before fuzzing methods, establish a baseline with a known endpoint.

Use:

```bash
curl -i http://127.0.0.1:8000/api/status
```

Record the response:

| Metric | Observation |
|---|---|
| HTTP Method | GET |
| Status Code | Actual value |
| Response Size | Actual value |
| Response Headers | Actual values |
| Response Body | Actual content |
| Redirect | Actual behavior |

Now test another known method:

```bash
curl -i -X OPTIONS http://127.0.0.1:8000/api/status
```

Compare the responses.

### Why Is a Baseline Important?

A baseline helps distinguish normal endpoint behavior from method-specific behavior.

For example, a `404` response to a POST request may result from:

- An unsupported method.
- An unavailable route.
- Application routing behavior.
- A request handled by a different route.

Do not assume that the status code alone identifies the cause.

---

## 8. Basic HTTP Method Fuzzing

FFUF uses `-X` to specify the HTTP method.

To fuzz the method, use a custom keyword in the `-X` argument.

Run:

```bash
ffuf \
  -w wordlists/http-methods.txt:METHOD \
  -u http://127.0.0.1:8000/api/status \
  -X METHOD \
  -mc all
```

### Command Breakdown

| Option | Description |
|---|---|
| `-w` | Specifies the wordlist. |
| `:METHOD` | Defines a custom keyword. |
| `-u` | Defines the target URL. |
| `-X METHOD` | Replaces METHOD with each wordlist entry. |
| `-mc all` | Matches all HTTP status codes. |

FFUF generates requests such as:

```http
GET /api/status HTTP/1.1
```

```http
HEAD /api/status HTTP/1.1
```

```http
OPTIONS /api/status HTTP/1.1
```

```http
POST /api/status HTTP/1.1
```

Each request uses a different method.

### Analyze the Results

Compare:

- Status codes.
- Response sizes.
- Word counts.
- Line counts.
- Redirect behavior.

Remember that HEAD responses normally do not include a response body. Their size and word-count characteristics may therefore differ from GET responses even when both methods reach the same resource.

---

## 9. Fuzzing Methods on Different Endpoints

Method support can vary between endpoints.

Test a known API endpoint:

```bash
ffuf \
  -w wordlists/http-methods.txt:METHOD \
  -u http://127.0.0.1:8000/api/users \
  -X METHOD \
  -mc all
```

Now test another endpoint:

```bash
ffuf \
  -w wordlists/http-methods.txt:METHOD \
  -u http://127.0.0.1:8000/api/products \
  -X METHOD \
  -mc all
```

Compare the results.

| Endpoint | Method | Status | Observation |
|---|---|---|---|
| `/api/users` | GET | Actual value | Record behavior |
| `/api/users` | OPTIONS | Actual value | Record behavior |
| `/api/products` | GET | Actual value | Record behavior |
| `/api/products` | OPTIONS | Actual value | Record behavior |

### Why Test Multiple Endpoints?

An application may expose different operations for different resources.

For example:

- A collection endpoint may support GET.
- A resource endpoint may support GET and DELETE.
- A creation endpoint may accept POST.
- A read-only endpoint may reject modification methods.

The local training server has predefined routes and does not implement a complete REST API. Treat these requests as method behavior comparisons, not proof of a fully implemented API.

---

## 10. Investigating the Allow Header

The `Allow` response header can provide information about supported methods.

Example:

```http
HTTP/1.1 405 Method Not Allowed
Allow: GET, HEAD, OPTIONS
```

Inspect the header manually:

```bash
curl -i -X OPTIONS http://127.0.0.1:8000/api/status
```

You can also inspect response headers using:

```bash
curl -sS -D - -o /dev/null \
  -X OPTIONS \
  http://127.0.0.1:8000/api/status
```

### What Should You Look For?

- Is an `Allow` header present?
- Which methods are listed?
- Does the response status agree with the advertised methods?
- Does the behavior differ across endpoints?

### Important Considerations

- An OPTIONS response is not guaranteed to contain an `Allow` header.
- A server may advertise methods without implementing them correctly.
- An application may enforce additional authorization checks.
- A method listed in `Allow` is not necessarily available to every user.

Treat the header as evidence to investigate, not as complete proof of application functionality.

---

## 11. Understanding Method Restrictions

Applications can restrict HTTP methods at different layers:

- Web server configuration.
- Reverse proxy configuration.
- Application routing.
- Middleware.
- Authorization policies.
- Endpoint-specific logic.

For example, a reverse proxy might reject a method before the request reaches the application.

This means that the response may describe the behavior of an intermediary rather than the application itself.

### Example Responses

```http
HTTP/1.1 405 Method Not Allowed
```

```http
HTTP/1.1 403 Forbidden
```

```http
HTTP/1.1 501 Not Implemented
```

These responses have different meanings.

Do not classify all three as evidence that a method is unsupported.

---

## 12. Matching and Filtering Results

Method fuzzing can produce different response types.

Use FFUF's matching and filtering options to organize results.

### Match All Status Codes

```bash
ffuf \
  -w wordlists/http-methods.txt:METHOD \
  -u http://127.0.0.1:8000/api/status \
  -X METHOD \
  -mc all
```

### Match Selected Status Codes

```bash
ffuf \
  -w wordlists/http-methods.txt:METHOD \
  -u http://127.0.0.1:8000/api/status \
  -X METHOD \
  -mc 200,204,301,302,401,403,405,501
```

### Filter a Known Response Size

Suppose your baseline response size is 1200 bytes.

```bash
ffuf \
  -w wordlists/http-methods.txt:METHOD \
  -u http://127.0.0.1:8000/api/status \
  -X METHOD \
  -mc all \
  -fs 1200
```

The response size is illustrative. Measure the actual baseline before filtering.

### Important Considerations

- HEAD responses may have no body.
- Different methods may generate different response headers.
- A different status code does not automatically mean a method is supported.
- Filtering can remove meaningful responses.
- Inspect the original output before drawing conclusions.

---

## 13. Manual Verification with curl

Suppose FFUF reports that OPTIONS produces an interesting response.

Repeat the request manually:

```bash
curl -i -X OPTIONS \
  http://127.0.0.1:8000/api/status
```

Suppose another method produces a different status code.

Verify it separately:

```bash
curl -i -X HEAD \
  http://127.0.0.1:8000/api/status
```

### Verification Checklist

1. Is the response reproducible?
2. Is the HTTP method actually being sent?
3. Does the response contain an `Allow` header?
4. Is the status code consistent?
5. Does the response originate from the application or an intermediary?
6. Does the method perform the expected operation?
7. Does the behavior require authentication or authorization?

### Safety Reminder

Do not use PUT, PATCH, or DELETE against production resources unless the assessment explicitly authorizes the operation and a safe test resource is available.

This lab does not require modifying or deleting any resources.

---

## 14. Saving Method Fuzzing Results

Save the results in JSON format:

```bash
ffuf \
  -w wordlists/http-methods.txt:METHOD \
  -u http://127.0.0.1:8000/api/status \
  -X METHOD \
  -mc all \
  -o results/http-method-fuzzing.json \
  -of json
```

Inspect the output.

**Linux:**

```bash
cat results/http-method-fuzzing.json
```

**Windows PowerShell:**

```powershell
Get-Content results/http-method-fuzzing.json
```

### Documenting Findings

| Endpoint | Method | Status | Allow Header | Observation |
|---|---|---|---|---|
| `/api/status` | GET | Actual value | Actual value | Record behavior |
| `/api/status` | HEAD | Actual value | Actual value | Record behavior |
| `/api/status` | OPTIONS | Actual value | Actual value | Record behavior |
| `/api/users` | GET | Actual value | Actual value | Record behavior |

Replace example values with your actual observations.

Avoid reporting a method as supported solely because the server returned a response.

---

## 15. Common Mistakes

| Mistake | Why It Is a Problem | Recommended Action |
|---|---|---|
| Using `FUZZ` incorrectly in `-X` | The method may not be replaced as intended. | Use a matching custom keyword. |
| Forgetting `-mc all` | Some status codes may be excluded from the results. | Match all responses during initial investigation. |
| Treating 405 as a server failure | It has a specific method-related meaning. | Inspect the Allow header. |
| Treating 403 as unsupported | Access may be restricted by authorization. | Investigate the response context. |
| Ignoring HEAD behavior | HEAD normally has no response body. | Compare headers and status codes. |
| Assuming OPTIONS always lists methods | The response may not include Allow. | Inspect actual headers. |
| Assuming all endpoints support the same methods | Method support may vary by resource. | Test endpoints separately. |
| Using destructive methods carelessly | Data may be modified or deleted. | Use non-destructive testing and authorized test resources. |
| Treating a response as proof of functionality | A proxy or middleware may have generated it. | Verify the application behavior. |
| Skipping manual verification | False positives may be reported as discoveries. | Repeat candidate requests with curl. |

---

## 16. Practical Exercises

Complete these exercises using the local training environment.

### Exercise 1 — Inspect GET

Run:

```bash
curl -i -X GET http://127.0.0.1:8000/api/status
```

Tasks:

- Record the HTTP status.
- Inspect response headers.
- Inspect the response body.
- Explain the purpose of GET.

### Exercise 2 — Inspect HEAD

Run:

```bash
curl -I http://127.0.0.1:8000/api/status
```

Tasks:

- Record the HTTP status.
- Compare the headers with GET.
- Explain why the response body is not returned.

### Exercise 3 — Inspect OPTIONS

Run:

```bash
curl -i -X OPTIONS http://127.0.0.1:8000/api/status
```

Tasks:

- Check for an Allow header.
- Record the advertised methods if present.
- Explain why OPTIONS is useful during method investigation.

### Exercise 4 — Create the Method Wordlist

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

Tasks:

- Explain the purpose of each method.
- Identify which methods are safe.
- Identify which methods are idempotent.

### Exercise 5 — Perform HTTP Method Fuzzing

Run:

```bash
ffuf \
  -w wordlists/http-methods.txt:METHOD \
  -u http://127.0.0.1:8000/api/status \
  -X METHOD \
  -mc all
```

Tasks:

- Identify the custom keyword.
- Record the response status for each method.
- Compare response sizes.
- Explain the differences between GET and HEAD.

### Exercise 6 — Compare API Endpoints

Run:

```bash
ffuf \
  -w wordlists/http-methods.txt:METHOD \
  -u http://127.0.0.1:8000/api/users \
  -X METHOD \
  -mc all
```

Repeat against:

```bash
ffuf \
  -w wordlists/http-methods.txt:METHOD \
  -u http://127.0.0.1:8000/api/products \
  -X METHOD \
  -mc all
```

Tasks:

- Compare the results.
- Identify differences between endpoints.
- Explain why method support can vary by resource.

### Exercise 7 — Inspect the Allow Header

Run:

```bash
curl -sS -D - -o /dev/null \
  -X OPTIONS \
  http://127.0.0.1:8000/api/status
```

Tasks:

- Identify the response status.
- Check whether Allow is present.
- Record the advertised methods.
- Explain why the header is useful.

### Exercise 8 — Save Results

Run:

```bash
ffuf \
  -w wordlists/http-methods.txt:METHOD \
  -u http://127.0.0.1:8000/api/status \
  -X METHOD \
  -mc all \
  -o results/http-method-fuzzing.json \
  -of json
```

Tasks:

- Verify that the JSON file was created.
- Inspect the results.
- Document response differences.
- Manually verify any interesting observations.

---

## 17. Knowledge Check

Answer these questions before continuing.

**Q1.** What is the purpose of an HTTP method?

**Q2.** What is the difference between GET and POST?

**Q3.** What is the difference between PUT and PATCH?

**Q4.** What does the HEAD method return?

**Q5.** What is the purpose of OPTIONS?

**Q6.** What does HTTP 405 mean?

**Q7.** What does the Allow response header indicate?

**Q8.** What is the difference between safe and idempotent methods?

**Q9.** Why can method support differ between endpoints?

**Q10.** Why is HTTP 403 not sufficient evidence that a method is unsupported?

**Q11.** Why should destructive methods be tested cautiously?

**Q12.** How can FFUF fuzz HTTP methods using custom keywords?

---

## 18. Completion Checklist

- [ ] Started the local training server.
- [ ] Verified the target URL.
- [ ] Reviewed common HTTP methods.
- [ ] Understood safe and idempotent methods.
- [ ] Reviewed HTTP status codes.
- [ ] Understood the Allow response header.
- [ ] Created `wordlists/http-methods.txt`.
- [ ] Tested GET manually.
- [ ] Tested HEAD manually.
- [ ] Tested OPTIONS manually.
- [ ] Established a baseline.
- [ ] Used FFUF to fuzz HTTP methods.
- [ ] Compared multiple endpoints.
- [ ] Applied matching and filtering.
- [ ] Verified candidate responses with curl.
- [ ] Saved JSON output.
- [ ] Documented observations.
- [ ] Completed practical exercises.
- [ ] Completed the knowledge check.

---

## 19. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 09 | Virtual Host Discovery | Introduces Host-header fuzzing. |
| Lab 12 | Header Fuzzing | Covers HTTP request headers. |
| Lab 13 | Cookie Fuzzing | Covers cookie value fuzzing. |
| Lab 14 | POST Body Fuzzing | Covers POST request bodies. |
| Lab 15 | JSON Request Fuzzing | Covers JSON request structures. |
| Lab 17 | Authentication Fuzzing | Investigates authentication-related request behavior. |
| Lab 22 | Advanced Matching and Filtering | Develops response analysis techniques. |

---

## 20. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [MDN — HTTP Request Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)
- [MDN — Allow Header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Allow)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 16 — HTTP Method Fuzzing<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>