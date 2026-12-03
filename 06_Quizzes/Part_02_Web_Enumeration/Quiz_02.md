# Quiz 02 — Web Enumeration

## FFUF Master Academy

**Part:** 02 — Web Enumeration  
**Assessment Type:** Knowledge and Practical Reasoning  
**Difficulty:** Beginner to Intermediate  
**Recommended Time:** 40–50 minutes  
**Total Questions:** 25  
**Passing Score:** 70%

---

## Instructions

- Read each question carefully before answering.
- Select only one answer for multiple-choice questions unless otherwise stated.
- Provide short technical explanations where requested.
- Practical questions should be answered with valid FFUF commands or clear technical reasoning.
- Do not consult the answer key while completing this quiz.
- Use only authorized environments for practical exercises.

### Question Distribution

| Type | Questions |
|---|---:|
| Multiple Choice | 15 |
| True / False | 5 |
| Practical Scenarios | 5 |
| **Total** | **25** |

---

# Section 1 — Multiple Choice

### Question 1

What is the primary objective of web enumeration?

A. To modify the source code of a web application  
B. To identify accessible resources, endpoints, and application behavior  
C. To automatically exploit discovered vulnerabilities  
D. To retrieve database credentials from every web server

### Question 2

Which FFUF command performs basic directory discovery?

A.
```bash
ffuf -w directories.txt -u http://127.0.0.1:8000/FUZZ
```

B.
```bash
ffuf -w directories.txt -u http://127.0.0.1:8000
```

C.
```bash
ffuf -d directories.txt -u http://127.0.0.1:8000/FUZZ
```

D.
```bash
ffuf -w http://127.0.0.1:8000/FUZZ
```

### Question 3

What is the main purpose of using file extensions during directory and file discovery?

A. To encrypt the HTTP response  
B. To test whether resources with particular file extensions are accessible  
C. To change the server's operating system  
D. To disable HTTP redirects

### Question 4

Which FFUF option allows you to append extensions to the FUZZ input?

A. `-e`  
B. `-x`  
C. `-ext`  
D. `-f`

### Question 5

You want to discover files using the extensions `.php`, `.txt`, and `.bak`.

Which command fragment is appropriate?

A.
```bash
-e php,txt,bak
```

B.
```bash
-e .php,.txt,.bak
```

C.
```bash
-fc .php,.txt,.bak
```

D.
```bash
-mc .php,.txt,.bak
```

### Question 6

What is virtual host enumeration primarily used for?

A. Identifying alternative hostnames served by the same web server  
B. Finding open TCP ports on a remote machine  
C. Recovering deleted database records  
D. Enumerating local operating system users

### Question 7

Which HTTP header is commonly used to specify the hostname requested by a client?

A. `Authorization`  
B. `Content-Type`  
C. `Host`  
D. `Accept-Encoding`

### Question 8

Which command fragment is appropriate for fuzzing the HTTP Host header with FFUF?

A.
```bash
-H "Host: FUZZ"
```

B.
```bash
-u "Host: FUZZ"
```

C.
```bash
-d "Host: FUZZ"
```

D.
```bash
-X "Host: FUZZ"
```

### Question 9

Why can DNS resolution be insufficient when testing virtual hosts?

A. DNS cannot resolve any hostname containing a subdomain.  
B. A web server may route requests based on the HTTP Host header even when multiple hostnames resolve to the same IP address.  
C. DNS resolution automatically disables HTTP.  
D. DNS records always reveal every virtual host configured on a server.

### Question 10

What is the purpose of the `curl --resolve` option?

A. To replace the response body with a custom value  
B. To associate a hostname and port with a specific IP address for a request  
C. To bypass all HTTP authentication mechanisms  
D. To enumerate every DNS record automatically

### Question 11

What is an API endpoint?

A. A physical network interface  
B. A specific URL or route through which an API exposes functionality or resources  
C. A type of password hash  
D. A firewall rule

### Question 12

Which URL is an example of an API endpoint?

A.
```text
http://127.0.0.1:8000/api/users
```

B.
```text
127.0.0.1:8000
```

C.
```text
Host: api
```

D.
```text
FUZZ/api
```

### Question 13

Why might an API return different responses for different HTTP methods on the same endpoint?

A. HTTP methods are always ignored by APIs.  
B. The endpoint may implement different operations depending on the HTTP method.  
C. Every method automatically creates a new endpoint.  
D. HTTP methods only affect DNS resolution.

### Question 14

Which approach is most appropriate when an FFUF scan returns many responses with identical sizes?

A. Assume every result is a valid endpoint.  
B. Immediately increase the wordlist size.  
C. Establish a baseline and investigate response content and behavior.  
D. Ignore all HTTP response headers.

### Question 15

Which statement about web enumeration is correct?

A. A discovered URL is always an exploitable vulnerability.  
B. HTTP 200 always confirms that an endpoint contains useful application functionality.  
C. Enumeration results require interpretation and manual verification.  
D. A large wordlist guarantees complete coverage of an application.

---

# Section 2 — True or False

Write **True** or **False** for each statement.

### Question 16

Directory and file enumeration can reveal resources that are not linked from the application's visible navigation.

### Question 17

A virtual host must always have a separate IP address from every other virtual host on the same server.

### Question 18

The HTTP Host header can influence which virtual host responds to a request.

### Question 19

An API endpoint that returns HTTP 200 is automatically confirmed to be a valid and functional API operation.

### Question 20

Testing an endpoint with different HTTP methods can help identify method-dependent application behavior.

---

# Section 3 — Practical Scenarios

All practical examples in this section use the authorized local training environment:

```text
http://127.0.0.1:8000
```

Do not substitute external or unauthorized targets.

### Question 21 — File Discovery

You have a wordlist named `files.txt`.

Write an FFUF command that:

- Uses `files.txt`.
- Targets the local training application.
- Tests the following extensions: `.txt`, `.php`, and `.bak`.
- Uses `FUZZ` as the insertion point.

### Question 22 — Virtual Host Discovery

You have a wordlist named `vhosts.txt`.

Write an FFUF command that:

- Uses `vhosts.txt`.
- Sends requests to the local training server.
- Places each wordlist entry in the HTTP `Host` header.
- Uses a valid URL as the request destination.

### Question 23 — API Endpoint Discovery

You have a wordlist named `api-endpoints.txt`.

Write an FFUF command that tests possible API endpoints under the `/api/` prefix.

Your command must use the wordlist and place `FUZZ` in the endpoint path.

### Question 24 — Analyzing Virtual Host Results

Consider the following hypothetical FFUF output:

```text
admin       [Status: 200, Size: 1250, Words: 120, Lines: 35]
dev         [Status: 200, Size: 1250, Words: 120, Lines: 35]
api         [Status: 200, Size: 860, Words: 75, Lines: 22]
```

Answer the following:

1. Which result appears different based on response measurements?
2. Why might `admin` and `dev` return identical measurements?
3. Does the `api` result prove that a separate API virtual host exists?
4. Describe one appropriate method for manually verifying an interesting virtual host result.

### Question 25 — Enumeration Strategy

You are asked to enumerate an authorized web application with FFUF.

Describe a reasonable enumeration workflow that includes:

1. Initial application reconnaissance.
2. Directory and file discovery.
3. Virtual host discovery.
4. API endpoint discovery.
5. Baseline comparison and false-positive reduction.
6. Manual verification and evidence collection.

Your explanation should identify why each stage is useful and how you would avoid treating unverified responses as confirmed findings.

---

# Completion Checklist

Before submitting your answers, verify that you can:

- [ ] Explain the purpose of web enumeration.
- [ ] Perform basic directory discovery.
- [ ] Understand file extension fuzzing.
- [ ] Explain virtual host enumeration.
- [ ] Use the HTTP Host header in a fuzzing request.
- [ ] Explain why DNS and virtual host discovery are different.
- [ ] Understand the purpose of `curl --resolve`.
- [ ] Identify API endpoints.
- [ ] Explain method-dependent API behavior.
- [ ] Recognize false positives in enumeration results.
- [ ] Describe a structured enumeration workflow.
- [ ] Explain why manual verification is necessary.

---

## Assessment Information

| Result | Interpretation |
|---|---|
| 90–100% | Excellent understanding |
| 80–89% | Strong understanding |
| 70–79% | Passing — review weaker areas |
| Below 70% | Review Part 02 before continuing |

**Passing Score:** 70%

A passing result indicates that you understand the expected web enumeration concepts. It does not establish that every practical technique has been mastered.

---

**End of Quiz 02 — Web Enumeration**