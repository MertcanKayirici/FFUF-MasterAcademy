# 34 - Proxy and Replay Proxy

> **FFUF Master Academy — Part 04: Advanced Features**

## 1. Introduction

HTTP proxies are important tools in web application testing.

They allow HTTP traffic to pass through an intermediary system before reaching the destination server.

During web fuzzing, proxies can help testers:

- Inspect outgoing HTTP requests.
- Observe server responses.
- Debug request formatting.
- Analyze authentication headers.
- Examine application behavior.
- Record selected requests for further investigation.
- Integrate FFUF into an existing testing environment.

FFUF supports proxy configuration through two important options:

- `-x`
- `-replay-proxy`

Although both options involve proxies, they serve different purposes.

The `-x` option routes FFUF traffic through a configured proxy.

The `-replay-proxy` option forwards requests that match the configured matcher and filter conditions to another proxy for inspection or further processing.

This lesson explains both mechanisms and how to use them in controlled testing environments.

All practical examples use local lab applications and authorized testing infrastructure.

## 2. Understanding HTTP Proxies

An HTTP proxy acts as an intermediary between a client and a destination server.

Without a proxy, the communication generally follows this path:

```text
FFUF
  |
  v
Target Web Server
  |
  v
HTTP Response
  |
  v
FFUF
```

With a proxy:

```text
FFUF
  |
  v
HTTP Proxy
  |
  v
Target Web Server
  |
  v
HTTP Response
  |
  v
HTTP Proxy
  |
  v
FFUF
```

The proxy receives the request, forwards it according to its configuration, and returns the response.

### 2.1 Why Use a Proxy?

A proxy can provide additional visibility into HTTP communication.

For example, a tester may want to inspect:

- Request methods.
- Request paths.
- HTTP headers.
- Cookies.
- Request bodies.
- Response status codes.
- Response headers.
- Response bodies.
- Redirect behavior.

This information can help identify incorrect assumptions in a fuzzing configuration.

### 2.2 Common Proxy Types

| Proxy type | Description |
|---|---|
| HTTP proxy | Handles HTTP traffic |
| HTTPS-capable proxy | Supports forwarding HTTPS connections, commonly through CONNECT |
| Interception proxy | Allows HTTP requests and responses to be inspected |
| SOCKS proxy | Provides a general-purpose proxy protocol |
| Reverse proxy | Receives requests on behalf of backend servers |

Not every proxy type provides the same functionality.

Always verify that the selected proxy supports the protocol and traffic pattern required by the test.

## 3. Understanding the `-x` Option

FFUF uses the `-x` option to configure an HTTP or SOCKS proxy.

Syntax:

```text
-x PROXY_URL
```

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -x http://127.0.0.1:8080
```

In this example:

- FFUF sends requests through the proxy.
- The proxy listens on `127.0.0.1:8080`.
- The target application is available on port `8000`.

The proxy receives the requests before forwarding them to the application.

### 3.1 HTTP Proxy

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -x http://127.0.0.1:8080
```

The configured HTTP proxy is used for the fuzzing requests.

### 3.2 SOCKS Proxy

FFUF also supports SOCKS proxy URLs.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -x socks5://127.0.0.1:1080
```

The proxy URL identifies the proxy protocol and endpoint.

Use the appropriate scheme for the proxy service.

### 3.3 Proxy Authentication

Some proxies require authentication.

A proxy URL may include credentials:

```text
http://USERNAME:PASSWORD@127.0.0.1:8080
```

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -x http://labuser:labpassword@127.0.0.1:8080
```

Use synthetic lab credentials in practical exercises.

Avoid placing sensitive proxy credentials directly into shared command history or public documentation.

## 4. Understanding Interception Proxies

An interception proxy allows testers to inspect HTTP traffic passing through it.

Common capabilities include:

- Request history.
- Response inspection.
- Request modification.
- Response analysis.
- Traffic filtering.
- Replaying selected requests.

Examples of commonly used interception tools include:

- Burp Suite.
- OWASP ZAP.

These tools can help analyze FFUF traffic.

### 4.1 Typical Architecture

```text
             FFUF
               |
               v
       Interception Proxy
               |
        +------+------+
        |             |
        v             v
   Request View   Response View
        |             |
        +------+------+
               |
               v
        Target Application
```

### 4.2 Why Inspect FFUF Traffic?

A fuzzing command may appear correct while generating unexpected HTTP requests.

For example:

- A header may be missing.
- A cookie may be malformed.
- The request body may not match the expected format.
- A redirect may change the request path.
- Authentication information may not be transmitted as expected.

Inspecting the traffic helps distinguish configuration problems from application behavior.

## 5. Configuring an Interception Proxy

A typical local interception proxy listens on a dedicated port.

For example:

```text
127.0.0.1:8080
```

The exact port depends on the proxy configuration.

### 5.1 Basic Configuration

Start the interception proxy.

Configure its listener to accept connections from the local machine.

Then run FFUF:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -x http://127.0.0.1:8080
```

The proxy should receive the generated HTTP requests.

### 5.2 Inspecting Requests

Inside the interception proxy, examine:

- Request method.
- Request URL.
- Request headers.
- Request body.
- Response status.
- Response headers.
- Response content.

Compare these values with the FFUF configuration.

### 5.3 HTTPS Considerations

HTTPS interception generally requires additional configuration.

An interception proxy may need to establish TLS connections with the destination and, depending on the setup, present certificates trusted by the client.

A proxy's CA certificate may need to be installed in the relevant trust store.

Do not disable certificate validation as a general troubleshooting shortcut.

Use an isolated lab and a correctly configured certificate trust chain.

## 6. Understanding the `-replay-proxy` Option

The replay proxy serves a different purpose from the ordinary proxy.

Syntax:

```text
-replay-proxy PROXY_URL
```

It forwards requests that satisfy FFUF's configured matching and filtering conditions to another proxy.

This is useful when the tester does not need to inspect every generated request.

Instead, only selected results are sent through the replay proxy.

### 6.1 Ordinary Proxy vs Replay Proxy

| Feature | `-x` | `-replay-proxy` |
|---|---|---|
| Purpose | Routes fuzzing traffic through a proxy | Forwards selected requests to another proxy |
| Traffic scope | Main fuzzing requests | Requests matching configured result conditions |
| Typical use | General traffic inspection | Focused inspection of interesting matches |
| Matcher/filter relationship | Does not define which results are selected | Uses FFUF's result-selection conditions |

### 6.2 Basic Example

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -mc 200 \
  -replay-proxy http://127.0.0.1:8080
```

In this example:

1. FFUF processes the wordlist.
2. FFUF sends requests to the target.
3. The matcher selects responses with status code `200`.
4. Matching requests are forwarded through the replay proxy.
5. The proxy can be used to inspect those selected requests.

The replay proxy is useful when a large fuzzing run produces many uninteresting responses.

## 7. Replay Proxy and Matchers

The replay proxy works with FFUF's result-selection logic.

Matchers determine which responses qualify as matches.

Common matcher options include:

| Option | Purpose |
|---|---|
| `-mc` | Match HTTP status codes |
| `-ms` | Match response sizes |
| `-mw` | Match response word counts |
| `-ml` | Match response line counts |
| `-mr` | Match response body regular expressions |
| `-mt` | Match response time conditions |

### 7.1 Matching Status Codes

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -mc 200 \
  -replay-proxy http://127.0.0.1:8080
```

Only responses selected by the matcher qualify for replay.

### 7.2 Matching Multiple Status Codes

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -mc 200,204,301,302 \
  -replay-proxy http://127.0.0.1:8080
```

This selects several status codes.

The replay proxy receives requests associated with responses that satisfy the matching configuration.

### 7.3 Matching Response Size

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -ms 512 \
  -replay-proxy http://127.0.0.1:8080
```

This selects responses with the configured response size.

### 7.4 Combining Matchers and Filters

Matchers include responses.

Filters exclude responses.

For example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -mc 200 \
  -fs 0 \
  -replay-proxy http://127.0.0.1:8080
```

The matcher selects status `200`, while the filter excludes responses with a size of zero.

Only results remaining after the selection logic are eligible for replay.

For more information about matcher and filter logic, review:

- Lesson 25 — Matchers and Matcher Logic.
- Lesson 26 — Filters and Filter Logic.

## 8. Why Use a Replay Proxy?

Consider a test with 10,000 generated requests.

Inspecting every request in an interception proxy may produce a large amount of unnecessary traffic.

Instead, the tester can configure FFUF to identify interesting responses first.

Example workflow:

```text
Wordlist
   |
   v
FFUF
   |
   v
Target Application
   |
   v
Response Evaluation
   |
   v
Matchers and Filters
   |
   v
Selected Requests
   |
   v
Replay Proxy
   |
   v
Detailed Inspection
```

This separates two activities:

1. Discovering potentially interesting responses.
2. Investigating selected requests in more detail.

### 8.1 Typical Use Cases

Replay proxy functionality is useful when:

- Only successful responses need inspection.
- Certain response sizes are interesting.
- A specific response pattern needs investigation.
- The full fuzzing traffic is too large to inspect manually.
- Selected requests need to be reviewed in an interception proxy.

### 8.2 Important Limitation

Replay proxy does not replace normal FFUF response analysis.

It is an additional traffic-routing mechanism.

A result selected by a matcher is not automatically a security vulnerability.

Every interesting result still requires manual validation.

## 9. Comparing Proxy Workflows

### 9.1 Workflow A — Ordinary Proxy

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -x http://127.0.0.1:8080
```

Purpose:

- Inspect the main fuzzing traffic.
- Debug request construction.
- Review application responses.

### 9.2 Workflow B — Replay Proxy

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -mc 200 \
  -replay-proxy http://127.0.0.1:8080
```

Purpose:

- Perform the main fuzzing operation.
- Select matching results.
- Forward selected requests to the replay proxy.

### 9.3 Workflow C — Combined Configuration

FFUF also allows the ordinary proxy and replay proxy to be configured together.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -x http://127.0.0.1:8080 \
  -mc 200 \
  -replay-proxy http://127.0.0.1:8081
```

In this example:

- The ordinary proxy is configured for the main fuzzing traffic.
- The replay proxy is configured for selected matching requests.

Using separate proxy listeners can make the two traffic flows easier to distinguish.

Validate the behavior with your installed FFUF version and proxy configuration.

## 10. Proxy Troubleshooting

Proxy configuration introduces additional components that can fail independently.

### 10.1 Connection Refused

Possible causes:

- The proxy is not running.
- The listener uses another port.
- The listener is bound to a different interface.
- A firewall blocks the connection.

Check the proxy listener configuration.

### 10.2 Requests Do Not Appear

Possible causes:

- FFUF is not using the intended proxy.
- The proxy listener is incorrectly configured.
- Traffic is being sent to another proxy.
- The proxy's history view is filtered.
- The target request is failing before reaching the proxy.

### 10.3 HTTPS Errors

Possible causes:

- TLS certificate problems.
- Incorrect proxy configuration.
- Missing trust configuration.
- Incompatible TLS settings.

Inspect the TLS configuration instead of immediately disabling verification.

### 10.4 Replay Proxy Receives No Requests

Possible causes:

- No responses satisfy the matcher conditions.
- Filters exclude the results.
- The replay proxy is unavailable.
- The configured replay proxy address is incorrect.
- The test dataset does not produce matching responses.

Verify the normal FFUF results before investigating the replay proxy.

### 10.5 Unexpected Proxy Authentication Errors

Some proxies require credentials.

Check:

- Proxy URL.
- Authentication configuration.
- Proxy user permissions.
- Proxy logs.

Do not confuse proxy authentication with target application authentication.

## 11. Performance Considerations

Proxies add another network component to the testing workflow.

Depending on the environment, they may introduce:

- Additional latency.
- Connection overhead.
- TLS processing.
- Logging overhead.
- Storage requirements.
- Request processing delays.

### 11.1 Inspecting Every Request

Using `-x` can create a large amount of proxy history.

This may become difficult to manage during large fuzzing operations.

### 11.2 Inspecting Selected Requests

Using `-replay-proxy` can reduce the amount of traffic forwarded to the secondary proxy.

However, the effectiveness depends on the matcher and filter configuration.

### 11.3 Recommended Strategy

For large lab exercises:

1. Start with a small wordlist.
2. Confirm the proxy is working.
3. Verify that requests reach the target.
4. Configure appropriate matchers.
5. Add filters if necessary.
6. Enable replay proxy.
7. Inspect selected traffic.
8. Increase the input size gradually.

## 12. Security Considerations

Proxies can expose sensitive application information.

A captured request may contain:

- Session cookies.
- Bearer tokens.
- API keys.
- User identifiers.
- Personal information.
- Request-body data.

### 12.1 Protect Proxy History

Do not publish proxy history containing real credentials or sensitive application data.

### 12.2 Use Local Listeners

For local lab exercises, bind proxy listeners to the loopback interface where possible.

Avoid exposing interception proxies to untrusted networks.

### 12.3 Use Authorized Targets

A proxy does not change the authorization requirements for web fuzzing.

Use only systems you own or have explicit permission to test.

### 12.4 Avoid Unnecessary Traffic

A proxy can make request inspection easier, but it does not justify sending excessive traffic.

Use conservative request rates and respect the lab's resource limits.

## 13. Practical Lab

### Lab Environment

Prepare:

- FFUF.
- A local web application.
- An HTTP interception proxy.
- A small wordlist.
- Two proxy listeners if testing both proxy modes together.

Example target:

```text
http://127.0.0.1:8000
```

Example proxy listener:

```text
127.0.0.1:8080
```

### Task 1 — Configure an Ordinary Proxy

Start the local interception proxy.

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -x http://127.0.0.1:8080
```

Observe the requests in the proxy.

Questions:

1. What does `-x` configure?
2. Which system receives the request before the target?
3. Where can the HTTP response be inspected?

### Task 2 — Inspect Request Headers

Run a request containing custom headers:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -H "Accept: application/json" \
  -H "X-Test-Client: academy" \
  -x http://127.0.0.1:8080
```

Inspect the headers in the proxy.

Document whether they match the FFUF configuration.

### Task 3 — Inspect Request Bodies

Create a small JSON request:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/search \
  -w search-values.txt \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"FUZZ"}' \
  -x http://127.0.0.1:8080
```

Observe the request body.

Questions:

1. Does the body contain the expected payload?
2. Is the content type correct?
3. Does the application receive the request?

### Task 4 — Configure a Replay Proxy

Start a replay proxy listener.

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -mc 200 \
  -replay-proxy http://127.0.0.1:8081
```

Observe which requests reach the replay proxy.

Questions:

1. What does `-replay-proxy` do?
2. How does `-mc 200` affect selection?
3. Why might the replay proxy receive fewer requests than the target?

### Task 5 — Compare Matchers

Run the same local test with different matchers:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -mc 200 \
  -replay-proxy http://127.0.0.1:8081
```

Then:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -mc 301,302 \
  -replay-proxy http://127.0.0.1:8081
```

Compare the selected traffic.

### Task 6 — Combine Matchers and Filters

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -mc 200 \
  -fs 0 \
  -replay-proxy http://127.0.0.1:8081
```

Document how the filters affect the requests selected for replay.

### Task 7 — Compare Ordinary and Replay Proxies

Perform two tests:

**Test A:**

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -x http://127.0.0.1:8080
```

**Test B:**

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -mc 200 \
  -replay-proxy http://127.0.0.1:8081
```

Compare:

- Traffic volume.
- Requests received.
- Proxy history.
- Inspection workflow.
- Use cases.

### Task 8 — Troubleshoot a Proxy Configuration

Intentionally configure an incorrect proxy port.

Run a small test and observe the failure.

Then:

1. Check the listener port.
2. Verify the proxy is running.
3. Correct the address.
4. Repeat the test.
5. Document the difference.

### Task 9 — Build a Complete Proxy Workflow

Create a workflow containing:

- Target configuration.
- Proxy listener.
- FFUF command.
- Wordlist.
- Matcher configuration.
- Filter configuration.
- Replay proxy.
- Request inspection.
- Response analysis.

Explain why you selected ordinary proxy, replay proxy, or both.

### Task 10 — Write a Technical Report

Include:

- Proxy software.
- Listener configuration.
- Proxy type.
- FFUF command.
- Matcher configuration.
- Filter configuration.
- Replay proxy configuration.
- Traffic observations.
- Troubleshooting steps.
- Performance observations.
- Final conclusions.

## 14. Key Takeaways

- An HTTP proxy acts as an intermediary between FFUF and the target.
- `-x` configures the proxy used for the main fuzzing traffic.
- FFUF supports HTTP and SOCKS proxy URLs.
- Interception proxies can inspect HTTP requests and responses.
- Burp Suite and OWASP ZAP are common interception tools.
- HTTPS interception may require additional TLS and certificate configuration.
- `-replay-proxy` forwards requests associated with results that satisfy the configured matcher and filter conditions.
- Matchers select responses; filters exclude responses.
- Ordinary proxy and replay proxy have different purposes.
- Both options can be configured together.
- Proxy history may contain sensitive authentication information.
- Every interesting response still requires manual validation.
- Always verify proxy behavior with a small lab test before starting a larger fuzzing operation.

## 15. Next Lesson

The next lesson explores:

**35 - Interactive Console**

Topics will include:

- Understanding FFUF interactive mode.
- Keyboard controls.
- Monitoring running jobs.
- Adjusting matchers and filters.
- Managing execution queues.
- Saving results during execution.
- Restarting and skipping jobs.
- Practical interactive fuzzing workflows.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki — CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [Burp Suite Documentation](https://portswigger.net/burp/documentation)
- [OWASP ZAP Documentation](https://www.zaproxy.org/docs/)
- [MDN — Proxy Servers and Tunneling](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Proxies)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>