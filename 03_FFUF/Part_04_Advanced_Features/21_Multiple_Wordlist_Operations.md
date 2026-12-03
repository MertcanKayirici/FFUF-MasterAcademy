# 21 - Multiple Wordlist Operations

> **FFUF Master Academy — Part 04: Advanced Features**

## 1. Introduction

Many web fuzzing tasks require testing more than one input value at a time.

For example, an API endpoint may accept a username and a role:

```json
{
  "username": "admin",
  "role": "viewer"
}
```

Testing only usernames may not reveal how the application behaves with different role values.

Multiple wordlist operations allow FFUF to combine input sources and test several fuzzing positions within a single execution.

FFUF supports named keywords, multiple wordlists, and different input combination strategies.

These capabilities provide the foundation for three important modes:

- Clusterbomb
- Pitchfork
- Sniper

This lesson explains how multiple wordlists work, how input positions are mapped, and how FFUF combines candidate values.

All examples use local lab applications or systems explicitly authorized for testing.

## 2. Understanding Multiple Wordlists

A traditional FFUF command uses one wordlist:

```bash
ffuf \
  -w usernames.txt \
  -u http://127.0.0.1:8000/users/FUZZ
```

FFUF replaces `FUZZ` with each entry from `usernames.txt`.

Example wordlist:

```text
admin
guest
test
```

Generated paths:

```text
/users/admin
/users/guest
/users/test
```

However, some requests contain multiple independent input positions.

Consider:

```text
http://127.0.0.1:8000/users/FUZZ/roles/FUZZ
```

This request contains two positions that need separate input sources.

Multiple wordlists allow each position to receive its own candidates.

## 3. Understanding Named FUZZ Keywords

FFUF supports named keywords for identifying different input positions.

The general syntax is:

```text
-w wordlist.txt:KEYWORD
```

Example:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/users/USER/roles/ROLE
```

Here:

- `USER` represents the username input position.
- `ROLE` represents the role input position.
- `usernames.txt` supplies username candidates.
- `roles.txt` supplies role candidates.

Named keywords make complex requests easier to understand.

### 3.1 Why Named Keywords Matter

Consider a request containing several inputs:

```http
POST /api/users HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json

{
  "username": "USER",
  "email": "EMAIL",
  "role": "ROLE"
}
```

Each keyword can be associated with a different wordlist.

This makes it possible to test multiple request components without manually editing the request for every candidate.

## 4. Defining Multiple Wordlists

Use multiple `-w` options to provide separate input sources.

Example files:

`usernames.txt`

```text
admin
guest
developer
```

`roles.txt`

```text
viewer
editor
manager
```

Command:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/users/USER/roles/ROLE
```

FFUF now has two input sources.

The way these sources are combined depends on the selected input mode.

## 5. Input Combination Strategies

FFUF provides different strategies for combining multiple wordlists.

| Mode | Behavior |
|---|---|
| Clusterbomb | Tests every possible combination |
| Pitchfork | Processes corresponding entries together |
| Sniper | Tests input positions separately |

The selected mode affects the number and structure of generated requests.

The default behavior for multiple wordlists is Clusterbomb.

You can explicitly select a mode with:

```bash
-mode clusterbomb
```

or:

```bash
-mode pitchfork
```

or:

```bash
-mode sniper
```

Each mode is explored in detail in the following lessons.

## 6. Clusterbomb Input Structure

Clusterbomb generates every possible combination of the supplied wordlists.

Consider:

`usernames.txt`

```text
admin
guest
```

`roles.txt`

```text
viewer
editor
```

The resulting combinations are:

| Username | Role |
|---|---|
| admin | viewer |
| admin | editor |
| guest | viewer |
| guest | editor |

Total requests:

\[
2 \times 2 = 4
\]

Command:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/users/USER/roles/ROLE \
  -mode clusterbomb
```

Clusterbomb is useful when every combination needs to be evaluated.

However, the number of requests grows quickly as wordlists become larger.

## 7. Pitchfork Input Structure

Pitchfork processes entries from multiple wordlists in corresponding positions.

Consider:

`usernames.txt`

```text
admin
guest
developer
```

`roles.txt`

```text
viewer
editor
manager
```

The generated pairs are:

| Username | Role |
|---|---|
| admin | viewer |
| guest | editor |
| developer | manager |

Total requests:

\[
\max(3,3)=3
\]

Command:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/users/USER/roles/ROLE \
  -mode pitchfork
```

Pitchfork is useful when entries in different wordlists are intended to correspond to one another.

If the wordlists have different lengths, the shorter input cycles through its entries.

For example:

`usernames.txt`

```text
admin
guest
developer
```

`roles.txt`

```text
viewer
editor
```

The generated pairs are:

| Username | Role |
|---|---|
| admin | viewer |
| guest | editor |
| developer | viewer |

The total number of requests is determined by the longest wordlist.

## 8. Sniper Input Structure

Sniper tests marked input positions separately.

Instead of generating every combination, it uses one wordlist against one marked position at a time while keeping the other marked positions at their configured baseline values.

Example request:

```text
http://127.0.0.1:8000/users/§USER§/roles/§ROLE§
```

Command:

```bash
ffuf \
  -w test-values.txt \
  -u http://127.0.0.1:8000/users/§USER§/roles/§ROLE§ \
  -mode sniper
```

Sniper is useful for isolating the effect of individual input positions.

It does not support the same custom named-wordlist keyword mapping used by Clusterbomb and Pitchfork.

Use the Sniper syntax and behavior supported by the installed FFUF version.

The dedicated Sniper lesson explains this mode in more detail.

## 9. Multiple Wordlists in JSON Requests

Multiple wordlists are not limited to URL paths.

They can also be used in request bodies.

Consider this JSON request:

```json
{
  "username": "USER",
  "role": "ROLE"
}
```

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

The input sources are inserted into separate JSON properties.

The selected mode determines how their values are combined.

## 10. Multiple Wordlists in HTTP Headers

Named keywords can also be placed inside HTTP headers.

Example:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/api/profile \
  -H "X-Test-User: USER" \
  -H "X-Test-Role: ROLE"
```

This example tests different header values.

The same principles apply:

- Each named keyword identifies an input position.
- Each wordlist supplies candidate values.
- The selected mode controls input combination.

Only test headers and authentication-related behavior within an authorized environment.

## 11. Calculating the Number of Requests

Understanding request counts is important before running large fuzzing operations.

Let:

- \(N_1\) represent the number of entries in the first wordlist.
- \(N_2\) represent the number of entries in the second wordlist.
- \(N_3\) represent the number of entries in the third wordlist.

### 11.1 Clusterbomb

Clusterbomb generates all combinations.

For three wordlists:

\[
R=N_1 \times N_2 \times N_3
\]

Example:

- Wordlist 1: 10 entries
- Wordlist 2: 20 entries
- Wordlist 3: 5 entries

\[
R=10 \times 20 \times 5=1000
\]

Total: 1,000 requests.

### 11.2 Pitchfork

Pitchfork processes corresponding positions.

For multiple wordlists:

\[
R=\max(N_1,N_2,\ldots,N_k)
\]

Example:

- Wordlist 1: 10 entries
- Wordlist 2: 20 entries
- Wordlist 3: 5 entries

\[
R=\max(10,20,5)=20
\]

Total: 20 requests.

Shorter wordlists cycle through their entries.

### 11.3 Sniper

Sniper tests each marked position separately using the supplied wordlist.

For one wordlist containing \(N\) entries and \(P\) marked positions:

\[
R=N \times P
\]

Example:

- Wordlist entries: 100
- Marked positions: 3

\[
R=100 \times 3=300
\]

Total: 300 requests.

This calculation assumes the same wordlist is used for each marked position.

## 12. Choosing the Correct Mode

The correct mode depends on the testing objective.

| Situation | Recommended Mode |
|---|---|
| Test every username-role combination | Clusterbomb |
| Pair corresponding usernames and roles | Pitchfork |
| Isolate individual input positions | Sniper |
| Test multiple independent JSON properties | Clusterbomb or Pitchfork |
| Reduce combinations when inputs are aligned | Pitchfork |
| Analyze each marked position separately | Sniper |

Do not select a mode only because it generates fewer requests.

The mode must match the relationship between the input sources.

## 13. Performance Considerations

Multiple wordlists can produce large request volumes.

Before starting an operation, estimate the total number of requests.

For example:

```text
Wordlist A: 1,000 entries
Wordlist B: 500 entries
```

Clusterbomb:

\[
1000 \times 500=500000
\]

Pitchfork:

\[
\max(1000,500)=1000
\]

The difference is substantial.

FFUF provides options for controlling execution:

| Option | Purpose |
|---|---|
| `-t` | Number of concurrent threads |
| `-rate` | Maximum requests per second |
| `-p` | Delay between requests |
| `-timeout` | Request timeout |
| `-maxtime` | Maximum execution time |
| `-maxtime-job` | Maximum time for an individual job |

Example:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/users/USER/roles/ROLE \
  -mode clusterbomb \
  -t 10 \
  -rate 20
```

Use conservative limits in shared or sensitive lab environments.

## 14. Common Mistakes

### 14.1 Reusing the Same Keyword

Incorrect:

```bash
-w usernames.txt:FUZZ
-w roles.txt:FUZZ
```

Both input sources use the same keyword.

Use distinct names when each source represents a separate position.

Correct:

```bash
-w usernames.txt:USER
-w roles.txt:ROLE
```

### 14.2 Choosing the Wrong Mode

Clusterbomb and Pitchfork produce different combinations.

Selecting the wrong mode can produce unintended test cases or an unnecessarily large request count.

### 14.3 Ignoring Wordlist Lengths

Pitchfork cycles shorter wordlists.

Do not assume that every wordlist must have the same number of entries.

### 14.4 Underestimating Clusterbomb

The number of requests is multiplicative.

A few large wordlists can produce hundreds of thousands of combinations.

### 14.5 Using Named Keywords with Sniper

Sniper uses marked positions rather than the same named-keyword mapping used by Clusterbomb and Pitchfork.

Use the appropriate syntax for the selected mode.

### 14.6 Forgetting the Baseline

Before fuzzing multiple inputs, establish the expected response.

Otherwise, it becomes difficult to distinguish meaningful changes from normal application behavior.

## 15. Structured Multiple Wordlist Workflow

Use the following process when preparing a multiple-wordlist operation.

### Stage 1 — Identify Input Positions

Determine which parts of the request will change.

Example:

```json
{
  "username": "USER",
  "role": "ROLE"
}
```

### Stage 2 — Prepare Wordlists

Create a separate wordlist for each input position.

### Stage 3 — Select the Combination Strategy

Choose:

- Clusterbomb for every combination.
- Pitchfork for corresponding entries.
- Sniper for isolated position testing.

### Stage 4 — Estimate the Request Count

Calculate the expected number of requests before execution.

### Stage 5 — Establish a Baseline

Send a normal request and record the expected response.

### Stage 6 — Configure FFUF

Map each wordlist to its named keyword and select the appropriate mode.

### Stage 7 — Control Execution

Set reasonable concurrency and rate limits.

### Stage 8 — Execute and Analyze

Review status codes, response sizes, headers, and response content.

### Stage 9 — Verify Interesting Results

Repeat relevant tests manually or with a smaller controlled input set.

### Stage 10 — Document Findings

Record the wordlists, mode, request count, command, and observations.

## 16. Practical Lab

Use a local API or test application that you control.

The lab should provide an endpoint that accepts two independent input values.

Example endpoint:

```text
http://127.0.0.1:8000/api/users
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

1. How many entries are in each file?
2. Why are separate wordlists useful?
3. What does a named keyword represent?

### Task 2 — Configure Named Keywords

Run:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/api/users/USER/ROLE
```

Answer:

1. Which file supplies USER?
2. Which file supplies ROLE?
3. How does FFUF identify the input positions?

### Task 3 — Test Clusterbomb

Run:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/api/users/USER/ROLE \
  -mode clusterbomb
```

Answer:

1. How many requests should be generated?
2. How many combinations are possible?
3. Why does the request count grow multiplicatively?

### Task 4 — Test Pitchfork

Run:

```bash
ffuf \
  -w usernames.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/api/users/USER/ROLE \
  -mode pitchfork
```

Answer:

1. How are entries paired?
2. How many requests are generated?
3. What happens if the wordlists have different lengths?

### Task 5 — Compare Clusterbomb and Pitchfork

Use the same wordlists in both modes.

Create a comparison table:

| Property | Clusterbomb | Pitchfork |
|---|---|---|
| Combination behavior | | |
| Request count | | |
| Wordlist relationship | | |
| Typical use case | | |

Explain why both modes are useful.

### Task 6 — Test Multiple JSON Inputs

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

1. Where are the named keywords inserted?
2. Why is the Content-Type header important?
3. How would you identify different application responses?

### Task 7 — Calculate Request Counts

Calculate the request count for each scenario.

**Scenario A**

- Wordlist A: 5 entries
- Wordlist B: 10 entries
- Mode: Clusterbomb

**Scenario B**

- Wordlist A: 5 entries
- Wordlist B: 10 entries
- Mode: Pitchfork

**Scenario C**

- Wordlist: 100 entries
- Marked positions: 4
- Mode: Sniper

Write the formula and result for each scenario.

### Task 8 — Write a Multiple Wordlist Report

Include:

- Target endpoint.
- Input positions.
- Wordlist names.
- Entry counts.
- Selected mode.
- Expected request count.
- FFUF command.
- Response observations.
- Verification steps.
- Final interpretation.

Keep all testing within your authorized lab environment.

## 17. Key Takeaways

- FFUF supports multiple wordlists through repeated `-w` options.
- Named keywords identify individual input positions.
- Each named keyword can be mapped to a separate wordlist.
- Clusterbomb generates every possible combination.
- Pitchfork pairs corresponding entries and cycles shorter wordlists.
- Sniper tests marked positions separately.
- Clusterbomb request counts grow multiplicatively.
- Pitchfork request counts are determined by the longest wordlist.
- Sniper request counts depend on the number of entries and marked positions.
- Choosing the correct mode is essential for meaningful testing.
- Request volume should be estimated before execution.
- Rate limits and concurrency controls help manage test execution.

## 18. Next Lesson

The next lesson explores:

**22 - Clusterbomb Mode**

Topics will include:

- Clusterbomb execution behavior.
- Cartesian product combinations.
- Multiple input positions.
- Request-count calculations.
- Practical Clusterbomb workflows.
- Performance considerations.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official README](https://github.com/ffuf/ffuf/blob/master/README.md)
- [FFUF Official Wiki — CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Official Source Code](https://github.com/ffuf/ffuf/tree/master/pkg)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>