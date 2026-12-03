# 21 - Filters and Noise Reduction

> **FFUF Master Academy — Course 21**

## 1. Introduction

During fuzzing operations, FFUF may generate a large number of responses.

Some responses are useful, while others contain repetitive information, generic error pages, or application-generated fallback content.

These unwanted responses create noise and make it harder to identify interesting results.

FFUF provides **Filters** to remove responses that match specific conditions.

In the previous lesson, we explored Matchers, which determine which responses should be kept. In this lesson, we will focus on the opposite operation: filtering out unwanted responses.

## 2. Understanding Filters

Filters define conditions that determine which HTTP responses FFUF should discard.

For example, imagine an application that returns the same response for every nonexistent directory.

Instead of manually reviewing hundreds of identical responses, you can use a filter to remove them.

FFUF provides the following filter options:

| Option | Description |
|---|---|
| `-fc` | Filter HTTP status codes |
| `-fs` | Filter response size |
| `-fw` | Filter response word count |
| `-fl` | Filter response line count |
| `-fr` | Filter using regular expressions |
| `-ft` | Filter response time |
| `-fmode` | Control how multiple filters are combined |

Filters help reduce output noise and make potentially interesting responses easier to identify.

## 3. Status Code Filtering

The `-fc` option filters responses based on their HTTP status codes.

### Basic Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -fc 404
```

This command removes responses with status code `404`.

### Multiple Status Codes

You can filter multiple status codes by separating them with commas.

```bash
-fc 403,404,500
```

### Status Code Ranges

You can also specify ranges.

```bash
-fc 400-499
```

This filters responses with status codes between `400` and `499`.

### When to Use Status Code Filtering

- Removing repetitive `404` responses.
- Excluding known application error responses.
- Reducing output from applications with predictable status codes.
- Focusing on responses outside unwanted status categories.

**Important:** Do not automatically filter every `403` response. A forbidden response may indicate an existing resource with restricted access.

## 4. Response Size Filtering

The `-fs` option filters responses based on their response size.

This is particularly useful when an application returns similar responses for nonexistent resources.

### Basic Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -mc all \
  -fs 1250
```

This command:

1. Matches all HTTP responses.
2. Removes responses with a size of `1250` bytes.

### Multiple Sizes

```bash
-fs 1250,1300,1400
```

### Size Ranges

```bash
-fs 1000-1500
```

This filters responses with sizes between `1000` and `1500` bytes.

### Example

Consider the following results:

| Requested Path | Status | Response Size |
|---|---:|---:|
| `/admin` | 200 | 1250 |
| `/dashboard` | 200 | 1840 |
| `/random123` | 200 | 1250 |
| `/profile` | 200 | 2100 |
| `/unknown` | 200 | 1250 |

If the application uses a generic response of `1250` bytes for nonexistent resources, filtering that size can remove several false positives.

```bash
-fs 1250
```

The remaining responses become easier to investigate.

## 5. Word Count Filtering

The `-fw` option filters responses based on their word count.

FFUF counts words as whitespace-separated strings in the response.

### Basic Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -mc all \
  -fw 25
```

This removes responses containing 25 words.

### Multiple Word Counts

```bash
-fw 25,30,35
```

### Word Count Ranges

```bash
-fw 20-30
```

### Why Word Count Filtering Matters

Some applications return different response sizes while maintaining the same response structure.

For example:

| Requested Path | Response Size | Word Count |
|---|---:|---:|
| `/admin` | 1250 | 25 |
| `/dashboard` | 1280 | 25 |
| `/random123` | 1260 | 25 |
| `/profile` | 2100 | 48 |

Filtering by word count can remove responses that share the same generic template even when their byte sizes differ.

```bash
-fw 25
```

This can be useful when response size alone is not sufficient.

## 6. Line Count Filtering

The `-fl` option filters responses based on their number of lines.

### Basic Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -mc all \
  -fl 15
```

This removes responses containing 15 lines.

### Multiple Line Counts

```bash
-fl 10,15,20
```

### Line Count Ranges

```bash
-fl 10-20
```

Line count filtering is useful when an application returns repetitive page structures.

However, word count is often more specific when choosing between the two approaches.

## 7. Regular Expression Filtering

The `-fr` option filters responses using regular expressions.

It allows you to remove responses containing specific text or patterns.

### Basic Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -mc all \
  -fr "Page Not Found"
```

This removes responses containing `Page Not Found`.

### Case-Insensitive Filtering

Regular expressions are case-sensitive by default.

You can use `(?i)` to perform case-insensitive filtering.

```bash
-fr "(?i)access denied"
```

This can match variations such as:

```text
Access Denied
ACCESS DENIED
access denied
```

### Filtering Generic Error Messages

Consider an application that returns the following message for nonexistent resources:

```html
<h1>Application Error</h1>
<p>The requested resource was not found.</p>
```

You can filter responses containing the generic error message:

```bash
-fr "Application Error"
```

Regular expression filtering is particularly useful when unwanted responses contain identifiable text.

## 8. Response Time Filtering

The `-ft` option filters responses based on the time to the first response byte.

The value is specified in milliseconds.

### Basic Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -mc all \
  -ft '>1000'
```

This filters responses taking more than 1000 milliseconds to receive their first response byte.

### Filtering Fast Responses

```bash
-ft '<100'
```

This filters responses with a time to first response byte below 100 milliseconds.

### When to Use Response Time Filtering

- Removing responses with known timing characteristics.
- Reducing noise from consistently slow endpoints.
- Investigating applications with different response-time patterns.

**Important:** Response time can change due to network latency, server load, and other environmental conditions. Do not treat a timing difference as definitive evidence of a vulnerability.

## 9. Combining Multiple Filters

FFUF allows multiple filters to be used in the same command.

The `-fmode` option controls how multiple filter conditions are combined.

It supports:

- `or`
- `and`

The default operator is `or`.

### OR Mode

In OR mode, a response is removed if it matches at least one filter.

Example:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -mc all \
  -fc 404 \
  -fs 1250 \
  -fmode or
```

A response is removed if:

- Its status code is `404`, or
- Its response size is `1250` bytes.

### AND Mode

In AND mode, a response is removed only if it satisfies every configured filter condition.

Example:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -mc all \
  -fc 404 \
  -fs 1250 \
  -fmode and
```

A response is removed only when:

- Its status code is `404`, and
- Its response size is `1250` bytes.

### Comparison

| Mode | Filtering Behavior |
|---|---|
| OR | Remove a response if at least one filter matches |
| AND | Remove a response only if every filter matches |

Understanding this distinction is important when combining multiple filtering conditions.

## 10. Matchers vs. Filters

Matchers and filters perform opposite operations.

| Feature | Matchers | Filters |
|---|---|---|
| Purpose | Keep matching responses | Remove matching responses |
| Status code | `-mc` | `-fc` |
| Response size | `-ms` | `-fs` |
| Word count | `-mw` | `-fw` |
| Line count | `-ml` | `-fl` |
| Regular expression | `-mr` | `-fr` |
| Response time | `-mt` | `-ft` |
| Combination mode | `-mmode` | `-fmode` |

### Example: Matcher and Filter Together

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -mc all \
  -fs 1250
```

In this example:

- `-mc all` allows every response to pass the matching stage.
- `-fs 1250` removes responses with a size of 1250 bytes.

This combination is useful when you want to inspect all response types while removing a known generic response.

## 11. Understanding Filter Execution

FFUF processes matchers and filters in a specific order.

The general sequence is:

```text
Send HTTP Request
        |
        v
Receive HTTP Response
        |
        v
Evaluate Matchers
        |
        +---- No Match ----> Discard Response
        |
        v
Evaluate Filters
        |
        +---- Filter Match -> Discard Response
        |
        v
Replay Proxy (if configured)
        |
        v
Display Result
        |
        v
Store Result for Output
```

This order is important.

A response must first pass the matcher stage before the filters are evaluated.

For example:

```bash
-mc 200 -fs 1250
```

The command:

1. Keeps only responses matching status code `200`.
2. Removes those matching the response size filter.

Responses with other status codes are discarded before the size filter is evaluated.

## 12. Identifying and Reducing Noise

Noise reduction begins with understanding the application's normal response behavior.

A useful approach is to compare responses from known valid and invalid paths.

### Step 1 — Observe Initial Results

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -mc all
```

### Step 2 — Identify Repetitive Responses

Look for patterns such as:

- Identical status codes.
- Repeated response sizes.
- Identical word counts.
- Generic error messages.
- Repeated redirect behavior.

### Step 3 — Select a Suitable Filter

For example, if nonexistent resources consistently return `404`:

```bash
-fc 404
```

If they return `200` with a consistent response size:

```bash
-fs 1250
```

If they return a generic error message:

```bash
-fr "Page Not Found"
```

### Step 4 — Verify the Remaining Results

Review the remaining responses and compare them with the application's normal behavior.

Do not assume that every remaining response represents a valid resource.

## 13. Practical Workflow

A structured workflow helps prevent useful responses from being removed accidentally.

1. Start with an initial fuzzing run.
2. Observe the application's normal responses.
3. Identify repetitive or generic response patterns.
4. Determine which response characteristic best identifies the unwanted results.
5. Apply the appropriate filter.
6. Combine filters only when necessary.
7. Review the remaining responses.
8. Verify potentially interesting results independently.

**Best Practice:** Apply filters based on observed response behavior rather than choosing arbitrary values.

## 14. Common Mistakes

| Mistake | Explanation | Solution |
|---|---|---|
| Filtering every `403` response | Restricted resources may be interesting | Investigate before filtering |
| Using arbitrary response sizes | May remove valid resources | Identify baseline responses first |
| Confusing matchers with filters | Their operations are opposite | Understand keep vs. remove behavior |
| Misusing `-fmode` | OR and AND produce different results | Select the intended filter logic |
| Applying too many filters | Useful responses may disappear | Add filters incrementally |
| Ignoring response differences | Generic responses may appear valid | Compare multiple response characteristics |
| Treating filtered output as complete | Removed responses are no longer displayed | Keep the original scan configuration when necessary |

## 15. Practical Exercise

Use a local test application or another explicitly authorized target.

### Task 1 — Status Code Filtering

Run FFUF with:

```bash
-mc all -fc 404
```

Observe which responses are removed.

### Task 2 — Response Size Filtering

Run:

```bash
-mc all -fs 1250
```

Identify the responses matching the specified size and explain why they are excluded.

### Task 3 — Word Count Filtering

Run:

```bash
-mc all -fw 25
```

Compare the results with the response size filter.

### Task 4 — Regular Expression Filtering

Run:

```bash
-mc all -fr "Page Not Found"
```

Observe which responses are removed.

### Task 5 — Combining Filters

Run:

```bash
-mc all -fc 404 -fs 1250 -fmode or
```

Then repeat with:

```bash
-mc all -fc 404 -fs 1250 -fmode and
```

Compare the results and explain the difference.

### Task 6 — Analysis

Answer these questions:

1. What is the difference between `-mc` and `-fc`?
2. Which option filters response size?
3. Which option filters word count?
4. What is the purpose of `-fr`?
5. What is the difference between OR and AND filter modes?
6. Why should you identify baseline responses before applying filters?
7. Can filtering a `403` response cause you to miss an interesting resource?

## 16. Key Takeaways

- Filters remove HTTP responses that match specified conditions.
- `-fc` filters status codes.
- `-fs` filters response size.
- `-fw` filters word count.
- `-fl` filters line count.
- `-fr` filters responses using regular expressions.
- `-ft` filters response time.
- `-fmode` controls how multiple filters are combined.
- OR removes responses matching at least one filter.
- AND removes responses matching every filter.
- Effective noise reduction requires understanding the target application's normal response behavior.

## 17. Next Lesson

In the next lesson, we will explore **Autocalibration**.

We will learn how FFUF identifies baseline responses automatically, how calibration works, and how it helps reduce false positives during fuzzing operations.

## References

- [FFUF Official Documentation — Matching and Filtering](https://github.com/ffuf/ffuf/wiki)
- [FFUF Official CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Options Parser](https://github.com/ffuf/ffuf/blob/master/pkg/ffuf/optionsparser.go)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>