# Final Exam — Section 06: Automation

## FFUF Master Academy

**Exam Section:** 06 — Automation  
**Topic:** FFUF Automation and Scripting  
**Difficulty:** Intermediate to Advanced  
**Question Count:** 20  
**Assessment Type:** Multiple Choice, True / False, and Practical Scenarios

---

## Section 1 — Multiple Choice

**Instructions:** Select the single best answer for each question.

### Question 1

What is the primary benefit of automating FFUF workflows?

A. It eliminates the need for authorization.

B. It improves consistency, repeatability, and efficiency across structured testing tasks.

C. It guarantees that every discovered endpoint is valid.

D. It replaces all manual security analysis.

### Question 2

Which FFUF option specifies the output file?

A. `-of`

B. `-o`

C. `-w`

D. `-mc`

### Question 3

Which option selects JSON as the output format?

A. `-o json`

B. `-json`

C. `-of json`

D. `-format json`

### Question 4

Why is JSON particularly useful in automated workflows?

A. It automatically verifies vulnerabilities.

B. It provides structured data that external scripts can parse.

C. It removes all HTTP errors.

D. It prevents the target from applying rate limits.

### Question 5

What does the Bash expression `$1` represent?

A. The exit status of the previous command.

B. The first positional argument passed to the script.

C. The name of the current shell.

D. The number of active processes.

### Question 6

Which Bash test checks whether a variable contains an empty string?

A. `[[ -f "$VALUE" ]]`

B. `[[ -z "$VALUE" ]]`

C. `[[ -r "$VALUE" ]]`

D. `[[ -d "$VALUE" ]]`

### Question 7

Which Bash test checks whether a path refers to an existing regular file?

A. `[[ -f "$FILE" ]]`

B. `[[ -z "$FILE" ]]`

C. `[[ -x "$FILE" ]]`

D. `[[ -d "$FILE" ]]`

### Question 8

What does `$?` contain in Bash?

A. The number of arguments supplied to the script.

B. The exit status of the most recently executed command.

C. The current process ID.

D. The name of the previous command.

### Question 9

Why should a script capture an exit status immediately after executing FFUF?

A. Because any subsequent command may replace the value stored in `$?`.

B. Because FFUF automatically deletes previous exit statuses.

C. Because Bash only supports one command per script.

D. Because the exit status contains the HTTP response body.

### Question 10

What is the purpose of a timestamped output filename?

A. To automatically encrypt the scan results.

B. To reduce accidental overwriting and help identify individual executions.

C. To increase FFUF's request rate.

D. To remove duplicate responses.

### Question 11

Which approach is most appropriate for validating an assessment target in an automated workflow?

A. Accept every target supplied by an external file.

B. Compare the target against an explicitly defined authorized scope.

C. Remove the hostname from every URL.

D. Assume that all related subdomains are authorized.

### Question 12

What is the purpose of post-processing FFUF JSON output?

A. To modify the original target application.

B. To extract, organize, validate, and analyze recorded scan results.

C. To bypass HTTP authentication.

D. To increase the number of requests in a completed scan.

### Question 13

Which tool can be used to parse JSON from the command line?

A. `jq`

B. `ping`

C. `chmod`

D. `mkdir`

### Question 14

Why should automation include logging?

A. Logging automatically confirms that discovered resources are vulnerable.

B. Logging records execution details and helps investigate failures or reproduce results.

C. Logging replaces structured output.

D. Logging prevents all unexpected program behavior.

### Question 15

Which design represents the most reliable automated FFUF pipeline?

A. Execute FFUF, ignore the exit status, and report every result.

B. Validate inputs and scope, execute controlled scans, capture errors, validate output, process results, and preserve logs.

C. Start multiple scans with maximum concurrency and combine terminal output.

D. Run FFUF without storing any results.

---

## Section 2 — True or False

**Instructions:** Mark each statement as True or False.

### Question 16

The `-o` and `-of` options have different purposes: one specifies the output file, while the other specifies the output format.

- True
- False

### Question 17

A successful process exit status proves that every discovered endpoint is valid.

- True
- False

### Question 18

Input validation can prevent avoidable execution failures caused by missing or unreadable wordlists.

- True
- False

### Question 19

An automated JSON processor should verify that the expected results structure exists before attempting to extract individual fields.

- True
- False

### Question 20

A complete automation pipeline should include scope validation, execution control, error handling, result processing, and manual verification.

- True
- False

---

## Section 3 — Practical Scenarios

**Instructions:** Provide working examples and explain the purpose of the relevant implementation details. All scripts and commands must remain within the explicitly authorized local training environment.

### Question 21 — FFUF JSON Output

You are automating directory enumeration against a local training application.

Target:

```text
http://127.0.0.1:8000/FUZZ
```

Wordlist:

```text
directories.txt
```

**Tasks:**

1. Write a complete FFUF command that stores results in `ffuf-results.json`.
2. Configure JSON output.
3. Explain the difference between `-o` and `-of`.
4. Explain why JSON is useful for subsequent processing.
5. Describe what information you would expect to extract from individual results.

### Question 22 — Bash Input Validation

You are writing a script that receives a wordlist path as its first argument.

The script must:

- Detect a missing argument.
- Check whether the file exists.
- Check whether the file is readable.
- Display an appropriate error message.
- Stop execution when validation fails.

**Tasks:**

1. Write a Bash script that implements these requirements.
2. Explain the purpose of `$1`.
3. Explain the difference between `-f`, `-r`, and `-z`.
4. Explain why validation should happen before FFUF execution.
5. Describe how the script should behave when the supplied path is invalid.

### Question 23 — Automated Scan Execution

You need a Bash script that performs an authorized local directory scan.

Requirements:

- Target: `http://127.0.0.1:8000/FUZZ`
- Wordlist: `directories.txt`
- Output format: JSON
- Threads: 5
- Request rate: 10 requests per second
- Output filename: timestamped
- Execution status: captured and checked

**Tasks:**

1. Write the complete Bash script.
2. Generate a timestamp using the `date` command.
3. Configure the FFUF command with the required options.
4. Store the exit status immediately after FFUF execution.
5. Handle successful and unsuccessful execution.
6. Explain why the exit status must be captured before running another command.

### Question 24 — JSON Post-Processing

An automated FFUF scan produces:

```text
ffuf-results.json
```

You need to process the output using Python.

**Tasks:**

1. Write a Python script that checks whether the file exists.
2. Validate that the file contains valid JSON.
3. Check that the top-level `results` property exists and is a list.
4. Handle an empty results array.
5. Extract the `url` and `status` fields from each result.
6. Explain how malformed JSON should be handled.
7. Explain why extracted results should not automatically be classified as vulnerabilities.

### Question 25 — Complete Automation Pipeline

You are designing a reusable FFUF automation system for an authorized local training environment.

The system must support:

- Target scope validation.
- Wordlist validation.
- Output directory creation.
- Timestamped output files.
- Controlled concurrency.
- Request-rate limits.
- Execution status handling.
- JSON output.
- Result validation and post-processing.
- Logging.
- Failure handling.
- Manual verification.

**Tasks:**

1. Describe the overall architecture of the automation system.
2. Explain how the target should be validated before execution.
3. Describe how the wordlist should be checked.
4. Explain how output directories and filenames should be managed.
5. Write a representative FFUF command using controlled concurrency and request rate.
6. Explain how you would capture and handle FFUF's exit status.
7. Describe how you would verify that the JSON output is present and valid.
8. Explain how you would process the `results` array.
9. Describe what execution information should be recorded in logs.
10. Explain how the system should handle missing files, invalid JSON, and failed scans.
11. Describe how you would preserve historical scan results.
12. Explain why the final stage must include manual verification.

---

## Assessment Notes

- Select only one answer for each multiple-choice question.
- Answer every True / False question.
- Practical answers must include complete implementation examples where requested.
- Explain Bash argument handling and exit-status behavior accurately.
- Distinguish FFUF execution status from HTTP response status.
- Validate JSON structure before processing results.
- Use explicit target scope controls.
- Apply appropriate concurrency and request-rate limits.
- Preserve execution logs and structured output.
- Do not classify automatically discovered paths as confirmed vulnerabilities without verification.

**End of Final Exam — Section 06: Automation**