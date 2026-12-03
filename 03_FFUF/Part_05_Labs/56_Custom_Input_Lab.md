# 56 - Custom Input Lab

> **FFUF Master Academy — Part 05: Practical Labs**

## 1. Introduction

FFUF normally reads payloads from wordlists.

However, some testing scenarios require dynamically generated input instead of a static file.

FFUF supports custom input generation through the `-input-cmd` option.

This allows an external command to generate payloads while FFUF is running.

For example, an input command could generate:

- Sequential numbers.
- Dynamically constructed strings.
- Values derived from a local script.
- Test identifiers.
- Application-specific input values.

In this lesson, you will learn how to:

- Understand custom input providers.
- Use `-input-cmd`.
- Configure `-input-num`.
- Understand the `FFUF_NUM` environment variable.
- Generate input with shell commands.
- Use Python scripts as input providers.
- Combine custom input with other FFUF options.
- Analyze dynamically generated payloads.

All exercises use local, controlled targets. Only perform fuzzing against systems you own or have explicit authorization to test.

## 2. Understanding Custom Input

A traditional FFUF scan uses a wordlist:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/query-values.txt
```

FFUF reads each entry from the wordlist and inserts it into the request.

Custom input changes the source of those values.

Conceptual workflow:

```text
External Command
       |
       v
Generated Input
       |
       v
FFUF Input Provider
       |
       v
FUZZ Replacement
       |
       v
HTTP Request
       |
       v
Target Application
```

Instead of reading a predefined file, FFUF executes a command to obtain input values.

## 3. Understanding `-input-cmd`

The option:

```text
-input-cmd
```

specifies a command that generates input values.

General syntax:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -input-cmd "command"
```

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -input-cmd "printf 'admin\nuser\nguest\n'" \
  -input-num 3
```

The command produces three values:

```text
admin
user
guest
```

FFUF uses the generated output as input for the fuzzing operation.

**Important:** A custom input command should generate one intended payload per execution. Do not assume that arbitrary multiline output from one execution will automatically be treated as multiple independent payloads.

## 4. Understanding `-input-num`

The option:

```text
-input-num
```

defines how many input values FFUF should request from the custom input provider.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -input-cmd "printf 'test-value\n'" \
  -input-num 5
```

This configures five input generations.

The input command is executed for the requested iterations.

The number of generated inputs directly affects the number of fuzzing requests, assuming the operation completes normally.

## 5. Understanding `FFUF_NUM`

FFUF provides the environment variable:

```text
FFUF_NUM
```

It represents the current zero-based input position.

For example:

| Input position | `FFUF_NUM` |
|---:|---:|
| First | 0 |
| Second | 1 |
| Third | 2 |
| Fourth | 3 |
| Fifth | 4 |

This value can be used by the external command to generate different payloads for each iteration.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -input-cmd 'printf "test-%s" "$FFUF_NUM"' \
  -input-num 5
```

Conceptual generated values:

```text
test-0
test-1
test-2
test-3
test-4
```

This is useful when you need predictable, sequential input values.

## 6. Generating Numeric Input

A common use case is generating numbers dynamically.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -input-cmd 'printf "%s" "$FFUF_NUM"' \
  -input-num 10
```

Expected input sequence:

```text
0
1
2
3
4
5
6
7
8
9
```

You can also add a prefix:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -input-cmd 'printf "user-%s" "$FFUF_NUM"' \
  -input-num 5
```

Conceptual generated values:

```text
user-0
user-1
user-2
user-3
user-4
```

The command generates each value using the current input position.

## 7. Using Shell Commands

Custom input does not have to come from a Python script.

You can use simple shell commands.

### 7.1 Generating Sequential Values

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -input-cmd 'printf "item-%s" "$FFUF_NUM"' \
  -input-num 8
```

### 7.2 Generating Prefixed Identifiers

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -input-cmd 'printf "academy-%03d" "$FFUF_NUM"' \
  -input-num 5
```

Conceptual output:

```text
academy-000
academy-001
academy-002
academy-003
academy-004
```

### 7.3 Generating a Simple Pattern

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -input-cmd 'printf "test-value-%s" "$FFUF_NUM"' \
  -input-num 10
```

This approach is useful when the input sequence follows a predictable pattern.

## 8. Using Python as a Custom Input Provider

Python can generate more complex input values.

Create:

```text
scripts/generate_inputs.py
```

Contents:

```python
import os

index = int(os.environ.get("FFUF_NUM", "0"))

payload = f"academy-user-{index}"

print(payload, end="")
```

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -input-cmd "python scripts/generate_inputs.py" \
  -input-num 5
```

Conceptual generated values:

```text
academy-user-0
academy-user-1
academy-user-2
academy-user-3
academy-user-4
```

The Python script reads `FFUF_NUM` from its environment.

It then generates one value for the current iteration.

## 9. Generating Different Input Formats

A custom input provider can generate different kinds of values.

### 9.1 Sequential Identifiers

```python
import os

index = int(os.environ.get("FFUF_NUM", "0"))

print(f"id-{index}", end="")
```

### 9.2 Search Terms

```python
import os

terms = [
    "admin",
    "dashboard",
    "reports",
    "settings",
    "profile",
]

index = int(os.environ.get("FFUF_NUM", "0"))

if index < len(terms):
    print(terms[index], end="")
```

Run with:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -input-cmd "python scripts/generate_inputs.py" \
  -input-num 5
```

### 9.3 Structured Values

```python
import os
import json

index = int(os.environ.get("FFUF_NUM", "0"))

payload = {
    "id": index,
    "name": f"academy-user-{index}",
}

print(json.dumps(payload), end="")
```

This generates JSON-formatted input values.

The generated value still needs to be placed into a request context that handles JSON correctly.

## 10. Custom Input and POST Requests

Custom input can also be used in POST request bodies.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=FUZZ&password=academy-test" \
  -input-cmd 'printf "user-%s" "$FFUF_NUM"' \
  -input-num 5
```

Each generated value replaces `FUZZ` in the request body.

This example demonstrates dynamic request construction.

The academy `/login` route does not validate credentials, so it should not be interpreted as a real authentication test.

## 11. Custom Input and Encoders

Custom input can be combined with FFUF's encoding functionality.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -input-cmd 'printf "academy-user-%s" "$FFUF_NUM"' \
  -input-num 5 \
  -enc 'FUZZ:urlencode'
```

Conceptual workflow:

```text
FFUF_NUM
    |
    v
Custom Input Command
    |
    v
Generated Value
    |
    v
URL Encoder
    |
    v
HTTP Request
```

The generated input is transformed before being inserted into the request.

This is useful when dynamically generated values contain characters that require encoding.

## 12. Custom Input and Request Planning

Custom input generation still produces HTTP requests.

Before running a scan, determine the intended input count.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -input-cmd 'printf "test-%s" "$FFUF_NUM"' \
  -input-num 100
```

The configuration requests 100 input generations.

If every generation completes successfully, the operation produces 100 fuzzing requests.

Remember that request count can also be affected by:

- Multiple wordlists.
- Input modes.
- Additional request positions.
- Retries or transport behavior.
- Recursive jobs.

Use small input counts during initial testing.

## 13. Troubleshooting Custom Input

### Problem 1 — Empty Input

If the external command produces no output, FFUF may receive an empty payload.

Check the command independently before using it.

Example:

```bash
printf "test-value"
```

### Problem 2 — Incorrect Environment Variable

Verify that the command uses:

```text
FFUF_NUM
```

The variable is zero-based.

### Problem 3 — Incorrect Input Count

Check the configured `-input-num` value.

### Problem 4 — Shell Compatibility

Shell syntax can differ between environments.

A command that works in Bash may not work identically in another shell.

Use commands supported by the configured input shell.

### Problem 5 — Missing Script

Check that the Python script exists:

```bash
ls scripts/
```

### Problem 6 — Python Environment

Verify Python:

```bash
python --version
```

If your system uses `python3`, adjust the command accordingly.

### Problem 7 — Multiline Output

Design the provider to produce one intended payload per execution.

Do not rely on a single command execution printing multiple lines as a replacement for multiple input iterations.

### Problem 8 — Command Failure

Test the external command independently and check its exit status and output before running FFUF.

A failing provider can result in missing or unusable input values.

## 14. Practical Lab Exercises

### Exercise 1 — Generate Sequential Numbers

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -input-cmd 'printf "%s" "$FFUF_NUM"' \
  -input-num 10
```

Record the generated input sequence.

### Exercise 2 — Generate Prefixed Values

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -input-cmd 'printf "academy-%03d" "$FFUF_NUM"' \
  -input-num 5
```

Explain how the prefix and numeric formatting work.

### Exercise 3 — Create a Python Provider

Create:

```text
scripts/generate_inputs.py
```

Use the Python example from Section 8.

Run it through FFUF.

### Exercise 4 — Generate a Fixed List Dynamically

Create a Python script that selects one value from a predefined list using `FFUF_NUM`.

Use at least five values.

### Exercise 5 — Generate JSON Input

Create a Python provider that generates a JSON object containing:

- An identifier.
- A username.
- A test label.

Run the provider through FFUF.

### Exercise 6 — Use Custom Input in a POST Request

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/login \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=FUZZ&password=academy-test" \
  -input-cmd 'printf "user-%s" "$FFUF_NUM"' \
  -input-num 5
```

Identify the position receiving dynamically generated values.

### Exercise 7 — Combine Custom Input and Encoding

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -input-cmd 'printf "academy user %s" "$FFUF_NUM"' \
  -input-num 5 \
  -enc 'FUZZ:urlencode'
```

Explain the transformation order.

### Exercise 8 — Compare Static and Dynamic Inputs

Run one scan using a wordlist and another using a custom input provider.

Compare:

- Input source.
- Configuration.
- Input count.
- Flexibility.
- Ease of maintenance.

### Exercise 9 — Inspect the Installed Version

Run:

```bash
ffuf -h
```

Find:

- `-input-cmd`
- `-input-num`
- `-input-shell`

Record their descriptions from your installed version.

## 15. Lab Report

Create:

```text
reports/custom-input-lab.md
```

Use this template:

```markdown
# Custom Input Lab Report

## 1. Environment
- Target:
- FFUF version:
- Operating system:
- Shell:

## 2. Input Provider
- Command:
- Input count:
- Input format:

## 3. FFUF_NUM
- First generated value:
- Last generated value:
- Indexing behavior:

## 4. Shell Input Generation
- Command:
- Generated values:
- Observations:

## 5. Python Input Provider
- Script:
- Generated values:
- Environment variable usage:

## 6. Request Configuration
- Target URL:
- HTTP method:
- Fuzzing position:
- Request body:

## 7. Encoding
- Encoder:
- Transformation:
- Result:

## 8. Static vs Dynamic Input
- Static input advantages:
- Dynamic input advantages:
- Differences:

## 9. Troubleshooting
- Problems encountered:
- Solutions:

## 10. Conclusion
- What does -input-cmd do?
- What does -input-num control?
- How does FFUF_NUM work?
- When is a custom provider useful?
```

## 16. Common Mistakes

### Mistake 1 — Forgetting `-input-num`

A custom input provider needs an appropriate input count.

### Mistake 2 — Misunderstanding `FFUF_NUM`

The variable starts at zero, not one.

### Mistake 3 — Generating Multiple Values Per Execution

Design the command to produce one intended payload per execution.

### Mistake 4 — Ignoring Command Output

Verify the provider independently before using it with FFUF.

### Mistake 5 — Using the Wrong Shell Syntax

Check compatibility with the shell used by the input provider.

### Mistake 6 — Forgetting Script Dependencies

Make sure the required interpreter and scripts are available.

### Mistake 7 — Assuming Dynamic Input Is Always Better

Static wordlists are often simpler and easier to reproduce.

### Mistake 8 — Ignoring Request Volume

Dynamic generation does not remove the need to plan and limit request counts.

## 17. Knowledge Check

1. What is a custom input provider?
2. What does `-input-cmd` do?
3. What does `-input-num` control?
4. What is the purpose of `FFUF_NUM`?
5. Is `FFUF_NUM` zero-based or one-based?
6. How can a shell command generate sequential values?
7. How can Python access `FFUF_NUM`?
8. Can custom input be used in POST request bodies?
9. Can custom input be combined with encoders?
10. Why should an input provider generate one intended payload per execution?
11. What are the advantages of dynamic input?
12. When is a static wordlist more appropriate?

## 18. Key Takeaways

- FFUF supports dynamic input generation.
- `-input-cmd` specifies the external command.
- `-input-num` controls the number of requested inputs.
- `FFUF_NUM` provides the current zero-based input position.
- Shell commands can generate sequential values.
- Python scripts can act as custom input providers.
- Custom input works with URL and POST request positions.
- Dynamic input can be combined with encoders.
- Provider output should be tested independently.
- Static wordlists remain useful when reproducibility and simplicity matter.

## 19. Next Lesson

**57 - Authentication and Session Lab**

In the next lesson, you will practice authentication-related request configuration.

You will learn how to:

- Send authorization headers.
- Work with cookies.
- Understand session-based requests.
- Configure client certificates.
- Identify session expiration behavior.
- Use controlled authentication test scenarios.
- Analyze authenticated and unauthenticated responses.

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>