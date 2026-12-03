# 20 - Matchers and Response Analysis

> **FFUF Master Academy — Course 20**

## 1. Introduction

During web fuzzing, FFUF sends multiple HTTP requests and receives responses from the target application.

However, not every response is equally interesting.

Some responses indicate that a resource exists, while others represent missing pages, access restrictions, redirects, or application errors.

FFUF uses **Matchers** to identify responses that meet specific conditions.

By understanding response analysis and matcher options, you can identify potentially interesting results and reduce unnecessary output.

## 2. Understanding HTTP Responses

Before working with matchers, it is important to understand the information returned by an HTTP server.

An HTTP response generally contains:

- Status Code
- Response Headers
- Response Body
- Response Time

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1250

<html>
    <body>
        <h1>Welcome</h1>
    </body>
</html>
```

Each part provides information that FFUF can use during response analysis.

| Response Component | Description |
|---|---|
| Status Code | Indicates the result of the HTTP request |
| Headers | Provide metadata about the response |
| Body | Contains the returned content |
| Response Size | Represents the response length |
| Response Time | Measures how long the response takes |

A response with status code `200` does not automatically mean that the requested resource is valid.

Similarly, a `403` response may indicate that a resource exists but access is restricted.

Therefore, response analysis should consider multiple characteristics.

## 3. What Are Matchers?

Matchers are conditions used to determine which HTTP responses FFUF should keep and display.

FFUF provides several matcher options.

| Option | Description |
|---|---|
| `-mc` | Match HTTP status codes |
| `-ms` | Match response size |
| `-mw` | Match response word count |
| `-ml` | Match response line count |
| `-mr` | Match regular expressions |
| `-mt` | Match response time |

Matchers help identify responses based on their characteristics rather than relying on a single status code.

## 4. Status Code Matching

The `-mc` option matches HTTP status codes.

This is one of the most commonly used matcher options.

### Basic Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -mc 200
```

This command displays responses with status code `200`.

### Multiple Status Codes

You can specify multiple status codes separated by commas.

```bash
-mc 200,301,302,403
```

### Status Code Ranges

You can also specify ranges.

```bash
-mc 200-299,301-304,401-403
```

### Match All Responses

The special value `all` matches every response.

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -mc all
```

This is useful when you want to inspect responses regardless of their HTTP status code.

## 5. Response Size Matching

The `-ms` option matches responses based on their size.

Response size can help identify resources when an application returns similar status codes for different requests.

Example:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -mc all \
  -ms 1250
```

This command matches responses with a size of `1250` bytes.

### Why Response Size Matters

Consider an application that returns status code `200` for both existing and nonexistent paths.

| Requested Path | Status | Response Size |
|---|---:|---:|
| `/admin` | 200 | 1250 |
| `/dashboard` | 200 | 1840 |
| `/random123` | 200 | 1250 |
| `/profile` | 200 | 2100 |

The status code alone cannot distinguish the responses.

Response size provides another characteristic that can help identify differences.

However, identical response sizes do not guarantee identical content.

## 6. Word Count Matching

The `-mw` option matches responses based on their word count.

FFUF counts words using whitespace-separated strings.

Example:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -mc all \
  -mw 25
```

This command matches responses containing 25 words.

### When to Use Word Count

Word count can be useful when response sizes change slightly but the overall response structure remains similar.

For example:

| Requested Path | Response Size | Word Count |
|---|---:|---:|
| `/admin` | 1250 | 25 |
| `/dashboard` | 1280 | 25 |
| `/random123` | 1260 | 25 |
| `/profile` | 2100 | 48 |

Although the response sizes differ, the first three responses contain the same number of words.

This can help identify similar response templates.

## 7. Line Count Matching

The `-ml` option matches responses based on their number of lines.

Example:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -mc all \
  -ml 15
```

This command matches responses containing 15 lines.

Line count can provide another way to compare responses.

However, word count is often more specific when analyzing responses with similar structures.

## 8. Regular Expression Matching

The `-mr` option allows you to match responses using regular expressions.

Regular expressions can identify specific strings or patterns in response headers and bodies.

### Basic Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -mc all \
  -mr "Welcome"
```

This command matches responses containing the string `Welcome`.

### Case-Insensitive Matching

Regular expressions are case-sensitive by default.

You can use `(?i)` to perform case-insensitive matching.

```bash
-mr "(?i)administrator"
```

This can match variations such as:

```text
Administrator
ADMINISTRATOR
administrator
```

### Matching Response Headers

FFUF evaluates regular expressions against response headers and body together.

For example, you can search for a specific redirect location:

```bash
ffuf \
  -w wordlist.txt \
  -u 'http://127.0.0.1:8080/?FUZZ=value' \
  -mr 'Location:'
```

This helps identify responses containing a `Location` header.

## 9. Response Time Matching

The `-mt` option matches responses based on the time to the first response byte.

The value is specified in milliseconds.

### Basic Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -mc all \
  -mt 1000
```

This matches responses with a time to first response byte of 1000 milliseconds.

### Greater Than and Less Than

You can also use comparison operators.

```bash
-mt '>1000'
```

Matches responses taking more than 1000 milliseconds.

```bash
-mt '<500'
```

Matches responses taking less than 500 milliseconds.

Response time can be useful when investigating applications with noticeably different processing behavior.

However, network latency, server load, and other environmental conditions can affect measurements.

A slow response alone does not prove a vulnerability.

## 10. Understanding Default Matchers

FFUF uses a default set of HTTP status codes when no custom matcher has been specified.

The default status matcher includes:

```text
200-299,301,302,307,401,403,405,500
```

This means FFUF normally displays responses matching these status codes.

You can override the default behavior by explicitly specifying another matcher.

For example:

```bash
-mc 200
```

This limits matching to status code `200`.

Or:

```bash
-mc all
```

This matches every response.

Understanding the default behavior is important because some potentially interesting responses may not appear when using the default matcher.

## 11. Combining Multiple Matchers

FFUF allows you to combine multiple matcher conditions.

The `-mmode` option determines how multiple matchers are evaluated.

It supports two operators:

- `or`
- `and`

The default operator is `or`.

### OR Mode

In OR mode, a response is kept if it matches at least one matcher.

Example:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -mc 200 \
  -mr "admin" \
  -mmode or
```

A response is kept if:

- Its status code is `200`, or
- Its response contains `admin`.

### AND Mode

In AND mode, a response must satisfy every configured matcher.

Example:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -mc 200 \
  -mr "admin" \
  -mmode and
```

A response is kept only when:

- Its status code is `200`, and
- Its response contains `admin`.

### Comparison

| Mode | Behavior |
|---|---|
| OR | At least one matcher must match |
| AND | Every matcher must match |

Use OR when you want to identify responses satisfying any of several conditions.

Use AND when you want to narrow results to responses satisfying all conditions.

## 12. Understanding Response Analysis

Matchers help select responses, but the results still need to be interpreted.

Consider the following hypothetical output:

```text
admin       [Status: 200, Size: 1250, Words: 25, Lines: 15]
dashboard   [Status: 200, Size: 1840, Words: 48, Lines: 22]
login       [Status: 302, Size: 0,    Words: 0,  Lines: 0]
backup      [Status: 403, Size: 980,  Words: 18, Lines: 12]
random123   [Status: 200, Size: 1250, Words: 25, Lines: 15]
```

The results contain several potentially interesting observations.

| Result | Observation |
|---|---|
| `admin` | Returns HTTP 200 |
| `dashboard` | Returns a different response structure |
| `login` | Redirects to another location |
| `backup` | Returns HTTP 403 |
| `random123` | Has the same response characteristics as `admin` |

Notice that `admin` and `random123` have identical response characteristics.

This could indicate that the application returns a generic response for nonexistent paths.

Therefore, `admin` should not automatically be considered a valid resource.

Further investigation is necessary.

## 13. Practical Workflow

A structured response-analysis workflow helps reduce false positives.

### Step 1 — Start with Default Matching

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ
```

Observe the initial results.

### Step 2 — Match All Responses

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -mc all
```

Inspect how the application responds to different inputs.

### Step 3 — Identify Response Patterns

Compare:

- Status codes
- Response sizes
- Word counts
- Line counts
- Response times

### Step 4 — Apply Specific Matchers

For example:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -mc 200,301,302,403 \
  -ms 1250
```

### Step 5 — Investigate Interesting Results

Review the responses and determine whether they represent actual resources, generic error pages, redirects, or other application behavior.

## 14. Common Mistakes

| Mistake | Explanation | Solution |
|---|---|---|
| Trusting status code 200 | Applications can return 200 for nonexistent resources | Compare response characteristics |
| Ignoring 403 responses | Restricted resources may still be interesting | Investigate access behavior |
| Using only response size | Different responses can have identical sizes | Combine multiple characteristics |
| Using overly broad regex patterns | Can produce many irrelevant results | Use specific patterns |
| Ignoring default matchers | Some response codes may not be displayed | Use `-mc all` when appropriate |
| Combining matchers incorrectly | OR and AND produce different results | Select `-mmode` deliberately |
| Treating slow responses as proof | Network conditions can affect response time | Repeat and validate observations |

## 15. Practical Exercise

Use a local test application or another explicitly authorized target.

### Task 1 — Status Code Matching

Run FFUF using:

```bash
-mc 200
```

Then repeat using:

```bash
-mc 200,301,302,403
```

Compare the results.

### Task 2 — Match All Responses

Run:

```bash
-mc all
```

Observe which response codes appear outside the default matcher set.

### Task 3 — Response Size Matching

Use:

```bash
-ms 1250
```

Observe which responses have the specified size.

### Task 4 — Regular Expression Matching

Use:

```bash
-mr "(?i)admin"
```

Identify responses containing the specified text.

### Task 5 — Combining Matchers

Run the following command:

```bash
-mc 200 -mr "admin" -mmode and
```

Then change the mode:

```bash
-mc 200 -mr "admin" -mmode or
```

Compare the results and explain why they differ.

### Task 6 — Analysis

Answer these questions:

1. What is the difference between `-mc` and `-ms`?
2. Which option matches response word count?
3. Which option matches response line count?
4. How does `-mr` work?
5. What is the purpose of `-mt`?
6. What is the difference between OR and AND matcher modes?
7. Why should a status code of 200 not automatically be considered a successful discovery?

## 16. Key Takeaways

- Matchers determine which HTTP responses FFUF keeps and displays.
- `-mc` matches HTTP status codes.
- `-ms` matches response size.
- `-mw` matches response word count.
- `-ml` matches response line count.
- `-mr` matches regular expressions against response headers and body.
- `-mt` matches response time to the first response byte.
- `-mmode` controls how multiple matchers are combined.
- OR requires at least one matching condition, while AND requires every condition.
- Response analysis is essential for identifying interesting results and avoiding false positives.

## 17. Next Lesson

In the next lesson, we will explore **Filters and Noise Reduction**.

We will learn how to remove unwanted responses using filter options, distinguish useful results from repetitive responses, and improve the readability of FFUF output.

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