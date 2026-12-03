# 06 - How FFUF Works

> **FFUF Master Academy — Part 02: Architecture**

## 1. Introduction

In the previous lesson, we examined the high-level architecture of FFUF.

We identified its major responsibilities:

- Configuration.
- Input management.
- Payload generation.
- Request construction.
- HTTP communication.
- Response processing.
- Matching and filtering.
- Result output.

Now we will examine how these components work together during an actual fuzzing operation.

FFUF follows a simple fundamental principle:

**Take an HTTP request template, insert different input values, send the resulting requests, and analyze the responses.**

Understanding this process is essential because almost every FFUF feature builds upon it.

## 2. The Basic Execution Model

Consider the following command:

```bash
ffuf \
  -w wordlist.txt \
  -u https://lab.local/FUZZ
```

This command instructs FFUF to test different values at the position marked by `FUZZ`.

The general execution process looks like this:

```text
        User Command
             |
             v
      Configuration Setup
             |
             v
       Input Preparation
             |
             v
      Payload Selection
             |
             v
      Keyword Substitution
             |
             v
      HTTP Request Creation
             |
             v
       Request Execution
             |
             v
       Response Collection
             |
             v
      Response Evaluation
             |
             v
       Result Presentation
```

Each stage performs a specific responsibility.

Let's examine them individually.

## 3. Step 1 — Command Parsing and Configuration

When FFUF starts, it first needs to understand the supplied command-line arguments.

Example:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -mc 200,301,302 \
  -t 10 \
  -of json \
  -o results.json
```

FFUF receives several configuration values.

| Argument | Configuration |
|---|---|
| `-w paths.txt` | Input source |
| `-u` | Target URL |
| `-mc` | Response matching |
| `-t` | Concurrent execution |
| `-of` | Output format |
| `-o` | Output destination |

These settings determine how the fuzzing operation will run.

The program must also validate that the supplied configuration is usable.

For example:

- Is the target URL valid?
- Does the required input source exist?
- Is a fuzzing keyword available?
- Are the supplied options compatible?
- Can the output destination be used?

Once initialization is complete, FFUF can proceed with the fuzzing operation.

## 4. Step 2 — Input Preparation

FFUF needs candidate values to test.

These values are commonly supplied through a wordlist.

Example `paths.txt`:

```text
admin
login
dashboard
api
uploads
```

The `-w` option tells FFUF which wordlist to use.

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ
```

FFUF prepares the input values so they can be used during request generation.

### 4.1 Wordlist Processing

A wordlist is not necessarily a list of directory names.

It can contain any values relevant to the current fuzzing operation.

Examples:

| Wordlist Type | Example Values |
|---|---|
| Directory names | admin, dashboard, uploads |
| Filenames | backup, config, database |
| Extensions | php, txt, json |
| Usernames | admin, guest, operator |
| Parameters | id, page, category |
| Hostnames | dev, staging, api |
| Identifiers | 1001, 1002, 1003 |

The content of the wordlist depends on the testing objective.

### 4.2 Alternative Input Sources

FFUF also supports input mechanisms beyond ordinary wordlists.

Examples include:

```bash
ffuf -w -
```

This reads input from standard input.

External command input can be configured with:

```bash
ffuf \
  --input-cmd "seq 1 100" \
  --input-num 100 \
  -u https://lab.local/item/FUZZ
```

This generates candidate values dynamically.

The input source determines where candidate payloads originate.

## 5. Step 3 — Payload Selection

Once input has been prepared, FFUF selects values for the fuzzing operation.

A payload is an individual value used in a generated request.

Consider this wordlist:

```text
admin
login
dashboard
api
```

The payloads are:

```text
Payload 1: admin
Payload 2: login
Payload 3: dashboard
Payload 4: api
```

Each payload is used to construct a corresponding request.

Conceptually:

```text
Input Source
     |
     v
+----------+
| admin    |
| login    |
| dashboard|
| api      |
+----------+
     |
     v
Payload Selection
     |
     v
Request Construction
```

With multiple wordlists, payload selection becomes more complex.

FFUF supports different combination modes, including:

- Clusterbomb.
- Pitchfork.
- Sniper.

These modes determine how values from multiple input sources are combined.

They will be explored in detail in Part 04.

## 6. Step 4 — FUZZ Keyword Substitution

Keyword substitution is one of the most important parts of FFUF.

The `FUZZ` keyword identifies the position where an input value should be inserted.

Consider this URL:

```text
https://lab.local/FUZZ
```

The current payload is:

```text
admin
```

FFUF replaces the keyword:

```text
https://lab.local/admin
```

When the next payload is selected:

```text
login
```

The resulting URL becomes:

```text
https://lab.local/login
```

The same process continues for the remaining input values.

### 6.1 Substitution in Different Request Components

The keyword does not have to appear only in the URL.

It can be placed in different parts of an HTTP request.

**URL path:**

```text
https://lab.local/FUZZ
```

**Query parameter:**

```text
https://lab.local/search?query=FUZZ
```

**HTTP header:**

```text
X-Custom-Header: FUZZ
```

**Cookie:**

```text
session=FUZZ
```

**POST body:**

```text
username=FUZZ
```

**JSON body:**

```json
{
  "productId": "FUZZ"
}
```

FFUF replaces the configured keyword with the selected payload.

### 6.2 Custom Keywords

When using multiple wordlists, different keywords can identify different input sources.

Example:

```bash
ffuf \
  -w users.txt:USER \
  -w departments.txt:DEPT \
  -u https://lab.local/USER/DEPT
```

Here:

- `USER` represents values from `users.txt`.
- `DEPT` represents values from `departments.txt`.

Custom keywords make multiple-input fuzzing easier to organize.

## 7. Step 5 — HTTP Request Construction

After substitution, FFUF prepares the HTTP request.

Consider this command:

```bash
ffuf \
  -w users.txt \
  -u https://lab.local/profile?user=FUZZ
```

Suppose the selected payload is:

```text
admin
```

The resulting request targets:

```text
https://lab.local/profile?user=admin
```

The request is constructed using the configured HTTP method, URL, headers, cookies, and body.

An HTTP request may contain:

```http
GET /profile?user=admin HTTP/1.1
Host: lab.local
User-Agent: ffuf
```

For a POST request, the body can also contain substituted values.

Example:

```bash
ffuf \
  -w users.txt \
  -X POST \
  -d "username=FUZZ" \
  -u https://lab.local/login
```

The generated request may look like:

```http
POST /login HTTP/1.1
Host: lab.local
Content-Type: application/x-www-form-urlencoded

username=admin
```

The exact request details depend on the supplied configuration and FFUF's HTTP handling.

## 8. Step 6 — HTTP Request Execution

Once the request has been constructed, FFUF sends it to the target.

The target processes the request and generates an HTTP response.

This process is repeated for the selected input values.

### 8.1 Sequential Concept

A simplified sequential example:

```text
Payload: admin
      |
      v
Request: /admin
      |
      v
Response received
      |
      v
Payload: login
      |
      v
Request: /login
      |
      v
Response received
```

This illustrates the logical relationship between payloads and requests.

### 8.2 Concurrent Execution

FFUF supports concurrent execution.

Multiple requests can be in progress simultaneously.

For example:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -t 20
```

The `-t` option configures the number of concurrent threads.

Conceptually:

```text
             Payload Queue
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
             HTTP Target
```

Concurrent execution improves throughput when the target and network can handle the request volume.

However, it does not guarantee that requests finish in the same order as the input values.

Response order can differ from input order because network requests have different processing times.

### 8.3 Request Rate and Concurrency Are Different

Concurrency and request rate are related, but they are not the same thing.

| Setting | Meaning |
|---|---|
| `-t` | Controls concurrent threads |
| `-rate` | Limits the number of requests per second |

For example:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -t 10 \
  -rate 5
```

This configures 10 concurrent threads with a request-rate limit of 5 requests per second.

The two settings serve different purposes.

## 9. Step 7 — Receiving HTTP Responses

After processing a request, the server returns an HTTP response.

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 42

{
  "message": "Resource found"
}
```

FFUF receives response information that can be used during result analysis.

Important response properties include:

| Property | Description |
|---|---|
| Status Code | Indicates the HTTP response status |
| Response Size | Size of the response body |
| Word Count | Number of words in the response |
| Line Count | Number of lines in the response |
| Response Time | Time taken to receive the response |
| Headers | Metadata returned by the server |
| Body | Content returned by the application |

These properties help distinguish different application behaviors.

### Example Response Comparison

Suppose FFUF sends three requests:

| Request | Status | Size |
|---|---:|---:|
| `/admin` | 403 | 250 |
| `/login` | 200 | 1450 |
| `/random` | 200 | 1450 |

Although `/login` and `/random` return the same status code, their responses may represent different situations.

In this example, their equal sizes suggest that further investigation may be necessary.

A response's status code alone is not sufficient to determine whether a resource exists.

## 10. Step 8 — Response Analysis

After receiving responses, FFUF evaluates them according to the configured matching and filtering rules.

This is a critical stage because web applications often produce repetitive or misleading responses.

### 10.1 Status Code Matching

Example:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -mc 200
```

This selects responses with status code 200.

### 10.2 Response Size Matching

Example:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -ms 1450
```

This selects responses with a size of 1450 bytes.

### 10.3 Status Code Filtering

Example:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -fc 404
```

This excludes responses with status code 404.

### 10.4 Automatic Calibration

Some applications return similar responses for nonexistent resources.

Autocalibration helps identify baseline response behavior.

Example:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -ac
```

This enables FFUF's automatic calibration functionality.

The objective is to reduce noise and make potentially interesting responses easier to identify.

## 11. Step 9 — Result Presentation

After processing the responses, FFUF presents the results.

Example terminal output:

```text
/admin       [Status: 403, Size: 250]
/login       [Status: 200, Size: 1450]
/dashboard   [Status: 302, Size: 320]
```

The output helps the tester identify responses that deserve further investigation.

FFUF can also save the results in structured formats.

Example:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -of json \
  -o results.json
```

This creates a JSON output file.

Structured results can later be used for:

- Manual investigation.
- Reporting.
- Data processing.
- Automated workflows.
- Comparison between testing sessions.

## 12. Complete Execution Example

Let's combine the previous stages into one example.

Assume the following wordlist:

```text
admin
login
dashboard
```

The command:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -mc 200,301,302,403 \
  -t 10 \
  -of json \
  -o results.json
```

### Execution Breakdown

**Stage 1 — Configuration**

FFUF reads the target URL, input source, matcher, thread count, and output settings.

**Stage 2 — Input Preparation**

FFUF loads the candidate values.

**Stage 3 — Payload Selection**

The first input value is selected:

```text
admin
```

**Stage 4 — Keyword Substitution**

```text
https://lab.local/FUZZ
```

becomes:

```text
https://lab.local/admin
```

**Stage 5 — Request Execution**

FFUF sends the generated HTTP request.

**Stage 6 — Response Collection**

The server returns an HTTP response.

**Stage 7 — Response Analysis**

The response is evaluated against the configured matcher.

**Stage 8 — Result Output**

Matching results are displayed and written to `results.json`.

The process continues with the remaining input values.

## 13. Important Execution Considerations

Understanding the execution process also means understanding the factors that affect its behavior.

### 13.1 Network Latency

Slow network connections can increase the time required to complete a fuzzing operation.

### 13.2 Server Response Time

The target application may process some requests more slowly than others.

### 13.3 Rate Limiting

The server may restrict requests when it detects excessive traffic.

### 13.4 Dynamic Responses

Some applications generate different response content for every request.

This can make response comparison more difficult.

### 13.5 Authentication and Session State

Some endpoints require valid authentication or session information.

Without the correct context, FFUF may receive responses that do not reflect the behavior available to an authenticated user.

### 13.6 Input Quality

The usefulness of a fuzzing operation depends heavily on the selected input values.

An incomplete or irrelevant wordlist may fail to discover useful resources.

## 14. Practical Exercise

Use the following wordlist:

```text
admin
login
dashboard
api
```

And this command:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -mc 200,403 \
  -t 10 \
  -of json \
  -o output.json
```

### Task 1 — Trace the Execution

Describe what happens after the command is executed.

Your explanation should include:

1. Configuration parsing.
2. Input preparation.
3. Payload selection.
4. Keyword substitution.
5. Request generation.
6. HTTP communication.
7. Response analysis.
8. Result output.

### Task 2 — Generated Requests

Write the four URLs FFUF constructs from the supplied wordlist.

### Task 3 — Understand the Configuration

Explain the purpose of:

- `-w`
- `-u`
- `-mc`
- `-t`
- `-of`
- `-o`

### Task 4 — Analyze the Responses

Suppose the target returns:

| Path | Status | Size |
|---|---:|---:|
| `/admin` | 403 | 250 |
| `/login` | 200 | 1450 |
| `/dashboard` | 302 | 320 |
| `/api` | 404 | 180 |

Answer:

1. Which responses match the configured status codes?
2. Which response does not match?
3. Why might the 403 response still be worth investigating?
4. Why should response size also be considered?

### Task 5 — Think Like a Tester

What could happen if the thread count is increased significantly without considering the target's capacity?

Explain at least three possible consequences.

## 15. Key Takeaways

- FFUF begins by parsing command-line arguments and preparing its configuration.
- Input providers supply candidate values.
- Payload selection determines which values are used.
- Keyword substitution inserts values into request templates.
- Request construction prepares the final HTTP request.
- The HTTP client communicates with the target.
- FFUF supports concurrent execution.
- Response processing collects status codes, sizes, headers, body information, and timing data.
- Matchers and filters help evaluate responses.
- Results can be displayed in the terminal or saved in structured formats.
- Network conditions, server behavior, authentication, and input quality influence the results.

## 16. Next Lesson

In the next lesson, we will examine **FFUF Execution Workflow**.

We will focus on the complete lifecycle of a fuzzing job, including initialization, execution stages, concurrency, runtime behavior, and job completion.

This will connect the architectural concepts from this part into one practical execution model.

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