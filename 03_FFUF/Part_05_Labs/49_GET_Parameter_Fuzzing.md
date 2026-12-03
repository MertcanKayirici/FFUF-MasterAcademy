# 49 - GET Parameter Fuzzing

> **FFUF Master Academy — Part 05: Practical Labs**

## 1. Introduction

Web applications frequently use URL query parameters to receive input from users.

For example:

```text
https://example.com/products?id=10
```

In this URL:

- `products` is the requested path.
- `id` is the query parameter.
- `10` is the parameter value.

GET parameter fuzzing uses FFUF to test different parameter names or values and observe how the application responds.

In this lesson, you will learn how to:

- Understand URL query parameters.
- Identify the difference between parameter names and values.
- Fuzz GET parameter values.
- Discover potential parameter names.
- Use named wordlists.
- Compare HTTP responses.
- Recognize false positives.
- Validate interesting results.

All exercises use the local academy environment:

```text
http://127.0.0.1:8000
```

Only test systems you own or have explicit authorization to assess.

## 2. Understanding URL Query Parameters

A URL can contain one or more query parameters.

Example:

```text
http://127.0.0.1:8000/search?q=admin&page=1
```

The query string begins with `?`.

Multiple parameters are separated by `&`.

| Component | Value |
|---|---|
| Path | `/search` |
| Parameter 1 | `q` |
| Value 1 | `admin` |
| Parameter 2 | `page` |
| Value 2 | `1` |

Another example:

```text
http://127.0.0.1:8000/products?id=25
```

Here, `id` is the parameter name and `25` is its value.

This distinction is important because parameter discovery and parameter value fuzzing are different testing activities.

## 3. Understanding the Two Fuzzing Approaches

There are two main approaches to GET parameter fuzzing.

### 3.1 Parameter Value Fuzzing

You already know the parameter name and want to test different values.

Example:

```text
/search?q=FUZZ
```

FFUF replaces `FUZZ` with each candidate value.

### 3.2 Parameter Name Discovery

You want to identify potential parameter names.

Example:

```text
/search?FUZZ=test
```

FFUF replaces `FUZZ` with candidate parameter names.

Conceptually:

```text
/search?page=test
/search?id=test
/search?debug=test
/search?category=test
```

A response difference may indicate that the application handles a parameter differently.

However, a difference does not automatically prove that the parameter is valid or meaningful.

## 4. Preparing the Lab

Start the academy server:

```bash
python targets/lab_server.py
```

Verify that it responds:

```bash
curl -i http://127.0.0.1:8000/search
```

Now test a query parameter:

```bash
curl -i "http://127.0.0.1:8000/search?q=admin"
```

Try another value:

```bash
curl -i "http://127.0.0.1:8000/search?q=guest"
```

Compare the responses.

**Important lab limitation:** The current academy server's `/search` route returns HTTP 200 regardless of the query key or value. It does not implement meaningful search-parameter validation.

This means that identical responses are expected in these exercises. The lab focuses on FFUF command construction and response analysis rather than discovering real application parameters.

## 5. Creating a Parameter Value Wordlist

Create:

```text
wordlists/get-values.txt
```

Example contents:

```text
admin
guest
user
test
1
10
25
100
```

This wordlist contains candidate values that can be inserted into a known parameter.

For more focused testing, separate values by their expected data type.

For example:

```text
wordlists/numeric-values.txt
```

```text
1
2
5
10
25
50
100
```

A focused wordlist makes results easier to interpret.

## 6. Fuzzing GET Parameter Values

Suppose you want to test the `q` parameter.

The request structure is:

```text
http://127.0.0.1:8000/search?q=FUZZ
```

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/get-values.txt
```

FFUF replaces `FUZZ` with each wordlist entry.

Example generated requests:

```text
/search?q=admin
/search?q=guest
/search?q=user
/search?q=test
```

Observe:

- HTTP status codes.
- Response sizes.
- Word counts.
- Line counts.
- Response body differences.

Because the academy server does not process these query values meaningfully, do not interpret a `200` response as proof that a value was accepted.

## 7. Fuzzing Numeric Parameters

Applications often use numeric parameters for identifiers, pagination, or limits.

Example:

```text
/products?id=10
```

Create:

```text
wordlists/product-ids.txt
```

Contents:

```text
1
2
5
10
25
50
100
```

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?id=FUZZ" \
  -w wordlists/product-ids.txt
```

This tests different numeric values in the `id` parameter.

Remember that URL query parameters are transmitted as text. The application decides whether a value is interpreted as an integer, string, or another type.

## 8. Discovering Parameter Names

Now consider a different objective.

You know the endpoint:

```text
http://127.0.0.1:8000/search
```

But you do not know which parameter names it recognizes.

Create:

```text
wordlists/parameters.txt
```

Example contents:

```text
id
page
search
query
category
sort
limit
debug
q
filter
```

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?FUZZ=test" \
  -w wordlists/parameters.txt
```

FFUF inserts each candidate into the parameter-name position.

Conceptual requests:

```text
/search?id=test
/search?page=test
/search?query=test
/search?category=test
```

Compare the responses against a baseline request.

A meaningful difference may suggest that the application recognizes or processes a candidate parameter.

However, the academy server returns the same basic response regardless of these query keys.

## 9. Fuzzing Multiple GET Parameters

An application may accept several query parameters.

Example:

```text
/search?query=admin&page=1
```

You can fuzz one value while keeping the other constant:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?query=FUZZ&page=1" \
  -w wordlists/get-values.txt
```

You can also fuzz two values using named wordlists.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?query=QUERY&page=PAGE" \
  -w wordlists/get-values.txt:QUERY \
  -w wordlists/numeric-values.txt:PAGE \
  -mode clusterbomb
```

Clusterbomb tests every possible combination.

If the first wordlist has 8 entries and the second has 7:

\[
N = 8 \times 7 = 56
\]

The scan generates 56 combinations.

For controlled one-to-one pairing, use Pitchfork:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?query=QUERY&page=PAGE" \
  -w wordlists/get-values.txt:QUERY \
  -w wordlists/numeric-values.txt:PAGE \
  -mode pitchfork
```

Pitchfork pairs values by position. The total number of requests is determined by the longest wordlist.

## 10. Establishing a Baseline

A baseline is essential when testing parameters.

Start with:

```bash
curl -i "http://127.0.0.1:8000/search"
```

Then compare:

```bash
curl -i "http://127.0.0.1:8000/search?unknown=test"
```

And:

```bash
curl -i "http://127.0.0.1:8000/search?q=admin"
```

Record:

- Status code.
- Response size.
- Response body.
- Redirect behavior.
- Content-Type.

If all responses are identical, the endpoint may not be processing the tested parameters.

Do not treat the presence of a query string or a successful HTTP response as proof of parameter functionality.

## 11. Using Matchers and Filters

FFUF provides several options to control which responses are displayed.

### Matchers

| Option | Purpose |
|---|---|
| `-mc` | Match HTTP status codes |
| `-ms` | Match response size |
| `-mw` | Match word count |
| `-ml` | Match line count |
| `-mr` | Match response regular expression |
| `-mt` | Match response time |

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/get-values.txt \
  -mc 200
```

### Filters

| Option | Purpose |
|---|---|
| `-fc` | Filter HTTP status codes |
| `-fs` | Filter response size |
| `-fw` | Filter word count |
| `-fl` | Filter line count |
| `-fr` | Filter response regular expression |
| `-ft` | Filter response time |

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/get-values.txt \
  -fs 2450
```

Replace `2450` with the actual baseline response size.

Filtering should be based on observed behavior rather than arbitrary assumptions.

## 12. Understanding URL Encoding

Some query parameter values contain special characters.

Examples include:

```text
hello world
user@example.com
name=value
```

These characters may need URL encoding to be transmitted correctly.

Common examples:

| Character | URL-encoded form |
|---|---|
| Space | `%20` |
| `@` | `%40` |
| `=` | `%3D` |
| `&` | `%26` |
| `/` | `%2F` |

FFUF supports encoding through its encoder functionality.

For example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/get-values.txt \
  -enc "FUZZ:urlencode"
```

Encoding behavior should be considered when an application expects URL-encoded values.

Do not assume every input requires encoding. Use the format expected by the endpoint.

## 13. Saving Results

Save the scan output:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/get-values.txt \
  -o results/get-parameter-fuzzing.json \
  -of json
```

Inspect the output:

```bash
python -m json.tool results/get-parameter-fuzzing.json
```

Record:

- Target endpoint.
- Parameter name.
- Parameter values.
- Wordlist used.
- Number of requests.
- Status codes.
- Response differences.
- Manual validation results.

## 14. Practical Lab Exercises

### Exercise 1 — Inspect Query Parameters

Send:

```bash
curl -i "http://127.0.0.1:8000/search?q=admin&page=1"
```

Identify the path, parameter names, and values.

### Exercise 2 — Fuzz a Known Parameter

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/get-values.txt
```

Record the response codes and sizes.

### Exercise 3 — Fuzz Numeric Values

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?id=FUZZ" \
  -w wordlists/numeric-values.txt
```

Explain why a numeric-looking query value is still transmitted as part of a URL string.

### Exercise 4 — Discover Parameter Names

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?FUZZ=test" \
  -w wordlists/parameters.txt
```

Identify the position being fuzzed.

### Exercise 5 — Compare Against a Baseline

Compare:

```text
/search
/search?unknown=test
/search?q=admin
```

Explain whether the responses demonstrate parameter-specific behavior.

### Exercise 6 — Fuzz Multiple Parameters

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?query=QUERY&page=PAGE" \
  -w wordlists/get-values.txt:QUERY \
  -w wordlists/numeric-values.txt:PAGE \
  -mode clusterbomb
```

Calculate the expected request count.

### Exercise 7 — Test Pitchfork

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?query=QUERY&page=PAGE" \
  -w wordlists/get-values.txt:QUERY \
  -w wordlists/numeric-values.txt:PAGE \
  -mode pitchfork
```

Explain how the pairing differs from Clusterbomb.

### Exercise 8 — Export the Results

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/get-values.txt \
  -o results/get-parameter-exercise.json \
  -of json
```

Inspect the generated JSON file.

## 15. Lab Report

Create:

```text
reports/get-parameter-fuzzing.md
```

Use this template:

```markdown
# GET Parameter Fuzzing Report

## 1. Environment
- Target:
- FFUF version:
- Operating system:

## 2. Endpoint
- URL:
- HTTP method:
- Query parameters:

## 3. Fuzzing Objective
- Parameter name discovery or value fuzzing:
- Target parameter:
- Expected input type:

## 4. Wordlists
- Wordlist:
- Number of entries:
- Input examples:

## 5. Scan Configuration
- FFUF command:
- Input mode:
- Matchers:
- Filters:

## 6. Baseline
- Status code:
- Response size:
- Response body:

## 7. Results
- Total requests:
- Displayed responses:
- Status codes:
- Response differences:

## 8. Manual Validation
- Requests tested:
- Observed behavior:
- Confirmed parameter behavior:

## 9. Limitations
- Did the lab process query parameters?
- Were meaningful differences observed?
- What additional testing would be necessary?

## 10. Conclusion
- What did the scan demonstrate?
- Which observations require further validation?
```

## 16. Common Mistakes

### Mistake 1 — Confusing Parameter Names and Values

These are different fuzzing positions:

```text
/search?FUZZ=test
```

```text
/search?q=FUZZ
```

The first tests parameter names. The second tests parameter values.

### Mistake 2 — Ignoring the Baseline

Without a baseline, normal application responses can be mistaken for discoveries.

### Mistake 3 — Using an Unfocused Wordlist

Large, unrelated wordlists can generate unnecessary requests and make results harder to analyze.

### Mistake 4 — Ignoring Multiple Parameters

An application may behave differently depending on combinations of query parameters.

### Mistake 5 — Filtering Too Aggressively

A filter may remove responses that contain useful differences.

### Mistake 6 — Assuming HTTP 200 Means a Valid Parameter

A server can return HTTP 200 for unknown parameters.

### Mistake 7 — Forgetting URL Encoding

Special characters may change the meaning of a query string if they are not encoded correctly.

### Mistake 8 — Treating the Academy Server as a Full Search Application

The current `/search` route does not validate or process query keys and values.

Use it to practice FFUF syntax and response comparison, not to claim actual parameter discoveries.

## 17. Knowledge Check

1. What is a URL query parameter?
2. What separates the query string from the URL path?
3. What separates multiple query parameters?
4. What is the difference between parameter name fuzzing and parameter value fuzzing?
5. How do you fuzz a known GET parameter value?
6. How do you test potential parameter names?
7. What is a baseline response?
8. Why are named wordlists useful?
9. How does Clusterbomb handle multiple parameters?
10. How does Pitchfork handle multiple parameters?
11. Why is URL encoding important?
12. Does HTTP 200 prove that a parameter is valid?
13. Why should results be manually validated?

## 18. Key Takeaways

- GET parameters are part of a URL query string.
- Parameter names and values are separate fuzzing targets.
- `FUZZ` can be placed in either position.
- Named wordlists support multiple parameter inputs.
- Clusterbomb tests all combinations.
- Pitchfork pairs values by position.
- Baseline comparisons help identify meaningful response differences.
- Matchers and filters help organize results.
- URL encoding matters when testing special characters.
- A response difference requires investigation and manual validation.
- The academy `/search` route does not implement meaningful query processing.

## 19. Next Lesson

**50 - POST Parameter Fuzzing**

In the next lesson, you will explore POST parameter fuzzing.

You will learn how to:

- Understand POST request bodies.
- Fuzz form-encoded parameters.
- Test multiple POST parameters.
- Use named wordlists.
- Compare POST responses.
- Distinguish form-encoded data from JSON request bodies.

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>