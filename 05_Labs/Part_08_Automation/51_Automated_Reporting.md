# Lab 51 — Automated Reporting

## 1. Introduction

Automated fuzzing produces data.

However, raw scan output is not the same as a useful assessment report.

A professional workflow must transform execution data into information that can be reviewed, understood, verified, and communicated.

This laboratory focuses on building an automated reporting pipeline around FFUF.

The pipeline will combine:

- Original FFUF JSON output.
- Normalized results from Lab 50.
- Execution metadata.
- Processing summaries.
- Operational logs.
- Evidence file paths.
- SHA-256 hashes.
- Scan completion status.

The final output will be a structured Markdown report.

The report should communicate what was executed, what was observed, what could not be verified, and where supporting evidence is stored.

A report must never present an automated observation as a confirmed vulnerability without appropriate manual verification.

For example:

- HTTP `200` does not automatically mean that a resource is sensitive.
- HTTP `403` does not prove that a resource is accessible.
- An unusual response length does not establish a vulnerability.
- A redirect does not automatically indicate an authentication bypass.

The purpose of automation is to improve consistency and reduce repetitive work, not to replace technical judgment.

## 2. Learning Objectives

After completing this laboratory, you should be able to:

- Design an automated reporting pipeline.
- Combine FFUF JSON with processing metadata.
- Read execution logs.
- Calculate summary metrics.
- Generate Markdown reports using Python.
- Create HTTP status distributions.
- List candidate observations.
- Reference supporting evidence.
- Record scan limitations.
- Identify incomplete executions.
- Sanitize report content.
- Preserve provenance and integrity information.
- Calculate and verify SHA-256 hashes.
- Generate reports for multiple scan executions.
- Require human review before distribution.

## 3. Prerequisites

Complete the following laboratories:

- Lab 43 — FFUF Logging and Auditing.
- Lab 47 — Bash Automation.
- Lab 48 — Python Automation.
- Lab 49 — Bulk Fuzzing Workflows.
- Lab 50 — JSON Output Processing.

You should understand:

- Python file handling.
- JSON processing.
- CSV output.
- Python dictionaries and lists.
- Exception handling.
- Logging.
- SHA-256 hashing.
- Markdown formatting.
- Execution metadata.
- Evidence preservation.

## 4. Reporting Pipeline Architecture

A reporting pipeline receives information from several sources.

Each source has a different responsibility.

| Input | Purpose |
|---|---|
| Original FFUF JSON | Preserves the original execution results |
| Normalized JSON | Provides consistent records for analysis |
| Processing summary | Describes the JSON processing operation |
| Execution metadata | Identifies the scan configuration |
| Processing logs | Records processing activity and errors |
| Evidence files | Provides supporting artifacts |
| SHA-256 hashes | Supports integrity verification |

The architecture:

```text
                 FFUF Execution
                       |
                       v
                Original JSON
                       |
          +------------+------------+
          |                         |
          v                         v
     SHA-256 Hash              Lab 43 Logs
          |
          v
     Lab 50 Processor
          |
          +----------------------+
          |                      |
          v                      v
    Normalized JSON       Processing Summary
          |                      |
          +-----------+----------+
                      |
                      v
                Report Builder
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Metrics     Evidence    Limitations
          |           |           |
          +-----------+-----------+
                      |
                      v
               Markdown Report
                      |
                      v
                Human Review
                      |
                      v
             Approved Distribution
```

The report builder should not modify the original scan evidence.

It should only read source files and generate separate reporting artifacts.

## 5. Report Workspace

Create a dedicated workspace:

```bash
mkdir -p ~/ffuf-academy/automation/lab51
cd ~/ffuf-academy/automation/lab51
```

Create the following structure:

```text
lab51/
├── input/
│   ├── results.json
│   ├── normalized.json
│   ├── processing_summary.json
│   ├── metadata.json
│   └── processing.log
├── scripts/
│   └── generate_report.py
├── reports/
│   └── assessment_report.md
├── evidence/
│   └── README.md
└── logs/
    └── report_generation.log
```

Create the directories:

```bash
mkdir -p input scripts reports evidence logs
```

Copy the relevant artifacts from Lab 50 into the corresponding input directory.

For example:

```bash
cp ../lab50/input/results.json input/
cp ../lab50/output/normalized.json input/
cp ../lab50/reports/processing_summary.json input/
cp ../lab50/logs/processing.log input/
```

Adjust paths according to your actual workspace.

Do not create fake scan evidence to make the reporting pipeline appear complete.

If a source file does not exist, record that it is unavailable.

## 6. Execution Metadata

A report needs context.

A JSON file containing only HTTP results does not necessarily explain the complete assessment configuration.

Create:

```text
input/metadata.json
```

Example structure:

```json
{
    "assessment_id": "local-training-001",
    "assessment_name": "Local Web Enumeration",
    "target": "http://127.0.0.1:8000",
    "scope": [
        "http://127.0.0.1:8000"
    ],
    "authorization_reference": "academy-local-lab",
    "tool": "ffuf",
    "execution_mode": "manual",
    "operator": "academy-trainee",
    "wordlist": "directories.txt",
    "started_at": null,
    "finished_at": null,
    "configured_rate": 5,
    "configured_threads": 5,
    "execution_status": "completed",
    "notes": [
        "Authorized local training environment."
    ]
}
```

This is an example metadata template.

The timestamps and execution status must be updated using actual execution information.

Do not assume that a command completed successfully merely because the output file exists.

### 6.1 Important Metadata Fields

| Field | Description |
|---|---|
| `assessment_id` | Unique assessment identifier |
| `assessment_name` | Human-readable assessment name |
| `target` | Primary target |
| `scope` | Authorized target scope |
| `authorization_reference` | Reference to the authorization basis |
| `tool` | Tool used |
| `execution_mode` | How execution was initiated |
| `operator` | Operator identifier or role |
| `wordlist` | Wordlist used |
| `started_at` | Actual start time |
| `finished_at` | Actual finish time |
| `configured_rate` | Configured request rate |
| `configured_threads` | Configured concurrency |
| `execution_status` | Recorded execution state |
| `notes` | Additional operational context |

### 6.2 Metadata Is Not Proof of Authorization

Metadata can record an authorization reference.

It does not independently prove that authorization exists.

The actual authorization and scope must be established before testing.

Do not use metadata to justify scanning an unauthorized target.

## 7. Report Structure

A useful report should have a consistent organization.

The following structure will be used:

```markdown
# FFUF Assessment Report

## 1. Executive Summary

## 2. Assessment Information

## 3. Scope and Authorization

## 4. Execution Configuration

## 5. Execution Status

## 6. Summary Metrics

## 7. HTTP Status Distribution

## 8. Candidate Observations

## 9. Evidence References

## 10. Processing and Integrity

## 11. Limitations

## 12. Errors and Incomplete Operations

## 13. Recommendations

## 14. Review and Approval
```

The structure can be extended for larger assessments.

For this laboratory, the report will remain focused on automated web enumeration.

## 8. Executive Summary

The executive summary should communicate the most important information without requiring the reader to inspect every raw record.

It should answer:

- What was assessed?
- Which target was included?
- Was execution completed?
- How many result records were processed?
- Were processing errors encountered?
- Were candidate observations identified?
- What are the main limitations?

Avoid unsupported statements.

Unsafe example:

```text
The scan discovered three vulnerable endpoints.
```

This statement is not justified by an ordinary FFUF result count.

Safer example:

```text
The execution produced three candidate response records
that require manual verification.
```

The report should distinguish between automated observations and verified findings.

## 9. Summary Metrics

Summary metrics provide a high-level view of the execution.

Useful metrics include:

| Metric | Description |
|---|---|
| Raw result count | Number of entries in original FFUF JSON |
| Normalized count | Number of successfully normalized records |
| Rejected count | Number of malformed records rejected |
| Filtered count | Number of records matching configured filters |
| Unique URL count | Number of distinct non-empty URLs |
| Status distribution | Count of records per HTTP status |
| Processing errors | Number of reported processing errors |

### 9.1 Calculate the Record Count

```python
record_count = len(normalized_results)
```

### 9.2 Calculate Unique URLs

```python
unique_urls = {
    record.get("url")
    for record in normalized_results
    if record.get("url")
}

unique_url_count = len(unique_urls)
```

### 9.3 Calculate Status Distribution

```python
from collections import Counter

status_counts = Counter(
    str(record.get("status"))
    if record.get("status") is not None
    else "unknown"
    for record in normalized_results
)
```

### 9.4 Calculate Missing Information

You can also measure incomplete records.

```python
missing_url_count = sum(
    1
    for record in normalized_results
    if not record.get("url")
)

missing_status_count = sum(
    1
    for record in normalized_results
    if record.get("status") is None
)
```

These metrics help describe data quality.

Do not hide incomplete records from the report.

## 10. HTTP Status Distribution

HTTP status distribution helps summarize the observed responses.

Example table:

| Status | Count |
|---|---:|
| 200 | 5 |
| 301 | 2 |
| 403 | 1 |
| Unknown | 0 |

The values above are illustrative only.

Your report must calculate the actual distribution from the input dataset.

### 10.1 Markdown Table Generation

```python
def build_status_table(status_counts):

    lines = [
        "| HTTP Status | Count |",
        "|---|---:|"
    ]

    for status, count in sorted(
        status_counts.items()
    ):

        lines.append(
            f"| {status} | {count} |"
        )

    return "\n".join(lines)
```

### 10.2 Interpretation

A status code is an observation about the HTTP response.

It must be interpreted in context.

For example:

- `200` indicates a successful HTTP response, not necessarily meaningful resource access.
- `301` and `302` indicate redirection behavior.
- `401` indicates an authentication challenge.
- `403` indicates that the server refused the request.
- `404` indicates that the requested resource was not found according to the server response.
- `429` indicates rate limiting or request throttling.
- `500` indicates a server-side error response.

The application may implement unusual behavior.

A catch-all route can return the same status code for valid and invalid paths.

Manual verification is therefore required.

## 11. Candidate Observations

A report may include candidate records that deserve additional investigation.

Examples:

- A response with an unexpected status code.
- A redirect that requires manual inspection.
- A resource returning a different response length from the baseline.
- An endpoint with an unusual content type.
- A response that may indicate authentication behavior.

These should be called candidate observations.

They are not confirmed vulnerabilities.

### 11.1 Candidate Selection

Example:

```python
def select_candidates(records):

    candidates = []

    for record in records:

        status = record.get("status")

        if status in {
            200,
            301,
            302,
            401,
            403
        }:

            candidates.append(record)

    return candidates
```

This is a simple reporting rule.

It does not determine whether a resource is vulnerable.

### 11.2 Candidate Record Format

A report entry can contain:

- Input value.
- URL.
- HTTP status.
- Response length.
- Content type.
- Redirect destination.
- Manual verification status.

Example:

```markdown
### Candidate 1

- Input: `admin`
- URL: `http://127.0.0.1:8000/admin`
- HTTP Status: `200`
- Verification: Pending
- Classification: Unverified observation
```

This is an illustrative report entry, not a claim about the actual training server.

### 11.3 Manual Verification Status

Use explicit states:

| State | Meaning |
|---|---|
| Pending | Not yet manually reviewed |
| Verified | Observation manually confirmed |
| Rejected | Observation determined to be irrelevant or false positive |
| Inconclusive | Available evidence is insufficient |
| Not Tested | No manual verification was performed |

Do not automatically assign `Verified` based on an HTTP response.

## 12. Evidence References

A report should make it possible to locate supporting evidence.

Examples:

```text
evidence/
├── README.md
├── original-results.json
├── normalized-results.json
├── processing-summary.json
└── processing.log
```

If the evidence files are stored elsewhere, record their actual paths.

### 12.1 Evidence Reference Table

```markdown
| Evidence | Description |
|---|---|
| original-results.json | Original FFUF JSON output |
| normalized-results.json | Normalized result records |
| processing-summary.json | Processing metrics and errors |
| processing.log | JSON processing activity |
```

### 12.2 Evidence Path Validation

A reporting program should verify whether a referenced file exists.

Example:

```python
from pathlib import Path

def evidence_status(path):

    evidence_path = Path(path)

    if evidence_path.is_file():
        return "Available"

    return "Missing"
```

Do not claim that an evidence artifact exists merely because it appears in metadata.

### 12.3 Avoid Exposing Sensitive Data

Before distributing a report, inspect:

- Authentication tokens.
- Session cookies.
- Personal information.
- Internal hostnames.
- Private addresses.
- Sensitive request parameters.
- Credentials accidentally included in logs.

Only include the information necessary for the report's intended audience.

## 13. Processing and Integrity Information

A trustworthy report should document how its data was generated.

Include:

- Original JSON SHA-256.
- Normalized JSON SHA-256.
- Processing summary hash.
- Parser version.
- Python version.
- Processing timestamp.
- Original evidence path.
- Processing status.

### 13.1 Hash Calculation

Use the function from Lab 50:

```python
import hashlib

def sha256_file(path):

    digest = hashlib.sha256()

    with open(path, "rb") as file:

        for chunk in iter(
            lambda: file.read(8192),
            b""
        ):

            digest.update(chunk)

    return digest.hexdigest()
```

### 13.2 Record Provenance

A report can include:

```markdown
## Processing and Integrity

- Parser Version: 1.0.0
- Processing Timestamp: [actual timestamp]
- Original JSON SHA-256: `[actual hash]`
- Normalized JSON SHA-256: `[actual hash]`
- Original Evidence: `input/results.json`
```

Do not insert placeholder values into a report presented as complete.

If a value cannot be obtained, label it unavailable.

### 13.3 Integrity Limitations

A SHA-256 hash can demonstrate that two observed file contents match.

It does not prove:

- That a scan was authorized.
- That the target was correctly identified.
- That the scan was performed at a particular time.
- That the original output is truthful.
- That the findings are correct.

Integrity, provenance, authorization, and technical validity are separate concerns.

## 14. Scan Completion and Incomplete Executions

A report must accurately describe execution status.

Possible states include:

| State | Meaning |
|---|---|
| Completed | Execution finished according to available execution records |
| Partial | Execution produced incomplete results |
| Failed | Execution failed |
| Interrupted | Execution was stopped before normal completion |
| Unknown | Available metadata cannot establish the state |

Do not infer `Completed` from the existence of a JSON file.

An interrupted execution may still produce useful partial output.

However, the report must identify it as incomplete.

### 14.1 Execution Metadata

The reporting pipeline should use recorded execution status from the metadata file or a trusted orchestration record.

It should not automatically change the status to completed after processing.

### 14.2 Missing Timestamps

If start or finish timestamps are missing:

```text
Start Time: Unavailable
Finish Time: Unavailable
```

Do not invent timestamps.

A processing timestamp is not the same as a scan completion timestamp.

## 15. Limitations Section

Every report should document important limitations.

Examples:

- Only the authorized local training target was assessed.
- The scan used a limited wordlist.
- The application may use catch-all routing.
- Response matching may produce false positives.
- No comprehensive authentication testing was performed.
- No full application security assessment was conducted.
- Some endpoints require manual verification.
- The local training server does not reproduce every production behavior.
- FFUF JSON does not necessarily contain complete raw HTTP response bodies.
- Missing or rejected JSON records may affect the completeness of the report.

The limitations section prevents readers from interpreting a narrow fuzzing exercise as a comprehensive security assessment.

## 16. Recommendations

Recommendations should be based on observations and assessment limitations.

Examples:

- Manually verify candidate endpoints.
- Compare unusual responses against known negative responses.
- Review redirects and authentication behavior.
- Confirm whether discovered resources are intended to be accessible.
- Investigate server errors.
- Review incomplete execution records.
- Expand testing only when the authorized scope and assessment objectives permit it.
- Preserve original evidence and processing metadata.

Avoid recommendations that assume a vulnerability exists when it has not been verified.

## 17. Human Review and Approval

Automated reports should not be distributed without review.

A human reviewer should verify:

1. The correct target was assessed.
2. The scope was authorized.
3. The execution status is accurate.
4. The input JSON corresponds to the reported assessment.
5. The record counts are consistent.
6. Candidate observations are correctly labeled.
7. Evidence references point to existing files.
8. Hashes correspond to the correct artifacts.
9. Sensitive information is removed or appropriately protected.
10. Limitations are clearly documented.
11. No unverified observation is presented as a confirmed vulnerability.

Use an explicit approval state:

```text
Review Status: Pending
Approved By: Not Assigned
Approval Timestamp: Unavailable
```

The report generator must not automatically mark its own output as approved.

## 18. Building the Automated Report Generator

Create:

```text
scripts/generate_report.py
```

The program will:

1. Load metadata.
2. Load normalized FFUF results.
3. Load the processing summary.
4. Read the processing log when available.
5. Calculate report metrics.
6. Generate status distribution.
7. Identify candidate observations.
8. Check evidence availability.
9. Calculate file hashes.
10. Generate Markdown.
11. Save the report.
12. Record report-generation activity.

### 18.1 Complete Implementation

```python
#!/usr/bin/env python3

"""
FFUF Master Academy
Lab 51 - Automated Reporting

Generates a Markdown report from FFUF
execution and processing artifacts.

The program reads source evidence and
creates a separate report artifact.
"""

from __future__ import annotations

import argparse
import hashlib
import json
import logging
import platform

from collections import Counter
from datetime import datetime, timezone
from pathlib import Path
from typing import Any


BASE_DIR = Path(__file__).resolve().parent.parent

INPUT_DIR = BASE_DIR / "input"

REPORT_DIR = BASE_DIR / "reports"

LOG_DIR = BASE_DIR / "logs"

PARSER_VERSION = "1.0.0"


# --------------------------------------------------
# Logging
# --------------------------------------------------

def configure_logging():

    LOG_DIR.mkdir(
        parents=True,
        exist_ok=True
    )

    logging.basicConfig(
        level=logging.INFO,
        format=(
            "%(asctime)s "
            "%(levelname)s "
            "%(message)s"
        ),
        handlers=[
            logging.FileHandler(
                LOG_DIR / "report_generation.log",
                encoding="utf-8"
            ),
            logging.StreamHandler()
        ],
        force=True
    )


# --------------------------------------------------
# Time and hashing
# --------------------------------------------------

def utc_now():

    return datetime.now(
        timezone.utc
    ).isoformat()


def sha256_file(path: Path):

    digest = hashlib.sha256()

    with path.open("rb") as file:

        for chunk in iter(
            lambda: file.read(8192),
            b""
        ):

            digest.update(chunk)

    return digest.hexdigest()


# --------------------------------------------------
# JSON loading
# --------------------------------------------------

def load_json(path: Path):

    if not path.is_file():

        raise FileNotFoundError(
            f"Required file not found: {path}"
        )

    if path.stat().st_size == 0:

        raise ValueError(
            f"File is empty: {path}"
        )

    with path.open(
        "r",
        encoding="utf-8"
    ) as file:

        return json.load(file)


def load_optional_json(path: Path):

    if not path.is_file():
        return None

    return load_json(path)


# --------------------------------------------------
# Markdown sanitization
# --------------------------------------------------

def clean_inline(value: Any) -> str:

    if value is None:
        return "Unavailable"

    text = str(value)

    text = (
        text.replace("\r", " ")
        .replace("\n", " ")
        .replace("`", "'")
    )

    return text


def markdown_cell(value: Any) -> str:

    text = clean_inline(value)

    return text.replace("|", "\\|")


# --------------------------------------------------
# Status distribution
# --------------------------------------------------

def calculate_status_counts(records):

    return Counter(
        str(record.get("status"))
        if record.get("status") is not None
        else "Unknown"
        for record in records
    )


def build_status_table(status_counts):

    lines = [
        "| HTTP Status | Count |",
        "|---|---:|"
    ]

    for status, count in sorted(
        status_counts.items()
    ):

        lines.append(
            f"| {markdown_cell(status)} | {count} |"
        )

    if not status_counts:

        lines.append(
            "| No records | 0 |"
        )

    return "\n".join(lines)


# --------------------------------------------------
# Metrics
# --------------------------------------------------

def calculate_metrics(
    records,
    processing_summary
):

    unique_urls = {
        record.get("url")
        for record in records
        if record.get("url")
    }

    return {
        "normalized_count": len(records),
        "unique_url_count": len(unique_urls),
        "missing_url_count": sum(
            1
            for record in records
            if not record.get("url")
        ),
        "missing_status_count": sum(
            1
            for record in records
            if record.get("status") is None
        ),
        "raw_count": processing_summary.get(
            "raw_record_count"
        ),
        "rejected_count": processing_summary.get(
            "rejected_record_count"
        ),
        "filtered_count": processing_summary.get(
            "filtered_record_count"
        )
    }


# --------------------------------------------------
# Candidate selection
# --------------------------------------------------

def select_candidates(records):

    selected_statuses = {
        200,
        301,
        302,
        307,
        401,
        403,
        429,
        500
    }

    candidates = []

    for record in records:

        if record.get("status") in selected_statuses:

            candidates.append(record)

    return candidates


def build_candidate_section(candidates):

    if not candidates:

        return (
            "No candidate records were selected "
            "by the configured reporting criteria."
        )

    lines = []

    for index, record in enumerate(
        candidates,
        start=1
    ):

        lines.extend([
            f"### Candidate {index}",
            "",
            f"- Input: `{clean_inline(record.get('input_value'))}`",
            f"- URL: `{clean_inline(record.get('url'))}`",
            f"- HTTP Status: `{clean_inline(record.get('status'))}`",
            f"- Response Length: `{clean_inline(record.get('length'))}`",
            f"- Content Type: `{clean_inline(record.get('content_type'))}`",
            f"- Redirect: `{clean_inline(record.get('redirect_location'))}`",
            "- Verification: Pending",
            "- Classification: Unverified observation",
            ""
        ])

    lines.append(
        "All listed candidates require manual verification."
    )

    return "\n".join(lines)


# --------------------------------------------------
# Evidence references
# --------------------------------------------------

def evidence_status(path: Path):

    if path.is_file():
        return "Available"

    return "Missing"


def build_evidence_table(paths):

    lines = [
        "| Artifact | Status | SHA-256 |",
        "|---|---|---|"
    ]

    for path in paths:

        if path.is_file():

            status = "Available"

            digest = sha256_file(path)

        else:

            status = "Missing"

            digest = "Unavailable"

        lines.append(
            "| "
            + markdown_cell(path.name)
            + " | "
            + status
            + " | `"
            + digest
            + "` |"
        )

    return "\n".join(lines)


# --------------------------------------------------
# Log summary
# --------------------------------------------------

def read_log_summary(path: Path):

    if not path.is_file():

        return "Processing log unavailable."

    lines = path.read_text(
        encoding="utf-8",
        errors="replace"
    ).splitlines()

    if not lines:

        return "Processing log is empty."

    return (
        f"Processing log available: "
        f"{len(lines)} lines."
    )


# --------------------------------------------------
# Limitations
# --------------------------------------------------

def build_limitations(metadata):

    limitations = [
        "Automated response observations are not confirmed vulnerabilities.",
        "HTTP status codes require contextual interpretation.",
        "The FFUF JSON file does not necessarily contain complete raw HTTP response bodies.",
        "Manual verification is required before classifying security findings.",
        "The assessment is limited to the recorded target scope.",
        "Wordlist coverage may not include every application resource."
    ]

    notes = metadata.get("notes", [])

    if isinstance(notes, list):

        for note in notes:

            limitations.append(
                "Assessment note: "
                + clean_inline(note)
            )

    return "\n".join(
        f"- {item}"
        for item in limitations
    )


# --------------------------------------------------
# Report generation
# --------------------------------------------------

def generate_markdown(
    metadata,
    records,
    processing_summary,
    evidence_paths,
    log_path
):

    metrics = calculate_metrics(
        records,
        processing_summary
    )

    status_counts = calculate_status_counts(
        records
    )

    candidates = select_candidates(
        records
    )

    evidence_table = build_evidence_table(
        evidence_paths
    )

    execution_status = metadata.get(
        "execution_status",
        "unknown"
    )

    processing_errors = processing_summary.get(
        "errors",
        []
    )

    if not isinstance(processing_errors, list):
        processing_errors = []

    report = f"""# FFUF Assessment Report

## 1. Executive Summary

This report summarizes an automated FFUF assessment.

- Assessment: {clean_inline(metadata.get("assessment_name"))}
- Assessment ID: {clean_inline(metadata.get("assessment_id"))}
- Target: `{clean_inline(metadata.get("target"))}`
- Execution Status: **{clean_inline(execution_status)}**
- Normalized Records: {metrics["normalized_count"]}
- Candidate Observations: {len(candidates)}
- Rejected Records: {clean_inline(metrics["rejected_count"])}

Candidate observations are unverified until manually reviewed.

## 2. Assessment Information

| Field | Value |
|---|---|
| Assessment ID | {markdown_cell(metadata.get("assessment_id"))} |
| Assessment Name | {markdown_cell(metadata.get("assessment_name"))} |
| Target | `{markdown_cell(metadata.get("target"))}` |
| Operator | {markdown_cell(metadata.get("operator"))} |
| Tool | {markdown_cell(metadata.get("tool"))} |
| Wordlist | {markdown_cell(metadata.get("wordlist"))} |

## 3. Scope and Authorization

Recorded authorization reference:

`{clean_inline(metadata.get("authorization_reference"))}`

Recorded scope:

{chr(10).join("- `" + clean_inline(item) + "`" for item in metadata.get("scope", []) if isinstance(item, str))}

Metadata records the authorization reference but does not independently establish authorization.

## 4. Execution Configuration

| Configuration | Value |
|---|---|
| Execution Mode | {markdown_cell(metadata.get("execution_mode"))} |
| Configured Rate | {markdown_cell(metadata.get("configured_rate"))} |
| Configured Threads | {markdown_cell(metadata.get("configured_threads"))} |
| Wordlist | {markdown_cell(metadata.get("wordlist"))} |
| Started At | {markdown_cell(metadata.get("started_at"))} |
| Finished At | {markdown_cell(metadata.get("finished_at"))} |

## 5. Execution Status

**Recorded Status:** {clean_inline(execution_status)}

The reporting pipeline uses the execution status supplied by metadata. It does not infer successful completion from the existence of an output file.

## 6. Summary Metrics

| Metric | Value |
|---|---:|
| Raw Records | {clean_inline(metrics["raw_count"])} |
| Normalized Records | {metrics["normalized_count"]} |
| Rejected Records | {clean_inline(metrics["rejected_count"])} |
| Filtered Records | {clean_inline(metrics["filtered_count"])} |
| Unique URLs | {metrics["unique_url_count"]} |
| Records Missing URL | {metrics["missing_url_count"]} |
| Records Missing Status | {metrics["missing_status_count"]} |

## 7. HTTP Status Distribution

{build_status_table(status_counts)}

Status codes describe observed HTTP responses. They do not independently establish resource sensitivity or vulnerabilities.

## 8. Candidate Observations

{build_candidate_section(candidates)}

## 9. Evidence References

{evidence_table}

## 10. Processing and Integrity

- Processing Timestamp: {utc_now()}
- Parser Version: {PARSER_VERSION}
- Python Version: {platform.python_version()}
- Original JSON SHA-256: `{clean_inline(processing_summary.get("input_sha256"))}`
- Processing Log: {read_log_summary(log_path)}

## 11. Limitations

{build_limitations(metadata)}

## 12. Errors and Incomplete Operations

Processing errors recorded: {len(processing_errors)}

"""

    if processing_errors:

        report += "| Record Index | Error |\\n|---:|---|\\n"

        for error in processing_errors:

            report += (
                f"| {markdown_cell(error.get('index'))} "
                f"| {markdown_cell(error.get('error'))} |\\n"
            )

    else:

        report += "No individual record errors were recorded in the processing summary.\\n"

    report += f"""

## 13. Recommendations

- Manually verify candidate observations.
- Compare unusual responses against known negative responses.
- Review redirects and authentication behavior.
- Investigate unexpected server errors.
- Review incomplete or rejected records.
- Preserve original evidence and processing metadata.
- Expand assessment coverage only within the authorized scope.

## 14. Review and Approval

- Review Status: Pending
- Approved By: Not Assigned
- Approval Timestamp: Unavailable

This report is automatically generated and requires human review before distribution.

---

**FFUF Master Academy — Lab 51: Automated Reporting**
"""

    return report


# --------------------------------------------------
# Main
# --------------------------------------------------

def main():

    configure_logging()

    parser = argparse.ArgumentParser(
        description="Generate an FFUF Markdown report."
    )

    parser.add_argument(
        "--input-dir",
        default=str(INPUT_DIR),
        help="Directory containing reporting inputs."
    )

    parser.add_argument(
        "--output",
        default=str(
            REPORT_DIR / "assessment_report.md"
        ),
        help="Markdown report output path."
    )

    args = parser.parse_args()

    input_dir = Path(
        args.input_dir
    ).expanduser().resolve()

    output_path = Path(
        args.output
    ).expanduser().resolve()

    metadata_path = (
        input_dir / "metadata.json"
    )

    normalized_path = (
        input_dir / "normalized.json"
    )

    summary_path = (
        input_dir / "processing_summary.json"
    )

    original_path = (
        input_dir / "results.json"
    )

    log_path = (
        input_dir / "processing.log"
    )

    try:

        metadata = load_json(
            metadata_path
        )

        records = load_json(
            normalized_path
        )

        processing_summary = load_json(
            summary_path
        )

        if not isinstance(metadata, dict):
            raise ValueError(
                "Metadata must be a JSON object."
            )

        if not isinstance(records, list):
            raise ValueError(
                "Normalized results must be a JSON array."
            )

        if not isinstance(processing_summary, dict):
            raise ValueError(
                "Processing summary must be a JSON object."
            )

        if not all(
            isinstance(record, dict)
            for record in records
        ):

            raise ValueError(
                "Normalized results contain invalid records."
            )

        evidence_paths = [
            original_path,
            normalized_path,
            summary_path,
            metadata_path,
            log_path
        ]

        report = generate_markdown(
            metadata,
            records,
            processing_summary,
            evidence_paths,
            log_path
        )

        output_path.parent.mkdir(
            parents=True,
            exist_ok=True
        )

        output_path.write_text(
            report,
            encoding="utf-8"
        )

        report_hash = sha256_file(
            output_path
        )

        logging.info(
            "Report generated: %s",
            output_path
        )

        logging.info(
            "Report SHA-256: %s",
            report_hash
        )

        return 0

    except (
        OSError,
        ValueError,
        json.JSONDecodeError
    ) as error:

        logging.exception(
            "Report generation failed: %s",
            error
        )

        return 2


if __name__ == "__main__":
    raise SystemExit(main())
```

## 19. Running the Report Generator

### 19.1 Validate Syntax

```bash
python3 -m py_compile scripts/generate_report.py
```

### 19.2 Generate the Report

```bash
python3 scripts/generate_report.py
```

### 19.3 Specify Custom Paths

```bash
python3 scripts/generate_report.py \
  --input-dir input \
  --output reports/assessment_report.md
```

### 19.4 Inspect the Generated Report

```bash
cat reports/assessment_report.md
```

Or open it in an editor:

```bash
code reports/assessment_report.md
```

The report should contain information derived from the actual input files.

It must not be interpreted as proof that the underlying observations have been manually verified.

## 20. Important Implementation Limitations

The example implementation is a practical starting point, not a complete production reporting platform.

Several limitations must be understood.

### 20.1 Execution Status Is Supplied by Metadata

The script reads the recorded execution status.

It does not independently verify that FFUF completed successfully.

A production orchestrator should connect the execution process and its exit code to the metadata record.

### 20.2 Candidate Selection Is Rule-Based

The script selects records using configured HTTP status codes.

It does not perform vulnerability classification.

The candidate list is intended for manual review.

### 20.3 Sensitive Data Sanitization Is Limited

The example cleans Markdown-sensitive characters in selected inline values.

This is not a complete security sanitization framework.

Before distributing reports, implement a dedicated redaction policy for sensitive information.

### 20.4 Evidence Validation Is Basic

The script checks whether referenced files exist and calculates hashes.

It does not verify external evidence repositories, signatures, or access permissions.

### 20.5 Processing Log Is Not a Full Audit System

The example records a brief processing-log summary.

A production implementation should associate every report with its complete execution and processing audit records.

### 20.6 Input Provenance Must Be Established

The script reads the normalized dataset and processing summary.

A production pipeline should verify that these files correspond to the same original assessment and processing execution.

For example, compare:

- Assessment identifiers.
- Original input hashes.
- Parser versions.
- Execution timestamps.
- Expected artifact paths.

Do not combine unrelated files merely because their names match.

### 20.7 Report Output Is Not Automatically Approved

The generator always records the review state as pending.

Approval must remain a separate human decision.

## 21. Improving the Reporting Pipeline

After the basic generator works, several improvements can make the system more reliable.

### 21.1 Add Report Identifiers

Generate a unique report identifier for each report.

Example:

```text
FFUF-REPORT-2026-001
```

Use a stable identifier to connect:

- Original scan output.
- Execution metadata.
- Processing summary.
- Generated report.
- Review record.

Do not rely on filenames alone.

### 21.2 Add Execution Exit Codes

The orchestration layer should record the actual FFUF process exit code.

Example metadata:

```json
{
    "execution_status": "completed",
    "exit_code": 0
}
```

This is an illustrative structure.

A non-zero exit code should be investigated according to the actual execution context rather than automatically interpreted as a specific failure type.

### 21.3 Add Parser and Report Versions

Use separate version fields:

```json
{
    "parser_version": "1.0.0",
    "report_generator_version": "1.0.0"
}
```

This helps identify changes in data interpretation and report generation.

### 21.4 Add Report Reproducibility

A report should be reproducible from its source artifacts.

To support this:

1. Preserve the original JSON.
2. Preserve normalized JSON.
3. Preserve processing metadata.
4. Preserve execution metadata.
5. Record parser versions.
6. Record report-generator versions.
7. Record input hashes.
8. Record output hashes.
9. Keep the same report configuration.

If the report changes after a parser update, document the change rather than silently replacing the earlier report.

### 21.5 Separate Findings from Observations

Use distinct data structures for:

- Automated observations.
- Manually reviewed observations.
- Confirmed findings.
- Rejected candidates.
- Inconclusive cases.

A future reporting system should never convert an automated observation into a confirmed finding without an explicit review action.

## 22. Integration with Lab 49 — Bulk Fuzzing Workflows

Lab 49 introduced multi-target workflow orchestration.

Lab 51 extends that concept by reporting on individual executions and aggregating their results.

A multi-target report should preserve target-level context.

Example:

```text
assessment/
├── targets/
│   ├── local-training/
│   │   ├── metadata.json
│   │   ├── results.json
│   │   └── processing-summary.json
│   └── another-authorized-target/
│       ├── metadata.json
│       ├── results.json
│       └── processing-summary.json
└── reports/
    ├── local-training.md
    └── assessment-summary.md
```

The second target is only a structural example.

It must not be executed unless it is explicitly authorized and configured.

### 22.1 Target-Level Reporting

Each target should have its own:

- Execution status.
- Input hash.
- Record count.
- Error count.
- Evidence directory.
- Processing summary.
- Report.

### 22.2 Aggregate Reporting

A higher-level report can summarize:

- Number of configured targets.
- Number of targets executed.
- Number of completed executions.
- Number of partial executions.
- Number of failed executions.
- Total processed records.
- Total rejected records.
- Targets requiring manual review.

Do not merge records from different targets without retaining their target identifiers.

### 22.3 Failure Isolation

If one target fails, reports for other successfully processed targets should remain available.

A failed execution must not be represented as a successful empty result set.

Distinguish:

- No results.
- No output generated.
- Processing failed.
- Execution interrupted.
- Target not executed.

These states have different meanings.

## 23. Integration with Lab 48 — Python Automation

Lab 48 introduced subprocess execution and automation control.

A complete workflow can connect:

```text
Python Coordinator
       |
       v
FFUF Process
       |
       v
JSON Output
       |
       v
JSON Processor
       |
       v
Processing Summary
       |
       v
Report Generator
       |
       v
Markdown Report
```

The coordinator should pass known paths and execution metadata between stages.

Use explicit command argument arrays and `shell=False` when launching subprocesses.

### 23.1 Example Orchestration Concept

```python
import subprocess
import sys

processor = [
    sys.executable,
    "scripts/process_json.py",
    "--input",
    "input/results.json"
]

result = subprocess.run(
    processor,
    check=False,
    timeout=60
)

if result.returncode not in {0, 1}:

    raise RuntimeError(
        "JSON processing failed."
    )
```

A return code of `1` means processing completed with rejected records in the Lab 50 implementation.

The orchestrator should preserve that state and report the rejected records.

It should not treat partial processing as completely clean.

The report generator should run only when the required input artifacts are available and valid.

## 24. Security and Distribution Considerations

A report can contain sensitive operational information.

Examples:

- Internal addresses.
- Administrative endpoint names.
- Authentication-related observations.
- Session information.
- Private infrastructure details.
- Application error messages.
- User information.

Before distribution:

1. Identify the intended audience.
2. Review the report for sensitive values.
3. Redact information that is not necessary.
4. Restrict access to evidence directories.
5. Protect original JSON files.
6. Avoid embedding secrets in report metadata.
7. Keep approval records separate.
8. Distribute only through authorized channels.

### 24.1 Report Redaction

Redaction should be deliberate and documented.

Do not silently replace source evidence.

A redacted report is a separate distribution artifact.

Keep the original evidence protected and unchanged.

### 24.2 Markdown Injection

Untrusted strings may contain Markdown syntax.

For example, a value could contain:

```text
| Unexpected | Table |
```

or embedded newlines that alter report formatting.

The example generator applies basic escaping for table cells and cleaning for inline values.

A production implementation should use context-specific escaping for every Markdown output location.

Do not assume that one sanitization function is sufficient for all contexts.

### 24.3 Spreadsheet and Markdown Safety

Lab 50 covered spreadsheet formula injection.

Lab 51 adds Markdown output concerns.

These are different output formats and require separate sanitization strategies.

Always sanitize according to the destination format.

## 25. Final Automation Project

Build a complete FFUF automation and reporting workflow.

### Project Objective

Create a reproducible process that executes an authorized local fuzzing workflow, processes the resulting JSON, and generates a reviewable Markdown report.

### Required Components

1. Bash or Python execution wrapper.
2. Explicit target allowlist.
3. Controlled request rate.
4. FFUF JSON output.
5. Execution metadata.
6. JSON processing script.
7. Normalized JSON output.
8. Processing summary.
9. SHA-256 verification.
10. Markdown report generator.
11. Evidence directory.
12. Processing and execution logs.

### Required Output Structure

```text
ffuf-final-automation/
├── config/
│   ├── targets.json
│   └── settings.json
├── input/
├── scripts/
│   ├── run_scan.py
│   ├── process_json.py
│   └── generate_report.py
├── results/
│   └── local-training/
│       ├── results.json
│       ├── normalized.json
│       └── processing-summary.json
├── evidence/
│   └── local-training/
├── reports/
│   └── assessment_report.md
└── logs/
    ├── execution.log
    ├── processing.log
    └── reporting.log
```

### Project Requirements

Your implementation must:

- Execute only explicitly authorized targets.
- Reject unknown targets.
- Validate required input paths.
- Use controlled request rates.
- Preserve original FFUF JSON.
- Handle malformed JSON.
- Record rejected records.
- Normalize result records.
- Calculate status distributions.
- Generate CSV output.
- Calculate SHA-256 hashes.
- Record execution status.
- Generate Markdown reports.
- Label incomplete executions.
- Keep observations separate from confirmed findings.
- Require human review before distribution.

### Final Project Assessment

| Category | Expected Result |
|---|---|
| Scope control | Only authorized targets are accepted |
| Execution | FFUF runs with controlled settings |
| Evidence | Original JSON remains unchanged |
| Processing | JSON is validated and normalized |
| Error handling | Invalid input is recorded |
| Integrity | SHA-256 hashes are calculated |
| Reporting | Markdown report is generated |
| Provenance | Input and processing versions are recorded |
| Security | Sensitive values are handled appropriately |
| Review | Human approval is required |

## 26. Exercises

### Exercise 1 — Report Structure

Create a Markdown report manually.

Include all required sections from this laboratory.

Use real metadata and evidence references.

### Exercise 2 — Metadata Integration

Create an execution metadata file.

Include:

- Assessment identifier.
- Target.
- Scope.
- Tool.
- Wordlist.
- Configured rate.
- Configured threads.
- Execution timestamps.
- Execution status.

### Exercise 3 — Summary Metrics

Calculate:

- Raw records.
- Normalized records.
- Rejected records.
- Filtered records.
- Unique URLs.
- Missing URLs.
- Missing status codes.

Compare your calculations with Lab 50's processing summary.

### Exercise 4 — Status Distribution

Generate a Markdown table showing the actual status distribution.

Explain why status codes cannot independently establish vulnerabilities.

### Exercise 5 — Candidate Observations

Create a candidate section.

For each record, include:

- Input value.
- URL.
- Status.
- Response length.
- Verification status.

Set all unreviewed candidates to `Pending`.

### Exercise 6 — Evidence References

Generate an evidence table.

For every artifact, record:

- Filename.
- Existence status.
- SHA-256 hash.

Identify missing evidence files.

### Exercise 7 — Incomplete Execution

Create a test metadata file with:

```json
{
    "execution_status": "interrupted"
}
```

Generate a report.

Verify that the report does not describe the execution as completed.

### Exercise 8 — Error Reporting

Use a processing summary containing rejected records.

Verify that the generated report includes the error count and relevant error information.

### Exercise 9 — Redaction

Create a test record containing a fictional sensitive value.

Implement a redaction function for the report.

Verify that the original JSON remains unchanged.

### Exercise 10 — Report Reproducibility

Generate a report twice using the same inputs and configuration.

Compare the output.

Identify which fields naturally change, such as processing timestamps.

Explain how deterministic reporting could be implemented by supplying a fixed report timestamp during tests.

### Exercise 11 — Human Review

Create a review section with:

- Reviewer.
- Review status.
- Approval timestamp.
- Comments.

Keep the initial status as `Pending`.

### Exercise 12 — Complete Pipeline

Connect:

1. FFUF execution.
2. JSON processing.
3. Metadata collection.
4. Hash calculation.
5. Markdown report generation.

Run the complete workflow only against the authorized local training environment.

Record the actual exit codes and processing results.

## 27. Knowledge Check

**Question 1**

What is the primary purpose of an automated reporting pipeline?

A. To replace the original scan output.

B. To transform execution and processing information into a structured report.

C. To automatically exploit every discovered endpoint.

D. To classify every HTTP 200 response as vulnerable.

**Question 2**

What should a report do with unverified candidate observations?

A. Label them as confirmed vulnerabilities.

B. Remove them from all evidence.

C. Clearly identify them as unverified and require manual review.

D. Automatically assign a severity score.

**Question 3**

What does an execution status of `interrupted` mean?

A. The scan definitely completed successfully.

B. The execution stopped before normal completion.

C. No HTTP requests were sent.

D. Every result is invalid.

**Question 4**

Why should execution metadata be recorded?

A. To provide context about the target, configuration, and execution.

B. To replace the original JSON.

C. To automatically prove authorization.

D. To hide processing errors.

**Question 5**

What does SHA-256 provide in the reporting pipeline?

A. Proof that a vulnerability exists.

B. A mechanism for comparing file content integrity.

C. Automatic authorization.

D. Guaranteed scan completeness.

**Question 6**

Should a report generator automatically mark its own report as approved?

A. Yes.

B. No.

**Question 7**

Why should reports distinguish between no results and failed processing?

A. They represent different operational states.

B. They always mean the same thing.

C. Failed processing is equivalent to an empty result list.

D. It is unnecessary metadata.

**Question 8**

What is the purpose of an evidence reference?

A. To make supporting artifacts identifiable and locatable.

B. To automatically prove every finding.

C. To replace all processing logs.

D. To hide missing files.

**Question 9**

Does the existence of a JSON output file prove that FFUF completed successfully?

A. Yes.

B. No.

## 28. Completion Checklist

- [ ] I understand the reporting pipeline architecture.
- [ ] I can combine FFUF JSON with execution metadata.
- [ ] I can consume Lab 50 normalized output.
- [ ] I can calculate summary metrics.
- [ ] I can generate HTTP status distributions.
- [ ] I can identify candidate observations.
- [ ] I can keep unverified observations separate from findings.
- [ ] I can create evidence reference tables.
- [ ] I can calculate SHA-256 hashes.
- [ ] I can record provenance.
- [ ] I can represent incomplete executions accurately.
- [ ] I can document limitations.
- [ ] I can generate Markdown reports using Python.
- [ ] I understand Markdown sanitization concerns.
- [ ] I understand sensitive-data redaction.
- [ ] I can connect execution, processing, and reporting.
- [ ] I can preserve original evidence.
- [ ] I understand the need for human approval.
- [ ] I have completed the final automation project.

## 29. Part 08 Completion

Congratulations.

You have completed Part 08 — Automation.

Across this part, you developed the concepts needed to move from individual FFUF commands to repeatable automation workflows.

You covered:

| Lab | Topic |
|---|---|
| 47 | Bash Automation |
| 48 | Python Automation |
| 49 | Bulk Fuzzing Workflows |
| 50 | JSON Output Processing |
| 51 | Automated Reporting |

### What You Should Now Understand

You should be able to:

- Build controlled Bash automation.
- Create Python wrappers around FFUF.
- Validate targets and input paths.
- Manage multiple authorized targets.
- Process structured FFUF output.
- Normalize and filter records.
- Export data to CSV.
- Preserve original evidence.
- Calculate cryptographic hashes.
- Generate structured reports.
- Record processing provenance.
- Identify incomplete operations.
- Require human review.

### Final Principle

Automation should make security testing more consistent, reproducible, and auditable.

It should not remove the need for authorization, evidence preservation, technical interpretation, or human judgment.

**Automate the workflow. Preserve the evidence. Verify the observations.**

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Part 08 — Automation<br>
  <em>From Individual Commands to Reproducible Workflows</em>
</p>