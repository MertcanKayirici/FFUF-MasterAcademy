# Lab 48 — Python Automation

## 1. Introduction

Bash is useful for automating command-line operations, but Python provides a more flexible environment for building structured automation tools.

Python offers libraries for:

- Executing external processes.
- Managing files and directories.
- Processing JSON and CSV data.
- Recording timestamps.
- Calculating file hashes.
- Validating command-line arguments.
- Creating structured application logs.

In this laboratory, you will build a Python-based FFUF automation tool.

The goal is to create a controlled execution workflow that can:

1. Validate an authorized target.
2. Validate the required wordlist.
3. Prepare an isolated output directory.
4. Execute FFUF safely.
5. Capture standard output and standard error.
6. Handle process timeouts and exit codes.
7. Parse FFUF JSON output.
8. Record execution metadata.
9. Calculate output hashes.
10. Preserve failures for later analysis.

This laboratory builds on Lab 47, where you created a reusable Bash wrapper.

The main difference is that Python will manage the execution lifecycle and structured result processing.

## 2. Learning Objectives

After completing this laboratory, you should be able to:

- Execute FFUF through Python's `subprocess` module.
- Use `subprocess.run()` safely.
- Understand argument lists and `shell=False`.
- Capture standard output and standard error.
- Handle process return codes.
- Configure execution timeouts.
- Use `pathlib` for filesystem operations.
- Process FFUF JSON output.
- Record timestamps with `datetime`.
- Calculate SHA-256 hashes with `hashlib`.
- Accept command-line arguments using `argparse`.
- Record application events using `logging`.
- Validate targets and input files.
- Handle malformed or incomplete JSON output.
- Build a reusable Python automation script.

## 3. Lab Environment

### 3.1 Required Tools

Verify your environment:

```bash
python3 --version
ffuf -V
```

The academy's local training target is:

```text
http://127.0.0.1:8000
```

Use only this authorized local target for the practical scan in this laboratory.

### 3.2 Create the Workspace

Create the following directory structure:

```text
lab48/
├── scripts/
│   └── ffuf_automation.py
├── wordlists/
│   └── directories.txt
├── results/
├── logs/
└── config/
```

Create the directories:

```bash
mkdir -p lab48/{scripts,wordlists,results,logs,config}
cd lab48
```

Copy the directory wordlist from your existing academy workspace:

```bash
cp /path/to/directories.txt wordlists/directories.txt
```

Replace the example source path with the actual location of your wordlist.

Verify it:

```bash
test -s wordlists/directories.txt && echo "Wordlist is ready"
```

### 3.3 Create a Python Virtual Environment

A virtual environment helps isolate Python dependencies.

```bash
python3 -m venv .venv
```

Activate it:

```bash
source .venv/bin/activate
```

The exercises in this laboratory primarily use Python's standard library, so installing third-party packages is not required.

Verify Python:

```bash
python --version
```

## 4. Understanding Python's subprocess Module

The `subprocess` module allows Python programs to execute external applications.

FFUF is an external executable, so Python can invoke it through `subprocess`.

### 4.1 Basic Execution

A simple example:

```python
import subprocess

result = subprocess.run(
    ["ffuf", "-V"],
    capture_output=True,
    text=True
)

print(result.stdout)
```

The argument list represents the executable and its individual arguments.

Python starts FFUF and returns a `CompletedProcess` object.

Important properties include:

| Property | Description |
|---|---|
| `args` | The command arguments used |
| `returncode` | Process exit code |
| `stdout` | Captured standard output |
| `stderr` | Captured standard error |

### 4.2 Why Argument Lists Matter

Consider this approach:

```python
command = "ffuf -w wordlists/directories.txt -u http://127.0.0.1:8000/FUZZ"

subprocess.run(command, shell=True)
```

This asks the operating system's shell to interpret a command string.

If untrusted input is inserted into that string, shell metacharacters can change the command's behavior.

For example, an input containing shell operators could potentially introduce additional commands.

Prefer:

```python
command = [
    "ffuf",
    "-w",
    "wordlists/directories.txt",
    "-u",
    "http://127.0.0.1:8000/FUZZ"
]

subprocess.run(command, shell=False)
```

This passes each value as a separate argument.

The recommended rule is:

> Use an argument list and keep `shell=False` unless shell interpretation is genuinely required.

For this laboratory, shell execution is unnecessary.

### 4.3 Understanding `capture_output` and `text`

Example:

```python
result = subprocess.run(
    ["ffuf", "-V"],
    capture_output=True,
    text=True,
    shell=False
)
```

`capture_output=True` captures both standard output and standard error.

`text=True` decodes the captured output into Python strings rather than returning bytes.

Access the streams separately:

```python
print("STDOUT:")
print(result.stdout)

print("STDERR:")
print(result.stderr)
```

Do not assume that every executable writes all useful information to standard output.

Some applications send diagnostic information to standard error.

## 5. Understanding Return Codes

Every process returns an exit code.

Example:

```python
import subprocess

result = subprocess.run(
    ["ffuf", "-V"],
    capture_output=True,
    text=True
)

if result.returncode == 0:
    print("Command completed successfully.")
else:
    print(f"Command failed: {result.returncode}")
```

Common interpretation:

| Return Code | General Meaning |
|---|---|
| `0` | Successful process completion |
| Non-zero | Process reported a failure or unsuccessful outcome |

The exact meaning of a non-zero exit code depends on the executable.

For FFUF automation, distinguish between:

- Successful process execution.
- Valid JSON output.
- Meaningful discovered resources.
- Manually verified security findings.

These are separate concepts.

A successful process does not prove that a vulnerability exists.

## 6. Handling Timeouts

Automation should not wait indefinitely for an external process.

Python supports the `timeout` parameter.

Example:

```python
import subprocess

try:
    result = subprocess.run(
        ["ffuf", "-V"],
        capture_output=True,
        text=True,
        timeout=10
    )

except subprocess.TimeoutExpired:
    print("Process exceeded the allowed execution time.")
```

If the timeout expires, Python raises `subprocess.TimeoutExpired`.

For a real scan, choose the timeout according to:

- Wordlist size.
- Request-rate configuration.
- Expected application response time.
- Assessment constraints.
- Maximum permitted execution duration.

A timeout should not automatically trigger a faster or more aggressive retry.

The correct response is to preserve the failure information and investigate why execution exceeded the limit.

### 6.1 Timeout Handling and Process Management

`subprocess.run()` manages the process it starts and handles the timeout by terminating the child process.

More complex workflows involving process trees or multiple concurrent processes may require additional process-management logic.

Do not assume that terminating one process automatically terminates every external process it may have started.

## 7. Python Libraries for Automation

This laboratory uses several standard-library modules.

### 7.1 `pathlib`

`pathlib` provides object-oriented filesystem path handling.

```python
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent.parent

WORDLIST = BASE_DIR / "wordlists" / "directories.txt"

RESULTS_DIR = BASE_DIR / "results"

RESULTS_DIR.mkdir(
    parents=True,
    exist_ok=True
)
```

Benefits include:

- Cleaner path construction.
- Cross-platform path handling.
- File and directory validation.
- Easier directory creation.

Check a file:

```python
if not WORDLIST.is_file():
    raise FileNotFoundError("Wordlist does not exist.")
```

Check whether it is empty:

```python
if WORDLIST.stat().st_size == 0:
    raise ValueError("Wordlist is empty.")
```

### 7.2 `json`

Python's `json` module reads and writes JSON documents.

```python
import json

data = {
    "target": "http://127.0.0.1:8000",
    "rate": 5,
    "threads": 5
}

json_text = json.dumps(
    data,
    indent=4
)

print(json_text)
```

Read a JSON file:

```python
with open("metadata.json", "r", encoding="utf-8") as file:
    data = json.load(file)
```

Handle malformed JSON:

```python
try:
    with open("results.json", "r", encoding="utf-8") as file:
        data = json.load(file)

except json.JSONDecodeError as error:
    print(f"Invalid JSON: {error}")
```

### 7.3 `datetime`

Use `datetime` to record execution timestamps.

```python
from datetime import datetime, timezone

timestamp = datetime.now(timezone.utc)

print(timestamp.isoformat())
```

UTC timestamps are useful when correlating records from multiple systems.

Keep the original timezone and timestamp format clear in your metadata.

### 7.4 `hashlib`

`hashlib` calculates cryptographic hashes.

```python
import hashlib

file_path = "results.json"

sha256 = hashlib.sha256()

with open(file_path, "rb") as file:
    for chunk in iter(lambda: file.read(8192), b""):
        sha256.update(chunk)

print(sha256.hexdigest())
```

Reading the file in chunks avoids loading an unnecessarily large file into memory.

A hash helps verify whether the file has changed since the hash was recorded.

It does not independently establish authenticity, authorization, or the time of creation.

### 7.5 `argparse`

`argparse` provides structured command-line argument handling.

Example:

```python
import argparse

parser = argparse.ArgumentParser(
    description="Controlled FFUF automation"
)

parser.add_argument(
    "--target",
    required=True
)

parser.add_argument(
    "--wordlist",
    required=True
)

args = parser.parse_args()

print(args.target)
print(args.wordlist)
```

This is preferable to manually reading arbitrary positions from `sys.argv` when a script has multiple options.

### 7.6 `logging`

The `logging` module provides structured application logging.

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(message)s"
)

logging.info("Starting automation.")
logging.warning("A condition requires attention.")
logging.error("Execution failed.")
```

Use logging levels appropriately:

| Level | Purpose |
|---|---|
| DEBUG | Detailed diagnostic information |
| INFO | Normal operational events |
| WARNING | Unexpected but potentially recoverable conditions |
| ERROR | Operation failure |
| CRITICAL | Serious failure requiring immediate attention |

Do not write credentials, authorization tokens, session cookies, or other secrets into ordinary logs.

## 8. Validating the Authorized Target

A Python automation script must validate its target before starting FFUF.

For this laboratory, define an explicit allowlist:

```python
AUTHORIZED_TARGETS = {
    "http://127.0.0.1:8000"
}
```

Create a validation function:

```python
def validate_target(target: str) -> None:
    if target not in AUTHORIZED_TARGETS:
        raise ValueError(
            "Target is outside the authorized allowlist."
        )
```

This is an exact string comparison.

It is sufficient for the narrowly defined local laboratory, but it is not a complete network-scope validator.

A more advanced implementation may need to consider:

- URL scheme.
- Hostname normalization.
- Port restrictions.
- IPv4 and IPv6 addresses.
- DNS resolution.
- Redirect destinations.
- Approved path prefixes.
- DNS rebinding or address changes.
- Proxy configuration.

Do not automatically follow redirects into a new target scope.

A redirect destination must remain within the authorized assessment boundaries.

## 9. Validating the Wordlist

Create a validation function:

```python
from pathlib import Path

def validate_wordlist(wordlist: Path) -> None:
    if not wordlist.exists():
        raise FileNotFoundError(
            f"Wordlist not found: {wordlist}"
        )

    if not wordlist.is_file():
        raise ValueError(
            "Wordlist path is not a regular file."
        )

    if wordlist.stat().st_size == 0:
        raise ValueError(
            "Wordlist is empty."
        )

    if not wordlist.is_file():
        raise ValueError(
            "Wordlist is not a regular file."
        )
```

The final check is redundant and can be removed in the finished implementation.

The important checks are:

1. The path exists.
2. The path identifies a regular file.
3. The file is not empty.
4. The file can be read.

For readability, you may also test access explicitly:

```python
with wordlist.open("r", encoding="utf-8") as file:
    file.readline()
```

If the file cannot be opened, Python raises an exception.

## 10. Building the Python Automation Tool

Now combine the previous concepts into one application.

Create:

```text
scripts/ffuf_automation.py
```

The program will accept:

```text
--target
--wordlist
```

It will use conservative fixed request settings for this laboratory.

The program will create a unique result directory for each execution.

### 10.1 Complete Implementation

```python
#!/usr/bin/env python3

"""
FFUF Master Academy
Lab 48 - Python Automation

Controlled FFUF execution for an authorized
local training environment.
"""

from __future__ import annotations

import argparse
import hashlib
import json
import logging
import shutil
import subprocess

from datetime import datetime, timezone
from pathlib import Path
from typing import Any


# --------------------------------------------------
# Paths and configuration
# --------------------------------------------------

BASE_DIR = Path(__file__).resolve().parent.parent

RESULTS_DIR = BASE_DIR / "results"
LOGS_DIR = BASE_DIR / "logs"

AUTHORIZED_TARGETS = {
    "http://127.0.0.1:8000"
}

RATE = 5
THREADS = 5

PROCESS_TIMEOUT = 300

MATCH_CODES = "200,204,301,302,307,401,403"


# --------------------------------------------------
# Logging
# --------------------------------------------------

def configure_logging(log_file: Path) -> None:

    log_file.parent.mkdir(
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
                log_file,
                encoding="utf-8"
            ),
            logging.StreamHandler()
        ],
        force=True
    )


# --------------------------------------------------
# Input validation
# --------------------------------------------------

def validate_target(target: str) -> None:

    if target not in AUTHORIZED_TARGETS:
        raise ValueError(
            "Target is outside the authorized allowlist."
        )


def validate_wordlist(wordlist: Path) -> None:

    if not wordlist.exists():
        raise FileNotFoundError(
            f"Wordlist does not exist: {wordlist}"
        )

    if not wordlist.is_file():
        raise ValueError(
            "Wordlist must be a regular file."
        )

    if wordlist.stat().st_size == 0:
        raise ValueError(
            "Wordlist is empty."
        )

    if not wordlist.is_file():
        raise ValueError(
            "Wordlist is not a regular file."
        )

    with wordlist.open("r", encoding="utf-8") as file:
        file.readline()


def validate_dependencies() -> str:

    ffuf_path = shutil.which("ffuf")

    if ffuf_path is None:
        raise RuntimeError(
            "FFUF is not installed or unavailable in PATH."
        )

    return ffuf_path


# --------------------------------------------------
# Filesystem helpers
# --------------------------------------------------

def create_scan_directory() -> tuple[str, Path]:

    timestamp = datetime.now(
        timezone.utc
    ).strftime("%Y%m%d_%H%M%S")

    scan_id = f"lab48_{timestamp}"

    scan_dir = RESULTS_DIR / scan_id

    scan_dir.mkdir(
        parents=True,
        exist_ok=False
    )

    scan_dir.chmod(0o700)

    return scan_id, scan_dir


# --------------------------------------------------
# Hashing
# --------------------------------------------------

def calculate_sha256(file_path: Path) -> str:

    digest = hashlib.sha256()

    with file_path.open("rb") as file:

        for chunk in iter(
            lambda: file.read(8192),
            b""
        ):
            digest.update(chunk)

    return digest.hexdigest()


# --------------------------------------------------
# Metadata
# --------------------------------------------------

def write_metadata(
    metadata_path: Path,
    metadata: dict[str, Any]
) -> None:

    with metadata_path.open(
        "w",
        encoding="utf-8"
    ) as file:

        json.dump(
            metadata,
            file,
            indent=4
        )


# --------------------------------------------------
# FFUF execution
# --------------------------------------------------

def execute_ffuf(
    ffuf_path: str,
    target: str,
    wordlist: Path,
    output_file: Path,
    stdout_file: Path,
    stderr_file: Path
) -> dict[str, Any]:

    command = [
        ffuf_path,
        "-w",
        str(wordlist),
        "-u",
        f"{target}/FUZZ",
        "-rate",
        str(RATE),
        "-t",
        str(THREADS),
        "-mc",
        MATCH_CODES,
        "-of",
        "json",
        "-o",
        str(output_file)
    ]

    logging.info("Starting FFUF process.")
    logging.info("Target: %s", target)
    logging.info("Wordlist: %s", wordlist)
    logging.info("Rate: %s", RATE)
    logging.info("Threads: %s", THREADS)

    started_at = datetime.now(
        timezone.utc
    )

    try:

        result = subprocess.run(
            command,
            capture_output=True,
            text=True,
            timeout=PROCESS_TIMEOUT,
            shell=False,
            check=False
        )

        stdout_file.write_text(
            result.stdout,
            encoding="utf-8"
        )

        stderr_file.write_text(
            result.stderr,
            encoding="utf-8"
        )

        finished_at = datetime.now(
            timezone.utc
        )

        logging.info(
            "FFUF process returned: %s",
            result.returncode
        )

        return {
            "status": (
                "completed"
                if result.returncode == 0
                else "failed"
            ),
            "return_code": result.returncode,
            "started_at": started_at.isoformat(),
            "finished_at": finished_at.isoformat(),
            "stdout_file": str(stdout_file),
            "stderr_file": str(stderr_file),
            "command_arguments": command
        }

    except subprocess.TimeoutExpired as error:

        finished_at = datetime.now(
            timezone.utc
        )

        captured_stdout = error.stdout or ""
        captured_stderr = error.stderr or ""

        if isinstance(captured_stdout, bytes):
            captured_stdout = captured_stdout.decode(
                "utf-8",
                errors="replace"
            )

        if isinstance(captured_stderr, bytes):
            captured_stderr = captured_stderr.decode(
                "utf-8",
                errors="replace"
            )

        stdout_file.write_text(
            captured_stdout,
            encoding="utf-8"
        )

        stderr_file.write_text(
            captured_stderr,
            encoding="utf-8"
        )

        logging.error(
            "FFUF exceeded the configured timeout."
        )

        return {
            "status": "timeout",
            "return_code": None,
            "started_at": started_at.isoformat(),
            "finished_at": finished_at.isoformat(),
            "stdout_file": str(stdout_file),
            "stderr_file": str(stderr_file),
            "error": "Process timeout"
        }


# --------------------------------------------------
# JSON validation
# --------------------------------------------------

def validate_json_output(
    output_file: Path
) -> dict[str, Any]:

    if not output_file.exists():
        raise FileNotFoundError(
            "FFUF JSON output was not created."
        )

    if output_file.stat().st_size == 0:
        raise ValueError(
            "FFUF JSON output is empty."
        )

    with output_file.open(
        "r",
        encoding="utf-8"
    ) as file:

        data = json.load(file)

    if not isinstance(data, dict):
        raise ValueError(
            "Unexpected FFUF JSON root structure."
        )

    results = data.get("results", [])

    if not isinstance(results, list):
        raise ValueError(
            "Unexpected FFUF results structure."
        )

    return {
        "valid": True,
        "result_count": len(results)
    }


# --------------------------------------------------
# Main
# --------------------------------------------------

def main() -> int:

    parser = argparse.ArgumentParser(
        description="Controlled FFUF automation"
    )

    parser.add_argument(
        "--target",
        required=True,
        help="Authorized target URL"
    )

    parser.add_argument(
        "--wordlist",
        required=True,
        help="Path to the wordlist"
    )

    args = parser.parse_args()

    wordlist = Path(
        args.wordlist
    ).expanduser().resolve()

    try:

        validate_target(args.target)

        validate_wordlist(wordlist)

        ffuf_path = validate_dependencies()

        scan_id, scan_dir = create_scan_directory()

        log_file = LOGS_DIR / f"{scan_id}.log"

        configure_logging(log_file)

        output_file = scan_dir / "results.json"

        stdout_file = scan_dir / "stdout.txt"

        stderr_file = scan_dir / "stderr.txt"

        metadata_file = scan_dir / "metadata.json"

        logging.info(
            "Starting scan: %s",
            scan_id
        )

        process_information = execute_ffuf(
            ffuf_path=ffuf_path,
            target=args.target,
            wordlist=wordlist,
            output_file=output_file,
            stdout_file=stdout_file,
            stderr_file=stderr_file
        )

        metadata = {
            "scan_id": scan_id,
            "target": args.target,
            "wordlist": str(wordlist),
            "rate": RATE,
            "threads": THREADS,
            "timeout_seconds": PROCESS_TIMEOUT,
            "ffuf_path": ffuf_path,
            "ffuf_version": None,
            "created_at": datetime.now(
                timezone.utc
            ).isoformat(),
            "process": process_information
        }

        try:

            version_result = subprocess.run(
                [ffuf_path, "-V"],
                capture_output=True,
                text=True,
                timeout=10,
                shell=False,
                check=False
            )

            metadata["ffuf_version"] = (
                version_result.stdout.strip()
                or version_result.stderr.strip()
            )

        except (
            subprocess.TimeoutExpired,
            OSError
        ) as error:

            metadata["ffuf_version_error"] = str(error)

        if process_information["status"] == "completed":

            if process_information["return_code"] != 0:

                metadata["json_validation"] = {
                    "valid": False,
                    "reason": "FFUF returned a non-zero exit code."
                }

            else:

                try:

                    metadata["json_validation"] = validate_json_output(
                        output_file
                    )

                    metadata["sha256"] = calculate_sha256(
                        output_file
                    )

                except (
                    OSError,
                    ValueError,
                    json.JSONDecodeError
                ) as error:

                    metadata["json_validation"] = {
                        "valid": False,
                        "reason": str(error)
                    }

                    logging.error(
                        "JSON validation failed: %s",
                        error
                    )

        else:

            metadata["json_validation"] = {
                "valid": False,
                "reason": "Execution did not complete normally."
            }

        write_metadata(
            metadata_file,
            metadata
        )

        logging.info(
            "Metadata saved: %s",
            metadata_file
        )

        logging.info(
            "Scan directory: %s",
            scan_dir
        )

        if process_information["status"] == "timeout":
            return 2

        if process_information["return_code"] != 0:
            return 3

        if not metadata["json_validation"]["valid"]:
            return 4

        logging.info(
            "Automation completed successfully."
        )

        return 0

    except (
        ValueError,
        FileNotFoundError,
        RuntimeError,
        OSError
    ) as error:

        logging.basicConfig(
            level=logging.ERROR,
            format="%(asctime)s %(levelname)s %(message)s"
        )

        logging.error(
            "Automation failed: %s",
            error
        )

        return 1


if __name__ == "__main__":
    raise SystemExit(main())
```

## 11. Reviewing the Implementation

The script separates responsibilities into functions.

| Function | Responsibility |
|---|---|
| `configure_logging()` | Configures application logging |
| `validate_target()` | Checks the target allowlist |
| `validate_wordlist()` | Validates the input wordlist |
| `validate_dependencies()` | Locates FFUF |
| `create_scan_directory()` | Creates a unique result directory |
| `calculate_sha256()` | Calculates a file hash |
| `write_metadata()` | Writes structured metadata |
| `execute_ffuf()` | Executes the external FFUF process |
| `validate_json_output()` | Validates the JSON result structure |
| `main()` | Coordinates the complete workflow |

### 11.1 Why `shell=False` Is Important

The FFUF command is represented as a list:

```python
command = [
    ffuf_path,
    "-w",
    str(wordlist),
    "-u",
    f"{target}/FUZZ"
]
```

Python passes each element as a separate argument.

No shell command string is interpreted.

This significantly reduces shell-injection risk compared with inserting user-controlled values into a command string executed through a shell.

It does not eliminate every possible input-validation problem. Target validation and filesystem validation are still necessary.

### 11.2 Why Standard Output and Standard Error Are Separate

The program stores:

```text
stdout.txt
stderr.txt
```

This makes it possible to distinguish normal process output from diagnostic information.

FFUF's structured JSON output is stored separately.

The three files serve different purposes:

- `results.json`: Structured FFUF results.
- `stdout.txt`: Captured standard output.
- `stderr.txt`: Captured standard error.

### 11.3 Why Metadata Is Stored as JSON

A JSON metadata file is easier to process programmatically than an unstructured text file.

For example:

```json
{
    "scan_id": "lab48_example",
    "target": "http://127.0.0.1:8000",
    "rate": 5,
    "threads": 5,
    "process": {
        "status": "completed",
        "return_code": 0
    }
}
```

This is an illustrative structure, not a claim about an actual scan.

### 11.4 Important Implementation Considerations

The implementation is a learning example and has limitations that should be understood.

- The target allowlist uses exact string comparison.
- It does not independently enforce redirect scope.
- It does not implement DNS or IP-range validation.
- It uses fixed request settings.
- It does not implement multi-target concurrency.
- It captures process output in memory before writing it to files.
- A large amount of process output could consume significant memory.
- It does not guarantee that every FFUF version produces an identical JSON schema.
- It does not automatically determine whether discovered resources are vulnerabilities.

For larger workflows, consider streaming output, stronger scope validation, and more comprehensive process management.

## 12. Execute the Automation Tool

Save the implementation as:

```text
scripts/ffuf_automation.py
```

Run a syntax check:

```bash
python -m py_compile scripts/ffuf_automation.py
```

Execute the script:

```bash
python scripts/ffuf_automation.py \
    --target "http://127.0.0.1:8000" \
    --wordlist "wordlists/directories.txt"
```

The script should create a unique result directory.

An example directory layout is:

```text
results/
└── lab48_TIMESTAMP/
    ├── results.json
    ├── stdout.txt
    ├── stderr.txt
    └── metadata.json

logs/
└── lab48_TIMESTAMP.log
```

`TIMESTAMP` represents the actual timestamp generated by the script.

Do not assume that a particular result count or endpoint was discovered.

Inspect the files produced by your own execution.

## 13. Inspecting the Generated Results

### 13.1 Read the Metadata

Use:

```bash
cat results/lab48_TIMESTAMP/metadata.json
```

Replace the directory name with the actual generated directory.

The metadata should contain information about:

- Scan identifier.
- Target.
- Wordlist.
- Request rate.
- Thread count.
- Timeout configuration.
- FFUF executable path.
- FFUF version when available.
- Process status.
- Return code.
- JSON validation status.
- Output hash when calculated.

### 13.2 Read the JSON Output

Use:

```bash
python -m json.tool results/lab48_TIMESTAMP/results.json
```

The output can then be inspected manually.

Remember that FFUF JSON output is structured scan data. Do not assume it contains every detail of the raw HTTP response body.

### 13.3 Inspect the Application Log

```bash
cat logs/lab48_TIMESTAMP.log
```

Look for:

- Execution start.
- Target validation.
- Process completion.
- Exit code.
- Output paths.
- Errors.

### 13.4 Verify the SHA-256 Hash

The metadata contains the calculated SHA-256 value.

You can independently calculate it:

```bash
sha256sum results/lab48_TIMESTAMP/results.json
```

Compare the result with the value recorded in metadata.

If the values differ, investigate whether the file was modified after the hash was recorded.

## 14. Error Handling Exercises

A useful automation tool must behave predictably when something goes wrong.

Perform the following tests.

### Test 1 — Missing Target

```bash
python scripts/ffuf_automation.py \
    --wordlist "wordlists/directories.txt"
```

Expected behavior:

- `argparse` reports the missing required argument.
- FFUF is not started.

### Test 2 — Unauthorized Target

```bash
python scripts/ffuf_automation.py \
    --target "http://example.invalid" \
    --wordlist "wordlists/directories.txt"
```

Expected behavior:

- Target validation fails.
- FFUF is not started.

### Test 3 — Missing Wordlist

```bash
python scripts/ffuf_automation.py \
    --target "http://127.0.0.1:8000" \
    --wordlist "wordlists/missing.txt"
```

Expected behavior:

- The missing file is detected.
- The program exits with an error.

### Test 4 — Empty Wordlist

Create:

```bash
touch wordlists/empty.txt
```

Execute:

```bash
python scripts/ffuf_automation.py \
    --target "http://127.0.0.1:8000" \
    --wordlist "wordlists/empty.txt"
```

Expected behavior:

- The empty file is rejected.
- FFUF is not started.

### Test 5 — Missing FFUF Executable

Temporarily test the dependency validation function with an unavailable executable path or a controlled test environment in which FFUF is not available.

Expected behavior:

- The dependency check reports the missing executable.
- The automation does not attempt to run a nonexistent binary.

Restore the normal environment afterward.

### Test 6 — Invalid JSON

Create a file containing malformed JSON:

```text
{"results": [
```

Attempt to parse it using:

```python
import json

with open("invalid.json", "r", encoding="utf-8") as file:
    data = json.load(file)
```

Expected behavior:

- Python raises `json.JSONDecodeError`.
- The error is handled rather than silently ignored.

### Test 7 — Timeout

Use a separate harmless test process that deliberately runs longer than a very short configured timeout.

For example:

```python
import subprocess

try:
    subprocess.run(
        ["python3", "-c", "import time; time.sleep(5)"],
        timeout=1,
        check=False
    )

except subprocess.TimeoutExpired:
    print("Timeout handled successfully.")
```

Expected behavior:

- Python raises `TimeoutExpired`.
- The exception is caught.
- The script continues through its error-handling path.

Do not deliberately overload the training server to test timeout handling.

## 15. Handling Sensitive Information

Automation frequently stores information in multiple places.

Potentially sensitive data may appear in:

- Standard output.
- Standard error.
- JSON results.
- Metadata.
- Application logs.
- Command arguments.
- Environment variables.
- Temporary files.

Never store secrets unnecessarily.

Examples of information that should not be written into ordinary logs include:

- Passwords.
- API keys.
- Session cookies.
- Bearer tokens.
- Private authentication headers.
- Sensitive personal information.

If an assessment requires authenticated requests, use an approved secret-management mechanism and redact sensitive values from evidence intended for distribution.

Also consider whether command-line arguments may be visible to other processes on the system.

Avoid placing long-lived secrets directly in command-line arguments.

## 16. Practical Extensions

After the basic implementation works, consider these improvements.

### Extension 1 — Configurable Rate

Add a `--rate` argument.

Requirements:

- Accept an integer.
- Reject non-numeric input.
- Enforce a conservative maximum.
- Preserve the selected value in metadata.

### Extension 2 — Configurable Threads

Add a `--threads` argument.

Requirements:

- Accept only valid positive integers.
- Apply a maximum permitted value.
- Reject values outside the approved range.

### Extension 3 — Separate Configuration File

Create a JSON configuration file:

```json
{
    "authorized_targets": [
        "http://127.0.0.1:8000"
    ],
    "rate": 5,
    "threads": 5,
    "timeout_seconds": 300
}
```

Load the configuration through Python's `json` module.

Validate every value before using it.

The configuration file must not silently expand the authorized scope.

### Extension 4 — CSV Summary

Use Python's `csv` module to export a simplified result summary.

Possible fields:

- URL.
- Status code.
- Content length.
- Word count.
- Line count.

Check that each field exists before accessing it.

Do not assume every result contains every optional field.

### Extension 5 — Execution History

Create a JSON history file that records:

- Scan ID.
- Target.
- Start time.
- Completion time.
- Process status.
- Result count.
- Output location.

Keep the original FFUF JSON files unchanged.

## 17. Exercises

Complete these exercises independently.

### Exercise 1 — Basic Subprocess Execution

Write a Python script that runs:

```bash
ffuf -V
```

Capture standard output and standard error separately.

Print the return code.

### Exercise 2 — Safe Argument Construction

Create an argument list containing:

- FFUF executable.
- Wordlist.
- Target URL.
- Request rate.
- Thread count.
- Output format.

Explain why using `shell=False` is preferred.

### Exercise 3 — Target Validation

Create a target allowlist containing only:

```text
http://127.0.0.1:8000
```

Write a function that rejects any target not present in the allowlist.

### Exercise 4 — Wordlist Validation

Create a function that checks:

- File existence.
- Regular file type.
- Non-zero file size.
- Readability.

### Exercise 5 — Metadata

Create a JSON metadata file containing:

- Scan identifier.
- Target.
- Wordlist.
- FFUF version.
- Request rate.
- Thread count.
- Start timestamp.
- Completion timestamp.

### Exercise 6 — Timeout Handling

Write a subprocess example that runs a harmless Python command and catches `subprocess.TimeoutExpired`.

Explain why timeout handling is important in automation.

### Exercise 7 — JSON Processing

Load a JSON document and safely extract the `results` list.

Handle:

- Missing file.
- Empty file.
- Malformed JSON.
- Missing `results` field.
- Unexpected data types.

### Exercise 8 — File Integrity

Calculate a SHA-256 hash of a JSON output file.

Recalculate the hash after copying the file and compare the values.

Then modify the copy and observe what happens.

### Exercise 9 — Extend the Automation Tool

Add configurable rate and thread arguments to the main application.

Validate both values before starting FFUF.

Keep the authorized target allowlist unchanged.

### Exercise 10 — Failure Reporting

Modify the application so that a failed process produces a structured failure record.

Include:

- Failure type.
- Return code when available.
- Timestamp.
- Standard output path.
- Standard error path.
- Target.
- Wordlist.

Do not discard failed execution records.

## 18. Knowledge Check

**Question 1**

Which approach is generally recommended when executing FFUF through Python?

A. Build a shell command string and execute it with `eval`.

B. Use an argument list with `shell=False`.

C. Insert all user input directly into a shell string.

D. Disable all process error handling.

**Question 2**

What does `capture_output=True` do?

A. Captures standard output and standard error.

B. Saves FFUF JSON automatically.

C. Calculates a SHA-256 hash.

D. Enables concurrent execution.

**Question 3**

Which property contains the process exit code?

A. `result.stdout`

B. `result.stderr`

C. `result.returncode`

D. `result.args[0]`

**Question 4**

What happens when a subprocess exceeds its configured timeout?

A. Python automatically increases the timeout.

B. Python raises `subprocess.TimeoutExpired`.

C. The process is always considered successful.

D. The output is automatically converted into JSON.

**Question 5**

What is the primary purpose of `pathlib`?

A. HTTP request generation.

B. Filesystem path management.

C. JSON schema validation.

D. Process termination.

**Question 6**

Why should the original FFUF JSON output remain unchanged?

A. It preserves the original evidence for later analysis.

B. It automatically improves scan accuracy.

C. It increases the request rate.

D. It removes duplicate results.

**Question 7**

Does a valid JSON document guarantee that its contents represent verified vulnerabilities?

A. Yes.

B. No.

**Question 8**

Why should secrets be excluded from ordinary application logs?

A. They increase JSON file size.

B. They may expose sensitive authentication or access information.

C. They prevent Python from executing.

D. They change the HTTP status code.

## 19. Completion Checklist

- [ ] I understand Python's `subprocess` module.
- [ ] I can execute FFUF through `subprocess.run()`.
- [ ] I understand argument lists.
- [ ] I understand why `shell=False` is preferred.
- [ ] I can capture standard output and standard error.
- [ ] I can inspect process return codes.
- [ ] I can handle subprocess timeouts.
- [ ] I can use `pathlib` for file management.
- [ ] I can read and write JSON.
- [ ] I can record UTC timestamps.
- [ ] I can calculate SHA-256 hashes.
- [ ] I can build a command-line interface with `argparse`.
- [ ] I can configure structured logging.
- [ ] I can validate authorized targets.
- [ ] I can validate wordlists.
- [ ] I can handle malformed JSON.
- [ ] I can preserve execution metadata.
- [ ] I can distinguish process success from assessment validity.
- [ ] I can protect sensitive information.
- [ ] I can build a reusable Python FFUF automation tool.

## 20. Key Takeaways

Python provides a flexible foundation for structured FFUF automation.

A reliable implementation should:

1. Validate all external input.
2. Enforce authorized target scope.
3. Execute FFUF through a safe argument list.
4. Keep `shell=False` when shell interpretation is unnecessary.
5. Capture standard output and standard error.
6. Handle timeouts and return codes.
7. Preserve original JSON output.
8. Record metadata and timestamps.
9. Calculate hashes for evidence integrity.
10. Protect sensitive information.

Automation should make an authorized assessment easier to reproduce and review, not remove the need for human judgment.

## 21. Next Lab

**Lab 49 — Bulk Fuzzing Workflows**

In the next laboratory, you will combine automation concepts to manage multiple authorized targets through a controlled workflow.

You will explore:

- Target inventories.
- Per-target configuration.
- Sequential execution.
- Bounded concurrency.
- Aggregate request impact.
- Per-target logging.
- Failure isolation.
- Resumable workflows.
- Scope validation.

The objective is to manage multiple approved assessment targets without turning automation into uncontrolled mass scanning.

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 48 — Python Automation<br>
  <em>Learn. Practice. Automate. Improve.</em>
</p>