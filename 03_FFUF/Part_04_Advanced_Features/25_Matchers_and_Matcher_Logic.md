# 25 - Matchers and Matcher Logic

> **FFUF Master Academy — Part 04: Advanced Features**

## 1. Introduction

FFUF sends HTTP requests and analyzes the responses returned by the target application.

However, not every response is equally interesting.

A web application may return hundreds or thousands of responses with different status codes, response sizes, word counts, and other characteristics.

Matchers allow FFUF to identify responses that satisfy specific conditions.

For example, you may want to:

- Identify HTTP 200 responses.
- Find responses with a particular size.
- Detect responses containing a specific string.
- Identify responses that take longer than a defined threshold.
- Match responses using regular expressions.
- Combine multiple matching conditions.

Matchers are an essential part of interpreting fuzzing results.

This lesson explores matcher types, configuration, logical operators, and practical workflows.

All examples use local lab applications or systems explicitly authorized for testing.

## 2. What Are Matchers?

A matcher is a condition used to determine whether an HTTP response should be included in FFUF's results.

Matchers evaluate response characteristics.

Consider these responses:

| Request | Status | Size |
|---|---:|---:|
| Request 1 | 200 | 1,250 |
| Request 2 | 301 | 320 |
| Request 3 | 403 | 450 |
| Request 4 | 404 | 180 |
| Request 5 | 200 | 2,400 |

If you configure FFUF to match status code 200, only Request 1 and Request 5 satisfy that condition.

Example:

```bash
-mc 200
```

Matchers help reduce irrelevant output and focus analysis on responses that meet the testing objective.

## 3. Matcher Configuration

FFUF provides several matcher options.

| Option | Description |
|---|---|
| `-mc` | Match HTTP status codes |
| `-ms` | Match response size |
| `-mw` | Match response word count |
| `-ml` | Match response line count |
| `-mr` | Match response content using a regular expression |
| `-mt` | Match response time |

These options allow different response characteristics to be examined.

## 4. HTTP Status Code Matching

The `-mc` option matches HTTP response status codes.

Example:

```bash
ffuf \
  -w words.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200
```

This configuration matches responses with status code 200.

### 4.1 Matching Multiple Status Codes

You can specify multiple status codes:

```bash
-mc 200,204,301,302
```

This matches responses with any of the listed status codes.

### 4.2 Matching Status Code Ranges

You can also specify ranges:

```bash
-mc 200-299
```

This matches successful HTTP response codes in the 200–299 range.

Another example:

```bash
-mc 300-399
```

This matches redirection responses.

### 4.3 Matching All Status Codes

```bash
-mc all
```

This allows all HTTP status codes to pass the status-code matcher.

It is useful when you want to inspect a wider range of application responses.

## 5. Response Size Matching

The `-ms` option matches responses according to their size.

Example:

```bash
-m s 1200
```

The correct FFUF option is:

```bash
-ms 1200
```

Example command:

```bash
ffuf \
  -w words.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ms 1200
```

This matches responses with a size of 1,200 bytes.

### 5.1 Multiple Response Sizes

```bash
-ms 1200,1500,2000
```

This matches any response with one of the specified sizes.

### 5.2 Size Ranges

```bash
-ms 1000-2000
```

This matches responses with sizes between 1,000 and 2,000 bytes.

Response size can help identify unusual application behavior, but equal response sizes do not necessarily mean that two responses contain identical content.

## 6. Response Word Count Matching

The `-mw` option matches responses according to their word count.

Example:

```bash
ffuf \
  -w words.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mw 50
```

This matches responses containing 50 words according to FFUF's response analysis.

Multiple values can also be specified:

```bash
-mw 20,50,100
```

A range can be used:

```bash
-mw 20-100
```

Word count is useful when an application returns pages with noticeably different amounts of content.

## 7. Response Line Count Matching

The `-ml` option matches responses according to their line count.

Example:

```bash
ffuf \
  -w words.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ml 25
```

This matches responses containing 25 lines.

Multiple values:

```bash
-ml 10,25,50
```

Range:

```bash
-ml 10-50
```

Line count can provide another way to distinguish response structures.

## 8. Regular Expression Matching

The `-mr` option matches response content using a regular expression.

Example:

```bash
ffuf \
  -w words.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mr "Welcome"
```

This matches responses whose content satisfies the expression.

### 8.1 Matching an Email-Like Pattern

For a controlled lab response:

```bash
-mr "[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}"
```

This expression looks for text resembling an email address.

### 8.2 Matching a Specific HTML Element

```bash
-mr "<title>Dashboard</title>"
```

This matches responses containing the specified title element.

### 8.3 Matching Case-Insensitive Content

```bash
-mr "(?i)welcome"
```

The inline case-insensitive flag makes the expression match different letter cases.

Regular expressions should be tested against representative response content before using them in larger operations.

## 9. Response Time Matching

The `-mt` option matches responses according to their time to first byte (TTFB).

TTFB measures the time between sending a request and receiving the first response byte.

Example:

```bash
-mt ">100"
```

This matches responses whose TTFB is greater than 100 milliseconds.

Another example:

```bash
-mt "<100"
```

This matches responses whose TTFB is less than 100 milliseconds.

A range can also be used:

```bash
-mt >100-1000
```

Response-time matching can help identify unusual timing behavior.

However, network latency, server load, and other environmental conditions can influence measurements. A timing difference alone is not proof of a vulnerability.

## 10. Understanding Matcher Logic

FFUF supports logical operations when multiple matcher conditions are configured.

The `-mmode` option controls how matcher conditions are combined.

Two important modes are:

- `or`
- `and`

### 10.1 OR Logic

OR logic means that a response needs to satisfy at least one configured matcher condition.

Example:

```bash
ffuf \
  -w words.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200 \
  -ms 1200 \
  -mmode or
```

Conceptually:

```text
Status code is 200
        OR
Response size is 1200
```

A response is included if either condition matches.

### 10.2 AND Logic

AND logic means that a response must satisfy all configured matcher conditions.

Example:

```bash
ffuf \
  -w words.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200 \
  -ms 1200 \
  -mmode and
```

Conceptually:

```text
Status code is 200
        AND
Response size is 1200
```

A response must satisfy both conditions.

### 10.3 OR vs AND

| Property | OR | AND |
|---|---|---|
| Logical meaning | At least one condition | Every condition |
| Matching behavior | More inclusive | More restrictive |
| Typical purpose | Broader discovery | Narrower selection |
| FFUF value | `or` | `and` |

## 11. Understanding Matcher Combinations

Consider the following response data:

| Response | Status | Size |
|---|---:|---:|
| A | 200 | 1200 |
| B | 200 | 1500 |
| C | 403 | 1200 |
| D | 404 | 180 |
| E | 301 | 1500 |

Configure:

```bash
-mc 200 -ms 1200 -mmode or
```

Expected matching responses:

- A: matches both conditions.
- B: matches status code.
- C: matches response size.
- D: matches neither condition.
- E: matches neither condition.

Now use:

```bash
-mc 200 -ms 1200 -mmode and
```

Only Response A satisfies both conditions.

This example demonstrates how matcher logic changes the result set.

## 12. Default Matcher Behavior

FFUF has default matcher settings.

When configuring a new test, inspect the active options rather than assuming that all response types are included.

If you want to inspect all HTTP status codes, explicitly use:

```bash
-mc all
```

You can then apply other matcher conditions according to the test objective.

Understanding default behavior helps prevent unexpected omissions in the result set.

## 13. Matcher vs Filter

Matchers and filters serve related but different purposes.

Matchers define which responses should qualify for inclusion.

Filters exclude responses according to specified characteristics.

| Property | Matcher | Filter |
|---|---|---|
| Purpose | Select responses | Exclude responses |
| Status code | `-mc` | `-fc` |
| Response size | `-ms` | `-fs` |
| Word count | `-mw` | `-fw` |
| Line count | `-ml` | `-fl` |
| Regex | `-mr` | `-fr` |
| Response time | `-mt` | `-ft` |

Example matcher:

```bash
-mc 200
```

Example filter:

```bash
-fc 404
```

Matchers and filters can be combined to create more focused output.

The next lesson will examine filtering behavior and filter logic in greater detail.

## 14. Practical Matcher Workflow

A structured matcher workflow helps avoid incorrect interpretations.

### Stage 1 — Establish a Baseline

Send a normal request and record:

- Status code.
- Response size.
- Word count.
- Line count.
- Response content.
- Response time.

### Stage 2 — Identify the Interesting Characteristics

Determine which response characteristics matter for the test.

### Stage 3 — Select a Matcher

Choose the appropriate option:

```text
-mc
-ms
-mw
-ml
-mr
-mt
```

### Stage 4 — Configure Matcher Logic

If multiple matcher conditions are used, select:

```bash
-mmode or
```

or:

```bash
-mmode and
```

### Stage 5 — Run a Small Test

Begin with a small wordlist to verify the behavior.

### Stage 6 — Inspect Results

Compare the matched responses with the baseline.

### Stage 7 — Verify Interesting Responses

Manually reproduce important results.

### Stage 8 — Document the Findings

Record the matcher configuration and the reason for selecting it.

## 15. Common Matcher Mistakes

### 15.1 Confusing Matchers with Filters

Matchers select responses.

Filters exclude responses.

Using the wrong option can change the meaning of the test.

### 15.2 Forgetting Matcher Logic

When multiple matcher conditions are configured, understand whether the desired behavior requires OR or AND logic.

### 15.3 Matching Only HTTP 200

A useful response is not necessarily limited to status code 200.

Applications may use redirects, authorization responses, or other status codes to indicate relevant behavior.

### 15.4 Ignoring Baseline Responses

Without a baseline, it is difficult to distinguish normal application behavior from interesting results.

### 15.5 Assuming Response Size Proves Content Equality

Two responses with equal sizes may contain completely different content.

### 15.6 Treating Response Time as Definitive Evidence

Timing results can vary due to network conditions and server load.

Repeat tests before drawing conclusions.

### 15.7 Using Overly Restrictive Matchers

A restrictive configuration may exclude responses that should have been investigated.

Start broad, observe the behavior, and refine the conditions.

## 16. Practical Lab

Use a local application that returns different response types for different test paths.

Example target:

```text
http://127.0.0.1:8000/FUZZ
```

Create `paths.txt`:

```text
home
login
dashboard
admin
missing
```

### Task 1 — Match HTTP Status Codes

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200
```

Answer:

1. What does `-mc` do?
2. Which responses are included?
3. Why might a response with another status code still be interesting?

### Task 2 — Match Multiple Status Codes

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200,301,302
```

Answer:

1. How many status codes are configured?
2. Does the matcher require all listed status codes?
3. What happens when a response returns 403?

### Task 3 — Match Response Size

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ms 1200
```

Answer:

1. What does response size represent?
2. Why can equal response sizes be misleading?
3. How would you establish a baseline size?

### Task 4 — Match Word and Line Counts

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mw 50
```

Then:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ml 25
```

Answer:

1. What does `-mw` measure?
2. What does `-ml` measure?
3. When could these options help distinguish responses?

### Task 5 — Match Response Content

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mr "Dashboard"
```

Answer:

1. What is the purpose of `-mr`?
2. How does a regular expression help?
3. Why should the expression be tested against actual response content?

### Task 6 — Test OR Logic

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200 \
  -ms 1200 \
  -mmode or
```

Answer:

1. What does OR mean?
2. Does a response need to satisfy both conditions?
3. Why can OR produce more results?

### Task 7 — Test AND Logic

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200 \
  -ms 1200 \
  -mmode and
```

Answer:

1. What does AND mean?
2. Why is this configuration more restrictive?
3. Which response characteristics must match?

### Task 8 — Compare OR and AND

Use the following response data:

| Response | Status | Size |
|---|---:|---:|
| A | 200 | 1200 |
| B | 200 | 1500 |
| C | 403 | 1200 |
| D | 404 | 180 |
| E | 301 | 1500 |

Determine which responses match:

```bash
-mc 200 -ms 1200 -mmode or
```

Then determine which responses match:

```bash
-mc 200 -ms 1200 -mmode and
```

Explain your reasoning.

### Task 9 — Build a Matcher Configuration

Create a matcher configuration for a local lab application that:

- Includes HTTP 200 responses.
- Includes responses with a size of 1500 bytes.
- Uses OR logic.
- Saves results as JSON.

Write the complete FFUF command.

### Task 10 — Write a Matcher Analysis Report

Include:

- Target endpoint.
- Testing objective.
- Baseline observations.
- Matcher options.
- Matcher logic.
- Expected matching behavior.
- Actual results.
- Interesting responses.
- Verification steps.
- Final interpretation.

Perform all testing within the authorized lab environment.

## 17. Key Takeaways

- Matchers identify responses that satisfy specified conditions.
- `-mc` matches HTTP status codes.
- `-ms` matches response sizes.
- `-mw` matches response word counts.
- `-ml` matches response line counts.
- `-mr` matches response content using regular expressions.
- `-mt` matches response time to first byte.
- `-mmode or` requires at least one configured matcher condition to match.
- `-mmode and` requires all configured matcher conditions to match.
- Matchers and filters have different purposes.
- Baseline observations are important for meaningful result analysis.
- A matched response is an observation, not automatic proof of a vulnerability.

## 18. Next Lesson

The next lesson explores:

**26 - Filters and Filter Logic**

Topics will include:

- Understanding FFUF filters.
- HTTP status code filtering.
- Response size filtering.
- Word and line count filtering.
- Regular expression filtering.
- Response-time filtering.
- Filter logic using `-fmode`.
- Combining matchers and filters.
- Practical response noise reduction.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official README](https://github.com/ffuf/ffuf/blob/master/README.md)
- [FFUF Official Wiki — CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Official Source Code](https://github.com/ffuf/ffuf/tree/master/pkg)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>