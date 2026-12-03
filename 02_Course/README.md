# FFUF Master Academy — Course

> **A Structured Learning Path for Web Fuzzing with FFUF**

Welcome to the FFUF Master Academy course.

This course provides a structured, hands-on learning path for understanding and using **FFUF (Fuzz Faster U Fool)**, a fast web fuzzer written in Go.

The academy starts with web application and HTTP fundamentals, introduces FFUF's architecture and command structure, and gradually progresses toward advanced fuzzing techniques, response analysis, and real-world workflows.

The goal is not simply to memorize commands. It is to understand how web fuzzing works, how to construct effective requests, how to interpret responses, and how to perform controlled security assessments.

---

## Course Objectives

By completing this course, you will learn how to:

- Understand web applications and HTTP communication.
- Install and configure FFUF.
- Understand FFUF's architecture and execution model.
- Construct fuzzing commands and use FUZZ keywords.
- Select and manage wordlists and payloads.
- Discover directories, files, extensions, and virtual hosts.
- Fuzz HTTP headers, cookies, parameters, and request bodies.
- Perform JSON and API fuzzing.
- Work with multiple wordlists and fuzzing modes.
- Analyze responses using matchers and filters.
- Reduce noise through autocalibration.
- Perform recursive fuzzing.
- Transform payloads using encoders.
- Generate custom inputs.
- Handle authentication and sessions.
- Inspect traffic through proxies.
- Control request rates and performance.
- Manage interactive jobs.
- Extract, process, and store results.
- Troubleshoot common problems.
- Apply operational security and responsible testing practices.
- Build structured real-world fuzzing workflows.

## Prerequisites

Before starting the course, familiarity with the following concepts is helpful:

| Area | Recommended Knowledge |
|---|---|
| Networking | IP addresses, ports, DNS, TCP |
| Web Technologies | Websites, web servers, URLs |
| HTTP | Methods, headers, status codes |
| Command Line | Basic terminal usage |
| Linux | Basic filesystem and command operations |
| Security | Basic web security concepts |

Previous penetration testing experience is not required.

The course introduces the necessary concepts progressively.

## Course Structure

The course contains **35 lessons**, organized in a progressive learning sequence.

### Module 01 — Foundations

Build the knowledge required to understand web fuzzing and FFUF.

| Lesson | Topic |
|---|---|
| 01 | [Introduction](01_Introduction.md) |
| 02 | [Web Application and HTTP Basics](02_Web_Application_and_HTTP_Basics.md) |
| 03 | [FFUF Installation](03_FFUF_Installation.md) |
| 04 | [FFUF Architecture](04_FFUF_Architecture.md) |
| 05 | [Command Structure](05_Command_Structure.md) |
| 06 | [Target URL and FUZZ Keyword](06_Target_URL_and_FUZZ_Keyword.md) |
| 07 | [Wordlists and Payload Basics](07_Wordlists_and_Payload_Basics.md) |

### Module 02 — Core Fuzzing Techniques

Learn how to discover web resources and construct different types of HTTP requests.

| Lesson | Topic |
|---|---|
| 08 | [Directory and File Fuzzing](08_Directory_and_File_Fuzzing.md) |
| 09 | [Extension Fuzzing](09_Extension_Fuzzing.md) |
| 10 | [HTTP Methods and Request Construction](10_HTTP_Methods_and_Request_Construction.md) |
| 11 | [Header Fuzzing](11_Header_Fuzzing.md) |
| 12 | [Cookie and Session Fuzzing](12_Cookie_and_Session_Fuzzing.md) |
| 13 | [Request Body and POST Fuzzing](13_Request_Body_and_POST_Fuzzing.md) |
| 14 | [JSON and API Fuzzing](14_JSON_and_API_Fuzzing.md) |
| 15 | [Virtual Host Discovery](15_Virtual_Host_Discovery.md) |

### Module 03 — Advanced Input Techniques

Explore parameter discovery, multiple inputs, and advanced fuzzing strategies.

| Lesson | Topic |
|---|---|
| 16 | [Parameter Name Fuzzing](16_Parameter_Name_Fuzzing.md) |
| 17 | [Parameter Value Fuzzing](17_Parameter_Value_Fuzzing.md) |
| 18 | [Multiple Wordlists and Keywords](18_Multiple_Wordlists_and_Keywords.md) |
| 19 | [Fuzzing Modes](19_Fuzzing_Modes.md) |
| 20 | [Matchers and Response Analysis](20_Matchers_and_Response_Analysis.md) |
| 21 | [Filters and Noise Reduction](21_Filters_and_Noise_Reduction.md) |
| 22 | [Autocalibration](22_Autocalibration.md) |
| 23 | [Recursive Fuzzing](23_Recursive_Fuzzing.md) |
| 24 | [Encoders and Payload Transformation](24_Encoders_and_Payload_Transformation.md) |
| 25 | [Custom Inputs and Input Commands](25_Custom_Inputs_and_Input_Commands.md) |

### Module 04 — Advanced Operations

Learn how to manage authentication, proxies, performance, and FFUF execution.

| Lesson | Topic |
|---|---|
| 26 | [Authentication and Access Handling](26_Authentication_and_Access_Handling.md) |
| 27 | [Proxy and Replay Proxy](27_Proxy_and_Replay_Proxy.md) |
| 28 | [Rate Limiting and Performance](28_Rate_Limiting_and_Performance.md) |
| 29 | [Interactive Console and Job Management](29_Interactive_Console_and_Job_Management.md) |
| 30 | [Scrapers and Response Extraction](30_Scrapers_and_Response_Extraction.md) |
| 31 | [Output Formats and Data Processing](31_Output_Formats_and_Data_Processing.md) |
| 32 | [Configuration and Environment](32_Configuration_and_Environment.md) |
| 33 | [Error Handling and Troubleshooting](33_Error_Handling_and_Troubleshooting.md) |

### Module 05 — Professional Practice

Apply the knowledge through operational security and practical assessment workflows.

| Lesson | Topic |
|---|---|
| 34 | [Best Practices and Operational Security](34_Best_Practices_and_Operational_Security.md) |
| 35 | [Real World Fuzzing Workflows](35_Real_World_Fuzzing_Workflows.md) |

---

## Learning Methodology

The academy follows a progressive learning approach.

Each lesson introduces a specific concept and builds upon the knowledge established in previous lessons.

Lessons may include:

- Concept explanations.
- Command-line examples.
- Option reference tables.
- Request and response examples.
- Workflow diagrams.
- Practical exercises.
- Analysis questions.
- Key takeaways.
- Additional references.

### Recommended Study Process

1. Read the lesson carefully.
2. Understand the purpose of each option.
3. Review the command examples.
4. Execute the examples in an authorized lab.
5. Modify commands and observe the differences.
6. Complete the practical exercises.
7. Review the key takeaways before continuing.

Do not rush through the lessons. Understanding the behavior of each option is more valuable than memorizing command syntax.

## Lab Environment

Practical exercises should be performed in controlled environments.

Recommended options include:

- Local web applications.
- Intentionally vulnerable training applications.
- Dedicated security labs.
- Applications you own.
- Staging environments with explicit authorization.

Never assume that a publicly accessible application is automatically an authorized testing target.

Follow the scope, restrictions, and request limits established for each lab or assessment.

## Tools and Resources

| Resource | Description |
|---|---|
| [FFUF](https://github.com/ffuf/ffuf) | Official FFUF repository |
| [FFUF Wiki](https://github.com/ffuf/ffuf/wiki) | Official documentation |
| [SecLists](https://github.com/danielmiessler/SecLists) | Collection of security testing wordlists |
| [OWASP](https://owasp.org/) | Web application security resources |
| [OWASP WSTG](https://owasp.org/www-project-web-security-testing-guide/) | Web Security Testing Guide |

## Responsible Use

FFUF is a security testing tool.

Its use must remain within authorized environments and clearly defined testing scopes.

Before performing an assessment:

- Obtain explicit authorization.
- Verify the target scope.
- Respect request-rate restrictions.
- Avoid destructive operations.
- Protect credentials and assessment data.
- Stop when unexpected service degradation occurs.
- Report findings responsibly.

The academy is intended for educational purposes and authorized security testing.

## Completion Goals

After completing all 35 lessons, you should be able to:

- Explain FFUF's architecture and execution model.
- Construct commands for different fuzzing objectives.
- Select appropriate wordlists and input methods.
- Fuzz URLs, headers, cookies, request bodies, and APIs.
- Use advanced input modes and payload transformations.
- Analyze HTTP responses effectively.
- Reduce false positives and unnecessary noise.
- Manage authentication, proxies, and execution settings.
- Troubleshoot common FFUF problems.
- Perform structured and controlled fuzzing workflows.
- Document assessment results clearly.

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>