# 09 - Extension Fuzzing

> **FFUF Master Academy — Course 09**

## 1. Introduction

Web applications use different file extensions depending on their programming languages, frameworks, server configurations, and application structure.

For example, a web application may contain:

```text
index.php
login.php
dashboard.html
config.bak
robots.txt
```

Knowing the name of a resource does not always reveal its actual filename. A page called `login` might exist as `login.php`, `login.html`, or another extension.

Extension fuzzing helps identify these possibilities by testing different file extensions against a target.

In this lesson, we will explore FFUF's extension handling, understand the `-e` and `-D` options, combine filenames with extensions, and analyze the results.

## 2. What Is Extension Fuzzing?

Extension fuzzing is the process of testing different file extensions to identify resources that may exist on a web server.

Consider the following filename:

```text
index
```

Possible extensions include:

```text
index.php
index.html
index.htm
index.txt
index.bak
```

Instead of testing every filename manually, FFUF can automatically expand wordlist entries with selected extensions.

This is particularly useful when:

- The application technology is not fully known.
- The original filename is known but its extension is unknown.
- Common backup or alternative file extensions need to be tested.
- A directory discovery operation has identified interesting paths.

## 3. Understanding the -e Option

FFUF provides the `-e` option to specify extensions that should be appended to wordlist entries.

The basic syntax is:

```bash
ffuf -w wordlist.txt -u http://127.0.0.1:8080/FUZZ -e .php,.html,.txt
```

In this command:

| Component | Description |
|---|---|
| `-w wordlist.txt` | Input wordlist |
| `-u` | Target URL |
| `FUZZ` | Input replacement keyword |
| `-e` | Defines extensions |
| `.php,.html,.txt` | Extensions to test |

Suppose the wordlist contains:

```text
index
admin
login
```

With the selected extensions, FFUF generates the original entries and their extension variants.

For example:

```text
index
index.php
index.html
index.txt

admin
admin.php
admin.html
admin.txt

login
login.php
login.html
login.txt
```

**Important:** The `-e` option expands the default `FUZZ` keyword. It does not automatically apply to arbitrary custom keywords.

## 4. Understanding Extension Expansion

Extension expansion increases the number of inputs FFUF processes.

Consider a wordlist containing three entries:

```text
admin
login
backup
```

And the following extensions:

```text
.php
.html
.bak
```

The generated input set contains:

- Three original entries.
- Nine extension variants.

<text color="secondary" weight="medium" size="sm">Input expansion example</text>

```text
                 wordlist.txt
                      |
          +-----------+-----------+
          |           |           |
        admin       login       backup
          |           |           |
          v           v           v
       +------+    +------+    +------+
       | .php |    | .php |    | .php |
       | .html|    | .html|    | .html|
       | .bak |    | .bak |    | .bak |
       +------+    +------+    +------+
          |           |           |
          +-----------+-----------+
                      |
                      v
              Generated Inputs
```

The total number of inputs can be calculated as:

\[
N = W \times (E + 1)
\]

Where:

- \(N\) = Total generated inputs.
- \(W\) = Number of wordlist entries.
- \(E\) = Number of selected extensions.

For example:

\[
3 \times (3 + 1) = 12
\]

Therefore, three wordlist entries with three extensions generate twelve inputs.

This calculation assumes that every entry is processed and that no other input or filtering behavior changes the run.

## 5. Choosing Appropriate Extensions

Different application environments use different file extensions.

Selecting relevant extensions can make a fuzzing operation more efficient.

### 5.1 Common Web Application Extensions

| Extension | Common Association |
|---|---|
| `.php` | PHP applications |
| `.html` | HTML documents |
| `.htm` | HTML documents |
| `.asp` | Classic ASP applications |
| `.aspx` | ASP.NET Web Forms |
| `.jsp` | Java Server Pages |
| `.jspx` | Java-based web applications |
| `.json` | JSON resources |
| `.xml` | XML resources |
| `.txt` | Plain-text resources |

These associations are general indicators, not proof of the technology running on a server.

### 5.2 Backup and Temporary Extensions

Backup and temporary files may use extensions such as:

| Extension | Possible Use |
|---|---|
| `.bak` | Backup file |
| `.old` | Previous file version |
| `.backup` | Backup copy |
| `.orig` | Original file |
| `.tmp` | Temporary file |
| `.save` | Saved copy |
| `.zip` | Compressed archive |
| `.tar` | Archive file |
| `.gz` | Compressed file |

These extensions can be relevant during authorized exposure assessments.

An extension alone does not establish that a file is accessible or contains sensitive information.

## 6. Testing Multiple Extensions

You can specify several extensions in a single command.

Example:

```bash
ffuf -w names.txt -u http://127.0.0.1:8080/FUZZ -e .php,.html,.txt,.bak
```

Example wordlist:

```text
index
login
config
backup
```

FFUF tests each original entry and its extension variants.

### 6.1 Using a Focused Extension Set

For a PHP-based lab application, a focused command might be:

```bash
ffuf -w names.txt -u http://127.0.0.1:8080/FUZZ -e .php,.bak,.txt
```

For an application where HTML resources are expected:

```bash
ffuf -w names.txt -u http://127.0.0.1:8080/FUZZ -e .html,.htm,.txt
```

The selected extensions should reflect the testing objective and the application's expected structure.

### 6.2 Avoiding Unnecessary Extensions

Testing too many extensions can increase request volume without improving the quality of discovery.

For example, if a target is known to use a PHP application, testing dozens of unrelated extensions may create unnecessary traffic.

A focused extension list is generally easier to analyze.

## 7. DirSearch Wordlist Compatibility Mode

Some wordlists use a special placeholder called `%EXT%`.

This placeholder identifies where a file extension should be inserted.

Example wordlist:

```text
index%EXT%
admin%EXT%
login%EXT%
backup%EXT%
```

FFUF supports this format through the `-D` option.

### 7.1 Using -D with -e

Example command:

```bash
ffuf -w dirsearch-list.txt -u http://127.0.0.1:8080/FUZZ -D -e .php,.html
```

In this command:

| Option | Description |
|---|---|
| `-w` | Specifies the wordlist |
| `-u` | Defines the target |
| `-D` | Enables DirSearch compatibility mode |
| `-e` | Specifies the extensions |

For the following entry:

```text
index%EXT%
```

FFUF generates:

```text
index.php
index.html
```

The `%EXT%` placeholder is replaced with each selected extension.

### 7.2 Entries Without %EXT%

Consider this wordlist:

```text
index%EXT%
admin%EXT%
robots.txt
backup%EXT%
```

Entries without `%EXT%` are used as they are.

For example:

```text
robots.txt
```

remains unchanged.

This behavior allows a wordlist to contain both extension placeholders and fixed filenames.

## 8. Understanding -e and -D

The `-e` and `-D` options are related, but they perform different operations.

| Feature | `-e` | `-D` with `-e` |
|---|---|---|
| Purpose | Appends extensions to wordlist entries | Replaces `%EXT%` placeholders |
| Wordlist format | Ordinary entries | Entries containing `%EXT%` |
| Example input | `admin` | `admin%EXT%` |
| Example output | `admin.php` | `admin.php` |
| Requires `%EXT%` | No | Yes, for extension replacement |

### 8.1 Standard Extension Expansion

Wordlist:

```text
admin
login
```

Command:

```bash
ffuf -w wordlist.txt -u http://127.0.0.1:8080/FUZZ -e .php,.html
```

The extensions are appended to each entry.

### 8.2 DirSearch Compatibility Expansion

Wordlist:

```text
admin%EXT%
login%EXT%
```

Command:

```bash
ffuf -w wordlist.txt -u http://127.0.0.1:8080/FUZZ -D -e .php,.html
```

The `%EXT%` placeholder is replaced with the selected extensions.

**Important:** These are two different input formats. Choose the method that matches the structure of your wordlist.

## 9. Extension Fuzzing Inside Directories

Extension fuzzing can also be performed inside a known directory.

For example:

```bash
ffuf -w names.txt -u http://127.0.0.1:8080/admin/FUZZ -e .php,.html,.bak
```

This tests files inside the `/admin/` directory.

Possible requests include:

```text
/admin/index
/admin/index.php
/admin/index.html
/admin/index.bak

/admin/config
/admin/config.php
/admin/config.html
/admin/config.bak
```

This approach is useful when a directory has already been discovered and you want to investigate its possible files.

## 10. Analyzing Extension Fuzzing Results

Extension fuzzing can produce many responses.

The goal is not simply to find responses with a successful status code. You must determine which results represent meaningful resources.

An example output:

```text
index.php       [Status: 200, Size: 1240]
login.php       [Status: 200, Size: 1850]
config.bak      [Status: 403, Size: 153]
backup.zip      [Status: 404, Size: 142]
```

Consider the following questions:

- Does the response indicate that the resource is accessible?
- Does the response redirect to another location?
- Is access restricted?
- Does the response body contain meaningful content?
- Does the server return similar responses for nonexistent files?

### 10.1 Comparing Responses

Different files can produce different response sizes and structures.

For example:

| Resource | Status | Size | Initial Interpretation |
|---|---:|---:|---|
| `index.php` | 200 | 1240 | Successful response |
| `login.php` | 200 | 1850 | Successful response |
| `config.bak` | 403 | 153 | Access restricted |
| `backup.zip` | 404 | 142 | Not found response |

A `403` response deserves investigation, but it does not independently prove that the requested file exists.

Likewise, a `200` response should be inspected to confirm that it is not a generic application page.

## 11. Filtering Extension Fuzzing Results

Matchers and filters can help reduce irrelevant responses.

### 11.1 Matching Selected Status Codes

The `-mc` option selects status codes to display.

Example:

```bash
ffuf -w names.txt -u http://127.0.0.1:8080/FUZZ -e .php,.html -mc 200,301,302,403
```

This displays responses matching the selected status codes.

### 11.2 Filtering Common Not Found Responses

The `-fc` option excludes selected status codes.

Example:

```bash
ffuf -w names.txt -u http://127.0.0.1:8080/FUZZ -e .php,.html -fc 404
```

This removes responses with the `404` status code from the displayed results.

### 11.3 Filtering by Response Size

If the application returns a consistent response size for nonexistent resources, the `-fs` option can help remove that noise.

Example:

```bash
ffuf -w names.txt -u http://127.0.0.1:8080/FUZZ -e .php,.html -fs 142
```

This filters responses with a size of 142 bytes.

Before applying filters, establish a baseline response using a path that is expected not to exist.

## 12. Practical Fuzzing Workflow

The following workflow combines the techniques covered in this lesson.

### Step 1 — Prepare a Filename Wordlist

Create `names.txt`:

```text
index
login
admin
config
backup
```

### Step 2 — Select Relevant Extensions

For this example:

```text
.php
.html
.txt
.bak
```

### Step 3 — Run Extension Fuzzing

```bash
ffuf -w names.txt -u http://127.0.0.1:8080/FUZZ -e .php,.html,.txt,.bak
```

### Step 4 — Review the Results

Record:

- Discovered filenames
- File extensions
- HTTP status codes
- Response sizes
- Redirect behavior

### Step 5 — Investigate Interesting Results

Inspect relevant resources manually within the authorized lab environment.

Do not assume that a discovered filename represents a security vulnerability.

## 13. Common Mistakes

| Mistake | Why It Is a Problem | Solution |
|---|---|---|
| Forgetting the leading dot in extensions | Produces incorrect filename formats | Use extensions such as `.php` |
| Using too many extensions | Increases unnecessary requests | Select relevant extensions |
| Using `-D` with an ordinary wordlist | The expected `%EXT%` placeholders may be missing | Check the wordlist format |
| Forgetting `-e` when using `-D` | No extension list is available for replacement | Provide extensions with `-e` |
| Expecting `-e` to expand custom keywords | Extension expansion applies to the default `FUZZ` keyword | Use the appropriate input format |
| Treating every `403` as a confirmed file | Access restrictions do not prove resource existence | Compare response behavior |
| Ignoring generic responses | False positives may appear in the output | Establish a baseline and analyze responses |

## 14. Practical Exercise

Complete the following exercises using a local lab application.

**Exercise 1 — Create a Filename Wordlist**

Create `names.txt` containing:

```text
index
login
admin
config
backup
```

**Exercise 2 — Basic Extension Fuzzing**

Construct a command that:

- Uses `names.txt`.
- Targets `http://127.0.0.1:8080/FUZZ`.
- Tests `.php`, `.html`, and `.txt`.

**Exercise 3 — Backup Extension Testing**

Modify your command to test:

```text
.bak
.old
.backup
```

Compare the generated inputs.

**Exercise 4 — DirSearch Compatibility**

Create a wordlist containing:

```text
index%EXT%
admin%EXT%
backup%EXT%
```

Use `-D` and `-e` to test `.php` and `.html`.

**Exercise 5 — Extension Fuzzing Inside a Directory**

Construct a command that tests filenames and extensions inside:

```text
http://127.0.0.1:8080/admin/FUZZ
```

**Exercise 6 — Result Analysis**

Review your results and identify:

1. Which resources returned `200`?
2. Which resources returned redirects?
3. Which resources returned `403`?
4. Which responses appear to be generic?
5. Which results require further investigation?

## 15. Key Takeaways

- Extension fuzzing tests different file extensions against wordlist entries.
- The `-e` option accepts a comma-separated extension list.
- Standard extension expansion appends extensions to the default `FUZZ` keyword entries.
- The `-D` option enables DirSearch-style `%EXT%` compatibility mode.
- `-D` must be used together with `-e` to replace extension placeholders.
- Extension fuzzing can be performed inside known directories.
- Larger extension lists increase the number of generated inputs.
- HTTP status codes and response sizes help analyze results but do not independently confirm a resource's significance.
- Focused wordlists and relevant extensions make discovery more efficient.

## 16. Next Lesson

**Lesson 10 — HTTP Methods and Request Construction**

In the next lesson, we will examine HTTP methods and learn how FFUF constructs requests using options such as `-X`, `-H`, and `-d`.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Input Methods — Extensions](https://github.com/ffuf/ffuf/wiki/Input-methods)
- [FFUF CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Official Documentation](https://github.com/ffuf/ffuf/wiki)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p># 09 - Extension Fuzzing

> **FFUF Master Academy — Course 09**

## 1. Introduction

Web applications use different file extensions depending on their programming languages, frameworks, server configurations, and application structure.

For example, a web application may contain:

```text
index.php
login.php
dashboard.html
config.bak
robots.txt
```

Knowing the name of a resource does not always reveal its actual filename. A page called `login` might exist as `login.php`, `login.html`, or another extension.

Extension fuzzing helps identify these possibilities by testing different file extensions against a target.

In this lesson, we will explore FFUF's extension handling, understand the `-e` and `-D` options, combine filenames with extensions, and analyze the results.

## 2. What Is Extension Fuzzing?

Extension fuzzing is the process of testing different file extensions to identify resources that may exist on a web server.

Consider the following filename:

```text
index
```

Possible extensions include:

```text
index.php
index.html
index.htm
index.txt
index.bak
```

Instead of testing every filename manually, FFUF can automatically expand wordlist entries with selected extensions.

This is particularly useful when:

- The application technology is not fully known.
- The original filename is known but its extension is unknown.
- Common backup or alternative file extensions need to be tested.
- A directory discovery operation has identified interesting paths.

## 3. Understanding the -e Option

FFUF provides the `-e` option to specify extensions that should be appended to wordlist entries.

The basic syntax is:

```bash
ffuf -w wordlist.txt -u http://127.0.0.1:8080/FUZZ -e .php,.html,.txt
```

In this command:

| Component | Description |
|---|---|
| `-w wordlist.txt` | Input wordlist |
| `-u` | Target URL |
| `FUZZ` | Input replacement keyword |
| `-e` | Defines extensions |
| `.php,.html,.txt` | Extensions to test |

Suppose the wordlist contains:

```text
index
admin
login
```

With the selected extensions, FFUF generates the original entries and their extension variants.

For example:

```text
index
index.php
index.html
index.txt

admin
admin.php
admin.html
admin.txt

login
login.php
login.html
login.txt
```

**Important:** The `-e` option expands the default `FUZZ` keyword. It does not automatically apply to arbitrary custom keywords.

## 4. Understanding Extension Expansion

Extension expansion increases the number of inputs FFUF processes.

Consider a wordlist containing three entries:

```text
admin
login
backup
```

And the following extensions:

```text
.php
.html
.bak
```

The generated input set contains:

- Three original entries.
- Nine extension variants.

<text color="secondary" weight="medium" size="sm">Input expansion example</text>

```text
                 wordlist.txt
                      |
          +-----------+-----------+
          |           |           |
        admin       login       backup
          |           |           |
          v           v           v
       +------+    +------+    +------+
       | .php |    | .php |    | .php |
       | .html|    | .html|    | .html|
       | .bak |    | .bak |    | .bak |
       +------+    +------+    +------+
          |           |           |
          +-----------+-----------+
                      |
                      v
              Generated Inputs
```

The total number of inputs can be calculated as:

\[
N = W \times (E + 1)
\]

Where:

- \(N\) = Total generated inputs.
- \(W\) = Number of wordlist entries.
- \(E\) = Number of selected extensions.

For example:

\[
3 \times (3 + 1) = 12
\]

Therefore, three wordlist entries with three extensions generate twelve inputs.

This calculation assumes that every entry is processed and that no other input or filtering behavior changes the run.

## 5. Choosing Appropriate Extensions

Different application environments use different file extensions.

Selecting relevant extensions can make a fuzzing operation more efficient.

### 5.1 Common Web Application Extensions

| Extension | Common Association |
|---|---|
| `.php` | PHP applications |
| `.html` | HTML documents |
| `.htm` | HTML documents |
| `.asp` | Classic ASP applications |
| `.aspx` | ASP.NET Web Forms |
| `.jsp` | Java Server Pages |
| `.jspx` | Java-based web applications |
| `.json` | JSON resources |
| `.xml` | XML resources |
| `.txt` | Plain-text resources |

These associations are general indicators, not proof of the technology running on a server.

### 5.2 Backup and Temporary Extensions

Backup and temporary files may use extensions such as:

| Extension | Possible Use |
|---|---|
| `.bak` | Backup file |
| `.old` | Previous file version |
| `.backup` | Backup copy |
| `.orig` | Original file |
| `.tmp` | Temporary file |
| `.save` | Saved copy |
| `.zip` | Compressed archive |
| `.tar` | Archive file |
| `.gz` | Compressed file |

These extensions can be relevant during authorized exposure assessments.

An extension alone does not establish that a file is accessible or contains sensitive information.

## 6. Testing Multiple Extensions

You can specify several extensions in a single command.

Example:

```bash
ffuf -w names.txt -u http://127.0.0.1:8080/FUZZ -e .php,.html,.txt,.bak
```

Example wordlist:

```text
index
login
config
backup
```

FFUF tests each original entry and its extension variants.

### 6.1 Using a Focused Extension Set

For a PHP-based lab application, a focused command might be:

```bash
ffuf -w names.txt -u http://127.0.0.1:8080/FUZZ -e .php,.bak,.txt
```

For an application where HTML resources are expected:

```bash
ffuf -w names.txt -u http://127.0.0.1:8080/FUZZ -e .html,.htm,.txt
```

The selected extensions should reflect the testing objective and the application's expected structure.

### 6.2 Avoiding Unnecessary Extensions

Testing too many extensions can increase request volume without improving the quality of discovery.

For example, if a target is known to use a PHP application, testing dozens of unrelated extensions may create unnecessary traffic.

A focused extension list is generally easier to analyze.

## 7. DirSearch Wordlist Compatibility Mode

Some wordlists use a special placeholder called `%EXT%`.

This placeholder identifies where a file extension should be inserted.

Example wordlist:

```text
index%EXT%
admin%EXT%
login%EXT%
backup%EXT%
```

FFUF supports this format through the `-D` option.

### 7.1 Using -D with -e

Example command:

```bash
ffuf -w dirsearch-list.txt -u http://127.0.0.1:8080/FUZZ -D -e .php,.html
```

In this command:

| Option | Description |
|---|---|
| `-w` | Specifies the wordlist |
| `-u` | Defines the target |
| `-D` | Enables DirSearch compatibility mode |
| `-e` | Specifies the extensions |

For the following entry:

```text
index%EXT%
```

FFUF generates:

```text
index.php
index.html
```

The `%EXT%` placeholder is replaced with each selected extension.

### 7.2 Entries Without %EXT%

Consider this wordlist:

```text
index%EXT%
admin%EXT%
robots.txt
backup%EXT%
```

Entries without `%EXT%` are used as they are.

For example:

```text
robots.txt
```

remains unchanged.

This behavior allows a wordlist to contain both extension placeholders and fixed filenames.

## 8. Understanding -e and -D

The `-e` and `-D` options are related, but they perform different operations.

| Feature | `-e` | `-D` with `-e` |
|---|---|---|
| Purpose | Appends extensions to wordlist entries | Replaces `%EXT%` placeholders |
| Wordlist format | Ordinary entries | Entries containing `%EXT%` |
| Example input | `admin` | `admin%EXT%` |
| Example output | `admin.php` | `admin.php` |
| Requires `%EXT%` | No | Yes, for extension replacement |

### 8.1 Standard Extension Expansion

Wordlist:

```text
admin
login
```

Command:

```bash
ffuf -w wordlist.txt -u http://127.0.0.1:8080/FUZZ -e .php,.html
```

The extensions are appended to each entry.

### 8.2 DirSearch Compatibility Expansion

Wordlist:

```text
admin%EXT%
login%EXT%
```

Command:

```bash
ffuf -w wordlist.txt -u http://127.0.0.1:8080/FUZZ -D -e .php,.html
```

The `%EXT%` placeholder is replaced with the selected extensions.

**Important:** These are two different input formats. Choose the method that matches the structure of your wordlist.

## 9. Extension Fuzzing Inside Directories

Extension fuzzing can also be performed inside a known directory.

For example:

```bash
ffuf -w names.txt -u http://127.0.0.1:8080/admin/FUZZ -e .php,.html,.bak
```

This tests files inside the `/admin/` directory.

Possible requests include:

```text
/admin/index
/admin/index.php
/admin/index.html
/admin/index.bak

/admin/config
/admin/config.php
/admin/config.html
/admin/config.bak
```

This approach is useful when a directory has already been discovered and you want to investigate its possible files.

## 10. Analyzing Extension Fuzzing Results

Extension fuzzing can produce many responses.

The goal is not simply to find responses with a successful status code. You must determine which results represent meaningful resources.

An example output:

```text
index.php       [Status: 200, Size: 1240]
login.php       [Status: 200, Size: 1850]
config.bak      [Status: 403, Size: 153]
backup.zip      [Status: 404, Size: 142]
```

Consider the following questions:

- Does the response indicate that the resource is accessible?
- Does the response redirect to another location?
- Is access restricted?
- Does the response body contain meaningful content?
- Does the server return similar responses for nonexistent files?

### 10.1 Comparing Responses

Different files can produce different response sizes and structures.

For example:

| Resource | Status | Size | Initial Interpretation |
|---|---:|---:|---|
| `index.php` | 200 | 1240 | Successful response |
| `login.php` | 200 | 1850 | Successful response |
| `config.bak` | 403 | 153 | Access restricted |
| `backup.zip` | 404 | 142 | Not found response |

A `403` response deserves investigation, but it does not independently prove that the requested file exists.

Likewise, a `200` response should be inspected to confirm that it is not a generic application page.

## 11. Filtering Extension Fuzzing Results

Matchers and filters can help reduce irrelevant responses.

### 11.1 Matching Selected Status Codes

The `-mc` option selects status codes to display.

Example:

```bash
ffuf -w names.txt -u http://127.0.0.1:8080/FUZZ -e .php,.html -mc 200,301,302,403
```

This displays responses matching the selected status codes.

### 11.2 Filtering Common Not Found Responses

The `-fc` option excludes selected status codes.

Example:

```bash
ffuf -w names.txt -u http://127.0.0.1:8080/FUZZ -e .php,.html -fc 404
```

This removes responses with the `404` status code from the displayed results.

### 11.3 Filtering by Response Size

If the application returns a consistent response size for nonexistent resources, the `-fs` option can help remove that noise.

Example:

```bash
ffuf -w names.txt -u http://127.0.0.1:8080/FUZZ -e .php,.html -fs 142
```

This filters responses with a size of 142 bytes.

Before applying filters, establish a baseline response using a path that is expected not to exist.

## 12. Practical Fuzzing Workflow

The following workflow combines the techniques covered in this lesson.

### Step 1 — Prepare a Filename Wordlist

Create `names.txt`:

```text
index
login
admin
config
backup
```

### Step 2 — Select Relevant Extensions

For this example:

```text
.php
.html
.txt
.bak
```

### Step 3 — Run Extension Fuzzing

```bash
ffuf -w names.txt -u http://127.0.0.1:8080/FUZZ -e .php,.html,.txt,.bak
```

### Step 4 — Review the Results

Record:

- Discovered filenames
- File extensions
- HTTP status codes
- Response sizes
- Redirect behavior

### Step 5 — Investigate Interesting Results

Inspect relevant resources manually within the authorized lab environment.

Do not assume that a discovered filename represents a security vulnerability.

## 13. Common Mistakes

| Mistake | Why It Is a Problem | Solution |
|---|---|---|
| Forgetting the leading dot in extensions | Produces incorrect filename formats | Use extensions such as `.php` |
| Using too many extensions | Increases unnecessary requests | Select relevant extensions |
| Using `-D` with an ordinary wordlist | The expected `%EXT%` placeholders may be missing | Check the wordlist format |
| Forgetting `-e` when using `-D` | No extension list is available for replacement | Provide extensions with `-e` |
| Expecting `-e` to expand custom keywords | Extension expansion applies to the default `FUZZ` keyword | Use the appropriate input format |
| Treating every `403` as a confirmed file | Access restrictions do not prove resource existence | Compare response behavior |
| Ignoring generic responses | False positives may appear in the output | Establish a baseline and analyze responses |

## 14. Practical Exercise

Complete the following exercises using a local lab application.

**Exercise 1 — Create a Filename Wordlist**

Create `names.txt` containing:

```text
index
login
admin
config
backup
```

**Exercise 2 — Basic Extension Fuzzing**

Construct a command that:

- Uses `names.txt`.
- Targets `http://127.0.0.1:8080/FUZZ`.
- Tests `.php`, `.html`, and `.txt`.

**Exercise 3 — Backup Extension Testing**

Modify your command to test:

```text
.bak
.old
.backup
```

Compare the generated inputs.

**Exercise 4 — DirSearch Compatibility**

Create a wordlist containing:

```text
index%EXT%
admin%EXT%
backup%EXT%
```

Use `-D` and `-e` to test `.php` and `.html`.

**Exercise 5 — Extension Fuzzing Inside a Directory**

Construct a command that tests filenames and extensions inside:

```text
http://127.0.0.1:8080/admin/FUZZ
```

**Exercise 6 — Result Analysis**

Review your results and identify:

1. Which resources returned `200`?
2. Which resources returned redirects?
3. Which resources returned `403`?
4. Which responses appear to be generic?
5. Which results require further investigation?

## 15. Key Takeaways

- Extension fuzzing tests different file extensions against wordlist entries.
- The `-e` option accepts a comma-separated extension list.
- Standard extension expansion appends extensions to the default `FUZZ` keyword entries.
- The `-D` option enables DirSearch-style `%EXT%` compatibility mode.
- `-D` must be used together with `-e` to replace extension placeholders.
- Extension fuzzing can be performed inside known directories.
- Larger extension lists increase the number of generated inputs.
- HTTP status codes and response sizes help analyze results but do not independently confirm a resource's significance.
- Focused wordlists and relevant extensions make discovery more efficient.

## 16. Next Lesson

**Lesson 10 — HTTP Methods and Request Construction**

In the next lesson, we will examine HTTP methods and learn how FFUF constructs requests using options such as `-X`, `-H`, and `-d`.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Input Methods — Extensions](https://github.com/ffuf/ffuf/wiki/Input-methods)
- [FFUF CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Official Documentation](https://github.com/ffuf/ffuf/wiki)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>