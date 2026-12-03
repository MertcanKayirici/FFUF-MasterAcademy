# 04 — Wordlist Reference

## 1. Overview

Wordlists are one of the primary input sources used by FFUF. They provide the values that FFUF inserts into a request wherever a fuzzing keyword is defined.

A wordlist is a collection of candidate values. Depending on the fuzzing objective, these values may represent:

- Directory names
- File names
- File extensions
- API endpoints
- HTTP parameter names
- Parameter values
- Virtual host names
- Usernames
- Application-specific identifiers
- Test payloads

FFUF reads wordlists and uses their entries to construct HTTP requests.

For example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

If the wordlist contains ten entries, FFUF generates ten candidate requests for this single-wordlist configuration.

**Important:** A response does not automatically prove that a resource exists or that a vulnerability is present. Results must be interpreted using response codes, sizes, content, application behavior, and appropriate validation.

---

## 2. Wordlist Structure

A typical FFUF wordlist is a plain-text file containing one candidate value per line.

Example:

```text
admin
dashboard
api
login
uploads
assets
backup
config
docs
reports
```

Each line is treated as an individual input entry.

### 2.1 One Entry Per Line

The recommended format is:

```text
admin
login
dashboard
api
```

Avoid placing multiple unrelated candidates on the same line:

```text
admin login dashboard api
```

The latter is one input entry, not four separate entries.

### 2.2 File Format

Common wordlist formats include:

| Format | FFUF usage |
|---|---|
| `.txt` | Common plain-text wordlists |
| `.list` | Plain-text candidate lists |
| `.dic` | Dictionary-style lists |
| Custom extension | Any readable line-based text file |

The file extension does not determine the wordlist's contents or purpose. FFUF reads the file as line-based input.

### 2.3 Character Encoding

For predictable results, use UTF-8 text files.

Pay attention to:

- Non-ASCII characters
- Special characters
- Windows and Unix line endings
- Unexpected byte-order marks
- Leading or trailing whitespace

If a payload appears differently in the request than it does in the source file, inspect the file's encoding and contents.

---

## 3. Comments and Ignored Entries

Some wordlists contain comments or metadata.

Example:

```text
# Common application directories
admin
dashboard
api

# Configuration-related paths
config
settings
backup
```

FFUF provides the `-ic` option to ignore wordlist comments.

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ic
```

### 3.1 Comment Behavior

With `-ic` enabled:

- Lines beginning with `#` are ignored.
- Leading spaces before a comment marker are considered when identifying comment lines.
- A trailing comment introduced by a space followed by `#` is removed.

Example input:

```text
admin
dashboard # Administrative interface
# Internal notes
api
```

The effective entries are:

```text
admin
dashboard
api
```

Without `-ic`, comment text may be treated as ordinary input.

**Recommendation:** Keep comments out of production wordlists when possible. Use `-ic` when working with lists that intentionally contain comments.

---

## 4. Wordlist Organization

Organize wordlists according to the type of input being tested.

A practical directory structure:

```text
wordlists/
├── directories.txt
├── files.txt
├── extensions.txt
├── parameters.txt
├── parameter-values.txt
├── api-endpoints.txt
├── subdomains.txt
└── usernames.txt
```

Each list should have a clearly defined purpose.

### 4.1 Directory Wordlists

Used for discovering candidate directory paths.

Example: `directories.txt`

```text
admin
dashboard
api
login
uploads
assets
backup
config
docs
reports
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

### 4.2 File Wordlists

Used for testing candidate file names.

Example: `files.txt`

```text
index
login
dashboard
config
status
readme
robots
```

Example:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ
```

### 4.3 Parameter Name Wordlists

Used to identify candidate HTTP parameter names.

Example: `parameters.txt`

```text
id
page
search
query
category
sort
limit
debug
```

Example:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u 'http://127.0.0.1:8000/search?FUZZ=test'
```

### 4.4 Parameter Value Wordlists

Used to test possible values for a known parameter.

Example: `parameter-values.txt`

```text
1
2
10
admin
guest
test
```

Example:

```bash
ffuf \
  -w wordlists/parameter-values.txt \
  -u 'http://127.0.0.1:8000/search?id=FUZZ'
```

### 4.5 API Endpoint Wordlists

Used to test candidate API paths.

Example: `api-endpoints.txt`

```text
users
products
orders
status
health
settings
reports
```

Example:

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ
```

### 4.6 Host and Subdomain Wordlists

Used when testing authorized virtual-host or subdomain configurations.

Example: `subdomains.txt`

```text
dev
staging
test
api
admin
internal
```

Example using the HTTP Host header:

```bash
ffuf \
  -w wordlists/subdomains.txt \
  -u http://127.0.0.1:8000/ \
  -H 'Host: FUZZ.example.test'
```

The example uses a reserved testing domain. Replace it only with a domain within your authorized assessment scope.

---

## 5. Wordlist Selection

The effectiveness of a fuzzing operation depends heavily on the quality and relevance of its input list.

A larger wordlist is not automatically a better wordlist.

Consider the following factors:

| Factor | Description |
|---|---|
| Relevance | Entries should match the target application's technology and structure. |
| Coverage | The list should cover the intended discovery objective. |
| Accuracy | Entries should be meaningful candidates rather than random noise. |
| Duplication | Repeated entries waste requests. |
| Size | Larger lists increase execution time and request volume. |
| Context | Application-specific terminology can improve results. |

### 5.1 General-Purpose Wordlists

General-purpose lists provide broad coverage.

They are useful when:

- The application structure is unknown.
- Performing an initial authorized discovery pass.
- No application-specific vocabulary is available.

### 5.2 Technology-Specific Wordlists

Technology-specific lists focus on paths and files associated with particular platforms or frameworks.

Examples include lists tailored to:

- Content management systems
- PHP applications
- ASP.NET applications
- Java applications
- Node.js applications
- API-driven applications

Use technology-specific lists only when there is a reasonable basis for selecting them.

### 5.3 Application-Specific Wordlists

Application-specific lists are built from information about the application being tested.

Potential sources include:

- Public application documentation
- Route names exposed by the application
- Naming conventions
- Known API structures
- Authorized source-code review
- Existing project documentation

These lists can be more useful than generic dictionaries because they reflect the application's actual terminology.

---

## 6. Creating and Maintaining Wordlists

Wordlists should be maintained as reusable input resources.

### 6.1 Create a Wordlist

Linux:

```bash
cat > wordlists/custom.txt << 'EOF'
admin
dashboard
api
reports
settings
EOF
```

Windows PowerShell:

```powershell
@(
    "admin"
    "dashboard"
    "api"
    "reports"
    "settings"
) | Set-Content wordlists/custom.txt
```

### 6.2 Inspect a Wordlist

Linux:

```bash
cat wordlists/custom.txt
```

Count the number of lines:

```bash
wc -l wordlists/custom.txt
```

Windows PowerShell:

```powershell
Get-Content wordlists/custom.txt
```

Count entries:

```powershell
(Get-Content wordlists/custom.txt).Count
```

### 6.3 Identify Duplicate Entries

Linux:

```bash
sort wordlists/custom.txt | uniq -d
```

Create a sorted list without duplicate adjacent entries:

```bash
sort -u wordlists/custom.txt -o wordlists/custom-clean.txt
```

Windows PowerShell:

```powershell
Get-Content wordlists/custom.txt |
    Sort-Object -Unique |
    Set-Content wordlists/custom-clean.txt
```

**Note:** Sorting changes the original order. Preserve the original file if input order matters to your workflow.

### 6.4 Inspect Empty Lines

Linux:

```bash
grep -n '^$' wordlists/custom.txt
```

PowerShell:

```powershell
Select-String -Path wordlists/custom.txt -Pattern '^$'
```

Empty lines can become empty input entries. Review and remove unintended blank entries when preparing a list.

### 6.5 Keep Source Lists Separate

Avoid modifying downloaded or shared wordlists directly.

A useful organization:

```text
wordlists/
├── sources/
│   ├── original-directories.txt
│   └── original-files.txt
│
├── custom/
│   ├── application-paths.txt
│   └── api-routes.txt
│
└── processed/
    ├── directories-clean.txt
    └── files-clean.txt
```

This makes it easier to reproduce a test and understand where candidate values originated.

---

## 7. Using Wordlists with FFUF

The `-w` option specifies a wordlist.

Basic syntax:

```bash
ffuf -w WORDLIST -u URL
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

### 7.1 Custom Keywords

A wordlist can be assigned a custom keyword by appending a colon and the keyword name.

Syntax:

```bash
-w WORDLIST:KEYWORD
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt:PATH \
  -u http://127.0.0.1:8000/PATH
```

This is useful when a request contains multiple independent input sources.

See `03_FUZZ_Keyword_Reference.md` for keyword placement and usage.

### 7.2 Multiple Wordlists

FFUF supports multiple wordlists in one command.

Example:

```bash
ffuf \
  -w wordlists/directories.txt:DIR \
  -w wordlists/files.txt:FILE \
  -u http://127.0.0.1:8000/DIR/FILE
```

Each wordlist should have its own keyword.

The selected operation mode determines how entries are combined.

| Mode | Behavior |
|---|---|
| `clusterbomb` | Tests combinations of entries across wordlists. |
| `pitchfork` | Uses entries from wordlists in lockstep. |
| `sniper` | Tests marked positions individually using one wordlist. |

For a detailed explanation, see `08_Fuzzing_Modes_Reference.md`.

---

## 8. Extensions and Wordlists

File discovery often requires testing multiple extensions.

FFUF provides the `-e` option to append extensions to entries from the `FUZZ` wordlist.

Example:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.txt,.bak
```

For a wordlist entry such as:

```text
config
```

The candidates include:

```text
config
config.php
config.txt
config.bak
```

The original entry is also tested.

### 8.1 Extension List Considerations

Choose extensions based on the application's technology and testing objective.

Examples:

| Extension | Common association |
|---|---|
| `.php` | PHP applications |
| `.html` | HTML documents |
| `.txt` | Text files |
| `.json` | JSON resources |
| `.xml` | XML resources |
| `.bak` | Backup naming convention |
| `.old` | Older or archived files |

These associations are general conventions, not proof that a target uses a particular technology or stores such files.

### 8.2 DirSearch Compatibility

Some wordlists use the `%EXT%` placeholder.

FFUF provides `-D` to enable DirSearch compatibility mode. Combined with `-e`, it replaces `%EXT%` with the configured extensions.

Example wordlist:

```text
index%EXT%
config%EXT%
backup%EXT%
```

Example command:

```bash
ffuf \
  -w wordlists/dirsearch-list.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -D \
  -e .php,.html
```

Entries containing `%EXT%` are expanded using the supplied extensions. Entries without the placeholder are used as-is.

**Important:** `-D` and ordinary extension expansion are different input behaviors. Consult `11_Input_Options_Reference.md` for the related input options.

---

## 9. Standard Input as a Wordlist

FFUF can read a wordlist from standard input by using `-w -`.

Example:

```bash
printf 'admin\ndashboard\napi\n' |
ffuf \
  -w - \
  -u http://127.0.0.1:8000/FUZZ
```

This allows wordlists to be generated or transformed by other command-line tools.

Another example:

```bash
cat wordlists/directories.txt |
ffuf \
  -w - \
  -u http://127.0.0.1:8000/FUZZ
```

### 9.1 When to Use Standard Input

Standard input is useful when:

- A list is generated dynamically.
- Another command produces the candidate values.
- A pipeline transforms an existing wordlist.
- Temporary input files are unnecessary.

### 9.2 Limitations

When using standard input:

- The input stream must provide line-based entries.
- The wordlist is not referenced through a persistent file path.
- FFUFHASH request remapping cannot reconstruct requests from stdin-based wordlists.

For reproducible testing, retain the source data and command used to generate the input.

---

## 10. Wordlist Size and Request Volume

Wordlist size directly affects the number of candidate requests.

For a single wordlist:

```text
Request count = Number of wordlist entries
```

Example:

```text
Wordlist entries: 1,000
Expected requests: 1,000
```

### 10.1 Multiple Wordlists — Clusterbomb

Clusterbomb tests every combination.

For two wordlists:

```text
Request count = A × B
```

Example:

```text
Wordlist A: 100 entries
Wordlist B: 50 entries

Total: 100 × 50 = 5,000 requests
```

With additional wordlists:

```text
Total = A × B × C × ...
```

This can increase request volume rapidly.

### 10.2 Multiple Wordlists — Pitchfork

Pitchfork processes entries in lockstep.

For two wordlists:

```text
Request count = Maximum list length
```

Example:

```text
Wordlist A: 100 entries
Wordlist B: 50 entries

Total: 100 requests
```

The shorter list cycles through its entries when necessary.

### 10.3 Sniper

Sniper tests one marked position at a time using a single wordlist.

A simplified request-count calculation is:

```text
Request count = Wordlist entries × Number of marked positions
```

Example:

```text
Wordlist entries: 100
Marked positions: 3

Total: 300 requests
```

These calculations describe candidate input combinations. Actual network activity can differ if requests fail, jobs are interrupted, or execution stops early.

---

## 11. Wordlist Size and Performance

Large wordlists increase the amount of work FFUF must perform.

Potential effects include:

- Longer scan duration
- Increased request volume
- More network traffic
- Greater server load
- More responses to review
- Increased likelihood of rate limiting

### 11.1 Start with Focused Lists

A practical workflow:

1. Begin with a small, relevant wordlist.
2. Review the response patterns.
3. Identify promising naming conventions.
4. Expand the list when additional coverage is justified.
5. Adjust the request rate to remain within the authorized testing limits.

### 11.2 Control Request Rate

FFUF provides options for controlling execution:

| Option | Purpose |
|---|---|
| `-t` | Controls concurrent requests. |
| `-rate` | Sets the maximum request rate. |
| `-p` | Adds a delay between requests. |
| `-timeout` | Sets the request timeout. |
| `-maxtime` | Limits the total execution time. |

Example for a local lab:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 5 \
  -rate 10
```

The values above are illustrative. Choose conservative settings appropriate to the system being tested.

See `17_Performance_Options_Reference.md` for the complete performance reference.

---

## 12. Wordlists and Response Analysis

A wordlist supplies candidates; it does not determine whether a response is meaningful.

For example, an application may return:

- `200 OK` for every requested path.
- `403 Forbidden` for restricted resources.
- `404 Not Found` for missing resources.
- `301` or `302` for redirects.
- Different response sizes for existing and nonexistent paths.

Therefore, response analysis is essential.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -fs 1234
```

This example matches all status codes and filters responses with a content size of 1234 bytes.

The filter value is illustrative. Determine the actual baseline from the target application's behavior.

Relevant options:

| Option | Purpose |
|---|---|
| `-mc` | Match status codes. |
| `-ms` | Match response sizes. |
| `-mw` | Match response word counts. |
| `-ml` | Match response line counts. |
| `-mr` | Match response content using a regular expression. |
| `-fc` | Filter status codes. |
| `-fs` | Filter response sizes. |
| `-fw` | Filter response word counts. |
| `-fl` | Filter response line counts. |
| `-fr` | Filter response content using a regular expression. |

A matching response is a candidate for further investigation, not a confirmed finding.

See `06_Matchers_Reference.md` and `07_Filters_Reference.md`.

---

## 13. Common Wordlist Problems

### 13.1 Wordlist File Not Found

Example:

```text
Error: wordlist file not found
```

Possible causes:

- Incorrect file path.
- Wrong working directory.
- Typographical errors.
- Missing file.

Check the current directory:

```bash
pwd
```

Inspect the file:

```bash
ls -l wordlists/
```

Use an absolute path when necessary.

### 13.2 Permission Denied

Possible causes:

- Insufficient read permissions.
- Restricted directory access.
- File ownership issues.

Check permissions:

```bash
ls -l wordlists/directories.txt
```

### 13.3 Unexpected Input Values

Possible causes:

- Incorrect file encoding.
- Unexpected whitespace.
- Comment lines being processed.
- Incorrect line endings.
- Empty entries.

Inspect the wordlist before executing a large operation.

### 13.4 Too Many Requests

Possible causes:

- A very large wordlist.
- Clusterbomb combinations.
- Multiple extensions.
- An unexpectedly broad candidate set.

Review the expected request count before starting the operation.

### 13.5 Results Look Identical

An application may return the same response for many or all candidate values.

Possible explanations:

- A custom 404 page.
- A catch-all route.
- Authentication middleware.
- A reverse proxy response.
- Application-level fallback behavior.

Do not assume that a successful HTTP status code confirms the existence of a requested resource.

---

## 14. Wordlist Safety and Responsible Usage

Wordlists can generate a large number of HTTP requests.

Before executing a fuzzing operation:

- Confirm that the target is within your authorization scope.
- Understand the expected request volume.
- Avoid unnecessarily large lists.
- Use appropriate rate limits.
- Monitor server behavior.
- Stop testing if the target becomes unstable.
- Keep test data and results organized.

For learning and experimentation, use the local FFUF lab environment.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -rate 5
```

---

## 15. Quick Reference

| Task | Command or option |
|---|---|
| Specify a wordlist | `-w wordlist.txt` |
| Assign a custom keyword | `-w wordlist.txt:KEYWORD` |
| Use multiple wordlists | Multiple `-w` options |
| Ignore comments | `-ic` |
| Read from standard input | `-w -` |
| Append extensions | `-e .php,.txt` |
| Enable DirSearch compatibility | `-D` |
| Select operation mode | `-mode clusterbomb` |
| Limit request rate | `-rate 10` |
| Control concurrency | `-t 5` |
| Add request delay | `-p 0.5` |

---

## 16. Practical Examples

The following examples use the local training server.

### Example 1 — Directory Discovery

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

**Objective:** Test candidate directory names.

### Example 2 — File Discovery with Extensions

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .txt,.json,.html
```

**Objective:** Test file names with additional extensions.

### Example 3 — Parameter Name Discovery

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u 'http://127.0.0.1:8000/search?FUZZ=test'
```

**Objective:** Test candidate query parameter names.

### Example 4 — API Endpoint Discovery

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ
```

**Objective:** Test candidate API endpoint names.

### Example 5 — Custom Application Wordlist

Create `wordlists/custom-routes.txt`:

```text
admin
dashboard
reports
settings
api
```

Run:

```bash
ffuf \
  -w wordlists/custom-routes.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -rate 5
```

**Objective:** Use a small, manually curated candidate list.

---

## 17. Related References

| File | Description |
|---|---|
| `01_FFUF_Commands.md` | General FFUF command reference. |
| `02_FFUF_CLI_Flags.md` | Complete command-line option reference. |
| `03_FUZZ_Keyword_Reference.md` | Keyword placement and custom keyword usage. |
| `05_HTTP_Methods_Reference.md` | HTTP methods and request behavior. |
| `08_Fuzzing_Modes_Reference.md` | Clusterbomb, pitchfork, and sniper modes. |
| `11_Input_Options_Reference.md` | Wordlist and input-related options. |
| `17_Performance_Options_Reference.md` | Concurrency, rate limiting, and performance. |

---

## 18. Official Resources

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Documentation — Home](https://github.com/ffuf/ffuf/wiki)
- [FFUF Documentation — Input Methods](https://github.com/ffuf/ffuf/wiki/Input-methods)
- [SecLists](https://github.com/danielmiessler/SecLists)
- [OneListForAll](https://github.com/six2dez/OneListForAll)

These resources provide additional wordlists, input techniques, and documentation for authorized security testing.

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Wordlist Reference<br>
  Learn • Practice • Understand
</p>