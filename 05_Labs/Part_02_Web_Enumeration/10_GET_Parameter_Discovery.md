# Lab 10 — GET Parameter Discovery

## 1. Lab Overview

In this lab, you will learn how to discover HTTP GET parameters using FFUF.

Web applications frequently accept user input through URL query parameters. These parameters can control search operations, pagination, resource selection, filtering, and other application behavior.

For example:

```text
http://127.0.0.1:8000/search?q=admin
```

Here, `q` is the parameter name and `admin` is its value.

However, applications may accept additional parameters that are not immediately visible. FFUF can help identify these parameters by systematically testing candidate names and values.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand HTTP GET query parameters.
- Distinguish parameter names from parameter values.
- Discover parameter names using FFUF.
- Fuzz known parameter values.
- Build parameter and value wordlists.
- Use custom keywords for multiple insertion points.
- Establish response baselines.
- Identify potential false positives.
- Verify discovered parameters manually.
- Save and document enumeration results.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| Parameter wordlist | `wordlists/parameters.txt` |
| Value wordlist | `wordlists/query-values.txt` |
| HTTP method | GET |
| Fuzzing location | URL query string |
| Target type | Local training application |

**Authorization requirement:** Perform these exercises only against your own training environment or systems for which you have explicit permission.

---

## 2. Understanding GET Parameters

HTTP GET parameters are values transmitted through the URL.

Consider:

```text
http://example.com/search?q=security
```

The URL contains:

| Component | Value |
|---|---|
| Protocol | `http` |
| Host | `example.com` |
| Path | `/search` |
| Parameter name | `q` |
| Parameter value | `security` |

The question mark (`?`) separates the path from the query string.

The ampersand (`&`) separates multiple parameters.

### Multiple Parameters

Example:

```text
http://example.com/products?category=books&page=2
```

This request contains two parameters:

| Parameter | Value |
|---|---|
| `category` | `books` |
| `page` | `2` |

The application may use these values to determine which products to display.

### Common GET Parameter Names

| Parameter | Typical Purpose |
|---|---|
| `id` | Resource identifier |
| `page` | Pagination |
| `q` | Search query |
| `search` | Search input |
| `query` | Search or filtering input |
| `category` | Category selection |
| `sort` | Sorting |
| `limit` | Result limit |
| `debug` | Application-specific debugging behavior |
| `redirect` | Redirect destination |
| `file` | File or resource selection |
| `lang` | Language selection |

These names are common examples. Their actual behavior depends on the application.

---

## 3. Parameter Name vs. Parameter Value

Before using FFUF, understand the two main parts of a query parameter.

Consider:

```text
http://example.com/profile?id=25
```

```text
id=25
│  │
│  └── Parameter value
└───── Parameter name
```

There are two different enumeration tasks.

### Parameter Name Discovery

You know the endpoint but do not know which parameter names it accepts.

For example:

```text
http://example.com/profile?FUZZ=test
```

FFUF replaces `FUZZ` with candidate parameter names:

```text
/profile?id=test
/profile?page=test
/profile?user=test
/profile?debug=test
```

### Parameter Value Discovery

You already know the parameter name but want to investigate which values it accepts.

For example:

```text
http://example.com/profile?id=FUZZ
```

FFUF replaces `FUZZ` with candidate values:

```text
/profile?id=1
/profile?id=2
/profile?id=25
/profile?id=100
```

### Comparison

| Task | Fuzzing Position | Example |
|---|---|---|
| Parameter name discovery | Before `=` | `?FUZZ=test` |
| Parameter value discovery | After `=` | `?id=FUZZ` |

These operations should be treated separately because they answer different questions.

---

## 4. Preparing the Environment

Start the local training server.

Navigate to:

```bash
cd ffuf-lab/server
```

Start the server.

**Linux:**

```bash
python3 server.py
```

**Windows:**

```powershell
python server.py
```

Open another terminal and verify connectivity:

```bash
curl -i http://127.0.0.1:8000/
```

Return to the lab workspace:

```bash
cd ffuf-lab
```

Inspect the parameter wordlist:

```bash
cat wordlists/parameters.txt
```

Windows PowerShell:

```powershell
Get-Content wordlists/parameters.txt
```

Expected entries:

```text
id
page
search
query
category
sort
limit
debug
```

Inspect the value wordlist:

```bash
cat wordlists/query-values.txt
```

The value wordlist contains example inputs for parameter value testing.

---

## 5. Discovering GET Parameter Names

The first task is to discover possible parameter names.

Suppose you are investigating:

```text
http://127.0.0.1:8000/search
```

You know the endpoint exists, but you want to investigate which query parameters it may accept.

### Basic Parameter Name Fuzzing

Run:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u 'http://127.0.0.1:8000/search?FUZZ=test'
```

### Command Breakdown

| Option | Description |
|---|---|
| `-w` | Specifies the parameter wordlist. |
| `-u` | Defines the target URL. |
| `?` | Starts the query string. |
| `FUZZ` | Marks the parameter name insertion point. |
| `=test` | Supplies a constant test value. |

FFUF generates requests similar to:

```text
/search?id=test
/search?page=test
/search?search=test
/search?query=test
/search?category=test
```

Each request tests a different parameter name.

### Why Use a Constant Value?

During parameter name discovery, the main variable should be the parameter name.

Using a constant value makes it easier to compare how the application responds to different parameter names.

The value `test` is only an example. An application may require a numeric value or a specific format.

---

## 6. Establishing a Baseline for Parameter Names

A web application may ignore unknown parameters.

For example:

```text
/search?unknown_parameter=test
```

The application might return exactly the same response as:

```text
/search
```

This means that an HTTP 200 response does not necessarily indicate that a parameter is recognized.

### Test an Unknown Parameter

Run:

```bash
curl -i \
  'http://127.0.0.1:8000/search?definitely_invalid_parameter=test'
```

Record:

- HTTP status code.
- Response size.
- Response body.
- Content-Type.
- Redirect behavior.

### Compare with the Normal Endpoint

```bash
curl -i http://127.0.0.1:8000/search
```

Compare the two responses.

If they are identical, the application may be ignoring unknown query parameters.

### Why This Matters

Suppose your FFUF output contains:

```text
id          [Status: 200, Size: 950]
page        [Status: 200, Size: 950]
unknown     [Status: 200, Size: 950]
```

These results do not prove that all three parameters are accepted.

You need to identify a meaningful response difference.

---

## 7. Filtering Parameter Name Results

Once you have measured the invalid-parameter response, you can filter it.

Suppose unknown parameters consistently return a response size of 950 bytes.

Run:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u 'http://127.0.0.1:8000/search?FUZZ=test' \
  -fs 950
```

### Understanding `-fs`

| Option | Description |
|---|---|
| `-fs` | Filters responses by content size. |
| `950` | Example response size to filter. |

The value `950` is illustrative. Replace it with the actual baseline measured from your target.

### Match All Status Codes

You can inspect every response status code while filtering the baseline size:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u 'http://127.0.0.1:8000/search?FUZZ=test' \
  -mc all \
  -fs 950
```

### Other Useful Filters

| Option | Purpose |
|---|---|
| `-fc` | Filter by HTTP status code. |
| `-fs` | Filter by response size. |
| `-fw` | Filter by response word count. |
| `-fl` | Filter by response line count. |
| `-fr` | Filter responses matching a regular expression. |
| `-ft` | Filter by response time. |

Do not apply filters blindly. First understand the target's normal response behavior.

---

## 8. Discovering GET Parameter Values

Once you have a possible parameter name, the next step is to investigate its values.

Suppose you have identified a possible parameter:

```text
category
```

You can test different values.

### Basic Value Fuzzing

Run:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?category=FUZZ'
```

FFUF generates requests similar to:

```text
/search?category=admin
/search?category=user
/search?category=product
/search?category=test
```

The exact values depend on your wordlist.

### Why Fuzz Values?

Value fuzzing can help investigate:

- Accepted category names.
- Pagination values.
- Search behavior.
- Sorting options.
- Resource identifiers.
- Application-specific input formats.

A parameter name may be recognized but still require a particular value format.

For example:

```text
?id=25
```

may behave differently from:

```text
?id=invalid
```

### Numeric Value Example

Create a small wordlist:

```text
wordlists/ids.txt
```

Example contents:

```text
1
2
3
10
25
100
```

Run:

```bash
ffuf \
  -w wordlists/ids.txt \
  -u 'http://127.0.0.1:8000/api/users?id=FUZZ'
```

This tests candidate numeric identifiers.

The training server may not implement dynamic identifier-based behavior for this endpoint. Treat the command as a request-construction exercise unless the application produces meaningful differences.

---

## 9. Fuzzing Multiple Parameters

FFUF supports multiple wordlists and custom keywords.

This allows you to test parameter names and values in the same request.

Create two wordlists:

```text
wordlists/parameters.txt
wordlists/query-values.txt
```

Assign custom keywords:

- `PARAM` for parameter names.
- `VALUE` for parameter values.

### Example Command

```bash
ffuf \
  -w wordlists/parameters.txt:PARAM \
  -w wordlists/query-values.txt:VALUE \
  -u 'http://127.0.0.1:8000/search?PARAM=VALUE'
```

This command uses FFUF's default multi-wordlist mode: `clusterbomb`.

### Understanding Clusterbomb Behavior

In clusterbomb mode, FFUF tests every combination of the supplied wordlists.

Suppose:

```text
PARAM:
id
page
```

And:

```text
VALUE:
1
test
```

The generated requests are:

```text
/search?id=1
/search?id=test
/search?page=1
/search?page=test
```

The total number of combinations is:

\[
2 \times 2 = 4
\]

For larger wordlists, the number of requests increases quickly.

### Important Consideration

Multiple-wordlist fuzzing can generate a large number of requests.

Start with small wordlists and understand the expected request count before expanding the test.

---

## 10. Testing Multiple Query Parameters

Real applications frequently accept more than one query parameter.

Example:

```text
/search?category=books&page=2
```

You can fuzz multiple positions using custom keywords.

Create:

- `categories.txt`
- `page-values.txt`

Then run:

```bash
ffuf \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -u 'http://127.0.0.1:8000/search?category=CATEGORY&page=PAGE'
```

FFUF generates combinations of category and page values.

This is useful when you already know the parameter names and want to test combinations of their values.

### Request Count

If the category list contains 5 entries and the page list contains 5 entries:

\[
5 \times 5 = 25
\]

candidate requests are generated in clusterbomb mode.

Keep the wordlists small during initial testing.

---

## 11. URL Encoding and Special Characters

Query parameter values may contain characters that have special meanings in URLs.

Examples include:

| Character | Encoded Form |
|---|---|
| Space | `%20` |
| `&` | `%26` |
| `=` | `%3D` |
| `#` | `%23` |
| `+` | `%2B` |

For example:

```text
search=web security
```

may be represented as:

```text
search=web%20security
```

FFUF normally handles URL encoding as part of request construction.

The `-raw` option changes URI encoding behavior. Use it only when you have a specific reason to preserve raw input.

### Example

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?q=FUZZ'
```

When testing special characters, inspect the actual request and response behavior rather than assuming that every value reaches the application unchanged.

---

## 12. Verifying Discovered Parameters with curl

FFUF identifies candidate parameter names and values.

Manual verification helps determine whether the application actually processes them.

Suppose a scan identifies:

```text
category
```

Test it manually:

```bash
curl -i \
  'http://127.0.0.1:8000/search?category=books'
```

Compare it with an invalid parameter:

```bash
curl -i \
  'http://127.0.0.1:8000/search?invalid_parameter=books'
```

You should investigate:

- Does the response body change?
- Does the application return different data?
- Does the response status change?
- Does the application display the supplied value?
- Does the parameter affect the application behavior?
- Can the behavior be reproduced?

### Important Distinction

A parameter can be accepted without producing a visible difference for every possible value.

Likewise, a response difference does not automatically indicate a security vulnerability.

Parameter discovery is an enumeration step, not a vulnerability confirmation step.

---

## 13. Saving GET Parameter Results

Save parameter name enumeration results:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u 'http://127.0.0.1:8000/search?FUZZ=test' \
  -o results/get-parameter-names.json \
  -of json
```

Save parameter value enumeration results:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?category=FUZZ' \
  -o results/get-parameter-values.json \
  -of json
```

Inspect the files.

**Linux:**

```bash
cat results/get-parameter-names.json
```

**Windows PowerShell:**

```powershell
Get-Content results/get-parameter-names.json
```

### Documenting Findings

Use a table to record your observations:

| Endpoint | Parameter | Test Value | Observation | Verification |
|---|---|---|---|---|
| `/search` | `category` | `books` | Record actual behavior | Pending |
| `/search` | `page` | `2` | Record actual behavior | Pending |
| `/api/users` | `id` | `25` | Record actual behavior | Pending |

Replace the examples with actual observations.

Do not mark a parameter as confirmed merely because it returned HTTP 200.

---

## 14. Common Mistakes

| Mistake | Why It Is a Problem | Recommended Action |
|---|---|---|
| Confusing parameter names with values | These are different fuzzing tasks. | Identify the insertion point before scanning. |
| Forgetting the `?` separator | The URL query string may be malformed. | Use `?FUZZ=value` or `?name=FUZZ`. |
| Ignoring the invalid-parameter baseline | Unknown parameters may return normal responses. | Establish a baseline before filtering. |
| Assuming HTTP 200 means a parameter is accepted | Applications may ignore unknown parameters. | Compare response behavior and content. |
| Using a very large value wordlist immediately | Generates unnecessary requests. | Start with a small, targeted list. |
| Ignoring parameter formats | Numeric and text parameters may behave differently. | Select values appropriate to the expected input. |
| Using multiple wordlists without calculating combinations | Request counts can grow rapidly. | Calculate the expected number of requests. |
| Ignoring URL encoding | Special characters can change query parsing. | Understand encoded and raw input behavior. |
| Confusing parameter discovery with vulnerability testing | A discovered parameter is not automatically vulnerable. | Verify application behavior separately. |
| Forgetting to save results | Findings become difficult to reproduce. | Save JSON output and document observations. |

---

## 15. Practical Exercises

Complete these exercises using the local training environment.

### Exercise 1 — Inspect a GET Endpoint

Run:

```bash
curl -i http://127.0.0.1:8000/search
```

Tasks:

- Record the HTTP status.
- Inspect the response headers.
- Read the response body.
- Identify whether the endpoint returns a useful response.

### Exercise 2 — Discover Parameter Names

Run:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u 'http://127.0.0.1:8000/search?FUZZ=test'
```

Tasks:

- Identify the parameter insertion point.
- Explain how FFUF generates each request.
- Record the response characteristics.

### Exercise 3 — Establish an Invalid-Parameter Baseline

Run:

```bash
curl -i \
  'http://127.0.0.1:8000/search?invalid_parameter=test'
```

Tasks:

- Record the response size.
- Compare it with the normal endpoint.
- Determine whether unknown parameters appear to be ignored.

### Exercise 4 — Filter Parameter Name Results

Assume your invalid-parameter baseline is 950 bytes.

Run:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u 'http://127.0.0.1:8000/search?FUZZ=test' \
  -fs 950
```

Tasks:

- Explain what `-fs` does.
- Replace the example size with your actual baseline.
- Compare filtered and unfiltered results.

### Exercise 5 — Discover Parameter Values

Run:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?category=FUZZ'
```

Tasks:

- Explain the difference between parameter name and value fuzzing.
- Record interesting responses.
- Identify whether any values produce meaningful differences.

### Exercise 6 — Fuzz Multiple Parameters

Run:

```bash
ffuf \
  -w wordlists/parameters.txt:PARAM \
  -w wordlists/query-values.txt:VALUE \
  -u 'http://127.0.0.1:8000/search?PARAM=VALUE'
```

Tasks:

- Explain the purpose of custom keywords.
- Identify the active multi-wordlist mode.
- Calculate the expected number of requests.
- Explain why large wordlists should be avoided initially.

### Exercise 7 — Save Your Results

Run:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u 'http://127.0.0.1:8000/search?FUZZ=test' \
  -o results/get-parameter-names.json \
  -of json
```

Tasks:

- Verify that the JSON file was created.
- Record candidate parameter names.
- Compare candidates against the baseline.
- Document manually verified behavior.

---

## 16. Knowledge Check

Answer these questions before continuing.

**Q1.** What is an HTTP GET parameter?

**Q2.** What is the difference between a parameter name and a parameter value?

**Q3.** Where should `FUZZ` be placed when discovering parameter names?

**Q4.** Where should `FUZZ` be placed when discovering parameter values?

**Q5.** Why should you establish an invalid-parameter baseline?

**Q6.** What does the `-fs` option do?

**Q7.** What are custom keywords used for?

**Q8.** What is the default FFUF mode when multiple wordlists are supplied?

**Q9.** How many requests are generated from 10 parameter names and 5 values in clusterbomb mode?

**Q10.** Why does discovering a parameter not automatically mean that a vulnerability exists?

---

## 17. Completion Checklist

- [ ] Started the local training server.
- [ ] Verified the target URL.
- [ ] Inspected the parameter wordlist.
- [ ] Understood GET query parameters.
- [ ] Distinguished parameter names from values.
- [ ] Performed parameter name discovery.
- [ ] Established an invalid-parameter baseline.
- [ ] Tested response filtering.
- [ ] Performed parameter value fuzzing.
- [ ] Used custom keywords.
- [ ] Tested multiple parameter combinations.
- [ ] Reviewed URL encoding behavior.
- [ ] Verified interesting results with curl.
- [ ] Saved JSON output.
- [ ] Documented observations.
- [ ] Completed the practical exercises.
- [ ] Completed the knowledge check.

---

## 18. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 06 | Directory Enumeration | Introduces path-based discovery. |
| Lab 07 | File Enumeration | Covers file discovery. |
| Lab 08 | Extension Enumeration | Explores extension-based discovery. |
| Lab 09 | Virtual Host Discovery | Introduces HTTP Host-header fuzzing. |
| Lab 11 | POST Parameter Discovery | Moves from URL query parameters to POST parameters. |
| Lab 14 | POST Body Fuzzing | Explores request-body fuzzing. |
| Lab 19 | Clusterbomb Operations | Explains multi-wordlist combinations. |
| Lab 22 | Advanced Matching and Filtering | Develops response analysis techniques. |

---

## 19. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF GET Parameter Fuzzing Example](https://github.com/ffuf/ffuf#parameter-fuzzing)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Matching and Filtering Documentation](https://github.com/ffuf/ffuf/wiki#matching-and-filtering)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 10 — GET Parameter Discovery<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>