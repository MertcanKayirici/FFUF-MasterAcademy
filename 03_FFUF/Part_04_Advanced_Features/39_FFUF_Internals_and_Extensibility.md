# 39 - FFUF Internals and Extensibility

> **FFUF Master Academy — Part 04: Advanced Features**

## 1. Introduction

Understanding how to use FFUF is only one part of mastering the tool.

Understanding how FFUF works internally provides a deeper perspective on:

- How command-line options become runtime configuration.
- How input payloads are generated.
- How HTTP requests are constructed and executed.
- How responses are evaluated.
- How matchers and filters determine which results are retained.
- How results are displayed and exported.
- How developers can extend and contribute to FFUF.

FFUF is an open-source web fuzzer written in Go. Its architecture separates responsibilities into packages that communicate through shared types and interfaces.

This design makes the codebase easier to understand, test, and maintain.

This lesson introduces the internal architecture and provides a practical approach to exploring the source code.

All experiments involving fuzzing must use authorized local or controlled lab targets.

## 2. FFUF Source Code Overview

The official repository is:

[https://github.com/ffuf/ffuf](https://github.com/ffuf/ffuf)

The project is organized around a Go module and a collection of packages under `pkg/`.

A simplified repository structure looks like this:

```text
ffuf/
├── .github/
├── pkg/
│   ├── assembly/
│   ├── engine/
│   ├── ffuf/
│   ├── filter/
│   ├── input/
│   ├── interactive/
│   ├── output/
│   ├── runner/
│   ├── scraper/
│   └── testtarget/
├── test/
├── testdata/
├── main.go
├── help.go
├── go.mod
├── go.sum
├── README.md
├── CONTRIBUTING.md
└── LICENSE
```

This structure is a conceptual map of the current repository. Individual files and implementation details may change between releases.

### 2.1 Main Components

| Component | Responsibility |
|---|---|
| `main.go` | Application entry point and startup orchestration |
| `help.go` | Help and command-line documentation |
| `pkg/ffuf` | Core types, configuration, interfaces, and shared utilities |
| `pkg/assembly` | Construction and wiring of a scan job |
| `pkg/engine` | Execution engine and scan lifecycle |
| `pkg/input` | Wordlists and custom input providers |
| `pkg/runner` | HTTP request execution |
| `pkg/filter` | Matchers and filters |
| `pkg/output` | Terminal output and result storage |
| `pkg/scraper` | Extraction of additional response information |
| `pkg/interactive` | Interactive console functionality |
| `pkg/testtarget` | Mock HTTP target for testing |

These packages represent separate responsibilities rather than independent applications.

## 3. The Core Architecture

FFUF uses interfaces to separate the responsibilities of its components.

This means the execution engine can work with an input provider without needing to know the implementation details of every wordlist type.

The same principle applies to request execution, filtering, and output.

### 3.1 Architecture Diagram

```text
                 main.go
                    |
                    v
             Parse CLI Options
                    |
                    v
             Configuration
                    |
                    v
              BuildJob()
                    |
                    v
              Engine Job
                    |
          +---------+---------+
          |         |         |
          v         v         v
        Input     Runner    Output
       Provider  Provider  Provider
          |         |
          v         v
       Payload    HTTP
       Values    Request
                    |
                    v
                 Response
                    |
                    v
             Matcher / Filter
                    |
             +------+------+
             |             |
          Retained       Excluded
             |
             v
          Scraper
             |
             v
           Output
```

The diagram illustrates the major responsibilities. It is not a complete representation of every internal call or runtime interaction.

### 3.2 Why Interfaces Matter

An interface defines behavior that a component must provide.

For example, an input provider supplies values to the engine.

The engine does not need to know whether those values came from:

- A text wordlist.
- Multiple wordlists.
- A generated input source.
- A custom input command.

It only needs the expected input-provider behavior.

This separation improves modularity and makes individual components easier to test.

## 4. Startup and Configuration Processing

The first stage of FFUF execution begins in `main.go`.

At a high level, startup involves:

1. Reading configuration.
2. Registering command-line options.
3. Parsing user-provided arguments.
4. Validating configuration.
5. Building the runtime configuration.
6. Constructing the scan job.
7. Starting execution.

### 4.1 ConfigOptions and Config

FFUF distinguishes between parsed configuration options and the runtime configuration.

Conceptually:

```text
CLI Arguments
      |
      v
ConfigOptions
      |
      v
Validation
      |
      v
Config
      |
      v
BuildJob()
```

`ConfigOptions` represents the parsed configuration input.

`Config` represents the assembled configuration used by the runtime.

This separation allows the application to validate and transform user options before creating the components that execute the scan.

### 4.2 Configuration Responsibilities

Configuration can contain information about:

- Target URL.
- HTTP method.
- Headers.
- Cookies.
- Input sources.
- Execution settings.
- Matchers.
- Filters.
- Output options.
- Proxy configuration.
- Recursion behavior.

A configuration object allows the engine and supporting components to access the settings they need.

## 5. Job Assembly

The `pkg/assembly` package is responsible for wiring the components together.

The central assembly operation is `BuildJob()`.

Conceptually:

```go
job := assembly.BuildJob(config)
```

This is an illustrative architectural example, not a complete standalone implementation.

### 5.1 What Assembly Connects

The assembly layer constructs and attaches components such as:

- Input provider.
- Request runner.
- Output provider.
- Audit logger.
- Scraper.

This prevents the execution engine from having to construct every implementation itself.

### 5.2 Why Assembly Is Separate

Without a dedicated assembly layer, component construction could become scattered across the application.

A separate assembly package provides:

- Centralized dependency wiring.
- Consistent job construction.
- Easier integration testing.
- Better separation of responsibilities.

The same job-building process can be used by production execution and integration tests.

## 6. Input Processing

The `pkg/input` package is responsible for producing fuzzing payloads.

It implements the input-provider behavior expected by the engine.

### 6.1 Input Sources

FFUF supports different input mechanisms.

Examples include:

- Wordlists.
- Multiple wordlists.
- Custom input commands.
- Generated values.

The input layer converts these sources into values that can be consumed by the execution engine.

### 6.2 InputProvider Concept

The core interface is named `InputProvider`.

Its responsibilities include providing payloads and reporting information about input progress.

Conceptually:

```text
Input Source
     |
     v
Input Provider
     |
     v
Next Payload
     |
     v
Execution Engine
```

The engine does not need to implement wordlist parsing itself.

### 6.3 Exploring Input Providers

When exploring the source code, examine:

```text
pkg/input/
pkg/ffuf/interfaces.go
```

Questions to investigate:

1. How are wordlists loaded?
2. How are named keywords represented?
3. How are multiple input sources combined?
4. How does the provider report its current position?
5. How are generated inputs handled?

Do not assume every input method uses the same internal implementation.

## 7. Request Execution

The `pkg/runner` package handles HTTP request execution.

It implements the runner behavior expected by the engine.

### 7.1 RunnerProvider

The core interface is named `RunnerProvider`.

At a high level, it is responsible for preparing and executing requests and returning responses.

Conceptually:

```text
Payload
   |
   v
Request Preparation
   |
   v
HTTP Execution
   |
   v
Response
   |
   v
Execution Engine
```

### 7.2 Request Construction

A fuzzing payload may be inserted into different request locations:

- URL path.
- Query parameter.
- HTTP header.
- Cookie.
- Request body.

The request runner is responsible for executing the configured HTTP operation.

### 7.3 Request Execution Considerations

When investigating the runner package, examine how the implementation handles:

- HTTP methods.
- Request headers.
- Cookies.
- Request bodies.
- Redirect behavior.
- Proxy configuration.
- Timeouts.
- Response data.

These details help explain why different request configurations can produce different results.

## 8. Response Evaluation

After an HTTP response is received, FFUF evaluates it using matcher and filter logic.

The `pkg/filter` package contains the relevant functionality.

### 8.1 MatcherManager

The core architecture includes a `MatcherManager`.

It manages the active matching and filtering behavior.

A simplified flow:

```text
HTTP Response
      |
      v
Matcher Manager
      |
      v
Evaluate Conditions
      |
      +-------> Retain
      |
      +-------> Exclude
```

### 8.2 Matchers

Matchers determine whether a response satisfies the configured selection criteria.

Examples include:

- HTTP status code.
- Response size.
- Word count.
- Line count.
- Regular expression.
- Response timing.

### 8.3 Filters

Filters exclude responses according to configured conditions.

Matchers and filters are not interchangeable.

| Component | Main purpose |
|---|---|
| Matcher | Select responses |
| Filter | Exclude responses |

### 8.4 Autocalibration

Autocalibration can introduce additional filtering behavior during execution.

The architecture allows the active matcher and filter state to be updated while the scan is running.

This is important because the response evaluation configuration is not necessarily static throughout the entire job.

## 9. Output Processing

The `pkg/output` package manages how results are presented and stored.

It implements the output-provider behavior used by the engine.

### 9.1 OutputProvider

The output provider is responsible for receiving retained results.

Its responsibilities include:

- Terminal output.
- Progress information.
- Result formatting.
- Output files.
- Relevant execution information.

### 9.2 Output Flow

```text
Retained Response
       |
       v
 Output Provider
       |
       +-------> Terminal
       |
       +-------> JSON
       |
       +-------> CSV
       |
       +-------> HTML
       |
       +-------> Other Formats
```

The available output formats depend on the FFUF release.

### 9.3 Why Output Is Separate

Keeping output logic separate from request execution provides several benefits:

- The engine does not need to format terminal messages.
- Output formats can evolve independently.
- Results can be tested separately.
- New output behavior can be developed without rewriting the request runner.

## 10. Scraper Integration

The `pkg/scraper` package extracts additional information from responses.

Scrapers can use techniques such as:

- Regular expressions.
- CSS-style selectors.

### 10.1 Scraper Responsibilities

A scraper operates on matched responses and extracts additional fields.

Conceptually:

```text
HTTP Response
      |
      v
Matcher / Filter
      |
      v
Retained Result
      |
      v
   Scraper
      |
      v
Extracted Information
      |
      v
    Output
```

Scraping and matching have different responsibilities.

Matching determines whether a response should be retained.

Scraping extracts additional information from a retained response.

### 10.2 Custom Scrapers

FFUF supports custom scraper configuration through its scraper functionality.

Before creating a custom scraper, inspect the current configuration format and examples in the official repository.

Do not assume a scraper configuration schema based on an older release.

## 11. Interactive Console

The `pkg/interactive` package provides interactive functionality.

This allows users to interact with a running scan.

The console supports operations such as:

- Viewing current results.
- Managing queued jobs.
- Adjusting filters.
- Restarting or resuming execution.
- Saving current results.

### 11.1 Architectural Role

The interactive console is a separate component because interactive user input is different from the core HTTP request and response lifecycle.

Its role is to provide a control interface for the running job.

### 11.2 Why This Matters

Separating interactive functionality makes it easier to maintain the scan engine independently from terminal interaction.

It also provides a clearer boundary between execution logic and user-facing controls.

## 12. Testing Architecture

Testing is an important part of understanding and extending FFUF.

The repository includes tests and a dedicated mock target component.

### 12.1 Test Categories

The project's contributing documentation describes several testing layers:

| Test category | Purpose |
|---|---|
| Unit tests | Test individual components |
| Property tests | Test behavior across generated inputs |
| Characterization tests | Preserve known behavior |
| Integration tests | Test interactions between components |
| End-to-end tests | Test complete execution workflows |

The exact tests and their organization can change as the project evolves.

### 12.2 Test Target

The `pkg/testtarget` package provides a deterministic mock HTTP target.

This is useful because tests should not depend on unpredictable external services.

A local mock target makes it possible to test request and response behavior consistently.

### 12.3 Why Deterministic Testing Matters

A deterministic test environment helps developers:

- Reproduce failures.
- Verify expected behavior.
- Avoid external network dependencies.
- Test changes safely.
- Detect regressions.

## 13. Exploring the FFUF Source Code

The best way to understand FFUF internals is to read the source code in a deliberate order.

Avoid opening random files without understanding how they relate to one another.

### 13.1 Recommended Reading Order

Start with:

```text
1. README.md
2. CONTRIBUTING.md
3. main.go
4. pkg/ffuf/interfaces.go
5. pkg/ffuf/config.go
6. pkg/assembly/
7. pkg/engine/
8. pkg/input/
9. pkg/runner/
10. pkg/filter/
11. pkg/output/
12. pkg/scraper/
13. pkg/interactive/
14. test/
```

This order moves from the public project description toward the internal implementation.

### 13.2 Questions to Ask While Reading

For every package, investigate:

- What responsibility does it own?
- Which interfaces does it implement?
- Which packages does it depend on?
- What information does it receive?
- What information does it return?
- How is it tested?

This approach builds an architectural understanding rather than simply memorizing filenames.

## 14. Building FFUF from Source

FFUF is written in Go.

The official repository documents source installation and build instructions.

### 14.1 Requirements

The project requires Go 1.20 or newer according to its current repository documentation.

Check your installed Go version:

```bash
go version
```

### 14.2 Clone the Repository

```bash
git clone https://github.com/ffuf/ffuf.git
```

Enter the repository:

```bash
cd ffuf
```

### 14.3 Build the Application

```bash
go build
```

This compiles the application from the checked-out source.

### 14.4 Run the Local Build

The exact binary path depends on your operating system and build environment.

On a typical Linux environment:

```bash
./ffuf -h
```

On Windows, the generated executable will generally have an `.exe` extension.

### 14.5 Verify the Version

Compare the local build information with the official release information.

A build directly from a repository checkout may identify itself using Git commit information rather than an official release tag.

A locally compiled binary should not automatically be described as an official release binary.

## 15. Extensibility Concepts

Extensibility means the ability to add or modify functionality without unnecessarily changing unrelated components.

FFUF's interface-based architecture provides useful boundaries for this.

### 15.1 Potential Development Areas

Examples of areas a contributor might investigate include:

- Input-provider behavior.
- Request execution.
- Matcher and filter behavior.
- Output formatting.
- Scraper functionality.
- Interactive console behavior.
- Configuration options.

These are architectural areas to explore, not guarantees that every possible extension can be added without modifying other packages.

### 15.2 Adding a New Feature

A disciplined development process looks like this:

```text
Identify Requirement
        |
        v
Locate Responsible Package
        |
        v
Understand Existing Interfaces
        |
        v
Design the Change
        |
        v
Implement the Feature
        |
        v
Write Tests
        |
        v
Run Test Suite
        |
        v
Review Changes
        |
        v
Prepare Contribution
```

### 15.3 Avoid Unnecessary Coupling

When developing a feature:

- Keep responsibilities focused.
- Reuse existing interfaces where appropriate.
- Avoid duplicating existing functionality.
- Avoid introducing unnecessary package dependencies.
- Preserve existing behavior unless a change is intentional.
- Add tests for new behavior.

The goal is to maintain the architecture rather than make every component depend on every other component.

## 16. Contributing to FFUF

FFUF is an open-source project.

Contributions can include:

- Bug reports.
- Feature requests.
- Documentation improvements.
- Test improvements.
- Code changes.

### 16.1 Before Making Changes

Read:

- `CONTRIBUTING.md`
- Existing package documentation.
- Relevant source files.
- Existing tests.
- Current issue discussions.

### 16.2 Contribution Workflow

A typical contribution process:

```bash
git clone https://github.com/ffuf/ffuf.git
cd ffuf
git checkout -b feature/my-improvement
```

Make a focused change.

Run the relevant tests:

```bash
go test ./...
```

Review the changes:

```bash
git diff
```

Commit the work:

```bash
git add .
git commit -m "Add focused improvement"
```

Push the branch:

```bash
git push -u origin feature/my-improvement
```

Then follow the project's contribution instructions to open a pull request.

These commands illustrate a general Git workflow. Follow the repository's current contribution requirements before submitting changes.

## 17. Practical Lab — Source Code Exploration

This lab focuses on understanding FFUF's architecture rather than developing a new feature immediately.

### Lab Requirements

- Git.
- Go 1.20 or newer.
- A terminal.
- FFUF source repository.
- A code editor.

### Task 1 — Clone the Repository

```bash
git clone https://github.com/ffuf/ffuf.git
cd ffuf
```

### Task 2 — Explore the Structure

List the repository contents:

```bash
ls
```

Explore the package directory:

```bash
ls pkg
```

Identify the main architectural components.

### Task 3 — Inspect the Entry Point

Open:

```text
main.go
```

Identify:

- Where startup begins.
- Where flags are parsed.
- Where configuration is created.
- Where the scan job is assembled.
- Where execution starts.

Write a short explanation of the startup sequence.

### Task 4 — Inspect Core Interfaces

Open:

```text
pkg/ffuf/interfaces.go
```

Identify the interfaces used by the architecture.

Create a table:

| Interface | Responsibility | Implementing package |
|---|---|---|
| InputProvider | Payload generation | `pkg/input` |
| RunnerProvider | Request execution | `pkg/runner` |
| FilterProvider | Filtering behavior | `pkg/filter` |
| MatcherManager | Matcher and filter management | `pkg/filter` |
| OutputProvider | Result output | `pkg/output` |
| Scraper | Response extraction | `pkg/scraper` |
| AuditLogger | Audit logging | Inspect repository |

### Task 5 — Inspect Configuration

Open:

```text
pkg/ffuf/config.go
```

Investigate:

- How runtime configuration is represented.
- How configuration is created from parsed options.
- Which components consume configuration.

### Task 6 — Inspect Job Assembly

Explore:

```text
pkg/assembly/
```

Find the `BuildJob` implementation.

Document which components are attached to the job.

### Task 7 — Inspect the Engine

Explore:

```text
pkg/engine/
```

Investigate:

- How the job is started.
- How inputs are consumed.
- How requests are executed.
- How responses are evaluated.
- How recursion is handled.
- How execution state is maintained.

### Task 8 — Inspect the Runner

Explore:

```text
pkg/runner/
```

Identify the request execution responsibilities.

Document how the runner communicates with the engine.

### Task 9 — Inspect the Filter Package

Explore:

```text
pkg/filter/
```

Identify where matcher and filter behavior is implemented.

Explain how a response becomes a retained result.

### Task 10 — Inspect Output

Explore:

```text
pkg/output/
```

Identify how results are displayed and saved.

Compare terminal output with structured output formats.

### Task 11 — Run the Tests

Execute:

```bash
go test ./...
```

Record:

- Whether the tests pass.
- Which packages contain tests.
- Whether any failures occur.
- What additional test information is available.

### Task 12 — Draw the Architecture

Create your own architecture diagram showing:

1. Application entry point.
2. Configuration.
3. Job assembly.
4. Input provider.
5. Execution engine.
6. Request runner.
7. Matcher and filter.
8. Scraper.
9. Output provider.

Your diagram should show the direction of information flow.

### Task 13 — Write an Architecture Report

Create a short technical document containing:

- Repository overview.
- Package responsibilities.
- Core interfaces.
- Startup sequence.
- Job assembly.
- Request execution.
- Response evaluation.
- Output processing.
- Testing architecture.
- Potential extension areas.

## 18. Knowledge Check

Answer the following questions without looking at the source code first.

1. Which programming language is FFUF written in?
2. What is the responsibility of `pkg/ffuf`?
3. What does `pkg/assembly` do?
4. Which package contains the execution engine?
5. What is the responsibility of `InputProvider`?
6. What does `RunnerProvider` provide?
7. Which package handles matchers and filters?
8. What is the role of `OutputProvider`?
9. Why are interfaces important in FFUF's architecture?
10. What is the purpose of `pkg/testtarget`?
11. Why should new features include tests?
12. What is the difference between modifying an existing component and introducing a new extension point?

## 19. Key Takeaways

- FFUF is a Go-based web fuzzer with a modular package architecture.
- `main.go` coordinates application startup.
- `pkg/ffuf` contains core types, configuration, interfaces, and shared utilities.
- `pkg/assembly` constructs and connects scan components.
- `pkg/engine` drives scan execution.
- `pkg/input` provides fuzzing payloads.
- `pkg/runner` executes HTTP requests.
- `pkg/filter` evaluates matcher and filter conditions.
- `pkg/output` manages terminal output and saved results.
- `pkg/scraper` extracts additional information from responses.
- `pkg/interactive` provides interactive scan controls.
- Interfaces reduce coupling between components.
- The test architecture supports reliable development.
- Source code exploration should follow the project's responsibilities and dependency boundaries.
- Contributions should be focused, tested, and consistent with the existing architecture.

## 20. Part 04 Completion

You have completed **Part 04 — Advanced Features**.

The lessons in this part covered advanced FFUF capabilities, including:

- Multiple wordlist operations.
- Clusterbomb, Pitchfork, and Sniper modes.
- Matchers and filters.
- Autocalibration.
- Recursive fuzzing.
- Encoders and encoding chains.
- Custom input providers.
- Raw HTTP requests.
- Authentication and session management.
- Proxy integration.
- Interactive console.
- Scrapers and data extraction.
- Configuration and environment.
- Advanced workflows.
- Internal architecture and extensibility.

The next part moves from conceptual understanding to practical application.

## 21. Next Part

**Part 05 — Practical Labs**

The next lesson is:

**40 - Setting Up FFUF Lab**

You will prepare a controlled environment for practical FFUF exercises.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Contributing Guide](https://github.com/ffuf/ffuf/wiki/Contributing)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF Main Entry Point](https://github.com/ffuf/ffuf/blob/master/main.go)
- [FFUF Go Packages](https://pkg.go.dev/github.com/ffuf/ffuf/v2/pkg)
- [FFUF Releases](https://github.com/ffuf/ffuf/releases)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>