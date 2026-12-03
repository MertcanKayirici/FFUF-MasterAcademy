# 29 - Interactive Console and Job Management

> **FFUF Master Academy — Course 29**

## 1. Introduction

FFUF provides an interactive console that allows users to control an ongoing fuzzing operation without terminating the process.

During a fuzzing operation, you may discover that:

- Too many responses are being displayed.
- Your current filters are not effective.
- The request rate needs to be adjusted.
- Recursive fuzzing has created unnecessary jobs.
- You want to inspect the results collected so far.
- You need to save results before the operation finishes.

Normally, changing command-line options would require restarting FFUF.

However, the interactive console allows several settings and operations to be managed while FFUF is running.

This lesson explores the interactive console, its available commands, and recursive job management.

## 2. Understanding Interactive Mode

Interactive mode is a command interface that becomes available while FFUF is executing.

It allows you to pause the current fuzzing operation and perform certain management tasks.

The interactive console is enabled by default.

### Basic Workflow

```text
Start FFUF
    |
    v
Fuzzing in Progress
    |
    v
Press ENTER
    |
    v
Interactive Console
    |
    +----------------------+
    |                      |
    v                      v
Adjust Settings       Manage Results
    |                      |
    +----------+-----------+
               |
               v
          Type resume
               |
               v
       Fuzzing Continues
```

The important point is that entering interactive mode does not terminate the current FFUF process.

It temporarily pauses the generation of new requests while allowing you to manage the current job.

## 3. Entering Interactive Mode

To enter interactive mode, press `ENTER` while FFUF is running in a terminal.

### Example Command

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ
```

While the scan is running, press:

```text
ENTER
```

FFUF displays a message similar to:

```text
entering interactive mode
type "help" for a list of commands, or ENTER to resume.
>
```

You are now inside the interactive console.

### Returning to the Scan

You can resume the operation by pressing `ENTER` again.

Alternatively, type:

```text
resume
```

The current fuzzing job continues from where it was paused.

## 4. Understanding the Help Command

The `help` command displays the available interactive commands.

### Syntax

```text
help
```

You can also use:

```text
?
```

The available commands include:

| Command | Purpose |
|---|---|
| `fc` | Reconfigure status code filter |
| `afc` | Append to status code filter |
| `fl` | Reconfigure line count filter |
| `afl` | Append to line count filter |
| `fw` | Reconfigure word count filter |
| `afw` | Append to word count filter |
| `fs` | Reconfigure response size filter |
| `afs` | Append to response size filter |
| `ft` | Reconfigure response time filter |
| `aft` | Append to response time filter |
| `rate` | Change request rate |
| `queueshow` | Display the job queue |
| `queuedel` | Delete a queued job |
| `queueskip` | Skip the current queued job |
| `restart` | Restart the current job |
| `resume` | Resume fuzzing |
| `show` | Display current results |
| `savejson` | Save current matches as JSON |
| `help` | Display available commands |

The exact available commands depend on the FFUF version.

## 5. Understanding Filter Management

One of the most useful features of interactive mode is the ability to modify filters while a scan is running.

You do not need to terminate the process just because the current results contain too much noise.

FFUF supports two types of filter commands:

- Reconfigure an existing filter.
- Append an additional filter value.

### Reconfiguring a Status Code Filter

The `fc` command replaces the current status code filter.

Syntax:

```text
fc VALUE
```

Example:

```text
fc 302
```

This configures the status code filter to exclude responses with status code `302`.

You can also clear the filter:

```text
fc none
```

### Appending a Status Code Filter

The `afc` command appends another status code to the existing filter.

Syntax:

```text
afc VALUE
```

Example:

```text
afc 403
```

If the current filter excludes `302`, this command also adds `403`.

### Reconfiguring vs. Appending

| Command | Behavior |
|---|---|
| `fc 302` | Replaces the status code filter |
| `afc 403` | Adds `403` to the existing filter |
| `fc none` | Clears the status code filter |

The same pattern applies to line count, word count, response size, and response time filters.

## 6. Managing Line Count Filters

FFUF supports interactive line count filtering through:

- `fl`
- `afl`

### Reconfigure the Filter

```text
fl 20
```

This excludes responses containing 20 lines.

You can also configure a range:

```text
fl 20-50
```

This excludes responses with line counts between 20 and 50.

### Append Another Value

```text
afl 100
```

This adds another line-count filter.

### Clear the Filter

```text
fl none
```

This removes the current line-count filter.

## 7. Managing Word Count Filters

The interactive console also supports word count filtering.

Available commands:

- `fw`
- `afw`

### Example

```text
fw 150
```

This excludes responses containing 150 words.

### Using a Range

```text
fw 100-200
```

This excludes responses with word counts between 100 and 200.

### Appending Another Value

```text
afw 250
```

This adds another word-count filter.

### Clearing the Filter

```text
fw none
```

This clears the word-count filter.

## 8. Managing Response Size Filters

Response size filtering is useful when many requests return responses with identical sizes.

Available commands:

- `fs`
- `afs`

### Reconfigure the Filter

```text
fs 1200
```

This excludes responses with a size of 1200 bytes.

### Configure a Range

```text
fs 1000-2000
```

This excludes responses with sizes between 1000 and 2000 bytes.

### Append Another Value

```text
afs 2500
```

This adds another response-size filter.

### Clear the Filter

```text
fs none
```

This clears the current response-size filter.

## 9. Managing Response Time Filters

FFUF also allows response time filtering during execution.

Available commands:

- `ft`
- `aft`

### Example

```text
ft 100
```

This excludes responses whose response time is 100 milliseconds.

### Configure a Range

```text
ft 100-500
```

This excludes responses with response times between 100 and 500 milliseconds.

### Append Another Value

```text
aft 700
```

This adds another response-time filter.

### Clear the Filter

```text
ft none
```

This clears the response-time filter.

### Filter Command Summary

| Attribute | Replace Filter | Append Filter |
|---|---|---|
| Status code | `fc` | `afc` |
| Line count | `fl` | `afl` |
| Word count | `fw` | `afw` |
| Response size | `fs` | `afs` |
| Response time | `ft` | `aft` |

## 10. Understanding How Filter Changes Affect Existing Results

An important feature of the interactive console is that filter changes are applied to results already collected in memory.

For example, imagine FFUF has discovered these responses:

```text
/admin       200
/login       200
/redirect    302
/dashboard   200
```

You decide that redirects are not useful.

Enter interactive mode and execute:

```text
fc 302
```

FFUF reapplies the new filter to the collected results.

The displayed results are updated accordingly.

### Important Limitation

Filtering only removes results.

It cannot restore responses that were already discarded by earlier filters.

For example:

1. You run FFUF with `-fc 404`.
2. Responses with status code `404` are filtered out.
3. Later, you clear the status filter using `fc none`.
4. Previously discarded `404` responses cannot be recovered from memory.

If you need to collect those responses again, use:

```text
restart
```

This resets and reruns the current job from the beginning.

## 11. Adjusting Request Rate During Execution

FFUF allows you to change the request rate without restarting the current job.

The interactive command is:

```text
rate VALUE
```

### Example

```text
rate 20
```

This changes the request rate to 20 requests per second.

You can also reduce the rate:

```text
rate 5
```

Or remove the configured rate limit:

```text
rate 0
```

A value of `0` means that no request-rate limit is configured.

### Practical Scenario

Suppose your current fuzzing operation is generating too many requests.

Instead of stopping the scan, enter interactive mode and execute:

```text
rate 5
```

The current job continues with the updated request rate after resuming.

This is useful when you need to adjust traffic intensity during a test.

## 12. Understanding the Recursive Job Queue

FFUF supports recursive fuzzing.

When recursion is enabled, discovered directories can create additional fuzzing jobs.

These jobs are placed in a queue.

For example:

```text
/
├── admin/
├── backup/
├── images/
└── api/
```

If recursive fuzzing is enabled, FFUF may create additional jobs for discovered directories.

The job queue manages these operations.

### Basic Job Queue Structure

```text
             Current Job
                  |
                  v
             Job Queue
                  |
        +---------+---------+
        |         |         |
        v         v         v
      Job 1     Job 2     Job 3
        |         |         |
        v         v         v
     /admin    /backup    /api
```

The interactive console provides commands to inspect and manage this queue.

## 13. Viewing the Job Queue with `queueshow`

The `queueshow` command displays the current job queue.

### Syntax

```text
queueshow
```

Example output:

```text
[0] Current job
[1] /admin/FUZZ
[2] /backup/FUZZ
[3] /api/FUZZ
```

The active job is represented by index `0`.

The remaining entries represent queued jobs.

This command is particularly useful when recursive fuzzing generates more jobs than expected.

## 14. Deleting a Queued Job with `queuedel`

Sometimes a queued job is unnecessary.

The `queuedel` command removes a selected job from the queue.

### Syntax

```text
queuedel NUMBER
```

Example:

```text
queuedel 2
```

This deletes the job at queue index `2`.

### Important Consideration

Queue indices are based on the current queue state.

Always run:

```text
queueshow
```

before deleting a job.

This helps ensure that you remove the intended entry.

Deleting a queued job does not undo requests that were already processed.

## 15. Skipping the Current Job with `queueskip`

The `queueskip` command abandons the current job and advances to the next queued job.

### Syntax

```text
queueskip
```

### Example Scenario

Suppose the queue contains:

```text
[0] /admin/FUZZ
[1] /backup/FUZZ
[2] /api/FUZZ
```

You decide that the current `/admin/` job is no longer necessary.

Execute:

```text
queueskip
```

FFUF abandons the current job and moves to the next queued job.

### Difference Between Queue Commands

| Command | Behavior |
|---|---|
| `queueshow` | Displays queued jobs |
| `queuedel NUMBER` | Deletes a selected queued job |
| `queueskip` | Abandons the current job and advances |

These commands provide basic control over recursive fuzzing operations.

## 16. Restarting the Current Job

The `restart` command resets and reruns the current FFUF job.

### Syntax

```text
restart
```

This is useful when:

- You want to rerun a job after changing filters.
- Earlier filters removed results that you now want to collect.
- You need a fresh execution of the current job.

### Important Behavior

Restarting is not the same as resuming.

| Command | Behavior |
|---|---|
| `resume` | Continues the current job |
| `restart` | Resets and reruns the current job |

Restarting can generate requests again, so consider the impact on the target before using it.

## 17. Displaying Results with `show`

The `show` command displays the current results collected by FFUF.

### Syntax

```text
show
```

This is useful when:

- You want to review matches while paused.
- Results were collected while you were using the console.
- You changed filters and want to inspect the updated result set.

### Results Collected While Paused

Entering interactive mode pauses new request generation, but requests already in progress may still finish.

Their results are recorded but held back from normal console output while the interactive prompt is active.

The prompt may display:

```text
[3 new] >
```

After resuming, FFUF reports the number of new matches collected while paused.

You can use:

```text
show
```

to display the current matches.

These results are still part of the job and can also be included when saving the results.

## 18. Saving Results with `savejson`

FFUF allows you to save the current matches without waiting for the entire scan to finish.

The interactive command is:

```text
savejson FILENAME
```

### Example

```text
savejson partial-results.json
```

This writes the current matches to a JSON file.

### Why Is This Useful?

You may want to save results when:

- A scan is taking longer than expected.
- You need to review current findings.
- You want to preserve the current result set.
- You need to stop the operation after collecting useful information.

### Important Consideration

`savejson` saves the current matches.

It does not save the entire internal execution state or create a resumable checkpoint.

The JSON file contains results, not a complete continuation of the running job.

## 19. Disabling Interactive Mode

Interactive mode is useful when running FFUF manually.

However, it may not be appropriate for:

- Automated scripts.
- CI/CD pipelines.
- Background processes.
- Shell pipelines.
- Environments without a real interactive terminal.

FFUF provides the `-noninteractive` option to disable the interactive console.

### Basic Syntax

```bash
-noninteractive
```

### Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -noninteractive
```

In this configuration, FFUF does not provide the interactive console functionality.

### When Should You Use It?

| Environment | Recommended Setting |
|---|---|
| Manual terminal testing | Interactive mode enabled |
| Automated scripts | `-noninteractive` |
| CI/CD execution | `-noninteractive` |
| Shell pipelines | `-noninteractive` |
| Background execution | `-noninteractive` |

Disabling interactive mode makes execution more predictable in non-interactive environments.

## 20. Practical Workflow

The following workflow demonstrates how interactive console commands can be used during a controlled fuzzing operation.

### Step 1 — Start FFUF

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -rate 10
```

### Step 2 — Enter Interactive Mode

Press:

```text
ENTER
```

### Step 3 — Inspect Available Commands

```text
help
```

Review the available interactive commands.

### Step 4 — Adjust the Status Code Filter

```text
fc 302
```

Exclude redirect responses.

### Step 5 — Adjust the Request Rate

```text
rate 5
```

Reduce the request rate to five requests per second.

### Step 6 — Review Current Results

```text
show
```

Inspect the matches collected so far.

### Step 7 — Save Current Results

```text
savejson partial-results.json
```

Save the current matches.

### Step 8 — Resume the Operation

```text
resume
```

FFUF continues the current job.

## 21. Common Mistakes

| Mistake | Explanation | Solution |
|---|---|---|
| Expecting interactive mode to terminate FFUF | It pauses the current operation instead | Use `resume` to continue |
| Confusing `fc` and `afc` | One replaces the filter; the other appends | Understand replacement and append behavior |
| Expecting cleared filters to restore discarded results | Filtered-out responses are not retained | Use `restart` when a fresh run is required |
| Deleting the wrong queued job | Queue indices may change | Run `queueshow` first |
| Confusing `queueskip` and `queuedel` | They perform different queue operations | Use the correct command |
| Assuming `savejson` creates a checkpoint | It saves matches, not execution state | Preserve the original command if you need to rerun |
| Using interactive mode in automation | Automated environments may not have a usable terminal | Use `-noninteractive` |
| Forgetting to resume | The job remains paused | Press ENTER or use `resume` |

## 22. Practical Exercise

Use a local test application or another explicitly authorized target.

### Task 1 — Start an Interactive Scan

Run:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Press `ENTER` while the scan is running.

Confirm that the interactive console opens.

### Task 2 — Explore the Help Menu

Execute:

```text
help
```

Identify the available filter, rate, queue, and output commands.

### Task 3 — Change a Filter

Execute:

```text
fc 302
```

Then inspect the results:

```text
show
```

Explain how the displayed results changed.

### Task 4 — Append Another Filter

Execute:

```text
afc 403
```

Explain the difference between `fc` and `afc`.

### Task 5 — Change Request Rate

Execute:

```text
rate 5
```

Resume the scan and observe the request rate.

### Task 6 — Save Current Results

Enter interactive mode and execute:

```text
savejson exercise-results.json
```

Verify that the JSON file was created.

### Task 7 — Test Recursive Queue Management

Run FFUF with recursion against a local application:

```bash
ffuf \
  -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2
```

Enter interactive mode and execute:

```text
queueshow
```

Inspect the queued jobs.

### Task 8 — Test Non-Interactive Mode

Run:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -noninteractive
```

Observe the difference in console behavior.

### Task 9 — Analysis

Answer these questions:

1. How do you enter interactive mode?
2. How do you resume a paused job?
3. What is the difference between `fc` and `afc`?
4. Which command changes the request rate?
5. What does `queueshow` display?
6. What is the difference between `queuedel` and `queueskip`?
7. What happens when you execute `restart`?
8. What does `savejson` save?
9. Why can clearing a filter not restore previously discarded results?
10. When should `-noninteractive` be used?

## 23. Key Takeaways

- FFUF includes an interactive console enabled by default.
- Pressing `ENTER` during execution pauses new request generation and opens the console.
- `resume` continues the current job.
- `fc`, `fl`, `fw`, `fs`, and `ft` reconfigure filters.
- `afc`, `afl`, `afw`, `afs`, and `aft` append filter values.
- Filter changes are applied to results already collected in memory.
- Previously discarded results cannot be restored by clearing a filter.
- `rate` changes the request rate during execution.
- `queueshow`, `queuedel`, and `queueskip` manage recursive jobs.
- `restart` resets and reruns the current job.
- `show` displays current matches.
- `savejson` saves current matches without waiting for the job to finish.
- `-noninteractive` disables the interactive console for automated environments.

## 24. Next Lesson

In the next lesson, we will explore **Scrapers and Response Extraction**.

We will learn how FFUF extracts useful information from HTTP responses, works with scraper configurations, and identifies interesting content during fuzzing.

## References

- [FFUF Official Documentation — Interactive Console](https://github.com/ffuf/ffuf/wiki/Interactive-console)
- [FFUF Official CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Documentation — Recursion](https://github.com/ffuf/ffuf/wiki/Recursion)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>