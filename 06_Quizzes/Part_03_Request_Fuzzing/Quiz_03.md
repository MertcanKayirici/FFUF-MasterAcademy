# Quiz 03 — Request Fuzzing

## FFUF Master Academy

**Part:** 03 — Request Fuzzing  
**Assessment Type:** Knowledge and Practical Reasoning  
**Difficulty:** Intermediate  
**Recommended Time:** 45–55 minutes  
**Total Questions:** 25  
**Passing Score:** 70%

---

## Instructions

- Read each question carefully before answering.
- Select only one answer for multiple-choice questions unless otherwise stated.
- Provide technically accurate explanations for short-answer questions.
- Practical questions must use valid FFUF syntax.
- Do not consult the answer key while completing this quiz.
- All practical examples must remain within the authorized local training environment.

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

What is the primary purpose of request fuzzing?

A. To modify the server's source code  
B. To test how an application responds to variations in HTTP request components  
C. To automatically gain administrative access  
D. To discover physical network cables

### Question 2

Which FFUF option specifies the HTTP request method?

A. `-H`  
B. `-X`  
C. `-d`  
D. `-mc`

### Question 3

Which HTTP method is commonly used to submit data to a server?

A. GET  
B. POST  
C. HEAD  
D. OPTIONS

### Question 4

What is the purpose of the `-d` option in FFUF?

A. To specify the request body data  
B. To define the target hostname  
C. To filter HTTP response sizes  
D. To enable recursive fuzzing

### Question 5

Consider the following URL:

```text
http://127.0.0.1:8000/search?FUZZ=test
```

What is FFUF expected to replace?

A. The hostname  
B. The HTTP method  
C. The query parameter name  
D. The response status code

### Question 6

Which command-line option allows FFUF to supply custom HTTP headers?

A. `-H`  
B. `-X`  
C. `-e`  
D. `-w`

### Question 7

Why might an HTTP header be important during request fuzzing?

A. Headers can influence how an application processes or interprets a request.  
B. Headers always contain the complete application source code.  
C. Headers automatically encrypt every request.  
D. Headers replace the URL entirely.

### Question 8

Which HTTP header commonly indicates the media type of the request body?

A. Host  
B. User-Agent  
C. Content-Type  
D. Accept-Encoding

### Question 9

Which Content-Type value is commonly used when submitting JSON request data?

A. `text/plain`  
B. `application/json`  
C. `image/png`  
D. `application/octet-stream`

### Question 10

What is cookie fuzzing primarily used to investigate?

A. How an application responds to variations in cookie values  
B. How DNS resolves a hostname  
C. How a server stores physical files  
D. How TCP establishes a connection

### Question 11

Which request component is most directly associated with maintaining application session state in many web applications?

A. Cookie  
B. File extension  
C. DNS record  
D. HTTP response size

### Question 12

You provide two wordlists to FFUF without explicitly specifying a different mode.

Which mode is used by default?

A. Sniper  
B. Pitchfork  
C. Clusterbomb  
D. Recursive

### Question 13

What is the main behavior of Clusterbomb mode?

A. It uses corresponding entries from each wordlist in sequence.  
B. It tests combinations of values across the supplied wordlists.  
C. It sends only one request regardless of wordlist size.  
D. It disables all FUZZ positions except the first.

### Question 14

What is the main behavior of Pitchfork mode?

A. It tests every possible combination of all wordlists.  
B. It pairs corresponding entries from multiple wordlists.  
C. It randomly selects values from wordlists.  
D. It uses only the longest wordlist.

### Question 15

Why is it important to establish a baseline before fuzzing request parameters?

A. It guarantees that every parameter is vulnerable.  
B. It helps identify ordinary responses so that unusual behavior can be investigated.  
C. It removes the need for manual verification.  
D. It automatically determines valid credentials.

---

# Section 2 — True or False

Write **True** or **False** for each statement.

### Question 16

FFUF can place the `FUZZ` keyword inside a query parameter value.

### Question 17

The `-d` option can be used to provide request body data when constructing POST requests.

### Question 18

Every HTTP endpoint accepts every HTTP method.

### Question 19

A request with an incorrect Content-Type header may be processed differently by the server.

### Question 20

A response that changes when a cookie value changes automatically proves that the application contains a vulnerability.

---

# Section 3 — Practical Scenarios

All examples in this section use the authorized local training environment:

```text
http://127.0.0.1:8000
```

The questions evaluate request construction and technical reasoning. They do not imply that the local training application implements every possible request-processing behavior.

### Question 21 — GET Parameter Name Fuzzing

You have a wordlist named `parameters.txt`.

Write an FFUF command that:

- Targets `/search`.
- Uses `parameters.txt`.
- Places `FUZZ` in the query parameter name.
- Uses `test` as the query parameter value.

### Question 22 — POST Request Construction

Write an FFUF command that:

- Sends a POST request to `/search`.
- Uses `-d` to supply request body data.
- Places `FUZZ` in the value of a parameter named `query`.
- Sets the Content-Type header to `application/x-www-form-urlencoded`.

### Question 23 — Header Fuzzing

You have a wordlist named `user-agents.txt`.

Write an FFUF command that:

- Targets the local application root.
- Uses the supplied wordlist.
- Places `FUZZ` in the User-Agent header.

### Question 24 — Understanding Multiple Wordlists

You have two wordlists:

`auth-usernames.txt` contains:

```text
admin
test
user
```

`auth-passwords.txt` contains:

```text
password1
password2
password3
password4
```

Answer the following:

1. Which FFUF mode is used by default when multiple wordlists are supplied?
2. How many combinations would Clusterbomb generate with these lists?
3. How many paired requests would Pitchfork generate?
4. What is the difference between these two modes?
5. Why should wordlist combinations not be treated as permission to perform unauthorized credential testing?

### Question 25 — Request Fuzzing Strategy

You are testing an authorized local application and want to investigate how it processes different request components.

Describe a structured request fuzzing workflow that includes:

1. Identifying the target endpoint and supported request method.
2. Establishing a normal request baseline.
3. Testing GET parameter names or values.
4. Testing POST request body values where appropriate.
5. Investigating relevant HTTP headers or cookies.
6. Comparing responses and verifying unusual behavior.
7. Documenting results and operational limitations.

Explain why each stage matters.

---

# Completion Checklist

Before submitting your answers, verify that you can:

- [ ] Explain the purpose of request fuzzing.
- [ ] Identify the HTTP method option in FFUF.
- [ ] Construct GET parameter fuzzing requests.
- [ ] Construct POST requests with request body data.
- [ ] Explain the role of Content-Type.
- [ ] Perform header fuzzing.
- [ ] Explain cookie-based request behavior.
- [ ] Distinguish Clusterbomb and Pitchfork modes.
- [ ] Understand how multiple wordlists affect request generation.
- [ ] Establish and compare request baselines.
- [ ] Explain why manual verification is necessary.
- [ ] Recognize authorization and scope limitations.

---

## Assessment Information

| Result | Interpretation |
|---|---|
| 90–100% | Excellent understanding |
| 80–89% | Strong understanding |
| 70–79% | Passing — review weaker areas |
| Below 70% | Review Part 03 before continuing |

**Passing Score:** 70%

A passing result indicates that you understand the expected request fuzzing concepts. It does not replace practical testing experience or manual verification.

---

**End of Quiz 03 — Request Fuzzing**