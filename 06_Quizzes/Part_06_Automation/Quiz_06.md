# Quiz 06 — FFUF Automation

## FFUF Master Academy

**Part:** 06 — Automation  
**Assessment Type:** Knowledge and Practical Reasoning  
**Difficulty:** Intermediate to Advanced  
**Recommended Time:** 50–60 minutes  
**Total Questions:** 25  
**Passing Score:** 70%

---

## Instructions

- Read each question carefully.
- Select one answer for each multiple-choice question.
- Mark each True/False statement accurately.
- Provide clear reasoning in practical scenarios.
- Use valid FFUF options and shell syntax.
- Keep all practical examples within the authorized local training environment.
- Consider error handling, output validation, and application stability when designing automation.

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

What is the primary purpose of automating an FFUF workflow?

A. To eliminate the need for authorization  
B. To make repetitive and structured testing tasks more consistent and efficient  
C. To guarantee that every discovered endpoint is valid  
D. To bypass all application security controls

### Question 2

Which file format is particularly useful when another program needs to process FFUF results programmatically?

A. JSON  
B. PNG  
C. MP3  
D. DOCX

### Question 3

Which FFUF option specifies an output file?

A. `-output`  
B. `-o`  
C. `-save`  
D. `-file`

### Question 4

Which FFUF option selects the output format?

A. `-of`  
B. `-format`  
C. `-type`  
D. `-export`

### Question 5

Why is JSON output useful in automated workflows?

A. It automatically confirms every finding.  
B. It provides structured data that scripts can parse.  
C. It prevents all request errors.  
D. It replaces the need for manual verification.

### Question 6

What is the main purpose of checking a command's exit status in a shell script?

A. To determine whether the command completed successfully according to its exit status  
B. To identify the HTTP status code of every response  
C. To increase FFUF concurrency  
D. To modify the target application's configuration

### Question 7

Which shell variable commonly stores the exit status of the most recently executed command?

A. `$STATUS_CODE`  
B. `$RESULT`  
C. `$?`  
D. `$EXIT`

### Question 8

Why should an automated FFUF script validate that its input wordlist exists before execution?

A. To guarantee that every wordlist entry is valid.  
B. To prevent avoidable failures caused by missing input files.  
C. To increase the response size.  
D. To disable all FFUF filters.

### Question 9

What is the purpose of a timestamp in an automated scan output filename?

A. To change the HTTP request method  
B. To make scan results easier to identify and organize  
C. To remove duplicate endpoints automatically  
D. To authenticate the scanner

### Question 10

Which approach is most appropriate when a script executes FFUF against multiple authorized targets?

A. Use an unrestricted target list.  
B. Validate targets against the explicitly authorized scope.  
C. Ignore failed requests.  
D. Increase the request rate for every target automatically.

### Question 11

What is the main risk of executing multiple FFUF scans simultaneously without resource controls?

A. Every scan will return identical results.  
B. The combined request volume and resource consumption may become excessive.  
C. FFUF will automatically disable output files.  
D. JSON output will become invalid by default.

### Question 12

Why should an automation script separate scan execution from result analysis?

A. To make it easier to inspect, validate, and reuse scan results  
B. To prevent the application from returning HTTP responses  
C. To eliminate the need for wordlists  
D. To ensure that all results have the same status code

### Question 13

Which practice improves the reliability of an automated scanning workflow?

A. Ignoring command errors  
B. Using fixed assumptions about every target  
C. Validating inputs, recording execution details, and handling failures  
D. Treating every output line as a confirmed vulnerability

### Question 14

What is the purpose of using a controlled delay between automated scan jobs?

A. To increase the number of simultaneous requests  
B. To reduce the chance of overwhelming the target or local resources  
C. To change the wordlist encoding  
D. To bypass application rate limits

### Question 15

Which statement best describes a reliable FFUF automation pipeline?

A. It runs commands without checking their results.  
B. It validates inputs, controls execution, stores structured output, handles errors, and supports result verification.  
C. It automatically exploits every discovered endpoint.  
D. It removes the need for human review.

---

# Section 2 — True or False

Write **True** or **False** for each statement.

### Question 16

JSON output can make FFUF results easier to consume in other scripts and tools.

### Question 17

A successful shell command exit status proves that every discovered endpoint is valid.

### Question 18

Automated scripts should validate input files and target values before starting a scan.

### Question 19

Running many scans simultaneously without considering request limits can negatively affect application stability.

### Question 20

Automating a scan does not remove the need to manually verify potentially interesting findings.

---

# Section 3 — Practical Scenarios

All practical examples use the authorized local training application:

```text
http://127.0.0.1:8000
```

Examples assume a Unix-like shell environment such as Linux or WSL.

The exercises focus on automation structure. They do not claim that the local application implements every behavior demonstrated.

### Question 21 — Structured Output

Write an FFUF command that:

- Uses `directories.txt`.
- Targets the local training application.
- Saves results to `ffuf-results.json`.
- Uses JSON as the output format.

Then explain why structured output is useful in an automated workflow.

### Question 22 — Input Validation

You are writing a Bash script that accepts a wordlist path as its first argument.

Write a short script that:

- Checks whether an argument was provided.
- Checks whether the specified file exists.
- Prints an appropriate error message if validation fails.
- Stops execution when validation fails.
- Prints a confirmation message when validation succeeds.

### Question 23 — Automated Scan Execution

Write a Bash script that:

- Uses `directories.txt`.
- Targets `http://127.0.0.1:8000/FUZZ`.
- Saves results in JSON format.
- Uses a timestamp in the output filename.
- Uses 5 concurrent threads.
- Limits requests to 10 per second.
- Checks FFUF's exit status.
- Reports whether the command completed successfully according to its exit status.

Do not claim that a successful exit status confirms valid endpoints.

### Question 24 — Processing Scan Results

You have an FFUF JSON output file.

Describe how you would build a post-processing step that:

1. Checks whether the output file exists.
2. Confirms that the file contains valid JSON.
3. Extracts the results array.
4. Identifies the URL and status code for each result.
5. Handles an empty results array.
6. Avoids treating every result as a confirmed vulnerability.

You may use Python, `jq`, or another appropriate local processing tool.

### Question 25 — Complete Automation Pipeline

Design a reusable FFUF automation workflow for an authorized assessment.

Your solution must cover:

1. Target scope validation.
2. Wordlist validation.
3. Output directory creation.
4. Timestamped output files.
5. Controlled request rate and concurrency.
6. FFUF execution.
7. Exit-status handling.
8. Structured result storage.
9. Post-processing and result validation.
10. Logging and reporting.
11. Failure handling.
12. Manual verification.

Include a short shell-script example or pseudocode and explain the purpose of each stage.

Your design must not include unrestricted target scanning, credential attacks, destructive testing, or automatic exploitation.

---

# Completion Checklist

Before submitting your answers, verify that you can:

- [ ] Explain the benefits and limitations of automation.
- [ ] Use FFUF output options.
- [ ] Generate JSON output.
- [ ] Validate input files.
- [ ] Check shell command exit statuses.
- [ ] Generate timestamped filenames.
- [ ] Control request rate and concurrency.
- [ ] Handle failed executions.
- [ ] Process structured scan results.
- [ ] Separate execution from result analysis.
- [ ] Build reusable automation scripts.
- [ ] Preserve manual verification and responsible testing.

---

## Assessment Information

| Result | Interpretation |
|---|---|
| 90–100% | Excellent automation understanding |
| 80–89% | Strong automation skills |
| 70–79% | Passing — review weaker areas |
| Below 70% | Review Part 06 before continuing |

**Passing Score:** 70%

A passing result indicates that you understand the expected FFUF automation concepts. It does not replace practical scripting experience, safe testing practices, or manual result verification.

---

**End of Quiz 06 — FFUF Automation**