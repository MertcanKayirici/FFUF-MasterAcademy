# 26 - Filters and Filter Logic

> **FFUF Master Academy — Part 04: Advanced Features**

## 1. Introduction

During web fuzzing, FFUF may receive many HTTP responses that are not relevant to the testing objective.

Some responses may represent:

- Standard 404 error pages.
- Default application responses.
- Access-denied messages.
- Repeated redirect pages.
- Generic error messages.
- Responses with identical sizes or structures.

Filters allow FFUF to exclude responses based on selected characteristics.

While matchers determine which responses qualify for inclusion, filters remove responses that match specified exclusion conditions.

This lesson explores FFUF's filtering options, filter logic, and practical techniques for reducing response noise.

All examples use local lab applications or systems explicitly authorized for testing.

## 2. What Are Filters?

A filter is a condition that excludes HTTP responses from FFUF's displayed results.

Consider the following responses:

| Request | Status | Size |
|---|---:|---:|
| Request 1 | 200 | 1,250 |
| Request 2 | 404 | 180 |
| Request 3 | 403 | 450 |
| Request 4 | 200 | 2,400 |
| Request 5 | 404 | 180 |

Suppose the application returns a standard 404 page for nonexistent resources.

You can exclude those responses using:

```bash
-fc 404
```

The remaining results are:

| Request | Status | Size |
|---|---:|---:|
| Request 1 | 200 | 1,250 |
| Request 3 | 403 | 450 |
| Request 4 | 200 | 2,400 |

Filters help reduce repetitive output and make interesting responses easier to identify.

## 3. Filter Configuration

FFUF provides several filtering options.

| Option | Description |
|---|---|
| `-fc` | Filter HTTP status codes |
| `-fs` | Filter response size |
| `-fw` | Filter response word count |
| `-fl` | Filter response line count |
| `-fr` | Filter response content using a regular expression |
| `-ft` | Filter response time to first byte |

Each option focuses on a different response characteristic.

## 4. HTTP Status Code Filtering

The `-fc` option excludes responses with specified HTTP status codes.

Example:

```bash
ffuf \
  -w words.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fc 404
```

This excludes responses with status code 404.

### 4.1 Filtering Multiple Status Codes

You can specify multiple status codes:

```bash
-fc 403,404
```

This excludes both 403 and 404 responses.

Another example:

```bash
-fc 400,401,403,404,500
```

This excludes several common client and server error responses.

### 4.2 Filtering Status Code Ranges

You can also specify ranges:

```bash
-fc 400-499
```

This excludes responses with status codes between 400 and 499.

Another example:

```bash
-fc 500-599
```

This excludes server error responses.

**Important:** A status code does not automatically determine whether a response is irrelevant. For example, a 403 response may be important when examining access-control behavior.

Always consider the testing objective before excluding response categories.

## 5. Response Size Filtering

The `-fs` option excludes responses according to their size.

Example:

```bash
ffuf \
  -w words.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fs 1200
```

This excludes responses with a size of 1,200 bytes.

### 5.1 Multiple Response Sizes

```bash
-fs 1200,1500,2000
```

This excludes responses matching any of the specified sizes.

### 5.2 Size Ranges

```bash
-fs 1000-2000
```

This excludes responses with sizes between 1,000 and 2,000 bytes.

### 5.3 Identifying Default Responses

Suppose a local application returns the same generic page for nonexistent paths.

You observe that the response size is consistently 1,250 bytes.

You can exclude that size:

```bash
-fs 1250
```

This may reduce noise, but verify that legitimate resources do not share the same response size.

## 6. Response Word Count Filtering

The `-fw` option excludes responses according to their word count.

Example:

```bash
ffuf \
  -w words.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fw 50
```

This excludes responses containing 50 words according to FFUF's response analysis.

Multiple values:

```bash
-fw 20,50,100
```

Range:

```bash
-fw 20-100
```

Word count filtering is useful when a generic application response has a consistent structure and word count.

## 7. Response Line Count Filtering

The `-fl` option excludes responses according to their line count.

Example:

```bash
ffuf \
  -w words.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fl 25
```

This excludes responses containing 25 lines.

Multiple values:

```bash
-fl 10,25,50
```

Range:

```bash
-fl 10-50
```

Line count can help identify and exclude repetitive response structures.

## 8. Regular Expression Filtering

The `-fr` option excludes responses whose content matches a regular expression.

Example:

```bash
ffuf \
  -w words.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fr "Page Not Found"
```

This excludes responses containing content that matches the expression.

### 8.1 Filtering a Generic Error Message

```bash
-fr "The requested resource does not exist"
```

This can exclude a known generic error response from a lab application.

### 8.2 Case-Insensitive Filtering

```bash
-fr "(?i)access denied"
```

The inline case-insensitive flag allows the expression to match different letter cases.

### 8.3 Filtering HTML Content

```bash
-fr "<title>Not Found</title>"
```

This excludes responses containing the specified HTML title.

Regular expressions should be tested against actual response content before being used in larger operations.

## 9. Response Time Filtering

The `-ft` option excludes responses according to their time to first byte (TTFB).

TTFB measures the time between sending a request and receiving the first response byte.

Example:

```bash
-ft ">100"
```

This excludes responses whose TTFB is greater than 100 milliseconds.

Another example:

```bash
-ft "<100"
```

This excludes responses whose TTFB is less than 100 milliseconds.

A range can also be specified:

```bash
-ft >100-1000
```

Response-time filtering can help remove responses outside a defined timing range.

However, response time is affected by server load, network latency, and other environmental conditions.

Do not treat timing differences alone as evidence of a security issue.

## 10. Understanding Filter Logic

When multiple filter conditions are configured, FFUF provides the `-fmode` option to control how they are combined.

The two important modes are:

- `or`
- `and`

### 10.1 OR Logic

OR logic means a response is filtered out when at least one configured filter condition matches.

Example:

```bash
ffuf \
  -w words.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fc 404 \
  -fs 1200 \
  -fmode or
```

Conceptually:

```text
Status code is 404
        OR
Response size is 1200
```

A response is excluded if either condition is satisfied.

### 10.2 AND Logic

AND logic means a response is filtered out only when all configured filter conditions match.

Example:

```bash
ffuf \
  -w words.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fc 404 \
  -fs 1200 \
  -fmode and
```

Conceptually:

```text
Status code is 404
        AND
Response size is 1200
```

A response must satisfy both conditions to be excluded.

### 10.3 OR vs AND

| Property | OR | AND |
|---|---|---|
| Logical meaning | At least one condition | Every condition |
| Filtering behavior | More inclusive exclusion | More restrictive exclusion |
| Typical purpose | Remove multiple noise categories | Remove a specific combination |
| FFUF value | `or` | `and` |

## 11. Understanding Filter Combinations

Consider these responses:

| Response | Status | Size |
|---|---:|---:|
| A | 404 | 1200 |
| B | 404 | 1500 |
| C | 200 | 1200 |
| D | 200 | 1800 |
| E | 403 | 1500 |

Configure:

```bash
-fc 404 -fs 1200 -fmode or
```

Expected behavior:

- A: filtered by both conditions.
- B: filtered by status code.
- C: filtered by response size.
- D: retained.
- E: retained.

Now use:

```bash
-fc 404 -fs 1200 -fmode and
```

Only Response A satisfies both filter conditions.

This demonstrates how filter logic changes the final output.

## 12. Understanding Matcher and Filter Interaction

Matchers and filters can be used together.

Matchers identify responses that qualify for inclusion.

Filters exclude responses that meet specified exclusion conditions.

For example:

```bash
ffuf \
  -w words.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -fc 404
```

This configuration allows all status codes through the matcher stage and excludes 404 responses using the filter.

Another example:

```bash
ffuf \
  -w words.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200,403 \
  -fs 1200
```

This selects responses with status codes 200 or 403 and excludes responses with a size of 1,200 bytes.

The order of the options in the command does not change their logical purpose.

### 12.1 Matcher and Filter Comparison

| Purpose | Option |
|---|---|
| Match status code | `-mc` |
| Filter status code | `-fc` |
| Match response size | `-ms` |
| Filter response size | `-fs` |
| Match word count | `-mw` |
| Filter word count | `-fw` |
| Match line count | `-ml` |
| Filter line count | `-fl` |
| Match regex | `-mr` |
| Filter regex | `-fr` |
| Match response time | `-mt` |
| Filter response time | `-ft` |

## 13. Filter Strategy and Baseline Analysis

Filters should not be configured randomly.

A reliable filtering workflow starts with understanding the application's normal responses.

### 13.1 Identify a Baseline Response

Send requests to known nonexistent paths in the local lab.

Record:

- Status code.
- Response size.
- Word count.
- Line count.
- Response body.
- Response time.

### 13.2 Identify Repeated Characteristics

Look for characteristics shared by generic responses.

For example:

| Characteristic | Observed value |
|---|---|
| Status code | 404 |
| Response size | 1,250 bytes |
| Word count | 45 |
| Line count | 28 |
| Response content | Generic error page |

### 13.3 Select Appropriate Filters

If all nonexistent paths return 404:

```bash
-fc 404
```

If they return a consistent response size:

```bash
-fs 1250
```

If the application uses a distinctive error message:

```bash
-fr "Page Not Found"
```

### 13.4 Validate the Configuration

Before using filters in a larger test:

1. Run a small test.
2. Inspect the excluded response characteristics.
3. Verify that expected results are not being removed.
4. Adjust the configuration if necessary.

A filter that removes too much information can hide important findings.

## 14. Common Filter Mistakes

### 14.1 Filtering Every Error Status Code

Not every error response is irrelevant.

A 401, 403, or 500 response may reveal meaningful application behavior.

### 14.2 Ignoring Response Size Differences

Dynamic content may cause the same endpoint to return different response sizes.

Do not assume that one response size represents every default response.

### 14.3 Using Overly Broad Regular Expressions

A broad expression may exclude legitimate responses.

Test expressions carefully.

### 14.4 Confusing OR and AND

Remember:

- OR: at least one filter condition must match.
- AND: all filter conditions must match.

### 14.5 Filtering Without a Baseline

Without baseline observations, filter settings may be arbitrary.

### 14.6 Treating Filtered Results as Nonexistent Resources

A filtered response was still generated by the target application.

Filtering changes result visibility; it does not change the target's actual behavior.

### 14.7 Ignoring Matcher Interaction

A response must first qualify under the matching configuration and must not be excluded by the filtering configuration to remain in the displayed results.

Understand both configurations before interpreting output.

## 15. Structured Filtering Workflow

Follow this process when designing a filtering strategy.

### Stage 1 — Define the Objective

Determine which responses are relevant to the assessment.

### Stage 2 — Establish a Baseline

Inspect normal and nonexistent resource responses.

### Stage 3 — Identify Response Noise

Find repeated status codes, sizes, word counts, line counts, or error messages.

### Stage 4 — Select Filter Options

Choose the appropriate filter:

```text
-fc
-fs
-fw
-fl
-fr
-ft
```

### Stage 5 — Configure Filter Logic

Select:

```bash
-fmode or
```

or:

```bash
-fmode and
```

### Stage 6 — Run a Small Test

Verify the behavior with a limited wordlist.

### Stage 7 — Inspect Retained Results

Confirm that relevant responses remain visible.

### Stage 8 — Inspect Excluded Response Patterns

Make sure that important response categories are not being unintentionally removed.

### Stage 9 — Refine the Configuration

Adjust filters according to the observed behavior.

### Stage 10 — Document the Strategy

Record why each filter was selected and what it excludes.

## 16. Practical Lab

Use a local application that returns different responses for different paths.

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

### Task 1 — Filter HTTP 404 Responses

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fc 404
```

Answer:

1. What does `-fc` do?
2. Which responses are excluded?
3. Why should a 404 response be examined before deciding to filter it?

### Task 2 — Filter Multiple Status Codes

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fc 403,404
```

Answer:

1. Which status codes are excluded?
2. How would this affect a test focused on access-control behavior?
3. Why might filtering 403 responses be inappropriate in that scenario?

### Task 3 — Filter Response Sizes

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fs 1250
```

Answer:

1. What does `-fs` measure?
2. Why should the baseline response size be established first?
3. Can two different responses have the same size?

### Task 4 — Filter Word and Line Counts

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fw 45
```

Then:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fl 28
```

Answer:

1. What does `-fw` measure?
2. What does `-fl` measure?
3. How can these filters help reduce repetitive output?

### Task 5 — Filter Response Content

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fr "Page Not Found"
```

Answer:

1. What does `-fr` do?
2. What is the purpose of a regular expression?
3. Why should you verify the expression against actual responses?

### Task 6 — Test OR Logic

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fc 404 \
  -fs 1250 \
  -fmode or
```

Answer:

1. What does OR mean?
2. Does a response need to satisfy both filter conditions?
3. Why does OR generally exclude more responses?

### Task 7 — Test AND Logic

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fc 404 \
  -fs 1250 \
  -fmode and
```

Answer:

1. What does AND mean?
2. Which conditions must be satisfied?
3. Why is AND more restrictive?

### Task 8 — Compare OR and AND

Use the following response data:

| Response | Status | Size |
|---|---:|---:|
| A | 404 | 1200 |
| B | 404 | 1500 |
| C | 200 | 1200 |
| D | 200 | 1800 |
| E | 403 | 1500 |

Determine which responses are excluded by:

```bash
-fc 404 -fs 1200 -fmode or
```

Then determine which responses are excluded by:

```bash
-fc 404 -fs 1200 -fmode and
```

Explain your reasoning.

### Task 9 — Combine Matchers and Filters

Create a command that:

- Matches HTTP 200 and 403 responses.
- Excludes responses with a size of 1,250 bytes.
- Uses the target `http://127.0.0.1:8000/FUZZ`.

Write the complete FFUF command.

### Task 10 — Write a Filtering Analysis Report

Include:

- Target endpoint.
- Testing objective.
- Baseline observations.
- Identified response noise.
- Selected filter options.
- Filter logic.
- Expected excluded responses.
- Actual results.
- Verification steps.
- Final interpretation.

Perform all testing within the authorized lab environment.

## 17. Key Takeaways

- Filters exclude responses according to specified conditions.
- `-fc` filters HTTP status codes.
- `-fs` filters response sizes.
- `-fw` filters response word counts.
- `-fl` filters response line counts.
- `-fr` filters response content using regular expressions.
- `-ft` filters response time to first byte.
- `-fmode or` excludes a response when at least one configured filter condition matches.
- `-fmode and` excludes a response only when all configured filter conditions match.
- Matchers select responses; filters exclude responses.
- Baseline analysis is essential for reliable filtering.
- Overly restrictive filters can hide relevant results.

## 18. Next Lesson

The next lesson explores:

**27 - Autocalibration Engine**

Topics will include:

- Understanding FFUF autocalibration.
- Identifying default responses.
- How calibration helps reduce response noise.
- Using `-ac`.
- Calibration strategies with `-acs`.
- Custom calibration strings with `-acc`.
- Host-specific calibration with `-ach`.
- Calibration keyword configuration with `-ack`.
- Practical calibration workflows.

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