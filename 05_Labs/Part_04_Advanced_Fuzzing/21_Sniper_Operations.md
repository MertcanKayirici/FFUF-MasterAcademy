# Lab 21 — Sniper Operations

## 1. Lab Overview

In this lab, you will learn how to use FFUF's Sniper mode to test multiple fuzzing positions independently.

Sniper mode takes one wordlist and applies its values to one marked position at a time while keeping the other marked positions at their original values.

This is different from Clusterbomb and Pitchfork.

Consider a URL with two fuzzing positions:

```text
/api/search?category=FUZZ&sort=FUZZ
```

With Sniper mode, FFUF tests the first position using the wordlist, then tests the second position using the same wordlist.

It does not generate every possible combination of the two positions.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand Sniper mode.
- Select Sniper using `-mode sniper`.
- Identify multiple fuzzing positions.
- Use the `FUZZ` keyword in multiple locations.
- Understand how Sniper changes one position at a time.
- Calculate the expected number of requests.
- Compare Sniper with Clusterbomb and Pitchfork.
- Apply Sniper to URL parameters and request bodies.
- Analyze responses and identify meaningful differences.
- Save and document scan results.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| Operation mode | `sniper` |
| Main option | `-mode sniper` |
| Input option | `-w` |
| Target type | Local training application |

**Authorization requirement:** Use Sniper only against systems you own or have explicit permission to assess.

---

## 2. Understanding Sniper Mode

Sniper is an FFUF operation mode for testing multiple marked positions individually.

Consider this URL:

```text
/api/search?category=FUZZ&sort=FUZZ
```

Suppose your wordlist contains:

```text
electronics
books
clothing
```

Sniper performs two separate fuzzing passes.

### Pass 1 — First Position

The first `FUZZ` position is tested.

The second position remains unchanged.

Conceptually, the requests are:

```text
/api/search?category=electronics&sort=FUZZ
/api/search?category=books&sort=FUZZ
/api/search?category=clothing&sort=FUZZ
```

### Pass 2 — Second Position

The second `FUZZ` position is tested.

The first position remains unchanged.

Conceptually, the requests are:

```text
/api/search?category=FUZZ&sort=electronics
/api/search?category=FUZZ&sort=books
/api/search?category=FUZZ&sort=clothing
```

### Important Concept

Sniper changes one fuzzing position at a time.

Other marked positions retain their original placeholder values during that pass.

This allows you to investigate individual input locations without generating combinations between them.

---

## 3. Understanding Sniper Request Counts

Sniper uses one input source and tests each marked position separately.

The request count depends on:

- The number of entries in the wordlist.
- The number of active fuzzing positions.

The formula is:

\[
N = W \times P
\]

Where:

- \(N\) = total generated requests.
- \(W\) = number of wordlist entries.
- \(P\) = number of fuzzing positions.

### Example

Suppose:

| Variable | Value |
|---|---:|
| Wordlist entries | 10 |
| Fuzzing positions | 2 |

Calculation:

\[
N = 10 \times 2
\]

\[
N = 20
\]

FFUF generates 20 requests.

### Three Fuzzing Positions

Suppose the same wordlist is used with three marked positions.

\[
N = 10 \times 3
\]

\[
N = 30
\]

### Important Consideration

Sniper does not generate the Cartesian product of all input values.

For example, with 10 values and two positions:

- Sniper: 20 requests.
- Clusterbomb: 100 combinations.

Choose the mode according to the behavior you want to investigate.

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

Check the required wordlist:

```text
wordlists/
└── categories.txt
```

Example contents:

```text
electronics
books
clothing
```

For this lab, use a small wordlist so that the generated requests are easy to inspect.

---

## 5. Your First Sniper Command

Run:

```bash
ffuf \
  -mode sniper \
  -w wordlists/categories.txt \
  -u "http://127.0.0.1:8000/api/search?category=FUZZ&sort=FUZZ" \
  -mc all
```

### Command Breakdown

| Option | Description |
|---|---|
| `-mode sniper` | Selects Sniper mode. |
| `-w` | Loads the wordlist. |
| First `FUZZ` | Marks the first fuzzing position. |
| Second `FUZZ` | Marks the second fuzzing position. |
| `-u` | Defines the target URL. |
| `-mc all` | Matches all HTTP status codes. |

### Expected Behavior

FFUF uses the same wordlist for both positions.

It tests the first position while leaving the second unchanged, then tests the second position while leaving the first unchanged.

With three entries and two positions:

\[
N = 3 \times 2 = 6
\]

Expected generated requests: 6.

**Note:** The requests shown in this lab are conceptual representations of the Sniper passes. Inspect FFUF's actual output to understand how your installed version reports the results.

---

## 6. Sniper with Multiple URL Parameters

Consider this request:

```text
/api/search?category=FUZZ&page=FUZZ
```

You want to investigate both parameter locations independently.

Run:

```bash
ffuf \
  -mode sniper \
  -w wordlists/categories.txt \
  -u "http://127.0.0.1:8000/api/search?category=FUZZ&page=FUZZ" \
  -mc all
```

### What Is Being Tested?

| Position | Parameter | Test |
|---|---|---|
| 1 | `category` | Fuzz category values. |
| 2 | `page` | Fuzz page values. |

The same wordlist is used for both positions.

### Why Is This Useful?

Sniper is useful when you want to identify how different request locations respond to the same set of test values.

For example, a value such as `electronics` may be meaningful in a category parameter but not in a page parameter.

This helps you compare the behavior of individual input locations.

**Local environment limitation:** The training server does not implement comprehensive query parameter validation. The exercise demonstrates request construction and response comparison, not guaranteed parameter processing.

---

## 7. Sniper with More Than Two Positions

Sniper can handle more than two marked positions.

Consider:

```text
/api/search?category=FUZZ&page=FUZZ&sort=FUZZ
```

Run:

```bash
ffuf \
  -mode sniper \
  -w wordlists/categories.txt \
  -u "http://127.0.0.1:8000/api/search?category=FUZZ&page=FUZZ&sort=FUZZ" \
  -mc all
```

With three entries and three positions:

\[
N = 3 \times 3
\]

\[
N = 9
\]

### Conceptual Passes

**Pass 1 — Category**

```text
category=electronics&page=FUZZ&sort=FUZZ
category=books&page=FUZZ&sort=FUZZ
category=clothing&page=FUZZ&sort=FUZZ
```

**Pass 2 — Page**

```text
category=FUZZ&page=electronics&sort=FUZZ
category=FUZZ&page=books&sort=FUZZ
category=FUZZ&page=clothing&sort=FUZZ
```

**Pass 3 — Sort**

```text
category=FUZZ&page=FUZZ&sort=electronics
category=FUZZ&page=FUZZ&sort=books
category=FUZZ&page=FUZZ&sort=clothing
```

The same wordlist is used at each position.

---

## 8. Sniper with HTTP Headers

Sniper can also be applied to multiple request components.

Consider a request with two fuzzing positions:

- One in the URL.
- One in an HTTP header.

Run:

```bash
ffuf \
  -mode sniper \
  -w wordlists/categories.txt \
  -u "http://127.0.0.1:8000/api/search?category=FUZZ" \
  -H "X-Lab-Value: FUZZ" \
  -mc all
```

### Input Locations

| Position | Request Location |
|---|---|
| 1 | URL query parameter |
| 2 | HTTP request header |

Sniper tests the URL position separately from the header position.

### Why Is This Useful?

It allows you to investigate different input locations independently using the same payload list.

However, a custom header appearing in a request does not prove that the application processes it.

The local training server does not implement comprehensive custom-header validation.

---

## 9. Sniper with POST Request Bodies

Sniper can also test multiple marked positions in a POST body.

Example request body:

```text
category=FUZZ&page=FUZZ
```

Run:

```bash
ffuf \
  -mode sniper \
  -w wordlists/categories.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "category=FUZZ&page=FUZZ" \
  -mc all
```

### Request Construction

| Component | Purpose |
|---|---|
| `-X POST` | Sends a POST request. |
| `-H` | Defines the Content-Type header. |
| `-d` | Defines the request body. |
| First `FUZZ` | Marks the category position. |
| Second `FUZZ` | Marks the page position. |

### Important Limitation

The local training server does not implement general-purpose POST parameter processing.

This exercise demonstrates how Sniper constructs requests. It does not guarantee that the application processes the submitted values.

---

## 10. Sniper vs Clusterbomb vs Pitchfork

These three modes are designed for different input strategies.

Use the following example:

```text
/api/search?first=FUZZ&second=FUZZ
```

Assume a wordlist with three entries:

```text
alpha
beta
gamma
```

### Clusterbomb

Clusterbomb generates all combinations.

Conceptually:

```text
alpha + alpha
alpha + beta
alpha + gamma
beta + alpha
beta + beta
beta + gamma
gamma + alpha
gamma + beta
gamma + gamma
```

Total:

\[
N = 3 \times 3 = 9
\]

### Pitchfork

Pitchfork uses multiple wordlists and pairs entries by position.

For example:

```text
first.txt:  alpha, beta, gamma
second.txt: 1,     2,    3
```

Generated pairs:

```text
alpha + 1
beta  + 2
gamma + 3
```

Total:

\[
N = 3
\]

### Sniper

Sniper uses one wordlist and tests each marked position separately.

Conceptually:

```text
FUZZ + original second position
original first position + FUZZ
```

With three entries and two positions:

\[
N = 3 \times 2 = 6
\]

### Comparison Table

| Feature | Clusterbomb | Pitchfork | Sniper |
|---|---|---|---|
| Input strategy | All combinations | Positional pairing | One position at a time |
| Wordlists | Multiple | Multiple | One shared input source |
| Multiple positions | Yes | Yes | Yes |
| Combination generation | Cartesian product | Lockstep | Separate passes |
| Three entries, two positions | 9 | 3 with two lists | 6 |
| Best use case | Exploring combinations | Testing related pairs | Testing positions independently |

### Decision Guide

Use Clusterbomb when:

- You need every possible combination.
- Input values are independent.
- You want to explore interactions between values.

Use Pitchfork when:

- You already have corresponding values.
- Each entry has a predefined relationship with another entry.
- You want positional pairing.

Use Sniper when:

- You want to test individual positions independently.
- You have one payload list.
- You want to investigate multiple request locations without combining their values.

---

## 11. Understanding Request Volume

Sniper can generate more requests than Pitchfork but fewer than Clusterbomb in many multi-position scenarios.

Consider:

| Variable | Value |
|---|---:|
| Wordlist entries | 100 |
| Fuzzing positions | 3 |

### Sniper

\[
N = 100 \times 3
\]

\[
N = 300
\]

### Clusterbomb

\[
N = 100 \times 100 \times 100
\]

\[
N = 1,000,000
\]

### Pitchfork

With three equally sized wordlists:

\[
N = 100
\]

### Why Calculate First?

Request volume affects:

- Scan duration.
- Target resource consumption.
- Network traffic.
- Rate-limit behavior.
- Result analysis workload.

Always estimate the request count before starting a large scan.

---

## 12. Controlling Execution

FFUF provides options for controlling request execution.

### Using `-rate`

The `-rate` option controls the maximum number of requests per second.

Example:

```bash
ffuf \
  -mode sniper \
  -w wordlists/categories.txt \
  -u "http://127.0.0.1:8000/api/search?category=FUZZ&sort=FUZZ" \
  -rate 5 \
  -mc all
```

### Using `-t`

The `-t` option controls the number of concurrent threads.

Example:

```bash
ffuf \
  -mode sniper \
  -w wordlists/categories.txt \
  -u "http://127.0.0.1:8000/api/search?category=FUZZ&sort=FUZZ" \
  -t 5 \
  -mc all
```

### Difference

| Option | Purpose |
|---|---|
| `-rate` | Maximum request rate per second. |
| `-t` | Number of concurrent threads. |

These options control different execution properties.

Use conservative settings and monitor the target.

---

## 13. Matching and Filtering Results

Sniper supports FFUF's normal response matching and filtering options.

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

The response size is illustrative. Measure the actual baseline first.

### Example Command

```bash
ffuf \
  -mode sniper \
  -w wordlists/categories.txt \
  -u "http://127.0.0.1:8000/api/search?category=FUZZ&sort=FUZZ" \
  -mc all \
  -fs 1200
```

### Important Considerations

- A status code does not prove that a parameter was processed.
- Response size differences require investigation.
- Filtering can hide useful responses.
- Generic responses may appear identical across different payloads.
- Verify interesting requests manually.

---

## 14. Saving Sniper Results

Save the results as JSON.

```bash
ffuf \
  -mode sniper \
  -w wordlists/categories.txt \
  -u "http://127.0.0.1:8000/api/search?category=FUZZ&sort=FUZZ" \
  -mc all \
  -o results/sniper-results.json \
  -of json
```

Inspect the output.

**Linux:**

```bash
cat results/sniper-results.json
```

**Windows PowerShell:**

```powershell
Get-Content results/sniper-results.json
```

### Suggested Result Documentation

| Test | Position | Payload | Status | Observation |
|---|---|---|---|---|
| 1 | Category | electronics | Actual value | Record behavior |
| 2 | Category | books | Actual value | Record behavior |
| 3 | Category | clothing | Actual value | Record behavior |
| 4 | Sort | electronics | Actual value | Record behavior |
| 5 | Sort | books | Actual value | Record behavior |
| 6 | Sort | clothing | Actual value | Record behavior |

Replace illustrative values with your actual observations.

### What Should You Record?

- Wordlist used.
- Number of fuzzing positions.
- Operation mode.
- Expected request count.
- Actual result count.
- Response status codes.
- Response sizes.
- Interesting response differences.
- Manual verification results.

---

## 15. Common Mistakes

| Mistake | Why It Is a Problem | Recommended Action |
|---|---|---|
| Expecting all combinations | That is Clusterbomb behavior. | Use the correct mode. |
| Expecting positional pairing | That is Pitchfork behavior. | Understand Sniper's separate passes. |
| Using different payload lists for each position | Sniper uses a shared input source for its marked positions. | Prepare one suitable wordlist. |
| Forgetting multiple FUZZ positions | Sniper needs marked locations to test independently. | Inspect the request template. |
| Assuming other positions are fuzzed simultaneously | Sniper changes one position at a time. | Examine each pass. |
| Ignoring request volume | Multiple positions increase the number of requests. | Calculate the expected count. |
| Applying filters without a baseline | Useful results may be hidden. | Establish a baseline first. |
| Trusting status codes alone | A response does not prove input processing. | Verify representative requests. |
| Confusing Sniper with Pitchfork | Their input strategies are different. | Compare their generated requests. |

---

## 16. Practical Exercises

Complete these exercises using the local training environment.

### Exercise 1 — Prepare a Wordlist

Inspect or create:

```text
wordlists/categories.txt
```

Example contents:

```text
electronics
books
clothing
```

Tasks:

- Count the entries.
- Identify the wordlist used by Sniper.
- Explain why one shared wordlist is used.

### Exercise 2 — Run Your First Sniper Scan

Run:

```bash
ffuf \
  -mode sniper \
  -w wordlists/categories.txt \
  -u "http://127.0.0.1:8000/api/search?category=FUZZ&sort=FUZZ" \
  -mc all
```

Tasks:

- Identify both fuzzing positions.
- Explain what happens during the first pass.
- Explain what happens during the second pass.
- Calculate the expected request count.
- Record the response characteristics.

### Exercise 3 — Add a Third Position

Run:

```bash
ffuf \
  -mode sniper \
  -w wordlists/categories.txt \
  -u "http://127.0.0.1:8000/api/search?category=FUZZ&page=FUZZ&sort=FUZZ" \
  -mc all
```

Tasks:

- Identify all three positions.
- Calculate the expected request count.
- Explain how the additional position affects the workload.

### Exercise 4 — Combine a Query Parameter and Header

Run:

```bash
ffuf \
  -mode sniper \
  -w wordlists/categories.txt \
  -u "http://127.0.0.1:8000/api/search?category=FUZZ" \
  -H "X-Lab-Value: FUZZ" \
  -mc all
```

Tasks:

- Identify the URL position.
- Identify the header position.
- Explain how Sniper tests them separately.
- Record response characteristics.

### Exercise 5 — Use Sniper with a POST Body

Run:

```bash
ffuf \
  -mode sniper \
  -w wordlists/categories.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "category=FUZZ&page=FUZZ" \
  -mc all
```

Tasks:

- Identify the HTTP method.
- Identify both fuzzing positions.
- Explain how the request body changes between passes.
- Record response characteristics.

### Exercise 6 — Compare All Three Modes

Use the same three-entry wordlist and two fuzzing positions.

Test:

```bash
-mode clusterbomb
```

```bash
-mode pitchfork
```

```bash
-mode sniper
```

For Pitchfork, provide two equally sized wordlists.

Tasks:

- Calculate the expected request count for each mode.
- Explain the difference between the generated requests.
- Identify the most appropriate mode for independent position testing.

### Exercise 7 — Control Request Execution

Repeat a small Sniper scan with:

```bash
-rate 5
```

Then repeat with:

```bash
-t 5
```

Tasks:

- Explain the difference between request rate and concurrency.
- Record the expected request count.
- Explain why controlling request execution matters.

### Exercise 8 — Save JSON Results

Run:

```bash
ffuf \
  -mode sniper \
  -w wordlists/categories.txt \
  -u "http://127.0.0.1:8000/api/search?category=FUZZ&sort=FUZZ" \
  -mc all \
  -o results/sniper-results.json \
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

**Q1.** What is Sniper mode?

**Q2.** How does Sniper handle multiple FUZZ positions?

**Q3.** Does Sniper generate every possible combination?

**Q4.** What is the formula for calculating Sniper request volume?

**Q5.** How many requests are generated by a wordlist containing 20 entries and three fuzzing positions?

**Q6.** What happens to other marked positions while one position is being tested?

**Q7.** What is the difference between Sniper and Clusterbomb?

**Q8.** What is the difference between Sniper and Pitchfork?

**Q9.** Can Sniper be used with URL parameters and HTTP headers?

**Q10.** Why should you calculate request volume before starting a scan?

**Q11.** What is the difference between `-rate` and `-t`?

**Q12.** Why should interesting responses be manually verified?

---

## 18. Completion Checklist

- [ ] Started the local training server.
- [ ] Created or inspected the required wordlist.
- [ ] Understood Sniper mode.
- [ ] Identified multiple fuzzing positions.
- [ ] Used `-mode sniper`.
- [ ] Tested multiple URL parameters.
- [ ] Tested three fuzzing positions.
- [ ] Combined a query parameter and HTTP header.
- [ ] Used Sniper with a POST body.
- [ ] Calculated the expected request count.
- [ ] Compared Sniper with Clusterbomb.
- [ ] Compared Sniper with Pitchfork.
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
| Lab 20 | Pitchfork Operations | Explores positional input pairing. |
| Lab 22 | Advanced Matching and Filtering | Develops response analysis. |
| Lab 25 | Encoding and Payload Transformation | Introduces input transformation. |

---

## 20. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Input Implementation](https://github.com/ffuf/ffuf/blob/master/pkg/input/input.go)
- [SecLists Wordlists](https://github.com/danielmiessler/SecLists)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 21 — Sniper Operations<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>