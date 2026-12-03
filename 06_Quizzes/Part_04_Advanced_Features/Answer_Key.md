# Answer Key — Quiz 04: Advanced Features

## FFUF Master Academy

**Part:** 04 — Advanced Features  
**Assessment Type:** Knowledge and Practical Reasoning  
**Total Questions:** 25

---

## Section 1 — Multiple Choice Answers

### Question 1

**Correct Answer: B — To continue fuzzing discovered directories or paths.**

Recursive fuzzing allows FFUF to continue discovering resources within paths identified during an earlier stage.

For example, if a scan discovers `/admin/`, recursive fuzzing can continue testing paths under that directory.

Recursion does not exploit discovered resources or guarantee complete application discovery. It extends the discovery process.

### Question 2

**Correct Answer: A — `-recursion`**

The `-recursion` option enables recursive fuzzing.

Example:

```bash
ffuf -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion
```

The command demonstrates the configuration against the local training application.

### Question 3

**Correct Answer: B — The maximum recursion depth.**

The `-recursion-depth` option limits how deeply FFUF continues recursive discovery.

Example:

```bash
-recursion -recursion-depth 2
```

A depth limit helps control scan scope, request volume, and execution time.

### Question 4

**Correct Answer: A — `default`**

The default recursion strategy follows the standard recursion behavior based on discovered directory-style results.

The `greedy` strategy is more aggressive and can recurse into additional discovered paths.

A useful distinction:

- `default`: More conservative recursion behavior.
- `greedy`: Broader recursion behavior.

The selected strategy affects which results trigger additional fuzzing. It does not guarantee that every discovered path is valid or useful.

### Question 5

**Correct Answer: A — To fuzz one FUZZ position at a time while keeping other positions fixed.**

Sniper mode tests FUZZ positions individually.

For example, consider a request containing two positions:

```text
http://127.0.0.1:8000/FUZZ/profile?role=WUZZ
```

Sniper mode tests one position while leaving the other position unchanged for that iteration.

It is useful when investigating multiple input locations independently.

### Question 6

**Correct Answer: B — It generates combinations across supplied wordlists.**

Clusterbomb mode combines values from multiple wordlists.

If the first list contains 5 values and the second contains 4 values, Clusterbomb generates:

\[
5 \times 4 = 20
\]

requests.

This can produce a large request volume as the number of wordlists or entries increases.

### Question 7

**Correct Answer: B — It pairs corresponding entries from multiple wordlists.**

Pitchfork mode uses corresponding positions from the supplied wordlists.

For example:

| Position | Username | Password |
|---|---|---|
| 1 | user1 | pass1 |
| 2 | user2 | pass2 |
| 3 | user3 | pass3 |

The values are paired by their position rather than combined into every possible combination.

The number of generated requests is limited by the shortest input list.

### Question 8

**Correct Answer: D — 20**

Clusterbomb generates the Cartesian product of the input lists.

\[
5 \times 4 = 20
\]

This is why Clusterbomb can generate significantly more requests than Pitchfork.

### Question 9

**Correct Answer: B — To apply encoding to fuzzing input values.**

The `-enc` option applies supported encoders to FUZZ values.

This is useful when the application expects input in a particular representation.

Encoding does not automatically bypass application security controls. The resulting request must still be understood and interpreted correctly.

### Question 10

**Correct Answer: B — URL encoding**

URL encoding represents characters using percent-encoded representations when required by the relevant URL component.

For example:

```text
hello world
```

can be represented as:

```text
hello%20world
```

It is important to distinguish URL encoding from Base64 encoding. They serve different purposes.

### Question 11

**Correct Answer: B — To help identify and filter common response patterns.**

The `-ac` option enables automatic calibration.

FFUF can use calibration behavior to identify common response patterns that may otherwise create noisy results.

Calibration can improve result quality, but it cannot guarantee that every false positive is removed.

### Question 12

**Correct Answer: A — To enable automatic calibration separately for each host.**

The `-ach` option enables host-specific automatic calibration.

This is useful when scanning multiple hosts whose default or fallback responses may differ.

A response pattern that is normal for one host may not be normal for another.

### Question 13

**Correct Answer: A — `-fs`**

The `-fs` option filters responses based on response size.

Example:

```bash
-fs 1250
```

This filters responses with a size of 1250 bytes.

It is important to verify whether response size is being measured consistently and whether meaningful responses share the same size.

### Question 14

**Correct Answer: B — `-rate`**

The `-rate` option controls the maximum number of requests per second.

Example:

```bash
-rate 10
```

This configures a rate limit of 10 requests per second.

The `-t` option controls concurrent threads. These options control different aspects of execution.

### Question 15

**Correct Answer: C — Advanced options require careful configuration and result verification.**

Advanced features provide additional control over fuzzing behavior.

However:

- Recursion can expand the scan scope.
- Clusterbomb can generate many requests.
- Calibration can miss unusual response patterns.
- Filters can remove useful results.
- High concurrency can affect service stability.

Manual verification remains an important part of the workflow.

---

## Section 2 — True or False Answers

### Question 16

**Correct Answer: True**

Recursive fuzzing can generate additional requests against paths discovered during an earlier stage.

It extends the discovery process by using discovered paths as new locations for fuzzing.

However, recursion behavior depends on the configured strategy and the responses FFUF identifies as suitable recursion candidates.

### Question 17

**Correct Answer: False**

Clusterbomb and Pitchfork use different input-generation strategies.

- Clusterbomb generates combinations across the supplied lists.
- Pitchfork pairs corresponding entries by position.

For lists of different lengths, Pitchfork uses the shortest list length, while Clusterbomb generates the full combination set.

### Question 18

**Correct Answer: False**

URL encoding and Base64 encoding are different operations.

URL encoding represents characters in a form suitable for URL components.

Base64 converts binary data into a textual representation using a different encoding scheme.

They are not interchangeable, and the correct representation depends on the application's expected input format.

### Question 19

**Correct Answer: True**

Automatic calibration helps identify common response patterns and reduce noisy results.

However, applications can return dynamic responses, different fallback pages, or responses that resemble valid resources.

Calibration should be combined with manual result verification.

### Question 20

**Correct Answer: True**

A high request rate can negatively affect application stability.

Potential consequences include:

- Increased server load.
- Resource exhaustion.
- Increased response latency.
- Rate limiting.
- Temporary service unavailability.

Controlled fuzzing should use an appropriate request rate and concurrency level.

---

# Section 3 — Practical Scenario Solutions

## Question 21 — Recursive Fuzzing

### Example Solution

```bash
ffuf -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2
```

### Explanation

| Option | Purpose |
|---|---|
| `-w directories.txt` | Supplies directory candidates. |
| `-u` | Defines the target URL. |
| `FUZZ` | Marks the location where input values are inserted. |
| `-recursion` | Enables recursive fuzzing. |
| `-recursion-depth 2` | Limits recursion to two levels. |

The depth limit helps prevent uncontrolled expansion of the scan.

A recursive scan can generate additional requests beyond the initial wordlist, so scope and execution time should be considered.

### Evaluation Criteria

| Requirement | Points |
|---|---:|
| Correct wordlist | 1 |
| Correct target URL and FUZZ placement | 1 |
| Recursion enabled | 1 |
| Recursion depth limited to two | 1 |
| Explanation of recursion behavior | 1 |
| **Total** | **5** |

---

## Question 22 — Clusterbomb Mode

### Example Solution

```bash
ffuf -w auth-usernames.txt:USER \
  -w auth-passwords.txt:PASS \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -d "username=USER&password=PASS" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -mode clusterbomb
```

### Explanation

The two wordlists are assigned separate input keywords:

- `USER` represents values from `auth-usernames.txt`.
- `PASS` represents values from `auth-passwords.txt`.

The request body contains both positions.

The selected mode is:

```bash
-mode clusterbomb
```

Clusterbomb generates combinations across the supplied wordlists.

For example, if the lists contain 5 usernames and 5 passwords:

\[
5 \times 5 = 25
\]

requests are generated.

### Important Safety Note

This exercise evaluates request construction and input-generation behavior.

It must not be interpreted as permission to perform credential attacks against real accounts or external services. The local training application may not implement complete authentication or session validation.

### Evaluation Criteria

| Requirement | Points |
|---|---:|
| Correct username wordlist assignment | 2 |
| Correct password wordlist assignment | 2 |
| Correct placement of both input keywords | 2 |
| Appropriate POST request structure | 2 |
| Explicit Clusterbomb selection | 2 |
| Explanation of combination behavior | 2 |
| **Total** | **12** |

---

## Question 23 — Response Size Filtering

### Correct Option

```bash
-fs 1250
```

### Explanation

The `-fs` option filters responses based on their response size.

In this example, responses with a size of 1250 bytes are excluded from the displayed results.

### Why Is This Not Sufficient?

Response size is only one characteristic of an HTTP response.

Two different endpoints can return responses with identical sizes.

Likewise, a valid endpoint can return a response with the same size as a generic fallback page.

Additional verification should consider:

- HTTP status code.
- Response body content.
- Response word count.
- Response line count.
- Redirect behavior.
- Headers.
- Differences between baseline and candidate responses.

A filtered result should not automatically be interpreted as nonexistent.

### Evaluation Criteria

| Requirement | Points |
|---|---:|
| Correct `-fs` option | 2 |
| Correct size value | 1 |
| Explanation of response-size filtering | 2 |
| Recognition of false-positive and false-negative risks | 2 |
| Mention of additional verification methods | 2 |
| **Total** | **9** |

---

## Question 24 — Rate and Time Controls

### Example Solution

```bash
ffuf -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -rate 10 \
  -t 5 \
  -maxtime 60
```

### Explanation

| Option | Purpose |
|---|---|
| `-w directories.txt` | Supplies the directory wordlist. |
| `-u` | Defines the target URL. |
| `-rate 10` | Limits the request rate to 10 requests per second. |
| `-t 5` | Configures five concurrent threads. |
| `-maxtime 60` | Limits the overall execution time to 60 seconds. |

### Rate vs. Concurrency

These options control different execution characteristics.

**Rate limit (`-rate`)**

Controls how many requests FFUF is allowed to send per second.

**Thread count (`-t`)**

Controls the number of concurrent workers used to process requests.

A higher thread count does not automatically mean that the configured request rate will increase.

### Why Use Both?

Using both controls allows the operator to configure a bounded scan.

For example:

- The rate limit reduces excessive request generation.
- The thread count controls concurrency.
- The maximum execution time limits the overall duration.

The appropriate values depend on the authorized environment and its capacity.

### Evaluation Criteria

| Requirement | Points |
|---|---:|
| Correct wordlist and target | 2 |
| Correct request rate | 2 |
| Correct thread count | 2 |
| Correct total execution time | 2 |
| Explanation of rate and concurrency differences | 3 |
| **Total** | **11** |

---

## Question 25 — Advanced Fuzzing Strategy

### Example Solution

A good advanced fuzzing workflow should combine controlled discovery, input generation, response analysis, and verification.

The following workflow uses more than five advanced features.

### Stage 1 — Define the Scope

Start with the authorized local application:

```text
http://127.0.0.1:8000
```

Identify the routes and wordlists that are relevant to the exercise.

Do not expand the scan to external systems or unrelated services.

### Stage 2 — Enable Controlled Recursion

Example:

```bash
ffuf -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2
```

**Purpose:** Discover additional resources under identified paths.

**When to use:** When directory discovery may reveal nested resources.

**Limitations:** Recursion can significantly increase request volume. The depth limit helps control the scope but does not guarantee complete discovery.

### Stage 3 — Choose an Appropriate Input Mode

Use the mode that matches the relationship between input lists.

| Mode | Use Case |
|---|---|
| Sniper | Test FUZZ positions individually. |
| Pitchfork | Pair corresponding values from multiple lists. |
| Clusterbomb | Test combinations across multiple lists. |

**Purpose:** Control how input values are distributed across request positions.

**When to use:** When multiple input positions must be tested.

**Limitations:** Clusterbomb can generate a very large number of requests. Pitchfork depends on corresponding list positions and stops at the shortest list.

### Stage 4 — Apply Input Encoding

Example:

```bash
-enc "FUZZ:urlencode"
```

**Purpose:** Transform fuzzing inputs into URL-encoded representations.

**When to use:** When the target input location expects URL-compatible encoded values.

**Limitations:** Encoding must match the application's expected input format. Encoding is not equivalent to bypassing validation or security controls.

### Stage 5 — Enable Automatic Calibration

Example:

```bash
-ac
```

For host-specific calibration:

```bash
-ach
```

**Purpose:** Help FFUF identify common response patterns and reduce noisy results.

**When to use:** When the target produces generic or fallback responses.

**Limitations:** Calibration is not perfect. Dynamic response content and unusual application behavior can still create misleading results.

### Stage 6 — Apply Response Filtering

Example:

```bash
-fs 1250
```

**Purpose:** Exclude responses matching a known response size.

**When to use:** When a controlled baseline indicates that a particular response size is common and uninteresting.

**Limitations:** Filtering can hide meaningful results if valid resources share the same response characteristics.

### Stage 7 — Control Execution

Example:

```bash
-rate 10 -t 5 -maxtime 60
```

**Purpose:** Control request rate, concurrency, and total execution time.

**When to use:** During controlled tests where service capacity and scan duration must remain bounded.

**Limitations:** These settings do not guarantee that the server will remain unaffected. Monitor the target environment and adjust the scan when necessary.

### Stage 8 — Verify Interesting Results

Do not assume that an HTTP status code or an unusual response size confirms a valid resource.

Manually inspect interesting candidates using an appropriate HTTP client, for example:

```bash
curl -i http://127.0.0.1:8000/admin
```

Compare the response with known baseline behavior.

Look for meaningful differences in:

- Response status.
- Headers.
- Response body.
- Redirects.
- Content structure.
- Application behavior.

### Evaluation Criteria

| Requirement | Points |
|---|---:|
| Explains at least five advanced features | 5 |
| Explains why each selected feature is useful | 5 |
| Describes appropriate use cases | 5 |
| Identifies limitations and risks | 5 |
| Includes a controlled workflow and result verification | 5 |
| **Total** | **25** |

A strong answer demonstrates that advanced fuzzing is not simply about enabling more options. It is about selecting the right techniques, controlling their impact, and interpreting results accurately.

---

# Final Scoring

## Question Point Distribution

| Section | Questions | Points |
|---|---|---:|
| Multiple Choice | 1–15 | 15 |
| True / False | 16–20 | 5 |
| Practical Scenarios | 21–25 | 62 |
| **Total** | **1–25** | **82** |

**Passing Score:** 70%

\[
82 \times 0.70 = 57.4
\]

**Minimum passing score: 58 / 82**

## Performance Levels

| Score | Level | Interpretation |
|---|---|---|
| 74–82 | Excellent | Strong understanding of advanced FFUF features |
| 66–73 | Very Good | Good understanding with minor gaps |
| 58–65 | Passed | Core concepts understood; review weaker areas |
| 0–57 | Not Passed | Revisit Part 04 and repeat the assessment |

## Recommended Review Areas

If you did not achieve the passing score, review the following topics:

| Topic | Review Focus |
|---|---|
| Recursive Fuzzing | Recursion behavior and depth |
| Fuzzing Modes | Sniper, Pitchfork, Clusterbomb |
| Input Encoding | Encoder behavior and input representation |
| Calibration | `-ac` and `-ach` |
| Response Filtering | `-fs`, baseline analysis, false positives |
| Execution Controls | `-rate`, `-t`, `-maxtime` |
| Verification | Manual inspection and response comparison |

---

## Final Knowledge Check

Before moving to Part 05, you should be able to explain:

1. How recursive fuzzing expands discovery.
2. How FFUF handles multiple FUZZ positions.
3. How Sniper, Pitchfork, and Clusterbomb differ.
4. Why input encoding matters.
5. What automatic calibration can and cannot do.
6. How response filters affect result interpretation.
7. How request rate and concurrency differ.
8. Why execution limits are useful.
9. Why manual verification remains necessary.

---

**End of Answer Key — Quiz 04: Advanced Features**