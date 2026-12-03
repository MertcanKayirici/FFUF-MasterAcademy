# 23 - Pitchfork Mode

> **FFUF Master Academy — Part 04: Advanced Features**

## 1. Introduction

Pitchfork is one of FFUF's multiple-wordlist operation modes.

Unlike Clusterbomb, which generates every possible combination, Pitchfork processes entries from multiple wordlists together according to their positions.

This behavior is commonly described as lockstep processing.

For example, consider two wordlists:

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

Pitchfork pairs the entries by their position:

| Position | Username | Role |
|---|---|---|
| 1 | admin | viewer |
| 2 | guest | editor |
| 3 | developer | manager |

Only three requests are generated.

This lesson explores Pitchfork's execution logic, wordlist pairing, request calculations, practical applications, and differences from Clusterbomb.

All examples use local lab applications or systems explicitly authorized for testing.

## 2. Understanding Pitchfork Mode

Pitchfork processes multiple wordlists in parallel.

Each wordlist contributes one entry to a request at the same position.

Consider:

`users.txt`:

```text
user1
user2
user3
```

`passwords.txt`:

```text
pass1
pass2
pass3
```

Pitchfork generates:

```text
user1 + pass1
user2 + pass2
user3 + pass3
```

It does not generate every possible username-password combination.

The relationship between entries is determined by their positions in the wordlists.

## 3. Pitchfork Syntax

The general syntax is:

```bash
ffuf \
  -w first.txt:FIRST \
  -w second.txt:SECOND \
  -u http://127.0.0.1:8000/FIRST/SECOND \
  -mode pitchfork
```

Important components:

| Component | Purpose |
|---|---|
| `-w` | Defines a wordlist |
| `FIRST` | First input keyword |
| `SECOND` | Second input keyword |
| `-u` | Defines the target URL |
| `-mode pitchfork` | Selects Pitchfork mode |

Named keywords map each wordlist to its corresponding input position.

## 4. Basic Pitchfork Example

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
manager
```

Run:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/users/USER/roles/ROLE \
  -mode pitchfork
```

The generated requests are:

```text
/users/admin/roles/viewer
/users/guest/roles/editor
/users/developer/roles/manager
```

Total requests:

\[
R=3
\]

Each request uses entries from the same wordlist position.

## 5. Understanding Lockstep Processing

Lockstep processing means that multiple input sources advance together.

Consider:

`cities.txt`:

```text
London
Paris
Tokyo
```

`countries.txt`:

```text
UK
France
Japan
```

The generated pairs are:

| Position | City | Country |
|---|---|---|
| 1 | London | UK |
| 2 | Paris | France |
| 3 | Tokyo | Japan |

This is useful when the entries in separate wordlists already have a meaningful relationship.

Pitchfork does not determine whether the pairs are logically correct.

The tester must prepare corresponding entries in the intended order.

## 6. Pitchfork with Different Wordlist Lengths

Pitchfork supports wordlists with different numbers of entries.

When wordlists have different lengths, the shorter wordlist cycles through its entries.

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
```

Generated pairs:

| Position | Username | Role |
|---|---|---|
| 1 | admin | viewer |
| 2 | guest | editor |
| 3 | developer | viewer |

The role wordlist starts again after its final entry.

The total number of requests is determined by the longest wordlist.

\[
R=\max(N_1,N_2,\ldots,N_k)
\]

For this example:

\[
R=\max(3,2)=3
\]

Total: three requests.

**Important:** Cycling a shorter wordlist can create combinations that were not intended by the original dataset. Make sure the wordlists are designed for this behavior.

## 7. Calculating Pitchfork Request Counts

The request count depends on the largest wordlist.

For \(k\) wordlists:

\[
R=\max(N_1,N_2,\ldots,N_k)
\]

Where:

- \(R\) is the total number of requests.
- \(N_1\) is the first wordlist size.
- \(N_2\) is the second wordlist size.
- \(N_k\) is the final wordlist size.

### 7.1 Two Wordlists

- Wordlist A: 10 entries.
- Wordlist B: 20 entries.

\[
R=\max(10,20)=20
\]

Total: 20 requests.

### 7.2 Three Wordlists

- Wordlist A: 10 entries.
- Wordlist B: 20 entries.
- Wordlist C: 5 entries.

\[
R=\max(10,20,5)=20
\]

Total: 20 requests.

### 7.3 Equal-Length Wordlists

- Wordlist A: 100 entries.
- Wordlist B: 100 entries.
- Wordlist C: 100 entries.

\[
R=\max(100,100,100)=100
\]

Total: 100 requests.

Unlike Clusterbomb, Pitchfork does not multiply the wordlist sizes.

## 8. Pitchfork with JSON Request Bodies

Pitchfork can be used with JSON request bodies.

Consider an API request:

```json
{
  "username": "USER",
  "department": "DEPARTMENT"
}
```

Create `usernames.txt`:

```text
admin
guest
developer
```

Create `departments.txt`:

```text
sales
support
engineering
```

Command:

```bash
ffuf \
  -w usernames.txt:USER \
  -w departments.txt:DEPARTMENT \
  -u http://127.0.0.1:8000/api/users \
  -H "Content-Type: application/json" \
  -d '{"username":"USER","department":"DEPARTMENT"}' \
  -mode pitchfork
```

The generated requests pair corresponding usernames and departments.

Example:

```json
{"username":"admin","department":"sales"}
```

```json
{"username":"guest","department":"support"}
```

```json
{"username":"developer","department":"engineering"}
```

This approach is useful when testing structured input datasets.

Use a local API and disposable test records.

## 9. Pitchfork with HTTP Headers

Named keywords can also be used in HTTP headers.

Example:

```bash
ffuf \
  -w clients.txt:CLIENT \
  -w environments.txt:ENV \
  -u http://127.0.0.1:8000/api/status \
  -H "X-Test-Client: CLIENT" \
  -H "X-Test-Environment: ENV" \
  -mode pitchfork
```

Each request uses corresponding entries from both wordlists.

Possible pairs:

| Client | Environment |
|---|---|
| desktop | development |
| mobile | testing |
| tablet | staging |

This is useful for controlled testing of application behavior under different header configurations.

## 10. Pitchfork vs Clusterbomb

Both modes support multiple wordlists, but their combination strategies are different.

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

### 10.1 Clusterbomb

Clusterbomb generates every possible combination:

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

### 10.2 Pitchfork

Pitchfork pairs entries by position:

```text
admin + viewer
guest + editor
developer + manager
```

Total:

\[
\max(3,3)=3
\]

### 10.3 Comparison

| Property | Clusterbomb | Pitchfork |
|---|---|---|
| Processing | Every combination | Position-based pairing |
| Request count | Product of list sizes | Largest list size |
| Input relationship | Independent combinations | Corresponding entries |
| Shorter lists | All entries participate in combinations | Cycle through entries |
| Typical use | Exhaustive combination testing | Aligned dataset testing |

Choose the mode according to the relationship between the input sources.

## 11. Practical Applications

Pitchfork is particularly useful when input sources contain corresponding data.

### 11.1 Testing Paired Test Accounts

A controlled lab may contain predefined test accounts.

`usernames.txt`:

```text
test-user-1
test-user-2
test-user-3
```

`test-roles.txt`:

```text
viewer
editor
manager
```

The corresponding entries can be tested together against a local authorization test endpoint.

Use only synthetic test accounts and credentials.

### 11.2 Testing Regional Configurations

Consider:

`regions.txt`:

```text
eu
us
asia
```

`locales.txt`:

```text
en-GB
en-US
ja-JP
```

Pitchfork pairs each region with its intended locale.

### 11.3 Testing Version and Configuration Pairs

Consider:

`versions.txt`:

```text
v1
v2
v3
```

`configurations.txt`:

```text
legacy
standard
experimental
```

The wordlists can be paired to test predefined configurations in an isolated application.

## 12. Performance Considerations

Pitchfork generally produces fewer requests than Clusterbomb when several wordlists contain many entries.

Example:

```text
Wordlist A: 1,000 entries
Wordlist B: 500 entries
Wordlist C: 100 entries
```

Pitchfork:

\[
R=\max(1000,500,100)=1000
\]

Clusterbomb:

\[
R=1000 \times 500 \times 100
\]

\[
R=50,000,000
\]

The difference is substantial.

However, fewer requests do not necessarily mean better test coverage.

Pitchfork only tests the position-based pairs it generates.

### 12.1 Controlling Execution

Use `-t` to control concurrency:

```bash
-t 10
```

Use `-rate` to limit requests per second:

```bash
-rate 20
```

Use `-timeout` to control the request timeout:

```bash
-timeout 10
```

Example:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/api/users/USER/ROLE \
  -mode pitchfork \
  -t 10 \
  -rate 20 \
  -timeout 10
```

Use conservative settings when working with shared lab infrastructure.

## 13. Response Analysis

After execution, analyze the generated responses.

Useful characteristics include:

- HTTP status code.
- Response size.
- Response word count.
- Response line count.
- Response headers.
- Response time.
- Response content.

Example:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/api/users/USER/ROLE \
  -mode pitchfork \
  -mc all
```

### 13.1 Filtering Responses

Exclude 404 responses:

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
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/api/users/USER/ROLE \
  -mode pitchfork \
  -mc all \
  -fc 404
```

Filtering should be based on baseline observations.

A different response is an observation that requires investigation, not automatic proof of a vulnerability.

## 14. Saving Pitchfork Results

FFUF supports saving results in different formats.

Example:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/api/users/USER/ROLE \
  -mode pitchfork \
  -o pitchfork-results.json \
  -of json
```

Other supported formats include:

```bash
-of csv
```

```bash
-of html
```

```bash
-of md
```

Saved output can be used for comparison, reporting, and later analysis.

## 15. Common Pitchfork Mistakes

### 15.1 Assuming Pitchfork Tests Every Combination

Pitchfork does not generate a Cartesian product.

It pairs entries according to their positions.

### 15.2 Forgetting Wordlist Order

The relationship between entries depends on their order.

Incorrectly ordered wordlists may produce meaningless combinations.

### 15.3 Ignoring Different Wordlist Lengths

Shorter wordlists cycle through their entries.

This behavior can create repeated values.

### 15.4 Using Pitchfork for Independent Exhaustive Testing

If every possible combination must be tested, Clusterbomb is generally the appropriate mode.

### 15.5 Confusing Request Count Formulas

Clusterbomb:

\[
R=N_1 \times N_2 \times \cdots \times N_k
\]

Pitchfork:

\[
R=\max(N_1,N_2,\ldots,N_k)
\]

These formulas describe different execution strategies.

### 15.6 Ignoring Baseline Responses

Always establish normal application behavior before interpreting results.

### 15.7 Using Production Data for Experiments

Do not use state-changing operations against real user records without explicit authorization and a controlled plan.

## 16. Structured Pitchfork Workflow

Follow this process when preparing a Pitchfork operation.

### Stage 1 — Define the Testing Objective

Identify the values that need to be tested together.

### Stage 2 — Identify Input Positions

Determine where each input source will be inserted.

### Stage 3 — Prepare Corresponding Wordlists

Organize entries so that values at matching positions belong together.

### Stage 4 — Inspect Wordlist Lengths

Determine the number of entries in each file.

### Stage 5 — Estimate Request Count

Use:

\[
R=\max(N_1,N_2,\ldots,N_k)
\]

### Stage 6 — Establish a Baseline

Send a normal request and record its behavior.

### Stage 7 — Configure FFUF

Use named keywords and explicitly select Pitchfork mode.

### Stage 8 — Configure Execution Limits

Choose appropriate concurrency, rate limits, and timeouts.

### Stage 9 — Execute the Test

Run the operation against the authorized lab target.

### Stage 10 — Analyze Results

Compare status codes, response sizes, headers, and bodies.

### Stage 11 — Verify Interesting Results

Manually verify selected requests.

### Stage 12 — Document Findings

Record the wordlists, entry relationships, request count, command, and observations.

## 17. Practical Lab

Use a local application that accepts two independent input values.

Example endpoint:

```text
http://127.0.0.1:8000/api/users/USER/ROLE
```

### Task 1 — Create Two Wordlists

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

1. How many entries exist in each file?
2. Why should entries be ordered carefully?
3. What does lockstep processing mean?

### Task 2 — Run Pitchfork

Execute:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/api/users/USER/ROLE \
  -mode pitchfork
```

Answer:

1. How many requests should be generated?
2. Which username is paired with viewer?
3. Which role is paired with developer?
4. Why are the entries paired by position?

### Task 3 — Test Different Wordlist Lengths

Change `roles.txt` to:

```text
viewer
editor
```

Run the same command.

Answer:

1. How many requests are generated?
2. Which role is used for the third request?
3. Why does the shorter wordlist cycle?

### Task 4 — Test Three Wordlists

Create `departments.txt`:

```text
sales
support
engineering
```

Run:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -w departments.txt:DEPARTMENT \
  -u http://127.0.0.1:8000/api/users/USER/ROLE/DEPARTMENT \
  -mode pitchfork
```

Answer:

1. How many requests are generated?
2. Which wordlist determines the request count?
3. What happens if one wordlist contains fewer entries?

### Task 5 — Test JSON Inputs

Run:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/api/users \
  -H "Content-Type: application/json" \
  -d '{"username":"USER","role":"ROLE"}' \
  -mode pitchfork
```

Answer:

1. Where are the input values inserted?
2. How are the values paired?
3. How would you verify the resulting requests?

### Task 6 — Compare Pitchfork and Clusterbomb

Use the same two wordlists in both modes.

Complete:

| Property | Clusterbomb | Pitchfork |
|---|---|---|
| Combination strategy | | |
| Request count | | |
| First generated pair | | |
| Last generated pair | | |
| Best use case | | |

Explain why the two modes produce different results.

### Task 7 — Calculate Request Counts

Calculate the expected request count for each scenario.

**Scenario A**

- Wordlist A: 5 entries.
- Wordlist B: 10 entries.
- Mode: Pitchfork.

**Scenario B**

- Wordlist A: 100 entries.
- Wordlist B: 50 entries.
- Wordlist C: 25 entries.
- Mode: Pitchfork.

**Scenario C**

- Wordlist A: 1,000 entries.
- Wordlist B: 1,000 entries.
- Wordlist C: 100 entries.
- Mode: Pitchfork.

Write the formula and result for each scenario.

### Task 8 — Save and Analyze Results

Run:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/api/users/USER/ROLE \
  -mode pitchfork \
  -o pitchfork-results.json \
  -of json
```

Answer:

1. What is the purpose of JSON output?
2. Why should results be saved?
3. How can the output support later analysis?

### Task 9 — Write a Pitchfork Testing Report

Include:

- Target endpoint.
- Testing objective.
- Input positions.
- Wordlist names.
- Entry counts.
- Entry relationships.
- Expected request count.
- FFUF command.
- Execution settings.
- Response observations.
- Verification steps.
- Final interpretation.

Perform all testing within the authorized lab environment.

## 18. Key Takeaways

- Pitchfork is a multiple-wordlist operation mode.
- It processes input sources in lockstep.
- Entries are paired according to their positions.
- It does not generate every possible combination.
- The total request count is determined by the longest wordlist.
- Shorter wordlists cycle through their entries.
- Named keywords identify individual input positions.
- Pitchfork works with URL paths, headers, and request bodies.
- Wordlist ordering is important for meaningful results.
- Clusterbomb is more appropriate for exhaustive combination testing.
- Request counts should be estimated before execution.
- Response analysis and baseline comparison remain essential.

## 19. Next Lesson

The next lesson explores:

**24 - Sniper Mode**

Topics will include:

- Understanding marked fuzzing positions.
- Testing positions independently.
- Sniper execution behavior.
- Request-count calculations.
- Comparing Sniper with Clusterbomb and Pitchfork.
- Practical Sniper workflows.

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