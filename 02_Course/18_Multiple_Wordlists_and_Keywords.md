# 18 - Multiple Wordlists and Keywords

> **FFUF Master Academy — Course 18**

## 1. Introduction

Many web application fuzzing scenarios require testing more than one input location.

For example, an application may use a hostname, directory name, and file extension in the same request. Testing each location independently may not provide the complete picture.

FFUF supports multiple wordlists and custom keywords, allowing different input sources to be used within a single fuzzing operation.

It also provides three input modes:

- `clusterbomb`
- `pitchfork`
- `sniper`

Each mode determines how FFUF combines or applies input values.

In this lesson, we will explore custom keywords, multiple wordlists, input combinations, execution modes, and practical workflows.

## 2. Understanding Multiple Wordlists

A wordlist provides candidate inputs for a fuzzing operation.

In a basic FFUF command, one wordlist is commonly used:

```bash
ffuf -w wordlist.txt \
-u https://example.com/FUZZ
```

However, some scenarios require multiple input sources.

Consider this URL:

```text
https://example.com/DOMAIN/FILE
```

We may want to test:

- Different domain-related values.
- Different file or directory names.

Instead of creating every possible combination manually, FFUF can use separate wordlists.

Example:

```bash
ffuf -w domains.txt:DOMAIN \
-w files.txt:FILE \
-u https://example.com/DOMAIN/FILE
```

Each wordlist is associated with a specific keyword.

| Wordlist | Keyword | Purpose |
| -------- | ------- | ------- |
| `domains.txt` | `DOMAIN` | Supplies domain-related values |
| `files.txt` | `FILE` | Supplies file or directory names |

FFUF replaces each keyword with values from its associated wordlist.

## 3. Understanding Custom Keywords

By default, FFUF uses the keyword:

```text
FUZZ
```

However, when multiple wordlists are used, assigning different keywords makes it possible to identify the correct replacement location.

### 3.1 Custom Keyword Syntax

General structure:

```text
wordlist.txt:KEYWORD
```

Example:

```bash
ffuf -w usernames.txt:USER \
-u https://example.com/profile/USER
```

Here:

- `usernames.txt` is the input wordlist.
- `USER` is the custom keyword.
- FFUF replaces `USER` with each entry.

### 3.2 Multiple Custom Keywords

Consider the following command:

```bash
ffuf -w usernames.txt:USER \
-w passwords.txt:PASS \
-u https://example.com/login?username=USER&password=PASS
```

The request contains two different fuzzing locations.

| Keyword | Wordlist | Location |
| ------- | -------- | -------- |
| `USER` | `usernames.txt` | Username parameter |
| `PASS` | `passwords.txt` | Password parameter |

Each keyword is replaced using its corresponding wordlist.

### 3.3 Reusing a Keyword

A keyword can appear multiple times in the same request.

Example:

```bash
ffuf -w words.txt:WORD \
-u https://example.com/WORD?search=WORD
```

If the current wordlist entry is `admin`, FFUF uses it in both locations:

```text
https://example.com/admin?search=admin
```

This is useful when the same candidate input must be tested in multiple parts of a request.

## 4. Multiple Wordlists in a Single Request

FFUF allows multiple `-w` arguments in one command.

Example:

```bash
ffuf -w directories.txt:DIR \
-w files.txt:FILE \
-u https://example.com/DIR/FILE
```

Suppose the wordlists contain:

**directories.txt**

```text
admin
api
backup
```

**files.txt**

```text
index.php
config.php
login.php
```

FFUF can combine these inputs to generate requests such as:

```text
/admin/index.php
/admin/config.php
/admin/login.php
/api/index.php
/api/config.php
/api/login.php
/backup/index.php
/backup/config.php
/backup/login.php
```

The exact combinations depend on the selected input mode.

## 5. Understanding FFUF Input Modes

When multiple wordlists are supplied, FFUF needs a strategy for combining their entries.

The `-mode` option controls this behavior.

FFUF supports three modes:

| Mode | Behavior |
| ---- | -------- |
| `clusterbomb` | Tests all possible combinations |
| `pitchfork` | Pairs entries by their positions |
| `sniper` | Tests marked positions one at a time |

The default multi-wordlist mode is `clusterbomb`.

## 6. Clusterbomb Mode

Clusterbomb mode generates every possible combination of entries from the supplied wordlists.

It is the default mode when using multiple wordlists.

### 6.1 Understanding Clusterbomb

Consider two wordlists.

**users.txt**

```text
admin
guest
```

**roles.txt**

```text
reader
editor
```

Command:

```bash
ffuf -mode clusterbomb \
-w users.txt:USER \
-w roles.txt:ROLE \
-u https://example.com/profile?user=USER&role=ROLE
```

FFUF generates all possible combinations:

| Request | USER | ROLE |
| ------- | ---- | ---- |
| 1 | admin | reader |
| 2 | admin | editor |
| 3 | guest | reader |
| 4 | guest | editor |

The first entry of the first wordlist is combined with every entry of the second wordlist before moving to the next entry.

### 6.2 Clusterbomb Calculation

The total number of requests can be calculated by multiplying the number of entries in each wordlist.

\[
N = W_1 \times W_2 \times \cdots \times W_n
\]

Where:

- \(N\) = Total combinations.
- \(W_1\) = Number of entries in the first wordlist.
- \(W_2\) = Number of entries in the second wordlist.
- \(W_n\) = Number of entries in the final wordlist.

Example:

| Wordlist | Entries |
| -------- | ------- |
| `users.txt` | 10 |
| `roles.txt` | 5 |
| `permissions.txt` | 4 |

Calculation:

\[
10 \times 5 \times 4 = 200
\]

FFUF generates 200 combinations.

### 6.3 When to Use Clusterbomb

Clusterbomb is useful when:

- Every possible combination needs to be tested.
- Inputs are independent candidate values.
- There is no predefined relationship between wordlist entries.
- Broad combination testing is required.

However, the number of requests can grow rapidly as additional wordlists are added.

Plan the workload before running large combinations.

## 7. Pitchfork Mode

Pitchfork mode combines entries from multiple wordlists according to their positions.

Instead of testing every possible combination, it uses corresponding entries together.

### 7.1 Understanding Pitchfork

Consider two wordlists.

**usernames.txt**

```text
admin
guest
developer
```

**user_ids.txt**

```text
100
200
300
```

Command:

```bash
ffuf -mode pitchfork \
-w usernames.txt:USER \
-w user_ids.txt:UID \
-u https://example.com/users/UID/profile/USER
```

FFUF generates:

| Request | USER | UID |
| ------- | ---- | --- |
| 1 | admin | 100 |
| 2 | guest | 200 |
| 3 | developer | 300 |

The first entries are paired together, followed by the second entries, and then the third entries.

### 7.2 Pitchfork Execution

Pitchfork processes wordlists in lockstep.

For example:

```text
USER=admin       UID=100
USER=guest       UID=200
USER=developer   UID=300
```

If the wordlists contain different numbers of entries, FFUF continues according to the longest active wordlist and cycles shorter wordlists as needed.

For predictable results, use wordlists with matching lengths.

### 7.3 When to Use Pitchfork

Pitchfork is useful when:

- Entries have a predefined relationship.
- Values are organized into corresponding pairs.
- Usernames and identifiers are stored in matching order.
- Each request requires a specific combination of related inputs.

It is not appropriate when every possible combination needs to be tested.

## 8. Sniper Mode

Sniper mode uses a different approach from clusterbomb and pitchfork.

Instead of combining multiple independent wordlists, it uses one wordlist and multiple marked positions.

Each marked position is fuzzed separately.

The marker syntax is:

```text
§
```

A pair of `§` characters identifies a fuzzing position.

### 8.1 Understanding Sniper

Consider a request containing two possible input locations:

```text
https://example.com/user/§id§
```

And a POST body:

```text
name=§name§
```

Command:

```bash
ffuf -mode sniper \
-w payloads.txt \
-u https://example.com/user/§id§ \
-X POST \
-d "name=§name§"
```

FFUF uses the same wordlist for both marked positions, but tests one position at a time.

The first position is fuzzed while the second remains unchanged.

Then the second position is fuzzed while the first remains unchanged.

### 8.2 Sniper Execution Example

Suppose `payloads.txt` contains:

```text
test
admin
guest
```

The two marked positions are:

```text
§id§
§name§
```

Conceptually, Sniper performs separate fuzzing jobs:

**Job 1 — Fuzz the ID position**

```text
/user/test
/user/admin
/user/guest
```

The `name` position remains unchanged.

**Job 2 — Fuzz the name position**

```text
name=test
name=admin
name=guest
```

The `id` position remains unchanged.

The unmodified positions use their marker contents as the baseline values.

### 8.3 Sniper Limitations

Sniper mode differs from the other modes:

- It uses one wordlist.
- It uses paired `§` markers to identify positions.
- It does not use custom wordlist keywords.
- Each position is fuzzed independently.
- It does not generate every possible combination across the positions.

### 8.4 When to Use Sniper

Sniper is useful when:

- Multiple injection points exist in one request.
- Each input location should be tested independently.
- A single payload collection can be reused across locations.
- Combination testing is unnecessary.

## 9. Comparing the Three Modes

The following table summarizes their behavior.

| Feature | Clusterbomb | Pitchfork | Sniper |
| ------- | ----------- | --------- | ------ |
| Multiple wordlists | Yes | Yes | No |
| Custom keywords | Yes | Yes | No |
| Marked positions | No | No | Yes |
| All combinations | Yes | No | No |
| Position-based pairing | No | Yes | No |
| Independent position testing | No | No | Yes |
| Default mode | Yes | No | No |

### 9.1 Choosing the Correct Mode

Use this simplified decision process:

```text
Do you need multiple input locations?
              |
              v
       What is the goal?
              |
      +-------+-------+
      |       |       |
      v       v       v
 All possible Paired  Independent
 combinations values positions
      |       |       |
      v       v       v
 Clusterbomb Pitchfork Sniper
```

The correct mode depends on the relationship between the input values.

## 10. Understanding Request Combination Size

Choosing an input mode affects the total number of requests.

Consider two wordlists:

| Wordlist | Entries |
| -------- | ------- |
| `users.txt` | 100 |
| `passwords.txt` | 200 |

### Clusterbomb

\[
100 \times 200 = 20{,}000
\]

Clusterbomb generates 20,000 combinations.

### Pitchfork

With equal-length wordlists, 100 and 200 entries respectively:

\[
\max(100,200)=200
\]

Pitchfork generates 200 requests, pairing entries by position and cycling the shorter wordlist when exhausted.

### Sniper

Suppose one wordlist contains 200 entries and the request has three marked positions.

\[
200 \times 3 = 600
\]

Sniper generates 600 position-specific tests.

These calculations describe input combinations, not guaranteed successful HTTP responses.

## 11. Practical Examples

### 11.1 Testing Multiple API Parameters

Suppose an API accepts:

```text
https://example.com/api/users?role=ROLE&status=STATUS
```

Create two wordlists.

**roles.txt**

```text
admin
user
guest
```

**statuses.txt**

```text
active
inactive
pending
```

Command:

```bash
ffuf -mode clusterbomb \
-w roles.txt:ROLE \
-w statuses.txt:STATUS \
-u "https://example.com/api/users?role=ROLE&status=STATUS"
```

This tests all role and status combinations.

### 11.2 Testing Related Username and Identifier Pairs

Suppose a lab contains matching usernames and identifiers.

**users.txt**

```text
admin
developer
guest
```

**ids.txt**

```text
100
200
300
```

Command:

```bash
ffuf -mode pitchfork \
-w users.txt:USER \
-w ids.txt:ID \
-u https://example.com/users/ID/profile/USER
```

This tests the predefined pairs.

### 11.3 Testing Multiple Locations Independently

Suppose a request has two input positions:

```text
https://example.com/items/§item§
```

```text
category=§category§
```

Command:

```bash
ffuf -mode sniper \
-w payloads.txt \
-u https://example.com/items/§item§ \
-X POST \
-d "category=§category§"
```

Each marked position is tested independently using the same wordlist.

These examples are intended for authorized lab environments.

## 12. Common Mistakes

| Mistake | Why It Is a Problem | Solution |
| ------- | ------------------ | -------- |
| Using the default `FUZZ` for every wordlist | Different inputs may become ambiguous | Assign custom keywords |
| Forgetting the keyword after the colon | FFUF may use the default keyword | Use `wordlist.txt:KEYWORD` |
| Choosing clusterbomb unnecessarily | Generates many more requests | Use pitchfork for paired inputs |
| Using pitchfork for unrelated wordlists | Produces arbitrary pairings | Confirm that entries correspond |
| Expecting sniper to combine wordlists | Sniper uses one wordlist | Use clusterbomb or pitchfork when appropriate |
| Using custom keywords with sniper | Sniper uses marked positions instead | Use paired `§` markers |
| Forgetting to mark both sides of a sniper position | The input location cannot be identified correctly | Use `§value§` |
| Ignoring wordlist lengths | Pitchfork may cycle shorter lists | Use matching lengths where predictable pairing is required |
| Ignoring request volume | Large combinations can generate excessive traffic | Calculate the expected workload |
| Reusing a keyword incorrectly | The same value is inserted in every occurrence | Use separate keywords when inputs must vary independently |

## 13. Practical Workflow

The following workflow helps select and configure multiple wordlists.

### Step 1 — Identify Input Locations

Inspect the authorized request and identify every location that needs testing.

Example:

```text
https://example.com/api/users?role=ROLE&status=STATUS
```

### Step 2 — Determine Input Relationships

Decide whether the values are:

- Independent and require all combinations.
- Related and should be paired by position.
- Separate positions that should be tested independently.

### Step 3 — Prepare Wordlists

Create focused wordlists for each input source.

Example:

```text
roles.txt
statuses.txt
```

### Step 4 — Assign Keywords

Use descriptive custom keywords:

```text
roles.txt:ROLE
statuses.txt:STATUS
```

### Step 5 — Select the Mode

Choose the appropriate mode:

```bash
-mode clusterbomb
```

or:

```bash
-mode pitchfork
```

For independent marked positions:

```bash
-mode sniper
```

### Step 6 — Calculate the Request Count

Estimate the total number of input combinations before execution.

For clusterbomb:

\[
N = W_1 \times W_2 \times \cdots \times W_n
\]

For pitchfork:

\[
N = \max(W_1,W_2,\ldots,W_n)
\]

For sniper:

\[
N = W \times P
\]

Where \(P\) represents the number of marked positions.

### Step 7 — Construct the FFUF Command

Example:

```bash
ffuf -mode clusterbomb \
-w roles.txt:ROLE \
-w statuses.txt:STATUS \
-u "https://example.com/api/users?role=ROLE&status=STATUS"
```

### Step 8 — Analyze the Results

Inspect:

- HTTP status codes.
- Response sizes.
- Response content.
- Redirect behavior.
- Application-specific errors.

### Step 9 — Verify Interesting Results

Repeat individual requests to confirm that the observed behavior is reproducible.

## 14. Practical Exercise

Complete the following exercises using a local application or an explicitly authorized training environment.

**Exercise 1 — Custom Keywords**

Create a command using:

```text
users.txt
roles.txt
```

Assign the keywords `USER` and `ROLE`.

Place both keywords inside a URL query string.

**Exercise 2 — Clusterbomb**

Given:

```text
users.txt
admin
guest

roles.txt
reader
editor
```

Calculate the number of combinations.

Construct an FFUF command using clusterbomb mode.

**Exercise 3 — Pitchfork**

Given:

```text
users.txt
admin
guest
developer

ids.txt
100
200
300
```

Construct a pitchfork command that pairs usernames with identifiers.

Write down the three generated pairs.

**Exercise 4 — Sniper**

Create a command that uses:

```text
payloads.txt
```

with two marked positions:

```text
https://example.com/users/§id§
```

```text
name=§name§
```

Explain why the positions are tested separately.

**Exercise 5 — Request Calculation**

Given three wordlists:

| Wordlist | Entries |
| -------- | ------- |
| A | 10 |
| B | 20 |
| C | 5 |

Calculate the total number of requests for:

1. Clusterbomb.
2. Pitchfork.

**Exercise 6 — Mode Selection**

Choose the correct mode for each scenario:

- Testing every combination of two independent input lists.
- Pairing usernames with their corresponding user IDs.
- Testing multiple marked positions independently using one payload list.

Explain your choices.

**Exercise 7 — Analyze a Command**

Examine:

```bash
ffuf -w users.txt:USER \
-w roles.txt:ROLE \
-u "https://example.com/USER?role=ROLE" \
-mode clusterbomb
```

Answer:

1. How many input sources are configured?
2. Which keyword belongs to each wordlist?
3. Which mode is used?
4. How are the values combined?

## 15. Key Takeaways

- FFUF supports multiple wordlists through repeated `-w` arguments.
- Custom keywords associate wordlists with specific request locations.
- The syntax `wordlist.txt:KEYWORD` defines a custom keyword.
- A keyword can appear multiple times in a request.
- `clusterbomb` tests every possible combination.
- `pitchfork` pairs entries by their positions.
- `sniper` tests marked positions independently using one wordlist.
- Sniper uses paired `§` markers rather than custom wordlist keywords.
- The `-mode` option selects the input combination strategy.
- Clusterbomb can generate a very large number of requests.
- Understanding wordlist relationships is essential when choosing an input mode.
- Calculating the expected request count helps prevent unnecessary traffic.

## 16. Next Lesson

**Lesson 19 — Fuzzing Modes**

In the next lesson, we will explore FFUF's fuzzing modes in greater detail, understand how input sources are processed, and examine how different execution strategies affect the structure and scope of a fuzzing operation.

## References

- [FFUF Official Documentation — Multiple Wordlists](https://github.com/ffuf/ffuf/wiki)
- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Input Processing Source Code](https://github.com/ffuf/ffuf/blob/master/pkg/input/input.go)
- [SecLists — Wordlist Collection](https://github.com/danielmiessler/SecLists)
- [OneListForAll — Wordlist Collection](https://github.com/six2dez/OneListForAll)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>