# 14 — Proxy Reference

## 1. Overview

A proxy server acts as an intermediary between a client and a destination server.

In web security testing, proxies are commonly used to inspect, capture, modify, and analyze HTTP traffic.

FFUF supports HTTP and SOCKS5 proxies through command-line options.

Proxy integration is particularly useful when working with:

- Burp Suite
- OWASP ZAP
- SOCKS5 proxy servers
- Local debugging proxies
- Network inspection tools
- Controlled testing environments

FFUF provides two primary proxy options:

| Option | Description |
|---|---|
| `-x` | Routes all fuzzing requests through the specified proxy. |
| `-replay-proxy` | Sends matched, non-filtered requests through a separate proxy. |

These options serve different purposes and should not be treated as interchangeable.

---

## 2. Proxy Options Overview

| Option | Purpose |
|---|---|
| `-x` | Configure the primary proxy. |
| `-replay-proxy` | Configure a proxy for replaying matching requests. |

### Supported Proxy Schemes

FFUF supports the following proxy URL schemes:

| Scheme | Description |
|---|---|
| `http://` | HTTP proxy |
| `https://` | HTTPS proxy |
| `socks5://` | SOCKS5 proxy |
| `socks5h://` | SOCKS5 proxy with hostname resolution through the proxy; supported for replay-proxy |

Examples:

```text
http://127.0.0.1:8080
https://proxy.example.local:8443
socks5://127.0.0.1:1080
socks5h://127.0.0.1:1080
```

Always use a proxy scheme supported by the specific FFUF option.

---

## 3. Primary Proxy — `-x`

The `-x` option configures the proxy used for the main fuzzing requests.

Syntax:

```bash
-x PROXY_URL
```

Example:

```bash
ffuf \
  -x http://127.0.0.1:8080 \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

In this example:

- FFUF generates requests using the supplied wordlist.
- Requests are routed through the proxy at `127.0.0.1:8080`.
- The proxy forwards traffic toward the target.
- The proxy can inspect the HTTP communication.

### 3.1 What Happens Without `-x`?

Without a configured primary proxy, FFUF sends requests directly through its normal network connection.

Conceptually:

```text
FFUF
  |
  v
Target Server
```

### 3.2 What Happens With `-x`?

When `-x` is configured:

```text
FFUF
  |
  v
Proxy Server
  |
  v
Target Server
```

The primary proxy handles the main fuzzing traffic.

### 3.3 When to Use `-x`

Use `-x` when:

- You want to inspect every fuzzing request.
- You need to debug request construction.
- You want to observe server responses in an intercepting proxy.
- You are testing through an authorized network proxy.
- You need to route traffic through a SOCKS5 proxy.

---

## 4. HTTP Proxy Configuration

HTTP proxies are commonly used with web application testing tools.

Example:

```bash
ffuf \
  -x http://127.0.0.1:8080 \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

The proxy URL consists of:

```text
http://HOST:PORT
```

Example components:

| Component | Value |
|---|---|
| Scheme | `http` |
| Host | `127.0.0.1` |
| Port | `8080` |

The proxy must be running and listening on the specified address and port.

### 4.1 HTTPS Targets Through an HTTP Proxy

An HTTP proxy can also be used when the target is HTTPS.

Example:

```bash
ffuf \
  -x http://127.0.0.1:8080 \
  -w wordlists/directories.txt \
  -u https://example.local/FUZZ
```

HTTPS traffic through an HTTP proxy commonly uses the CONNECT method to establish a tunnel.

Whether the proxy can inspect encrypted application traffic depends on its TLS configuration and the client's trust configuration.

---

## 5. HTTPS Proxy Configuration

FFUF also accepts an HTTPS proxy URL.

Example:

```bash
ffuf \
  -x https://proxy.example.local:8443 \
  -w wordlists/directories.txt \
  -u https://example.local/FUZZ
```

The difference is the connection between FFUF and the proxy:

| Configuration | Connection to Proxy |
|---|---|
| `http://` | HTTP |
| `https://` | TLS-protected HTTPS |

An HTTPS proxy URL does not automatically mean that the target application is HTTPS. The proxy connection and target connection are separate parts of the network communication.

---

## 6. SOCKS5 Proxy Configuration

FFUF supports SOCKS5 proxies through the `-x` option.

Syntax:

```bash
-x socks5://HOST:PORT
```

Example:

```bash
ffuf \
  -x socks5://127.0.0.1:1080 \
  -w wordlists/directories.txt \
  -u https://example.local/FUZZ
```

### 6.1 When to Use SOCKS5

SOCKS5 may be useful when:

- Working with a local SOCKS5 proxy.
- Routing traffic through an authorized network tunnel.
- Using a proxy that supports general TCP connections.
- Testing applications through a controlled network environment.

### 6.2 SOCKS5 and HTTP Proxies

| Feature | HTTP Proxy | SOCKS5 Proxy |
|---|---|---|
| Proxy protocol | HTTP-based | SOCKS protocol |
| HTTP traffic | Supported | Supported through TCP routing |
| HTTPS tunneling | Supported | Supported |
| General TCP routing | More limited | Supported |
| Common use | Web traffic inspection | General network proxying |

The actual capabilities depend on the proxy implementation.

---

## 7. Replay Proxy — `-replay-proxy`

The `-replay-proxy` option sends only qualifying FFUF requests through a separate proxy.

Unlike `-x`, it does not route every main fuzzing request through that proxy.

Syntax:

```bash
-replay-proxy PROXY_URL
```

Example:

```bash
ffuf \
  -replay-proxy http://127.0.0.1:8080 \
  -w wordlists/directories.txt \
  -u https://example.local/FUZZ
```

### 7.1 How Replay Proxy Works

FFUF processes responses in the following order:

1. Send the original fuzzing request.
2. Receive the response.
3. Evaluate configured matchers.
4. Discard responses that do not match.
5. Evaluate configured filters.
6. Discard responses that match the filters.
7. If `-replay-proxy` is configured, resend the qualifying request through the replay proxy.
8. Display and retain the result.

This allows you to avoid filling the proxy history with every unsuccessful fuzzing request.

### 7.2 Example Workflow

Suppose FFUF performs 1,000 requests.

You configure:

```bash
-mc 200
```

The matcher accepts responses with HTTP status code 200.

If only 25 responses satisfy the matching and filtering conditions, the replay proxy receives those qualifying requests rather than all 1,000 original requests.

The actual number depends on the target responses and all active matcher/filter settings.

### 7.3 When to Use Replay Proxy

Use `-replay-proxy` when:

- You want to inspect promising responses manually.
- You want to reduce proxy history noise.
- You want to send selected requests to Burp Suite or OWASP ZAP.
- You need to investigate potential findings in a graphical repeater.
- You want to separate discovery from manual analysis.

---

## 8. Primary Proxy vs. Replay Proxy

The most important distinction is which requests are routed through each proxy.

| Behavior | `-x` | `-replay-proxy` |
|---|---|---|
| Main fuzzing requests | All routed through proxy | Sent through normal connection |
| Qualifying requests | Also pass through primary proxy | Replayed through the configured proxy |
| Unmatched requests | Pass through primary proxy | Not sent to replay proxy |
| Filtered requests | Pass through primary proxy | Not sent to replay proxy |
| Main purpose | Route and inspect all traffic | Inspect selected requests |

### 8.1 Using Both Options

Both options can be configured in the same FFUF command.

Example:

```bash
ffuf \
  -x http://127.0.0.1:8081 \
  -replay-proxy http://127.0.0.1:8080 \
  -w wordlists/directories.txt \
  -u https://example.local/FUZZ
```

Conceptual workflow:

```text
                  +----------------------+
                  |         FFUF         |
                  +----------------------+
                             |
                             v
                  +----------------------+
                  |   Primary Proxy      |
                  |   127.0.0.1:8081     |
                  +----------------------+
                             |
                             v
                       Target Server
                             |
                             v
                      HTTP Response
                             |
                             v
                  +----------------------+
                  | Matcher / Filter     |
                  +----------------------+
                             |
                   Qualifying response?
                             |
                             v
                  +----------------------+
                  |    Replay Proxy      |
                  |    127.0.0.1:8080    |
                  +----------------------+
```

The replay proxy receives a replay of qualifying requests after the original request has been evaluated.

The diagram represents the logical processing flow, not a guarantee that every proxy will display traffic in the same way.

---

## 9. Integration with Burp Suite

<AsyncImage query="Burp Suite Proxy HTTP history interface screenshot" aspectRatio="16:9" width="100%" />

Burp Suite is commonly used to inspect and manually analyze HTTP requests.

FFUF can integrate with a local Burp proxy through either `-x` or `-replay-proxy`.

### 9.1 Route All Requests Through Burp

Configure Burp Suite to listen on:

```text
127.0.0.1:8080
```

Run:

```bash
ffuf \
  -x http://127.0.0.1:8080 \
  -w wordlists/directories.txt \
  -u https://example.local/FUZZ
```

All main fuzzing requests are routed through Burp.

### 9.2 Send Only Qualifying Requests to Burp

```bash
ffuf \
  -replay-proxy http://127.0.0.1:8080 \
  -w wordlists/directories.txt \
  -u https://example.local/FUZZ
```

This is useful when you want to inspect selected requests without sending the entire fuzzing workload to Burp.

### 9.3 Manual Analysis Workflow

A practical workflow:

1. Start Burp Suite.
2. Configure a local proxy listener.
3. Run FFUF with `-replay-proxy`.
4. Review qualifying requests in Burp's HTTP history.
5. Send interesting requests to Repeater.
6. Modify parameters and headers manually.
7. Analyze the application's response.

### 9.4 TLS Considerations

When intercepting HTTPS traffic, Burp may present a certificate signed by its own certificate authority.

The FFUF runtime must trust the relevant certificate authority for successful TLS interception.

Do not disable certificate validation as a general workaround.

---

## 10. Integration with OWASP ZAP

<AsyncImage query="OWASP ZAP proxy history HTTP requests interface screenshot" aspectRatio="16:9" width="100%" />

OWASP ZAP can also be used as an HTTP proxy for FFUF.

Assume ZAP is listening on:

```text
127.0.0.1:8080
```

### 10.1 Route All Traffic Through ZAP

```bash
ffuf \
  -x http://127.0.0.1:8080 \
  -w wordlists/directories.txt \
  -u https://example.local/FUZZ
```

### 10.2 Replay Selected Requests Through ZAP

```bash
ffuf \
  -replay-proxy http://127.0.0.1:8080 \
  -w wordlists/directories.txt \
  -u https://example.local/FUZZ
```

### 10.3 Why Use ZAP?

ZAP can help with:

- HTTP request inspection
- Response analysis
- Manual request modification
- Repeater-style testing
- Security testing workflows

FFUF performs the fuzzing, while ZAP provides an additional inspection and analysis interface.

---

## 11. Proxy Authentication

Some proxy servers require authentication before allowing connections.

Proxy authentication is different from authentication to the target web application.

The following credentials serve different purposes:

| Credential | Purpose |
|---|---|
| Target Authorization header | Authenticates to the destination application. |
| Target Cookie | Maintains a destination application session. |
| Proxy credentials | Authenticates to the intermediary proxy. |

### 11.1 Important Limitation

FFUF's documented `-x` and `-replay-proxy` options accept proxy URLs, but the CLI reference does not document a dedicated universal proxy-username/password flag.

Do not confuse the target application's `-H` or `-b` options with proxy authentication.

If your proxy requires authentication, verify that the specific proxy setup is supported by your environment and FFUF version before starting a scan.

---

## 12. Proxy Troubleshooting

### 12.1 Connection Refused

Example:

```text
connection refused
```

Possible causes:

- Proxy is not running.
- Incorrect host address.
- Incorrect port.
- Listener is bound to another interface.
- Local firewall blocks the connection.

Recommended checks:

1. Verify that the proxy process is running.
2. Confirm the configured listener address.
3. Confirm the port.
4. Test the proxy independently.

### 12.2 Incorrect Proxy Scheme

Example:

```text
Bad proxy URL format
```

Check that the URL uses a supported scheme.

Examples:

```text
http://127.0.0.1:8080
https://proxy.example.local:8443
socks5://127.0.0.1:1080
```

### 12.3 HTTPS Certificate Errors

Possible causes:

- Proxy interception is enabled.
- The proxy certificate authority is not trusted.
- The target certificate is invalid.
- The TLS configuration is incompatible.

Recommended checks:

- Verify the certificate chain.
- Confirm whether HTTPS interception is enabled.
- Configure the appropriate trusted certificate authority.
- Test the connection independently.

### 12.4 No Requests in Proxy History

For `-x`:

- Confirm that the correct proxy listener is active.
- Verify that FFUF is using the expected address and port.
- Check whether the proxy is configured to capture the relevant traffic.

For `-replay-proxy`:

- Check the active matchers.
- Check the active filters.
- Verify that responses qualify for replay.
- Confirm that the replay proxy is listening.

An empty replay history does not necessarily mean that the primary fuzzing requests failed.

### 12.5 Unexpected Request Volume

When using `-x`, every main fuzzing request is routed through the proxy.

When using `-replay-proxy`, only qualifying requests are replayed.

Also remember that replayed requests add traffic beyond the original requests.

---

## 13. Proxy Performance Considerations

A proxy introduces an additional network component into the request path.

Potential effects include:

- Increased latency
- Additional connection overhead
- Proxy resource consumption
- TLS interception overhead
- Connection limits
- Request queueing

### 13.1 Thread Configuration

The `-t` option controls FFUF's concurrent worker threads.

Example:

```bash
ffuf \
  -x http://127.0.0.1:8080 \
  -t 20 \
  -w wordlists/directories.txt \
  -u https://example.local/FUZZ
```

A high thread count can overload a local proxy or its destination.

### 13.2 Rate Limiting

The `-rate` option limits the request rate.

Example:

```bash
ffuf \
  -x http://127.0.0.1:8080 \
  -rate 10 \
  -w wordlists/directories.txt \
  -u https://example.local/FUZZ
```

This configures a maximum of 10 requests per second for the FFUF request workload.

### 13.3 Request Delay

The `-p` option introduces a delay between requests.

Example:

```bash
ffuf \
  -x http://127.0.0.1:8080 \
  -p 0.5 \
  -w wordlists/directories.txt \
  -u https://example.local/FUZZ
```

This example uses a fixed delay of 0.5 seconds.

For more performance controls, see:

`17_Performance_Options_Reference.md`

---

## 14. Practical Examples

### Example 1 — Primary HTTP Proxy

```bash
ffuf \
  -x http://127.0.0.1:8080 \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

**Objective:** Route all fuzzing requests through a local HTTP proxy.

### Example 2 — SOCKS5 Proxy

```bash
ffuf \
  -x socks5://127.0.0.1:1080 \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

**Objective:** Route requests through a local SOCKS5 proxy.

### Example 3 — Replay Proxy

```bash
ffuf \
  -replay-proxy http://127.0.0.1:8080 \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

**Objective:** Forward qualifying requests to the local proxy.

### Example 4 — Replay Proxy with Matching

```bash
ffuf \
  -replay-proxy http://127.0.0.1:8080 \
  -mc 200,301 \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

**Objective:** Replay responses matching HTTP status codes 200 or 301, provided they are not removed by filters.

### Example 5 — Primary and Replay Proxies

```bash
ffuf \
  -x http://127.0.0.1:8081 \
  -replay-proxy http://127.0.0.1:8080 \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

**Objective:** Route original fuzzing traffic through one proxy and replay qualifying requests through another.

### Example 6 — Rate-Limited Proxy Traffic

```bash
ffuf \
  -x http://127.0.0.1:8080 \
  -rate 5 \
  -t 5 \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

**Objective:** Limit the request rate while using a local proxy.

---

## 15. Quick Reference

| Option | Syntax | Behavior |
|---|---|---|
| Primary proxy | `-x http://127.0.0.1:8080` | Routes all main fuzzing requests through a proxy. |
| HTTPS proxy | `-x https://proxy:8443` | Uses an HTTPS proxy. |
| SOCKS5 proxy | `-x socks5://127.0.0.1:1080` | Uses a SOCKS5 proxy. |
| Replay proxy | `-replay-proxy http://127.0.0.1:8080` | Replays qualifying requests through a proxy. |
| Multiple proxies | `-x ... -replay-proxy ...` | Separates primary and replay traffic. |
| Thread control | `-t 20` | Controls worker concurrency. |
| Rate control | `-rate 10` | Limits request rate. |
| Request delay | `-p 0.5` | Adds a delay between requests. |

---

## 16. Related References

| File | Description |
|---|---|
| `02_FFUF_CLI_Flags.md` | Complete command-line options. |
| `05_HTTP_Methods_Reference.md` | HTTP methods. |
| `06_Matchers_Reference.md` | Response matching. |
| `07_Filters_Reference.md` | Response filtering. |
| `12_Request_Options_Reference.md` | HTTP request configuration. |
| `13_Authentication_Reference.md` | Authentication and sessions. |
| `15_Output_Formats_Reference.md` | Output and result storage. |
| `17_Performance_Options_Reference.md` | Threads, rate, and performance. |

---

## 17. Official Resources

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Wiki — Proxy](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Options Parser](https://github.com/ffuf/ffuf/blob/master/pkg/ffuf/optionsparser.go)
- [Burp Suite Documentation](https://portswigger.net/burp/documentation)
- [OWASP ZAP Documentation](https://www.zaproxy.org/docs/)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Proxy Reference<br>
  Learn • Practice • Understand
</p>