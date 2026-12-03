# Lab 08 — Extension Enumeration

## 1. Lab Overview

In this lab, you will learn how to discover files by testing different file extensions with FFUF.

File enumeration focuses on discovering potential file names. Extension enumeration builds on that process by testing which file formats may be supported by a web application.

For example, an application might expose:

```text
index.php
index.html
index.json
index.bak
```

Even when you know a possible file name, you may not know its extension. FFUF can automate this process.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand the purpose of extension enumeration.
- Select extensions based on the target application.
- Use the FFUF `-e` option.
- Understand how FFUF expands wordlist entries.
- Perform extension-only fuzzing.
- Use DirSearch compatibility mode.
- Understand custom keyword limitations.
- Identify potential false positives.
- Verify discovered files manually.
- Save and document enumeration results.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| Wordlist | `wordlists/files.txt` |
| HTTP method | GET |
| Target type | Local training application |

**Authorization requirement:** Perform these exercises only against your own training environment or systems for which you have explicit permission.

---

## 2. Understanding Extension Enumeration

A file extension indicates the format or type of a file.

Examples:

| Extension | Common Context |
|---|---|
| `.html` | Static web pages |
| `.php` | PHP applications |
| `.asp` | Classic ASP applications |
| `.aspx` | ASP.NET Web Forms applications |
| `.jsp` | Java web applications |
| `.json` | JSON data or API resources |
| `.xml` | XML documents |
| `.txt` | Plain-text resources |
| `.bak` | Backup-related files |
| `.old` | Older or archived files |
| `.zip` | Archive files |
| `.config` | Configuration-related files |

These extensions are examples, not a universal list of files that should exist on every server.

### Why Extension Enumeration Matters

Consider a web application where you suspect a file named `config` might exist.

You could test:

```text
/config
/config.php
/config.json
/config.xml
/config.bak
```

The filename alone is not enough to determine which resource may be available.

Extension enumeration helps investigate these possibilities systematically.

### Filename vs. Extension

These are two separate components:

```text
config.php
│      │
│      └── Extension
└───────── Filename
```

A useful enumeration workflow tests both components rather than assuming that every application uses the same naming conventions.

---

## 3. Understanding the FFUF `-e` Option

FFUF provides the `-e` option to append extensions to wordlist entries.

Basic syntax:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.txt
```

### Command Breakdown

| Option | Description |
|---|---|
| `-w` | Specifies the wordlist. |
| `-u` | Defines the target URL. |
| `FUZZ` | Marks the insertion point. |
| `-e` | Specifies comma-separated extensions to append. |

### How Extension Expansion Works

Suppose your wordlist contains:

```text
index
login
dashboard
```

And you specify:

```bash
-e .php,.html
```

FFUF tests each word both without an extension and with each supplied extension.

Conceptually, the generated inputs are:

```text
index
index.php
index.html

login
login.php
login.html

dashboard
dashboard.php
dashboard.html
```

This means that three original entries and two extensions produce:

\[
3 \times (1 + 2) = 9
\]

candidate inputs.

### Important Behavior

The `-e` option does not replace the original wordlist entries.

It expands them.

For example:

```bash
-e .php,.html,.txt
```

tests the original entry and its three extension variants.

This behavior is documented in the official FFUF input methods reference.

---

## 4. Preparing the Environment

Start the local training server.

Navigate to the server directory:

```bash
cd ffuf-lab/server
```

Start the server.

**Linux:**

```bash
python3 server.py
```

**Windows:**

```powershell
python server.py
```

Open another terminal and verify connectivity:

```bash
curl -i http://127.0.0.1:8000/
```

Return to the lab workspace:

```bash
cd ffuf-lab
```

Inspect the existing file wordlist:

```bash
cat wordlists/files.txt
```

Windows PowerShell:

```powershell
Get-Content wordlists/files.txt
```

Expected entries:

```text
index
login
dashboard
config
status
readme
robots
```

These entries will be used throughout the lab.

---

## 5. Basic Extension Enumeration

Start with a small, targeted extension set:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.txt
```

This command tests the original filenames and their extension variants.

For example:

```text
/index
/index.php
/index.html
/index.txt
```

```text
/config
/config.php
/config.html
/config.txt
```

### Understanding the Results

Illustrative output:

```text
index.php               [Status: 200, Size: 1250]
login.html              [Status: 200, Size: 980]
robots.txt              [Status: 200, Size: 240]
```

The values are examples only. Actual results depend on the training server.

Do not assume that every example filename or extension exists in the local application.

### Why Start with a Small Extension Set?

A focused extension list:

- Reduces unnecessary requests.
- Makes results easier to investigate.
- Helps you understand application-specific naming conventions.
- Makes comparisons between scans more manageable.

The goal is not to test every possible extension. The goal is to select extensions that make sense for the application being assessed.

---

## 6. Choosing Extensions Based on Application Context

Extension selection should be based on information gathered during reconnaissance.

For example:

| Application Context | Extensions to Consider |
|---|---|
| Static website | `.html`, `.htm`, `.txt` |
| PHP application | `.php`, `.phtml` |
| ASP.NET application | `.aspx`, `.ashx`, `.config` |
| Java application | `.jsp`, `.xml` |
| API-oriented application | `.json`, `.xml` |
| Documentation resources | `.txt`, `.md`, `.xml` |
| Backup-related investigation | `.bak`, `.old`, `.backup` |

These are starting points, not guaranteed indicators of a particular technology.

An application may use URL routing and never expose its source files through direct file paths.

### Example: PHP-Oriented Enumeration

If reconnaissance suggests that the target uses PHP, you might run:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.phtml
```

### Example: Static Resource Enumeration

For a static website:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .html,.htm,.txt
```

### Example: API Resource Enumeration

For an API-oriented application:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .json,.xml
```

The selected extensions should reflect the target's observed behavior and technology.

---

## 7. Extension-Only Fuzzing

The `-e` option is useful when you already have filenames.

Sometimes, however, you want to investigate extension patterns independently.

For this purpose, create a dedicated extension wordlist.

Create:

```text
wordlists/extensions.txt
```

Example contents:

```text
php
html
htm
txt
json
xml
bak
old
```

Now place `FUZZ` after a known filename:

```bash
ffuf \
  -w wordlists/extensions.txt \
  -u http://127.0.0.1:8000/config.FUZZ
```

Conceptually, FFUF generates:

```text
/config.php
/config.html
/config.htm
/config.txt
/config.json
/config.xml
/config.bak
/config.old
```

### Why Use This Method?

Extension-only fuzzing is useful when:

- You already know a possible filename.
- You want to investigate one specific resource.
- You want to compare a controlled set of extensions.
- You do not need to expand every entry in a larger wordlist.

### Important Difference

There are two approaches:

**Filename expansion with `-e`:**

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html
```

**Extension-only fuzzing:**

```bash
ffuf \
  -w wordlists/extensions.txt \
  -u http://127.0.0.1:8000/config.FUZZ
```

The first tests multiple filenames and their extensions.

The second tests multiple extensions against one known filename.

---

## 8. Enumerating Files Under a Known Path

Extension enumeration can also be performed under an application prefix.

For example, suppose you want to investigate resources under `/api`.

You can run:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -e .json,.xml,.txt
```

This produces candidate paths such as:

```text
/api/index
/api/index.json
/api/index.xml
/api/index.txt
```

You can also test a known resource name directly:

```bash
ffuf \
  -w wordlists/extensions.txt \
  -u http://127.0.0.1:8000/api/status.FUZZ
```

This approach is useful when you have already identified an application area and want to investigate its possible file-based resources.

**Important:** A URL prefix such as `/api` does not necessarily represent a physical directory on the server. Modern applications frequently use routing systems to handle these paths.

---

## 9. DirSearch Compatibility Mode

FFUF also supports a compatibility mode for wordlists that use the `%EXT%` placeholder.

This is useful when working with wordlists designed for DirSearch.

Consider this wordlist:

```text
index%EXT%
config%EXT%
backup%EXT%
```

Without compatibility mode, `%EXT%` is treated as part of the input.

To replace the placeholder with supplied extensions, use `-D` together with `-e`.

Example:

```bash
ffuf \
  -w wordlists/dirsearch-files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -D \
  -e .php,.html
```

Conceptually, the entries become:

```text
index.php
index.html

config.php
config.html

backup.php
backup.html
```

### Important Behavior

- `-D` enables DirSearch-style wordlist compatibility.
- `-e` supplies the extensions.
- `%EXT%` is replaced by each supplied extension.
- Lines without the placeholder are used as-is.

### When to Use It

Use this mode when your existing wordlist contains `%EXT%` placeholders.

You do not need `-D` for ordinary wordlists such as:

```text
index
config
backup
```

For those wordlists, the regular `-e` option is sufficient.

---

## 10. Custom FFUF Keywords and Extension Expansion

FFUF supports custom keywords for wordlists.

For example:

```bash
ffuf \
  -w wordlists/files.txt:FILE \
  -u http://127.0.0.1:8000/FILE
```

Here, `FILE` is the custom keyword.

However, there is an important limitation:

**The `-e` extension expansion applies to the default `FUZZ` keyword.**

If you use custom keywords, you should place the extension variants directly in the wordlist.

For example, create:

```text
wordlists/custom-files.txt
```

Contents:

```text
index.php
index.html
config.php
config.json
robots.txt
```

Then run:

```bash
ffuf \
  -w wordlists/custom-files.txt:FILE \
  -u http://127.0.0.1:8000/FILE
```

This avoids relying on extension expansion for a custom keyword.

### Key Takeaway

| Scenario | Recommended Approach |
|---|---|
| Default `FUZZ` keyword | Use `-e` |
| Custom keyword | Include complete filename variants in the wordlist |
| DirSearch `%EXT%` wordlist | Use `-D` with `-e` |

This distinction is important when building more complex enumeration workflows.

---

## 11. Investigating Potential False Positives

Extension enumeration can produce results that look interesting but do not represent real files.

For example:

```text
/config.php
/config.html
/config.json
```

Imagine that all three requests return:

```http
HTTP/1.1 200 OK
Content-Length: 1200
```

This does not establish that all three files exist.

The application may return the same generic response for every unknown path.

### Establish an Invalid-Path Baseline

First, request an invalid path:

```bash
curl -i http://127.0.0.1:8000/this-file-does-not-exist.invalid
```

Record its response characteristics.

Then compare them with interesting FFUF results.

### Useful Comparison Fields

| Field | What to Investigate |
|---|---|
| Status | Does the HTTP status differ? |
| Size | Is the response length different? |
| Words | Does the response contain a different amount of text? |
| Lines | Is the response structure different? |
| Content-Type | Does the server return an expected content type? |
| Headers | Are there meaningful header differences? |
| Body | Does the content identify the requested resource? |
| Redirect | Does the request lead somewhere else? |

### Filtering a Known Response Size

Suppose invalid paths consistently return 1200 bytes.

You can test:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.txt \
  -mc all \
  -fs 1200
```

Here:

- `-mc all` matches all HTTP status codes.
- `-fs 1200` filters responses with a size of 1200 bytes.

The response size is illustrative. Always measure the actual baseline before applying a filter.

Do not filter results before understanding the target's normal response behavior.

---

## 12. Manual Verification with curl

FFUF identifies candidate resources. Manual verification helps determine whether those candidates are meaningful.

Suppose your scan identifies:

```text
/robots.txt
```

Inspect it:

```bash
curl -i http://127.0.0.1:8000/robots.txt
```

For another candidate:

```bash
curl -i http://127.0.0.1:8000/config.php
```

Compare the responses.

### Inspect Only Response Headers

```bash
curl -I http://127.0.0.1:8000/robots.txt
```

Remember that `-I` sends a HEAD request. Some servers handle HEAD and GET differently.

### Follow Redirects

```bash
curl -i -L http://127.0.0.1:8000/robots.txt
```

### Verification Questions

For each interesting result, ask:

1. Does the response contain meaningful content?
2. Is the response different from an invalid-path response?
3. Does the `Content-Type` header make sense?
4. Does the resource contain the expected format?
5. Does the server redirect the request?
6. Is the resource actually accessible?

A successful HTTP response alone does not prove that the requested file exists.

---

## 13. Saving Extension Enumeration Results

Saving results makes it easier to compare different extension sets.

### Save JSON Output

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.txt \
  -o results/extension-enumeration.json \
  -of json
```

Inspect the file:

**Linux:**

```bash
cat results/extension-enumeration.json
```

**Windows PowerShell:**

```powershell
Get-Content results/extension-enumeration.json
```

### Compare Different Extension Sets

Run a PHP-oriented scan:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.phtml \
  -o results/extensions-php.json \
  -of json
```

Run a static-resource scan:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .html,.htm,.txt \
  -o results/extensions-static.json \
  -of json
```

Compare:

- Number of generated candidates.
- Interesting response codes.
- Response sizes.
- Potential false positives.
- Manually verified resources.

The purpose is to understand how extension selection changes the enumeration results.

---

## 14. Common Mistakes

| Mistake | Why It Is a Problem | Recommended Action |
|---|---|---|
| Testing every possible extension | Generates unnecessary requests. | Select extensions based on application context. |
| Forgetting the leading dot in `-e` values | Can produce unintended candidate names. | Use values such as `.php` and `.html`. |
| Assuming `-e` replaces original filenames | Original entries are also tested. | Account for the expansion behavior. |
| Using `-e` with a custom keyword | Extension expansion applies to default `FUZZ`. | Include complete variants in the wordlist. |
| Using `-D` with an ordinary wordlist | Compatibility mode is unnecessary without `%EXT%` placeholders. | Use `-D` only for DirSearch-style lists. |
| Treating every 200 response as a valid file | Generic responses can create false positives. | Compare against an invalid-path baseline. |
| Ignoring Content-Type | The returned content may not match the expected format. | Inspect response headers and body. |
| Assuming `.bak` means a backup exists | A filename candidate is not proof of a real backup. | Verify the resource manually. |
| Forgetting to save results | Makes comparisons difficult. | Save JSON output. |
| Assuming the training server implements every file | The local application has predefined routes and limited file behavior. | Treat unsupported examples as request-construction exercises. |

---

## 15. Practical Exercises

Complete the following exercises using the local training server.

### Exercise 1 — Basic Extension Expansion

Run:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.txt
```

Tasks:

- Observe the generated candidate filenames.
- Identify which original filenames are tested without extensions.
- Calculate the expected number of inputs.
- Record interesting responses.

### Exercise 2 — Compare Extension Sets

Run:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.phtml
```

Then run:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .html,.htm,.txt
```

Tasks:

- Compare the candidate filenames.
- Compare response characteristics.
- Explain why different applications require different extension sets.

### Exercise 3 — Extension-Only Fuzzing

Create:

```text
wordlists/extensions.txt
```

Add:

```text
php
html
txt
json
xml
bak
old
```

Run:

```bash
ffuf \
  -w wordlists/extensions.txt \
  -u http://127.0.0.1:8000/config.FUZZ
```

Tasks:

- Identify the generated paths.
- Record the responses.
- Explain how this differs from using `-e`.

### Exercise 4 — DirSearch Compatibility

Create:

```text
wordlists/dirsearch-files.txt
```

Add:

```text
index%EXT%
config%EXT%
backup%EXT%
```

Run:

```bash
ffuf \
  -w wordlists/dirsearch-files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -D \
  -e .php,.html
```

Tasks:

- Explain what happens to `%EXT%`.
- Identify the generated filename variants.
- Explain why `-D` is necessary for this wordlist format.

### Exercise 5 — Custom Keyword Handling

Create:

```text
wordlists/custom-files.txt
```

Add:

```text
index.php
index.html
config.php
config.json
robots.txt
```

Run:

```bash
ffuf \
  -w wordlists/custom-files.txt:FILE \
  -u http://127.0.0.1:8000/FILE
```

Tasks:

- Identify the custom keyword.
- Explain why complete filename variants are included in the wordlist.
- Compare this approach with the default `FUZZ` keyword.

### Exercise 6 — False-Positive Investigation

Request an invalid file path:

```bash
curl -i http://127.0.0.1:8000/this-file-does-not-exist.invalid
```

Choose an interesting result from your scan.

Tasks:

- Compare HTTP status codes.
- Compare response sizes.
- Compare response headers.
- Compare response bodies.
- Determine whether the candidate behaves differently from the invalid path.

### Exercise 7 — Save and Compare Results

Run:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.txt \
  -o results/extension-enumeration.json \
  -of json
```

Tasks:

- Verify that the JSON file was created.
- Record interesting candidate paths.
- Mark manually verified resources.
- Document possible false positives.

---

## 16. Knowledge Check

Answer these questions before continuing.

**Q1.** What is extension enumeration?

**Q2.** What does the FFUF `-e` option do?

**Q3.** Does `-e` replace original wordlist entries or expand them?

**Q4.** How many candidate inputs are generated from 10 filenames and 4 extensions when using `-e`?

**Q5.** What is the difference between using `-e` and an extension-only wordlist?

**Q6.** What does the `-D` option do?

**Q7.** Why does DirSearch compatibility mode use `%EXT%`?

**Q8.** Does extension expansion apply to custom keywords?

**Q9.** Why should extension selection be based on application context?

**Q10.** Why is a `200 OK` response insufficient to prove that a file exists?

---

## 17. Completion Checklist

- [ ] Started the local training server.
- [ ] Verified the target URL.
- [ ] Inspected the file wordlist.
- [ ] Understood extension enumeration.
- [ ] Used the `-e` option.
- [ ] Calculated extension expansion.
- [ ] Selected extensions based on application context.
- [ ] Created an extension-only wordlist.
- [ ] Performed extension-only fuzzing.
- [ ] Tested enumeration under a known path.
- [ ] Used DirSearch compatibility mode.
- [ ] Tested custom keyword handling.
- [ ] Established an invalid-path baseline.
- [ ] Investigated potential false positives.
- [ ] Verified interesting results manually.
- [ ] Saved JSON output.
- [ ] Completed the practical exercises.
- [ ] Completed the knowledge check.

---

## 18. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 05 | File and Extension Discovery | Introduces file and extension discovery. |
| Lab 07 | File Enumeration | Covers structured file enumeration. |
| Lab 06 | Directory Enumeration | Establishes directory discovery techniques. |
| Lab 09 | Virtual Host Discovery | Introduces virtual host enumeration. |
| Lab 10 | GET Parameter Discovery | Moves from path discovery to parameter discovery. |
| Lab 22 | Advanced Matching and Filtering | Explores advanced response analysis. |
| Lab 25 | Encoding and Payload Transformation | Covers payload transformation techniques. |

---

## 19. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF Input Methods — Extensions and DirSearch Compatibility](https://github.com/ffuf/ffuf/wiki/Input-methods)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Matching and Filtering](https://github.com/ffuf/ffuf/wiki#matching-and-filtering)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 08 — Extension Enumeration<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>