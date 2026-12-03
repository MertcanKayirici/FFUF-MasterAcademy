# 07 - FFUF Execution Workflow

> **FFUF Master Academy — Part 02: Architecture**

## 1. Introduction

In the previous lesson, we examined how FFUF processes input values, constructs HTTP requests, communicates with a target, and evaluates responses.

Now we will bring those concepts together by examining the complete execution workflow of an FFUF job.

A fuzzing operation is not simply a loop that sends requests. It involves several coordinated stages:

- Initialization.
- Configuration validation.
- Input provider preparation.
- Request generation.
- Concurrent execution.
- Response processing.
- Result handling.
- Job completion.

Understanding this lifecycle helps explain how FFUF behaves during real-world testing and makes troubleshooting easier.

All practical examples in this lesson assume an authorized target or a locally controlled lab.

## 2. Overview of the Execution Lifecycle

A simplified FFUF execution lifecycle can be represented as follows:

```text
             START
               |
               v
       Parse CLI Arguments
               |
               v
       Load Configuration
               |
               v
       Validate Parameters
               |
               v
       Initialize Components
               |
               v
       Prepare Input Providers
               |
               v
       Generate Payloads
               |
               v
       Construct HTTP Requests
               |
               v
       Execute Requests
               |
               v
       Process Responses
               |
               v
       Apply Matchers / Filters
               |
               v
       Store and Display Results
               |
               v
       Check Remaining Work
               |
          +----+----+
          |         |
        Yes         No
          |         |
          v         v
      Next Job   Finalize
                    |
                    v
                   END
```

This diagram represents the conceptual workflow. Actual internal implementation details may involve asynchronous operations and additional coordination between components.

## 3. Stage 1 — Initialization

The execution process begins when the user launches FFUF.

Example:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ
```

FFUF must initialize the components required for the operation.

These include:

| Component | Responsibility |
|---|---|
| Argument Parser | Reads command-line arguments |
| Configuration | Stores execution settings |
| Input Provider | Supplies candidate values |
| Request Generator | Builds requests |
| HTTP Client | Communicates with the target |
| Response Processor | Evaluates HTTP responses |
| Output Handler | Displays and saves results |

The initialization stage establishes the environment in which the fuzzing operation will run.

## 4. Stage 2 — Configuration Validation

Before executing requests, FFUF needs a usable configuration.

Consider:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -t 20 \
  -mc 200,403
```

The configuration includes:

- Target URL.
- Input source.
- Thread count.
- Matching rules.

Configuration validation helps identify invalid or incompatible settings before the main operation proceeds.

For example, a missing required input source or an invalid URL can prevent the operation from starting correctly.

### Why Validation Matters

Without validation, errors could occur later during request generation or execution.

Early validation helps make failures easier to identify.

## 5. Stage 3 — Input Provider Preparation

After initialization, FFUF prepares the source of candidate values.

A basic wordlist might contain:

```text
admin
login
dashboard
api
uploads
```

The input provider makes these values available to the execution process.

### 5.1 Input Provider Responsibilities

An input provider is responsible for supplying values to the fuzzing workflow.

Depending on the selected input mechanism, values may originate from:

- Wordlist files.
- Standard input.
- Generated command output.
- Multiple input sources.

Example using a wordlist:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ
```

Example using generated input:

```bash
ffuf \
  --input-cmd "seq 1 10" \
  --input-num 10 \
  -u https://lab.local/item/FUZZ
```

Both examples provide candidate values, but they use different input mechanisms.

### 5.2 Input Preparation and Payload Generation

These concepts are related but not identical.

| Concept | Responsibility |
|---|---|
| Input Provider | Supplies candidate values |
| Payload Generation | Produces the values used in requests |
| Keyword Substitution | Inserts values into request positions |

This distinction becomes particularly important when multiple wordlists or custom input providers are used.

## 6. Stage 4 — Request Generation

Once a payload is available, FFUF uses it to construct a request.

Consider:

```text
https://lab.local/FUZZ
```

The current payload:

```text
admin
```

Produces:

```text
https://lab.local/admin
```

The generated request may include additional configuration:

```http
GET /admin HTTP/1.1
Host: lab.local
User-Agent: ffuf
```

Request generation can involve:

- URL construction.
- HTTP method selection.
- Header configuration.
- Cookie handling.
- Request body construction.
- Keyword replacement.

The result is a request ready for execution.

## 7. Stage 5 — Request Scheduling and Concurrency

FFUF supports concurrent request execution.

Instead of waiting for every request to finish before generating the next one, multiple requests can be active at the same time.

The `-t` option controls the configured thread count.

Example:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -t 10
```

This configures 10 concurrent threads.

### 7.1 Conceptual Worker Model

```text
              Input Values
                   |
                   v
             Request Queue
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Worker 1 Worker 2 Worker 3
          |        |        |
          v        v        v
       Request  Request  Request
          |        |        |
          +--------+--------+
                   |
                   v
              Target Server
```

This is a simplified conceptual model of concurrent processing, not a literal representation of every internal FFUF implementation detail.

### 7.2 Thread Count

Increasing the thread count can improve throughput when the target and network have sufficient capacity.

However, more threads do not always mean better performance.

Potential consequences include:

- Increased resource consumption.
- More simultaneous connections.
- Greater pressure on the target.
- Increased likelihood of rate limiting.
- Less predictable response timing.

For controlled testing, concurrency should be selected according to the target's capacity and the testing agreement.

### 7.3 Request Rate

FFUF also supports a request-rate limit through `-rate`.

Example:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -t 10 \
  -rate 5
```

The settings serve different purposes:

| Option | Purpose |
|---|---|
| `-t` | Controls concurrent threads |
| `-rate` | Limits requests per second |

Concurrency controls how many requests can be processed simultaneously, while rate limiting controls the request submission rate.

## 8. Stage 6 — HTTP Communication

After a request is generated and scheduled, FFUF sends it through its HTTP communication layer.

The target server receives the request and processes it.

For example:

```http
GET /admin HTTP/1.1
Host: lab.local
```

The server may return:

```http
HTTP/1.1 403 Forbidden
Content-Type: text/html
Content-Length: 150

Access denied
```

The response is then passed into the response-processing stage.

### 8.1 Network-Related Factors

Request execution can be affected by:

- DNS resolution.
- TCP connection establishment.
- TLS negotiation.
- Network latency.
- Server processing time.
- Connection timeouts.
- Proxy configuration.

These factors influence the time required to complete a fuzzing operation.

### 8.2 Timeout Configuration

The `-timeout` option controls the maximum time FFUF waits for a response.

Example:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -timeout 10
```

This configures a 10-second timeout.

A timeout that is too short may cause legitimate slow responses to fail.

A timeout that is unnecessarily long may cause the operation to spend more time waiting for unresponsive targets.

## 9. Stage 7 — Response Processing

When an HTTP response is received, FFUF processes its relevant information.

Example response:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 48

{
  "status": "success",
  "resource": "dashboard"
}
```

The response contains several properties that can be useful during analysis.

| Property | Purpose |
|---|---|
| Status Code | Identifies the HTTP response status |
| Content Length | Indicates response body size |
| Word Count | Measures the number of words |
| Line Count | Measures the number of lines |
| Response Time | Measures request duration |
| Headers | Provides response metadata |
| Body | Contains returned application content |

FFUF uses response information to evaluate the request result.

## 10. Stage 8 — Matching and Filtering

Response processing is followed by result evaluation.

FFUF provides matchers and filters to control which responses are considered relevant.

### 10.1 Matchers

Matchers select responses based on configured conditions.

Example:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -mc 200,403
```

This selects responses with status codes 200 or 403.

Other matcher options include:

| Option | Matching Criteria |
|---|---|
| `-mc` | HTTP status code |
| `-ms` | Response size |
| `-mw` | Word count |
| `-ml` | Line count |
| `-mr` | Regular expression |
| `-mt` | Response time |

### 10.2 Filters

Filters exclude responses that meet specified conditions.

Example:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -fc 404
```

This filters out responses with status code 404.

Common filter options include:

| Option | Filtering Criteria |
|---|---|
| `-fc` | HTTP status code |
| `-fs` | Response size |
| `-fw` | Word count |
| `-fl` | Line count |
| `-fr` | Regular expression |
| `-ft` | Response time |

### 10.3 Why This Stage Matters

A web application may return similar responses for many different paths.

For example:

| Path | Status | Size |
|---|---:|---:|
| `/admin` | 403 | 250 |
| `/login` | 200 | 1450 |
| `/random` | 200 | 1450 |
| `/dashboard` | 302 | 320 |

The response status alone may not provide enough information.

Additional response characteristics help distinguish meaningful results from repetitive responses.

## 11. Stage 9 — Result Collection and Output

After response evaluation, FFUF can display and save the results.

Example terminal output:

```text
/admin       [Status: 403, Size: 250]
/login       [Status: 200, Size: 1450]
/dashboard   [Status: 302, Size: 320]
```

Results can also be saved in different formats.

Example:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -of json \
  -o results.json
```

FFUF supports several output formats, including:

- JSON.
- EJSON.
- CSV.
- HTML.
- Markdown.
- All results in a supported output representation.

Output selection depends on the intended workflow.

For example, JSON is useful when results will be processed programmatically.

## 12. Stage 10 — Job Completion

The execution process continues until the available work has been processed or an execution condition stops it.

Possible completion conditions include:

- All input values have been processed.
- A configured time limit has been reached.
- An execution stop condition has been triggered.
- The user interrupts the operation.
- A fatal error prevents further execution.

FFUF provides time-related options such as:

| Option | Purpose |
|---|---|
| `-maxtime` | Maximum duration for the overall operation |
| `-maxtime-job` | Maximum duration for an individual job |

It also provides safety-related stop options:

| Option | Purpose |
|---|---|
| `-sf` | Stops when too many responses indicate 403 Forbidden |
| `-se` | Stops when spurious errors exceed the configured threshold |
| `-sa` | Enables all supported safety stop conditions |

These options can help prevent an operation from continuing under problematic conditions.

## 13. Putting the Entire Workflow Together

Let's examine a complete example.

Assume the following input file:

```text
admin
login
dashboard
api
```

Command:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -mc 200,301,302,403 \
  -t 10 \
  -rate 5 \
  -of json \
  -o results.json
```

The execution lifecycle can be summarized as follows:

| Stage | Operation |
|---|---|
| 1 | FFUF starts |
| 2 | Command-line arguments are parsed |
| 3 | Configuration is validated |
| 4 | Input provider is prepared |
| 5 | Candidate payloads become available |
| 6 | `FUZZ` is replaced |
| 7 | HTTP requests are generated |
| 8 | Requests are scheduled for execution |
| 9 | HTTP responses are received |
| 10 | Response properties are processed |
| 11 | Matchers and filters are evaluated |
| 12 | Results are displayed and saved |
| 13 | Remaining work is checked |
| 14 | The job is finalized |

The important point is that these stages work together to transform input values into analyzed HTTP responses.

## 14. Practical Exercise

Use an authorized local testing environment.

Create a file named `paths.txt`:

```text
admin
login
dashboard
api
uploads
```

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200,301,302,403 \
  -t 5 \
  -rate 3 \
  -of json \
  -o workflow-results.json
```

### Task 1 — Identify the Execution Stages

For each command option, identify the workflow stage it affects:

- `-w`
- `-u`
- `-mc`
- `-t`
- `-rate`
- `-of`
- `-o`

### Task 2 — Explain Concurrency

What is the difference between `-t` and `-rate`?

Explain why increasing the thread count does not necessarily increase the request rate proportionally.

### Task 3 — Response Evaluation

Suppose the following responses are received:

| Path | Status | Size |
|---|---:|---:|
| `/admin` | 403 | 250 |
| `/login` | 200 | 1450 |
| `/dashboard` | 302 | 320 |
| `/api` | 404 | 180 |
| `/uploads` | 200 | 800 |

Which responses satisfy the configured matcher?

### Task 4 — Job Completion

Describe three different conditions that could cause an FFUF job to stop before processing every input value.

### Task 5 — Troubleshooting

A fuzzing operation is running much slower than expected.

Identify at least four possible causes related to:

- Input preparation.
- Network communication.
- Target response time.
- Concurrency.
- Rate limiting.
- Timeout configuration.

## 15. Key Takeaways

- FFUF execution follows a coordinated lifecycle.
- Initialization prepares the components required for fuzzing.
- Configuration validation checks whether the operation can proceed.
- Input providers supply candidate values.
- Payload generation and keyword substitution prepare requests.
- Concurrent execution allows multiple requests to be active simultaneously.
- Thread count and request rate are separate controls.
- HTTP communication is affected by network and server conditions.
- Response processing extracts useful response characteristics.
- Matchers and filters determine which responses are selected or excluded.
- Results can be displayed and saved in structured formats.
- A job ends when its work is complete or an execution condition stops it.

## 16. Next Lesson

The next part of the academy moves from architecture into the fundamental concepts of web fuzzing.

In **Lesson 08 — Understanding Web Fuzzing**, we will examine what web fuzzing means, how it differs from ordinary browsing and scanning, and why it is useful during authorized web application security assessments.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official README](https://github.com/ffuf/ffuf/blob/master/README.md)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF Source Code](https://github.com/ffuf/ffuf/tree/master)
- [Go Documentation](https://go.dev/doc/)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>