# 28 - Recursive Fuzzing

> **FFUF Master Academy — Part 04: Advanced Features**

## 1. Introduction

Traditional directory fuzzing examines a specific URL path and identifies resources that match the supplied wordlist.

However, discovering a directory does not automatically reveal everything inside it.

Consider the following directory structure:

```text
/
├── admin/
│   ├── dashboard/
│   ├── users/
│   └── settings/
├── api/
│   ├── v1/
│   └── v2/
└── uploads/
    ├── images/
    └── documents/
```

A basic directory fuzzing operation might discover:

```text
/admin/
/api/
/uploads/
```

But it may not automatically inspect their contents.

You would normally need to start additional fuzzing operations against each discovered directory.

FFUF provides **Recursive Fuzzing** to automate this process.

When FFUF discovers a directory that qualifies for recursion, it can automatically create another fuzzing job targeting that directory.

This allows directory discovery to continue through multiple levels in a single execution.

In this lesson, you will learn how recursive fuzzing works, how to configure recursion strategies, how to control depth, and how to manage recursive jobs.

All practical examples are intended for local labs and explicitly authorized testing environments.

## 2. What Is Recursive Fuzzing?

Recursive fuzzing is a technique in which a directory discovery process automatically continues inside discovered directories.

Instead of manually creating a new command for every discovered directory, FFUF manages additional fuzzing jobs.

### 2.1 Traditional Directory Fuzzing

A traditional command:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Suppose the results include:

```text
admin       [Status: 301]
api         [Status: 301]
uploads     [Status: 301]
```

You may need to run separate commands:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/admin/FUZZ
```

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/api/FUZZ
```

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/uploads/FUZZ
```

This becomes inefficient when an application contains many nested directories.

### 2.2 Recursive Directory Fuzzing

FFUF can automate this process:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion
```

When a qualifying directory is discovered, FFUF adds another job to its execution queue.

For example:

```text
Initial job:
http://127.0.0.1:8000/FUZZ

Discovered directory:
/admin/

New job:
http://127.0.0.1:8000/admin/FUZZ
```

If another directory is discovered inside `/admin/`, FFUF can create another job:

```text
http://127.0.0.1:8000/admin/dashboard/FUZZ
```

The process continues according to the selected recursion strategy and depth configuration.

## 3. Enabling Recursive Fuzzing

The primary option is:

```bash
-recursion
```

Example:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion
```

This enables recursive directory scanning.

### 3.1 Important URL Requirement

FFUF recursion has an important restriction:

**The URL supplied through `-u` must end with the `FUZZ` keyword.**

Correct:

```bash
-u http://127.0.0.1:8000/FUZZ
```

Incorrect:

```bash
-u http://127.0.0.1:8000/FUZZ/index.php
```

Incorrect:

```bash
-u http://127.0.0.1:8000/search?path=FUZZ
```

The recursion implementation requires the URL to end with the supported keyword.

### 3.2 Keyword Restriction

Recursive fuzzing supports only the default `FUZZ` keyword.

A named keyword such as `DIR` is not supported for recursion.

For example:

```bash
ffuf \
  -w paths.txt:DIR \
  -u http://127.0.0.1:8000/DIR \
  -recursion
```

This is not a valid recursive fuzzing configuration.

Use the default keyword:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion
```

These restrictions are important when designing recursive fuzzing workflows.

## 4. Understanding the Recursive Execution Process

Recursive fuzzing creates additional jobs when qualifying directories are discovered.

The execution process can be represented as follows:

```text
Start FFUF
    |
    v
Create Initial Fuzzing Job
    |
    v
Process Wordlist
    |
    v
Discover a Directory?
    |
    +---- No ----> Continue Current Job
    |
    +---- Yes
           |
           v
    Check Recursion Rules
           |
           v
    Check Recursion Depth
           |
           +---- Limit Exceeded ----> Ignore New Job
           |
           v
    Add New Job to Queue
           |
           v
    Process Remaining Jobs
           |
           v
    Complete Execution
```

### 4.1 Job Creation

When FFUF identifies a directory that qualifies for recursion, it constructs another URL.

For example:

```text
http://127.0.0.1:8000/admin/
```

Becomes:

```text
http://127.0.0.1:8000/admin/FUZZ
```

The new job reuses the same wordlist and relevant fuzzing configuration.

### 4.2 Job Queue

Recursive jobs are placed in an internal queue.

An example execution sequence:

```text
Job 1:
/

Job 2:
/admin/

Job 3:
/api/

Job 4:
/admin/dashboard/

Job 5:
/api/v1/
```

FFUF processes the jobs as part of the same execution.

You do not need to manually launch a new FFUF process for every discovered directory.

## 5. Recursion Strategies

FFUF supports two recursion strategies:

- `default`
- `greedy`

The strategy determines which discovered results are considered suitable for recursive execution.

The option is:

```bash
-recursion-strategy
```

### 5.1 Default Strategy

The default strategy uses redirect-based directory detection.

FFUF looks for a response indicating that the discovered path redirects to the same path with a trailing slash.

For example:

```text
/admin
```

Returns:

```http
HTTP/1.1 301 Moved Permanently
Location: /admin/
```

This indicates that the application treats `/admin/` as a directory.

FFUF can then create a recursive job for that location.

Example:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy default
```

The `default` strategy is conservative because it relies on redirect behavior to identify directories.

### 5.2 Greedy Strategy

The greedy strategy is more aggressive.

Instead of relying only on directory-style redirects, FFUF recursively processes every match.

Example:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy greedy
```

Suppose the application returns matches for:

```text
/admin
/dashboard
/api
/config
```

The greedy strategy may create recursive jobs for all of them.

This can discover nested resources that do not expose traditional directory redirects.

However, it can also generate significantly more requests and unnecessary jobs.

### 5.3 Default vs Greedy

| Property | Default | Greedy |
|---|---|---|
| Directory detection | Redirect-based | Every match |
| Requires directory-style redirect | Yes, for recursion eligibility | No |
| Recursive job count | Generally lower | Potentially much higher |
| Request volume | More controlled | Can increase significantly |
| Typical use | Conventional directory structures | Applications with non-standard routing |

### 5.4 Choosing a Strategy

Use `default` when:

- The application uses conventional directory redirects.
- You want a more conservative recursive workflow.
- You want to reduce unnecessary recursive jobs.

Consider `greedy` when:

- The application does not expose directories through redirects.
- Interesting paths may return successful responses without trailing-slash redirects.
- You are working with a controlled test environment and can manage the additional request volume.

## 6. Controlling Recursion Depth

Recursive fuzzing can continue through multiple directory levels.

Without a depth limit, FFUF continues creating recursive jobs as long as qualifying directories are discovered.

The option:

```bash
-recursion-depth
```

controls the maximum recursion depth.

### 6.1 Understanding Depth Levels

Consider this directory structure:

```text
/
└── admin/
    └── dashboard/
        └── reports/
            └── monthly/
```

The levels can be represented as:

| Level | Directory | Depth |
|---|---|---:|
| Initial location | `/` | 0 |
| First discovered directory | `/admin/` | 1 |
| Second discovered directory | `/admin/dashboard/` | 2 |
| Third discovered directory | `/admin/dashboard/reports/` | 3 |
| Fourth discovered directory | `/admin/dashboard/reports/monthly/` | 4 |

### 6.2 Limiting Depth to One

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 1
```

This allows the initial scan and one level of recursive discovery.

### 6.3 Limiting Depth to Two

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2
```

This allows recursion through two directory levels.

### 6.4 Unlimited Depth

The default depth is:

```text
0
```

A value of `0` means unlimited recursion depth.

Example:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 0
```

Unlimited depth does not mean infinite execution in every situation. Recursion still depends on discovering qualifying results, available jobs, and other execution limits.

### 6.5 Depth Limit Warnings

When FFUF discovers a directory beyond the configured depth, it does not create another recursive job for that directory.

It can report a warning similar to:

```text
[WARN] Directory found, but recursion depth exceeded.
Ignoring: http://127.0.0.1:8000/admin/deeper/
```

The directory has been discovered, but FFUF does not continue scanning inside it.

## 7. Recursive Fuzzing and Request Volume

Recursive fuzzing can significantly increase the total number of requests.

Suppose:

- The initial wordlist contains 1,000 entries.
- The initial scan discovers 5 qualifying directories.
- Each recursive job also discovers 3 additional directories.

The total number of requests can grow quickly.

A simplified example:

| Level | Jobs | Requests per job | Total requests |
|---|---:|---:|---:|
| Initial | 1 | 1,000 | 1,000 |
| Level 1 | 5 | 1,000 | 5,000 |
| Level 2 | 15 | 1,000 | 15,000 |
| **Total** | **21** | | **21,000** |

This is an illustrative calculation, not a prediction of actual FFUF behavior.

The actual request count depends on:

- Wordlist size.
- Number of discovered matches.
- Selected recursion strategy.
- Recursion depth.
- Response filtering.
- Application behavior.

### 7.1 Why Request Planning Matters

Recursive fuzzing can create many jobs.

Before running it, consider:

- Whether the wordlist is appropriate.
- Whether the depth limit is necessary.
- Whether greedy recursion is justified.
- Whether the application can handle the request volume.
- Whether execution time should be limited.

## 8. Controlling Recursive Execution Time

FFUF provides two useful time-limit options:

```bash
-maxtime
```

and:

```bash
-maxtime-job
```

These options become particularly useful when recursion creates multiple jobs.

### 8.1 Maximum Total Execution Time

`-maxtime` limits the total execution time of the FFUF process.

Example:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -maxtime 300
```

The complete execution is limited to 300 seconds.

### 8.2 Maximum Time Per Job

`-maxtime-job` limits the execution time of an individual job.

Example:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -maxtime-job 60
```

Each job receives a maximum execution time of 60 seconds.

When a job reaches its limit, FFUF can move on to the next queued job.

### 8.3 Combining Both Options

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -maxtime 300 \
  -maxtime-job 60
```

This configuration limits:

- The complete operation to 300 seconds.
- Each individual job to 60 seconds.

This provides more control over recursive execution.

## 9. Managing Recursive Jobs

Recursive fuzzing uses a job queue.

FFUF's interactive console provides commands for inspecting and managing that queue.

Important commands include:

| Command | Purpose |
|---|---|
| `queueshow` | Display queued jobs |
| `queuedel` | Remove a queued job |
| `queueskip` | Skip the current job and move to the next |

### 9.1 Viewing the Queue

Use:

```text
queueshow
```

This displays the jobs currently waiting for execution.

It is useful when a recursive scan discovers many directories.

### 9.2 Removing a Job

Use:

```text
queuedel
```

This allows you to remove a queued job that you do not want FFUF to execute.

### 9.3 Skipping a Job

Use:

```text
queueskip
```

This skips the current job and moves execution to the next queued job.

### 9.4 Why Queue Management Matters

Queue management is especially useful when:

- Using greedy recursion.
- A particular directory produces too many unnecessary jobs.
- You want to prioritize certain areas.
- You need to control the scope of a running test.

The interactive console is covered in greater detail in Lesson 35.

## 10. Recursive Fuzzing with Autocalibration

Recursive fuzzing can be combined with autocalibration.

Example:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -ac
```

This configuration enables:

- Recursive directory discovery.
- A maximum recursion depth of two.
- Automatic response calibration.

Autocalibration can help reduce generic responses during recursive discovery.

However, it does not guarantee that every recursive job will be free of false positives.

Inspect the results and verify discovered resources.

## 11. Common Recursive Fuzzing Mistakes

### 11.1 URL Does Not End with FUZZ

Incorrect:

```bash
-u http://127.0.0.1:8000/FUZZ/index.php
```

Correct:

```bash
-u http://127.0.0.1:8000/FUZZ
```

Recursive fuzzing requires the URL to end with the default keyword.

### 11.2 Using a Custom Keyword

Incorrect:

```bash
ffuf \
  -w paths.txt:DIR \
  -u http://127.0.0.1:8000/DIR \
  -recursion
```

Use the default keyword:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion
```

### 11.3 Assuming Every Match Is a Directory

The default strategy uses redirect-based directory detection.

A normal response does not automatically mean FFUF will recursively scan that path.

Use the greedy strategy when recursive processing of every match is appropriate.

### 11.4 Forgetting the Depth Limit

Unlimited recursion can create a large number of jobs.

Set an appropriate depth limit when the expected directory structure is known.

### 11.5 Using Greedy Without Considering Request Volume

Greedy recursion can create many additional jobs.

Start with a smaller wordlist and a limited depth in controlled environments.

### 11.6 Ignoring Time Limits

Large recursive operations can take longer than expected.

Consider using `-maxtime` and `-maxtime-job` to control execution.

### 11.7 Misunderstanding Recursive Results

A discovered path is not automatically a confirmed application feature.

Inspect its response and verify whether it represents a real resource.

## 12. Recommended Recursive Fuzzing Workflow

A controlled recursive fuzzing workflow can follow these stages.

### Stage 1 — Initial Discovery

Start with a normal directory fuzzing operation.

Identify the application's response patterns.

### Stage 2 — Enable Recursion

Use:

```bash
-recursion
```

### Stage 3 — Select a Strategy

Choose:

- `default` for redirect-based directory discovery.
- `greedy` for recursive processing of every match.

### Stage 4 — Set a Depth Limit

Use:

```bash
-recursion-depth 2
```

Adjust the depth according to the lab's structure.

### Stage 5 — Configure Time Limits

Consider:

```bash
-maxtime 300
-maxtime-job 60
```

### Stage 6 — Review the Job Queue

Use the interactive console to inspect and manage recursive jobs.

### Stage 7 — Analyze Results

Identify:

- Discovered directories.
- Nested resources.
- Repeated responses.
- Potential false positives.
- Paths that require manual verification.

### Stage 8 — Document the Results

Record the configuration, execution behavior, and discovered directory structure.

## 13. Practical Lab

This lab uses a local web application with a nested directory structure.

Example target:

```text
http://127.0.0.1:8000/FUZZ
```

Example application structure:

```text
/
├── admin/
│   ├── dashboard/
│   └── users/
├── api/
│   ├── v1/
│   └── v2/
└── uploads/
    ├── images/
    └── documents/
```

Create a wordlist named `paths.txt`:

```text
admin
dashboard
users
api
v1
v2
uploads
images
documents
settings
reports
```

### Task 1 — Perform Basic Directory Discovery

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Record the discovered directories.

Questions:

1. Which directories were discovered?
2. Which HTTP status codes were returned?
3. Did any results indicate directory-style redirects?

### Task 2 — Enable Recursive Fuzzing

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion
```

Observe the output.

Questions:

1. Did FFUF create additional jobs?
2. Which directories were selected for recursion?
3. How did the job queue change?

### Task 3 — Set Recursion Depth to One

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 1
```

Questions:

1. How many directory levels were scanned?
2. Were deeper directories discovered?
3. What happened when the depth limit was reached?

### Task 4 — Set Recursion Depth to Two

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2
```

Compare the results with Task 3.

Questions:

1. Which additional directories were discovered?
2. Did the number of jobs increase?
3. How does depth affect request volume?

### Task 5 — Compare Recursion Strategies

Run the default strategy:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy default
```

Then run greedy:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy greedy
```

Questions:

1. Which strategy created more recursive jobs?
2. Did every match become a recursive candidate with greedy?
3. What are the advantages of the default strategy?

### Task 6 — Combine Recursion and Autocalibration

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -ac
```

Questions:

1. What does autocalibration contribute?
2. Did the number of displayed results change?
3. Why should interesting results still be verified?

### Task 7 — Apply Execution Time Limits

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -maxtime 300 \
  -maxtime-job 60
```

Questions:

1. What does `-maxtime` control?
2. What does `-maxtime-job` control?
3. Why are both useful for recursive execution?

### Task 8 — Inspect the Recursive Queue

During an interactive recursive scan, use:

```text
queueshow
```

Explore the other queue commands:

```text
queuedel
queueskip
```

Questions:

1. How can you inspect pending jobs?
2. How can you remove an unnecessary job?
3. How can you skip the current job?

### Task 9 — Build a Directory Tree

Based on your results, construct a directory tree showing all discovered paths.

For example:

```text
/
├── admin/
│   ├── dashboard/
│   └── users/
├── api/
│   ├── v1/
│   └── v2/
└── uploads/
    ├── images/
    └── documents/
```

Only include directories confirmed by your lab results.

### Task 10 — Write a Recursive Fuzzing Report

Your report should include:

- Target endpoint.
- Initial directory discovery results.
- Recursion configuration.
- Selected recursion strategy.
- Maximum depth.
- Execution time limits.
- Number of recursive jobs.
- Discovered directory structure.
- False-positive observations.
- Verification results.
- Final assessment.

Perform all testing within your authorized local lab.

## 14. Key Takeaways

- Recursive fuzzing automates directory discovery across nested paths.
- `-recursion` enables recursive scanning.
- Recursive URLs must end with the default `FUZZ` keyword.
- Custom fuzzing keywords are not supported for recursion.
- FFUF creates additional jobs when qualifying directories are discovered.
- The default strategy uses redirect-based directory detection.
- The greedy strategy recursively processes every match.
- `-recursion-depth` controls the maximum recursion depth.
- A depth of `0` means unlimited recursion.
- Recursive operations can significantly increase request volume.
- `-maxtime` controls total execution time.
- `-maxtime-job` controls execution time per job.
- `queueshow`, `queuedel`, and `queueskip` help manage recursive jobs.
- Autocalibration can be combined with recursive fuzzing.
- Recursive results still require manual verification.

## 15. Next Lesson

The next lesson explores:

**29 - Recursion Strategies and Depth**

Topics will include:

- Default vs greedy recursion in greater detail.
- Directory detection behavior.
- Recursion depth planning.
- Recursive job management.
- Request-volume estimation.
- Performance and execution boundaries.
- Practical recursion strategy exercises.

## References

- [FFUF Official Wiki — Recursion](https://github.com/ffuf/ffuf/wiki/Recursion)
- [FFUF Official Wiki — CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official README — Maximum Execution Time](https://github.com/ffuf/ffuf#maximum-execution-time)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>