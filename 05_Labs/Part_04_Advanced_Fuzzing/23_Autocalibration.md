# Lab 23 — Autocalibration

## 1. Lab Overview

In this lab, you will learn how to use FFUF's autocalibration functionality to identify recurring response patterns and reduce false positives during fuzzing.

Web applications do not always return a traditional `404 Not Found` response for nonexistent resources.

Some applications return:

- HTTP 200 for nonexistent resources.
- Custom error pages.
- Redirects to a common destination.
- Identical response bodies for different invalid inputs.
- Dynamic responses with changing content.

These behaviors can make automated enumeration difficult.

FFUF provides autocalibration options to help identify common response patterns and adjust filtering accordingly.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand response calibration.
- Explain why false positives occur.
- Understand how FFUF autocalibration works.
- Enable autocalibration with `-ac`.
- Use per-host autocalibration with `-ach`.
- Configure calibration keywords with `-ack`.
- Understand calibration strategies with `-acs`.
- Compare calibrated and uncalibrated results.
- Recognize the limitations of automatic calibration.
- Save and document calibration results.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| Main option | `-ac` |
| Per-host option | `-ach` |
| Calibration keyword | `-ack` |
| Calibration strategy | `-acs` |
| Target type | Local training application |

**Authorization requirement:** Use autocalibration only against systems you own or have explicit permission to assess.

---

## 2. Understanding Response Calibration

Before understanding autocalibration, you need to understand why response comparison matters.

Imagine that you are enumerating directories.

Your wordlist contains:

```text
admin
dashboard
backup
random123
random456
```

The application returns:

| Request | Status | Size |
|---|---:|---:|
| `/admin` | 200 | 1500 |
| `/dashboard` | 200 | 1800 |
| `/backup` | 200 | 1500 |
| `/random123` | 200 | 1500 |
| `/random456` | 200 | 1500 |

A status-code-only scan cannot distinguish the potentially interesting responses from the generic responses.

The application returns HTTP 200 for every request.

However, several responses have identical characteristics.

This is a common source of false positives.

### What Is a False Positive?

A false positive occurs when a result appears interesting but does not represent the expected finding.

For example:

- A nonexistent directory returns HTTP 200.
- An application displays the same generic page for every invalid URL.
- A wildcard route responds to all requested paths.
- A custom error handler hides the actual not-found behavior.

### What Is Calibration?

Calibration is the process of identifying normal or recurring response behavior so that unusual responses can be distinguished more effectively.

In FFUF, autocalibration helps identify certain generic response patterns and applies corresponding filtering behavior.

---

## 3. Understanding FFUF Autocalibration

FFUF provides the `-ac` option to enable automatic calibration.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ac
```

### What Happens?

At a high level, FFUF:

1. Sends calibration requests.
2. Collects responses from the target.
3. Analyzes response characteristics.
4. Identifies recurring response patterns.
5. Applies calibration-based filtering during the scan.

The purpose is to reduce noise caused by generic responses.

### Important Consideration

Autocalibration is not a vulnerability detector.

It does not determine whether a resource is vulnerable or whether an endpoint is genuinely accessible.

It helps distinguish recurring response patterns from potentially different responses.

---

## 4. Running a Scan Without Autocalibration

First, perform a normal scan.

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all
```

Record the results.

| Metric | Observation |
|---|---|
| Wordlist | `directories.txt` |
| Calibration | Disabled |
| Status codes | Record actual values |
| Response sizes | Record actual values |
| Number of results | Record actual count |
| Interesting responses | Record observations |

This scan provides your initial reference.

### What Should You Observe?

Look for:

- Repeated response sizes.
- Identical status codes.
- Similar word and line counts.
- Generic error responses.
- Differences between known and nonexistent routes.

Do not assume that repeated response characteristics automatically indicate false positives.

Use the actual response content to investigate.

---

## 5. Enabling Autocalibration with `-ac`

Now repeat the scan with autocalibration enabled.

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -ac
```

### Command Breakdown

| Option | Description |
|---|---|
| `-w` | Loads the wordlist. |
| `-u` | Defines the target URL. |
| `-mc all` | Matches all HTTP status codes. |
| `-ac` | Enables automatic calibration. |

### Compare the Results

| Feature | Without `-ac` | With `-ac` |
|---|---|---|
| Calibration | Disabled | Enabled |
| Generic response analysis | Manual | Automatic calibration |
| Response filtering | Explicit options and defaults | Calibration-based filtering |
| Result volume | Depends on matching rules | May be reduced |
| Manual verification | Required | Still required |

### Important

The output may differ depending on the target's response behavior and FFUF version.

Autocalibration does not guarantee that every false positive will disappear.

---

## 6. Per-Host Autocalibration with `-ach`

When fuzzing multiple hosts, response behavior may differ between hosts.

FFUF provides the `-ach` option for per-host autocalibration.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://FUZZ.example.test/ \
  -ach
```

### Why Is Per-Host Calibration Useful?

Imagine that you are assessing multiple authorized virtual hosts.

Each host may have different:

- Error pages.
- Default responses.
- Redirect behavior.
- Response sizes.
- Application frameworks.

A single calibration profile may not adequately represent all hosts.

Per-host calibration helps FFUF account for host-specific response behavior.

### Important Distinction

| Option | Purpose |
|---|---|
| `-ac` | Enables automatic calibration. |
| `-ach` | Enables per-host autocalibration. |

`-ach` is particularly relevant when the target URL contains a fuzzed hostname.

**Lab environment limitation:** The local training server does not implement meaningful virtual-host routing. This command demonstrates FFUF configuration, not guaranteed host-specific calibration behavior.

---

## 7. Understanding Calibration Keywords with `-ack`

FFUF provides the `-ack` option to configure the keyword used for autocalibration.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ac \
  -ack FUZZ
```

### What Does `-ack` Do?

It specifies the calibration keyword used by FFUF when generating calibration requests.

The default calibration keyword is:

```text
FUZZ
```

You can explicitly define it when needed.

### Why Is This Useful?

In some workflows, you may want to use a different keyword to make the calibration configuration explicit.

For example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/PATH \
  -ac \
  -ack PATH
```

### Important

The calibration keyword must correspond to a valid fuzzing location in the request template.

Do not confuse `-ack` with the wordlist keyword assignment syntax.

For example:

```bash
-w wordlists/directories.txt:PATH
```

assigns a custom keyword to a wordlist.

---

## 8. Understanding Calibration Strategies with `-acs`

FFUF also provides `-acs` for selecting calibration strategies.

A calibration strategy controls the type of calibration input or approach used by the calibration process.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ac \
  -acs default
```

### Inspect Available Strategies

The available strategy names and behavior can depend on the installed FFUF version.

Check your local CLI help:

```bash
ffuf -h
```

Look for the `-acs` option and its documented values.

### Why Does This Matter?

Different applications may respond differently to calibration inputs.

A calibration strategy that works well for one application may not be suitable for another.

### Important

Do not assume that a particular strategy is universally effective.

Use the options documented by your installed FFUF version and compare the results against a manually established baseline.

---

## 9. Autocalibration with Response Matching and Filtering

Autocalibration can be combined with FFUF's normal matching and filtering options.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ac \
  -mc all
```

You can also use explicit filters:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ac \
  -fc 404
```

### Understanding the Combination

| Option | Purpose |
|---|---|
| `-ac` | Enables automatic calibration. |
| `-mc all` | Matches all HTTP status codes. |
| `-fc 404` | Filters responses with status code 404. |

### Practical Advice

Do not immediately combine autocalibration with many aggressive filters.

A good workflow is:

1. Run a baseline scan.
2. Enable autocalibration.
3. Compare the result sets.
4. Add explicit filters only when necessary.
5. Verify potentially interesting responses.

This helps you understand which feature is responsible for each change in the output.

---

## 10. Understanding Autocalibration Limitations

Autocalibration is useful, but it has limitations.

### False Negatives

A false negative occurs when a potentially valid result is excluded.

For example:

- A real resource has the same response size as a generic error page.
- A valid endpoint returns a common response pattern.
- Dynamic application behavior causes calibration to classify a response incorrectly.

### False Positives

Autocalibration may also leave some generic responses in the output.

For example:

- The application generates random error-page content.
- Responses change between calibration and scanning.
- The application returns different generic responses for different invalid paths.

### Common Limitations

| Limitation | Explanation |
|---|---|
| Dynamic responses | Response characteristics can change over time. |
| Wildcard routing | Generic routes can imitate valid resources. |
| Shared response sizes | Different resources can have identical sizes. |
| Application state | Authentication or session state may affect responses. |
| Inconsistent backends | Different application instances may return different responses. |
| Calibration timing | The target may change between calibration and fuzzing. |

### Key Principle

Autocalibration reduces noise; it does not replace manual analysis.

Always verify important findings.

---

## 11. Comparing Calibration Results

A useful way to understand autocalibration is to compare scans performed with different configurations.

Run the following three commands.

### Scan A — No Autocalibration

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/no-calibration.json \
  -of json
```

### Scan B — Autocalibration

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -ac \
  -o results/autocalibration.json \
  -of json
```

### Scan C — Autocalibration with Explicit Filtering

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -ac \
  -fc 404 \
  -o results/autocalibration-filtered.json \
  -of json
```

### Comparison Table

| Scan | Configuration | Result File |
|---|---|---|
| A | No autocalibration | `no-calibration.json` |
| B | `-ac` | `autocalibration.json` |
| C | `-ac -fc 404` | `autocalibration-filtered.json` |

Compare:

- Total result count.
- Response status codes.
- Response sizes.
- Potentially interesting routes.
- Results that disappeared after calibration.
- Results that remain after explicit filtering.

Do not assume that fewer results automatically mean better results.

---

## 12. Common Mistakes

| Mistake | Why It Is a Problem | Recommended Action |
|---|---|---|
| Assuming `-ac` detects vulnerabilities | Calibration is not vulnerability analysis. | Treat it as response-noise reduction. |
| Expecting all false positives to disappear | Calibration is not perfect. | Verify results manually. |
| Ignoring false negatives | Valid resources may be filtered. | Compare calibrated and uncalibrated scans. |
| Using `-ach` on a single static host without a reason | Per-host calibration may not provide additional value. | Understand the target architecture first. |
| Using an invalid calibration keyword | Calibration requests may not target the intended location. | Verify the request template. |
| Guessing calibration strategy names | Unsupported values may cause errors. | Inspect `ffuf -h`. |
| Combining too many filters | Useful responses may disappear. | Add filters incrementally. |
| Ignoring dynamic responses | Calibration may not represent later responses. | Repeat baseline measurements. |
| Trusting fewer results as proof of accuracy | A smaller result set can still contain missed findings. | Manually verify representative responses. |

---

## 13. Practical Exercises

Complete these exercises using the local training environment.

### Exercise 1 — Establish a Baseline

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all
```

Tasks:

- Record the number of results.
- Record status codes.
- Record response sizes.
- Identify repeated response patterns.
- Document potentially generic responses.

### Exercise 2 — Enable Autocalibration

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -ac
```

Tasks:

- Compare the output with Exercise 1.
- Record any changes.
- Identify responses that may have been filtered.
- Explain what autocalibration attempts to accomplish.

### Exercise 3 — Test Per-Host Autocalibration

Use an authorized test environment with multiple hostnames.

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://FUZZ.example.test/ \
  -ach
```

Tasks:

- Explain what the fuzzing position represents.
- Explain why host-specific calibration can be useful.
- Identify the limitations of the local training server for this exercise.

### Exercise 4 — Configure the Calibration Keyword

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/PATH \
  -ac \
  -ack PATH
```

Tasks:

- Identify the calibration keyword.
- Explain why the keyword must correspond to a fuzzing location.
- Compare the command with the default `FUZZ` keyword.

### Exercise 5 — Inspect Calibration Strategies

Run:

```bash
ffuf -h
```

Tasks:

- Find the `-acs` option.
- Record the strategy values supported by your installed version.
- Explain why you should not assume that all versions support identical values.

### Exercise 6 — Combine Autocalibration and Filtering

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ac \
  -mc all \
  -fc 404
```

Tasks:

- Explain the role of each option.
- Compare the results with the baseline.
- Identify whether any useful responses may have been excluded.

### Exercise 7 — Save and Compare JSON Results

Run the three scans from Section 11.

Tasks:

- Verify that all three JSON files exist.
- Compare their result counts.
- Identify differences between the result sets.
- Document at least one reason why a result may disappear.
- Explain why manual verification is necessary.

---

## 14. Knowledge Check

Answer these questions before continuing.

**Q1.** What is response calibration?

**Q2.** Why can nonexistent resources return HTTP 200?

**Q3.** What is a false positive?

**Q4.** What does the `-ac` option enable?

**Q5.** What is the purpose of `-ach`?

**Q6.** What does `-ack` configure?

**Q7.** What is the purpose of `-acs`?

**Q8.** Why should you compare calibrated and uncalibrated scans?

**Q9.** Can autocalibration guarantee that all false positives disappear?

**Q10.** What is a false negative?

**Q11.** Why can dynamic responses affect calibration?

**Q12.** Why should you manually verify important findings?

**Q13.** Why should you inspect `ffuf -h` before using calibration strategies?

---

## 15. Completion Checklist

- [ ] Started the local training server.
- [ ] Established a baseline scan.
- [ ] Identified recurring response patterns.
- [ ] Understood false positives.
- [ ] Enabled autocalibration with `-ac`.
- [ ] Compared calibrated and uncalibrated results.
- [ ] Understood per-host calibration with `-ach`.
- [ ] Inspected the `-ack` option.
- [ ] Inspected the `-acs` option.
- [ ] Combined autocalibration with matching.
- [ ] Combined autocalibration with filtering.
- [ ] Saved JSON results.
- [ ] Compared multiple result sets.
- [ ] Identified autocalibration limitations.
- [ ] Completed practical exercises.
- [ ] Completed the knowledge check.

---

## 16. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 19 | Clusterbomb Operations | Explores Cartesian product combinations. |
| Lab 20 | Pitchfork Operations | Explores positional input pairing. |
| Lab 21 | Sniper Operations | Explores independent fuzzing positions. |
| Lab 22 | Advanced Matching and Filtering | Introduces response-based filtering. |
| Lab 24 | Recursive Fuzzing | Explores recursive content discovery. |
| Lab 45 | Rate Limiting and Request Impact | Explores request execution impact. |

---

## 17. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Configuration Example](https://github.com/ffuf/ffuf/blob/master/ffufrc.example)
- [FFUF Source Code](https://github.com/ffuf/ffuf)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 23 — Autocalibration<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>