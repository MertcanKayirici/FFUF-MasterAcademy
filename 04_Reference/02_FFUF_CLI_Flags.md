# FFUF CLI Flags Reference

## Overview

This document provides a structured reference to FFUF command-line interface (CLI) flags.

Each flag is grouped by its functional category, with its purpose, accepted values, and practical usage examples.

The reference follows the organization of the official FFUF CLI documentation.

> **Version note:** CLI options may change between releases. Verify the available flags on your installed version with `ffuf -h`.

---

## 1. HTTP Options

HTTP options control how FFUF constructs and sends requests.

| Flag | Argument | Description |
|---|---|---|
| `-u` | URL | Target URL |
| `-X` | METHOD | HTTP method |
| `-H` | HEADER | Add an HTTP header; repeatable |
| `-b` | COOKIE | Cookie data in curl-compatible format |
| `-d` | DATA | Request body data |
| `-cc` | FILE | Client certificate for mutual TLS |
| `-ck` | FILE | Client private key for mutual TLS |
| `-http2` | — | Use HTTP/2 where supported |
| `-ignore-body` | — | Skip downloading response bodies |
| `-r` | — | Follow HTTP redirects |
| `-raw` | — | Send URI without automatic URL encoding |
| `-sni` | HOST | Set TLS Server Name Indication |
| `-x` | PROXY | HTTP or SOCKS5 proxy URL |
| `-replay-proxy` | PROXY | Forward matching requests through a separate proxy |
| `-timeout` | SECONDS | Per-request timeout (default: 10) |
| `-recursion` | — | Enable recursive directory fuzzing |
| `-recursion-depth` | NUMBER | Maximum recursion depth; 0 means unlimited |
| `-recursion-strategy` | STRATEGY | Recursion strategy: `default` or `greedy` |

### Examples

**Specify a target URL**

```bash
ffuf -u http://127.0.0.1:8000/FUZZ -w wordlist.txt
```

**Set an HTTP method**

```bash
ffuf -u http://127.0.0.1:8000/login -X POST -w wordlist.txt
```

**Add custom headers**

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -H "User-Agent: Academy-Scanner" \
  -H "Accept: application/json" \
  -w wordlist.txt
```

**Set a request body**

```bash
ffuf -u http://127.0.0.1:8000/login \
  -X POST \
  -d "username=FUZZ&password=test" \
  -w usernames.txt
```

**Use HTTP/2**

```bash
ffuf -u https://example.test/FUZZ \
  -http2 \
  -w wordlist.txt
```

**Follow redirects**

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -r \
  -w wordlist.txt
```

---

## 2. General Options

General flags control FFUF execution, output behavior, configuration, and runtime management.

| Flag | Argument | Description |
|---|---|---|
| `-V` | — | Display version information |
| `-ac` | — | Enable automatic calibration |
| `-acc` | STRING | Custom autocalibration string; implies `-ac` |
| `-ach` | — | Enable per-host autocalibration |
| `-ack` | KEYWORD | Set autocalibration keyword |
| `-acs` | STRATEGY | Configure autocalibration strategies; implies `-ac` |
| `-c` | — | Enable colored output |
| `-config` | FILE | Load a specified configuration file |
| `-maxtime` | SECONDS | Maximum execution time for the complete run |
| `-maxtime-job` | SECONDS | Maximum execution time for an individual job |
| `-noninteractive` | — | Disable interactive console |
| `-p` | DELAY | Delay between requests; supports a range |
| `-rate` | NUMBER | Maximum requests per second; 0 means unlimited |
| `-s` | — | Silent mode |
| `-sa` | — | Stop on all supported error conditions |
| `-se` | — | Stop on spurious errors |
| `-sf` | — | Stop when a large proportion of responses are HTTP 403 |
| `-scraperfile` | FILE | Specify a custom scraper configuration file |
| `-scrapers` | GROUPS | Select active scraper groups |
| `-search` | HASH | Map a FFUFHASH value back to its request |
| `-t` | NUMBER | Number of concurrent threads (default: 40) |
| `-v` | — | Enable verbose output |

### Examples

**Display version**

```bash
ffuf -V
```

**Enable autocalibration**

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -ac
```

**Configure threads**

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -t 10
```

**Set a request rate**

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -rate 5
```

**Set a delay range**

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -p 0.1-0.5
```

**Limit execution time**

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -maxtime 120
```

---

## 3. Matcher Options

Matchers determine which responses FFUF considers interesting.

| Flag | Argument | Description |
|---|---|---|
| `-mc` | CODES | Match HTTP status codes |
| `-ml` | NUMBER | Match response line count |
| `-mmode` | MODE | Matcher combination logic: `and` or `or` |
| `-mr` | REGEX | Match response content using a regular expression |
| `-ms` | SIZE | Match response size |
| `-mt` | TIME | Match response time |
| `-mw` | NUMBER | Match response word count |

### Examples

**Match status codes**

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -mc 200,301,302
```

**Match response size**

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -ms 1200
```

**Match response content**

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -mr "Welcome"
```

**Combine matchers**

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -mc 200 \
  -ms 1200 \
  -mmode and
```

---

## 4. Filter Options

Filters remove responses that are not useful for the current assessment.

| Flag | Argument | Description |
|---|---|---|
| `-fc` | CODES | Filter HTTP status codes |
| `-fl` | NUMBER | Filter response line count |
| `-fmode` | MODE | Filter combination logic: `and` or `or` |
| `-fr` | REGEX | Filter responses matching a regular expression |
| `-fs` | SIZE | Filter response size |
| `-ft` | TIME | Filter response time |
| `-fw` | NUMBER | Filter response word count |

### Examples

**Filter HTTP 404 responses**

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -fc 404
```

**Filter response sizes**

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -fs 1234
```

**Filter response words**

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -fw 25
```

**Combine filters**

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -fc 404 \
  -fs 1234 \
  -fmode or
```

---

## 5. Input Options

Input flags define where FFUF obtains payloads and how they are processed.

| Flag | Argument | Description |
|---|---|---|
| `-w` | FILE[:KEYWORD] | Specify a wordlist and optional keyword |
| `-D` | — | Enable DirSearch-compatible `%EXT%` processing |
| `-e` | EXTENSIONS | Comma-separated extension list |
| `-enc` | KEYWORD:ENCODERS | Apply encoders to a keyword |
| `-ic` | — | Ignore wordlist comments |
| `-input-cmd` | COMMAND | Generate input using an external command |
| `-input-num` | NUMBER | Number of inputs generated by the input command |
| `-input-shell` | SHELL | Shell used to execute the input command |
| `-mode` | MODE | Multiple wordlist operation mode |
| `-request` | FILE | Load a raw HTTP request from a file |
| `-request-proto` | PROTOCOL | Set protocol for a raw HTTP request |

### Examples

**Specify a wordlist**

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w directories.txt
```

**Use a custom keyword**

```bash
ffuf -u http://127.0.0.1:8000/WORD \
  -w directories.txt:WORD
```

**Specify extensions**

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w files.txt \
  -e .php,.html,.txt
```

**Ignore comments**

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w directories.txt \
  -ic
```

**Select a fuzzing mode**

```bash
ffuf -u http://127.0.0.1:8000/FUZZ1/FUZZ2 \
  -w first.txt:FUZZ1 \
  -w second.txt:FUZZ2 \
  -mode clusterbomb
```

---

## 6. Output Options

Output flags control how FFUF stores and presents scan results.

| Flag | Argument | Description |
|---|---|---|
| `-o` | FILE | Write results to a file |
| `-of` | FORMAT | Select output format |
| `-od` | DIRECTORY | Store matched responses in a directory |
| `-or` | — | Skip output file creation when no results are found |
| `-json` | — | Print newline-delimited JSON to standard output |
| `-audit-log` | FILE | Log requests, responses, and configuration details |
| `-debug-log` | FILE | Write internal debug logs to a file |

### Supported Output Formats

Common output formats include:

- `json`
- `ejson`
- `html`
- `md`
- `csv`
- `ecsv`

The `e` prefix indicates extended output formats where supported.

### Examples

**Save JSON output**

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -of json \
  -o results.json
```

**Save CSV output**

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -of csv \
  -o results.csv
```

**Save HTML output**

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -of html \
  -o results.html
```

**Enable JSON Lines output**

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -json
```

**Enable audit logging**

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -audit-log audit.log
```

---

## 7. Flag Combination Examples

The following examples demonstrate how multiple CLI options can be combined.

### Controlled Directory Fuzzing

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w directories.txt \
  -mc 200,301,302 \
  -fc 404 \
  -t 5 \
  -rate 5
```

### API Endpoint Discovery

```bash
ffuf -u http://127.0.0.1:8000/api/FUZZ \
  -w api-endpoints.txt \
  -mc 200,204,301,302 \
  -of json \
  -o api-results.json
```

### Authenticated Endpoint Discovery

```bash
ffuf -u http://127.0.0.1:8000/api/FUZZ \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -w endpoints.txt \
  -mc 200,401,403
```

### Recursive Directory Discovery

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w directories.txt \
  -recursion \
  -recursion-depth 2
```

---

## 8. Important CLI Behavior

### Multiple Wordlists

FFUF supports multiple `-w` arguments. Each wordlist can be associated with a custom keyword.

```bash
-w users.txt:USER
-w passwords.txt:PASS
```

The selected `-mode` determines how these inputs are combined.

### Default Matcher Behavior

FFUF uses a default status-code matcher when no alternative matcher configuration is explicitly supplied.

When configuring matchers, understand how the selected matcher options interact.

### Request Body and HTTP Method

The `-d` option supplies request-body data. It normally implies POST unless an explicit `-X` option overrides the method.

### Redirect Handling

The `-r` option enables redirect following. Without it, redirect responses can be inspected without automatically following their destinations.

### Recursion Requirements

Recursive fuzzing requires the URL to end with the `FUZZ` keyword and has specific keyword restrictions. Review the recursion reference before combining it with custom keyword configurations.

### Configuration Precedence

Configuration-file settings are applied before command-line overrides. Explicit CLI options take precedence over corresponding configuration values.

---

## 9. Quick Lookup

| Requirement | Flag |
|---|---|
| Set target | `-u` |
| Set HTTP method | `-X` |
| Add header | `-H` |
| Add cookie | `-b` |
| Add request body | `-d` |
| Load wordlist | `-w` |
| Use extensions | `-e` |
| Enable recursion | `-recursion` |
| Set recursion depth | `-recursion-depth` |
| Set threads | `-t` |
| Set request rate | `-rate` |
| Set request delay | `-p` |
| Set timeout | `-timeout` |
| Match status | `-mc` |
| Filter status | `-fc` |
| Match size | `-ms` |
| Filter size | `-fs` |
| Enable autocalibration | `-ac` |
| Select fuzzing mode | `-mode` |
| Apply encoding | `-enc` |
| Configure proxy | `-x` |
| Configure replay proxy | `-replay-proxy` |
| Save output | `-o` |
| Select output format | `-of` |
| Enable JSON Lines | `-json` |
| Load configuration | `-config` |
| Display version | `-V` |
| Display help | `-h` |

---

## 10. Related References

- [01 — FFUF Commands](01_FFUF_Commands.md)
- [03 — FUZZ Keyword Reference](03_FUZZ_Keyword_Reference.md)
- [06 — Matchers Reference](06_Matchers_Reference.md)
- [07 — Filters Reference](07_Filters_Reference.md)
- [08 — Fuzzing Modes Reference](08_Fuzzing_Modes_Reference.md)
- [09 — Encoders Reference](09_Encoders_Reference.md)
- [10 — Recursive Fuzzing Reference](10_Recursive_Fuzzing_Reference.md)
- [11 — Input Options Reference](11_Input_Options_Reference.md)
- [12 — Request Options Reference](12_Request_Options_Reference.md)
- [15 — Output Formats Reference](15_Output_Formats_Reference.md)
- [16 — Configuration Reference](16_Configuration_Reference.md)
- [17 — Performance Options Reference](17_Performance_Options_Reference.md)
- [18 — Scraper Reference](18_Scraper_Reference.md)

## Official Documentation

- [FFUF CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  CLI Flags Reference
</p>