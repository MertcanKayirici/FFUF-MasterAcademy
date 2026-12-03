# Lab 24 — Recursive Fuzzing

## 1. Lab Overview

In this lab, you will learn how to use FFUF's recursive fuzzing functionality to discover directories and automatically enumerate their contents.

Traditional directory fuzzing usually examines one path at a time.

For example, a scan may discover:

```text
/admin
/dashboard
/uploads
```

However, these directories may contain additional directories and files.

Without recursive fuzzing, you would need to launch separate scans manually:

```text
/admin/FUZZ
/dashboard/FUZZ
/uploads/FUZZ
```

FFUF can automate this process.

When recursive fuzzing is enabled, FFUF can queue additional scanning jobs for discovered directories and continue exploring the directory tree.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand recursive fuzzing.
- Enable recursion with `-recursion`.
- Configure recursion depth with `-recursion-depth`.
- Understand the `default` recursion strategy.
- Understand the `greedy` recursion strategy.
- Identify the requirements for recursive scans.
- Control recursive scan workload.
- Save and analyze recursive scan results.
- Recognize the limitations of recursive discovery.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| Main option | `-recursion` |
| Depth option | `-recursion-depth` |
| Strategy option | `-recursion-strategy` |
| Target type | Local training application |

**Authorization requirement:** Perform recursive fuzzing only against systems you own or have explicit permission to assess.

---

## 2. Understanding Recursive Fuzzing

Recursive fuzzing is a technique that automatically continues directory enumeration inside discovered directories.

Consider this hypothetical directory structure:

```text
/
├── admin/
│   ├── config/
│   ├── logs/
│   └── backup/
├── uploads/
│   ├── images/
│   └── documents/
└── assets/
    ├── css/
    └── js/
```

A normal directory scan might discover:

```text
/admin
/uploads
/assets
```

However, it may not automatically enumerate their contents.

Recursive fuzzing allows FFUF to create additional scanning jobs.

Conceptually:

```text
/
├── admin/
│   └── FUZZ
├── uploads/
│   └── FUZZ
└── assets/
    └── FUZZ
```

Each discovered directory can become a new scanning location.

### Why Is Recursive Fuzzing Useful?

It is useful when:

- Applications contain nested directory structures.
- You do not know the directory hierarchy in advance.
- Manually launching separate scans would be inefficient.
- You want to automate multi-level content discovery.

### Important Concept

Recursive fuzzing does not automatically discover every file or directory.

Its results depend on:

- The wordlist.
- The application's responses.
- The recursion strategy.
- The configured depth.
- The matching and filtering rules.

---

## 3. Understanding the Recursion Requirements

FFUF has specific requirements for recursive fuzzing.

Two important rules must be followed:

1. The supported fuzzing keyword for recursion is `FUZZ`.
2. The target URL must end with the `FUZZ` keyword.

Correct:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion
```

Incorrect for recursive fuzzing:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ/test \
  -recursion
```

The second URL does not end with `FUZZ`.

FFUF requires the fuzzing position at the end of the URL so that it can append new directory paths when creating recursive jobs.

### Understanding the URL Transformation

Initial URL:

```text
http://127.0.0.1:8000/FUZZ
```

After discovering a directory such as `admin`, FFUF can create a new job:

```text
http://127.0.0.1:8000/admin/FUZZ
```

This is the foundation of recursive directory enumeration.

---

## 4. Preparing the Environment

Start the local training server.

Navigate to:

```bash
cd ffuf-lab/server
```

Start the server.

**Linux:**

```bash
python3 server.py
```

**Windows:**

```powershell
python server.py
```

Open another terminal and verify connectivity:

```bash
curl -i http://127.0.0.1:8000/
```

Return to the workspace:

```bash
cd ffuf-lab
```

Check the directory wordlist:

```text
wordlists/
└── directories.txt
```

Example contents:

```text
admin
dashboard
api
login
uploads
assets
backup
config
docs
reports
```

Your actual wordlist may contain additional entries.

### Verify the Target

Test a few known routes:

```bash
curl -i http://127.0.0.1:8000/admin
```

```bash
curl -i http://127.0.0.1:8000/dashboard
```

```bash
curl -i http://127.0.0.1:8000/api
```

Record the actual responses before starting the scan.

---

## 5. Your First Recursive Scan

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion
```

### Command Breakdown

| Option | Description |
|---|---|
| `-w` | Loads the directory wordlist. |
| `-u` | Defines the target URL. |
| `-recursion` | Enables recursive fuzzing. |

### Expected Behavior

FFUF starts by scanning the root path.

When it identifies a directory that qualifies for recursion, it can add another scanning job to its queue.

Conceptually:

```text
Initial job:
http://127.0.0.1:8000/FUZZ

Discovered directory:
admin

New job:
http://127.0.0.1:8000/admin/FUZZ
```

The recursive job uses the same wordlist and scan configuration.

### Understanding the Output

During a recursive scan, FFUF may display messages indicating that a new job has been added to the queue.

For example:

```text
[INFO] Adding a new job to the queue:
http://127.0.0.1:8000/admin/FUZZ
```

This is an illustrative example.

Your actual output depends on the server's responses and FFUF version.

---

## 6. Controlling Recursion Depth

Recursive scans can continue through multiple directory levels.

Without a configured depth limit, FFUF's recursion depth is unlimited by default.

This can create a large number of requests when the application has many nested paths or when the selected strategy is aggressive.

Use `-recursion-depth` to limit how deep FFUF can recurse.

### Example — Maximum Depth of 1

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 1
```

### Example — Maximum Depth of 2

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2
```

### Understanding the Depth

| Depth | Conceptual Scope |
|---|---|
| Initial scan | Root directory |
| 1 | One discovered directory level |
| 2 | Up to two recursive directory levels |
| 3 | Up to three recursive directory levels |
| 0 | Unlimited recursion depth |

### Example Directory Tree

```text
/
└── admin/
    └── config/
        └── backup/
```

With a depth limit of 2, FFUF can explore the root and recurse into qualifying directories up to two levels.

A deeper discovered directory will not be explored when it exceeds the configured limit.

### Why Set a Depth Limit?

A depth limit helps control:

- Request volume.
- Scan duration.
- Target resource consumption.
- Result volume.
- Recursive job queue growth.

For initial assessments, a conservative depth is often easier to manage.

---

## 7. Understanding Recursion Strategies

FFUF provides two recursion strategies:

- `default`
- `greedy`

The strategy determines which discovered results qualify for additional recursive jobs.

### Default Strategy

The default strategy uses redirect behavior to identify directories.

A typical example is a redirect from:

```text
/admin
```

to:

```text
/admin/
```

For example:

```text
HTTP/1.1 301 Moved Permanently
Location: /admin/
```

This trailing-slash redirect is a common indication that the resource is a directory.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy default
```

If FFUF identifies a qualifying directory, it can queue a new recursive job.

### Greedy Strategy

The greedy strategy attempts recursion for every matched result.

It does not require the same directory-style redirect behavior used by the default strategy.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy greedy
```

### Strategy Comparison

| Feature | Default | Greedy |
|---|---|---|
| Recursion condition | Directory-style redirect behavior | Every matched result |
| Behavior | Conservative | Aggressive |
| Potential job count | Usually lower | Potentially much higher |
| Request volume | More controlled | Can increase significantly |
| Useful when | Directories announce themselves with redirects | Directories may not use trailing-slash redirects |

### Important Consideration

Greedy recursion can create jobs for paths that are not actual directories.

For example, a matched file or application route may also be treated as a location to explore.

This can increase unnecessary requests and produce noise.

Choose the strategy according to the target's behavior.

---

## 8. Comparing Recursion Strategies

Use the same target and wordlist to compare both strategies.

### Scan A — Default

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy default \
  -recursion-depth 2 \
  -mc all \
  -o results/recursion-default.json \
  -of json
```

### Scan B — Greedy

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy greedy \
  -recursion-depth 2 \
  -mc all \
  -o results/recursion-greedy.json \
  -of json
```

### Compare the Results

| Metric | Default | Greedy |
|---|---|---|
| Strategy | Redirect-based | Every matched result |
| Maximum depth | 2 | 2 |
| Result count | Record actual value | Record actual value |
| Recursive jobs | Record actual value | Record actual value |
| Request volume | Record actual value | Record actual value |
| Interesting paths | Record observations | Record observations |

### Analysis Questions

- Which strategy created more recursive jobs?
- Did both strategies discover the same paths?
- Did greedy recursion explore paths that were not directories?
- Which strategy produced more noise?
- Which strategy was more appropriate for the target?

Do not assume greedy always produces better results.

---

## 9. Recursive Fuzzing and Matching

Recursive fuzzing works with FFUF's normal matching and filtering options.

For example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -mc 200,301,302,401,403
```

This command matches selected HTTP status codes.

You can also use response-size filtering:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -mc all \
  -fs 1200
```

The response size in this example is illustrative.

Measure the actual baseline before using a size filter.

### Important Considerations

- Matching rules affect which results are displayed.
- Recursion strategy determines which matches qualify for recursive exploration.
- Filters can hide responses that would otherwise be useful.
- Greedy recursion can create additional jobs.
- A matching response does not prove that the discovered path is a directory.

Use manual verification when investigating interesting results.

---

## 10. Managing Recursive Scan Workload

Recursive scans can create many jobs.

Consider a wordlist containing 100 entries.

If FFUF discovers several directories, it may need to execute the same wordlist against each recursive location.

A simplified example:

| Scanning Location | Wordlist Entries |
|---|---:|
| `/FUZZ` | 100 |
| `/admin/FUZZ` | 100 |
| `/uploads/FUZZ` | 100 |
| `/assets/FUZZ` | 100 |

This produces approximately 400 wordlist-based requests, before accounting for additional recursive jobs and calibration or other request behavior.

### Use `-recursion-depth`

Limit how deep the scan can continue:

```bash
-recursion-depth 2
```

### Use `-rate`

Control the maximum request rate:

```bash
-rate 5
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -rate 5
```

### Use `-t`

Control concurrent threads:

```bash
-t 5
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -t 5
```

### Use `-maxtime`

Limit the total execution time:

```bash
-maxtime 120
```

### Use `-maxtime-job`

Limit the execution time of an individual job:

```bash
-maxtime-job 30
```

### Complete Example

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -recursion-strategy default \
  -rate 5 \
  -maxtime 120 \
  -maxtime-job 30
```

### Why Is Workload Control Important?

It helps prevent:

- Excessive request generation.
- Unnecessary server load.
- Long-running scans.
- Large recursive job queues.
- Excessive result noise.

---

## 11. Recursive Fuzzing with Output Files

Saving results is important when recursive scans generate many responses.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -o results/recursive-results.json \
  -of json
```

### Inspect the Results

**Linux:**

```bash
cat results/recursive-results.json
```

**Windows PowerShell:**

```powershell
Get-Content results/recursive-results.json
```

### Suggested Documentation

| Field | Description |
|---|---|
| Target | Application being assessed |
| Wordlist | Input source |
| Strategy | Default or greedy |
| Maximum depth | Configured recursion depth |
| Result count | Actual number of recorded results |
| Discovered paths | Paths worth investigating |
| Verification | Manual verification outcome |

### Important

Recursive jobs may produce results associated with different target paths.

Preserve the complete result file so that you can analyze the paths and response details later.

---

## 12. Common Mistakes

| Mistake | Why It Is a Problem | Recommended Action |
|---|---|---|
| Forgetting `-recursion` | The scan remains non-recursive. | Enable the option explicitly. |
| URL does not end in `FUZZ` | FFUF cannot construct recursive URLs correctly. | Place `FUZZ` at the end of the URL. |
| Using unsupported keywords | Recursive fuzzing supports `FUZZ`. | Use the supported keyword. |
| Ignoring recursion depth | The scan may explore more levels than necessary. | Configure `-recursion-depth`. |
| Assuming every match is a directory | A matched resource may be a file or application route. | Verify discovered paths. |
| Using greedy without understanding it | It can generate many unnecessary jobs. | Compare strategies first. |
| Using a very large wordlist immediately | Each recursive job reuses the input source. | Start with a smaller list. |
| Ignoring request volume | Recursive jobs increase total workload. | Estimate and control scan volume. |
| Trusting status codes alone | A response does not prove a valid directory. | Inspect response behavior manually. |
| Ignoring output files | Large scans are harder to review interactively. | Save results in JSON format. |

---

## 13. Practical Exercises

Complete these exercises using the local training environment.

### Exercise 1 — Run a Normal Directory Scan

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all
```

Tasks:

- Record discovered paths.
- Identify potential directories.
- Record response status codes.
- Identify paths that require manual verification.

### Exercise 2 — Enable Recursive Fuzzing

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion
```

Tasks:

- Identify the initial scanning job.
- Observe whether FFUF queues additional jobs.
- Record the paths used for recursive scans.
- Explain how recursive fuzzing differs from a normal scan.

### Exercise 3 — Set a Depth Limit

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 1
```

Repeat with:

```bash
-recursion-depth 2
```

Tasks:

- Compare the scanning scope.
- Record the number of recursive jobs.
- Explain how depth affects request volume.

### Exercise 4 — Compare Default and Greedy

Run a scan using:

```bash
-recursion-strategy default
```

Then run another using:

```bash
-recursion-strategy greedy
```

Tasks:

- Compare discovered paths.
- Compare recursive job counts.
- Identify possible unnecessary jobs.
- Explain when each strategy is appropriate.

### Exercise 5 — Combine Recursion with Filtering

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -mc all \
  -fc 404
```

Tasks:

- Explain the role of `-mc all`.
- Explain the role of `-fc 404`.
- Observe how filtering affects the displayed results.
- Consider whether filtering can hide useful responses.

### Exercise 6 — Control Request Volume

Run a recursive scan with:

```bash
-rate 5
```

Then repeat with:

```bash
-t 5
```

Tasks:

- Explain the difference between request rate and concurrency.
- Record the scan duration.
- Explain why recursive scans need workload controls.

### Exercise 7 — Save Recursive Results

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -o results/recursive-results.json \
  -of json
```

Tasks:

- Verify that the JSON file exists.
- Inspect the recorded results.
- Identify paths discovered at different levels.
- Document representative responses.
- Verify interesting paths manually.

### Exercise 8 — Design a Recursive Scan

Prepare a recursive scan configuration for an authorized test application.

Your configuration must include:

- A suitable wordlist.
- A URL ending in `FUZZ`.
- Recursive fuzzing.
- A maximum depth.
- A selected recursion strategy.
- A conservative request rate.
- JSON output.

Explain why you selected each option.

---

## 14. Knowledge Check

Answer these questions before continuing.

**Q1.** What is recursive fuzzing?

**Q2.** What does the `-recursion` option enable?

**Q3.** Why must the target URL end with `FUZZ`?

**Q4.** What does `-recursion-depth` control?

**Q5.** What does a recursion depth of `0` represent?

**Q6.** How does the default recursion strategy identify directories?

**Q7.** How does greedy recursion differ from the default strategy?

**Q8.** Why can greedy recursion generate more requests?

**Q9.** Does every matched response represent a real directory?

**Q10.** Why should you use a depth limit?

**Q11.** What is the difference between `-rate` and `-t`?

**Q12.** What is the purpose of `-maxtime-job`?

**Q13.** Why should recursive scan results be manually verified?

---

## 15. Completion Checklist

- [ ] Started the local training server.
- [ ] Verified the target application.
- [ ] Inspected the directory wordlist.
- [ ] Understood recursive fuzzing.
- [ ] Identified the recursive URL requirements.
- [ ] Enabled recursion with `-recursion`.
- [ ] Configured recursion depth.
- [ ] Tested the default strategy.
- [ ] Tested the greedy strategy.
- [ ] Compared both strategies.
- [ ] Combined recursion with matching and filtering.
- [ ] Controlled request rate.
- [ ] Controlled concurrency.
- [ ] Configured execution time limits.
- [ ] Saved recursive results as JSON.
- [ ] Documented discovered paths.
- [ ] Completed practical exercises.
- [ ] Completed the knowledge check.

---

## 16. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 06 | Directory Enumeration | Introduces directory discovery. |
| Lab 07 | File Enumeration | Explores file discovery. |
| Lab 22 | Advanced Matching and Filtering | Helps analyze recursive results. |
| Lab 23 | Autocalibration | Helps reduce generic response noise. |
| Lab 25 | Encoding and Payload Transformation | Explores payload transformation. |
| Lab 45 | Rate Limiting and Request Impact | Develops request workload awareness. |

---

## 17. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki — Recursion](https://github.com/ffuf/ffuf/wiki/Recursion)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Official Documentation](https://github.com/ffuf/ffuf/wiki)
- [SecLists Wordlists](https://github.com/danielmiessler/SecLists)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 24 — Recursive Fuzzing<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>