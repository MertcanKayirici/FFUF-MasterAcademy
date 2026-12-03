# 19 - Fuzzing Modes

> **FFUF Master Academy — Course 19**

## 1. Introduction

Fuzzing modes determine how FFUF combines input values and distributes them across multiple fuzzing positions.

When working with a single wordlist and a single `FUZZ` keyword, the process is straightforward. However, more complex testing scenarios may involve multiple wordlists, several input positions, or different relationships between payloads.

FFUF provides three input modes:

- **Clusterbomb**
- **Pitchfork**
- **Sniper**

Understanding these modes helps you select the correct testing strategy, control the number of generated requests, and avoid unnecessary traffic.

## 2. Understanding Fuzzing Modes

A fuzzing mode defines how FFUF generates test cases from its input sources.

Consider a request containing two fuzzing positions:

```http
GET /FUZZ1/FUZZ2 HTTP/1.1
Host: example.com
```

Each keyword represents a position where FFUF can insert an input value.

The selected mode determines how values from the input sources are combined.

| Mode | Behavior | Primary Purpose |
|---|---|---|
| Clusterbomb | Tests every possible combination | Exhaustive combinations |
| Pitchfork | Pairs inputs by their position | Related input pairs |
| Sniper | Tests one marked position at a time | Targeted injection testing |

The mode is selected using the `-mode` option.

```bash
-mode clusterbomb
-mode pitchfork
-mode sniper
```

If no mode is specified, FFUF uses `clusterbomb` by default.

## 3. Clusterbomb Mode

Clusterbomb mode generates every possible combination of values from the supplied input sources.

It is useful when the relationship between the inputs is unknown and every combination needs to be tested.

### Example

Assume two wordlists:

**users.txt**

```text
admin
guest
test
```

**passwords.txt**

```text
123456
password
qwerty
```

Command:

```bash
ffuf \
  -mode clusterbomb \
  -w users.txt:USER \
  -w passwords.txt:PASS \
  -u https://example.com/login?username=USER&password=PASS
```

FFUF generates combinations such as:

| Request | USER | PASS |
|---|---|---|
| 1 | admin | 123456 |
| 2 | admin | password |
| 3 | admin | qwerty |
| 4 | guest | 123456 |
| 5 | guest | password |
| 6 | guest | qwerty |
| 7 | test | 123456 |
| 8 | test | password |
| 9 | test | qwerty |

### Request Calculation

The total number of combinations is calculated by multiplying the number of entries in each input source.

\[
N = W_1 \times W_2 \times \cdots \times W_n
\]

For this example:

\[
N = 3 \times 3 = 9
\]

**Important:** Adding more wordlists can increase the number of requests dramatically.

### When to Use Clusterbomb

- Testing combinations of parameter names and values.
- Exploring combinations of virtual hosts and paths.
- Testing multiple independent input sources.
- Performing exhaustive combination testing within an authorized scope.

## 4. Pitchfork Mode

Pitchfork mode processes multiple input sources in parallel.

Instead of generating every possible combination, FFUF combines entries according to their positions in the wordlists.

### Example

Assume two wordlists:

**users.txt**

```text
admin
guest
test
```

**user_ids.txt**

```text
1001
1002
1003
```

Command:

```bash
ffuf \
  -mode pitchfork \
  -w users.txt:USER \
  -w user_ids.txt:UID \
  -u https://example.com/users/UID/profile/USER
```

FFUF generates:

| Request | USER | UID |
|---|---|---|
| 1 | admin | 1001 |
| 2 | guest | 1002 |
| 3 | test | 1003 |

Each input source advances together.

### Request Calculation

The number of requests is determined by the largest input source.

\[
N = \max(W_1, W_2, \ldots, W_n)
\]

For example:

\[
N = \max(3,3) = 3
\]

If the wordlists have different lengths, shorter input sources cycle back to their beginning when exhausted.

### When to Use Pitchfork

- Testing known username and user-ID pairs.
- Mapping predefined relationships between values.
- Testing synchronized datasets.
- Reducing requests when input values already have matching positions.

**Important:** Pitchfork does not test every possible combination. It assumes that corresponding entries belong together.

## 5. Sniper Mode

Sniper mode tests multiple marked positions individually using a single input source.

Instead of changing all marked positions simultaneously, FFUF focuses on one position at a time.

This is useful when testing several parameters or injection points independently.

### Understanding Position Markers

Sniper uses the `§` character to identify positions that should be fuzzed.

Consider this request:

```http
GET /users/§id§?name=§name§ HTTP/1.1
Host: example.com
```

Command:

```bash
ffuf \
  -mode sniper \
  -w payloads.txt \
  -u 'https://example.com/users/§id§?name=§name§'
```

FFUF processes the marked positions as separate fuzzing jobs.

Conceptually:

1. Test the `id` position while leaving the other position unchanged.
2. Test the `name` position while leaving the other position unchanged.

If the wordlist contains 100 payloads and the request has two marked positions:

\[
N = 100 \times 2 = 200
\]

### Sniper Restrictions

Sniper has specific input restrictions:

- It supports only one wordlist.
- It uses marked positions rather than multiple named wordlists.
- It is intended for testing individual positions separately.

### When to Use Sniper

- Testing several parameters independently.
- Checking multiple injection points.
- Identifying which request position causes a different response.
- Applying one payload collection to several known positions.

## 6. Comparing the Three Modes

The following table summarizes the main differences.

| Feature | Clusterbomb | Pitchfork | Sniper |
|---|---|---|---|
| Multiple wordlists | Yes | Yes | No |
| Multiple positions | Yes | Yes | Yes |
| All combinations | Yes | No | No |
| Position-based pairing | No | Yes | No |
| One position at a time | No | No | Yes |
| Default mode | Yes | No | No |
| Custom wordlist keywords | Yes | Yes | Not supported in the same way |

### Example Comparison

Suppose you have:

```text
Wordlist A:
admin
guest

Wordlist B:
1001
1002
```

The generated inputs differ depending on the selected mode.

**Clusterbomb**

```text
admin:1001
admin:1002
guest:1001
guest:1002
```

**Pitchfork**

```text
admin:1001
guest:1002
```

**Sniper**

With a single payload list and two marked positions, FFUF tests each position independently rather than combining values across both positions.

## 7. Choosing the Correct Mode

Selecting the correct mode depends on the relationship between your input values.

Use the following decision process:

```text
Do you have multiple input sources?
|
+-- Yes
|   |
|   +-- Must every combination be tested?
|   |       |
|   |       +-- Yes --> Clusterbomb
|   |       |
|   |       +-- No
|   |            |
|   |            +-- Are entries paired by position?
|   |                    |
|   |                    +-- Yes --> Pitchfork
|   |
|   +-- No --> Use a single input source
|
+-- Do you need to test several positions independently?
        |
        +-- Yes --> Sniper
```

A practical selection guide:

| Scenario | Recommended Mode |
|---|---|
| Every username and password combination | Clusterbomb |
| Matching usernames and user IDs | Pitchfork |
| Testing several parameters independently | Sniper |
| Combining several independent wordlists | Clusterbomb |
| Processing synchronized datasets | Pitchfork |

## 8. Understanding Request Volume

Request volume is an important consideration when selecting a fuzzing mode.

A mode that generates too many requests can:

- Increase execution time.
- Consume unnecessary bandwidth.
- Put additional load on the target.
- Make response analysis more difficult.

Consider the following example:

| Input Source | Entries |
|---|---:|
| Wordlist A | 100 |
| Wordlist B | 200 |
| Wordlist C | 50 |

### Clusterbomb

\[
N = 100 \times 200 \times 50
\]

\[
N = 1,000,000
\]

### Pitchfork

\[
N = \max(100,200,50)
\]

\[
N = 200
\]

The difference is significant.

Before starting a fuzzing operation, estimate the expected number of requests and ensure that the test scope permits the planned activity.

## 9. Practical Examples

The following examples use an authorized test environment.

### Example 1 — Clusterbomb

Test combinations of two input sources:

```bash
ffuf \
  -mode clusterbomb \
  -w parameters.txt:PARAM \
  -w values.txt:VALUE \
  -u 'http://127.0.0.1:8080/?PARAM=VALUE'
```

### Example 2 — Pitchfork

Test predefined parameter and value pairs:

```bash
ffuf \
  -mode pitchfork \
  -w parameters.txt:PARAM \
  -w values.txt:VALUE \
  -u 'http://127.0.0.1:8080/?PARAM=VALUE'
```

### Example 3 — Sniper

Test two positions independently:

```bash
ffuf \
  -mode sniper \
  -w payloads.txt \
  -u 'http://127.0.0.1:8080/search?query=§query§&category=§category§'
```

### Example 4 — Explicitly Select a Mode

Even though clusterbomb is the default, specifying the mode makes the intended behavior clear:

```bash
ffuf \
  -mode clusterbomb \
  -w first.txt:FIRST \
  -w second.txt:SECOND \
  -u 'http://127.0.0.1:8080/FIRST/SECOND'
```

## 10. Common Mistakes

| Mistake | Explanation | Solution |
|---|---|---|
| Using clusterbomb unnecessarily | Generates every combination | Use pitchfork when inputs are paired |
| Using pitchfork with unrelated entries | Creates incorrect pairs | Verify the relationship between wordlists |
| Using multiple wordlists with sniper | Unsupported configuration | Use a single wordlist |
| Forgetting custom keywords | Inputs may not map to the intended positions | Define keywords with `-w file:KEYWORD` |
| Ignoring request volume | Large combinations can produce excessive traffic | Calculate the expected request count |
| Assuming all modes behave similarly | Each mode has different input-generation logic | Select the mode based on the testing objective |

## 11. Practical Workflow

A structured workflow helps prevent incorrect input combinations.

1. Identify the request positions that need to be tested.
2. Determine how many input sources are required.
3. Decide whether inputs should be combined, paired, or tested independently.
4. Select the appropriate mode.
5. Estimate the total number of generated requests.
6. Execute the test against an authorized target.
7. Analyze the responses and compare the results.

## 12. Practical Exercise

Use a local test environment or another explicitly authorized target.

Create the following files:

**users.txt**

```text
admin
guest
test
```

**ids.txt**

```text
1001
1002
1003
```

**payloads.txt**

```text
1
2
3
```

### Task 1 — Clusterbomb

Run FFUF with both `users.txt` and `ids.txt`.

- Use `clusterbomb`.
- Identify the total number of generated requests.
- Explain how the combinations are generated.

### Task 2 — Pitchfork

Repeat the test using `pitchfork`.

- Identify the total number of requests.
- Compare the generated inputs with clusterbomb.

### Task 3 — Sniper

Use `payloads.txt` to test two marked positions.

- Use `sniper`.
- Identify how many positions are tested.
- Calculate the expected total number of requests.

### Task 4 — Analysis

Answer these questions:

1. Which mode generates every possible combination?
2. Which mode pairs entries according to their positions?
3. Which mode tests marked positions individually?
4. Why can clusterbomb generate significantly more requests?
5. Which mode would you choose when testing predefined username and user-ID pairs?

## 13. Key Takeaways

- FFUF provides three input modes: clusterbomb, pitchfork, and sniper.
- Clusterbomb generates all possible combinations of input values.
- Pitchfork processes multiple input sources in parallel.
- Sniper tests marked positions individually using one input source.
- Clusterbomb is the default mode.
- Selecting the correct mode helps control request volume and improve testing efficiency.
- Understanding input relationships is essential before starting a fuzzing operation.

## 14. Next Lesson

In the next lesson, we will explore **Matchers and Response Analysis**.

We will learn how FFUF identifies interesting responses, how matchers work, and how to interpret HTTP responses during fuzzing operations.

## References

- [FFUF Official Documentation — Multiple Wordlists and Input Modes](https://github.com/ffuf/ffuf/wiki)
- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Input Mode Implementation](https://github.com/ffuf/ffuf/blob/master/pkg/input/input.go)
- [FFUF Command-Line Options](https://github.com/ffuf/ffuf/wiki/CLI-flags)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>