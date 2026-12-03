# Part 06 — CTF and HTB

## Overview

Welcome to Part 06 of the FFUF Master Academy.

This section focuses on applying FFUF in Capture The Flag (CTF) environments and authorized Hack The Box (HTB) and TryHackMe challenges.

Previous parts introduced FFUF's core functionality, request fuzzing, advanced operations, and real-world web assessment workflows.

In this part, you will bring those techniques into practical challenge-oriented scenarios.

The focus is not simply on running larger wordlists. You will learn how to interpret application behavior, identify useful enumeration paths, investigate findings, reduce false positives, and organize evidence.

By the end of this section, you should be able to approach an unfamiliar web application with a structured and repeatable enumeration methodology.

---

## Learning Objectives

After completing this part, you should be able to:

- Perform structured web reconnaissance in CTF environments.
- Identify relevant directories and files.
- Discover hidden web content.
- Investigate virtual hosts.
- Enumerate API endpoints.
- Identify GET and POST parameter candidates.
- Apply FFUF techniques to TryHackMe workflows.
- Apply FFUF techniques to HTB web enumeration.
- Establish response baselines.
- Identify and reduce false positives.
- Verify interesting findings manually.
- Preserve JSON output and assessment evidence.
- Produce structured enumeration reports.

---

## Labs

| Lab | Title | Description |
|---|---|---|
| 36 | [Basic Web Enumeration](36_Basic_Web_Enumeration.md) | Learn the fundamentals of web enumeration in CTF environments. |
| 37 | [Directory and File Discovery](37_Directory_and_File_Discovery.md) | Discover directories, files, hidden resources, and relevant web content. |
| 38 | [Virtual Host Challenges](38_Virtual_Host_Challenges.md) | Practice Host header fuzzing and virtual host discovery. |
| 39 | [API Enumeration Challenges](39_API_Enumeration_Challenges.md) | Discover API endpoints, resources, methods, and parameter candidates. |
| 40 | [TryHackMe FFUF Workflows](40_TryHackMe_FFUF_Workflows.md) | Apply FFUF through structured TryHackMe room workflows. |
| 41 | [HTB Web Enumeration](41_HTB_Web_Enumeration.md) | Practice evidence-driven web enumeration in Hack The Box environments. |
| 42 | [Final CTF Lab](42_Final_CTF_Lab.md) | Combine the techniques from this section into a complete practical assessment. |

---

## Recommended Learning Order

Complete the labs in numerical order.

```text
36 — Basic Web Enumeration
          |
          v
37 — Directory and File Discovery
          |
          v
38 — Virtual Host Challenges
          |
          v
39 — API Enumeration Challenges
          |
          v
40 — TryHackMe FFUF Workflows
          |
          v
41 — HTB Web Enumeration
          |
          v
42 — Final CTF Lab
```

Each lab builds on concepts introduced in earlier sections.

Do not skip the response analysis and manual verification exercises. These are essential for distinguishing useful findings from misleading responses.

---

## Required Knowledge

Before starting this section, you should understand the following concepts:

- Basic HTTP requests and responses.
- HTTP methods and status codes.
- URL paths and query parameters.
- Request headers and cookies.
- Basic web application structure.
- FFUF installation and command-line usage.
- Wordlist-based fuzzing.
- Response matching and filtering.
- JSON output.

### Recommended Previous Sections

| Section | Relevant Knowledge |
|---|---|
| Part 01 — Basic Fuzzing | FFUF installation and basic requests |
| Part 02 — Web Enumeration | Directories, files, extensions, hosts, and parameters |
| Part 03 — Request Fuzzing | Headers, cookies, POST bodies, JSON, methods, and authentication |
| Part 04 — Advanced Fuzzing | Multiple wordlists, filtering, calibration, recursion, and custom inputs |
| Part 05 — Real World | Complete web assessment workflows |

If you have difficulty with a technique, revisit its corresponding lab before continuing.

---

## Tools and Resources

### Primary Tool

**FFUF**

FFUF is the primary fuzzing tool used throughout this section.

Official resources:

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)

### Supporting Tools

| Tool | Purpose |
|---|---|
| curl | Manual HTTP requests and response inspection |
| Browser | Application inspection and navigation |
| Browser Developer Tools | Network requests, source inspection, and application analysis |
| Python | JSON inspection and result processing |
| SecLists | Wordlists for web content discovery |

### Practice Platforms

- [Hack The Box](https://www.hackthebox.com/)
- [HTB Academy](https://academy.hackthebox.com/)
- [TryHackMe](https://tryhackme.com/)

Use only authorized machines and rooms. Follow each platform's scope and testing rules.

---

## Wordlists

The academy uses wordlists developed throughout previous labs.

Relevant examples include:

```text
wordlists/
├── directories.txt
├── files.txt
├── extensions.txt
├── hidden-files.txt
├── backup-files.txt
├── vhosts.txt
├── parameters.txt
├── api-endpoints.txt
├── api-endpoints-expanded.txt
├── http-methods.txt
└── query-values.txt
```

The exact wordlists used depend on the lab and the target.

### Wordlist Selection Principles

- Start with a wordlist appropriate to the application.
- Use application clues to guide selection.
- Prefer focused lists when possible.
- Expand the search only when evidence justifies it.
- Avoid running unnecessarily large scans.
- Record the wordlist used for every important result.

A larger wordlist does not automatically produce a better assessment.

---

## Local Practice Environment

The academy provides a local training server:

```text
http://127.0.0.1:8000
```

Known routes include:

```text
/
/admin
/dashboard
/login
/robots.txt
/api/status
/api/users
/api/products
/search
/api/search
```

Use this environment to practice:

- FFUF command construction.
- Directory discovery.
- File discovery.
- Parameter fuzzing.
- API endpoint requests.
- Response comparison.
- Filtering and calibration.
- JSON evidence collection.

### Environment Limitations

The local server is a controlled training environment, not a complete HTB or TryHackMe target.

It does not implement every behavior demonstrated in this section.

In particular, it does not provide:

- A complete production authentication system.
- Meaningful virtual host routing.
- Multiple independently configured web services.
- Arbitrary physical file discovery.
- General-purpose nested API routing.
- A complete CTF challenge workflow.

Some exercises therefore focus on request construction and response interpretation rather than reproducing a complete external challenge.

---

## Practical Workflow

Use the following methodology when approaching an authorized CTF web target:

### 1. Understand the Scope

Identify the assigned machine, target address, relevant services, and permitted testing scope.

### 2. Perform Initial Reconnaissance

Inspect the application manually and identify visible functionality.

### 3. Establish a Baseline

Compare known and unknown paths to understand the application's normal response behavior.

### 4. Form Hypotheses

Use application clues to determine which enumeration techniques are relevant.

### 5. Select Appropriate Wordlists

Choose wordlists based on the target's structure and observed behavior.

### 6. Run Controlled FFUF Scans

Perform focused enumeration and preserve the raw output.

### 7. Analyze Responses

Compare status codes, response sizes, content types, redirects, and response bodies.

### 8. Verify Findings

Reproduce interesting requests manually and distinguish confirmed findings from candidates and false positives.

### 9. Document Evidence

Record commands, observations, response characteristics, and limitations.

### 10. Produce a Report

Summarize the methodology and verified findings.

---

## Assessment Standards

A completed lab should demonstrate more than successful command execution.

You should be able to explain:

- Why you selected a particular technique.
- Why you selected a particular wordlist.
- What response behavior you expected.
- What the actual response showed.
- How you identified false positives.
- How you verified the result.
- What conclusions the available evidence supports.
- What remains unknown or inconclusive.

Never report a vulnerability merely because FFUF returned an interesting response.

A successful HTTP response is not proof of a meaningful resource, and a confirmed resource is not automatically a vulnerability.

---

## Completion Checklist

### Technical Skills

- [ ] Understand basic CTF web enumeration.
- [ ] Perform directory and file discovery.
- [ ] Investigate hidden content.
- [ ] Perform virtual host discovery.
- [ ] Discover API endpoint candidates.
- [ ] Investigate parameter candidates.
- [ ] Apply FFUF in TryHackMe workflows.
- [ ] Apply FFUF in HTB workflows.
- [ ] Use filtering and calibration appropriately.
- [ ] Interpret HTTP responses accurately.

### Practical Skills

- [ ] Establish response baselines.
- [ ] Form evidence-based hypotheses.
- [ ] Select appropriate wordlists.
- [ ] Control scan request volume.
- [ ] Verify candidates manually.
- [ ] Identify false positives.
- [ ] Preserve JSON output.
- [ ] Organize assessment evidence.
- [ ] Produce a final CTF enumeration report.

### Final Assessment

- [ ] Complete Lab 42 — Final CTF Lab.
- [ ] Submit or preserve the final assessment report.
- [ ] Review incorrect or inconclusive findings.
- [ ] Explain the methodology used during the assessment.

---

## Section Completion

<details>
<summary>Part 06 — Completion Criteria</summary>

You have completed this section when you can independently perform a structured web enumeration assessment in an authorized CTF environment.

You should be able to select relevant FFUF techniques, interpret the results, verify findings, and document the assessment without relying solely on automated output.

</details>

---

## Next Section

After completing Part 06, continue with:

**Part 07 — Operational Security**

The next section focuses on the operational aspects of fuzzing, including:

- FFUF logging and auditing.
- Web server monitoring and detection.
- Rate limiting and request impact.
- Responsible fuzzing practices.

The focus shifts from discovering web resources to understanding the operational impact and responsible execution of fuzzing activities.

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Part 06 — CTF and HTB<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>