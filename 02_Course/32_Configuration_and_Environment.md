# 32 - Configuration and Environment

> **FFUF Master Academy — Course 32**

## 1. Introduction

FFUF provides several command-line options for controlling how a fuzzing operation behaves.

As the number of options increases, repeatedly entering the same configuration can become inconvenient.

For example, you may regularly use:

- A specific number of concurrent threads.
- Custom HTTP headers.
- Default matchers and filters.
- A preferred proxy.
- A specific timeout.
- Autocalibration settings.
- Custom output preferences.

Instead of specifying these options every time, FFUF allows you to store reusable settings in configuration files.

This lesson explores FFUF configuration files, their structure, configuration directories, command-line precedence, and environment-related considerations.

## 2. Understanding Configuration Files

A configuration file stores reusable FFUF settings.

Instead of writing every option manually, you can define common settings once and apply them to subsequent executions.

### Without a Configuration File

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 40 \
  -timeout 10 \
  -H "User-Agent: AcademyScanner" \
  -mc 200,301,302,403
```

Every execution requires the same options.

### With a Configuration File

You can store reusable settings in a file:

```text
ffufrc
```

Then execute:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ
```

FFUF automatically loads its default configuration file when available.

### Configuration Workflow

```text
        FFUF Startup
             |
             v
   Locate Default Config
             |
             v
    Load Config Settings
             |
             v
    Parse Command-Line
         Options
             |
             v
   Apply CLI Overrides
             |
             v
     Build Configuration
             |
             v
       Start Fuzzing
```

This makes repeated workflows easier to manage.

## 3. Understanding the Default Configuration File

FFUF automatically checks for a default configuration file.

The current default location is:

```text
$XDG_CONFIG_HOME/ffuf/ffufrc
```

If `XDG_CONFIG_HOME` is not defined, FFUF uses the operating system's default configuration directory.

### Default Locations

| Operating System | Default Configuration Directory | FFUF Configuration File |
|---|---|---|
| Linux | `~/.config` | `~/.config/ffuf/ffufrc` |
| macOS | `~/Library/Application Support` | `~/Library/Application Support/ffuf/ffufrc` |
| Windows | `%LOCALAPPDATA%` | `%LOCALAPPDATA%\ffuf\ffufrc` |

The actual directory can change when `XDG_CONFIG_HOME` is explicitly configured.

### Legacy Configuration Location

Older FFUF versions used:

```text
$HOME/.ffufrc
```

Current FFUF versions still support falling back to this legacy location.

However, the recommended location is the newer application configuration directory.

### Important Distinction

The configuration file is named:

```text
ffufrc
```

It is not necessarily named:

```text
.ffufrc
```

The older filename belongs to the legacy configuration location.

## 4. Understanding XDG_CONFIG_HOME

`XDG_CONFIG_HOME` is an environment variable defined by the XDG Base Directory specification.

It determines where user-specific application configuration files are stored.

FFUF uses this variable to locate its configuration directory.

### Linux Example

The default value is typically:

```bash
~/.config
```

You can inspect the current value with:

```bash
echo "$XDG_CONFIG_HOME"
```

If it is empty, the application uses its default behavior.

### Defining a Custom Configuration Directory

```bash
export XDG_CONFIG_HOME="$HOME/.config"
```

Now FFUF uses:

```text
$HOME/.config/ffuf/
```

### Using a Different Directory

```bash
export XDG_CONFIG_HOME="$HOME/ffuf-config"
```

The FFUF configuration directory becomes:

```text
$HOME/ffuf-config/ffuf/
```

### Why Is This Useful?

A custom configuration directory can help when:

- Maintaining separate environments.
- Organizing application settings.
- Using portable development environments.
- Separating personal and assessment configurations.
- Managing configuration files across systems.

## 5. Understanding the FFUF Configuration Directory

FFUF creates additional directories under its application configuration directory.

A typical structure looks like this:

```text
~/.config/
└── ffuf/
    ├── ffufrc
    ├── history/
    │   └── ...
    ├── scraper/
    │   └── ...
    └── autocalibration/
        ├── basic.json
        └── advanced.json
```

### Directory Overview

| Directory / File | Purpose |
|---|---|
| `ffufrc` | Default configuration file |
| `history/` | Stores execution history used by FFUFHASH mapping |
| `scraper/` | Stores scraper rules and definitions |
| `autocalibration/` | Stores autocalibration strategies |

These directories support different FFUF features.

### History Directory

FFUF stores information about previous executions to support FFUFHASH mapping.

This allows a hash associated with a fuzzing request to be mapped back to the original request configuration.

### Scraper Directory

The scraper directory stores custom scraper definitions.

These definitions allow FFUF to extract information from HTTP responses.

### Autocalibration Directory

This directory stores autocalibration strategy files.

The default strategies include:

- `basic.json`
- `advanced.json`

You can also create custom strategies.

## 6. Understanding the Configuration File Format

FFUF configuration files use TOML.

TOML is a configuration format designed to be readable and easy to edit.

A TOML file uses sections and key-value pairs.

### Basic TOML Structure

```toml
[general]

threads = 40
colors = true
quiet = false
```

### Understanding Sections

A section is defined using square brackets.

For example:

```toml
[general]
```

This indicates that the following settings belong to the general configuration section.

### Key-Value Pairs

```toml
threads = 40
```

Here:

- `threads` is the setting name.
- `40` is its configured value.

### Common TOML Data Types

| Data Type | Example |
|---|---|
| String | `method = "GET"` |
| Integer | `threads = 40` |
| Boolean | `colors = true` |
| Array | `headers = ["X-Test: value"]` |

Understanding these types is important when editing FFUF configuration files.

## 7. Understanding Configuration Sections

The official FFUF example configuration organizes settings into sections.

The main sections include:

| Section | Purpose |
|---|---|
| `[http]` | HTTP request configuration |
| `[general]` | General execution settings |
| `[input]` | Wordlists and input generation |
| `[output]` | Output configuration |
| `[filter]` | Response filtering |
| `[matcher]` | Response matching |

Each section groups related settings together.

### HTTP Configuration

The `[http]` section controls request-related settings.

Example:

```toml
[http]

method = "GET"
timeout = 10
followredirects = false
ignorebody = false
raw = false
url = "https://example.local/FUZZ"
```

### General Configuration

The `[general]` section contains execution settings.

```toml
[general]

threads = 40
colors = true
quiet = false
rate = 0
noninteractive = false
scrapers = "all"
```

### Input Configuration

The `[input]` section controls payload sources and input behavior.

```toml
[input]

inputmode = "clusterbomb"
extensions = ""
ignorewordlistcomments = false
inputnum = 100
```

### Output Configuration

The `[output]` section controls result storage.

```toml
[output]

outputfile = "results.json"
outputformat = "json"
outputcreateemptyfile = false
```

### Filter Configuration

The `[filter]` section defines conditions for excluding responses.

```toml
[filter]

mode = "or"
status = "404"
size = ""
words = ""
lines = ""
```

### Matcher Configuration

The `[matcher]` section defines conditions for including responses.

```toml
[matcher]

mode = "or"
status = "200,204,301,302,307,401,403,405,500"
size = ""
words = ""
lines = ""
```

These examples demonstrate the structure of the official configuration format. Always check the example file shipped with your installed FFUF version when configuring less commonly used options.

## 8. Creating Your First Configuration File

Now create a reusable configuration file for a basic directory discovery workflow.

### Step 1 — Locate the Configuration Directory

On Linux:

```bash
mkdir -p "$HOME/.config/ffuf"
```

### Step 2 — Create the Configuration File

```bash
nano "$HOME/.config/ffuf/ffufrc"
```

### Step 3 — Add Configuration Settings

```toml
[http]

method = "GET"
timeout = 10
followredirects = false

[general]

threads = 40
colors = true
quiet = false
rate = 0
scrapers = "all"

[input]

inputmode = "clusterbomb"

[output]

outputformat = "json"

[matcher]

mode = "or"
status = "200,204,301,302,307,401,403,405,500"

[filter]

mode = "or"
```

### Step 4 — Save the File

Save and close the editor.

### Step 5 — Execute FFUF

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ
```

FFUF automatically loads the default configuration when it exists.

The command-line arguments still define the target and wordlist for this execution.

## 9. Loading a Specific Configuration File

Sometimes a single default configuration is not enough.

Different testing environments may require different settings.

For example:

- A directory discovery configuration.
- An API testing configuration.
- A virtual host discovery configuration.
- A low-rate assessment configuration.

FFUF provides the `-config` option for loading a specific configuration file.

### Syntax

```bash
-config FILE
```

### Example

```bash
ffuf \
  -config ./api-testing.ffufrc \
  -w api-endpoints.txt \
  -u http://127.0.0.1:8000/FUZZ
```

FFUF loads the specified TOML configuration for the execution.

### Example Project Structure

```text
ffuf-project/
├── configs/
│   ├── directory.ffufrc
│   ├── api.ffufrc
│   └── vhost.ffufrc
├── wordlists/
│   ├── directories.txt
│   └── api-endpoints.txt
└── results/
```

You can select the appropriate configuration for each workflow.

### Important Consideration

A configuration file should contain reusable settings, not assumptions that every target behaves identically.

Review the target URL, headers, authentication, matchers, and filters before starting a scan.

## 10. Understanding Configuration Precedence

One of the most important configuration concepts is precedence.

FFUF applies configuration-file settings first.

Command-line options then override those settings.

### Example Configuration

```toml
[general]

threads = 40
colors = true
```

### Command-Line Override

```bash
ffuf \
  -t 10 \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ
```

The resulting thread configuration is:

```text
threads = 10
```

The command-line value takes precedence over the configuration-file value.

### Precedence Model

```text
      Configuration File
              |
              v
       Load Settings
              |
              v
       Command-Line
          Options
              |
              v
       Apply Overrides
              |
              v
       Effective Config
```

### Important Exception: Repeated Flags

Not every command-line option behaves like a simple replacement.

Some options can be supplied multiple times.

For example, HTTP headers:

Configuration file:

```toml
[http]

headers = [
    "X-Environment: Academy",
    "Accept: application/json"
]
```

Command line:

```bash
-H "Authorization: Bearer TOKEN"
```

The command-line header is appended to the headers from the configuration file rather than replacing the entire list.

This is important when working with repeated options such as `-H`.

## 11. Understanding Configuration Reuse

Configuration files are especially useful when multiple scans share common settings.

### Example: Directory Discovery

Create:

```text
directory.ffufrc
```

```toml
[general]

threads = 40
colors = true

[http]

method = "GET"
timeout = 10

[matcher]

status = "200,301,302,403"
```

Run:

```bash
ffuf \
  -config directory.ffufrc \
  -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

### Example: API Testing

Create:

```text
api.ffufrc
```

```toml
[general]

threads = 20
colors = true

[http]

method = "GET"
timeout = 15
headers = [
    "Accept: application/json"
]
```

Run:

```bash
ffuf \
  -config api.ffufrc \
  -w endpoints.txt \
  -u http://127.0.0.1:8000/FUZZ
```

### Example: Low-Rate Testing

Create:

```text
low-rate.ffufrc
```

```toml
[general]

threads = 5
rate = 5

[http]

timeout = 15
```

Run:

```bash
ffuf \
  -config low-rate.ffufrc \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ
```

These configurations provide reusable starting points.

They should still be adjusted according to the authorized testing environment.

## 12. Understanding Environment Variables

Environment variables are values provided by the operating system or shell to running processes.

They can influence how FFUF locates configuration and how external commands behave.

### Inspecting an Environment Variable

On Linux:

```bash
echo "$HOME"
```

```bash
echo "$XDG_CONFIG_HOME"
```

On Windows PowerShell:

```powershell
$env:USERPROFILE
```

```powershell
$env:LOCALAPPDATA
```

### Setting XDG_CONFIG_HOME

Linux:

```bash
export XDG_CONFIG_HOME="$HOME/.config"
```

Windows PowerShell:

```powershell
$env:XDG_CONFIG_HOME = "$HOME\.config"
```

The variable affects the configuration directory used by FFUF.

### Important Distinction

Not every FFUF option has an environment-variable equivalent.

For example, setting:

```bash
export FFUF_THREADS=20
```

does not mean FFUF automatically uses 20 threads.

Use the documented configuration file or command-line options for FFUF settings.

## 13. Understanding FFUF_NUM

FFUF has a specific environment variable used with external input commands:

```text
FFUF_NUM
```

It represents the current input position when FFUF executes an external input command.

This variable is especially useful with:

```bash
-input-cmd
```

### Example

```bash
ffuf \
  -input-cmd 'echo $FFUF_NUM' \
  -input-num 10 \
  -u http://127.0.0.1:8000/FUZZ
```

The external command receives the current input position through `FFUF_NUM`.

This allows scripts and external tools to generate input values based on the current position.

### Important Distinction

`FFUF_NUM` is not a general configuration variable.

It is associated with FFUF's external input command functionality.

## 14. Configuration Management Across Operating Systems

Configuration paths differ between operating systems.

The same configuration file structure can be used across systems, but the file must be stored in the correct location.

### Linux

Default directory:

```text
~/.config/ffuf/
```

Create it:

```bash
mkdir -p ~/.config/ffuf
```

### macOS

Default directory:

```text
~/Library/Application Support/ffuf/
```

Create it:

```bash
mkdir -p "$HOME/Library/Application Support/ffuf"
```

### Windows PowerShell

Default directory:

```text
%LOCALAPPDATA%\ffuf\
```

Create it:

```powershell
New-Item -ItemType Directory -Force "$env:LOCALAPPDATA\ffuf"
```

### Windows Command Prompt

Inspect the directory:

```cmd
echo %LOCALAPPDATA%
```

### Cross-Platform Considerations

| Consideration | Linux | macOS | Windows |
|---|---|---|---|
| Default configuration base | `~/.config` | `~/Library/Application Support` | `%LOCALAPPDATA%` |
| Path separator | `/` | `/` | `\` |
| Shell examples | Bash | Zsh / Bash | PowerShell / CMD |
| TOML format | Same | Same | Same |

The TOML configuration format remains the same, but filesystem paths and shell commands may need adjustment.

## 15. Configuration in WSL

Windows Subsystem for Linux provides a Linux environment running alongside Windows.

When FFUF runs inside WSL, it uses the Linux environment's configuration directories.

For example:

```text
/home/user/.config/ffuf/ffufrc
```

This is separate from the Windows installation's configuration directory.

### Inspect the WSL Environment

```bash
echo "$HOME"
echo "$XDG_CONFIG_HOME"
```

### Create the FFUF Directory

```bash
mkdir -p "$HOME/.config/ffuf"
```

### Create the Configuration File

```bash
nano "$HOME/.config/ffuf/ffufrc"
```

### Important Consideration

Installing FFUF separately on Windows and WSL does not automatically synchronize their configuration files.

Each environment can have its own configuration directory.

If you want to share settings, maintain a common version-controlled TOML file and load it explicitly with `-config`.

## 16. Configuration Validation and Troubleshooting

Configuration errors can prevent FFUF from starting correctly or cause unexpected behavior.

Common problems include:

- Invalid TOML syntax.
- Incorrect section names.
- Invalid value types.
- Incorrect configuration paths.
- Unsupported settings.
- Unexpected command-line overrides.

### Problem 1 — Configuration File Not Found

Check the expected directory:

```bash
echo "$XDG_CONFIG_HOME"
```

Then inspect the FFUF configuration directory:

```bash
ls -la "$HOME/.config/ffuf"
```

### Problem 2 — Incorrect TOML Syntax

Incorrect:

```toml
[general]

threads = "forty"
```

The `threads` value should be an integer.

Correct:

```toml
[general]

threads = 40
```

### Problem 3 — Invalid Array

Incorrect:

```toml
[http]

headers = [
    "X-Test: value"
    "Accept: application/json"
]
```

Correct:

```toml
[http]

headers = [
    "X-Test: value",
    "Accept: application/json"
]
```

### Problem 4 — Unexpected Configuration Values

A command-line option may override the configuration file.

Inspect the actual command before assuming the configuration file is being ignored.

### Problem 5 — Custom Configuration Not Loading

Check the path:

```bash
ffuf \
  -config ./engagement.ffufrc \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Make sure the file exists and contains valid TOML.

### General Troubleshooting Checklist

| Check | Purpose |
|---|---|
| Configuration path | Verify the file location |
| File permissions | Confirm FFUF can read the file |
| TOML syntax | Check formatting and data types |
| Section names | Confirm settings are in the correct section |
| CLI arguments | Identify overridden settings |
| FFUF version | Check whether the setting is supported |
| Environment variables | Verify configuration directory selection |

## 17. Best Practices

Configuration files should make workflows more consistent without hiding important execution details.

### Recommended Practices

1. Keep a minimal default configuration.
2. Use separate files for different testing workflows.
3. Store reusable configurations in version control when appropriate.
4. Avoid storing credentials directly in shared configuration files.
5. Review command-line overrides before execution.
6. Keep operating-system-specific paths separate.
7. Document custom configuration values.
8. Verify configurations after FFUF upgrades.
9. Use explicit configuration files for repeatable assessments.
10. Keep target-specific settings outside global defaults when possible.

### Example Organization

```text
ffuf-workspace/
├── configs/
│   ├── directory.ffufrc
│   ├── api.ffufrc
│   ├── vhost.ffufrc
│   └── low-rate.ffufrc
├── wordlists/
├── results/
└── README.md
```

This structure separates reusable configurations from wordlists and generated results.

## 18. Practical Workflow

The following workflow demonstrates how to organize FFUF configurations.

### Step 1 — Inspect the Configuration Environment

```bash
echo "$HOME"
echo "$XDG_CONFIG_HOME"
```

### Step 2 — Create the Default Directory

```bash
mkdir -p "$HOME/.config/ffuf"
```

### Step 3 — Create a Default Configuration

```bash
nano "$HOME/.config/ffuf/ffufrc"
```

Add:

```toml
[general]

threads = 40
colors = true

[http]

method = "GET"
timeout = 10

[matcher]

mode = "or"
status = "200,301,302,403"

[filter]

mode = "or"
```

### Step 4 — Create a Separate API Configuration

```bash
nano api.ffufrc
```

Add:

```toml
[general]

threads = 20

[http]

method = "GET"
timeout = 15
headers = [
    "Accept: application/json"
]
```

### Step 5 — Execute with the Custom Configuration

```bash
ffuf \
  -config api.ffufrc \
  -w endpoints.txt \
  -u http://127.0.0.1:8000/FUZZ
```

### Step 6 — Override a Setting

```bash
ffuf \
  -config api.ffufrc \
  -t 5 \
  -w endpoints.txt \
  -u http://127.0.0.1:8000/FUZZ
```

The command-line thread setting overrides the configuration-file value.

### Step 7 — Verify the Results

Confirm that:

- The correct configuration file was loaded.
- The target URL is correct.
- The expected headers are present.
- The intended thread and timeout settings are applied.
- Matchers and filters behave as expected.

## 19. Common Mistakes

| Mistake | Explanation | Solution |
|---|---|---|
| Using the legacy path unnecessarily | Older configuration location is still supported but not preferred | Use the XDG configuration directory |
| Incorrect filename | Current default filename is `ffufrc` | Use the correct filename |
| Invalid TOML | The configuration cannot be parsed | Validate syntax |
| Wrong data type | A value does not match the expected setting type | Use the correct TOML type |
| Assuming all settings are environment variables | FFUF does not automatically map arbitrary environment variables to options | Use TOML or CLI flags |
| Forgetting CLI precedence | Command-line settings override configuration values | Review the final command |
| Assuming repeated flags replace arrays | Some repeated options are appended | Check the behavior of the specific option |
| Sharing sensitive configuration | Headers and cookies may expose credentials | Use secure local configuration |
| Mixing Windows and WSL configurations | They use different application environments | Maintain separate paths or shared config files |
| Using one configuration for every target | Different targets may require different request behavior | Create task-specific configurations |

## 20. Practical Exercise

Use a local test application or another explicitly authorized target.

### Task 1 — Locate the Default Configuration Directory

Identify the default FFUF configuration directory for your operating system.

### Task 2 — Inspect XDG_CONFIG_HOME

Run:

```bash
echo "$XDG_CONFIG_HOME"
```

Explain what happens when the variable is empty.

### Task 3 — Create a Default Configuration

Create:

```text
ffufrc
```

Add:

- Thread count.
- Timeout.
- HTTP method.
- Default matcher.
- Output format.

### Task 4 — Create a Custom Configuration

Create:

```text
custom.ffufrc
```

Configure a different thread count and timeout.

### Task 5 — Load the Custom Configuration

Execute FFUF using:

```bash
-config custom.ffufrc
```

Verify that it works.

### Task 6 — Test Configuration Precedence

Set:

```toml
[general]

threads = 40
```

Then run:

```bash
-t 5
```

Explain which value takes precedence.

### Task 7 — Test Repeated Headers

Define two headers in the configuration file.

Add another header through `-H`.

Determine whether the command-line header replaces or appends to the configured headers.

### Task 8 — Compare Operating Systems

Compare the default configuration locations on:

- Linux.
- macOS.
- Windows.

### Task 9 — Analyze FFUF Directories

Explain the purpose of:

- `history/`
- `scraper/`
- `autocalibration/`

### Task 10 — Analysis

Answer these questions:

1. What is an FFUF configuration file?
2. What is the default configuration filename?
3. Where does FFUF search for its default configuration?
4. What is `XDG_CONFIG_HOME`?
5. What is the purpose of the `-config` option?
6. Which format does FFUF use for configuration files?
7. What are the six main configuration sections?
8. What happens when command-line options conflict with configuration values?
9. How do repeated options such as `-H` behave?
10. What is the purpose of `FFUF_NUM`?
11. Does FFUF automatically support arbitrary environment variables such as `FFUF_THREADS`?
12. Why can Windows and WSL have separate FFUF configurations?

## 21. Key Takeaways

- FFUF supports reusable configuration files.
- The current default configuration file is `ffufrc`.
- The recommended location is `$XDG_CONFIG_HOME/ffuf/ffufrc`.
- FFUF retains fallback support for the legacy `$HOME/.ffufrc` location.
- FFUF configuration files use TOML.
- The `-config` option loads a specific configuration file.
- Command-line options generally override configuration-file values.
- Repeated options such as `-H` can be appended rather than replaced.
- Configuration settings are organized into HTTP, general, input, output, filter, and matcher sections.
- `history/`, `scraper/`, and `autocalibration/` support additional FFUF features.
- `XDG_CONFIG_HOME` controls the application configuration directory.
- `FFUF_NUM` is used with external input commands.
- Windows and WSL can maintain separate configuration environments.
- Task-specific configuration files improve consistency and reproducibility.

## 22. Next Lesson

In the next lesson, we will explore **Error Handling and Troubleshooting**.

We will examine common FFUF errors, connection problems, unexpected responses, configuration failures, and systematic troubleshooting techniques.

## References

- [FFUF Official Documentation — Configuration](https://github.com/ffuf/ffuf/wiki/Configuration)
- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Example Configuration File](https://github.com/ffuf/ffuf/blob/master/ffufrc.example)
- [FFUF Official CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/latest/)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>