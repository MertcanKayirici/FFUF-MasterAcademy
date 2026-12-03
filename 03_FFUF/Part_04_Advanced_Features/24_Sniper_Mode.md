# 24 - Sniper Mode

> **FFUF Master Academy — Part 04: Advanced Features**

## 1. Introduction

Sniper is a multiple-position fuzzing mode in FFUF.

Unlike Clusterbomb and Pitchfork, Sniper focuses on testing marked positions individually.

It takes one wordlist and applies its entries to one marked position at a time, while leaving the other marked positions unchanged.

This makes Sniper useful when an application request contains multiple input locations and each location needs to be examined independently.

For example, consider this URL:

```text
http://127.0.0.1:8000/search?username=§admin§&role=§viewer§
```

The `§` characters mark fuzzing positions.

With Sniper mode, FFUF tests the first marked position using the wordlist, then tests the second marked position using the same wordlist.

The other marked position remains represented by its original value during each pass.

This lesson covers Sniper syntax, execution behavior, request calculations, practical applications, and comparisons with other multiple-input modes.

All exercises must be performed against local lab applications or systems explicitly authorized for testing.

## 2. Understanding Sniper Mode

Sniper uses a single wordlist to test multiple marked positions independently.

Consider this request template:

```text
http://127.0.0.1:8000/search?username=§admin§&role=§viewer§
```

And this wordlist:

```text
admin
guest
developer
```

Sniper performs two passes.

### Pass 1 — Username Position

The first marked position is tested:

```text
username=admin
username=guest
username=developer
```

The role remains unchanged:

```text
role=viewer
```

### Pass 2 — Role Position

The second marked position is tested:

```text
role=admin
role=guest
role=developer
```

The username remains unchanged:

```text
username=admin
```

Conceptually, the generated test cases are:

| Pass | Username | Role |
|---|---|---|
| 1 | admin | viewer |
| 1 | guest | viewer |
| 1 | developer | viewer |
| 2 | admin | admin |
| 2 | admin | guest |
| 2 | admin | developer |

The purpose is to examine each marked position separately.

## 3. Sniper Syntax

The general syntax is:

```bash
ffuf \
  -w wordlist.txt \
  -u 'http://127.0.0.1:8000/search?username=§admin§&role=§viewer§' \
  -mode sniper
```

Important components:

| Component | Purpose |
|---|---|
| `-w` | Defines the input wordlist |
| `§...§` | Marks a fuzzing position |
| `-u` | Defines the request URL |
| `-mode sniper` | Selects Sniper mode |

The markers identify the positions that FFUF will test.

**Important:** Sniper uses marked positions rather than named custom wordlist keywords. It does not support custom wordlist keywords in the same way as Clusterbomb and Pitchfork.

## 4. Understanding Marked Positions

A marked position identifies the part of a request that should receive wordlist values.

Example:

```text
http://127.0.0.1:8000/users/§admin§/profile
```

Here, only one position is marked.

Another example:

```text
http://127.0.0.1:8000/search?user=§admin§&role=§viewer§&status=§active§
```

Here, three positions are marked.

Sniper tests each marked position separately.

The values outside the active position remain unchanged during that pass.

### 4.1 One Marked Position

```text
http://127.0.0.1:8000/users/§admin§
```

With three wordlist entries, Sniper generates three requests.

### 4.2 Two Marked Positions

```text
http://127.0.0.1:8000/search?user=§admin§&role=§viewer§
```

With three entries, Sniper generates six requests.

### 4.3 Three Marked Positions

```text
http://127.0.0.1:8000/search?user=§admin§&role=§viewer§&status=§active§
```

With three entries, Sniper generates nine requests.

## 5. Calculating Sniper Request Counts

The request count depends on the number of wordlist entries and the number of marked positions.

\[
R=W \times P
\]

Where:

- \(R\) is the total request count.
- \(W\) is the number of wordlist entries.
- \(P\) is the number of marked positions.

### Example 1 — One Position

- Wordlist entries: 100
- Marked positions: 1

\[
R=100 \times 1=100
\]

Total: 100 requests.

### Example 2 — Two Positions

- Wordlist entries: 100
- Marked positions: 2

\[
R=100 \times 2=200
\]

Total: 200 requests.

### Example 3 — Three Positions

- Wordlist entries: 500
- Marked positions: 3

\[
R=500 \times 3=1500
\]

Total: 1,500 requests.

### Example 4 — Five Positions

- Wordlist entries: 1,000
- Marked positions: 5

\[
R=1000 \times 5=5000
\]

Total: 5,000 requests.

Always estimate the request count before starting a test.

## 6. Sniper with URL Parameters

Sniper can examine individual URL parameters.

Example:

```text
http://127.0.0.1:8000/search?username=§admin§&department=§sales§
```

Create `values.txt`:

```text
admin
guest
developer
```

Command:

```bash
ffuf \
  -w values.txt \
  -u 'http://127.0.0.1:8000/search?username=§admin§&department=§sales§' \
  -mode sniper
```

FFUF tests the username position and then the department position independently.

This is useful for identifying how individual parameters affect application responses.

## 7. Sniper with HTTP Headers

Marked positions can also be used in HTTP headers.

Example:

```bash
ffuf \
  -w header-values.txt \
  -u http://127.0.0.1:8000/api/status \
  -H "X-Test-Client: §desktop§" \
  -H "X-Test-Environment: §development§" \
  -mode sniper
```

Example wordlist:

```text
desktop
mobile
tablet
```

Sniper tests the marked header positions separately.

This is useful for controlled testing of application behavior under different header values.

## 8. Sniper with Request Bodies

Sniper can test marked values in request bodies.

Example JSON template:

```json
{
  "username": "§admin§",
  "department": "§sales§"
}
```

Command:

```bash
ffuf \
  -w values.txt \
  -u http://127.0.0.1:8000/api/users \
  -H "Content-Type: application/json" \
  -d '{"username":"§admin§","department":"§sales§"}' \
  -mode sniper
```

The marked values are tested independently.

This approach can help identify which individual JSON field influences an application's response.

Use synthetic data and non-destructive endpoints in your lab.

## 9. Sniper vs Clusterbomb vs Pitchfork

These three modes support different input strategies.

Consider two input positions:

```text
username
role
```

And a wordlist containing:

```text
admin
guest
developer
```

### 9.1 Clusterbomb

Clusterbomb generates every possible combination from multiple wordlists.

For two wordlists containing three entries each:

\[
R=3 \times 3=9
\]

It is appropriate when all combinations need to be tested.

### 9.2 Pitchfork

Pitchfork pairs entries from multiple wordlists by position.

For two wordlists containing three entries each:

\[
R=\max(3,3)=3
\]

It is appropriate when entries already have corresponding relationships.

### 9.3 Sniper

Sniper tests marked positions independently using one wordlist.

For three entries and two marked positions:

\[
R=3 \times 2=6
\]

It is appropriate when individual input locations need to be examined separately.

### 9.4 Comparison Table

| Property | Clusterbomb | Pitchfork | Sniper |
|---|---|---|---|
| Input strategy | Every combination | Position-based pairing | Independent position testing |
| Wordlists | Multiple | Multiple | One |
| Input identification | Named keywords | Named keywords | `§...§` markers |
| Request count | Product of list sizes | Largest list size | Entries × positions |
| Tests all combinations? | Yes | No | No |
| Main purpose | Combination testing | Aligned input testing | Individual position testing |

## 10. Choosing the Correct Mode

Choosing the correct mode depends on the testing objective.

### Use Clusterbomb When:

- Every combination matters.
- Inputs are independent.
- You need to explore combinations across multiple datasets.

### Use Pitchfork When:

- Inputs have corresponding relationships.
- Entries are aligned by position.
- You want to process paired datasets.

### Use Sniper When:

- You want to examine multiple positions independently.
- One wordlist should be applied to each marked position.
- You want to isolate the effect of individual input locations.

Selecting the wrong mode can produce a different test scope from the one intended.

## 11. Performance Considerations

Sniper's request count grows linearly with the number of marked positions.

For example:

```text
Wordlist: 1,000 entries
Marked positions: 4
```

\[
R=1000 \times 4=4000
\]

The total is 4,000 requests.

Use execution controls when appropriate.

### 11.1 Thread Count

```bash
-t 10
```

Controls the number of concurrent threads.

### 11.2 Request Rate

```bash
-rate 20
```

Limits the request rate.

### 11.3 Timeout

```bash
-timeout 10
```

Sets the request timeout in seconds.

Example:

```bash
ffuf \
  -w values.txt \
  -u 'http://127.0.0.1:8000/search?user=§admin§&role=§viewer§' \
  -mode sniper \
  -t 10 \
  -rate 20 \
  -timeout 10
```

Use conservative settings in shared lab environments.

## 12. Response Analysis

Sniper results should be analyzed according to the position being tested.

Useful response characteristics include:

- HTTP status code.
- Response size.
- Response word count.
- Response line count.
- Response time.
- Response headers.
- Response body.

Example:

```bash
ffuf \
  -w values.txt \
  -u 'http://127.0.0.1:8000/search?user=§admin§&role=§viewer§' \
  -mode sniper \
  -mc all
```

### 12.1 Filtering Responses

Exclude HTTP 404 responses:

```bash
-fc 404
```

Filter a known response size:

```bash
-fs 120
```

Example:

```bash
ffuf \
  -w values.txt \
  -u 'http://127.0.0.1:8000/search?user=§admin§&role=§viewer§' \
  -mode sniper \
  -mc all \
  -fc 404
```

Filtering should be based on observed baseline behavior.

A different response does not automatically indicate a security vulnerability.

## 13. Saving Results

FFUF supports multiple output formats.

Example:

```bash
ffuf \
  -w values.txt \
  -u 'http://127.0.0.1:8000/search?user=§admin§&role=§viewer§' \
  -mode sniper \
  -o sniper-results.json \
  -of json
```

Other formats include:

```bash
-of csv
```

```bash
-of html
```

```bash
-of md
```

Saving results allows later comparison and documentation.

## 14. Common Sniper Mistakes

### 14.1 Forgetting Position Markers

Sniper requires marked positions.

Without correctly identifying the intended locations, the operation will not represent the desired test.

### 14.2 Expecting Every Combination

Sniper does not generate a Cartesian product.

Each marked position is tested independently.

### 14.3 Using Multiple Named Wordlists

Sniper's marked-position workflow is different from the named-keyword workflow used by Clusterbomb and Pitchfork.

Use one wordlist for Sniper.

### 14.4 Incorrect Request Count Calculations

Remember:

\[
R=W \times P
\]

Do not use the Clusterbomb or Pitchfork formulas.

### 14.5 Ignoring the Original Values

During each pass, non-active marked positions retain their original template values.

Understand the baseline values before interpreting results.

### 14.6 Ignoring Response Differences

Response differences should be investigated and verified.

Do not classify every unusual response as a vulnerability.

### 14.7 Testing Without Authorization

Only test systems you own or have explicit permission to assess.

## 15. Structured Sniper Workflow

Follow this process when preparing a Sniper operation.

### Stage 1 — Define the Objective

Determine which request locations need independent testing.

### Stage 2 — Identify Input Positions

Locate the relevant URL, header, or body fields.

### Stage 3 — Mark Positions

Use `§...§` around each value that should be tested.

### Stage 4 — Prepare the Wordlist

Create a suitable list of test values.

### Stage 5 — Count Marked Positions

Determine the value of \(P\).

### Stage 6 — Estimate Request Count

Use:

\[
R=W \times P
\]

### Stage 7 — Establish a Baseline

Record normal application behavior before fuzzing.

### Stage 8 — Configure FFUF

Select Sniper mode and configure the request.

### Stage 9 — Set Execution Limits

Choose suitable thread, rate, and timeout values.

### Stage 10 — Execute the Test

Run against the authorized target.

### Stage 11 — Analyze Results

Compare responses by input position.

### Stage 12 — Verify and Document

Reproduce interesting observations and record the results.

## 16. Practical Lab

Use a local application that accepts multiple input values.

Example endpoint:

```text
http://127.0.0.1:8000/search?username=admin&role=viewer
```

### Task 1 — Create a Wordlist

Create `values.txt`:

```text
admin
guest
developer
```

Answer:

1. How many entries exist?
2. What is the purpose of this wordlist?
3. Why does Sniper use one wordlist?

### Task 2 — Test One Position

Run:

```bash
ffuf \
  -w values.txt \
  -u 'http://127.0.0.1:8000/search?username=§admin§&role=viewer' \
  -mode sniper
```

Answer:

1. How many requests are generated?
2. Which parameter is tested?
3. Which parameter remains unchanged?

### Task 3 — Test Two Positions

Run:

```bash
ffuf \
  -w values.txt \
  -u 'http://127.0.0.1:8000/search?username=§admin§&role=§viewer§' \
  -mode sniper
```

Answer:

1. How many marked positions exist?
2. How many requests should be generated?
3. Why are the positions tested independently?

### Task 4 — Test Three Positions

Run:

```bash
ffuf \
  -w values.txt \
  -u 'http://127.0.0.1:8000/search?username=§admin§&role=§viewer§&status=§active§' \
  -mode sniper
```

Answer:

1. How many requests are generated?
2. How many requests belong to each pass?
3. Which formula determines the total?

### Task 5 — Test a JSON Body

Run:

```bash
ffuf \
  -w values.txt \
  -u http://127.0.0.1:8000/api/users \
  -H "Content-Type: application/json" \
  -d '{"username":"§admin§","role":"§viewer§"}' \
  -mode sniper
```

Answer:

1. Which JSON fields are tested?
2. How does FFUF identify the marked positions?
3. How would you verify the request body?

### Task 6 — Compare All Three Modes

Prepare a comparison using two three-entry wordlists and two input positions.

Calculate the expected request count for:

- Clusterbomb.
- Pitchfork.
- Sniper.

Explain why the totals differ.

### Task 7 — Request Count Exercises

Calculate the expected request count.

**Scenario A**

- Wordlist: 10 entries.
- Marked positions: 2.

**Scenario B**

- Wordlist: 250 entries.
- Marked positions: 4.

**Scenario C**

- Wordlist: 1,000 entries.
- Marked positions: 5.

Show your calculations.

### Task 8 — Save Results

Run:

```bash
ffuf \
  -w values.txt \
  -u 'http://127.0.0.1:8000/search?username=§admin§&role=§viewer§' \
  -mode sniper \
  -o sniper-results.json \
  -of json
```

Answer:

1. Why save results?
2. How can JSON output support later analysis?
3. What information should be included in a test report?

### Task 9 — Write a Sniper Testing Report

Include:

- Target endpoint.
- Testing objective.
- Number of marked positions.
- Wordlist name.
- Wordlist entry count.
- Expected request count.
- FFUF command.
- Execution settings.
- Response observations.
- Verification steps.
- Final interpretation.

Perform all testing within the authorized lab environment.

## 17. Key Takeaways

- Sniper is an independent-position fuzzing mode.
- It uses one wordlist.
- Marked positions are identified with `§...§`.
- Each marked position is tested separately.
- Other positions retain their original template values during each pass.
- Sniper does not generate every possible combination.
- The request count is calculated as wordlist entries multiplied by marked positions.
- Sniper differs from Clusterbomb and Pitchfork in its input strategy.
- It can be used with URLs, HTTP headers, and request bodies.
- Baseline comparison and response verification are essential.
- Testing must remain within an authorized scope.

## 18. Next Lesson

The next lesson explores:

**25 - Matchers and Matcher Logic**

Topics will include:

- Understanding FFUF matchers.
- HTTP status code matching.
- Response size and word count matching.
- Line count and regular expression matching.
- Response-time matching.
- Matcher logic and `-mmode`.
- Practical response identification workflows.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official README](https://github.com/ffuf/ffuf/blob/master/README.md)
- [FFUF Official Wiki — CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Official Source Code](https://github.com/ffuf/ffuf/tree/master/pkg/input)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>