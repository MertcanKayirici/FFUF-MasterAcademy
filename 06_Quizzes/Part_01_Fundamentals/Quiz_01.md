# Quiz 01 — FFUF Fundamentals

## FFUF Master Academy

**Part:** 01 — Fundamentals  
**Assessment Type:** Knowledge and Practical Reasoning  
**Difficulty:** Beginner  
**Recommended Time:** 30–40 minutes  
**Total Questions:** 25  
**Passing Score:** 70%

---

## Instructions

- Read each question carefully before selecting or writing your answer.
- Unless otherwise stated, select only one answer for multiple-choice questions.
- Some questions require short explanations or command interpretation.
- Practical questions are designed to evaluate your understanding of FFUF behavior, not your ability to memorize commands.
- Do not use the answer key while completing the quiz.
- Record your answers separately.

### Question Types

| Type | Questions |
|---|---:|
| Multiple Choice | 15 |
| True / False | 5 |
| Practical Scenarios | 5 |
| **Total** | **25** |

---

# Section 1 — Multiple Choice

### Question 1

What is the primary purpose of FFUF?

A. To exploit vulnerabilities automatically  
B. To perform web fuzzing by sending requests with varying input values  
C. To scan network ports and identify running services  
D. To crack password hashes

### Question 2

What does the name FFUF stand for?

A. Fast File Upload Framework  
B. Flexible File Utility Framework  
C. Fuzz Faster U Fool  
D. Fast URL Finder

### Question 3

Which command-line option specifies the target URL?

A. `-w`  
B. `-u`  
C. `-H`  
D. `-X`

### Question 4

Which option specifies the wordlist used during fuzzing?

A. `-w`  
B. `-u`  
C. `-o`  
D. `-mc`

### Question 5

What is the purpose of the `FUZZ` keyword?

A. It identifies the HTTP response status code.  
B. It marks the position where FFUF inserts each input value.  
C. It enables automatic vulnerability exploitation.  
D. It filters duplicate responses.

### Question 6

Which command correctly performs basic directory discovery against an authorized web application?

A.
```bash
ffuf -w directories.txt -u http://127.0.0.1:8000/FUZZ
```

B.
```bash
ffuf -u directories.txt -w http://127.0.0.1:8000
```

C.
```bash
ffuf -w http://127.0.0.1:8000/FUZZ
```

D.
```bash
ffuf -url http://127.0.0.1:8000/FUZZ -wordlist directories.txt
```

### Question 7

What is the main difference between a matcher and a filter?

A. Matchers modify requests, while filters modify wordlists.  
B. Matchers select responses to display, while filters exclude responses from the results.  
C. Matchers and filters perform exactly the same operation.  
D. Filters are used only for POST requests.

### Question 8

What does the `-mc` option control?

A. HTTP request method  
B. Maximum number of concurrent requests  
C. HTTP response status codes to match  
D. Output file format

### Question 9

What does the `-fc` option do?

A. Filters responses based on HTTP status codes  
B. Filters requests based on their method  
C. Changes the HTTP response code  
D. Enables response caching

### Question 10

Why is establishing a baseline response useful before fuzzing?

A. It automatically identifies every vulnerability.  
B. It helps distinguish ordinary application responses from potentially interesting results.  
C. It disables unwanted HTTP status codes.  
D. It guarantees that every discovered path exists.

### Question 11

Which HTTP method is normally used to retrieve a resource?

A. POST  
B. PATCH  
C. GET  
D. DELETE

### Question 12

Which command-line option allows you to specify an HTTP header?

A. `-H`  
B. `-h`  
C. `-X`  
D. `-d`

### Question 13

What happens when FFUF uses a wordlist containing 100 entries with one FUZZ position?

A. FFUF sends exactly one request.  
B. FFUF sends up to 100 requests, subject to execution limits and request processing.  
C. FFUF sends 10,000 requests automatically.  
D. FFUF ignores the wordlist.

### Question 14

Which statement about HTTP status code 200 is correct?

A. It always means the discovered endpoint is a valid administrative page.  
B. It proves that the endpoint contains a vulnerability.  
C. It indicates a successful HTTP response, but the content still needs verification.  
D. It means the server rejected the request.

### Question 15

Which practice is most appropriate before running FFUF against a web application?

A. Use the largest wordlist available without restrictions.  
B. Confirm authorization, define the permitted scope, and choose controlled request settings.  
C. Disable all server-side logging.  
D. Ignore unexpected application behavior.

---

# Section 2 — True or False

Write **True** or **False** for each statement.

### Question 16

FFUF can replace the `FUZZ` keyword with values from a supplied wordlist.

### Question 17

A response with HTTP status code 403 always means the requested resource does not exist.

### Question 18

A filter can help reduce repetitive or irrelevant responses in FFUF output.

### Question 19

Using a larger wordlist always produces better fuzzing results.

### Question 20

A successful FFUF result should be manually investigated before drawing conclusions about the discovered resource.

---

# Section 3 — Practical Scenarios

Provide the requested command or explanation. Assume that all activities take place against the authorized local training application at:

```text
http://127.0.0.1:8000
```

### Question 21 — Basic Directory Discovery

You have a wordlist named `directories.txt`.

Write an FFUF command that:

- Uses `directories.txt`.
- Targets the local training application.
- Tests directory names using the `FUZZ` keyword.

### Question 22 — HTTP Status Code Matching

You want FFUF to display responses with status codes 200 and 301.

Which command-line option should you use?

Write the relevant option and its value.

### Question 23 — Response Filtering

During a fuzzing exercise, you discover that the application returns HTTP 404 for many nonexistent paths.

Write the FFUF option that excludes responses with status code 404.

### Question 24 — Understanding a Result

Consider the following hypothetical output:

```text
admin       [Status: 200, Size: 1250, Words: 120, Lines: 35]
dashboard   [Status: 200, Size: 1250, Words: 120, Lines: 35]
login       [Status: 200, Size: 860, Words: 75, Lines: 22]
```

Answer the following:

1. Which result appears to differ from the other two based on response size?
2. Why might `admin` and `dashboard` produce identical response measurements?
3. What additional step would you perform before concluding that these paths represent valid, distinct resources?

### Question 25 — Safe Fuzzing Configuration

You are preparing a basic fuzzing exercise against the local training application.

Explain at least four considerations you should address before and during the scan.

Your answer should include:

- Authorization and target scope.
- Wordlist selection.
- Request rate or concurrency.
- Result verification or stopping conditions.

---

# Completion Checklist

Before submitting your answers, verify that you can:

- [ ] Explain the purpose of FFUF.
- [ ] Identify the main command-line options.
- [ ] Explain how the `FUZZ` keyword works.
- [ ] Distinguish matchers from filters.
- [ ] Interpret basic HTTP response information.
- [ ] Recognize why baseline responses matter.
- [ ] Explain why HTTP status codes alone are insufficient evidence.
- [ ] Construct a basic directory fuzzing command.
- [ ] Describe safe and authorized fuzzing practices.

---

## Assessment Information

| Result | Interpretation |
|---|---|
| 90–100% | Excellent understanding |
| 80–89% | Strong understanding |
| 70–79% | Passing — review weaker areas |
| Below 70% | Review Part 01 before continuing |

**Passing Score:** 70%

A passing score indicates that you have demonstrated the expected foundational knowledge. It does not replace practical experience or manual verification.

---

**End of Quiz 01 — FFUF Fundamentals**