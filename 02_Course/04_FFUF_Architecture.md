# 04 - FFUF Architecture

> **FFUF Master Academy — Course 04**

---

## 1. Introduction

**FFUF (Fuzz Faster U Fool)** is a fast web fuzzer written in Go, designed to automate HTTP request generation and analyze server responses.

Its architecture is built around several components that work together to perform fuzzing operations.

These components handle different responsibilities, including input generation, HTTP request execution, response processing, filtering, and output management.

Understanding FFUF's architecture is important because it helps explain how the tool processes thousands of inputs, manages concurrent requests, and identifies potentially interesting responses.

**Official Repository:** https://github.com/ffuf/ffuf

**Official Documentation:** https://github.com/ffuf/ffuf/wiki

---

## 2. What Is FFUF Architecture?

FFUF uses a modular architecture in which different components are responsible for specific tasks.

Instead of implementing the entire fuzzing process inside one large component, FFUF separates its functionality into multiple packages.

Its main architectural components include:

- Configuration Management
- Input Provider
- Fuzzing Engine
- HTTP Runner
- Matcher and Filter System
- Output Provider
- Scraper
- Interactive Console

Each component has a specific responsibility and communicates with other components through defined interfaces.

### Main Components

| Component | Primary Responsibility |
|---|---|
| Configuration | Manages execution settings |
| Input Provider | Generates fuzzing inputs |
| Engine | Coordinates the fuzzing process |
| Runner | Constructs and sends HTTP requests |
| Matcher | Identifies responses matching specified conditions |
| Filter | Removes unwanted responses |
| Output | Displays and saves results |
| Scraper | Extracts additional information from responses |
| Interactive Console | Allows runtime interaction |

---

## 3. High-Level Architecture

The following diagram illustrates the general relationship between FFUF's main components.

```text
              Command Line Arguments
                       |
                       v
              Configuration System
                       |
                       v
                 Job Assembly
                       |
          +------------+------------+
          |            |            |
          v            v            v
     Input Provider  HTTP Runner  Output Provider
          |            |            ^
          |            |            |
          v            v            |
     Fuzzing Engine --> HTTP Request|
          |                         |
          v                         |
     Response Processing            |
          |                         |
          v                         |
     Matcher and Filter              |
          |                         |
          +-------------------------+
                       |
                       v
                  Final Results
```

This is a conceptual representation of the processing workflow. The actual implementation uses interfaces and additional components to coordinate execution.

---

## 4. FFUF Source Code Structure

FFUF's source code is organized into Go packages.

Each package represents a specific area of functionality.

### Important Source Code Directories

| Package | Responsibility |
|---|---|
| `pkg/ffuf` | Core types, configuration, interfaces, and shared functionality |
| `pkg/engine` | Fuzzing execution, job management, recursion, and runtime coordination |
| `pkg/assembly` | Connects components and constructs fuzzing jobs |
| `pkg/input` | Handles wordlists and input generation |
| `pkg/runner` | Constructs and executes HTTP requests |
| `pkg/filter` | Handles matchers and response filters |
| `pkg/output` | Manages terminal output and result files |
| `pkg/scraper` | Extracts additional information from responses |
| `pkg/interactive` | Implements the interactive console |
| `pkg/testtarget` | Provides a mock HTTP target for testing |

### 4.1 Core Package — `pkg/ffuf`

The `pkg/ffuf` package contains the core definitions used throughout the application.

Its responsibilities include:

- Configuration structures.
- Request and response types.
- Shared interfaces.
- Flag definitions.
- Common utilities.
- Input and output contracts.

It provides the common definitions that other packages use to communicate.

**Important:** The core package defines contracts and shared types. It does not execute the fuzzing process itself.

### 4.2 Engine Package — `pkg/engine`

The `pkg/engine` package is responsible for coordinating fuzzing execution.

Its responsibilities include:

- Managing fuzzing jobs.
- Coordinating input processing.
- Executing the fuzzing workflow.
- Managing recursion.
- Handling runtime rate limiting.
- Coordinating autocalibration.
- Managing execution history.

The engine is the central execution component of FFUF.

### 4.3 Assembly Package — `pkg/assembly`

The `pkg/assembly` package connects the components required for a fuzzing job.

Its primary responsibility is to construct the execution environment.

It attaches components such as:

- Input provider.
- HTTP runner.
- Output provider.
- Audit logger.
- Scraper.

The assembly layer allows the application to construct a job using the configured components.

### 4.4 Input Package — `pkg/input`

The input package is responsible for generating the values that FFUF uses during fuzzing.

Its functionality includes:

- Reading wordlists.
- Processing multiple input sources.
- Managing input positions.
- Generating values from commands.
- Supporting different input modes.
- Applying payload transformations.

The generated values are passed to the execution engine.

### 4.5 Runner Package — `pkg/runner`

The runner package handles HTTP request execution.

Its responsibilities include:

- Preparing HTTP requests.
- Replacing fuzzing keywords.
- Applying request configuration.
- Sending HTTP requests.
- Receiving server responses.

The runner communicates with the engine through the `RunnerProvider` interface.

### 4.6 Filter Package — `pkg/filter`

The filter package evaluates HTTP responses.

It contains the logic used by matchers and filters.

Its responsibilities include:

- Evaluating HTTP status codes.
- Matching response sizes.
- Evaluating response word counts.
- Evaluating response line counts.
- Matching response content.
- Filtering unwanted results.

This package helps reduce noise and identify interesting responses.

### 4.7 Output Package — `pkg/output`

The output package manages the information generated during fuzzing.

Its responsibilities include:

- Displaying results in the terminal.
- Showing progress information.
- Formatting matched responses.
- Saving results to files.
- Managing supported output formats.

### 4.8 Scraper Package — `pkg/scraper`

The scraper package extracts additional information from matched HTTP responses.

It supports extraction mechanisms such as:

- Regular expressions.
- CSS-style selectors.

This functionality allows FFUF to retrieve additional information beyond basic response metadata.

### 4.9 Interactive Package — `pkg/interactive`

The interactive package provides an interactive console during fuzzing.

It allows users to interact with running jobs and adjust supported execution settings.

This is useful when a fuzzing operation needs to be controlled without immediately terminating it.

---

## 5. Understanding FFUF Interfaces

FFUF uses interfaces to separate component responsibilities.

An interface defines the behavior that a component must provide without requiring the engine to depend directly on a specific implementation.

This design makes the application more modular.

### Important Interfaces

| Interface | Responsibility |
|---|---|
| `InputProvider` | Supplies fuzzing inputs |
| `RunnerProvider` | Prepares and executes HTTP requests |
| `FilterProvider` | Provides response filtering functionality |
| `MatcherManager` | Manages active matchers and filters |
| `OutputProvider` | Handles result presentation and output |
| `Scraper` | Extracts additional response information |
| `AuditLogger` | Records request, response, and configuration information |

### 5.1 InputProvider

The `InputProvider` interface defines how input values are supplied to the fuzzing engine.

It handles operations such as:

- Retrieving the next input.
- Checking input availability.
- Tracking the current position.
- Reporting the total number of inputs.

### 5.2 RunnerProvider

The `RunnerProvider` interface defines how requests are prepared and executed.

It allows the engine to work with a request execution component without depending on its internal implementation.

### 5.3 FilterProvider and MatcherManager

These components are responsible for response evaluation.

The matcher manager maintains the active matching and filtering rules.

This also allows runtime functionality such as autocalibration to introduce additional filtering behavior.

### 5.4 OutputProvider

The `OutputProvider` interface defines how results are presented and stored.

The engine does not need to know the details of terminal formatting or file generation.

It only needs to communicate results through the defined interface.

---

## 6. FFUF Execution Workflow

Understanding the execution workflow helps explain how the different architectural components work together.

A typical FFUF execution follows these stages:

### Stage 1 — Command-Line Processing

FFUF receives command-line arguments.

Examples include:

```bash
ffuf -w wordlist.txt -u https://example.com/FUZZ
```

The application parses the supplied options and prepares its configuration.

### Stage 2 — Configuration Creation

The parsed options are validated and converted into a runtime configuration.

The configuration contains the settings required for the fuzzing operation.

### Stage 3 — Job Assembly

The assembly layer constructs the fuzzing job.

It connects the required components:

- Input provider.
- Runner.
- Output provider.
- Scraper.
- Audit logger.

### Stage 4 — Input Generation

The input provider supplies values from the configured wordlist or another input source.

Example:

```text
admin
login
dashboard
backup
config
```

Each value is associated with the configured fuzzing keyword.

### Stage 5 — Request Preparation

The runner prepares an HTTP request using the generated input.

For example:

```text
https://example.com/FUZZ
```

When the current input is `admin`, the resulting request target becomes:

```text
https://example.com/admin
```

### Stage 6 — HTTP Request Execution

The runner sends the prepared HTTP request to the target server.

The server processes the request and returns an HTTP response.

### Stage 7 — Response Processing

The returned response is passed through the response evaluation system.

Matchers identify responses that satisfy the configured conditions.

Filters remove responses that should not be included in the results.

### Stage 8 — Result Handling

Responses that survive the evaluation process are passed to the output component.

The results can be displayed in the terminal and saved to supported output formats.

### Execution Workflow Diagram

```text
       Command-Line Arguments
                 |
                 v
        Parse and Validate
                 |
                 v
          Create Config
                 |
                 v
            Build Job
                 |
                 v
          Input Provider
                 |
                 v
          Generate Payload
                 |
                 v
          Prepare Request
                 |
                 v
          Execute HTTP Request
                 |
                 v
          Receive Response
                 |
                 v
        Matcher and Filter
                 |
          +------+------+
          |             |
          v             v
       Rejected       Matched
          |             |
          |             v
          |           Output
          |             |
          |             v
          |          Save Results
          |             |
          +-------------+
                 |
                 v
          Next Input / Finish
```

---

## 7. Input Processing Architecture

Input processing is one of the most important parts of FFUF.

The input provider supplies the payloads that are inserted into HTTP requests.

### 7.1 Wordlist Processing

A wordlist contains values that FFUF processes during fuzzing.

Example:

```text
admin
login
dashboard
backup
config
```

Command:

```bash
ffuf -w wordlist.txt -u https://example.com/FUZZ
```

FFUF reads the wordlist and provides its values to the execution engine.

### 7.2 Multiple Input Sources

FFUF supports multiple wordlists and input keywords.

Example:

```bash
ffuf -w users.txt:USER -w passwords.txt:PASS \
-u https://example.com/login \
-X POST \
-d "username=USER&password=PASS"
```

The input provider generates values according to the selected input mode.

### 7.3 Input Modes

FFUF supports three primary multi-wordlist modes.

| Mode | Description |
|---|---|
| `clusterbomb` | Tests combinations of values from the input sources |
| `pitchfork` | Processes input sources in parallel positions |
| `sniper` | Tests input positions individually against the other input sources |

These modes determine how multiple input sources are combined.

They are covered in detail in a later lesson.

---

## 8. HTTP Request Execution

The runner component is responsible for executing HTTP requests.

It receives the generated payload and prepares a request using the configured parameters.

### Request Construction

A request may contain:

| Component | Description |
|---|---|
| URL | Destination of the HTTP request |
| Method | HTTP operation |
| Headers | Additional request metadata |
| Cookies | Session-related information |
| Body | Request payload |
| Proxy | Optional intermediary server |
| Authentication | Configured authentication information |

### Example

```bash
ffuf -w paths.txt \
-u https://example.com/FUZZ \
-H "User-Agent: FFUF-Academy"
```

The runner prepares the request using the current input value and configured HTTP headers.

### Request Processing Concept

```text
Input Value
    |
    v
Keyword Replacement
    |
    v
Request Construction
    |
    v
HTTP Client
    |
    v
Target Server
    |
    v
HTTP Response
```

The runner handles request execution, while the engine coordinates the overall fuzzing process.

---

## 9. Response Analysis Architecture

After a request is executed, FFUF receives an HTTP response.

The response contains information that can be evaluated to determine whether it should be included in the results.

### Response Information

| Attribute | Description |
|---|---|
| Status Code | HTTP response status |
| Content Length | Size of the response body |
| Word Count | Number of words in the response |
| Line Count | Number of lines in the response |
| Response Time | Time taken to receive the response |
| Content | Response body |
| Headers | HTTP response headers |

### 9.1 Matchers

Matchers identify responses that satisfy specified conditions.

Examples include:

- HTTP status code matching.
- Response size matching.
- Word count matching.
- Line count matching.
- Regular expression matching.
- Response content matching.

### 9.2 Filters

Filters remove responses that match unwanted conditions.

For example, an application may return the same response for every nonexistent directory.

Filtering helps remove these repetitive responses.

### 9.3 Matcher and Filter Relationship

```text
          HTTP Response
                |
                v
             Matcher
                |
       +--------+--------+
       |                 |
       v                 v
    No Match           Match
                         |
                         v
                      Filters
                         |
                  +------+------+
                  |             |
                  v             v
               Filtered       Kept
                                |
                                v
                              Output
```

Matchers and filters are essential for reducing response noise and improving result analysis.

---

## 10. Concurrency and Performance

FFUF is designed to perform multiple HTTP requests efficiently.

It uses Go's concurrency capabilities to execute fuzzing operations concurrently.

### 10.1 Concurrent Requests

Instead of waiting for every request to finish before sending the next one, FFUF can execute multiple requests at the same time.

This can significantly reduce the total time required for large fuzzing operations.

### 10.2 Threads

The `-t` option controls the number of concurrent threads.

Example:

```bash
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-t 40
```

This configures FFUF to use 40 concurrent threads.

### 10.3 Rate Limiting

The `-rate` option controls the maximum number of requests per second.

Example:

```bash
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-rate 10
```

This configures a rate limit of 10 requests per second.

### 10.4 Threads vs. Rate

| Option | Purpose |
|---|---|
| `-t` | Controls concurrent request execution |
| `-rate` | Controls request frequency |

Increasing concurrency does not automatically mean that requests will be sent at an unrestricted rate.

Both settings affect the behavior and performance of a fuzzing operation.

---

## 11. Additional Architectural Components

FFUF contains additional components that extend its functionality.

### 11.1 Autocalibration

Autocalibration helps identify common responses that should be excluded from results.

It can introduce additional filtering rules during execution.

### 11.2 Recursive Fuzzing

Recursive fuzzing allows FFUF to continue fuzzing discovered directories.

When recursion is enabled, discovered paths can be added to subsequent fuzzing operations.

### 11.3 Scraper

The scraper extracts additional information from matched responses.

It supports regular expressions and CSS-style selectors.

### 11.4 Audit Logging

Audit logging records detailed information about requests, responses, and configuration.

It can be useful when reviewing or reproducing a fuzzing operation.

### 11.5 Interactive Console

The interactive console allows users to interact with running fuzzing jobs.

It provides runtime control over supported settings and job operations.

---

## 12. FFUF Architecture and Modular Design

FFUF's modular architecture provides several advantages.

| Advantage | Description |
|---|---|
| Separation of Responsibilities | Each package handles a specific task |
| Maintainability | Individual components can be maintained independently |
| Reusability | Shared interfaces allow components to interact consistently |
| Extensibility | Additional functionality can be integrated into the architecture |
| Testability | Components can be tested at different levels |
| Flexibility | Implementations can be changed without redesigning the entire application |

### Dependency Direction

The relationship between the core package and the engine is intentionally separated.

The engine depends on the core definitions, while the core package does not depend on the engine.

Conceptually:

```text
       pkg/engine
            |
            v
        pkg/ffuf
```

This keeps the core package independent from the execution implementation.

It also helps maintain clear architectural boundaries.

---

## 13. Practical Exercise

**Exercise: Explore the FFUF Architecture**

In this exercise, you will inspect the official FFUF source code and identify the responsibilities of its major packages.

### Task 1 — Open the Repository

Visit:

https://github.com/ffuf/ffuf

### Task 2 — Explore the Package Structure

Locate the following directories:

```text
pkg/
├── ffuf/
├── engine/
├── assembly/
├── input/
├── runner/
├── filter/
├── output/
├── scraper/
├── interactive/
└── testtarget/
```

### Task 3 — Identify the Main Components

For each package, write down its primary responsibility.

### Task 4 — Inspect the Entry Point

Locate:

```text
main.go
```

Identify how the application processes command-line arguments and starts the fuzzing workflow.

### Task 5 — Inspect the Interfaces

Locate:

```text
pkg/ffuf/interfaces.go
```

Identify the purpose of:

- `InputProvider`
- `RunnerProvider`
- `FilterProvider`
- `OutputProvider`
- `Scraper`
- `AuditLogger`

### Task 6 — Trace the Execution Workflow

Explain how an input value moves through the following components:

```text
Input Provider
      |
      v
Fuzzing Engine
      |
      v
HTTP Runner
      |
      v
Response Processing
      |
      v
Matcher and Filter
      |
      v
Output Provider
```

### Task 7 — Document Your Findings

Create a short architecture summary using the following structure:

| Component | Package | Responsibility |
|---|---|---|
| Configuration | | |
| Input Provider | | |
| Engine | | |
| Runner | | |
| Matcher / Filter | | |
| Output | | |
| Scraper | | |
| Interactive Console | | |

---

## 14. Key Takeaways

By completing this lesson, you should understand:

- FFUF uses a modular Go-based architecture.
- The `pkg/ffuf` package defines core types and interfaces.
- The `pkg/engine` package coordinates fuzzing execution.
- The `pkg/assembly` package connects components and builds jobs.
- The `pkg/input` package generates fuzzing inputs.
- The `pkg/runner` package prepares and executes HTTP requests.
- The `pkg/filter` package evaluates HTTP responses.
- The `pkg/output` package displays and stores results.
- The `pkg/scraper` package extracts additional response information.
- The `pkg/interactive` package provides runtime interaction.
- Interfaces allow components to communicate without depending on specific implementations.
- Concurrency and rate limiting influence fuzzing performance.

---

## 15. Next Lesson

In the next lesson, we will examine how FFUF commands are structured and how command-line arguments control the tool's behavior.

We will explore the relationship between the executable, options, targets, wordlists, and fuzzing parameters.

**Next:** `05_Command_Structure.md`

---

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF Contributing — Codebase Architecture](https://github.com/ffuf/ffuf/wiki/Contributing)
- [FFUF Main Entry Point — main.go](https://github.com/ffuf/ffuf/blob/master/main.go)
- [FFUF Core Interfaces](https://github.com/ffuf/ffuf/blob/master/pkg/ffuf/interfaces.go)
- [FFUF Input Package](https://github.com/ffuf/ffuf/tree/master/pkg/input)
- [Go Official Documentation](https://go.dev/doc/)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>