# 07 - Wordlists and Payload Basics

> **FFUF Master Academy — Course 07**

## 1. Introduction

Wordlists are one of the most important components of web fuzzing. They define which inputs FFUF will test against a target application.

A fuzzing operation is only as useful as the inputs it uses. A poorly selected wordlist may generate thousands of irrelevant requests, while a carefully selected wordlist can reveal useful resources with fewer requests.

In this lesson, we will examine how wordlists work, understand payloads, explore common wordlist categories, and learn how to select appropriate inputs for different fuzzing scenarios.

## 2. What Is a Wordlist?

A wordlist is a text file containing multiple input values. FFUF reads these values and uses them as payloads during a fuzzing operation.

A basic wordlist might look like this:

```text
admin
login
dashboard
api
backup
```

Each line represents an individual input.

When FFUF processes this file, it replaces the configured keyword with each entry.

Example:

```bash
ffuf -w wordlist.txt -u http://127.0.0.1:8080/FUZZ
```

The request generation process looks like this:

```text
             wordlist.txt
                  |
                  v
          +---------------+
          |     admin     |
          |     login     |
          |   dashboard   |
          |      api      |
          |    backup     |
          +---------------+
                  |
                  v
            FUZZ Replacement
                  |
                  v
          Generated Requests
                  |
        +---------+---------+
        |         |         |
        v         v         v
      /admin    /login   /dashboard
```

FFUF processes the entries and analyzes the HTTP responses returned by the target.

## 3. What Is a Payload?

A payload is an individual input value sent to the target during fuzzing.

For example, consider this wordlist:

```text
admin
login
dashboard
```

Each entry becomes a payload:

| Wordlist Entry | Payload |
|---|---|
| `admin` | `admin` |
| `login` | `login` |
| `dashboard` | `dashboard` |

The terms are closely related, but they describe different concepts:

| Term | Meaning |
|---|---|
| Wordlist | Collection of input values |
| Payload | Individual value used in a request |
| FUZZ | Keyword identifying where an input is inserted |
| Fuzzing | Process of sending different inputs and analyzing responses |

A wordlist provides the inputs, while payloads are the individual values FFUF uses during execution.

## 4. Common Wordlist Categories

Different fuzzing objectives require different types of wordlists.

Using a directory wordlist to test usernames, for example, may produce irrelevant results.

The following categories are commonly used during web application assessments.

### 4.1 Directory Wordlists

Directory wordlists contain possible directory and path names.

Example:

```text
admin
api
dashboard
uploads
images
backup
```

Command:

```bash
ffuf -w directories.txt -u http://127.0.0.1:8080/FUZZ
```

**Purpose:**

- Discover hidden directories.
- Identify application sections.
- Find potentially exposed resources.

### 4.2 File Wordlists

File wordlists contain possible filenames.

Example:

```text
index.php
login.php
config.php
robots.txt
sitemap.xml
backup.zip
```

Command:

```bash
ffuf -w files.txt -u http://127.0.0.1:8080/FUZZ
```

**Purpose:**

- Discover accessible files.
- Identify application entry points.
- Find potentially exposed configuration or backup files.

### 4.3 Extension Wordlists

Extension wordlists contain file extensions that can be tested against a known filename.

Example:

```text
php
html
txt
bak
zip
```

Command:

```bash
ffuf -w extensions.txt -u http://127.0.0.1:8080/index.FUZZ
```

Generated requests:

```text
http://127.0.0.1:8080/index.php
http://127.0.0.1:8080/index.html
http://127.0.0.1:8080/index.txt
http://127.0.0.1:8080/index.bak
http://127.0.0.1:8080/index.zip
```

**Purpose:**

- Test alternative file extensions.
- Identify resources with different naming conventions.
- Discover files that may not be visible through ordinary navigation.

### 4.4 Username Wordlists

Username wordlists contain possible account identifiers.

Example:

```text
admin
administrator
manager
developer
support
```

These inputs can be used to test authorized authentication or account-discovery scenarios.

**Purpose:**

- Evaluate username validation behavior.
- Test account-discovery controls.
- Assess authentication workflows in an authorized environment.

### 4.5 Password Wordlists

Password wordlists contain candidate passwords.

Example:

```text
ExamplePassword1!
Welcome123!
TrainingPassword!
```

Password testing can generate a large number of authentication requests.

Only perform this activity against accounts and systems explicitly authorized for testing. Respect account lockout policies and testing limits.

**Purpose:**

- Evaluate password policies.
- Assess authentication defenses.
- Test password-related security controls.

### 4.6 Parameter Wordlists

Parameter wordlists contain possible HTTP parameter names.

Example:

```text
id
user
search
debug
token
redirect
```

Command:

```bash
ffuf -w parameters.txt -u "http://127.0.0.1:8080/search?FUZZ=test"
```

**Purpose:**

- Discover possible parameter names.
- Identify undocumented application inputs.
- Explore application behavior.

## 5. Popular Wordlist Collections

Security researchers often use established wordlist collections instead of creating every list manually.

Two widely used resources are:

### 5.1 SecLists

<text>**SecLists** is a collection of wordlists commonly used in security testing.</text>

Repository:

https://github.com/danielmiessler/SecLists

It includes categories such as:

- Discovery
- Usernames
- Passwords
- Web content
- Fuzzing
- Payloads
- Various security testing data

Example directory structure:

```text
SecLists/
├── Discovery/
│   ├── Web-Content/
│   ├── DNS/
│   └── Infrastructure/
├── Usernames/
├── Passwords/
├── Fuzzing/
└── Payloads/
```

The exact directory structure may change between repository versions.

### 5.2 OneListForAll

<text>**OneListForAll** combines wordlists from different sources into larger collections.</text>

Repository:

https://github.com/six2dez/OneListForAll

It can be useful when a broader discovery list is required.

However, larger wordlists are not automatically better. Their effectiveness depends on the target, the testing objective, and the quality of the entries.

## 6. Choosing the Right Wordlist

Wordlist selection should be based on the objective of the fuzzing operation.

| Objective | Recommended Wordlist |
|---|---|
| Directory discovery | Directory wordlist |
| File discovery | File wordlist |
| Extension testing | Extension wordlist |
| Parameter discovery | Parameter wordlist |
| Username testing | Username wordlist |
| Password policy assessment | Password wordlist |
| Input validation testing | Context-specific payload list |

A useful rule is:

**Choose inputs that match the application behavior you want to investigate.**

For example, if the objective is to discover hidden directories, a directory-oriented wordlist is more appropriate than a password list.

## 7. Wordlist Quality and Preparation

A wordlist does not need to be large to be useful.

Its quality depends on how relevant its entries are to the target.

Several factors should be considered.

### 7.1 Relevance

The entries should match the application's context.

For example, a content management system may contain paths related to administration, themes, plugins, and uploads.

A wordlist containing application-specific paths may be more useful than an unrelated generic list.

### 7.2 Duplicates

Duplicate entries can cause unnecessary requests.

Example:

```text
admin
login
admin
dashboard
login
```

A simplified list would be:

```text
admin
login
dashboard
```

Removing duplicates helps reduce redundant testing.

### 7.3 Empty Lines

Empty lines do not provide meaningful test inputs.

Inspect wordlists before using them, especially when they have been combined from multiple sources.

### 7.4 Comments

Some wordlists contain comments or metadata.

Example:

```text
# Common application paths
admin
login
# Backup locations
backup
```

FFUF provides the `-ic` option to ignore wordlist comments.

```bash
ffuf -w wordlist.txt -u http://127.0.0.1:8080/FUZZ -ic
```

This option skips lines beginning with `#` and removes trailing comments in the supported format.

## 8. Understanding Wordlist Size

The size of a wordlist directly affects the number of inputs FFUF processes.

Consider three example wordlists:

| Wordlist | Number of Entries |
|---|---:|
| small.txt | 100 |
| medium.txt | 5,000 |
| large.txt | 100,000 |

For a single input position, the number of generated requests is approximately equal to the number of usable entries.

For example:

```bash
ffuf -w small.txt -u http://127.0.0.1:8080/FUZZ
```

If `small.txt` contains 100 entries, FFUF processes approximately 100 input values.

When multiple wordlists are combined, the total number of requests depends on the selected operation mode. This will be explored in a later lesson.

### 8.1 Small vs. Large Wordlists

| Characteristic | Small Wordlist | Large Wordlist |
|---|---|---|
| Execution time | Usually shorter | Usually longer |
| Request volume | Lower | Higher |
| Input coverage | More limited | Potentially broader |
| Noise | Easier to manage | Can be higher |
| Best use | Initial testing | Extended discovery |

Start with a focused list and expand when the assessment requires it.

## 9. Creating a Custom Wordlist

You can create your own wordlists using a text editor.

For example, create a file named `custom-directories.txt`:

```text
admin
administrator
dashboard
internal
private
uploads
reports
```

Save the file in your working directory.

Then execute:

```bash
ffuf -w custom-directories.txt -u http://127.0.0.1:8080/FUZZ
```

### 9.1 Creating a Wordlist in Linux

You can create a simple wordlist directly from the terminal:

```bash
cat > custom-directories.txt << 'EOF'
admin
dashboard
internal
private
uploads
reports
EOF
```

Inspect the file:

```bash
cat custom-directories.txt
```

Count its lines:

```bash
wc -l custom-directories.txt
```

### 9.2 Removing Duplicate Entries

On Linux, `sort` and `uniq` can be used to remove duplicate lines:

```bash
sort custom-directories.txt | uniq > unique-directories.txt
```

This creates a new file containing unique, sorted entries.

Note that sorting changes the original entry order.

## 10. Practical Examples

The following examples demonstrate how different wordlists are used with FFUF.

Use a local lab or another explicitly authorized target.

### Example 1 — Directory Discovery

```bash
ffuf -w directories.txt -u http://127.0.0.1:8080/FUZZ
```

**Objective:** Test possible directory names.

### Example 2 — File Discovery

```bash
ffuf -w files.txt -u http://127.0.0.1:8080/FUZZ
```

**Objective:** Test possible filenames.

### Example 3 — Extension Testing

```bash
ffuf -w extensions.txt -u http://127.0.0.1:8080/index.FUZZ
```

**Objective:** Test different extensions for a known filename.

### Example 4 — Parameter Discovery

```bash
ffuf -w parameters.txt -u "http://127.0.0.1:8080/search?FUZZ=test"
```

**Objective:** Discover possible query parameter names.

### Example 5 — Ignoring Wordlist Comments

```bash
ffuf -w wordlist.txt -u http://127.0.0.1:8080/FUZZ -ic
```

**Objective:** Skip supported comments in the wordlist.

## 11. Common Mistakes

| Mistake | Why It Is a Problem | Solution |
|---|---|---|
| Using an unrelated wordlist | Inputs do not match the testing objective | Select a context-specific list |
| Choosing an unnecessarily large list | Generates excessive requests | Start with a focused list |
| Ignoring duplicate entries | Creates redundant requests | Deduplicate the wordlist |
| Using an incorrect file path | FFUF cannot read the input file | Verify the wordlist location |
| Ignoring wordlist quality | Produces irrelevant results | Review and prepare the inputs |
| Confusing wordlists with payloads | Makes the input process harder to understand | Remember that a wordlist contains individual payloads |

## 12. Practical Exercise

Complete the following exercises in your local lab environment.

**Exercise 1 — Create a Wordlist**

Create a file named `directories.txt` containing:

```text
admin
api
dashboard
uploads
backup
```

**Exercise 2 — Inspect the Wordlist**

Use terminal commands to:

1. Display the file contents.
2. Count the number of lines.
3. Identify duplicate entries.

**Exercise 3 — Directory Discovery**

Create an FFUF command that uses `directories.txt` to test paths on:

```text
http://127.0.0.1:8080/FUZZ
```

**Exercise 4 — Extension Testing**

Create a file named `extensions.txt` containing:

```text
php
html
txt
bak
```

Construct an FFUF command that tests these extensions against `index.FUZZ`.

**Exercise 5 — Parameter Discovery**

Create a parameter wordlist containing:

```text
id
user
search
debug
token
```

Construct an FFUF command that tests these names against the `/search` endpoint.

**Exercise 6 — Wordlist Quality**

Create a wordlist with duplicate entries and comments. Then use `-ic` and compare the input file with the cleaned version.

## 13. Key Takeaways

- A wordlist is a collection of input values used during fuzzing.
- A payload is an individual value inserted into a request.
- Different fuzzing objectives require different wordlist categories.
- SecLists and OneListForAll are useful wordlist resources.
- Wordlist quality and relevance are more important than size alone.
- Duplicate entries and irrelevant inputs can create unnecessary requests.
- Custom wordlists can be created and prepared using ordinary text tools.
- FFUF supports the `-ic` option for ignoring supported wordlist comments.

## 14. Next Lesson

**Lesson 08 — Directory and File Fuzzing**

In the next lesson, we will combine the concepts of target URLs, FUZZ keywords, and wordlists to perform directory and file discovery with FFUF.

## References

- [FFUF Official Documentation](https://github.com/ffuf/ffuf/wiki)
- [FFUF Wordlist Documentation](https://github.com/ffuf/ffuf/wiki)
- [SecLists — GitHub Repository](https://github.com/danielmiessler/SecLists)
- [OneListForAll — GitHub Repository](https://github.com/six2dez/OneListForAll)
- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>