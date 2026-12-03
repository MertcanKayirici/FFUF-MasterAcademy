# 03 - Why FFUF Was Created

> **FFUF Master Academy — Part 01: Introduction**

## 1. Introduction

Web application security testing often involves repetitive tasks.

A tester may need to examine hundreds or thousands of possible directories, filenames, parameters, HTTP headers, or other request values. Performing these operations manually is inefficient and makes consistent testing difficult.

Before automated fuzzing tools became common, testers often relied on scripts and specialized utilities to generate requests and inspect responses.

Tools such as Wfuzz already provided powerful web fuzzing capabilities. However, there was still room for alternative implementations, different design decisions, and new approaches to the same problem.

FFUF emerged as an open-source web fuzzing project created by **Joona Hoikkala, known as `joohoi`**.

Its development was influenced by existing web fuzzing tools, particularly Wfuzz, while introducing its own implementation and development direction.

Understanding why FFUF was created helps explain its design philosophy and the capabilities that make it useful today.

## 2. The Problem: Repetitive Web Testing

Consider a tester who needs to identify potentially accessible resources in an authorized web application.

The application has the following base URL:

```text
https://lab.local/
```

The tester wants to examine these possible paths:

```text
admin
login
dashboard
api
uploads
backup
```

Without automation, the tester would need to:

1. Construct an HTTP request.
2. Insert a candidate path.
3. Send the request.
4. Wait for the response.
5. Record the response.
6. Repeat the process for every candidate.

This becomes increasingly inefficient as the number of inputs grows.

For example:

| Number of Candidates | Manual Request Operations |
|---:|---|
| 10 | 10 |
| 100 | 100 |
| 1,000 | 1,000 |
| 10,000 | 10,000 |

The problem is not simply the number of requests.

The tester must also maintain consistency, compare responses, identify unusual behavior, and organize the results.

Automating these repetitive operations is one of the central motivations behind web fuzzing tools.

## 3. Existing Tools and the Need for Alternatives

FFUF did not emerge in a world without web fuzzing tools.

Several tools already supported automated web testing.

One important predecessor and source of inspiration was **Wfuzz**.

Wfuzz is a Python-based web application fuzzer that supports payload injection into HTTP requests.

It demonstrated how a flexible fuzzing tool could be used for tasks such as:

- Directory discovery.
- Parameter testing.
- HTTP header testing.
- Authentication-related testing.
- Request manipulation.

FFUF was openly inspired by Wfuzz.

However, creating a new tool does not necessarily mean that the existing tools are inadequate.

Different implementations can offer different architectural decisions, development opportunities, workflows, and integration possibilities.

FFUF introduced another implementation of the web fuzzing approach, written in Go.

### Wfuzz and FFUF at a Glance

| Characteristic | Wfuzz | FFUF |
|---|---|---|
| Implementation language | Python | Go |
| Main purpose | Web fuzzing | Web fuzzing |
| Input substitution | Yes | Yes |
| HTTP request testing | Yes | Yes |
| Open source | Yes | Yes |
| Development lineage | Earlier project | Inspired by Wfuzz |

The important historical point is that FFUF was not created by inventing web fuzzing itself. It built upon an established concept and developed it through a separate implementation.

## 4. Why Go Was an Important Design Choice

FFUF is written in Go.

Choosing a programming language influences how a tool is implemented, distributed, maintained, and executed.

Go provides several characteristics that are useful for network-oriented applications.

### 4.1 Compiled Executables

Go programs can be compiled into executable binaries.

This allows FFUF to be distributed without requiring users to install a Python runtime and manage Python packages specifically for running the tool.

For many users, this simplifies installation and execution.

### 4.2 Concurrency Support

Web fuzzing involves sending and receiving many HTTP requests.

Go provides built-in concurrency mechanisms, including goroutines and channels.

These mechanisms are useful when implementing systems that coordinate multiple network operations.

FFUF exposes concurrency settings to control request execution.

For example:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -t 20
```

The `-t` option controls the number of concurrent threads.

The example uses 20 threads. This is an illustrative configuration, not a universal recommendation.

### 4.3 Cross-Platform Distribution

Go supports compilation for multiple operating systems and processor architectures.

This makes it practical to distribute FFUF across environments such as:

- Linux.
- Windows.
- macOS.

### 4.4 Network Programming

Go includes standard libraries for HTTP communication, networking, concurrency, and data processing.

These capabilities provide a foundation for building an HTTP fuzzing application.

### Important Distinction

Using Go does not automatically make a program faster than every implementation written in another language.

Actual performance depends on implementation details, configuration, network conditions, server behavior, and workload.

The language choice provides design opportunities; it does not guarantee a particular benchmark result.

## 5. The Design Philosophy Behind FFUF

FFUF's central approach is to provide a flexible way to construct and execute HTTP requests using replaceable input keywords.

Rather than limiting the tool to a single discovery operation, it allows the tester to define where candidate values should be inserted.

Consider the following request template:

```text
GET https://lab.local/FUZZ
```

The `FUZZ` keyword represents a replaceable input position.

With a wordlist:

```text
admin
login
dashboard
```

FFUF can generate:

```text
GET https://lab.local/admin
GET https://lab.local/login
GET https://lab.local/dashboard
```

The same idea can be applied to other request components.

For example:

**HTTP header:**

```text
Host: FUZZ.lab.local
```

**Cookie:**

```text
session=FUZZ
```

**Request body:**

```text
username=FUZZ
```

**JSON body:**

```json
{
  "id": "FUZZ"
}
```

This flexible approach is one of the defining characteristics of FFUF.

## 6. From Simple Requests to Advanced Workflows

A useful fuzzing tool must do more than generate requests.

It must also help testers understand the responses.

Imagine an application that returns different responses for different paths.

| Candidate | HTTP Status | Response Size |
|---|---:|---:|
| `/admin` | 403 | 250 |
| `/login` | 200 | 1450 |
| `/dashboard` | 302 | 320 |
| `/random` | 200 | 1450 |

A simple list of requests would not provide enough information.

The tester needs to distinguish interesting responses from ordinary application behavior.

FFUF provides capabilities that support this process.

### 6.1 Response Matching

Matchers identify responses that satisfy specified conditions.

For example:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -mc 200,301,302
```

This selects responses with the specified HTTP status codes.

### 6.2 Response Filtering

Filters exclude responses that match specified conditions.

For example:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -fs 1450
```

This excludes responses with a size of 1450 bytes.

### 6.3 Automatic Calibration

Applications may return similar responses for nonexistent paths.

FFUF includes an autocalibration mechanism to help identify baseline response behavior and reduce repetitive results.

### 6.4 Structured Output

Results can be saved for later processing.

Example:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ \
  -of json \
  -o results.json
```

This makes it possible to integrate fuzzing results into scripts, reports, and other workflows.

These capabilities help turn request generation into a more complete testing process.

## 7. FFUF Was Not Created to Replace Every Security Tool

FFUF has a specific role within web application testing.

It focuses on automated input substitution, HTTP request execution, and response analysis.

It is not intended to replace every other security tool.

For example:

| Tool | Main Role |
|---|---|
| FFUF | Automated web fuzzing |
| Burp Suite | HTTP traffic inspection and application testing |
| OWASP ZAP | Web application security testing |
| Nmap | Network discovery and service enumeration |
| Gobuster | Directory, DNS, and virtual host discovery |

These tools can be used together during an authorized security assessment.

A tester might use Nmap to identify exposed services, FFUF to investigate web resources, and Burp Suite to inspect selected requests in greater detail.

Each tool addresses a different part of the testing process.

## 8. FFUF's Evolution Through Community Development

FFUF is an open-source project.

Its development is not limited to its original implementation.

The project repository provides a place for:

- Source code.
- Bug reports.
- Feature discussions.
- Contributions.
- Release information.
- Documentation.
- Community feedback.

As the project evolved, additional capabilities and documentation were introduced.

The official repository and wiki provide historical information about changes to the project.

For example, the project's documentation has expanded to cover features such as:

- Recursive fuzzing.
- Autocalibration.
- Multiple input modes.
- Encoders.
- Interactive console functionality.
- Configuration files.
- Scrapers and data extraction.
- Advanced request handling.

This development history demonstrates how a focused command-line utility can grow into a more comprehensive web fuzzing framework.

## 9. What We Should Learn from FFUF's Creation

There are several important lessons behind the development of FFUF.

### 9.1 Existing Solutions Can Inspire New Implementations

FFUF was inspired by an existing tool rather than introducing the entire concept of web fuzzing.

Software development often involves learning from established projects and exploring alternative implementations.

### 9.2 Architecture Matters

A tool's implementation language, internal structure, and request-processing approach influence how it can evolve.

### 9.3 Automation Reduces Repetitive Work

Automating repetitive requests allows testers to focus more attention on analyzing application behavior.

### 9.4 Flexibility Expands Use Cases

A reusable keyword-based request model allows the same tool to support different fuzzing scenarios.

### 9.5 Results Still Require Human Interpretation

Automated tools can identify unusual responses, but they cannot automatically determine the security significance of every result.

## 10. Practical Exercise

Use the following scenarios to evaluate your understanding.

### Task 1 — Identify the Original Problem

A tester needs to examine 2,000 possible URL paths.

Answer:

1. Why would manual testing be inefficient?
2. Which parts of the process could FFUF automate?
3. Which parts still require human analysis?

### Task 2 — Understand the Influence of Wfuzz

Answer:

1. Which existing tool influenced FFUF's development?
2. What programming language is Wfuzz written in?
3. What programming language is FFUF written in?
4. Does being inspired by an existing tool mean that both tools have identical implementations?

### Task 3 — Evaluate the Language Choice

Explain why the following Go characteristics can be useful for FFUF:

- Compiled executables.
- Concurrency support.
- Networking libraries.
- Cross-platform compilation.

### Task 4 — Analyze the Design Approach

Given the following request template:

```text
POST https://lab.local/api/search
Content-Type: application/json

{
  "query": "FUZZ"
}
```

A wordlist contains:

```text
books
games
music
```

Write the three JSON request bodies that would be generated after input substitution.

### Task 5 — Think Critically

Discuss the following statement:

> FFUF can automate thousands of requests, but it cannot automatically prove that every unusual response represents a vulnerability.

Explain why this statement is correct.

## 11. Key Takeaways

- FFUF was created by Joona Hoikkala (`joohoi`).
- Its development was influenced by Wfuzz.
- FFUF is implemented in Go.
- The project provides an alternative implementation of web fuzzing.
- Go offers useful capabilities for compiled distribution, concurrency, and networking.
- FFUF uses a flexible keyword-based request construction model.
- Its capabilities extend beyond directory discovery.
- Matching, filtering, autocalibration, and structured output support response analysis.
- FFUF is designed to complement other security tools rather than replace every tool.
- Automated discovery still requires human validation.

## 12. Next Lesson

In the next lesson, we will examine **History and Evolution of FFUF**.

We will follow the project's development over time, explore important milestones, and understand how its capabilities and documentation have evolved.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF Project History](https://github.com/ffuf/ffuf/wiki/History)
- [Wfuzz Official GitHub Repository](https://github.com/xmendez/wfuzz)
- [Behind The Tool: FFUF — Interview with Joona Hoikkala](https://www.youtube.com/watch?v=s8LVtdFZEQo)
- [A Comparison of FFUF and Wfuzz for Fuzz Testing Web Applications](https://www.doria.fi/handle/10024/181265)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>