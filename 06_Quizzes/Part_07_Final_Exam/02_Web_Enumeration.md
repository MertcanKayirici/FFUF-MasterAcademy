# Final Exam — Section 02: Web Enumeration

## FFUF Master Academy

**Exam Section:** 02 — Web Enumeration  
**Topic:** Directory, File, Virtual Host, and API Enumeration  
**Difficulty:** Intermediate  
**Question Count:** 20  
**Assessment Type:** Multiple Choice, True / False, and Practical Scenarios

---

## Section 1 — Multiple Choice

**Instructions:** Select the single best answer for each question.

### Question 1

What is the primary objective of directory enumeration?

A. To modify the server's directory structure.

B. To discover potentially accessible directories and paths by testing candidate names.

C. To retrieve every file stored on the server.

D. To bypass all access-control mechanisms.

### Question 2

Which FFUF command correctly performs directory enumeration against an authorized local application?

A.

```bash
ffuf -w directories.txt -u http://127.0.0.1:8000/FUZZ
```

B.

```bash
ffuf -w http://127.0.0.1:8000/FUZZ -u directories.txt
```

C.

```bash
ffuf -e directories.txt -u http://127.0.0.1:8000/
```

D.

```bash
ffuf -fc directories.txt -u http://127.0.0.1:8000/
```

### Question 3

Why might a tester use a separate wordlist for file enumeration?

A. File enumeration does not require an HTTP connection.

B. File-oriented wordlists can contain names and extensions relevant to file discovery.

C. FFUF automatically converts directory names into valid files.

D. File enumeration always requires authentication.

### Question 4

What is the purpose of the `-e` option in FFUF?

A. To define the HTTP method.

B. To specify file extensions to append to fuzzing inputs.

C. To exclude HTTP status codes.

D. To enable recursive enumeration.

### Question 5

Which statement best describes virtual host enumeration?

A. It discovers DNS records by modifying the local routing table.

B. It tests potential hostnames through HTTP requests to identify different virtual host behavior.

C. It searches for local files on the tester's computer.

D. It automatically discovers every domain registered to an organization.

### Question 6

Which HTTP header is particularly important when testing name-based virtual hosting?

A. `Accept-Encoding`

B. `Content-Length`

C. `Host`

D. `User-Agent`

### Question 7

What is the main difference between DNS enumeration and virtual host enumeration?

A. DNS enumeration resolves names through DNS, while virtual host enumeration tests HTTP host-based application behavior.

B. DNS enumeration uses HTTP, while virtual host enumeration uses only UDP.

C. Both techniques always return identical information.

D. Virtual host enumeration does not require a network connection.

### Question 8

Which FFUF option allows a tester to place a wordlist value into an HTTP header?

A. `-H`

B. `-e`

C. `-recursion`

D. `-maxtime`

### Question 9

Consider the following command:

```bash
ffuf -w vhosts.txt \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ.example.test"
```

What is the purpose of `FUZZ` in this command?

A. It changes the destination IP address.

B. It replaces part of the HTTP Host header with values from the wordlist.

C. It modifies the HTTP response status.

D. It instructs FFUF to resolve every hostname through DNS.

### Question 10

Why can virtual host enumeration produce false positives?

A. Every HTTP server returns a unique response for every hostname.

B. A server may return a default virtual host response for unknown or invalid hostnames.

C. HTTP Host headers cannot be modified.

D. Wordlists cannot contain hostname labels.

### Question 11

Which technique can help distinguish different virtual host responses when testing a service on a known IP address?

A. Comparing response characteristics and testing a known baseline hostname.

B. Ignoring all response differences.

C. Assuming every HTTP 200 response represents a separate virtual host.

D. Increasing the wordlist size without examining results.

### Question 12

What is the main purpose of API endpoint enumeration?

A. To modify API source code.

B. To discover potentially available API routes and endpoints.

C. To generate API authentication tokens automatically.

D. To bypass API authorization checks.

### Question 13

Which wordlist is most appropriate for an API endpoint discovery exercise?

A. A wordlist containing only image filenames.

B. A wordlist containing likely API route names and endpoint paths.

C. A list of unrelated public IP addresses.

D. A list of local operating system processes.

### Question 14

Why should an API endpoint returning HTTP 401 or 403 not automatically be discarded?

A. Such responses may indicate that an endpoint exists but requires authentication or authorization.

B. These status codes prove that the endpoint is vulnerable.

C. These responses always indicate a server error.

D. FFUF cannot process these responses.

### Question 15

Which approach is most reliable when performing web enumeration?

A. Run every available wordlist without examining the results.

B. Use a suitable wordlist, establish baselines, inspect response behavior, and manually verify interesting candidates.

C. Treat every discovered path as a confirmed vulnerability.

D. Ignore HTTP response sizes and status codes entirely.

---

## Section 2 — True or False

**Instructions:** Mark each statement as True or False.

### Question 16

Directory enumeration can help identify application routes and potentially accessible directories.

- True
- False

### Question 17

Virtual host enumeration and DNS enumeration are exactly the same process.

- True
- False

### Question 18

The HTTP `Host` header can influence which virtual host or application configuration responds to a request.

- True
- False

### Question 19

An HTTP 403 response always means that the requested endpoint does not exist.

- True
- False

### Question 20

A default virtual host response can create false positives during virtual host enumeration.

- True
- False

---

## Section 3 — Practical Scenarios

**Instructions:** Provide the requested commands, explanations, and technical reasoning. All exercises must remain within an explicitly authorized environment.

### Question 21 — Directory and File Discovery

You are assessing a local training application.

Target:

```text
http://127.0.0.1:8000/
```

Available wordlists:

```text
directories.txt
files.txt
```

**Tasks:**

1. Write a command for directory enumeration.
2. Write a command for file enumeration using the `files.txt` wordlist.
3. Explain why separate wordlists may be useful.
4. Describe how you would investigate a discovered path that returns HTTP 200.
5. Explain why the response status alone is insufficient to confirm a valid resource.

### Question 22 — Extension-Based Enumeration

You want to test for files with the following extensions:

```text
.php
.txt
.bak
```

Target:

```text
http://127.0.0.1:8000/FUZZ
```

Wordlist:

```text
files.txt
```

**Tasks:**

1. Write a complete FFUF command using all three extensions.
2. Explain how FFUF applies extensions to wordlist entries.
3. Describe why backup-related extensions may be relevant during an authorized assessment.
4. Explain why discovering a filename does not prove that its contents are accessible.
5. Describe how you would verify a potentially interesting result safely.

### Question 23 — Virtual Host Enumeration

You are testing an authorized local virtual host configuration.

Target IP:

```text
127.0.0.1
```

Base hostname:

```text
example.test
```

Wordlist:

```text
vhosts.txt
```

**Tasks:**

1. Write a complete FFUF command that fuzzes the HTTP Host header.
2. Explain the role of the `Host` header.
3. Explain what FFUF replaces when it encounters `FUZZ`.
4. Describe how you would establish a baseline response for an invalid hostname.
5. Explain how you would distinguish a potentially meaningful virtual host from a default response.

### Question 24 — DNS and Virtual Host Differences

During an assessment, a tester discovers a possible hostname that does not resolve through the configured DNS server.

However, the HTTP service at the target IP appears to respond differently when the hostname is supplied in the `Host` header.

**Tasks:**

1. Explain why DNS resolution and HTTP virtual host selection are different mechanisms.
2. Describe why a hostname may be usable in a controlled HTTP test even when it does not resolve through the current DNS configuration.
3. Explain how the tester could direct an HTTP request to a known IP while preserving the intended hostname.
4. Explain the role of `curl --resolve` in this situation.
5. Describe what evidence would support the existence of a distinct virtual host.

### Question 25 — API Endpoint Enumeration

You are performing an authorized API discovery exercise against a local training application.

Target:

```text
http://127.0.0.1:8000/FUZZ
```

Available wordlist:

```text
api-endpoints.txt
```

Example routes known to the training environment include:

```text
/api/status
/api/users
/api/products
/api/search
```

**Tasks:**

1. Write a basic FFUF command for API endpoint enumeration.
2. Explain why an API-specific wordlist is useful.
3. Describe how you would interpret HTTP 200, 401, 403, and 404 responses.
4. Explain how response size and response content can help identify false positives.
5. Describe how you would verify a potentially valid API endpoint without assuming that it is vulnerable.
6. Explain why endpoint discovery and authorization testing are separate activities.

---

## Assessment Notes

- Select only one answer for each multiple-choice question.
- Answer every True / False question.
- Practical responses must include technical commands and explanations.
- Explain the distinction between DNS resolution and HTTP virtual host behavior.
- Consider default responses and other false-positive sources when analyzing results.
- Do not assume that a discovered path is accessible, sensitive, or vulnerable.
- All commands and scenarios must remain within the explicitly authorized testing scope.

**End of Final Exam — Section 02: Web Enumeration**