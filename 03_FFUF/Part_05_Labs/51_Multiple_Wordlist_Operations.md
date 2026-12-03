# 51 - Multiple Wordlist Operations

> **FFUF Master Academy — Part 05: Practical Labs**

## 1. Introduction

FFUF supports multiple wordlists in a single fuzzing operation.

This allows you to test several input positions within one HTTP request instead of performing separate scans for every field.

For example, consider this request:

```text
http://127.0.0.1:8000/search?query=QUERY&page=PAGE
```

Two different wordlists can supply values for `QUERY` and `PAGE`.

FFUF provides different input modes to control how these wordlists are combined.

In this lesson, you will learn how to:

- Assign custom keywords to wordlists.
- Use multiple wordlists in one request.
- Understand Clusterbomb mode.
- Understand Pitchfork mode.
- Calculate expected request counts.
- Control combinations of input values.
- Analyze multi-wordlist results.
- Avoid unnecessary requests.

All exercises use the local academy environment. Only perform fuzzing against systems you own or have explicit authorization to test.

## 2. Understanding Multiple Wordlists

A basic FFUF scan uses one wordlist:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/get-values.txt
```

Here, FFUF replaces `FUZZ` with each entry.

Multiple wordlists allow multiple positions to be replaced independently.

Example request:

```text
http://127.0.0.1:8000/search?query=QUERY&page=PAGE
```

The request contains two custom keywords:

- `QUERY`
- `PAGE`

Each keyword is associated with a separate wordlist.

## 3. Assigning Custom Keywords

FFUF supports named wordlists using this syntax:

```text
-w wordlist.txt:KEYWORD
```

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?query=QUERY&page=PAGE" \
  -w wordlists/get-values.txt:QUERY \
  -w wordlists/numeric-values.txt:PAGE
```

The first wordlist supplies values for `QUERY`.

The second wordlist supplies values for `PAGE`.

Custom keywords make multi-input requests easier to understand and maintain.

**Important:** The same custom keyword must be used consistently in the wordlist definition and request.

## 4. Preparing the Wordlists

Create the following files if they do not already exist.

### Wordlist 1 — Query Values

File:

```text
wordlists/query-values.txt
```

Contents:

```text
admin
guest
user
test
operator
```

### Wordlist 2 — Numeric Values

File:

```text
wordlists/page-values.txt
```

Contents:

```text
1
2
3
5
10
```

### Wordlist 3 — Categories

File:

```text
wordlists/categories.txt
```

Contents:

```text
books
electronics
software
hardware
services
```

These wordlists provide three independent input sources.

## 5. Understanding Clusterbomb Mode

Clusterbomb generates every possible combination of entries from the active wordlists.

Suppose you have:

```text
Wordlist A:
admin
guest
```

And:

```text
Wordlist B:
1
2
```

Clusterbomb generates:

| Request | Wordlist A | Wordlist B |
|---:|---|---|
| 1 | admin | 1 |
| 2 | admin | 2 |
| 3 | guest | 1 |
| 4 | guest | 2 |

The request count is calculated by multiplying the sizes of the wordlists.

\[
N = W_1 \times W_2
\]

For three wordlists:

\[
N = W_1 \times W_2 \times W_3
\]

### Running Clusterbomb

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?query=QUERY&page=PAGE" \
  -w wordlists/query-values.txt:QUERY \
  -w wordlists/page-values.txt:PAGE \
  -mode clusterbomb
```

The first wordlist contains 5 entries.

The second wordlist contains 5 entries.

Therefore:

\[
N = 5 \times 5 = 25
\]

FFUF generates 25 combinations.

Clusterbomb is useful when you need to test every possible combination of input values.

## 6. Understanding Pitchfork Mode

Pitchfork pairs entries from multiple wordlists by their position.

Example:

```text
Wordlist A:
admin
guest
user
```

```text
Wordlist B:
1
2
3
```

Pitchfork generates:

| Position | Wordlist A | Wordlist B |
|---:|---|---|
| 1 | admin | 1 |
| 2 | guest | 2 |
| 3 | user | 3 |

The request count is determined by the longest wordlist.

\[
N = \max(W_1, W_2, \ldots, W_n)
\]

If one wordlist contains fewer entries, FFUF cycles through its entries.

### Running Pitchfork

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?query=QUERY&page=PAGE" \
  -w wordlists/query-values.txt:QUERY \
  -w wordlists/page-values.txt:PAGE \
  -mode pitchfork
```

Pitchfork is useful when values are intended to correspond by position.

## 7. Comparing Clusterbomb and Pitchfork

| Feature | Clusterbomb | Pitchfork |
|---|---|---|
| Combination method | Every possible combination | Position-based pairing |
| Request count | Product of list sizes | Longest list size |
| Input relationship | Independent combinations | Corresponding entries |
| Typical use | Exploring combinations | Testing paired datasets |

Example with two wordlists containing five entries each:

| Mode | Request count |
|---|---:|
| Clusterbomb | 25 |
| Pitchfork | 5 |

Choosing the wrong mode can dramatically change the number of requests.

## 8. Using Three Wordlists

You can use more than two wordlists in one operation.

Example request:

```text
http://127.0.0.1:8000/search?query=QUERY&page=PAGE&category=CATEGORY
```

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?query=QUERY&page=PAGE&category=CATEGORY" \
  -w wordlists/query-values.txt:QUERY \
  -w wordlists/page-values.txt:PAGE \
  -w wordlists/categories.txt:CATEGORY \
  -mode clusterbomb
```

Each wordlist supplies values for its corresponding keyword.

With five entries in each wordlist:

\[
N = 5 \times 5 \times 5 = 125
\]

The scan generates 125 combinations.

For Pitchfork:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?query=QUERY&page=PAGE&category=CATEGORY" \
  -w wordlists/query-values.txt:QUERY \
  -w wordlists/page-values.txt:PAGE \
  -w wordlists/categories.txt:CATEGORY \
  -mode pitchfork
```

With five entries in each wordlist, Pitchfork generates five requests.

## 9. Understanding Default Input Mode

When multiple wordlists are supplied, FFUF uses Clusterbomb mode by default.

Therefore, this command:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?query=QUERY&page=PAGE" \
  -w wordlists/query-values.txt:QUERY \
  -w wordlists/page-values.txt:PAGE
```

uses Clusterbomb behavior unless another mode is selected.

Even so, explicitly specifying the mode is recommended in training scripts and documentation because it makes the intended behavior clear.

## 10. Using Multiple Wordlists in POST Requests

Multiple wordlists are not limited to URL query parameters.

You can also use them inside POST request bodies.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/post-usernames.txt:USER \
  -w wordlists/post-passwords.txt:PASSWORD \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=USER&password=PASSWORD" \
  -mode clusterbomb
```

This example tests combinations of two form fields.

The same input modes apply:

- Clusterbomb generates every combination.
- Pitchfork pairs values by position.

The academy `/login` route does not validate credentials, so these exercises demonstrate request construction rather than authentication testing.

## 11. Multiple Wordlists and Request Planning

Before running a multi-wordlist scan, calculate its expected request count.

Consider:

| Wordlist | Entries |
|---|---:|
| Query values | 20 |
| Page values | 10 |
| Categories | 8 |

Clusterbomb:

\[
N = 20 \times 10 \times 8 = 1600
\]

Pitchfork:

\[
N = \max(20,10,8) = 20
\]

The difference is substantial.

Planning the request count helps prevent unnecessary traffic and makes authorized testing easier to manage.

## 12. Understanding Response Analysis

Multiple wordlists can produce many requests, but more requests do not automatically produce more useful findings.

When reviewing results, examine:

- HTTP status codes.
- Response sizes.
- Word counts.
- Line counts.
- Response body differences.
- Redirect behavior.
- Response timing.

Use a baseline request before interpreting the results.

The academy `/search` endpoint does not process query parameters meaningfully. Identical responses are expected.

Do not interpret every displayed result as a valid parameter combination.

## 13. Using Matchers and Filters

You can combine multiple wordlists with FFUF's response selection options.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?query=QUERY&page=PAGE" \
  -w wordlists/query-values.txt:QUERY \
  -w wordlists/page-values.txt:PAGE \
  -mode clusterbomb \
  -mc 200
```

This selects HTTP 200 responses.

You can also exclude a known response size:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?query=QUERY&page=PAGE" \
  -w wordlists/query-values.txt:QUERY \
  -w wordlists/page-values.txt:PAGE \
  -mode clusterbomb \
  -fs 2450
```

Replace `2450` with the actual baseline response size.

Remember:

- Matchers select responses.
- Filters exclude responses.
- Neither proves that an application accepted the tested input.

## 14. Saving Results

Save a multi-wordlist scan:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?query=QUERY&page=PAGE" \
  -w wordlists/query-values.txt:QUERY \
  -w wordlists/page-values.txt:PAGE \
  -mode clusterbomb \
  -o results/multiple-wordlists.json \
  -of json
```

Inspect the output:

```bash
python -m json.tool results/multiple-wordlists.json
```

Document:

- Wordlist names.
- Number of entries per wordlist.
- Custom keywords.
- Selected input mode.
- Expected request count.
- Actual scan results.
- Response differences.

## 15. Practical Lab Exercises

### Exercise 1 — Create Multiple Wordlists

Create:

```text
wordlists/query-values.txt
wordlists/page-values.txt
wordlists/categories.txt
```

Add at least five entries to each file.

### Exercise 2 — Assign Custom Keywords

Create this request:

```text
/search?query=QUERY&page=PAGE
```

Associate each keyword with its corresponding wordlist.

### Exercise 3 — Run Clusterbomb

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?query=QUERY&page=PAGE" \
  -w wordlists/query-values.txt:QUERY \
  -w wordlists/page-values.txt:PAGE \
  -mode clusterbomb
```

Calculate the expected request count before running the scan.

### Exercise 4 — Run Pitchfork

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?query=QUERY&page=PAGE" \
  -w wordlists/query-values.txt:QUERY \
  -w wordlists/page-values.txt:PAGE \
  -mode pitchfork
```

Compare its request count with Clusterbomb.

### Exercise 5 — Add a Third Wordlist

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?query=QUERY&page=PAGE&category=CATEGORY" \
  -w wordlists/query-values.txt:QUERY \
  -w wordlists/page-values.txt:PAGE \
  -w wordlists/categories.txt:CATEGORY \
  -mode clusterbomb
```

Calculate the total number of combinations.

### Exercise 6 — Compare Unequal Wordlists

Create two wordlists with different entry counts.

Run both modes and explain:

- How Clusterbomb calculates requests.
- How Pitchfork calculates requests.
- What happens when the lists have different lengths.

### Exercise 7 — Use Multiple Wordlists in POST

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -w wordlists/post-usernames.txt:USER \
  -w wordlists/post-passwords.txt:PASSWORD \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=USER&password=PASSWORD" \
  -mode clusterbomb
```

Identify both fuzzing positions.

### Exercise 8 — Export Results

Save the results:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?query=QUERY&page=PAGE" \
  -w wordlists/query-values.txt:QUERY \
  -w wordlists/page-values.txt:PAGE \
  -mode clusterbomb \
  -o results/multiple-wordlist-exercise.json \
  -of json
```

Inspect the generated file.

## 16. Lab Report

Create:

```text
reports/multiple-wordlist-operations.md
```

Use this template:

```markdown
# Multiple Wordlist Operations Report

## 1. Environment
- Target:
- FFUF version:
- Operating system:

## 2. Wordlists
- Wordlist 1:
- Wordlist 2:
- Wordlist 3:
- Entry counts:

## 3. Custom Keywords
- Keyword 1:
- Keyword 2:
- Keyword 3:

## 4. Request Configuration
- Target URL:
- HTTP method:
- Request body:
- Fuzzing positions:

## 5. Clusterbomb
- Command:
- Expected request count:
- Actual observations:

## 6. Pitchfork
- Command:
- Expected request count:
- Actual observations:

## 7. Comparison
- Request count difference:
- Combination behavior:
- Appropriate use cases:

## 8. Response Analysis
- Status codes:
- Response sizes:
- Baseline:
- Interesting differences:

## 9. Conclusion
- Which mode was appropriate?
- Why?
- What did the exercises demonstrate?
```

## 17. Common Mistakes

### Mistake 1 — Forgetting Custom Keywords

A named wordlist must use the same keyword as the request template.

### Mistake 2 — Choosing the Wrong Mode

Clusterbomb and Pitchfork produce different combinations.

Always understand the intended relationship between the input lists.

### Mistake 3 — Ignoring Request Counts

Clusterbomb can generate a very large number of requests when several wordlists are combined.

Calculate the expected count before running it.

### Mistake 4 — Assuming Multiple Wordlists Always Mean More Useful Results

More combinations may produce more noise without improving the quality of the assessment.

### Mistake 5 — Using Unrelated Wordlists

Wordlists should correspond to the fields being tested.

### Mistake 6 — Ignoring Unequal List Lengths

Pitchfork cycles shorter wordlists. This can create repeated pairings that may not be intended.

### Mistake 7 — Ignoring Baseline Behavior

A large number of identical responses does not represent a large number of discoveries.

### Mistake 8 — Forgetting the Default Mode

Clusterbomb is the default when multiple wordlists are supplied.

Specify the mode explicitly when clarity is important.

## 18. Knowledge Check

1. How can FFUF use multiple wordlists?
2. What does the syntax `-w file.txt:KEYWORD` accomplish?
3. How does Clusterbomb combine inputs?
4. How does Pitchfork combine inputs?
5. What is the Clusterbomb request-count formula?
6. What is the Pitchfork request-count formula?
7. What happens when Pitchfork wordlists have different lengths?
8. What is the default mode for multiple wordlists?
9. Can multiple wordlists be used in POST request bodies?
10. Why should request counts be calculated before scanning?
11. Why is baseline comparison important?
12. When should Clusterbomb be preferred over Pitchfork?

## 19. Key Takeaways

- FFUF supports multiple wordlists in one operation.
- Custom keywords connect wordlists to request positions.
- Clusterbomb generates every possible combination.
- Pitchfork pairs values by position.
- Clusterbomb request counts are calculated by multiplication.
- Pitchfork request counts are determined by the longest wordlist.
- Shorter Pitchfork wordlists cycle through their entries.
- Multiple wordlists work with URL parameters and request bodies.
- Request planning helps avoid unnecessary traffic.
- Response differences must be compared against a baseline.

## 20. Next Lesson

**52 - Matcher and Filter Configuration**

In the next lesson, you will practice configuring FFUF matchers and filters.

You will learn how to:

- Select responses by status code.
- Match response sizes and word counts.
- Filter common responses.
- Combine multiple conditions.
- Understand OR and AND logic.
- Build practical response-analysis configurations.

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>