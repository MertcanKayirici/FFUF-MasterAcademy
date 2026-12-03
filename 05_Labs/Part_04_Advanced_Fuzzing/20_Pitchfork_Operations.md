# Lab 20 — Pitchfork Operations

## 1. Lab Overview

In this lab, you will learn how to use FFUF's Pitchfork mode to fuzz multiple input positions using synchronized wordlists.

Unlike Clusterbomb, Pitchfork does not generate every possible combination.

Instead, it takes entries from multiple wordlists and pairs them by their position.

For example:

**usernames.txt**

```text
admin
operator
analyst
```

**passwords.txt**

```text
password123
operator123
analyst123
```

Pitchfork generates:

| Request | Username | Password |
|---|---|---|
| 1 | admin | password123 |
| 2 | operator | operator123 |
| 3 | analyst | analyst123 |

Each entry from the first wordlist is paired with the entry at the same position in the second wordlist.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand Pitchfork mode.
- Select Pitchfork using `-mode pitchfork`.
- Assign custom keywords to multiple wordlists.
- Understand positional pairing.
- Calculate the expected request count.
- Compare Pitchfork with Clusterbomb.
- Use Pitchfork with URL parameters.
- Use Pitchfork with HTTP headers.
- Use Pitchfork with POST request bodies.
- Analyze results and identify limitations.
- Control request volume and save results.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| Operation mode | `pitchfork` |
| Main option | `-mode pitchfork` |
| Wordlist option | `-w` |
| Target type | Local training application |

**Authorization requirement:** Perform these exercises only against systems you own or have explicit permission to assess.

---

## 2. Understanding Pitchfork Mode

Pitchfork is an FFUF operation mode designed to use multiple wordlists together.

Each wordlist contributes one value to a request.

FFUF reads the wordlists in parallel and pairs entries by their position.

Consider two wordlists.

**first.txt**

```text
alpha
beta
gamma
```

**second.txt**

```text
1
2
3
```

Pitchfork produces:

```text
alpha + 1
beta  + 2
gamma + 3
```

It does not generate:

```text
alpha + 2
alpha + 3
beta  + 1
```

Those combinations belong to Clusterbomb mode.

### The Important Concept

Pitchfork is useful when values from different wordlists are already related by position.

For example:

- Username and corresponding password.
- Account identifier and corresponding test value.
- Product identifier and associated test category.
- A predefined pair of application parameters.

The relationship must be established by whoever prepares the wordlists. FFUF does not determine whether the paired values are logically related.

---

## 3. Understanding Positional Pairing

Pitchfork uses the first entry from each wordlist together, then the second entry, then the third.

Consider:

\[
A = \{a_1, a_2, a_3\}
\]

\[
B = \{b_1, b_2, b_3\}
\]

The resulting pairs are:

\[
\{
(a_1,b_1),
(a_2,b_2),
(a_3,b_3)
\}
\]

For equally sized wordlists:

\[
N = L
\]

Where:

- \(N\) is the number of generated combinations.
- \(L\) is the number of entries in each wordlist.

### Example

| Wordlist | Entries |
|---|---:|
| Usernames | 4 |
| Passwords | 4 |

Expected combinations:

\[
N = 4
\]

Not:

\[
4 \times 4 = 16
\]

That difference is the foundation of Pitchfork mode.

### What Happens with Different Wordlist Lengths?

Pitchfork is designed around positional pairing.

When wordlists have different lengths, do not assume that FFUF will create missing pairs or repeat shorter lists. The number of usable combinations is constrained by the available entries, and the behavior should be verified against the installed FFUF version.

For predictable exercises, use wordlists with equal numbers of entries.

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

Return to the workspace:

```bash
cd ffuf-lab
```

Prepare the following wordlists:

```text
wordlists/
├── categories.txt
├── page-values.txt
├── sort-values.txt
├── pitchfork-first.txt
└── pitchfork-second.txt
```

If the last two files do not exist, create them.

### pitchfork-first.txt

```text
alpha
beta
gamma
```

### pitchfork-second.txt

```text
1
2
3
```

Both files contain three entries.

This makes the expected pairing straightforward.

---

## 5. Your First Pitchfork Command

Run:

```bash
ffuf \
  -mode pitchfork \
  -w wordlists/pitchfork-first.txt:FIRST \
  -w wordlists/pitchfork-second.txt:SECOND \
  -u "http://127.0.0.1:8000/api/search?first=FIRST&second=SECOND" \
  -mc all
```

### Command Breakdown

| Option | Description |
|---|---|
| `-mode pitchfork` | Selects Pitchfork mode. |
| First `-w` | Loads the first wordlist. |
| `FIRST` | Custom keyword for the first input. |
| Second `-w` | Loads the second wordlist. |
| `SECOND` | Custom keyword for the second input. |
| `-u` | Defines the target URL. |
| `-mc all` | Matches all HTTP status codes. |

### Expected Pairings

| Request | FIRST | SECOND |
|---|---|---|
| 1 | alpha | 1 |
| 2 | beta | 2 |
| 3 | gamma | 3 |

Expected request count:

\[
N = 3
\]

FFUF sends three paired requests.

The actual HTTP responses depend on the target application.

---

## 6. Pitchfork with Multiple Query Parameters

Pitchfork can replace multiple values inside a URL.

Consider this request:

```text
/api/search?category=CATEGORY&page=PAGE
```

Use:

- `categories.txt`
- `page-values.txt`

For this exercise, make sure both files contain the same number of entries.

Example:

**categories.txt**

```text
electronics
books
clothing
```

**page-values.txt**

```text
1
2
3
```

Run:

```bash
ffuf \
  -mode pitchfork \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -u "http://127.0.0.1:8000/api/search?category=CATEGORY&page=PAGE" \
  -mc all
```

### Generated Combinations

| Request | CATEGORY | PAGE |
|---|---|---|
| 1 | electronics | 1 |
| 2 | books | 2 |
| 3 | clothing | 3 |

### Why Use This Approach?

Imagine you have a predefined list of related test cases.

Each category has a specific page value that you want to test.

Pitchfork lets you preserve those pairings without generating unrelated combinations.

**Local environment limitation:** The training server does not implement comprehensive query parameter validation. This exercise demonstrates request construction and response comparison rather than guaranteed parameter processing.

---

## 7. Pitchfork with Three Wordlists

Pitchfork supports more than two input sources.

Consider:

```text
/api/search?category=CATEGORY&page=PAGE&sort=SORT
```

Prepare three equally sized wordlists.

**categories.txt**

```text
electronics
books
clothing
```

**page-values.txt**

```text
1
2
3
```

**sort-values.txt**

```text
name
date
price
```

Run:

```bash
ffuf \
  -mode pitchfork \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -w wordlists/sort-values.txt:SORT \
  -u "http://127.0.0.1:8000/api/search?category=CATEGORY&page=PAGE&sort=SORT" \
  -mc all
```

### Generated Combinations

| Request | CATEGORY | PAGE | SORT |
|---|---|---|---|
| 1 | electronics | 1 | name |
| 2 | books | 2 | date |
| 3 | clothing | 3 | price |

Expected request count:

\[
N = 3
\]

Each request uses one entry from each wordlist at the same position.

### Important Consideration

Adding another equally sized wordlist does not multiply the number of requests.

It adds another value to each generated request.

This is different from Clusterbomb.

---

## 8. Pitchfork with HTTP Headers

Pitchfork can also replace values in different HTTP request components.

For example, you can pair a query parameter with a custom header.

Run:

```bash
ffuf \
  -mode pitchfork \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/output-lab.txt:HEADER_VALUE \
  -u "http://127.0.0.1:8000/api/search?category=CATEGORY" \
  -H "X-Lab-Value: HEADER_VALUE" \
  -mc all
```

For a predictable exercise, make sure both wordlists contain the same number of entries.

### Input Locations

| Keyword | Request Location |
|---|---|
| `CATEGORY` | URL query parameter |
| `HEADER_VALUE` | HTTP request header |

### How It Works

Each category is paired with the header value at the same position.

This lets you test predefined combinations across different request components.

### Important Note

A custom header appearing in a request does not prove that the application processes it.

Inspect the response and verify the behavior independently.

The local training server does not provide comprehensive custom-header processing.

---

## 9. Pitchfork with POST Request Bodies

Pitchfork can also be used with POST request bodies.

Consider:

```text
category=CATEGORY&page=PAGE
```

Run:

```bash
ffuf \
  -mode pitchfork \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "category=CATEGORY&page=PAGE" \
  -mc all
```

### Request Construction

| Component | Purpose |
|---|---|
| `-X POST` | Sends a POST request. |
| `-H` | Sets the Content-Type header. |
| `-d` | Defines the request body. |
| `CATEGORY` | Replaces the category value. |
| `PAGE` | Replaces the page value. |

The wordlists are paired by position.

### Local Environment Limitation

The training server does not implement general-purpose POST parameter processing.

This exercise focuses on request construction and response inspection. Do not interpret a successful HTTP response as proof that the server processed the submitted values.

---

## 10. Pitchfork vs Clusterbomb

Understanding the difference between these two modes is essential.

Use the following wordlists.

**first.txt**

```text
alpha
beta
gamma
```

**second.txt**

```text
1
2
3
```

### Clusterbomb

```bash
ffuf \
  -mode clusterbomb \
  -w wordlists/pitchfork-first.txt:FIRST \
  -w wordlists/pitchfork-second.txt:SECOND \
  -u "http://127.0.0.1:8000/api/search?first=FIRST&second=SECOND" \
  -mc all
```

Clusterbomb generates every possible combination.

\[
N = 3 \times 3 = 9
\]

### Pitchfork

```bash
ffuf \
  -mode pitchfork \
  -w wordlists/pitchfork-first.txt:FIRST \
  -w wordlists/pitchfork-second.txt:SECOND \
  -u "http://127.0.0.1:8000/api/search?first=FIRST&second=SECOND" \
  -mc all
```

Pitchfork generates positional pairs.

\[
N = 3
\]

### Comparison Table

| Feature | Clusterbomb | Pitchfork |
|---|---|---|
| Combination strategy | Cartesian product | Positional pairing |
| Input relationship | Every possible combination | Corresponding entries |
| Three entries in two lists | 9 combinations | 3 combinations |
| Best use case | Exploring combinations | Testing predefined pairs |
| Request growth | Multiplicative | Based on paired entries |

### Decision Guide

Use Clusterbomb when:

- You want every possible combination.
- Input values are independent.
- You need to explore combinations systematically.

Use Pitchfork when:

- Values are already paired.
- You want to preserve relationships between entries.
- You want to avoid unnecessary combinations.

---

## 11. Understanding Request Volume

Pitchfork can reduce request volume compared with Clusterbomb when testing paired values.

Consider:

| Wordlist | Entries |
|---|---:|
| Username | 100 |
| Password | 100 |
| Account ID | 100 |

With equally sized wordlists:

**Pitchfork:**

\[
N = 100
\]

**Clusterbomb:**

\[
N = 100 \times 100 \times 100
\]

\[
N = 1,000,000
\]

The difference is substantial.

However, fewer requests do not automatically mean better test coverage.

The correct mode depends on the relationship between the input values and the purpose of the assessment.

---

## 12. Controlling Execution

FFUF provides options to control the execution of a scan.

### Using `-rate`

The `-rate` option controls the maximum number of requests per second.

Example:

```bash
ffuf \
  -mode pitchfork \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -u "http://127.0.0.1:8000/api/search?category=CATEGORY&page=PAGE" \
  -rate 5 \
  -mc all
```

### Using `-t`

The `-t` option controls the number of concurrent threads.

Example:

```bash
ffuf \
  -mode pitchfork \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -u "http://127.0.0.1:8000/api/search?category=CATEGORY&page=PAGE" \
  -t 5 \
  -mc all
```

### Difference

| Option | Purpose |
|---|---|
| `-rate` | Maximum request rate per second. |
| `-t` | Number of concurrent threads. |

Use conservative settings when testing systems with limited resources.

Always monitor the target and stop if the application becomes unstable.

---

## 13. Matching and Filtering Results

Pitchfork supports the same response matching and filtering options used in other FFUF modes.

### Match All Status Codes

```bash
-mc all
```

### Match Selected Status Codes

```bash
-mc 200,301,302,400,403,404,500
```

### Filter a Known Response Size

```bash
-fs 1200
```

The response size is illustrative. Measure the actual baseline before applying this filter.

### Example Command

```bash
ffuf \
  -mode pitchfork \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -u "http://127.0.0.1:8000/api/search?category=CATEGORY&page=PAGE" \
  -mc all \
  -fs 1200
```

### Important Considerations

- Filtering can hide useful responses.
- HTTP status codes alone do not establish application behavior.
- Response size differences require investigation.
- Identical responses do not necessarily mean that the inputs were ignored.
- Verify interesting requests manually.

---

## 14. Saving Pitchfork Results

Save the results as JSON.

```bash
ffuf \
  -mode pitchfork \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -u "http://127.0.0.1:8000/api/search?category=CATEGORY&page=PAGE" \
  -mc all \
  -o results/pitchfork-results.json \
  -of json
```

Inspect the output.

**Linux:**

```bash
cat results/pitchfork-results.json
```

**Windows PowerShell:**

```powershell
Get-Content results/pitchfork-results.json
```

### Suggested Result Documentation

| Request | Category | Page | Status | Observation |
|---|---|---|---|---|
| 1 | electronics | 1 | Actual value | Record behavior |
| 2 | books | 2 | Actual value | Record behavior |
| 3 | clothing | 3 | Actual value | Record behavior |

Record actual observations rather than assuming that the example values represent real server responses.

---

## 15. Common Mistakes

| Mistake | Why It Is a Problem | Recommended Action |
|---|---|---|
| Expecting every possible combination | That is Clusterbomb behavior. | Use the correct mode. |
| Using unrelated wordlists | Positional pairs may have no meaningful relationship. | Prepare corresponding entries. |
| Using different wordlist lengths | Pairing behavior may not match your expectations. | Use equally sized lists for predictable exercises. |
| Forgetting custom keywords | FFUF may not replace the intended locations. | Assign a unique keyword to each input. |
| Assuming paired values are valid | FFUF does not validate logical relationships. | Verify the test data yourself. |
| Ignoring request volume | Large scans can still create substantial traffic. | Calculate the expected number of requests. |
| Confusing `-rate` and `-t` | They control different execution properties. | Understand both options. |
| Trusting status codes alone | A response does not prove that an input was processed. | Inspect and verify responses. |
| Filtering without a baseline | Relevant responses may be hidden. | Establish a baseline first. |

---

## 16. Practical Exercises

Complete the following exercises using the local training environment.

### Exercise 1 — Create Two Wordlists

Create:

```text
wordlists/pitchfork-first.txt
```

Contents:

```text
alpha
beta
gamma
```

Create:

```text
wordlists/pitchfork-second.txt
```

Contents:

```text
1
2
3
```

Tasks:

- Count the entries in both files.
- Explain how FFUF pairs the entries.
- Calculate the expected number of requests.

### Exercise 2 — Run Your First Pitchfork Scan

Run:

```bash
ffuf \
  -mode pitchfork \
  -w wordlists/pitchfork-first.txt:FIRST \
  -w wordlists/pitchfork-second.txt:SECOND \
  -u "http://127.0.0.1:8000/api/search?first=FIRST&second=SECOND" \
  -mc all
```

Tasks:

- Identify both custom keywords.
- Write down the generated pairs.
- Record the response characteristics.
- Compare the actual result count with your calculation.

### Exercise 3 — Use Three Wordlists

Use:

- `categories.txt`
- `page-values.txt`
- `sort-values.txt`

Run:

```bash
ffuf \
  -mode pitchfork \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -w wordlists/sort-values.txt:SORT \
  -u "http://127.0.0.1:8000/api/search?category=CATEGORY&page=PAGE&sort=SORT" \
  -mc all
```

Tasks:

- Identify the three input sources.
- Write down the first three combinations.
- Calculate the expected number of requests.
- Explain why the request count does not multiply.

### Exercise 4 — Compare Pitchfork and Clusterbomb

Use two wordlists containing three entries each.

Run the same request using both modes.

Tasks:

- Record the expected request count for Clusterbomb.
- Record the expected request count for Pitchfork.
- Explain the difference.
- Identify which mode is more appropriate for predefined pairs.

### Exercise 5 — Fuzz a Query Parameter and Header

Run:

```bash
ffuf \
  -mode pitchfork \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/output-lab.txt:HEADER_VALUE \
  -u "http://127.0.0.1:8000/api/search?category=CATEGORY" \
  -H "X-Lab-Value: HEADER_VALUE" \
  -mc all
```

Tasks:

- Identify the two input locations.
- Explain how the values are paired.
- Record response characteristics.
- Explain why a response difference needs further verification.

### Exercise 6 — Use a POST Body

Run:

```bash
ffuf \
  -mode pitchfork \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "category=CATEGORY&page=PAGE" \
  -mc all
```

Tasks:

- Identify the HTTP method.
- Identify the request body.
- Explain positional pairing.
- Record the response characteristics.

### Exercise 7 — Control Request Execution

Repeat a small Pitchfork scan using:

```bash
-rate 5
```

Then repeat using:

```bash
-t 5
```

Tasks:

- Explain the difference between the options.
- Record the expected number of combinations.
- Explain why controlling request execution matters.

### Exercise 8 — Save JSON Results

Run:

```bash
ffuf \
  -mode pitchfork \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -u "http://127.0.0.1:8000/api/search?category=CATEGORY&page=PAGE" \
  -mc all \
  -o results/pitchfork-results.json \
  -of json
```

Tasks:

- Verify that the JSON file exists.
- Inspect the generated results.
- Document representative responses.
- Explain why manual verification is necessary.

---

## 17. Knowledge Check

Answer these questions before continuing.

**Q1.** What is Pitchfork mode?

**Q2.** How does Pitchfork combine multiple wordlists?

**Q3.** What is positional pairing?

**Q4.** How many combinations are generated when two equally sized wordlists contain 10 entries each?

**Q5.** What happens when a third equally sized wordlist is added?

**Q6.** What is the difference between Pitchfork and Clusterbomb?

**Q7.** Why should related values be placed at corresponding positions?

**Q8.** Can Pitchfork replace values in different HTTP request components?

**Q9.** Why are equally sized wordlists recommended for predictable exercises?

**Q10.** What is the purpose of `-mode pitchfork`?

**Q11.** What is the difference between `-rate` and `-t`?

**Q12.** Why should interesting responses be verified manually?

---

## 18. Completion Checklist

- [ ] Started the local training server.
- [ ] Created or inspected the required wordlists.
- [ ] Understood Pitchfork mode.
- [ ] Understood positional pairing.
- [ ] Used `-mode pitchfork`.
- [ ] Assigned custom keywords.
- [ ] Tested two wordlists.
- [ ] Tested three wordlists.
- [ ] Used Pitchfork with query parameters.
- [ ] Used Pitchfork with an HTTP header.
- [ ] Used Pitchfork with a POST body.
- [ ] Compared Pitchfork with Clusterbomb.
- [ ] Calculated the expected request count.
- [ ] Controlled request execution.
- [ ] Applied matching and filtering.
- [ ] Saved JSON results.
- [ ] Documented observations.
- [ ] Completed practical exercises.
- [ ] Completed the knowledge check.

---

## 19. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 18 | Multiple Wordlist Fuzzing | Introduces multiple input sources. |
| Lab 19 | Clusterbomb Operations | Explores Cartesian product combinations. |
| Lab 21 | Sniper Operations | Explores individual input positions. |
| Lab 22 | Advanced Matching and Filtering | Develops response analysis. |
| Lab 25 | Encoding and Payload Transformation | Introduces input transformation. |

---

## 20. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Changelog](https://github.com/ffuf/ffuf/blob/master/CHANGELOG.md)
- [SecLists Wordlists](https://github.com/danielmiessler/SecLists)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 20 — Pitchfork Operations<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>