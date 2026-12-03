# 23 - Recursive Fuzzing

> **FFUF Master Academy — Course 23**

## 1. Introduction

Directory and file fuzzing can reveal interesting resources within a web application.

However, discovering a directory does not mean that its contents have also been explored.

For example, finding `/admin` may reveal another layer of resources:

```text
/admin/
/admin/login
/admin/dashboard
/admin/config
```

Manually restarting FFUF for every discovered directory can become time-consuming.

FFUF provides **Recursive Fuzzing** to automate this process.

Recursive fuzzing allows FFUF to discover directories and automatically start new fuzzing jobs inside them.

## 2. Understanding Recursive Fuzzing

Recursive fuzzing is a technique in which discovered directories become new targets for additional fuzzing operations.

Consider the following directory structure:

```text
/
├── admin/
│   ├── login/
│   └── config/
├── api/
│   ├── v1/
│   └── v2/
└── backup/
```

A normal directory scan may discover:

```text
/admin
/api
/backup
```

A recursive scan can continue exploring the discovered directories:

```text
/admin/FUZZ
/api/FUZZ
/backup/FUZZ
```

If additional directories are discovered, FFUF can create further jobs.

This process continues according to the selected recursion strategy and depth limit.

## 3. Enabling Recursive Fuzzing

The `-recursion` option enables recursive scanning.

### Basic Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -recursion
```

This command:

1. Starts fuzzing the root path.
2. Identifies potential directories.
3. Adds discovered directories to the recursion queue.
4. Starts additional fuzzing jobs inside those directories.

### Important Requirements

FFUF recursion has two important restrictions:

- Only the `FUZZ` keyword is supported.
- The target URL must end with `FUZZ`.

Correct:

```bash
-u http://127.0.0.1:8080/FUZZ
```

Incorrect:

```bash
-u http://127.0.0.1:8080/FUZZ/index.php
```

The URL structure is important because FFUF appends new fuzzing paths to discovered directories.

## 4. Understanding Recursion Depth

Recursive scanning can continue through multiple directory levels.

However, scanning without a depth limit may produce a large number of requests.

The `-recursion-depth` option controls the maximum recursion depth.

### Basic Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -recursion \
  -recursion-depth 2
```

This limits recursive scanning to two levels below the initial scan.

### Understanding Depth Levels

Consider this directory structure:

```text
/
└── admin/
    └── config/
        └── backup/
```

The recursion levels can be represented as:

| Level | Directory |
|---|---|
| 0 | `/` |
| 1 | `/admin/` |
| 2 | `/admin/config/` |
| 3 | `/admin/config/backup/` |

With a depth limit of `2`, FFUF does not continue recursively into level 3.

### Default Depth

The default value is `0`, which means unlimited recursion depth.

Example:

```bash
-recursion-depth 0
```

For controlled testing, specifying a reasonable depth is often preferable.

## 5. Understanding Recursion Strategies

FFUF provides two recursion strategies:

- `default`
- `greedy`

The `-recursion-strategy` option selects the strategy.

### Default Strategy

The default strategy is conservative.

FFUF recursively scans directories when the server indicates that the discovered path is a directory, typically through a redirect to the same path with a trailing slash.

For example:

```http
HTTP/1.1 301 Moved Permanently
Location: /admin/
```

The redirect from `/admin` to `/admin/` provides an indication that the path represents a directory.

Example:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -recursion \
  -recursion-strategy default
```

### Greedy Strategy

The greedy strategy recursively scans every matched result.

It does not require the server to explicitly identify a result as a directory through a trailing-slash redirect.

Example:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -recursion \
  -recursion-strategy greedy
```

This can discover additional paths when an application does not use conventional directory redirects.

However, it can also generate significantly more requests.

### Strategy Comparison

| Feature | Default | Greedy |
|---|---|---|
| Recursion condition | Directory-like redirect behavior | Every matched result |
| Request volume | Generally lower | Potentially much higher |
| Directory discovery | Conservative | Broad |
| Best use | Conventional directory structures | Applications with unusual routing behavior |

## 6. Understanding Recursive Jobs

When FFUF discovers a directory that qualifies for recursion, it creates a new job.

Each job represents a separate fuzzing operation against a discovered path.

Example:

```text
Initial Target:
http://127.0.0.1:8080/FUZZ
```

Suppose FFUF discovers:

```text
/admin/
/api/
```

It can create the following jobs:

```text
Job 1:
http://127.0.0.1:8080/admin/FUZZ

Job 2:
http://127.0.0.1:8080/api/FUZZ
```

Each job reuses the configured wordlist and fuzzing options.

### Example Output

A recursive scan may display messages similar to:

```text
[INFO] Adding a new job to the queue:
http://127.0.0.1:8080/admin/FUZZ
```

This indicates that FFUF has scheduled another fuzzing operation.

The original job continues while additional jobs are processed.

## 7. Controlling Recursive Execution Time

Recursive scans can take significantly longer than ordinary fuzzing operations.

FFUF provides two options for controlling execution time:

| Option | Description |
|---|---|
| `-maxtime` | Maximum execution time for the entire process |
| `-maxtime-job` | Maximum execution time for an individual job |

### Maximum Time for the Entire Scan

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -recursion \
  -maxtime 300
```

This limits the overall execution time to 300 seconds.

### Maximum Time per Job

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -recursion \
  -recursion-depth 3 \
  -maxtime-job 60
```

Each individual job is limited to 60 seconds.

### Combining Both Options

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -recursion \
  -recursion-depth 3 \
  -maxtime 300 \
  -maxtime-job 60
```

This provides two levels of execution control:

- The entire process cannot exceed the configured overall limit.
- Individual jobs are limited separately.

## 8. Recursive Fuzzing with Matchers and Filters

Recursive fuzzing can be combined with matchers and filters.

This helps control which responses are displayed and which results qualify for further investigation.

### Example — Status Code Matching

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -recursion \
  -mc 200,301,302,403
```

### Example — Filtering Generic Responses

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -recursion \
  -ac
```

Autocalibration can help reduce repetitive responses during recursive scanning.

### Important Consideration

Matchers and filters influence which responses FFUF retains.

If an interesting directory response is excluded, it may not be available for the expected recursive discovery workflow.

Therefore, avoid overly restrictive response conditions until the application's behavior is understood.

## 9. Recursive Fuzzing Workflow

A structured workflow helps keep recursive scans manageable.

### Step 1 — Start with a Normal Directory Scan

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ
```

Identify how the application responds to different paths.

### Step 2 — Enable Recursion

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -recursion
```

Observe the directories discovered and the jobs created.

### Step 3 — Set a Depth Limit

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -recursion \
  -recursion-depth 2
```

Limit how deeply FFUF explores the directory structure.

### Step 4 — Select a Strategy

Use the default strategy for conventional directory redirects.

Use greedy when broader recursion is needed and the increased request volume is acceptable.

### Step 5 — Control Execution Time

Consider using:

```bash
-maxtime 300 -maxtime-job 60
```

### Step 6 — Review the Results

Organize discovered paths by directory level and investigate interesting resources individually.

## 10. Common Mistakes

| Mistake | Explanation | Solution |
|---|---|---|
| Forgetting `-recursion` | Recursive scanning is disabled by default | Enable the option |
| URL does not end in `FUZZ` | FFUF requires the keyword at the end of the URL | Correct the target URL |
| Using multiple fuzzing keywords | Recursion supports only `FUZZ` | Use the supported keyword |
| Unlimited recursion without planning | Can generate excessive requests | Set `-recursion-depth` |
| Using greedy unnecessarily | Every match may generate another job | Start with the default strategy |
| Ignoring execution time | Recursive jobs can run for a long time | Configure time limits |
| Filtering directory responses | Interesting paths may be excluded | Review matcher and filter settings |
| Assuming every match is a directory | Greedy mode can recurse into non-directory resources | Validate discovered paths |

## 11. Practical Exercise

Use a local test application or another explicitly authorized target.

### Task 1 — Basic Recursive Scan

Run:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -recursion
```

Observe:

- Which directories are discovered?
- Which new jobs are created?
- How does FFUF display recursive activity?

### Task 2 — Set Recursion Depth

Run:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -recursion \
  -recursion-depth 2
```

Compare the discovered directory levels with the previous scan.

### Task 3 — Compare Recursion Strategies

Run the default strategy:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -recursion \
  -recursion-strategy default
```

Then run greedy:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -recursion \
  -recursion-strategy greedy
```

Compare the number of jobs and requests generated.

### Task 4 — Control Execution Time

Run:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8080/FUZZ \
  -recursion \
  -recursion-depth 3 \
  -maxtime 300 \
  -maxtime-job 60
```

Observe how the execution limits affect the scan.

### Task 5 — Analysis

Answer these questions:

1. What is recursive fuzzing?
2. Which option enables recursion?
3. Why must the target URL end with `FUZZ`?
4. What is the default recursion strategy?
5. What is the difference between default and greedy recursion?
6. What does `-recursion-depth 0` mean?
7. What is the difference between `-maxtime` and `-maxtime-job`?
8. Why can greedy recursion generate significantly more requests?

## 12. Key Takeaways

- Recursive fuzzing automatically explores discovered directories.
- `-recursion` enables recursive scanning.
- Recursion supports only the `FUZZ` keyword.
- The target URL must end with `FUZZ`.
- `-recursion-depth` controls the maximum recursion depth.
- A depth value of `0` means unlimited recursion.
- The default strategy relies on directory-like redirect behavior.
- Greedy recursion creates new jobs for every matched result.
- `-maxtime` controls the overall execution time.
- `-maxtime-job` controls the execution time of individual jobs.
- Recursive scans should be planned carefully to avoid unnecessary requests.

## 13. Next Lesson

In the next lesson, we will explore **Encoders and Payload Transformation**.

We will learn how FFUF transforms input values, how encoding affects HTTP requests, and how payload transformation can help test applications with different input-handling behavior.

## References

- [FFUF Official Documentation — Recursion](https://github.com/ffuf/ffuf/wiki/Recursion)
- [FFUF Official CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Changelog](https://github.com/ffuf/ffuf/blob/master/CHANGELOG.md)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>