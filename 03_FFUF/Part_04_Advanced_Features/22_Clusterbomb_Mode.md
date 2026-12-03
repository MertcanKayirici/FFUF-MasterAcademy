# 22 - Clusterbomb Mode

> **FFUF Master Academy — Part 04: Advanced Features**

## 1. Introduction

Clusterbomb is one of FFUF's multiple-wordlist operation modes.

It allows testers to combine multiple input sources and generate every possible combination of their entries.

This is particularly useful when testing applications that accept multiple independent input values.

For example, an API endpoint may accept a username and a role:

```json
{
  "username": "USER",
  "role": "ROLE"
}
```

Testing each input independently may not reveal how different combinations behave together.

Clusterbomb solves this problem by systematically generating all possible combinations.

This lesson explores Clusterbomb's execution logic, Cartesian products, request calculations, practical applications, and performance considerations.

All examples use local lab applications or systems explicitly authorized for testing.

## 2. Understanding Clusterbomb Mode

Clusterbomb combines entries from multiple wordlists.

Each entry in the first wordlist is tested against every entry in the second wordlist.

When additional wordlists are provided, their entries are also included in every possible combination.

Consider two wordlists.

`usernames.txt`:

```text
admin
guest
```

`roles.txt`:

```text
viewer
editor
```

Clusterbomb generates:

| Request | Username | Role |
|---|---|---|
| 1 | admin | viewer |
| 2 | admin | editor |
| 3 | guest | viewer |
| 4 | guest | editor |

Every possible username-role combination is tested.

This behavior is known as a Cartesian product.

## 3. Clusterbomb as a Cartesian Product

A Cartesian product is a mathematical operation that produces all possible ordered combinations of elements from multiple sets.

Let:

\[
A=\{admin,guest\}
\]

\[
B=\{viewer,editor\}
\]

The Cartesian product is:

\[
A \times B
\]

Its result is:

\[
\begin{aligned}
A \times B = \{&
(admin,viewer),\\
&(admin,editor),\\
&(guest,viewer),\\
&(guest,editor)
\}
\end{aligned}
\]

The result contains four combinations.

Clusterbomb follows this principle when combining wordlists.

### 3.1 Three Wordlists

Consider three input sources.

`usernames.txt`:

```text
admin
guest
```

`roles.txt`:

```text
viewer
editor
```

`departments.txt`:

```text
sales
engineering
```

The total number of combinations is:

\[
2 \times 2 \times 2=8
\]

Some generated combinations:

| Username | Role | Department |
|---|---|---|
| admin | viewer | sales |
| admin | viewer | engineering |
| admin | editor | sales |
| admin | editor | engineering |
| guest | viewer | sales |
| guest | viewer | engineering |
| guest | editor | sales |
| guest | editor | engineering |

Every possible combination is generated.

## 4. Clusterbomb Syntax

The general syntax is:

```bash
ffuf \
  -w first.txt:FIRST \
  -w second.txt:SECOND \
  -u http://127.0.0.1:8000/FIRST/SECOND \
  -mode clusterbomb
```

Important components:

| Component | Purpose |
|---|---|
| `-w` | Specifies a wordlist |
| `FIRST` | Identifies the first input position |
| `SECOND` | Identifies the second input position |
| `-u` | Specifies the target URL |
| `-mode clusterbomb` | Selects Clusterbomb operation |

Clusterbomb is the default multiple-wordlist mode.

Therefore, explicitly specifying `-mode clusterbomb` is optional, but it makes the intended behavior clear.

## 5. A Basic Clusterbomb Example

Create two files.

`usernames.txt`:

```text
admin
guest
developer
```

`roles.txt`:

```text
viewer
editor
```

Run:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/users/USER/roles/ROLE \
  -mode clusterbomb
```

The generated requests include:

```text
/users/admin/roles/viewer
/users/admin/roles/editor
/users/guest/roles/viewer
/users/guest/roles/editor
/users/developer/roles/viewer
/users/developer/roles/editor
```

Total requests:

\[
3 \times 2=6
\]

## 6. Understanding Execution Order

Clusterbomb processes wordlists in an ordered combination strategy.

The first entry of the first wordlist is combined with every entry in the second wordlist before moving to the next entry in the first wordlist.

For example:

First wordlist:

```text
A
B
```

Second wordlist:

```text
1
2
3
```

Execution order:

```text
A + 1
A + 2
A + 3
B + 1
B + 2
B + 3
```

This behavior becomes especially important when analyzing execution progress and estimating request volume.

## 7. Calculating the Number of Requests

The total number of Clusterbomb combinations is calculated by multiplying the number of entries in every active input source.

For \(k\) wordlists:

\[
R=N_1 \times N_2 \times \cdots \times N_k
\]

Where:

- \(R\) is the total number of combinations.
- \(N_1\) is the number of entries in the first wordlist.
- \(N_2\) is the number of entries in the second wordlist.
- \(N_k\) is the number of entries in the final wordlist.

### 7.1 Example: Two Wordlists

- Wordlist A: 10 entries.
- Wordlist B: 20 entries.

\[
R=10 \times 20=200
\]

Total: 200 requests.

### 7.2 Example: Three Wordlists

- Wordlist A: 10 entries.
- Wordlist B: 20 entries.
- Wordlist C: 5 entries.

\[
R=10 \times 20 \times 5
\]

\[
R=1000
\]

Total: 1,000 requests.

### 7.3 Example: Larger Wordlists

- Wordlist A: 100 entries.
- Wordlist B: 500 entries.
- Wordlist C: 50 entries.

\[
R=100 \times 500 \times 50
\]

\[
R=2,500,000
\]

Total: 2.5 million combinations.

This demonstrates why request estimation is essential before execution.

## 8. Clusterbomb with JSON Request Bodies

Clusterbomb can be used with JSON request bodies.

Consider an API that accepts:

```json
{
  "username": "USER",
  "role": "ROLE"
}
```

Create the wordlists:

`usernames.txt`:

```text
admin
guest
developer
```

`roles.txt`:

```text
viewer
editor
```

Command:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/api/users \
  -H "Content-Type: application/json" \
  -d '{"username":"USER","role":"ROLE"}' \
  -mode clusterbomb
```

FFUF inserts the selected values into the corresponding JSON properties.

The resulting requests cover all username-role combinations.

Use an isolated API with disposable test data.

## 9. Clusterbomb with Multiple Request Positions

Wordlist inputs can be placed in different parts of an HTTP request.

For example:

```bash
ffuf \
  -w hosts.txt:HOST \
  -w paths.txt:PATH \
  -u http://127.0.0.1:8000/PATH \
  -H "X-Test-Host: HOST" \
  -mode clusterbomb
```

This example combines:

- A candidate value in a custom HTTP header.
- A candidate path in the URL.

Each combination produces a different request.

The same concept can be applied to request bodies and other supported fuzzing positions.

## 10. Clusterbomb and Response Analysis

Generating combinations is only the first part of the testing process.

The responses must also be analyzed.

Useful response characteristics include:

- HTTP status code.
- Response size.
- Response word count.
- Response line count.
- Response headers.
- Response time.
- Response body content.

Example:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/api/users/USER/ROLE \
  -mode clusterbomb \
  -mc all
```

The `-mc all` option allows all HTTP status codes to be considered by the matcher.

### 10.1 Filtering Responses

Use `-fc` to filter status codes:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/api/users/USER/ROLE \
  -mode clusterbomb \
  -fc 404
```

Use `-fs` to filter response sizes:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/api/users/USER/ROLE \
  -mode clusterbomb \
  -fs 120
```

Filtering should be based on a known baseline.

A response that differs from the baseline is worth investigating, but it is not automatically a security finding.

## 11. Clusterbomb vs Pitchfork

Both modes support multiple wordlists, but they generate different combinations.

Consider:

`usernames.txt`:

```text
admin
guest
developer
```

`roles.txt`:

```text
viewer
editor
manager
```

### Clusterbomb

```text
admin + viewer
admin + editor
admin + manager
guest + viewer
guest + editor
guest + manager
developer + viewer
developer + editor
developer + manager
```

Total:

\[
3 \times 3=9
\]

### Pitchfork

```text
admin + viewer
guest + editor
developer + manager
```

Total:

\[
\max(3,3)=3
\]

| Property | Clusterbomb | Pitchfork |
|---|---|---|
| Combination strategy | Every possible combination | Corresponding entries |
| Request count | Product of wordlist sizes | Largest wordlist size |
| Input relationship | Independent combinations | Position-based pairs |
| Typical use | Exhaustive combination testing | Aligned input testing |

Clusterbomb is useful when all combinations matter.

Pitchfork is useful when entries already correspond to one another.

## 12. Performance and Request Management

Large Clusterbomb operations can generate substantial traffic.

For example:

```text
Wordlist A: 1,000 entries
Wordlist B: 1,000 entries
Wordlist C: 100 entries
```

The total request count is:

\[
1000 \times 1000 \times 100=100,000,000
\]

This is 100 million combinations.

Before executing a large operation, consider:

1. Whether every combination is necessary.
2. Whether the wordlists contain duplicate entries.
3. Whether the target can handle the request volume.
4. Whether a smaller representative dataset is sufficient.
5. Whether execution limits are required.

### 12.1 Controlling Concurrency

Use `-t` to control the number of concurrent threads.

Example:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/api/users/USER/ROLE \
  -mode clusterbomb \
  -t 10
```

### 12.2 Controlling Request Rate

Use `-rate` to limit the maximum requests per second.

Example:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/api/users/USER/ROLE \
  -mode clusterbomb \
  -rate 20
```

### 12.3 Combining Execution Limits

Example:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/api/users/USER/ROLE \
  -mode clusterbomb \
  -t 10 \
  -rate 20 \
  -timeout 10
```

These options help manage execution, but they do not reduce the total number of combinations.

## 13. Saving Clusterbomb Results

FFUF can save results to a file.

Example:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/api/users/USER/ROLE \
  -mode clusterbomb \
  -o clusterbomb-results.json \
  -of json
```

The JSON output can be reviewed later or processed by another tool.

You can also use other supported output formats:

```bash
-of csv
```

```bash
-of html
```

```bash
-of md
```

Choose a format that fits the analysis workflow.

## 14. Common Clusterbomb Mistakes

### 14.1 Underestimating the Request Count

Clusterbomb multiplies the sizes of all active wordlists.

Always calculate the expected number of combinations before execution.

### 14.2 Using Incorrect Keyword Names

Each wordlist should use a distinct keyword when representing a different input position.

Correct:

```bash
-w usernames.txt:USER
-w roles.txt:ROLE
```

### 14.3 Forgetting to Place Keywords in the Request

Defining a wordlist does not automatically mean its values will appear in the intended request location.

Make sure each keyword is used where it should be substituted.

### 14.4 Choosing Clusterbomb When Pitchfork Is More Appropriate

If two wordlists contain corresponding values, Clusterbomb may generate unnecessary combinations.

Understand the relationship between the input sources before selecting the mode.

### 14.5 Ignoring Duplicate Entries

Duplicate values can create repeated combinations and unnecessary requests.

Clean and validate wordlists before running large operations.

### 14.6 Ignoring Response Baselines

A large number of responses may look similar.

Establish normal response behavior first and use appropriate matchers and filters.

### 14.7 Using Large Wordlists Without Execution Limits

Uncontrolled request volume can overload even a local lab service.

Use reasonable concurrency and rate limits.

## 15. Structured Clusterbomb Workflow

Use this process when preparing a Clusterbomb operation.

### Stage 1 — Define the Objective

Identify what the test should evaluate.

Example:

```text
Test username and role combinations.
```

### Stage 2 — Identify Input Positions

Determine which parts of the request will change.

Example:

```text
USER
ROLE
```

### Stage 3 — Prepare Wordlists

Create separate wordlists for each position.

### Stage 4 — Count Entries

Determine the number of entries in each wordlist.

### Stage 5 — Calculate the Request Count

Use:

\[
R=N_1 \times N_2 \times \cdots \times N_k
\]

### Stage 6 — Establish a Baseline

Send a normal request and record the expected response.

### Stage 7 — Configure FFUF

Define the wordlists, named keywords, request positions, and Clusterbomb mode.

### Stage 8 — Configure Execution Limits

Choose reasonable thread counts, request rates, and timeouts.

### Stage 9 — Execute the Test

Run the operation against the authorized target.

### Stage 10 — Analyze Results

Compare response codes, sizes, headers, and bodies.

### Stage 11 — Verify Interesting Results

Repeat selected requests using a smaller input set or a manual HTTP client.

### Stage 12 — Document Findings

Record the input sources, expected request count, command, results, and interpretation.

## 16. Practical Lab

Use a local test API that you control.

The lab should provide an endpoint accepting two independent input values.

Example:

```text
http://127.0.0.1:8000/api/users/USER/ROLE
```

### Task 1 — Create the Wordlists

Create `usernames.txt`:

```text
admin
guest
developer
```

Create `roles.txt`:

```text
viewer
editor
manager
```

Answer:

1. How many entries are in each wordlist?
2. Why should each input source have a separate file?
3. What is the purpose of named keywords?

### Task 2 — Run a Basic Clusterbomb Operation

Execute:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/api/users/USER/ROLE \
  -mode clusterbomb
```

Answer:

1. How many combinations should be generated?
2. Which value changes first?
3. Why is every combination tested?

### Task 3 — Calculate Three-Wordlist Combinations

Create a third wordlist.

`departments.txt`:

```text
sales
engineering
support
```

Run:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -w departments.txt:DEPARTMENT \
  -u http://127.0.0.1:8000/api/users/USER/ROLE/DEPARTMENT \
  -mode clusterbomb
```

Answer:

1. How many total combinations are generated?
2. What happens when another wordlist is added?
3. Why can Clusterbomb become expensive with large inputs?

### Task 4 — Test a JSON Request

Run:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/api/users \
  -H "Content-Type: application/json" \
  -d '{"username":"USER","role":"ROLE"}' \
  -mode clusterbomb
```

Answer:

1. Where are the input values inserted?
2. Why is the Content-Type header required?
3. How would you identify different responses?

### Task 5 — Calculate Large Request Counts

Calculate the expected number of requests.

**Scenario A**

- Wordlist A: 10 entries.
- Wordlist B: 20 entries.

**Scenario B**

- Wordlist A: 100 entries.
- Wordlist B: 50 entries.
- Wordlist C: 10 entries.

**Scenario C**

- Wordlist A: 1,000 entries.
- Wordlist B: 1,000 entries.
- Wordlist C: 100 entries.

For each scenario, write the formula and result.

### Task 6 — Compare Clusterbomb and Pitchfork

Run the same two wordlists using both modes.

Record:

| Observation | Clusterbomb | Pitchfork |
|---|---|---|
| Total requests | | |
| First combination | | |
| Last combination | | |
| Combination strategy | | |

Explain when each mode is appropriate.

### Task 7 — Apply Execution Limits

Run a controlled operation using:

```bash
-t 5
-rate 10
-timeout 10
```

Answer:

1. What does `-t` control?
2. What does `-rate` control?
3. What does `-timeout` control?
4. Do these settings change the total number of combinations?

### Task 8 — Save and Review Results

Run:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/api/users/USER/ROLE \
  -mode clusterbomb \
  -o clusterbomb-results.json \
  -of json
```

Answer:

1. Where are results saved?
2. Why is JSON output useful?
3. How can saved results support later analysis?

### Task 9 — Write a Clusterbomb Testing Report

Include:

- Target endpoint.
- Testing objective.
- Input positions.
- Wordlist names.
- Wordlist entry counts.
- Expected request count.
- FFUF command.
- Execution limits.
- Response observations.
- Interesting combinations.
- Verification steps.
- Final interpretation.

Keep all operations within the authorized lab environment.

## 17. Key Takeaways

- Clusterbomb is FFUF's default multiple-wordlist operation mode.
- It generates every possible combination of active input sources.
- Its behavior follows the Cartesian product principle.
- Named keywords map wordlists to request positions.
- The total request count is the product of all wordlist sizes.
- Adding another wordlist can increase request volume significantly.
- Clusterbomb works with URL paths, headers, and request bodies.
- Response analysis is necessary after generating combinations.
- Matchers and filters help organize results.
- Concurrency and rate limits help control execution.
- Saving results makes later analysis easier.
- Pitchfork is more appropriate when input entries correspond by position.

## 18. Next Lesson

The next lesson explores:

**23 - Pitchfork Mode**

Topics will include:

- Lockstep input processing.
- Position-based wordlist pairing.
- Different wordlist lengths.
- Request-count calculations.
- Clusterbomb and Pitchfork comparisons.
- Practical Pitchfork workflows.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki — Multiple Wordlists](https://github.com/ffuf/ffuf/wiki)
- [FFUF Official Wiki — CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Input Processing Source Code](https://github.com/ffuf/ffuf/blob/master/pkg/input/input.go)
- [Cartesian Product — Mathematics](https://en.wikipedia.org/wiki/Cartesian_product)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>