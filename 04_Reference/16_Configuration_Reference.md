# 16 - Configuration Reference

## 1. Overview

FFUF supports configuration files that allow users to define reusable settings for fuzzing operations.

Instead of specifying every option manually in each command, users can store frequently used settings in a configuration file.

Configuration files are useful for:

- Reusing common command-line options.
- Maintaining consistent fuzzing configurations.
- Defining default headers and matchers.
- Managing different testing environments.
- Reducing repetitive command-line arguments.
- Creating configuration profiles for different engagements.

FFUF uses TOML as its configuration file format.

This document explains configuration file locations, loading behavior, option precedence, and practical examples.

---

## 2. Configuration Options Overview

| Option | Description |
|---|---|
| `-config` | Loads a specified configuration file. |
| Default `ffufrc` | Automatically loaded configuration file. |
| Command-line arguments | Override applicable settings loaded from configuration files. |

Configuration files provide reusable defaults, while command-line arguments allow individual scans to customize those defaults.

---

## 3. Default Configuration File

FFUF automatically checks for a default configuration file when it starts.

The preferred location is:

```text
$XDG_CONFIG_HOME/ffuf/ffufrc
```

If `XDG_CONFIG_HOME` is not defined, the conventional Linux default is:

```text
~/.config/ffuf/ffufrc
```

FFUF also retains compatibility with the older configuration location:

```text
$HOME/.ffufrc
```

The older location is used as a fallback.

### 3.1 Common Configuration Locations

| Operating System | Typical Configuration Directory |
|---|---|
| Linux | `~/.config/ffuf/` |
| macOS | `~/Library/Application Support/ffuf/` |
| Windows | `%LOCALAPPDATA%\ffuf\` |

The actual path depends on the value of `XDG_CONFIG_HOME` and the operating system.

### 3.2 Checking the Configuration Directory

On Linux:

```bash
echo "$XDG_CONFIG_HOME"
```

If the variable is empty, the usual default is:

```text
~/.config
```

You can inspect the FFUF configuration directory with:

```bash
ls -la ~/.config/ffuf/
```

To check the legacy location:

```bash
ls -la ~/.ffufrc
```

### 3.3 Creating the Configuration Directory

On Linux:

```bash
mkdir -p ~/.config/ffuf
```

Create the configuration file:

```bash
touch ~/.config/ffuf/ffufrc
```

The file does not need to be named with a leading dot.

---

## 4. Configuration File Format

FFUF configuration files use TOML.

TOML is a human-readable configuration format that supports:

- Key-value pairs.
- Strings.
- Numbers.
- Boolean values.
- Arrays.
- Tables.

A basic TOML example:

```toml
threads = 20
rate = 10
timeout = 10
```

The exact keys accepted by FFUF depend on its configuration implementation.

Use the official example configuration as the reference for supported fields.

---

## 5. Example Configuration File

A configuration file can contain reusable settings for common fuzzing operations.

Example:

```toml
threads = 20
rate = 10
timeout = 10
recursion = false
color = true
silent = false
```

This example illustrates the TOML structure and common configuration concepts. Before using a configuration in production, verify each field against the `ffufrc.example` file for your installed FFUF version.

### 5.1 Configuration Goals

| Setting | Purpose |
|---|---|
| Threads | Controls concurrent requests. |
| Rate | Limits request frequency. |
| Timeout | Controls request timeout behavior. |
| Recursion | Controls recursive fuzzing. |
| Color | Controls colored terminal output. |
| Silent | Controls additional terminal output. |

A configuration file should contain settings that are useful across multiple runs.

Target-specific values are usually better supplied through the command line.

---

## 6. Loading a Custom Configuration File

The `-config` option allows FFUF to load a specific configuration file instead of relying only on the automatically discovered default file.

### Syntax

```bash
ffuf -config CONFIG_FILE
```

### Example

```bash
ffuf \
  -config ./engagement.ffufrc \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

In this example:

1. FFUF loads `engagement.ffufrc`.
2. Configuration settings are applied.
3. Command-line options are processed.
4. The fuzzing operation starts.

### 6.1 Multiple Configuration Profiles

Different testing scenarios may require different settings.

Example directory structure:

```text
ffuf-configs/
├── default.ffufrc
├── low-rate.ffufrc
├── api-testing.ffufrc
└── internal-lab.ffufrc
```

Load the desired profile:

```bash
ffuf \
  -config ./ffuf-configs/low-rate.ffufrc \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

This makes it easier to maintain separate configurations for different authorized testing environments.

---

## 7. Configuration Precedence

One of the most important configuration concepts is option precedence.

FFUF applies configuration file settings first. Command-line options can then override corresponding settings.

Conceptually:

```text
Configuration File
        |
        v
Load Settings
        |
        v
Command-Line Options
        |
        v
Apply Overrides
        |
        v
Start Fuzzing
```

### 7.1 Example

Suppose the configuration file contains:

```toml
threads = 20
rate = 10
```

You execute:

```bash
ffuf \
  -config ./default.ffufrc \
  -t 5 \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

The command-line value for `-t` takes precedence over the configured thread count.

The effective values are:

| Setting | Configuration | Command Line | Effective Value |
|---|---:|---:|---:|
| Threads | 20 | 5 | 5 |
| Rate | 10 | Not specified | 10 |

### 7.2 Repeatable Options

Not every command-line option behaves like a simple replacement.

Some options can be specified multiple times.

For example, HTTP headers can be defined in the configuration file and additional headers can be supplied through the command line.

These values are appended rather than always replacing the configured values.

Example configuration:

```toml
headers = [
    "User-Agent: FFUF-Academy",
    "Accept: */*"
]
```

Command:

```bash
ffuf \
  -H "X-Test: Academy" \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

The command-line header is added to the configured headers.

**Important:** Repeatable options must be considered separately when reasoning about configuration precedence.

---

## 8. Default Configuration vs. Custom Configuration

| Feature | Default Configuration | Custom Configuration |
|---|---|---|
| Loading | Automatically discovered | Explicitly selected |
| Option | No special flag required | `-config` |
| Typical purpose | General preferences | Specific testing profiles |
| Reusability | Applies to subsequent runs | Applies when selected |
| Modification | Changes default behavior | Changes one selected workflow |

### Recommended Approach

Use the default configuration for settings that are useful in most situations.

Use custom configuration files when different workflows require different defaults.

For example:

- A general configuration for ordinary lab work.
- A low-rate configuration for sensitive environments.
- An API-testing configuration for recurring API assessments.

---

## 9. Configuration and Command-Line Flags

Configuration files can reduce repetitive command-line arguments, but they do not eliminate the need to understand FFUF flags.

The following options are examples of settings commonly used in configuration profiles:

| Category | Example Settings |
|---|---|
| General | Color, silent mode |
| Performance | Threads, rate, timeout |
| HTTP | Headers, method |
| Matching | Status codes, response size |
| Filtering | Status codes, response size |
| Recursion | Enabled state, recursion depth |
| Redirects | Redirect behavior |

For the complete list of command-line flags, see:

`02_FFUF_CLI_Flags.md`

---

## 10. Practical Configuration Examples

The following examples use the local FFUF Academy environment.

### Example A — Load a Custom Profile

```bash
ffuf \
  -config ./academy.ffufrc \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

**Objective:** Run FFUF using a reusable configuration profile.

### Example B — Override Thread Count

```bash
ffuf \
  -config ./academy.ffufrc \
  -t 5 \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

**Objective:** Override the configured thread count for one run.

### Example C — Use a Low-Rate Profile

```bash
ffuf \
  -config ./ffuf-configs/low-rate.ffufrc \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

**Objective:** Apply a reusable configuration intended for controlled request rates.

### Example D — Add a Request Header

```bash
ffuf \
  -config ./academy.ffufrc \
  -H "X-Academy-Test: true" \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

**Objective:** Add a request header while retaining configured headers.

---

## 11. Configuration Management Best Practices

### 11.1 Keep Configuration Profiles Organized

Use descriptive filenames:

```text
ffuf-configs/
├── default.ffufrc
├── low-rate.ffufrc
├── api-testing.ffufrc
└── lab-testing.ffufrc
```

### 11.2 Avoid Hardcoding Sensitive Information

Do not store passwords, access tokens, or session cookies in configuration files that may be shared or committed to a repository.

Prefer supplying sensitive values through an appropriate secure mechanism.

### 11.3 Use Conservative Defaults

A reusable configuration should not automatically generate unnecessarily aggressive traffic.

Consider:

- Lower thread counts.
- Explicit request-rate limits.
- Appropriate timeouts.
- Controlled recursion settings.

### 11.4 Review Configuration Before a Scan

Before executing FFUF, verify:

1. Which configuration file is being loaded?
2. What request headers are configured?
3. What thread count is active?
4. Is a request-rate limit configured?
5. Are matchers and filters appropriate?
6. Is recursion enabled?
7. Do command-line arguments override configured values?

### 11.5 Keep Version Compatibility in Mind

Configuration fields may change between FFUF releases.

When upgrading FFUF:

- Review the official example configuration.
- Check the current CLI documentation.
- Validate custom configuration files.
- Test the configuration in a controlled environment.

---

## 12. Common Configuration Mistakes

### Mistake 1: Using the Wrong Configuration Path

FFUF may not load a configuration file if it is placed in an unexpected directory.

**Solution:** Check `$XDG_CONFIG_HOME` and the default configuration location.

### Mistake 2: Confusing TOML with JSON

FFUF configuration files use TOML, not JSON.

Incorrect:

```json
{
  "threads": 20
}
```

TOML-style example:

```toml
threads = 20
```

### Mistake 3: Assuming Every CLI Option Replaces Its Configured Value

Repeatable options may be appended.

**Solution:** Check the behavior of the specific option before relying on replacement semantics.

### Mistake 4: Forgetting Command-Line Overrides

A command-line argument may change the effective configuration.

**Solution:** Review the final command and its explicitly supplied options.

### Mistake 5: Putting Secrets in Shared Configuration Files

Shared configuration files can expose credentials.

**Solution:** Keep sensitive information out of reusable or publicly shared configuration files.

### Mistake 6: Using Unsupported Configuration Keys

An arbitrary TOML key is not necessarily a valid FFUF setting.

**Solution:** Use the official example configuration as the source of truth.

---

## 13. Quick Reference

| Task | Command or Location |
|---|---|
| Default configuration directory | `$XDG_CONFIG_HOME/ffuf/` |
| Conventional Linux location | `~/.config/ffuf/ffufrc` |
| Legacy configuration | `$HOME/.ffufrc` |
| Load custom configuration | `-config FILE` |
| Configuration format | TOML |
| Command-line precedence | CLI options override applicable config settings |
| Repeatable options | May append instead of replacing |
| Official example | `ffufrc.example` |

---

## 14. Related References

| File | Description |
|---|---|
| `01_FFUF_Commands.md` | General FFUF command usage. |
| `02_FFUF_CLI_Flags.md` | Complete command-line flag reference. |
| `11_Input_Options_Reference.md` | Input sources and wordlist configuration. |
| `12_Request_Options_Reference.md` | HTTP request configuration. |
| `13_Authentication_Reference.md` | Authentication and session handling. |
| `14_Proxy_Reference.md` | Proxy configuration. |
| `15_Output_Formats_Reference.md` | Output and logging configuration. |
| `17_Performance_Options_Reference.md` | Threads, rate limits, and timeouts. |

---

## 15. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Configuration Wiki](https://github.com/ffuf/ffuf/wiki/Configuration)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Example Configuration](https://github.com/ffuf/ffuf/blob/master/ffufrc.example)
- [TOML Specification](https://toml.io/en/)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Configuration Reference<br>
  Learn • Practice • Understand
</p>