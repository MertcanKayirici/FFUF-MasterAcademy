# FFUF Commands Reference

## Overview

This document provides a practical command reference for FFUF (Fuzz Faster U Fool).

It contains commonly used command patterns for directory discovery, file discovery, parameter testing, HTTP header fuzzing, API testing, authentication, filtering, and advanced fuzzing workflows.

The examples are intended for authorized security assessments and controlled laboratory environments.

---

## 1. Basic Commands

### Display Help

```bash
ffuf -h
```

Displays the available command-line options.

### Display Version

```bash
ffuf -V
```

Displays the installed FFUF version.

### Basic Fuzzing

```bash
ffuf -u http://127.0.0.1:8000/FUZZ -w wordlist.txt
```

Uses the `FUZZ` keyword as the payload insertion point in the URL.

### Specify a Custom Keyword

```bash
ffuf -u http://127.0.0.1:8000/WORD -w wordlist.txt:WORD
```

Uses `WORD` instead of the default `FUZZ` keyword.

---

## 2. Directory and File Discovery

### Directory Fuzzing

```bash
ffuf -u http://127.0.0.1:8000/FUZZ -w directories.txt
```

Tests directory-name candidates.

### File Discovery

```bash
ffuf -u http://127.0.0.1:8000/FUZZ -w files.txt
```

Tests possible file names.

### Extension Fuzzing

```bash
ffuf -u http://127.0.0.1:8000/FUZZ -w files.txt -e .php,.html,.txt
```

Tests the specified extensions against the supplied wordlist.

### Extension Placeholder

```bash
ffuf -u http://127.0.0.1:8000/FUZZ -w files.txt -w extensions.txt:EXT -D
```

Uses multiple wordlists with an extension placeholder configuration. Consult the installed version's CLI help for the exact `%EXT%` placeholder behavior before using it in a workflow.

---

## 3. HTTP Request Fuzzing

### Header Fuzzing

```bash
ffuf -u http://127.0.0.1:8000/ -H "FUZZ: test" -w headers.txt
```

Tests different HTTP header names.

### Header Value Fuzzing

```bash
ffuf -u http://127.0.0.1:8000/ -H "User-Agent: FUZZ" -w user-agents.txt
```

Tests different values for the `User-Agent` header.

### Cookie Fuzzing

```bash
ffuf -u http://127.0.0.1:8000/ -b "session=FUZZ" -w tokens.txt
```

Tests candidate cookie values.

### GET Parameter Value Fuzzing

```bash
ffuf -u "http://127.0.0.1:8000/search?q=FUZZ" -w values.txt
```

Tests different values for a GET parameter.

### POST Parameter Fuzzing

```bash
ffuf -u http://127.0.0.1:8000/login -X POST -d "username=FUZZ&password=test" -w usernames.txt
```

Tests different username values in a POST request.

### JSON Body Fuzzing

```bash
ffuf -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"FUZZ"}' \
  -w values.txt
```

Injects payloads into a JSON request body.

### HTTP Method Fuzzing

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -X FUZZ \
  -w methods.txt
```

Tests different HTTP methods.

---

## 4. Multiple Wordlist Operations

### Clusterbomb

```bash
ffuf -u http://127.0.0.1:8000/FUZZ1/FUZZ2 \
  -w directories.txt:FUZZ1 \
  -w files.txt:FUZZ2 \
  -mode clusterbomb
```

Tests combinations of entries from multiple wordlists.

### Pitchfork

```bash
ffuf -u http://127.0.0.1:8000/login?user=FUZZ1&pass=FUZZ2 \
  -w usernames.txt:FUZZ1 \
  -w passwords.txt:FUZZ2 \
  -mode pitchfork
```

Uses corresponding entries from multiple wordlists in parallel.

### Sniper

```bash
ffuf -u "http://127.0.0.1:8000/search?user=admin&role=§FUZZ§" \
  -w values.txt \
  -mode sniper
```

Tests marked positions individually using the sniper mode syntax.

---

## 5. Matchers and Filters

### Match HTTP Status Codes

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -mc 200,204,301,302
```

Displays responses matching the specified status codes.

### Match Response Size

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -ms 1234
```

Matches responses with the specified response size.

### Filter Status Codes

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -fc 404
```

Excludes responses with status code `404`.

### Filter Response Size

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -fs 1234
```

Excludes responses with the specified response size.

### Filter Word Count

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -fw 25
```

Excludes responses containing the specified number of words.

### Filter Line Count

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -fl 10
```

Excludes responses containing the specified number of lines.

### Filter Response Time

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -ft ">1000"
```

Filters responses according to response time in milliseconds.

---

## 6. Recursive Fuzzing

### Enable Recursion

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w directories.txt \
  -recursion
```

Enables recursive fuzzing.

### Set Recursion Depth

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w directories.txt \
  -recursion \
  -recursion-depth 2
```

Limits recursion to the specified depth.

---

## 7. Encoding

### URL Encoding

```bash
ffuf -u http://127.0.0.1:8000/search?q=FUZZ \
  -w payloads.txt \
  -enc FUZZ:urlencode
```

Applies URL encoding to payloads.

### Base64 Encoding

```bash
ffuf -u http://127.0.0.1:8000/search?q=FUZZ \
  -w payloads.txt \
  -enc FUZZ:b64encode
```

Applies Base64 encoding to payloads.

### Encoding Chain

```bash
ffuf -u http://127.0.0.1:8000/search?q=FUZZ \
  -w payloads.txt \
  -enc FUZZ:urlencode b64encode
```

Applies multiple encoders in sequence. Verify encoder availability and syntax against the installed FFUF version.

---

## 8. Authentication and Session Handling

### Custom Authorization Header

```bash
ffuf -u http://127.0.0.1:8000/api/FUZZ \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -w endpoints.txt
```

Includes a bearer token in every request.

### Cookie-Based Authentication

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -b "session=YOUR_SESSION_VALUE" \
  -w wordlist.txt
```

Includes a session cookie in every request.

### Client Certificate

```bash
ffuf -u https://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -cc client-cert.pem \
  -ck client-key.pem
```

Uses a client certificate and its private key when the target requires certificate-based authentication.

---

## 9. Proxy Configuration

### HTTP Proxy

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -x http://127.0.0.1:8080
```

Routes FFUF requests through an HTTP proxy.

### SOCKS5 Proxy

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -x socks5://127.0.0.1:1080
```

Routes FFUF requests through a SOCKS5 proxy.

### Replay Proxy

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -mc 200 \
  -replay-proxy http://127.0.0.1:8080
```

Forwards matching requests through a separate replay proxy.

---

## 10. Performance and Execution

### Configure Threads

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -t 20
```

Sets the number of concurrent threads.

### Configure Request Rate

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -rate 10
```

Limits the request rate to 10 requests per second.

### Add Request Delay

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -p 0.1
```

Adds a delay between requests.

### Configure Timeout

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -timeout 15
```

Sets the request timeout in seconds.

### Maximum Execution Time

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -maxtime 120
```

Limits the total execution time.

---

## 11. Output and Reporting

### Save JSON Output

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -of json \
  -o results.json
```

Saves results in JSON format.

### Save CSV Output

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -of csv \
  -o results.csv
```

Saves results in CSV format.

### Save HTML Output

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -of html \
  -o results.html
```

Saves results in HTML format.

### Silent Mode

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -s
```

Suppresses additional console output.

### Non-Interactive Mode

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -noninteractive
```

Disables the interactive console.

---

## 12. Input Providers

### Read Input from Standard Input

```bash
cat wordlist.txt | ffuf -u http://127.0.0.1:8000/FUZZ -w -
```

Uses standard input as the wordlist source.

### Custom Input Command

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -input-cmd 'printf "admin\ndashboard\napi\n"' \
  -input-num 3
```

Uses a command as a source of generated input.

Command execution behavior can depend on the configured input shell and operating system.

---

## 13. Useful Command Combinations

### Directory Discovery with Filtering

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w directories.txt \
  -mc 200,204,301,302 \
  -fc 404 \
  -ac
```

Combines status-code matching, filtering, and autocalibration.

### Controlled Fuzzing

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w wordlist.txt \
  -t 5 \
  -rate 5 \
  -timeout 10 \
  -maxtime 120
```

Uses conservative execution settings suitable for controlled testing.

### JSON API Testing with Output

```bash
ffuf -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"FUZZ"}' \
  -w values.txt \
  -of json \
  -o api-results.json
```

Combines JSON body fuzzing with structured output.

---

## Important Notes

- `FUZZ` is the default payload keyword.
- Wordlist paths are relative to the current working directory unless absolute paths are supplied.
- Matcher and filter settings determine which responses are displayed.
- A matching response is not automatically a vulnerability.
- HTTP status codes and response differences require manual validation.
- Advanced options may vary between FFUF releases.
- Always consult `ffuf -h` and the official documentation for version-specific behavior.
- Perform testing only within authorized scopes.

## Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Documentation](https://github.com/ffuf/ffuf/wiki)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Reference Documentation
</p>