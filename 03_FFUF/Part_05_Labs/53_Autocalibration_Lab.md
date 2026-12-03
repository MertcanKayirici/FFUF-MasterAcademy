# 53 - Autocalibration Lab

> **FFUF Master Academy — Part 05: Practical Labs**

## 1. Introduction

During web fuzzing, applications may return similar responses for many different inputs.

For example, an application might return a custom error page with HTTP 200 for every nonexistent path. These responses can make it difficult to distinguish meaningful results from ordinary behavior.

FFUF provides an autocalibration feature to help identify and filter common baseline responses.

Autocalibration sends additional calibration requests, analyzes their responses, and uses the observations to configure filtering.

In this lesson, you will learn how to:

- Understand the purpose of autocalibration.
- Enable automatic calibration.
- Observe calibration behavior.
- Use calibration strategies.
- Configure custom calibration strings.
- Understand per-host calibration.
- Configure the calibration keyword.
- Compare calibrated and non-calibrated scans.
- Recognize the limitations of automatic filtering.

All exercises use the local academy environment. Only perform fuzzing against systems you own or have explicit authorization to test.

## 2. Understanding the Baseline Problem

Consider a web application that receives requests for different paths.

Example:

```text
/admin
/dashboard
/backup
/random-path
/unknown-page
```

Suppose the application returns a similar response for every nonexistent path.

A simplified response pattern might look like this:

| Request | Status | Response behavior |
|---|---:|---|
| `/random-path` | 200 | Custom error page |
| `/unknown-page` | 200 | Custom error page |
| `/missing-resource` | 200 | Custom error page |

The status code alone does not distinguish these responses from valid resources.

This is sometimes called a soft 404 behavior.

A traditional filter could exclude a known status code or response size, but manually identifying every baseline characteristic can take time.

Autocalibration helps automate part of this process.

## 3. What Is FFUF Autocalibration?

Autocalibration is a feature that sends calibration requests and uses their responses to identify common response patterns.

FFUF can use these observations to establish filters that reduce repetitive or uninteresting results.

The main option is:

```bash
-ac
```

This enables automatic calibration.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -ac
```

FFUF performs calibration as part of the fuzzing operation.

**Important:** Autocalibration does not understand application functionality. It identifies response patterns, not whether a resource is genuinely valid.

A response that resembles the baseline may still represent an interesting resource.

## 4. Preparing the Lab

Start the academy server:

```bash
python targets/lab_server.py
```

Verify that it responds:

```bash
curl -i http://127.0.0.1:8000/
```

Test a known route:

```bash
curl -i http://127.0.0.1:8000/admin
```

Test an unknown route:

```bash
curl -i http://127.0.0.1:8000/unknown-calibration-route
```

Record the response characteristics:

- HTTP status code.
- Response size.
- Word count.
- Line count.
- Response body.

Compare the known and unknown routes.

The academy server is intentionally simple. It may not reproduce every type of dynamic error page or soft 404 behavior found in production applications.

Use the measurements you actually observe rather than assuming that calibration will identify a particular response size.

## 5. Enabling Autocalibration

The basic autocalibration option is:

```bash
-ac
```

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -ac
```

Observe:

1. Whether calibration requests are performed.
2. Whether FFUF identifies common response patterns.
3. Whether automatic filters are applied.
4. How the displayed results compare with a scan without autocalibration.

### Comparison Without Autocalibration

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt
```

### Comparison With Autocalibration

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -ac
```

Compare the two scans.

Do not assume that the calibrated scan must always produce fewer results. The outcome depends on the responses observed during calibration and the behavior of the application.

## 6. Calibration Strategies

FFUF supports calibration strategies through:

```bash
-acs
```

A strategy controls how calibration is performed.

For example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -ac \
  -acs default
```

You can specify multiple strategy names where supported by the installed version.

Example:

```bash
-acs default
```

The available strategies and their exact behavior should be checked against the installed FFUF version.

To inspect the available options:

```bash
ffuf -h
```

Then locate the autocalibration section.

**Important:** Do not assume that every strategy produces the same calibration requests or filters. Record the strategy used in your lab report.

## 7. Using Custom Calibration Strings

FFUF supports custom calibration strings through:

```bash
-acc
```

A custom calibration string provides a specific value for calibration requests.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -ac \
  -acc calibration-test
```

This allows you to supply a known calibration value instead of relying only on automatically generated values.

You can also specify multiple custom calibration strings:

```bash
-acc calibration-one -acc calibration-two
```

The exact behavior should be verified with the installed version's help output.

### Why Use Custom Calibration Strings?

Custom strings can be useful when:

- The application behaves differently for particular input patterns.
- You want repeatable calibration tests.
- You want to compare different calibration values.
- You need more control over the calibration process.

Calibration strings should be selected carefully. A value that accidentally maps to a real resource may influence the observed baseline.

## 8. Per-Host Calibration

FFUF provides:

```bash
-ach
```

This enables per-host autocalibration.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -ac \
  -ach
```

Per-host calibration is relevant when a fuzzing operation involves multiple hosts whose response behavior may differ.

For example:

| Host | Possible response behavior |
|---|---|
| `app.example.local` | Custom error page |
| `api.example.local` | JSON error response |
| `admin.example.local` | Redirect to login |

A single baseline may not accurately represent every host.

Per-host calibration helps FFUF account for host-specific response behavior.

The academy server uses a single local host, so this exercise demonstrates the option rather than a meaningful multi-host comparison.

## 9. Calibration Keyword

FFUF provides:

```bash
-ack
```

This option configures the keyword used for autocalibration.

The default calibration keyword is:

```text
FUZZ
```

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -ac \
  -ack FUZZ
```

The calibration keyword should correspond to the fuzzing position being calibrated.

This is especially important when using custom input keywords.

For example, a request may contain:

```text
http://127.0.0.1:8000/PATH
```

With a named wordlist:

```bash
-w wordlists/directories.txt:PATH
```

You can configure the calibration keyword accordingly:

```bash
-ack PATH
```

This allows calibration to target the intended keyword.

## 10. Understanding Autocalibration Limitations

Autocalibration is useful, but it is not a complete response-analysis solution.

### Limitation 1 — Similar Responses Can Be Legitimate

Two different resources may return responses with identical sizes.

Autocalibration may identify one response pattern as common even when some matching resources are valid.

### Limitation 2 — Dynamic Responses

Applications may include:

- Timestamps.
- Request identifiers.
- Random tokens.
- Session data.
- Dynamic content.

These differences can make otherwise similar responses appear different.

### Limitation 3 — Different Hosts

Different virtual hosts may use different error pages and response formats.

A single calibration baseline may not represent every host.

### Limitation 4 — Application State

Responses may change depending on:

- Authentication state.
- Cookies.
- Request headers.
- Server configuration.
- Application state.

Calibration results are therefore specific to the conditions under which they were collected.

### Limitation 5 — Calibration Is Not Semantic Validation

FFUF does not determine whether an endpoint is useful, sensitive, or functionally valid.

You must inspect and validate interesting results manually.

## 11. Combining Autocalibration with Matchers and Filters

Autocalibration can be used alongside explicit matchers and filters.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -ac \
  -mc 200,301,302
```

This enables autocalibration while selecting responses with the specified status codes.

You can also add an explicit filter:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -ac \
  -fc 404
```

Understand the difference:

- Autocalibration identifies common response patterns automatically.
- Matchers select responses according to explicit conditions.
- Filters exclude responses according to explicit conditions.

Combining these mechanisms can improve result presentation, but overly aggressive filtering may hide useful responses.

## 12. Comparing Calibration Configurations

Use the following configurations to compare behavior.

### Configuration A — No Calibration

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt
```

### Configuration B — Default Autocalibration

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -ac
```

### Configuration C — Custom Calibration String

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -ac \
  -acc calibration-test
```

### Configuration D — Per-Host Calibration

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -ac \
  -ach
```

For each configuration, record:

| Observation | What to record |
|---|---|
| Calibration | Whether calibration was enabled |
| Strategy | Selected calibration strategy |
| Custom values | Any custom calibration strings |
| Host behavior | Whether per-host calibration was enabled |
| Results | Displayed responses |
| Differences | Changes compared with the baseline scan |

Do not invent calibration results. Record what FFUF actually reports.

## 13. Practical Lab Exercises

### Exercise 1 — Run a Baseline Scan

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt
```

Save the results and record the response characteristics.

### Exercise 2 — Enable Autocalibration

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -ac
```

Compare the results with Exercise 1.

### Exercise 3 — Inspect Calibration Strategies

Run:

```bash
ffuf -h
```

Find the `-acs` option.

Record the strategy names supported by your installed version.

### Exercise 4 — Use a Custom Calibration String

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -ac \
  -acc calibration-test
```

Observe the calibration behavior.

### Exercise 5 — Test Multiple Calibration Strings

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -ac \
  -acc calibration-one \
  -acc calibration-two
```

Compare the configuration with Exercise 4.

### Exercise 6 — Enable Per-Host Calibration

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -ac \
  -ach
```

Explain when per-host calibration would be useful.

### Exercise 7 — Configure the Calibration Keyword

Use a named wordlist:

```bash
ffuf \
  -u "http://127.0.0.1:8000/PATH" \
  -w wordlists/directories.txt:PATH \
  -ac \
  -ack PATH
```

Explain why the calibration keyword should match the intended fuzzing position.

### Exercise 8 — Combine Calibration and Matchers

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -ac \
  -mc 200,301,302
```

Compare the output with the uncalibrated scan.

### Exercise 9 — Review False Negatives

Review the results from your calibrated scans.

Ask:

- Could a valid resource have a response similar to the baseline?
- Could a dynamic response avoid being identified as a baseline?
- Could different hosts require different calibration behavior?

Document your observations.

## 14. Lab Report

Create:

```text
reports/autocalibration-lab.md
```

Use this template:

```markdown
# Autocalibration Lab Report

## 1. Environment
- Target:
- FFUF version:
- Operating system:

## 2. Baseline
- Status code:
- Response size:
- Word count:
- Line count:
- Response body characteristics:

## 3. Baseline Scan
- Command:
- Displayed responses:
- Observations:

## 4. Autocalibration
- Enabled:
- Command:
- Observed behavior:
- Result differences:

## 5. Calibration Strategy
- Selected strategy:
- Version-specific options:
- Observations:

## 6. Custom Calibration
- Calibration strings:
- Calibration keyword:
- Observed behavior:

## 7. Per-Host Calibration
- Enabled:
- Reason for using it:
- Observations:

## 8. Combined Configuration
- Matchers:
- Filters:
- Autocalibration options:
- Results:

## 9. Limitations
- Possible false positives:
- Possible false negatives:
- Dynamic response considerations:
- Host-specific behavior:

## 10. Conclusion
- Did autocalibration improve result analysis?
- What limitations were observed?
- Which configuration was most appropriate?
```

## 15. Common Mistakes

### Mistake 1 — Assuming Autocalibration Understands the Application

Autocalibration identifies response patterns. It does not understand application functionality.

### Mistake 2 — Treating Every Filtered Response as Invalid

A filtered response may still represent a legitimate resource.

### Mistake 3 — Ignoring Dynamic Content

Timestamps, tokens, and session data can change response characteristics.

### Mistake 4 — Using the Wrong Calibration Keyword

When using custom fuzzing keywords, ensure the calibration keyword corresponds to the intended input position.

### Mistake 5 — Assuming One Baseline Fits Every Host

Different hosts may produce different response patterns.

### Mistake 6 — Combining Too Many Filters

Aggressive filtering can hide useful results.

### Mistake 7 — Not Comparing Against an Uncalibrated Scan

Always understand how calibration changes the displayed results.

### Mistake 8 — Assuming Calibration Guarantees Accurate Discovery

Calibration improves filtering; it does not guarantee that every valid resource will be displayed.

## 16. Knowledge Check

1. What is FFUF autocalibration?
2. Which option enables autocalibration?
3. Why can soft 404 responses create problems?
4. What does `-acs` configure?
5. What is the purpose of `-acc`?
6. What does `-ach` enable?
7. What does `-ack` configure?
8. What is the default calibration keyword?
9. Why might different hosts require different calibration?
10. How can dynamic content affect calibration?
11. Can autocalibration identify whether an endpoint is semantically valid?
12. Why should calibrated results be compared with an uncalibrated scan?
13. What is a possible false negative caused by filtering?
14. Why should you inspect potentially interesting filtered responses?

## 17. Key Takeaways

- Autocalibration helps identify common response patterns.
- `-ac` enables automatic calibration.
- `-acs` configures calibration strategies.
- `-acc` supplies custom calibration strings.
- `-ach` enables per-host calibration.
- `-ack` configures the calibration keyword.
- The default calibration keyword is `FUZZ`.
- Dynamic responses can complicate calibration.
- Different hosts may require different baselines.
- Autocalibration does not replace manual validation.
- Always compare calibrated and uncalibrated results.

## 18. Next Lesson

**54 - Recursive Fuzzing Lab**

In the next lesson, you will practice recursive fuzzing with FFUF.

You will learn how to:

- Enable recursive fuzzing.
- Understand recursive discovery.
- Configure recursion depth.
- Compare recursion strategies.
- Observe recursive job behavior.
- Control execution time.
- Recognize the limitations of recursive scanning.

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>