# Final Exam — Section 01: Fundamentals

## FFUF Master Academy

**Exam Section:** 01 — Fundamentals  
**Topic:** FFUF Fundamentals  
**Difficulty:** Beginner to Intermediate  
**Question Count:** 20  
**Assessment Type:** Multiple Choice, True / False, and Practical Scenarios

---

## Section 1 — Multiple Choice

**Instructions:** Select the single best answer for each question.

### Question 1

What is the primary purpose of FFUF?

A. To automatically exploit discovered web vulnerabilities.

B. To perform fast web fuzzing by replacing predefined input positions with supplied values.

C. To replace a web browser during manual testing.

D. To automatically identify and patch vulnerable web applications.

### Question 2

Which command correctly performs basic directory discovery against a local training application?

A.

```bash
ffuf -u http://127.0.0.1:8000/FUZZ
```

B.

```bash
ffuf -w directories.txt -u http://127.0.0.1:8000/FUZZ
```

C.

```bash
ffuf -w http://127.0.0.1:8000/FUZZ -u directories.txt
```

D.

```bash
ffuf -d directories.txt -u http://127.0.0.1:8000/
```

### Question 3

What happens when FFUF encounters the `FUZZ` keyword in a configured input position?

A. It automatically detects the application's authentication mechanism.

B. It replaces the keyword with values from the configured input source.

C. It removes the keyword from the request.

D. It converts the URL into a regular expression.

### Question 4

A scan produces hundreds of HTTP 200 responses. What should the tester do first?

A. Assume all discovered paths are valid.

B. Increase concurrency until the responses become more diverse.

C. Inspect response characteristics and compare them against baseline behavior.

D. Immediately classify all responses as security findings.

### Question 5

Which statement best describes the relationship between HTTP status codes and discovered resources?

A. Every HTTP 200 response represents a real file or directory.

B. HTTP 403 always means that the resource does not exist.

C. HTTP status codes provide useful response information but must be interpreted in context.

D. HTTP 404 responses always indicate that the server is malfunctioning.

### Question 6

Which option is used to match specific HTTP status codes?

A. `-fc`

B. `-mc`

C. `-fs`

D. `-fw`

### Question 7

What is the purpose of a response filter?

A. To remove unwanted responses from the displayed results according to specified criteria.

B. To modify the target application's source code.

C. To automatically bypass authentication.

D. To increase the number of words in the wordlist.

### Question 8

A tester wants to exclude responses with a body size of 1,250 bytes. Which option is appropriate?

A. `-mc 1250`

B. `-fc 1250`

C. `-fs 1250`

D. `-fw 1250`

### Question 9

Why is a baseline request useful before performing a fuzzing operation?

A. It guarantees that every discovered endpoint is valid.

B. It helps identify normal application behavior so unusual responses can be distinguished.

C. It disables HTTP redirects.

D. It automatically selects the correct wordlist.

### Question 10

Which statement about wordlists is correct?

A. Larger wordlists are always better, regardless of the assessment objective.

B. Wordlists should be selected according to the target, technology, and discovery objective.

C. FFUF only supports wordlists containing numeric values.

D. A wordlist cannot contain file extensions.

### Question 11

Which command correctly uses a custom file extension during directory and file discovery?

A.

```bash
ffuf -w directories.txt -u http://127.0.0.1:8000/FUZZ -e .php,.txt
```

B.

```bash
ffuf -w directories.txt -u http://127.0.0.1:8000/FUZZ -mc .php,.txt
```

C.

```bash
ffuf -w directories.txt -u http://127.0.0.1:8000/FUZZ -fs .php,.txt
```

D.

```bash
ffuf -w directories.txt -u http://127.0.0.1:8000/FUZZ -rate .php,.txt
```

### Question 12

What is the most appropriate response when a target begins returning HTTP 429 responses?

A. Increase the request rate.

B. Ignore the responses and continue at the same speed.

C. Reduce request pressure, investigate the response, and respect the target's rate limits.

D. Automatically switch to an unrelated target.

### Question 13

Which statement best describes the difference between matching and filtering?

A. Matching selects responses that satisfy specified conditions, while filtering excludes responses that satisfy specified conditions.

B. Matching and filtering are always identical.

C. Matching only works with HTTP headers, while filtering only works with URLs.

D. Filtering automatically validates discovered vulnerabilities.

### Question 14

Why should a tester avoid interpreting response size as definitive proof that a resource exists?

A. Response size is always identical for every HTTP request.

B. Applications may return similar-sized custom error pages, redirects, or fallback responses.

C. FFUF cannot measure response sizes.

D. HTTP responses do not contain bodies.

### Question 15

Which statement represents the most reliable FFUF workflow?

A. Execute a scan with maximum concurrency, export the results, and report every response.

B. Select a target, execute fuzzing, and ignore unexpected responses.

C. Confirm scope, establish a baseline, select suitable inputs, execute controlled fuzzing, analyze responses, and verify interesting results.

D. Use only HTTP 200 responses and assume all other statuses are irrelevant.

---

## Section 2 — True or False

**Instructions:** Mark each statement as True or False.

### Question 16

FFUF can replace the `FUZZ` keyword with values supplied by a wordlist.

- True
- False

### Question 17

An HTTP 200 response always proves that the requested resource exists as a real application endpoint.

- True
- False

### Question 18

A baseline request can help identify default application responses and reduce false positives.

- True
- False

### Question 19

Response matching and filtering are interchangeable options that always produce identical results.

- True
- False

### Question 20

A successful FFUF execution is sufficient evidence to classify every discovered result as a confirmed security finding.

- True
- False

---

## Section 3 — Practical Scenarios

**Instructions:** Read each scenario carefully. Provide the requested commands, explanations, and reasoning.

### Question 21 — Basic Directory Discovery

You are performing an authorized assessment of a local training application.

Target:

```text
http://127.0.0.1:8000/
```

Wordlist:

```text
directories.txt
```

**Tasks:**

1. Write a complete FFUF command that performs directory discovery.
2. Explain the purpose of `-w`.
3. Explain why `FUZZ` is included in the URL.
4. Describe what happens during the fuzzing process.

### Question 22 — Baseline and False Positive Analysis

During a directory discovery exercise, you receive the following results:

| Requested Path | HTTP Status | Response Size |
|---|---:|---:|
| `/admin` | 200 | 2,450 |
| `/dashboard` | 200 | 2,450 |
| `/random-test-path` | 200 | 2,450 |
| `/login` | 200 | 1,180 |
| `/api/status` | 200 | 860 |

**Tasks:**

1. Identify which results require additional investigation.
2. Explain why `/random-test-path` is suspicious.
3. Describe how a baseline request can help interpret these results.
4. Explain how you would verify whether `/admin` and `/dashboard` are meaningful resources.
5. Explain why HTTP 200 alone is insufficient evidence.

### Question 23 — Matching and Filtering

You are testing a local training application and want to understand how response matching and filtering affect results.

**Tasks:**

1. Write a command that matches HTTP 200 responses.
2. Write a command that filters HTTP 404 responses.
3. Explain the difference between `-mc` and `-fc`.
4. Explain why applying filters without understanding baseline behavior can hide useful information.

### Question 24 — File Extension Discovery

You want to discover files with `.php`, `.txt`, and `.bak` extensions in an authorized local training environment.

Target:

```text
http://127.0.0.1:8000/FUZZ
```

Wordlist:

```text
files.txt
```

**Tasks:**

1. Write the complete FFUF command.
2. Explain the purpose of `-e`.
3. Describe why testing multiple extensions can improve discovery.
4. Explain why an extension-based response still requires verification.

### Question 25 — Fundamentals Assessment Workflow

You have been asked to perform a controlled discovery exercise against a local web application.

The assessment must use:

- An explicitly authorized local target.
- A suitable wordlist.
- A baseline request.
- Controlled fuzzing.
- Response analysis.
- False-positive investigation.
- Manual verification.
- Structured documentation of the results.

**Tasks:**

1. Describe the preparation steps before running FFUF.
2. Explain how you would establish a baseline.
3. Write a basic FFUF command using the target and a wordlist.
4. Explain how you would identify potentially interesting responses.
5. Describe how you would investigate false positives.
6. Explain how you would document the results.
7. Explain why discovered paths should not automatically be reported as vulnerabilities.

---

## Assessment Notes

- Select only one answer for each multiple-choice question.
- Answer every True / False question.
- Practical responses must include both technical implementation and reasoning.
- Commands must remain within the explicitly authorized local training environment.
- Practical answers should explain the purpose of relevant options rather than only presenting commands.
- Unsupported assumptions about target behavior should be identified as assumptions.

**End of Final Exam — Section 01: Fundamentals**