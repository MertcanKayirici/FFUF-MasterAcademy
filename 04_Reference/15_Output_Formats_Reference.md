# 15 - Output Formats Reference

## 1. Overview

FFUF provides several ways to preserve and process the results of a fuzzing operation.

Its output capabilities include:

- Saving scan results to a file.
- Exporting results in multiple structured formats.
- Producing machine-readable JSON Lines output directly to standard output.
- Saving matched HTTP responses for later inspection.
- Recording complete request and response activity through audit logs.
- Recording internal application activity through debug logs.

These capabilities support different workflows, including manual analysis, reporting, automated processing, troubleshooting, and evidence preservation.

This document covers the output-related command-line options and explains when to use each one.

---

## 2. Output Options Overview

| Option | Description |
|---|---|
| `-o` | Writes scan results to an output file. |
| `-of` | Selects the output file format. |
| `-or` | Skips creating the output file when no results are found. |
| `-od` | Stores matched responses in a directory. |
| `-json` | Prints newline-delimited JSON records to standard output. |
| `-audit-log` | Records requests, responses, and configuration information. |
| `-debug-log` | Writes internal FFUF logging information to a file. |

The options serve different purposes. In particular, a results file, a response archive, an audit log, and a debug log should not be treated as interchangeable.

---

## 3. Saving Results with `-o`

The `-o` option specifies the file where FFUF writes the results of a completed or interrupted scan.

### Syntax

```bash
ffuf -w WORDLIST -u URL -o OUTPUT_FILE
```

### Example

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results.json
```

FFUF saves the scan results to `results.json`.

### Important Notes

- The output filename is specified with `-o`.
- The output format is controlled separately through `-of`.
- JSON is the default output file format.
- Output files are useful for preserving results beyond the terminal session.
- The output file contains structured scan results, not necessarily the complete response body of every match.

### Explicit Format Selection

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results.csv \
  -of csv
```

Using `-of` makes the intended format explicit.

---

## 4. Output Formats with `-of`

The `-of` option selects the format used when writing scan results.

### Syntax

```bash
-of FORMAT
```

FFUF supports the following output formats:

| Format | Description | Typical Use |
|---|---|---|
| `json` | Standard JSON output. | Programmatic processing and structured storage. |
| `ejson` | JSON output with Base64-encoded payload data. | Handling payloads containing unusual input data. |
| `html` | HTML report with an interactive, searchable table. | Browser-based inspection and reporting. |
| `md` | Markdown output. | Documentation and lightweight reports. |
| `csv` | Comma-separated values. | Spreadsheet applications and data analysis. |
| `ecsv` | CSV output with Base64-encoded payload data. | CSV workflows involving unusual payloads. |
| `all` | Generates all supported output formats. | Producing multiple report formats from one run. |

### 4.1 JSON (`json`)

JSON is the default output format.

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results.json \
  -of json
```

JSON is useful when:

- Processing results with Python or another programming language.
- Integrating FFUF into automated workflows.
- Preserving structured result information.
- Passing results to other tools.

Example JSON structure:

```json
{
  "commandline": "ffuf -w wordlists/directories.txt -u http://127.0.0.1:8000/FUZZ",
  "time": "2026-12-03T10:00:00Z",
  "results": [
    {
      "input": {
        "FUZZ": "admin"
      },
      "position": 1,
      "status": 200,
      "length": 128,
      "words": 15,
      "lines": 8,
      "content-type": "text/html",
      "url": "http://127.0.0.1:8000/admin",
      "host": "127.0.0.1:8000"
    }
  ]
}
```

**Note:** This is an illustrative structure, not a guaranteed complete representation of every FFUF result. Actual fields and values depend on the FFUF version, request, and response.

### 4.2 Encoded JSON (`ejson`)

The `ejson` format is designed to preserve input payload data by encoding it with Base64.

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results.ejson \
  -of ejson
```

This can be useful when payloads contain characters or binary-like data that are inconvenient to represent directly.

**Important:** Base64 is an encoding mechanism, not encryption. Anyone with the output file can decode its contents.

### 4.3 HTML (`html`)

The HTML format produces a browser-readable report with an interactive, searchable results table.

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results.html \
  -of html
```

Useful for:

- Reviewing findings visually.
- Searching through large result sets.
- Sharing scan summaries.
- Inspecting results without writing custom parsing scripts.

### 4.4 Markdown (`md`)

Markdown output is useful for documentation and lightweight reporting.

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results.md \
  -of md
```

Typical use cases include:

- Adding scan summaries to project documentation.
- Maintaining security assessment notes.
- Including results in Markdown-based reports.

### 4.5 CSV (`csv`)

CSV output is suitable for spreadsheet applications and data analysis.

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results.csv \
  -of csv
```

Useful for:

- Sorting results.
- Filtering findings.
- Comparing multiple scans.
- Importing results into spreadsheet software.

### 4.6 Encoded CSV (`ecsv`)

The `ecsv` format provides Base64 encoding for payload data in CSV output.

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results.ecsv \
  -of ecsv
```

This is particularly useful when input payloads contain commas or other characters that could complicate CSV processing.

### 4.7 All Formats (`all`)

The `all` option generates every supported output format.

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o scan-results \
  -of all
```

The specified filename acts as a base name. FFUF appends the appropriate format extensions.

Expected output files include:

```text
scan-results.json
scan-results.ejson
scan-results.html
scan-results.md
scan-results.csv
scan-results.ecsv
```

Use this option when multiple representations of the same scan are required.

---

## 5. JSON Lines Output with `-json`

The `-json` option changes terminal output into newline-delimited JSON records.

Unlike `-o`, which writes a result file, `-json` controls the output stream sent to standard output.

### Syntax

```bash
ffuf -json -w WORDLIST -u URL
```

### Example

```bash
ffuf \
  -json \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

### JSON Lines Explained

JSON Lines (JSONL) stores individual JSON objects as separate lines.

Example:

```json
{"type":"status","status":{"url":"http://127.0.0.1:8000/FUZZ"}}
{"type":"result","result":{"input":{"FUZZ":"admin"},"status":200,"length":128}}
{"type":"result","result":{"input":{"FUZZ":"dashboard"},"status":200,"length":156}}
```

The example illustrates the general JSON Lines concept. Exact event types and fields depend on FFUF's implementation.

### Why Use JSON Lines?

JSONL is useful for:

- Real-time result processing.
- Automation pipelines.
- Streaming output to another program.
- Monitoring scan activity.
- Building custom integrations.

### Redirecting JSONL Output

Standard output can be redirected to a file:

```bash
ffuf \
  -json \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  > scan-stream.jsonl
```

This produces a JSON Lines stream rather than the normal human-oriented terminal display.

**Important distinction:**

| Option | Output Destination | Purpose |
|---|---|---|
| `-o` | Output file managed by FFUF. | Save structured scan results. |
| `-json` | Standard output. | Stream JSON Lines records. |

---

## 6. Saving Matched Responses with `-od`

The `-od` option specifies a directory where FFUF stores matched responses.

Unlike a normal output file, this option preserves response data for further inspection.

### Syntax

```bash
-od DIRECTORY
```

### Example

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200 \
  -od matched-responses/
```

FFUF stores matched response data in the specified directory.

### When to Use `-od`

Use this option when you need to:

- Inspect response bodies after a scan.
- Investigate unusual responses.
- Preserve matched response content.
- Perform additional offline analysis.
- Debug unexpected application behavior.

### Results File vs. Response Directory

| Feature | `-o` | `-od` |
|---|---|---|
| Saves scan results | Yes | Not its primary purpose |
| Stores matched response bodies | Not its primary purpose | Yes |
| Uses a single output file | Yes | No |
| Uses a directory | No | Yes |
| Useful for structured reporting | Yes | Supporting evidence |

These options can be used together:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200 \
  -o results.json \
  -of json \
  -od matched-responses/
```

This preserves both structured results and matched response data.

---

## 7. Skipping Empty Output Files with `-or`

The `-or` option prevents FFUF from creating the output file when no results are found.

### Syntax

```bash
-or
```

### Example

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200 \
  -o results.json \
  -or
```

If the scan produces no results, FFUF skips creating the output file.

### Why Use It?

This option is useful for:

- Automated scanning pipelines.
- Scheduled security assessments.
- Large-scale result collection.
- Avoiding unnecessary empty files.
- Simplifying downstream processing.

**Important:** `-or` does not change matching behavior. It only controls whether an output file is created when there are no results.

---

## 8. Audit Logging with `-audit-log`

The `-audit-log` option records a more complete account of a fuzzing run.

According to the FFUF documentation, the audit log contains:

- Requests.
- Responses.
- Configuration information.

### Syntax

```bash
-audit-log FILE
```

### Example

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -audit-log scan-audit.log
```

### When to Use Audit Logs

Audit logs are useful when:

- You need a detailed record of a scan.
- You are investigating unexpected results.
- You need to review request and response activity.
- You want to preserve configuration information associated with a run.
- You are documenting an authorized security assessment.

### Audit Log vs. Results File

| Feature | Results File (`-o`) | Audit Log (`-audit-log`) |
|---|---|---|
| Main purpose | Preserve scan results | Preserve detailed run activity |
| Request information | Result-dependent | Records requests |
| Response information | Result-dependent | Records responses |
| Configuration information | Included in structured output where applicable | Included in audit record |
| Primary use | Reporting and processing | Investigation and traceability |

Audit logs may contain sensitive information. Treat them as security-sensitive assessment artifacts.

---

## 9. Debug Logging with `-debug-log`

The `-debug-log` option writes FFUF's internal logging information to a specified file.

### Syntax

```bash
-debug-log FILE
```

### Example

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -debug-log ffuf-debug.log
```

### When to Use Debug Logs

Debug logging is useful when:

- FFUF behaves unexpectedly.
- You need additional diagnostic information.
- You are investigating connection-related problems.
- You are troubleshooting execution behavior.
- You need more information than normal terminal output provides.

### Debug Log vs. Audit Log

| Feature | Audit Log | Debug Log |
|---|---|---|
| Primary purpose | Record scan activity | Diagnose internal behavior |
| Requests and responses | Yes | Not its documented primary purpose |
| Configuration | Yes | Internal diagnostic context |
| Internal logging | Not its primary purpose | Yes |
| Typical use | Investigation and traceability | Troubleshooting |

Choose the logging option according to the information you need to preserve.

---

## 10. Saving Results from Interactive Mode

FFUF provides an interactive console that allows users to inspect and manage a running job.

One of its commands is:

```text
savejson [filename]
```

This command saves the current matches to a JSON file.

### Example Workflow

1. Start a fuzzing operation.
2. Enter interactive mode while the job is running.
3. Review the current results.
4. Execute `savejson` with the desired filename.

Example:

```text
savejson current-results.json
```

This is useful when you want to preserve matches collected during an active session without relying only on the original output configuration.

---

## 11. FFUFHASH Mapping

FFUF supports a feature called FFUFHASH mapping.

It allows an external callback or reference to be mapped back to the specific request that generated it.

This can be useful in workflows where an external service receives a callback and you need to identify which fuzzing request triggered it.

The FFUF documentation describes this as a feature for mapping a callback back to the exact request that sent it.

### Related Option

```bash
-search
```

The search option is associated with FFUFHASH mapping and can be used to search for the corresponding request information.

### Important Notes

- FFUFHASH is useful for correlating external events with fuzzing requests.
- It is not a replacement for ordinary output files or audit logs.
- Its usefulness depends on the specific callback workflow.
- Consult the official documentation for the exact mapping procedure before integrating it into an automated assessment.

---

## 12. Combining Output Options

Multiple output options can be used together to preserve different kinds of information.

### Example 1: JSON Results and HTML Report

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results.json \
  -of json
```

To generate an HTML report instead:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results.html \
  -of html
```

### Example 2: Multiple Formats

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o scan \
  -of all
```

### Example 3: Results and Matched Responses

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200 \
  -o results.json \
  -of json \
  -od matched-responses/
```

### Example 4: Detailed Logging

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results.json \
  -of json \
  -audit-log audit.log \
  -debug-log debug.log
```

This configuration preserves structured results, an audit record, and internal diagnostic information.

---

## 13. Output Security and Data Handling

Output files can contain sensitive information.

Depending on the selected options and target application, saved data may include:

- Discovered URLs and paths.
- Input payloads.
- Request information.
- Response bodies.
- Authentication-related information.
- Session cookies or tokens present in captured traffic.
- Internal application details.
- Configuration information.

### Recommended Practices

1. Store output files in a controlled directory.
2. Avoid committing sensitive scan results to public repositories.
3. Review logs before sharing them.
4. Protect audit logs and response archives.
5. Remove unnecessary sensitive data before publishing reports.
6. Use appropriate filesystem permissions.
7. Do not assume Base64-encoded data is protected.
8. Preserve only the information required for the assessment.

### Example Directory Structure

```text
ffuf-assessment/
├── results/
│   ├── results.json
│   ├── results.html
│   └── results.csv
├── matched-responses/
├── logs/
│   ├── audit.log
│   └── debug.log
└── README.md
```

This is an example organizational structure, not a directory layout automatically created by FFUF.

---

## 14. Choosing the Right Output Method

| Requirement | Recommended Option |
|---|---|
| Save structured scan results | `-o` with `-of json` |
| Generate a browser-readable report | `-of html` |
| Create a spreadsheet-compatible report | `-of csv` |
| Preserve unusual payload data | `-of ejson` or `-of ecsv` |
| Generate every supported report format | `-of all` |
| Stream machine-readable output | `-json` |
| Save matched response bodies | `-od` |
| Avoid empty result files | `-or` |
| Preserve detailed request/response activity | `-audit-log` |
| Investigate internal execution problems | `-debug-log` |
| Save current matches during an interactive session | `savejson` |

---

## 15. Common Mistakes

### Mistake 1: Confusing `-o` with `-json`

These options serve different purposes.

- `-o` writes results to a file.
- `-json` changes standard output to JSON Lines.

### Mistake 2: Assuming `-od` Creates a Normal Report

`-od` stores matched response data in a directory. It is not a replacement for `-o`.

### Mistake 3: Assuming `-or` Changes Matchers

`-or` only controls empty output-file creation. It does not change which responses FFUF considers matches.

### Mistake 4: Using CSV for Every Payload

CSV can become inconvenient when payloads contain commas or other special characters. Consider `ecsv` when encoded payload preservation is needed.

### Mistake 5: Treating Base64 as Encryption

`ejson` and `ecsv` encode payload data. They do not provide confidentiality.

### Mistake 6: Ignoring Audit Log Sensitivity

Audit logs may contain detailed request and response information. They should be handled carefully, especially when authentication or session data is involved.

### Mistake 7: Relying Only on Terminal Output

Terminal output is useful for immediate inspection, but it is not a substitute for preserving results when repeatable analysis or reporting is required.

---

## 16. Practical Examples

All examples in this section use the local training environment.

### Example A: Save JSON Results

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o output.json \
  -of json
```

### Example B: Generate an HTML Report

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o output.html \
  -of html
```

### Example C: Save Matched Responses

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200 \
  -od output-responses/
```

### Example D: Use JSON Lines

```bash
ffuf \
  -json \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  > output.jsonl
```

### Example E: Preserve Audit and Debug Logs

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results.json \
  -of json \
  -audit-log audit.log \
  -debug-log debug.log
```

### Example F: Generate All Formats Without Empty Files

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o scan \
  -of all \
  -or
```

---

## 17. Related References

| Reference | Relationship |
|---|---|
| `01_FFUF_Commands.md` | General FFUF command usage. |
| `02_FFUF_CLI_Flags.md` | Complete command-line flag reference. |
| `06_Matchers_Reference.md` | Understanding which responses become matches. |
| `07_Filters_Reference.md` | Understanding which responses are excluded. |
| `16_Configuration_Reference.md` | Configuration files and settings. |
| `17_Performance_Options_Reference.md` | Runtime behavior and performance controls. |
| `18_Scraper_Reference.md` | Extracting useful information from responses. |

---

## 18. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Changelog](https://github.com/ffuf/ffuf/blob/master/CHANGELOG.md)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Output Formats Reference<br>
  Learn. Practice. Understand.
</p>