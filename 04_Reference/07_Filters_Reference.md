# 07 — Filters Reference

## 1. Overview

FFUF uses filters to remove HTTP responses that are not relevant to the current fuzzing operation.

During fuzzing, an application may return many responses that share similar characteristics. These responses can make it difficult to identify meaningful results.

Filters help reduce this noise by excluding responses based on specific properties.

FFUF supports filtering by:

- HTTP status code
- Response size
- Response word count
- Response line count
- Response content using regular expressions
- Response time

The main purpose of filtering is to reduce false positives and make interesting responses easier to identify.

### 1.1 Filter Options

| Option | Description |
|---|---|
| `-fc` | Filter HTTP status codes |
| `-fs` | Filter response size |
| `-fw` | Filter response word count |
| `-fl` | Filter response line count |
| `-fr` | Filter response content using a regular expression |
| `-ft` | Filter response time |
| `-fmode` | Define how multiple filters are combined |

### 1.2 Filter Processing

FFUF processes responses using the following general sequence:

1. Send an HTTP request.
2. Receive the HTTP response.
3. Evaluate the response against configured matchers.
4. Discard responses that do not satisfy the matcher conditions.
5. Evaluate matching responses against configured filters.
6. Discard responses that satisfy the filter conditions.
7. Display and retain the remaining results.

A response that matches a filter is removed from the results.

**Important:** Filters do not prevent FFUF from sending requests. They determine which responses are retained after the requests have been processed.

---

## 2. HTTP Status Code Filter — `-fc`

The `-fc` option removes responses according to their HTTP status codes.

Syntax:

```bash
-fc STATUS_CODE
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fc 404
```

Responses with status code `404` are excluded.

### 2.1 Multiple Status Codes

Multiple status codes can be specified using commas.

```bash
-fc 403,404,500
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fc 403,404,500
```

This excludes responses with status codes `403`, `404`, and `500`.

### 2.2 Status Code Ranges

Status code ranges can be specified using a dash.

```bash
-fc 400-499
```

Multiple codes and ranges can also be combined:

```bash
-fc 400-403,404,500
```

### 2.3 Common Use Cases

Status code filtering is useful when:

- Removing ordinary `404 Not Found` responses.
- Excluding access-denied responses from a particular analysis.
- Removing known application error responses.
- Narrowing down results to a smaller set of status codes.

**Important:** A `403 Forbidden` response can still be interesting during an assessment. Do not automatically exclude it unless it is irrelevant to your objective.

---

## 3. Response Size Filter — `-fs`

The `-fs` option removes responses according to their response size.

Syntax:

```bash
-fs SIZE
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -fs 850
```

Responses with a measured size of `850` are excluded.

### 3.1 Why Response Size Filtering Matters

Some applications return the same response for both existing and nonexistent paths.

Example:

| Requested path | Status | Response size |
|---|---:|---:|
| `/admin` | 200 | 850 |
| `/dashboard` | 200 | 1200 |
| `/api` | 200 | 1500 |
| `/unknown` | 200 | 850 |

In this example, the nonexistent path returns the same response size as `/admin`.

Filtering size `850` removes both responses.

This demonstrates why response size filtering must be used carefully: it can remove legitimate results when they share the same response characteristics as unwanted responses.

### 3.2 Multiple Response Sizes

```bash
-fs 850,1200,1500
```

### 3.3 Response Size Ranges

```bash
-fs 800-1200
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -fs 800-1200
```

Responses within the specified size range are excluded.

### 3.4 When to Use Response Size Filtering

Use `-fs` when:

- A target returns a consistent default page.
- Nonexistent paths share a predictable response size.
- You have identified a known response pattern.
- You want to remove repeated responses from the output.

---

## 4. Word Count Filter — `-fw`

The `-fw` option removes responses according to their word count.

Syntax:

```bash
-fw WORD_COUNT
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -fw 25
```

Responses containing exactly `25` words are excluded.

### 4.1 Why Word Count Filtering Matters

Response sizes can change even when the overall response structure remains similar.

For example, an application may reflect the requested path inside its response:

```html
<h1>Page not found: admin</h1>
```

Another request may return:

```html
<h1>Page not found: dashboard</h1>
```

The response sizes can differ because the reflected values have different lengths.

However, both responses may contain the same number of words.

Word count filtering can therefore help remove false positives that response size filtering does not reliably identify.

### 4.2 Multiple Word Counts

```bash
-fw 10,20,25
```

### 4.3 Word Count Ranges

```bash
-fw 20-30
```

### 4.4 How Word Count Is Calculated

FFUF counts whitespace-separated strings in the response.

This makes word count useful for identifying responses with similar textual structures, even when their exact sizes differ.

---

## 5. Line Count Filter — `-fl`

The `-fl` option removes responses according to their line count.

Syntax:

```bash
-fl LINE_COUNT
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -fl 15
```

Responses with `15` lines are excluded.

### 5.1 Multiple Line Counts

```bash
-fl 5,10,15
```

### 5.2 Line Count Ranges

```bash
-fl 10-20
```

### 5.3 When to Use Line Count Filtering

Line count filtering can be useful when:

- Responses have predictable line structures.
- Default error pages contain a consistent number of lines.
- Response sizes vary but line counts remain stable.
- You want to remove repeated response templates.

In many situations, word count is more specific than line count. Prefer the metric that best distinguishes the responses in your test environment.

---

## 6. Regular Expression Filter — `-fr`

The `-fr` option removes responses based on a regular expression.

Syntax:

```bash
-fr 'REGULAR_EXPRESSION'
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -fr 'Page not found'
```

Responses containing the specified pattern are excluded.

### 6.1 Filter a Specific String

```bash
-fr 'Access denied'
```

This removes responses containing the text `Access denied`.

### 6.2 Case-Insensitive Filtering

Regular expressions are case-sensitive by default.

Use `(?i)` to enable case-insensitive matching.

```bash
-fr '(?i)page not found'
```

This can match variations such as:

```text
Page not found
PAGE NOT FOUND
page not found
```

### 6.3 Filter a Pattern

Example:

```bash
-fr 'error[0-9]+'
```

This removes responses containing `error` followed by one or more digits.

Examples:

```text
error1
error25
error404
```

### 6.4 Filter Response Headers

FFUF evaluates the regular expression against response headers and body together.

Example:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u 'http://127.0.0.1:8000/search?FUZZ=https://example.test/' \
  -mc all \
  -fr 'Location: https://example\.test'
```

This excludes responses containing the specified `Location` header pattern.

### 6.5 Use FUZZ in a Filter Expression

FFUF can substitute the actual input payload into a filter expression containing the `FUZZ` keyword.

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=FUZZ' \
  -mc all \
  -fr 'FUZZ'
```

This removes responses that reflect the submitted value.

**Important:** Reflected input is not automatically a false positive or a vulnerability. Decide whether reflection is relevant to the objective before filtering it out.

---

## 7. Response Time Filter — `-ft`

The `-ft` option removes responses based on the time to the first response byte.

The value is expressed in milliseconds.

Syntax:

```bash
-ft >TIME
-ft <TIME
```

### 7.1 Filter Responses Taking Longer Than a Threshold

```bash
-ft >1000
```

Responses with a time to first response byte greater than `1000` milliseconds are excluded.

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=FUZZ' \
  -mc all \
  -ft '>1000'
```

### 7.2 Filter Responses Faster Than a Threshold

```bash
-ft <500
```

Responses with a time to first response byte below `500` milliseconds are excluded.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -ft '<500'
```

### 7.3 Timing-Based Filtering

Timing filters can help isolate responses with unusual processing times.

Potential use cases:

- Removing consistently fast default responses.
- Isolating unusually slow responses.
- Comparing application behavior.
- Investigating timing-related behavior under controlled conditions.

Network latency, server load, rate limiting, and concurrency can all affect response timing.

A timing difference alone is not proof of a vulnerability.

---

## 8. Combining Multiple Filters

FFUF supports combining multiple filter conditions.

The `-fmode` option determines how multiple filters are evaluated.

Supported values:

| Mode | Behavior |
|---|---|
| `or` | A response is excluded if it matches at least one filter. |
| `and` | A response is excluded only if it matches every filter. |

The default filter mode is `or`.

### 8.1 OR Mode

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -fc 404 \
  -fs 850 \
  -fmode or
```

A response is excluded if:

- Its status code is `404`, OR
- Its response size is `850`.

Only one filter condition needs to match for the response to be removed.

### 8.2 AND Mode

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -fc 404 \
  -fs 850 \
  -fmode and
```

A response is excluded only if:

- Its status code is `404`, AND
- Its response size is `850`.

Both conditions must match.

### 8.3 Combining Three Filters

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -fc 404 \
  -fs 850 \
  -fr 'Page not found' \
  -fmode and
```

A response is excluded only if all three conditions are satisfied:

1. Status code is `404`.
2. Response size is `850`.
3. Response contains `Page not found`.

### 8.4 Matcher Mode vs. Filter Mode

FFUF uses two separate options for combining conditions:

| Option | Applies to | Default |
|---|---|---|
| `-mmode` | Multiple matchers | `or` |
| `-fmode` | Multiple filters | `or` |

Do not confuse these options.

Example:

```bash
-mc 200 -mr 'Dashboard' -mmode and
```

This combines matcher conditions.

Example:

```bash
-fc 404 -fs 850 -fmode and
```

This combines filter conditions.

---

## 9. Filter Selection Strategies

Different testing situations require different filtering approaches.

### 9.1 Remove Standard 404 Responses

```bash
-fc 404
```

Use when ordinary not-found responses are not relevant.

### 9.2 Remove Multiple Status Codes

```bash
-fc 403,404,500
```

Use when these responses are outside the current investigation objective.

### 9.3 Remove a Common Response Size

```bash
-mc all -fs 850
```

Use when the application returns a consistent response size for nonexistent resources.

### 9.4 Remove a Common Error Message

```bash
-mc all -fr '(?i)page not found'
```

Use when the application returns a recognizable default error message.

### 9.5 Remove Responses with a Known Word Count

```bash
-mc all -fw 25
```

Use when default responses have a consistent word count.

### 9.6 Remove Responses Based on Timing

```bash
-mc all -ft '<500'
```

Use when responses below a known timing threshold are irrelevant.

### 9.7 Combine Multiple Conditions

```bash
-mc all -fc 404 -fs 850 -fmode or
```

Use when either condition is sufficient to identify an unwanted response.

---

## 10. Auto-Calibration and Filtering

FFUF includes automatic calibration through the `-ac` option.

Auto-calibration helps identify common response patterns generated by the application.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ac
```

FFUF sends calibration requests and uses the observed responses to configure filtering behavior.

Related options:

| Option | Description |
|---|---|
| `-ac` | Enable automatic calibration |
| `-acc` | Provide custom calibration strings |
| `-ach` | Enable per-host calibration |
| `-ack` | Set a custom calibration keyword |
| `-acs` | Select calibration strategies |

### 10.1 When to Use Auto-Calibration

Auto-calibration can be useful when:

- The application returns custom 404 pages.
- Unknown paths return HTTP 200.
- Response sizes vary between requests.
- Manual filter values are difficult to determine.

### 10.2 Auto-Calibration Limitations

Auto-calibration does not guarantee that every false positive will be removed.

Potential issues include:

- Dynamic content.
- Random response identifiers.
- Session-dependent responses.
- Host-specific behavior.
- Application responses that resemble calibration responses.

Always inspect the results.

For a complete explanation, see `02_FFUF_CLI_Flags.md` and `16_Configuration_Reference.md` when relevant.

---

## 11. Interactive Filter Adjustment

FFUF supports an interactive console during execution.

Press `ENTER` while FFUF is running to pause the job and enter interactive mode.

Example:

```text
entering interactive mode
type "help" for a list of commands, or ENTER to resume.
>
```

You can adjust filters without immediately restarting the entire operation.

Common commands:

| Command | Purpose |
|---|---|
| `fc [value]` | Configure status code filter |
| `fl [value]` | Configure line count filter |
| `fw [value]` | Configure word count filter |
| `fs [value]` | Configure response size filter |
| `ft [value]` | Configure response time filter |
| `afc [value]` | Append status code filter |
| `afl [value]` | Append line count filter |
| `afw [value]` | Append word count filter |
| `afs [value]` | Append response size filter |
| `aft [value]` | Append response time filter |
| `show` | Display current results |
| `restart` | Restart the current job |
| `savejson [filename]` | Save current results as JSON |
| `resume` | Resume execution |

### 11.1 Example: Add a Status Filter

During an active operation:

```text
> fc 404
```

This configures the status code filter.

### 11.2 Example: Append Another Filter Value

```text
> afc 403
```

This appends another status code to the existing filter.

### 11.3 Clear a Filter

```text
> fc none
```

This clears the status code filter.

### 11.4 Important Behavior

When filters are changed interactively, FFUF reapplies the updated filtering rules to results already retained in memory.

However, previously discarded responses are not stored for restoration.

Therefore:

- Tightening a filter can remove previously retained results.
- Relaxing a filter cannot restore responses already discarded.
- Restarting the job is necessary when previously discarded responses need to be evaluated again.

See the official interactive console documentation for the complete command list.

---

## 12. Common Filtering Problems

### 12.1 No Results Are Displayed

Possible causes:

- The filter is too broad.
- Multiple filters are combined using OR.
- The filter removes responses that were actually relevant.
- The matcher configuration is too restrictive.

Start with a broad configuration:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all
```

Then add filters one at a time.

### 12.2 Too Many Results Remain

Possible causes:

- The filter does not describe the default response accurately.
- The application uses dynamic error pages.
- Response sizes differ between requests.
- The filter uses the wrong metric.

Consider comparing:

- Status code
- Response size
- Word count
- Line count
- Response content

### 12.3 Legitimate Results Disappear

Possible causes:

- The filter matches both valid and invalid responses.
- A response size is shared by multiple resources.
- The regular expression is too broad.
- Multiple filters are combined incorrectly.

Review the filter configuration and repeat the operation if necessary.

### 12.4 OR and AND Produce Different Results

Remember:

```bash
-fmode or
```

removes a response if any configured filter matches.

```bash
-fmode and
```

removes a response only if every configured filter matches.

Use the mode that reflects the actual conditions you want to exclude.

### 12.5 Dynamic Content Causes Inconsistent Results

Some applications generate dynamic content such as:

- Timestamps
- Request identifiers
- Random tokens
- Session information
- Dynamic error messages

In these situations, exact response size and content filters may be unreliable.

Try word count, line count, or auto-calibration when appropriate.

---

## 13. Practical Examples

All examples use the local FFUF training environment.

### Example 1 — Filter 404 Responses

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fc 404
```

**Objective:** Remove ordinary not-found responses.

### Example 2 — Filter Multiple Status Codes

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fc 403,404,500
```

**Objective:** Exclude selected status codes.

### Example 3 — Filter a Known Response Size

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -fs 850
```

**Objective:** Remove responses with a known default size.

The size is illustrative. Determine the actual response size from your lab before using this filter.

### Example 4 — Filter by Word Count

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -fw 25
```

**Objective:** Remove responses with a known word count.

### Example 5 — Filter by Response Content

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -fr '(?i)page not found'
```

**Objective:** Remove responses containing a common error message.

### Example 6 — Combine Status and Size Filters

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -fc 404 \
  -fs 850 \
  -fmode or
```

**Objective:** Exclude responses matching either condition.

### Example 7 — Use Auto-Calibration

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ac
```

**Objective:** Allow FFUF to identify common response patterns automatically.

---

## 14. Quick Reference

| Option | Example | Purpose |
|---|---|---|
| `-fc` | `-fc 404` | Filter status code |
| `-fc` | `-fc 403,404` | Filter multiple status codes |
| `-fc` | `-fc 400-499` | Filter a status code range |
| `-fs` | `-fs 850` | Filter response size |
| `-fs` | `-fs 800-1200` | Filter response size range |
| `-fw` | `-fw 25` | Filter word count |
| `-fl` | `-fl 15` | Filter line count |
| `-fr` | `-fr 'Page not found'` | Filter response content |
| `-fr` | `-fr '(?i)admin'` | Case-insensitive regex filter |
| `-ft` | `-ft '>1000'` | Filter responses slower than threshold |
| `-ft` | `-ft '<500'` | Filter responses faster than threshold |
| `-fmode` | `-fmode or` | Exclude if any filter matches |
| `-fmode` | `-fmode and` | Exclude only if all filters match |
| `-ac` | `-ac` | Enable automatic calibration |

---

## 15. Related References

| File | Description |
|---|---|
| `01_FFUF_Commands.md` | General FFUF command reference. |
| `02_FFUF_CLI_Flags.md` | Complete command-line option reference. |
| `03_FUZZ_Keyword_Reference.md` | FUZZ keyword placement and behavior. |
| `04_Wordlist_Reference.md` | Wordlist preparation and usage. |
| `05_HTTP_Methods_Reference.md` | HTTP method reference. |
| `06_Matchers_Reference.md` | Response matching options. |
| `08_Fuzzing_Modes_Reference.md` | Fuzzing operation modes. |
| `16_Configuration_Reference.md` | Configuration and calibration settings. |
| `17_Performance_Options_Reference.md` | Performance and rate control. |

---

## 16. Official Resources

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Wiki — Matching and Filtering](https://github.com/ffuf/ffuf/wiki)
- [FFUF Wiki — CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Wiki — Interactive Console](https://github.com/ffuf/ffuf/wiki/Interactive-console)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Filters Reference<br>
  Learn • Practice • Understand
</p>