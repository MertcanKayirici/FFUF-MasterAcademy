# 31 - Output Formats and Data Processing

> **FFUF Master Academy — Course 31**

## 1. Introduction

A fuzzing operation can generate a large amount of information.

During a scan, FFUF collects details such as:

- HTTP status codes.
- Response sizes.
- Word and line counts.
- Response durations.
- Discovered URLs.
- Redirect locations.
- Input payloads.
- Matched response information.

The terminal is useful for monitoring a running scan, but it is not always the best place to store and analyze results.

For longer assessments, automation, reporting, and evidence collection, results should be saved in a structured format.

FFUF provides several output formats and additional options for preserving response data and execution details.

This lesson explores how to save, inspect, process, and integrate FFUF results into other workflows.

## 2. Understanding FFUF Output

FFUF provides two primary ways to present results:

| Output Type | Description |
|---|---|
| Terminal output | Displays results during execution |
| Output files | Saves results for later analysis |

Terminal output is designed for interactive use.

Output files are more suitable for:

- Documentation.
- Reporting.
- Automation.
- Data processing.
- Evidence preservation.
- Comparison between scans.

### Basic Output Workflow

```text
          FFUF Scan
              |
              v
       HTTP Responses
              |
              v
       Matching Results
              |
              v
       Output Selection
              |
      +-------+-------+
      |       |       |
      v       v       v
    JSON    HTML     CSV
      |       |       |
      +-------+-------+
              |
              v
       Data Processing
              |
              v
       Analysis / Report
```

Choosing the correct output format depends on what you want to do with the results.

## 3. Understanding the `-o` Option

The `-o` option specifies the output file.

### Syntax

```bash
-o FILENAME
```

### Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results.json
```

This saves the scan results to:

```text
results.json
```

The output format can be specified separately using `-of`.

If you do not specify an output format, FFUF uses JSON by default.

### Important Distinction

| Option | Purpose |
|---|---|
| `-o` | Specifies the output file |
| `-of` | Specifies the output format |

You can use both options together:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results.html \
  -of html
```

## 4. Understanding Available Output Formats

FFUF supports six primary output formats.

| Format | Description |
|---|---|
| `json` | Standard JSON output |
| `ejson` | JSON output with Base64-encoded input data |
| `html` | Interactive HTML results table |
| `md` | Markdown table |
| `csv` | Comma-separated values |
| `ecsv` | CSV with Base64-encoded input data |

FFUF also supports:

```text
all
```

This generates all supported output formats.

### Format Overview

```text
                 FFUF OUTPUT
                      |
       +--------------+--------------+
       |              |              |
       v              v              v
     JSON           HTML            CSV
       |              |              |
       v              v              v
   Structured     Interactive     Spreadsheet
      Data          Viewing         Analysis

       +--------------+--------------+
       |              |
       v              v
     EJSON           ECSV
       |              |
       +--------------+
              |
              v
      Base64-Encoded Input
```

Each format serves a different purpose.

## 5. JSON Output

JSON is one of the most useful formats for automated processing.

It stores scan information in a structured representation that can be read by programming languages and data-processing tools.

### Generate JSON Output

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results.json \
  -of json
```

### Example JSON Structure

A simplified result structure looks like this:

```json
{
    "commandline": "ffuf -w wordlist.txt -u http://127.0.0.1:8000/FUZZ",
    "time": "2026-12-03T10:00:00Z",
    "results": [
        {
            "input": {
                "FUZZ": "admin"
            },
            "position": 1,
            "status": 200,
            "length": 1520,
            "words": 120,
            "lines": 45,
            "duration": 125000000,
            "url": "http://127.0.0.1:8000/admin",
            "host": "127.0.0.1:8000"
        }
    ],
    "config": {}
}
```

This is an illustrative structure, not a guaranteed complete representation of every FFUF version or scan.

### Why JSON Is Useful

JSON allows you to:

- Extract individual result fields.
- Filter results programmatically.
- Compare multiple scans.
- Build custom reports.
- Integrate FFUF with other tools.
- Automate follow-up analysis.

### Reading JSON with Python

```python
import json

with open("results.json", "r", encoding="utf-8") as file:
    data = json.load(file)

for result in data.get("results", []):
    print(
        result.get("status"),
        result.get("url"),
        result.get("length")
    )
```

This script reads the JSON file and prints the status code, URL, and response length for each result.

## 6. EJSON Output

EJSON is a JSON-based output format designed to preserve unusual input payloads.

In standard JSON output, input values are represented as strings.

However, certain payloads can contain characters that are inconvenient for downstream processing.

Examples include:

- Binary-like input.
- Special characters.
- Newlines.
- Commas.
- Unusual byte sequences.

EJSON uses Base64 encoding for input data.

### Generate EJSON

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results.ejson \
  -of ejson
```

### Why Use EJSON?

Consider a payload containing unusual characters.

Instead of relying on the original representation, Base64 encoding provides a predictable representation of the input bytes.

This is useful when:

- Processing unusual fuzzing payloads.
- Preserving input data.
- Transferring results between tools.
- Avoiding problems caused by special characters.

### Important Consideration

Base64 is an encoding mechanism, not encryption.

Anyone with the encoded value can decode it.

## 7. HTML Output

HTML output generates an interactive results page.

It is useful when you want to inspect results visually without writing a custom application.

### Generate HTML Output

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results.html \
  -of html
```

Open the generated file in a browser.

<text-placeholder />

### HTML Output Features

The HTML format provides an interactive table with features such as:

- Searching.
- Sorting.
- Reviewing results.
- Inspecting result fields.

### When to Use HTML

Use HTML when:

- Reviewing a large result set.
- Sharing results with team members.
- Preparing a visual overview.
- Comparing discovered endpoints.

HTML is convenient for human review, but JSON is generally more suitable for programmatic processing.

## 8. Markdown Output

Markdown output saves results in a Markdown-compatible table.

### Generate Markdown Output

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results.md \
  -of md
```

### Example Markdown Table

```markdown
| Input | Status | Size | Words | URL |
|---|---:|---:|---:|---|
| admin | 200 | 1520 | 120 | /admin |
| login | 200 | 980 | 85 | /login |
| backup | 403 | 320 | 12 | /backup |
```

### When to Use Markdown

Markdown is useful for:

- GitHub documentation.
- Assessment notes.
- README files.
- Technical reports.
- Knowledge bases.

It is particularly convenient when scan results need to become part of an existing Markdown document.

## 9. CSV Output

CSV is designed for tabular data processing.

It can be opened by spreadsheet applications and processed by many programming languages.

### Generate CSV

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results.csv \
  -of csv
```

### Example CSV Structure

```csv
input,status,length,words,lines,url
admin,200,1520,120,45,http://127.0.0.1:8000/admin
login,200,980,85,30,http://127.0.0.1:8000/login
backup,403,320,12,8,http://127.0.0.1:8000/backup
```

### Working with CSV

CSV files can be opened with:

- Microsoft Excel.
- LibreOffice Calc.
- Python pandas.
- Other spreadsheet and data-processing tools.

### Example: Read CSV with Python

```python
import csv

with open("results.csv", "r", encoding="utf-8", newline="") as file:
    reader = csv.DictReader(file)

    for row in reader:
        print(
            row["status"],
            row["url"]
        )
```

### Important Limitation

CSV does not include scraper extraction data.

If you need to preserve extracted scraper information, use another suitable output or collection method.

## 10. ECSV Output

ECSV is the CSV counterpart of EJSON.

It uses Base64 encoding for the input field to avoid problems when payloads contain characters that can interfere with CSV processing.

### Generate ECSV

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results.ecsv \
  -of ecsv
```

### ECSV vs CSV

| Feature | CSV | ECSV |
|---|---|---|
| Tabular structure | Yes | Yes |
| Base64-encoded input | No | Yes |
| Suitable for spreadsheets | Yes | Yes |
| Handles unusual input representation | Less suitable | More suitable |

Use ECSV when preserving unusual input values is important.

## 11. Generating All Output Formats

FFUF can generate all supported output formats in one execution.

Use:

```bash
-of all
```

### Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o scan_results \
  -of all
```

FFUF uses the specified filename as a base name and appends the relevant extensions.

The resulting files include:

```text
scan_results.json
scan_results.ejson
scan_results.html
scan_results.md
scan_results.csv
scan_results.ecsv
```

### When Is This Useful?

This is useful when the same scan needs to support multiple workflows:

- JSON for automation.
- HTML for visual inspection.
- Markdown for documentation.
- CSV for spreadsheet analysis.
- EJSON and ECSV for unusual payload preservation.

Keep in mind that generating every format creates additional files and may be unnecessary for small scans.

## 12. Understanding JSON Lines Output

FFUF also supports a machine-readable terminal output mode.

Use:

```bash
-json
```

This changes standard output into newline-delimited JSON records, commonly called JSON Lines or NDJSON.

### Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -json
```

Instead of the normal human-oriented terminal presentation, matching results are printed as JSON records, one per line.

### Why JSON Lines?

JSON Lines is useful for real-time processing.

A program can read each line independently without waiting for a complete JSON document.

### Example Processing Concept

```text
FFUF
 |
 v
JSON Lines Output
 |
 v
Streaming Reader
 |
 +------> Log Results
 |
 +------> Filter Findings
 |
 +------> Trigger Analysis
```

### JSON vs JSON Lines

| Feature | JSON Output File | JSON Lines |
|---|---|---|
| Flag | `-o` with `-of json` | `-json` |
| Structure | Complete JSON document | One JSON record per line |
| Main purpose | Save scan results | Stream matching results |
| Processing | Read complete document | Process records incrementally |

Do not confuse `-json` with `-of json`.

They control different output mechanisms.

## 13. Saving Matched Response Bodies

Sometimes the summary information is not enough.

For example, knowing that an endpoint returns HTTP 200 does not tell you exactly what the server returned.

FFUF provides:

```bash
-od DIRECTORY
```

This option stores matched responses, including their response bodies, in a directory.

### Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -od response_bodies
```

### Why Preserve Response Bodies?

Response bodies can contain:

- HTML source.
- JSON API responses.
- Error messages.
- Application metadata.
- Redirect-related content.
- Information relevant to manual verification.

### Example Directory

```text
response_bodies/
├── response_1
├── response_2
├── response_3
└── ...
```

The directory contains the saved matched response data.

### Important Consideration

`-od` is different from `-o`.

| Option | Purpose |
|---|---|
| `-o` | Saves structured scan results |
| `-od` | Saves matched response bodies |

For investigations that require both summary data and response evidence, use both options.

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results.json \
  -of json \
  -od response_bodies
```

## 14. Understanding Audit Logs

FFUF provides an audit logging option:

```bash
-audit-log FILE
```

It writes an audit log containing:

- Requests.
- Responses.
- The configuration used.

### Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -audit-log audit.log
```

### Why Use Audit Logs?

Audit logs are useful when:

- Reconstructing a scan.
- Investigating unexpected behavior.
- Reviewing request and response details.
- Preserving an execution record.
- Supporting technical assessment documentation.

### Audit Log vs Result File

| Feature | Result File | Audit Log |
|---|---|---|
| Purpose | Store scan results | Preserve request/response execution details |
| Typical content | Matched findings | Requests, responses, configuration |
| Main use | Analysis and reporting | Investigation and traceability |

Audit logs can contain sensitive information, including authentication headers, cookies, and response content.

Store them securely.

## 15. Understanding Debug Logs

FFUF also provides:

```bash
-debug-log FILE
```

This option writes internal logging information to a specified file.

### Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -debug-log debug.log
```

### When to Use Debug Logs

Use debug logs when:

- Investigating unexpected errors.
- Troubleshooting connection problems.
- Understanding internal execution behavior.
- Diagnosing unusual scan results.

### Debug Log vs Audit Log

| Option | Purpose |
|---|---|
| `-audit-log` | Records requests, responses, and configuration |
| `-debug-log` | Records internal logging information |

They serve different troubleshooting and documentation purposes.

## 16. Skipping Empty Output Files

FFUF provides:

```bash
-or
```

This option prevents creation of the output file when no results are found.

### Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results.json \
  -of json \
  -or
```

### Why Is This Useful?

Imagine running a large number of automated scans.

Without `-or`, scans that find nothing can still produce empty-result output files.

With `-or`, FFUF skips creating those files when no results are available.

This helps keep automated output directories cleaner.

## 17. Processing Results with Python

Once results have been saved, they can be processed programmatically.

Consider a JSON file containing multiple discovered endpoints.

You may want to identify:

- Successful responses.
- Forbidden endpoints.
- Redirects.
- Large responses.
- Interesting paths.

### Example: Filter HTTP 200 Results

```python
import json

with open("results.json", "r", encoding="utf-8") as file:
    data = json.load(file)

for result in data.get("results", []):
    if result.get("status") == 200:
        print(result["url"])
```

### Example: Filter by Response Size

```python
import json

with open("results.json", "r", encoding="utf-8") as file:
    data = json.load(file)

for result in data.get("results", []):
    if result.get("length", 0) > 1000:
        print(
            result.get("status"),
            result.get("length"),
            result.get("url")
        )
```

### Example: Export Selected Results

```python
import csv
import json

with open("results.json", "r", encoding="utf-8") as file:
    data = json.load(file)

with open("selected_results.csv", "w", encoding="utf-8", newline="") as file:
    writer = csv.writer(file)

    writer.writerow([
        "Status",
        "Length",
        "URL"
    ])

    for result in data.get("results", []):
        if result.get("status") in [200, 301, 302, 403]:
            writer.writerow([
                result.get("status"),
                result.get("length"),
                result.get("url")
            ])
```

These examples demonstrate how FFUF results can become input for custom analysis scripts.

## 18. Choosing the Right Output Format

Different tasks require different formats.

| Scenario | Recommended Format |
|---|---|
| General-purpose structured storage | JSON |
| Automated data processing | JSON |
| Real-time result processing | JSON Lines |
| Visual review | HTML |
| Technical documentation | Markdown |
| Spreadsheet analysis | CSV |
| Unusual input preservation | EJSON / ECSV |
| Response evidence collection | `-od` |
| Request and response traceability | `-audit-log` |
| Internal troubleshooting | `-debug-log` |

There is no universally best output format.

Choose the format based on how the results will be used.

## 19. Practical Workflow

A reliable output workflow should preserve both findings and the information needed to investigate them.

### Step 1 — Choose the Output Format

For a general assessment, JSON is a good starting point.

### Step 2 — Save the Results

```bash
-o results.json -of json
```

### Step 3 — Preserve Response Bodies When Needed

```bash
-od response_bodies
```

### Step 4 — Enable Audit Logging When Required

```bash
-audit-log audit.log
```

### Step 5 — Enable Debug Logging for Troubleshooting

```bash
-debug-log debug.log
```

### Step 6 — Process the Results

Use Python, command-line utilities, or other data-processing tools.

### Step 7 — Prepare Documentation

Convert relevant findings into Markdown, HTML, or another reporting format.

### Complete Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200,301,302,403 \
  -o results.json \
  -of json \
  -od response_bodies \
  -audit-log audit.log
```

This example saves structured results, matched response bodies, and an audit log.

Use audit logging only when the additional data is necessary and can be stored securely.

## 20. Common Mistakes

| Mistake | Explanation | Solution |
|---|---|---|
| Confusing `-o` and `-of` | They control different output settings | Use both when needed |
| Confusing `-json` and `-of json` | One controls terminal output; the other controls file output | Understand JSON Lines vs JSON files |
| Expecting response bodies in JSON | The result file is primarily structured result data | Use `-od` when body preservation is required |
| Expecting scraper data in CSV | CSV does not include scraper extraction data | Use another suitable collection method |
| Using CSV for unusual payloads | Special input characters can complicate processing | Consider ECSV |
| Forgetting `-or` | Empty output files may accumulate | Use `-or` in automation |
| Exposing audit logs | Logs may contain sensitive request and response data | Restrict access and protect stored files |
| Assuming HTML is ideal for automation | HTML is designed primarily for human inspection | Prefer JSON for programmatic processing |
| Ignoring output paths | Results may be saved somewhere unexpected | Use explicit paths |

## 21. Practical Exercise

Use a local test application or another explicitly authorized target.

### Task 1 — Generate JSON Output

Run FFUF and save the results as:

```text
results.json
```

Inspect the JSON structure.

Identify:

- `input`
- `status`
- `length`
- `words`
- `lines`
- `duration`
- `url`

### Task 2 — Generate HTML Output

Run the same scan using:

```bash
-of html
```

Open the generated HTML file and explore its interactive table.

### Task 3 — Generate CSV Output

Save the scan as:

```text
results.csv
```

Open it using a spreadsheet application.

### Task 4 — Generate All Formats

Use:

```bash
-of all
```

Verify that the six supported output formats are generated.

### Task 5 — Preserve Response Bodies

Use:

```bash
-od response_bodies
```

Inspect the generated directory.

### Task 6 — Enable Audit Logging

Use:

```bash
-audit-log audit.log
```

Review the information recorded in the log.

### Task 7 — Process JSON with Python

Write a Python script that:

1. Opens `results.json`.
2. Reads the `results` array.
3. Selects HTTP 200 responses.
4. Prints their URLs.
5. Exports the selected results to another CSV file.

### Task 8 — Compare Output Methods

Explain the difference between:

- `-o`
- `-of`
- `-json`
- `-od`
- `-audit-log`
- `-debug-log`
- `-or`

### Task 9 — Analysis

Answer these questions:

1. Which output formats does FFUF support?
2. What is the difference between JSON and EJSON?
3. What is the difference between CSV and ECSV?
4. What does HTML output provide?
5. What is Markdown output useful for?
6. What is JSON Lines?
7. What does `-od` preserve?
8. What is the purpose of an audit log?
9. When should debug logging be enabled?
10. What does `-or` prevent?
11. Why is JSON useful for automation?
12. Which format would you choose for a technical report, and why?

## 22. Key Takeaways

- FFUF supports terminal output and structured output files.
- `-o` specifies the output filename.
- `-of` selects the output format.
- Supported formats are JSON, EJSON, HTML, Markdown, CSV, and ECSV.
- `-of all` generates all supported file formats.
- JSON is suitable for structured processing and automation.
- EJSON and ECSV use Base64-encoded input data.
- HTML provides an interactive results table.
- Markdown is useful for technical documentation.
- CSV is suitable for spreadsheet processing.
- `-json` enables newline-delimited JSON terminal output.
- `-od` preserves matched response bodies.
- `-audit-log` records requests, responses, and configuration.
- `-debug-log` stores internal logging information.
- `-or` prevents empty output files from being created.
- Python can be used to filter and transform FFUF results.

## 23. Next Lesson

In the next lesson, we will explore **Configuration and Environment**.

We will examine FFUF configuration files, environment variables, configuration directories, and ways to maintain consistent settings across different environments.

## References

- [FFUF Official Documentation — Output](https://github.com/ffuf/ffuf/wiki/Output)
- [FFUF Official Documentation — Configuration](https://github.com/ffuf/ffuf/wiki/Configuration)
- [FFUF Official CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [Python JSON Documentation](https://docs.python.org/3/library/json.html)
- [Python CSV Documentation](https://docs.python.org/3/library/csv.html)
- [JSON Lines Documentation](https://jsonlines.org/)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>