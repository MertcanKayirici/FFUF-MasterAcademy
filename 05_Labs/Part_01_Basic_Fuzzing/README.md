# Part 01 — Basic Fuzzing

## Overview

Welcome to Part 01 of the FFUF Master Academy.

This section introduces the fundamentals of web fuzzing and establishes the practical knowledge required for more advanced enumeration techniques.

You will learn how FFUF processes wordlists, constructs HTTP requests, discovers directories, and identifies files and extensions.

All practical exercises in this section use the local training environment.

### Learning Objectives

By completing this section, you will be able to:

- Understand the basic principles of web fuzzing.
- Prepare and verify a local FFUF training environment.
- Install and configure FFUF.
- Execute your first fuzzing request.
- Perform basic directory discovery.
- Discover potential files and file extensions.
- Interpret HTTP responses.
- Recognize misleading results and false positives.
- Save and inspect fuzzing results.

---

## Lab Structure

| Lab | Title | Main Topics |
|---|---|---|
| 01 | Lab Environment | Training environment, workspace, server setup, wordlists |
| 02 | FFUF Installation | Installation methods, PATH configuration, verification |
| 03 | First Fuzzing Request | `-w`, `-u`, `FUZZ`, basic request execution |
| 04 | Basic Directory Fuzzing | Directory discovery, HTTP status codes, filtering |
| 05 | File and Extension Discovery | Filename discovery, extension fuzzing, `-e` |

---

## Learning Path

Complete the laboratories in the following order:

```text
Lab 01 — Lab Environment
        |
        v
Lab 02 — FFUF Installation
        |
        v
Lab 03 — First Fuzzing Request
        |
        v
Lab 04 — Basic Directory Fuzzing
        |
        v
Lab 05 — File and Extension Discovery
        |
        v
Part 01 Completed
```

Each laboratory builds on the concepts introduced in the previous one.

Do not skip the environment preparation stage. The local training server is used throughout the practical exercises.

---

## Laboratory Details

### Lab 01 — Lab Environment

**File:** `01_Lab_Environment.md`

Prepare the local training environment before executing any fuzzing commands.

Topics:

- Required tools and dependencies.
- Local training server.
- Workspace organization.
- Wordlist preparation.
- Available training routes.
- Environment verification.
- Lab limitations and safety rules.

**Expected outcome:** A working local environment accessible at `http://127.0.0.1:8000`.

### Lab 02 — FFUF Installation

**File:** `02_FFUF_Installation.md`

Install FFUF and verify that the executable is available from your terminal.

Topics:

- FFUF installation requirements.
- Go-based installation.
- Prebuilt binaries.
- Package manager installation options.
- PATH configuration.
- Version verification.
- Installation troubleshooting.

**Expected outcome:** FFUF is installed and executable from the command line.

### Lab 03 — First Fuzzing Request

**File:** `03_First_Fuzzing_Request.md`

Execute your first fuzzing request and understand how FFUF replaces input keywords.

Topics:

- Basic FFUF command structure.
- Wordlist input with `-w`.
- Target URL with `-u`.
- The `FUZZ` keyword.
- HTTP request generation.
- Response interpretation.
- Basic matching behavior.

**Expected outcome:** You can execute a basic fuzzing command and explain its components.

### Lab 04 — Basic Directory Fuzzing

**File:** `04_Basic_Directory_Fuzzing.md`

Discover potential directories by testing wordlist entries against a web application.

Topics:

- Directory discovery principles.
- Directory wordlists.
- HTTP status code interpretation.
- Manual response verification.
- Matching and filtering.
- API path discovery.
- False-positive identification.
- JSON result output.

**Expected outcome:** You can perform basic directory discovery and investigate interesting responses.

### Lab 05 — File and Extension Discovery

**File:** `05_File_and_Extension_Discovery.md`

Discover potential files and investigate their extensions.

Topics:

- File discovery principles.
- Filename wordlists.
- Common web file extensions.
- Extension fuzzing with `-e`.
- Extension-only fuzzing.
- Fuzzing inside known directories.
- Response comparison.
- False-positive identification.

**Expected outcome:** You can perform basic file and extension discovery using FFUF.

---

## Lab Workspace

The laboratories use the following recommended workspace:

```text
ffuf-lab/
├── server/
│   └── server.py
├── wordlists/
│   ├── directories.txt
│   ├── files.txt
│   ├── parameters.txt
│   ├── api-endpoints.txt
│   ├── output-lab.txt
│   ├── query-values.txt
│   ├── page-values.txt
│   └── categories.txt
├── results/
└── README.md
```

### Training Target

```text
http://127.0.0.1:8000
```

Known training routes include:

```text
/
├── /admin
├── /dashboard
├── /login
├── /robots.txt
├── /api/status
├── /api/users
├── /api/products
├── /search
└── /api/search
```

The local application provides a controlled environment for learning request construction and response analysis.

**Environment limitation:** The training server does not implement every behavior of a production web application. Authentication, virtual-host routing, arbitrary JSON processing, nested resource discovery, and comprehensive parameter validation are not fully simulated.

Do not interpret an unsupported scenario as proof that FFUF cannot perform that technique.

---

## Core Commands Reference

The following commands summarize the main techniques introduced in Part 01.

### Basic Fuzzing

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

### Directory Discovery

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

### File Discovery

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ
```

### Extension Fuzzing

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.txt
```

### API Endpoint Discovery

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ
```

### Filtering HTTP Status Codes

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fc 404
```

### Saving JSON Results

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results/scan.json \
  -of json
```

---

## Essential Concepts

Before moving to Part 02, make sure you understand these concepts.

| Concept | Description |
|---|---|
| Fuzzing | Testing an application using automated input variations. |
| Wordlist | A collection of potential input values. |
| `FUZZ` | The default input replacement keyword. |
| `-w` | Specifies the wordlist. |
| `-u` | Specifies the target URL. |
| `-e` | Adds file extension variants to wordlist inputs. |
| HTTP Status Code | Indicates how the server handled a request. |
| Matcher | Determines which responses should be considered matches. |
| Filter | Excludes responses based on selected conditions. |
| False Positive | A result that appears interesting but does not represent the expected resource. |

---

## Completion Requirements

Before considering Part 01 complete, verify the following:

- [ ] Local training server starts successfully.
- [ ] FFUF is installed and accessible.
- [ ] You understand the basic FFUF command structure.
- [ ] You can explain the purpose of `FUZZ`.
- [ ] You can perform basic directory discovery.
- [ ] You can perform basic file discovery.
- [ ] You understand extension fuzzing with `-e`.
- [ ] You can interpret common HTTP status codes.
- [ ] You can inspect responses using curl.
- [ ] You understand basic matching and filtering.
- [ ] You can identify potential false positives.
- [ ] You can save scan results in JSON format.

---

## Knowledge Review

Answer these questions before progressing to Part 02.

1. What are the minimum components of a basic FFUF fuzzing command?
2. What is the purpose of a wordlist?
3. How does FFUF use the `FUZZ` keyword?
4. What is the difference between directory and file discovery?
5. How does the `-e` option work?
6. Why should HTTP status codes not be interpreted in isolation?
7. What is the difference between matching and filtering?
8. How can you identify a potential false positive?
9. Why is manual verification important?
10. Why should you understand the limitations of your training environment?

---

## Next Section

<text>**Part 02 — Web Enumeration**</text>

After completing the fundamentals, you will move into more focused web enumeration techniques.

The next section covers:

- Directory enumeration.
- File enumeration.
- Extension enumeration.
- Virtual host discovery.
- GET parameter discovery.
- POST parameter discovery.

The goal is to move from basic fuzzing requests toward structured web application enumeration.

---

## Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF Input Methods](https://github.com/ffuf/ffuf/wiki/Input-methods)
- [FFUF CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Part 01 — Basic Fuzzing<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>