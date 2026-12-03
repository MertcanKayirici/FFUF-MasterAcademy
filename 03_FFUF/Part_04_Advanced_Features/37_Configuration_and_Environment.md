# 37 - Configuration and Environment

> **FFUF Master Academy — Part 04: Advanced Features**

## 1. Introduction

FFUF provides several command-line options for controlling how fuzzing operations are performed.

As testing workflows become more complex, repeatedly entering the same configuration options can become inefficient.

For example, you may frequently use:

- The same thread count.
- The same timeout.
- A preferred output format.
- A default wordlist location.
- Specific matcher settings.
- A consistent proxy configuration.

Instead of manually specifying every option for every execution, FFUF supports configuration files and environment-based configuration.

This lesson explores how FFUF configuration works, where configuration files are stored, and how to build reusable testing environments.

All examples are intended for authorized testing environments.

## 2. Understanding FFUF Configuration

FFUF configuration allows users to define reusable settings.

A configuration can reduce repetitive command-line arguments and help maintain consistent execution behavior.

Without a reusable configuration:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -t 40 \
  -timeout 10 \
  -of json
```

The same options may need to be entered repeatedly.

A configuration-based workflow can simplify this process.

### 2.1 Why Configuration Matters

Configuration management is useful when:

- Running similar fuzzing operations.
- Maintaining consistent testing parameters.
- Working across multiple lab environments.
- Automating repetitive tasks.
- Sharing reproducible configurations with a team.

A good configuration should make execution easier without hiding important testing decisions.

## 3. Understanding the FFUF Configuration File

FFUF supports a configuration file commonly named:

```text
ffufrc
```

The file contains reusable FFUF settings.

The default configuration location follows the XDG configuration convention.

```text
$XDG_CONFIG_HOME/ffuf/ffufrc
```

When `XDG_CONFIG_HOME` is not set, the usual Linux location is:

```text
~/.config/ffuf/ffufrc
```

FFUF also supports a legacy configuration location:

```text
~/.ffufrc
```

The exact configuration location can depend on the operating system and environment.

### 3.1 Configuration Directory

A typical Linux configuration structure may look like this:

```text
~/.config/
└── ffuf/
    ├── ffufrc
    └── scraper/
        └── ...
```

The configuration directory provides a central location for reusable FFUF settings and supporting files.

## 4. Understanding Configuration Values

Configuration files allow supported FFUF options to be stored outside the command line.

This can reduce the number of arguments required when starting a scan.

Common configuration categories include:

| Category | Example settings |
|---|---|
| Execution | Thread count and timeout |
| Matching | HTTP status codes |
| Filtering | Response size and word count |
| Output | Output format |
| Networking | Proxy configuration |
| Input | Wordlist-related settings |

The exact fields and accepted syntax must follow the configuration format supported by the installed FFUF release.

Do not assume that every command-line option can be represented in the configuration file.

## 5. Creating a Configuration File

Create the FFUF configuration directory if it does not exist:

```bash
mkdir -p ~/.config/ffuf
```

Create the configuration file:

```bash
nano ~/.config/ffuf/ffufrc
```

The file must follow the format expected by FFUF.

A configuration file should be based on the documented structure of the installed version.

### 5.1 Verify Configuration Syntax

Before relying on a custom configuration:

1. Check the official FFUF documentation.
2. Inspect the installed release's configuration implementation.
3. Verify supported fields.
4. Test the configuration against a local lab target.
5. Compare the resulting behavior with an explicit command-line configuration.

An incorrectly structured configuration file may prevent FFUF from starting or may fail to apply the expected settings.

## 6. Understanding Configuration Locations

FFUF supports different configuration locations.

| Location | Purpose |
|---|---|
| `$XDG_CONFIG_HOME/ffuf/ffufrc` | XDG-based configuration |
| `~/.config/ffuf/ffufrc` | Common Linux default |
| `~/.ffufrc` | Legacy configuration location |

### 6.1 XDG_CONFIG_HOME

The `XDG_CONFIG_HOME` environment variable defines the user's configuration directory.

Inspect its current value:

```bash
echo "$XDG_CONFIG_HOME"
```

If the variable is empty, applications following the XDG convention commonly use:

```text
~/.config
```

### 6.2 Using a Custom Configuration Directory

You can define a different configuration directory for your environment.

Example:

```bash
export XDG_CONFIG_HOME="$HOME/.config"
```

This sets the configuration directory for processes started from the current shell and its child processes.

For permanent changes, configure the variable in the appropriate shell startup file.

## 7. Command-Line Options and Configuration

A reusable configuration does not eliminate the need for command-line options.

The command line remains useful for values that change between scans.

For example:

- Target URL.
- Wordlist.
- Specific FUZZ positions.
- Temporary matcher settings.
- One-time output destinations.

A practical workflow separates stable settings from operation-specific values.

### 7.1 Stable Settings

Examples of settings that may remain consistent:

- Preferred thread count.
- Standard timeout.
- Default output preferences.

### 7.2 Operation-Specific Settings

Examples:

- Target URL.
- Wordlist.
- HTTP method.
- Request body.
- Specific headers.
- Temporary filtering conditions.

This separation makes commands easier to understand and maintain.

## 8. Environment Variables

Environment variables provide configuration values to processes through the operating system.

FFUF interacts with environment variables for certain behaviors and configuration paths.

For example:

```bash
echo "$HOME"
```

Displays the current user's home directory.

```bash
echo "$XDG_CONFIG_HOME"
```

Displays the configured XDG configuration directory.

### 8.1 Why Environment Variables Matter

Environment variables are useful for:

- Defining configuration directories.
- Managing shell environments.
- Supporting repeatable execution.
- Configuring automation environments.
- Separating machine-specific paths from reusable commands.

### 8.2 FFUF Input Environment

FFUF also uses an environment variable in custom input-provider workflows.

The `FFUF_NUM` variable represents the current input position when using `-input-cmd`.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -input-cmd 'printf "item-%s\n" "$FFUF_NUM"' \
  -input-num 5
```

This connects configuration and environment concepts with the custom input-provider functionality covered in Lesson 31.

## 9. Configuration and Reproducibility

Reproducibility means being able to repeat a testing operation with the same relevant settings.

A reproducible FFUF workflow should document:

- FFUF version.
- Operating system.
- Target environment.
- Input wordlist.
- Command-line arguments.
- Configuration file.
- Environment variables.
- Output format.

### 9.1 Why Reproducibility Matters

Suppose two testers execute what appears to be the same FFUF command.

However, one tester has a custom configuration file and the other does not.

Their results may differ because of the additional settings.

Documenting configuration helps explain these differences.

### 9.2 Configuration Documentation

A project can maintain a configuration record:

```text
FFUF Version:
Operating System:
Configuration Location:
Wordlist:
Target:
Threads:
Timeout:
Matcher:
Filter:
Output Format:
```

This makes testing operations easier to review and repeat.

## 10. Managing Multiple Environments

Different testing environments may require different settings.

For example:

| Environment | Configuration purpose |
|---|---|
| Local lab | Controlled learning and experimentation |
| Development | Testing application changes |
| Staging | Validating pre-production behavior |
| Production assessment | Authorized, carefully controlled testing |

Do not assume that a configuration suitable for a local lab is appropriate for another environment.

### 10.1 Separate Environment Settings

A useful approach is to maintain separate configuration documentation for each environment.

Example:

```text
ffuf-project/
├── configs/
│   ├── local-lab.md
│   ├── development.md
│   └── staging.md
├── wordlists/
├── results/
└── README.md
```

This example represents a project organization strategy, not a mandatory FFUF directory structure.

### 10.2 Avoid Configuration Confusion

When switching environments:

1. Verify the target.
2. Verify the active configuration.
3. Verify the wordlist.
4. Check request rate and concurrency.
5. Confirm the output destination.
6. Review authorization and testing scope.

## 11. Configuration Security

Configuration files may contain sensitive values.

For example:

- Proxy credentials.
- Authentication headers.
- API tokens.
- Custom request data.
- Internal hostnames.

### 11.1 Protect Sensitive Configuration

Avoid committing real credentials to public repositories.

Use synthetic lab credentials in educational examples.

### 11.2 File Permissions

On Linux, restrict access to personal configuration files when they contain sensitive information.

Example:

```bash
chmod 600 ~/.config/ffuf/ffufrc
```

This gives the file owner read and write access while removing permissions for other users.

### 11.3 Shared Configurations

When sharing configurations:

- Remove credentials.
- Remove private target information.
- Document required environment variables.
- Explain version requirements.
- Include safe default values.

## 12. Troubleshooting Configuration Problems

| Problem | Possible explanation |
|---|---|
| Configuration is not applied | Incorrect file location |
| FFUF fails to start | Invalid configuration syntax |
| Unexpected scan behavior | Additional settings are active |
| Different results between machines | Different FFUF versions or configurations |
| Custom paths are not found | Incorrect environment variables |
| Sensitive values appear in a repository | Configuration was committed without sanitization |

### 12.1 Verify the Configuration Location

Inspect:

```bash
echo "$XDG_CONFIG_HOME"
```

Then check the relevant configuration directory.

### 12.2 Verify the FFUF Version

Run:

```bash
ffuf -V
```

Different releases may support different options or configuration behavior.

### 12.3 Compare Explicit and Reusable Settings

When debugging:

1. Run a small test with explicit command-line arguments.
2. Run the equivalent test using the configuration file.
3. Compare the output.
4. Identify the setting responsible for the difference.

This makes configuration problems easier to isolate.

## 13. Practical Lab

### Lab Environment

Prepare:

- FFUF.
- Linux or WSL.
- A local HTTP application.
- A small wordlist.
- A terminal.
- A writable configuration directory.

Target:

```text
http://127.0.0.1:8000
```

### Task 1 — Inspect the Configuration Environment

Run:

```bash
echo "$HOME"
echo "$XDG_CONFIG_HOME"
```

Document the returned values.

Questions:

1. What does `HOME` represent?
2. What does `XDG_CONFIG_HOME` represent?
3. What happens when `XDG_CONFIG_HOME` is empty?

### Task 2 — Inspect Existing FFUF Configuration

Check:

```bash
ls -la ~/.config/ffuf/
```

If the directory does not exist, create it:

```bash
mkdir -p ~/.config/ffuf/
```

Document the directory structure.

### Task 3 — Locate the Configuration File

Check whether these files exist:

```text
~/.config/ffuf/ffufrc
~/.ffufrc
```

Document which location is used in your environment.

### Task 4 — Review Supported Configuration Fields

Consult the official FFUF documentation and installed release.

Identify:

- Supported configuration fields.
- Expected file format.
- Configuration loading behavior.
- Supported default settings.

Do not create a configuration based on guessed syntax.

### Task 5 — Create a Reusable Configuration

Create an `ffufrc` file using supported settings from your installed version.

Document every setting and explain why it is included.

### Task 6 — Run a Local Fuzzing Test

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt
```

Record:

- FFUF version.
- Target.
- Wordlist.
- Execution behavior.
- Output.

### Task 7 — Compare Configuration Behavior

Repeat the test using your reusable configuration.

Compare the two executions.

Questions:

1. Which settings were applied automatically?
2. Which settings still needed command-line arguments?
3. Were there any unexpected differences?

### Task 8 — Test a Custom Configuration Directory

Run:

```bash
mkdir -p "$HOME/ffuf-config"
```

Then:

```bash
XDG_CONFIG_HOME="$HOME/ffuf-config" ffuf -V
```

Inspect the environment used by the process.

Document how the custom configuration directory differs from the default location.

### Task 9 — Document the Environment

Create a configuration record containing:

```text
FFUF Version:
Operating System:
HOME:
XDG_CONFIG_HOME:
Configuration File:
Target:
Wordlist:
Execution Settings:
Output Format:
```

### Task 10 — Write a Technical Report

Include:

- Configuration directory.
- Configuration file location.
- Environment variables.
- Supported configuration fields.
- Reusable settings.
- Command-line settings.
- Test results.
- Troubleshooting observations.
- Security considerations.
- Final conclusions.

## 14. Key Takeaways

- FFUF supports reusable configuration through `ffufrc`.
- The common Linux configuration location is `~/.config/ffuf/ffufrc`.
- FFUF also supports the legacy `~/.ffufrc` location.
- `XDG_CONFIG_HOME` influences the configuration directory.
- Configuration can reduce repetitive command-line arguments.
- Command-line options remain useful for scan-specific values.
- Environment variables support configuration and execution workflows.
- `FFUF_NUM` is used by custom input-provider workflows.
- Different FFUF versions and configurations may produce different behavior.
- Reproducibility requires documenting relevant environment details.
- Configuration files should not expose real credentials.
- Always verify configuration syntax against the installed FFUF release.

## 15. Next Lesson

The next lesson explores:

**38 - Advanced FFUF Workflows**

Topics will include:

- Combining multiple fuzzing techniques.
- Building structured discovery workflows.
- Integrating wordlists and request templates.
- Combining matchers and filters.
- Using recursion strategically.
- Integrating proxies and output processing.
- Managing performance and execution limits.
- Building repeatable assessment workflows.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF Official CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir/latest/)
- [FFUF Source Code](https://github.com/ffuf/ffuf)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>