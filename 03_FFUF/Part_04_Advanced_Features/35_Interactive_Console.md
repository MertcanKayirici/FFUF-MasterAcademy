# 35 - Interactive Console

> **FFUF Master Academy — Part 04: Advanced Features**

## 1. Introduction

FFUF normally runs from the command line using predefined options.

You configure the target, input source, matchers, filters, and execution settings before starting the fuzzing process.

However, some testing situations require adjustments while FFUF is running.

For example:

- You may want to inspect the current progress.
- You may need to change response filters.
- You may want to pause and review the current results.
- You may need to save results before the operation finishes.
- You may want to manage multiple queued jobs.
- You may need to restart or skip a job.

FFUF provides an interactive console that allows users to manage certain aspects of a running fuzzing session.

This lesson explores interactive mode, its available commands, and practical workflows.

All exercises must be performed against authorized lab targets.

## 2. Understanding Interactive Mode

Interactive mode provides a command interface while FFUF is running.

Instead of stopping the process whenever you need to inspect or adjust something, you can interact with the running application.

The general workflow is:

```text
Start FFUF
    |
    v
Fuzzing Begins
    |
    v
Interactive Console
    |
    +----------------------+
    |          |           |
    v          v           v
 Inspect    Adjust       Manage
 Progress   Filters      Jobs
    |          |           |
    +----------+-----------+
               |
               v
          Continue
```

Interactive mode is particularly useful during longer fuzzing operations.

## 3. Starting FFUF in Interactive Mode

Interactive functionality is available during normal FFUF execution.

Start a fuzzing operation:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt
```

Once the operation is running, use the supported keyboard interaction to access the console.

The exact interaction depends on the terminal and installed FFUF version.

### 3.1 Terminal Requirements

Interactive functionality depends on terminal input handling.

For reliable use:

- Run FFUF in an interactive terminal.
- Avoid environments that do not provide standard input.
- Check whether the terminal supports the required keyboard interaction.
- Use non-interactive mode for automated execution.

## 4. Understanding Interactive Commands

FFUF provides several commands for managing a running session.

The interactive console includes functionality for:

- Inspecting queues.
- Deleting queued jobs.
- Skipping queued jobs.
- Restarting jobs.
- Displaying current results.
- Saving results.

The available commands should be checked against the installed FFUF version.

## 5. Inspecting the Job Queue

The `queueshow` command displays information about queued jobs.

Command:

```text
queueshow
```

This is useful when FFUF has multiple jobs waiting for execution.

A queue allows the tester to understand which jobs remain pending.

### 5.1 Why Inspect the Queue?

During a complex workflow, queued jobs may represent different testing operations.

For example:

| Job | Purpose |
|---|---|
| Job 1 | Directory fuzzing |
| Job 2 | File extension discovery |
| Job 3 | API endpoint testing |
| Job 4 | Parameter discovery |

Inspecting the queue helps you understand the remaining workload.

## 6. Deleting a Queued Job

The `queuedel` command removes a queued job.

Command:

```text
queuedel
```

Use this when a pending job is no longer necessary.

For example:

- The target configuration has changed.
- A job is based on an incorrect wordlist.
- A test is no longer relevant.
- The job was added accidentally.

Deleting a queued job prevents it from being executed later.

Be careful not to confuse deleting a queued job with stopping an already running operation.

## 7. Skipping a Queued Job

The `queueskip` command skips a queued job.

Command:

```text
queueskip
```

This is useful when a job should be bypassed without treating it as a normal completed test.

For example, a queued test may no longer be relevant because an earlier test already answered the question.

Queue management is especially useful when working through a sequence of predefined fuzzing tasks.

## 8. Restarting a Job

The `restart` command restarts the current job.

Command:

```text
restart
```

Restarting can be useful when:

- The configuration needs to be tested again.
- A previous run was interrupted.
- The current job needs to be repeated.

Before restarting, consider whether the previous results have been saved.

A restart should not be treated as a substitute for preserving useful findings.

## 9. Displaying Current Results

The `show` command displays the current results.

Command:

```text
show
```

This allows you to inspect the results collected so far.

It can be useful when the operation is still running and you want to review the current findings.

### 9.1 Why Inspect Results During Execution?

Suppose a directory fuzzing operation is running against a local lab.

You may want to identify:

- Interesting status codes.
- Unusual response sizes.
- Redirect behavior.
- Potentially valid endpoints.
- Unexpected application responses.

Inspecting results during execution helps guide subsequent analysis.

## 10. Saving Results During Execution

The `savejson` command saves the current results in JSON format.

Command:

```text
savejson
```

JSON output is useful because it preserves structured result information.

It can later be processed by:

- Python scripts.
- Data analysis tools.
- Custom reporting tools.
- Other automation workflows.

### 10.1 Why Save Intermediate Results?

Long-running operations may take considerable time.

Saving intermediate results provides a checkpoint for analysis.

It also reduces the risk of losing useful information if the terminal session is interrupted.

### 10.2 JSON and Post-Processing

FFUF JSON output can be used for additional analysis.

For example, a Python script can process the JSON data to extract:

- URLs.
- HTTP status codes.
- Response sizes.
- Input values.
- Result metadata.

This connects interactive FFUF workflows with the reporting and automation techniques covered elsewhere in the academy.

## 11. Interactive Matchers and Filters

One of the useful features of interactive mode is the ability to adjust result-selection settings while FFUF is running.

This can help when the initial configuration produces too many results or hides potentially interesting responses.

### 11.1 Understanding the Problem

Suppose an initial scan returns many responses with status code `200`.

However, some of these responses are generic application pages rather than useful resources.

You may need to refine the filtering configuration.

### 11.2 Adjusting Filters

Interactive functionality allows the user to adjust filtering behavior during execution.

This can help remove uninteresting results without necessarily restarting the entire workflow.

### 11.3 Adjusting Matchers

Matchers determine which responses qualify as results.

If the original matcher configuration is too restrictive, it may need to be adjusted.

For example, a scan may initially select only status `200`, while later investigation shows that redirects are also relevant.

The interactive console can help refine the result-selection strategy.

### 11.4 Important Consideration

Changing matchers or filters affects how responses are selected.

It does not change the application behavior or automatically make an uninteresting response meaningful.

Always validate the resulting findings.

## 12. Interactive Mode and Non-Interactive Mode

FFUF also supports non-interactive execution.

The `-noninteractive` option disables interactive functionality.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -noninteractive
```

### 12.1 Comparison

| Feature | Interactive mode | Non-interactive mode |
|---|---|---|
| User interaction | Available | Disabled |
| Runtime adjustments | Supported features available | Not available through the console |
| Automation | Less suitable for unattended execution | Suitable for scripted execution |
| Manual inspection | Convenient | Usually performed after execution |
| Queue management | Interactive commands | Not managed through the interactive console |

### 12.2 When to Use Each

Use interactive mode when:

- You are manually investigating a target.
- You expect to adjust filtering.
- You need to inspect intermediate results.
- You are managing multiple jobs.

Use non-interactive mode when:

- Running automated scripts.
- Executing scheduled tasks.
- Running FFUF in CI environments.
- Collecting output for later analysis.

## 13. Interactive Console Workflow

A practical interactive workflow can be divided into several stages.

### Stage 1 — Start the Scan

Configure the target, input source, and basic execution options.

### Stage 2 — Observe Progress

Use the interactive console to inspect the current operation.

### Stage 3 — Review Results

Display the current findings.

### Stage 4 — Refine Selection

Adjust matchers and filters if the results require refinement.

### Stage 5 — Manage Jobs

Inspect the queue and manage pending operations.

### Stage 6 — Save Results

Save intermediate results in JSON format.

### Stage 7 — Complete Analysis

Review the collected findings and document the results.

Workflow:

```text
Configure FFUF
      |
      v
Start Fuzzing
      |
      v
Inspect Progress
      |
      v
Review Results
      |
      v
Adjust Selection
      |
      v
Manage Queue
      |
      v
Save Results
      |
      v
Final Analysis
```

## 14. Common Problems

| Problem | Possible explanation |
|---|---|
| Interactive input does not work | Terminal input may not be available |
| Console commands are not recognized | Incorrect command or version differences |
| Queue appears empty | No pending jobs exist |
| No results are displayed | No responses satisfy the current selection rules |
| Saved JSON is incomplete | The operation has not finished |
| Automation behaves unexpectedly | Interactive mode is enabled in an unsuitable environment |

### 14.1 Terminal Input Problems

Some environments do not provide a fully interactive terminal.

For example, a background process or certain remote execution environments may not support the expected keyboard input.

Use a suitable terminal session.

### 14.2 Incorrect Command Usage

Interactive commands are not ordinary shell commands.

They must be entered in the FFUF interactive console.

### 14.3 Missing Results

A scan may be running correctly while producing no selected results.

Review the matcher and filter configuration before assuming the target is unavailable.

## 15. Practical Lab

### Lab Environment

Prepare:

- FFUF.
- A local HTTP application.
- A small wordlist.
- An interactive terminal.

Target:

```text
http://127.0.0.1:8000
```

Create a test wordlist:

```text
admin
dashboard
api
settings
profile
users
reports
```

Save it as `paths.txt`.

### Task 1 — Start an Interactive Scan

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt
```

Observe the terminal while the operation runs.

Questions:

1. How does FFUF display progress?
2. How can you access the interactive functionality?
3. Why is an interactive terminal important?

### Task 2 — Inspect Current Results

Use:

```text
show
```

Review the current results.

Document:

- Number of results.
- Status codes.
- Response sizes.
- Interesting paths.

### Task 3 — Save Intermediate Results

Use:

```text
savejson
```

Inspect the generated JSON output.

Questions:

1. Why is JSON useful?
2. What information can be extracted from the output?
3. How could Python process these results?

### Task 4 — Inspect the Queue

Use:

```text
queueshow
```

Observe the queue.

Document:

- Whether pending jobs exist.
- How the queue is represented.
- What information is available.

### Task 5 — Manage a Queued Job

If your lab workflow contains queued jobs, use:

```text
queuedel
```

and:

```text
queueskip
```

Observe the effects.

Do not remove jobs that are needed for your active lab exercise.

### Task 6 — Restart a Job

Use:

```text
restart
```

Observe how the current job behaves.

Compare the restarted operation with the previous execution.

### Task 7 — Refine Result Selection

Start a test with a restrictive matcher.

For example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -mc 200
```

Use the interactive functionality to investigate available matcher and filter adjustments.

Document the changes and their effects.

### Task 8 — Compare Interactive and Non-Interactive Execution

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -noninteractive
```

Compare:

- Terminal interaction.
- Progress visibility.
- Result inspection.
- Automation suitability.
- Output handling.

### Task 9 — Build an Interactive Workflow

Create a workflow that includes:

- Initial FFUF configuration.
- Interactive execution.
- Progress inspection.
- Result review.
- Matcher and filter adjustments.
- Queue management.
- Intermediate result saving.
- Final analysis.

### Task 10 — Write a Technical Report

Include:

- FFUF command.
- Interactive environment.
- Console commands used.
- Queue observations.
- Result inspection.
- Filter changes.
- JSON output.
- Non-interactive comparison.
- Troubleshooting observations.
- Final conclusions.

## 16. Key Takeaways

- FFUF provides an interactive console for managing running fuzzing operations.
- Interactive functionality is useful during longer investigations.
- `queueshow` displays queued jobs.
- `queuedel` deletes a queued job.
- `queueskip` skips a queued job.
- `restart` restarts the current job.
- `show` displays current results.
- `savejson` saves current results in JSON format.
- Interactive functionality can help refine matcher and filter configuration.
- Interactive commands must be entered in the FFUF console.
- `-noninteractive` disables interactive functionality.
- Interactive mode is useful for manual investigation.
- Non-interactive mode is more suitable for automation.
- Always save useful results before restarting or changing an operation.

## 17. Next Lesson

The next lesson explores:

**36 - Scrapers and Data Extraction**

Topics will include:

- Understanding FFUF scraping.
- Extracting useful information from responses.
- The `-scraperfile` option.
- Default scraper behavior.
- Custom scraper configuration.
- Reviewing extracted data.
- Integrating scraper results into analysis workflows.
- Practical data extraction exercises.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF Official CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Source Code](https://github.com/ffuf/ffuf/tree/master)
- [FFUF Official README](https://github.com/ffuf/ffuf/blob/master/README.md)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>