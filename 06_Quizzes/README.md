# FFUF Master Academy — Quizzes

## Overview

This directory contains the assessment materials for the **FFUF Master Academy**.

The quizzes are designed to reinforce the concepts introduced throughout the academy and evaluate the ability to apply FFUF in practical web fuzzing scenarios.

The assessment structure progresses from foundational knowledge to advanced features, real-world assessment methodology, and automation.

The directory contains:

- Six topic-based quizzes.
- Six corresponding answer keys.
- One comprehensive final examination.
- A final examination answer key.
- A certificate template.

---

## Directory Structure

```text
06_Quizzes/
│
├── Part_01_Fundamentals/
│   ├── Answer_Key.md
│   └── Quiz_01.md
│
├── Part_02_Web_Enumeration/
│   ├── Answer_Key.md
│   └── Quiz_02.md
│
├── Part_03_Request_Fuzzing/
│   ├── Answer_Key.md
│   └── Quiz_03.md
│
├── Part_04_Advanced_Features/
│   ├── Answer_Key.md
│   └── Quiz_04.md
│
├── Part_05_Real_World/
│   ├── Answer_Key.md
│   └── Quiz_05.md
│
├── Part_06_Automation/
│   ├── Answer_Key.md
│   └── Quiz_06.md
│
├── Part_07_Final_Exam/
│   ├── 01_Fundamentals.md
│   ├── 02_Web_Enumeration.md
│   ├── 03_Request_Fuzzing.md
│   ├── 04_Advanced_Features.md
│   ├── 05_Real_World.md
│   ├── 06_Automation.md
│   ├── Answer_Key.md
│   ├── Certificate.md
│   ├── Final_Exam.md
│   └── README.md
│
└── README.md
```

---

## Assessment Roadmap

Complete the topic-based quizzes in the following order.

### Part 01 — Fundamentals

**Directory:** `Part_01_Fundamentals/`

Introduces the fundamental concepts required to operate FFUF.

Topics include:

- FFUF purpose and basic usage.
- Command-line structure.
- Wordlists.
- The `FUZZ` keyword.
- HTTP response codes.
- Matchers and filters.
- Baseline analysis.
- False-positive awareness.

**Files:**
- `Quiz_01.md`
- `Answer_Key.md`

### Part 02 — Web Enumeration

**Directory:** `Part_02_Web_Enumeration/`

Evaluates the ability to discover web resources and application endpoints.

Topics include:

- Directory enumeration.
- File enumeration.
- Extension discovery.
- Virtual host enumeration.
- Host header fuzzing.
- API endpoint discovery.
- Response comparison.
- False-positive investigation.

**Files:**
- `Quiz_02.md`
- `Answer_Key.md`

### Part 03 — Request Fuzzing

**Directory:** `Part_03_Request_Fuzzing/`

Focuses on fuzzing different components of HTTP requests.

Topics include:

- GET parameter fuzzing.
- POST body fuzzing.
- HTTP methods.
- Header fuzzing.
- Cookie handling.
- Content-Type.
- Multiple wordlists.
- Sniper, Pitchfork, and Clusterbomb.

**Files:**
- `Quiz_03.md`
- `Answer_Key.md`

### Part 04 — Advanced Features

**Directory:** `Part_04_Advanced_Features/`

Evaluates advanced FFUF functionality and configuration.

Topics include:

- Recursive fuzzing.
- Recursion depth.
- Multiple fuzzing positions.
- Encoding.
- Calibration.
- Matchers and filters.
- Concurrency.
- Request-rate control.
- Execution limits.

**Files:**
- `Quiz_04.md`
- `Answer_Key.md`

### Part 05 — Real-World Assessment

**Directory:** `Part_05_Real_World/`

Evaluates responsible testing methodology and practical assessment decisions.

Topics include:

- Authorization and scope.
- Baseline establishment.
- False-positive analysis.
- HTTP response interpretation.
- Rate limiting.
- Safe verification.
- Evidence collection.
- Finding validation.
- Reporting.

**Files:**
- `Quiz_05.md`
- `Answer_Key.md`

### Part 06 — Automation

**Directory:** `Part_06_Automation/`

Evaluates the ability to create repeatable and controlled FFUF workflows.

Topics include:

- Bash scripting.
- Positional arguments.
- Input validation.
- JSON output.
- Timestamped filenames.
- Exit-status handling.
- Controlled scan execution.
- JSON post-processing.
- Logging.
- Automation pipelines.

**Files:**
- `Quiz_06.md`
- `Answer_Key.md`

---

## Final Examination

**Directory:** `Part_07_Final_Exam/`

The final examination evaluates knowledge across all six academy subject areas.

It is organized into six topic-specific examination files:

| File | Subject |
|---|---|
| `01_Fundamentals.md` | Fundamentals |
| `02_Web_Enumeration.md` | Web Enumeration |
| `03_Request_Fuzzing.md` | Request Fuzzing |
| `04_Advanced_Features.md` | Advanced Features |
| `05_Real_World.md` | Real-World Assessment |
| `06_Automation.md` | Automation |

### Supporting Files

| File | Purpose |
|---|---|
| `Final_Exam.md` | Examination guide, rules, and completion record |
| `Answer_Key.md` | Correct answers, explanations, and practical evaluation guidance |
| `Certificate.md` | Certificate of completion template |
| `README.md` | Final examination directory documentation |

Complete the six examination sections before consulting the answer key.

Use the answer key to evaluate responses, understand mistakes, and review areas that require further study.

---

## How to Use the Quizzes

Follow this workflow for each topic-based quiz:

1. Review the relevant academy learning material.
2. Open the corresponding `Quiz_XX.md` file.
3. Answer the questions without consulting the answer key.
4. Complete practical scenarios with commands and explanations where requested.
5. Open the corresponding `Answer_Key.md`.
6. Compare your answers with the explanations.
7. Review incorrect answers.
8. Revisit the relevant learning material before moving forward.

Do not treat the answer key as a replacement for understanding the concepts.

The practical scenarios are especially important because they evaluate whether you can apply the knowledge rather than simply recognize correct terminology.

---

## Practical Assessment Guidelines

When answering practical questions:

- Provide complete commands when requested.
- Explain the purpose of important FFUF options.
- Identify the correct fuzzing position.
- Consider the expected HTTP request format.
- Establish a baseline when response comparison is required.
- Explain why a response may be a false positive.
- Consider concurrency and request-rate restrictions.
- Respect the defined testing scope.
- Verify interesting results before reporting them.
- Document relevant evidence and limitations.

A technically valid command is not automatically a complete answer. Your reasoning and interpretation are also part of the assessment.

---

## Scoring and Answer Evaluation

Each quiz has its own answer key and practical evaluation guidance.

Use the corresponding answer key for the relevant quiz rather than assuming that all assessment sections share an identical scoring distribution.

For practical questions, partial credit may be appropriate when the candidate demonstrates correct technical reasoning but makes a minor implementation mistake.

Evaluation should consider:

- Technical accuracy.
- Command correctness.
- Understanding of FFUF options.
- Quality of explanation.
- Response interpretation.
- Safe testing methodology.
- Scope awareness.
- Verification and evidence quality.

The final examination has its own scoring guidance in `Part_07_Final_Exam/Answer_Key.md`.

---

## Responsible Testing

All practical work must be performed against systems for which testing is explicitly authorized.

Candidates are expected to:

1. Confirm authorization before testing.
2. Respect target and activity restrictions.
3. Avoid unnecessary request volume.
4. Use appropriate execution limits.
5. Protect sensitive information.
6. Verify results before reporting findings.
7. Preserve relevant evidence securely.
8. Distinguish endpoint discovery from vulnerability confirmation.

FFUF is a web fuzzing tool. Its output must be interpreted carefully and does not independently establish the existence of a vulnerability.

---

## Learning Objective

The purpose of this assessment directory is to measure the progression from basic FFUF knowledge to practical and responsible application.

By completing these assessments, students should develop the ability to:

- Understand FFUF command construction.
- Perform structured web enumeration.
- Fuzz different HTTP request components.
- Apply advanced FFUF features.
- Analyze results and investigate false positives.
- Conduct controlled and authorized assessments.
- Automate repeatable fuzzing workflows.
- Document and communicate technical findings.

**Learn. Practice. Analyze. Verify.**

---

**FFUF Master Academy — Assessment Materials**

*End of Quizzes Documentation*