# Final Exam — Section 04: Advanced Features

## FFUF Master Academy

**Exam Section:** 04 — Advanced Features  
**Topic:** Advanced Fuzzing Techniques and Configuration  
**Difficulty:** Intermediate to Advanced  
**Question Count:** 20  
**Assessment Type:** Multiple Choice, True / False, and Practical Scenarios

---

## Section 1 — Multiple Choice

**Instructions:** Select the single best answer for each question.

### Question 1

What is the primary purpose of recursive fuzzing in FFUF?

A. To automatically exploit discovered vulnerabilities.

B. To continue fuzzing discovered directories or paths according to the configured recursion behavior.

C. To execute multiple unrelated scans simultaneously.

D. To bypass the target application's authentication system.

### Question 2

Which FFUF option enables recursion?

A. `-recursion`

B. `-recursive-mode`

C. `-depth`

D. `-follow`

### Question 3

What does the `-recursion-depth` option control?

A. The number of HTTP headers sent with each request.

B. The maximum recursion depth for recursive fuzzing.

C. The number of wordlists loaded.

D. The maximum response body size.

### Question 4

Why should recursive fuzzing be used carefully?

A. It disables HTTP response filtering.

B. It can significantly increase the number of requests and expand the discovery process.

C. It prevents FFUF from using wordlists.

D. It only works with POST requests.

### Question 5

Which statement correctly describes Sniper mode?

A. It tests combinations of all supplied wordlists.

B. It focuses on one fuzzing position at a time while testing values from the relevant wordlist.

C. It pairs entries from multiple wordlists by index.

D. It disables all fuzzing positions.

### Question 6

Which strategy tests combinations of values from multiple wordlists?

A. Sniper

B. Pitchfork

C. Clusterbomb

D. Calibration

### Question 7

Which strategy pairs corresponding entries from multiple wordlists?

A. Clusterbomb

B. Pitchfork

C. Sniper

D. Recursion

### Question 8

A tester has three fuzzing positions and wants to test each position independently. Which strategy is most appropriate?

A. Sniper

B. Clusterbomb

C. Pitchfork

D. Recursion

### Question 9

What is the purpose of the `-enc` option?

A. To encode selected fuzzing inputs using a specified encoding operation.

B. To encrypt the entire HTTP connection.

C. To encode all response bodies automatically.

D. To bypass TLS certificate validation.

### Question 10

Why might URL encoding be relevant during parameter fuzzing?

A. Some characters have special meanings in URLs and need appropriate encoding.

B. URL encoding changes the target's IP address.

C. URL encoding automatically validates user input.

D. URL encoding disables HTTP response matching.

### Question 11

What is the purpose of FFUF's automatic calibration feature?

A. To automatically discover the application's source code.

B. To help identify baseline response behavior and reduce certain false positives.

C. To guarantee that all discovered endpoints are valid.

D. To increase the maximum request rate.

### Question 12

Which option enables automatic calibration?

A. `-calibrate`

B. `-baseline`

C. `-autofilter`

D. `-response-check`

### Question 13

Why should automatic calibration not be treated as a replacement for manual analysis?

A. Calibration can help identify common response patterns but cannot understand every application-specific behavior.

B. Calibration always removes valid results.

C. Calibration only works with DNS requests.

D. Calibration prevents FFUF from displaying response status codes.

### Question 14

Which option controls the number of concurrent threads?

A. `-rate`

B. `-t`

C. `-maxtime`

D. `-timeout`

### Question 15

Which statement best describes the relationship between request rate and thread count?

A. They are unrelated settings that can never affect each other.

B. Thread count controls concurrency, while request rate limits the number of requests sent over time.

C. Both options only control the output file size.

D. Request rate determines the number of wordlist entries.

---

## Section 2 — True or False

**Instructions:** Mark each statement as True or False.

### Question 16

Recursive fuzzing can help discover resources located inside directories found during an earlier stage.

- True
- False

### Question 17

Clusterbomb and Pitchfork generate the same combinations for multiple wordlists.

- True
- False

### Question 18

URL encoding may be necessary when fuzzing values containing special characters.

- True
- False

### Question 19

Automatic calibration guarantees that every false positive will be eliminated.

- True
- False

### Question 20

Increasing thread count without considering target capacity and request rate can negatively affect the target application.

- True
- False

---

## Section 3 — Practical Scenarios

**Instructions:** Provide complete commands and explanations. All exercises must remain within an explicitly authorized local training environment.

### Question 21 — Recursive Enumeration

You are testing an authorized local application with a known directory structure.

Target:

```text
http://127.0.0.1:8000/FUZZ
```

Wordlist:

```text
directories.txt
```

You want to enable recursive discovery with a maximum depth of 2.

**Tasks:**

1. Write a complete FFUF command that enables recursion.
2. Include the recursion depth limit.
3. Explain how recursive enumeration differs from a single-level directory scan.
4. Describe why recursion can increase request volume.
5. Explain why discovered nested paths still require verification.

### Question 22 — Fuzzing Strategy Selection

You have two input positions:

```text
username=USER
role=ROLE
```

Available wordlists:

```text
usernames.txt
roles.txt
```

The first wordlist contains 5 entries. The second contains 8 entries.

**Tasks:**

1. Explain how Sniper operates when multiple fuzzing positions are present.
2. Explain how Pitchfork pairs the two wordlists.
3. Explain how Clusterbomb combines the two wordlists.
4. Calculate the total number of combinations generated by Clusterbomb.
5. Write a basic FFUF command using Clusterbomb.
6. Explain which strategy is most appropriate if every username must be tested with every role.

### Question 23 — Encoding Fuzzing

You are testing an authorized local parameter that may receive values containing special characters.

Target:

```text
http://127.0.0.1:8000/search?q=FUZZ
```

Wordlist:

```text
search-values.txt
```

**Tasks:**

1. Explain why some fuzzing values require URL encoding.
2. Describe how unencoded special characters can affect URL interpretation.
3. Write an FFUF command using its encoding option to URL-encode the fuzzing input.
4. Explain why encoding behavior should be verified against the actual request.
5. Explain why URL encoding does not constitute encryption or security validation.

### Question 24 — Automatic Calibration and Response Analysis

During a scan, the application returns similar responses for many nonexistent paths.

The tester wants to reduce noise before analyzing the results.

**Tasks:**

1. Explain the purpose of FFUF automatic calibration.
2. Write a basic command that enables calibration.
3. Describe how calibration can help distinguish common responses from potentially interesting responses.
4. Explain why calibration may not identify every false positive.
5. Describe how you would combine calibration with manual baseline testing.
6. Explain why a result that survives calibration is not automatically a confirmed finding.

### Question 25 — Advanced Configuration Workflow

You are performing an authorized advanced fuzzing exercise against a local training application.

Your assessment requires:

- Recursive discovery.
- Controlled recursion depth.
- Multiple fuzzing positions.
- An appropriate fuzzing strategy.
- Encoding when required.
- Automatic calibration.
- Response matching or filtering.
- Controlled concurrency and request rate.
- Structured result storage.
- Manual verification.

**Tasks:**

1. Explain how you would decide whether recursive fuzzing is appropriate.
2. Describe how you would choose a recursion depth limit.
3. Explain how you would select Sniper, Pitchfork, or Clusterbomb.
4. Describe when URL encoding is necessary.
5. Explain how automatic calibration contributes to response analysis.
6. Write a basic FFUF command that demonstrates at least three relevant advanced configuration options.
7. Explain how you would choose thread count and request rate.
8. Describe how you would document the configuration and results.
9. Explain why advanced options should be selected according to the testing objective rather than enabled indiscriminately.

---

## Assessment Notes

- Select only one answer for each multiple-choice question.
- Answer every True / False question.
- Practical answers must include commands and technical reasoning.
- Explain the differences between Sniper, Pitchfork, and Clusterbomb.
- Demonstrate an understanding of recursion, encoding, and calibration.
- Consider request volume and target stability when selecting execution controls.
- Do not treat calibration or filtering as a substitute for manual verification.
- All commands must remain within the explicitly authorized testing scope.

**End of Final Exam — Section 04: Advanced Features**