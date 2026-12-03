# 08 - Directory and File Fuzzing

> **FFUF Master Academy — Course 08**

## 1. Introduction

Directory and file fuzzing are among the most common techniques used during web application discovery.

Web applications often contain resources that are not directly linked from their main pages. These resources may include administrative directories, API endpoints, backup files, configuration files, and application-specific pages.

FFUF can systematically test possible paths and filenames by combining a wordlist with a target URL.

In this lesson, we will explore directory discovery, file discovery, extension testing, nested paths, and practical fuzzing workflows.

## 2. Understanding Directory Fuzzing

Directory fuzzing is the process of testing possible directory names against a web server to identify accessible paths.

For example, a web application might contain directories such as:

```text
/admin
/api
/dashboard
/uploads
/images
/backup
```

Some of these directories may not be visible through the application's navigation.

FFUF tests possible directory names by replacing the `FUZZ` keyword with entries from a wordlist.

### 2.1 Basic Directory Fuzzing

The basic command structure is:

```bash
ffuf -w directories.txt -u http://127.0.0.1:8080/FUZZ
```

Where:

| Component | Description |
|---|---|
| `-w directories.txt` | Directory wordlist |
| `-u` | Target URL |
| `FUZZ` | Directory name injection point |

Suppose the wordlist contains:

```text
admin
api
dashboard
uploads
images
```

FFUF generates requests similar to:

```text
http://127.0.0.1:8080/admin
http://127.0.0.1:8080/api
http://127.0.0.1:8080/dashboard
http://127.0.0.1:8080/uploads
http://127.0.0.1:8080/images
```

The server responds to each request, and FFUF displays the results.

### 2.2 Understanding Directory Discovery Results

An example output might look like this:

```text
admin       [Status: 301, Size: 162, Words: 5, Lines: 7]
api         [Status: 200, Size: 1024, Words: 120, Lines: 35]
dashboard   [Status: 403, Size: 153, Words: 4, Lines: 8]
uploads     [Status: 301, Size: 162, Words: 5, Lines: 7]
```

Important response fields:

| Field | Meaning |
|---|---|
| Status | HTTP response status code |
| Size | Response body size in bytes |
| Words | Number of words in the response |
| Lines | Number of lines in the response |

A discovered path does not automatically mean that it contains sensitive information or represents a vulnerability.

Each result should be inspected and interpreted in context.

## 3. Understanding HTTP Status Codes During Discovery

HTTP status codes provide useful information about how the server handles a requested path.

Common responses include:

| Status Code | Meaning | Possible Interpretation |
|---|---|---|
| `200` | OK | Resource returned successfully |
| `301` | Moved Permanently | Resource redirects to another location |
| `302` | Found | Temporary redirect |
| `401` | Unauthorized | Authentication is required |
| `403` | Forbidden | Access is restricted |
| `404` | Not Found | Resource was not found |
| `500` | Internal Server Error | Server encountered an error |

### 3.1 Understanding 200 Responses

A `200 OK` response generally indicates that the server successfully returned a resource.

Example:

```text
api [Status: 200, Size: 1024]
```

This suggests that the requested path returned a successful response.

However, a `200` response alone does not prove that the endpoint is useful or vulnerable.

### 3.2 Understanding 301 and 302 Responses

Redirect responses indicate that the requested resource points to another location.

For example:

```text
admin [Status: 301, Size: 162]
```

The server may redirect:

```text
/admin
```

to:

```text
/admin/
```

FFUF does not follow redirects by default.

The `-r` option enables redirect following:

```bash
ffuf -w directories.txt -u http://127.0.0.1:8080/FUZZ -r
```

### 3.3 Understanding 403 Responses

A `403 Forbidden` response means that the server refuses to authorize access to the requested resource.

Example:

```text
dashboard [Status: 403, Size: 153]
```

This may indicate that the path exists but access is restricted.

However, some applications return `403` responses for nonexistent paths as well. Always compare responses and investigate the application's behavior.

## 4. Understanding File Fuzzing

File fuzzing focuses on discovering individual files instead of directory names.

Web applications may expose resources such as:

```text
index.php
login.php
robots.txt
sitemap.xml
config.php
backup.zip
```

These files may provide useful information about application structure and exposed resources.

### 4.1 Basic File Fuzzing

A basic file discovery command:

```bash
ffuf -w files.txt -u http://127.0.0.1:8080/FUZZ
```

Example wordlist:

```text
index.php
login.php
robots.txt
sitemap.xml
config.php
backup.zip
```

FFUF generates requests such as:

```text
http://127.0.0.1:8080/index.php
http://127.0.0.1:8080/login.php
http://127.0.0.1:8080/robots.txt
http://127.0.0.1:8080/sitemap.xml
http://127.0.0.1:8080/config.php
http://127.0.0.1:8080/backup.zip
```

### 4.2 Fuzzing Files Inside a Directory

File discovery can also target a specific directory.

```bash
ffuf -w files.txt -u http://127.0.0.1:8080/admin/FUZZ
```

Possible requests:

```text
http://127.0.0.1:8080/admin/index.php
http://127.0.0.1:8080/admin/login.php
http://127.0.0.1:8080/admin/config.php
```

This is useful when a directory has already been discovered and you want to investigate its contents.

## 5. Directory and File Fuzzing Together

Directory and file discovery are closely related, but they use different input lists and objectives.

A common workflow is:

1. Discover possible directories.
2. Identify interesting paths.
3. Test files inside those directories.
4. Inspect the returned resources.
5. Record relevant findings.

Example workflow:

```text
          Directory Discovery
                  |
                  v
          +---------------+
          |     /admin    |
          |      /api     |
          |    /uploads   |
          +---------------+
                  |
                  v
          Select Interesting
                Paths
                  |
                  v
            File Discovery
                  |
                  v
          +---------------+
          |   index.php   |
          |   config.php  |
          |   backup.zip  |
          +---------------+
                  |
                  v
          Analyze Responses
```

This approach helps organize discovery instead of testing every possible path without a clear objective.

## 6. Extension Fuzzing

Web applications may use different file extensions for their resources.

For example:

```text
index.php
index.html
index.txt
index.bak
```

Extension fuzzing allows FFUF to test multiple extensions against wordlist entries.

### 6.1 Using the -e Option

The `-e` option accepts a comma-separated list of extensions.

Example:

```bash
ffuf -w wordlist.txt -u http://127.0.0.1:8080/FUZZ -e .php,.html,.txt
```

For a wordlist entry such as:

```text
admin
```

FFUF tests:

```text
admin
admin.php
admin.html
admin.txt
```

The extension expansion applies to the default `FUZZ` keyword.

### 6.2 Practical Extension Discovery

Suppose you want to test common extensions for a web application.

Command:

```bash
ffuf -w names.txt -u http://127.0.0.1:8080/FUZZ -e .php,.html,.bak,.txt
```

Example wordlist:

```text
index
login
config
backup
```

FFUF tests the original entries and their extension variants.

This can help identify files whose extensions are not immediately known.

### 6.3 DirSearch Compatibility Mode

Some wordlists use the `%EXT%` placeholder to indicate where an extension should be inserted.

FFUF supports this format through the `-D` option, used together with `-e`.

Example wordlist:

```text
index%EXT%
admin%EXT%
backup%EXT%
```

Command:

```bash
ffuf -w dirsearch-list.txt -u http://127.0.0.1:8080/FUZZ -D -e .php,.html
```

The `%EXT%` placeholder is replaced with the selected extensions.

This mode is useful when working with wordlists designed for DirSearch-style extension expansion.

## 7. Fuzzing Nested Directories

Web applications frequently organize resources into nested directory structures.

For example:

```text
/admin
/admin/users
/admin/settings
/admin/reports
/api/v1
/api/v2
/uploads/images
/uploads/documents
```

You can test a known directory by placing `FUZZ` after its path.

Example:

```bash
ffuf -w directories.txt -u http://127.0.0.1:8080/admin/FUZZ
```

This tests possible directories inside `/admin`.

Another example:

```bash
ffuf -w directories.txt -u http://127.0.0.1:8080/api/FUZZ
```

This tests possible paths inside `/api`.

The important point is that directory discovery can be performed at different levels of an application's path structure.

## 8. Understanding Recursive Directory Fuzzing

FFUF supports recursive fuzzing, which allows it to discover directories and automatically create additional fuzzing jobs inside them.

Without recursion, the operator usually needs to identify a directory and manually start another scan against that path.

With recursion, FFUF can perform this process automatically.

### 8.1 Basic Recursive Fuzzing

Example:

```bash
ffuf -w directories.txt -u http://127.0.0.1:8080/FUZZ -recursion
```

There are two important requirements:

- The URL must end with `FUZZ`.
- Recursive fuzzing supports the `FUZZ` keyword.

### 8.2 Controlling Recursion Depth

The `-recursion-depth` option controls how many directory levels FFUF should explore.

Example:

```bash
ffuf -w directories.txt -u http://127.0.0.1:8080/FUZZ -recursion -recursion-depth 2
```

This limits recursive discovery to two levels.

Recursive fuzzing can significantly increase the number of requests, so use it carefully and respect the authorized testing scope.

## 9. Analyzing and Filtering Discovery Results

Not every HTTP response represents an interesting discovery.

Applications may return similar responses for nonexistent paths, creating noise in the results.

FFUF provides matchers and filters to help organize this output.

### 9.1 Matching Specific Status Codes

The `-mc` option selects HTTP status codes to display.

Example:

```bash
ffuf -w directories.txt -u http://127.0.0.1:8080/FUZZ -mc 200,301,302,403
```

This displays responses matching the selected status codes.

### 9.2 Filtering Status Codes

The `-fc` option excludes responses with selected status codes.

Example:

```bash
ffuf -w directories.txt -u http://127.0.0.1:8080/FUZZ -fc 404
```

This filters out `404` responses.

### 9.3 Filtering by Response Size

The `-fs` option filters responses based on their body size.

Example:

```bash
ffuf -w directories.txt -u http://127.0.0.1:8080/FUZZ -fs 153
```

This excludes responses with a size of 153 bytes.

This is useful when the application returns identical responses for nonexistent paths.

**Important:** Do not assume that every response with the same status code or size is irrelevant. Compare the response behavior before applying filters.

## 10. Practical Fuzzing Workflow

The following workflow combines the concepts covered in this lesson.

### Step 1 — Discover Directories

```bash
ffuf -w directories.txt -u http://127.0.0.1:8080/FUZZ
```

Identify interesting paths from the results.

### Step 2 — Investigate a Discovered Directory

Suppose `/admin` is identified.

```bash
ffuf -w directories.txt -u http://127.0.0.1:8080/admin/FUZZ
```

Explore possible nested paths.

### Step 3 — Discover Files

```bash
ffuf -w files.txt -u http://127.0.0.1:8080/admin/FUZZ
```

Test possible filenames inside the discovered directory.

### Step 4 — Test File Extensions

```bash
ffuf -w names.txt -u http://127.0.0.1:8080/admin/FUZZ -e .php,.html,.txt,.bak
```

Check different file extension variants.

### Step 5 — Analyze Results

Review:

- HTTP status codes
- Response sizes
- Redirect behavior
- Accessible resources
- Unexpected application responses

Record relevant discoveries for further investigation.

## 11. Common Mistakes

| Mistake | Why It Is a Problem | Solution |
|---|---|---|
| Using a file wordlist for directory discovery | Inputs may not match the objective | Select the appropriate wordlist |
| Ignoring redirect responses | Interesting paths may redirect elsewhere | Inspect redirect behavior |
| Treating every `403` as a confirmed directory | Applications may return generic forbidden responses | Compare with baseline responses |
| Using too many extensions | Creates unnecessary requests | Start with relevant extensions |
| Forgetting the directory path | Tests the wrong application location | Verify the target URL |
| Enabling recursion without limits | Can generate excessive requests | Set an appropriate recursion depth |
| Applying filters without comparison | May hide useful results | Understand normal response behavior first |

## 12. Practical Exercise

Complete the following exercises using a local lab application.

**Exercise 1 — Basic Directory Discovery**

Create a wordlist containing:

```text
admin
api
dashboard
uploads
images
backup
```

Run a directory discovery scan against:

```text
http://127.0.0.1:8080/FUZZ
```

Identify the returned status codes.

**Exercise 2 — Nested Directory Discovery**

Use the same wordlist to investigate:

```text
http://127.0.0.1:8080/admin/FUZZ
```

Compare the results with the first scan.

**Exercise 3 — File Discovery**

Create a file wordlist containing:

```text
index.php
login.php
robots.txt
sitemap.xml
backup.zip
```

Construct an FFUF command that tests these filenames.

**Exercise 4 — Extension Fuzzing**

Create a wordlist containing:

```text
index
admin
backup
```

Use the `-e` option to test:

```text
.php
.html
.txt
.bak
```

**Exercise 5 — Recursive Fuzzing**

Construct a recursive fuzzing command that:

- Uses `directories.txt`.
- Targets the local lab application.
- Enables recursive discovery.
- Limits recursion depth to two.

**Exercise 6 — Response Filtering**

Run a discovery scan and filter out `404` responses.

Compare the filtered output with the original results.

## 13. Key Takeaways

- Directory fuzzing tests possible directory and path names.
- File fuzzing tests possible filenames.
- HTTP status codes help interpret discovery results but do not independently prove that a resource exists.
- The `-e` option expands wordlist entries with selected file extensions.
- The `-D` option supports DirSearch-style `%EXT%` wordlists when used with `-e`.
- Nested directory fuzzing allows deeper application paths to be investigated.
- Recursive fuzzing automatically creates additional directory discovery jobs.
- The `-recursion-depth` option controls recursive scan depth.
- Matchers and filters help reduce irrelevant results.
- Discovery findings should always be verified and documented.

## 14. Next Lesson

**Lesson 09 — Extension Fuzzing**

In the next lesson, we will examine extension fuzzing in greater detail, including extension selection, wordlist expansion, and practical techniques for identifying files with different extensions.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Documentation](https://github.com/ffuf/ffuf/wiki)
- [FFUF Usage Examples](https://github.com/ffuf/ffuf#usage)
- [FFUF Input Methods](https://github.com/ffuf/ffuf/wiki/Input-methods)
- [FFUF Recursion Documentation](https://github.com/ffuf/ffuf/wiki/Recursion)
- [FFUF CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>