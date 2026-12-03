# 17 - Performance Options Reference

## 1. Overview

FFUF is designed to perform high-speed web fuzzing by sending multiple HTTP requests concurrently.

Its performance options control how quickly requests are generated, how long FFUF waits for responses, and when a fuzzing operation should stop.

These settings are important because high request volumes can:

- Overload a target application.
- Consume excessive network resources.
- Trigger rate-limiting mechanisms.
- Cause temporary IP blocking.
- Produce connection errors.
- Make results less reliable when the target cannot handle the request volume.

FFUF provides several options for controlling performance and execution behavior.

This document covers:

- Concurrent request threads.
- Request-rate limiting.
- Request delays.
- HTTP request timeouts.
- Overall execution time limits.
- Per-job execution time limits.
- Automatic stopping conditions.
- Silent output mode.

All examples use controlled settings and the local FFUF Academy environment unless otherwise specified.

---

## 2. Performance Options Overview

| Option | Description | Default |
|---|---|---|
| `-t` | Number of concurrent threads. | `40` |
| `-rate` | Maximum requests per second. | `0` (unlimited) |
| `-p` | Delay between requests; supports fixed or random ranges. | No delay |
| `-timeout` | Maximum time to wait for an individual HTTP response, in seconds. | `10` |
| `-maxtime` | Maximum execution time for the entire FFUF process, in seconds. | `0` (unlimited) |
| `-maxtime-job` | Maximum execution time for an individual job, in seconds. | `0` (unlimited) |
| `-sf` | Stop when more than 95% of responses return HTTP 403. | Disabled |
| `-se` | Stop when excessive spurious errors occur. | Disabled |
| `-sa` | Enable all automatic stopping conditions. | Disabled |
| `-s` | Suppress additional terminal output. | Disabled |

These options control different aspects of execution.

For example, reducing the thread count does not necessarily impose a strict requests-per-second limit. Similarly, increasing the timeout does not increase the maximum execution time of the entire scan.

---

## 3. Concurrent Threads with `-t`

The `-t` option controls how many requests FFUF can process concurrently.

### Syntax

```bash
-t NUMBER
```

### Default Value

```text
40
```

### Example

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 20
```

This configures FFUF to use 20 concurrent threads.

### 3.1 Understanding Concurrency

Concurrency means that multiple requests can be in progress at the same time.

For example:

```text
Threads: 1

Request 1 ───────── Response 1
Request 2 ───────── Response 2
Request 3 ───────── Response 3
```

With multiple threads:

```text
Threads: 3

Request 1 ───────── Response 1
Request 2 ───── Response 2
Request 3 ─────────── Response 3
```

The second example illustrates how requests can overlap instead of waiting for every previous request to finish.

### 3.2 Choosing a Thread Count

| Thread Count | Typical Behavior |
|---:|---|
| `1` | Sequential request processing. |
| `5` | Low concurrency. |
| `10` | Moderate concurrency. |
| `20` | Higher concurrency. |
| `40` | FFUF default. |
| `100` | High concurrency; requires careful evaluation. |

These values are examples, not universal performance categories.

The appropriate setting depends on:

- Target capacity.
- Network latency.
- Server response time.
- Rate-limiting policies.
- Network reliability.
- Authorization and testing scope.

### 3.3 Low-Concurrency Example

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 5
```

This is useful when you want to limit simultaneous requests.

### 3.4 High-Concurrency Example

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 40
```

This uses the default concurrency level explicitly.

**Important:** Increasing the thread count does not guarantee a proportional increase in throughput. Server capacity, network latency, connection limits, and request-rate restrictions can become bottlenecks.

---

## 4. Request Rate Limiting with `-rate`

The `-rate` option controls the maximum number of requests FFUF sends per second.

Unlike `-t`, which controls concurrency, `-rate` controls request frequency.

### Syntax

```bash
-rate NUMBER
```

### Default Value

```text
0
```

A value of `0` means there is no explicit requests-per-second limit.

### Example

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -rate 10
```

This limits the request rate to 10 requests per second.

### 4.1 Threads vs. Rate

These two options are often confused.

| Option | Controls | Example |
|---|---|---|
| `-t` | Number of concurrent requests. | `-t 10` |
| `-rate` | Maximum requests per second. | `-rate 10` |

Consider the following command:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 20 \
  -rate 5
```

This configuration allows up to 20 concurrent threads while limiting the overall request rate to 5 requests per second.

The two settings work together.

### 4.2 Controlled Request Rate

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 5 \
  -rate 2
```

This is an example of a conservative configuration for an authorized test environment.

### 4.3 Changing the Rate During Execution

FFUF's interactive console supports changing the request rate while a job is running.

The interactive command is:

```text
rate
```

This allows the operator to adjust the rate without necessarily restarting the entire operation.

Consult the interactive console reference for the available command syntax.

**Important:** A request-rate limit is not a guarantee that every server will accept the traffic. Other limits, such as connection capacity and application-level throttling, may still apply.

---

## 5. Request Delay with `-p`

The `-p` option introduces a delay between requests.

It supports:

- A fixed delay.
- A random delay within a specified range.

### Syntax

Fixed delay:

```bash
-p SECONDS
```

Random delay:

```bash
-p MIN-MAX
```

### 5.1 Fixed Delay

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -p 0.5
```

This configures a delay of 0.5 seconds between requests.

### 5.2 Random Delay

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -p 0.1-1.0
```

This selects a random delay between 0.1 and 1.0 seconds.

### 5.3 Fixed vs. Random Delay

| Configuration | Behavior |
|---|---|
| `-p 0.5` | Fixed 0.5-second delay. |
| `-p 0.1-1.0` | Random delay between 0.1 and 1.0 seconds. |
| No `-p` | No additional configured delay. |

### 5.4 When to Use Delays

Request delays can be useful when:

- Testing systems with limited capacity.
- Respecting an explicitly agreed request frequency.
- Reducing pressure on an application.
- Investigating rate-limiting behavior in a controlled environment.

**Important:** A random delay is not a substitute for an explicit rate limit. Use `-rate` when a strict requests-per-second ceiling is required.

---

## 6. Request Timeout with `-timeout`

The `-timeout` option determines how long FFUF waits for an individual HTTP response before giving up on that request.

### Syntax

```bash
-timeout SECONDS
```

### Default Value

```text
10
```

### Example

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -timeout 15
```

This configures a 15-second request timeout.

### 6.1 Short Timeout

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -timeout 5
```

A shorter timeout can help move past unresponsive endpoints more quickly.

However, slow but legitimate responses may be abandoned.

### 6.2 Longer Timeout

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -timeout 30
```

A longer timeout can be useful when the target application is expected to respond slowly.

### 6.3 Understanding Timeout Behavior

A request timeout applies to an individual request.

It does not define how long the entire fuzzing operation can run.

For example:

```text
Request 1: 10-second timeout
Request 2: 10-second timeout
Request 3: 10-second timeout

Overall scan: Can continue beyond 10 seconds
```

Use `-maxtime` when you need to limit the total execution time.

---

## 7. Overall Execution Time with `-maxtime`

The `-maxtime` option defines the maximum running time of the entire FFUF process.

### Syntax

```bash
-maxtime SECONDS
```

### Default Value

```text
0
```

A value of `0` means no overall time limit.

### Example

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -maxtime 60
```

This limits the entire fuzzing operation to 60 seconds.

### 7.1 Practical Time Limits

| Value | Maximum Duration |
|---:|---|
| `30` | 30 seconds |
| `60` | 1 minute |
| `300` | 5 minutes |
| `600` | 10 minutes |
| `1800` | 30 minutes |

### 7.2 Why Use `-maxtime`?

It is useful when:

- A scan must finish within a fixed time window.
- You are testing a large wordlist.
- You want to prevent unexpectedly long executions.
- You are running automated workflows.
- You need a predictable upper bound for the overall process.

### 7.3 Example with Output

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -maxtime 120 \
  -o results.json \
  -of json
```

This runs the scan with a two-minute overall time limit and saves its results.

---

## 8. Per-Job Execution Time with `-maxtime-job`

The `-maxtime-job` option limits the execution time of an individual FFUF job.

This is particularly useful when using features that create multiple jobs, such as:

- Recursive fuzzing.
- Sniper mode.

### Syntax

```bash
-maxtime-job SECONDS
```

### Default Value

```text
0
```

A value of `0` means no per-job time limit.

### Example

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -maxtime-job 60
```

Each job is limited to 60 seconds.

### 8.1 Understanding Jobs

A job represents an individual fuzzing operation.

In recursive fuzzing, discovering a directory can create another job.

Conceptually:

```text
Initial Job
    |
    +-- Discover /admin/
    |       |
    |       +-- Recursive Job
    |
    +-- Discover /backup/
            |
            +-- Recursive Job
```

`-maxtime-job` limits the execution time of each job independently.

### 8.2 Difference Between `-maxtime` and `-maxtime-job`

| Feature | `-maxtime` | `-maxtime-job` |
|---|---|---|
| Scope | Entire FFUF process | Individual job |
| Unit | Seconds | Seconds |
| Default | `0` | `0` |
| Stops all remaining jobs | Yes | No; the current job is abandoned and processing can continue with the next queued job |
| Useful with recursion | Yes | Especially useful |
| Useful with sniper mode | Yes | Especially useful |

### 8.3 Combining Both Options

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

- Limits the overall process to 300 seconds.
- Limits each individual job to 60 seconds.
- Enables recursive fuzzing.
- Limits recursion depth to two levels.

The overall time limit still applies even when individual jobs have their own limits.

---

## 9. Automatic Stop on Excessive HTTP 403 Responses with `-sf`

The `-sf` option tells FFUF to stop when more than 95% of responses return HTTP 403 Forbidden.

### Syntax

```bash
-sf
```

### Example

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -sf
```

### 9.1 Why Is This Useful?

A large proportion of HTTP 403 responses may indicate:

- Access restrictions.
- Request filtering.
- A security control blocking the activity.
- An environment that does not permit the requested operation.

FFUF can use this condition as a signal that continuing the scan may be unproductive.

### 9.2 Important Behavior

The stop condition is evaluated after FFUF has received a sufficient sample of responses.

The documented threshold is more than 95% HTTP 403 responses.

**Important:** An HTTP 403 response does not automatically prove that an IP address has been blocked. It can also represent ordinary authorization restrictions or application-level access controls.

Investigate the response context before drawing conclusions.

---

## 10. Automatic Stop on Spurious Errors with `-se`

The `-se` option tells FFUF to stop when excessive spurious errors occur.

### Syntax

```bash
-se
```

### Example

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -se
```

### 10.1 Understanding Spurious Errors

Spurious errors are unexpected errors that can indicate problems with the fuzzing operation.

Potential causes include:

- Network instability.
- Connection failures.
- Target unavailability.
- Unexpected transport errors.
- Excessive request failures.

FFUF uses an internal threshold based on the configured thread count.

The documented condition is triggered when the number of such errors exceeds twice the thread count.

### 10.2 When to Use It

Use `-se` when you want FFUF to stop instead of continuing through a large number of unexpected errors.

This is useful in automated workflows and unstable testing environments.

---

## 11. Stop on All Error Conditions with `-sa`

The `-sa` option enables all supported automatic stop conditions.

It implies:

- `-sf`
- `-se`

It also enables stopping when more than 20% of responses return HTTP 429 Too Many Requests.

### Syntax

```bash
-sa
```

### Example

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -sa
```

### 11.1 Conditions Covered by `-sa`

| Condition | Behavior |
|---|---|
| Excessive HTTP 403 responses | Stops when more than 95% of responses return 403. |
| Excessive spurious errors | Stops when the documented error threshold is exceeded. |
| Excessive HTTP 429 responses | Stops when more than 20% of responses return 429. |

These conditions help prevent FFUF from continuing when the target is clearly rejecting or failing to handle the request volume.

### 11.2 Why HTTP 429 Matters

HTTP 429 means:

```text
429 Too Many Requests
```

It generally indicates that the server is applying a request-rate restriction.

When this occurs:

1. Stop or reduce the request volume.
2. Review the target's documented testing limits.
3. Check whether the server provides a `Retry-After` header.
4. Resume only within the authorized request policy.

Do not treat rate-limit responses as a reason to increase traffic.

### 11.3 `-sf`, `-se`, and `-sa` Comparison

| Option | HTTP 403 Threshold | Spurious Errors | HTTP 429 Threshold |
|---|---|---|---|
| `-sf` | Yes | No | No |
| `-se` | No | Yes | No |
| `-sa` | Yes | Yes | Yes |

**Important:** The automatic stop conditions are evaluated after FFUF has collected a sufficient response sample. They are safeguards, not guarantees that the target will never experience excessive traffic.

---

## 12. Silent Mode with `-s`

The `-s` option suppresses additional terminal information.

### Syntax

```bash
-s
```

### Example

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -s
```

Silent mode is useful when:

- Running FFUF in scripts.
- Redirecting output.
- Piping results into another command.
- Avoiding progress information.
- Keeping terminal output minimal.

### 12.1 Silent Mode vs. JSON Output

These options have different purposes.

| Option | Purpose |
|---|---|
| `-s` | Suppresses additional terminal information. |
| `-json` | Produces newline-delimited JSON output. |

For machine-readable output, use `-json` rather than assuming silent mode produces structured data.

Example:

```bash
ffuf \
  -json \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

---

## 13. Understanding Performance Interactions

Performance options should be considered together rather than independently.

### 13.1 Threads and Rate

```bash
-t 20 -rate 5
```

This combines concurrency with an explicit request-rate limit.

### 13.2 Rate and Delay

```bash
-rate 5 -p 0.2
```

Both options influence request scheduling. They should not be assumed to produce a simple additive or multiplicative throughput calculation.

### 13.3 Timeout and Overall Time

```bash
-timeout 10 -maxtime 120
```

This configures:

- A maximum wait of 10 seconds for an individual request.
- A maximum execution time of 120 seconds for the entire process.

### 13.4 Recursion and Per-Job Limits

```bash
-recursion -maxtime-job 60
```

This limits how long an individual recursive job can run.

### 13.5 Full Controlled Example

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 5 \
  -rate 2 \
  -p 0.1-0.5 \
  -timeout 10 \
  -maxtime 120 \
  -sa
```

This configuration combines:

- Five concurrent threads.
- A maximum rate of two requests per second.
- A random delay between 0.1 and 0.5 seconds.
- A 10-second request timeout.
- A two-minute overall execution limit.
- Automatic stopping conditions for excessive errors and restrictive responses.

The actual number of requests completed depends on response times, scheduling, and other runtime conditions.

---

## 14. Estimating Scan Duration

A rough estimate can help when planning a fuzzing operation.

Suppose:

- Wordlist contains 1,000 entries.
- Request rate is limited to 10 requests per second.
- No additional jobs are created.
- Requests complete successfully.

A theoretical minimum based only on the rate limit is:

\[
\text{Estimated Time} =
\frac{\text{Number of Requests}}{\text{Requests per Second}}
\]

\[
\frac{1000}{10} = 100 \text{ seconds}
\]

Therefore, the theoretical estimate is approximately 100 seconds.

Actual execution time may be longer because of:

- Network latency.
- Server processing time.
- Request delays.
- Timeouts.
- Retries or connection behavior.
- Additional jobs.
- Scheduling overhead.

This calculation is a planning estimate, not a guarantee of completion time.

---

## 15. Practical Examples

All examples use the local training environment.

### Example 1 — Low Thread Count

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 5
```

**Objective:** Reduce the number of concurrent requests.

### Example 2 — Explicit Request Rate

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -rate 2
```

**Objective:** Limit the request rate to two requests per second.

### Example 3 — Fixed Delay

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -p 0.5
```

**Objective:** Introduce a fixed delay between requests.

### Example 4 — Random Delay

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -p 0.1-0.5
```

**Objective:** Use a random delay within the specified range.

### Example 5 — Custom Timeout

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -timeout 15
```

**Objective:** Allow up to 15 seconds for an individual request.

### Example 6 — Maximum Execution Time

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -maxtime 60
```

**Objective:** Limit the entire operation to 60 seconds.

### Example 7 — Automatic Stop Conditions

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -sa
```

**Objective:** Enable all automatic stopping conditions.

### Example 8 — Controlled Recursive Fuzzing

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -t 5 \
  -rate 2 \
  -maxtime 180 \
  -maxtime-job 60 \
  -sa
```

**Objective:** Combine recursion, conservative traffic settings, time limits, and automatic stopping conditions.

---

## 16. Troubleshooting

### 16.1 FFUF Is Too Slow

**Possible causes:**

- Low thread count.
- Low request-rate limit.
- Long request delays.
- Slow target responses.
- Network latency.

**Recommended checks:**

1. Review the configured thread count.
2. Check the request-rate limit.
3. Review the delay setting.
4. Inspect target response times.
5. Confirm that the target can safely handle the configured traffic.

Do not increase traffic without considering the target's capacity and authorization limits.

### 16.2 FFUF Produces Too Many Connection Errors

**Possible causes:**

- Target instability.
- Network interruptions.
- Connection limits.
- Excessive concurrency.
- Incorrect target configuration.

**Recommended checks:**

- Reduce `-t`.
- Review `-timeout`.
- Test basic connectivity.
- Inspect the target's server logs when available.
- Use `-se` or `-sa` to stop on excessive errors.

### 16.3 FFUF Stops Because of HTTP 403 Responses

**Possible causes:**

- Access-control restrictions.
- Security filtering.
- Application permissions.
- Testing restrictions.

**Recommended checks:**

1. Inspect representative responses.
2. Verify the intended target and scope.
3. Check whether the test account has appropriate permissions.
4. Confirm whether the application is expected to return 403.

Do not assume every 403 response means the same thing.

### 16.4 FFUF Receives HTTP 429 Responses

**Possible causes:**

- Request-rate restrictions.
- Application-level throttling.
- Infrastructure rate limits.

**Recommended checks:**

1. Stop or reduce the request volume.
2. Review the authorized testing limits.
3. Inspect any `Retry-After` response header.
4. Resume only when permitted.

### 16.5 Scan Ends Before All Inputs Are Processed

**Possible causes:**

- `-maxtime` reached.
- `-maxtime-job` reached.
- `-sf`, `-se`, or `-sa` triggered.
- Manual interruption.

**Recommended checks:**

Review the command-line options and the terminal output to identify why the operation stopped.

---

## 17. Performance Best Practices

### 17.1 Start Conservatively

Begin with a low thread count and an explicit request-rate limit.

Increase traffic only when the testing scope and target capacity permit it.

### 17.2 Use Rate Limits When Necessary

`-t` and `-rate` solve different problems.

Use `-rate` when a maximum requests-per-second value is required.

### 17.3 Choose Appropriate Timeouts

A timeout that is too short can cause valid responses to be abandoned.

A timeout that is too long can make unresponsive targets consume more execution time.

### 17.4 Set an Overall Time Limit

Use `-maxtime` when an operation must remain within a defined time window.

### 17.5 Limit Individual Jobs When Recursing

Use `-maxtime-job` when individual recursive or sniper jobs should not consume the entire execution budget.

### 17.6 Enable Automatic Stop Conditions

Consider `-sa` for workflows where excessive 403 responses, 429 responses, or spurious errors should stop the operation.

### 17.7 Monitor the Target

Observe server health, response times, and error rates throughout the assessment.

### 17.8 Respect Testing Authorization

Performance tuning does not override authorization or agreed traffic limits.

A fast scan is not necessarily a better scan.

---

## 18. Quick Reference

| Option | Purpose | Example |
|---|---|---|
| `-t` | Concurrent threads | `-t 10` |
| `-rate` | Requests per second | `-rate 5` |
| `-p` | Fixed or random delay | `-p 0.5` |
| `-timeout` | Per-request timeout | `-timeout 15` |
| `-maxtime` | Overall execution limit | `-maxtime 120` |
| `-maxtime-job` | Per-job execution limit | `-maxtime-job 60` |
| `-sf` | Stop on excessive HTTP 403 responses | `-sf` |
| `-se` | Stop on excessive spurious errors | `-se` |
| `-sa` | Enable all automatic stop conditions | `-sa` |
| `-s` | Silent terminal output | `-s` |

---

## 19. Related References

| File | Description |
|---|---|
| `01_FFUF_Commands.md` | General FFUF command usage. |
| `02_FFUF_CLI_Flags.md` | Complete command-line option reference. |
| `08_Fuzzing_Modes_Reference.md` | Fuzzing modes and their execution behavior. |
| `10_Recursive_Fuzzing_Reference.md` | Recursive fuzzing and job management. |
| `14_Proxy_Reference.md` | Proxy configuration and request routing. |
| `15_Output_Formats_Reference.md` | Saving scan results and logs. |
| `16_Configuration_Reference.md` | Reusable FFUF settings. |
| `18_Scraper_Reference.md` | Extracting information from HTTP responses. |

---

## 20. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Wiki — Performance and Rate](https://github.com/ffuf/ffuf/wiki/Performance-and-rate)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Wiki — Recursion](https://github.com/ffuf/ffuf/wiki/Recursion)
- [FFUF Interactive Console](https://github.com/ffuf/ffuf/wiki/Interactive-console)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Performance Options Reference<br>
  Learn • Practice • Understand
</p>