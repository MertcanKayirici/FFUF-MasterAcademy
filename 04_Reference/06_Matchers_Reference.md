# 06 — Matchers Reference

## 1. Overview

FFUF uses matchers to determine which HTTP responses should be considered relevant and displayed in the results.

During a fuzzing operation, FFUF sends requests and evaluates the responses against the configured matching criteria.

Matchers can inspect:

- HTTP status codes
- Response size
- Response word count
- Response line count
- Response content using regular expressions
- Response time

The primary purpose of matchers is to identify responses that satisfy specific conditions.

### 1.1 Matcher Options

| Option | Description |
|---|---|
| `-mc` | Match HTTP status codes |
| `-ms` | Match HTTP response size |
| `-mw` | Match response word count |
| `-ml` | Match response line count |
| `-mr` | Match response content using a regular expression |
| `-mt` | Match response time |
| `-mmode` | Define how multiple matchers are combined |

### 1.2 Matcher Processing

FFUF evaluates responses using the following general sequence:

1. Send an HTTP request.
2. Receive the HTTP response.
3. Evaluate the response against configured matchers.
4. Discard responses that do not satisfy the matcher conditions.
5. Evaluate matching responses against configured filters.
6. Discard responses that satisfy the filter conditions.
7. Display and retain the remaining results.

A response must pass the matcher stage before it can be considered for filtering and output.

---

## 2. HTTP Status Code Matcher — `-mc`

The `-mc` option matches responses according to their HTTP status codes.

Syntax:

```bash
-mc STATUS_CODE
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200
```

Only responses with status code `200` are matched.

### 2.1 Multiple Status Codes

Multiple status codes can be specified using commas.

```bash
-mc 200,301,302,403
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200,301,302,403
```

### 2.2 Status Code Ranges

Status code ranges can be specified using a dash.

```bash
-mc 200-299
```

Multiple ranges can also be combined:

```bash
-mc 200-299,301-302,401-403
```

### 2.3 Match All Responses

The special value `all` matches every HTTP status code.

```bash
-mc all
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all
```

This is particularly useful when investigating applications that return unusual status codes or when response filtering will be performed using other criteria.

### 2.4 Default Status Matcher

FFUF's default status matcher includes:

```text
200-299,301,302,307,401,403,405,500
```

If another matcher is explicitly configured without `-mc`, FFUF does not necessarily retain this default status matcher.

For example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ms 500
```

This command uses response size as its explicit matching criterion rather than combining it automatically with the default status-code list.

---

## 3. Response Size Matcher — `-ms`

The `-ms` option matches responses according to their response size.

Syntax:

```bash
-ms SIZE
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ms 500
```

Responses with a matching size are included.

### 3.1 Why Response Size Matters

Some applications return the same status code for both existing and nonexistent paths.

Example:

| Requested path | Status | Response size |
|---|---:|---:|
| `/admin` | 200 | 850 |
| `/dashboard` | 200 | 1200 |
| `/unknown` | 200 | 850 |
| `/api` | 200 | 1500 |

Although every response has status code `200`, the response sizes differ.

This can help identify unusual responses.

### 3.2 Match Multiple Sizes

```bash
-ms 500,850,1200
```

### 3.3 Match a Size Range

```bash
-ms 800-1200
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -ms 800-1200
```

This matches responses whose measured size falls within the specified range.

**Important:** Response size alone does not establish that a resource exists. Dynamic content, error pages, reflected input, and application templates can affect response sizes.

---

## 4. Word Count Matcher — `-mw`

The `-mw` option matches responses according to their word count.

Syntax:

```bash
-mw WORD_COUNT
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mw 25
```

Only responses with a matching word count are included.

### 4.1 How Word Counting Helps

Word count can be useful when response sizes vary but the overall response structure remains similar.

Example:

| Requested path | Response size | Word count |
|---|---:|---:|
| `/admin` | 900 | 25 |
| `/dashboard` | 1100 | 25 |
| `/unknown` | 950 | 18 |

The first two responses have different sizes but the same word count.

This can help identify response patterns that size-based matching might not capture.

### 4.2 Multiple Word Counts

```bash
-mw 10,25,40
```

### 4.3 Word Count Ranges

```bash
-mw 20-30
```

Word counts are based on whitespace-separated strings in the response.

---

## 5. Line Count Matcher — `-ml`

The `-ml` option matches responses according to their line count.

Syntax:

```bash
-ml LINE_COUNT
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ml 15
```

Only responses with a matching line count are included.

### 5.1 Multiple Line Counts

```bash
-ml 5,10,15
```

### 5.2 Line Count Ranges

```bash
-ml 10-20
```

### 5.3 When to Use Line Count Matching

Line count matching can be useful when:

- Responses have a predictable structure.
- Response sizes vary slightly.
- Different endpoints return different numbers of lines.
- A known response pattern needs to be isolated.

Word count is often more specific than line count when both are suitable for the same task.

---

## 6. Regular Expression Matcher — `-mr`

The `-mr` option matches responses using a regular expression.

Syntax:

```bash
-mr 'REGULAR_EXPRESSION'
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -mr 'admin'
```

Responses containing a matching pattern in their response headers or body are included.

### 6.1 Match a Specific String

```bash
-mr 'Welcome'
```

This matches responses containing the text `Welcome`.

### 6.2 Case-Insensitive Matching

Regular expressions are case-sensitive by default.

Use `(?i)` to enable case-insensitive matching.

```bash
-mr '(?i)admin'
```

This can match variations such as:

```text
admin
Admin
ADMIN
```

### 6.3 Match a Pattern

Example:

```bash
-mr 'user[0-9]+'
```

This matches text containing `user` followed by one or more digits.

Examples:

```text
user1
user25
user2026
```

### 6.4 Match Response Headers

FFUF evaluates the regular expression against response headers and body together.

Example:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u 'http://127.0.0.1:8000/search?FUZZ=https://example.test/' \
  -mc all \
  -mr 'Location: https://example\.test'
```

This example searches for a matching `Location` header.

### 6.5 Use FUZZ in a Regular Expression

FFUF can substitute the actual input payload into a matcher expression containing the `FUZZ` keyword.

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=FUZZ' \
  -mc all \
  -mr 'FUZZ'
```

This can help identify responses that reflect the submitted input.

**Important:** Reflection does not automatically indicate a vulnerability. The context and handling of the reflected value must be investigated.

---

## 7. Response Time Matcher — `-mt`

The `-mt` option matches responses based on the time to the first response byte.

The value is expressed in milliseconds.

Syntax:

```bash
-mt >TIME
-mt <TIME
```

### 7.1 Match Responses Taking Longer Than a Threshold

```bash
-mt >1000
```

This matches responses with a time to first response byte greater than 1000 milliseconds.

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=FUZZ' \
  -mc all \
  -mt '>1000'
```

### 7.2 Match Responses Faster Than a Threshold

```bash
-mt <500
```

This matches responses with a time to first response byte below 500 milliseconds.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -mt '<500'
```

### 7.3 Timing-Based Analysis

Response time matching can help investigate:

- Unusually slow application responses.
- Different backend processing paths.
- Potential timing-related behavior.
- Delayed responses under controlled testing conditions.

Timing differences can also result from network latency, server load, caching, and other environmental factors.

A single slow response is not proof of a vulnerability.

---

## 8. Combining Multiple Matchers

FFUF supports combining multiple matcher conditions.

The `-mmode` option determines how multiple matchers are evaluated.

Supported values:

| Mode | Behavior |
|---|---|
| `or` | A response is matched if it satisfies at least one matcher. |
| `and` | A response is matched only if it satisfies every matcher. |

The default matcher mode is `or`.

### 8.1 OR Mode

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200 \
  -ms 1000 \
  -mmode or
```

A response is included if:

- Its status code is `200`, OR
- Its response size is `1000`.

Only one condition needs to match.

### 8.2 AND Mode

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200 \
  -ms 1000 \
  -mmode and
```

A response is included only if:

- Its status code is `200`, AND
- Its response size is `1000`.

Both conditions must match.

### 8.3 Combining Three Matchers

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200 \
  -ms 1000 \
  -mr 'dashboard' \
  -mmode and
```

The response must satisfy all three conditions:

1. Status code is `200`.
2. Response size is `1000`.
3. Response contains the regular expression `dashboard`.

---

## 9. Matcher Selection Strategies

Different testing situations require different matcher combinations.

### 9.1 Basic Status Code Matching

```bash
-mc 200
```

Use when the objective is to identify successful HTTP responses.

### 9.2 Discover Responses with Multiple Status Codes

```bash
-mc 200,301,302,403
```

Use when redirects and access restrictions are also relevant.

### 9.3 Investigate Applications Returning Similar Status Codes

```bash
-mc all
```

Use when the application returns similar status codes for many different requests.

Additional filtering or matching can then isolate interesting response patterns.

### 9.4 Identify Specific Response Content

```bash
-mc all -mr 'Welcome'
```

Use when a particular string or response pattern is relevant.

### 9.5 Identify Unusually Slow Responses

```bash
-mc all -mt '>2000'
```

Use when investigating response-time differences.

### 9.6 Combine Content and Status Conditions

```bash
-mc 200 -mr 'Dashboard' -mmode and
```

Use when both a specific status code and response content are required.

---

## 10. Matchers vs. Filters

Matchers and filters inspect similar response properties, but their effects are opposite.

| Matcher | Filter | Property |
|---|---|---|
| `-mc` | `-fc` | HTTP status code |
| `-ms` | `-fs` | Response size |
| `-mw` | `-fw` | Word count |
| `-ml` | `-fl` | Line count |
| `-mr` | `-fr` | Regular expression |
| `-mt` | `-ft` | Response time |

### 10.1 Matcher

A matcher determines which responses are eligible to appear.

Example:

```bash
-mc 200
```

Only responses with status code `200` are matched.

### 10.2 Filter

A filter removes responses that match its specified condition.

Example:

```bash
-fc 404
```

Responses with status code `404` are excluded.

### 10.3 Combined Example

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -fc 404 \
  -fs 850
```

This command:

1. Matches all HTTP status codes.
2. Removes responses with status code `404`.
3. Removes responses with response size `850`.

The remaining responses are displayed.

See `07_Filters_Reference.md` for detailed filtering behavior.

---

## 11. Common Matcher Problems

### 11.1 No Results Are Displayed

Possible causes:

- No responses satisfy the configured matcher.
- The selected status code is incorrect.
- Response sizes differ from the expected values.
- The regular expression does not match.
- The selected time threshold is inappropriate.

Start with a broad configuration:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all
```

Then narrow the results using additional criteria.

### 11.2 Too Many Results

Possible causes:

- The matcher is too broad.
- `-mc all` includes every status code.
- The selected response pattern is common.
- Multiple matchers are combined using OR.

Consider using a more specific matcher or `-mmode and`.

### 11.3 Unexpected Results with Multiple Matchers

Check the matcher mode.

Example:

```bash
-mmode or
```

is not equivalent to:

```bash
-mm mode and
```

The correct option is:

```bash
-mmode and
```

### 11.4 Response Size Does Not Match Expectations

Possible causes:

- Dynamic response content.
- Different error pages.
- Redirect responses.
- Compression or response handling differences.
- Reflected input.

Inspect actual response behavior before selecting a size threshold.

### 11.5 Regular Expression Does Not Match

Possible causes:

- Incorrect regex syntax.
- Case sensitivity.
- Escaping problems.
- Unexpected response formatting.
- The target does not return the expected content.

Start with a simple expression:

```bash
-mr 'admin'
```

Then make it more specific.

### 11.6 Response Time Is Inconsistent

Possible causes:

- Network latency.
- Server load.
- Rate limiting.
- Backend processing differences.
- Concurrent requests.

Use controlled test conditions and repeat observations before drawing conclusions.

---

## 12. Practical Examples

All examples use the local training server.

### Example 1 — Match HTTP 200

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200
```

**Objective:** Display responses with status code `200`.

### Example 2 — Match Multiple Status Codes

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200,301,302,403
```

**Objective:** Include successful, redirect, and access-restricted responses.

### Example 3 — Match All Responses

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all
```

**Objective:** Inspect all returned status codes.

### Example 4 — Match Response Content

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -mr '(?i)dashboard'
```

**Objective:** Find responses containing `dashboard`, regardless of letter case.

### Example 5 — Combine Status and Content

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200 \
  -mr '(?i)admin' \
  -mmode and
```

**Objective:** Match responses that return HTTP 200 and contain `admin`.

### Example 6 — Match Response Time

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -mt '>1000'
```

**Objective:** Identify responses with a time to first response byte greater than one second.

---

## 13. Quick Reference

| Option | Example | Purpose |
|---|---|---|
| `-mc` | `-mc 200` | Match status code |
| `-mc` | `-mc 200,403` | Match multiple status codes |
| `-mc` | `-mc 200-299` | Match status code range |
| `-mc` | `-mc all` | Match all status codes |
| `-ms` | `-ms 500` | Match response size |
| `-mw` | `-mw 25` | Match word count |
| `-ml` | `-ml 15` | Match line count |
| `-mr` | `-mr 'admin'` | Match regular expression |
| `-mr` | `-mr '(?i)admin'` | Case-insensitive regex match |
| `-mt` | `-mt '>1000'` | Match response time above threshold |
| `-mt` | `-mt '<500'` | Match response time below threshold |
| `-mmode` | `-mmode or` | Match if any condition is satisfied |
| `-mmode` | `-mmode and` | Match only if all conditions are satisfied |

---

## 14. Related References

| File | Description |
|---|---|
| `01_FFUF_Commands.md` | General FFUF command reference. |
| `02_FFUF_CLI_Flags.md` | Complete command-line option reference. |
| `03_FUZZ_Keyword_Reference.md` | FUZZ keyword placement and behavior. |
| `04_Wordlist_Reference.md` | Wordlist preparation and usage. |
| `05_HTTP_Methods_Reference.md` | HTTP method reference. |
| `07_Filters_Reference.md` | Response filtering options. |
| `08_Fuzzing_Modes_Reference.md` | Fuzzing operation modes. |
| `17_Performance_Options_Reference.md` | Performance and rate control. |

---

## 15. Official Resources

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Wiki — Matching and Filtering](https://github.com/ffuf/ffuf/wiki)
- [FFUF Wiki — CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Matchers Reference<br>
  Learn • Practice • Understand
</p>