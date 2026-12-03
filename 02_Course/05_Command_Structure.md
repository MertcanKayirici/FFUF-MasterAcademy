# 05 - Command Structure

> **FFUF Master Academy — Course 05**

---

## 1. Introduction

**FFUF (Fuzz Faster U Fool)** is a command-line web fuzzing tool that uses configurable options to control HTTP requests, input sources, response matching, filtering, and output generation.

Understanding its command structure is essential before performing practical fuzzing operations.

FFUF commands are built by combining a target, one or more input sources, fuzzing keywords, and optional configuration parameters.

Each option controls a specific part of the execution process.

In this lesson, we will examine the general command structure, understand how command-line arguments work, and learn how different options can be combined.

**Official Repository:** https://github.com/ffuf/ffuf

**Official Documentation:** https://github.com/ffuf/ffuf/wiki

---

## 2. General Command Structure

FFUF follows a command-line structure in which the executable is followed by options and their corresponding values.

### General Syntax

```bash
ffuf [options]
```

A basic fuzzing command usually contains two essential elements:

- A wordlist or another input source.
- A target request containing a fuzzing keyword.

### Basic Example

```bash
ffuf -w wordlist.txt -u https://example.com/FUZZ
```

Where:

| Component | Description |
|---|---|
| `ffuf` | FFUF executable |
| `-w` | Specifies the wordlist |
| `wordlist.txt` | Input file containing payloads |
| `-u` | Specifies the target URL |
| `https://example.com/FUZZ` | Target URL containing the fuzzing keyword |

The command instructs FFUF to read values from `wordlist.txt` and replace `FUZZ` in the target URL.

---

## 3. Understanding Command-Line Arguments

Command-line arguments allow users to configure FFUF without modifying its source code.

Each argument controls a specific behavior.

### Important Argument Categories

| Category | Purpose |
|---|---|
| HTTP Options | Configure HTTP requests |
| General Options | Control overall execution |
| Input Options | Configure wordlists and payload generation |
| Matcher Options | Define which responses should match |
| Filter Options | Exclude unwanted responses |
| Output Options | Configure result presentation and storage |

FFUF groups its command-line options into these categories.

### 3.1 HTTP Options

HTTP options control how requests are constructed and sent.

Common options include:

| Option | Description |
|---|---|
| `-u` | Target URL |
| `-X` | HTTP method |
| `-H` | HTTP header |
| `-b` | Cookie data |
| `-d` | Request body |
| `-x` | Proxy URL |
| `-r` | Follow redirects |
| `-timeout` | Request timeout |

Example:

```bash
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-X GET \
-H "User-Agent: FFUF-Academy"
```

This command configures an HTTP GET request with a custom User-Agent header.

### 3.2 General Options

General options control the overall behavior of FFUF.

Common options include:

| Option | Description |
|---|---|
| `-V` | Display version information |
| `-c` | Enable colored output |
| `-v` | Enable verbose output |
| `-s` | Enable silent mode |
| `-t` | Number of concurrent threads |
| `-rate` | Maximum requests per second |
| `-p` | Delay between requests |
| `-ac` | Enable autocalibration |
| `-maxtime` | Maximum execution time |

Example:

```bash
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-t 20 \
-rate 10 \
-c
```

This command configures 20 concurrent threads, limits the request rate to 10 requests per second, and enables colored output.

### 3.3 Input Options

Input options determine where FFUF obtains its payloads.

Common options include:

| Option | Description |
|---|---|
| `-w` | Wordlist path |
| `-e` | File extensions |
| `-mode` | Multiple wordlist processing mode |
| `-enc` | Payload encoders |
| `-input-cmd` | Generate inputs using a command |
| `-input-num` | Number of generated inputs |
| `-ic` | Ignore wordlist comments |

Example:

```bash
ffuf -w directories.txt \
-u https://example.com/FUZZ
```

The input provider reads the values from `directories.txt` and supplies them to the fuzzing engine.

### 3.4 Matcher Options

Matcher options determine which HTTP responses should be considered matches.

Common options include:

| Option | Description |
|---|---|
| `-mc` | Match HTTP status codes |
| `-ms` | Match response size |
| `-mw` | Match response word count |
| `-ml` | Match response line count |
| `-mr` | Match response using a regular expression |
| `-mt` | Match response time |

Example:

```bash
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-mc 200
```

This command matches responses with HTTP status code 200.

### 3.5 Filter Options

Filter options exclude responses that match specified conditions.

Common options include:

| Option | Description |
|---|---|
| `-fc` | Filter HTTP status codes |
| `-fs` | Filter response size |
| `-fw` | Filter response word count |
| `-fl` | Filter response line count |
| `-fr` | Filter responses using a regular expression |
| `-ft` | Filter response time |

Example:

```bash
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-fc 404
```

This command excludes responses with HTTP status code 404.

### 3.6 Output Options

Output options control how results are displayed and saved.

Common options include:

| Option | Description |
|---|---|
| `-o` | Output file |
| `-of` | Output file format |
| `-od` | Directory for matched responses |
| `-or` | Skip output file when no results are found |
| `-json` | JSON Lines output |
| `-debug-log` | Internal debug log |
| `-audit-log` | Detailed request and response audit log |

Example:

```bash
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-o results.json \
-of json
```

This command saves the results in JSON format.

---

## 4. Understanding Options and Values

An option specifies which configuration should be applied.

A value provides the information required by that option.

### Example

```bash
ffuf -w common.txt -u https://example.com/FUZZ
```

| Option | Value |
|---|---|
| `-w` | `common.txt` |
| `-u` | `https://example.com/FUZZ` |

Some options accept values, while others act as boolean switches.

### 4.1 Options with Values

Examples:

```bash
-w wordlist.txt
```

```bash
-u https://example.com/FUZZ
```

```bash
-t 30
```

These options require additional information.

### 4.2 Boolean Options

Some options enable or disable functionality without requiring a separate value.

Examples:

```bash
-c
```

```bash
-ac
```

```bash
-v
```

When supplied, these options activate their associated functionality.

### 4.3 Short and Long Options

FFUF primarily uses short command-line options.

Some options also support longer aliases.

For example:

```bash
ffuf -w wordlist.txt -u https://example.com/FUZZ
```

The available aliases can be inspected using:

```bash
ffuf -h
```

Always refer to the installed version's help output because available options may change between releases.

---

## 5. Mandatory Elements of a Basic Fuzzing Command

A basic FFUF fuzzing operation needs an input source and a location where the input will be inserted.

### 5.1 Wordlist

The `-w` option specifies the input wordlist.

Example:

```bash
-w directories.txt
```

The file may contain:

```text
admin
login
dashboard
backup
config
```

Each line represents an input value.

### 5.2 Target URL

The `-u` option specifies the target URL.

Example:

```bash
-u https://example.com/FUZZ
```

### 5.3 FUZZ Keyword

The `FUZZ` keyword identifies the position where FFUF should insert the current input value.

For example:

```text
https://example.com/FUZZ
```

If the current input is:

```text
admin
```

The resulting URL becomes:

```text
https://example.com/admin
```

### 5.4 Complete Basic Command

```bash
ffuf -w directories.txt -u https://example.com/FUZZ
```

The command combines the input source and target URL into a single fuzzing operation.

---

## 6. Combining Multiple Options

One of FFUF's most important characteristics is its ability to combine different options in a single command.

Each option controls a different part of the operation.

### Example 1 — Basic Directory Fuzzing

```bash
ffuf -w directories.txt \
-u https://example.com/FUZZ
```

**Explanation:**

- `-w` specifies the wordlist.
- `-u` specifies the target.
- `FUZZ` identifies the insertion point.

### Example 2 — Matching Specific Responses

```bash
ffuf -w directories.txt \
-u https://example.com/FUZZ \
-mc 200,301,302
```

**Explanation:**

- `-mc` defines the HTTP status codes to match.
- Responses with status codes 200, 301, and 302 are selected.

### Example 3 — Filtering Responses

```bash
ffuf -w directories.txt \
-u https://example.com/FUZZ \
-fc 404
```

**Explanation:**

- `-fc` excludes responses with status code 404.
- Other responses remain eligible for output.

### Example 4 — Configuring Performance

```bash
ffuf -w directories.txt \
-u https://example.com/FUZZ \
-t 20 \
-rate 10
```

**Explanation:**

- `-t 20` configures 20 concurrent threads.
- `-rate 10` limits the request rate to 10 requests per second.

### Example 5 — Saving Results

```bash
ffuf -w directories.txt \
-u https://example.com/FUZZ \
-o results.json \
-of json
```

**Explanation:**

- `-o` specifies the output file.
- `-of` selects the output format.

### Example 6 — Combined Configuration

```bash
ffuf -w directories.txt \
-u https://example.com/FUZZ \
-mc 200,301,302 \
-fs 4242 \
-t 20 \
-rate 10 \
-c \
-o results.json \
-of json
```

This command combines:

| Option | Purpose |
|---|---|
| `-w` | Input wordlist |
| `-u` | Target URL |
| `-mc` | Response matching |
| `-fs` | Response-size filtering |
| `-t` | Concurrent threads |
| `-rate` | Request rate limit |
| `-c` | Colored output |
| `-o` | Output file |
| `-of` | Output format |

**Note:** The response size `4242` is an illustrative value. In a real assessment, filtering values should be determined by observing the target application's responses.

---

## 7. Understanding Command Execution Order

Although command-line options can be written in different positions, FFUF processes them as configuration arguments rather than executing each option independently in the order it appears.

For example, these commands express the same basic configuration:

```bash
ffuf -w wordlist.txt -u https://example.com/FUZZ -mc 200
```

```bash
ffuf -mc 200 -u https://example.com/FUZZ -w wordlist.txt
```

The order of independent options generally does not change their meaning.

However, option values must remain associated with their corresponding options.

### Important Considerations

- Keep option-value pairs together.
- Use quotes around values containing spaces or special shell characters.
- Ensure that required options are supplied.
- Avoid conflicting configuration values.
- Use `ffuf -h` to inspect valid options.

---

## 8. Using Help and Version Commands

FFUF provides built-in commands for inspecting its available functionality.

### 8.1 General Help

```bash
ffuf -h
```

Displays the available command-line options and usage examples.

### 8.2 Version Information

```bash
ffuf -V
```

Displays the installed FFUF version.

### 8.3 Inspecting Available Options

The help output organizes options into categories:

- HTTP Options
- General Options
- Matcher Options
- Filter Options
- Input Options
- Output Options

This organization makes it easier to identify the correct option for a particular task.

### 8.4 Official CLI Reference

The official CLI flag reference provides a detailed list of available options.

https://github.com/ffuf/ffuf/wiki/CLI-flags

---

## 9. Command Structure Best Practices

Writing readable and organized commands makes fuzzing operations easier to understand and maintain.

### 9.1 Use Line Breaks

Instead of writing a long command on one line:

```bash
ffuf -w directories.txt -u https://example.com/FUZZ -mc 200 -t 20 -rate 10 -o results.json -of json
```

Use line breaks:

```bash
ffuf -w directories.txt \
-u https://example.com/FUZZ \
-mc 200 \
-t 20 \
-rate 10 \
-o results.json \
-of json
```

This makes each configuration option easier to inspect.

### 9.2 Use Descriptive Wordlist Names

Prefer:

```text
directories.txt
```

Instead of:

```text
list1.txt
```

Descriptive names make commands easier to understand.

### 9.3 Keep Results Organized

Use meaningful output filenames:

```bash
-o directory-fuzzing-results.json
```

This helps distinguish results from different assessment activities.

### 9.4 Control Request Behavior

Do not automatically use high concurrency or unrestricted request rates.

Select values according to:

- Lab capacity.
- Target response behavior.
- Network conditions.
- Authorization constraints.

### 9.5 Understand Every Option

Avoid copying commands without understanding their arguments.

A correct command should be explainable in terms of its input source, target, request configuration, response evaluation, and output behavior.

---

## 10. Practical Exercise

**Exercise: Build and Analyze FFUF Commands**

In this exercise, you will construct FFUF commands using the options introduced in this lesson.

Use an authorized local laboratory or a controlled training target.

### Task 1 — Display Help

Execute:

```bash
ffuf -h
```

Identify the six main option categories.

### Task 2 — Check Version

Execute:

```bash
ffuf -V
```

Record the installed version.

### Task 3 — Build a Basic Command

Create a command using:

- `directories.txt`
- A target URL containing `FUZZ`

### Task 4 — Add a Matcher

Modify the command to match HTTP status code 200.

### Task 5 — Add a Filter

Add a response-size filter using a value observed from your laboratory.

### Task 6 — Configure Performance

Add:

- 20 concurrent threads.
- A request rate of 10 requests per second.

### Task 7 — Configure Output

Save the results in JSON format.

### Task 8 — Explain the Final Command

For each option in your final command, explain:

1. What it controls.
2. Whether it requires a value.
3. Which part of the fuzzing workflow it affects.

### Task 9 — Document Your Results

| Item | Your Result |
|---|---|
| FFUF Version | |
| Wordlist | |
| Target URL | |
| Matcher | |
| Filter | |
| Thread Count | |
| Request Rate | |
| Output Format | |

---

## 11. Key Takeaways

By completing this lesson, you should understand:

- The general structure of an FFUF command.
- The difference between options and their values.
- How wordlists and target URLs are specified.
- The purpose of the `FUZZ` keyword.
- The main categories of FFUF command-line options.
- How HTTP, general, input, matcher, filter, and output options work.
- How multiple options can be combined.
- How to use the built-in help and version commands.
- Why readable commands and controlled request settings are important.

---

## 12. Next Lesson

In the next lesson, we will examine how FFUF identifies and replaces fuzzing keywords inside target URLs.

We will explore the relationship between the target URL, the `FUZZ` keyword, and the actual HTTP requests generated during fuzzing.

**Next:** `06_Target_URL_and_FUZZ_Keyword.md`

---

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Documentation](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Main Entry Point](https://github.com/ffuf/ffuf/blob/master/main.go)
- [FFUF Command-Line Options](https://github.com/ffuf/ffuf/blob/master/pkg/ffuf/optionsparser.go)
- [FFUF Help Implementation](https://github.com/ffuf/ffuf/blob/master/help.go)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>