# 54 - Recursive Fuzzing Lab

> **FFUF Master Academy — Part 05: Practical Labs**

## 1. Introduction

Recursive fuzzing allows FFUF to discover additional paths by automatically starting new fuzzing jobs when it encounters matching directories.

Instead of testing only one directory level, FFUF can continue exploring discovered paths.

For example, an initial scan might discover:

```text
/admin
/api
/uploads
```

Recursive fuzzing can then start additional scans under discovered directories:

```text
/admin/FUZZ
/api/FUZZ
/uploads/FUZZ
```

This approach helps explore larger directory structures without manually launching a separate command for every discovered path.

In this lesson, you will learn how to:

- Enable recursive fuzzing.
- Understand recursive discovery.
- Configure recursion depth.
- Compare recursion strategies.
- Observe recursive jobs.
- Control execution time.
- Analyze recursive results.
- Recognize recursion limitations.

All exercises use the local academy environment. Only perform fuzzing against systems you own or have explicit authorization to test.

## 2. Understanding Recursive Fuzzing

A normal FFUF scan replaces the `FUZZ` keyword in a single request template.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt
```

This tests the entries in the wordlist at the root path.

Recursive fuzzing extends this process by creating additional jobs when qualifying directories are discovered.

Conceptual workflow:

```text
Initial Scan
    |
    v
Discover Directory
    |
    v
Create Recursive Job
    |
    v
Fuzz Discovered Directory
    |
    v
Discover Additional Directory
    |
    v
Continue Until Recursion Stops
```

The purpose is to explore directory structures automatically.

## 3. Enabling Recursive Fuzzing

Use:

```bash
-recursion
```

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -recursion
```

This enables recursive fuzzing.

FFUF uses its recursion behavior to identify directories and create additional jobs.

**Important:** The URL must end with the default `FUZZ` keyword when recursion is enabled.

A valid example:

```text
http://127.0.0.1:8000/FUZZ
```

An unsuitable example:

```text
http://127.0.0.1:8000/FUZZ/index.php
```

## 4. Preparing the Lab

Start the academy server:

```bash
python targets/lab_server.py
```

Verify the root endpoint:

```bash
curl -i http://127.0.0.1:8000/
```

Inspect some known routes:

```bash
curl -i http://127.0.0.1:8000/admin
curl -i http://127.0.0.1:8000/dashboard
curl -i http://127.0.0.1:8000/api
```

Inspect a nested-looking route:

```bash
curl -i http://127.0.0.1:8000/api/users
```

The academy server uses simplified application routes. It does not necessarily implement real directory redirects or a physical directory tree.

Therefore, discovering a route does not automatically mean FFUF will treat it as a recursively discoverable directory.

This lab focuses on understanding recursion configuration and interpreting its behavior.

## 5. Basic Recursive Scan

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -recursion
```

Observe:

- Initial scan behavior.
- Whether any results qualify for recursion.
- Whether additional jobs are created.
- Whether nested requests are performed.
- How the final output is organized.

Do not assume that every HTTP 200 response triggers recursion.

FFUF's recursion behavior depends on its directory-discovery logic and the selected strategy.

## 6. Understanding Recursion Depth

Use:

```bash
-recursion-depth
```

This controls how deeply FFUF can recurse.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -recursion \
  -recursion-depth 2
```

This limits recursion to a depth of two.

### 6.1 Understanding Depth Levels

Conceptually:

| Level | Example |
|---|---|
| 0 | Initial scan |
| 1 | First discovered directory |
| 2 | Second nested level |
| 3 | Third nested level |

A limited recursion depth helps control how far discovery continues.

### 6.2 Unlimited Recursion

A recursion depth of `0` means unlimited recursion.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -recursion \
  -recursion-depth 0
```

Unlimited recursion can create a large number of jobs when many directories are discovered.

Use it carefully, even in authorized testing environments.

## 7. Understanding Recursion Strategies

FFUF supports different recursion strategies.

The strategy option is:

```bash
-recursion-strategy
```

Two important strategies are:

- `default`
- `greedy`

### 7.1 Default Strategy

The default strategy uses redirect-based directory discovery.

It is designed to identify directory-like responses through redirect behavior.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -recursion \
  -recursion-strategy default
```

### 7.2 Greedy Strategy

The greedy strategy recursively processes every matching result rather than relying only on the default redirect-based directory detection.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -recursion \
  -recursion-strategy greedy
```

Greedy recursion can generate significantly more jobs.

A response that is not actually a directory may still lead to another recursive request.

### 7.3 Strategy Comparison

| Feature | Default | Greedy |
|---|---|---|
| Discovery approach | Redirect-based directory detection | Every matching result |
| Recursion scope | More selective | Broader |
| Potential job count | Generally lower | Potentially higher |
| Main consideration | May miss non-redirecting directory behavior | Can recurse into irrelevant results |

Choose the strategy according to the target's behavior and the purpose of the assessment.

## 8. Controlling Recursive Execution Time

Recursive scans can create multiple jobs.

FFUF provides time controls to limit execution.

### 8.1 Overall Time Limit

Use:

```bash
-maxtime
```

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -recursion \
  -maxtime 60
```

This limits the overall execution time to 60 seconds.

### 8.2 Per-Job Time Limit

Use:

```bash
-maxtime-job
```

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -recursion \
  -maxtime-job 20
```

This limits the execution time of an individual job.

The distinction is important:

- `-maxtime` controls the overall operation.
- `-maxtime-job` controls individual jobs.

## 9. Recursive Fuzzing and Matchers

Matchers determine which responses are included in the results.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -recursion \
  -mc 200,301,302
```

The configured matcher selects responses with the specified status codes.

However, matching a response and identifying a recursively discoverable directory are different concepts.

A response may match the status-code condition without being a directory.

This is especially important when using greedy recursion.

## 10. Recursive Fuzzing and Filters

Filters exclude responses from the displayed results.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -recursion \
  -fc 404
```

This excludes HTTP 404 responses.

You can also filter a known baseline size:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -recursion \
  -fs 2450
```

Replace `2450` with the actual measured response size.

Filtering can reduce noise, but it can also hide useful responses. Validate the baseline before applying aggressive filters.

## 11. Understanding Recursive Job Behavior

A recursive scan can contain several jobs.

For example:

```text
Job 1: /
    |
    +-- /admin
    |      |
    |      +-- Job 2: /admin/
    |
    +-- /api
    |      |
    |      +-- Job 3: /api/
    |
    +-- /uploads
           |
           +-- Job 4: /uploads/
```

Each recursive job performs another fuzzing operation using the configured input source.

The actual job structure depends on discovered results and the selected recursion strategy.

When reviewing a recursive scan, distinguish between:

- Initial scan requests.
- Recursive job requests.
- Discovered paths.
- Paths that triggered additional jobs.
- Jobs that completed or stopped.

## 12. Common Recursive Fuzzing Limitations

### Limitation 1 — URL Structure

Recursive fuzzing requires the URL to end with the default `FUZZ` keyword.

### Limitation 2 — Redirect Behavior

The default strategy relies on redirect-based directory detection.

Directories that do not behave as expected may not trigger recursion.

### Limitation 3 — Greedy Job Expansion

Greedy recursion can create many jobs because every matching result may be processed recursively.

### Limitation 4 — Depth and Runtime

Unlimited recursion can continue exploring deeply nested paths.

Depth and time limits help control the scan.

### Limitation 5 — False Positives

Applications may return matching responses for nonexistent paths.

Greedy recursion can expand these false positives into additional jobs.

### Limitation 6 — Simplified Academy Server

The academy server does not provide a realistic nested directory structure.

Some recursive configurations may complete without creating meaningful nested jobs.

This is expected and does not indicate that the FFUF option is unavailable.

## 13. Practical Lab Exercises

### Exercise 1 — Run a Normal Scan

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt
```

Record the discovered paths.

### Exercise 2 — Enable Recursion

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -recursion
```

Compare the behavior with Exercise 1.

### Exercise 3 — Limit Recursion Depth

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -recursion \
  -recursion-depth 2
```

Explain the purpose of the depth limit.

### Exercise 4 — Test Unlimited Recursion

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -recursion \
  -recursion-depth 0 \
  -maxtime 30
```

Observe how the time limit controls the operation.

### Exercise 5 — Compare Default and Greedy

Run the default strategy:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -recursion \
  -recursion-strategy default
```

Then run greedy:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -recursion \
  -recursion-strategy greedy
```

Compare:

- Number of jobs.
- Discovered paths.
- Additional requests.
- Potential false positives.

### Exercise 6 — Set a Per-Job Time Limit

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -recursion \
  -maxtime-job 20
```

Explain the difference between an overall time limit and a per-job time limit.

### Exercise 7 — Combine Recursion and Filtering

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -recursion \
  -fc 404
```

Observe how the filter affects displayed results.

### Exercise 8 — Review the URL Requirement

Compare these URL templates:

```text
http://127.0.0.1:8000/FUZZ
```

```text
http://127.0.0.1:8000/FUZZ/index.php
```

Explain why the first template is appropriate for recursive fuzzing.

### Exercise 9 — Inspect the Installed Version

Run:

```bash
ffuf -h
```

Find:

- `-recursion`
- `-recursion-depth`
- `-recursion-strategy`
- `-maxtime`
- `-maxtime-job`

Record their descriptions from your installed version.

## 14. Lab Report

Create:

```text
reports/recursive-fuzzing-lab.md
```

Use this template:

```markdown
# Recursive Fuzzing Lab Report

## 1. Environment
- Target:
- FFUF version:
- Operating system:

## 2. Initial Scan
- Command:
- Discovered paths:
- Response observations:

## 3. Recursive Configuration
- Recursion enabled:
- Recursion depth:
- Recursion strategy:
- URL template:

## 4. Job Analysis
- Initial jobs:
- Recursive jobs:
- Discovered paths:
- Additional requests:

## 5. Strategy Comparison
- Default behavior:
- Greedy behavior:
- Job count differences:
- Observed false positives:

## 6. Execution Controls
- Overall time limit:
- Per-job time limit:
- Depth limit:
- Observed behavior:

## 7. Result Analysis
- Matcher configuration:
- Filter configuration:
- Interesting observations:

## 8. Limitations
- URL requirements:
- Redirect behavior:
- False-positive considerations:
- Academy server limitations:

## 9. Conclusion
- Which strategy was more appropriate?
- Why?
- How did recursion depth affect the scan?
- What controls helped manage execution?
```

## 15. Common Mistakes

### Mistake 1 — Forgetting the URL Requirement

The URL must end with `FUZZ` when recursion is enabled.

### Mistake 2 — Assuming Every Match Is a Directory

A matching HTTP response does not necessarily represent a directory.

### Mistake 3 — Using Greedy Without Understanding Its Scope

Greedy recursion can create additional jobs for every matching result.

### Mistake 4 — Leaving Recursion Unlimited

Unlimited recursion can cause excessive request generation.

### Mistake 5 — Confusing Time Limits

`-maxtime` and `-maxtime-job` control different execution scopes.

### Mistake 6 — Ignoring Redirect Behavior

The default strategy uses redirect-based directory discovery.

### Mistake 7 — Treating Missing Recursive Jobs as a Tool Failure

The target may simply not produce responses that qualify for recursive discovery.

### Mistake 8 — Ignoring False Positives

A fallback response may cause unnecessary recursive work, especially with greedy mode.

## 16. Knowledge Check

1. What is recursive fuzzing?
2. Which option enables recursion?
3. What URL requirement applies to recursive fuzzing?
4. What does `-recursion-depth` control?
5. What does a depth value of `0` mean?
6. What is the default recursion strategy?
7. How does the default strategy identify directories?
8. How does greedy recursion differ?
9. What does `-maxtime` control?
10. What does `-maxtime-job` control?
11. Why can greedy recursion generate many requests?
12. Why can a matching response still be unsuitable for recursion?
13. How can false positives affect recursive scans?
14. Why should recursion depth be planned before a scan?

## 17. Key Takeaways

- Recursive fuzzing explores discovered paths automatically.
- `-recursion` enables recursive fuzzing.
- Recursive URLs must end with the default `FUZZ` keyword.
- `-recursion-depth` limits recursion depth.
- A depth of `0` means unlimited recursion.
- The default strategy uses redirect-based directory discovery.
- Greedy strategy processes every matching result recursively.
- `-maxtime` limits overall execution time.
- `-maxtime-job` limits individual job execution time.
- Recursive scans can generate many additional requests.
- Target behavior determines whether meaningful recursive discovery occurs.
- Manual validation remains essential.

## 18. Next Lesson

**55 - Encoder Usage Lab**

In the next lesson, you will practice FFUF's encoding functionality.

You will learn how to:

- Use built-in encoders.
- Configure keyword-specific encoding.
- Apply multiple encoders in sequence.
- Understand encoding chains.
- Compare encoded and unencoded requests.
- Analyze encoding-related response behavior.

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>