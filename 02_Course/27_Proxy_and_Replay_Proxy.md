# 27 - Proxy and Replay Proxy

> **FFUF Master Academy — Course 27**

## 1. Introduction

During web application fuzzing, it is often useful to inspect HTTP traffic outside the terminal.

A proxy allows HTTP requests and responses to pass through an intermediary server.

This makes it possible to:

- Inspect outgoing HTTP requests.
- Analyze server responses.
- Debug request construction.
- Examine authentication headers and cookies.
- Send selected requests to interception tools.
- Investigate interesting responses manually.

FFUF supports proxy integration through two important options:

- `-x` — Routes FFUF traffic through a proxy.
- `-replay-proxy` — Sends matched requests through a separate proxy for further inspection.

This lesson explains how these options work and when to use each one.

## 2. Understanding a Proxy

A proxy acts as an intermediary between a client and a destination server.

Without a proxy, FFUF communicates directly with the target.

```text
FFUF
  |
  | HTTP Request
  v
Target Server
  |
  | HTTP Response
  v
FFUF
```

When a proxy is configured, the communication path changes:

```text
FFUF
  |
  | HTTP Request
  v
Proxy Server
  |
  | Forwarded Request
  v
Target Server
  |
  | HTTP Response
  v
Proxy Server
  |
  | Forwarded Response
  v
FFUF
```

The proxy can observe and potentially modify the traffic passing through it, depending on its configuration and capabilities.

## 3. Why Use a Proxy with FFUF?

A proxy is particularly useful when command-line output does not provide enough information to understand an application's behavior.

For example, FFUF may report:

```text
Status: 200
Size: 1520
Words: 120
Lines: 35
```

However, you may want to inspect:

- The exact HTTP request.
- Request headers.
- Cookie values.
- Redirect locations.
- Response headers.
- Response body content.
- Authentication behavior.

An interception proxy provides a graphical environment for examining these details.

### Common Use Cases

| Use Case | Benefit |
|---|---|
| Request inspection | Examine the actual HTTP request |
| Response analysis | Inspect response headers and body |
| Authentication debugging | Verify cookies and authorization headers |
| Request modification | Modify a request for controlled testing |
| Manual investigation | Send interesting requests to a repeater tool |
| Troubleshooting | Identify unexpected HTTP behavior |

## 4. Understanding FFUF Proxy Options

FFUF provides two main proxy-related options.

| Option | Description |
|---|---|
| `-x` | Proxy URL for FFUF's normal HTTP requests |
| `-replay-proxy` | Proxy used to replay matched requests |

Although both options accept proxy URLs, their purposes are different.

### `-x`

Routes the normal fuzzing traffic through the specified proxy.

### `-replay-proxy`

Sends only requests that pass FFUF's matching and filtering conditions through another proxy.

Understanding this distinction is essential when choosing the correct option.

## 5. Using the `-x` Option

The `-x` option configures a proxy for FFUF.

### General Syntax

```bash
-x PROXY_URL
```

The supported proxy schemes include:

- HTTP
- HTTPS
- SOCKS5

### Basic HTTP Proxy Example

```bash
ffuf \
  -x http://127.0.0.1:8080 \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ
```

In this example:

1. FFUF reads payloads from `wordlist.txt`.
2. Each payload replaces `FUZZ`.
3. FFUF sends its requests through the proxy at `127.0.0.1:8080`.
4. The proxy forwards the requests to the target.

The target application is listening on port `8000`, while the proxy is listening on port `8080`.

These are separate services.

### Understanding the Configuration

| Component | Value |
|---|---|
| Proxy address | `127.0.0.1` |
| Proxy port | `8080` |
| Target address | `127.0.0.1` |
| Target port | `8000` |
| Fuzzing keyword | `FUZZ` |

The proxy address must match the address and port where the proxy listener is running.

## 6. Using FFUF with Burp Suite

<AsyncImage query="Burp Suite Proxy HTTP history interface screenshot" aspectRatio="16:9" width="100%" />

**Burp Suite** is an interception proxy commonly used for web application security testing.

It provides tools for:

- Intercepting HTTP requests.
- Inspecting HTTP history.
- Modifying requests.
- Replaying requests.
- Comparing responses.

### Step 1 — Start Burp Suite

Open Burp Suite and navigate to:

```text
Proxy → Proxy settings → Proxy listeners
```

Verify that a proxy listener is running.

A common local configuration is:

```text
127.0.0.1:8080
```

The exact address and port depend on your Burp configuration.

### Step 2 — Configure FFUF

Use the listener address with `-x`.

```bash
ffuf \
  -x http://127.0.0.1:8080 \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ
```

### Step 3 — Inspect HTTP History

In Burp Suite, open:

```text
Proxy → HTTP history
```

You can inspect the requests and responses passing through the proxy.

### Step 4 — Analyze a Request

Select a request and examine:

- HTTP method
- Request URL
- Headers
- Cookies
- Request body
- Response status
- Response headers
- Response body

This helps verify that FFUF is sending the intended request.

### Important Consideration

When using HTTPS targets, Burp must be configured to handle the TLS connection appropriately.

For HTTPS interception, the proxy's certificate authority may need to be trusted by the client.

Do not disable TLS verification as a routine workaround. Configure the proxy and certificate trust correctly.

## 7. Using SOCKS5 Proxies

FFUF also supports SOCKS5 proxies.

SOCKS5 operates at a lower level than an HTTP-specific proxy and can forward different types of network traffic.

### Basic SOCKS5 Example

```bash
ffuf \
  -x socks5://127.0.0.1:1080 \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ
```

In this example:

- `127.0.0.1` is the proxy host.
- `1080` is the proxy port.
- `socks5` specifies the proxy protocol.

### SOCKS5 with Remote DNS Resolution

FFUF also accepts the `socks5h` scheme for the replay proxy.

The `h` indicates that hostname resolution is performed through the SOCKS proxy.

Example:

```bash
ffuf \
  -replay-proxy socks5h://127.0.0.1:1080 \
  -w wordlist.txt \
  -u http://example.local/FUZZ
```

This can be useful when the proxy environment is responsible for resolving destination hostnames.

Use a proxy configuration that is supported by the specific FFUF option and version.

## 8. Understanding Replay Proxy

The `-replay-proxy` option works differently from `-x`.

Instead of routing every normal fuzzing request through the proxy, FFUF sends selected requests through the replay proxy.

A request is selected when:

1. Its response matches the configured matcher conditions.
2. Its response is not removed by the configured filters.

### General Syntax

```bash
-replay-proxy PROXY_URL
```

### Basic Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -replay-proxy http://127.0.0.1:8080
```

In this example:

1. FFUF sends the normal fuzzing requests.
2. FFUF receives and analyzes each response.
3. Matcher conditions determine which responses qualify.
4. Filter conditions remove unwanted results.
5. Requests associated with the remaining matches are sent through the replay proxy.

This helps keep unnecessary requests out of the proxy's history.

## 9. Why Use Replay Proxy Instead of `-x`?

Imagine a wordlist containing 50,000 entries.

If every request is sent through Burp Suite, the HTTP history can become difficult to analyze.

Most requests may return uninteresting responses.

Replay Proxy provides a more selective workflow.

```text
             FFUF
               |
               v
        Send Fuzzing Request
               |
               v
        Receive HTTP Response
               |
               v
         Apply Matchers
               |
               v
          Apply Filters
               |
         +-----+-----+
         |           |
       Removed     Matched
         |           |
         v           v
      Discard    Replay Proxy
                     |
                     v
                Burp / ZAP
                     |
                     v
               Manual Analysis
```

### Comparison

| Feature | `-x` | `-replay-proxy` |
|---|---|---|
| Routes normal fuzzing requests | Yes | No |
| Sends selected requests to a proxy | Not selectively | Yes |
| Uses matcher conditions for selection | No | Yes |
| Uses filter conditions for selection | No | Yes |
| Useful for inspecting all traffic | Yes | No |
| Useful for inspecting interesting results | Possible, but noisy | Yes |

The two options solve different problems.

## 10. Understanding Matchers and Filters with Replay Proxy

Replay Proxy depends on FFUF's response matching and filtering logic.

For example:

```bash
ffuf \
  -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200,301,302 \
  -fc 404 \
  -replay-proxy http://127.0.0.1:8080
```

This configuration:

- Matches HTTP status codes `200`, `301`, and `302`.
- Filters out responses with status code `404`.
- Sends the remaining matched requests through the replay proxy.

### Important Detail

A matcher determines which responses qualify for consideration.

A filter removes responses that would otherwise qualify.

Replay Proxy operates after these checks.

Therefore, changing matcher or filter settings can change which requests reach the proxy.

## 11. Using Replay Proxy with Burp Suite

<AsyncImage query="Burp Suite Repeater HTTP request response editor interface screenshot" aspectRatio="16:9" width="100%" />

Replay Proxy is particularly useful when you want to investigate a small number of interesting results manually.

### Step 1 — Configure Burp Suite

Start Burp Suite and verify that its proxy listener is running.

For example:

```text
127.0.0.1:8080
```

### Step 2 — Run FFUF

```bash
ffuf \
  -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200,301,302,403 \
  -replay-proxy http://127.0.0.1:8080
```

### Step 3 — Review Burp HTTP History

Open:

```text
Proxy → HTTP history
```

The replayed requests should appear in the proxy history.

### Step 4 — Send an Interesting Request to Repeater

Select a request and send it to Burp Repeater.

### Step 5 — Perform Manual Analysis

You can now investigate:

- Alternative HTTP methods.
- Additional request headers.
- Parameter behavior.
- Authentication requirements.
- Redirect behavior.
- Response differences.

Replay Proxy is useful for moving from automated discovery to controlled manual investigation.

## 12. Using OWASP ZAP as a Replay Proxy

<AsyncImage query="OWASP ZAP HTTP history sites request response interface screenshot" aspectRatio="16:9" width="100%" />

**OWASP ZAP** is another interception proxy that can be used with FFUF.

The general workflow is similar to Burp Suite.

### Example

Assume ZAP is listening on:

```text
127.0.0.1:8080
```

Run:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200,301,302 \
  -replay-proxy http://127.0.0.1:8080
```

ZAP receives the selected requests and allows you to inspect their behavior.

### Burp Suite vs. OWASP ZAP

| Feature | Burp Suite | OWASP ZAP |
|---|---|---|
| HTTP interception | Yes | Yes |
| Request modification | Yes | Yes |
| Manual request replay | Repeater | Request Editor / Resend |
| HTTP history | Yes | Yes |
| FFUF integration | Yes | Yes |

Both tools can be useful. The choice depends on your workflow and available features.

## 13. Proxy Authentication and Configuration

Some proxy servers require authentication.

The exact authentication mechanism depends on the proxy implementation and the capabilities supported by FFUF's HTTP client.

Do not assume that a proxy URL containing username and password will work with every proxy configuration.

For example, a proxy URL may use this general format:

```text
http://username:password@proxy.example.local:8080
```

However, support for proxy authentication should be verified with the actual FFUF version and proxy server.

### Proxy Configuration Checklist

Before running FFUF through a proxy, verify:

- The proxy service is running.
- The listener address is correct.
- The listener port is correct.
- The proxy scheme is supported.
- The target is reachable through the proxy.
- Proxy authentication is configured correctly, if required.
- HTTPS interception is configured correctly when applicable.

## 14. Performance Considerations

Using a proxy can introduce additional overhead.

The impact depends on:

- Proxy processing capacity.
- Network latency.
- TLS interception.
- Request volume.
- Number of concurrent FFUF workers.
- Proxy history and logging configuration.

### Using a Proxy with High Concurrency

For example:

```bash
ffuf \
  -x http://127.0.0.1:8080 \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 20 \
  -rate 50
```

This limits the concurrency to 20 workers and the request rate to 50 requests per second.

These values are examples, not recommended defaults.

The proxy may become the bottleneck before FFUF reaches its configured limits.

### Recommended Approach

- Start with a low request rate.
- Verify that the proxy can handle the traffic.
- Increase concurrency gradually.
- Monitor proxy and target behavior.
- Avoid overwhelming the application or proxy.

## 15. Common Proxy Errors

| Problem | Possible Cause | Solution |
|---|---|---|
| Connection refused | Proxy is not running | Start the proxy service |
| Incorrect proxy address | Wrong host or port | Verify listener settings |
| Requests do not appear in Burp | FFUF is not using the expected proxy | Check `-x` or `-replay-proxy` |
| HTTPS certificate errors | TLS trust configuration is incorrect | Configure certificate trust |
| Slow fuzzing | Proxy processing overhead | Reduce concurrency or request rate |
| Too many requests in history | Normal traffic is routed through the proxy | Consider Replay Proxy |
| No requests appear through Replay Proxy | No responses pass the matcher/filter conditions | Review matcher and filter settings |
| Proxy authentication failure | Incorrect or unsupported authentication configuration | Verify proxy requirements |

## 16. Practical Workflow

A structured workflow helps choose the correct proxy configuration.

### Step 1 — Test FFUF Without a Proxy

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Verify that the target is reachable.

### Step 2 — Route All Traffic Through a Proxy

```bash
ffuf \
  -x http://127.0.0.1:8080 \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Inspect the traffic in your proxy tool.

### Step 3 — Use Replay Proxy

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200,301,302 \
  -replay-proxy http://127.0.0.1:8080
```

Compare the proxy history with the normal FFUF output.

### Step 4 — Analyze Selected Requests

Send interesting requests to a manual request editor or repeater.

Investigate their headers, parameters, and responses.

### Step 5 — Compare the Two Approaches

Run the same controlled test with `-x` and `-replay-proxy`.

Observe:

- Which requests reach the proxy.
- How much traffic appears in proxy history.
- How matcher and filter settings affect replay.
- How proxy overhead affects execution.

## 17. Common Mistakes

| Mistake | Explanation | Solution |
|---|---|---|
| Confusing `-x` with `-replay-proxy` | They have different traffic-routing behavior | Choose the option based on your objective |
| Using the wrong proxy port | FFUF cannot reach the listener | Verify the configured port |
| Assuming Replay Proxy receives every request | Only matched and non-filtered requests are replayed | Review matchers and filters |
| Ignoring HTTPS configuration | TLS interception may fail | Configure certificate trust |
| Using excessive concurrency | The proxy may become overloaded | Adjust `-t` and `-rate` |
| Ignoring proxy authentication | The proxy may reject requests | Verify authentication requirements |
| Expecting all request details in terminal output | FFUF output is not a complete HTTP inspection interface | Use Burp or ZAP |

## 18. Practical Exercise

Use a local test application and a proxy listener that you control.

### Task 1 — Configure a Local Proxy

Start Burp Suite or OWASP ZAP.

Verify that a listener is running on:

```text
127.0.0.1:8080
```

### Task 2 — Route All Requests Through the Proxy

Run:

```bash
ffuf \
  -x http://127.0.0.1:8080 \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Inspect the requests in the proxy history.

### Task 3 — Use SOCKS5

If you have a local SOCKS5 proxy available, run:

```bash
ffuf \
  -x socks5://127.0.0.1:1080 \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Compare the behavior with the HTTP proxy configuration.

### Task 4 — Use Replay Proxy

Run:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200,301,302 \
  -replay-proxy http://127.0.0.1:8080
```

Observe which requests appear in the proxy history.

### Task 5 — Compare `-x` and `-replay-proxy`

Explain:

1. Why does `-x` send all normal fuzzing traffic through a proxy?
2. Why does Replay Proxy send only selected requests?
3. How do matchers and filters affect Replay Proxy?
4. When is each option more useful?

### Task 6 — Manual Request Analysis

Select an interesting request from the proxy history.

Inspect:

- Request method.
- Request path.
- Headers.
- Cookies.
- Response status.
- Response headers.
- Response body.

Send the request to the proxy's manual replay tool and investigate its behavior.

## 19. Key Takeaways

- A proxy acts as an intermediary between FFUF and the target.
- FFUF supports HTTP, HTTPS, and SOCKS5 proxy configurations.
- `-x` routes normal fuzzing requests through a proxy.
- `-replay-proxy` sends matched and non-filtered requests through a separate proxy.
- Replay Proxy helps reduce unnecessary traffic in proxy history.
- Matchers and filters determine which requests are replayed.
- Burp Suite and OWASP ZAP can be used for manual HTTP analysis.
- HTTPS interception requires appropriate TLS certificate configuration.
- Proxy performance can affect fuzzing speed.
- Concurrency and request rate should be adjusted according to proxy capacity.

## 20. Next Lesson

In the next lesson, we will explore **Rate Limiting and Performance**.

We will learn how to control request speed, configure concurrency, manage delays, and balance FFUF performance with the stability of the target application.

## References

- [FFUF Official Documentation — Proxy and Replay Proxy](https://github.com/ffuf/ffuf/wiki)
- [FFUF Official CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [Burp Suite Documentation](https://portswigger.net/burp/documentation)
- [OWASP ZAP Documentation](https://www.zaproxy.org/docs/)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>