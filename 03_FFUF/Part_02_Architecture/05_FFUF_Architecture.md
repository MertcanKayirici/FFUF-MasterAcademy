# 05 - FFUF Architecture

> **FFUF Master Academy — Part 02: Architecture**

## 1. Introduction

Understanding how a tool works internally is essential for using it effectively.

Knowing command-line options allows you to operate FFUF. Understanding its architecture helps you understand what happens after you execute a command, how input values are processed, how HTTP requests are generated, and how responses become results.

FFUF is written in Go and uses a modular architecture to perform web fuzzing operations.

At a high level, its execution involves several major responsibilities:

- Configuration and initialization.
- Input source management.
- Payload generation.
- Request construction.
- HTTP communication.
- Response processing.
- Matching and filtering.
- Result presentation and output.

These responsibilities work together to transform a fuzzing configuration into a collection of HTTP requests and analyzed responses.

This lesson introduces the architectural components and their relationships.

## 2. High-Level Architecture

The following diagram represents a simplified conceptual view of FFUF's architecture.

```text
                  User
                   |
                   v
          Command-Line Interface
                   |
                   v
          Configuration Manager
                   |
                   v
             Input Provider
                   |
                   v
            Payload Generator
                   |
                   v
           Request Generator
                   |
                   v
             HTTP Client
                   |
                   v
            Target Application
                   |
                   v
           Response Processing
                   |
                   v
          Matcher / Filter Engine
                   |
                   v
             Result Handler
                   |
             +-----+------+
             |            |
             v            v
        Terminal      Output File
```

This diagram describes the logical stages of a fuzzing operation. It is not a literal representation of every internal Go package, function, or goroutine.

The actual implementation contains additional components and coordination mechanisms.

## 3. Command-Line Interface

The command-line interface is the primary interaction point between the user and FFUF.

Users configure fuzzing operations through command-line arguments.

Example:

```bash
ffuf \
  -w wordlist.txt \
  -u https://lab.local/FUZZ \
  -mc 200,301,302 \
  -t 20 \
  -of json \
  -o results.json
```

This command specifies:

| Option | Purpose |
|---|---|
| `-w` | Defines the wordlist |
| `-u` | Defines the target URL |
| `-mc` | Configures response matching |
| `-t` | Configures concurrent execution |
| `-of` | Selects the output format |
| `-o` | Defines the output file |

The CLI is responsible for accepting user configuration and passing it into the program's initialization and execution process.

It also provides help and version information.

```bash
ffuf -h
```

```bash
ffuf -V
```

## 4. Configuration Manager

After receiving the command-line arguments, FFUF must establish the configuration for the fuzzing operation.

Configuration determines how the application should behave.

Examples of configuration categories include:

| Category | Examples |
|---|---|
| Target | URL, HTTP method |
| Input | Wordlists, input providers |
| Request | Headers, cookies, body |
| Execution | Threads, rate, timeout |
| Matching | Status codes, response size |
| Filtering | Status codes, response size |
| Recursion | Recursion depth and strategy |
| Proxy | HTTP proxy, replay proxy |
| Output | Format, destination file |

FFUF also supports configuration files.

This allows users to define reusable settings instead of specifying every option repeatedly.

The configuration stage establishes the parameters used by subsequent components.

## 5. Input Provider

The input provider supplies candidate values for fuzzing.

Without input values, FFUF has nothing to substitute into the request.

The most familiar input source is a wordlist.

Example:

```text
admin
login
dashboard
api
uploads
```

A wordlist can be supplied through the `-w` option:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ
```

However, FFUF is not limited to ordinary wordlists.

It supports different input mechanisms.

### 5.1 Wordlist Input

A wordlist contains predefined candidate values.

```bash
ffuf \
  -w users.txt \
  -u https://lab.local/FUZZ
```

### 5.2 Multiple Wordlists

Multiple wordlists can be used together.

```bash
ffuf \
  -w users.txt:USER \
  -w passwords.txt:PASS \
  -u https://lab.local/ \
  -X POST \
  -d "username=USER&password=PASS"
```

The named keywords identify which input source supplies each value.

### 5.3 Standard Input

FFUF can also receive input through standard input.

Example:

```bash
printf "admin\nlogin\napi\n" | ffuf \
  -w - \
  -u https://lab.local/FUZZ
```

### 5.4 External Input Commands

FFUF supports dynamically generated input through external commands.

Example:

```bash
ffuf \
  --input-cmd "seq 1 100" \
  --input-num 100 \
  -u https://lab.local/item/FUZZ
```

This generates candidate values using the `seq` command.

The input provider makes the fuzzing process independent of a single input format.

## 6. Payload Generation and Keyword Substitution

Once input values are available, FFUF must determine where those values belong inside the request.

This is the responsibility of the payload-generation and substitution process.

Consider the following request:

```text
https://lab.local/FUZZ
```

And this wordlist:

```text
admin
login
dashboard
```

The substitution process produces:

```text
https://lab.local/admin
https://lab.local/login
https://lab.local/dashboard
```

The same principle works inside different HTTP request components.

### 6.1 URL Substitution

```text
https://lab.local/FUZZ
```

### 6.2 Header Substitution

```text
X-Custom-Header: FUZZ
```

### 6.3 Cookie Substitution

```text
session=FUZZ
```

### 6.4 Body Substitution

```text
username=FUZZ
```

### 6.5 JSON Substitution

```json
{
  "id": "FUZZ"
}
```

The keyword identifies the insertion position.

For multiple wordlists, custom keywords can identify different input sources.

This mechanism allows FFUF to construct many variations of a request using a reusable template.

## 7. Request Generator

After the input values have been selected and substituted, FFUF prepares the HTTP request.

A request contains several components:

```text
HTTP Request
│
├── Method
│   └── GET / POST / PUT / DELETE
│
├── URL
│   └── Scheme, host, path, query
│
├── Headers
│   ├── Host
│   ├── User-Agent
│   └── Content-Type
│
├── Cookies
│   └── Session information
│
└── Body
    └── Optional request data
```

For example:

```http
POST /api/search HTTP/1.1
Host: lab.local
Content-Type: application/json

{
  "query": "books"
}
```

The request generator must prepare the request according to the configured values.

Depending on the operation, it may need to handle:

- HTTP methods.
- URL paths.
- Query parameters.
- Headers.
- Cookies.
- Request bodies.
- Authentication.
- Encoded payloads.
- Request templates.

The final request is then passed to the HTTP communication layer.

## 8. HTTP Client and Request Execution

The HTTP client is responsible for communicating with the target application.

It sends prepared HTTP requests and receives responses.

FFUF supports concurrent request execution.

This means that multiple requests can be in progress at the same time.

A simplified representation:

```text
                  Request Queue
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Worker 1     Worker 2     Worker 3
          |            |            |
          v            v            v
       Request      Request      Request
          |            |            |
          +------------+------------+
                       |
                       v
                Target Server
```

This is a conceptual illustration of concurrent request processing, not an exact description of FFUF's internal worker implementation.

The `-t` option controls the number of concurrent threads.

Example:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -t 10
```

Concurrency improves throughput when network and target conditions allow it.

However, it must be configured carefully.

Excessive request volume can cause:

- Server overload.
- Rate limiting.
- Connection failures.
- Increased response times.
- Unreliable results.

## 9. Response Processing

After the target receives a request, it returns an HTTP response.

A response typically contains:

```text
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 42

{
  "message": "Resource found"
}
```

The response-processing stage handles the returned information.

Relevant response characteristics include:

| Property | Meaning |
|---|---|
| Status Code | HTTP response status |
| Content Length | Size of response content |
| Word Count | Number of words in the response body |
| Line Count | Number of lines in the response body |
| Response Time | Time taken to receive the response |
| Headers | Metadata returned by the server |
| Body | Response content |

These characteristics help FFUF determine whether a response should be displayed, filtered, or processed further.

## 10. Matcher and Filter Engine

A major part of fuzzing is deciding which responses are worth examining.

A server may return hundreds of responses that are nearly identical.

Matchers and filters help reduce unnecessary output.

### 10.1 Matcher

A matcher identifies responses that satisfy specified conditions.

Example:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -mc 200
```

This selects responses with status code 200.

Other matcher options include:

| Option | Purpose |
|---|---|
| `-mc` | Match status codes |
| `-ms` | Match response sizes |
| `-mw` | Match word counts |
| `-ml` | Match line counts |
| `-mr` | Match regular expressions |
| `-mt` | Match response time |

### 10.2 Filter

A filter excludes responses that satisfy specified conditions.

Example:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -fc 404
```

This filters out responses with status code 404.

Common filter options include:

| Option | Purpose |
|---|---|
| `-fc` | Filter status codes |
| `-fs` | Filter response sizes |
| `-fw` | Filter word counts |
| `-fl` | Filter line counts |
| `-fr` | Filter regular expressions |
| `-ft` | Filter response time |

Matching and filtering are important because an HTTP response alone does not determine whether a resource is meaningful.

## 11. Result Handler and Output

After response processing and matching/filtering, FFUF presents the results.

The default output is displayed in the terminal.

Example:

```text
===============================================================
/admin                  [Status: 403, Size: 250, Words: 10]
/login                  [Status: 200, Size: 1450, Words: 120]
/dashboard              [Status: 302, Size: 320, Words: 8]
===============================================================
```

The results can also be saved.

Example:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -of json \
  -o results.json
```

FFUF supports several output formats.

| Format | Typical Use |
|---|---|
| JSON | Programmatic processing |
| CSV | Spreadsheet analysis |
| HTML | Browser-based review |
| Markdown | Documentation |
| eJSON | Extended JSON output |

The result-handling stage makes fuzzing output useful beyond the terminal session.

## 12. How the Components Work Together

The previous sections examined the major architectural responsibilities separately.

Now consider how they interact during one fuzzing operation.

Example command:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -mc 200,301,302 \
  -t 10 \
  -of json \
  -o results.json
```

The operation can be understood through the following sequence:

```text
1. User executes command
          |
          v
2. CLI reads arguments
          |
          v
3. Configuration is prepared
          |
          v
4. Input provider loads wordlist
          |
          v
5. Payload values are selected
          |
          v
6. FUZZ keyword is replaced
          |
          v
7. HTTP requests are generated
          |
          v
8. HTTP client sends requests
          |
          v
9. Target returns responses
          |
          v
10. Responses are processed
          |
          v
11. Matcher evaluates responses
          |
          v
12. Results are presented
          |
          v
13. JSON output is saved
```

This sequence represents the conceptual lifecycle of a fuzzing job.

Some operations may overlap because FFUF supports concurrent execution.

## 13. Architecture and Extensibility

FFUF's architecture supports several advanced workflows.

Its capabilities can be extended through different input, request, response, and output mechanisms.

Examples include:

| Capability | Architectural Area |
|---|---|
| Custom input commands | Input management |
| Multiple wordlists | Input and payload generation |
| Encoders | Payload transformation |
| Raw HTTP requests | Request construction |
| Authentication | Request preparation |
| Proxies | HTTP communication |
| Recursive fuzzing | Execution coordination |
| Scrapers | Response processing |
| JSON and CSV output | Result handling |
| Interactive console | Runtime control |

Understanding these relationships makes advanced features easier to learn.

Instead of memorizing every option independently, you can associate each feature with the stage of execution it affects.

## 14. Practical Exercise

Use the following command:

```bash
ffuf \
  -w endpoints.txt \
  -u https://lab.local/FUZZ \
  -mc 200,403 \
  -t 15 \
  -of json \
  -o output.json
```

### Task 1 — Identify the Components

Identify which architectural component is responsible for:

1. Reading `endpoints.txt`.
2. Replacing `FUZZ`.
3. Sending HTTP requests.
4. Receiving server responses.
5. Selecting status codes 200 and 403.
6. Saving the results to `output.json`.

### Task 2 — Trace a Request

Assume the wordlist contains:

```text
admin
login
api
```

Write the three generated URLs.

Then describe the sequence from input loading to result output.

### Task 3 — Architecture Mapping

Match each feature to its architectural area.

| Feature | Architectural Area |
|---|---|
| `-w` | ? |
| `FUZZ` substitution | ? |
| `-H` | ? |
| `-t` | ? |
| `-mc` | ? |
| `-of json` | ? |

### Task 4 — Think Like a Developer

Suppose you wanted to add a new feature that extracts a specific value from every HTTP response.

Which architectural area would need to be extended?

Explain your reasoning.

## 15. Key Takeaways

- FFUF uses a series of cooperating components to perform fuzzing.
- The CLI receives user configuration.
- Configuration determines the behavior of a fuzzing operation.
- Input providers supply candidate values.
- Payload generation replaces keywords with selected inputs.
- The request generator prepares HTTP requests.
- The HTTP client handles communication with the target.
- Response processing examines returned HTTP data.
- Matchers and filters determine which responses are retained or excluded.
- The result handler presents and saves the output.
- Advanced features can be understood by identifying which architectural responsibility they affect.
- The architecture diagram in this lesson is conceptual; implementation details must be verified against the source code.

## 16. Next Lesson

In the next lesson, we will explore **How FFUF Works**.

We will move from the architectural overview to a more detailed explanation of the execution process, including input selection, keyword replacement, HTTP communication, and response analysis.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Source Code](https://github.com/ffuf/ffuf/tree/master)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF Command-Line Documentation](https://github.com/ffuf/ffuf/blob/master/README.md)
- [Go Documentation](https://go.dev/doc/)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>