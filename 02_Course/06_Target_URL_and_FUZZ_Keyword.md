# 06 - Target URL and FUZZ Keyword

> **FFUF Master Academy — Course 06**

## 1. Introduction

Every FFUF scan needs a target request and at least one input source. The target URL defines where FFUF sends HTTP requests, while the `FUZZ` keyword identifies the location where input values are inserted.

Understanding these two elements is essential because FFUF does not automatically decide which part of a URL should be tested. The operator must explicitly define the target and the injection point.

In this lesson, we will examine URL structure, the purpose of the `FUZZ` keyword, and how to place it in different parts of a target URL.

## 2. Understanding the Target URL

The target URL is the address that FFUF sends its HTTP requests to.

A basic FFUF command uses the `-u` option to specify this address.

```bash
ffuf -w wordlist.txt -u https://example.com/FUZZ
```

In this command:

| Component | Description |
|---|---|
| `ffuf` | Starts the FFUF application |
| `-w wordlist.txt` | Defines the input wordlist |
| `-u` | Specifies the target URL |
| `https://example.com/FUZZ` | Defines the target and injection point |

The target URL can contain several components:

```text
https://example.com:443/admin/users?id=10
```

| Component | Example | Description |
|---|---|---|
| Scheme | `https://` | Communication protocol |
| Host | `example.com` | Target hostname |
| Port | `443` | Network service port |
| Path | `/admin/users` | Requested resource path |
| Query string | `?id=10` | Parameters sent with the request |

FFUF can replace a keyword in the URL with values from a wordlist, allowing different paths or parameter values to be tested.

## 3. Understanding the FUZZ Keyword

`FUZZ` is FFUF's default keyword for identifying where input values should be inserted.

When FFUF processes a wordlist, it replaces the `FUZZ` keyword with each entry and sends the resulting request.

For example:

```bash
ffuf -w wordlist.txt -u https://example.com/FUZZ
```

Suppose the wordlist contains:

```text
admin
login
dashboard
backup
```

FFUF generates requests similar to:

```text
https://example.com/admin
https://example.com/login
https://example.com/dashboard
https://example.com/backup
```

The replacement process can be represented as:

```text
             wordlist.txt
                  |
                  v
             +---------+
             |  admin  |
             |  login  |
             |dashboard|
             |  backup |
             +---------+
                  |
                  v
        https://example.com/FUZZ
                  |
                  v
             +---------+
             | Replace |
             |  FUZZ   |
             +---------+
                  |
                  v
        Generated HTTP Requests
                  |
        +---------+---------+
        |         |         |
        v         v         v
      /admin    /login   /dashboard
```

Each generated request is sent to the target, and FFUF analyzes the responses.

## 4. Placing FUZZ in the URL Path

One of the most common uses of FFUF is discovering directories and files.

The `FUZZ` keyword is placed inside the URL path.

### 4.1 Directory Discovery

Example:

```bash
ffuf -w directories.txt -u https://example.com/FUZZ
```

If the wordlist contains:

```text
admin
api
images
uploads
dashboard
```

FFUF tests paths such as:

```text
https://example.com/admin
https://example.com/api
https://example.com/images
https://example.com/uploads
https://example.com/dashboard
```

### 4.2 Discovering Directories Inside Another Path

The keyword does not have to appear immediately after the domain.

```bash
ffuf -w directories.txt -u https://example.com/portal/FUZZ
```

Generated requests:

```text
https://example.com/portal/admin
https://example.com/portal/api
https://example.com/portal/uploads
```

This approach is useful when testing a known application area.

### 4.3 File Discovery

The same technique can be used to discover files.

```bash
ffuf -w files.txt -u https://example.com/FUZZ
```

Example wordlist:

```text
index.php
login.php
config.php
robots.txt
backup.zip
```

Generated requests:

```text
https://example.com/index.php
https://example.com/login.php
https://example.com/config.php
https://example.com/robots.txt
https://example.com/backup.zip
```

The difference between directory and file discovery is primarily the content of the wordlist and the paths being tested.

## 5. Placing FUZZ in Query Parameters

A URL can contain query parameters that influence application behavior.

Example:

```text
https://example.com/search.php?q=admin
```

The query parameter is `q`, and its current value is `admin`.

FFUF can replace the parameter value by placing `FUZZ` in that position.

```bash
ffuf -w search-terms.txt -u "https://example.com/search.php?q=FUZZ"
```

Example wordlist:

```text
admin
user
product
test
```

Generated requests:

```text
https://example.com/search.php?q=admin
https://example.com/search.php?q=user
https://example.com/search.php?q=product
https://example.com/search.php?q=test
```

This technique is called **parameter value fuzzing**.

### 5.1 Fuzzing Parameter Names

FFUF can also test different parameter names.

```bash
ffuf -w parameters.txt -u "https://example.com/search.php?FUZZ=test"
```

Example wordlist:

```text
id
user
search
debug
token
```

Generated requests:

```text
https://example.com/search.php?id=test
https://example.com/search.php?user=test
https://example.com/search.php?search=test
https://example.com/search.php?debug=test
```

This technique is called **parameter name fuzzing**.

The important distinction is:

| Technique | FUZZ Position | Purpose |
|---|---|---|
| Parameter name fuzzing | Parameter name | Discover possible parameter names |
| Parameter value fuzzing | Parameter value | Test possible values of a known parameter |

## 6. Placing FUZZ in Different URL Components

The `FUZZ` keyword can be placed in different parts of a URL, depending on what you want to test.

### 6.1 Hostname Fuzzing

A hostname can be tested by placing `FUZZ` inside the hostname.

```bash
ffuf -w hosts.txt -u https://FUZZ.example.com/
```

For example:

```text
admin.example.com
dev.example.com
staging.example.com
api.example.com
```

This approach tests possible subdomain names.

However, hostname fuzzing and virtual host discovery are related but different techniques. Virtual host discovery commonly places the keyword in the HTTP `Host` header instead.

### 6.2 Port Fuzzing

A numeric wordlist can be placed in the port position.

```bash
ffuf -w ports.txt -u https://example.com:FUZZ/
```

Example wordlist:

```text
443
8443
9443
10443
```

This creates requests using different port values.

Port fuzzing with FFUF should not be confused with a dedicated network port scanner. FFUF is primarily an HTTP web fuzzer, and each tested port must support the expected HTTP or HTTPS communication.

### 6.3 Path and Query Combination

A URL can contain multiple components, but a single wordlist can be used to replace the same keyword wherever it appears.

For example:

```bash
ffuf -w wordlist.txt -u "https://example.com/FUZZ?next=/FUZZ"
```

If the current input is `admin`, the generated URL becomes:

```text
https://example.com/admin?next=/admin
```

The same keyword is replaced in both locations.

This is useful when the same input needs to appear in multiple parts of a request.

## 7. Using Custom FUZZ Keywords

The default keyword is `FUZZ`, but FFUF also supports custom keyword names.

A custom keyword is useful when working with multiple wordlists or when a more descriptive name improves readability.

The syntax is:

```text
-w wordlist.txt:KEYWORD
```

Example:

```bash
ffuf -w directories.txt:DIR -u https://example.com/DIR
```

Here:

- `directories.txt` is the input wordlist.
- `DIR` is the custom keyword.
- FFUF replaces `DIR` with each wordlist entry.

A custom keyword does not change the fuzzing process. It only changes the identifier used to locate the input position.

## 8. Multiple FUZZ Locations

A single keyword can be used more than once in the same HTTP request.

Example:

```bash
ffuf -w wordlist.txt -u "https://example.com/FUZZ/profile/FUZZ"
```

If the current payload is `admin`, FFUF generates:

```text
https://example.com/admin/profile/admin
```

Both occurrences are replaced with the same input value.

This behavior is useful when an application uses the same value in multiple URL locations.

For independent values, separate wordlists and custom keywords can be used. That topic will be covered in a later lesson.

## 9. Important URL Considerations

Before starting a fuzzing operation, several URL details should be considered.

| Consideration | Explanation |
|---|---|
| URL scheme | Use the correct `http://` or `https://` scheme |
| Hostname | Verify that the target hostname is correct |
| Port | Include a non-default port when necessary |
| Path | Place the keyword in the intended path position |
| Query string | Use the correct parameter name and value position |
| URL encoding | Special characters may require encoding |
| Quotation marks | Quoting URLs helps protect special characters from shell interpretation |
| Authorization | Only test systems you own or have explicit permission to assess |

### 9.1 URL Encoding

Some characters have special meanings inside URLs.

For example:

```text
?  &  =  #  /
```

These characters are used to separate URL components.

When a payload contains special characters, URL encoding may be necessary to ensure that the server receives the intended value.

FFUF normally handles URI encoding. The `-raw` option disables automatic URI encoding, so it should only be used when raw URI behavior is specifically required.

### 9.2 Quoting URLs

Consider this command:

```bash
ffuf -w wordlist.txt -u "https://example.com/search?q=FUZZ&category=users"
```

The quotation marks protect the URL from shell interpretation, particularly when it contains characters such as `&`.

This is a useful habit when constructing more complex commands.

## 10. Practical Examples

The following examples demonstrate different URL structures and keyword positions.

Use only an authorized lab environment for practical testing.

### Example 1 — Basic Path Fuzzing

```bash
ffuf -w directories.txt -u http://127.0.0.1:8080/FUZZ
```

**Objective:** Discover possible directories on a local lab application.

### Example 2 — Nested Path Fuzzing

```bash
ffuf -w directories.txt -u http://127.0.0.1:8080/admin/FUZZ
```

**Objective:** Test possible paths inside the `/admin/` area.

### Example 3 — Parameter Name Fuzzing

```bash
ffuf -w parameters.txt -u "http://127.0.0.1:8080/search?FUZZ=test"
```

**Objective:** Identify possible query parameter names.

### Example 4 — Parameter Value Fuzzing

```bash
ffuf -w values.txt -u "http://127.0.0.1:8080/search?query=FUZZ"
```

**Objective:** Test different values for the `query` parameter.

### Example 5 — Custom Keyword

```bash
ffuf -w directories.txt:DIR -u http://127.0.0.1:8080/DIR
```

**Objective:** Use a custom keyword instead of the default `FUZZ`.

## 11. Common Mistakes

| Mistake | Why It Is a Problem | Solution |
|---|---|---|
| Forgetting `FUZZ` | FFUF has no defined input position | Add a keyword to the request |
| Incorrect URL scheme | The target may not accept the selected protocol | Verify HTTP or HTTPS |
| Incorrect parameter position | The wrong part of the URL is tested | Check the query string structure |
| Using a custom keyword without defining it | FFUF cannot associate the input with the intended location | Define it in the wordlist argument |
| Confusing parameter names with values | The wrong fuzzing technique is applied | Identify the intended injection position |
| Ignoring URL encoding | Special characters may change the request structure | Understand encoding behavior |
| Forgetting quotation marks | Shell characters may be interpreted unexpectedly | Quote complex URLs |

## 12. Practical Exercise

Complete the following exercises in your own local lab environment.

**Exercise 1 — Basic URL Structure**

Given the following URL:

```text
https://example.com:8443/admin/users?id=10
```

Identify:

1. Scheme
2. Hostname
3. Port
4. Path
5. Query parameter
6. Query value

**Exercise 2 — Directory Discovery**

Create a command that:

- Uses `directories.txt`.
- Targets `http://127.0.0.1:8080`.
- Tests paths using the default `FUZZ` keyword.

**Exercise 3 — Parameter Name Fuzzing**

Create a command that:

- Uses `parameters.txt`.
- Targets `/search`.
- Tests different parameter names.
- Uses `test` as the parameter value.

**Exercise 4 — Parameter Value Fuzzing**

Create a command that:

- Uses `values.txt`.
- Targets `/search`.
- Tests different values for the `query` parameter.

**Exercise 5 — Custom Keyword**

Rewrite the directory discovery command using `DIR` instead of `FUZZ`.

## 13. Key Takeaways

- The `-u` option defines the target URL.
- The `FUZZ` keyword identifies where input values are inserted.
- FFUF replaces the keyword with entries from the selected wordlist.
- The keyword can be placed in URL paths, query parameters, and other supported request locations.
- Parameter name fuzzing and parameter value fuzzing are different techniques.
- Custom keywords can be defined through the wordlist argument.
- A single keyword can appear in multiple locations and receive the same payload.
- Correct URL construction is essential for reliable fuzzing.

## 14. Next Lesson

**Lesson 07 — Wordlists and Payload Basics**

In the next lesson, we will examine how wordlists work, how payloads are selected, and how input quality affects fuzzing results.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Documentation](https://github.com/ffuf/ffuf/wiki)
- [FFUF Usage Examples](https://github.com/ffuf/ffuf#usage)
- [FFUF CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>