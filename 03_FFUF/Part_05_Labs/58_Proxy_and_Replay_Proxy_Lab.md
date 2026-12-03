# 58 - Proxy and Replay Proxy Lab

> **FFUF Master Academy — Part 05: Practical Labs**

## 1. Introduction

A proxy acts as an intermediary between a client and a destination server.

During an authorized web security assessment, proxies are useful for observing, inspecting, and analyzing HTTP traffic.

FFUF supports two important proxy-related options:

- `-x` — Routes FFUF requests through a configured proxy.
- `-replay-proxy` — Sends requests that pass FFUF's matching and filtering logic through a second proxy.

These options serve different purposes.

In this lesson, you will learn how to:

- Understand proxy-based request routing.
- Configure HTTP and SOCKS5 proxies.
- Inspect FFUF traffic using an interception proxy.
- Understand the difference between `-x` and `-replay-proxy`.
- Forward only interesting results to Burp Suite or OWASP ZAP.
- Analyze requests in an interception proxy.
- Control traffic volume.
- Troubleshoot proxy connectivity.

All exercises use local lab targets and proxies. Only inspect traffic belonging to systems you own or have explicit authorization to test.

## 2. Understanding a Proxy

Without a proxy, FFUF communicates directly with the target:

```text
FFUF
  |
  v
Target Application
```

With a proxy, the communication path changes:

```text
FFUF
  |
  v
Proxy
  |
  v
Target Application
```

The proxy receives the request and forwards it to the destination.

Depending on its capabilities, the proxy can provide:

- Request inspection.
- Response inspection.
- HTTP history.
- Request modification.
- Response analysis.
- Manual request replay.
- Traffic logging.

Common tools include:

- Burp Suite.
- OWASP ZAP.
- mitmproxy.

## 3. Preparing the Lab Environment

For this lesson, you need:

1. FFUF installed.
2. The academy's local HTTP server.
3. A proxy application.
4. A small wordlist.

The existing academy server uses:

```text
http://127.0.0.1:8000
```

For the proxy examples, we will use:

```text
127.0.0.1:8080
```

This is an example proxy listener address. Your actual proxy must be running and listening on that address before you execute the commands.

### 3.1 Check the Target

Verify that the academy server is running:

```bash
curl http://127.0.0.1:8000/
```

### 3.2 Check FFUF

```bash
ffuf -V
```

### 3.3 Prepare a Small Wordlist

Create:

```text
wordlists/proxy-lab.txt
```

Contents:

```text
admin
dashboard
login
api
robots.txt
```

A small wordlist makes it easier to inspect individual requests.

## 4. Understanding the `-x` Option

FFUF uses:

```text
-x
```

to configure a proxy for its HTTP traffic.

General syntax:

```text
-x PROXY_URL
```

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/proxy-lab.txt \
  -x http://127.0.0.1:8080
```

In this example:

- FFUF generates requests.
- Requests are sent through the proxy.
- The proxy forwards them to the local target.
- The proxy can record the traffic.

The `-x` option supports HTTP and SOCKS5 proxy URLs.

## 5. Configuring an HTTP Proxy

An HTTP proxy URL follows this general structure:

```text
http://HOST:PORT
```

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/proxy-lab.txt \
  -x http://127.0.0.1:8080
```

The proxy listener must be active.

If you use Burp Suite, configure a local proxy listener with:

```text
127.0.0.1:8080
```

Then execute the FFUF command.

### 5.1 What to Observe

Inspect the proxy's HTTP history.

Look for:

- Request method.
- Request path.
- Host header.
- HTTP headers.
- Response status.
- Response size.
- Request sequence.

Each wordlist entry should produce a corresponding fuzzing request when the operation completes normally.

## 6. Configuring a SOCKS5 Proxy

FFUF also supports SOCKS5 proxies.

General syntax:

```text
socks5://HOST:PORT
```

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/proxy-lab.txt \
  -x socks5://127.0.0.1:1080
```

This example assumes a SOCKS5 proxy is running on port `1080`.

The proxy must be configured and accessible.

### 6.1 HTTP vs SOCKS5

| Feature | HTTP Proxy | SOCKS5 Proxy |
|---|---|---|
| Protocol | HTTP proxy protocol | SOCKS protocol |
| FFUF option | `-x` | `-x` |
| Example URL | `http://127.0.0.1:8080` | `socks5://127.0.0.1:1080` |
| Typical use | HTTP inspection | General proxy routing |

The correct choice depends on the proxy application and its configured listener.

## 7. Understanding Burp Suite Integration

<text></text>

<text>Burp Suite is an interception proxy commonly used for inspecting HTTP requests and responses.</text>

<text>It provides tools such as:</text>

- Proxy HTTP history.
- Intercept.
- Repeater.
- Decoder.
- Comparer.

<text></text>

<text>For this lab, the most important feature is HTTP history.</text>

### 7.1 Configure the Proxy Listener

Open Burp Suite and locate its proxy listener configuration.

Configure or verify:

```text
127.0.0.1:8080
```

Ensure that the listener is running.

### 7.2 Send FFUF Traffic Through Burp

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/proxy-lab.txt \
  -x http://127.0.0.1:8080
```

Open Burp's HTTP history.

You should be able to inspect the requests forwarded through the proxy.

### 7.3 Inspect Individual Requests

Select a request and examine:

- Request line.
- Headers.
- URL path.
- Response status.
- Response body.

For example, a generated request may look like:

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: Fuzz Faster U Fool
```

The exact headers may differ depending on FFUF's version and configuration.

## 8. Understanding the `-replay-proxy` Option

The second important option is:

```text
-replay-proxy
```

Unlike `-x`, this option does not route every original fuzzing request through the specified proxy.

Instead, FFUF first performs its normal request and response analysis.

Requests that:

1. Match the configured matcher conditions.
2. Are not excluded by the configured filters.

are then sent through the replay proxy.

Conceptual workflow:

```text
              FFUF
                |
                v
         Original Request
                |
                v
          Target Server
                |
                v
          HTTP Response
                |
                v
       Matcher and Filter Logic
                |
         +------+------+
         |             |
      Excluded       Selected
         |             |
         v             v
       Ignore      Replay Proxy
                       |
                       v
                 Proxy History
```

This is useful when a large scan produces many responses but only a small subset needs manual inspection.

## 9. Running a Replay Proxy Scan

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/proxy-lab.txt \
  -replay-proxy http://127.0.0.1:8080
```

FFUF sends its original fuzzing requests to the target.

Requests that survive matcher and filter processing are sent through the replay proxy.

The proxy can then record those replayed requests.

### 9.1 Why Use Replay Proxy?

Imagine a scan containing 10,000 entries.

You may not want every request to appear in Burp's history.

Instead, you may only want to inspect responses that match a particular status code.

Replay proxy helps reduce unnecessary proxy history entries.

## 10. Combining Replay Proxy With Matchers

FFUF matchers determine which responses are considered interesting.

For example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/proxy-lab.txt \
  -mc 200 \
  -replay-proxy http://127.0.0.1:8080
```

Here:

- FFUF sends the original requests.
- Responses with status code 200 are selected.
- Selected requests are replayed through the proxy.

You can also match multiple status codes:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/proxy-lab.txt \
  -mc 200,301,403 \
  -replay-proxy http://127.0.0.1:8080
```

Only requests whose responses satisfy the matcher and filter conditions are replayed.

## 11. Combining Replay Proxy With Filters

Filters exclude responses from the results.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/proxy-lab.txt \
  -mc all \
  -fc 404 \
  -replay-proxy http://127.0.0.1:8080
```

In this example:

- All response status codes are initially eligible.
- HTTP 404 responses are filtered out.
- Remaining requests can be replayed through the proxy.

This is useful when you want to inspect responses other than the application's normal not-found response.

The matcher and filter configuration determines what reaches the replay proxy.

## 12. Understanding `-x` vs `-replay-proxy`

This distinction is essential.

| Feature | `-x` | `-replay-proxy` |
|---|---|---|
| Purpose | Route original traffic through a proxy | Replay selected requests through another proxy |
| Original requests | Proxied | Sent through normal FFUF request path |
| Selection based on matchers | No | Yes |
| Selection based on filters | No | Yes |
| Typical use | Inspect all traffic | Inspect selected results |
| Common workflow | Proxy-based scanning | Focused manual analysis |

### 12.1 Using `-x`

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/proxy-lab.txt \
  -x http://127.0.0.1:8080
```

Every original request uses the configured proxy.

### 12.2 Using `-replay-proxy`

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/proxy-lab.txt \
  -mc 200 \
  -replay-proxy http://127.0.0.1:8080
```

Only requests selected by matcher and filter logic are replayed through the configured proxy.

## 13. Using Replay Proxy With Burp Repeater

A useful workflow is:

```text
FFUF Scan
   |
   v
Identify Interesting Responses
   |
   v
Replay Proxy
   |
   v
Burp HTTP History
   |
   v
Send Selected Request to Repeater
   |
   v
Manual Inspection
```

Burp Repeater allows you to manually modify and resend a request.

For example, you can examine:

- Headers.
- Cookies.
- HTTP methods.
- Query parameters.
- Request bodies.
- Response behavior.

The purpose is to investigate selected findings in more detail.

Do not assume that a matched response represents a vulnerability. It is only a candidate for further analysis.

## 14. Using OWASP ZAP

OWASP ZAP can also act as an HTTP interception proxy.

The workflow is similar:

1. Start ZAP.
2. Configure its local proxy listener.
3. Identify the listener address and port.
4. Configure FFUF with `-x` or `-replay-proxy`.
5. Inspect the recorded requests.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/proxy-lab.txt \
  -replay-proxy http://127.0.0.1:8080
```

The listener address must match your actual ZAP configuration.

## 15. Proxy Traffic and Request Volume

Proxying does not reduce the number of original fuzzing requests.

For example, a wordlist containing 100 entries can generate approximately 100 original requests.

With `-x`:

```text
100 Original Requests
       |
       v
100 Requests Through Proxy
```

With `-replay-proxy`, suppose 10 responses survive the matcher and filter configuration:

```text
100 Original Requests
       |
       v
100 Responses Analyzed
       |
       v
10 Selected Requests
       |
       v
10 Replay Proxy Requests
```

This is a simplified example assuming all requests complete successfully and there are no retries or additional traffic.

Replay proxy reduces the number of requests sent to the secondary proxy. It does not eliminate the original fuzzing traffic.

## 16. Proxy Troubleshooting

### Problem 1 — Connection Refused

Possible causes:

- Proxy application is not running.
- Listener is disabled.
- Incorrect IP address.
- Incorrect port.
- Firewall rules block the connection.

Check the proxy listener configuration.

### Problem 2 — No Requests Appear in Proxy History

Possible causes:

- Incorrect proxy address.
- FFUF is not using the expected proxy option.
- Matcher conditions exclude all responses when using replay proxy.
- Filters remove all eligible responses.
- The scan did not generate requests successfully.

### Problem 3 — HTTPS Certificate Errors

When an interception proxy terminates HTTPS connections, certificate trust may become relevant.

The proxy may present a certificate signed by its own CA.

For controlled local HTTPS testing, configure the appropriate trust relationship rather than disabling certificate verification as a general workaround.

### Problem 4 — Replay Proxy Receives No Requests

Review:

- Matcher configuration.
- Filter configuration.
- Target response behavior.
- Proxy listener status.

Remember that replay proxy only forwards selected requests.

### Problem 5 — Unexpected Proxy History Volume

Check whether you configured:

```text
-x
```

or:

```text
-replay-proxy
```

They have different traffic-routing behavior.

### Problem 6 — Proxy and Target Use Different Network Namespaces

If FFUF runs inside WSL, Docker, or another isolated environment, `127.0.0.1` may refer to a different network namespace.

Verify that the proxy is reachable from the environment running FFUF.

## 17. Practical Lab Exercises

### Exercise 1 — Start a Proxy Listener

Start Burp Suite or OWASP ZAP.

Configure a local listener using:

```text
127.0.0.1:8080
```

Confirm that it is running.

### Exercise 2 — Run FFUF Through an HTTP Proxy

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/proxy-lab.txt \
  -x http://127.0.0.1:8080
```

Inspect the requests in the proxy history.

### Exercise 3 — Identify Request Components

Select a recorded request.

Record:

- HTTP method.
- Request path.
- Host header.
- User-Agent.
- Response status.
- Response size.

### Exercise 4 — Configure a SOCKS5 Proxy

If a local SOCKS5 proxy is available, run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/proxy-lab.txt \
  -x socks5://127.0.0.1:1080
```

Verify connectivity before running the scan.

### Exercise 5 — Run a Replay Proxy Scan

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/proxy-lab.txt \
  -replay-proxy http://127.0.0.1:8080
```

Compare the proxy history with the FFUF output.

### Exercise 6 — Replay Only HTTP 200 Responses

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/proxy-lab.txt \
  -mc 200 \
  -replay-proxy http://127.0.0.1:8080
```

Inspect the requests that reach the replay proxy.

The academy server contains several simple routes. Results depend on the actual responses returned by the local server.

### Exercise 7 — Exclude HTTP 404 Responses

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/proxy-lab.txt \
  -mc all \
  -fc 404 \
  -replay-proxy http://127.0.0.1:8080
```

Compare the selected requests with Exercise 5.

### Exercise 8 — Compare `-x` and `-replay-proxy`

Run both configurations separately.

Record:

- Number of original requests.
- Number of proxy history entries.
- Matcher configuration.
- Filter configuration.
- Differences in request routing.

### Exercise 9 — Inspect a Selected Request in Repeater

In Burp Suite:

1. Select a replayed request from HTTP history.
2. Send it to Repeater.
3. Inspect its request and response.
4. Make a harmless change to a test parameter.
5. Resend it to your local lab server.
6. Compare the response.

### Exercise 10 — Verify Installed Options

Run:

```bash
ffuf -h
```

Find:

- `-x`
- `-replay-proxy`

Record their descriptions from your installed version.

## 18. Lab Report

Create:

```text
reports/proxy-and-replay-proxy-lab.md
```

Use this template:

```markdown
# Proxy and Replay Proxy Lab Report

## 1. Environment
- FFUF version:
- Operating system:
- Target:
- Proxy application:

## 2. Proxy Configuration
- Proxy type:
- Listener address:
- Listener port:
- Listener status:

## 3. HTTP Proxy Test
- FFUF command:
- Number of requests:
- Proxy history observations:

## 4. SOCKS5 Proxy Test
- Proxy address:
- Connection result:
- Observations:

## 5. Replay Proxy Test
- FFUF command:
- Matcher configuration:
- Filter configuration:
- Number of replayed requests:

## 6. Request Inspection
- HTTP method:
- Request path:
- Headers:
- Response status:
- Response size:

## 7. Traffic Comparison
- Original request count:
- Proxy request count:
- Replay proxy request count:
- Differences:

## 8. Burp Repeater
- Selected request:
- Manual modification:
- Response comparison:

## 9. Troubleshooting
- Problems encountered:
- Solutions:

## 10. Conclusion
- What does -x do?
- What does -replay-proxy do?
- How do matchers affect replay?
- How do filters affect replay?
- When should each option be used?
```

## 19. Common Mistakes

### Mistake 1 — Confusing `-x` and `-replay-proxy`

`-x` routes original FFUF traffic through a proxy.

`-replay-proxy` forwards selected requests through a secondary proxy.

### Mistake 2 — Using an Inactive Listener

FFUF cannot connect to a proxy that is not listening.

### Mistake 3 — Assuming Replay Proxy Forwards Every Request

Only requests that pass matcher and filter processing are replayed.

### Mistake 4 — Forgetting Matcher and Filter Logic

A restrictive matcher or filter configuration can result in no replayed requests.

### Mistake 5 — Assuming Proxying Reduces Original Traffic

Replay proxy reduces secondary proxy traffic, not the number of original fuzzing requests.

### Mistake 6 — Ignoring Network Namespaces

WSL, Docker, and host operating systems may have different interpretations of localhost.

### Mistake 7 — Treating Every Matched Response as a Vulnerability

A match is an observation that requires further investigation.

### Mistake 8 — Disabling TLS Verification Without Understanding the Cause

Investigate certificate trust and proxy configuration instead of treating verification bypass as a default solution.

## 20. Knowledge Check

1. What is a proxy?
2. What does the `-x` option configure?
3. Which proxy types does FFUF support through `-x`?
4. What does `-replay-proxy` do?
5. What is the main difference between `-x` and `-replay-proxy`?
6. How do matchers affect replay proxy traffic?
7. How do filters affect replay proxy traffic?
8. Why is replay proxy useful during large scans?
9. How can Burp Suite inspect FFUF requests?
10. What is the purpose of Burp Repeater?
11. Does replay proxy reduce original fuzzing traffic?
12. Why might no requests appear in proxy history?

## 21. Key Takeaways

- A proxy acts as an intermediary between FFUF and a target.
- FFUF supports HTTP and SOCKS5 proxies through `-x`.
- `-x` routes original fuzzing traffic through the configured proxy.
- `-replay-proxy` forwards selected requests through a secondary proxy.
- Replay selection depends on matcher and filter processing.
- Burp Suite and OWASP ZAP can inspect replayed requests.
- Repeater supports manual request analysis.
- Replay proxy helps avoid filling proxy history with unnecessary requests.
- Proxy configuration must be reachable from the environment running FFUF.
- A matched response is a candidate for investigation, not proof of a vulnerability.

## 22. References

- [FFUF Official Documentation — Proxy](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Project Repository](https://github.com/ffuf/ffuf)
- [Burp Suite Documentation](https://portswigger.net/burp/documentation)
- [OWASP ZAP Documentation](https://www.zaproxy.org/docs/)

## 23. Next Lesson

**59 - Output Processing Lab**

In the next lesson, you will practice collecting and processing FFUF results.

You will learn how to:

- Save scan results.
- Use JSON output.
- Understand output formats.
- Process results with command-line tools.
- Extract useful fields.
- Organize scan reports.
- Build a reproducible reporting workflow.

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>