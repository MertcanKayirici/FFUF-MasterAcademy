# FFUF Cheat Sheet

> A comprehensive quick reference guide covering the most commonly used FFUF commands, fuzzing techniques, configuration options, and best practices.

---

## Overview

The **Cheat Sheet** is designed as a fast reference for cybersecurity students, web penetration testers, security researchers, and professionals working with web application security.

Instead of explaining every concept in depth, this section provides concise command references, practical examples, configuration options, and comparison tables that can be quickly consulted during learning, laboratory exercises, and authorized security assessments.

Whether you need to remember a command-line option, configure a fuzzing operation, understand matcher and filter behavior, or compare different fuzzing modes, this guide serves as a practical companion throughout your FFUF journey.

---

## What You'll Find

The cheat sheet includes quick references for:

- Basic Syntax
- FUZZ Keyword
- Wordlists and Input Sources
- Directory and File Fuzzing
- Extension Fuzzing
- HTTP Request Options
- HTTP Methods
- Header and Cookie Fuzzing
- Request Body and JSON Fuzzing
- Parameter Fuzzing
- Virtual Host Discovery
- Multiple Wordlists
- Clusterbomb, Pitchfork, and Sniper Modes
- Matchers and Response Analysis
- Filters and Noise Reduction
- Autocalibration
- Recursive Fuzzing
- Encoders and Payload Transformation
- Authentication and Session Handling
- Proxy and Replay Proxy
- Performance and Concurrency
- Interactive Console
- Scrapers and Response Extraction
- Output Formats and Reporting
- Configuration and Troubleshooting
- Common FFUF Workflows
- Best Practices

---

## Who Is This For?

This guide is suitable for:

- Cybersecurity Students
- Beginners Learning Web Fuzzing
- Web Penetration Testers
- Application Security Engineers
- Security Researchers
- Bug Bounty Hunters
- Red Team Operators
- Blue Team Engineers
- Security Analysts

---

## Learning Goals

After using this cheat sheet, you will be able to:

- Recall commonly used FFUF commands quickly.
- Understand the purpose of the FUZZ keyword.
- Select appropriate wordlists and input sources.
- Perform basic directory and file discovery.
- Configure HTTP requests for different fuzzing scenarios.
- Understand multiple wordlist operation modes.
- Select appropriate matchers and filters.
- Configure recursive fuzzing.
- Apply payload encoders.
- Control request concurrency and performance.
- Save and process fuzzing results.
- Troubleshoot common FFUF execution problems.

---

## How to Use

This document is intended as a reference rather than a complete tutorial.

For the best learning experience:

1. Study the detailed lessons in the **Course** section.
2. Use this cheat sheet while practicing FFUF commands.
3. Complete the hands-on exercises in the **Labs** section.
4. Review the technical documentation in the **Reference** section.
5. Test your knowledge with the quizzes.
6. Return to this guide whenever you need a quick reminder.

---

## Features

- Comprehensive command reference
- Practical command examples
- Easy-to-read option tables
- Fuzzing technique comparisons
- Matcher and filter references
- Multiple wordlist mode explanations
- Common workflow examples
- Best practice recommendations
- Troubleshooting guidance
- Professional documentation style
- Suitable for both study and authorized assessment use

---

## Prerequisites

Basic familiarity with the following topics is helpful:

- HTTP and HTTPS
- Web application fundamentals
- URLs and query parameters
- HTTP methods and headers
- Wordlists
- Command-line usage
- Basic networking concepts

No previous FFUF experience is required.

---

## Related Sections

Continue learning with:

- **02_Course** — Complete FFUF lessons, from fundamentals to advanced usage.
- **03_FFUF** — Technical deep dive into FFUF architecture, core concepts, advanced features, and practical development.
- **04_Reference** — Detailed technical references for commands, flags, and configuration options.
- **05_Labs** — Hands-on fuzzing exercises and practical scenarios.
- **06_Quizzes** — Knowledge assessment and final examination.
- **07_Pentest** — Professional web penetration testing workflows and assessment methodology.

---

## Important Notes

- FFUF commands and available options may differ between versions.
- Always consult `ffuf -h` and the official documentation when verifying command behavior.
- Matchers and filters should be configured according to the target application's response behavior.
- Fuzzing results must be manually validated before being treated as security findings.
- Only perform fuzzing against systems you own or have explicit authorization to assess.

---

## Official Documentation

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Releases](https://github.com/ffuf/ffuf/releases)

---

**FFUF Master Academy**

**01_Cheat_Sheet — Quick Reference Guide**