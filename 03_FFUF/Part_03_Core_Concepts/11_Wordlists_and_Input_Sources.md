# 11 - Wordlists and Input Sources

> **FFUF Master Academy — Part 03: Core Concepts**

## 1. Introduction

Every fuzzing operation requires input.

FFUF uses input values to generate HTTP requests and examine how a web application responds.

These values can come from different sources, including:

- Wordlist files.
- Standard input.
- Dynamically generated command output.
- Multiple independent input sources.

The quality of these inputs directly affects the usefulness of a fuzzing operation.

For example, when testing directory names, a wordlist containing relevant directory candidates is generally more useful than an unrelated collection of random values.

This lesson explores how FFUF receives input, how wordlists are organized, and how to select appropriate input sources.

## 2. What Is a Wordlist?

A wordlist is a text file containing multiple candidate values.

Each line typically represents one input value that can be used during fuzzing.

Example: `directories.txt`

```text
admin
login
dashboard
api
uploads
assets
```

When FFUF reads this file, it can use each entry as a payload.

Example:

```bash
ffuf \
  -w directories.txt \
  -u https://lab.local/FUZZ
```

Conceptually, FFUF generates:

```text
https://lab.local/admin
https://lab.local/login
https://lab.local/dashboard
https://lab.local/api
https://lab.local/uploads
https://lab.local/assets
```

A wordlist does not have to contain ordinary words. It can contain almost any values relevant to the testing objective.

## 3. Common Wordlist Categories

Different testing objectives require different input collections.

### 3.1 Directory Wordlists

Directory wordlists contain possible directory names.

Example:

```text
admin
dashboard
private
uploads
assets
internal
```

Typical use:

```bash
ffuf \
  -w directories.txt \
  -u https://lab.local/FUZZ
```

**Objective:** Discover candidate directories and application paths.

### 3.2 File Wordlists

File wordlists contain possible filenames.

Example:

```text
config.php
robots.txt
backup.zip
database.sql
index.html
```

Typical use:

```bash
ffuf \
  -w files.txt \
  -u https://lab.local/FUZZ
```

**Objective:** Identify potentially accessible files.

### 3.3 Extension Wordlists

Extension wordlists contain possible file extensions.

Example:

```text
php
html
txt
json
bak
```

Typical use:

```bash
ffuf \
  -w extensions.txt \
  -u https://lab.local/index.FUZZ
```

**Objective:** Test how the application responds to different file extensions.

### 3.4 Parameter Wordlists

Parameter wordlists contain possible HTTP parameter names.

Example:

```text
id
page
search
category
debug
sort
```

Typical use:

```bash
ffuf \
  -w parameters.txt \
  -u "https://lab.local/search?FUZZ=test"
```

**Objective:** Discover candidate parameter names.

### 3.5 Username Wordlists

Username wordlists contain candidate usernames.

Example:

```text
admin
operator
guest
support
manager
```

They can be used in authorized application testing to examine username-related behavior.

**Objective:** Test how an application handles different username inputs.

### 3.6 Virtual Host Wordlists

These contain possible hostname prefixes or virtual host names.

Example:

```text
admin
dev
staging
api
test
```

Typical use:

```bash
ffuf \
  -w hosts.txt \
  -u https://lab.local/ \
  -H "Host: FUZZ.lab.local"
```

**Objective:** Investigate candidate virtual hosts within an authorized testing scope.

## 4. Choosing the Right Wordlist

A wordlist should be selected according to the target and the testing objective.

A large wordlist is not automatically the best choice.

Consider two examples.

**Generic input:**

```text
admin
test
backup
login
```

**Application-specific input:**

```text
products
inventory
suppliers
orders
reports
```

If the target is an inventory management application, the second collection may provide more relevant candidates.

### 4.1 Wordlist Selection Criteria

| Criterion | Explanation |
|---|---|
| Relevance | Values should match the application or testing objective |
| Coverage | Include a useful range of candidate values |
| Quality | Avoid unnecessary duplicates and irrelevant entries |
| Format | Use values compatible with the intended request position |
| Size | Balance coverage against testing time and target capacity |
| Context | Consider the application's technology and functionality |

### 4.2 Application Context

Understanding the target application can improve input selection.

For example, an e-commerce application may contain resources related to:

```text
products
orders
cart
checkout
customers
categories
```

A development platform may contain:

```text
projects
repositories
builds
pipelines
deployments
```

Application-specific vocabulary can help construct more focused wordlists.

## 5. Loading Wordlists with -w

The `-w` option specifies a wordlist.

Basic syntax:

```bash
ffuf -w wordlist.txt -u https://lab.local/FUZZ
```

Example:

```bash
ffuf \
  -w directories.txt \
  -u https://lab.local/FUZZ
```

FFUF reads the input file and uses its values during the fuzzing operation.

### 5.1 Absolute and Relative Paths

A wordlist can be specified using a relative path:

```bash
ffuf \
  -w ./wordlists/directories.txt \
  -u https://lab.local/FUZZ
```

Or an absolute path:

```bash
ffuf \
  -w /home/user/wordlists/directories.txt \
  -u https://lab.local/FUZZ
```

The file must be accessible to the process running FFUF.

### 5.2 Reading from Standard Input

FFUF can also receive input through standard input.

Use `-` as the wordlist source:

```bash
cat directories.txt | ffuf \
  -w - \
  -u https://lab.local/FUZZ
```

This allows another command to provide the input values.

For example:

```bash
printf "admin\nlogin\napi\n" | ffuf \
  -w - \
  -u https://lab.local/FUZZ
```

Standard input is useful when combining FFUF with other command-line utilities.

## 6. Dynamic Input Generation

Not every input collection needs to exist as a prepared text file.

FFUF supports dynamically generated input through the `--input-cmd` option.

Example:

```bash
ffuf \
  --input-cmd "seq 1 10" \
  --input-num 10 \
  -u https://lab.local/item/FUZZ
```

This uses the output of `seq 1 10` as candidate values.

Conceptually, the generated values are:

```text
1
2
3
4
5
6
7
8
9
10
```

### 6.1 Understanding --input-cmd

The `--input-cmd` option specifies an external command that generates input.

Example:

```bash
ffuf \
  --input-cmd "printf 'admin\nlogin\napi\n'" \
  --input-num 3 \
  -u https://lab.local/FUZZ
```

### 6.2 Understanding --input-num

The `--input-num` option specifies the number of input values to generate or consume from the command.

Example:

```bash
ffuf \
  --input-cmd "seq 1 100" \
  --input-num 100 \
  -u https://lab.local/item/FUZZ
```

The command is configured to provide 100 candidate values.

### 6.3 FFUF_NUM Environment Variable

FFUF provides the `FFUF_NUM` environment variable to input commands.

It identifies the current input index.

This can be useful when generating values dynamically.

Example:

```bash
ffuf \
  --input-cmd 'printf "item-%s\n" "$FFUF_NUM"' \
  --input-num 10 \
  -u https://lab.local/FUZZ
```

The generated values follow this pattern:

```text
item-0
item-1
item-2
...
```

The exact numbering behavior should be verified against the installed FFUF version when building scripts that depend on it.

**Security note:** Input commands execute in the local environment. Only use commands and scripts that you understand and trust.

## 7. Multiple Input Sources

FFUF supports multiple wordlists in a single fuzzing operation.

This is useful when a request requires more than one independent input value.

Example:

```bash
ffuf \
  -w users.txt:USER \
  -w roles.txt:ROLE \
  -u https://lab.local/USER/ROLE
```

Example `users.txt`:

```text
admin
guest
operator
```

Example `roles.txt`:

```text
viewer
editor
manager
```

The two sources are associated with different keywords:

| Input Source | Keyword |
|---|---|
| users.txt | USER |
| roles.txt | ROLE |

FFUF combines these inputs according to the selected multiple-wordlist mode.

The main modes are:

- Clusterbomb.
- Pitchfork.
- Sniper.

Their behavior is covered in Part 04.

## 8. Wordlist Size and Performance

Wordlist size affects the total amount of work FFUF may need to perform.

Consider:

| Wordlist | Number of Entries |
|---|---:|
| Small | 100 |
| Medium | 10,000 |
| Large | 100,000 |
| Very Large | 1,000,000 |

A larger wordlist can increase coverage, but it also increases the potential number of HTTP requests.

### 8.1 Request Count

For a basic operation with one input source:

```text
Total Requests = Number of Input Values
```

For example, a wordlist containing 1,000 entries generally produces 1,000 candidate requests in a basic one-payload-per-request operation.

With multiple wordlists, the total depends on the selected combination mode.

### 8.2 Execution Time

Execution time depends on several factors:

- Number of requests.
- Network latency.
- Server response time.
- Thread count.
- Request-rate limits.
- Timeouts.
- Connection behavior.

A large wordlist is not necessarily more efficient.

### 8.3 Practical Selection Strategy

A reasonable workflow is:

1. Understand the target application.
2. Define the testing objective.
3. Select a relevant wordlist.
4. Start with a manageable input collection.
5. Review the results.
6. Refine the wordlist if necessary.
7. Expand the test within the authorized scope.

This approach helps avoid unnecessary requests.

## 9. Common Wordlist Problems

### 9.1 Incorrect File Path

Example:

```bash
ffuf \
  -w missing.txt \
  -u https://lab.local/FUZZ
```

If the file cannot be found or accessed, FFUF cannot use it.

Check the file path before running the operation.

### 9.2 Empty Wordlist

An empty input file contains no candidate values.

As a result, there is no useful payload collection to process.

### 9.3 Irrelevant Entries

A wordlist containing unrelated values may generate many unnecessary requests.

Choose inputs that match the application and testing objective.

### 9.4 Duplicate Entries

Duplicate values can result in repeated requests.

Removing unnecessary duplicates can make an input collection more efficient.

### 9.5 Incorrect Input Format

The values must be appropriate for their intended request position.

For example, a directory-name wordlist may not be suitable for testing numeric product identifiers.

### 9.6 Unexpected Generated Input

When using `--input-cmd`, verify the external command's output independently.

For example:

```bash
seq 1 10
```

Understanding the generated values helps prevent mistakes during execution.

## 10. Practical Exercise

Use a local web application or another target you are authorized to test.

### Task 1 — Create a Wordlist

Create a file named `directories.txt`:

```text
admin
login
dashboard
api
uploads
assets
```

Run:

```bash
ffuf \
  -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Identify how each line becomes a candidate request.

### Task 2 — Compare Wordlist Categories

Create three files:

`directories.txt`:

```text
admin
dashboard
uploads
```

`files.txt`:

```text
robots.txt
config.php
backup.zip
```

`parameters.txt`:

```text
id
page
search
category
```

Explain why each file is suitable for a different fuzzing objective.

### Task 3 — Standard Input

Run:

```bash
printf "admin\nlogin\napi\n" | ffuf \
  -w - \
  -u http://127.0.0.1:8000/FUZZ
```

Explain how FFUF receives input without reading a wordlist file directly.

### Task 4 — Dynamic Input

Run:

```bash
ffuf \
  --input-cmd "seq 1 20" \
  --input-num 20 \
  -u http://127.0.0.1:8000/item/FUZZ
```

Answer:

1. Which command generates the input?
2. What does `--input-num` control?
3. What values are generated?
4. Why might dynamic input be useful?

### Task 5 — Multiple Input Sources

Create:

`users.txt`:

```text
admin
guest
```

`roles.txt`:

```text
viewer
editor
```

Run:

```bash
ffuf \
  -w users.txt:USER \
  -w roles.txt:ROLE \
  -u http://127.0.0.1:8000/USER/ROLE
```

Identify the input sources and their corresponding keywords.

### Task 6 — Wordlist Selection

Imagine you are testing an inventory management application.

Create a list of ten candidate resource names that would be relevant to this application.

Explain why you selected each category of input.

## 11. Key Takeaways

- Wordlists provide candidate values for fuzzing operations.
- Different testing objectives require different input collections.
- The `-w` option loads a wordlist.
- FFUF can receive input through standard input using `-w -`.
- The `--input-cmd` option supports dynamically generated input.
- The `--input-num` option controls the number of generated or consumed input values.
- `FFUF_NUM` provides an input index to external input commands.
- Multiple input sources can be associated with custom keywords.
- Wordlist size affects the potential number of requests and execution time.
- Input relevance is often more important than raw wordlist size.
- Always verify input paths, formats, and generated values.

## 12. Next Lesson

In the next lesson, we will examine **URL and Directory Fuzzing**.

We will explore:

- URL structure.
- Directory discovery.
- Path fuzzing.
- Nested paths.
- Trailing slashes.
- Response interpretation.
- Practical directory discovery workflows.

This will be our first detailed examination of a specific web fuzzing technique.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official README](https://github.com/ffuf/ffuf/blob/master/README.md)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [SecLists — Security Tester Wordlists](https://github.com/danielmiessler/SecLists)
- [Go Documentation](https://go.dev/doc/)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>