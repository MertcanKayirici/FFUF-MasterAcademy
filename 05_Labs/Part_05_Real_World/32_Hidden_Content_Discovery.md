# Lab 32 — Hidden Content Discovery

## 1. Lab Overview

Web applications often expose resources that are not directly linked from their public interfaces.

These resources may include:

- Hidden directories.
- Administrative interfaces.
- Backup files.
- Configuration files.
- Documentation.
- Development resources.
- Temporary files.
- API documentation.
- Application metadata.

Hidden content discovery is the process of identifying accessible resources that are not immediately visible through normal website navigation.

In this lab, you will use FFUF to enumerate directories, files, extensions, and potentially sensitive resource locations.

The focus is on authorized discovery, response analysis, and false-positive identification.

### Learning Objectives

By completing this lab, you will learn how to:

- Understand hidden web content.
- Establish a response baseline.
- Discover hidden directories.
- Enumerate files and extensions.
- Identify backup and configuration file candidates.
- Discover documentation and metadata resources.
- Use targeted wordlists.
- Apply advanced response filtering.
- Verify interesting results manually.
- Preserve and document discovery results.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| Assessment type | Hidden content discovery |
| Input sources | Directory and file wordlists |
| Output format | JSON |

**Authorization requirement:** Only perform these exercises against systems you own or have explicit permission to assess. Do not attempt to access or download sensitive files from systems outside your authorized scope.

---

## 2. Understanding Hidden Web Content

A website's public navigation does not necessarily expose every resource available on its server.

For example, a website may contain:

```text
/
├── index.html
├── login
├── dashboard
├── admin
├── api
├── docs
├── backup
└── config
```

Some resources may be accessible directly even if they are not linked from the homepage.

### Common Hidden Content Categories

| Category | Examples |
|---|---|
| Administrative | `/admin`, `/dashboard` |
| Documentation | `/docs`, `/api-docs` |
| Backup | `/backup`, `/archive` |
| Configuration | `/config`, `/settings` |
| Development | `/dev`, `/test` |
| Metadata | `/robots.txt`, `/sitemap.xml` |
| API documentation | `/swagger`, `/openapi.json` |
| Temporary resources | `/temp`, `/tmp` |

These are candidate names, not guaranteed discoveries.

### Why Is Hidden Content Discovery Important?

It can help identify:

- Additional application functionality.
- Unlinked administrative interfaces.
- Publicly accessible documentation.
- Unexpectedly exposed backup files.
- Unnecessary application resources.
- Potentially sensitive information.

Discovery alone does not establish that a resource is vulnerable.

You must verify its behavior and determine whether its exposure is intended.

---

## 3. Establish a Baseline

Before scanning, establish how the target responds to existing and nonexistent paths.

A baseline helps distinguish real resources from generic error responses.

### Known Route

```bash
curl -i http://127.0.0.1:8000/admin
```

### Another Known Route

```bash
curl -i http://127.0.0.1:8000/dashboard
```

### Unknown Route

```bash
curl -i http://127.0.0.1:8000/this-resource-does-not-exist
```

### Record Your Observations

| Attribute | Known Route | Unknown Route |
|---|---|---|
| Status code | Record | Record |
| Response size | Record | Record |
| Content-Type | Record | Record |
| Response body | Record | Record |
| Redirect behavior | Record | Record |

### Why Does the Baseline Matter?

Some applications return:

- HTTP 200 for unknown paths.
- The same error page for different resources.
- Redirects to a common login page.
- Identical response sizes for multiple paths.

Without a baseline, these responses can create false positives.

Always compare interesting results with known and nonexistent paths.

---

## 4. Prepare Targeted Wordlists

Hidden content discovery becomes more effective when wordlists match the target application.

Previously created wordlists include:

```text
wordlists/directories.txt
wordlists/files.txt
wordlists/output-lab.txt
```

### Existing Directory Wordlist

The known entries in `directories.txt` include:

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

### Existing File Wordlist

The known entries in `files.txt` include:

```text
index
login
dashboard
config
status
readme
robots
```

### Create a Backup and Configuration Wordlist

Create:

```text
wordlists/hidden-files.txt
```

Add:

```text
backup
backup.zip
backup.tar
backup.tar.gz
archive.zip
database.sql
config.php
config.json
settings.json
.env
.env.example
web.config
robots.txt
sitemap.xml
```

These are candidate filenames for an authorized discovery exercise.

Do not assume that they exist on the local training server.

### Wordlist Design Principles

A useful wordlist should:

- Reflect the application's technology.
- Include relevant naming conventions.
- Avoid unnecessary duplicates.
- Separate directories from files when appropriate.
- Include only reasonable candidates for the assessment scope.

---

## 5. Directory Discovery

Directory enumeration is one of the most common hidden content discovery techniques.

It attempts to identify paths that may contain additional application resources.

### Basic Directory Scan

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab32-directories.json \
  -of json
```

### Example Requests

FFUF generates requests such as:

```text
GET /admin
GET /dashboard
GET /api
GET /login
GET /uploads
GET /assets
GET /backup
GET /config
```

### Analyze the Results

Look for:

- HTTP status codes.
- Response sizes.
- Redirects.
- Response content.
- Different error behavior.
- Directory-specific responses.

### Verify Interesting Results

For example:

```bash
curl -i http://127.0.0.1:8000/admin
```

Compare the response with the original FFUF result.

### Important

A discovered path is not automatically a directory.

Some applications use routes that do not correspond to physical directories.

---

## 6. Recursive Directory Discovery

Some directories contain additional nested resources.

For example:

```text
/admin/
/admin/users/
/admin/settings/
/admin/reports/
```

FFUF supports recursive discovery.

### Basic Recursive Scan

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -o results/lab32-recursive.json \
  -of json
```

### Understanding the Options

| Option | Purpose |
|---|---|
| `-recursion` | Enables recursive discovery. |
| `-recursion-depth` | Limits recursion depth. |
| `-recursion-strategy` | Selects the recursion strategy. |

### Greedy Recursion

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy greedy \
  -recursion-depth 2 \
  -o results/lab32-greedy.json \
  -of json
```

Greedy recursion can create significantly more requests because it continues recursion on matching results.

### Important

Recursive discovery can increase request volume quickly.

Use small wordlists and conservative settings.

The local training server does not contain a realistic nested directory structure, so these exercises demonstrate FFUF's recursive workflow rather than guaranteed nested discoveries.

---

## 7. File Discovery

Not all hidden resources are directories.

Applications may expose individual files directly.

Examples:

```text
/robots.txt
/sitemap.xml
/readme.md
/config.json
/status
/openapi.json
```

### Basic File Enumeration

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab32-files.json \
  -of json
```

### Inspect a Known File

```bash
curl -i http://127.0.0.1:8000/robots.txt
```

### Inspect Other Candidates

```bash
curl -i http://127.0.0.1:8000/sitemap.xml
```

```bash
curl -i http://127.0.0.1:8000/readme.md
```

### What Should You Examine?

- Status code.
- Content-Type.
- Response body.
- File format.
- Redirect behavior.
- Whether the response is a real file or an application-generated page.

### Important

A route returning HTTP 200 does not necessarily mean a physical file exists.

Some applications dynamically generate content for requested paths.

---

## 8. Extension Discovery

Files may be exposed under different extensions.

For example:

```text
config.php
config.json
config.xml
config.txt
```

Extension enumeration helps identify possible file formats.

### Basic Extension Scan

Use the existing file wordlist:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.txt,.json,.xml \
  -mc all \
  -o results/lab32-extensions.json \
  -of json
```

### How `-e` Works

The `-e` option appends the specified extensions to the `FUZZ` keyword.

For example, an input named:

```text
config
```

may produce candidates such as:

```text
config
config.php
config.html
config.txt
config.json
config.xml
```

### Custom Extension Wordlist

You can also create:

```text
wordlists/extensions.txt
```

Example:

```text
php
html
txt
json
xml
bak
old
zip
```

To test complete filenames, include the extension in your filename wordlist.

### Important

Do not assume that an extension scan discovers every file type.

The result depends on the wordlist, server behavior, and application routing.

---

## 9. Backup File Discovery

Backup files can contain copies of application resources.

Examples include:

```text
config.php.bak
database.sql
backup.zip
website.tar.gz
settings.json.old
```

These files can sometimes expose sensitive information if they are publicly accessible.

### Prepare a Backup Wordlist

Create:

```text
wordlists/backup-files.txt
```

Add:

```text
backup.zip
backup.tar
backup.tar.gz
archive.zip
database.sql
config.php.bak
config.json.bak
settings.json.old
index.html.bak
website-backup.zip
```

### Run Backup Discovery

```bash
ffuf \
  -w wordlists/backup-files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab32-backups.json \
  -of json
```

### Verify a Candidate Carefully

For a candidate that appears to exist:

```bash
curl -I http://127.0.0.1:8000/backup.zip
```

Inspect response headers first.

Do not download or inspect potentially sensitive backups unless the assessment scope explicitly permits it.

### What Should You Record?

- Candidate filename.
- Status code.
- Content-Type.
- Content-Length, if present.
- Content-Disposition, if present.
- Whether the result was manually verified.

### Important

A filename containing `backup` does not prove that the server exposes a real backup.

Verify the response carefully.

---

## 10. Configuration File Discovery

Configuration files can contain application settings and operational metadata.

Examples:

```text
.env
.env.example
config.json
settings.json
web.config
application.yml
```

### Prepare a Configuration Wordlist

Create:

```text
wordlists/config-files.txt
```

Add:

```text
.env
.env.example
config.php
config.json
settings.json
web.config
application.yml
application.yaml
database.yml
appsettings.json
```

### Run Configuration Discovery

```bash
ffuf \
  -w wordlists/config-files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab32-config-files.json \
  -of json
```

### Important Assessment Considerations

Configuration files may contain:

- Application configuration.
- Database connection information.
- Internal service addresses.
- Feature flags.
- Environment-specific settings.
- Authentication-related configuration.

Do not retrieve, publish, or copy secrets into your report.

If an exposed configuration file is confirmed, document its location and exposure characteristics without reproducing sensitive values.

The local training server does not guarantee that these candidate configuration files exist.

---

## 11. Documentation and Metadata Discovery

Applications may expose documentation or metadata resources.

Common examples include:

```text
robots.txt
sitemap.xml
readme.md
swagger.json
openapi.json
api-docs
swagger
docs
```

### Create a Documentation Wordlist

Create:

```text
wordlists/documentation-files.txt
```

Add:

```text
robots.txt
sitemap.xml
readme.md
README.md
swagger.json
openapi.json
api-docs
swagger
docs
documentation
```

### Run Documentation Discovery

```bash
ffuf \
  -w wordlists/documentation-files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab32-documentation.json \
  -of json
```

### Inspect Robots.txt

```bash
curl -i http://127.0.0.1:8000/robots.txt
```

A robots.txt file may contain paths that website crawlers are requested not to access.

It is not an access-control mechanism.

### Inspect Sitemap.xml

```bash
curl -i http://127.0.0.1:8000/sitemap.xml
```

A sitemap can reveal URLs that are not linked from the homepage.

### Important

Do not assume that every path mentioned in robots.txt is sensitive or inaccessible.

Treat discovered paths as assessment candidates and verify them within scope.

---

## 12. Administrative and Development Resources

Administrative and development interfaces may be exposed through predictable names.

Examples:

```text
/admin
/admin/login
/dashboard
/manage
/manager
/dev
/test
/staging
/internal
```

### Prepare a Targeted Wordlist

Create:

```text
wordlists/admin-dev-resources.txt
```

Add:

```text
admin
administrator
dashboard
manage
manager
control
console
dev
development
test
testing
staging
internal
```

### Run the Scan

```bash
ffuf \
  -w wordlists/admin-dev-resources.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab32-admin-dev.json \
  -of json
```

### Analyze Interesting Responses

Pay attention to:

- Authentication redirects.
- HTTP 401 responses.
- HTTP 403 responses.
- Different application titles.
- Different response sizes.
- Administrative interface content.

### Important

An administrative endpoint returning HTTP 403 may still be a meaningful discovery.

However, a 403 response does not prove that the application has a separate administrative interface.

---

## 13. Discover Hidden Content Under Known Directories

Once a directory has been identified, it may be useful to examine its contents.

For example:

```text
/admin/FUZZ
```

### Scan Under the Admin Prefix

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/admin/FUZZ \
  -mc all \
  -o results/lab32-admin-content.json \
  -of json
```

### Scan Under the API Prefix

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -mc all \
  -o results/lab32-api-content.json \
  -of json
```

### What Should You Compare?

- Root-level discovery.
- Discovery beneath known directories.
- Status codes.
- Response sizes.
- Error messages.
- JSON responses.

### Important

The local training server exposes a limited number of predefined routes.

Do not assume that `/admin` or `/api` contains additional nested resources.

---

## 14. Combining Multiple Wordlists

FFUF can combine different wordlists to test multiple input positions.

For hidden content discovery, this can be useful when testing filenames and extensions together.

### Prepare Two Wordlists

Use:

```text
wordlists/files.txt
wordlists/extensions.txt
```

### Clusterbomb Example

```bash
ffuf \
  -w wordlists/files.txt:FILE \
  -w wordlists/extensions.txt:EXT \
  -u http://127.0.0.1:8000/FILE.EXT \
  -mode clusterbomb \
  -mc all \
  -o results/lab32-file-extensions.json \
  -of json
```

### Understanding the Combinations

Suppose:

- The filename list contains 7 entries.
- The extension list contains 8 entries.

Then:

\[
7 \times 8 = 56
\]

requests are generated.

Use the actual number of entries in your wordlists when calculating request volume.

### Important

The example adds a period before `EXT`.

Your extension wordlist should therefore contain values without a leading period:

```text
php
html
txt
json
xml
bak
old
zip
```

Do not combine this command with `-e` unless you intentionally want to test both extension mechanisms.

---

## 15. Advanced Response Filtering

Hidden content discovery can generate many false positives.

Response filtering helps reduce repetitive output.

### Match All Responses

```bash
-mc all
```

### Exclude Not Found Responses

```bash
-fc 404
```

### Filter by Response Size

```bash
-fs SIZE
```

### Filter by Word Count

```bash
-fw WORD_COUNT
```

### Filter by Line Count

```bash
-fl LINE_COUNT
```

### Filter by Response Pattern

```bash
-fr "Not Found"
```

### Match a Response Pattern

```bash
-mr "Welcome"
```

### Example

```bash
ffuf \
  -w wordlists/hidden-files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -fc 404 \
  -o results/lab32-filtered.json \
  -of json
```

### Important

A filter can hide meaningful results.

For example:

- A 403 response may indicate a restricted resource.
- A 401 response may indicate authentication is required.
- A 405 response may indicate a route exists but does not support the tested method.

Do not filter these responses automatically without understanding their meaning.

---

## 16. Automatic Calibration

Automatic calibration can help identify common responses returned by the application.

### Enable Calibration

```bash
ffuf \
  -w wordlists/hidden-files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ac \
  -o results/lab32-calibrated.json \
  -of json
```

### Compare with an Uncalibrated Scan

```bash
ffuf \
  -w wordlists/hidden-files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab32-uncalibrated.json \
  -of json
```

### Analyze the Differences

Record:

- Which responses were excluded?
- Did calibration reduce repeated responses?
- Were any potentially interesting results removed?
- Did manual verification confirm the remaining candidates?

Calibration reduces noise but does not establish that a resource is real or sensitive.

---

## 17. Request Volume and Performance

Hidden content discovery can produce large numbers of requests.

The total request count depends on:

- Wordlist size.
- Number of extensions.
- Number of prefixes.
- Number of fuzzing positions.
- Recursion depth.
- Fuzzing mode.

### Important FFUF Options

| Option | Purpose |
|---|---|
| `-t` | Controls concurrent threads. |
| `-rate` | Limits requests per second. |
| `-maxtime` | Limits total execution time. |
| `-maxtime-job` | Limits individual job duration. |
| `-p` | Adds delay between requests. |

### Example Conservative Scan

```bash
ffuf \
  -w wordlists/hidden-files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 5 \
  -rate 10 \
  -mc all \
  -o results/lab32-conservative.json \
  -of json
```

### Assessment Guidance

- Begin with small wordlists.
- Establish the baseline first.
- Avoid unnecessary recursive scans.
- Increase coverage gradually.
- Monitor server behavior.
- Stop if the target becomes unstable.

Use request limits appropriate to the authorized environment.

---

## 18. Saving and Organizing Results

Save the output of each discovery stage.

Recommended structure:

```text
results/
├── lab32-directories.json
├── lab32-recursive.json
├── lab32-greedy.json
├── lab32-files.json
├── lab32-extensions.json
├── lab32-backups.json
├── lab32-config-files.json
├── lab32-documentation.json
├── lab32-admin-dev.json
├── lab32-admin-content.json
├── lab32-api-content.json
├── lab32-file-extensions.json
├── lab32-filtered.json
├── lab32-calibrated.json
├── lab32-uncalibrated.json
├── lab32-conservative.json
└── lab32-hidden-content-report.md
```

### Inspect JSON Output

```bash
python3 -m json.tool results/lab32-directories.json
```

### Preserve Interesting Response Bodies

FFUF supports saving matched response bodies with `-od`.

Example:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -od results/lab32-response-bodies \
  -o results/lab32-files-with-bodies.json \
  -of json
```

Only preserve response bodies when the assessment scope permits it.

Avoid storing sensitive data unnecessarily.

### Report Template

Create:

```text
results/lab32-hidden-content-report.md
```

Use:

```markdown
# Hidden Content Discovery Report

## 1. Assessment Scope

## 2. Target Information

## 3. Baseline Responses

## 4. Directory Discovery

## 5. File Discovery

## 6. Extension Discovery

## 7. Backup File Candidates

## 8. Configuration File Candidates

## 9. Documentation and Metadata

## 10. Administrative and Development Resources

## 11. Nested Content Discovery

## 12. Response Analysis

## 13. False Positive Considerations

## 14. Manual Verification

## 15. Environment Limitations

## 16. Final Conclusions
```

Clearly distinguish confirmed resources from unverified candidates.

Do not reproduce exposed secrets or sensitive configuration values in the report.

---

## 19. Practical Exercises

Complete these exercises using the local training application.

### Exercise 1 — Establish a Baseline

Run:

```bash
curl -i http://127.0.0.1:8000/admin
```

```bash
curl -i http://127.0.0.1:8000/unknown-resource
```

Tasks:

- Record both responses.
- Compare status codes.
- Compare response sizes.
- Explain why the baseline is necessary.

### Exercise 2 — Discover Directories

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab32-directories.json \
  -of json
```

Tasks:

- Identify directory candidates.
- Record interesting responses.
- Verify candidates manually.
- Explain the difference between a route and a physical directory.

### Exercise 3 — Perform Recursive Discovery

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -o results/lab32-recursive.json \
  -of json
```

Tasks:

- Explain recursive discovery.
- Record the number of requests.
- Compare recursive and non-recursive output.
- Document the local environment limitation.

### Exercise 4 — Discover Files

Run:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab32-files.json \
  -of json
```

Tasks:

- Record file candidates.
- Inspect `/robots.txt`.
- Compare known and unknown paths.
- Explain why HTTP 200 does not prove that a physical file exists.

### Exercise 5 — Enumerate Extensions

Run:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.txt,.json,.xml \
  -mc all \
  -o results/lab32-extensions.json \
  -of json
```

Tasks:

- Record the tested extensions.
- Explain how `-e` works.
- Compare results with the basic file scan.
- Identify potential false positives.

### Exercise 6 — Discover Backup Candidates

Create:

```text
wordlists/backup-files.txt
```

Run:

```bash
ffuf \
  -w wordlists/backup-files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab32-backups.json \
  -of json
```

Tasks:

- Identify backup filename candidates.
- Inspect response headers for interesting candidates.
- Explain why filename discovery alone is insufficient.
- Describe how sensitive findings should be documented safely.

### Exercise 7 — Discover Configuration Candidates

Create:

```text
wordlists/config-files.txt
```

Run:

```bash
ffuf \
  -w wordlists/config-files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab32-config.json \
  -of json
```

Tasks:

- Record candidate files.
- Compare responses with the baseline.
- Explain the risks of publicly exposed configuration.
- Explain why secrets should not be copied into reports.

### Exercise 8 — Discover Documentation

Create:

```text
wordlists/documentation-files.txt
```

Run:

```bash
ffuf \
  -w wordlists/documentation-files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab32-documentation.json \
  -of json
```

Tasks:

- Record documentation candidates.
- Inspect robots.txt and sitemap.xml.
- Explain what API documentation may reveal.
- Distinguish crawler guidance from access control.

### Exercise 9 — Discover Administrative Resources

Create:

```text
wordlists/admin-dev-resources.txt
```

Run:

```bash
ffuf \
  -w wordlists/admin-dev-resources.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab32-admin-dev.json \
  -of json
```

Tasks:

- Record administrative candidates.
- Inspect 401 and 403 responses.
- Explain why restricted resources can still be meaningful discoveries.
- Verify candidates manually.

### Exercise 10 — Discover Nested Content

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/admin/FUZZ \
  -mc all \
  -o results/lab32-admin-content.json \
  -of json
```

Tasks:

- Compare nested responses with root-level responses.
- Record interesting differences.
- Explain how prefix-based discovery works.
- Document the local environment limitation.

### Exercise 11 — Combine Filenames and Extensions

Create or inspect:

```text
wordlists/extensions.txt
```

Run:

```bash
ffuf \
  -w wordlists/files.txt:FILE \
  -w wordlists/extensions.txt:EXT \
  -u http://127.0.0.1:8000/FILE.EXT \
  -mode clusterbomb \
  -mc all \
  -o results/lab32-file-extensions.json \
  -of json
```

Tasks:

- Calculate the expected request count.
- Explain the Clusterbomb combinations.
- Verify the extension wordlist format.
- Compare the results with the `-e` scan.

### Exercise 12 — Compare Calibration

Run one scan with `-ac` and another without it.

Tasks:

- Compare the JSON outputs.
- Identify common responses.
- Explain the purpose of calibration.
- Discuss the possibility of false negatives.

### Exercise 13 — Build the Final Report

Create:

```text
results/lab32-hidden-content-report.md
```

Include:

- Assessment scope.
- Baseline.
- Directory discoveries.
- File discoveries.
- Extension discoveries.
- Backup candidates.
- Configuration candidates.
- Documentation resources.
- Administrative candidates.
- Response analysis.
- False-positive considerations.
- Manual verification.
- Environment limitations.
- Final conclusions.

---

## 20. Knowledge Check

Answer these questions before continuing.

**Q1.** What is hidden content discovery?

**Q2.** Why might a web application expose resources that are not linked from its homepage?

**Q3.** Why should you establish a response baseline?

**Q4.** What is the difference between a route and a physical directory?

**Q5.** How does FFUF perform directory discovery?

**Q6.** What does recursive fuzzing do?

**Q7.** How does the `-e` option help with file discovery?

**Q8.** Why are backup files potentially sensitive?

**Q9.** What information might a configuration file contain?

**Q10.** What is the purpose of robots.txt?

**Q11.** Is robots.txt an access-control mechanism?

**Q12.** Why might an HTTP 403 response be interesting?

**Q13.** How can multiple wordlists be combined for file and extension discovery?

**Q14.** Why should response filters be selected carefully?

**Q15.** What is the purpose of automatic calibration?

**Q16.** Why should sensitive response bodies not be copied into assessment reports?

**Q17.** What is the difference between an unverified candidate and a confirmed resource?

**Q18.** What limitations does the local training server have for hidden content discovery?

---

## 21. Completion Checklist

### Fundamentals

- [ ] Understand hidden content discovery.
- [ ] Understand baseline response analysis.
- [ ] Distinguish routes from physical directories.
- [ ] Understand common hidden resource categories.

### Discovery

- [ ] Performed directory enumeration.
- [ ] Tested recursive discovery.
- [ ] Performed file enumeration.
- [ ] Tested file extensions.
- [ ] Prepared backup filename candidates.
- [ ] Prepared configuration filename candidates.
- [ ] Discovered documentation candidates.
- [ ] Tested administrative resource names.
- [ ] Examined nested paths.
- [ ] Combined multiple wordlists.

### Analysis

- [ ] Compared known and unknown responses.
- [ ] Used matchers and filters.
- [ ] Tested automatic calibration.
- [ ] Verified interesting results manually.
- [ ] Identified potential false positives.
- [ ] Avoided unnecessary sensitive data collection.

### Reporting

- [ ] Saved JSON scan results.
- [ ] Recorded confirmed resources.
- [ ] Separated candidates from confirmed findings.
- [ ] Documented environment limitations.
- [ ] Created the final assessment report.
- [ ] Completed the knowledge check.

---

## 22. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 04 | Basic Directory Fuzzing | Directory discovery fundamentals. |
| Lab 05 | File and Extension Discovery | File enumeration. |
| Lab 06 | Directory Enumeration | Advanced directory discovery. |
| Lab 07 | File Enumeration | Targeted file discovery. |
| Lab 08 | Extension Enumeration | Extension testing. |
| Lab 22 | Advanced Matching and Filtering | Response analysis. |
| Lab 23 | Autocalibration | Baseline noise reduction. |
| Lab 24 | Recursive Fuzzing | Nested resource discovery. |
| Lab 28 | Web Application Assessment | Combined web assessment. |
| Lab 29 | API Endpoint Discovery | API resource discovery. |
| Lab 31 | Virtual Host Assessment | Hostname-based resource discovery. |

---

## 23. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 32 — Hidden Content Discovery<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>