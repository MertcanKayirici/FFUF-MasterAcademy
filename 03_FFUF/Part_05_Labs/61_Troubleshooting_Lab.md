# 61 - Troubleshooting Lab

> **FFUF Master Academy — Part 05: Practical Labs**

## 1. Introduction

Troubleshooting is an essential skill when working with web fuzzing tools.

A scan may fail for several reasons:

- Incorrect command syntax.
- Invalid target URLs.
- Missing or inaccessible wordlists.
- Network connectivity problems.
- DNS resolution failures.
- HTTP errors.
- Proxy configuration problems.
- Authentication issues.
- Request timeouts.
- Unexpected response behavior.

The important skill is not simply recognizing an error message. It is identifying the underlying cause and applying a controlled solution.

In this lesson, you will learn how to:

- Diagnose common FFUF errors.
- Investigate connection failures.
- Troubleshoot HTTP responses.
- Identify wordlist and input problems.
- Diagnose timeout issues.
- Investigate proxy-related failures.
- Verify authentication and session problems.
- Interpret unexpected scan results.
- Build a repeatable troubleshooting workflow.

All practical exercises use the academy's local lab environment or intentionally invalid local configurations. Only troubleshoot systems within your authorization scope.

## 2. Building a Troubleshooting Workflow

Avoid changing multiple settings whenever an error appears.

Use a systematic process.

```text
       Start
         |
         v
   Identify Error
         |
         v
   Check Command
         |
         v
   Check Input Files
         |
         v
   Check Connectivity
         |
         v
   Check HTTP Response
         |
         v
   Check Configuration
         |
         v
   Apply One Correction
         |
         v
   Repeat Test
         |
         v
    Verify Result
```

A useful troubleshooting process has four stages:

| Stage | Objective |
|---|---|
| Identification | Understand what failed |
| Investigation | Find the likely cause |
| Correction | Apply a controlled fix |
| Verification | Confirm that the problem is resolved |

## 3. Troubleshooting Command Syntax

An incorrectly constructed command may prevent FFUF from starting.

Example of an incomplete command:

```bash
ffuf -u
```

The URL argument is missing.

Another example:

```bash
ffuf -w wordlists/output-lab.txt
```

The command does not specify a target URL.

A basic valid command:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt
```

### 3.1 Verify the Command Structure

Before execution, check:

- Is `-u` present?
- Is the target URL valid?
- Is `FUZZ` placed where the payload should be inserted?
- Is `-w` pointing to the correct wordlist?
- Are quotation marks balanced?
- Are option values provided?
- Are multiple input keywords configured correctly?

### 3.2 Inspect Available Options

Use:

```bash
ffuf -h
```

This displays the command-line help.

Check the installed version:

```bash
ffuf -V
```

Version information is useful when comparing behavior with documentation.

## 4. Troubleshooting Target URL Problems

An invalid target URL can prevent successful requests.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000" \
  -w wordlists/output-lab.txt
```

The URL does not contain a fuzzing keyword.

A corrected example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt
```

### 4.1 Verify the Target Manually

Before using FFUF, test the application directly:

```bash
curl -i http://127.0.0.1:8000/
```

Check:

- Does the server respond?
- Is the port correct?
- Is the protocol correct?
- Is the application running?
- Does the endpoint return an HTTP response?

Manual verification helps distinguish application problems from FFUF configuration problems.

## 5. Troubleshooting Connection Errors

Connection errors occur when FFUF cannot establish or maintain communication with the target.

Possible causes include:

- The target application is not running.
- The destination port is incorrect.
- The server is listening on another interface.
- A firewall blocks the connection.
- The target is temporarily unavailable.
- The network route is incorrect.

### 5.1 Verify the Local Server

The academy server should be available at:

```text
http://127.0.0.1:8000
```

Test it:

```bash
curl -i http://127.0.0.1:8000/
```

If the connection fails, verify that the Python lab server is running.

### 5.2 Check the Listening Port

On Linux or WSL:

```bash
ss -ltnp
```

Look for a process listening on port `8000`.

You can also use:

```bash
ss -ltnp | grep 8000
```

If nothing is listening on the expected port, the server may not be running or may be using a different port.

### 5.3 Compare Host and WSL Networking

When using WSL, remember that Windows and Linux environments may have different networking configurations.

For a service running inside the same WSL environment, `127.0.0.1` generally refers to that Linux environment.

For a service running on Windows, connectivity may depend on the WSL networking mode and Windows firewall configuration.

Do not assume that localhost always identifies the same service across separate environments.

## 6. Troubleshooting Wordlists

A missing or invalid wordlist can prevent a scan from running correctly.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/missing.txt
```

The specified file does not exist.

### 6.1 Verify the File

Use:

```bash
ls -l wordlists/
```

Check whether the expected file exists.

For example:

```bash
ls -l wordlists/output-lab.txt
```

### 6.2 Inspect Wordlist Contents

Use:

```bash
cat wordlists/output-lab.txt
```

Check:

- Is the file empty?
- Are the entries formatted correctly?
- Are there unexpected blank lines?
- Are the values relevant to the intended test?

### 6.3 Count Wordlist Entries

Use:

```bash
wc -l wordlists/output-lab.txt
```

This reports the number of lines.

A very small wordlist is useful when diagnosing command behavior.

### 6.4 Inspect File Permissions

Use:

```bash
ls -l wordlists/output-lab.txt
```

If the file cannot be read, check its permissions.

A readable file should have appropriate read permissions for the current user.

## 7. Troubleshooting HTTP Responses

Receiving an HTTP response does not necessarily mean the scan failed.

HTTP status codes describe the server's response.

| Status | Meaning | Troubleshooting Direction |
|---|---|---|
| 200 | OK | Inspect the response content |
| 301 | Moved Permanently | Examine the redirect |
| 302 | Found | Examine the redirect |
| 400 | Bad Request | Inspect request syntax and parameters |
| 401 | Unauthorized | Check authentication requirements |
| 403 | Forbidden | Check access permissions |
| 404 | Not Found | Verify the requested resource |
| 429 | Too Many Requests | Review request rate |
| 500 | Internal Server Error | Investigate server-side behavior |
| 502 | Bad Gateway | Check upstream application |
| 503 | Service Unavailable | Check service availability |

### 7.1 Inspect a Response Manually

Use:

```bash
curl -i http://127.0.0.1:8000/admin
```

The response headers and status code can help explain what FFUF is observing.

### 7.2 Do Not Assume Every HTTP Error Is a FFUF Error

For example:

```text
HTTP 404
```

is a valid HTTP response.

It may simply mean that the requested resource does not exist.

Similarly, HTTP 403 does not automatically indicate a networking problem.

## 8. Troubleshooting Unexpected Results

Sometimes FFUF completes successfully but returns unexpected findings.

Possible causes include:

- Default application responses.
- Custom error pages.
- Redirect behavior.
- Dynamic response content.
- Incorrect matcher settings.
- Incorrect filter settings.
- Responses with identical sizes.
- Applications that return HTTP 200 for unknown routes.

### 8.1 Inspect the Baseline Response

Test a path that should not exist:

```bash
curl -i http://127.0.0.1:8000/this-path-should-not-exist
```

Record:

- HTTP status.
- Content length.
- Response body.
- Redirect behavior.

Then compare it with a known route:

```bash
curl -i http://127.0.0.1:8000/admin
```

The comparison helps establish the application's baseline behavior.

### 8.2 Use Response Size Filtering

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -fs 1234
```

Here, `1234` is an illustrative response size.

Replace it with the actual size observed in your environment.

Do not copy an arbitrary size filter without first inspecting the baseline response.

### 8.3 Recheck Matcher Configuration

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -mc 200,301,302
```

This selects responses matching the configured status codes.

Remember that a matching status code does not prove that a resource is valid or interesting.

## 9. Troubleshooting HTTP 429 Responses

HTTP 429 indicates that the server is limiting requests.

Possible causes include:

- Excessive request frequency.
- Application-level rate limiting.
- API quotas.
- Infrastructure protection.
- Account-specific request limits.

### 9.1 Review the Request Rate

A conservative example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -rate 2
```

This limits the configured request rate to two requests per second.

### 9.2 Review Thread Configuration

You can also reduce concurrency:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -t 2
```

### 9.3 Review Automatic Stop Conditions

Use:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -sa
```

This enables FFUF's supported automatic stop conditions.

When 429 responses appear, respect the target's rate limits and the agreed testing boundaries.

Do not attempt to evade the restriction.

## 10. Troubleshooting Timeout Problems

A timeout occurs when a request does not complete within the configured time limit.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -timeout 2
```

A two-second timeout may be too short for some applications.

### 10.1 Investigate the Target First

Use:

```bash
curl -i http://127.0.0.1:8000/
```

If the manual request is also slow, investigate the application or network before changing FFUF.

### 10.2 Review the Timeout Value

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -timeout 10
```

A longer timeout may accommodate slower responses.

However, increasing the timeout does not repair an unavailable application.

## 11. Troubleshooting Authentication Problems

Authentication-related scans may fail because of:

- Missing authorization headers.
- Invalid cookies.
- Expired sessions.
- Incorrect request formats.
- Missing CSRF values.
- Server-side authorization requirements.

### 11.1 Inspect the Authentication Request

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -H "Authorization: Bearer YOUR_TEST_TOKEN"
```

Use only a test token issued for your authorized lab.

### 11.2 Inspect Cookie Configuration

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -b "session_id=YOUR_TEST_SESSION"
```

Check whether the session is valid and whether the application expects additional request information.

The academy server does not implement a real authentication system. These examples demonstrate request configuration rather than successful authentication.

## 12. Troubleshooting Proxy Problems

Proxy-related problems may occur when FFUF is configured to send requests through an HTTP or SOCKS proxy.

FFUF uses:

```text
-x
```

to configure its main proxy.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -x http://127.0.0.1:8080
```

Possible causes of proxy failures:

- Proxy service is not running.
- Incorrect proxy address.
- Incorrect proxy port.
- Proxy authentication problems.
- Proxy connectivity issues.
- Incorrect protocol configuration.

### 12.1 Verify the Proxy Independently

Before using FFUF, verify that the proxy service is available.

Check the proxy application and its listening address.

If the proxy is unavailable, FFUF cannot successfully route requests through it.

### 12.2 Understand Replay Proxy Separately

FFUF also supports:

```text
-replay-proxy
```

This option sends selected matched and non-filtered requests through a second proxy.

It is not a replacement for the main proxy.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -replay-proxy http://127.0.0.1:8080
```

When troubleshooting, identify whether the problem involves the main request path or the replay proxy.

## 13. Troubleshooting Recursion Problems

Recursive scans can behave unexpectedly when the target does not provide the expected directory structure or redirect behavior.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -recursion \
  -recursion-depth 2
```

Possible causes of unexpected recursion behavior:

- The URL does not end with `FUZZ`.
- The target does not return suitable directory responses.
- The selected recursion strategy does not match the application.
- The recursion depth is too restrictive.
- The target returns custom responses that complicate detection.

The academy server uses simplified application routes. It does not provide a realistic nested directory structure.

Therefore, limited recursion behavior in this environment is expected.

## 14. Troubleshooting Encoding Problems

Incorrect encoding configuration may produce unexpected payload values.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/output-lab.txt \
  -enc 'FUZZ:urlencode'
```

When debugging encoding:

1. Check the keyword name.
2. Verify the encoder name.
3. Inspect the expected payload.
4. Confirm the encoding order.
5. Compare the generated request with the intended request.

For a chain of encoders, remember that operations are applied from left to right.

A payload that is encoded twice may not match the application's expected input format.

## 15. Troubleshooting Custom Input Providers

FFUF supports external commands as input providers.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -input-cmd 'printf "admin\nuser\nguest\n"' \
  -input-num 3
```

If custom input does not work as expected, check:

- Is the external command valid?
- Does the command execute successfully?
- Does it produce the intended payload?
- Is the number of executions correct?
- Is `FFUF_NUM` used correctly?
- Does the command produce one intended payload per execution?

For shell-based commands, also consider the shell environment and command dependencies.

Test the external command independently before connecting it to FFUF.

## 16. Troubleshooting Output Problems

A scan may complete successfully while its output file is missing or contains unexpected data.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -o reports/troubleshooting-results.json \
  -of json
```

Check:

- Is the output directory present?
- Does the current user have write permission?
- Is the selected output format supported?
- Is the output path correct?
- Did the scan produce any matching results?
- Is the file being opened with the correct parser?

Inspect the directory:

```bash
ls -l reports/
```

Inspect the generated file:

```bash
cat reports/troubleshooting-results.json
```

For JSON output, validate the file with:

```bash
python -m json.tool reports/troubleshooting-results.json
```

This helps distinguish invalid JSON from an empty or unexpected result set.

## 17. Troubleshooting Decision Table

Use this table as a quick diagnostic reference.

| Symptom | Possible Cause | First Check |
|---|---|---|
| FFUF does not start | Invalid command | `ffuf -h` |
| Target unreachable | Server unavailable | `curl -i` |
| Connection refused | Port not listening | `ss -ltnp` |
| Wordlist error | Incorrect file path | `ls -l` |
| No useful results | Incorrect matcher/filter | Inspect baseline |
| Unexpected 403 responses | Access restrictions | Inspect response |
| HTTP 429 | Rate limiting | Review `-rate` |
| Request timeouts | Slow or unavailable target | Manual request |
| Proxy connection failure | Proxy unavailable | Verify proxy |
| Authentication failure | Invalid session or token | Inspect request |
| Recursion does not continue | Target behavior or configuration | Check recursion requirements |
| Missing output file | Path or permission problem | Inspect output directory |
| Unexpected payload | Encoding or input issue | Test payload independently |

## 18. Practical Lab Exercises

### Exercise 1 — Diagnose an Invalid Command

Run:

```bash
ffuf -u
```

Tasks:

- Observe the error.
- Identify the missing argument.
- Explain why FFUF cannot execute the request.

### Exercise 2 — Diagnose an Invalid URL

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000" \
  -w wordlists/output-lab.txt
```

Tasks:

- Identify the missing fuzzing keyword.
- Correct the URL.
- Run the corrected command.

### Exercise 3 — Diagnose a Missing Wordlist

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/not-found.txt
```

Tasks:

- Identify the file-path problem.
- Inspect the wordlist directory.
- Replace the path with an existing wordlist.

### Exercise 4 — Diagnose a Connection Failure

Stop the academy server and run:

```bash
curl -i http://127.0.0.1:8000/
```

Tasks:

- Record the connection error.
- Explain why the server cannot respond.
- Restart the academy server.
- Verify connectivity again.

### Exercise 5 — Investigate Unexpected HTTP Responses

Run:

```bash
curl -i http://127.0.0.1:8000/unknown-test-path
```

Then:

```bash
curl -i http://127.0.0.1:8000/admin
```

Tasks:

- Compare the status codes.
- Compare the response bodies.
- Explain why a successful HTTP connection does not prove that a resource exists.

### Exercise 6 — Investigate a Rate Configuration

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -rate 2
```

Tasks:

- Explain the purpose of `-rate`.
- Record the observed execution behavior.
- Explain why the configured rate is not a guaranteed throughput.

### Exercise 7 — Investigate a Timeout Configuration

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -timeout 2
```

Tasks:

- Explain the timeout setting.
- Compare it with a manual request.
- Identify when a timeout might be too restrictive.

### Exercise 8 — Investigate Matcher and Filter Problems

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -mc 404
```

Tasks:

- Explain why this configuration may produce unexpected results.
- Inspect the application's actual responses.
- Select a matcher appropriate to the behavior you observed.

### Exercise 9 — Diagnose an Output Problem

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -o reports/troubleshooting-results.json \
  -of json
```

Tasks:

- Verify the output file.
- Inspect the JSON structure.
- Validate the JSON.
- Explain what to check if the file is missing.

### Exercise 10 — Complete Troubleshooting Workflow

Run a normal scan:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -t 5 \
  -rate 5 \
  -sa
```

Then intentionally introduce one configuration problem.

Examples:

- Incorrect wordlist path.
- Invalid target port.
- Missing `FUZZ` keyword.
- Invalid output directory.

Tasks:

1. Record the error.
2. Identify the likely cause.
3. Change only the relevant configuration.
4. Repeat the scan.
5. Verify that the issue is resolved.

## 19. Lab Report

Create:

```text
reports/troubleshooting-lab.md
```

Use this template:

```markdown
# Troubleshooting Lab Report

## 1. Environment
- FFUF version:
- Operating system:
- Target:
- Lab server status:

## 2. Command Syntax
- Error:
- Cause:
- Correction:

## 3. Target Connectivity
- Error:
- Cause:
- Diagnostic command:
- Correction:

## 4. Wordlist Problems
- Error:
- Cause:
- Correction:

## 5. HTTP Response Problems
- Observed status codes:
- Baseline response:
- Unexpected behavior:

## 6. Rate and Timeout Problems
- Rate configuration:
- Timeout configuration:
- Observations:

## 7. Matcher and Filter Problems
- Matcher:
- Filter:
- Unexpected result:
- Correction:

## 8. Proxy and Authentication
- Configuration:
- Observed problem:
- Investigation:

## 9. Output Problems
- Output format:
- Output path:
- Validation result:

## 10. Final Troubleshooting Scenario
- Initial problem:
- Root cause:
- Applied correction:
- Verification:

## 11. Conclusion
- Most common problem encountered:
- Most useful diagnostic command:
- Most important troubleshooting lesson:
```

## 20. Common Troubleshooting Mistakes

### Mistake 1 — Changing Multiple Options at Once

Changing several settings makes it difficult to identify the actual cause.

Change one relevant setting at a time.

### Mistake 2 — Assuming Every Error Comes From FFUF

The problem may originate from the application, network, operating system, or proxy.

### Mistake 3 — Ignoring the Baseline Response

Without a baseline, unexpected results can be difficult to interpret.

### Mistake 4 — Treating HTTP 404 as a Connection Failure

A 404 response means the server responded but did not find the requested resource.

### Mistake 5 — Increasing Timeouts Without Investigation

A longer timeout cannot fix a stopped server or incorrect destination.

### Mistake 6 — Ignoring Wordlist Quality

An empty or irrelevant wordlist can produce unhelpful results even when FFUF works correctly.

### Mistake 7 — Ignoring HTTP 429

Rate limiting should be treated as a signal to review the request rate and authorized testing conditions.

### Mistake 8 — Assuming a Successful Scan Means Correct Results

A completed scan may still contain false positives or misleading responses.

### Mistake 9 — Skipping Independent Tests

Test the target with `curl`, inspect files with standard shell commands, and verify proxy availability independently.

### Mistake 10 — Failing to Document Corrections

Record the original error, root cause, correction, and verification result.

This makes troubleshooting repeatable.

## 21. Knowledge Check

1. What are the four main stages of a troubleshooting workflow?
2. How can you verify the FFUF version?
3. How can you manually test a target endpoint?
4. Which command helps inspect listening ports on Linux?
5. How can you verify whether a wordlist exists?
6. What is the difference between HTTP 404 and a connection failure?
7. What does HTTP 429 indicate?
8. Why should you inspect the baseline response?
9. What is the purpose of `-timeout`?
10. How can you identify a missing output file's likely cause?
11. What is the difference between `-x` and `-replay-proxy`?
12. Why can recursion behave differently across applications?
13. How should you investigate an unexpected payload?
14. Why should you change one configuration variable at a time?
15. Why is independent verification important?

## 22. Key Takeaways

- Troubleshooting should follow a systematic process.
- Verify command syntax before execution.
- Test the target independently with tools such as `curl`.
- Inspect wordlist paths, contents, and permissions.
- Understand HTTP status codes before interpreting scan results.
- Use baseline responses to identify unexpected behavior.
- Review request rates when HTTP 429 appears.
- Investigate timeouts before increasing timeout values.
- Diagnose proxy and authentication problems independently.
- Validate output files and formats.
- Change one relevant configuration at a time.
- Document every correction and verify the result.

## 23. References

- [FFUF Official Documentation](https://github.com/ffuf/ffuf)
- [FFUF CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Performance and Rate](https://github.com/ffuf/ffuf/wiki/Performance-and-rate)

## 24. Next Lesson

**62 - Complete Web Fuzzing Workflow**

In the next lesson, you will combine the concepts and techniques learned throughout the academy into a structured web fuzzing workflow.

You will practice:

- Preparing an authorized testing environment.
- Planning fuzzing objectives.
- Selecting appropriate wordlists.
- Performing directory and file discovery.
- Testing HTTP headers and cookies.
- Fuzzing GET and POST parameters.
- Working with JSON APIs.
- Configuring matchers and filters.
- Managing authentication and proxies.
- Controlling performance.
- Processing and documenting results.

The objective is to connect individual FFUF features into a complete and repeatable testing process.

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>