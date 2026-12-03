# Answer Key — Quiz 06: FFUF Automation

## FFUF Master Academy

**Part:** 06 — Automation  
**Assessment Type:** Knowledge and Practical Reasoning  
**Total Questions:** 25

---

## Section 1 — Multiple Choice Answers

### Question 1

**Correct Answer: B — To make repetitive and structured testing tasks more consistent and efficient.**

Automation helps reduce repetitive manual work and makes testing workflows easier to reproduce.

A well-designed automation process can:

- Validate input files.
- Execute predefined FFUF commands.
- Apply consistent request limits.
- Store results in structured formats.
- Record execution details.
- Process results for further analysis.

Automation does not replace authorization, technical judgment, or manual verification.

### Question 2

**Correct Answer: A — JSON**

JSON is a structured data format that can be consumed by many programming languages and command-line tools.

It is useful when scan results need to be processed by Python, Bash utilities, or other applications.

### Question 3

**Correct Answer: B — `-o`**

The `-o` option specifies the output file.

Example:

```bash
ffuf -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o ffuf-results.json
```

The output format can be selected separately using `-of`.

### Question 4

**Correct Answer: A — `-of`**

The `-of` option specifies the output format.

Example:

```bash
-of json
```

Combined with `-o`:

```bash
-o ffuf-results.json -of json
```

The two options have different purposes:

- `-o`: Output file path.
- `-of`: Output format.

### Question 5

**Correct Answer: B — It provides structured data that scripts can parse.**

JSON makes it easier to extract specific fields and pass results between tools.

For example, a processing script can extract:

- URLs.
- HTTP status codes.
- Response sizes.
- Word counts.
- Line counts.
- Other available result fields.

Structured output is particularly useful when building repeatable assessment pipelines.

### Question 6

**Correct Answer: A — To determine whether the command completed successfully according to its exit status.**

A shell script can inspect a command's exit status to determine whether execution reported success or failure.

This is important for handling:

- Missing executables.
- Invalid arguments.
- File-access errors.
- Execution failures.
- Unexpected interruptions.

An exit status does not determine whether discovered endpoints are valid.

### Question 7

**Correct Answer: C — `$?`**

In Bash, `$?` contains the exit status of the most recently executed command.

Example:

```bash
ffuf -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ

STATUS=$?

echo "Exit status: $STATUS"
```

The value should be captured immediately after the command because another command can replace it.

### Question 8

**Correct Answer: B — To prevent avoidable failures caused by missing input files.**

Input validation catches common problems before FFUF starts.

A script should verify that:

- The required argument exists.
- The file exists.
- The file is readable.
- The file is appropriate for the intended operation.

This improves reliability and makes error messages more useful.

### Question 9

**Correct Answer: B — To make scan results easier to identify and organize.**

Timestamped filenames help distinguish separate executions.

For example:

```text
ffuf-results-20261203-130000.json
```

This makes it easier to:

- Preserve historical results.
- Avoid overwriting previous scans.
- Identify when a scan was executed.
- Compare results across assessment sessions.

### Question 10

**Correct Answer: B — Validate targets against the explicitly authorized scope.**

Automated target processing must enforce the assessment boundaries.

A script should not blindly trust every value in a target list.

A reliable workflow validates targets before execution and rejects values outside the authorized scope.

### Question 11

**Correct Answer: B — The combined request volume and resource consumption may become excessive.**

Multiple simultaneous scans can multiply the overall request rate.

For example, running several jobs with individual rate limits can create a much larger combined request volume.

Automation should consider:

- Total request rate.
- Concurrent jobs.
- Local CPU and memory usage.
- Network capacity.
- Target application stability.

### Question 12

**Correct Answer: A — To make it easier to inspect, validate, and reuse scan results.**

Separating execution from analysis creates a more maintainable architecture.

A useful structure is:

1. Input validation.
2. Scan execution.
3. Output storage.
4. Result parsing.
5. Result verification.
6. Reporting.

This separation also allows the analysis stage to be repeated without running the scan again.

### Question 13

**Correct Answer: C — Validating inputs, recording execution details, and handling failures.**

Reliable automation must account for unexpected conditions.

Useful practices include:

- Input validation.
- Error handling.
- Logging.
- Structured output.
- Controlled execution.
- Reproducible configuration.

Ignoring errors makes automated results less trustworthy.

### Question 14

**Correct Answer: B — To reduce the chance of overwhelming the target or local resources.**

A controlled delay can help limit the frequency of separate scan jobs.

It is particularly useful when processing multiple targets or executing several independent jobs.

A delay does not replace FFUF's request-rate controls.

### Question 15

**Correct Answer: B — It validates inputs, controls execution, stores structured output, handles errors, and supports result verification.**

A reliable automation pipeline is more than a command executed inside a shell script.

It needs a complete process for preparing inputs, executing scans, preserving results, detecting failures, and interpreting findings.

Human verification remains necessary.

---

## Section 2 — True or False Answers

### Question 16

**Correct Answer: True**

JSON output provides structured data that can be processed by external tools.

For example, Python's `json` module can parse JSON files without requiring manual text extraction.

### Question 17

**Correct Answer: False**

A successful command exit status only indicates that the command reported successful execution according to its exit-status behavior.

It does not establish:

- Whether an endpoint is valid.
- Whether a resource exists.
- Whether a vulnerability is present.
- Whether the scan covered every relevant resource.

Execution success and assessment validity are separate concepts.

### Question 18

**Correct Answer: True**

Input validation should happen before the scan begins.

This prevents avoidable failures and helps ensure that the automation operates on expected inputs.

### Question 19

**Correct Answer: True**

Uncontrolled simultaneous scans can increase overall resource consumption and request volume.

This can affect both the target application and the system running the automation.

### Question 20

**Correct Answer: True**

Automation does not replace manual verification.

Automated discovery identifies candidates. The tester must determine whether those candidates represent meaningful resources or security findings.

---

# Section 3 — Practical Scenario Solutions

## Question 21 — Structured Output

### Example Solution

```bash
ffuf -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o ffuf-results.json \
  -of json
```

### Explanation

| Option | Purpose |
|---|---|
| `-w directories.txt` | Loads the directory wordlist. |
| `-u` | Specifies the target URL. |
| `FUZZ` | Defines the input position. |
| `-o ffuf-results.json` | Saves the results to a file. |
| `-of json` | Selects JSON output format. |

### Why Is JSON Useful?

JSON provides structured information that other tools can consume.

For example, a Python script can parse the output and extract individual result properties.

This is more reliable than attempting to interpret terminal output using simple text matching.

JSON output also makes it easier to:

- Build reporting tools.
- Compare scan results.
- Store historical results.
- Integrate FFUF into larger automation systems.

### Evaluation Criteria

| Requirement | Points |
|---|---:|
| Correct wordlist | 1 |
| Correct target and FUZZ placement | 1 |
| Correct output file | 1 |
| Correct JSON format option | 1 |
| Explains structured output benefits | 2 |
| **Total** | **6** |

---

## Question 22 — Input Validation

### Example Solution

```bash
#!/usr/bin/env bash

WORDLIST="$1"

if [[ -z "$WORDLIST" ]]; then
    echo "Error: No wordlist path provided."
    exit 1
fi

if [[ ! -f "$WORDLIST" ]]; then
    echo "Error: Wordlist file does not exist: $WORDLIST"
    exit 1
fi

if [[ ! -r "$WORDLIST" ]]; then
    echo "Error: Wordlist file is not readable: $WORDLIST"
    exit 1
fi

echo "Wordlist validation successful: $WORDLIST"
```

### Explanation

**1. Read the first argument**

```bash
WORDLIST="$1"
```

`$1` contains the first positional argument passed to the script.

**2. Check whether an argument was provided**

```bash
if [[ -z "$WORDLIST" ]]; then
```

The `-z` test checks whether a string is empty.

**3. Check whether the file exists**

```bash
if [[ ! -f "$WORDLIST" ]]; then
```

The `-f` test checks whether the path refers to an existing regular file.

**4. Check whether the file is readable**

```bash
if [[ ! -r "$WORDLIST" ]]; then
```

The `-r` test checks whether the current user can read the file.

**5. Stop on validation failure**

```bash
exit 1
```

A non-zero exit status indicates that the script terminated with an error condition.

### Example Usage

```bash
./validate-wordlist.sh directories.txt
```

If the file is valid, the script prints a confirmation message.

If the file is missing or unreadable, it stops and displays an appropriate error.

### Evaluation Criteria

| Requirement | Points |
|---|---:|
| Reads the first argument | 1 |
| Detects missing arguments | 2 |
| Checks file existence | 2 |
| Checks file readability | 1 |
| Uses appropriate error messages | 2 |
| Stops on validation failure | 1 |
| Displays success confirmation | 1 |
| **Total** | **10** |

---

## Question 23 — Automated Scan Execution

### Example Solution

```bash
#!/usr/bin/env bash

WORDLIST="directories.txt"
TARGET="http://127.0.0.1:8000/FUZZ"

TIMESTAMP=$(date +"%Y%m%d-%H%M%S")
OUTPUT="ffuf-results-${TIMESTAMP}.json"

if [[ ! -f "$WORDLIST" ]]; then
    echo "Error: Wordlist not found: $WORDLIST"
    exit 1
fi

if [[ ! -r "$WORDLIST" ]]; then
    echo "Error: Wordlist is not readable: $WORDLIST"
    exit 1
fi

echo "Starting FFUF scan..."
echo "Target: $TARGET"
echo "Wordlist: $WORDLIST"
echo "Output: $OUTPUT"

ffuf \
    -w "$WORDLIST" \
    -u "$TARGET" \
    -t 5 \
    -rate 10 \
    -o "$OUTPUT" \
    -of json

STATUS=$?

if [[ "$STATUS" -eq 0 ]]; then
    echo "FFUF completed successfully according to its exit status."
    echo "Output file: $OUTPUT"
else
    echo "FFUF execution reported an error."
    echo "Exit status: $STATUS"
    exit "$STATUS"
fi
```

### Explanation

**1. Define the input and target**

```bash
WORDLIST="directories.txt"
TARGET="http://127.0.0.1:8000/FUZZ"
```

The script uses a predefined wordlist and the authorized local target.

**2. Generate a timestamp**

```bash
TIMESTAMP=$(date +"%Y%m%d-%H%M%S")
```

This produces a timestamp such as:

```text
20261203-130000
```

**3. Create an output filename**

```bash
OUTPUT="ffuf-results-${TIMESTAMP}.json"
```

This reduces the risk of overwriting earlier scan results.

**4. Validate the wordlist**

The script checks whether the file exists and is readable before executing FFUF.

**5. Execute FFUF**

```bash
-t 5 -rate 10
```

These options configure five concurrent threads and a request rate limit of 10 requests per second.

**6. Save structured results**

```bash
-o "$OUTPUT" -of json
```

The results are stored in a timestamped JSON file.

**7. Check the exit status**

```bash
STATUS=$?
```

The exit status is captured immediately after FFUF finishes.

A zero status means the command reported successful completion. It does not confirm that every result is a valid endpoint.

### Important Implementation Note

The example intentionally uses a fixed, authorized local target.

A production automation system should validate every target against an explicit allowlist or other clearly defined scope controls before execution.

### Evaluation Criteria

| Requirement | Points |
|---|---:|
| Correct wordlist and target | 2 |
| Timestamped output filename | 2 |
| JSON output configuration | 2 |
| Thread and rate configuration | 2 |
| Input validation | 2 |
| Exit-status handling | 2 |
| Correct interpretation of execution success | 2 |
| **Total** | **14** |

---

## Question 24 — Processing Scan Results

### Example Solution Using Python

The following example demonstrates a separate post-processing stage.

```python
import json
from pathlib import Path

output_file = Path("ffuf-results.json")

# 1. Check whether the output file exists.
if not output_file.is_file():
    raise SystemExit(f"Error: Output file not found: {output_file}")

# 2. Read and validate JSON.
try:
    with output_file.open("r", encoding="utf-8") as file:
        data = json.load(file)
except json.JSONDecodeError:
    raise SystemExit("Error: Output file does not contain valid JSON.")

# 3. Extract the results array.
results = data.get("results")

if not isinstance(results, list):
    raise SystemExit("Error: Expected a results array.")

# 4. Handle an empty results array.
if not results:
    print("No results were recorded.")
    raise SystemExit(0)

# 5. Extract relevant information.
for result in results:
    url = result.get("url", "Unknown URL")
    status = result.get("status", "Unknown status")

    print(f"URL: {url}")
    print(f"Status: {status}")
    print("-" * 40)
```

### Explanation

**Stage 1 — File Existence**

```python
if not output_file.is_file():
```

The script verifies that the expected output file exists.

**Stage 2 — JSON Validation**

```python
data = json.load(file)
```

Python attempts to parse the file.

Invalid JSON is handled through `json.JSONDecodeError`.

**Stage 3 — Results Extraction**

```python
results = data.get("results")
```

The script retrieves the results array from the parsed JSON object.

The output structure should be checked against the FFUF version and output being processed.

**Stage 4 — Empty Results Handling**

```python
if not results:
```

An empty array should be handled as a valid no-results condition rather than causing an unexpected processing error.

**Stage 5 — Result Extraction**

```python
url = result.get("url", "Unknown URL")
status = result.get("status", "Unknown status")
```

The script extracts the URL and status fields from each result.

### Alternative Using `jq`

A simple command-line extraction can be performed with:

```bash
jq -r '.results[] | "\(.url) - \(.status)"' ffuf-results.json
```

This assumes that the file contains valid FFUF JSON with a `results` array.

### Important Interpretation Rule

Post-processing should not automatically classify every result as a confirmed vulnerability.

A result is a candidate for further investigation.

It should be compared with baseline behavior and manually verified before being included as a confirmed finding.

### Evaluation Criteria

| Requirement | Points |
|---|---:|
| Checks file existence | 2 |
| Validates JSON | 2 |
| Extracts the results array | 2 |
| Extracts URL and status | 2 |
| Handles empty results | 2 |
| Avoids automatic vulnerability classification | 2 |
| **Total** | **12** |

---

## Question 25 — Complete Automation Pipeline

### Example Solution

A reliable automation pipeline should separate validation, execution, storage, analysis, and reporting.

The following example demonstrates a controlled local workflow.

### Example Project Structure

```text
ffuf-automation/
├── wordlists/
│   └── directories.txt
├── output/
├── logs/
└── scan.sh
```

### Example Bash Script

```bash
#!/usr/bin/env bash

set -u

# --------------------------------------------------
# Configuration
# --------------------------------------------------

TARGET="http://127.0.0.1:8000/FUZZ"
WORDLIST="wordlists/directories.txt"

OUTPUT_DIR="output"
LOG_DIR="logs"

TIMESTAMP=$(date +"%Y%m%d-%H%M%S")

OUTPUT_FILE="${OUTPUT_DIR}/ffuf-${TIMESTAMP}.json"
LOG_FILE="${LOG_DIR}/scan-${TIMESTAMP}.log"

THREADS=5
RATE=10

# --------------------------------------------------
# Target Scope Validation
# --------------------------------------------------

EXPECTED_TARGET="http://127.0.0.1:8000/FUZZ"

if [[ "$TARGET" != "$EXPECTED_TARGET" ]]; then
    echo "Error: Target is outside the configured scope."
    exit 1
fi

# --------------------------------------------------
# Wordlist Validation
# --------------------------------------------------

if [[ ! -f "$WORDLIST" ]]; then
    echo "Error: Wordlist not found: $WORDLIST"
    exit 1
fi

if [[ ! -r "$WORDLIST" ]]; then
    echo "Error: Wordlist is not readable."
    exit 1
fi

# --------------------------------------------------
# FFUF Availability
# --------------------------------------------------

if ! command -v ffuf >/dev/null 2>&1; then
    echo "Error: FFUF is not installed or not in PATH."
    exit 1
fi

# --------------------------------------------------
# Output Directory Creation
# --------------------------------------------------

mkdir -p "$OUTPUT_DIR" "$LOG_DIR" || {
    echo "Error: Could not create output directories."
    exit 1
}

# --------------------------------------------------
# Logging
# --------------------------------------------------

{
    echo "FFUF Automation Run"
    echo "Timestamp: $TIMESTAMP"
    echo "Target: $TARGET"
    echo "Wordlist: $WORDLIST"
    echo "Threads: $THREADS"
    echo "Rate: $RATE"
    echo "Output: $OUTPUT_FILE"
    echo "----------------------------------------"
} | tee "$LOG_FILE"

# --------------------------------------------------
# Scan Execution
# --------------------------------------------------

ffuf \
    -w "$WORDLIST" \
    -u "$TARGET" \
    -t "$THREADS" \
    -rate "$RATE" \
    -maxtime 60 \
    -o "$OUTPUT_FILE" \
    -of json 2>&1 | tee -a "$LOG_FILE"

FFUF_STATUS=${PIPESTATUS[0]}

# --------------------------------------------------
# Exit Status Handling
# --------------------------------------------------

if [[ "$FFUF_STATUS" -eq 0 ]]; then
    echo "FFUF reported successful execution." | tee -a "$LOG_FILE"
else
    echo "FFUF reported an execution error: $FFUF_STATUS" \
        | tee -a "$LOG_FILE"

    exit "$FFUF_STATUS"
fi

# --------------------------------------------------
# Output Validation
# --------------------------------------------------

if [[ ! -s "$OUTPUT_FILE" ]]; then
    echo "Error: Output file is missing or empty." \
        | tee -a "$LOG_FILE"

    exit 1
fi

if ! python3 -m json.tool "$OUTPUT_FILE" >/dev/null 2>&1; then
    echo "Error: Output is not valid JSON." \
        | tee -a "$LOG_FILE"

    exit 1
fi

# --------------------------------------------------
# Completion
# --------------------------------------------------

echo "Scan execution and output validation completed." \
    | tee -a "$LOG_FILE"

echo "Results: $OUTPUT_FILE"
echo "Log: $LOG_FILE"
echo "Next step: Perform result analysis and manual verification."
```

### Explanation of the Pipeline

**1. Target Scope Validation**

The example uses a fixed local target.

A larger system should use an explicit allowlist and reject targets that do not match the authorized assessment scope.

**2. Wordlist Validation**

The script checks that the wordlist exists and is readable.

This prevents avoidable execution failures.

**3. Output Directory Creation**

```bash
mkdir -p "$OUTPUT_DIR" "$LOG_DIR"
```

This ensures that the required directories exist before results are written.

**4. Timestamped Output**

Each execution receives a separate filename.

This preserves historical scan results and reduces accidental overwriting.

**5. Controlled Execution**

```bash
-t 5 -rate 10 -maxtime 60
```

These options control concurrency, request rate, and total execution time.

**6. Structured Result Storage**

```bash
-o "$OUTPUT_FILE" -of json
```

Results are stored in a format suitable for later processing.

**7. Exit-Status Handling**

The script captures the FFUF command's exit status.

Because output is piped through `tee`, `PIPESTATUS[0]` is used to retrieve the status of FFUF itself rather than the final pipeline command.

**8. Output Validation**

The script checks that the output file exists, is non-empty, and contains valid JSON.

This confirms that the result file can be parsed. It does not confirm that its contents represent valid endpoints.

**9. Logging**

Execution details and errors are recorded in a timestamped log.

This helps with debugging and reproducibility.

**10. Manual Verification**

The pipeline stops after execution and output validation.

The next stage should inspect interesting results, compare them with baseline behavior, and verify candidates manually.

No automated step should classify every discovered path as a vulnerability.

### Important Implementation Notes

- `PIPESTATUS` is a Bash feature; this script must run under Bash rather than a generic POSIX shell.
- The example is designed for a controlled local environment.
- A production system should implement stronger scope validation than a simple fixed-string comparison.
- JSON structure should be checked against the actual FFUF output version.
- Failed or interrupted scans should be recorded rather than silently ignored.
- Output and logs may contain sensitive assessment information and should be protected accordingly.

### Evaluation Criteria

| Requirement | Points |
|---|---:|
| Target scope validation | 2 |
| Wordlist validation | 2 |
| Output directory creation | 1 |
| Timestamped filenames | 1 |
| Rate and concurrency controls | 2 |
| FFUF execution | 2 |
| Exit-status handling | 2 |
| Structured result storage | 2 |
| Post-processing and output validation | 2 |
| Logging and reporting | 2 |
| Failure handling | 2 |
| Manual verification | 2 |
| **Total** | **22** |

---

# Final Scoring

## Question Point Distribution

| Section | Questions | Points |
|---|---|---:|
| Multiple Choice | 1–15 | 15 |
| True / False | 16–20 | 5 |
| Practical Scenarios | 21–25 | 64 |
| **Total** | **1–25** | **84** |

**Passing Score:** 70%

\[
84 \times 0.70 = 58.8
\]

**Minimum passing score: 59 / 84**

## Performance Levels

| Score | Level | Interpretation |
|---|---|---|
| 76–84 | Excellent | Strong understanding of FFUF automation |
| 68–75 | Very Good | Good automation and scripting knowledge |
| 59–67 | Passed | Core concepts understood; review weaker areas |
| 0–58 | Not Passed | Revisit Part 06 and repeat the assessment |

## Recommended Review Areas

| Topic | Review Focus |
|---|---|
| FFUF Output | `-o` and `-of` |
| JSON | Structured output and parsing |
| Bash | Arguments, variables, and exit statuses |
| Input Validation | File existence and permissions |
| Execution Control | `-rate`, `-t`, and `-maxtime` |
| Error Handling | Exit codes and failed executions |
| Post-Processing | Python and `jq` |
| Logging | Timestamps and reproducibility |
| Pipeline Design | Validation, execution, analysis, and reporting |
| Verification | Manual review of potential findings |

---

## Final Knowledge Check

Before moving to the Final Exam, you should be able to explain:

1. Why automation improves repeatability.
2. How FFUF stores structured output.
3. The difference between `-o` and `-of`.
4. How Bash handles arguments and exit statuses.
5. Why input validation matters.
6. How timestamped filenames improve result management.
7. How to control request rate and concurrency.
8. How to process FFUF JSON output.
9. Why execution success is different from result validity.
10. How to design a reusable automation pipeline.
11. Why manual verification remains essential.

---

**End of Answer Key — Quiz 06: FFUF Automation**