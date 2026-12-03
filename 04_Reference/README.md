# FFUF Reference Documentation

## 1. Overview

The `04_Reference/` directory contains technical reference documentation for FFUF (Fuzz Faster U Fool).

Unlike the course materials, which guide learners through concepts and practical exercises in a structured sequence, this directory is designed for quick lookup.

It provides detailed explanations of:

- FFUF commands and command-line options.
- FUZZ keywords and input sources.
- Wordlists and HTTP methods.
- Response matchers and filters.
- Fuzzing modes and encoders.
- Recursive fuzzing.
- Request construction and authentication.
- Proxy configuration.
- Output formats and configuration files.
- Performance controls and response scraping.

The reference documents are intended to be used alongside the course materials whenever a specific option, feature, or behavior needs further explanation.

---

## 2. Reference Documentation Index

The following documents are available in this directory.

| # | Document | Description |
|---|---|---|
| 01 | [FFUF Commands](01_FFUF_Commands.md) | General FFUF command usage, syntax, and common workflows. |
| 02 | [FFUF CLI Flags](02_FFUF_CLI_Flags.md) | Command-line options and their descriptions. |
| 03 | [FUZZ Keyword Reference](03_FUZZ_Keyword_Reference.md) | FUZZ keyword behavior and custom keyword usage. |
| 04 | [Wordlist Reference](04_Wordlist_Reference.md) | Wordlist concepts, organization, selection, and usage. |
| 05 | [HTTP Methods Reference](05_HTTP_Methods_Reference.md) | HTTP methods and their use in fuzzing operations. |
| 06 | [Matchers Reference](06_Matchers_Reference.md) | Response matching options and matching logic. |
| 07 | [Filters Reference](07_Filters_Reference.md) | Response filtering options and exclusion logic. |
| 08 | [Fuzzing Modes Reference](08_Fuzzing_Modes_Reference.md) | Sniper, pitchfork, and clusterbomb modes. |
| 09 | [Encoders Reference](09_Encoders_Reference.md) | Payload encoding and transformation options. |
| 10 | [Recursive Fuzzing Reference](10_Recursive_Fuzzing_Reference.md) | Recursive discovery, depth, and strategy configuration. |
| 11 | [Input Options Reference](11_Input_Options_Reference.md) | Wordlists, input commands, and alternative input sources. |
| 12 | [Request Options Reference](12_Request_Options_Reference.md) | HTTP request construction and request-related options. |
| 13 | [Authentication Reference](13_Authentication_Reference.md) | Authentication, cookies, tokens, and session handling. |
| 14 | [Proxy Reference](14_Proxy_Reference.md) | Proxy configuration and request routing. |
| 15 | [Output Formats Reference](15_Output_Formats_Reference.md) | Result exports, response storage, and logging. |
| 16 | [Configuration Reference](16_Configuration_Reference.md) | FFUF configuration files, locations, and precedence. |
| 17 | [Performance Options Reference](17_Performance_Options_Reference.md) | Threads, request rates, delays, timeouts, and runtime limits. |
| 18 | [Scraper Reference](18_Scraper_Reference.md) | Response scraping, extraction rules, and custom scraper groups. |

---

## 3. Documentation Categories

The reference documents can be grouped by their primary purpose.

### 3.1 Commands and Input

These documents explain how FFUF receives and processes fuzzing input.

| Document | Main Topics |
|---|---|
| `01_FFUF_Commands.md` | Command syntax and general usage. |
| `02_FFUF_CLI_Flags.md` | Command-line arguments. |
| `03_FUZZ_Keyword_Reference.md` | FUZZ and custom keywords. |
| `04_Wordlist_Reference.md` | Wordlist selection and organization. |
| `05_HTTP_Methods_Reference.md` | HTTP request methods. |
| `08_Fuzzing_Modes_Reference.md` | Input combination strategies. |
| `11_Input_Options_Reference.md` | Input sources and input configuration. |

### 3.2 Response Analysis

These documents explain how FFUF identifies, excludes, and extracts information from responses.

| Document | Main Topics |
|---|---|
| `06_Matchers_Reference.md` | Identifying interesting responses. |
| `07_Filters_Reference.md` | Excluding unwanted responses. |
| `18_Scraper_Reference.md` | Extracting information from response data. |

### 3.3 Request Configuration

These documents cover how requests are constructed and how access to the target application is managed.

| Document | Main Topics |
|---|---|
| `12_Request_Options_Reference.md` | Headers, methods, request bodies, and request behavior. |
| `13_Authentication_Reference.md` | Authentication and session-related settings. |
| `14_Proxy_Reference.md` | Proxy routing and interception workflows. |

### 3.4 Advanced Features

These documents explain additional FFUF capabilities.

| Document | Main Topics |
|---|---|
| `09_Encoders_Reference.md` | Payload encoding and transformation. |
| `10_Recursive_Fuzzing_Reference.md` | Recursive discovery behavior. |

### 3.5 Configuration, Performance, and Results

These documents explain how to control execution and preserve results.

| Document | Main Topics |
|---|---|
| `15_Output_Formats_Reference.md` | Result files, reports, and logs. |
| `16_Configuration_Reference.md` | Reusable configuration settings. |
| `17_Performance_Options_Reference.md` | Execution speed and resource control. |

---

## 4. How to Use This Directory

The reference documentation is not intended to be read as a mandatory linear course.

Instead, use it when you need detailed information about a specific FFUF feature.

### Example 1 — Understanding a Command-Line Option

If you encounter an unfamiliar option such as:

```bash
-mc
```

Consult:

`02_FFUF_CLI_Flags.md`

For a deeper explanation of response matching behavior, continue with:

`06_Matchers_Reference.md`

### Example 2 — Understanding Fuzzing Modes

If you need to understand how multiple wordlists are combined, consult:

`08_Fuzzing_Modes_Reference.md`

For the underlying input configuration, also consult:

`11_Input_Options_Reference.md`

### Example 3 — Investigating Unexpected Responses

If FFUF returns too many results, consult:

- `06_Matchers_Reference.md`
- `07_Filters_Reference.md`

These documents explain how matching and filtering affect the results.

### Example 4 — Configuring Authentication

If a target requires an authenticated session, consult:

- `12_Request_Options_Reference.md`
- `13_Authentication_Reference.md`

### Example 5 — Controlling Scan Performance

If a scan is too slow or generates too much traffic, consult:

`17_Performance_Options_Reference.md`

### Example 6 — Extracting Information from Responses

If you want FFUF to extract page titles, URLs, or other information from HTTP responses, consult:

`18_Scraper_Reference.md`

---

## 5. Recommended Learning Approach

For learners following the FFUF Master Academy course, the recommended approach is:

1. Follow the lessons in the course directory.
2. Use the reference documentation when a command or feature requires additional explanation.
3. Test relevant options in the authorized training environment.
4. Compare the observed behavior with the documented behavior.
5. Return to the course exercises and apply what you have learned.

The reference directory complements the course. It does not replace the practical exercises or the structured learning sequence.

---

## 6. Accuracy and Version Compatibility

FFUF is an actively maintained project. Its command-line options, configuration behavior, and supported features may change between releases.

When using this documentation:

- Check the installed FFUF version.
- Verify version-sensitive behavior against the official documentation.
- Consult the official CLI reference when an option behaves differently.
- Test unfamiliar configurations in a controlled environment.
- Do not assume that examples from older FFUF releases apply unchanged to newer versions.

The official FFUF repository and wiki are the primary sources for implementation details.

---

## 7. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Changelog](https://github.com/ffuf/ffuf/blob/master/CHANGELOG.md)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Reference Documentation<br>
  Learn • Practice • Understand
</p>