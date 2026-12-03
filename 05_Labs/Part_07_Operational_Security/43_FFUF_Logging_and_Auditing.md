# Lab 43 — FFUF Logging and Auditing

## 1. Lab Overview

Fuzzing generates HTTP requests that can produce a significant amount of application and network activity.

In professional security assessments, executing a scan is only part of the process. You must also understand what happened during the scan, preserve relevant evidence, and make your activity reproducible.

Logging and auditing help answer important questions:

- Which target was tested?
- When did the scan start and finish?
- Which FFUF command was executed?
- Which wordlist was used?
- How many requests were generated?
- Which responses were observed?
- Were errors or interruptions encountered?
- Can another analyst reproduce the results?

FFUF provides several output formats and options that help preserve scan results. Additional shell logging and structured notes can provide the operational context that raw results alone do not contain.

In this lab, you will learn how to organize FFUF output, preserve execution details, maintain an audit trail, and produce reproducible scan records.

### Learning Objectives

By completing this lab, you should be able to:

- Understand the difference between logging and auditing.
- Preserve FFUF scan output.
- Use FFUF output formats appropriately.
- Record command execution details.
- Capture terminal output.
- Maintain scan metadata.
- Organize evidence by target and assessment.
- Process JSON output.
- Identify sensitive information in logs.
- Build a reproducible scan record.
- Create a structured audit report.

**Target:** An authorized local training environment or an explicitly permitted assessment target.

**Primary Tool:** FFUF.

**Supporting Tools:** Bash, curl, Python, and standard command-line utilities.

---

## 2. Understanding Logging and Auditing

Logging and auditing are related, but they serve different purposes.

### Logging

Logging records events and execution information.

For FFUF, useful log information may include:

- Scan start time.
- Scan completion time.
- Target URL.
- FFUF command.
- Wordlist path.
- Output file.
- Execution errors.
- Process exit status.
- Scan duration.

### Auditing

Auditing involves reviewing recorded activity to determine what was performed and whether the activity followed the expected procedures.

An audit may answer:

- Was the correct target tested?
- Was the scan within the authorized scope?
- Was an appropriate wordlist selected?
- Were request rates controlled?
- Were results preserved?
- Were findings manually verified?
- Were sensitive values handled appropriately?

### Logging vs. Auditing

| Logging | Auditing |
|---|---|
| Records execution events | Reviews recorded activity |
| Captures commands and output | Evaluates whether actions were appropriate |
| Preserves operational details | Checks scope and methodology |
| Helps troubleshoot failures | Helps establish accountability |
| Supports reproducibility | Supports assessment quality |

Logging provides the evidence. Auditing evaluates it.

---

## 3. FFUF Output Options

FFUF supports several output formats.

The most relevant options include:

| Option | Purpose |
|---|---|
| `-o` | Specifies the output file |
| `-of` | Selects the output format |
| `-s` | Silent mode |
| `-v` | Verbose output |
| `-debug-log` | Writes FFUF debug information to a file |

Common output formats include:

| Format | Use Case |
|---|---|
| `json` | Structured result processing |
| `ejson` | JSON output with additional result information |
| `html` | Human-readable report |
| `md` | Markdown report |
| `csv` | Tabular result processing |
| `ecsv` | CSV output with additional result information |
| `all` | Writes supported output formats |

Always check the installed FFUF version and its help output for the options and formats available in that version.

Display FFUF help:

```bash
ffuf -h
```

### JSON Output

JSON is particularly useful for automated processing.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results/lab43/scan.json \
  -of json
```

### HTML Output

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results/lab43/scan.html \
  -of html
```

### Markdown Output

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results/lab43/scan.md \
  -of md
```

### CSV Output

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results/lab43/scan.csv \
  -of csv
```

Different formats serve different purposes.

Use JSON when you intend to process results programmatically. Use HTML or Markdown when a readable summary is useful.

---

## 4. Prepare the Logging Workspace

Create a dedicated directory:

```bash
mkdir -p results/lab43/{scans,logs,metadata,reports}
```

Recommended structure:

```text
results/lab43/
├── scans/
├── logs/
├── metadata/
└── reports/
```

Each directory has a specific purpose.

| Directory | Purpose |
|---|---|
| `scans/` | Raw FFUF result files |
| `logs/` | Execution and terminal logs |
| `metadata/` | Scan configuration and context |
| `reports/` | Audit summaries and findings |

### Naming Convention

Use filenames that identify the target, technique, and execution date.

Example:

```text
target01-directories-2026-12-03.json
target01-directories-2026-12-03.log
target01-directories-2026-12-03.md
```

Avoid ambiguous filenames such as:

```text
output.json
test.log
results-final2.json
```

Consistent naming makes evidence easier to locate and review.

---

## 5. Stage 1 — Record Scan Metadata

Before running FFUF, record the scan configuration.

Create:

```text
results/lab43/metadata/scan-metadata.md
```

Template:

```markdown
# FFUF Scan Metadata

## Assessment Information

- Assessment:
- Target:
- Scope:
- Operator:
- Date:

## Scan Configuration

- Technique:
- HTTP Method:
- Target URL:
- Wordlist:
- FFUF Version:
- Request Rate:
- Thread Count:
- Matchers:
- Filters:

## Execution

- Start Time:
- End Time:
- Exit Status:
- Output File:
- Log File:

## Notes

## Limitations
```

This metadata provides context that may not be present in the FFUF output file.

### Record FFUF Version

```bash
ffuf -V
```

### Record Wordlist Information

```bash
wc -l wordlists/directories.txt
```

This records the number of lines in the selected wordlist.

It does not necessarily indicate the number of unique or valid requests. Duplicate entries and processing behavior may affect the actual request count.

---

## 6. Stage 2 — Preserve FFUF Output

Run a scan with a dedicated output file:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab43/scans/directories.json \
  -of json
```

Check whether the file exists:

```bash
ls -lh results/lab43/scans/
```

Inspect the JSON:

```bash
python3 -m json.tool results/lab43/scans/directories.json
```

### Why Preserve Raw Output?

Raw output allows you to:

- Review results later.
- Compare scans.
- Process results using Python.
- Generate reports.
- Reproduce important findings.
- Verify whether a summary omitted relevant details.

Do not overwrite an earlier scan unless the assessment's evidence-retention procedure explicitly allows it.

Use a new filename for each execution.

---

## 7. Stage 3 — Capture Terminal Output

FFUF can write structured results to a file, but you may also want to preserve the terminal session.

Bash provides the `tee` command for this purpose.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab43/scans/directories.json \
  -of json \
  2>&1 | tee results/lab43/logs/directories-terminal.log
```

This sends the combined terminal output to:

1. The terminal.
2. The specified log file.

### Understand the Redirection

```bash
2>&1
```

Redirects standard error to standard output.

```bash
|
```

Pipes the combined output to the next command.

```bash
tee filename.log
```

Displays the received output and writes it to a file.

### Important: Pipeline Exit Status

In Bash, the exit status of a pipeline normally reflects the last command.

In the previous example, that is `tee`, not necessarily FFUF.

Enable `pipefail` when you need the pipeline to report a failure from an earlier command:

```bash
set -o pipefail
```

For a script or shell session where the exact FFUF exit status must be recorded, capture it explicitly.

Example:

```bash
set -o pipefail

ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab43/scans/directories.json \
  -of json \
  2>&1 | tee results/lab43/logs/directories-terminal.log

FFUF_EXIT=${PIPESTATUS[0]}

echo "FFUF exit status: $FFUF_EXIT"
```

`PIPESTATUS` is a Bash array containing the exit statuses of the most recent foreground pipeline.

Capture it immediately after the pipeline because subsequent commands can replace its contents.

---

## 8. Stage 4 — Enable FFUF Debug Logging

FFUF provides a debug logging option:

```bash
-debug-log
```

Use it when investigating FFUF execution behavior or troubleshooting a problem.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -debug-log results/lab43/logs/ffuf-debug.log \
  -o results/lab43/scans/debug-scan.json \
  -of json
```

### When Is Debug Logging Useful?

- Investigating unexpected execution behavior.
- Troubleshooting configuration problems.
- Reviewing errors.
- Diagnosing unusual request behavior.
- Supporting technical analysis.

Debug logs are not a replacement for the final result file or assessment metadata.

They may contain implementation details or request-related information that should be handled carefully.

Do not publish debug logs without reviewing them for sensitive information.

---

## 9. Stage 5 — Record Execution Time

Execution time is useful when comparing scans or documenting an assessment.

Bash provides the `date` command.

Record the current timestamp:

```bash
date -Is
```

A simple execution record:

```bash
echo "Scan started: $(date -Is)" \
  >> results/lab43/logs/execution.log

ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab43/scans/timed-scan.json \
  -of json

FFUF_EXIT=$?

echo "Scan finished: $(date -Is)" \
  >> results/lab43/logs/execution.log

echo "Exit status: $FFUF_EXIT" \
  >> results/lab43/logs/execution.log
```

This records the start time, completion time, and FFUF exit status.

For more accurate duration measurement, use Bash's `SECONDS` variable:

```bash
SECONDS=0

ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab43/scans/timed-scan.json \
  -of json

FFUF_EXIT=$?

DURATION=$SECONDS

echo "Duration: ${DURATION} seconds"
echo "Exit status: $FFUF_EXIT"
```

This measures elapsed shell time in whole seconds.

---

## 10. Stage 6 — Create a Reusable Scan Record

A consistent scan record makes assessments easier to review.

Create:

```text
results/lab43/metadata/scan-record.md
```

Example template:

```markdown
# Scan Record

## Identification

- Scan ID:
- Target:
- Technique:
- Date:

## Configuration

- FFUF Version:
- Wordlist:
- HTTP Method:
- Target URL:
- Request Rate:
- Threads:
- Matchers:
- Filters:

## Execution

- Start Time:
- End Time:
- Duration:
- Exit Status:

## Evidence

- JSON Output:
- Terminal Log:
- Debug Log:

## Review

- Interesting Candidates:
- False Positives:
- Manual Verification:
- Reviewer Notes:

## Conclusion
```

A scan record should describe what actually happened.

Do not fill in request counts, findings, or completion status based on assumptions.

---

## 11. Stage 7 — Inspect and Process JSON Logs

JSON output is useful because it can be processed programmatically.

Inspect the file:

```bash
python3 -m json.tool results/lab43/scans/directories.json
```

You can also use Python to extract basic metadata.

Example:

```python
import json

path = "results/lab43/scans/directories.json"

with open(path, "r", encoding="utf-8") as file:
    data = json.load(file)

print("Command:", data.get("commandline"))
print("Results:", len(data.get("results", [])))

for result in data.get("results", []):
    print(
        result.get("status"),
        result.get("length"),
        result.get("url")
    )
```

### What This Script Does

1. Opens the JSON file.
2. Parses the JSON document.
3. Reads the command line metadata if available.
4. Counts the result entries.
5. Prints selected fields from each result.

The script does not determine whether a discovered resource is valid.

That requires response analysis and manual verification.

### Handle Missing Fields

Different FFUF versions or output formats may expose different fields.

Use defensive access:

```python
status = result.get("status", "Unknown")
url = result.get("url", "Unknown")
length = result.get("length", 0)
```

Do not assume every field will always be present.

---

## 12. Stage 8 — Compare Scan Records

Comparing scans can help identify changes in application behavior.

For example, you may run:

- A scan before an application change.
- A scan after an application change.
- A scan with a different wordlist.
- A scan using different filtering settings.

Preserve each result separately:

```text
results/lab43/scans/
├── directories-before.json
├── directories-after.json
└── directories-expanded.json
```

### Comparison Questions

- Did new paths appear?
- Did response status codes change?
- Did response sizes change?
- Did the target begin redirecting differently?
- Did filtering remove results?
- Were different wordlists used?

### Important

A difference between two scan outputs does not automatically mean that the application changed.

Differences can also result from:

- Different wordlists.
- Different request settings.
- Different authentication state.
- Different server responses.
- Rate limiting.
- Temporary network problems.

Record the configuration of both scans before comparing their results.

---

## 13. Stage 9 — Logging Sensitive Information Safely

Logs may contain information that should not be shared publicly.

Potentially sensitive information includes:

- Session cookies.
- Authentication tokens.
- Authorization headers.
- Passwords.
- API keys.
- Private hostnames.
- Internal application details.
- Personally identifiable information.

### Safe Logging Principles

1. Do not place real passwords in shell commands.
2. Avoid storing unnecessary authentication values.
3. Review terminal logs before sharing them.
4. Restrict access to assessment evidence.
5. Keep private assessment records separate from public reports.
6. Redact sensitive values when preparing sanitized evidence.
7. Follow the engagement's evidence-retention requirements.

### Example of a Sanitized Record

Instead of:

```text
Authorization: Bearer actual-secret-token
```

Use:

```text
Authorization: Bearer [REDACTED]
```

Preserve enough information to explain the finding without exposing unnecessary secrets.

Do not alter original evidence in a way that destroys its integrity. Keep original records access-controlled and create separate sanitized copies for sharing.

---

## 14. Stage 10 — Build an Audit Summary

An audit summary provides a concise overview of the scan.

Example:

```markdown
# FFUF Audit Summary

## Assessment

- Target:
- Scope:
- Date:

## Execution

- Technique:
- Wordlist:
- FFUF Version:
- Start Time:
- End Time:
- Exit Status:

## Request Configuration

- Rate:
- Threads:
- Matchers:
- Filters:

## Evidence Files

- Raw JSON:
- Terminal Log:
- Debug Log:

## Review

- Scope Compliance:
- False Positive Review:
- Manual Verification:
- Sensitive Data Review:

## Conclusion
```

### Audit Questions

Before marking a scan as complete, verify:

- Was the target within scope?
- Was the correct URL used?
- Was the intended wordlist selected?
- Were request limits respected?
- Was the output file created?
- Were errors reviewed?
- Were interesting findings verified?
- Were sensitive values handled correctly?

---

## 15. Practical Exercises

### Exercise 1 — Basic JSON Logging

Run a directory scan and save JSON output.

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab43/scans/exercise1.json \
  -of json
```

Tasks:

- Inspect the output file.
- Format the JSON.
- Identify its top-level structure.
- Record the result count.

### Exercise 2 — Terminal Logging

Run a scan using `tee`.

Tasks:

- Save terminal output.
- Compare the terminal log with the JSON result.
- Explain the purpose of each file.

### Exercise 3 — Debug Logging

Run a controlled scan with `-debug-log`.

Tasks:

- Locate the debug file.
- Inspect its contents.
- Identify useful diagnostic information.
- Explain why debug logs should not automatically be shared publicly.

### Exercise 4 — Execution Metadata

Record:

- Start time.
- End time.
- Duration.
- FFUF version.
- Wordlist.
- Target.
- Exit status.

Tasks:

- Create a scan metadata file.
- Compare it with the FFUF JSON output.
- Identify information that exists only in your metadata.

### Exercise 5 — JSON Processing

Use Python to:

- Load a JSON result.
- Count entries.
- Extract URLs.
- Print status codes.
- Identify missing fields safely.

### Exercise 6 — Audit Review

Review your previous scan records.

Answer:

- Was the correct target used?
- Was the scan controlled?
- Were raw results preserved?
- Were false positives identified?
- Were findings verified?
- Was sensitive information exposed?

### Exercise 7 — Final Audit Record

Create:

```text
results/lab43/reports/final-audit.md
```

Include the configuration, execution details, evidence files, review notes, and conclusion.

---

## 16. Common Mistakes

### 16.1 Saving Only Terminal Output

Terminal output may be difficult to process later.

**Better approach:** Preserve structured FFUF output alongside the terminal log.

### 16.2 Using Ambiguous Filenames

Generic names make it difficult to identify which scan produced a result.

**Better approach:** Include the target, technique, and date in filenames.

### 16.3 Ignoring the FFUF Exit Status

A pipeline may report the status of `tee` instead of FFUF.

**Better approach:** Use `pipefail` and capture `PIPESTATUS` when using a Bash pipeline.

### 16.4 Overwriting Previous Results

Overwriting evidence makes comparisons and reproduction harder.

**Better approach:** Use unique filenames for each scan execution.

### 16.5 Treating Debug Logs as Final Reports

Debug output is designed for diagnostics, not as a complete assessment report.

**Better approach:** Maintain separate raw results, execution logs, metadata, and reports.

### 16.6 Recording Incomplete Metadata

A JSON result may not contain every operational detail needed for an audit.

**Better approach:** Maintain a separate scan record.

### 16.7 Publishing Sensitive Logs

Logs can expose authentication or internal application data.

**Better approach:** Restrict access and prepare sanitized copies when sharing is necessary.

### 16.8 Assuming a Scan Completed Successfully

The existence of an output file does not prove that the scan completed as expected.

**Better approach:** Check the exit status, execution log, and result file.

---

## 17. Knowledge Check

1. What is the difference between logging and auditing?
2. Why should FFUF output be preserved?
3. What does the `-o` option do?
4. What is the purpose of `-of`?
5. Why is JSON useful for automation?
6. What is the purpose of the `tee` command?
7. What does `2>&1` do?
8. Why can a Bash pipeline report an unexpected exit status?
9. What does `set -o pipefail` change?
10. What information does `PIPESTATUS` provide?
11. When is `-debug-log` useful?
12. Why should scan metadata be stored separately?
13. What is the purpose of recording the FFUF version?
14. Why should each scan have a unique output filename?
15. What kinds of sensitive information might appear in logs?
16. Why should raw evidence be preserved separately from sanitized reports?
17. Why should two scan results be compared only after reviewing their configurations?
18. What should an audit summary contain?

---

## 18. Completion Checklist

- [ ] Understand logging and auditing.
- [ ] Identify FFUF output options.
- [ ] Save JSON output.
- [ ] Generate HTML or Markdown output.
- [ ] Capture terminal output with `tee`.
- [ ] Understand standard output and standard error redirection.
- [ ] Capture pipeline exit status correctly.
- [ ] Use FFUF debug logging.
- [ ] Record scan execution time.
- [ ] Create scan metadata.
- [ ] Process JSON results with Python.
- [ ] Compare scan records.
- [ ] Identify sensitive information.
- [ ] Prepare a sanitized report.
- [ ] Complete an audit summary.

---

## 19. Related Labs

| Lab | Topic |
|---|---|
| Lab 22 | Advanced Matching and Filtering |
| Lab 27 | Raw HTTP Request Fuzzing |
| Lab 28 | Web Application Assessment |
| Lab 35 | Complete Web Assessment |
| Lab 42 | Final CTF Lab |
| Lab 50 | JSON Output Processing |
| Lab 51 | Automated Reporting |

---

## 20. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/)
- [Python JSON Documentation](https://docs.python.org/3/library/json.html)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 43 — FFUF Logging and Auditing<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>