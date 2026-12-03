# Quiz 05 — Real-World FFUF Scenarios

## FFUF Master Academy

**Part:** 05 — Real-World  
**Assessment Type:** Knowledge and Practical Reasoning  
**Difficulty:** Intermediate to Advanced  
**Recommended Time:** 50–60 minutes  
**Total Questions:** 25  
**Passing Score:** 70%

---

## Instructions

- Read every scenario carefully.
- Select one answer for each multiple-choice question.
- Mark each True/False statement accurately.
- Provide clear reasoning for practical scenarios.
- Use only authorized targets and environments.
- Do not interpret an HTTP response code as proof of a vulnerability.
- Do not perform destructive tests or unauthorized authentication testing.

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

You are beginning an authorized web application assessment. What should you establish before running FFUF?

A. The largest available wordlist  
B. The assessment scope and authorization  
C. The highest possible thread count  
D. A list of every known vulnerability

### Question 2

During directory discovery, FFUF reports several paths with HTTP 200 responses.

What should you do next?

A. Assume every path is a valid resource.  
B. Immediately report every path as a vulnerability.  
C. Inspect the responses and compare them with baseline behavior.  
D. Increase the thread count until the results stop changing.

### Question 3

An application returns the same response body for both existing and nonexistent paths.

What is the most appropriate approach?

A. Treat every HTTP 200 response as valid.  
B. Establish a baseline and identify response characteristics that distinguish meaningful results.  
C. Disable all matchers and filters permanently.  
D. Stop analyzing responses.

### Question 4

You discover a potentially interesting administrative endpoint.

What is the most appropriate next action?

A. Attempt to modify production data.  
B. Test unauthorized access immediately.  
C. Record the finding and perform only authorized, non-destructive verification.  
D. Run every available wordlist against the endpoint.

### Question 5

Why should a tester avoid using an unnecessarily large wordlist during an initial assessment?

A. Large wordlists cannot find valid paths.  
B. They can increase request volume, noise, and execution time.  
C. FFUF cannot process large files.  
D. They disable response filtering.

### Question 6

You are assessing an application with several known API routes.

Which approach is generally most useful for discovering additional API resources?

A. Use a relevant API endpoint wordlist and an appropriate FUZZ position.  
B. Only fuzz image extensions.  
C. Disable all response analysis.  
D. Use random HTTP methods without a testing objective.

### Question 7

A scan returns a large number of responses with identical sizes and similar bodies.

What is a likely explanation?

A. Every response represents a separate valid resource.  
B. The application may be returning a common fallback response.  
C. The server has automatically authenticated every request.  
D. The responses prove that the application is vulnerable.

### Question 8

Why is manual verification important after FFUF identifies an interesting result?

A. FFUF cannot send HTTP requests.  
B. Automated discovery results may contain false positives or ambiguous responses.  
C. Manual verification automatically fixes application vulnerabilities.  
D. It removes the need for authorization.

### Question 9

During an authorized assessment, the application begins returning HTTP 429 responses.

What does this status code commonly indicate?

A. The resource was permanently deleted.  
B. The server is requesting that the client reduce its request rate.  
C. The endpoint is always accessible.  
D. The server has returned a successful login.

### Question 10

What is the most appropriate response when an authorized test begins affecting application availability?

A. Increase concurrency.  
B. Ignore the service impact.  
C. Stop or reduce the test activity and follow the agreed assessment procedure.  
D. Switch to a larger wordlist.

### Question 11

You have discovered a path that returns HTTP 302.

What should you examine before drawing a conclusion?

A. Only the response size.  
B. The redirect destination, headers, and resulting application behavior.  
C. Only the number of threads.  
D. The filename of the wordlist.

### Question 12

What is the main benefit of documenting the exact FFUF command used during an assessment?

A. It guarantees that every finding is exploitable.  
B. It makes the test reproducible and supports result verification.  
C. It removes the need for response analysis.  
D. It automatically generates a complete security report.

### Question 13

You find a configuration-related filename during discovery.

What is the most appropriate interpretation?

A. Its presence automatically proves sensitive information disclosure.  
B. It is a potential finding that requires authorized verification of exposure and impact.  
C. It proves remote code execution.  
D. It should always be deleted immediately.

### Question 14

Which information is most useful when documenting a discovered endpoint?

A. Only the endpoint name.  
B. The exact URL, request context, response behavior, verification evidence, and impact where established.  
C. Only the HTTP status code.  
D. The number of wordlist entries.

### Question 15

What best describes a responsible real-world FFUF workflow?

A. Run the largest wordlist with maximum concurrency and report all results.  
B. Define scope, establish a baseline, perform controlled discovery, analyze responses, verify findings, and document evidence.  
C. Focus only on HTTP 200 responses.  
D. Ignore application behavior and rely entirely on automated output.

---

# Section 2 — True or False

Write **True** or **False** for each statement.

### Question 16

An HTTP 200 response always proves that a requested resource exists.

### Question 17

A baseline helps identify normal application response behavior and can improve result interpretation.

### Question 18

A discovered administrative path is automatically a confirmed security vulnerability.

### Question 19

Request volume and application stability should be considered during an authorized assessment.

### Question 20

A reproducible FFUF command and supporting response evidence improve the quality of an assessment report.

---

# Section 3 — Practical Scenarios

All command examples in this section use the authorized local training application:

```text
http://127.0.0.1:8000
```

The exercises focus on assessment methodology and command construction. The local application contains predefined routes and does not necessarily simulate every behavior found in production systems.

### Question 21 — Initial Discovery Workflow

You have received authorization to assess the local training application.

Write an FFUF command that:

- Uses `directories.txt`.
- Targets the local application.
- Fuzzes directory names.
- Uses a controlled thread count of 5.
- Limits the request rate to 10 requests per second.

Then describe three steps you would take before interpreting the results as confirmed endpoints.

### Question 22 — False Positive Investigation

During a directory discovery exercise, you observe:

| Candidate | Status | Response Size |
|---|---:|---:|
| `/admin` | 200 | 1250 |
| `/dashboard` | 200 | 1250 |
| `/unknown` | 200 | 1250 |
| `/random-path` | 200 | 1250 |

Explain:

1. Why these results may represent a false-positive pattern.
2. How you would establish a baseline.
3. Which response characteristics you would compare.
4. Why the status code alone is insufficient.

### Question 23 — API Discovery

You want to discover API endpoints on the local training application.

Write an FFUF command that:

- Uses `api-endpoints.txt`.
- Targets `/api/FUZZ`.
- Uses a thread count of 5.
- Limits the request rate to 10 requests per second.

Then explain how you would distinguish a meaningful API endpoint from a generic fallback response.

### Question 24 — Investigating a Potential Finding

During an authorized assessment, FFUF identifies a path that appears to expose a configuration-related resource.

Describe a safe verification process.

Your answer must include:

- How you would preserve the original request and response evidence.
- What you would inspect in the response.
- How you would determine whether the resource exposes sensitive information.
- How you would avoid modifying or disrupting the application.
- What information should be included in the assessment report.

Do not attempt to retrieve or disclose real credentials or secrets.

### Question 25 — Complete Real-World Assessment Strategy

You are responsible for performing a controlled FFUF assessment of a web application.

Design a complete workflow covering:

1. Scope and authorization.
2. Initial reconnaissance.
3. Baseline identification.
4. Directory and file discovery.
5. API endpoint discovery.
6. Request rate and concurrency control.
7. False-positive analysis.
8. Manual verification.
9. Evidence collection.
10. Reporting and cleanup.

For each stage, explain its purpose and identify at least one potential mistake that a tester should avoid.

Your workflow must prioritize application stability, reproducibility, and responsible testing.

---

# Completion Checklist

Before submitting your answers, verify that you can:

- [ ] Define an authorized assessment scope.
- [ ] Establish a useful response baseline.
- [ ] Perform controlled directory discovery.
- [ ] Discover API endpoints using relevant wordlists.
- [ ] Recognize common false-positive patterns.
- [ ] Interpret HTTP status codes carefully.
- [ ] Investigate redirects and response differences.
- [ ] Control request rate and concurrency.
- [ ] Verify potential findings safely.
- [ ] Preserve reproducible evidence.
- [ ] Document findings accurately.
- [ ] Explain the limitations of automated discovery.

---

## Assessment Information

| Result | Interpretation |
|---|---|
| 90–100% | Excellent assessment methodology |
| 80–89% | Strong practical understanding |
| 70–79% | Passing — review weaker areas |
| Below 70% | Review Part 05 before continuing |

**Passing Score:** 70%

A passing result indicates that you understand the expected real-world assessment workflow. It does not replace authorization, professional judgment, or hands-on experience.

---

**End of Quiz 05 — Real-World FFUF Scenarios**