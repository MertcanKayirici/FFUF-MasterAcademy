# 11 — Input Options Reference

## 1. Overview

FFUF supports multiple input methods for generating and supplying payloads during fuzzing.

Wordlists are the most common input source, but FFUF also supports:

- Command-generated input
- Sequential and dynamic values
- Custom input shells
- File extension expansion
- DirSearch-compatible wordlist processing
- Wordlist comment handling
- Multiple input providers and keyword assignments

These capabilities allow FFUF to work with both static and dynamically generated payloads.

---

## 2. Input Options Overview

| Option | Description |
|---|---|
| `-w` | Specify a wordlist and optionally assign a keyword. |
| `-input-cmd` | Generate payloads by executing a command. |
| `-input-num` | Specify the number of generated inputs. |
| `-input-shell` | Select the shell used to execute input commands. |
| `-e` | Expand the `FUZZ` keyword with file extensions. |
| `-D` | Enable DirSearch-compatible wordlist processing. |
| `-ic` | Ignore wordlist comments. |
| `-mode` | Select a multi-wordlist operation mode. |

---

## 3. Wordlist Input — `-w`

The `-w` option specifies the wordlist used by FFUF.

Syntax:

```bash
-w WORDLIST
```

Example:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ
```

FFUF reads entries from the supplied file and substitutes them wherever the `FUZZ` keyword appears.

### 3.1 Assigning a Custom Keyword

A wordlist can be assigned to a custom keyword by appending a colon and the keyword name.

Syntax:

```bash
-w WORDLIST:KEYWORD
```

Example:

```bash
ffuf \
  -w wordlist.txt:PATH \
  -u http://127.0.0.1:8000/PATH
```

This maps the wordlist to `PATH` instead of `FUZZ`.

### 3.2 Using Multiple Wordlists

FFUF can accept multiple wordlists.

Example:

```bash
ffuf \
  -w users.txt:USER \
  -w passwords.txt:PASS \
  -u http://127.0.0.1:8000/login?username=USER&password=PASS
```

Multiple input providers can be combined using the operation modes documented in `08_Fuzzing_Modes_Reference.md`.

---

## 4. Command-Generated Input — `-input-cmd`

The `-input-cmd` option allows FFUF to generate payloads by executing an external command.

Syntax:

```bash
-input-cmd 'COMMAND'
```

Unlike a traditional wordlist, the payloads are generated when FFUF requests them.

This is useful for:

- Sequential identifiers
- Dynamically generated values
- Custom payload generators
- Mutators
- Output from other command-line tools
- Script-based input generation

### 4.1 Basic Example

```bash
ffuf \
  -input-cmd 'seq 1 100' \
  -input-num 100 \
  -u http://127.0.0.1:8000/FUZZ
```

The command generates sequential values:

```text
1
2
3
4
...
100
```

FFUF uses these generated values as fuzzing payloads.

### 4.2 Important Behavior

`-input-cmd` overrides `-w`.

For example:

```bash
ffuf \
  -w wordlist.txt \
  -input-cmd 'seq 1 10' \
  -input-num 10 \
  -u http://127.0.0.1:8000/FUZZ
```

The command-generated input takes precedence over the wordlist.

Do not assume that both sources will be combined.

---

## 5. Input Count — `-input-num`

A command does not necessarily have a predefined number of outputs.

FFUF therefore needs to know how many iterations to execute.

The `-input-num` option specifies this number.

Syntax:

```bash
-input-num NUMBER
```

Example:

```bash
ffuf \
  -input-cmd 'seq 1 500' \
  -input-num 500 \
  -u http://127.0.0.1:8000/FUZZ
```

This configures FFUF to execute 500 input iterations.

### 5.1 Default Value

The documented default is:

```text
100
```

However, explicitly specifying the intended count is recommended.

### 5.2 Input Count and Generated Output

The configured count controls how many times FFUF requests input from the command.

It does not guarantee that the command successfully produces a non-empty payload on every iteration.

For example, if a generator fails during one iteration, FFUF may still proceed with an empty payload.

Always test the generator independently before using it in a scan.

---

## 6. Dynamic Input with `FFUF_NUM`

FFUF provides an environment variable named `FFUF_NUM` to the input command.

It contains the current input position.

The value is zero-based.

Example:

```bash
ffuf \
  -input-cmd 'echo id-$FFUF_NUM' \
  -input-num 5 \
  -u http://127.0.0.1:8000/FUZZ
```

Generated payloads:

| Iteration | `FFUF_NUM` | Generated payload |
|---:|---:|---|
| 1 | `0` | `id-0` |
| 2 | `1` | `id-1` |
| 3 | `2` | `id-2` |
| 4 | `3` | `id-3` |
| 5 | `4` | `id-4` |

### 6.1 Sequential Identifiers

```bash
ffuf \
  -input-cmd 'echo user-$FFUF_NUM' \
  -input-num 100 \
  -u http://127.0.0.1:8000/users/FUZZ
```

This produces values such as:

```text
user-0
user-1
user-2
user-3
```

### 6.2 Deterministic Payload Generation

`FFUF_NUM` can also be used as a seed for a payload generator.

Example:

```bash
ffuf \
  -input-cmd 'radamsa --seed $FFUF_NUM example.json' \
  -input-num 100 \
  -H 'Content-Type: application/json' \
  -X POST \
  -d 'FUZZ' \
  -u http://127.0.0.1:8000/api/search
```

In this example, Radamsa receives a different seed for each iteration.

The generated payload is inserted into the request body.

**Note:** The example requires Radamsa to be installed separately. It is an illustration of command-generated input, not a built-in FFUF feature.

---

## 7. Input Shell — `-input-shell`

The `-input-shell` option selects the shell used to execute the command supplied through `-input-cmd`.

Syntax:

```bash
-input-shell SHELL
```

By default, FFUF uses:

| Operating system | Default command shell |
|---|---|
| Unix-like systems | `/bin/sh -c` |
| Windows | `cmd /C` |

### 7.1 Using a Different Unix Shell

Example:

```bash
ffuf \
  -input-cmd 'seq 1 100' \
  -input-num 100 \
  -input-shell /bin/zsh \
  -u http://127.0.0.1:8000/FUZZ
```

### 7.2 Why Change the Shell?

A different shell may be necessary when:

- The generator uses shell-specific syntax.
- Environment variable handling differs.
- A script requires a particular shell.
- The default shell does not support the required command syntax.

The selected shell must exist on the system.

### 7.3 Shell Compatibility

Commands that work in Bash may not work in `/bin/sh`.

Likewise, Unix shell syntax should not be assumed to work in Windows `cmd`.

Test the command using the same shell that FFUF will use.

---

## 8. File Extension Expansion — `-e`

The `-e` option expands wordlist entries by appending specified file extensions.

Syntax:

```bash
-e .EXT1,.EXT2
```

Example:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.bak
```

Suppose the wordlist contains:

```text
admin
config
login
```

The extension expansion produces entries equivalent to:

```text
admin
admin.php
admin.html
admin.bak

config
config.php
config.html
config.bak

login
login.php
login.html
login.bak
```

### 8.1 Extension Syntax

Extensions are provided as a comma-separated list.

Example:

```bash
-e .php,.asp,.aspx,.html
```

Include the leading dot when specifying conventional file extensions.

### 8.2 Request Expansion

For a wordlist containing `N` entries and `E` extensions, the resulting input count is generally:

\[
N \times (E + 1)
\]

The additional `1` represents the original wordlist entry without an extension.

For example:

- 100 original entries
- 3 extensions

Total expanded inputs:

\[
100 \times (3 + 1) = 400
\]

This increases the number of requests FFUF may generate.

### 8.3 Important Limitation

Extension expansion applies to the default `FUZZ` keyword.

When using custom keywords, place the required extension variants directly in the wordlist.

---

## 9. DirSearch Compatibility Mode — `-D`

The `-D` option enables DirSearch-compatible wordlist processing.

It is used together with `-e`.

Some DirSearch wordlists contain a special placeholder:

```text
%EXT%
```

FFUF can replace this placeholder with the extensions specified through `-e`.

### 9.1 Example Wordlist

Suppose `dirsearch.txt` contains:

```text
index%EXT%
login%EXT%
admin%EXT%
robots.txt
```

### 9.2 Command

```bash
ffuf \
  -w dirsearch.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -D \
  -e .php,.html
```

### 9.3 Resulting Inputs

The entries are expanded conceptually as follows:

```text
index.php
index.html
login.php
login.html
admin.php
admin.html
robots.txt
```

Entries without `%EXT%` are used as-is.

### 9.4 Case Handling

The `%EXT%` placeholder is recognized without case sensitivity.

For example:

```text
index%EXT%
index%ext%
index%Ext%
```

### 9.5 Difference Between `-e` and `-D`

| Option | Behavior |
|---|---|
| `-e` | Appends extensions to wordlist entries for `FUZZ`. |
| `-D` | Replaces `%EXT%` placeholders in DirSearch-style wordlists when used with `-e`. |

Use `-D` when working with wordlists that already contain `%EXT%` placeholders.

---

## 10. Ignore Wordlist Comments — `-ic`

The `-ic` option tells FFUF to ignore comments in wordlists.

Syntax:

```bash
-ic
```

This is useful when wordlists contain comments or metadata.

### 10.1 Example Wordlist

```text
# Administrative paths
admin
dashboard

# API endpoints
api
login # authentication page
```

### 10.2 Command

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ic
```

### 10.3 Processing Behavior

With `-ic` enabled:

- Lines beginning with `#` are discarded.
- Trailing comments beginning with ` #` are removed.
- The remaining payload is used as input.

Conceptual result:

```text
admin
dashboard
api
login
```

### 10.4 When to Use It

Use `-ic` when:

- Wordlists contain explanatory comments.
- You maintain custom wordlists with metadata.
- You reuse wordlists containing annotated entries.
- You want to avoid sending comment text as payloads.

---

## 11. Combining Input Options

Input options can be combined when their behaviors are compatible.

### 11.1 Wordlist with Extension Expansion

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.bak
```

**Purpose:** Test original wordlist entries and their extension variants.

### 11.2 DirSearch Wordlist with Comment Handling

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -D \
  -e .php,.html \
  -ic
```

**Purpose:** Process DirSearch-style extension placeholders while ignoring wordlist comments.

### 11.3 Generated Sequential Inputs

```bash
ffuf \
  -input-cmd 'seq 1000 1100' \
  -input-num 101 \
  -u http://127.0.0.1:8000/api/users/FUZZ
```

**Purpose:** Generate sequential identifiers without creating a separate wordlist file.

### 11.4 Custom Keyword with Generated Inputs

```bash
ffuf \
  -input-cmd 'echo user-$FFUF_NUM' \
  -input-num 50:USER \
  -u http://127.0.0.1:8000/api/users/USER
```

**Purpose:** Assign generated values to a custom keyword.

---

## 12. Input Generation Errors

Command-generated input introduces additional failure possibilities.

### 12.1 Empty Payloads

If the input command fails during an iteration, FFUF uses an empty payload for that request rather than automatically stopping the entire run.

Possible causes:

- Command does not exist.
- Script exits with an error.
- Required executable is missing.
- Invalid shell syntax.
- File permissions prevent execution.

**Recommended approach:**

Test the generator independently before running FFUF.

### 12.2 Incorrect Input Count

If `-input-num` is smaller than the number of values your command could generate, FFUF will only request the configured number of iterations.

If the configured count is larger than the generator's available output, later iterations may produce empty payloads.

Use a generator that reliably produces one payload per requested iteration.

### 12.3 Shell Syntax Errors

A command may work in one shell but fail in another.

Check:

- Variable expansion syntax.
- Quoting.
- Command availability.
- Shell-specific operators.
- File permissions.

### 12.4 Incorrect Keyword Assignment

If a custom keyword is assigned, the same keyword must appear in the target request.

Example:

```bash
-input-cmd 'seq 1 10':ID
```

Correct URL:

```text
http://127.0.0.1:8000/users/ID
```

Incorrect URL:

```text
http://127.0.0.1:8000/users/FUZZ
```

---

## 13. Security Considerations

`-input-cmd` executes external commands through a shell.

This introduces risks beyond ordinary wordlist input.

### 13.1 Command Execution

Only use commands and scripts that you understand and trust.

Avoid blindly copying generators from unknown sources.

### 13.2 Shell Injection

Do not place untrusted user-controlled content into shell commands without appropriate handling.

Shell metacharacters can change how commands are interpreted.

### 13.3 External Tool Dependencies

A command may depend on:

- Python
- Go
- Radamsa
- Custom scripts
- Environment variables
- External files

Ensure dependencies are installed and accessible before execution.

### 13.4 Resource Consumption

A generator that performs expensive computation for every iteration can slow down the scan.

For large workloads, pre-generating payloads into a file may be more efficient than invoking an expensive generator repeatedly.

---

## 14. Practical Examples

All examples below target the local FFUF training environment.

### Example 1 — Basic Wordlist

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

**Objective:** Use a static wordlist for directory discovery.

### Example 2 — Extension Expansion

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.bak
```

**Objective:** Expand each wordlist entry with common file extensions.

### Example 3 — Ignore Comments

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ic
```

**Objective:** Skip comments in the wordlist.

### Example 4 — Generate Sequential Inputs

```bash
ffuf \
  -input-cmd 'seq 1 20' \
  -input-num 20 \
  -u http://127.0.0.1:8000/api/users/FUZZ
```

**Objective:** Generate 20 sequential input values.

### Example 5 — Generate Dynamic Identifiers

```bash
ffuf \
  -input-cmd 'echo item-$FFUF_NUM' \
  -input-num 20 \
  -u http://127.0.0.1:8000/api/products/FUZZ
```

**Objective:** Use the iteration index to create unique payloads.

### Example 6 — Assign a Custom Keyword

```bash
ffuf \
  -input-cmd 'seq 1 10':ID \
  -u http://127.0.0.1:8000/api/users/ID
```

**Objective:** Generate inputs for a custom `ID` keyword.

### Example 7 — DirSearch Compatibility

Create a wordlist named `dirsearch.txt`:

```text
index%EXT%
login%EXT%
admin%EXT%
robots.txt
```

Run:

```bash
ffuf \
  -w dirsearch.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -D \
  -e .php,.html
```

**Objective:** Replace `%EXT%` with the supplied extensions.

---

## 15. Quick Reference

| Option | Syntax | Purpose |
|---|---|---|
| `-w` | `-w wordlist.txt` | Load a wordlist |
| `-w` | `-w list.txt:KEY` | Assign a custom keyword |
| `-input-cmd` | `-input-cmd 'COMMAND'` | Generate inputs from a command |
| `-input-num` | `-input-num 100` | Set the number of input iterations |
| `-input-shell` | `-input-shell /bin/zsh` | Select the command shell |
| `-e` | `-e .php,.html` | Expand file extensions |
| `-D` | `-D` | Enable DirSearch compatibility |
| `-ic` | `-ic` | Ignore wordlist comments |
| `-mode` | `-mode clusterbomb` | Select a multi-wordlist mode |

### Input Command Behavior

| Behavior | Description |
|---|---|
| `-input-cmd` | Overrides `-w` |
| `FFUF_NUM` | Zero-based input position |
| `-input-num` | Controls iteration count |
| Command failure | Produces an empty payload for that iteration |
| Default shell | `/bin/sh -c` on Unix; `cmd /C` on Windows |
| Default input count | 100 |

---

## 16. Related References

| File | Description |
|---|---|
| `01_FFUF_Commands.md` | General command reference. |
| `02_FFUF_CLI_Flags.md` | Complete CLI options. |
| `03_FUZZ_Keyword_Reference.md` | Keyword placement and substitution. |
| `04_Wordlist_Reference.md` | Wordlist creation and management. |
| `08_Fuzzing_Modes_Reference.md` | Multiple input and fuzzing modes. |
| `09_Encoders_Reference.md` | Payload encoding and transformation. |
| `10_Recursive_Fuzzing_Reference.md` | Recursive directory discovery. |

---

## 17. Official Resources

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Wiki — Input Methods](https://github.com/ffuf/ffuf/wiki/Input-methods)
- [FFUF Wiki — CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Command Input Implementation](https://github.com/ffuf/ffuf/blob/master/pkg/input/command.go)
- [FFUF Options Parser](https://github.com/ffuf/ffuf/blob/master/pkg/ffuf/optionsparser.go)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Input Options Reference<br>
  Learn • Practice • Understand
</p>