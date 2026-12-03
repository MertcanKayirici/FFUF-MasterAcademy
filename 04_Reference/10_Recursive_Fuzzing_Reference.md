# 10 — Recursive Fuzzing Reference

## 1. Overview

Recursive fuzzing allows FFUF to automatically continue directory discovery inside directories found during an initial fuzzing operation.

Without recursion, a directory discovery workflow usually requires multiple manual steps:

1. Discover a directory.
2. Stop the current scan.
3. Create a new target URL using the discovered directory.
4. Run FFUF again with a wordlist.
5. Repeat the process for additional directories.

Recursive fuzzing automates this process by creating new fuzzing jobs when qualifying directories are discovered.

Example:

```text
/
├── admin/
│   ├── config/
│   └── users/
├── api/
│   ├── v1/
│   └── v2/
└── dashboard/
```

A recursive scan can discover a directory such as `/admin/` and automatically start another fuzzing job against:

```text
/admin/FUZZ
```

This allows FFUF to explore multiple directory levels within one execution.

---

## 2. Recursive Fuzzing Options

FFUF provides three primary recursion options.

| Option | Description |
|---|---|
| `-recursion` | Enable recursive directory fuzzing. |
| `-recursion-depth` | Set the maximum recursion depth. |
| `-recursion-strategy` | Select the directory discovery strategy. |

### 2.1 Enable Recursion — `-recursion`

Syntax:

```bash
-recursion
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion
```

This enables recursive fuzzing.

When FFUF identifies a result that qualifies for recursion, it creates another job using the discovered directory as the new path prefix.

### 2.2 Maximum Depth — `-recursion-depth`

Syntax:

```bash
-recursion-depth DEPTH
```

This option limits how deeply FFUF can recurse.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2
```

The scan is limited to two recursion levels.

The default value is:

```text
0
```

A depth of `0` means unlimited recursion depth.

This does not mean that FFUF will necessarily discover an unlimited number of directories. Recursion continues only while qualifying results are found and execution limits permit it.

### 2.3 Recursion Strategy — `-recursion-strategy`

Syntax:

```bash
-recursion-strategy STRATEGY
```

Supported strategies:

| Strategy | Description |
|---|---|
| `default` | Recurse based on directory-style redirects. |
| `greedy` | Recurse into every matched result. |

The default strategy is:

```text
default
```

The strategies are explained in detail below.

---

## 3. Important Requirements

Recursive fuzzing has two important requirements.

### 3.1 Only the FUZZ Keyword Is Supported

The recursive functionality supports only the default `FUZZ` keyword.

Do not use custom keyword mappings for recursive fuzzing.

Supported:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion
```

Not supported as a recursive configuration:

```bash
ffuf \
  -w wordlists/directories.txt:DIR \
  -u http://127.0.0.1:8000/DIR \
  -recursion
```

For recursive fuzzing, use `FUZZ` directly.

### 3.2 The URL Must End with FUZZ

The target URL must end with the `FUZZ` keyword.

Correct:

```text
http://127.0.0.1:8000/FUZZ
```

Incorrect:

```text
http://127.0.0.1:8000/FUZZ/index
```

Incorrect:

```text
http://127.0.0.1:8000/search?query=FUZZ
```

Correct recursive command:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u 'http://127.0.0.1:8000/FUZZ' \
  -recursion
```

This requirement allows FFUF to append a newly discovered directory before the next fuzzing keyword.

For example:

```text
Initial URL:
http://127.0.0.1:8000/FUZZ

New recursive job:
http://127.0.0.1:8000/admin/FUZZ
```

---

## 4. How Recursive Fuzzing Works

Recursive fuzzing is based on creating additional jobs from discovered directories.

A simplified workflow:

1. FFUF starts with the initial target URL.
2. It processes the supplied wordlist.
3. It receives HTTP responses.
4. It evaluates the responses using the configured matchers and filters.
5. It identifies results eligible for recursive processing.
6. It creates new jobs for qualifying directories.
7. It processes the queued jobs.
8. The process continues until the queue is exhausted or an execution limit is reached.

### 4.1 Example Directory Discovery

Initial target:

```text
http://127.0.0.1:8000/FUZZ
```

Suppose FFUF discovers:

```text
/admin/
```

It can create a new job:

```text
http://127.0.0.1:8000/admin/FUZZ
```

If another qualifying directory is found:

```text
/admin/config/
```

Another job can be created:

```text
http://127.0.0.1:8000/admin/config/FUZZ
```

### 4.2 Recursive Job Queue

Every recursive directory creates a new fuzzing job.

Conceptually:

```text
Initial Job
    |
    +-- /admin/
    |      |
    |      +-- /admin/config/
    |      |
    |      +-- /admin/users/
    |
    +-- /api/
           |
           +-- /api/v1/
           |
           +-- /api/v2/
```

The job queue determines which recursive jobs remain to be processed.

A large number of discovered directories can create a large queue.

---

## 5. Default Recursion Strategy

The `default` strategy is the conservative recursion strategy.

It identifies directory-style responses through redirects that add a trailing slash.

For example:

```text
Request:
GET /admin

Response:
HTTP/1.1 301 Moved Permanently
Location: /admin/
```

The redirect indicates that the server treats `/admin/` as a directory-style path.

FFUF can then create a recursive job:

```text
/admin/FUZZ
```

### 5.1 Command Example

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy default
```

### 5.2 Characteristics

- Uses directory-style redirect behavior.
- Generally creates fewer recursive jobs.
- Helps keep the queue manageable.
- May miss directories that do not produce the expected redirect behavior.

### 5.3 When to Use Default

Use the default strategy when:

- The target follows conventional directory redirect behavior.
- You want a more conservative recursive scan.
- You need to limit unnecessary recursive jobs.
- You want to reduce the total number of requests.

---

## 6. Greedy Recursion Strategy

The `greedy` strategy is more aggressive.

Instead of relying on directory-style redirects, FFUF creates recursive jobs for every matched result.

Example:

```text
Matched result:
/admin
```

A recursive job may be created:

```text
/admin/FUZZ
```

The same behavior can apply to other matched paths, even when they do not explicitly redirect to a trailing slash.

### 6.1 Command Example

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy greedy
```

### 6.2 Characteristics

- Recurses into every matched result.
- Does not depend on directory-style redirects.
- Can discover paths that the default strategy does not follow.
- Can create significantly more recursive jobs.
- Can generate many unnecessary requests.

### 6.3 When to Use Greedy

Use greedy when:

- The application does not consistently redirect directories.
- Potentially interesting paths may not end with a trailing slash.
- Broader recursive coverage is required.
- You can control the request rate and execution limits.

### 6.4 Important Considerations

A matched HTTP response does not necessarily represent a real directory.

For example, an application may return the same response for:

```text
/admin
/unknown
/config
```

Greedy recursion may create jobs for all these results.

This can increase request volume without producing meaningful discoveries.

Use response analysis and appropriate filters to reduce unnecessary recursion.

---

## 7. Default vs. Greedy

| Feature | Default | Greedy |
|---|---|---|
| Directory-style redirects | Used | Not required |
| Recurses into every match | No | Yes |
| Number of recursive jobs | Usually lower | Potentially higher |
| Request volume | Usually more controlled | Potentially much larger |
| Discovery coverage | More conservative | Broader |
| Suitable for | Conventional directory behavior | Applications with inconsistent redirects |

### 7.1 Choosing a Strategy

| Situation | Recommended strategy |
|---|---|
| Directories redirect to trailing slashes | `default` |
| Directories do not consistently redirect | `greedy` |
| Request volume must remain controlled | `default` |
| Broader recursive exploration is required | `greedy` |
| Many false-positive matches exist | `default` |

The appropriate strategy depends on the target application's routing and response behavior.

---

## 8. Recursion Depth

Recursion depth controls how many directory levels FFUF can explore.

The option is:

```bash
-recursion-depth
```

### 8.1 Unlimited Depth

The default value is:

```bash
-recursion-depth 0
```

This means no explicit depth limit is configured.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion
```

### 8.2 Limit to One Level

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 1
```

### 8.3 Limit to Two Levels

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2
```

### 8.4 Example Directory Tree

Consider:

```text
/
├── admin/
│   ├── config/
│   │   └── backups/
│   └── users/
└── api/
    ├── v1/
    └── v2/
```

A limited scan may explore:

| Depth | Example path |
|---:|---|
| Initial level | `/FUZZ` |
| 1 | `/admin/FUZZ` |
| 2 | `/admin/config/FUZZ` |
| 3 | `/admin/config/backups/FUZZ` |

With a recursion depth of `2`, FFUF will not continue into levels beyond the configured limit.

### 8.5 Depth Considerations

- A depth of `0` means unlimited.
- A larger depth can increase total execution time.
- Greedy recursion can create many jobs at each level.
- A depth limit does not limit the number of directories discovered at an individual level.

For controlled testing, start with a small depth.

---

## 9. Managing the Recursive Job Queue

Recursive jobs are managed through FFUF's interactive console.

The console allows operators to inspect and control queued jobs while a scan is running.

### 9.1 Entering Interactive Mode

During execution, press:

```text
ENTER
```

This opens the interactive console.

### 9.2 Queue Commands

| Command | Description |
|---|---|
| `queueshow` | Display queued recursive jobs. |
| `queuedel` | Delete a queued job. |
| `queueskip` | Skip the current job and continue with the next one. |

### 9.3 Inspect the Queue

```text
queueshow
```

This displays the recursive jobs waiting to be processed.

### 9.4 Delete a Queued Job

```text
queuedel
```

Use this command when a queued job is unnecessary.

Follow the interactive console's prompts to select the job.

### 9.5 Skip a Job

```text
queueskip
```

This skips the current job and moves to the next queued job.

### 9.6 Why Queue Management Matters

Queue management is especially useful with greedy recursion.

It allows you to:

- Inspect discovered recursive paths.
- Remove irrelevant jobs.
- Skip unproductive branches.
- Keep execution focused.
- Reduce unnecessary requests.

---

## 10. Execution Time Controls

Recursive fuzzing can create multiple jobs, each of which may require substantial execution time.

FFUF provides two useful time controls.

| Option | Description |
|---|---|
| `-maxtime` | Maximum total execution time in seconds. |
| `-maxtime-job` | Maximum execution time for an individual job. |

### 10.1 Maximum Total Execution Time

Example:

```bash
-maxtime 300
```

This limits the entire FFUF process to 300 seconds.

### 10.2 Maximum Time Per Job

Example:

```bash
-maxtime-job 60
```

This limits each individual fuzzing job to 60 seconds.

When the current job reaches its limit, FFUF can continue with the next queued job.

### 10.3 Combining Time Limits

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -maxtime 300 \
  -maxtime-job 60
```

This configuration:

- Enables recursive fuzzing.
- Limits recursion depth to two.
- Limits the total execution time to 300 seconds.
- Limits each individual job to 60 seconds.

### 10.4 Why Both Limits Matter

A total time limit controls the overall operation.

A per-job time limit prevents one recursive branch from consuming too much of the available execution time.

Using both provides more predictable execution boundaries.

---

## 11. Performance and Request Management

Recursive fuzzing can increase request volume significantly.

This is especially important when using the greedy strategy.

### 11.1 Rate Limiting

The `-rate` option controls the maximum number of requests per second.

Example:

```bash
-rate 10
```

### 11.2 Thread Control

The `-t` option controls concurrent threads.

Example:

```bash
-t 5
```

### 11.3 Request Delay

The `-p` option adds a delay between requests.

Example:

```bash
-p 0.5
```

### 11.4 Controlled Recursive Scan

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -recursion-strategy default \
  -rate 10 \
  -t 5 \
  -maxtime 300 \
  -maxtime-job 60
```

This configuration uses:

- Default recursive discovery.
- A depth limit of two.
- A maximum request rate of ten requests per second.
- Five concurrent threads.
- A total execution limit of five minutes.
- A per-job execution limit of one minute.

The values are examples for a controlled local environment, not universal production settings.

See `17_Performance_Options_Reference.md` for additional performance options.

---

## 12. Matchers, Filters, and Recursive Discovery

Matchers and filters influence which responses are retained as results.

Because recursive processing depends on discovered matches, these options can also affect which paths generate additional jobs.

### 12.1 Using Matchers

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -mc 200,301,302,403
```

This configuration restricts matching to the specified status codes.

### 12.2 Using Filters

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -fc 404
```

This removes responses with status code `404`.

### 12.3 Important Considerations

- Matchers determine which responses qualify as results.
- Filters remove responses that satisfy the configured filter conditions.
- Recursive discovery depends on qualifying results and the selected strategy.
- Overly restrictive matchers can prevent useful directories from being considered.
- Greedy recursion can create jobs from matches that are not actual directories.

Choose matching and filtering rules based on observed target behavior.

See:

- `06_Matchers_Reference.md`
- `07_Filters_Reference.md`

---

## 13. Common Recursive Fuzzing Problems

### 13.1 FFUF Refuses to Start Recursive Fuzzing

**Possible causes:**

- The URL does not end in `FUZZ`.
- A custom keyword is being used.
- The recursive configuration violates the supported input requirements.

**Solution:**

Use the default `FUZZ` keyword at the end of the target URL.

Correct:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion
```

### 13.2 No Recursive Jobs Are Created

**Possible causes:**

- No qualifying directories are discovered.
- The application does not use directory-style redirects.
- The selected matcher excludes relevant responses.
- Filters remove relevant responses.

**Solution:**

Inspect the responses and verify whether the selected recursion strategy is appropriate.

If the application does not redirect directories, test the `greedy` strategy in an authorized environment.

### 13.3 Too Many Recursive Jobs

**Possible causes:**

- Greedy recursion is enabled.
- The application returns similar responses for nonexistent paths.
- The wordlist contains many entries.
- The recursion depth is unlimited.

**Solution:**

- Use the default strategy where appropriate.
- Set a recursion depth.
- Apply suitable matchers and filters.
- Use execution time limits.
- Inspect and manage the job queue.

### 13.4 Recursive Scan Takes Too Long

**Possible causes:**

- Large wordlists.
- High recursion depth.
- Greedy strategy.
- Large numbers of discovered results.
- Slow server responses.

**Solution:**

Reduce the workload by:

- Using smaller wordlists.
- Limiting recursion depth.
- Setting `-maxtime`.
- Setting `-maxtime-job`.
- Controlling request rate.

### 13.5 Interesting Paths Are Not Explored

**Possible causes:**

- The default strategy does not recognize the response as a directory.
- A restrictive matcher excludes the response.
- A filter removes the response.
- The configured recursion depth has been reached.

**Solution:**

Review the response behavior, matching configuration, and depth limit before changing strategies.

---

## 14. Practical Examples

All examples use the local FFUF training environment.

### Example 1 — Basic Recursive Fuzzing

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion
```

**Objective:** Enable recursive directory discovery using the default strategy.

### Example 2 — Limit Recursion Depth

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2
```

**Objective:** Prevent the scan from exploring beyond two recursive levels.

### Example 3 — Use Greedy Recursion

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy greedy \
  -recursion-depth 2
```

**Objective:** Create recursive jobs for every matched result while limiting the depth.

### Example 4 — Use Default Strategy with Rate Limiting

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy default \
  -recursion-depth 2 \
  -rate 10
```

**Objective:** Perform controlled recursive discovery.

### Example 5 — Limit Total and Per-Job Execution Time

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -maxtime 300 \
  -maxtime-job 60
```

**Objective:** Limit the total runtime and the runtime of individual recursive jobs.

### Example 6 — Recursive Scan with Filters

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -mc all \
  -fc 404 \
  -rate 10
```

**Objective:** Exclude HTTP 404 responses while performing recursive discovery.

**Lab limitation:** The local training server does not reproduce a complete nested directory structure or realistic directory redirect behavior. These commands demonstrate configuration and execution concepts. A lack of recursive jobs in the local lab does not necessarily indicate an FFUF configuration error.

---

## 15. Best Practices

- Use recursion only when directory discovery is part of the testing objective.
- Keep `FUZZ` at the end of the target URL.
- Use the default keyword rather than custom keyword mappings.
- Start with the default recursion strategy.
- Use greedy recursion only when broader discovery is justified.
- Set a reasonable recursion depth.
- Control request rate and concurrency.
- Use total and per-job execution limits.
- Inspect the recursive job queue during larger scans.
- Review matcher and filter settings before execution.
- Avoid interpreting every matched path as a real directory.
- Test only systems within your authorized scope.

---

## 16. Quick Reference

| Option | Example | Purpose |
|---|---|---|
| `-recursion` | `-recursion` | Enable recursive fuzzing |
| `-recursion-depth` | `-recursion-depth 2` | Limit recursion depth |
| `-recursion-depth` | `-recursion-depth 0` | Unlimited depth |
| `-recursion-strategy` | `-recursion-strategy default` | Redirect-based recursion |
| `-recursion-strategy` | `-recursion-strategy greedy` | Recurse into every match |
| `-maxtime` | `-maxtime 300` | Limit total execution time |
| `-maxtime-job` | `-maxtime-job 60` | Limit individual job time |
| `-rate` | `-rate 10` | Limit requests per second |
| `-t` | `-t 5` | Set concurrent threads |
| `-p` | `-p 0.5` | Add request delay |

### Important Requirements

| Requirement | Rule |
|---|---|
| Keyword | Only `FUZZ` is supported |
| URL placement | URL must end with `FUZZ` |
| Default strategy | `default` |
| Default depth | `0` (unlimited) |
| Greedy behavior | Creates jobs for every match |

---

## 17. Related References

| File | Description |
|---|---|
| `01_FFUF_Commands.md` | General FFUF command reference. |
| `02_FFUF_CLI_Flags.md` | Command-line option reference. |
| `03_FUZZ_Keyword_Reference.md` | FUZZ keyword placement and behavior. |
| `04_Wordlist_Reference.md` | Wordlist preparation and usage. |
| `06_Matchers_Reference.md` | Response matching options. |
| `07_Filters_Reference.md` | Response filtering options. |
| `08_Fuzzing_Modes_Reference.md` | Fuzzing operation modes. |
| `17_Performance_Options_Reference.md` | Performance and rate controls. |

---

## 18. Official Resources

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Wiki — Recursion](https://github.com/ffuf/ffuf/wiki/Recursion)
- [FFUF Wiki — CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Changelog](https://github.com/ffuf/ffuf/blob/master/CHANGELOG.md)

---

\<p align="center">   \<strong>FFUF Master Academy\</strong>\<br>   Recursive Fuzzing Reference\<br>   Learn • Practice • Understand \</p>