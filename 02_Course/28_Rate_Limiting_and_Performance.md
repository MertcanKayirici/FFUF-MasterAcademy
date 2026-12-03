# 28 - Rate Limiting and Performance

> **FFUF Master Academy — Course 28**

## 1. Introduction

FFUF is designed to perform web fuzzing efficiently.

However, sending requests too quickly can create problems:

- Overloading the target application.
- Triggering rate limits.
- Increasing network errors.
- Overwhelming a proxy.
- Producing unstable or incomplete results.
- Making the testing process difficult to control.

Performance tuning is not simply about making FFUF faster.

It is about controlling how requests are generated, how many requests run simultaneously, and how long the fuzzing process continues.

FFUF provides several options for managing these behaviors:

| Option | Purpose |
|---|---|
| `-t` | Controls concurrent requests |
| `-rate` | Limits requests per second |
| `-p` | Adds delays between requests |
| `-timeout` | Controls the maximum wait time for an individual request |
| `-maxtime` | Limits the total execution time |
| `-maxtime-job` | Limits the execution time of an individual job |
| `-sf` | Stops when more than 95% of responses are HTTP 403 |
| `-se` | Stops when too many spurious errors occur |
| `-sa` | Enables multiple automatic stopping conditions |

Understanding these options is essential for reliable fuzzing.

## 2. Understanding Concurrency

Concurrency refers to the number of requests that can be processed simultaneously.

FFUF uses multiple workers to send requests concurrently.

For example, consider a wordlist containing 1,000 entries.

With one worker, FFUF processes requests with very limited concurrency.

With multiple workers, several requests can be in progress at the same time.

### Basic Request Processing

```text
Wordlist
   |
   v
FFUF Input Queue
   |
   v
+-----------------------+
|     Worker Pool       |
|                       |
|  Worker 1             |
|  Worker 2             |
|  Worker 3             |
|  Worker 4             |
|  ...                  |
+-----------------------+
   |
   v
Target Application
   |
   v
HTTP Responses
   |
   v
Response Analysis
```

More workers can improve throughput, but they also increase the number of simultaneous requests.

This can affect the target, network, and proxy.

## 3. Controlling Concurrent Threads with `-t`

The `-t` option controls the number of concurrent workers.

### Basic Syntax

```bash
-t NUMBER
```

The documented default is:

```text
40
```

### Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 10
```

This configures FFUF to use 10 concurrent workers.

### Increasing Concurrency

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 100
```

This allows FFUF to process more requests concurrently.

However, increasing the thread count does not guarantee that the fuzzing process will become proportionally faster.

The target server, network connection, proxy, and response times can all become bottlenecks.

### Comparing Thread Counts

| Thread Count | General Behavior |
|---:|---|
| 1 | Very limited concurrency |
| 5 | Low concurrency |
| 10 | Moderate concurrency |
| 40 | FFUF default |
| 100 | High concurrency |
| 200+ | Potentially heavy load |

These values are examples, not universal performance recommendations.

## 4. Understanding Request Rate

Concurrency and request rate are related, but they are not the same.

Concurrency controls how many requests can be active simultaneously.

Request rate controls how many requests FFUF sends per second.

For example:

- `-t 50` allows up to 50 concurrent workers.
- `-rate 20` limits the overall request rate to 20 requests per second.

This means FFUF can use multiple workers while still respecting a request-rate limit.

### Understanding the Difference

```text
Concurrency (-t)
    |
    v
How many requests can be active
at the same time?

Request Rate (-rate)
    |
    v
How many requests can be sent
per second?
```

Both settings affect the behavior of the fuzzing process.

## 5. Controlling Request Rate with `-rate`

The `-rate` option sets the maximum number of requests per second.

### Basic Syntax

```bash
-rate NUMBER
```

The default value is:

```text
0
```

A value of `0` means that no request-rate limit is configured.

### Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -rate 20
```

This limits the overall request rate to 20 requests per second.

### Higher Request Rate

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -rate 100
```

This sets a maximum request rate of 100 requests per second.

### Combining Threads and Rate

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 50 \
  -rate 20
```

In this example:

- FFUF can use up to 50 concurrent workers.
- The total request rate is capped at 20 requests per second.

The rate limit applies across the workers rather than independently to each worker.

### Important Consideration

A higher thread count does not override the configured rate limit.

When `-rate` is enabled, FFUF still respects the configured request-rate ceiling.

## 6. Adding Delays with `-p`

The `-p` option introduces a delay between requests.

It accepts either a fixed delay or a range of delays.

### Fixed Delay

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -p 0.5
```

This configures a delay of 0.5 seconds between requests.

### Random Delay

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -p 0.1-2.0
```

This configures a randomized delay between 0.1 and 2.0 seconds.

### Comparing Delay Configurations

| Configuration | Behavior |
|---|---|
| `-p 0.1` | Fixed 0.1-second delay |
| `-p 0.5` | Fixed 0.5-second delay |
| `-p 1.0` | Fixed 1-second delay |
| `-p 0.1-1.0` | Random delay between 0.1 and 1.0 seconds |
| `-p 1.0-3.0` | Random delay between 1.0 and 3.0 seconds |

### When Is Delay Useful?

Delays can be useful when:

- Testing an application with limited capacity.
- Reducing request frequency.
- Working with rate-limited environments.
- Performing controlled tests.
- Avoiding unnecessary pressure on a service.

A random delay changes request timing, but it does not guarantee anonymity or prevent detection.

## 7. Understanding Threads, Rate, and Delay Together

These options control different aspects of FFUF execution.

| Option | Controls | Example |
|---|---|---|
| `-t` | Concurrent workers | `-t 20` |
| `-rate` | Maximum requests per second | `-rate 10` |
| `-p` | Delay between requests | `-p 0.5` |

### Example Configuration

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 10 \
  -rate 5 \
  -p 0.2
```

This configuration combines:

- 10 concurrent workers.
- A maximum request rate of 5 requests per second.
- A 0.2-second delay setting.

The request-rate limit and delay are separate controls. Do not assume that their effects can be calculated by simply adding or multiplying their values.

### Practical Rule

Start with conservative settings.

Increase concurrency or request rate only when the target and testing environment can handle the additional traffic.

## 8. Controlling Individual Request Timeouts

Some applications respond slowly.

Others may stop responding entirely.

The `-timeout` option controls how long FFUF waits for an individual HTTP request before timing out.

### Basic Syntax

```bash
-timeout SECONDS
```

The documented default is:

```text
10
```

### Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -timeout 5
```

This configures a five-second timeout for individual requests.

### Increasing the Timeout

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -timeout 30
```

This gives each request more time to complete.

### Comparing Timeout Values

| Timeout | General Purpose |
|---:|---|
| 2 seconds | Short timeout |
| 5 seconds | Relatively short timeout |
| 10 seconds | FFUF default |
| 30 seconds | Longer timeout |
| 60 seconds | Extended timeout |

A shorter timeout can help move past unresponsive requests more quickly.

A longer timeout may be necessary when testing applications that legitimately take more time to respond.

### Important Distinction

`-timeout` does not limit the entire fuzzing process.

It controls the waiting time for an individual request.

For total execution limits, use `-maxtime`.

## 9. Limiting the Total Execution Time with `-maxtime`

The `-maxtime` option defines the maximum execution time for the entire FFUF process.

Its value is expressed in seconds.

### Basic Syntax

```bash
-maxtime SECONDS
```

The default value is:

```text
0
```

A value of `0` means there is no configured overall time limit.

### Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -maxtime 300
```

This limits the entire fuzzing process to 300 seconds.

That is five minutes.

### Common Time Values

| Seconds | Duration |
|---:|---|
| 60 | 1 minute |
| 300 | 5 minutes |
| 600 | 10 minutes |
| 1800 | 30 minutes |
| 3600 | 1 hour |

### When Is It Useful?

`-maxtime` is useful when:

- A test must finish within a fixed time window.
- You want to prevent an operation from running indefinitely.
- You are working with a predefined testing budget.
- You need predictable execution boundaries.

When the configured limit is reached, FFUF stops the overall process.

## 10. Understanding Per-Job Time Limits with `-maxtime-job`

FFUF can create multiple jobs during operations such as recursive fuzzing.

The `-maxtime-job` option limits how long an individual job can run.

### Basic Syntax

```bash
-maxtime-job SECONDS
```

The default value is:

```text
0
```

A value of `0` means there is no configured per-job time limit.

### Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -maxtime-job 60
```

Each job is limited to 60 seconds.

If an individual job reaches its limit, FFUF can abandon that job and continue processing other queued jobs.

### Comparing Time Limits

| Option | Scope | Behavior |
|---|---|---|
| `-maxtime` | Entire process | Stops the overall operation |
| `-maxtime-job` | Individual job | Limits one job before moving on |

### Combining Both Options

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -maxtime 600 \
  -maxtime-job 60
```

This configuration:

- Limits the entire process to 600 seconds.
- Limits each individual job to 60 seconds.
- Allows the recursive workflow to move between jobs within the overall time budget.

## 11. Understanding Automatic Stop Conditions

Sometimes a target clearly indicates that the fuzzing process is not proceeding normally.

For example:

- The server returns HTTP 403 for almost every request.
- The target begins producing too many errors.
- The application starts returning HTTP 429 responses.

FFUF provides automatic stopping options to help handle these conditions.

### `-sf` — Stop on a Wall of 403 Responses

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -sf
```

FFUF stops when more than 95% of responses return HTTP 403 Forbidden.

This can indicate that the application or an intermediary is denying most requests.

### `-se` — Stop on Spurious Errors

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -se
```

This option enables stopping when FFUF encounters an excessive number of spurious errors.

The documented threshold is based on the number of errors relative to the configured thread count.

### `-sa` — Stop on All Error Conditions

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -sa
```

This option enables:

- `-sf`
- `-se`
- An additional stopping condition when more than 20% of responses are HTTP 429 Too Many Requests.

### Comparison

| Option | Stopping Condition |
|---|---|
| `-sf` | More than 95% HTTP 403 responses |
| `-se` | Excessive spurious errors |
| `-sa` | Both conditions above and excessive HTTP 429 responses |

These options help prevent a fuzzing operation from continuing under clearly problematic conditions.

They do not replace responsible request-rate configuration.

## 12. Understanding HTTP 429 and Rate Limiting

HTTP 429 means:

```text
429 Too Many Requests
```

The server is indicating that too many requests have been received within a particular period.

For example:

```text
HTTP/1.1 429 Too Many Requests
Content-Type: application/json

{
  "error": "rate_limit_exceeded"
}
```

An application may also return a `Retry-After` header indicating when another request may be appropriate.

### Example Response

```text
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

This response indicates that the server is asking the client to wait before making another request.

### Recommended Response to HTTP 429

When you encounter HTTP 429:

1. Stop increasing the request rate.
2. Review the application's rate-limit behavior.
3. Check whether a `Retry-After` header is present.
4. Reduce the configured request rate.
5. Follow the testing rules and limits of the environment.

Do not treat rate limiting as an obstacle that must always be bypassed.

It is an important part of an application's protection mechanisms.

## 13. Estimating Fuzzing Duration

Understanding the relationship between request count and request rate helps estimate execution time.

A simplified estimate is:

\[
T \approx \frac{N}{R}
\]

Where:

- \(T\) = estimated execution time in seconds.
- \(N\) = total number of requests.
- \(R\) = configured requests per second.

### Example

Suppose:

- Wordlist contains 10,000 entries.
- Request rate is limited to 20 requests per second.

The simplified estimate is:

\[
T \approx \frac{10000}{20}
\]

\[
T \approx 500 \text{ seconds}
\]

This is approximately 8 minutes and 20 seconds.

### Important Limitations

This is only a simplified estimate.

Actual execution time may be affected by:

- Response latency.
- Request timeouts.
- Network instability.
- Server processing time.
- Proxy overhead.
- Input generation.
- Additional requests from the selected workflow.
- Delay configuration.

The formula is useful for planning, but it should not be treated as an exact prediction.

## 14. Performance Bottlenecks

Increasing FFUF's settings does not automatically improve performance.

A fuzzing operation depends on several components.

```text
             FFUF
               |
               v
        Request Generation
               |
               v
        Network Connection
               |
               v
          Proxy Layer
               |
               v
       Target Application
               |
               v
       Response Processing
```

Any component can become a bottleneck.

### Common Bottlenecks

| Component | Possible Problem |
|---|---|
| FFUF workers | Too few concurrent workers |
| Network | High latency or limited bandwidth |
| Proxy | Proxy cannot process requests quickly enough |
| Target server | Application cannot handle the request volume |
| DNS | Slow hostname resolution |
| Response processing | Large responses require more processing |
| Input generation | External generators introduce overhead |

### Important Principle

Performance tuning should identify the actual bottleneck instead of blindly increasing thread counts.

## 15. Practical Performance Configurations

Different testing environments require different configurations.

The following examples are starting points for controlled testing, not universal recommendations.

### Low-Impact Configuration

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 5 \
  -rate 2 \
  -timeout 10
```

Characteristics:

- Low concurrency.
- Low request rate.
- Standard request timeout.

Useful for testing a fragile local application.

### Balanced Configuration

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 20 \
  -rate 20 \
  -timeout 10
```

Characteristics:

- Moderate concurrency.
- Controlled request rate.
- Standard request timeout.

Useful for a local environment with sufficient resources.

### Time-Limited Configuration

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 10 \
  -rate 5 \
  -maxtime 300
```

Characteristics:

- Controlled concurrency.
- Limited request rate.
- Maximum execution time of five minutes.

Useful when the testing window is restricted.

### Recursive Configuration

```bash
ffuf \
  -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -t 10 \
  -rate 5 \
  -maxtime 600 \
  -maxtime-job 60
```

Characteristics:

- Recursive discovery.
- Limited concurrency.
- Controlled request rate.
- Overall execution limit.
- Per-job execution limit.

Useful for controlled recursive testing.

## 16. Practical Workflow

A structured workflow helps balance performance and stability.

### Step 1 — Establish a Baseline

Run FFUF with a small wordlist and default settings.

```bash
ffuf \
  -w small-wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Observe the response behavior.

### Step 2 — Reduce Concurrency

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 5
```

Compare the behavior with the baseline.

### Step 3 — Configure Request Rate

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 10 \
  -rate 5
```

Observe how the request-rate limit changes execution.

### Step 4 — Introduce a Delay

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -p 0.5
```

Observe the effect of request delays.

### Step 5 — Configure Timeouts

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -timeout 15
```

Compare the behavior when the target responds slowly.

### Step 6 — Configure Execution Limits

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -maxtime 300
```

Verify that the overall execution time is limited.

### Step 7 — Review Errors

Observe:

- HTTP 403 responses.
- HTTP 429 responses.
- Connection failures.
- Request timeouts.
- Unexpected server errors.

Adjust the configuration according to the results.

## 17. Common Mistakes

| Mistake | Explanation | Solution |
|---|---|---|
| Increasing `-t` unnecessarily | More workers can increase target load | Increase gradually |
| Confusing threads with request rate | They control different behaviors | Understand `-t` and `-rate` separately |
| Ignoring HTTP 429 | The server is indicating a rate limit | Reduce request frequency |
| Using very short timeouts | Legitimate slow responses may be lost | Choose a suitable timeout |
| Forgetting `-maxtime` | A process may continue longer than intended | Configure an execution limit |
| Confusing `-maxtime` and `-maxtime-job` | They apply to different execution scopes | Select the appropriate limit |
| Ignoring proxy capacity | The proxy may become the bottleneck | Monitor proxy performance |
| Assuming higher concurrency always means higher speed | Network and server limits still apply | Identify the actual bottleneck |
| Treating random delays as anonymity | Random timing does not guarantee evasion | Use delays for controlled traffic management |

## 18. Practical Exercise

Use a local test application or another explicitly authorized target.

### Task 1 — Test Different Thread Counts

Run FFUF with:

```bash
-t 1
```

Then repeat with:

```bash
-t 5
```

And:

```bash
-t 10
```

Compare execution behavior.

### Task 2 — Configure Request Rate

Run:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -rate 5
```

Observe the request rate.

### Task 3 — Configure Delays

Run:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -p 0.5
```

Compare the execution behavior with the previous task.

### Task 4 — Configure Request Timeout

Run:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -timeout 5
```

Observe how FFUF handles slow requests.

### Task 5 — Configure Overall Time Limit

Run:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -maxtime 60
```

Verify that the entire process is limited to 60 seconds.

### Task 6 — Configure Automatic Stop Conditions

Run:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -sa
```

Explain the stopping conditions enabled by this option.

### Task 7 — Analysis

Answer these questions:

1. What is concurrency?
2. What does `-t` control?
3. What is the difference between `-t` and `-rate`?
4. What does `-p` control?
5. What is the purpose of `-timeout`?
6. What is the difference between `-maxtime` and `-maxtime-job`?
7. What does HTTP 429 indicate?
8. What does `-sf` detect?
9. What additional stopping conditions does `-sa` enable?
10. Why does increasing the thread count not always improve performance?

## 19. Key Takeaways

- Concurrency controls how many requests can run simultaneously.
- `-t` configures the number of concurrent workers.
- `-rate` limits the overall number of requests per second.
- `-p` introduces fixed or randomized delays between requests.
- `-timeout` controls the waiting time for an individual request.
- `-maxtime` limits the entire fuzzing process.
- `-maxtime-job` limits the execution time of individual jobs.
- `-sf` stops when more than 95% of responses are HTTP 403.
- `-se` detects excessive spurious errors.
- `-sa` enables multiple automatic stopping conditions, including excessive HTTP 429 responses.
- Performance depends on FFUF, the network, proxies, and the target application.
- Responsible rate management improves testing stability and reliability.

## 20. Next Lesson

In the next lesson, we will explore **Interactive Console and Job Management**.

We will learn how to interact with FFUF during execution, manage running jobs, modify settings, and control ongoing fuzzing operations.

## References

- [FFUF Official Documentation — Performance and Rate](https://github.com/ffuf/ffuf/wiki/Performance-and-rate)
- [FFUF Official CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [HTTP Semantics — RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)
- [HTTP Status Code 429 — RFC 6585](https://www.rfc-editor.org/rfc/rfc6585)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>