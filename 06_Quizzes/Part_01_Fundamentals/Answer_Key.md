# Answer Key — Quiz 01: FFUF Fundamentals

## FFUF Master Academy

**Part:** 01 — Fundamentals  
**Assessment:** Quiz 01  
**Total Questions:** 25  
**Passing Score:** 70%

---

## Important Notes

This document contains the official answer key and explanations for Quiz 01.

Students should complete `Quiz_01.md` before reviewing this document.

The answer key is divided into three sections:

1. Multiple Choice
2. True / False
3. Practical Scenarios

Practical answers may use different wording or equivalent valid commands. Award credit based on technical correctness and whether the required concepts are demonstrated.

---

# Section 1 — Multiple Choice Answers

### Question 1

**Correct Answer: B — To perform web fuzzing by sending requests with varying input values.**

**Explanation:**

FFUF is a web fuzzing tool. It sends HTTP requests while replacing designated input positions with values from a wordlist or another input source.

It can be used for:

- Directory and file discovery.
- Virtual host discovery.
- Parameter discovery.
- Request data fuzzing.
- Header-based fuzzing.
- API endpoint discovery.

FFUF does not automatically exploit every vulnerability it encounters. Its primary role is to help identify interesting application behavior through controlled input variation.

### Question 2

**Correct Answer: C — Fuzz Faster U Fool.**

**Explanation:**

FFUF stands for Fuzz Faster U Fool.

It is a command-line web fuzzing tool designed for flexible and efficient HTTP request fuzzing.

### Question 3

**Correct Answer: B — `-u`**

**Explanation:**

The `-u` option specifies the target URL.

Example:

```bash
ffuf -u http://127.0.0.1:8000/FUZZ -w directories.txt
```

Here, FFUF sends requests to the specified local application.

### Question 4

**Correct Answer: A — `-w`**

**Explanation:**

The `-w` option specifies a wordlist.

Example:

```bash
ffuf -w directories.txt -u http://127.0.0.1:8000/FUZZ
```

FFUF reads values from the wordlist and uses them at the fuzzing position.

### Question 5

**Correct Answer: B — It marks the position where FFUF inserts each input value.**

**Explanation:**

`FUZZ` is a special keyword recognized by FFUF.

For example:

```text
http://127.0.0.1:8000/FUZZ
```

If the wordlist contains:

```text
admin
login
dashboard
```

FFUF constructs requests using these values:

```text
http://127.0.0.1:8000/admin
http://127.0.0.1:8000/login
http://127.0.0.1:8000/dashboard
```

The keyword can also be used in other request positions, including headers, request bodies, and parameters.

### Question 6

**Correct Answer: A**

```bash
ffuf -w directories.txt -u http://127.0.0.1:8000/FUZZ
```

**Explanation:**

The command uses the correct FFUF options:

- `-w` specifies the wordlist.
- `-u` specifies the target URL.
- `FUZZ` identifies the location where each wordlist entry is inserted.

The other options either use incorrect argument placement or unsupported option names.

### Question 7

**Correct Answer: B — Matchers select responses to display, while filters exclude responses from the results.**

**Explanation:**

Matchers and filters have different purposes.

- Matchers determine which responses qualify for inclusion.
- Filters remove responses based on specified characteristics.

Examples:

```bash
-mc 200
```

Matches HTTP status code 200.

```bash
-fc 404
```

Filters out HTTP status code 404.

Understanding this distinction is essential for interpreting FFUF results correctly.

### Question 8

**Correct Answer: C — HTTP response status codes to match.**

**Explanation:**

The `-mc` option specifies HTTP status codes that FFUF should match.

Example:

```bash
-mc 200,301
```

This selects responses with status codes 200 and 301.

### Question 9

**Correct Answer: A — Filters responses based on HTTP status codes.**

**Explanation:**

The `-fc` option excludes responses with specified HTTP status codes.

Example:

```bash
-fc 404
```

This filters out responses returning HTTP 404.

Filtering does not prove that the remaining responses are valid resources. Manual verification is still required.

### Question 10

**Correct Answer: B — It helps distinguish ordinary application responses from potentially interesting results.**

**Explanation:**

A baseline establishes how the application normally responds to known or nonexistent resources.

For example, if nonexistent paths consistently return:

```text
Status: 200
Size: 1250
Words: 120
Lines: 35
```

A fuzzing result with the same measurements may be a generic fallback page rather than a real resource.

Baseline analysis helps reduce false positives.

### Question 11

**Correct Answer: C — GET**

**Explanation:**

GET is commonly used to retrieve resources from a web application.

Other methods have different purposes:

- POST: Submit data or request processing.
- PATCH: Partially modify a resource.
- DELETE: Request resource deletion.

Actual application behavior depends on the server implementation.

### Question 12

**Correct Answer: A — `-H`**

**Explanation:**

The `-H` option adds an HTTP header to requests.

Example:

```bash
-H "User-Agent: FFUF-Training"
```

Multiple headers can be supplied using multiple `-H` options.

### Question 13

**Correct Answer: B — FFUF sends up to 100 requests, subject to execution limits and request processing.**

**Explanation:**

With one FUZZ position and a wordlist containing 100 entries, FFUF generates one input variation for each entry.

Under normal conditions, this results in 100 fuzzing requests.

Actual execution may be affected by:

- Time limits.
- Connection failures.
- Server availability.
- Request processing errors.
- Other configured execution constraints.

### Question 14

**Correct Answer: C — It indicates a successful HTTP response, but the content still needs verification.**

**Explanation:**

HTTP 200 means the server returned a successful response according to HTTP semantics.

However, a response with status 200 does not necessarily represent a valid or distinct application resource.

Some applications return HTTP 200 for:

- Generic error pages.
- Login redirects implemented through application logic.
- Soft 404 pages.
- Default fallback responses.

Always inspect the response content and behavior.

### Question 15

**Correct Answer: B — Confirm authorization, define the permitted scope, and choose controlled request settings.**

**Explanation:**

Responsible fuzzing begins before the first request is sent.

Important considerations include:

- Written authorization or a clearly permitted testing environment.
- Explicit target scope.
- Appropriate wordlist selection.
- Controlled request rate and concurrency.
- Monitoring application behavior.
- Defined stopping conditions.

Uncontrolled fuzzing can create unnecessary load and operational problems.

---

# Section 2 — True / False Answers

### Question 16

**Correct Answer: True**

**Explanation:**

FFUF replaces the `FUZZ` keyword with input values supplied through the configured wordlist or input source.

### Question 17

**Correct Answer: False**

**Explanation:**

HTTP 403 means the server understood the request but refuses to fulfill it.

It does not establish that the resource does not exist.

A resource may exist while access is restricted.

### Question 18

**Correct Answer: True**

**Explanation:**

Filters can remove responses that match specified characteristics.

For example:

```bash
-fc 404
```

removes responses with HTTP status code 404.

### Question 19

**Correct Answer: False**

**Explanation:**

A larger wordlist is not automatically better.

Large wordlists may:

- Increase scan duration.
- Generate unnecessary traffic.
- Produce more noise.
- Increase the number of irrelevant results.
- Make manual verification more difficult.

Wordlist selection should be based on the application, testing objective, and authorized scope.

### Question 20

**Correct Answer: True**

**Explanation:**

FFUF results are observations, not final conclusions.

Interesting responses should be investigated manually to determine whether they represent meaningful application resources or expected behavior.

---

# Section 3 — Practical Scenario Answers

## Question 21 — Basic Directory Discovery

**Expected Answer:**

```bash
ffuf -w directories.txt -u http://127.0.0.1:8000/FUZZ
```

**Explanation:**

The command performs basic directory discovery against the local training application.

- `-w directories.txt`: Loads the directory wordlist.
- `-u`: Defines the target URL.
- `FUZZ`: Marks the directory-name insertion point.

**Scoring Criteria:**

| Requirement | Points |
|---|---:|
| Correct `-w` option and wordlist | 1 |
| Correct `-u` target | 1 |
| Correct FUZZ placement | 1 |
| **Total** | **3** |

Equivalent valid command formatting is acceptable.

## Question 22 — HTTP Status Code Matching

**Expected Answer:**

```bash
-mc 200,301
```

**Explanation:**

The `-mc` option specifies the HTTP response status codes to match.

The example selects responses with status codes 200 and 301.

**Scoring Criteria:**

| Requirement | Points |
|---|---:|
| Correct matcher option: `-mc` | 1 |
| Correct values: `200,301` | 1 |
| **Total** | **2** |

## Question 23 — Response Filtering

**Expected Answer:**

```bash
-fc 404
```

**Explanation:**

The `-fc` option filters responses based on HTTP status codes.

In this example, responses with status code 404 are excluded from the displayed results.

**Scoring Criteria:**

| Requirement | Points |
|---|---:|
| Correct filter option: `-fc` | 1 |
| Correct status code: `404` | 1 |
| **Total** | **2** |

## Question 24 — Understanding a Result

**Expected Answer:**

### 1. Which result appears to differ?

The `login` result appears different because its response size is 860 bytes, while the other two results have a size of 1250 bytes.

It also has different word and line counts.

### 2. Why might admin and dashboard produce identical measurements?

Possible explanations include:

- Both paths return the same generic response.
- The application uses a fallback page.
- Both paths are handled by the same application route.
- The server returns a standard response for nonexistent paths.
- The endpoints genuinely return identical content.

Identical measurements alone cannot determine which explanation is correct.

### 3. What additional step should be performed?

Manually inspect the responses.

For example:

```bash
curl -i http://127.0.0.1:8000/admin
```

```bash
curl -i http://127.0.0.1:8000/dashboard
```

Compare:

- HTTP status codes.
- Response headers.
- Response bodies.
- Redirect behavior.
- Application-specific content.

The goal is to determine whether the paths represent meaningful, distinct resources.

**Scoring Criteria:**

| Requirement | Points |
|---|---:|
| Identifies `login` as the different result | 1 |
| Provides a plausible explanation for identical measurements | 2 |
| Recommends manual response inspection | 1 |
| Identifies useful response details to compare | 1 |
| **Total** | **5** |

Equivalent technically correct explanations are acceptable.

## Question 25 — Safe Fuzzing Configuration

**Expected Answer:**

A good answer should cover at least the following considerations.

### 1. Authorization and Target Scope

Confirm that the application is explicitly authorized for testing.

For this exercise, the permitted target is:

```text
http://127.0.0.1:8000
```

Do not expand the scan to unrelated hosts, external systems, or unapproved services.

### 2. Wordlist Selection

Choose a wordlist appropriate for the testing objective.

For basic directory discovery, a small and relevant list is preferable to an unnecessarily large general-purpose list.

### 3. Request Rate and Concurrency

Use controlled request settings.

FFUF provides options such as:

- `-rate`: Controls the maximum number of requests per second.
- `-t`: Controls the number of concurrent threads.

The settings should be appropriate for the target environment and its capacity.

### 4. Result Verification

Do not assume that every matching response represents a valid resource.

Investigate interesting results manually by examining response content, headers, status codes, and redirect behavior.

### 5. Monitoring and Stopping Conditions

Monitor the application during the exercise.

Stop or reduce activity if unexpected problems occur, including:

- Application instability.
- Excessive response latency.
- Unexpected server errors.
- Unusual resource consumption.
- Activity outside the authorized scope.

### 6. Evidence and Documentation

Record relevant information such as:

- Target URL.
- Wordlist used.
- FFUF command.
- Date and time.
- Request settings.
- Relevant findings.
- Verification results.

**Scoring Criteria:**

| Requirement | Points |
|---|---:|
| Authorization and scope | 2 |
| Appropriate wordlist selection | 1 |
| Rate or concurrency considerations | 1 |
| Result verification | 1 |
| Monitoring or stopping conditions | 1 |
| **Total** | **6** |

Full credit requires a technically sound explanation. Merely listing terms without explaining their purpose should receive partial credit.

---

# Scoring Summary

| Section | Questions | Maximum Points |
|---|---:|---:|
| Multiple Choice | 1–15 | 15 |
| True / False | 16–20 | 5 |
| Practical Scenarios | 21–25 | 18 |
| **Total** | **25** | **38** |

## Score Calculation

Use the following formula:

\[
\text{Score} =
\frac{\text{Points Earned}}{38}
\times 100
\]

**Passing Score:** 70%

The minimum passing result is 27 points out of 38.

### Performance Levels

| Score | Result |
|---|---|
| 90–100% | Excellent |
| 80–89% | Strong |
| 70–79% | Pass |
| Below 70% | Review Required |

---

# Review Recommendations

Students should revisit the corresponding fundamentals when they miss questions in these areas:

| Topic | Related Questions |
|---|---|
| FFUF purpose and terminology | 1–2 |
| Command-line fundamentals | 3–6 |
| Matchers and filters | 7–9, 22–23 |
| Baseline analysis | 10, 24 |
| HTTP fundamentals | 11–12, 14, 17 |
| Wordlists and request generation | 13, 19 |
| Responsible fuzzing | 15, 25 |
| Manual verification | 20, 24–25 |

---

## Instructor Notes

- Accept equivalent commands when they use valid FFUF syntax and achieve the requested behavior.
- Do not award full credit for a command that contains the right option but targets an unauthorized or incorrect URL.
- For explanation questions, evaluate technical understanding rather than exact wording.
- For Question 24, identical response measurements must not be treated as proof of identical content.
- For Question 25, reward practical operational reasoning, not simply the repetition of safety terminology.

The answer key should remain separate from the student-facing quiz.

---

**End of Answer Key — Quiz 01: FFUF Fundamentals**