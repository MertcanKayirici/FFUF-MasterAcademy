# 13 - File and Extension Fuzzing

> **FFUF Master Academy — Part 03: Core Concepts**

## 1. Introduction

Web applications expose more than directories and endpoints. They also serve files with different names and extensions.

These files may include:

- HTML pages.
- Configuration files.
- JSON documents.
- Backup files.
- Log files.
- Static resources.
- Application scripts.
- Exported data.

File and extension fuzzing helps identify candidate files by testing possible filenames and file extensions.

For example, an application may expose:

```text
/index.php
/robots.txt
/sitemap.xml
/config.json
/backup.zip
```

Not every file is linked from the application's visible pages. Some resources may only be discovered by testing candidate names.

In this lesson, we will explore file discovery, extension discovery, FFUF's `-e` option, the `%EXT%` keyword, and practical file fuzzing workflows.

All examples use local or explicitly authorized targets.

## 2. Understanding File Extensions

A file extension is the suffix that commonly indicates a file's format or intended type.

Examples:

| Extension | Common File Type |
|---|---|
| `.html` | HTML document |
| `.php` | PHP script |
| `.js` | JavaScript file |
| `.css` | Stylesheet |
| `.json` | JSON document |
| `.xml` | XML document |
| `.txt` | Plain text |
| `.zip` | ZIP archive |
| `.bak` | Backup file |
| `.log` | Log file |

Extensions can provide useful clues about an application's technology and exposed resources.

However, an extension does not guarantee the actual content or server-side behavior of a file.

## 3. File Name Fuzzing

File name fuzzing tests candidate filenames against a web application.

Consider the following wordlist:

`files.txt`

```text
index
robots
sitemap
config
backup
```

A basic FFUF command:

```bash
ffuf \
  -w files.txt \
  -u http://127.0.0.1:8000/FUZZ
```

This generates candidate paths:

```text
/index
/robots
/sitemap
/config
/backup
```

This approach tests the supplied names without automatically adding extensions.

If the application expects filenames with extensions, the candidates may need to include them.

Example wordlist:

```text
index.php
robots.txt
sitemap.xml
config.json
backup.zip
```

The command remains:

```bash
ffuf \
  -w files.txt \
  -u http://127.0.0.1:8000/FUZZ
```

The important distinction is that the wordlist determines the complete candidate value.

## 4. Extension Fuzzing

Extension fuzzing tests different extensions against a filename.

For example, imagine an application that may contain one of these files:

```text
index.php
index.html
index.txt
index.json
```

Instead of creating a separate wordlist containing every complete filename, FFUF can use its extension option.

### 4.1 Understanding the -e Option

The `-e` option specifies extensions to append to the wordlist entries.

Example:

```bash
ffuf \
  -w files.txt \
  -e .php,.html,.txt \
  -u http://127.0.0.1:8000/FUZZ
```

If `files.txt` contains:

```text
index
robots
config
```

FFUF can test candidate paths such as:

```text
/index.php
/index.html
/index.txt

/robots.php
/robots.html
/robots.txt

/config.php
/config.html
/config.txt
```

### 4.2 Understanding Extension Syntax

Extensions are supplied as a comma-separated list.

Example:

```bash
-e .php,.html,.json,.xml
```

The leading dot is part of the extension value.

Choose extensions based on the application being tested.

### 4.3 Extension Fuzzing Example

Assume you are testing a local PHP application.

Use:

```bash
ffuf \
  -w files.txt \
  -e .php,.html,.txt \
  -u http://127.0.0.1:8000/FUZZ
```

This tests the candidate filenames with the selected extensions.

The objective is to identify differences in the server's responses.

## 5. The %EXT% Keyword

FFUF also provides the `%EXT%` keyword for extension-based fuzzing.

This keyword allows the extension to be inserted at a specific position in the URL.

Example:

```bash
ffuf \
  -w files.txt \
  -w extensions.txt \
  -u http://127.0.0.1:8000/FUZZ%EXT%
```

Example `files.txt`:

```text
index
config
backup
```

Example `extensions.txt`:

```text
.php
.html
.json
```

The `%EXT%` keyword represents the extension input.

Conceptually, candidate paths include:

```text
/index.php
/index.html
/index.json

/config.php
/config.html
/config.json

/backup.php
/backup.html
/backup.json
```

### 5.1 -e Versus %EXT%

These approaches serve related purposes but offer different input structures.

| Feature | `-e` | `%EXT%` |
|---|---|---|
| Extension source | Command-line option | Separate wordlist |
| Input configuration | Inline extension list | Wordlist-based |
| Placement | Appends extensions to wordlist entries | Inserts extension at the keyword position |
| Flexibility | Convenient for a small fixed list | Useful when extensions are maintained separately |

Use `-e` when you want to supply a short list of extensions directly.

Use `%EXT%` when you want extension values to come from a separate input source.

## 6. Backup and Alternate File Names

Applications may have files with alternate names or backup-related suffixes.

Examples include:

```text
config.php.bak
database.sql
index.php.old
settings.json.backup
```

These filenames may exist because of:

- Manual backups.
- Deployment processes.
- Development workflows.
- Migration operations.
- Application maintenance.

Their presence does not automatically indicate a vulnerability.

The security impact depends on whether sensitive information is exposed and whether the resource is accessible without appropriate authorization.

### 6.1 Candidate Backup Names

A dedicated wordlist can contain candidate backup filenames:

`backup-files.txt`

```text
config.php.bak
config.php.old
database.sql
settings.json.backup
index.html.bak
```

Run:

```bash
ffuf \
  -w backup-files.txt \
  -u http://127.0.0.1:8000/FUZZ
```

### 6.2 Separate Wordlists by Purpose

Maintaining separate input collections can make results easier to interpret.

For example:

```text
wordlists/
├── directories.txt
├── files.txt
├── extensions.txt
└── backup-files.txt
```

Each collection has a distinct testing purpose.

## 7. Interpreting File Discovery Results

A response should be evaluated using more than its HTTP status code.

FFUF provides several useful response characteristics:

- Status code.
- Response size.
- Word count.
- Line count.
- Response time.
- Redirect behavior.

Example:

```text
/index.php       200
/robots.txt      200
/config.json     403
/backup.zip      404
```

Possible interpretations:

| Candidate | Response | Initial Interpretation |
|---|---|---|
| `/index.php` | 200 | Content was returned |
| `/robots.txt` | 200 | Content was returned |
| `/config.json` | 403 | Access was denied |
| `/backup.zip` | 404 | Resource was not found |

These are preliminary observations, not confirmed security findings.

### 7.1 Inspecting Response Differences

Imagine that an application returns:

```text
/random-file.php     200    1200
/unknown-file.php    200    1200
/config.php          200    3400
```

The first two responses have identical sizes.

This may indicate that the application returns a generic page for nonexistent files.

The different size of `/config.php` may justify further investigation.

### 7.2 Soft 404 Responses

A soft 404 occurs when an application returns a response that looks successful, such as HTTP 200, even though the requested resource does not exist.

This can make file discovery more difficult.

To identify this behavior:

1. Request a clearly nonexistent filename.
2. Record its status code.
3. Record its response size.
4. Compare it with candidate file responses.
5. Investigate meaningful differences.

## 8. Matching and Filtering File Results

FFUF provides matchers and filters that help reduce irrelevant output.

### 8.1 Match Specific Status Codes

Use `-mc`:

```bash
ffuf \
  -w files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200,301,302,403
```

This selects responses with the specified status codes.

### 8.2 Filter Not Found Responses

Use `-fc`:

```bash
ffuf \
  -w files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fc 404
```

### 8.3 Filter by Response Size

Use `-fs`:

```bash
ffuf \
  -w files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fs 1200
```

This excludes responses matching the specified size.

### 8.4 Combine Extension Fuzzing and Filtering

Example:

```bash
ffuf \
  -w files.txt \
  -e .php,.html,.json \
  -u http://127.0.0.1:8000/FUZZ \
  -fc 404
```

This tests the supplied filenames with the selected extensions while filtering HTTP 404 responses.

Matchers and filters are explored in more detail in Part 04.

## 9. A Structured File Discovery Workflow

A practical workflow can be divided into several stages.

### Stage 1 — Understand the Application

Identify the application type and determine which file formats are relevant.

For example, a PHP application may use:

```text
.php
.html
.json
.txt
```

### Stage 2 — Select Candidate Filenames

Create a focused wordlist:

```text
index
robots
sitemap
config
backup
```

### Stage 3 — Test Complete Filenames

If extensions are already included in the wordlist:

```bash
ffuf \
  -w files.txt \
  -u http://127.0.0.1:8000/FUZZ
```

### Stage 4 — Test Multiple Extensions

If the wordlist contains extensionless filenames:

```bash
ffuf \
  -w files.txt \
  -e .php,.html,.json \
  -u http://127.0.0.1:8000/FUZZ
```

### Stage 5 — Analyze Results

Compare response characteristics and investigate unusual results.

### Stage 6 — Document Findings

Record the candidate path, response behavior, and verification status.

Do not download or inspect sensitive files unless that activity is explicitly authorized.

## 10. Common Mistakes

### 10.1 Confusing File and Directory Wordlists

A directory wordlist and a file wordlist may contain different types of candidate values.

Choose the collection according to the intended test.

### 10.2 Forgetting Extensions

A candidate such as `config` may not match an actual file named `config.php`.

Use complete filenames or extension fuzzing when appropriate.

### 10.3 Using Irrelevant Extensions

Testing every possible extension can produce unnecessary requests.

Choose extensions based on the application and testing objective.

### 10.4 Misunderstanding %EXT%

`%EXT%` is an input keyword, not a literal extension.

It must be supplied through an appropriate input source.

### 10.5 Treating Every 200 Response as a Real File

A successful status code does not guarantee that the requested file exists.

Check response content characteristics and compare against a known nonexistent path.

### 10.6 Ignoring Backup Naming Conventions

Some applications may expose alternate filenames that are not linked from the interface.

Use dedicated candidate lists when these files are relevant to the authorized assessment.

### 10.7 Overlooking Access Restrictions

A 401 or 403 response may indicate an access-control boundary.

Do not assume that discovering a restricted path grants permission to access its contents.

## 11. Practical Lab

Use a local web server or an application you are explicitly authorized to test.

### Task 1 — Create a File Wordlist

Create `files.txt`:

```text
index.php
robots.txt
sitemap.xml
config.json
backup.zip
```

Run:

```bash
ffuf \
  -w files.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Answer:

1. What does each line represent?
2. How many candidate paths are generated?
3. Which responses are different?

### Task 2 — Extension Fuzzing

Create `names.txt`:

```text
index
config
backup
```

Run:

```bash
ffuf \
  -w names.txt \
  -e .php,.html,.json \
  -u http://127.0.0.1:8000/FUZZ
```

Answer:

1. What does `-e` do?
2. Which extensions are tested?
3. How does FFUF construct the candidate filenames?

### Task 3 — Separate Extension Input

Create `extensions.txt`:

```text
.php
.html
.json
```

Run:

```bash
ffuf \
  -w names.txt \
  -w extensions.txt \
  -u http://127.0.0.1:8000/FUZZ%EXT%
```

Answer:

1. What does `%EXT%` represent?
2. Why is a second input source used?
3. How does this approach differ from `-e`?

### Task 4 — Response Analysis

Compare the responses from:

```text
/random-file.php
/index.php
/config.php
```

Record:

- HTTP status code.
- Response size.
- Word count.
- Line count.
- Response time.

Explain which response characteristics could help distinguish a real file from a generic error page.

### Task 5 — Backup File Discovery

Create `backup-files.txt`:

```text
config.php.bak
config.php.old
database.sql
settings.json.backup
index.html.bak
```

Run:

```bash
ffuf \
  -w backup-files.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Answer:

1. Why are these filenames grouped separately?
2. What might an exposed backup file contain?
3. Why does file discovery require careful verification?

### Task 6 — Write a File Discovery Report

Document your results in a short report.

Include:

- Testing objective.
- Input wordlists.
- Extensions tested.
- FFUF command used.
- Interesting responses.
- False-positive considerations.
- Final observations.

## 12. Key Takeaways

- File fuzzing tests candidate filenames against a web application.
- Extension fuzzing tests alternative file extensions.
- The `-e` option appends specified extensions to wordlist entries.
- The `%EXT%` keyword supports extension input from a separate wordlist.
- Backup-related filenames can be included in dedicated wordlists.
- HTTP status codes alone are insufficient to confirm file existence.
- Response size and other characteristics help identify unusual results.
- Soft 404 responses can produce misleading results.
- Matchers and filters help reduce irrelevant output.
- Every discovered resource requires appropriate verification.
- Testing must remain within the authorized scope.

## 13. Next Lesson

In the next lesson, we will examine **HTTP Header Fuzzing**.

Topics will include:

- HTTP request headers.
- Header structure.
- Custom header injection.
- The `-H` option.
- Header value fuzzing.
- Host header considerations.
- Practical header fuzzing workflows.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official README](https://github.com/ffuf/ffuf/blob/master/README.md)
- [FFUF Official Wiki — CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [SecLists — Discovery Wordlists](https://github.com/danielmiessler/SecLists)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>