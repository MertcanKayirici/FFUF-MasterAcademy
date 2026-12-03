# Lab 22 — Advanced Matching and Filtering

## 1. Lab Overview

In this lab, you will learn how to use FFUF's matching and filtering capabilities to identify meaningful responses during fuzzing.

A fuzzing scan can generate hundreds or thousands of responses. Not every response is useful.

Some applications return:

- The same HTTP status code for different inputs.
- Similar response sizes for existing and nonexistent resources.
- Generic error pages.
- Redirects to the same destination.
- Responses with different lengths but identical application behavior.

Matching and filtering help reduce this noise and make response analysis more effective.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand FFUF matchers and filters.
- Distinguish between matching and filtering.
- Match HTTP status codes.
- Filter HTTP status codes.
- Match and filter response sizes.
- Match and filter word counts.
- Match and filter line counts.
- Use regular expressions.
- Combine multiple matching and filtering criteria.
- Understand the difference between `-mc` and `-fc`.
- Understand the difference between `-ms` and `-fs`.
- Establish response baselines.
- Analyze false positives and false negatives.
- Save and document filtered results.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| Main topic | Response analysis |
| Matchers | `-mc`, `-ms`, `-mw`, `-ml`, `-mr` |
| Filters | `-fc`, `-fs`, `-fw`, `-fl`, `-fr` |
| Target type | Local training application |

**Authorization requirement:** Perform these exercises only against systems you own or have explicit permission to assess.

---

## 2. Understanding Matchers and Filters

FFUF uses two main mechanisms to control which responses appear in the results.

### Matchers

Matchers determine which responses should be included.

For example:

```bash
-mc 200
```

This matches responses with HTTP status code `200`.

### Filters

Filters exclude responses that match a specified condition.

For example:

```bash
-fc 404
```

This filters out responses with HTTP status code `404`.

### The Difference

| Mechanism | Purpose | Example |
|---|---|---|
| Matcher | Include matching responses | `-mc 200` |
| Filter | Exclude matching responses | `-fc 404` |

### Conceptual Example

Imagine a scan generates these responses:

| Request | Status | Size |
|---|---:|---:|
| `/admin` | 200 | 1200 |
| `/dashboard` | 200 | 1450 |
| `/unknown` | 404 | 1200 |
| `/backup` | 403 | 900 |

Using:

```bash
-mc 200
```

includes:

- `/admin`
- `/dashboard`

Using:

```bash
-fc 404
```

excludes:

- `/unknown`

The examples are illustrative. Actual response characteristics depend on the target application.

---

## 3. Understanding Default Matching Behavior

FFUF has default matching behavior when no explicit status matcher is supplied.

The commonly used default status matcher set includes:

```text
200, 204, 301, 302, 307, 401, 403, 405, 500
```

You can override the default matcher with `-mc`.

For example:

```bash
-mc all
```

matches all HTTP status codes.

### Why Use `-mc all`?

During initial reconnaissance, you may want to observe all response codes.

This can help identify:

- Successful responses.
- Redirects.
- Authentication requirements.
- Authorization restrictions.
- Method restrictions.
- Server errors.
- Not-found responses.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all
```

### Important Consideration

Matching all responses can generate a large amount of output.

Use it when you need a complete view of the response behavior, especially during baseline analysis.

---

## 4. HTTP Status Code Matching

The `-mc` option matches responses by HTTP status code.

### Match a Single Status Code

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200
```

Only responses with status code `200` are included.

### Match Multiple Status Codes

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200,301,302,403
```

This includes responses with any of the specified status codes.

### Match All Status Codes

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all
```

### When Should You Use Status Matching?

| Objective | Example |
|---|---|
| Find successful responses | `-mc 200` |
| Identify redirects | `-mc 301,302,307` |
| Find restricted resources | `-mc 401,403` |
| Identify unsupported methods | `-mc 405` |
| Inspect every response | `-mc all` |

A status code is an observation, not proof that a resource is useful or vulnerable.

---

## 5. HTTP Status Code Filtering

The `-fc` option excludes responses by HTTP status code.

### Filter a Single Status Code

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fc 404
```

Responses with status code `404` are excluded.

### Filter Multiple Status Codes

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fc 404,403
```

Responses with either status code are excluded.

### Match vs Filter

| Command | Behavior |
|---|---|
| `-mc 200` | Includes only status 200 |
| `-fc 404` | Excludes status 404 |
| `-mc all` | Includes all status codes |
| `-fc 403,404` | Excludes 403 and 404 |

### Practical Example

Start with:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all
```

Observe the status codes.

Then repeat with:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fc 404
```

Compare the output.

---

## 6. Response Size Matching and Filtering

Response size is one of the most useful metrics for identifying unusual responses.

FFUF provides:

- `-ms`: Match response size.
- `-fs`: Filter response size.

### Match a Specific Response Size

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ms 1200
```

Only responses with the specified size are included.

### Filter a Specific Response Size

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fs 1200
```

Responses with the specified size are excluded.

### Why Is Response Size Useful?

Some applications return a custom not-found page with status code `200`.

For example:

| Request | Status | Size |
|---|---:|---:|
| `/admin` | 200 | 1500 |
| `/dashboard` | 200 | 1800 |
| `/random123` | 200 | 1500 |

A status-only matcher would include all three responses.

However, response size may help identify that `/random123` behaves like a generic not-found response.

### Important Warning

Response size is not a reliable proof of resource existence.

Different resources may have identical sizes, and dynamic content may change the size of otherwise identical responses.

Always inspect the response body and verify interesting results.

---

## 7. Word Count Matching and Filtering

FFUF provides word-count controls.

- `-mw`: Match word count.
- `-fw`: Filter word count.

### Match a Word Count

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mw 100
```

Only responses with the specified word count are included.

### Filter a Word Count

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fw 100
```

Responses with the specified word count are excluded.

### Why Use Word Counts?

Two responses may have different byte sizes but similar word counts.

Word counts provide another comparison metric.

Example:

| Response | Size | Words |
|---|---:|---:|
| Response A | 1200 | 100 |
| Response B | 1450 | 100 |
| Response C | 900 | 60 |

Filtering by word count may help separate responses with different content structures.

### Important Consideration

Word counts are measurements, not semantic analysis.

A response with 100 words is not necessarily equivalent to another response with 100 words.

---

## 8. Line Count Matching and Filtering

FFUF also supports line-count matching and filtering.

- `-ml`: Match line count.
- `-fl`: Filter line count.

### Match a Line Count

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ml 25
```

Only responses with the specified line count are included.

### Filter a Line Count

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fl 25
```

Responses with the specified line count are excluded.

### Why Use Line Counts?

Line counts can help identify response patterns.

For example:

| Response | Lines |
|---|---:|
| Response A | 25 |
| Response B | 25 |
| Response C | 8 |

If many nonexistent resources return 25 lines, filtering that value may reduce noise.

However, do not assume that equal line counts indicate equal content.

---

## 9. Regular Expression Matching and Filtering

FFUF supports regular expressions for response analysis.

Two important options are:

- `-mr`: Match regular expression.
- `-fr`: Filter regular expression.

### Match a Regular Expression

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mr "admin"
```

This includes responses whose content matches the specified expression.

### Filter a Regular Expression

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fr "Page not found"
```

This excludes responses whose content matches the specified expression.

### Example: Identify a Response Marker

Suppose a local application returns a response containing:

```text
Welcome to the administration panel
```

You can search for a relevant marker:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mr "administration panel"
```

### Example: Exclude a Generic Error Message

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fr "Page not found"
```

### Regular Expression Basics

| Pattern | Meaning |
|---|---|
| `admin` | Matches the text `admin`. |
| `^Welcome` | Matches text beginning with `Welcome`. |
| `error$` | Matches text ending with `error`. |
| `admin\|login` | Matches `admin` or `login`. |
| `[0-9]+` | Matches one or more digits. |

Regular expression behavior depends on the expression and the response content being evaluated.

Use small test expressions before applying complex patterns to large scans.

---

## 10. Combining Multiple Matchers

You can combine multiple matching criteria.

For example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200,403 \
  -ms 1200
```

This applies both a status-code condition and a response-size condition.

### Combining Matchers

| Option | Condition |
|---|---|
| `-mc 200,403` | Match selected status codes |
| `-ms 1200` | Match the specified response size |

When multiple matcher criteria are supplied, FFUF evaluates them according to its matcher behavior and configuration.

Do not assume that separate matcher options automatically behave as independent alternatives.

### Practical Advice

Start with one matcher.

Then add another condition and compare the result set.

This makes it easier to understand which condition changes the output.

---

## 11. Combining Multiple Filters

Filters can also be combined.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fc 404 \
  -fs 1200
```

This excludes responses matching the specified status-code and response-size filters.

### Example with Word and Line Counts

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fw 100 \
  -fl 25
```

### Important Consideration

Combining filters can remove too many responses.

A useful result may be excluded if it shares a property with a generic response.

Use a baseline and inspect representative results before relying on aggressive filtering.

---

## 12. Understanding Matchers and Filters Together

Matchers and filters can be used in the same scan.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -fc 404 \
  -fs 1200
```

The matcher allows all status codes to be considered.

The filters then exclude responses matching the specified conditions.

### Conceptual Processing

```text
Wordlist
   |
   v
Generate HTTP requests
   |
   v
Receive responses
   |
   v
Apply matching conditions
   |
   v
Apply filtering conditions
   |
   v
Display remaining results
```

### Important

The final output depends on the combination of the configured matchers and filters.

If the results appear unexpected:

1. Remove all filters.
2. Run with `-mc all`.
3. Inspect the baseline.
4. Add one filter at a time.
5. Compare the results after each change.

---

## 13. Establishing a Response Baseline

A baseline helps identify responses that are normal for the target.

Before applying filters, send requests to:

- A known existing route.
- A deliberately nonexistent route.
- A known restricted route, if available.

Example:

```bash
curl -i http://127.0.0.1:8000/
```

```bash
curl -i http://127.0.0.1:8000/admin
```

```bash
curl -i http://127.0.0.1:8000/this-route-should-not-exist
```

Record the observations.

| Request | Status | Size | Words | Lines |
|---|---:|---:|---:|---:|
| `/` | Actual value | Actual value | Actual value | Actual value |
| `/admin` | Actual value | Actual value | Actual value | Actual value |
| Nonexistent route | Actual value | Actual value | Actual value | Actual value |

Use your actual measurements.

### Why Is This Important?

Imagine a target returns:

```text
HTTP 200
```

for both existing and nonexistent resources.

Status-code matching alone may not distinguish them.

Response size, word count, line count, redirects, and body content can provide additional evidence.

A baseline gives you a reference for those comparisons.

---

## 14. Autocalibration Preview

FFUF also provides automatic calibration.

The `-ac` option enables autocalibration.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ac
```

Autocalibration helps FFUF identify certain recurring response patterns and adjust filtering behavior.

It can be useful when the application returns similar responses for nonexistent resources.

### Per-Host Calibration

The `-ach` option enables per-host autocalibration.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ach
```

This is particularly relevant when fuzzing multiple hosts.

### Important Consideration

Autocalibration does not guarantee that every false positive will be removed.

It can also affect which results are displayed.

You will study this feature in detail in Lab 23 — Autocalibration.

---

## 15. Saving Results

Save the results as JSON.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/matching-filtering-results.json \
  -of json
```

Inspect the output.

**Linux:**

```bash
cat results/matching-filtering-results.json
```

**Windows PowerShell:**

```powershell
Get-Content results/matching-filtering-results.json
```

### Suggested Documentation Table

| Request | Status | Size | Words | Lines | Observation |
|---|---:|---:|---:|---:|---|
| `/admin` | Actual value | Actual value | Actual value | Actual value | Record behavior |
| `/dashboard` | Actual value | Actual value | Actual value | Actual value | Record behavior |
| `/unknown` | Actual value | Actual value | Actual value | Actual value | Record behavior |

Record actual measurements rather than copying illustrative values.

---

## 16. Common Mistakes

| Mistake | Why It Is a Problem | Recommended Action |
|---|---|---|
| Confusing matchers with filters | They perform opposite selection roles. | Understand inclusion and exclusion. |
| Using only status codes | Different resources can return identical codes. | Compare additional response metrics. |
| Applying size filters without a baseline | Useful responses may be hidden. | Measure baseline responses first. |
| Assuming equal sizes mean equal content | Different content can have the same size. | Inspect response bodies. |
| Using complex regex immediately | Incorrect patterns can remove or include unexpected results. | Test simple expressions first. |
| Combining many filters too early | The result set may become misleading. | Add filters incrementally. |
| Ignoring response redirects | Redirect behavior may be relevant. | Inspect response headers and destinations. |
| Trusting HTTP 200 automatically | Custom error pages may also return 200. | Verify the response content. |
| Treating autocalibration as perfect | It cannot eliminate every false positive. | Review results manually. |
| Ignoring target behavior | Dynamic applications may produce changing response metrics. | Repeat baseline measurements when necessary. |

---

## 17. Practical Exercises

Complete these exercises using the local training environment.

### Exercise 1 — Inspect All Responses

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all
```

Tasks:

- Record the returned status codes.
- Identify different response types.
- Compare the results with known routes.
- Identify responses that require manual inspection.

### Exercise 2 — Match HTTP 200

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200
```

Tasks:

- Identify which responses are included.
- Compare the output with Exercise 1.
- Explain what the matcher does.

### Exercise 3 — Filter HTTP 404

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -fc 404
```

Tasks:

- Identify which responses are excluded.
- Compare the result count.
- Explain the difference between `-mc` and `-fc`.

### Exercise 4 — Investigate Response Sizes

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all
```

Tasks:

- Record response sizes.
- Identify recurring sizes.
- Compare known and nonexistent routes.
- Explain why response size alone is insufficient.

### Exercise 5 — Match a Specific Size

Choose an actual response size from your scan.

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ms SIZE \
  -mc all
```

Replace `SIZE` with your measured value.

Tasks:

- Identify matching responses.
- Compare them with the original scan.
- Explain the purpose of `-ms`.

### Exercise 6 — Filter a Specific Size

Use the same measured value.

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fs SIZE \
  -mc all
```

Tasks:

- Identify excluded responses.
- Compare the result with Exercise 5.
- Explain the purpose of `-fs`.

### Exercise 7 — Test Word and Line Counts

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all
```

Inspect the word and line counts.

Then test:

```bash
-mw 100
```

And:

```bash
-ml 25
```

Tasks:

- Explain the difference between word count and line count.
- Record matching responses.
- Explain why these measurements do not prove resource existence.

### Exercise 8 — Test Regular Expression Matching

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mr "admin" \
  -mc all
```

Tasks:

- Explain what the expression searches for.
- Record matching responses.
- Compare the result with the original scan.

### Exercise 9 — Test Regular Expression Filtering

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fr "Page not found" \
  -mc all
```

Tasks:

- Explain what the filter excludes.
- Record the remaining results.
- Explain why the response text must match the expression.

### Exercise 10 — Combine Multiple Filters

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -fc 404 \
  -fs SIZE
```

Replace `SIZE` with a measured baseline value.

Tasks:

- Explain how both filters affect the output.
- Compare the result with the unfiltered scan.
- Identify whether useful responses may have been excluded.

### Exercise 11 — Try Autocalibration

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ac
```

Tasks:

- Observe the output.
- Compare it with your baseline.
- Explain what autocalibration attempts to accomplish.
- Identify why manual verification remains important.

### Exercise 12 — Save JSON Results

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/matching-filtering-results.json \
  -of json
```

Tasks:

- Verify that the JSON file exists.
- Inspect the results.
- Record response metrics.
- Document interesting findings.

---

## 18. Knowledge Check

Answer these questions before continuing.

**Q1.** What is the difference between a matcher and a filter?

**Q2.** What does `-mc` do?

**Q3.** What does `-fc` do?

**Q4.** What is the difference between `-ms` and `-fs`?

**Q5.** What do `-mw` and `-fw` measure?

**Q6.** What do `-ml` and `-fl` measure?

**Q7.** What is the purpose of `-mr`?

**Q8.** What is the purpose of `-fr`?

**Q9.** Why is response size useful during fuzzing?

**Q10.** Why can filtering by response size create false negatives?

**Q11.** Why should a baseline be established before applying filters?

**Q12.** What does `-ac` do?

**Q13.** Why should autocalibration results still be reviewed manually?

**Q14.** Why is an HTTP 200 response not sufficient proof that a resource exists?

---

## 19. Completion Checklist

- [ ] Started the local training server.
- [ ] Inspected the initial response behavior.
- [ ] Understood matchers and filters.
- [ ] Used `-mc`.
- [ ] Used `-fc`.
- [ ] Used `-ms`.
- [ ] Used `-fs`.
- [ ] Used `-mw`.
- [ ] Used `-fw`.
- [ ] Used `-ml`.
- [ ] Used `-fl`.
- [ ] Used `-mr`.
- [ ] Used `-fr`.
- [ ] Combined multiple matching criteria.
- [ ] Combined multiple filtering criteria.
- [ ] Established a response baseline.
- [ ] Tested autocalibration.
- [ ] Saved JSON results.
- [ ] Documented response characteristics.
- [ ] Completed practical exercises.
- [ ] Completed the knowledge check.

---

## 20. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 18 | Multiple Wordlist Fuzzing | Introduces multiple input sources. |
| Lab 19 | Clusterbomb Operations | Explores Cartesian product combinations. |
| Lab 20 | Pitchfork Operations | Explores positional input pairing. |
| Lab 21 | Sniper Operations | Explores independent fuzzing positions. |
| Lab 23 | Autocalibration | Explores automatic response calibration. |
| Lab 24 | Recursive Fuzzing | Explores recursive content discovery. |

---

## 21. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Matchers Implementation](https://github.com/ffuf/ffuf/tree/master/pkg/filter)
- [SecLists Wordlists](https://github.com/danielmiessler/SecLists)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 22 — Advanced Matching and Filtering<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>