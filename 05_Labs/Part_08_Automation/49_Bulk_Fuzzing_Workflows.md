# Lab 49 — Bulk Fuzzing Workflows

## 1. Introduction

Running FFUF against a single authorized target is relatively straightforward. You validate the target, select a wordlist, configure request limits, execute the scan, and preserve the results.

Managing multiple targets introduces additional complexity.

A multi-target workflow must account for:

- Target authorization.
- Scope validation.
- Target-specific configuration.
- Execution order.
- Request-rate limits.
- Aggregate request impact.
- Failure isolation.
- Logging and evidence preservation.
- Interrupted execution.
- Resuming incomplete assessments.

Without these controls, automation can accidentally expand beyond the authorized scope or generate more traffic than intended.

In this laboratory, you will build a controlled multi-target fuzzing workflow using Python.

The practical implementation will use the academy's authorized local training server:

```text
http://127.0.0.1:8000
```

The workflow will demonstrate inventory management and per-target execution without inventing additional local targets.

Placeholder entries will be used to demonstrate how an inventory can represent other authorized environments. They will remain inactive and will not be executed.

The objective is not indiscriminate bulk scanning.

The objective is to manage multiple explicitly authorized assessment targets in a predictable, auditable, and controlled manner.

## 2. Learning Objectives

After completing this laboratory, you should be able to:

- Understand multi-target fuzzing architecture.
- Create a structured target inventory.
- Separate target definitions from execution logic.
- Validate every target against an explicit allowlist.
- Maintain per-target configuration.
- Execute targets sequentially.
- Understand bounded concurrency.
- Calculate aggregate request-rate impact.
- Preserve individual target results.
- Isolate failures.
- Record execution status.
- Resume incomplete workflows safely.
- Detect scope changes.
- Handle redirects and DNS changes cautiously.
- Generate a consolidated execution summary.

## 3. Prerequisites

Complete the following laboratories first:

- Lab 43 — FFUF Logging and Auditing.
- Lab 45 — Rate Limiting and Request Impact.
- Lab 46 — Responsible Fuzzing.
- Lab 47 — Bash Automation.
- Lab 48 — Python Automation.

You should understand:

- Python functions.
- Python dictionaries and lists.
- JSON file processing.
- `subprocess.run()`.
- Process return codes.
- Timeout handling.
- File and directory management.
- FFUF request-rate configuration.
- Target allowlists.
- Execution metadata.

## 4. Lab Environment

### 4.1 Required Tools

Verify the required tools:

```bash
python3 --version
ffuf -V
```

The practical workflow uses:

```text
http://127.0.0.1:8000
```

This is the only active local target in this laboratory.

Do not invent additional local targets or assume that other services are running.

### 4.2 Workspace Structure

Create a dedicated directory:

```bash
mkdir -p ~/ffuf-academy/automation/lab49
cd ~/ffuf-academy/automation/lab49
```

Create the following structure:

```text
lab49/
├── scripts/
│   └── bulk_fuzz.py
├── config/
│   └── targets.json
├── wordlists/
│   └── directories.txt
├── results/
│   ├── targets/
│   └── summary/
└── logs/
```

Create the directories:

```bash
mkdir -p scripts config wordlists
mkdir -p results/targets results/summary logs
```

Copy the existing directory wordlist from your academy workspace:

```bash
cp /path/to/directories.txt wordlists/directories.txt
```

Replace the example source path with the actual location of your wordlist.

Verify it:

```bash
test -s wordlists/directories.txt && echo "Wordlist is ready"
```

## 5. Understanding Multi-Target Fuzzing

A single-target workflow generally looks like this:

```text
Target
  |
  v
Validation
  |
  v
FFUF Configuration
  |
  v
Execution
  |
  v
Results
```

A multi-target workflow adds an inventory and a coordination layer:

```text
Target Inventory
       |
       v
Inventory Validation
       |
       v
Authorization Validation
       |
       v
Per-Target Configuration
       |
       v
Execution Scheduler
       |
       v
Target Execution
       |
       v
Individual Results
       |
       v
Consolidated Summary
```

The scheduler determines when each target is processed.

The execution component handles one target at a time or uses an explicitly approved concurrency limit.

The results component preserves each target's output independently.

## 6. Target Inventory Design

A target inventory is a structured description of the targets that an assessment is allowed to process.

It should not be an unrestricted list of URLs.

A useful inventory can contain:

- Target identifier.
- Target URL.
- Wordlist.
- Request rate.
- Thread count.
- Execution timeout.
- Authorization status.
- Enabled or disabled status.
- Assessment notes.

### 6.1 Create the Inventory

Create:

```text
config/targets.json
```

Use the following example:

```json
{
    "assessment": {
        "name": "FFUF Master Academy Lab 49",
        "execution_mode": "sequential"
    },
    "targets": [
        {
            "id": "local-training",
            "url": "http://127.0.0.1:8000",
            "wordlist": "wordlists/directories.txt",
            "rate": 5,
            "threads": 5,
            "timeout_seconds": 300,
            "enabled": true,
            "authorized": true,
            "notes": "Academy local training server"
        },
        {
            "id": "placeholder-staging",
            "url": "https://staging.example.invalid",
            "wordlist": "wordlists/directories.txt",
            "rate": 2,
            "threads": 2,
            "timeout_seconds": 120,
            "enabled": false,
            "authorized": false,
            "notes": "Inactive example; requires separate authorization"
        },
        {
            "id": "placeholder-development",
            "url": "https://development.example.invalid",
            "wordlist": "wordlists/directories.txt",
            "rate": 2,
            "threads": 2,
            "timeout_seconds": 120,
            "enabled": false,
            "authorized": false,
            "notes": "Inactive example; requires separate authorization"
        }
    ]
}
```

The `.invalid` domain is a reserved example namespace.

The two placeholder entries are documentation examples only.

They are disabled and unauthorized. They must not be executed.

Only `local-training` is active.

### 6.2 Why Use an Explicit `enabled` Field?

An inventory may contain targets that are documented but not currently approved for execution.

The `enabled` field controls whether a target is considered for processing.

However, `enabled: true` does not independently establish authorization.

The workflow must validate both:

```text
enabled = true
authorized = true
```

It must also validate the target against a separate authorization allowlist.

### 6.3 Why Use Target Identifiers?

A target identifier provides a stable name for its results.

For example:

```text
local-training
```

This is easier to reference than a long URL.

It also helps organize:

- Result directories.
- Execution logs.
- Metadata.
- Failure records.
- Consolidated reports.

Target identifiers should be unique and restricted to a safe character set.

## 7. Scope Validation

The most important requirement in a bulk workflow is ensuring that every target remains within the authorized scope.

A target inventory must never be treated as proof of authorization by itself.

### 7.1 Separate Authorization from Inventory

Create an explicit allowlist in the automation program:

```python
AUTHORIZED_TARGETS = {
    "local-training": "http://127.0.0.1:8000"
}
```

This establishes the only target that the practical implementation can execute.

The inventory may contain additional entries, but they will not pass the allowlist check.

### 7.2 Exact Target Validation

Example:

```python
def validate_target(target_id: str, target_url: str) -> None:

    authorized_url = AUTHORIZED_TARGETS.get(target_id)

    if authorized_url is None:
        raise ValueError(
            f"Target ID is not authorized: {target_id}"
        )

    if target_url != authorized_url:
        raise ValueError(
            f"Target URL does not match authorization: {target_id}"
        )
```

This checks both the identifier and the URL.

It prevents an inventory entry from changing the URL while keeping the same target identifier.

### 7.3 Validate Target Identifiers

A target identifier should not be allowed to create arbitrary filesystem paths.

Example:

```python
import re

def validate_target_id(target_id: str) -> None:

    if not re.fullmatch(
        r"[a-zA-Z0-9_-]+",
        target_id
    ):
        raise ValueError(
            "Invalid target identifier."
        )
```

This prevents path-like identifiers such as:

```text
../../other-directory
```

The same principle applies to generated filenames and output paths.

### 7.4 Redirects and Scope Changes

An approved starting URL does not automatically authorize every destination reached during execution.

For example, an application might return a redirect to another hostname.

The automation must not interpret that redirect as permission to test the destination.

Consider:

- HTTP redirects.
- DNS resolution changes.
- Different IP addresses.
- Alternate ports.
- Reverse proxies.
- Proxy configuration.
- IPv4 and IPv6 differences.

Do not automatically expand the target inventory based on redirects or discovered links.

If the destination changes, pause the assessment and validate the new scope.

## 8. Per-Target Configuration

Different targets may have different operational requirements.

A staging environment may allow a lower request rate than a dedicated test environment.

A large application may require a different timeout than a small training server.

For this reason, avoid hardcoding one global configuration for every target.

Example:

```json
{
    "id": "local-training",
    "url": "http://127.0.0.1:8000",
    "rate": 5,
    "threads": 5,
    "timeout_seconds": 300
}
```

Each value should be validated before execution.

### 8.1 Numeric Validation

Example:

```python
def validate_numeric_settings(target: dict) -> None:

    rate = target.get("rate")
    threads = target.get("threads")
    timeout = target.get("timeout_seconds")

    if not isinstance(rate, int) or isinstance(rate, bool):
        raise ValueError("Rate must be an integer.")

    if not isinstance(threads, int) or isinstance(threads, bool):
        raise ValueError("Threads must be an integer.")

    if not isinstance(timeout, int) or isinstance(timeout, bool):
        raise ValueError("Timeout must be an integer.")

    if not 1 <= rate <= 10:
        raise ValueError("Rate exceeds the laboratory limit.")

    if not 1 <= threads <= 5:
        raise ValueError("Thread count exceeds the laboratory limit.")

    if not 1 <= timeout <= 300:
        raise ValueError("Timeout is outside the laboratory range.")
```

These are conservative laboratory limits, not universal FFUF recommendations.

A real assessment must follow its documented constraints.

### 8.2 Wordlist Validation

Validate the wordlist path separately.

Do not assume that a path in a JSON file is safe.

For example:

```python
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent.parent

def resolve_wordlist(relative_path: str) -> Path:

    candidate = (
        BASE_DIR / relative_path
    ).resolve()

    if not candidate.is_relative_to(BASE_DIR):
        raise ValueError(
            "Wordlist path escapes the workspace."
        )

    if not candidate.is_file():
        raise FileNotFoundError(
            f"Wordlist not found: {candidate}"
        )

    if candidate.stat().st_size == 0:
        raise ValueError(
            "Wordlist is empty."
        )

    return candidate
```

The `is_relative_to()` method is available in modern Python versions.

For older Python versions, use an equivalent resolved-path containment check.

## 9. Sequential Execution

The safest starting point for a multi-target workflow is sequential execution.

Only one target is processed at a time.

Example:

```python
for target in targets:
    execute_target(target)
```

This offers several advantages:

- Easier resource management.
- Simpler logging.
- Clear execution order.
- Easier failure isolation.
- Lower aggregate request pressure.
- Easier debugging.

Sequential execution does not mean the application receives only one HTTP request at a time.

FFUF itself may issue multiple concurrent requests according to its thread configuration.

### 9.1 Example Execution Order

For the academy inventory:

```text
1. Load inventory
2. Validate inventory structure
3. Select enabled targets
4. Validate authorization
5. Validate target configuration
6. Execute local-training
7. Preserve its results
8. Record completion status
9. Generate summary
```

The disabled placeholders are skipped.

They are never passed to FFUF.

## 10. Understanding Aggregate Request Impact

A critical issue in bulk fuzzing is aggregate request activity.

Suppose an assessment runs multiple targets simultaneously.

Each FFUF process may have its own request-rate configuration.

The combined request activity can be substantially greater than the rate configured for one process.

For example, consider three hypothetical authorized targets:

| Target | Configured Rate |
|---|---:|
| Target A | 5 requests/second |
| Target B | 5 requests/second |
| Target C | 5 requests/second |
| Total | Up to approximately 15 requests/second |

This is an illustrative configuration calculation, not an actual scan result.

If these processes run simultaneously, the aggregate configured request rate is approximately the sum of their individual rate settings.

Actual observed traffic may differ because of scheduling, network behavior, response delays, and tool implementation.

### 10.1 Sequential Versus Concurrent Execution

| Property | Sequential | Concurrent |
|---|---|---|
| Execution | One target at a time | Multiple targets at once |
| Resource usage | Easier to control | Higher potential usage |
| Aggregate traffic | Easier to reason about | Requires coordination |
| Failure isolation | Simpler | More complex |
| Logging | Straightforward | Requires careful separation |
| Scheduling | Simple | Requires worker management |

Start with sequential execution.

Do not introduce concurrency merely because the workflow can support it.

### 10.2 Request Rate and Thread Count

FFUF exposes separate controls:

```bash
-rate 5
-t 5
```

`-rate` controls the configured request rate.

`-t` controls the number of concurrent threads.

These values are not interchangeable.

Increasing thread count does not automatically mean that the configured request-rate limit should increase.

### 10.3 Aggregate Limits

A multi-target coordinator should enforce an overall operational policy.

For example:

```text
Maximum active FFUF processes: 1
Maximum rate per process: 5
Maximum threads per process: 5
```

This laboratory uses sequential execution, so there is only one active FFUF process at a time.

If bounded concurrency is introduced later, the aggregate limit must be recalculated and enforced.

Independent per-target limits are not a substitute for an overall assessment limit.

## 11. Failure Isolation

One target failing should not automatically erase the results of every other target.

For example:

```text
Target A: Completed
Target B: Failed
Target C: Completed
```

A coordinator should preserve each result independently.

However, failure isolation must not become a mechanism for ignoring serious operational problems.

Stop the entire workflow when:

- Authorization becomes uncertain.
- A scope violation is detected.
- A serious operational impact occurs.
- The assessment contact requests suspension.
- A shared infrastructure problem makes further execution unsafe.

A recoverable target-specific error may be recorded while processing continues, but only when the assessment rules permit it.

### 11.1 Example Failure Record

```json
{
    "target_id": "example-target",
    "status": "failed",
    "return_code": 1,
    "error": "Illustrative execution failure",
    "timestamp": "2026-01-01T12:00:00+00:00"
}
```

This is a schema example only.

It is not a record from an actual execution.

## 12. Result Isolation

Never combine every target's output into one undifferentiated file.

Each target should have its own result directory.

Recommended structure:

```text
results/
└── targets/
    └── local-training/
        └── scan_TIMESTAMP/
            ├── results.json
            ├── stdout.txt
            ├── stderr.txt
            ├── metadata.json
            └── results.sha256
```

The target identifier separates the assessment records.

The scan identifier distinguishes repeated executions against the same target.

### 12.1 Why Preserve Individual Results?

Individual result directories provide:

- Clear provenance.
- Easier debugging.
- Independent integrity checks.
- Easier manual verification.
- Per-target reporting.
- Better failure investigation.

A consolidated summary should reference these original files rather than replacing them.

## 13. Resumable Workflows

Long-running workflows may be interrupted.

Possible causes include:

- System shutdown.
- Process termination.
- Network interruption.
- Tool failure.
- Manual cancellation.
- Timeout.
- Assessment suspension.

A resumable workflow should record the execution state.

Example states:

| State | Meaning |
|---|---|
| `pending` | Not started |
| `running` | Execution currently active |
| `completed` | Execution completed successfully |
| `failed` | Execution failed |
| `timeout` | Execution exceeded its timeout |
| `skipped` | Not selected for execution |
| `stopped` | Suspended or terminated by an operational decision |

### 13.1 Why Not Automatically Resume Every Failure?

A failed execution may indicate a serious problem.

Automatically restarting it without review can:

- Repeat harmful traffic.
- Ignore a scope change.
- Exceed operational limits.
- Duplicate assessment activity.
- Hide an unresolved application failure.

A resume operation should first inspect the previous execution record.

### 13.2 Safe Resume Conditions

Before resuming, verify:

1. The authorization remains valid.
2. The target URL has not changed.
3. The target remains within scope.
4. The previous execution state is understood.
5. The request limits remain approved.
6. The application is safe to test.
7. The previous evidence is preserved.

Do not overwrite an earlier result directory when resuming.

Create a new execution identifier and link it to the previous attempt.

## 14. Building the Bulk Fuzzing Coordinator

Now build a Python coordinator that:

- Loads the inventory.
- Validates its structure.
- Selects enabled targets.
- Checks authorization.
- Validates per-target settings.
- Executes targets sequentially.
- Stores individual results.
- Records failures.
- Generates a summary.

Create:

```text
scripts/bulk_fuzz.py
```

### 14.1 Complete Implementation

```python
#!/usr/bin/env python3

"""
FFUF Master Academy
Lab 49 - Bulk Fuzzing Workflows

Controlled sequential execution for explicitly
authorized assessment targets.

Only the academy's local training target is enabled.
"""

from __future__ import annotations

import argparse
import hashlib
import json
import logging
import re
import shutil
import subprocess

from datetime import datetime, timezone
from pathlib import Path
from typing import Any


# --------------------------------------------------
# Paths
# --------------------------------------------------

BASE_DIR = Path(__file__).resolve().parent.parent

DEFAULT_INVENTORY = BASE_DIR / "config" / "targets.json"

RESULTS_DIR = BASE_DIR / "results" / "targets"

SUMMARY_DIR = BASE_DIR / "results" / "summary"

LOG_DIR = BASE_DIR / "logs"


# --------------------------------------------------
# Authorization
# --------------------------------------------------

AUTHORIZED_TARGETS = {
    "local-training": "http://127.0.0.1:8000"
}


# --------------------------------------------------
# Laboratory limits
# --------------------------------------------------

MAX_RATE = 10
MAX_THREADS = 5
MAX_TIMEOUT = 300

EXECUTION_MODE = "sequential"


# --------------------------------------------------
# Helpers
# --------------------------------------------------

def utc_now() -> str:

    return datetime.now(
        timezone.utc
    ).isoformat()


def safe_target_id(target_id: str) -> None:

    if not re.fullmatch(
        r"[a-zA-Z0-9_-]+",
        target_id
    ):
        raise ValueError(
            f"Invalid target identifier: {target_id}"
        )


def configure_logging() -> None:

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
                LOG_DIR / "bulk_fuzz.log",
                encoding="utf-8"
            ),
            logging.StreamHandler()
        ],
        force=True
    )


# --------------------------------------------------
# Inventory
# --------------------------------------------------

def load_inventory(path: Path) -> dict[str, Any]:

    if not path.is_file():
        raise FileNotFoundError(
            f"Inventory not found: {path}"
        )

    with path.open(
        "r",
        encoding="utf-8"
    ) as file:

        inventory = json.load(file)

    if not isinstance(inventory, dict):
        raise ValueError(
            "Inventory root must be a JSON object."
        )

    targets = inventory.get("targets")

    if not isinstance(targets, list):
        raise ValueError(
            "Inventory must contain a targets list."
        )

    return inventory


# --------------------------------------------------
# Validation
# --------------------------------------------------

def validate_target(target: dict[str, Any]) -> None:

    target_id = target.get("id")
    target_url = target.get("url")

    if not isinstance(target_id, str):
        raise ValueError(
            "Target ID must be a string."
        )

    safe_target_id(target_id)

    if not isinstance(target_url, str):
        raise ValueError(
            "Target URL must be a string."
        )

    authorized_url = AUTHORIZED_TARGETS.get(
        target_id
    )

    if authorized_url is None:
        raise ValueError(
            f"Target ID is not authorized: {target_id}"
        )

    if target_url != authorized_url:
        raise ValueError(
            f"Target URL does not match authorization: {target_id}"
        )

    if target.get("authorized") is not True:
        raise ValueError(
            f"Target is not marked as authorized: {target_id}"
        )


def validate_settings(target: dict[str, Any]) -> None:

    rate = target.get("rate")
    threads = target.get("threads")
    timeout = target.get("timeout_seconds")

    for name, value in (
        ("rate", rate),
        ("threads", threads),
        ("timeout_seconds", timeout)
    ):

        if not isinstance(value, int) or isinstance(value, bool):
            raise ValueError(
                f"{name} must be an integer."
            )

    if not 1 <= rate <= MAX_RATE:
        raise ValueError(
            "Rate exceeds laboratory limits."
        )

    if not 1 <= threads <= MAX_THREADS:
        raise ValueError(
            "Thread count exceeds laboratory limits."
        )

    if not 1 <= timeout <= MAX_TIMEOUT:
        raise ValueError(
            "Timeout exceeds laboratory limits."
        )


def resolve_wordlist(relative_path: str) -> Path:

    if not isinstance(relative_path, str):
        raise ValueError(
            "Wordlist path must be a string."
        )

    candidate = (
        BASE_DIR / relative_path
    ).resolve()

    if not candidate.is_relative_to(BASE_DIR):
        raise ValueError(
            "Wordlist path escapes the workspace."
        )

    if not candidate.is_file():
        raise FileNotFoundError(
            f"Wordlist does not exist: {candidate}"
        )

    if candidate.stat().st_size == 0:
        raise ValueError(
            "Wordlist is empty."
        )

    return candidate


# --------------------------------------------------
# Hashing
# --------------------------------------------------

def calculate_sha256(path: Path) -> str:

    digest = hashlib.sha256()

    with path.open("rb") as file:

        for chunk in iter(
            lambda: file.read(8192),
            b""
        ):
            digest.update(chunk)

    return digest.hexdigest()


# --------------------------------------------------
# Target execution
# --------------------------------------------------

def execute_target(
    target: dict[str, Any],
    ffuf_path: str
) -> dict[str, Any]:

    target_id = target["id"]

    target_url = target["url"]

    wordlist = resolve_wordlist(
        target["wordlist"]
    )

    rate = target["rate"]

    threads = target["threads"]

    timeout = target["timeout_seconds"]

    timestamp = datetime.now(
        timezone.utc
    ).strftime("%Y%m%d_%H%M%S")

    scan_id = f"{target_id}_{timestamp}"

    scan_dir = (
        RESULTS_DIR
        / target_id
        / scan_id
    )

    scan_dir.mkdir(
        parents=True,
        exist_ok=False
    )

    scan_dir.chmod(0o700)

    output_file = scan_dir / "results.json"

    stdout_file = scan_dir / "stdout.txt"

    stderr_file = scan_dir / "stderr.txt"

    metadata_file = scan_dir / "metadata.json"

    command = [
        ffuf_path,
        "-w",
        str(wordlist),
        "-u",
        f"{target_url}/FUZZ",
        "-rate",
        str(rate),
        "-t",
        str(threads),
        "-mc",
        "200,204,301,302,307,401,403",
        "-of",
        "json",
        "-o",
        str(output_file)
    ]

    started_at = utc_now()

    logging.info(
        "Starting target: %s",
        target_id
    )

    try:

        result = subprocess.run(
            command,
            capture_output=True,
            text=True,
            timeout=timeout,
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

        if result.returncode == 0:
            status = "completed"
        else:
            status = "failed"

        return_code = result.returncode

        error = None

    except subprocess.TimeoutExpired as exception:

        stdout_data = exception.stdout or ""
        stderr_data = exception.stderr or ""

        if isinstance(stdout_data, bytes):
            stdout_data = stdout_data.decode(
                "utf-8",
                errors="replace"
            )

        if isinstance(stderr_data, bytes):
            stderr_data = stderr_data.decode(
                "utf-8",
                errors="replace"
            )

        stdout_file.write_text(
            stdout_data,
            encoding="utf-8"
        )

        stderr_file.write_text(
            stderr_data,
            encoding="utf-8"
        )

        status = "timeout"

        return_code = None

        error = "Execution exceeded the configured timeout."

    except OSError as exception:

        stdout_file.write_text(
            "",
            encoding="utf-8"
        )

        stderr_file.write_text(
            str(exception),
            encoding="utf-8"
        )

        status = "failed"

        return_code = None

        error = str(exception)

    finished_at = utc_now()

    metadata = {
        "scan_id": scan_id,
        "target_id": target_id,
        "target": target_url,
        "wordlist": str(wordlist),
        "rate": rate,
        "threads": threads,
        "timeout_seconds": timeout,
        "execution_mode": EXECUTION_MODE,
        "started_at": started_at,
        "finished_at": finished_at,
        "status": status,
        "return_code": return_code,
        "error": error,
        "command_arguments": command,
        "output_file": str(output_file),
        "stdout_file": str(stdout_file),
        "stderr_file": str(stderr_file)
    }

    if output_file.is_file():

        metadata["sha256"] = calculate_sha256(
            output_file
        )

    with metadata_file.open(
        "w",
        encoding="utf-8"
    ) as file:

        json.dump(
            metadata,
            file,
            indent=4
        )

    logging.info(
        "Target %s finished with status: %s",
        target_id,
        status
    )

    return metadata


# --------------------------------------------------
# Summary
# --------------------------------------------------

def write_summary(
    assessment_name: str,
    records: list[dict[str, Any]]
) -> Path:

    SUMMARY_DIR.mkdir(
        parents=True,
        exist_ok=True
    )

    timestamp = datetime.now(
        timezone.utc
    ).strftime("%Y%m%d_%H%M%S")

    summary_file = (
        SUMMARY_DIR
        / f"bulk_summary_{timestamp}.json"
    )

    summary = {
        "assessment": assessment_name,
        "created_at": utc_now(),
        "execution_mode": EXECUTION_MODE,
        "total_targets": len(records),
        "completed": sum(
            record["status"] == "completed"
            for record in records
        ),
        "failed": sum(
            record["status"] == "failed"
            for record in records
        ),
        "timeouts": sum(
            record["status"] == "timeout"
            for record in records
        ),
        "targets": records
    }

    with summary_file.open(
        "w",
        encoding="utf-8"
    ) as file:

        json.dump(
            summary,
            file,
            indent=4
        )

    return summary_file


# --------------------------------------------------
# Main coordinator
# --------------------------------------------------

def main() -> int:

    parser = argparse.ArgumentParser(
        description="Controlled multi-target FFUF workflow"
    )

    parser.add_argument(
        "--inventory",
        default=str(DEFAULT_INVENTORY)
    )

    args = parser.parse_args()

    try:

        inventory_path = Path(
            args.inventory
        ).expanduser().resolve()

        inventory = load_inventory(
            inventory_path
        )

        configure_logging()

        ffuf_path = shutil.which("ffuf")

        if ffuf_path is None:
            raise RuntimeError(
                "FFUF is unavailable in PATH."
            )

        assessment = inventory.get(
            "assessment",
            {}
        )

        assessment_name = assessment.get(
            "name",
            "Unnamed assessment"
        )

        execution_mode = assessment.get(
            "execution_mode"
        )

        if execution_mode != "sequential":
            raise ValueError(
                "This laboratory implementation supports sequential execution only."
            )

        targets = inventory["targets"]

        records = []

        logging.info(
            "Starting assessment: %s",
            assessment_name
        )

        for target in targets:

            if not isinstance(target, dict):

                logging.error(
                    "Invalid target entry; skipping."
                )

                continue

            if target.get("enabled") is not True:

                logging.info(
                    "Skipping disabled target: %s",
                    target.get("id", "unknown")
                )

                continue

            try:

                validate_target(target)

                validate_settings(target)

                record = execute_target(
                    target,
                    ffuf_path
                )

                records.append(record)

                if record["status"] != "completed":

                    logging.warning(
                        "Target did not complete normally: %s",
                        target["id"]
                    )

            except (
                ValueError,
                FileNotFoundError,
                OSError
            ) as exception:

                failure_record = {
                    "target_id": target.get(
                        "id",
                        "unknown"
                    ),
                    "target": target.get(
                        "url"
                    ),
                    "status": "failed",
                    "return_code": None,
                    "error": str(exception),
                    "timestamp": utc_now()
                }

                records.append(
                    failure_record
                )

                logging.error(
                    "Target validation or execution failed: %s",
                    exception
                )

        summary_file = write_summary(
            assessment_name,
            records
        )

        logging.info(
            "Assessment summary: %s",
            summary_file
        )

        if any(
            record["status"] != "completed"
            for record in records
        ):
            return 1

        return 0

    except (
        ValueError,
        FileNotFoundError,
        RuntimeError,
        OSError,
        json.JSONDecodeError
    ) as exception:

        logging.basicConfig(
            level=logging.ERROR,
            format="%(asctime)s %(levelname)s %(message)s"
        )

        logging.error(
            "Bulk workflow failed: %s",
            exception
        )

        return 2


if __name__ == "__main__":
    raise SystemExit(main())
```

## 15. Reviewing the Coordinator

The implementation is separated into several components.

| Component | Responsibility |
|---|---|
| Inventory loader | Reads the target inventory |
| Target validator | Checks target identifiers and authorization |
| Configuration validator | Checks rate, threads, and timeout |
| Wordlist resolver | Validates workspace paths |
| Target executor | Runs FFUF for one target |
| Hashing function | Calculates output integrity hashes |
| Summary generator | Creates a consolidated execution record |
| Main coordinator | Controls the execution sequence |

### 15.1 Why Is Execution Sequential?

The coordinator explicitly requires:

```json
"execution_mode": "sequential"
```

It rejects other execution modes.

This prevents the inventory from requesting concurrent execution that the implementation does not support.

The workflow processes only one target at a time.

FFUF's own thread configuration still applies to each individual process.

### 15.2 Why Are Disabled Targets Skipped?

The inventory contains inactive placeholders.

The coordinator checks:

```python
if target.get("enabled") is not True:
    continue
```

This prevents disabled examples from being executed.

Authorization is checked separately for enabled targets.

### 15.3 Why Are Results Separated?

Each target receives its own result directory.

For example:

```text
results/targets/local-training/
```

This preserves the relationship between:

- Target.
- Execution.
- JSON output.
- Process logs.
- Metadata.
- SHA-256 hash.

### 15.4 Why Is There a Consolidated Summary?

A summary provides an overview of the complete workflow.

It can answer:

- How many targets were selected?
- How many completed?
- How many failed?
- How many timed out?
- Where are the individual records?

The summary does not replace individual result files.

## 16. Important Limitations of the Example

This implementation is designed for a controlled educational environment.

It is not a complete production assessment scheduler.

Known limitations include:

- Only one authorized target is configured.
- The implementation supports sequential execution only.
- It does not implement a global distributed rate limiter.
- It does not validate DNS resolution changes.
- It does not independently enforce redirect restrictions.
- It does not automatically retry failed targets.
- It does not automatically resume interrupted scans.
- It does not implement a persistent transactional job queue.
- It does not provide cross-process locking.
- It does not perform comprehensive JSON schema validation.
- It does not automatically determine whether a discovered endpoint is vulnerable.

The coordinator also treats an inventory validation failure as a failed target record and continues processing other entries.

That behavior is appropriate only for recoverable target-specific validation failures under the laboratory's execution policy.

For a real assessment, scope violations and serious operational concerns should trigger a workflow-wide stop rather than being treated as ordinary isolated failures.

## 17. Executing the Workflow

### 17.1 Check Python Syntax

Run:

```bash
python3 -m py_compile scripts/bulk_fuzz.py
```

Correct any syntax errors before execution.

### 17.2 Inspect the Inventory

```bash
python3 -m json.tool config/targets.json
```

Verify that:

- `local-training` is enabled.
- `local-training` is authorized.
- The URL matches the allowlist.
- Both placeholder entries are disabled.
- Both placeholder entries are unauthorized.
- Request limits are within the laboratory range.
- The wordlist path is valid.

### 17.3 Execute the Coordinator

Run:

```bash
python3 scripts/bulk_fuzz.py
```

The coordinator should:

1. Load the inventory.
2. Validate its structure.
3. Locate FFUF.
4. Skip disabled targets.
5. Validate the active target.
6. Validate its configuration.
7. Execute the local target.
8. Preserve individual results.
9. Generate a consolidated summary.

The workflow should never execute the disabled placeholder entries.

### 17.4 Inspect the Results

List generated files:

```bash
find results -maxdepth 5 -type f
```

Inspect the summary:

```bash
find results/summary -type f
```

Use the actual generated summary filename:

```bash
python3 -m json.tool results/summary/bulk_summary_TIMESTAMP.json
```

Inspect the individual target metadata:

```bash
find results/targets/local-training -name metadata.json
```

Do not invent or assume scan results. Review the files created by your actual execution.

## 18. Testing Inventory Validation

The following tests should be performed using a copy of the inventory.

Preserve the original working configuration.

### Test 1 — Disabled Target

Change a copy of the inventory so that:

```json
"enabled": false
```

Expected behavior:

- The target is skipped.
- FFUF is not executed for that entry.
- The skip event is recorded in the application log.

### Test 2 — Unauthorized Target Identifier

Change the active target ID to an unknown identifier.

Expected behavior:

- Authorization validation fails.
- The target is not executed.
- A failure record is generated.

### Test 3 — URL Mismatch

Keep the authorized identifier but change its URL.

Expected behavior:

- Exact URL comparison fails.
- The target is rejected.
- FFUF is not executed.

### Test 4 — Invalid Rate

Change the active target's rate to:

```json
"rate": 100
```

Expected behavior:

- Laboratory configuration validation fails.
- The target is not executed.

### Test 5 — Invalid Thread Count

Set:

```json
"threads": 100
```

Expected behavior:

- Configuration validation fails.
- FFUF is not executed.

### Test 6 — Invalid Wordlist Path

Use a path that attempts to escape the workspace.

For example:

```json
"wordlist": "../../outside.txt"
```

Expected behavior:

- The resolved path is rejected.
- The target is not executed.

### Test 7 — Duplicate Target Identifier

Add a second inventory entry using the same target ID.

Expected behavior in the current implementation:

- The program does not perform a dedicated duplicate-ID check.
- Both enabled entries may be processed if their other validations pass.

This reveals an improvement opportunity.

Add an inventory-level uniqueness check before execution.

For example:

```python
def validate_unique_target_ids(
    targets: list[dict]
) -> None:

    seen = set()

    for target in targets:

        target_id = target.get("id")

        if target_id in seen:
            raise ValueError(
                f"Duplicate target ID: {target_id}"
            )

        seen.add(target_id)
```

Run this check before starting any FFUF process.

A robust inventory should reject duplicate identifiers rather than silently processing ambiguous entries.

## 19. Bounded Concurrency — Conceptual Extension

This laboratory intentionally uses sequential execution.

However, it is useful to understand how concurrency changes the architecture.

A future implementation might use a bounded worker pool.

For example:

```text
Target Inventory
       |
       v
Authorization Validation
       |
       v
Execution Queue
       |
       v
Bounded Worker Pool
       |
       +------ Worker 1
       |
       +------ Worker 2
       |
       v
Per-Target Results
```

A worker limit controls how many FFUF processes can run simultaneously.

However, a worker count alone does not enforce an aggregate request-rate limit.

Suppose two workers each run with:

```text
-rate 5
```

The combined configured rate may reach approximately:

```text
5 + 5 = 10 requests/second
```

A production implementation must account for:

- Maximum active workers.
- Per-target request rate.
- Aggregate request rate.
- Per-target concurrency.
- Shared infrastructure capacity.
- Scheduling and queue behavior.
- Failure isolation.
- Cancellation and stop signals.

Do not assume that setting a small worker count automatically makes an assessment safe.

### 19.1 When Concurrency Should Not Be Used

Avoid concurrent execution when:

- The authorization explicitly requires sequential testing.
- Targets share limited infrastructure.
- The application is already unstable.
- The permitted aggregate request rate is unknown.
- Monitoring is insufficient.
- The assessment contact has requested reduced activity.
- The workflow cannot reliably stop every active process.

Sequential execution is the default for this laboratory.

## 20. Failure Recovery and Resumption Design

A production-quality workflow should preserve enough information to recover from interruption.

A possible execution record could include:

```json
{
    "target_id": "local-training",
    "scan_id": "local-training_example",
    "status": "completed",
    "attempt": 1,
    "previous_scan_id": null,
    "started_at": "2026-01-01T12:00:00+00:00",
    "finished_at": "2026-01-01T12:01:00+00:00"
}
```

This is an illustrative record.

A later execution could reference an earlier attempt:

```json
{
    "target_id": "local-training",
    "scan_id": "local-training_example_retry",
    "status": "completed",
    "attempt": 2,
    "previous_scan_id": "local-training_example"
}
```

Before a retry:

1. Inspect the original failure.
2. Verify the target remains authorized.
3. Verify the operational conditions.
4. Confirm the retry is permitted.
5. Create a new execution directory.
6. Preserve the original failure record.

Never overwrite an earlier execution's evidence.

## 21. Exercises

Complete the following exercises independently.

### Exercise 1 — Inventory Creation

Create a JSON inventory containing:

- Assessment name.
- Execution mode.
- Target identifier.
- Target URL.
- Wordlist path.
- Request rate.
- Thread count.
- Timeout.
- Enabled status.
- Authorization status.

Use only the academy's active local target.

Other targets may appear as disabled documentation placeholders only.

### Exercise 2 — Inventory Validation

Write a function that checks:

- Inventory root type.
- Presence of the `targets` list.
- Target entry types.
- Required fields.
- Unique target identifiers.

Reject malformed inventory files.

### Exercise 3 — Authorization Validation

Create an independent allowlist.

Verify that:

- Unknown identifiers are rejected.
- URL mismatches are rejected.
- Disabled targets are skipped.
- Unauthorized targets are never executed.

### Exercise 4 — Per-Target Configuration

Validate:

- Rate.
- Thread count.
- Timeout.
- Wordlist path.

Explain why every target should have its own validated configuration.

### Exercise 5 — Sequential Execution

Modify the coordinator to process targets one at a time.

Record:

- Execution order.
- Start time.
- Completion time.
- Process status.
- Result directory.

### Exercise 6 — Failure Isolation

Create a harmless test inventory with one intentionally invalid configuration.

Verify that:

- The invalid entry receives a failure record.
- Previously completed records remain intact.
- The coordinator does not delete existing results.

### Exercise 7 — Aggregate Request Calculation

Consider this hypothetical configuration:

| Target | Rate |
|---|---:|
| A | 3 |
| B | 4 |
| C | 2 |

Calculate the approximate combined configured rate if all three run simultaneously.

Then explain why sequential execution makes aggregate request activity easier to control.

### Exercise 8 — Summary Generation

Create a JSON summary containing:

- Assessment name.
- Total selected targets.
- Completed targets.
- Failed targets.
- Timed-out targets.
- Individual result paths.
- Creation timestamp.

### Exercise 9 — Duplicate Identifier Detection

Implement a function that rejects duplicate target identifiers.

Run it against a modified inventory.

### Exercise 10 — Resume Design

Design a state-management approach that distinguishes:

- Pending.
- Running.
- Completed.
- Failed.
- Timeout.
- Stopped.
- Skipped.

Explain why a failed target should not automatically be retried without review.

### Exercise 11 — Operational Stop Conditions

Write a short policy describing when the entire workflow must stop.

Include:

- Authorization uncertainty.
- Scope changes.
- Unexpected application instability.
- Excessive request impact.
- Manual suspension requests.

## 22. Knowledge Check

**Question 1**

What is the primary purpose of a target inventory?

A. To discover random targets automatically.

B. To describe the approved targets and their execution configuration.

C. To bypass target authorization.

D. To increase FFUF concurrency.

**Question 2**

Does an `enabled: true` setting independently establish authorization?

A. Yes.

B. No.

**Question 3**

Why is sequential execution recommended as the starting point?

A. It removes the need for target validation.

B. It makes execution order and aggregate activity easier to control.

C. It automatically prevents every application failure.

D. It disables FFUF threads.

**Question 4**

Two FFUF processes each have a configured rate of five requests per second. What is their approximate combined configured rate when running simultaneously?

A. 5 requests/second.

B. 10 requests/second.

C. 2.5 requests/second.

D. 25 requests/second.

**Question 5**

Why should each target have a separate result directory?

A. To preserve evidence and execution provenance.

B. To increase network bandwidth.

C. To bypass output validation.

D. To merge every scan into one file.

**Question 6**

Should an automation workflow automatically expand its scope when it discovers a redirect to another hostname?

A. Yes.

B. No.

**Question 7**

What is failure isolation?

A. Deleting every failed result.

B. Keeping target-specific failures separate from other execution records.

C. Ignoring every error.

D. Automatically increasing request rate.

**Question 8**

What should happen before resuming an interrupted assessment?

A. Immediately launch every previous scan again.

B. Delete the old results.

C. Review authorization, scope, previous execution state, and operational conditions.

D. Increase concurrency.

**Question 9**

Does a bounded worker count automatically enforce an aggregate request-rate limit?

A. Yes.

B. No.

## 23. Completion Checklist

- [ ] I understand multi-target workflow architecture.
- [ ] I can create a structured target inventory.
- [ ] I can separate inventory from authorization.
- [ ] I can validate target identifiers.
- [ ] I can validate target URLs.
- [ ] I can reject scope mismatches.
- [ ] I can validate per-target configuration.
- [ ] I can validate wordlist paths.
- [ ] I understand sequential execution.
- [ ] I understand bounded concurrency.
- [ ] I can calculate approximate aggregate request rates.
- [ ] I can preserve per-target results.
- [ ] I can isolate target-specific failures.
- [ ] I understand resumable execution states.
- [ ] I can identify conditions requiring a workflow-wide stop.
- [ ] I can generate a consolidated execution summary.
- [ ] I understand why bulk automation must remain within explicit authorization.

## 24. Key Takeaways

Multi-target automation introduces coordination responsibilities that do not exist in a simple single-target scan.

A reliable workflow must:

1. Use an explicit target inventory.
2. Validate authorization independently.
3. Keep disabled targets inactive.
4. Validate every target's configuration.
5. Start with sequential execution.
6. Account for aggregate request impact.
7. Preserve individual results.
8. Isolate failures without ignoring serious problems.
9. Require review before resuming failed operations.
10. Stop when authorization or operational safety becomes uncertain.

Bulk fuzzing is not simply running FFUF repeatedly.

It is the controlled management of multiple authorized assessment operations.

## 25. Next Lab

**Lab 50 — JSON Output Processing**

In the next laboratory, you will focus on processing FFUF JSON output using Python.

You will learn how to:

- Understand the FFUF JSON structure.
- Load and validate JSON files.
- Handle missing fields.
- Normalize result records.
- Filter and sort results.
- Remove duplicate records.
- Group results.
- Export summaries to CSV.
- Preserve the original evidence.

The objective is to turn raw FFUF output into structured information that can be analyzed and used in reporting.

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 49 — Bulk Fuzzing Workflows<br>
  <em>Learn. Practice. Coordinate. Improve.</em>
</p>