# Lab 07 — File Enumeration

## 1. Lab Overview

In this lab, you will learn how to perform structured file enumeration using FFUF.

File enumeration focuses on discovering individual files within a web application. These files may include application pages, documentation, configuration-related resources, metadata files, API resources, and backup artifacts.

In the previous laboratories, you learned how to discover directories and identify possible file extensions. This lab combines those concepts into a more organized file discovery workflow.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand file enumeration techniques.
- Select appropriate file wordlists.
- Enumerate files at the web root.
- Perform file discovery inside known directories.
- Identify potentially interesting file resources.
- Analyze HTTP responses.
- Recognize misleading results and false positives.
- Compare file discovery results with invalid-path responses.
- Save and document enumeration findings.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| Wordlist | `wordlists/files.txt` |
| Extension examples | `.php`, `.html`, `.txt`, `.json` |
| HTTP method | GET |
| Target type | Local training application |

**Authorization requirement:** Perform these exercises only against systems you own or have explicit permission to assess.

---

## 2. Understanding File Enumeration

Web applications contain files that serve different purposes.

For example:

```text
/
├── index.html
├── login.php
├── robots.txt
├── sitemap.xml
├── readme.md
├── api/
│   ├── status.json
│   └── users.json
└── documentation/
    └── guide.html
```

Some resources are linked directly from the application. Others may be accessible only when their paths are known.

File enumeration attempts to discover these resources by testing candidate filenames.

### Common File Categories

| Category | Examples | Investigation Purpose |
|---|---|---|
| Application pages | `index.html`, `login.php` | Identify application resources. |
| Metadata | `robots.txt`, `sitemap.xml` | Understand publicly exposed site information. |
| Documentation | `readme.md`, `documentation.html` | Identify documentation resources. |
| API resources | `status.json`, `users.xml` | Discover data endpoints. |
| Configuration-related files | `config.php`, `settings.json` | Identify potentially sensitive resources. |
| Backup artifacts | `backup.zip`, `database.bak` | Identify unintended file exposure. |
| Static resources | `app.js`, `style.css` | Understand application structure. |

These examples describe possible file types. Their presence and accessibility depend on the target application.

### Why File Enumeration Matters

File enumeration can help identify:

- Additional application pages.
- Publicly accessible metadata.
- Documentation and readme files.
- API-related resources.
- Unexpected backup artifacts.
- Files exposed through incorrect server configuration.
- Resources that require further security review.

Finding a file does not automatically indicate a security vulnerability.

You must evaluate its contents, accessibility, sensitivity, and intended exposure.

---

## 3. File Enumeration Workflow

A structured workflow helps reduce unnecessary requests and improves result analysis.

```text
Identify Target
      |
      v
Inspect Application
      |
      v
Select File Wordlist
      |
      v
Perform Root-Level Enumeration
      |
      v
Analyze HTTP Responses
      |
      v
Identify Interesting Files
      |
      v
Perform Targeted Enumeration
      |
      v
Verify Responses Manually
      |
      v
Document Findings
```

### Step 1 — Identify the Target

For this laboratory:

```text
http://127.0.0.1:8000
```

### Step 2 — Select a Wordlist

Use:

```text
wordlists/files.txt
```

### Step 3 — Enumerate Potential Files

Use FFUF to test the filenames against the target.

### Step 4 — Analyze Responses

Compare status codes, response sizes, headers, and response bodies.

### Step 5 — Verify Interesting Results

Inspect candidate resources with curl.

### Step 6 — Document Findings

Record the paths, response characteristics, and verification status.

---

## 4. Preparing the Environment

Start the local training server.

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

Open another terminal and verify connectivity:

```bash
curl -i http://127.0.0.1:8000/
```

Return to the workspace:

```bash
cd ffuf-lab
```

Inspect the file wordlist:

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

These entries provide candidate filenames for the exercises.

---

## 5. Root-Level File Enumeration

Start by testing the filenames directly against the web root.

Run:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ
```

### Command Breakdown

| Component | Description |
|---|---|
| `ffuf` | Starts FFUF. |
| `-w` | Specifies the wordlist. |
| `wordlists/files.txt` | Supplies candidate filenames. |
| `-u` | Specifies the target URL. |
| `FUZZ` | Defines the filename insertion point. |

FFUF generates requests such as:

```http
GET /index HTTP/1.1
Host: 127.0.0.1:8000
```

```http
GET /login HTTP/1.1
Host: 127.0.0.1:8000
```

```http
GET /robots HTTP/1.1
Host: 127.0.0.1:8000
```

Each wordlist entry is tested as a separate request.

### Understanding the Output

Illustrative output:

```text
index                   [Status: 200, Size: 1200, Words: 90, Lines: 40]
login                   [Status: 200, Size: 950, Words: 65, Lines: 30]
robots                  [Status: 404, Size: 250, Words: 20, Lines: 10]
```

The values are examples, not guaranteed training-server results.

Important fields:

| Field | Meaning |
|---|---|
| Input | Tested filename. |
| Status | HTTP response status code. |
| Size | Response size in bytes. |
| Words | Number of words in the response. |
| Lines | Number of lines in the response. |

Do not assume that a response is meaningful based only on its status code.

---

## 6. Enumerating Files with Extensions

Many web resources use file extensions.

For example:

```text
index.html
login.php
robots.txt
sitemap.xml
status.json
```

The previous lab introduced extension fuzzing with FFUF's `-e` option.

You can apply the same technique during file enumeration.

Run:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.txt,.json
```

### How Extension Expansion Works

Suppose the wordlist contains:

```text
index
login
config
```

The extension list is:

```text
.php,.html,.txt,.json
```

FFUF generates the original entries and their extension variants:

```text
index
index.php
index.html
index.txt
index.json

login
login.php
login.html
login.txt
login.json

config
config.php
config.html
config.txt
config.json
```

The `-e` option appends the supplied extensions to the `FUZZ` input.

This behavior is documented in the official FFUF input methods documentation.

### Request Count

If the wordlist contains 7 entries and you specify 4 extensions:

\[
7 \times (4 + 1) = 35
\]

FFUF generates 35 input variants.

The additional one represents the original filename without an extension.

---

## 7. Targeted File Enumeration

A general wordlist is useful for initial discovery.

After identifying the application type or a particular area of interest, you can create a targeted file wordlist.

### Example: Documentation Files

Create:

```text
wordlists/documentation-files.txt
```

Example contents:

```text
readme
documentation
changelog
license
contributing
install
guide
```

Run:

```bash
ffuf \
  -w wordlists/documentation-files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .md,.txt,.html
```

### Example: Metadata Files

Create:

```text
wordlists/metadata-files.txt
```

Example contents:

```text
robots
sitemap
security
humans
manifest
```

Run:

```bash
ffuf \
  -w wordlists/metadata-files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .txt,.xml,.json
```

### Example: Application-Related Files

Create:

```text
wordlists/application-files.txt
```

Example contents:

```text
index
login
dashboard
config
settings
status
```

Run:

```bash
ffuf \
  -w wordlists/application-files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.json
```

### Why Use Targeted Wordlists?

Targeted wordlists can:

- Reduce irrelevant requests.
- Focus on specific file categories.
- Improve organization.
- Make result analysis easier.
- Help document the reasoning behind an enumeration task.

A targeted wordlist is only useful when its entries are relevant to the target.

---

## 8. Enumerating Files Inside Known Directories

Files are not always located directly under the web root.

A known application directory may contain additional resources.

For example:

```text
/admin/
├── index.php
├── login.php
└── dashboard.php
```

If `/admin` has already been identified, you can test candidate filenames under that path.

Run:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/admin/FUZZ \
  -e .php,.html,.txt
```

### Understanding the Request

For the `login` wordlist entry, FFUF can generate:

```text
/admin/login
/admin/login.php
/admin/login.html
/admin/login.txt
```

For the `config` entry:

```text
/admin/config
/admin/config.php
/admin/config.html
/admin/config.txt
```

This is called targeted or prefix-based file enumeration.

### Other Examples

Under an API prefix:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -e .json,.xml,.txt
```

Under a documentation prefix:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/docs/FUZZ \
  -e .md,.html,.txt
```

**Lab limitation:** The local training server has predefined routes. These examples demonstrate FFUF request construction; they do not guarantee that the server contains every candidate file or nested resource.

---

## 9. Investigating Commonly Exposed Files

Certain files are useful during web application assessment because they may reveal information about an application's structure.

### robots.txt

A `robots.txt` file communicates crawling preferences to compliant web crawlers.

Example:

```text
User-agent: *
Disallow: /admin/
Disallow: /private/
```

This file does not enforce access control.

A path listed in `robots.txt` may still be accessible directly.

Inspect it with:

```bash
curl -i http://127.0.0.1:8000/robots.txt
```

### sitemap.xml

A sitemap may list URLs that a website wants search engines to discover.

Example:

```xml
<urlset>
  <url>
    <loc>https://example.com/</loc>
  </url>
  <url>
    <loc>https://example.com/about</loc>
  </url>
</urlset>
```

Inspect it with:

```bash
curl -i http://127.0.0.1:8000/sitemap.xml
```

### readme.md

A readme file may contain:

- Project descriptions.
- Installation instructions.
- Application technology details.
- Development information.
- Configuration guidance.

Inspect it with:

```bash
curl -i http://127.0.0.1:8000/readme.md
```

### Backup-Related Files

Examples include:

```text
backup.zip
database.bak
config.old
index.php.bak
```

These files may contain copies of application resources.

If exposed unintentionally, they may reveal information that was not intended to be publicly available.

Only investigate such files within authorized environments.

### Important Consideration

The examples above describe common resources found in web applications. The local training server does not necessarily implement all these files.

---

## 10. Response Analysis and False Positives

File enumeration can produce results that appear valid but are misleading.

For example, an application may return the same response for:

```text
/config.php
```

and:

```text
/nonexistent-file.php
```

Both requests might return:

```http
HTTP/1.1 200 OK
Content-Length: 1200
```

This behavior can be caused by:

- A generic application fallback page.
- Custom error handling.
- URL rewriting.
- Reverse proxy behavior.
- Application routing rules.

### Establishing a Baseline

First, request an intentionally invalid path:

```bash
curl -i http://127.0.0.1:8000/this-file-does-not-exist
```

Then inspect a candidate file:

```bash
curl -i http://127.0.0.1:8000/config.php
```

Compare the responses.

### Comparison Fields

| Field | Investigation Question |
|---|---|
| Status | Do both paths return the same status? |
| Size | Are the response lengths identical? |
| Words | Do the responses contain different amounts of text? |
| Lines | Is the response structure different? |
| Content-Type | Does the server return the expected content type? |
| Location | Does either response redirect? |
| Body | Does the body contain meaningful file content? |

### Filtering Known False Positives

If invalid paths consistently return 1200 bytes, you can filter that response size:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.txt \
  -mc all \
  -fs 1200
```

The value `1200` is illustrative.

Measure your actual baseline before applying a filter.

### Useful Filtering Options

| Option | Function |
|---|---|
| `-fc` | Filters HTTP status codes. |
| `-fs` | Filters response sizes. |
| `-fw` | Filters response word counts. |
| `-fl` | Filters response line counts. |
| `-fr` | Filters responses matching a regular expression. |

**Important:** Filtering can remove useful results as well as false positives. Start by understanding the target's response behavior.

---

## 11. Manual Verification with curl

Every interesting file candidate should be inspected manually.

### Inspect Response Headers and Body

```bash
curl -i http://127.0.0.1:8000/robots.txt
```

### Inspect Only Headers

```bash
curl -I http://127.0.0.1:8000/robots.txt
```

The `-I` option sends a HEAD request. Some applications handle HEAD and GET differently.

### Follow Redirects

```bash
curl -i -L http://127.0.0.1:8000/robots.txt
```

### Inspect an API Resource

```bash
curl -i http://127.0.0.1:8000/api/status
```

### What Should You Verify?

For each interesting result:

1. Does the server return a meaningful response?
2. Does the response differ from an invalid path?
3. Does the content match the expected resource type?
4. Is the file accessible without authentication?
5. Does the response reveal information that should be protected?
6. Is the exposure expected for the application?

A discovered file is not automatically a vulnerability. Security impact depends on the resource and its contents.

---

## 12. Saving Enumeration Results

Save your scan results in JSON format:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.txt,.json \
  -o results/file-enumeration.json \
  -of json
```

Make sure the `results/` directory exists before running the command.

Inspect the output:

**Linux:**

```bash
cat results/file-enumeration.json
```

**Windows PowerShell:**

```powershell
Get-Content results/file-enumeration.json
```

### Recording Findings

Maintain a simple investigation table:

| File Path | Status | Observation | Verification |
|---|---|---|---|
| `/robots.txt` | Actual value | Metadata resource candidate | Inspect content |
| `/readme.md` | Actual value | Documentation candidate | Inspect content |
| `/config.php` | Actual value | Configuration-related candidate | Verify exposure |
| `/api/status` | Actual value | API resource | Inspect response |

Replace these examples with your actual observations.

---

## 13. Common Mistakes

| Mistake | Why It Is a Problem | Recommended Action |
|---|---|---|
| Using only one generic wordlist | Relevant files may be missed. | Use targeted wordlists. |
| Ignoring file extensions | Many resources use extensions. | Test relevant extension variants. |
| Assuming a 200 response proves a file exists | Generic fallback responses can mislead. | Compare response bodies. |
| Ignoring response headers | Content type and redirects may be missed. | Inspect headers manually. |
| Applying filters too early | Useful responses may disappear. | Establish a baseline first. |
| Testing only the web root | Files may exist under other paths. | Investigate known directories. |
| Treating every discovered file as sensitive | Public files may be intentional. | Evaluate content and exposure. |
| Ignoring application context | Unrelated filenames create unnecessary requests. | Select relevant wordlists. |
| Failing to document results | Findings become difficult to reproduce. | Save and record results. |

---

## 14. Practical Exercises

Complete these exercises using the local training environment.

### Exercise 1 — Root-Level File Enumeration

Run:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Tasks:

- Record the responses.
- Identify potentially interesting filenames.
- Compare status codes and response sizes.
- Select two candidates for manual verification.

### Exercise 2 — Extension-Based File Discovery

Run:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.txt,.json
```

Tasks:

- Identify the generated filename variants.
- Calculate the expected number of inputs.
- Compare the output with Exercise 1.
- Explain the purpose of the `-e` option.

### Exercise 3 — Documentation File Discovery

Create:

```text
wordlists/documentation-files.txt
```

Add:

```text
readme
documentation
changelog
license
contributing
install
guide
```

Run:

```bash
ffuf \
  -w wordlists/documentation-files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .md,.txt,.html
```

Tasks:

- Explain why these filenames were selected.
- Record the responses.
- Identify any candidate documentation resources.
- Explain why documentation files may be useful during an assessment.

### Exercise 4 — File Enumeration Under a Known Prefix

Run:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -e .json,.xml,.txt
```

Tasks:

- Identify the generated request paths.
- Compare the results with root-level enumeration.
- Inspect `/api/status` manually.
- Explain why prefix-based enumeration is useful.

### Exercise 5 — Investigate robots.txt

Run:

```bash
curl -i http://127.0.0.1:8000/robots.txt
```

Tasks:

- Inspect the status code.
- Read the response body.
- Explain what `robots.txt` is used for.
- Explain why it does not enforce access control.

### Exercise 6 — False-Positive Analysis

Request an invalid path:

```bash
curl -i http://127.0.0.1:8000/invalid-file-name
```

Then inspect an interesting result from your scan.

Tasks:

- Compare the HTTP status codes.
- Compare response sizes.
- Compare response bodies.
- Identify any similarities.
- Explain whether the candidate appears meaningful.

### Exercise 7 — Save Your Results

Run:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.txt,.json \
  -o results/file-enumeration.json \
  -of json
```

Tasks:

- Verify the JSON output.
- Identify the stored results.
- Record interesting files.
- Document which findings were manually verified.

---

## 15. Knowledge Check

Answer these questions before continuing.

**Q1.** What is the purpose of file enumeration?

**Q2.** What is the difference between directory enumeration and file enumeration?

**Q3.** Why are targeted wordlists useful?

**Q4.** How can FFUF test files under a known directory?

**Q5.** What does the `-e` option do?

**Q6.** Why might `robots.txt` be useful during an assessment?

**Q7.** Does a path listed in `robots.txt` automatically become inaccessible?

**Q8.** Why should you compare candidate file responses with invalid-path responses?

**Q9.** Why is a successful HTTP status code insufficient to establish that a file contains meaningful content?

**Q10.** What factors determine whether an exposed file represents a security issue?

---

## 16. Completion Checklist

- [ ] Started the local training server.
- [ ] Verified connectivity.
- [ ] Inspected the file wordlist.
- [ ] Performed root-level file enumeration.
- [ ] Tested extension variants.
- [ ] Created a targeted file wordlist.
- [ ] Performed prefix-based file enumeration.
- [ ] Investigated metadata and documentation files.
- [ ] Compared candidate responses with invalid paths.
- [ ] Verified interesting results using curl.
- [ ] Saved results in JSON format.
- [ ] Documented findings.
- [ ] Completed the knowledge check.

---

## 17. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 04 | Basic Directory Fuzzing | Introduces basic directory discovery. |
| Lab 05 | File and Extension Discovery | Introduces filename and extension fuzzing. |
| Lab 06 | Directory Enumeration | Develops structured directory discovery. |
| Lab 08 | Extension Enumeration | Focuses specifically on extension discovery. |
| Lab 09 | Virtual Host Discovery | Introduces virtual host enumeration. |
| Lab 22 | Advanced Matching and Filtering | Explores advanced response analysis. |
| Lab 24 | Recursive Fuzzing | Explores automated recursive discovery. |

---

## 18. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF Input Methods — Extensions](https://github.com/ffuf/ffuf/wiki/Input-methods)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Matching and Filtering](https://github.com/ffuf/ffuf/wiki#matching-and-filtering)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 07 — File Enumeration<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>