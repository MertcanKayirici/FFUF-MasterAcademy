# 52 - Matcher and Filter Configuration

> **FFUF Master Academy — Part 05: Practical Labs**

## 1. Introduction

FFUF can generate a large number of HTTP requests during a fuzzing operation. However, not every response is equally useful.

Matchers and filters help control which responses appear in the scan results.

- **Matchers** define which responses should be included.
- **Filters** define which responses should be excluded.

For example, you might want to display only HTTP 200 responses or hide responses that match a known baseline size.

In this lesson, you will learn how to:

- Configure FFUF matchers.
- Configure FFUF filters.
- Match responses by status code, size, words, lines, and regular expressions.
- Understand matcher and filter logic.
- Use OR and AND conditions.
- Combine matchers and filters.
- Establish a response baseline.
- Avoid hiding potentially useful results.

All practical exercises use the local academy environment. Only perform fuzzing against systems you own or have explicit authorization to test.

## 2. Understanding Matchers

Matchers determine which HTTP responses FFUF includes in its results.

FFUF provides several matcher options:

| Option | Description |
|---|---|
| `-mc` | Match HTTP status codes |
| `-ms` | Match response size |
| `-mw` | Match response word count |
| `-ml` | Match response line count |
| `-mr` | Match response using a regular expression |
| `-mt` | Match response time |

### 2.1 Status Code Matcher

Use `-mc` to select responses by HTTP status code.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -mc 200
```

This displays responses matching HTTP 200.

You can specify multiple status codes:

```bash
-mc 200,204,301,302
```

You can also use status-code ranges:

```bash
-mc 200-299
```

The matcher controls which status codes are included.

### 2.2 Response Size Matcher

Use `-ms` to match responses by their size in bytes.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -ms 125
```

This selects responses whose size is 125 bytes.

The number is only an example. Always determine actual response sizes from your target.

### 2.3 Word Count Matcher

Use `-mw` to match responses by their word count.

Example:

```bash
-mw 15
```

This selects responses containing 15 words according to FFUF's response word-count calculation.

### 2.4 Line Count Matcher

Use `-ml` to match responses by their line count.

Example:

```bash
-ml 10
```

This selects responses containing 10 lines according to FFUF's line-count calculation.

### 2.5 Regular Expression Matcher

Use `-mr` to match response content using a regular expression.

Example:

```bash
-mr "Welcome"
```

This selects responses whose content matches the expression.

Regular expressions can help identify specific text patterns in response bodies.

### 2.6 Response Time Matcher

Use `-mt` to match responses based on response time.

Example:

```bash
-mt "< 100"
```

This selects responses with a response time below 100 milliseconds.

Another example:

```bash
-mt "> 500"
```

This selects responses with a response time above 500 milliseconds.

Response-time measurements can vary due to network conditions, server load, and other factors.

## 3. Understanding Filters

Filters exclude responses from the displayed results.

FFUF provides these filter options:

| Option | Description |
|---|---|
| `-fc` | Filter HTTP status codes |
| `-fs` | Filter response size |
| `-fw` | Filter response word count |
| `-fl` | Filter response line count |
| `-fr` | Filter response using a regular expression |
| `-ft` | Filter response time |

### 3.1 Status Code Filter

Use `-fc` to exclude responses with specified status codes.

Example:

```bash
-fc 404
```

This excludes HTTP 404 responses.

Multiple status codes can be specified:

```bash
-fc 404,403
```

### 3.2 Response Size Filter

Use `-fs` to exclude responses with a specific size.

Example:

```bash
-fs 125
```

This excludes responses whose size is 125 bytes.

### 3.3 Word Count Filter

Use `-fw` to exclude responses with a specific word count.

Example:

```bash
-fw 15
```

### 3.4 Line Count Filter

Use `-fl` to exclude responses with a specific line count.

Example:

```bash
-fl 10
```

### 3.5 Regular Expression Filter

Use `-fr` to exclude responses whose content matches a regular expression.

Example:

```bash
-fr "Page not found"
```

### 3.6 Response Time Filter

Use `-ft` to exclude responses according to response time.

Example:

```bash
-ft "< 100"
```

This excludes responses below 100 milliseconds.

## 4. Preparing the Lab

Start the academy server:

```bash
python targets/lab_server.py
```

Verify that the server is responding:

```bash
curl -i http://127.0.0.1:8000/
```

Now inspect a known route:

```bash
curl -i http://127.0.0.1:8000/admin
```

Finally, test an unknown route:

```bash
curl -i http://127.0.0.1:8000/this-route-does-not-exist
```

Record the following information:

- HTTP status code.
- Response size.
- Word count.
- Line count.
- Response body.

These observations will help establish a baseline for your exercises.

**Lab limitation:** The academy server is intentionally simplified. Some routes may return responses with similar characteristics, and some application behavior is not implemented. Use actual measurements instead of assuming specific status codes or response sizes.

## 5. Establishing a Baseline

Before configuring filters, understand the target's normal response behavior.

Run:

```bash
curl -i http://127.0.0.1:8000/unknown-baseline-route
```

Now run a basic FFUF scan:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt
```

Observe the response characteristics.

If several nonexistent paths return identical responses, those responses may represent a default or fallback page.

You can use these measurements to build filters.

For example, if your baseline response size is 2450 bytes, you could use:

```bash
-fs 2450
```

Do not copy this example value blindly. Replace it with the actual measured response size.

## 6. Practical Matcher Configuration

### Exercise A — Match HTTP 200

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -mc 200
```

Only responses matching HTTP 200 are included.

### Exercise B — Match Multiple Status Codes

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -mc 200,301,302,403
```

This includes responses matching any listed status code.

### Exercise C — Match a Response Size

First identify a response size from your baseline or a known route.

Then run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -ms 125
```

Replace `125` with a size observed in your environment.

### Exercise D — Match Response Content

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -mr "Welcome"
```

This selects responses matching the expression.

If the response does not contain the expected text, no result may be displayed.

## 7. Practical Filter Configuration

### Exercise A — Exclude HTTP 404

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -fc 404
```

HTTP 404 responses are excluded.

### Exercise B — Exclude a Baseline Response Size

Suppose the baseline response size is 2450 bytes.

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -fs 2450
```

Replace the example size with your measured value.

### Exercise C — Exclude a Word Count

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -fw 15
```

This excludes responses matching the specified word count.

### Exercise D — Exclude a Response Pattern

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -fr "Page not found"
```

Responses matching the regular expression are excluded.

## 8. Understanding OR and AND Logic

FFUF supports logic modes for multiple matcher and filter conditions.

The relevant options are:

```text
-mmode
-fmode
```

Both support:

- `or`
- `and`

Understanding the difference is essential.

### 8.1 Matcher OR Logic

Example:

```bash
-mc 200,301
```

The response is included if it matches either status code.

Conceptually:

```text
Status 200 OR Status 301
```

Only one condition needs to match.

### 8.2 Matcher AND Logic

When multiple matcher criteria are configured, AND logic requires all criteria to match.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -mc 200 \
  -ms 125 \
  -mmode and
```

A response must satisfy both:

- Status code is 200.
- Response size is 125 bytes.

The size is illustrative; replace it with a measured value.

### 8.3 Filter OR Logic

Filter OR logic excludes a response when any configured filter condition matches.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -fc 404 \
  -fs 2450 \
  -fmode or
```

A response is excluded if:

- Its status code is 404, OR
- Its response size is 2450 bytes.

### 8.4 Filter AND Logic

Filter AND logic excludes a response only when all configured filter conditions match.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -fc 404 \
  -fs 2450 \
  -fmode and
```

A response is excluded only if:

- Its status code is 404, AND
- Its response size is 2450 bytes.

### 8.5 Logic Comparison

| Logic | Matcher behavior | Filter behavior |
|---|---|---|
| OR | Include if any condition matches | Exclude if any condition matches |
| AND | Include only if all conditions match | Exclude only if all conditions match |

**Important:** When using multiple criteria, understand whether they are being evaluated as matcher conditions or filter conditions. Their OR and AND effects are different.

## 9. Combining Matchers and Filters

Matchers and filters can be used together.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -mc 200,301,302 \
  -fs 2450
```

This configuration:

1. Selects responses matching the configured status codes.
2. Excludes responses matching the configured response size.

The response must pass the matcher selection and must not be excluded by the filters.

Use this approach to reduce known noise while retaining responses that meet your selection criteria.

## 10. Multiple Conditions in Practice

Consider a hypothetical target with these response characteristics:

| Response | Status | Size |
|---|---:|---:|
| A | 200 | 1200 |
| B | 200 | 2450 |
| C | 301 | 900 |
| D | 404 | 2450 |
| E | 403 | 800 |

Suppose you configure:

```bash
-mc 200,301
-fs 2450
```

The matcher includes A, B, and C.

The size filter excludes B.

The remaining responses are:

- A
- C

This example demonstrates the combined effect of response selection and exclusion.

## 11. Common Matcher and Filter Mistakes

### Mistake 1 — Confusing Matchers and Filters

Matchers select responses.

Filters exclude responses.

They are not interchangeable.

### Mistake 2 — Filtering Without a Baseline

Filtering an arbitrary response size may hide useful results.

Measure the target's baseline first.

### Mistake 3 — Using AND When OR Was Intended

AND requires all configured conditions to match.

OR requires only one condition to match.

The wrong logic can significantly change the displayed results.

### Mistake 4 — Assuming Every HTTP 200 Is Interesting

HTTP 200 does not prove that a resource is meaningful.

A fallback page can also return HTTP 200.

### Mistake 5 — Overusing Response Size Filters

Different resources can have identical response sizes.

A size filter may hide legitimate results.

### Mistake 6 — Ignoring Dynamic Responses

Response sizes and timing may change because of:

- Dynamic content.
- Timestamps.
- Session information.
- Server-side errors.
- Application state.

A single baseline measurement may not always be sufficient.

### Mistake 7 — Treating Response Time as Definitive Evidence

Network latency and server load can affect response times.

Validate timing differences with repeated, controlled requests.

## 12. Practical Lab Exercises

### Exercise 1 — Basic Matcher

Run a scan using:

```bash
-mc 200
```

Record which responses are included.

### Exercise 2 — Multiple Status Codes

Run:

```bash
-mc 200,301,302,403
```

Explain how multiple status codes are handled.

### Exercise 3 — Baseline Size

Measure a baseline response.

Use the measured size with:

```bash
-fs SIZE
```

Explain which responses are excluded.

### Exercise 4 — Word Count

Test:

```bash
-mw 15
```

Then test:

```bash
-fw 15
```

Explain the difference between the two options.

### Exercise 5 — Regular Expressions

Use:

```bash
-mr "Welcome"
```

Then use:

```bash
-fr "Welcome"
```

Explain the difference in result selection.

### Exercise 6 — Matcher AND Logic

Run a scan with two matcher conditions and:

```bash
-mmode and
```

Explain why both conditions must match.

### Exercise 7 — Filter OR Logic

Run:

```bash
-fc 404
-fs SIZE
-fmode or
```

Replace `SIZE` with an observed response size.

Explain why either matching filter condition is sufficient to exclude a response.

### Exercise 8 — Filter AND Logic

Run:

```bash
-fc 404
-fs SIZE
-fmode and
```

Explain why both filter conditions must match before a response is excluded.

### Exercise 9 — Combine Matchers and Filters

Build a scan that:

- Includes HTTP 200 responses.
- Excludes the measured baseline response size.

Record the resulting configuration.

### Exercise 10 — Compare Results

Run one scan without matchers or filters.

Run another scan with your configured selection criteria.

Compare the number of displayed responses.

Explain what information was removed and why.

## 13. Lab Report

Create:

```text
reports/matcher-filter-configuration.md
```

Use this template:

```markdown
# Matcher and Filter Configuration Report

## 1. Environment
- Target:
- FFUF version:
- Operating system:

## 2. Baseline
- Status code:
- Response size:
- Word count:
- Line count:

## 3. Matcher Configuration
- Status code matcher:
- Size matcher:
- Word matcher:
- Line matcher:
- Regex matcher:
- Time matcher:

## 4. Filter Configuration
- Status code filter:
- Size filter:
- Word filter:
- Line filter:
- Regex filter:
- Time filter:

## 5. Logic Configuration
- Matcher mode:
- Filter mode:
- OR behavior:
- AND behavior:

## 6. Combined Configuration
- FFUF command:
- Included conditions:
- Excluded conditions:

## 7. Results
- Total requests:
- Displayed responses:
- Excluded responses:
- Interesting differences:

## 8. Validation
- Baseline comparison:
- Manual response inspection:
- False-positive considerations:

## 9. Conclusion
- Which configuration was most useful?
- What information could have been hidden?
- Why is baseline measurement important?
```

## 14. Knowledge Check

1. What is the purpose of a matcher?
2. What is the purpose of a filter?
3. Which option matches HTTP status codes?
4. Which option filters response sizes?
5. What does `-mr` do?
6. What does `-fr` do?
7. What is the difference between `-mmode` and `-fmode`?
8. How does matcher OR logic work?
9. How does matcher AND logic work?
10. How does filter OR logic work?
11. How does filter AND logic work?
12. Can matchers and filters be combined?
13. Why should you establish a baseline?
14. Why can response-size filtering produce false negatives?
15. Why should timing differences be validated?

## 15. Key Takeaways

- Matchers select responses.
- Filters exclude responses.
- FFUF supports status, size, word, line, regex, and time-based conditions.
- `-mmode` controls matcher logic.
- `-fmode` controls filter logic.
- OR requires at least one matching condition.
- AND requires all configured conditions to match.
- Matchers and filters can be combined.
- Baseline measurements help identify common responses.
- Aggressive filtering can hide useful results.
- Manual validation remains essential.

## 16. Next Lesson

**53 - Autocalibration Lab**

In the next lesson, you will practice FFUF's autocalibration feature.

You will learn how to:

- Enable automatic calibration.
- Understand calibration requests.
- Observe default response behavior.
- Configure calibration strategies.
- Use custom calibration strings.
- Understand per-host calibration.
- Recognize the limitations of automatic filtering.

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>