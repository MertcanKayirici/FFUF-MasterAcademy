# 08 — Fuzzing Modes Reference

## 1. Overview

FFUF supports multiple fuzzing modes that control how input values are combined and inserted into HTTP requests.

Fuzzing modes become especially important when:

- Multiple wordlists are used.
- Multiple request positions need to be tested.
- Input values must be paired in a specific order.
- The total number of generated requests needs to be controlled.

FFUF provides three operation modes:

| Mode | Description |
|---|---|
| `clusterbomb` | Tests every possible combination of input values. |
| `pitchfork` | Combines inputs by their corresponding positions. |
| `sniper` | Tests marked positions one at a time using a single input source. |

The mode is selected using the `-mode` option.

Basic syntax:

```bash
ffuf -mode MODE -w wordlist.txt -u URL
```

**Default behavior:** FFUF uses `clusterbomb` when no alternative mode is specified.

---

## 2. Input Keywords and Multiple Wordlists

Before understanding the modes, it is important to understand how FFUF associates wordlists with request positions.

FFUF uses the `FUZZ` keyword by default.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

The values from the wordlist replace `FUZZ` in the URL.

### 2.1 Custom Keywords

When multiple wordlists are used, each wordlist should be assigned its own keyword.

Syntax:

```bash
-w wordlist.txt:KEYWORD
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt:DIR \
  -w wordlists/files.txt:FILE \
  -u http://127.0.0.1:8000/DIR/FILE
```

In this example:

- `DIR` receives values from `directories.txt`.
- `FILE` receives values from `files.txt`.

The custom keyword connects a wordlist to its corresponding position in the request.

### 2.2 Using the Same Keyword Multiple Times

A keyword can appear in multiple locations.

Example:

```bash
ffuf \
  -w wordlists/query-values.txt:VALUE \
  -u 'http://127.0.0.1:8000/search?query=VALUE&category=VALUE'
```

Both occurrences of `VALUE` are replaced using the same input value.

### 2.3 Important Rules

- Each custom keyword must correspond to the intended input source.
- Use the same spelling and capitalization in the wordlist declaration and request.
- Do not include spaces around the colon in the `-w` declaration.
- Use distinct keywords when independent wordlists are required.
- The default keyword is `FUZZ` when no custom keyword is supplied.

---

## 3. Clusterbomb Mode

<badge color="success">Default mode</badge>

`clusterbomb` generates every possible combination of values from the active input sources.

It is useful when every value from one wordlist must be tested against every value from another wordlist.

Syntax:

```bash
-mode clusterbomb
```

### 3.1 How Clusterbomb Works

Consider two wordlists.

**directories.txt**

```text
admin
api
dashboard
```

**files.txt**

```text
index
config
status
```

Command:

```bash
ffuf \
  -mode clusterbomb \
  -w directories.txt:DIR \
  -w files.txt:FILE \
  -u http://127.0.0.1:8000/DIR/FILE
```

FFUF generates all combinations:

| DIR | FILE | Generated path |
|---|---|---|
| admin | index | `/admin/index` |
| admin | config | `/admin/config` |
| admin | status | `/admin/status` |
| api | index | `/api/index` |
| api | config | `/api/config` |
| api | status | `/api/status` |
| dashboard | index | `/dashboard/index` |
| dashboard | config | `/dashboard/config` |
| dashboard | status | `/dashboard/status` |

<text color="secondary" size="sm">The table illustrates the generated combinations, not actual HTTP responses from the lab.</text>

### 3.2 Request Count Calculation

For clusterbomb mode, the total number of requests is the product of the sizes of all active input sources.

For two wordlists:

\[
N = A \times B
\]

Where:

- \(A\) = number of entries in the first wordlist.
- \(B\) = number of entries in the second wordlist.

Example:

| Wordlist | Entries |
|---|---:|
| `directories.txt` | 3 |
| `files.txt` | 3 |
| **Total requests** | **9** |

For three wordlists:

\[
N = A \times B \times C
\]

Example:

\[
10 \times 20 \times 5 = 1000
\]

### 3.3 When to Use Clusterbomb

Use clusterbomb when:

- Every username must be tested against every password in an authorized test dataset.
- Multiple path components need exhaustive combinations.
- Every parameter name must be tested with every candidate value.
- Complete combination coverage is required.

### 3.4 Performance Considerations

Clusterbomb can generate a very large number of requests.

For example:

| Wordlist 1 | Wordlist 2 | Wordlist 3 | Total requests |
|---:|---:|---:|---:|
| 10 | 10 | 10 | 1,000 |
| 50 | 50 | 10 | 25,000 |
| 100 | 100 | 20 | 200,000 |
| 1,000 | 1,000 | 10 | 10,000,000 |

Adding another wordlist multiplies the total request count.

Estimate the workload before running large combinations.

---

## 4. Pitchfork Mode

`pitchfork` combines input values by their positions.

The first entry from each wordlist is used together, followed by the second entries, then the third entries, and so on.

Syntax:

```bash
-mode pitchfork
```

### 4.1 How Pitchfork Works

Consider two wordlists.

**users.txt**

```text
alice
bob
charlie
```

**user-ids.txt**

```text
101
102
103
```

Command:

```bash
ffuf \
  -mode pitchfork \
  -w users.txt:USER \
  -w user-ids.txt:UID \
  -u http://127.0.0.1:8000/api/users/UID?name=USER
```

FFUF combines the entries in lockstep:

| USER | UID | Generated request path |
|---|---|---|
| alice | 101 | `/api/users/101?name=alice` |
| bob | 102 | `/api/users/102?name=bob` |
| charlie | 103 | `/api/users/103?name=charlie` |

Unlike clusterbomb, pitchfork does not generate every possible combination.

### 4.2 Request Count Calculation

The total number of requests is determined by the largest active input source.

For multiple wordlists:

\[
N = \max(A,B,C,\ldots)
\]

Example:

| Wordlist | Entries |
|---|---:|
| `users.txt` | 3 |
| `user-ids.txt` | 3 |
| **Total requests** | **3** |

### 4.3 Different Wordlist Lengths

Pitchfork can process wordlists with different lengths.

For example:

**users.txt**

```text
alice
bob
charlie
```

**ids.txt**

```text
101
102
```

The shorter input source cycles through its entries while the longer source continues.

Illustrative pairing:

| Position | USER | UID |
|---:|---|---|
| 1 | alice | 101 |
| 2 | bob | 102 |
| 3 | charlie | 101 |

This behavior means that wordlist length differences should be considered carefully.

If exact one-to-one pairing is required, make sure the input sources contain the intended corresponding entries.

### 4.4 When to Use Pitchfork

Use pitchfork when:

- Username and identifier lists contain corresponding entries.
- Known parameter names must be paired with their intended values.
- Multiple wordlists represent aligned datasets.
- Every input position should advance together.

### 4.5 Important Considerations

- Pitchfork uses positional pairing, not every possible combination.
- The total number of requests is based on the largest input source.
- Shorter wordlists cycle through their entries.
- Incorrectly aligned lists can produce meaningless combinations.

---

## 5. Sniper Mode

`sniper` tests marked positions one at a time using a single input source.

Unlike clusterbomb and pitchfork, sniper uses special markers to identify the positions that should be fuzzed.

The marker is:

```text
§
```

Syntax:

```bash
-mode sniper
```

### 5.1 How Sniper Works

Consider a request with two marked positions:

```text
http://127.0.0.1:8000/user/§USER§?role=§ROLE§
```

Command:

```bash
ffuf \
  -mode sniper \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/user/§USER§?role=§ROLE§'
```

FFUF tests the marked positions separately.

Conceptually, the operation consists of two jobs:

**Job 1 — Test USER**

```text
/user/FUZZ?role=§ROLE§
```

**Job 2 — Test ROLE**

```text
/user/§USER§?role=FUZZ
```

The wordlist is applied to one marked position at a time while the other marked positions remain unchanged.

### 5.2 Request Count Calculation

If one wordlist contains \(W\) entries and there are \(P\) marked positions:

\[
N = W \times P
\]

Example:

| Property | Value |
|---|---:|
| Wordlist entries | 10 |
| Marked positions | 2 |
| Total requests | 20 |

For a wordlist containing 100 entries and four marked positions:

\[
100 \times 4 = 400
\]

### 5.3 When to Use Sniper

Use sniper when:

- Several specific request positions need individual testing.
- Each position should be examined independently.
- A single payload list should be applied to multiple injection points.
- You want to avoid generating all combinations between multiple wordlists.

### 5.4 Sniper Restrictions

Sniper has specific input requirements:

- It supports only one wordlist.
- It supports only one input command when using command-generated input.
- Marked positions must use the `§` delimiters.
- Multiple independent wordlists are not supported in sniper mode.

If several independent input sources must be combined, consider clusterbomb or pitchfork instead.

---

## 6. Comparing the Three Modes

| Feature | Clusterbomb | Pitchfork | Sniper |
|---|---|---|---|
| Main purpose | All combinations | Positional pairing | One position at a time |
| Multiple wordlists | Yes | Yes | No |
| Custom keywords | Yes | Yes | Not required for marked positions |
| Special markers | No | No | `§` |
| Combination behavior | Cartesian product | Lockstep | Sequential position testing |
| Request count | Product of input sizes | Largest input size | Wordlist size × marked positions |
| Default mode | Yes | No | No |

### 6.1 Mode Selection Guide

| Situation | Recommended mode |
|---|---|
| Test every directory against every filename | `clusterbomb` |
| Pair corresponding usernames and identifiers | `pitchfork` |
| Test one payload list across several marked positions | `sniper` |
| Generate all parameter-value combinations | `clusterbomb` |
| Process aligned datasets | `pitchfork` |
| Inspect specific request positions independently | `sniper` |

---

## 7. Request Count and Performance

Choosing a fuzzing mode directly affects the number of generated requests.

Consider two wordlists:

- Wordlist A: 100 entries.
- Wordlist B: 100 entries.

The same input sources produce different workloads depending on the selected mode.

| Mode | Calculation | Requests |
|---|---|---:|
| Clusterbomb | \(100 \times 100\) | 10,000 |
| Pitchfork | \(\max(100,100)\) | 100 |
| Sniper | \(100 \times 2\) | 200 |

### 7.1 Estimate Before Execution

Before starting a large operation:

1. Count the entries in each input source.
2. Identify the intended combination behavior.
3. Select the appropriate mode.
4. Calculate the expected request count.
5. Consider the target's capacity and the allowed testing rate.

### 7.2 Rate and Thread Controls

FFUF provides additional controls for managing request execution.

| Option | Purpose |
|---|---|
| `-rate` | Maximum requests per second |
| `-t` | Number of concurrent threads |
| `-p` | Delay between requests |
| `-timeout` | Maximum time to wait for a response |

Example:

```bash
ffuf \
  -mode clusterbomb \
  -w directories.txt:DIR \
  -w files.txt:FILE \
  -u http://127.0.0.1:8000/DIR/FILE \
  -rate 10 \
  -t 5
```

The example limits the request rate and concurrency for a controlled local test.

See `17_Performance_Options_Reference.md` for detailed performance settings.

---

## 8. Common Fuzzing Mode Problems

### 8.1 Unexpected Number of Requests

**Possible causes:**

- The selected mode generates more combinations than expected.
- Wordlists contain more entries than anticipated.
- Multiple input sources are active.
- Sniper has more marked positions than expected.

**Solution:**

Calculate the expected workload before execution.

### 8.2 Clusterbomb Generates Too Many Requests

**Possible cause:**

Clusterbomb multiplies the number of entries across all active input sources.

**Solution:**

Use pitchfork when the lists contain corresponding entries, or sniper when positions need to be tested independently.

### 8.3 Pitchfork Produces Incorrect Pairings

**Possible causes:**

- Wordlists are not aligned.
- Entries are in different orders.
- Wordlists have different lengths.

**Solution:**

Review the input files and ensure that corresponding entries occupy the intended positions.

### 8.4 Sniper Does Not Start

**Possible causes:**

- More than one wordlist was supplied.
- Multiple input commands were configured.
- The expected `§` markers are missing.
- The input configuration is incompatible with sniper mode.

**Solution:**

Use a single input source and mark the intended positions.

### 8.5 Custom Keyword Is Not Replaced

**Possible causes:**

- The keyword in the request does not match the wordlist declaration.
- The keyword was misspelled.
- The wrong wordlist was assigned to the keyword.

**Solution:**

Compare the `-w` declaration with the request template.

Example:

```bash
-w directories.txt:DIR
```

Corresponding request:

```text
http://127.0.0.1:8000/DIR
```

---

## 9. Practical Examples

All examples use the local FFUF training environment.

### Example 1 — Clusterbomb with Two Wordlists

```bash
ffuf \
  -mode clusterbomb \
  -w wordlists/directories.txt:DIR \
  -w wordlists/files.txt:FILE \
  -u http://127.0.0.1:8000/DIR/FILE \
  -rate 10
```

**Objective:** Generate every directory and filename combination.

### Example 2 — Pitchfork with Two Wordlists

```bash
ffuf \
  -mode pitchfork \
  -w wordlists/directories.txt:DIR \
  -w wordlists/files.txt:FILE \
  -u http://127.0.0.1:8000/DIR/FILE \
  -rate 10
```

**Objective:** Pair directory and filename entries by position.

### Example 3 — Sniper with Two Marked Positions

```bash
ffuf \
  -mode sniper \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=§QUERY§&category=§CATEGORY§' \
  -rate 10
```

**Objective:** Test the query and category positions independently using one wordlist.

The local lab may not validate these parameters meaningfully. This example demonstrates request construction and mode behavior.

### Example 4 — Clusterbomb with a POST Request

```bash
ffuf \
  -mode clusterbomb \
  -w wordlists/parameters.txt:PARAM \
  -w wordlists/query-values.txt:VALUE \
  -X POST \
  -u http://127.0.0.1:8000/search \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'PARAM=VALUE' \
  -rate 10
```

**Objective:** Generate combinations of parameter names and candidate values in a form-style request body.

### Example 5 — Pitchfork with Custom Keywords

```bash
ffuf \
  -mode pitchfork \
  -w wordlists/directories.txt:DIR \
  -w wordlists/files.txt:FILE \
  -u 'http://127.0.0.1:8000/DIR/FILE'
```

**Objective:** Demonstrate how custom keywords connect separate wordlists to request positions.

---

## 10. Best Practices

- Select a mode based on the intended relationship between input sources.
- Use custom keywords for multiple wordlists.
- Estimate request counts before running large operations.
- Use clusterbomb only when exhaustive combinations are necessary.
- Keep pitchfork wordlists aligned when positional relationships matter.
- Use sniper for independent testing of marked positions.
- Start with small wordlists during initial testing.
- Apply appropriate rate and concurrency limits.
- Verify results using response content and behavior rather than status codes alone.
- Run tests only against systems within your authorized scope.

---

## 11. Quick Reference

| Option | Example | Purpose |
|---|---|---|
| `-mode` | `-mode clusterbomb` | Select fuzzing mode |
| `-mode` | `-mode pitchfork` | Select positional pairing |
| `-mode` | `-mode sniper` | Select marked-position testing |
| `-w` | `-w list.txt` | Supply a wordlist |
| `-w` | `-w list.txt:DIR` | Assign a custom keyword |
| `§` | `§PARAM§` | Mark a sniper position |

### Request Count Formulas

**Clusterbomb**

\[
N = A \times B \times C \times \ldots
\]

**Pitchfork**

\[
N = \max(A,B,C,\ldots)
\]

**Sniper**

\[
N = W \times P
\]

Where:

- \(A,B,C\) = sizes of the active input sources.
- \(W\) = number of entries in the sniper input source.
- \(P\) = number of marked positions.

---

## 12. Related References

| File | Description |
|---|---|
| `01_FFUF_Commands.md` | General FFUF command reference. |
| `02_FFUF_CLI_Flags.md` | Command-line option reference. |
| `03_FUZZ_Keyword_Reference.md` | FUZZ keyword placement and behavior. |
| `04_Wordlist_Reference.md` | Wordlist preparation and usage. |
| `06_Matchers_Reference.md` | Response matching options. |
| `07_Filters_Reference.md` | Response filtering options. |
| `09_Encoders_Reference.md` | Input encoding and transformation. |
| `11_Input_Options_Reference.md` | Input sources and configuration. |
| `17_Performance_Options_Reference.md` | Performance and request-rate controls. |

---

## 13. Official Resources

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Wiki — Multiple Wordlists and Fuzzing Modes](https://github.com/ffuf/ffuf/wiki)
- [FFUF Wiki — CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Source — Input Mode Implementation](https://github.com/ffuf/ffuf/blob/master/pkg/input/input.go)

---

\<p align="center">   \<strong>FFUF Master Academy\</strong>\<br>   Fuzzing Modes Reference\<br>   Learn • Practice • Understand \</p>