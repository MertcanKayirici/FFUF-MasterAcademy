# Lab 47 — Bash Automation

## 1. Introduction

Manual FFUF execution is useful when learning individual fuzzing techniques. However, repeating the same commands, preparing output directories, recording metadata, and validating parameters manually can become inefficient.

Bash automation allows you to organize these operations into reusable scripts.

In this laboratory, you will learn how to build controlled FFUF automation workflows using Bash.

The focus is not on launching as many scans as possible. The objective is to create predictable, maintainable, and auditable scripts that respect the authorized assessment scope.

By the end of this lab, you will have built a reusable Bash wrapper that:

- Validates its input parameters.
- Restricts targets to an explicit allowlist.
- Creates organized output directories.
- Configures FFUF request limits.
- Executes a controlled fuzzing operation.
- Records timestamps and execution metadata.
- Preserves FFUF output and logs.
- Handles execution failures.
- Returns meaningful exit codes.

## 2. Learning Objectives

After completing this laboratory, you should be able to:

- Understand Bash variables and arrays.
- Use functions to organize automation logic.
- Implement loops and conditional statements.
- Validate user-supplied input.
- Apply target allowlists.
- Handle paths and filenames safely.
- Understand quoting and word splitting.
- Use command exit codes.
- Understand the behavior and limitations of `set -euo pipefail`.
- Execute FFUF through a reusable wrapper.
- Record scan metadata and execution logs.
- Apply request-rate and concurrency limits.
- Implement basic error handling and stop conditions.

## 3. Lab Environment

### 3.1 Required Tools

Check that the required tools are available:

```bash
bash --version
ffuf -V
python3 --version
```

The practical exercises use:

```text
http://127.0.0.1:8000
```

This is the academy's local training server.

Do not replace the authorized target with an arbitrary external address.

### 3.2 Create a Workspace

Create a dedicated directory for this laboratory:

```bash
mkdir -p ~/ffuf-academy/automation/lab47
cd ~/ffuf-academy/automation/lab47
```

Create the following structure:

```text
lab47/
├── scripts/
├── wordlists/
├── results/
├── logs/
└── config/
```

Create it using:

```bash
mkdir -p scripts wordlists results logs config
```

Copy an existing directory wordlist from your academy workspace into `wordlists/`.

For example:

```bash
cp /path/to/directories.txt wordlists/directories.txt
```

Replace the source path with the actual location of your wordlist.

Verify the file:

```bash
test -s wordlists/directories.txt && echo "Wordlist is ready"
```

The script should not proceed when the wordlist is missing or empty.

## 4. Bash Fundamentals for FFUF Automation

### 4.1 Variables

Variables store values that can be reused throughout a script.

Example:

```bash
TARGET="http://127.0.0.1:8000"
WORDLIST="wordlists/directories.txt"
OUTPUT_DIR="results"
RATE=5
THREADS=5
```

Reference variables using `$`:

```bash
echo "$TARGET"
echo "$WORDLIST"
```

For more complicated expressions, use braces:

```bash
echo "${OUTPUT_DIR}/scan.json"
```

This makes variable boundaries explicit.

### 4.2 Quoting

Quoting is essential in Bash automation.

Consider:

```bash
WORDLIST="wordlists/my directories.txt"
```

Without quotes:

```bash
ffuf -w $WORDLIST -u "$TARGET/FUZZ"
```

Bash may split the wordlist path into multiple arguments.

Correct:

```bash
ffuf -w "$WORDLIST" -u "$TARGET/FUZZ"
```

General rule:

> Quote variable expansions unless you intentionally want word splitting or pathname expansion.

Avoid constructing commands as strings and then executing them through `eval`.

For example, do not build a command this way:

```bash
COMMAND="ffuf -w $WORDLIST -u $TARGET/FUZZ"
eval "$COMMAND"
```

This introduces unnecessary parsing and command-injection risks.

### 4.3 Arrays

Arrays allow you to store multiple arguments safely.

Example:

```bash
FFUF_ARGS=(
    -w "wordlists/directories.txt"
    -u "http://127.0.0.1:8000/FUZZ"
    -rate 5
    -t 5
    -mc 200,204,301,302,307,401,403
)
```

Execute the command using:

```bash
ffuf "${FFUF_ARGS[@]}"
```

The `"${FFUF_ARGS[@]}"` expansion preserves individual array elements as separate arguments.

This is safer than building a single command string.

### 4.4 Conditional Statements

Conditionals allow scripts to make decisions.

Example:

```bash
if [[ ! -f "$WORDLIST" ]]; then
    echo "Error: Wordlist does not exist."
    exit 1
fi
```

Check whether a file exists:

```bash
[[ -f "$WORDLIST" ]]
```

Check whether a directory exists:

```bash
[[ -d "$OUTPUT_DIR" ]]
```

Check whether a value is empty:

```bash
[[ -z "$TARGET" ]]
```

Check whether two strings are equal:

```bash
[[ "$TARGET" == "$AUTHORIZED_TARGET" ]]
```

### 4.5 Loops

Loops are useful when an operation must be repeated.

Example:

```bash
for item in admin dashboard api login; do
    echo "Testing path: $item"
done
```

You can also iterate through an array:

```bash
PATHS=("admin" "dashboard" "api" "login")

for path in "${PATHS[@]}"; do
    echo "$path"
done
```

Do not use loops to launch unrestricted scans against arbitrary targets.

Every automated operation must remain within the approved scope.

### 4.6 Functions

Functions divide a script into reusable components.

Example:

```bash
log_message() {
    local message="$1"
    printf '[%s] %s\n' "$(date -Is)" "$message"
}
```

Usage:

```bash
log_message "Starting FFUF automation"
log_message "Validating input"
log_message "Preparing output directory"
```

Functions improve readability and make error handling easier.

## 5. Script Safety and Input Validation

Before automating FFUF, establish strict input requirements.

A reusable script should not blindly trust command-line arguments.

### 5.1 Validate the Target

For this laboratory, use an explicit allowlist:

```bash
AUTHORIZED_TARGETS=(
    "http://127.0.0.1:8000"
)
```

Define a validation function:

```bash
validate_target() {
    local requested_target="$1"

    for authorized_target in "${AUTHORIZED_TARGETS[@]}"; do
        if [[ "$requested_target" == "$authorized_target" ]]; then
            return 0
        fi
    done

    return 1
}
```

Use it:

```bash
TARGET="http://127.0.0.1:8000"

if ! validate_target "$TARGET"; then
    echo "Error: Target is not authorized."
    exit 1
fi
```

This is an exact string comparison.

It is appropriate for this controlled laboratory, but it is not a complete URL or network-scope validator.

A production-grade implementation may also need to validate:

- Scheme.
- Hostname.
- Port.
- DNS resolution.
- Redirect destinations.
- IP address ranges.
- Approved path prefixes.
- Changes in scope during execution.

Do not assume that an initial hostname check automatically validates every destination reached through redirects.

### 5.2 Validate Numeric Parameters

Request-rate and concurrency values should be validated before they are passed to FFUF.

Example:

```bash
RATE="5"
THREADS="5"

if ! [[ "$RATE" =~ ^[0-9]+$ ]]; then
    echo "Error: Rate must be a positive integer."
    exit 1
fi

if ! [[ "$THREADS" =~ ^[0-9]+$ ]]; then
    echo "Error: Thread count must be a positive integer."
    exit 1
fi

if (( RATE < 1 || RATE > 10 )); then
    echo "Error: Rate must be between 1 and 10."
    exit 1
fi

if (( THREADS < 1 || THREADS > 5 )); then
    echo "Error: Thread count must be between 1 and 5."
    exit 1
fi
```

The limits above are deliberately conservative laboratory defaults, not universal FFUF recommendations.

The authorized assessment rules always take precedence.

### 5.3 Validate Required Files

```bash
if [[ ! -f "$WORDLIST" ]]; then
    echo "Error: Wordlist not found."
    exit 1
fi

if [[ ! -s "$WORDLIST" ]]; then
    echo "Error: Wordlist is empty."
    exit 1
fi

if [[ ! -x "$(command -v ffuf)" ]]; then
    echo "Error: FFUF is not executable or not installed."
    exit 1
fi
```

The final check can be simplified to:

```bash
if ! command -v ffuf >/dev/null 2>&1; then
    echo "Error: FFUF is not installed or unavailable in PATH."
    exit 1
fi
```

This checks whether the executable can be found.

## 6. Exit Codes and Error Handling

Every command returns an exit status.

Conventionally:

- `0` means success.
- A non-zero value indicates failure or another unsuccessful outcome.

Example:

```bash
ffuf -w "$WORDLIST" -u "$TARGET/FUZZ"

STATUS=$?

if [[ "$STATUS" -eq 0 ]]; then
    echo "FFUF execution completed successfully."
else
    echo "FFUF execution returned exit code: $STATUS"
fi
```

Do not assume that an exit code of zero means the assessment found valid resources.

It indicates command-level completion, not the validity of every result.

### 6.1 The `set -euo pipefail` Combination

Many Bash scripts begin with:

```bash
set -euo pipefail
```

Each option changes how Bash handles errors.

| Option | Behavior |
|---|---|
| `-e` | Exits in many cases when a command fails. |
| `-u` | Treats unset variables as errors. |
| `-o pipefail` | Makes a pipeline return a failure when a command in the pipeline fails, rather than reporting only the last command's status. |

These settings improve reliability, but they require careful handling.

#### Important `-e` Caveat

`set -e` does not behave like a universal exception handler.

Its behavior depends on the command's context, including conditionals, pipelines, functions, and command lists.

Use explicit checks for important operations.

Example:

```bash
if ffuf -w "$WORDLIST" -u "$TARGET/FUZZ"; then
    echo "FFUF completed."
else
    STATUS=$?
    echo "FFUF failed with status $STATUS."
fi
```

#### Important `-u` Caveat

An unset variable can terminate the script.

Initialize optional variables explicitly:

```bash
OUTPUT_FORMAT="${OUTPUT_FORMAT:-json}"
```

#### Important `pipefail` and `PIPESTATUS` Caveat

Consider:

```bash
ffuf -w "$WORDLIST" -u "$TARGET/FUZZ" 2>&1 | tee "$LOG_FILE"
```

With `pipefail`, the pipeline reports a failure if FFUF or `tee` fails.

However, if you need the individual command statuses, capture `PIPESTATUS` immediately after the pipeline:

```bash
ffuf -w "$WORDLIST" -u "$TARGET/FUZZ" 2>&1 | tee "$LOG_FILE"

PIPELINE_STATUS=("${PIPESTATUS[@]}")

FFUF_STATUS="${PIPELINE_STATUS[0]}"
TEE_STATUS="${PIPELINE_STATUS[1]}"
```

Do not execute another command before capturing `PIPESTATUS`, because the next command can replace its contents.

Also remember that `set -e` may cause a script to exit after a failing pipeline before the following assignment is reached.

For that reason, explicitly place a pipeline inside an `if` statement when you need to capture its statuses:

```bash
if ffuf -w "$WORDLIST" -u "$TARGET/FUZZ" 2>&1 | tee "$LOG_FILE"; then
    PIPELINE_STATUS=("${PIPESTATUS[@]}")
else
    PIPELINE_STATUS=("${PIPESTATUS[@]}")
fi

FFUF_STATUS="${PIPELINE_STATUS[0]}"
TEE_STATUS="${PIPELINE_STATUS[1]}"
```

The assignment must remain the first command in each branch.

For complex pipelines, test error handling independently before relying on it in an assessment.

## 7. Logging and Metadata

Automation should produce more than a terminal message.

Each execution should have a unique workspace.

Example:

```bash
TIMESTAMP="$(date +%Y%m%d_%H%M%S)"
SCAN_ID="lab47_${TIMESTAMP}"

SCAN_DIR="results/${SCAN_ID}"

mkdir -p "$SCAN_DIR"
```

Create separate files:

```bash
OUTPUT_FILE="${SCAN_DIR}/results.json"
LOG_FILE="${SCAN_DIR}/execution.log"
METADATA_FILE="${SCAN_DIR}/metadata.txt"
```

Record metadata:

```bash
{
    echo "Scan ID: $SCAN_ID"
    echo "Timestamp: $(date -Is)"
    echo "Target: $TARGET"
    echo "Wordlist: $WORDLIST"
    echo "Rate: $RATE"
    echo "Threads: $THREADS"
    echo "FFUF Version:"
    ffuf -V
    echo "Bash Version:"
    bash --version | head -n 1
} > "$METADATA_FILE"
```

Keep in mind that metadata may contain sensitive target information.

Protect assessment directories according to the engagement's evidence-handling requirements.

For example:

```bash
chmod 700 "$SCAN_DIR"
```

### 7.1 Hash the Output

After a scan completes, calculate a SHA-256 hash:

```bash
sha256sum "$OUTPUT_FILE" > "${SCAN_DIR}/results.sha256"
```

A hash can help detect subsequent changes to a file.

It does not independently prove who created the file, when it was created, or whether the original scan was authorized.

Preserve the original output rather than editing it during analysis.

## 8. Building a Reusable FFUF Wrapper

Now combine the previous concepts into a single script.

Create:

```text
scripts/ffuf_scan.sh
```

The wrapper will accept:

```text
TARGET WORDLIST
```

It will use fixed, conservative laboratory settings for request rate and concurrency.

### 8.1 Complete Script

```bash
#!/usr/bin/env bash

set -euo pipefail

# --------------------------------------------------
# FFUF Master Academy
# Lab 47 - Bash Automation
#
# Authorized local training target only.
# --------------------------------------------------

# Configuration
AUTHORIZED_TARGETS=(
    "http://127.0.0.1:8000"
)

DEFAULT_RATE=5
DEFAULT_THREADS=5

MIN_RATE=1
MAX_RATE=10

MIN_THREADS=1
MAX_THREADS=5

RESULT_ROOT="results"
LOG_ROOT="logs"

# --------------------------------------------------
# Logging
# --------------------------------------------------

log_message() {
    local message="$1"

    printf '[%s] %s\n' \
        "$(date -Is)" \
        "$message"
}

# --------------------------------------------------
# Error handling
# --------------------------------------------------

error_exit() {
    local message="$1"
    local exit_code="${2:-1}"

    log_message "ERROR: $message"
    exit "$exit_code"
}

# --------------------------------------------------
# Target validation
# --------------------------------------------------

validate_target() {
    local requested_target="$1"
    local authorized_target

    for authorized_target in "${AUTHORIZED_TARGETS[@]}"; do
        if [[ "$requested_target" == "$authorized_target" ]]; then
            return 0
        fi
    done

    return 1
}

# --------------------------------------------------
# Dependency validation
# --------------------------------------------------

validate_dependencies() {
    command -v ffuf >/dev/null 2>&1 ||
        error_exit "FFUF is not installed or unavailable in PATH."

    command -v date >/dev/null 2>&1 ||
        error_exit "date command is unavailable."

    command -v sha256sum >/dev/null 2>&1 ||
        error_exit "sha256sum command is unavailable."
}

# --------------------------------------------------
# Wordlist validation
# --------------------------------------------------

validate_wordlist() {
    local wordlist="$1"

    [[ -f "$wordlist" ]] ||
        error_exit "Wordlist does not exist: $wordlist"

    [[ -s "$wordlist" ]] ||
        error_exit "Wordlist is empty: $wordlist"

    [[ -r "$wordlist" ]] ||
        error_exit "Wordlist is not readable: $wordlist"
}

# --------------------------------------------------
# Configuration validation
# --------------------------------------------------

validate_configuration() {
    local rate="$1"
    local threads="$2"

    [[ "$rate" =~ ^[0-9]+$ ]] ||
        error_exit "Rate must be a positive integer."

    [[ "$threads" =~ ^[0-9]+$ ]] ||
        error_exit "Threads must be a positive integer."

    (( rate >= MIN_RATE && rate <= MAX_RATE )) ||
        error_exit "Rate is outside the permitted laboratory range."

    (( threads >= MIN_THREADS && threads <= MAX_THREADS )) ||
        error_exit "Thread count is outside the permitted laboratory range."
}

# --------------------------------------------------
# Main
# --------------------------------------------------

main() {

    if [[ "$#" -ne 2 ]]; then
        echo "Usage: $0 <authorized-target> <wordlist>"
        exit 2
    fi

    local target="$1"
    local wordlist="$2"

    local rate="$DEFAULT_RATE"
    local threads="$DEFAULT_THREADS"

    validate_dependencies

    if ! validate_target "$target"; then
        error_exit "Target is outside the authorized allowlist."
    fi

    validate_wordlist "$wordlist"

    validate_configuration "$rate" "$threads"

    local timestamp
    timestamp="$(date +%Y%m%d_%H%M%S)"

    local scan_id="lab47_${timestamp}"

    local scan_dir="${RESULT_ROOT}/${scan_id}"
    local log_file="${LOG_ROOT}/${scan_id}.log"

    mkdir -p "$scan_dir" "$LOG_ROOT"

    chmod 700 "$scan_dir"

    local output_file="${scan_dir}/results.json"
    local metadata_file="${scan_dir}/metadata.txt"

    log_message "Starting FFUF automation."
    log_message "Target: $target"
    log_message "Wordlist: $wordlist"
    log_message "Rate: $rate"
    log_message "Threads: $threads"

    # Preserve execution metadata.
    {
        echo "Scan ID: $scan_id"
        echo "Timestamp: $(date -Is)"
        echo "Target: $target"
        echo "Wordlist: $wordlist"
        echo "Rate: $rate"
        echo "Threads: $threads"
        echo "FFUF Version:"
        ffuf -V
    } > "$metadata_file"

    # Construct FFUF arguments safely.
    local -a ffuf_args=(
        -w "$wordlist"
        -u "${target}/FUZZ"
        -rate "$rate"
        -t "$threads"
        -mc 200,204,301,302,307,401,403
        -of json
        -o "$output_file"
    )

    log_message "Executing FFUF."

    local ffuf_status=0
    local tee_status=0
    local -a pipeline_status

    if ffuf "${ffuf_args[@]}" 2>&1 | tee "$log_file"; then
        pipeline_status=("${PIPESTATUS[@]}")
    else
        pipeline_status=("${PIPESTATUS[@]}")
    fi

    ffuf_status="${pipeline_status[0]}"
    tee_status="${pipeline_status[1]}"

    log_message "FFUF exit code: $ffuf_status"
    log_message "Tee exit code: $tee_status"

    if (( tee_status != 0 )); then
        error_exit "Unable to preserve execution log." 1
    fi

    if (( ffuf_status != 0 )); then
        error_exit "FFUF execution failed." "$ffuf_status"
    fi

    if [[ -f "$output_file" ]]; then
        sha256sum "$output_file" \
            > "${scan_dir}/results.sha256"
    else
        error_exit "Expected JSON output was not created."
    fi

    log_message "FFUF execution completed."
    log_message "Results: $output_file"
    log_message "Metadata: $metadata_file"
    log_message "Log: $log_file"
    log_message "SHA-256: ${scan_dir}/results.sha256"
}

main "$@"
```

### 8.2 Review the Script

Before executing it, inspect the important components.

| Component | Responsibility |
|---|---|
| `AUTHORIZED_TARGETS` | Defines permitted targets |
| `validate_target` | Rejects targets outside the allowlist |
| `validate_wordlist` | Checks wordlist availability |
| `validate_configuration` | Enforces laboratory limits |
| `log_message` | Adds timestamps to operational messages |
| `ffuf_args` | Stores FFUF arguments safely |
| `PIPESTATUS` | Captures FFUF and `tee` exit statuses |
| `metadata.txt` | Preserves execution information |
| `results.json` | Stores structured FFUF output |
| `results.sha256` | Records output integrity hash |

The script deliberately uses an argument array rather than `eval`.

It also uses a fixed target allowlist rather than accepting arbitrary URLs.

### 8.3 Important Script Limitations

This wrapper is a laboratory example, not a complete production assessment framework.

In particular:

- The allowlist performs exact string comparison.
- It does not validate DNS resolution.
- It does not independently prevent redirect-based scope changes.
- It does not implement distributed request coordination.
- It does not provide a global timeout policy.
- It does not verify the completeness of FFUF's JSON output.
- It does not provide a centralized audit platform.
- It does not automatically determine whether a discovered endpoint is a vulnerability.

These limitations should be considered before adapting the script to a different environment.

## 9. Making the Script Executable

Run:

```bash
chmod +x scripts/ffuf_scan.sh
```

Verify its permissions:

```bash
ls -l scripts/ffuf_scan.sh
```

Check the script syntax:

```bash
bash -n scripts/ffuf_scan.sh
```

No output from `bash -n` generally indicates that Bash found no syntax errors.

Syntax validation does not guarantee that the script will behave correctly at runtime.

## 10. Controlled Execution

### 10.1 Run the Wrapper

Use the authorized local target:

```bash
./scripts/ffuf_scan.sh \
    "http://127.0.0.1:8000" \
    "wordlists/directories.txt"
```

The wrapper should:

1. Validate dependencies.
2. Validate the target.
3. Validate the wordlist.
4. Validate rate and concurrency settings.
5. Create a unique result directory.
6. Record metadata.
7. Execute FFUF.
8. Preserve terminal output.
9. Capture exit statuses.
10. Hash the JSON output.

Do not assume that the scan discovered a particular resource.

Inspect the actual JSON file to determine what FFUF recorded.

### 10.2 Inspect the Output

List the result directories:

```bash
find results -maxdepth 2 -type f
```

Inspect metadata:

```bash
cat results/lab47_*/metadata.txt
```

Inspect the execution log:

```bash
cat logs/lab47_*.log
```

Inspect the JSON file:

```bash
python3 -m json.tool results/lab47_*/results.json
```

If multiple scans exist, use the exact scan directory rather than relying on a wildcard.

Verify the output hash:

```bash
cd results/lab47_TIMESTAMP

sha256sum -c results.sha256
```

Replace `lab47_TIMESTAMP` with the actual directory name.

## 11. Testing Error Handling

A reliable automation script must handle invalid inputs.

Perform these tests without changing the authorized target.

### Test 1 — Missing Arguments

```bash
./scripts/ffuf_scan.sh
```

Expected behavior:

- Display usage instructions.
- Exit with a non-zero status.
- Do not start FFUF.

### Test 2 — Unauthorized Target

```bash
./scripts/ffuf_scan.sh \
    "http://example.invalid" \
    "wordlists/directories.txt"
```

Expected behavior:

- Reject the target.
- Display an authorization error.
- Do not execute FFUF.

### Test 3 — Missing Wordlist

```bash
./scripts/ffuf_scan.sh \
    "http://127.0.0.1:8000" \
    "wordlists/missing.txt"
```

Expected behavior:

- Reject the missing file.
- Display a wordlist error.
- Do not execute FFUF.

### Test 4 — Empty Wordlist

Create an empty test file:

```bash
touch wordlists/empty.txt
```

Execute:

```bash
./scripts/ffuf_scan.sh \
    "http://127.0.0.1:8000" \
    "wordlists/empty.txt"
```

Expected behavior:

- Reject the empty wordlist.
- Do not start FFUF.

### Test 5 — Invalid Numeric Configuration

Modify the script's laboratory configuration temporarily:

```bash
DEFAULT_RATE=0
```

Run the script and observe the validation behavior.

Restore the original value after the test.

Expected behavior:

- Reject the invalid request-rate setting.
- Do not execute FFUF.

### Test 6 — Invalid Script Syntax

Create a separate test file containing a deliberately malformed Bash statement.

Run:

```bash
bash -n scripts/syntax_test.sh
```

Expected behavior:

- Bash reports the syntax problem.
- The original wrapper remains unchanged.

## 12. Operational Controls

Automation increases the importance of operational safeguards.

A script can repeat an incorrect operation much faster than a person can.

Apply the following controls.

### 12.1 Keep Target Scope Explicit

Never build an unrestricted target list from arbitrary user input.

Use an approved inventory and validate every target before execution.

### 12.2 Keep Request Limits Bounded

Use explicit values for:

- Request rate.
- Thread count.
- Maximum execution time where required.
- Maximum permitted workload.

Do not automatically increase request limits when a scan appears slow.

### 12.3 Avoid Blind Retry Loops

A retry mechanism should not repeatedly execute a failed scan without understanding the failure.

For example, a persistent HTTP 429 response should not trigger an automatic increase in request rate.

A repeated connection failure should not trigger unlimited retries.

### 12.4 Preserve Failure Information

A failed scan is still an important assessment event.

Record:

- Target.
- Start time.
- End time when available.
- FFUF exit status.
- Error output.
- Configuration.
- Reason for stopping.

Do not silently discard failed executions.

### 12.5 Stop When Scope or Impact Changes

Stop execution when:

- The target is no longer within the approved scope.
- The application becomes unstable.
- Unexpected service behavior appears.
- The authorized request limit is exceeded.
- A responsible contact requests suspension.
- Sensitive information is exposed unexpectedly.
- The execution cannot be monitored adequately.

Automation must never override assessment constraints.

## 13. Exercises

Complete the following exercises independently.

### Exercise 1 — Variables

Create a Bash script that defines:

- Target.
- Wordlist.
- Output directory.
- Request rate.
- Thread count.

Print each value with a descriptive label.

### Exercise 2 — Arrays

Create an array containing these FFUF arguments:

```text
-w
-u
-rate
-t
-of
json
```

Print every array element separately.

Explain why an argument array is safer than a dynamically constructed command string.

### Exercise 3 — Functions

Write three functions:

1. `log_message`
2. `validate_target`
3. `validate_wordlist`

Use them in a small script.

### Exercise 4 — Input Validation

Extend the target validation function to reject:

- Empty target values.
- Targets not present in the allowlist.
- Unsupported target formats.

Keep the laboratory target explicitly authorized.

### Exercise 5 — Logging

Create a script that records:

- Scan ID.
- Timestamp.
- Target.
- Wordlist.
- FFUF version.
- Exit status.

Store the information in a metadata file.

### Exercise 6 — Exit Codes

Create a script that executes a command, captures its exit code, and prints a success or failure message.

Explain why command-level success does not guarantee that the resulting security assessment is valid.

### Exercise 7 — Pipeline Handling

Execute a harmless command through `tee`.

Capture the individual pipeline statuses using `PIPESTATUS`.

Then make one pipeline component fail and observe the result.

Explain how `set -e` and `set -o pipefail` influence the behavior.

### Exercise 8 — Wrapper Extension

Extend the FFUF wrapper with:

- A configurable output root.
- A separate error log.
- A configurable matcher list.
- A maximum execution-time policy.

Validate every new input before execution.

Do not remove the target allowlist or the request limits.

## 14. Knowledge Check

**Question 1**

Why is this expansion recommended?

```bash
"${FFUF_ARGS[@]}"
```

A. It executes every array element as a separate command.

B. It preserves array elements as separate arguments.

C. It automatically escapes every possible shell command.

D. It disables shell expansion globally.

**Question 2**

What does `set -u` do?

A. Enables unlimited loops.

B. Treats unset variables as errors.

C. Disables error handling.

D. Changes the FFUF request rate.

**Question 3**

What is the purpose of `pipefail`?

A. It makes every pipeline succeed.

B. It ignores errors from earlier pipeline commands.

C. It allows pipeline failures to be reflected in the pipeline's exit status.

D. It automatically retries failed commands.

**Question 4**

Why should `PIPESTATUS` be captured immediately after a pipeline?

A. Because another command can overwrite its values.

B. Because FFUF deletes the array.

C. Because Bash only supports one pipeline per script.

D. Because `tee` automatically clears the array.

**Question 5**

What is the main purpose of a target allowlist?

A. To discover additional targets automatically.

B. To bypass application access controls.

C. To restrict automation to explicitly approved targets.

D. To increase request concurrency.

**Question 6**

Does an FFUF exit code of zero prove that a vulnerability was discovered?

A. Yes.

B. No.

**Question 7**

Why should a failed scan still be recorded?

A. It may provide important operational and troubleshooting evidence.

B. It should always be repeated automatically.

C. It means the target is vulnerable.

D. It means the target is unavailable permanently.

## 15. Completion Checklist

Before completing this laboratory, verify the following:

- [ ] I understand Bash variables.
- [ ] I understand Bash arrays.
- [ ] I can use conditionals and loops.
- [ ] I can create reusable functions.
- [ ] I understand shell quoting.
- [ ] I can validate required arguments.
- [ ] I can enforce an explicit target allowlist.
- [ ] I can validate numeric configuration.
- [ ] I understand command exit codes.
- [ ] I understand `set -euo pipefail`.
- [ ] I understand `PIPESTATUS`.
- [ ] I can preserve execution logs.
- [ ] I can record scan metadata.
- [ ] I can generate SHA-256 hashes.
- [ ] I can execute FFUF through a reusable wrapper.
- [ ] I can identify and handle failed executions.
- [ ] I can enforce conservative request limits.
- [ ] I understand when automation must stop.

## 16. Key Takeaways

Bash automation makes FFUF workflows repeatable, but repeatability alone does not make an operation safe.

A reliable automation script must:

1. Validate its inputs.
2. Enforce authorized scope.
3. Use safe argument handling.
4. Apply explicit request limits.
5. Preserve execution records.
6. Handle failures visibly.
7. Respect stop conditions.

The objective is not to automate every possible operation.

The objective is to automate approved operations without losing control over their execution.

## 17. Next Lab

**Lab 48 — Python Automation**

In the next laboratory, you will use Python to control FFUF execution, process command output, handle subprocess errors, and build structured automation workflows.

You will also learn how to process FFUF JSON output using Python libraries such as:

- `subprocess`
- `pathlib`
- `json`
- `csv`
- `datetime`
- `hashlib`
- `argparse`
- `logging`

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 47 — Bash Automation<br>
  <em>Learn. Practice. Automate. Improve.</em>
</p>