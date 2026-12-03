# FFUF Master Academy — Hands-on Labs

## Overview

Welcome to the Hands-on Labs section of the FFUF Master Academy.

This section provides practical exercises designed to reinforce the concepts introduced throughout the academy.

The laboratories progress from basic FFUF installation and directory fuzzing to advanced request manipulation, real-world web enumeration, CTF workflows, operational security, and automation.

Each laboratory focuses on a specific skill or workflow and includes practical instructions, explanations, exercises, and knowledge checks.

The objective is to develop the ability to use FFUF effectively while maintaining a structured, controlled, and responsible testing methodology.

## Learning Path

The Hands-on Labs section contains eight progressive learning stages.

```text
Part 01 — Basic Fuzzing
        |
        v
Part 02 — Web Enumeration
        |
        v
Part 03 — Request Fuzzing
        |
        v
Part 04 — Advanced Fuzzing
        |
        v
Part 05 — Real-World Assessment
        |
        v
Part 06 — CTF and HTB
        |
        v
Part 07 — Operational Security
        |
        v
Part 08 — Automation
```

The recommended approach is to complete the parts in order.

Each stage builds on the knowledge and practical experience gained in previous stages.

## Laboratory Sections

### Part 01 — Basic Fuzzing

**Directory:** [`Part_01_Basic_Fuzzing/`](Part_01_Basic_Fuzzing/)

**Labs:** 01–05

Introduction to the FFUF laboratory environment and fundamental fuzzing operations.

| Lab | Title |
|---|---|
| 01 | Lab Environment |
| 02 | FFUF Installation |
| 03 | First Fuzzing Request |
| 04 | Basic Directory Fuzzing |
| 05 | File and Extension Discovery |

**Learning focus:**

- Prepare a local training environment.
- Install and verify FFUF.
- Understand the basic FFUF command structure.
- Perform directory fuzzing.
- Discover files and extensions.
- Understand the relationship between wordlists and fuzzing results.

**Start here:** [`Part_01_Basic_Fuzzing/README.md`](Part_01_Basic_Fuzzing/README.md)

### Part 02 — Web Enumeration

**Directory:** [`Part_02_Web_Enumeration/`](Part_02_Web_Enumeration/)

**Labs:** 06–11

Focuses on discovering web application resources and identifying potential entry points.

| Lab | Title |
|---|---|
| 06 | Directory Enumeration |
| 07 | File Enumeration |
| 08 | Extension Enumeration |
| 09 | Virtual Host Discovery |
| 10 | GET Parameter Discovery |
| 11 | POST Parameter Discovery |

**Learning focus:**

- Directory and file discovery.
- Extension-based enumeration.
- Virtual host discovery.
- GET parameter identification.
- POST parameter identification.
- Response comparison and interpretation.

**Start here:** [`Part_02_Web_Enumeration/README.md`](Part_02_Web_Enumeration/README.md)

### Part 03 — Request Fuzzing

**Directory:** [`Part_03_Request_Fuzzing/`](Part_03_Request_Fuzzing/)

**Labs:** 12–17

Introduces fuzzing techniques that modify different parts of HTTP requests.

| Lab | Title |
|---|---|
| 12 | Header Fuzzing |
| 13 | Cookie Fuzzing |
| 14 | POST Body Fuzzing |
| 15 | JSON Request Fuzzing |
| 16 | HTTP Method Fuzzing |
| 17 | Authentication Fuzzing |

**Learning focus:**

- HTTP header manipulation.
- Cookie and session-related testing.
- POST request body fuzzing.
- JSON request construction.
- HTTP method discovery.
- Authentication-related request analysis.

**Start here:** [`Part_03_Request_Fuzzing/README.md`](Part_03_Request_Fuzzing/README.md)

### Part 04 — Advanced Fuzzing

**Directory:** [`Part_04_Advanced_Fuzzing/`](Part_04_Advanced_Fuzzing/)

**Labs:** 18–27

Explores advanced FFUF capabilities and techniques for more complex fuzzing workflows.

| Lab | Title |
|---|---|
| 18 | Multiple Wordlist Fuzzing |
| 19 | Clusterbomb Operations |
| 20 | Pitchfork Operations |
| 21 | Sniper Operations |
| 22 | Advanced Matching and Filtering |
| 23 | Autocalibration |
| 24 | Recursive Fuzzing |
| 25 | Encoding and Payload Transformation |
| 26 | Custom Input Sources |
| 27 | Raw HTTP Request Fuzzing |

**Learning focus:**

- Multiple wordlist operations.
- Sniper, Pitchfork, and Clusterbomb modes.
- Matcher and filter logic.
- Autocalibration.
- Recursive fuzzing.
- Payload encoding.
- Custom input providers.
- Raw HTTP request fuzzing.

**Start here:** [`Part_04_Advanced_Fuzzing/README.md`](Part_04_Advanced_Fuzzing/README.md)

### Part 05 — Real-World Assessment

**Directory:** [`Part_05_Real_World/`](Part_05_Real_World/)

**Labs:** 28–35

Connects individual fuzzing techniques to structured web application assessment workflows.

| Lab | Title |
|---|---|
| 28 | Web Application Assessment |
| 29 | API Endpoint Discovery |
| 30 | Authentication and Session Assessment |
| 31 | Virtual Host Assessment |
| 32 | Hidden Content Discovery |
| 33 | Advanced Parameter Assessment |
| 34 | Multi-Stage Web Enumeration |
| 35 | Complete Web Assessment |

**Learning focus:**

- Structured web application enumeration.
- API endpoint discovery.
- Authentication and session assessment.
- Virtual host analysis.
- Hidden resource discovery.
- Advanced parameter testing.
- Multi-stage enumeration.
- Complete assessment workflows.

**Start here:** [`Part_05_Real_World/README.md`](Part_05_Real_World/README.md)

### Part 06 — CTF and HTB

**Directory:** [`Part_06_CTF_and_HTB/`](Part_06_CTF_and_HTB/)

**Labs:** 36–42

Applies FFUF knowledge to structured cybersecurity challenges and authorized training environments.

| Lab | Title |
|---|---|
| 36 | Basic Web Enumeration |
| 37 | Directory and File Discovery |
| 38 | Virtual Host Challenges |
| 39 | API Enumeration Challenges |
| 40 | TryHackMe FFUF Workflows |
| 41 | HTB Web Enumeration |
| 42 | Final CTF Lab |

**Learning focus:**

- Challenge environment preparation.
- Web enumeration methodology.
- Directory and file discovery.
- Virtual host investigation.
- API enumeration.
- TryHackMe workflows.
- Hack The Box workflows.
- End-to-end CTF practice.

**Start here:** [`Part_06_CTF_and_HTB/README.md`](Part_06_CTF_and_HTB/README.md)

Only use platforms, machines, and targets within their authorized training scope.

### Part 07 — Operational Security

**Directory:** [`Part_07_Operational_Security/`](Part_07_Operational_Security/)

**Labs:** 43–46

Focuses on the operational impact, monitoring, auditing, and responsible execution of fuzzing activities.

| Lab | Title |
|---|---|
| 43 | FFUF Logging and Auditing |
| 44 | Web Server Monitoring and Detection |
| 45 | Rate Limiting and Request Impact |
| 46 | Responsible Fuzzing |

**Learning focus:**

- FFUF output and execution logging.
- Evidence preservation.
- Web server monitoring.
- Detection and traffic analysis.
- Request-rate management.
- Server impact assessment.
- Responsible fuzzing practices.
- Operational auditability.

**Start here:** [`Part_07_Operational_Security/README.md`](Part_07_Operational_Security/README.md)

### Part 08 — Automation

**Directory:** [`Part_08_Automation/`](Part_08_Automation/)

**Labs:** 47–51

Introduces Bash and Python automation, multi-target workflows, structured result processing, and automated reporting.

| Lab | Title |
|---|---|
| 47 | Bash Automation |
| 48 | Python Automation |
| 49 | Bulk Fuzzing Workflows |
| 50 | JSON Output Processing |
| 51 | Automated Reporting |

**Learning focus:**

- Bash-based FFUF automation.
- Python subprocess execution.
- Input and target validation.
- Multi-target orchestration.
- JSON parsing and normalization.
- CSV export.
- Evidence integrity.
- Automated Markdown reporting.
- Reproducible workflows.

**Start here:** [`Part_08_Automation/README.md`](Part_08_Automation/README.md)

## Recommended Study Method

For the best learning experience, follow a consistent process throughout the laboratories.

### 1. Read Before Executing

Understand the objective, command structure, expected behavior, and safety considerations before running a command.

Do not execute commands without understanding their purpose.

### 2. Prepare the Environment

Check that:

- FFUF is installed.
- The required wordlists exist.
- The target is available.
- The correct working directory is selected.
- Output paths are valid.
- The target is within the authorized scope.

### 3. Execute the Practical Tasks

Follow the laboratory instructions.

Start with the provided configuration and modify parameters only when the exercise asks you to do so.

### 4. Analyze the Results

Do not focus only on the number of responses.

Examine:

- HTTP status codes.
- Response lengths.
- Word and line counts.
- Redirect behavior.
- Response differences.
- Unexpected server behavior.
- Possible false positives.

### 5. Complete the Exercises

Try to solve the practical exercises independently before reviewing explanations or suggested approaches.

### 6. Complete the Knowledge Check

Use the knowledge check to identify concepts that require additional study.

### 7. Preserve Your Evidence

When a laboratory requires output files, logs, or screenshots, store them in the designated workspace.

Do not modify original evidence when performing analysis.

## Training Environment

The academy uses a local training environment for practical exercises.

Default target:

```text
http://127.0.0.1:8000
```

The environment provides predefined routes and controlled application behavior.

Some exercises demonstrate request construction, response analysis, and automation architecture rather than complete production application functionality.

The local environment has known limitations:

- No complete authentication and session-management system.
- No comprehensive cookie/session validation.
- No general-purpose JSON request-body processing.
- No meaningful Host-header-based virtual-host routing.
- No comprehensive parameter validation.
- No complete production API implementation.
- No complete physical file-discovery simulation.

These limitations should be considered when interpreting laboratory results.

A response with HTTP `200` does not automatically establish that a resource is valid, sensitive, or vulnerable.

## Safety and Authorization

All practical activities must be performed within an explicitly authorized environment.

The preferred environment for the academy's exercises is the local training target.

Before executing FFUF:

- Confirm the target.
- Confirm the authorized scope.
- Use an appropriate wordlist.
- Set a controlled request rate.
- Configure reasonable concurrency.
- Avoid destructive requests.
- Monitor application behavior.
- Stop if unexpected operational impact occurs.

Do not use academy commands against public systems, third-party services, or production infrastructure without explicit authorization.

## Progress Tracking

Use the following checklist to track completion.

### Part Completion

- [ ] Part 01 — Basic Fuzzing
- [ ] Part 02 — Web Enumeration
- [ ] Part 03 — Request Fuzzing
- [ ] Part 04 — Advanced Fuzzing
- [ ] Part 05 — Real-World Assessment
- [ ] Part 06 — CTF and HTB
- [ ] Part 07 — Operational Security
- [ ] Part 08 — Automation

### Overall Skills

- [ ] I can install and configure FFUF.
- [ ] I understand the FFUF command structure.
- [ ] I can perform directory and file fuzzing.
- [ ] I can identify GET and POST parameters.
- [ ] I can construct and fuzz HTTP requests.
- [ ] I understand multiple wordlist modes.
- [ ] I can configure matchers and filters.
- [ ] I can perform recursive fuzzing.
- [ ] I can use encoders and custom input sources.
- [ ] I can conduct structured web enumeration.
- [ ] I can interpret results in CTF environments.
- [ ] I understand logging and operational monitoring.
- [ ] I can control request rates and execution impact.
- [ ] I can automate FFUF using Bash and Python.
- [ ] I can process FFUF JSON output.
- [ ] I can generate structured assessment reports.

## Completion

Completing all eight parts provides a structured foundation for using FFUF across basic, advanced, and practical web fuzzing workflows.

The objective is not merely to learn command-line options.

It is to develop the ability to:

- Plan an assessment.
- Select appropriate fuzzing techniques.
- Construct and execute requests.
- Interpret responses.
- Reduce false positives.
- Preserve evidence.
- Control operational impact.
- Automate repetitive tasks.
- Communicate results accurately.

**Understand the request. Control the execution. Analyze the response. Preserve the evidence.**

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Hands-on Labs<br>
  <em>From Basic Fuzzing to Reproducible Automation</em>
</p>