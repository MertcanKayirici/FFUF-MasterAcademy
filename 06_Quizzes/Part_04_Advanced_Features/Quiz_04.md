# Quiz 04 — Advanced Features

## FFUF Master Academy

**Part:** 04 — Advanced Features  
**Assessment Type:** Knowledge and Practical Reasoning  
**Difficulty:** Intermediate to Advanced  
**Recommended Time:** 50–60 minutes  
**Total Questions:** 25  
**Passing Score:** 70%

---

## Instructions

- Read each question carefully before answering.
- Select only one answer for multiple-choice questions unless otherwise stated.
- Explain your reasoning in practical questions.
- Use valid FFUF options and syntax in command-based answers.
- Do not consult the answer key while completing this quiz.
- Practical examples must remain within an authorized environment.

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

What is the primary purpose of recursive fuzzing in FFUF?

A. To automatically exploit every discovered directory  
B. To continue fuzzing discovered directories or paths  
C. To modify the server's routing configuration  
D. To bypass authentication automatically

### Question 2

Which FFUF option enables recursive fuzzing?

A. `-recursion`  
B. `-recursive`  
C. `-r`  
D. `-depth`

### Question 3

What does the `-recursion-depth` option control?

A. The maximum number of wordlists  
B. The maximum recursion depth  
C. The number of HTTP headers  
D. The number of response filters

### Question 4

Which recursion strategy is based on redirect responses?

A. `default`  
B. `all`  
C. `greedy`  
D. `redirect`

### Question 5

What is the purpose of Sniper mode?

A. To fuzz one FUZZ position at a time while keeping other positions fixed  
B. To test every possible combination of all wordlists  
C. To pair corresponding values from multiple wordlists  
D. To disable all filtering

### Question 6

What is the main behavior of Clusterbomb mode?

A. It uses one input value for every FUZZ position without variation.  
B. It generates combinations across supplied wordlists.  
C. It pairs entries by their position.  
D. It performs recursive discovery only.

### Question 7

Which statement correctly describes Pitchfork mode?

A. It tests every possible combination of all inputs.  
B. It pairs corresponding entries from multiple wordlists.  
C. It uses only the first wordlist.  
D. It randomly selects entries from each wordlist.

### Question 8

You have two wordlists containing 5 and 4 entries respectively.

How many requests would Clusterbomb generate?

A. 4  
B. 5  
C. 9  
D. 20

### Question 9

What is the purpose of FFUF's `-enc` option?

A. To encrypt HTTP responses.  
B. To apply encoding to fuzzing input values.  
C. To compress output files.  
D. To enable HTTPS.

### Question 10

Which encoding is commonly used when special characters must be represented safely inside URL components?

A. Base64  
B. URL encoding  
C. Gzip  
D. HTML rendering

### Question 11

What is the purpose of automatic calibration with `-ac`?

A. To automatically authenticate to the application.  
B. To help identify and filter common response patterns.  
C. To increase the maximum request rate.  
D. To enable recursive scanning.

### Question 12

What is the purpose of the `-ach` option?

A. To enable automatic calibration separately for each host.  
B. To change the HTTP method automatically.  
C. To add custom headers.  
D. To disable response filtering.

### Question 13

Which option filters responses based on their response size?

A. `-fs`  
B. `-fw`  
C. `-fl`  
D. `-fc`

### Question 14

Which option controls the maximum number of requests per second?

A. `-t`  
B. `-rate`  
C. `-p`  
D. `-maxtime`

### Question 15

Which statement about advanced FFUF features is correct?

A. Enabling recursion guarantees complete application discovery.  
B. Automatic calibration guarantees that all false positives are removed.  
C. Advanced options require careful configuration and result verification.  
D. Increasing concurrency always improves scan quality.

---

# Section 2 — True or False

Write **True** or **False** for each statement.

### Question 16

Recursive fuzzing can generate additional requests against paths discovered during an earlier stage.

### Question 17

Clusterbomb and Pitchfork generate the same combinations when supplied with multiple wordlists of different lengths.

### Question 18

URL encoding and Base64 encoding are interchangeable operations.

### Question 19

Automatic calibration can help reduce common false-positive responses, but it does not guarantee perfect filtering.

### Question 20

Increasing the request rate without considering server capacity can negatively affect application stability.

---

# Section 3 — Practical Scenarios

All practical examples use the authorized local training application:

```text
http://127.0.0.1:8000
```

These exercises assess command construction and technical reasoning. Not every advanced feature is fully represented by the local application.

### Question 21 — Recursive Fuzzing

Write an FFUF command that:

- Uses `directories.txt`.
- Targets the local training application.
- Enables recursive fuzzing.
- Limits recursion to two levels.

### Question 22 — Clusterbomb Mode

You have two wordlists:

- `auth-usernames.txt`
- `auth-passwords.txt`

Write an FFUF command that:

- Uses both wordlists.
- Places one FUZZ position in the username parameter.
- Places another FUZZ position in the password parameter.
- Explicitly selects Clusterbomb mode.

Use the local `/login` route and do not perform the command against any external service.

### Question 23 — Response Size Filtering

During a controlled exercise, you identify a common response size of 1250 bytes that should be excluded.

Write the FFUF option and value that filter responses with this size.

Then explain why response-size filtering alone is insufficient to confirm that remaining results are valid resources.

### Question 24 — Rate and Time Controls

You are preparing a controlled local fuzzing exercise.

Write an FFUF command that:

- Uses `directories.txt`.
- Targets the local training application.
- Limits requests to 10 per second.
- Uses 5 concurrent threads.
- Limits the total job execution time to 60 seconds.

Explain the purpose of each relevant option.

### Question 25 — Advanced Fuzzing Strategy

You are planning a controlled advanced fuzzing exercise.

Describe a workflow that incorporates at least five of the following features:

1. Recursive fuzzing.
2. Recursion depth limits.
3. Sniper, Pitchfork, or Clusterbomb mode.
4. Input encoding.
5. Automatic calibration.
6. Response filtering.
7. Request rate controls.
8. Execution time limits.
9. Result verification.

For each selected feature, explain:

- Why it is useful.
- When it should be applied.
- What limitation or risk must be considered.

---

# Completion Checklist

Before submitting your answers, verify that you can:

- [ ] Explain recursive fuzzing.
- [ ] Configure recursion depth.
- [ ] Distinguish Sniper, Pitchfork, and Clusterbomb modes.
- [ ] Understand multiple-wordlist request generation.
- [ ] Explain input encoding.
- [ ] Understand automatic calibration.
- [ ] Use response-size filtering.
- [ ] Configure request-rate limits.
- [ ] Apply execution time limits.
- [ ] Explain the limitations of automated filtering.
- [ ] Design a controlled advanced fuzzing workflow.
- [ ] Verify interesting results manually.

---

## Assessment Information

| Result | Interpretation |
|---|---|
| 90–100% | Excellent understanding |
| 80–89% | Strong understanding |
| 70–79% | Passing — review weaker areas |
| Below 70% | Review Part 04 before continuing |

**Passing Score:** 70%

A passing result indicates that you understand the expected advanced FFUF concepts. It does not replace practical testing experience or manual verification.

---

**End of Quiz 04 — Advanced Features**