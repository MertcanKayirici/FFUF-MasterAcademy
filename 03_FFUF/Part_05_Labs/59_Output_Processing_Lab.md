# 59 - Output Processing Lab

> **FFUF Master Academy — Part 05: Practical Labs**

## 1. Introduction

Running a fuzzing scan is only one part of a web security assessment.

After a scan finishes, its results need to be collected, organized, analyzed, and documented.

FFUF provides several output options that make this process easier.

In this lesson, you will learn how to:

- Save scan results to files.
- Understand FFUF output formats.
- Generate JSON, CSV, HTML, and Markdown reports.
- Preserve matched response bodies.
- Create audit logs.
- Process JSON results with Python and command-line tools.
- Extract useful information from scan results.
- Build a reproducible reporting workflow.

All exercises use the academy's local lab environment. Only process results from systems you own or have permission to assess.

## 2. Understanding FFUF Output

FFUF provides two main ways to display scan results:

1. Terminal output.
2. File-based output.

Terminal output is useful during a scan because it provides immediate feedback.

File-based output is useful when you need to:

- Review results later.
- Compare multiple scans.
- Process results programmatically.
- Create reports.
- Share assessment findings.
- Preserve evidence.

A simplified workflow:

```text
FFUF Scan
    |
    v
HTTP Responses
    |
    v
Matcher and Filter Logic
    |
    v
Selected Results
    |
    v
Output Generation
    |
    +------ JSON
    |
    +------ CSV
    |
    +------ HTML
    |
    +------ Markdown
    |
    +------ Response Files
    |
    +------ Audit Log
```

## 3. Preparing the Lab

Use the existing academy server:

```text
http://127.0.0.1:8000
```

Create a small wordlist:

```text
wordlists/output-lab.txt
```

Contents:

```text
admin
dashboard
api
login
robots.txt
search
unknown
```

Create a directory for the results:

```bash
mkdir -p reports/output-lab
```

The directory will contain the files generated throughout this lesson.

## 4. Saving Results With `-o`

FFUF uses:

```text
-o
```

to save scan results to a file.

General syntax:

```text
-o FILENAME
```

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -o reports/output-lab/results.json
```

By default, FFUF uses JSON output.

The output file contains structured information about the scan and its results.

You can open the generated file using:

- Visual Studio Code.
- A text editor.
- A JSON viewer.
- A Python script.

## 5. Understanding Output Formats

FFUF supports several output formats.

The `-of` option controls the format.

```text
-of FORMAT
```

Available formats:

| Format | Description |
|---|---|
| `json` | Standard JSON output |
| `ejson` | JSON with Base64-encoded input values |
| `html` | Interactive HTML results table |
| `md` | Markdown output |
| `csv` | Comma-separated values |
| `ecsv` | CSV with Base64-encoded input values |
| `all` | Generate all supported formats |

The default format is:

```text
json
```

### 5.1 JSON Output

JSON is useful for programmatic processing.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -of json \
  -o reports/output-lab/results.json
```

JSON is particularly useful when integrating FFUF with:

- Python scripts.
- Data analysis tools.
- Custom reporting systems.
- Automated assessment pipelines.

### 5.2 EJSON Output

EJSON is designed for input values that may contain characters that could cause problems in ordinary output representations.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -of ejson \
  -o reports/output-lab/results.ejson
```

EJSON Base64-encodes input values in the JSON output.

This helps preserve unusual or binary-like input data.

### 5.3 HTML Output

HTML output creates a browser-readable report.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -of html \
  -o reports/output-lab/results.html
```

Open the generated file in a browser.

The HTML report provides an interactive, searchable results table.

This format is useful for visually reviewing scan results.

### 5.4 Markdown Output

Markdown output is useful for documentation.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -of md \
  -o reports/output-lab/results.md
```

The resulting file can be included in:

- GitHub repositories.
- Assessment notes.
- Technical documentation.
- Markdown-based reports.

### 5.5 CSV Output

CSV is useful when working with spreadsheet applications.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -of csv \
  -o reports/output-lab/results.csv
```

CSV files can be opened using:

- Microsoft Excel.
- LibreOffice Calc.
- Python pandas.
- Other spreadsheet applications.

### 5.6 ECSV Output

ECSV provides CSV output with Base64-encoded input values.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -of ecsv \
  -o reports/output-lab/results.ecsv
```

This is useful when payloads contain commas or other characters that could complicate CSV processing.

## 6. Generating All Output Formats

FFUF supports:

```text
-of all
```

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -of all \
  -o reports/output-lab/scan
```

This generates all supported output formats.

The output base name is:

```text
scan
```

FFUF appends the appropriate extensions to the generated files.

Conceptually:

```text
reports/output-lab/
    |
    +-- scan.json
    |
    +-- scan.ejson
    |
    +-- scan.html
    |
    +-- scan.md
    |
    +-- scan.csv
    |
    +-- scan.ecsv
```

The actual filenames should be verified after execution.

## 7. Understanding `-od`

Saving summary results is not always enough.

Sometimes you need to preserve the actual response bodies associated with matched results.

FFUF provides:

```text
-od
```

This option specifies a directory for storing matched responses.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -od reports/output-lab/responses
```

The output directory stores matched response data for later inspection.

This is useful when you need to investigate:

- Response content.
- Unexpected application messages.
- Interesting endpoint responses.
- Differences between matched responses.

Remember that `-od` is different from `-o`.

| Option | Purpose |
|---|---|
| `-o` | Saves structured scan results |
| `-od` | Stores matched response data in a directory |

## 8. Understanding Audit Logs

FFUF provides:

```text
-audit-log
```

This option writes an audit log containing:

- Requests.
- Responses.
- Configuration used during the scan.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -audit-log reports/output-lab/audit.log
```

Audit logs are useful when you need a detailed record of a scan.

They can help answer questions such as:

- Which requests were sent?
- What responses were received?
- Which configuration was used?
- What happened during the scan?

Because audit logs may contain sensitive information, protect them appropriately.

Do not publish logs containing real authentication tokens, cookies, personal information, or confidential response data.

## 9. Understanding Debug Logs

FFUF also provides:

```text
-debug-log
```

This option records internal logging information.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -debug-log reports/output-lab/debug.log
```

Debug logs are particularly useful when troubleshooting.

They can help investigate:

- Connection errors.
- Unexpected execution behavior.
- Internal processing problems.
- Request-related failures.

### 9.1 Audit Log vs Debug Log

| Option | Main Purpose |
|---|---|
| `-audit-log` | Records requests, responses, and configuration |
| `-debug-log` | Records internal FFUF logging |

These options serve different purposes.

Use the audit log when you need a record of the HTTP activity.

Use the debug log when investigating FFUF execution problems.

## 10. Understanding `-or`

FFUF provides:

```text
-or
```

This option prevents creation of an output file when a scan produces no results.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -mc 418 \
  -or \
  -o reports/output-lab/empty-results.json
```

In this example, the matcher selects HTTP 418 responses.

If no results match, FFUF does not create the output file.

This is useful in automation workflows because it avoids creating empty result files.

Without `-or`, FFUF can create an output file even when no results were found.

## 11. JSON Output Structure

JSON output contains structured scan information.

A simplified conceptual structure:

```json
{
  "commandline": "ffuf ...",
  "time": "2026-12-03T10:00:00Z",
  "results": [
    {
      "input": {
        "FUZZ": "admin"
      },
      "position": 1,
      "status": 200,
      "length": 512,
      "words": 42,
      "lines": 18,
      "url": "http://127.0.0.1:8000/admin",
      "host": "127.0.0.1:8000"
    }
  ]
}
```

This is an illustrative structure, not a guaranteed complete representation of every FFUF version.

Actual output may contain additional fields.

Important fields include:

| Field | Meaning |
|---|---|
| `input` | Input values used in the request |
| `position` | Position in the input sequence |
| `status` | HTTP response status |
| `length` | Response size |
| `words` | Number of response words |
| `lines` | Number of response lines |
| `url` | Requested URL |
| `host` | Target host |

The exact schema should be checked against the JSON file generated by your installed FFUF version.

## 12. Processing JSON With Python

Python makes it easy to extract information from JSON output.

Create:

```text
scripts/process_results.py
```

Example:

```python
import json

input_file = "reports/output-lab/results.json"

with open(input_file, "r", encoding="utf-8") as file:
    data = json.load(file)

results = data.get("results", [])

print(f"Total results: {len(results)}")

for result in results:
    print(
        f"Status: {result.get('status')} | "
        f"Length: {result.get('length')} | "
        f"URL: {result.get('url')}"
    )
```

Run:

```bash
python scripts/process_results.py
```

The script:

1. Opens the JSON file.
2. Parses its contents.
3. Retrieves the `results` collection.
4. Iterates through the results.
5. Prints selected fields.

This is a basic example of automating FFUF result analysis.

## 13. Extracting Specific Results

You can filter results using Python.

Example: display only HTTP 200 responses.

```python
import json

with open("reports/output-lab/results.json", "r", encoding="utf-8") as file:
    data = json.load(file)

results = data.get("results", [])

for result in results:
    if result.get("status") == 200:
        print(result.get("url"))
```

You can also extract URLs into a separate file.

```python
import json

with open("reports/output-lab/results.json", "r", encoding="utf-8") as file:
    data = json.load(file)

results = data.get("results", [])

with open("reports/output-lab/urls.txt", "w", encoding="utf-8") as output:
    for result in results:
        output.write(result.get("url", "") + "\n")
```

The generated file can be used for later analysis.

## 14. Processing JSON With Command-Line Tools

You can also use `jq` to process JSON files.

Check whether `jq` is installed:

```bash
jq --version
```

If it is not installed, install it using the package manager for your operating system.

### 14.1 Display All Results

```bash
jq '.results[]' reports/output-lab/results.json
```

### 14.2 Extract URLs

```bash
jq -r '.results[].url' reports/output-lab/results.json
```

### 14.3 Extract Status Codes

```bash
jq -r '.results[].status' reports/output-lab/results.json
```

### 14.4 Extract URLs With HTTP 200

```bash
jq -r '.results[] | select(.status == 200) | .url' reports/output-lab/results.json
```

### 14.5 Extract Multiple Fields

```bash
jq -r '.results[] | [.status, .length, .url] | @tsv' reports/output-lab/results.json
```

These commands demonstrate how structured output can be processed without writing a separate application.

## 15. JSON Lines Output

FFUF also supports:

```text
-json
```

This changes terminal output to JSON Lines format.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -json
```

JSON Lines, often abbreviated as JSONL, stores individual JSON objects as separate lines.

Conceptually:

```json
{"type":"result","status":200,"url":"http://127.0.0.1:8000/admin"}
{"type":"result","status":200,"url":"http://127.0.0.1:8000/dashboard"}
```

The actual records and fields depend on the FFUF version.

JSON Lines is useful when another program needs to consume results while the scan is running.

Do not confuse:

| Option | Purpose |
|---|---|
| `-of json` | Saves results in a JSON output file |
| `-json` | Changes terminal output to JSON Lines |

They are not interchangeable.

## 16. Building a Reproducible Reporting Workflow

A useful assessment workflow should preserve enough information to understand how the scan was performed.

A possible directory structure:

```text
reports/
└── output-lab/
    ├── results.json
    ├── results.html
    ├── results.csv
    ├── audit.log
    ├── debug.log
    ├── responses/
    ├── urls.txt
    └── report.md
```

Each file serves a different purpose.

| File | Purpose |
|---|---|
| `results.json` | Structured results |
| `results.html` | Visual inspection |
| `results.csv` | Spreadsheet analysis |
| `audit.log` | Request and response record |
| `debug.log` | Internal troubleshooting |
| `responses/` | Matched response data |
| `urls.txt` | Extracted URLs |
| `report.md` | Human-readable summary |

A reproducible workflow should record:

- FFUF version.
- Target URL.
- Wordlist.
- Command-line options.
- Scan date and time.
- Matcher configuration.
- Filter configuration.
- Result files.
- Relevant observations.

This makes it easier to repeat and compare scans.

## 17. Practical Lab Exercises

### Exercise 1 — Generate JSON Output

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -of json \
  -o reports/output-lab/results.json
```

Open the generated file and inspect its structure.

### Exercise 2 — Generate HTML Output

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -of html \
  -o reports/output-lab/results.html
```

Open the HTML file in your browser.

### Exercise 3 — Generate CSV Output

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -of csv \
  -o reports/output-lab/results.csv
```

Open the file in a spreadsheet application.

### Exercise 4 — Generate Markdown Output

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -of md \
  -o reports/output-lab/results.md
```

Inspect the generated Markdown table.

### Exercise 5 — Generate All Formats

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -of all \
  -o reports/output-lab/complete
```

Identify every generated file.

### Exercise 6 — Save Matched Responses

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -od reports/output-lab/responses
```

Inspect the generated response files.

### Exercise 7 — Generate an Audit Log

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -audit-log reports/output-lab/audit.log
```

Inspect the recorded request and response information.

### Exercise 8 — Generate a Debug Log

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -debug-log reports/output-lab/debug.log
```

Identify the type of information recorded.

### Exercise 9 — Use the Empty-Output Option

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -mc 418 \
  -or \
  -o reports/output-lab/no-results.json
```

Check whether the output file was created.

### Exercise 10 — Process JSON With Python

Create:

```text
scripts/process_results.py
```

Use the Python example from Section 12.

Print the total number of results and their URLs.

### Exercise 11 — Process JSON With jq

Run:

```bash
jq -r '.results[].url' reports/output-lab/results.json
```

Then extract only HTTP 200 results:

```bash
jq -r '.results[] | select(.status == 200) | .url' reports/output-lab/results.json
```

Compare both outputs.

### Exercise 12 — Generate JSON Lines Output

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -json
```

Observe how the terminal output differs from the default display.

## 18. Lab Report

Create:

```text
reports/output-processing-lab.md
```

Use this template:

```markdown
# Output Processing Lab Report

## 1. Environment
- FFUF version:
- Operating system:
- Target:
- Wordlist:

## 2. Output Formats
- JSON:
- EJSON:
- HTML:
- Markdown:
- CSV:
- ECSV:

## 3. Output Directory
- Output directory:
- Matched responses:
- Observations:

## 4. Audit and Debug Logs
- Audit log:
- Debug log:
- Differences:

## 5. JSON Analysis
- Total results:
- Important fields:
- Result structure:

## 6. Python Processing
- Script:
- Extracted information:
- Processing result:

## 7. jq Processing
- Extracted URLs:
- Filtered status codes:
- Observations:

## 8. JSON Lines
- Command:
- Output behavior:
- Difference from JSON file output:

## 9. Reproducibility
- FFUF version:
- Command:
- Configuration:
- Scan timestamp:
- Output files:

## 10. Conclusion
- Which output format was most useful?
- How can JSON be processed?
- What is the purpose of an audit log?
- What is the difference between -o and -od?
```

## 19. Common Mistakes

### Mistake 1 — Forgetting the Output Format

If you need a particular format, configure `-of` explicitly.

### Mistake 2 — Confusing `-o` and `-od`

`-o` saves structured scan output.

`-od` stores matched response data.

### Mistake 3 — Confusing JSON and JSON Lines

`-of json` creates a JSON result file.

`-json` changes terminal output to JSON Lines.

### Mistake 4 — Assuming Every Response Is Stored

The output directory stores matched response data, not an unrestricted archive of every possible response.

### Mistake 5 — Ignoring Sensitive Information

Logs and response files can contain authentication data and confidential application content.

Protect them appropriately.

### Mistake 6 — Assuming Every JSON Field Is Identical Across Versions

Inspect the actual output generated by your installed version.

### Mistake 7 — Forgetting to Create the Report Directory

Create the destination directory before running commands that write into it.

### Mistake 8 — Treating a Matched Result as a Confirmed Vulnerability

A result is an observation. Further investigation is necessary.

### Mistake 9 — Overwriting Previous Results

Use separate filenames or directories for separate scans.

### Mistake 10 — Reporting Results Without Recording Configuration

Without the command, wordlist, version, and filters, reproducing a scan becomes difficult.

## 20. Knowledge Check

1. What is the purpose of the `-o` option?
2. What does `-of` control?
3. Which output format is the default?
4. What is the difference between JSON and EJSON?
5. What is the purpose of HTML output?
6. Why might CSV be useful?
7. What does `-of all` generate?
8. What does `-od` store?
9. What information does `-audit-log` record?
10. What is the purpose of `-debug-log`?
11. What does `-or` do?
12. How can Python process FFUF JSON output?
13. What is the purpose of `jq`?
14. What is JSON Lines?
15. What is the difference between `-json` and `-of json`?

## 21. Key Takeaways

- FFUF supports multiple output formats.
- `-o` saves scan results to a file.
- `-of` selects the output format.
- Supported formats include JSON, EJSON, HTML, Markdown, CSV, and ECSV.
- `-of all` generates every supported format.
- `-od` stores matched response data.
- `-audit-log` records requests, responses, and configuration.
- `-debug-log` records internal logging information.
- `-or` skips output-file creation when no results are found.
- Python and jq can process JSON results.
- `-json` enables JSON Lines terminal output.
- Reproducible reporting requires recording scan configuration and tool versions.
- Output files must be protected when they contain sensitive information.

## 22. References

- [FFUF Official Documentation — Output](https://github.com/ffuf/ffuf/wiki)
- [FFUF Project Repository](https://github.com/ffuf/ffuf)
- [FFUF Command-Line Options](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [jq Manual](https://jqlang.org/manual/)
- [Python JSON Documentation](https://docs.python.org/3/library/json.html)

## 23. Next Lesson

**60 - Performance Optimization Lab**

In the next lesson, you will learn how to optimize FFUF scan performance.

You will practice:

- Configuring thread counts.
- Controlling request rates.
- Using request delays.
- Configuring timeouts.
- Setting execution time limits.
- Understanding server-side rate limiting.
- Balancing scan speed and reliability.
- Recognizing when a scan is generating excessive traffic.

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>