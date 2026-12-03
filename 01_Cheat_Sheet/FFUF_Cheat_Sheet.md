# FFUF Master Academy

## FFUF Cheat Sheet

**Version:** 1.0

**Document Type:** Quick Reference Guide

**Language:** English

**Difficulty Level:** Beginner • Intermediate • Advanced

**Compatible With:** FFUF 2.x

---

### Description

This cheat sheet provides a comprehensive reference to the most commonly used FFUF commands, fuzzing techniques, configuration options, and best practices.

It is designed for cybersecurity students, penetration testers, web application security researchers, and security professionals who need a fast and reliable reference when performing authorized web application assessments.

The guide covers everything from basic directory discovery to advanced parameter fuzzing, response filtering, recursive scanning, custom input generation, and automated fuzzing workflows.

---

**Master Academy**

Professional Cybersecurity Documentation Series

---

# 1. Basic Syntax

FFUF (Fuzz Faster U Fool) is a web fuzzer that replaces predefined keywords with values from input sources and sends the resulting HTTP requests to a target.

The following commands demonstrate the most common ways to execute FFUF.

| Command | Description |
|---|---|
| `ffuf -h` | Display the help menu. |
| `ffuf -V` | Display the installed FFUF version. |
| `ffuf -w wordlist.txt -u https://example.com/FUZZ` | Perform basic URL fuzzing. |
| `ffuf -w wordlist.txt -u https://example.com/FUZZ -mc all` | Match all HTTP response status codes. |
| `ffuf -w wordlist.txt -u https://example.com/FUZZ -c` | Enable colored output. |
| `ffuf -w wordlist.txt -u https://example.com/FUZZ -v` | Display verbose results. |
| `ffuf -w wordlist.txt -u https://example.com/FUZZ -o results.json` | Save results to a file. |

---

### Syntax

```bash
ffuf [OPTIONS]
```

### General Structure

```text
ffuf [INPUT OPTIONS] [HTTP OPTIONS] [MATCHER OPTIONS] [FILTER OPTIONS] [GENERAL OPTIONS] [OUTPUT OPTIONS]
```

### Basic Example

```bash
# Basic directory fuzzing
ffuf -w wordlist.txt -u https://example.com/FUZZ

# Directory fuzzing with selected status codes
ffuf -w wordlist.txt -u https://example.com/FUZZ -mc 200,204,301,302,403

# Enable colored and verbose output
ffuf -w wordlist.txt -u https://example.com/FUZZ -c -v

# Save results
ffuf -w wordlist.txt -u https://example.com/FUZZ -o results.json -of json
```

### Notes

- FFUF uses the `FUZZ` keyword as a placeholder for input values.
- The keyword can be placed in URLs, HTTP headers, and request bodies.
- Wordlists provide the values used during fuzzing.
- Matchers determine which responses are considered relevant.
- Filters remove responses that match specified conditions.
- FFUF does not automatically determine whether a discovered resource is vulnerable.
- Always ensure that the target is within your authorized assessment scope.

---

# 2. FUZZ Keyword

The `FUZZ` keyword identifies the location where FFUF inserts each input value.

It is the central component of FFUF's request generation process.

---

## URL Fuzzing

| Command | Description |
|---|---|
| `ffuf -w wordlist.txt -u https://example.com/FUZZ` | Replace FUZZ in the URL path. |
| `ffuf -w wordlist.txt -u https://example.com/api/FUZZ` | Fuzz an API path. |
| `ffuf -w wordlist.txt -u https://example.com/FUZZ/admin` | Insert a value before a fixed path. |
| `ffuf -w wordlist.txt -u https://example.com/search?q=FUZZ` | Fuzz a GET parameter value. |

---

## HTTP Header Fuzzing

| Command | Description |
|---|---|
| `-H "Host: FUZZ"` | Insert values into the Host header. |
| `-H "User-Agent: FUZZ"` | Fuzz the User-Agent header. |
| `-H "X-Custom-Header: FUZZ"` | Fuzz a custom HTTP header. |
| `-H "Authorization: Bearer FUZZ"` | Insert values into an authorization header. |

Example:

```bash
ffuf -w hosts.txt \
-u https://example.com/ \
-H "Host: FUZZ"
```

---

## Request Body Fuzzing

| Command | Description |
|---|---|
| `-d "username=FUZZ"` | Fuzz a username parameter. |
| `-d "password=FUZZ"` | Fuzz a password parameter. |
| `-d '{"username":"FUZZ"}'` | Fuzz a JSON value. |
| `-d '{"id":FUZZ}'` | Fuzz a numeric JSON value. |

Example:

```bash
ffuf -w usernames.txt \
-u https://example.com/login \
-X POST \
-H "Content-Type: application/x-www-form-urlencoded" \
-d "username=FUZZ&password=test"
```

---

## Custom Keywords

FFUF supports named keywords when multiple input sources are used.

| Keyword | Description |
|---|---|
| `FUZZ` | Default fuzzing keyword. |
| `USER` | Custom username input keyword. |
| `PASS` | Custom password input keyword. |
| `PARAM` | Custom parameter input keyword. |
| `VALUE` | Custom value input keyword. |

Example:

```bash
ffuf \
-w usernames.txt:USER \
-w parameters.txt:PARAM \
-u "https://example.com/?USER=PARAM"
```

For multiple input sources, define each keyword explicitly in the wordlist argument.

---

## Best Practices

- Use clear custom keywords when working with multiple wordlists.
- Ensure every custom keyword has a corresponding input source.
- Avoid placing the FUZZ keyword in unintended locations.
- Use separate keywords for logically different input values.
- Review the final request structure before starting large scans.

---

# 3. Wordlists and Input Sources

Wordlists contain the values FFUF uses to generate requests.

Choosing an appropriate wordlist is one of the most important parts of an effective fuzzing operation.

---

## Basic Wordlist Options

| Option | Description |
|---|---|
| `-w wordlist.txt` | Specify an input wordlist. |
| `-w wordlist.txt:KEYWORD` | Associate a wordlist with a custom keyword. |
| `-ic` | Ignore comments in wordlists. |
| `-e .php,.html,.txt` | Append extensions to the FUZZ keyword. |
| `-D` | Enable DirSearch wordlist compatibility mode. |

---

## Wordlist Examples

```bash
# Basic wordlist
ffuf -w common.txt -u https://example.com/FUZZ

# Custom keyword
ffuf -w usernames.txt:USER \
-u https://example.com/profile/USER

# Ignore wordlist comments
ffuf -w wordlist.txt -ic \
-u https://example.com/FUZZ
```

---

## Common Wordlist Categories

| Category | Purpose |
|---|---|
| Directory Wordlists | Discover directories and paths. |
| File Wordlists | Discover files and resources. |
| Extension Wordlists | Identify file extensions. |
| Username Wordlists | Test authorized account discovery scenarios. |
| Parameter Wordlists | Discover parameter names. |
| API Wordlists | Identify API endpoints. |
| Technology-Specific Wordlists | Test application-specific resource names. |

---

## Input from Commands

FFUF can generate input values dynamically using external commands.

| Option | Description |
|---|---|
| `-input-cmd` | Execute a command to generate input values. |
| `-input-num` | Specify the number of generated inputs. |
| `-input-shell` | Specify the shell used to execute the input command. |

Example:

```bash
ffuf \
-input-cmd 'seq 1 100' \
-input-num 100 \
-u https://example.com/user/FUZZ
```

FFUF provides the `FFUF_NUM` environment variable to the input command, allowing input generation to depend on the current iteration.

---

## Best Practices

- Select wordlists based on the target technology and assessment objective.
- Avoid unnecessarily large wordlists during initial discovery.
- Remove duplicate entries when possible.
- Keep custom wordlists organized by purpose.
- Document the source of important wordlists.
- Use generated inputs only when their behavior is understood.

---

# 4. Directory and File Fuzzing

Directory and file fuzzing are among the most common FFUF use cases.

They help identify resources that may not be directly linked from the application's visible interface.

---

## Basic Directory Discovery

| Command | Description |
|---|---|
| `ffuf -w directories.txt -u https://example.com/FUZZ` | Discover directories and paths. |
| `ffuf -w common.txt -u https://example.com/FUZZ` | Perform basic content discovery. |
| `ffuf -w directories.txt -u https://example.com/FUZZ -mc 200` | Display HTTP 200 responses. |
| `ffuf -w directories.txt -u https://example.com/FUZZ -mc 200,301,302,403` | Display selected response codes. |

Example:

```bash
ffuf -w directories.txt \
-u https://example.com/FUZZ \
-mc 200,301,302,403
```

---

## File Discovery

| Command | Description |
|---|---|
| `ffuf -w files.txt -u https://example.com/FUZZ` | Discover files. |
| `ffuf -w common.txt -u https://example.com/FUZZ` | Test common resource names. |
| `ffuf -w files.txt -u https://example.com/FUZZ -mc all` | Match all response codes. |

---

## Extension Fuzzing

| Command | Description |
|---|---|
| `-e .php` | Test PHP extensions. |
| `-e .html,.txt` | Test HTML and TXT extensions. |
| `-e .php,.asp,.aspx` | Test common server-side extensions. |
| `-e .js,.css,.json` | Test common frontend and data extensions. |

Example:

```bash
ffuf -w files.txt \
-u https://example.com/FUZZ \
-e .php,.html,.txt
```

### Important Notes

- The `-e` option extends the FUZZ keyword with the specified extensions.
- It does not independently create a separate wordlist.
- The target application's technology should influence extension selection.
- A response code alone does not prove that a resource is valid.
- Some applications return identical responses for existing and nonexistent resources.

---

# 5. HTTP Request Options

FFUF provides several options for customizing HTTP requests.

These options allow fuzzing to be performed against different request methods, headers, cookies, and body formats.

---

## Common HTTP Options

| Option | Description |
|---|---|
| `-u URL` | Specify the target URL. |
| `-X METHOD` | Specify the HTTP method. |
| `-H "Name: Value"` | Add an HTTP header. |
| `-b "NAME=VALUE"` | Specify cookie data. |
| `-d DATA` | Specify request body data. |
| `-r` | Follow HTTP redirects. |
| `-raw` | Send the URI without automatic URL encoding. |
| `-http2` | Use HTTP/2. |
| `-ignore-body` | Do not fetch response bodies. |
| `-timeout N` | Set the HTTP request timeout in seconds. |
| `-sni NAME` | Specify TLS Server Name Indication. |
| `-cc FILE` | Specify a client certificate. |
| `-ck FILE` | Specify a client private key. |

---

## HTTP Methods

| Method | Common Purpose |
|---|---|
| GET | Retrieve resources. |
| POST | Submit data. |
| PUT | Create or replace resources. |
| PATCH | Partially modify resources. |
| DELETE | Request resource deletion. |
| HEAD | Retrieve response headers without a response body. |
| OPTIONS | Discover supported HTTP methods. |

Example:

```bash
ffuf -w wordlist.txt \
-u https://example.com/api/FUZZ \
-X GET
```

---

## Custom Headers

```bash
# Add a User-Agent
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-H "User-Agent: AcademyScanner"

# Add an authorization header
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-H "Authorization: Bearer YOUR_TOKEN"

# Add multiple headers
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-H "User-Agent: AcademyScanner" \
-H "Accept: application/json"
```

---

## Cookie Handling

```bash
# Supply a session cookie
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-b "session=YOUR_SESSION"

# Supply multiple cookies
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-b "session=YOUR_SESSION; theme=dark"
```

---

## POST Request

```bash
ffuf -w values.txt \
-u https://example.com/search \
-X POST \
-H "Content-Type: application/x-www-form-urlencoded" \
-d "query=FUZZ"
```

---

## JSON Request

```bash
ffuf -w values.txt \
-u https://example.com/api/search \
-X POST \
-H "Content-Type: application/json" \
-d '{"search":"FUZZ"}'
```

### Best Practices

- Match the request method to the application's expected behavior.
- Use the correct Content-Type header.
- Include required authentication and session information.
- Avoid modifying production data during fuzzing.
- Verify the request format before increasing concurrency.

---

# 6. Parameter Fuzzing

Parameter fuzzing helps identify accepted parameter names and values within web applications.

FFUF can place input values directly into query strings and request bodies.

---

## GET Parameter Value Fuzzing

```bash
ffuf -w values.txt \
-u "https://example.com/search?id=FUZZ"
```

## GET Parameter Name Fuzzing

```bash
ffuf -w parameters.txt:PARAM \
-u "https://example.com/search?PARAM=test"
```

## Multiple GET Parameters

```bash
ffuf \
-w parameters.txt:PARAM \
-w values.txt:VALUE \
-u "https://example.com/search?PARAM=VALUE"
```

## POST Parameter Fuzzing

```bash
ffuf -w parameters.txt:PARAM \
-u https://example.com/search \
-X POST \
-H "Content-Type: application/x-www-form-urlencoded" \
-d "PARAM=test"
```

## Parameter Reference

| Technique | Purpose |
|---|---|
| Parameter Name Fuzzing | Discover accepted parameter names. |
| Parameter Value Fuzzing | Test different values for an existing parameter. |
| Multiple Parameter Fuzzing | Test combinations of names and values. |
| JSON Parameter Fuzzing | Test JSON fields and values. |
| Header Parameter Fuzzing | Test custom request header values. |

---

# 7. Virtual Host Discovery

Virtual host discovery identifies applications and websites configured on the same server or IP address.

The HTTP Host header can be fuzzed to test different virtual host names.

---

## Basic Virtual Host Fuzzing

```bash
ffuf -w hosts.txt \
-u https://example.com/ \
-H "Host: FUZZ"
```

## Match Selected Responses

```bash
ffuf -w hosts.txt \
-u https://example.com/ \
-H "Host: FUZZ" \
-mc 200,301,302,403
```

## Virtual Host Notes

- The Host header determines which virtual host the HTTP server may select.
- A successful response does not automatically confirm a valid virtual host.
- Default virtual hosts may respond to unknown names.
- Compare response size, status code, redirects, and content.
- DNS resolution and TLS SNI behavior are separate considerations.

---

# 8. Multiple Wordlists and Fuzzing Modes

FFUF supports multiple wordlists and provides three primary operation modes.

---

## Multiple Wordlists

| Syntax | Description |
|---|---|
| `-w users.txt:USER` | Define the first input source. |
| `-w passwords.txt:PASS` | Define the second input source. |
| `-w parameters.txt:PARAM` | Define a custom parameter source. |

---

## Clusterbomb Mode

Clusterbomb generates combinations from multiple wordlists.

```bash
ffuf \
-w users.txt:USER \
-w values.txt:VALUE \
-u "https://example.com/?user=USER&value=VALUE" \
-mode clusterbomb
```

**Characteristics**

- Tests combinations between input sources.
- Can generate a large number of requests.
- Useful for controlled combination testing.
- Default multi-wordlist mode.

---

## Pitchfork Mode

Pitchfork processes multiple wordlists in parallel, pairing entries by position.

```bash
ffuf \
-w users.txt:USER \
-w values.txt:VALUE \
-u "https://example.com/?user=USER&value=VALUE" \
-mode pitchfork
```

**Characteristics**

- Uses corresponding positions in each input source.
- Stops when the shortest input source is exhausted.
- Useful when entries are already paired.

---

## Sniper Mode

Sniper tests each input source independently while keeping other keyword positions at their configured baseline values.

```bash
ffuf \
-w parameters.txt:PARAM \
-w values.txt:VALUE \
-u "https://example.com/?PARAM=VALUE" \
-mode sniper
```

**Characteristics**

- Tests one input position at a time.
- Useful for isolating input locations.
- Helps reduce the combination explosion of Clusterbomb.

---

## Mode Comparison

| Mode | Behavior | Typical Purpose |
|---|---|---|
| Clusterbomb | Tests combinations | Combination testing |
| Pitchfork | Pairs inputs by position | Pre-paired datasets |
| Sniper | Tests input positions independently | Isolated fuzzing |

---

# 9. Matchers and Response Analysis

Matchers determine which HTTP responses FFUF displays as matching results.

They are useful for identifying potentially interesting responses based on status codes, size, content, and response timing.

---

## Common Matcher Options

| Option | Description |
|---|---|
| `-mc` | Match HTTP status codes. |
| `-ml` | Match response line count. |
| `-mr` | Match responses using a regular expression. |
| `-ms` | Match response size. |
| `-mt` | Match response time to first byte. |
| `-mw` | Match response word count. |
| `-mmode` | Set matcher combination logic. |

---

## Status Code Matching

```bash
# Match HTTP 200
-mc 200

# Match multiple status codes
-mc 200,301,302,403

# Match a range
-mc 200-299

# Match all status codes
-mc all
```

---

## Response Size Matching

```bash
# Match responses of a specific size
-ms 1200
```

## Response Word Matching

```bash
# Match responses containing 50 words
-mw 50
```

## Response Line Matching

```bash
# Match responses containing 20 lines
-ml 20
```

## Regular Expression Matching

```bash
# Match a response containing a specific phrase
-mr "Welcome"

# Match a response containing a specific pattern
-mr "admin|dashboard"
```

## Response Time Matching

```bash
# Match responses with a time to first byte greater than 100 ms
-mt ">100"

# Match responses with a time to first byte below 100 ms
-mt "<100"
```

---

## Matcher Logic

| Option | Description |
|---|---|
| `-mmode or` | A response matching any configured matcher is accepted. |
| `-mmode and` | A response must satisfy all configured matchers. |

Example:

```bash
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-mc 200 \
-ms 1200 \
-mmode and
```

---

# 10. Filters and Noise Reduction

Filters remove responses that match specified conditions.

They are particularly useful when an application returns similar responses for nonexistent resources.

---

## Common Filter Options

| Option | Description |
|---|---|
| `-fc` | Filter HTTP status codes. |
| `-fl` | Filter response line count. |
| `-fr` | Filter responses using a regular expression. |
| `-fs` | Filter response size. |
| `-ft` | Filter response time to first byte. |
| `-fw` | Filter response word count. |
| `-fmode` | Set filter combination logic. |

---

## Status Code Filtering

```bash
# Remove 404 responses
-fc 404

# Remove multiple status codes
-fc 404,403

# Remove a range
-fc 400-499
```

## Response Size Filtering

```bash
# Filter responses with size 1200
-fs 1200
```

## Word Count Filtering

```bash
# Filter responses containing 50 words
-fw 50
```

## Line Count Filtering

```bash
# Filter responses containing 20 lines
-fl 20
```

## Regular Expression Filtering

```bash
# Filter responses containing a specific phrase
-fr "Page not found"
```

## Response Time Filtering

```bash
# Filter responses with TTFB above 500 ms
-ft ">500"
```

---

## Filter Logic

| Option | Description |
|---|---|
| `-fmode or` | Remove responses matching any configured filter. |
| `-fmode and` | Remove responses matching all configured filters. |

---

## Matcher vs Filter

| Feature | Matcher | Filter |
|---|---|---|
| Purpose | Select responses | Remove responses |
| Status Codes | `-mc` | `-fc` |
| Response Size | `-ms` | `-fs` |
| Word Count | `-mw` | `-fw` |
| Line Count | `-ml` | `-fl` |
| Regular Expression | `-mr` | `-fr` |
| Response Time | `-mt` | `-ft` |

---

## Best Practices

- Analyze baseline responses before configuring filters.
- Avoid filtering an entire status code range without understanding the application.
- Compare response size, word count, and content.
- Use multiple response characteristics when necessary.
- Validate potentially interesting results manually.

---

# 11. Autocalibration

Autocalibration helps FFUF identify common responses that may represent nonexistent resources or application-generated noise.

It automatically adjusts filtering behavior based on calibration requests.

---

## Autocalibration Options

| Option | Description |
|---|---|
| `-ac` | Enable automatic calibration. |
| `-acc STRING` | Specify a custom calibration string. |
| `-ach` | Perform calibration per host. |
| `-ack KEYWORD` | Specify the calibration keyword. |
| `-acs STRATEGY` | Specify calibration strategies. |

---

## Examples

```bash
# Enable automatic calibration
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-ac

# Use a custom calibration string
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-acc "random-test-value"

# Enable per-host calibration
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-ach
```

---

## Important Notes

- Calibration helps identify generic application responses.
- It does not guarantee that every false positive will be removed.
- Applications with dynamic responses may require manual analysis.
- Custom calibration strings can improve results in specific environments.
- Review automatically selected filters before relying on the output.

---

# 12. Recursive Fuzzing

Recursive fuzzing allows FFUF to discover directories and automatically create additional fuzzing jobs.

Instead of manually restarting a scan for each discovered directory, FFUF can continue enumeration through the discovered structure.

---

## Recursion Options

| Option | Description |
|---|---|
| `-recursion` | Enable recursive fuzzing. |
| `-recursion-depth N` | Set maximum recursion depth. |
| `-recursion-strategy default` | Use redirect-based directory detection. |
| `-recursion-strategy greedy` | Recurse into all matching results. |

---

## Basic Recursive Fuzzing

```bash
ffuf -w directories.txt \
-u https://example.com/FUZZ \
-recursion
```

## Set Maximum Recursion Depth

```bash
ffuf -w directories.txt \
-u https://example.com/FUZZ \
-recursion \
-recursion-depth 2
```

## Greedy Recursion

```bash
ffuf -w directories.txt \
-u https://example.com/FUZZ \
-recursion \
-recursion-strategy greedy
```

---

## Important Requirements

- Recursive fuzzing supports the `FUZZ` keyword only.
- The URL must end with `FUZZ`.
- The default recursion strategy is redirect-based.
- Greedy recursion can generate significantly more requests.
- The recursion depth should be controlled during large assessments.

---

# 13. Encoders and Payload Transformation

FFUF supports payload transformation through encoders.

Encoders modify input values before they are inserted into requests.

---

## Encoder Option

| Option | Description |
|---|---|
| `-enc` | Specify encoders for fuzzing keywords. |

---

## Common Encoders

| Encoder | Purpose |
|---|---|
| `urlencode` | URL-encode characters that require encoding. |
| `urlencodeall` | URL-encode all characters. |
| `b64encode` | Encode values using Base64. |
| `hexencode` | Convert values to hexadecimal representation. |
| `jsonescape` | Escape JSON-sensitive characters. |
| `xmlescape` | Escape XML-sensitive characters. |
| `lower` | Convert characters to lowercase. |
| `upper` | Convert characters to uppercase. |
| `utf16` | Encode values as UTF-16. |
| `utf16be` | Encode values as big-endian UTF-16. |
| `md5` | Generate an MD5 hash. |
| `sha1` | Generate a SHA-1 hash. |
| `sha256` | Generate a SHA-256 hash. |
| `sha512` | Generate a SHA-512 hash. |

---

## Basic Encoding

```bash
# URL encode FUZZ values
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-enc "FUZZ:urlencode"
```

## Chained Encoding

```bash
# Apply Base64 followed by URL encoding
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-enc "FUZZ:b64encode urlencode"
```

## Multiple Keyword Encoders

```bash
ffuf \
-w users.txt:USER \
-w values.txt:VALUE \
-u "https://example.com/?user=USER&value=VALUE" \
-enc "USER:urlencode,VALUE:b64encode"
```

### Notes

- Encoders are applied from left to right.
- Different keywords can use different encoder chains.
- Encoder names must be supported by the installed FFUF version.
- Encoding is not equivalent to encryption.
- The receiving application determines how transformed values are interpreted.

---

# 14. Authentication and Session Handling

Authenticated fuzzing allows FFUF to interact with application resources that require a valid session or authentication context.

---

## Common Authentication Options

| Option | Description |
|---|---|
| `-H` | Add an Authorization header. |
| `-b` | Provide session cookies. |
| `-request` | Load a raw HTTP request. |
| `-cc` | Provide a client certificate. |
| `-ck` | Provide a client private key. |

---

## Bearer Token

```bash
ffuf -w wordlist.txt \
-u https://example.com/api/FUZZ \
-H "Authorization: Bearer YOUR_TOKEN"
```

## Basic Authentication Header

```bash
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-H "Authorization: Basic BASE64_CREDENTIALS"
```

## Session Cookie

```bash
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-b "session=YOUR_SESSION"
```

## Raw HTTP Request

```bash
ffuf -request request.txt \
-request-proto https \
-w wordlist.txt
```

### Security Notes

- Use only credentials explicitly authorized for the assessment.
- Avoid placing secrets directly into shared scripts or repositories.
- Protect session tokens and authentication material.
- Check for session expiration during long-running scans.
- Avoid testing account credentials against systems outside the authorized scope.

---

# 15. Proxy and Replay Proxy

FFUF supports proxy integration for request routing and traffic inspection.

---

## Proxy Options

| Option | Description |
|---|---|
| `-x URL` | Send requests through an HTTP or SOCKS5 proxy. |
| `-replay-proxy URL` | Replay matched requests through another proxy. |

---

## HTTP Proxy

```bash
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-x http://127.0.0.1:8080
```

## SOCKS5 Proxy

```bash
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-x socks5://127.0.0.1:9050
```

## Replay Proxy

```bash
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-mc 200 \
-replay-proxy http://127.0.0.1:8080
```

### Notes

- Proxy settings affect request routing.
- Replay proxy forwards matched requests through the configured proxy.
- Proxy traffic can be inspected using compatible HTTP interception tools.
- Proxy availability and latency can affect scan performance.
- Use proxies only within the authorized assessment configuration.

---

# 16. Performance and Concurrency

FFUF provides options for controlling request concurrency and network behavior.

Proper configuration helps balance scan speed, reliability, and target impact.

---

## Common Performance Options

| Option | Description |
|---|---|
| `-t N` | Set the number of concurrent threads. |
| `-timeout N` | Set the HTTP request timeout in seconds. |
| `-rate N` | Set the maximum number of requests per second. |
| `-maxtime N` | Set the maximum total runtime in seconds. |
| `-maxtime-job N` | Set the maximum runtime for an individual job. |
| `-p N` | Set a delay between requests. |
| `-s` | Silent mode. |
| `-noninteractive` | Disable the interactive console. |

---

## Thread Configuration

```bash
# Use 10 concurrent threads
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-t 10
```

## Request Rate

```bash
# Limit requests to 20 per second
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-rate 20
```

## Request Timeout

```bash
# Set request timeout to 15 seconds
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-timeout 15
```

## Maximum Runtime

```bash
# Limit total runtime
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-maxtime 300
```

## Delay

```bash
# Introduce a delay between requests
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-p 0.5
```

---

## Performance Recommendations

| Environment | Recommended Approach |
|---|---|
| Local Lab | Moderate concurrency and controlled testing. |
| Internal Network | Adjust concurrency according to available resources. |
| Remote Web Server | Use conservative request rates. |
| Rate-Limited Application | Reduce request frequency. |
| Unstable Network | Increase timeout and reduce concurrency. |
| Large Wordlist | Use time limits and monitor scan progress. |

### Best Practices

- Do not assume that more threads always produce better results.
- Monitor server responses and network stability.
- Use request rate limits where appropriate.
- Reduce concurrency when encountering instability.
- Respect the agreed assessment limits.

---

# 17. Interactive Console

FFUF includes an interactive console that allows certain scan settings and jobs to be managed during execution.

---

## Common Console Commands

| Command | Description |
|---|---|
| `help` | Display available console commands. |
| `show` | Display discovered results. |
| `restart` | Restart the current job. |
| `rate N` | Change the request rate. |
| `queueshow` | Display queued recursive jobs. |
| `queuedel N` | Remove a queued job. |
| `queueskip` | Skip the current queued job. |
| `savejson FILE` | Save current results as JSON. |

### Notes

- Console commands are entered during an interactive FFUF session.
- The interactive console can help manage recursive jobs.
- Filtering cannot restore responses already discarded.
- Restarting a job performs a new run.
- Use `-noninteractive` when running FFUF in environments without an interactive terminal.

---

# 18. Output Formats and Reporting

FFUF supports multiple output formats for storing and processing scan results.

---

## Common Output Options

| Option | Description |
|---|---|
| `-o FILE` | Write results to a file. |
| `-of FORMAT` | Specify the output format. |
| `-od DIR` | Store matched response content in a directory. |
| `-or` | Avoid creating an output file when no results are found. |
| `-debug-log FILE` | Save internal debug logging. |
| `-audit-log FILE` | Save request and response audit information. |
| `-v` | Display verbose results. |
| `-noninteractive` | Disable interactive console behavior. |

---

## Supported Output Formats

| Format | Description |
|---|---|
| JSON | Structured machine-readable output. |
| eJSON | Extended JSON output. |
| HTML | HTML report output. |
| Markdown | Markdown report output. |
| CSV | Comma-separated values. |
| eCSV | Extended CSV output. |
| all | Generate all supported output formats. |

---

## Save JSON Output

```bash
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-o results.json \
-of json
```

## Save HTML Output

```bash
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-o results.html \
-of html
```

## Save Markdown Output

```bash
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-o results.md \
-of md
```

## Save All Formats

```bash
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-o results \
-of all
```

## Save Matched Response Content

```bash
ffuf -w wordlist.txt \
-u https://example.com/FUZZ \
-od matched-responses
```

### Best Practices

- Save raw results before processing them.
- Prefer JSON for automation and structured analysis.
- Use descriptive filenames.
- Keep assessment outputs organized by target and date.
- Protect sensitive response data.
- Document the filters and matchers used during the scan.

---

# 19. Scrapers and Response Extraction

FFUF includes scraper functionality for extracting information from responses.

Scrapers can help identify interesting references and resources found within returned content.

---

## Scraper Options

| Option | Description |
|---|---|
| `-scrapers GROUPS` | Specify active scraper groups. |
| `-scraperfile FILE` | Specify a custom scraper configuration file. |

### Notes

- Scraper behavior depends on the configured scraper groups and rules.
- Scraped references should be validated before further assessment.
- Extraction results do not automatically confirm that a discovered resource is accessible.
- Custom scraper files should be maintained carefully.

---

# 20. Configuration and Troubleshooting

Proper configuration and troubleshooting are important for reliable fuzzing operations.

---

## Common Diagnostic Commands

| Command | Description |
|---|---|
| `ffuf -h` | Display command-line help. |
| `ffuf -V` | Display FFUF version. |
| `ffuf -w wordlist.txt -u URL/FUZZ` | Verify basic execution. |
| `-debug-log FILE` | Save internal diagnostic information. |
| `-timeout N` | Adjust request timeout. |
| `-t N` | Adjust concurrency. |
| `-rate N` | Limit request frequency. |
| `-ac` | Enable automatic calibration. |

---

## Common Problems

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| No results | Incorrect URL or matcher configuration | Verify target and response behavior. |
| Too many results | Generic application responses | Analyze baseline responses and filters. |
| Connection timeout | Network instability or slow server | Adjust timeout and concurrency. |
| HTTP 403 responses | Access restrictions | Verify authorization and assessment scope. |
| HTTP 429 responses | Rate limiting | Reduce request frequency. |
| Authentication failures | Invalid or expired session | Verify credentials and session state. |
| Incorrect payload placement | Missing or incorrect keyword | Check FUZZ keyword configuration. |
| Unexpected recursion | Aggressive recursion strategy | Review recursion settings and depth. |
| Invalid request | Incorrect method, headers, or body | Validate the HTTP request format. |

---

# 21. Common FFUF Workflows

The following examples combine common FFUF options into practical workflows.

All examples are intended for authorized testing environments.

---

## Basic Directory Discovery

```bash
ffuf -w directories.txt \
-u https://example.com/FUZZ
```

---

## Directory Discovery with Filtering

```bash
ffuf -w directories.txt \
-u https://example.com/FUZZ \
-ac
```

---

## File and Extension Discovery

```bash
ffuf -w files.txt \
-u https://example.com/FUZZ \
-e .php,.html,.txt
```

---

## Virtual Host Discovery

```bash
ffuf -w hosts.txt \
-u https://example.com/ \
-H "Host: FUZZ"
```

---

## GET Parameter Discovery

```bash
ffuf -w parameters.txt:PARAM \
-u "https://example.com/?PARAM=test"
```

---

## POST Parameter Discovery

```bash
ffuf -w values.txt \
-u https://example.com/search \
-X POST \
-H "Content-Type: application/x-www-form-urlencoded" \
-d "query=FUZZ"
```

---

## JSON API Fuzzing

```bash
ffuf -w values.txt \
-u https://example.com/api/search \
-X POST \
-H "Content-Type: application/json" \
-d '{"query":"FUZZ"}'
```

---

## Recursive Directory Discovery

```bash
ffuf -w directories.txt \
-u https://example.com/FUZZ \
-recursion \
-recursion-depth 2
```

---

## Authenticated Resource Discovery

```bash
ffuf -w directories.txt \
-u https://example.com/FUZZ \
-H "Authorization: Bearer YOUR_TOKEN"
```

---

## Proxy-Based Fuzzing

```bash
ffuf -w directories.txt \
-u https://example.com/FUZZ \
-x http://127.0.0.1:8080
```

---

## Controlled Fuzzing

```bash
ffuf -w directories.txt \
-u https://example.com/FUZZ \
-t 10 \
-rate 10 \
-timeout 15
```

---

## Save Assessment Results

```bash
ffuf -w directories.txt \
-u https://example.com/FUZZ \
-o assessment-results.json \
-of json
```

---

# 22. FFUF Workflow Decision Guide

```text
What do you want to discover?

        |
        +-- Directories and Files
        |       |
        |       +-- Use URL Fuzzing
        |
        +-- Virtual Hosts
        |       |
        |       +-- Use Host Header Fuzzing
        |
        +-- Parameter Names
        |       |
        |       +-- Use Custom Keywords
        |
        +-- Parameter Values
        |       |
        |       +-- Use Value Fuzzing
        |
        +-- API Resources
        |       |
        |       +-- Use JSON and HTTP Body Fuzzing
        |
        +-- Nested Directories
        |       |
        |       +-- Use Recursive Fuzzing
        |
        +-- Multiple Input Sources
                |
                +-- Choose an Appropriate Fuzzing Mode
```

---

# 23. FFUF Option Comparison Matrix

## HTTP Options

| Option | Function |
|---|---|
| `-u` | Target URL |
| `-X` | HTTP method |
| `-H` | HTTP header |
| `-b` | Cookies |
| `-d` | Request body |
| `-r` | Follow redirects |
| `-raw` | Raw URI |
| `-http2` | HTTP/2 |
| `-timeout` | Request timeout |
| `-x` | Proxy |
| `-replay-proxy` | Replay proxy |

## Input Options

| Option | Function |
|---|---|
| `-w` | Wordlist |
| `-e` | Extensions |
| `-enc` | Encoders |
| `-mode` | Multiple wordlist mode |
| `-request` | Raw HTTP request |
| `-request-proto` | Request protocol |
| `-input-cmd` | Command-generated inputs |
| `-input-num` | Number of generated inputs |
| `-input-shell` | Input command shell |
| `-ic` | Ignore comments |
| `-D` | DirSearch compatibility |

## Matcher Options

| Option | Function |
|---|---|
| `-mc` | Status code |
| `-ml` | Line count |
| `-mr` | Regular expression |
| `-ms` | Response size |
| `-mt` | Response time |
| `-mw` | Word count |
| `-mmode` | Matcher logic |

## Filter Options

| Option | Function |
|---|---|
| `-fc` | Status code |
| `-fl` | Line count |
| `-fr` | Regular expression |
| `-fs` | Response size |
| `-ft` | Response time |
| `-fw` | Word count |
| `-fmode` | Filter logic |

## General Options

| Option | Function |
|---|---|
| `-ac` | Autocalibration |
| `-acc` | Custom calibration string |
| `-ach` | Per-host calibration |
| `-t` | Threads |
| `-rate` | Request rate |
| `-recursion` | Recursive fuzzing |
| `-recursion-depth` | Recursion depth |
| `-recursion-strategy` | Recursion strategy |
| `-s` | Silent mode |
| `-c` | Color output |
| `-v` | Verbose output |
| `-V` | Version information |
| `-noninteractive` | Disable interactive console |

## Output Options

| Option | Function |
|---|---|
| `-o` | Output file |
| `-of` | Output format |
| `-od` | Matched response directory |
| `-or` | Skip empty output |
| `-debug-log` | Debug logging |
| `-audit-log` | Request and response audit logging |

---

# 24. Best Practices

To achieve reliable and reproducible fuzzing results:

- Always confirm that the target is within the authorized assessment scope.
- Understand the application's normal HTTP response behavior before fuzzing.
- Select wordlists according to the assessment objective.
- Start with manageable wordlists before using larger datasets.
- Use appropriate matchers and filters.
- Validate unusual responses manually.
- Avoid excessive request rates.
- Monitor HTTP status codes and server behavior.
- Use recursion carefully.
- Protect authentication tokens and session cookies.
- Preserve original scan results.
- Use structured output formats for reporting.
- Document important commands and configuration settings.
- Validate discoveries before reporting security findings.

---

# Final Notes

This cheat sheet is intended to serve as a practical companion throughout the FFUF learning process.

It provides quick access to common commands, configuration options, fuzzing techniques, and operational recommendations.

For detailed explanations and guided exercises, refer to the corresponding sections of **FFUF Master Academy**.

Remember that successful web fuzzing is not simply about generating large numbers of requests. It requires understanding HTTP behavior, selecting appropriate inputs, analyzing responses, and validating discoveries.

---

**FFUF Master Academy**

**FFUF Cheat Sheet — Version 1.0**

*"Effective fuzzing begins with understanding the request and ends with interpreting the response."*