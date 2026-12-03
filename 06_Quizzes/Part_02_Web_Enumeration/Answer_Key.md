# Answer Key — Quiz 02: Web Enumeration

## FFUF Master Academy

**Part:** 02 — Web Enumeration  
**Assessment:** Quiz 02  
**Total Questions:** 25  
**Passing Score:** 70%

---

## Important Notes

This document contains the official answer key and explanations for Quiz 02.

Students should complete `Quiz_02.md` before reviewing this document.

The answer key is divided into three sections:

1. Multiple Choice
2. True / False
3. Practical Scenarios

Equivalent technically correct explanations and valid command variations should receive credit.

---

# Section 1 — Multiple Choice Answers

### Question 1

**Correct Answer: B — To identify accessible resources, endpoints, and application behavior.**

**Explanation:**

Web enumeration is the process of systematically identifying resources and functionality exposed by a web application.

Typical enumeration objectives include:

- Discovering directories and files.
- Identifying alternative virtual hosts.
- Finding API endpoints.
- Identifying application behavior.
- Understanding response patterns.
- Building an inventory of accessible resources.

Enumeration is an information-gathering activity. A discovered resource is not automatically a vulnerability.

### Question 2

**Correct Answer: A**

```bash
ffuf -w directories.txt -u http://127.0.0.1:8000/FUZZ
```

**Explanation:**

This command performs basic directory discovery.

- `-w directories.txt`: Loads the directory wordlist.
- `-u`: Defines the target URL.
- `FUZZ`: Identifies where FFUF inserts each directory name.

For example, a wordlist entry named `admin` produces a request to:

```text
http://127.0.0.1:8000/admin
```

### Question 3

**Correct Answer: B — To test whether resources with particular file extensions are accessible.**

**Explanation:**

File extension fuzzing helps identify resources that may use different file formats.

Examples include:

- `.php`
- `.txt`
- `.html`
- `.bak`
- `.json`
- `.config`

The objective is to test relevant filename and extension combinations.

A discovered filename must still be manually verified.

### Question 4

**Correct Answer: A — `-e`**

**Explanation:**

The `-e` option specifies extensions to append to the FUZZ input.

Example:

```bash
ffuf -w files.txt -u http://127.0.0.1:8000/FUZZ -e .txt,.php,.bak
```

This allows FFUF to test extension variations for each wordlist entry.

### Question 5

**Correct Answer: B**

```bash
-e .php,.txt,.bak
```

**Explanation:**

The extension values should include their leading dots.

This configuration tests the supplied extensions against the FUZZ input.

For example, a wordlist entry named `config` can generate variations such as:

```text
config.php
config.txt
config.bak
```

### Question 6

**Correct Answer: A — Identifying alternative hostnames served by the same web server.**

**Explanation:**

Virtual host enumeration investigates whether a server responds differently to different hostnames.

A web server can host multiple websites or applications using the same IP address.

The server may use the requested hostname to determine which application or virtual host should handle the request.

### Question 7

**Correct Answer: C — `Host`**

**Explanation:**

The HTTP Host header identifies the hostname requested by the client.

Example:

```http
Host: admin.example.test
```

A web server can use this header to select the appropriate virtual host.

### Question 8

**Correct Answer: A**

```bash
-H "Host: FUZZ"
```

**Explanation:**

The `-H` option supplies an HTTP header.

When the header contains `FUZZ`, FFUF can replace it with values from a wordlist.

Example command:

```bash
ffuf -w vhosts.txt -u http://127.0.0.1:8000/ -H "Host: FUZZ"
```

This constructs requests with different Host header values.

### Question 9

**Correct Answer: B — A web server may route requests based on the HTTP Host header even when multiple hostnames resolve to the same IP address.**

**Explanation:**

DNS resolution and virtual host routing are related but separate mechanisms.

DNS resolves hostnames to IP addresses.

HTTP virtual host routing can use the Host header to decide which application should respond.

Consequently, multiple hostnames can resolve to the same server address while producing different HTTP responses.

### Question 10

**Correct Answer: B — To associate a hostname and port with a specific IP address for a request.**

**Explanation:**

The `curl --resolve` option provides a hostname-to-IP mapping for a specific request.

Example:

```bash
curl --resolve admin.example.test:80:127.0.0.1 http://admin.example.test/
```

This directs the request for `admin.example.test` on port 80 to `127.0.0.1`.

It is useful when testing hostname-based routing without changing the system-wide DNS configuration.

### Question 11

**Correct Answer: B — A specific URL or route through which an API exposes functionality or resources.**

**Explanation:**

An API endpoint is an address through which a client interacts with an API.

Examples:

```text
/api/users
/api/products
/api/status
```

Endpoints may expose resources, operations, or application functionality.

### Question 12

**Correct Answer: A**

```text
http://127.0.0.1:8000/api/users
```

**Explanation:**

This is a complete URL containing an API route.

The other choices are incomplete URLs or request fragments rather than complete API endpoint addresses.

### Question 13

**Correct Answer: B — The endpoint may implement different operations depending on the HTTP method.**

**Explanation:**

An endpoint may support different operations through different HTTP methods.

For example, an API could use:

- GET to retrieve a resource.
- POST to create or process data.
- PATCH to partially update a resource.
- DELETE to remove a resource.

Actual behavior depends on the API implementation.

An endpoint does not necessarily support every HTTP method.

### Question 14

**Correct Answer: C — Establish a baseline and investigate response content and behavior.**

**Explanation:**

Identical response measurements can indicate generic application responses or fallback behavior.

Useful comparisons include:

- HTTP status code.
- Response size.
- Word count.
- Line count.
- Response headers.
- Response body.
- Redirect behavior.

The purpose is to distinguish meaningful results from false positives.

### Question 15

**Correct Answer: C — Enumeration results require interpretation and manual verification.**

**Explanation:**

Enumeration identifies potentially interesting resources.

It does not automatically establish that a resource is valid, sensitive, or vulnerable.

Manual verification helps confirm:

- Whether the resource exists.
- Whether the response contains meaningful application content.
- Whether the endpoint behaves as expected.
- Whether the result is simply a generic response.

---

# Section 2 — True or False Answers

### Question 16

**Correct Answer: True**

**Explanation:**

Not every application resource is linked from visible navigation menus.

Directory and file enumeration can identify resources that are accessible through direct requests but are not discoverable through ordinary browsing.

### Question 17

**Correct Answer: False**

**Explanation:**

Multiple virtual hosts can share the same IP address.

The web server can distinguish requests using the hostname supplied in the HTTP Host header.

A separate IP address is not required for every virtual host.

### Question 18

**Correct Answer: True**

**Explanation:**

The Host header can influence virtual host selection.

A server configured with multiple virtual hosts may return different application content depending on the requested hostname.

### Question 19

**Correct Answer: False**

**Explanation:**

HTTP 200 indicates a successful HTTP response, not necessarily a valid API operation.

A server may return HTTP 200 for:

- Generic fallback responses.
- Error messages generated by the application.
- Default pages.
- Responses that do not contain the expected API data.

Response content and behavior must be examined.

### Question 20

**Correct Answer: True**

**Explanation:**

Testing different HTTP methods can reveal method-dependent endpoint behavior.

For example, a route may respond to GET but reject POST.

The observed behavior should be documented and verified rather than interpreted as proof of a vulnerability.

---

# Section 3 — Practical Scenario Answers

## Question 21 — File Discovery

**Expected Answer:**

```bash
ffuf -w files.txt -u http://127.0.0.1:8000/FUZZ -e .txt,.php,.bak
```

**Explanation:**

The command performs file discovery using three extensions.

- `-w files.txt`: Loads the filename wordlist.
- `-u`: Defines the local training application.
- `FUZZ`: Identifies the filename insertion position.
- `-e`: Appends the requested extensions.

For a wordlist entry named `config`, FFUF can test extension variations such as:

```text
config.txt
config.php
config.bak
```

**Scoring Criteria:**

| Requirement | Points |
|---|---:|
| Correct wordlist | 1 |
| Correct target URL | 1 |
| Correct FUZZ position | 1 |
| Correct extension option and values | 2 |
| **Total** | **5** |

Equivalent valid commands are acceptable.

## Question 22 — Virtual Host Discovery

**Expected Answer:**

```bash
ffuf -w vhosts.txt -u http://127.0.0.1:8000/ -H "Host: FUZZ"
```

**Explanation:**

The command places each wordlist entry in the HTTP Host header.

- `-w vhosts.txt`: Loads possible hostname values.
- `-u`: Defines the HTTP request destination.
- `-H`: Adds the Host header.
- `FUZZ`: Identifies the hostname insertion position.

This example demonstrates Host-header fuzzing against the local training server.

**Important Limitation:**

The local training application does not provide meaningful Host-header-based virtual host routing.

The command demonstrates request construction and FFUF syntax. It should not be interpreted as proof that a virtual host will be discovered in this environment.

**Scoring Criteria:**

| Requirement | Points |
|---|---:|
| Correct wordlist | 1 |
| Valid request destination | 1 |
| Correct Host header | 2 |
| Correct FUZZ placement | 1 |
| **Total** | **5** |

## Question 23 — API Endpoint Discovery

**Expected Answer:**

```bash
ffuf -w api-endpoints.txt -u http://127.0.0.1:8000/api/FUZZ
```

**Explanation:**

The command tests potential endpoint names under the `/api/` prefix.

For example, wordlist entries such as:

```text
users
products
orders
status
health
```

produce requests such as:

```text
http://127.0.0.1:8000/api/users
http://127.0.0.1:8000/api/products
http://127.0.0.1:8000/api/orders
```

A matching response is only an initial observation. Each interesting endpoint should be verified.

**Scoring Criteria:**

| Requirement | Points |
|---|---:|
| Correct wordlist | 1 |
| Correct local target | 1 |
| Correct `/api/` prefix | 1 |
| Correct FUZZ position | 1 |
| **Total** | **4** |

## Question 24 — Analyzing Virtual Host Results

**Expected Answer:**

### 1. Which result appears different?

The `api` result appears different.

Its response measurements are:

```text
Status: 200
Size: 860
Words: 75
Lines: 22
```

The other two results have:

```text
Status: 200
Size: 1250
Words: 120
Lines: 35
```

The different measurements make `api` an interesting candidate for further investigation.

### 2. Why might admin and dev return identical measurements?

Possible explanations include:

- Both requests return the same default page.
- The server uses a generic fallback response.
- Both hostnames are routed to the same application.
- The server ignores the supplied Host header.
- Both requests genuinely produce identical content.

Response measurements alone cannot distinguish these possibilities.

### 3. Does the api result prove that a separate API virtual host exists?

**No.**

The different response size suggests that the response differs, but it does not prove that a separate virtual host exists.

Further investigation is necessary.

The response could represent a different page, a fallback response, an application error, or another server behavior.

### 4. Describe one appropriate verification method.

One approach is to manually send a request using the candidate hostname in the Host header.

For example:

```bash
curl -i -H "Host: api" http://127.0.0.1:8000/
```

Compare the result with a baseline request:

```bash
curl -i http://127.0.0.1:8000/
```

Investigate:

- Status codes.
- Response headers.
- Response bodies.
- Redirect behavior.
- Application-specific content.

**Scoring Criteria:**

| Requirement | Points |
|---|---:|
| Identifies `api` as the different result | 1 |
| Provides plausible explanations for identical measurements | 2 |
| Correctly rejects the claim that a separate virtual host is proven | 2 |
| Describes a valid manual verification method | 2 |
| **Total** | **7** |

Equivalent technically correct explanations are acceptable.

## Question 25 — Enumeration Strategy

**Expected Answer:**

A reasonable enumeration workflow should proceed in stages.

### 1. Initial Application Reconnaissance

Begin by understanding the application.

Identify:

- The target URL.
- Accessible pages.
- Application behavior.
- Common response patterns.
- Redirect behavior.
- Relevant application paths.

Establish a baseline before starting larger fuzzing exercises.

This helps distinguish normal application behavior from unusual responses.

### 2. Directory and File Discovery

Use relevant wordlists to identify accessible directories and files.

Example:

```bash
ffuf -w directories.txt -u http://127.0.0.1:8000/FUZZ
```

File discovery can also test selected extensions:

```bash
ffuf -w files.txt -u http://127.0.0.1:8000/FUZZ -e .txt,.php,.bak
```

Select wordlists according to the application and testing objective.

### 3. Virtual Host Discovery

Use Host-header fuzzing when the environment and authorization permit it.

Example:

```bash
ffuf -w vhosts.txt -u http://127.0.0.1:8000/ -H "Host: FUZZ"
```

Compare responses to determine whether different hostnames produce meaningful behavior changes.

A different response measurement is an observation, not proof of a separate virtual host.

### 4. API Endpoint Discovery

Use an API-focused wordlist against an identified API prefix.

Example:

```bash
ffuf -w api-endpoints.txt -u http://127.0.0.1:8000/api/FUZZ
```

Investigate interesting responses and determine whether they represent actual API resources.

### 5. Baseline Comparison and False-Positive Reduction

Compare candidate responses against known baseline behavior.

Useful measurements include:

- Status code.
- Response size.
- Word count.
- Line count.
- Response headers.
- Response body.
- Redirect behavior.

Use appropriate FFUF matchers and filters when useful, but do not rely exclusively on response measurements.

### 6. Manual Verification and Evidence Collection

Manually investigate interesting results.

For example:

```bash
curl -i http://127.0.0.1:8000/api/status
```

Document:

- The target and scope.
- The wordlist used.
- The command executed.
- Relevant response measurements.
- Manual verification results.
- Any limitations or uncertainties.

Do not label a candidate as a confirmed finding until sufficient evidence supports that conclusion.

**Scoring Criteria:**

| Requirement | Points |
|---|---:|
| Initial reconnaissance | 2 |
| Directory and file discovery | 2 |
| Virtual host discovery | 2 |
| API endpoint discovery | 2 |
| Baseline and false-positive reduction | 2 |
| Manual verification and evidence | 2 |
| **Total** | **12** |

Full credit requires a coherent workflow and a reasonable explanation of each stage.

---

# Scoring Summary

| Section | Questions | Maximum Points |
|---|---:|---:|
| Multiple Choice | 1–15 | 15 |
| True / False | 16–20 | 5 |
| Practical Scenarios | 21–25 | 33 |
| **Total** | **25** | **53** |

## Score Calculation

\[
\text{Score} =
\frac{\text{Points Earned}}{53}
\times 100
\]

**Passing Score:** 70%

The minimum passing result is 38 points out of 53.

### Performance Levels

| Score | Result |
|---|---|
| 90–100% | Excellent |
| 80–89% | Strong |
| 70–79% | Pass |
| Below 70% | Review Required |

---

# Review Recommendations

Use the following table to identify topics that need further study.

| Topic | Related Questions |
|---|---|
| Web enumeration fundamentals | 1, 15 |
| Directory and file discovery | 2–5, 16, 21 |
| Virtual host enumeration | 6–10, 17–18, 22, 24 |
| API endpoint discovery | 11–13, 19, 23 |
| HTTP response interpretation | 14, 19, 24 |
| Manual verification | 14–15, 19, 24–25 |
| Enumeration workflow | 25 |

---

# Instructor Notes

- Accept equivalent commands when they use valid FFUF syntax and satisfy the requested behavior.
- Do not award full credit for commands that omit required wordlists, target URLs, or FUZZ positions.
- For virtual host questions, distinguish Host-header request construction from actual virtual host routing.
- Do not treat a different response size as proof of a valid hostname or resource.
- For API questions, distinguish endpoint discovery from confirming application functionality.
- For Question 25, evaluate the reasoning and ordering of the workflow rather than requiring identical wording.
- Keep the local training environment's limitations explicit when reviewing practical answers.

---

**End of Answer Key — Quiz 02: Web Enumeration**