# Lab 05 — File and Extension Discovery

## 1. Lab Overview

In this lab, you will learn how to discover files and identify potentially valid file extensions using FFUF.

Directory discovery focuses on finding paths such as `/admin` and `/uploads`. File discovery goes one step further by testing possible filenames and extensions within an application.

For example, a web application might contain:

```text
/
├── index.php
├── login.php
├── config.php
├── robots.txt
├── readme.md
└── backup.zip
```

Some files may be publicly accessible even when they are not linked from the application's navigation.

### Learning Objectives

By the end of this lab, you should be able to:

- Explain the difference between directory and file discovery.
- Perform file discovery with FFUF.
- Understand extension fuzzing.
- Use the `-e` option to expand wordlist entries.
- Test multiple file extensions.
- Interpret file discovery responses.
- Recognize false positives and misleading responses.
- Save and inspect scan results.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| File wordlist | `wordlists/files.txt` |
| Extension examples | `.php`, `.txt`, `.html`, `.bak` |
| Target type | Local training application |

**Scope:** All exercises in this lab use the local training environment. Do not test files or extensions against systems without authorization.

---

## 2. Understanding File Discovery

File discovery is the process of identifying files that may exist within a web application.

A web application can expose several types of files:

| File Type | Examples | Potential Purpose |
|---|---|---|
| Web pages | `index.html`, `login.php` | Application pages |
| Configuration | `config.php`, `settings.json` | Application configuration |
| Documentation | `readme.md`, `documentation.txt` | Project information |
| API resources | `status.json`, `users.xml` | Application data |
| Backup files | `backup.zip`, `database.bak` | Backup artifacts |
| Text resources | `robots.txt`, `sitemap.xml` | Website metadata |

Not every file is sensitive or accessible. The goal is to identify valid resources and understand their responses.

### Directory Discovery vs. File Discovery

| Feature | Directory Discovery | File Discovery |
|---|---|---|
| Main target | Directory paths | File paths |
| Example | `/admin` | `/admin.php` |
| Input examples | `admin`, `backup` | `config`, `login` |
| Common objective | Discover application locations | Discover individual resources |
| Typical technique | Path fuzzing | Filename and extension fuzzing |

A directory can contain multiple files, and a file can exist directly under the web root.

---

## 3. Preparing the Lab Environment

Make sure the local training server is running.

Navigate to:

```bash
cd ffuf-lab/server
```

Start the server:

**Linux:**

```bash
python3 server.py
```

**Windows:**

```powershell
python server.py
```

Verify connectivity from another terminal:

```bash
curl -i http://127.0.0.1:8000/
```

You should receive an HTTP response from the local application.

Return to the lab workspace:

```bash
cd ffuf-lab
```

---

## 4. Inspecting the File Wordlist

The lab workspace contains:

```text
wordlists/
└── files.txt
```

Inspect its contents:

**Linux:**

```bash
cat wordlists/files.txt
```

**Windows PowerShell:**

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

These entries represent possible filenames.

For example:

| Wordlist Entry | Potential File |
|---|---|
| `index` | `index` |
| `login` | `login` |
| `dashboard` | `dashboard` |
| `config` | `config` |
| `status` | `status` |
| `readme` | `readme` |
| `robots` | `robots` |

Notice that the wordlist does not contain extensions.

This is intentional. You will add extensions during the next exercises.

---

## 5. Basic File Discovery

The simplest approach is to fuzz filenames directly.

Run:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ
```

FFUF replaces `FUZZ` with every entry in the wordlist.

Example requests:

```http
GET /index HTTP/1.1
Host: 127.0.0.1:8000
```

```http
GET /login HTTP/1.1
Host: 127.0.0.1:8000
```

```http
GET /config HTTP/1.1
Host: 127.0.0.1:8000
```

This command tests filenames without adding extensions.

### Understanding the Results

Illustrative output:

```text
index                   [Status: 200, Size: 1200, Words: 90, Lines: 40]
login                   [Status: 200, Size: 950, Words: 65, Lines: 30]
```

The output is only an example. Actual responses depend on the local server implementation.

At this stage, you should understand that a filename without an extension can still be a valid resource.

However, many applications use extensions such as `.php`, `.html`, `.txt`, or `.json`.

That is where extension fuzzing becomes useful.

---

## 6. Understanding File Extensions

A file extension usually indicates the file format or type.

Examples:

| Extension | Common Usage |
|---|---|
| `.php` | PHP application files |
| `.html` | HTML documents |
| `.htm` | HTML documents |
| `.txt` | Plain text files |
| `.json` | JSON data |
| `.xml` | XML documents |
| `.js` | JavaScript files |
| `.css` | Stylesheets |
| `.bak` | Backup-related files |
| `.old` | Older file copies |
| `.zip` | ZIP archives |
| `.sql` | SQL-related files or exports |
| `.conf` | Configuration files |

The presence of an extension does not guarantee that the file is accessible or that the server interprets it in a particular way.

For example, a `.php` file may execute on a PHP-enabled server, while another server may simply return it as a static file or reject the request.

---

## 7. Extension Fuzzing with FFUF

FFUF provides the `-e` option to expand wordlist entries with extensions.

### Basic Syntax

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.txt,.html
```

The `-e` option accepts a comma-separated list of extensions.

For each wordlist entry, FFUF tests:

- The original entry.
- The entry with the first extension.
- The entry with the second extension.
- The entry with the third extension.

For example, if the wordlist contains:

```text
index
login
config
```

And the extensions are:

```text
.php,.txt,.html
```

FFUF expands the inputs into:

```text
index
index.php
index.txt
index.html

login
login.php
login.txt
login.html

config
config.php
config.txt
config.html
```

### Important Detail

FFUF adds the extension variants to the `FUZZ` input.

You do not need to manually create a separate wordlist for every extension.

This behavior is documented in the official FFUF input methods documentation.

---

## 8. Practical Exercise — Common Web Extensions

Run the following command:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.txt
```

### Command Breakdown

| Component | Description |
|---|---|
| `-w wordlists/files.txt` | Specifies the filename wordlist. |
| `-u` | Defines the target URL. |
| `FUZZ` | Marks the filename insertion point. |
| `-e .php,.html,.txt` | Adds three extension variants to each entry. |

### What You Are Testing

For the `config` entry, FFUF can test:

```text
/config
/config.php
/config.html
/config.txt
```

For the `readme` entry:

```text
/readme
/readme.php
/readme.html
/readme.txt
```

Record the responses that deserve investigation.

**Remember:** A response is not proof of a valid file until you inspect it.

---

## 9. Discovering Files with Different Extensions

You can expand your extension list to cover additional file types.

For example:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.txt,.html,.json,.xml,.bak
```

This approach increases the number of requests.

### Estimating the Number of Requests

Suppose your wordlist contains:

- 7 filenames.
- 6 extensions.

Each filename is tested without an extension and with every supplied extension.

The total number of inputs is:

\[
7 \times (6 + 1) = 49
\]

This is useful when estimating scan size before execution.

### Choosing Extensions

Do not blindly include every extension you can find.

Select extensions based on the application technology and the objective of the assessment.

For example:

| Application Context | Potential Extensions |
|---|---|
| PHP application | `.php`, `.phtml`, `.txt` |
| Static website | `.html`, `.htm`, `.css`, `.js` |
| API | `.json`, `.xml` |
| Documentation | `.md`, `.txt`, `.html` |
| Backup discovery | `.bak`, `.old`, `.zip` |

These are investigation examples, not guarantees that a particular application uses these formats.

---

## 10. Fuzzing a Known Directory

File discovery can also be performed inside a directory discovered during an earlier scan.

Suppose your earlier enumeration identified:

```text
http://127.0.0.1:8000/admin/
```

You can test filenames within that location:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/admin/FUZZ \
  -e .php,.html,.txt
```

This tests possible files under `/admin/`.

The same technique can be applied to other known paths:

```text
/api/FUZZ
/dashboard/FUZZ
/uploads/FUZZ
```

### Why This Matters

A web application may expose files in specific locations rather than directly under its root.

A root-level scan cannot automatically tell you everything about every subdirectory.

However, remember that the local training server has predefined routes and does not implement a complete physical filesystem discovery environment.

Use this exercise to understand request construction and response analysis, not to assume every possible nested file exists.

---

## 11. Extension-Only Discovery

Sometimes you already know a filename but do not know its extension.

For example, you may want to investigate:

```text
index.php
index.html
index.txt
index.json
```

You can fuzz only the extension position by using a wordlist containing extensions.

Create a file named:

```text
wordlists/extensions.txt
```

Example contents:

```text
.php
.html
.htm
.txt
.json
.xml
```

Run:

```bash
ffuf \
  -w wordlists/extensions.txt \
  -u http://127.0.0.1:8000/indexFUZZ
```

Here, `FUZZ` represents the extension.

The generated requests include:

```text
/index.php
/index.html
/index.htm
/index.txt
/index.json
/index.xml
```

### Why Use This Technique?

Extension-only fuzzing is useful when:

- The base filename is known.
- You want to identify the correct file extension.
- You want to reduce the number of unnecessary filename guesses.
- You are investigating a particular application resource.

This is different from using `-e`, which expands every filename in a wordlist.

---

## 12. Understanding False Positives in File Discovery

File discovery can produce misleading results.

A server may return the same response for:

- Existing files.
- Nonexistent files.
- Invalid paths.
- Application-generated error pages.

### Example: Identical Responses

Consider two requests:

```http
GET /config.php HTTP/1.1
Host: 127.0.0.1:8000
```

```http
GET /nonexistent-file.php HTTP/1.1
Host: 127.0.0.1:8000
```

Both might return:

```http
HTTP/1.1 200 OK
Content-Length: 1200
```

This does not prove that both files exist.

The application might be returning the same fallback page for every unknown path.

### How to Investigate

Compare:

1. HTTP status code.
2. Response size.
3. Response word count.
4. Response line count.
5. Response body.
6. Redirect destination.
7. Content type.

Use curl to inspect individual responses:

```bash
curl -i http://127.0.0.1:8000/config.php
```

Compare against an intentionally invalid path:

```bash
curl -i http://127.0.0.1:8000/this-file-should-not-exist.php
```

If the responses are identical, investigate whether the application uses a fallback handler.

### Filtering by Response Size

If you have identified a consistent response size for invalid paths, you can filter it.

For example:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.txt \
  -fs 1200
```

The value `1200` is illustrative. Determine the actual response characteristics of your target before using a filter.

---

## 13. Saving File Discovery Results

You can save your results in JSON format:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.txt \
  -o results/file-discovery.json \
  -of json
```

The output file stores the scan results for later analysis.

Make sure the `results/` directory exists.

You can inspect the output using:

**Linux:**

```bash
cat results/file-discovery.json
```

**Windows PowerShell:**

```powershell
Get-Content results/file-discovery.json
```

JSON output processing will be explored in a dedicated automation lab.

---

## 14. Common Mistakes

| Mistake | Why It Is a Problem | Recommended Action |
|---|---|---|
| Forgetting `FUZZ` | FFUF has no input insertion point. | Place `FUZZ` in the URL. |
| Using an incorrect wordlist path | The input file cannot be loaded. | Verify the file location. |
| Forgetting the leading dot in extensions | Extension variants may be constructed incorrectly. | Use `.php`, `.txt`, and similar formats. |
| Testing too many extensions | The number of requests increases. | Select relevant extensions. |
| Assuming a 200 response proves a file exists | Fallback pages can return successful status codes. | Compare response content. |
| Ignoring extensionless files | Some applications expose resources without extensions. | Keep the original filename tests. |
| Using `-fs` without baseline testing | Useful responses may be filtered out. | Inspect known invalid paths first. |
| Assuming a file is downloadable | A successful response does not guarantee download behavior. | Inspect headers and response content. |
| Assuming a file extension proves its contents | Extensions can be misleading. | Verify the actual content type and body. |

---

## 15. Practical Exercises

Complete the following exercises using the local training environment.

### Exercise 1 — Basic File Discovery

Run:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Tasks:

- Identify the responses returned by the server.
- Record the HTTP status codes.
- Compare response sizes.
- Select at least one path for manual inspection.

### Exercise 2 — Common Extension Discovery

Run:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.txt
```

Tasks:

- Identify how FFUF expands the filename inputs.
- Compare the number of tested inputs with Exercise 1.
- Record interesting responses.
- Explain the purpose of the `-e` option.

### Exercise 3 — Expanded Extension Discovery

Run:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.txt,.json,.xml,.bak
```

Tasks:

- Compare the results with Exercise 2.
- Calculate the expected number of inputs.
- Explain why adding extensions increases the number of requests.
- Identify which extensions are relevant to your target.

### Exercise 4 — Extension-Only Fuzzing

Create `wordlists/extensions.txt`:

```text
.php
.html
.htm
.txt
.json
.xml
```

Run:

```bash
ffuf \
  -w wordlists/extensions.txt \
  -u http://127.0.0.1:8000/indexFUZZ
```

Tasks:

- Identify the tested paths.
- Explain why only the extension changes.
- Compare this method with the `-e` option.

### Exercise 5 — Manual Verification

Choose an interesting result.

Inspect it:

```bash
curl -i http://127.0.0.1:8000/PATH
```

Then inspect a nonexistent path:

```bash
curl -i http://127.0.0.1:8000/invalid-file-name
```

Tasks:

- Compare the response codes.
- Compare response sizes.
- Inspect the response bodies.
- Decide whether the original result is meaningful.

### Exercise 6 — Save Your Results

Run:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.txt \
  -o results/file-discovery.json \
  -of json
```

Tasks:

- Verify that the JSON file was created.
- Open the file.
- Identify the stored results.
- Explain why saving results is useful during an assessment.

---

## 16. Knowledge Check

Answer these questions before continuing.

**Q1.** What is the primary difference between directory discovery and file discovery?

**Q2.** Which FFUF option expands wordlist entries with file extensions?

**Q3.** What does the following command test?

```bash
ffuf -w extensions.txt -u http://127.0.0.1:8000/indexFUZZ
```

**Q4.** If a wordlist contains 10 filenames and you supply 4 extensions with `-e`, how many inputs will FFUF generate?

**Q5.** Why should you inspect response bodies instead of relying only on HTTP status codes?

**Q6.** What is the difference between extension fuzzing with `-e` and extension-only fuzzing?

**Q7.** Why can backup-related extensions be interesting during an authorized security assessment?

**Q8.** Why is it important to compare a discovered response with a nonexistent-path response?

---

## 17. Completion Checklist

- [ ] Started the local training server.
- [ ] Verified connectivity.
- [ ] Inspected `files.txt`.
- [ ] Performed basic file discovery.
- [ ] Understood common file extensions.
- [ ] Used the `-e` option.
- [ ] Tested multiple extensions.
- [ ] Performed extension-only fuzzing.
- [ ] Inspected responses manually.
- [ ] Understood false positives.
- [ ] Saved results as JSON.
- [ ] Completed the knowledge check.

---

## 18. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 01 | Lab Environment | Provides the local training server. |
| Lab 02 | FFUF Installation | Covers FFUF installation. |
| Lab 03 | First Fuzzing Request | Introduces the basic fuzzing workflow. |
| Lab 04 | Basic Directory Fuzzing | Introduces directory discovery. |
| Lab 06 | Directory Enumeration | Expands directory enumeration techniques. |
| Lab 07 | File Enumeration | Develops file discovery techniques. |
| Lab 08 | Extension Enumeration | Focuses on extension discovery. |
| Lab 22 | Advanced Matching and Filtering | Explores response analysis and filtering. |

---

## 19. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF Input Methods — Extensions](https://github.com/ffuf/ffuf/wiki/Input-methods)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 05 — File and Extension Discovery<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>