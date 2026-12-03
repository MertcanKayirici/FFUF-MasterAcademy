# Lab 37 — Directory and File Discovery

## 1. Lab Overview

Directory and file discovery is a fundamental part of web enumeration in CTF environments.

Applications often expose resources that are not directly linked from the homepage. These resources may include administrative interfaces, documentation, backup candidates, configuration files, and application-specific directories.

In this lab, you will learn how to perform targeted directory and file discovery using FFUF and how to investigate the results systematically.

### Learning Objectives

- Perform targeted directory enumeration.
- Discover files using extension combinations.
- Use specialized wordlists.
- Enumerate content inside discovered directories.
- Apply response matching and filtering.
- Reduce false positives.
- Verify discovered resources manually.
- Organize directory and file discovery evidence.

**Target:** `http://127.0.0.1:8000` or an authorized CTF target.

**Authorization:** Only perform these activities against systems you own or are explicitly authorized to test.

---

## 2. Directory and File Discovery Strategy

Directory and file discovery should be performed in stages.

```text
       Initial Reconnaissance
                |
                v
       Directory Enumeration
                |
                v
         Identify Candidates
                |
                v
          File Enumeration
                |
                v
       Extension Combinations
                |
                v
      Targeted Directory Scans
                |
                v
        Response Comparison
                |
                v
        Manual Verification
```

The results of each stage should guide the next one.

For example, discovering `/admin` may justify a targeted scan of `/admin/FUZZ`.

---

## 3. Prepare the Workspace

Create a dedicated results directory:

```bash
mkdir -p results/lab37/{directories,files,extensions,verification}
```

Use the wordlists developed in previous labs:

```text
wordlists/
├── directories.txt
├── files.txt
├── hidden-files.txt
├── backup-files.txt
├── config-files.txt
├── documentation-files.txt
├── admin-dev-resources.txt
└── extensions.txt
```

### Wordlist Selection

| Wordlist | Purpose |
|---|---|
| `directories.txt` | Common directories |
| `files.txt` | Common filenames |
| `hidden-files.txt` | Hidden file candidates |
| `backup-files.txt` | Backup filename candidates |
| `config-files.txt` | Configuration filename candidates |
| `documentation-files.txt` | Documentation candidates |
| `admin-dev-resources.txt` | Administrative and development resources |
| `extensions.txt` | File extension candidates |

Choose wordlists according to the target and assessment objective. Larger wordlists are not automatically better.

---

## 4. Stage 1 — Establish a Baseline

Before scanning, inspect a known resource and an unknown path:

```bash
curl -i http://127.0.0.1:8000/
```

```bash
curl -i http://127.0.0.1:8000/nonexistent-lab37-path
```

Record:

- Status codes.
- Response sizes.
- Content types.
- Redirect behavior.
- Response body characteristics.

The baseline helps identify generic error pages and fallback responses.

Save the observations:

```text
results/lab37/verification/baseline.md
```

---

## 5. Stage 2 — Basic Directory Enumeration

Start with a common directory wordlist:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab37/directories/basic.json \
  -of json
```

Review the results and identify candidates that deserve further investigation.

Example candidates:

```text
/admin
/dashboard
/api
/uploads
/docs
/reports
```

These paths are examples, not guaranteed findings.

### Verify Candidates

```bash
curl -i http://127.0.0.1:8000/admin
```

```bash
curl -i http://127.0.0.1:8000/docs
```

Compare the responses with the baseline.

---

## 6. Stage 3 — Targeted Directory Enumeration

When a directory is identified, enumerate its contents separately.

For example:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/admin/FUZZ \
  -mc all \
  -o results/lab37/directories/admin-content.json \
  -of json
```

For another candidate:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/docs/FUZZ \
  -mc all \
  -o results/lab37/directories/docs-content.json \
  -of json
```

### Why Targeted Enumeration?

Targeted enumeration helps you:

- Focus on relevant application areas.
- Use more appropriate wordlists.
- Reduce unnecessary requests.
- Organize results by discovered directory.
- Investigate findings systematically.

Do not assume that a discovered directory contains files simply because it exists.

---

## 7. Stage 4 — File Enumeration

Search for common filenames:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab37/files/common-files.json \
  -of json
```

Next, search for hidden file candidates:

```bash
ffuf \
  -w wordlists/hidden-files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab37/files/hidden-files.json \
  -of json
```

Search for documentation candidates:

```bash
ffuf \
  -w wordlists/documentation-files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab37/files/documentation.json \
  -of json
```

### Investigation

When a candidate is returned, determine:

1. Whether the response differs from the baseline.
2. Whether the resource is reproducible.
3. Whether the content type is expected.
4. Whether the body contains meaningful application content.
5. Whether the resource should be investigated further.

Do not treat every successful response as a real file.

---

## 8. Stage 5 — Extension-Based Discovery

Some applications use predictable file extensions.

Use the `-e` option to append extensions to each wordlist entry:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .html,.txt,.json,.php \
  -mc all \
  -o results/lab37/extensions/common-extensions.json \
  -of json
```

For example, a wordlist entry such as:

```text
config
```

can be tested with:

```text
config.html
config.txt
config.json
config.php
```

### Custom Extension Wordlist

You can also use the extension wordlist with a second FUZZ position.

Example:

```bash
ffuf \
  -w wordlists/files.txt:FILE \
  -w wordlists/extensions.txt:EXT \
  -u http://127.0.0.1:8000/FILE.EXT \
  -mode clusterbomb \
  -mc all \
  -o results/lab37/extensions/custom-extensions.json \
  -of json
```

This tests combinations of filenames and extensions.

If the filename list contains \(F\) entries and the extension list contains \(E\) entries, Clusterbomb generates:

\[
F \times E
\]

combinations.

Use a manageable number of candidates to avoid unnecessary request volume.

---

## 9. Stage 6 — Backup and Configuration Candidates

Backup and configuration filenames can reveal useful information during authorized assessments.

### Backup Discovery

```bash
ffuf \
  -w wordlists/backup-files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab37/files/backup-candidates.json \
  -of json
```

### Configuration Discovery

```bash
ffuf \
  -w wordlists/config-files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab37/files/config-candidates.json \
  -of json
```

### Important Considerations

A backup or configuration filename appearing in the results does not prove that the file exists.

If a potentially sensitive file is identified:

- Do not download it unnecessarily.
- Do not extract credentials or secrets.
- Follow the CTF platform's rules.
- Record the observed behavior safely.
- Avoid including sensitive values in reports.

---

## 10. Stage 7 — Administrative and Development Resources

Administrative and development paths may expose additional application functionality.

Use the specialized wordlist:

```bash
ffuf \
  -w wordlists/admin-dev-resources.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab37/directories/admin-dev.json \
  -of json
```

Potential candidates include:

```text
/admin
/dev
/test
/staging
/debug
/internal
```

Investigate each response individually.

An administrative path returning 401 or 403 may still be relevant because it can indicate an access-controlled resource.

Do not attempt to bypass access controls unless the assigned challenge explicitly authorizes that activity.

---

## 11. Stage 8 — Matching, Filtering, and False Positive Reduction

Directory and file discovery can generate large amounts of noise.

Use matchers and filters to improve result quality.

### Match Specific Status Codes

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200,301,302,401,403 \
  -o results/lab37/directories/matched.json \
  -of json
```

### Filter a Known Response Size

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -fs 1234 \
  -o results/lab37/directories/filtered.json \
  -of json
```

The size value is illustrative. Replace it with a value observed in your own baseline.

### Automatic Calibration

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -ac \
  -o results/lab37/directories/calibrated.json \
  -of json
```

### Important

Do not filter responses only because they look unusual.

A 401, 403, or 405 response may reveal useful information about the application's structure.

Always compare results against known and unknown response behavior.

---

## 12. Stage 9 — Manual Verification

Automated discovery should always be followed by manual verification.

For every interesting candidate:

```bash
curl -i http://127.0.0.1:8000/candidate
```

Record:

- Exact URL.
- HTTP status.
- Response headers.
- Response body characteristics.
- Comparison with baseline.
- Whether the behavior is reproducible.

### Result Classification

| Classification | Meaning |
|---|---|
| Confirmed | Resource manually verified |
| Candidate | Interesting response requiring investigation |
| False Positive | Generic or misleading response |
| Inconclusive | Insufficient evidence |

A 200 response alone does not confirm a valid directory or file.

---

## 13. Stage 10 — Controlled Scanning

Large wordlists and extension combinations can generate substantial request volumes.

Use controlled settings:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -rate 10 \
  -t 5 \
  -maxtime 120 \
  -o results/lab37/directories/controlled.json \
  -of json
```

Important options:

| Option | Purpose |
|---|---|
| `-rate` | Limits requests per second |
| `-t` | Controls concurrent threads |
| `-maxtime` | Limits total scan duration |
| `-p` | Adds a delay between requests |

Use conservative settings and monitor the target's behavior.

---

## 14. Stage 11 — Evidence Organization

Keep each scan's output separate.

Recommended structure:

```text
results/lab37/
├── directories/
│   ├── basic.json
│   ├── admin-content.json
│   ├── docs-content.json
│   └── admin-dev.json
├── files/
│   ├── common-files.json
│   ├── hidden-files.json
│   ├── documentation.json
│   ├── backup-candidates.json
│   └── config-candidates.json
├── extensions/
│   ├── common-extensions.json
│   └── custom-extensions.json
└── verification/
    └── findings.md
```

Review JSON files:

```bash
python3 -m json.tool results/lab37/directories/basic.json
```

Create `findings.md`:

```markdown
# Lab 37 — Directory and File Discovery

## Target

## Baseline

## Directory Findings

## File Findings

## Extension Findings

## Backup and Configuration Candidates

## Administrative Resources

## False Positives

## Manual Verification

## Conclusion
```

Preserve original FFUF output and keep analysis notes separate.

---

## 15. Practical Exercises

### Exercise 1 — Directory Enumeration

- Run a basic directory scan.
- Identify at least three candidates.
- Compare them against the baseline.
- Verify interesting responses manually.

### Exercise 2 — Targeted Enumeration

- Select a discovered directory.
- Enumerate its potential contents.
- Save the results separately.
- Explain why targeted enumeration is useful.

### Exercise 3 — File and Extension Discovery

- Search for common files.
- Test multiple extensions.
- Compare extension-based results.
- Identify possible false positives.

### Exercise 4 — Specialized Wordlists

- Test hidden file candidates.
- Test backup filename candidates.
- Test configuration filename candidates.
- Test administrative and development resources.

### Exercise 5 — Response Analysis

- Apply status-code matching.
- Apply a baseline-derived size filter.
- Run automatic calibration.
- Compare the outputs.

### Exercise 6 — Final Report

- Verify interesting candidates.
- Classify findings.
- Preserve JSON evidence.
- Create a concise technical report.

---

## 16. Knowledge Check

1. Why should directory enumeration precede targeted file enumeration?
2. What is the purpose of the `-e` option?
3. How does a custom extension wordlist differ from using `-e`?
4. How many combinations does Clusterbomb generate with two wordlists?
5. Why are specialized wordlists useful?
6. Why can backup filename candidates be important?
7. What might a 403 response reveal?
8. How can automatic calibration reduce false positives?
9. Why should filters be based on observed response behavior?
10. Why is manual verification necessary?
11. What is the difference between a candidate and a confirmed resource?
12. Why should scan outputs be organized by discovery stage?

---

## 17. Completion Checklist

- [ ] Established a response baseline.
- [ ] Performed basic directory enumeration.
- [ ] Performed targeted directory enumeration.
- [ ] Discovered common file candidates.
- [ ] Tested multiple file extensions.
- [ ] Used specialized wordlists.
- [ ] Tested backup and configuration candidates.
- [ ] Tested administrative and development resources.
- [ ] Applied matching and filtering.
- [ ] Used automatic calibration.
- [ ] Controlled request volume.
- [ ] Verified interesting candidates manually.
- [ ] Identified false positives.
- [ ] Saved JSON evidence.
- [ ] Created a findings report.

---

## 18. Local Environment Limitations

The local training server provides predefined routes and limited application behavior.

It does not provide:

- Arbitrary nested directories.
- A complete physical file hierarchy.
- Real backup archives.
- Real configuration files.
- A comprehensive administrative interface.
- Dynamic directory generation.

Some scans may therefore return generic responses or no meaningful findings.

Use the local environment to practice FFUF commands, wordlist selection, filtering, and verification. Do not interpret illustrative candidates as confirmed discoveries.

---

## 19. Related Labs

| Lab | Topic |
|---|---|
| Lab 04 | Basic Directory Fuzzing |
| Lab 05 | File and Extension Discovery |
| Lab 06 | Directory Enumeration |
| Lab 07 | File Enumeration |
| Lab 08 | Extension Enumeration |
| Lab 32 | Hidden Content Discovery |
| Lab 36 | Basic Web Enumeration |

---

## 20. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 37 — Directory and File Discovery<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>