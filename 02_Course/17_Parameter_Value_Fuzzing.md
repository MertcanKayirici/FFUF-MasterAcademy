# 17 - Parameter Value Fuzzing

> **FFUF Master Academy — Course 17**

## 1. Introduction

Discovering a parameter name is only one part of web application testing. Understanding how the application processes different values is equally important.

Parameter value fuzzing tests multiple candidate values against a known parameter to observe how the application responds.

For example, an application may accept a parameter named `id`, but its behavior can change depending on the supplied value.

```text
/profile?id=1
/profile?id=10
/profile?id=100
/profile?id=admin
```

Each request sends a different value to the same parameter.

FFUF automates this process by replacing the `FUZZ` keyword with entries from a wordlist.

In this lesson, we will explore GET and POST parameter value fuzzing, payload selection, response analysis, filtering, and practical workflows.

## 2. Understanding Parameter Values

A parameter consists of a name and a value.

Example:

```text
https://example.com/profile?id=10
```

| Component | Value |
| --------- | ----- |
| Endpoint | `/profile` |
| Parameter name | `id` |
| Parameter value | `10` |

The application may use the value to retrieve a specific record.

Consider another example:

```text
https://example.com/search?q=security
```

Here:

- `q` is the parameter name.
- `security` is the parameter value.

Parameter values can represent different types of information:

| Value Type | Examples |
| ---------- | -------- |
| Numeric | `1`, `10`, `100` |
| Text | `admin`, `guest`, `test` |
| Boolean | `true`, `false` |
| Identifier | UUIDs, usernames, record IDs |
| Date | `2026-01-01` |
| Special characters | `@`, `%`, `&` |

The expected format depends on the application.

## 3. What Is Parameter Value Fuzzing?

Parameter value fuzzing tests multiple possible values against a known parameter name.

Consider this endpoint:

```text
https://example.com/profile?id=FUZZ
```

FFUF replaces `FUZZ` with every entry in the selected wordlist.

Example wordlist:

```text
1
2
10
100
admin
guest
test
```

FFUF generates requests similar to:

```text
/profile?id=1
/profile?id=2
/profile?id=10
/profile?id=100
/profile?id=admin
/profile?id=guest
/profile?id=test
```

The parameter name remains unchanged while the value changes.

This makes it possible to observe how the application handles different inputs.

## 4. Basic GET Parameter Value Fuzzing

GET parameters are transmitted through the URL query string.

To fuzz a known parameter value, place `FUZZ` after the equals sign.

General structure:

```bash
ffuf -w values.txt \
-u "https://example.com/profile?id=FUZZ"
```

| Component | Description |
| --------- | ----------- |
| `-w values.txt` | Candidate value wordlist |
| `-u` | Target URL |
| `id=` | Known parameter name |
| `FUZZ` | Parameter value fuzzing location |

### 4.1 Example Wordlist

Create a file named `values.txt`:

```text
1
2
3
10
50
100
admin
guest
test
```

Run:

```bash
ffuf -w values.txt \
-u "https://example.com/profile?id=FUZZ"
```

FFUF tests each value and displays responses that satisfy its configured matchers.

### 4.2 Understanding the Results

Example output:

```text
1       [Status: 200, Size: 1200]
2       [Status: 200, Size: 1200]
10      [Status: 200, Size: 2400]
100     [Status: 404, Size: 500]
admin   [Status: 400, Size: 350]
```

Possible observations:

- Values `1` and `2` return similar responses.
- Value `10` produces a larger response.
- Value `100` returns HTTP `404`.
- Value `admin` produces an HTTP `400` response.

These differences can indicate different application behavior.

They do not automatically prove that a value is valid or that a vulnerability exists.

## 5. Establishing a Baseline Response

A baseline helps determine how the application responds to an ordinary or invalid parameter value.

Consider:

```text
https://example.com/profile?id=invalid-value
```

Send a request:

```bash
curl -i \
"https://example.com/profile?id=invalid-value"
```

Record the response characteristics.

| Characteristic | Example |
| -------------- | ------- |
| Status code | `404` |
| Response size | `500` |
| Word count | `60` |
| Line count | `15` |
| Response content | Profile not found |

These values are illustrative.

The baseline provides a reference for comparing the responses generated during fuzzing.

### 5.1 Why Baselines Matter

An application may return the same response for many invalid values.

For example:

```text
?id=invalid1
?id=invalid2
?id=invalid3
```

If all three requests return the same response, they may represent the application's normal invalid-input behavior.

A different response may deserve further investigation.

However, some applications generate dynamic content, so response size alone may not be reliable.

## 6. Filtering Parameter Value Results

FFUF provides matchers and filters to identify interesting responses.

### 6.1 Filtering by Status Code

The `-fc` option filters responses with specified HTTP status codes.

Example:

```bash
ffuf -w values.txt \
-u "https://example.com/profile?id=FUZZ" \
-fc 404
```

This excludes responses returning HTTP `404`.

### 6.2 Matching Specific Status Codes

The `-mc` option matches selected status codes.

Example:

```bash
ffuf -w values.txt \
-u "https://example.com/profile?id=FUZZ" \
-mc 200,301,302,403
```

This displays responses matching the selected codes.

Remember that a valid value may return a status other than `200`.

### 6.3 Filtering by Response Size

The `-fs` option filters responses with a specified size.

Example:

```bash
ffuf -w values.txt \
-u "https://example.com/profile?id=FUZZ" \
-fs 500
```

This excludes responses whose size is exactly `500` bytes.

Use the measured baseline size rather than assuming every application behaves the same way.

### 6.4 Matching by Response Content

The `-mr` option matches response content using a regular expression.

Example:

```bash
ffuf -w values.txt \
-u "https://example.com/profile?id=FUZZ" \
-mr "Profile"
```

This displays responses containing text matching the expression.

The `-fr` option performs the opposite operation by filtering responses matching the expression.

### 6.5 Matcher and Filter Reference

| Option | Function |
| ------ | -------- |
| `-mc` | Match HTTP status codes |
| `-fc` | Filter HTTP status codes |
| `-ms` | Match response size |
| `-fs` | Filter response size |
| `-mw` | Match response word count |
| `-fw` | Filter response word count |
| `-ml` | Match response line count |
| `-fl` | Filter response line count |
| `-mr` | Match response content using a regular expression |
| `-fr` | Filter response content using a regular expression |
| `-mt` | Match response time |
| `-ft` | Filter response time |

Multiple matchers and filters can be combined. Their combination behavior is controlled by `-mmode` and `-fmode`.

## 7. Fuzzing POST Parameter Values

Applications frequently receive parameter values through POST request bodies.

Consider a login request:

```http
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded

username=admin&password=secret
```

The `password` parameter contains the value being submitted.

To fuzz that value, place `FUZZ` inside the request body.

### 7.1 Basic POST Value Fuzzing

General command:

```bash
ffuf -w values.txt \
-u https://example.com/login \
-X POST \
-d "username=admin&password=FUZZ" \
-H "Content-Type: application/x-www-form-urlencoded"
```

| Component | Description |
| --------- | ----------- |
| `-w values.txt` | Candidate value wordlist |
| `-X POST` | Uses the POST method |
| `-d` | Supplies request body data |
| `username=admin` | Keeps the username fixed |
| `password=FUZZ` | Fuzzes the password value |
| `-H` | Defines the request Content-Type |

Only the password value changes between requests.

### 7.2 Why Keep Other Parameters Fixed?

When fuzzing a single parameter, other request values should normally remain unchanged.

This makes it easier to identify which input caused a response difference.

For example:

```text
username=admin&password=value1
username=admin&password=value2
username=admin&password=value3
```

The username remains constant while the password changes.

This is a controlled testing approach.

## 8. Fuzzing Multiple Values in a URL

An endpoint may contain several known parameters.

Example:

```text
https://example.com/search?category=books&page=FUZZ
```

Here, `category` remains fixed while `page` is fuzzed.

FFUF generates requests such as:

```text
/search?category=books&page=1
/search?category=books&page=2
/search?category=books&page=10
```

Example command:

```bash
ffuf -w page-values.txt \
-u "https://example.com/search?category=books&page=FUZZ"
```

This approach is useful when an endpoint requires existing parameters to function correctly.

## 9. Choosing Parameter Value Wordlists

The correct wordlist depends on the expected parameter type and the application behavior.

### 9.1 Numeric Values

Suitable for:

- Record IDs.
- Pagination.
- Quantity fields.
- Numeric filters.

Example:

```text
0
1
2
5
10
20
50
100
```

### 9.2 Text Values

Suitable for:

- Search terms.
- Usernames.
- Categories.
- Application states.

Example:

```text
admin
guest
user
test
active
inactive
```

### 9.3 Boolean Values

Some applications accept Boolean-like values.

Example:

```text
true
false
1
0
yes
no
```

The application may accept only a subset of these representations.

### 9.4 Identifier Values

Some applications use UUIDs or other structured identifiers.

Example:

```text
00000000-0000-0000-0000-000000000001
00000000-0000-0000-0000-000000000002
```

A suitable wordlist should reflect the identifier format expected by the application.

### 9.5 Custom Wordlists

A custom wordlist is often more useful than a large generic list.

For example, if the parameter controls pagination, testing thousands of unrelated text values is unlikely to provide useful information.

Select candidate values based on the parameter's purpose and observed application behavior.

## 10. Understanding Response Differences

The primary goal of parameter value fuzzing is to identify meaningful differences in application responses.

Consider this example:

```text
id=1       [Status: 200, Size: 1200]
id=2       [Status: 200, Size: 1200]
id=10      [Status: 200, Size: 2400]
id=100     [Status: 404, Size: 500]
id=admin   [Status: 400, Size: 350]
```

The results suggest that the application handles different values differently.

### 10.1 Important Response Characteristics

| Characteristic | What to Examine |
| -------------- | --------------- |
| Status code | Does the HTTP status change? |
| Response size | Does the response body change? |
| Response content | Does the application return different data? |
| Error messages | Does validation behavior change? |
| Redirect location | Does the application redirect somewhere else? |
| Response time | Does processing time vary significantly? |
| Headers | Are there meaningful header differences? |

### 10.2 Response Time Considerations

Response time can provide additional information, but it is affected by many factors:

- Network latency.
- Server load.
- Application processing.
- Database performance.
- Rate limiting.
- Temporary connection problems.

A single slow response is not sufficient evidence of special application behavior.

Repeat observations in a controlled environment before drawing conclusions.

## 11. Parameter Values and Input Validation

Applications often validate parameter values before processing them.

For example, a pagination parameter may accept only positive integers.

```text
?page=1
?page=2
?page=10
?page=-1
?page=abc
```

Possible application behavior:

| Input | Possible Behavior |
| ----- | ----------------- |
| `1` | Accepted |
| `2` | Accepted |
| `10` | Accepted |
| `-1` | Rejected or normalized |
| `abc` | Validation error |

The actual behavior depends on the application's implementation.

Testing different values can help identify:

- Accepted input formats.
- Validation rules.
- Default values.
- Error handling.
- Application state changes.

Do not assume that a response difference indicates a security issue. It may simply reflect normal input validation.

## 12. Parameter Value Fuzzing with JSON

Modern APIs frequently receive parameter values in JSON request bodies.

Example:

```json
{
  "username": "admin",
  "role": "user"
}
```

To fuzz the `role` value:

```bash
ffuf -w roles.txt \
-u https://example.com/api/users \
-X POST \
-H "Content-Type: application/json" \
-d '{"username":"admin","role":"FUZZ"}'
```

Example wordlist:

```text
user
admin
editor
viewer
guest
```

FFUF generates different JSON values while keeping the other fields unchanged.

The JSON structure must remain valid for the application to process the request correctly.

### 12.1 JSON Value Considerations

JSON supports several value types:

| Type | Example |
| ---- | ------- |
| String | `"admin"` |
| Number | `10` |
| Boolean | `true` |
| Null | `null` |
| Array | `["read","write"]` |
| Object | `{"enabled":true}` |

A wordlist containing strings may not be appropriate for a parameter that expects a number, Boolean, array, or object.

Choose test values that match the expected data type.

## 13. Multiple Wordlists and Parameter Values

FFUF supports multiple wordlists and multiple fuzzing keywords.

This is useful when testing more than one parameter value in a single workflow.

Example URL:

```text
https://example.com/search?category=CATEGORY&page=PAGE
```

Command:

```bash
ffuf -w categories.txt:CATEGORY \
-w pages.txt:PAGE \
-u "https://example.com/search?category=CATEGORY&page=PAGE"
```

Here:

- `CATEGORY` is replaced using `categories.txt`.
- `PAGE` is replaced using `pages.txt`.

FFUF supports different multi-wordlist modes.

| Mode | Behavior |
| ---- | -------- |
| `clusterbomb` | Tests combinations of entries from the wordlists |
| `pitchfork` | Uses corresponding entries from each wordlist |
| `sniper` | Tests one keyword at a time while keeping other positions at their configured values |

The default mode is `clusterbomb`.

### 13.1 Clusterbomb Example

```bash
ffuf -w categories.txt:CATEGORY \
-w pages.txt:PAGE \
-u "https://example.com/search?category=CATEGORY&page=PAGE" \
-mode clusterbomb
```

If the first wordlist contains 3 entries and the second contains 4 entries, clusterbomb tests:

\[
3 \times 4 = 12
\]

combinations.

### 13.2 Pitchfork Example

```bash
ffuf -w categories.txt:CATEGORY \
-w pages.txt:PAGE \
-u "https://example.com/search?category=CATEGORY&page=PAGE" \
-mode pitchfork
```

Pitchfork pairs entries by their positions.

For example:

```text
CATEGORY=books  PAGE=1
CATEGORY=music  PAGE=2
CATEGORY=games  PAGE=3
```

The number of executions is limited by the shortest wordlist.

## 14. Common Mistakes

| Mistake | Why It Is a Problem | Solution |
| ------- | ------------------ | -------- |
| Fuzzing the parameter name instead of its value | Tests a different discovery objective | Place `FUZZ` after `=` |
| Using unrelated values | Produces low-quality results | Choose values based on the parameter type |
| Ignoring the baseline | Makes false positives harder to identify | Establish a reference response |
| Changing multiple inputs unintentionally | Makes response differences difficult to interpret | Keep unrelated parameters fixed |
| Using the wrong HTTP method | The application may not process the request as expected | Reproduce the correct request |
| Sending invalid JSON | The server may reject the entire body | Preserve valid JSON syntax |
| Filtering only HTTP `200` | May hide meaningful responses with other status codes | Analyze multiple response characteristics |
| Ignoring dynamic responses | Creates misleading size differences | Compare content and repeat tests |
| Using excessively large wordlists | Increases unnecessary traffic and execution time | Start with focused wordlists |
| Assuming a different response means a vulnerability | Normal application behavior can produce differences | Verify the behavior before drawing conclusions |

## 15. Practical Parameter Value Fuzzing Workflow

The following workflow combines the techniques covered in this lesson.

### Step 1 — Identify a Known Parameter

Choose an endpoint and parameter that you are authorized to test.

Example:

```text
https://example.com/profile?id=1
```

### Step 2 — Understand the Expected Value Type

Determine whether the parameter expects:

- A number.
- A string.
- A Boolean.
- An identifier.
- Another structured value.

### Step 3 — Establish a Baseline

Send a request with an ordinary or invalid value.

```bash
curl -i \
"https://example.com/profile?id=invalid-value"
```

Record the response.

### Step 4 — Create a Focused Wordlist

For a numeric identifier:

```text
1
2
3
5
10
20
50
100
```

### Step 5 — Run FFUF

```bash
ffuf -w ids.txt \
-u "https://example.com/profile?id=FUZZ"
```

### Step 6 — Analyze the Results

Compare:

- HTTP status.
- Response size.
- Response content.
- Redirect behavior.
- Error messages.

### Step 7 — Reduce Noise

If invalid values consistently return a response size of `500` bytes:

```bash
ffuf -w ids.txt \
-u "https://example.com/profile?id=FUZZ" \
-fs 500
```

Replace the example size with the actual baseline.

### Step 8 — Verify Interesting Values

Send individual requests using candidate values.

Compare the responses with the baseline and investigate any meaningful differences.

### Step 9 — Document Findings

Record:

- Endpoint.
- Parameter name.
- Tested value.
- HTTP method.
- Response status.
- Response size.
- Observed behavior.
- Verification result.

## 16. Practical Exercise

Complete the following exercises using a local application or an explicitly authorized training environment.

**Exercise 1 — Understanding Parameter Values**

Given this URL:

```text
https://example.com/profile?id=25
```

Identify:

- Endpoint.
- Parameter name.
- Parameter value.

Explain what would change if the value became `50`.

**Exercise 2 — Basic GET Value Fuzzing**

Create a file named `ids.txt`:

```text
1
2
5
10
20
50
100
```

Construct an FFUF command that fuzzes the `id` parameter.

**Exercise 3 — POST Value Fuzzing**

Given this request body:

```text
username=admin&password=secret
```

Construct an FFUF command that keeps `username` fixed and fuzzes the password value.

**Exercise 4 — Baseline Filtering**

Assume invalid parameter values consistently return a response size of `500` bytes.

Modify your command to filter responses of this size using `-fs`.

**Exercise 5 — JSON Value Fuzzing**

Given this JSON request:

```json
{
  "username": "admin",
  "role": "user"
}
```

Construct an FFUF command that tests different values for `role`.

**Exercise 6 — Multiple Wordlists**

Given:

```text
categories.txt
pages.txt
```

Construct a command that fuzzes both `CATEGORY` and `PAGE` using clusterbomb mode.

**Exercise 7 — Response Analysis**

Assume the following results:

```text
id=1       [Status: 200, Size: 1200]
id=2       [Status: 200, Size: 1200]
id=10      [Status: 200, Size: 2400]
id=100     [Status: 404, Size: 500]
```

Explain:

1. Which response differs from the others?
2. What additional checks would you perform?
3. Why is response size alone insufficient to confirm a meaningful finding?

## 17. Key Takeaways

- Parameter value fuzzing tests different values for a known parameter name.
- The `FUZZ` keyword should be placed where the parameter value belongs.
- GET parameter values are commonly fuzzed through the URL.
- POST parameter values can be fuzzed through the request body.
- JSON parameter values can also be tested using FFUF.
- Wordlists should match the expected parameter data type.
- Baseline responses help identify normal application behavior.
- Matchers and filters reduce response noise.
- Multiple wordlists can test combinations of parameter values.
- Response differences must be investigated rather than automatically classified as valid findings.
- Reproducing and verifying interesting results is an essential part of parameter value fuzzing.

## 18. Next Lesson

**Lesson 18 — Multiple Wordlists and Keywords**

In the next lesson, we will examine FFUF's multiple-wordlist functionality in greater detail, including keyword mapping, combination strategies, and how to coordinate several fuzzing inputs within a single request.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Usage Examples](https://github.com/ffuf/ffuf#usage)
- [FFUF Matching and Filtering Documentation](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [SecLists — Web Content Discovery Wordlists](https://github.com/danielmiessler/SecLists)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>