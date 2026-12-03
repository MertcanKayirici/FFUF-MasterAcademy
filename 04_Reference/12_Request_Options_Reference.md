# 12 — Request Options Reference

## 1. Overview

FFUF provides several options for controlling how HTTP requests are constructed and transmitted.

Request options allow you to customize:

- HTTP methods
- Request headers
- Cookies and session data
- Request bodies
- Raw HTTP request files
- Redirect handling
- URI encoding behavior
- HTTP/2 communication
- TLS Server Name Indication (SNI)
- Client certificate authentication
- Response body downloading
- Request timeouts

These options are essential when testing web applications that require specific request structures or authentication contexts.

---

## 2. Request Options Overview

| Option | Description |
|---|---|
| `-u` | Specify the target URL. |
| `-X` | Set the HTTP request method. |
| `-H` | Add HTTP headers. |
| `-d` | Define the request body. |
| `-b` | Add cookies to the request. |
| `-request` | Load a raw HTTP request from a file. |
| `-request-proto` | Specify the protocol for a raw request. |
| `-r` | Follow HTTP redirects. |
| `-raw` | Disable URI encoding. |
| `-http2` | Enable HTTP/2 where supported. |
| `-sni` | Specify the TLS Server Name Indication. |
| `-cc` | Specify a client certificate. |
| `-ck` | Specify a client certificate key. |
| `-ignore-body` | Skip downloading response bodies. |
| `-timeout` | Set the HTTP request timeout. |

---

## 3. Target URL — `-u`

The `-u` option specifies the target URL.

Syntax:

```bash
-u URL
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

The `FUZZ` keyword identifies the position where FFUF inserts payloads.

### 3.1 Fuzzing Different URL Positions

FFUF supports keyword placement in different parts of a URL.

**Directory discovery:**

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

**File discovery:**

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ
```

**Parameter value testing:**

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?q=FUZZ'
```

**Custom keyword placement:**

```bash
ffuf \
  -w wordlists/parameters.txt:PARAM \
  -w wordlists/query-values.txt:VALUE \
  -u 'http://127.0.0.1:8000/search?PARAM=VALUE'
```

For more information about keyword behavior, see:

`03_FUZZ_Keyword_Reference.md`

---

## 4. HTTP Method — `-X`

The `-X` option specifies the HTTP request method.

Syntax:

```bash
-X METHOD
```

The default method is:

```text
GET
```

Example:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u 'http://127.0.0.1:8000/api/search' \
  -X GET
```

### 4.1 POST Requests

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H 'Content-Type: application/json' \
  -d '{"query":"FUZZ"}'
```

### 4.2 PUT Requests

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -X PUT \
  -H 'Content-Type: application/json' \
  -d '{"query":"FUZZ"}'
```

### 4.3 PATCH Requests

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -X PATCH \
  -H 'Content-Type: application/json' \
  -d '{"query":"FUZZ"}'
```

### 4.4 DELETE Requests

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u http://127.0.0.1:8000/api/users/FUZZ \
  -X DELETE
```

**Important:** HTTP methods can have different effects on application state. Only use potentially destructive methods against systems you own or are explicitly authorized to test.

For a complete explanation of methods, see:

`05_HTTP_Methods_Reference.md`

---

## 5. HTTP Headers — `-H`

The `-H` option adds HTTP headers to outgoing requests.

Syntax:

```bash
-H 'Header-Name: Header-Value'
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -H 'User-Agent: FFUF-Master-Academy'
```

### 5.1 Multiple Headers

Multiple `-H` options can be supplied.

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -H 'User-Agent: FFUF-Master-Academy' \
  -H 'Accept: application/json' \
  -H 'Content-Type: application/json'
```

### 5.2 Fuzzing Header Values

The `FUZZ` keyword can appear in header values.

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/ \
  -H 'Host: FUZZ'
```

This allows testing different Host header values.

### 5.3 Fuzzing Header Names

Custom keywords can also be used in header names.

```bash
ffuf \
  -w wordlists/parameters.txt:HEADER \
  -u http://127.0.0.1:8000/ \
  -H 'HEADER: test'
```

### 5.4 Custom User-Agent

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -H 'User-Agent: Mozilla/5.0'
```

A custom User-Agent changes the value sent in the request. It does not guarantee that a server or security control will treat the request differently.

---

## 6. Request Body — `-d`

The `-d` option defines the data sent in the HTTP request body.

Syntax:

```bash
-d 'REQUEST_BODY'
```

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -d 'query=FUZZ'
```

### 6.1 JSON Request Body

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H 'Content-Type: application/json' \
  -d '{"query":"FUZZ"}'
```

### 6.2 Form-Encoded Request Body

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'query=FUZZ'
```

### 6.3 Multiple Parameters

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H 'Content-Type: application/json' \
  -d '{"query":"FUZZ","category":"books","limit":10}'
```

### 6.4 Important Behavior

When `-d` is used without an explicit `-X`, FFUF defaults to POST.

If a method is explicitly supplied through `-X`, that method is used.

FFUF does not automatically determine the correct `Content-Type` based on the request body.

You must provide the appropriate header when the application expects a specific content format.

---

## 7. Cookies — `-b`

The `-b` option adds cookie data to HTTP requests.

Syntax:

```bash
-b 'NAME=VALUE'
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -b 'session=example-session'
```

### 7.1 Multiple Cookies

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -b 'session=example-session; role=user; language=en'
```

### 7.2 Using a Browser Cookie

A cookie copied from an authorized browser session can be supplied directly.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://example.local/FUZZ \
  -b 'session=AUTHORIZED_SESSION_VALUE'
```

### 7.3 Cookie Header Alternative

Cookie information can also be provided through `-H`.

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -H 'Cookie: session=example-session'
```

The `-b` option is a convenience wrapper for cookie data.

### 7.4 Session Considerations

When working with authenticated applications, consider:

- Session expiration
- Cookie rotation
- CSRF protection
- Authentication requirements
- Session invalidation
- Different access levels

A valid cookie at the beginning of a scan may become invalid before the scan finishes.

Never publish real session cookies in command examples, screenshots, logs, or repositories.

---

## 8. Raw HTTP Request Files — `-request`

The `-request` option loads a complete HTTP request from a file.

Syntax:

```bash
-request REQUEST_FILE
```

This is useful when the request is too complex to construct conveniently through individual command-line options.

### 8.1 Example Request File

Create a file named `request.txt`:

```http
POST /api/search HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: FFUF-Master-Academy
Accept: application/json
Content-Type: application/json

{"query":"FUZZ"}
```

### 8.2 Execute the Request

```bash
ffuf \
  -w wordlists/query-values.txt \
  -request request.txt \
  -request-proto http
```

FFUF parses the raw request and obtains the request method, headers, and body from the file.

The request file does not specify whether the connection should use HTTP or HTTPS. That protocol must be supplied separately when necessary.

### 8.3 Fuzzing Request Headers

Request files can also contain the `FUZZ` keyword in headers.

Example:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: FUZZ
```

### 8.4 Fuzzing Request Bodies

Example:

```http
POST /api/search HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json

{"query":"FUZZ"}
```

### 8.5 Advantages of Raw Requests

Raw request files are useful when:

- Reproducing browser-generated requests
- Testing complex HTTP headers
- Working with authenticated requests
- Testing JSON or form submissions
- Preserving a specific request structure
- Avoiding long command-line arguments

---

## 9. Request Protocol — `-request-proto`

The `-request-proto` option specifies the protocol used with a raw HTTP request file.

Syntax:

```bash
-request-proto http
```

The documented default is:

```text
https
```

### 9.1 HTTP Example

```bash
ffuf \
  -w wordlists/directories.txt \
  -request request.txt \
  -request-proto http
```

### 9.2 HTTPS Example

```bash
ffuf \
  -w wordlists/directories.txt \
  -request request.txt \
  -request-proto https
```

### 9.3 Important Distinction

The raw request contains the HTTP request structure, but it does not determine the transport protocol.

For a local HTTP service, specify:

```bash
-request-proto http
```

Do not assume that a raw request file automatically tells FFUF to use HTTP.

---

## 10. Following Redirects — `-r`

By default, FFUF reports redirect responses without automatically following them.

The `-r` option enables redirect following.

Syntax:

```bash
-r
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -r
```

### 10.1 Without Redirect Following

A request may return:

```http
HTTP/1.1 301 Moved Permanently
Location: /admin/
```

FFUF reports the redirect response.

### 10.2 With Redirect Following

When `-r` is enabled, FFUF follows the redirect to its destination.

The final response is then used for result evaluation.

### 10.3 Matching Considerations

Following redirects can change the response status code.

For example:

```text
Original response: 301
Final response:    200
```

This means status-code matching may produce different results when redirects are followed.

Consider using response size, word count, line count, or regular-expression matching when appropriate.

See:

- `06_Matchers_Reference.md`
- `07_Filters_Reference.md`

---

## 11. Raw URI Mode — `-raw`

The `-raw` option disables URL encoding of the request URI.

Syntax:

```bash
-raw
```

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?q=FUZZ' \
  -raw
```

### 11.1 Normal URI Handling

By default, FFUF URL-encodes URI values when constructing requests.

This is generally desirable because reserved characters may otherwise change how the URI is interpreted.

### 11.2 Raw URI Handling

With `-raw`, FFUF sends the URI without its normal URL-encoding transformation.

This is useful when:

- Testing applications that process unusual URI characters
- Investigating encoding-related behavior
- Testing paths where exact payload bytes matter
- Working with specially constructed URI payloads

### 11.3 Important Warning

Raw URI mode changes how payloads are transmitted.

Characters such as:

```text
/
?
#
&
%
```

may have special meaning in URI syntax.

Using `-raw` can therefore change the request's interpretation.

Use it only when the test requires raw URI behavior.

---

## 12. HTTP/2 — `-http2`

The `-http2` option enables HTTP/2 communication when the server supports it.

Syntax:

```bash
-http2
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://example.local/FUZZ \
  -http2
```

### 12.1 Why HTTP/2 Matters

HTTP/2 differs from HTTP/1.1 in several ways:

- Binary framing
- Multiplexed streams
- Header compression
- Stream-based communication
- Different connection behavior

Some applications, proxies, and infrastructure components handle HTTP/2 differently from HTTP/1.1.

### 12.2 When to Use It

Consider HTTP/2 when:

- The target supports HTTP/2.
- Testing an application through an HTTP/2-only endpoint.
- Comparing HTTP/1.1 and HTTP/2 behavior.
- Investigating protocol-dependent application behavior.

HTTP/2 is not automatically faster for every fuzzing workload.

---

## 13. TLS Server Name Indication — `-sni`

The `-sni` option explicitly sets the TLS Server Name Indication.

Syntax:

```bash
-sni SERVER_NAME
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://192.0.2.10/FUZZ \
  -sni example.local
```

### 13.1 What Is SNI?

Server Name Indication is a TLS extension that allows a client to indicate the hostname it wants to reach during the TLS handshake.

This is particularly important when multiple HTTPS websites share the same IP address.

### 13.2 Why Explicit SNI Is Useful

A server may host several virtual websites on one IP address.

The requested hostname and the TLS SNI value may need to be controlled separately.

This option allows you to specify the SNI hostname explicitly.

### 13.3 Important Limitation

The `-sni` option does not support the `FUZZ` keyword.

It is intended for a fixed TLS server name.

---

## 14. Client Certificate Authentication — `-cc` and `-ck`

Some HTTPS services require mutual TLS authentication.

In mutual TLS, the server verifies the client's certificate in addition to presenting its own certificate.

FFUF supports client certificate authentication through two options.

| Option | Description |
|---|---|
| `-cc` | Client certificate file. |
| `-ck` | Client private key file. |

Both options are required together.

### 14.1 Example

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://example.local/FUZZ \
  -cc client.pem \
  -ck client.key
```

### 14.2 Certificate Requirements

Ensure that:

- The certificate is valid.
- The private key corresponds to the certificate.
- The target trusts the certificate's issuing authority.
- The certificate is authorized for the target service.

### 14.3 Important Security Considerations

Private keys are sensitive credentials.

Never commit private keys to public repositories.

Use appropriately protected files and restrict access to them.

---

## 15. Ignore Response Body — `-ignore-body`

The `-ignore-body` option prevents FFUF from downloading response bodies.

Syntax:

```bash
-ignore-body
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ignore-body
```

### 15.1 What Is Still Available?

Even when response bodies are skipped, FFUF can still process:

- HTTP status codes
- Response headers

### 15.2 What Is Affected?

Body-dependent measurements cannot represent the actual response content when the body is not downloaded.

This affects:

- Response size matching
- Word count matching
- Line count matching
- Body-based regular-expression matching

### 15.3 When to Use It

This option is useful when:

- Only status codes are important.
- Response headers are the primary interest.
- Downloading large response bodies is unnecessary.
- Reducing response-body transfer is beneficial.

### 15.4 Important Limitation

Do not use `-ignore-body` when your matching or filtering strategy depends on response content.

See:

- `06_Matchers_Reference.md`
- `07_Filters_Reference.md`

---

## 16. Request Timeout — `-timeout`

The `-timeout` option specifies the maximum time allowed for an HTTP request.

Syntax:

```bash
-timeout SECONDS
```

The documented default is:

```text
10
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -timeout 15
```

### 16.1 Why Adjust the Timeout?

Different applications have different response characteristics.

A longer timeout may be useful when:

- The target responds slowly.
- The application performs expensive operations.
- Network latency is high.
- Testing a development environment with limited resources.

A shorter timeout may be appropriate when:

- The target is responsive.
- Slow requests are not useful.
- You need to limit waiting time for individual requests.

### 16.2 Timeout vs. Maximum Scan Time

These options serve different purposes.

| Option | Purpose |
|---|---|
| `-timeout` | Maximum waiting time for an individual HTTP request. |
| `-maxtime` | Maximum running time for the entire FFUF process. |
| `-maxtime-job` | Maximum running time for an individual job. |

For additional performance controls, see:

`17_Performance_Options_Reference.md`

---

## 17. Combining Request Options

Request options can be combined to construct more complex HTTP requests.

### 17.1 Authenticated JSON Request

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -b 'session=example-session' \
  -d '{"query":"FUZZ"}'
```

**Purpose:** Send JSON requests with custom headers and cookie data.

### 17.2 Custom Header Fuzzing

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/ \
  -H 'Host: FUZZ'
```

**Purpose:** Test different Host header values.

### 17.3 Raw Request with HTTP

```bash
ffuf \
  -w wordlists/query-values.txt \
  -request request.txt \
  -request-proto http
```

**Purpose:** Reuse a complete request stored in a file.

### 17.4 Redirect Following

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -r
```

**Purpose:** Evaluate the final response after following redirects.

### 17.5 HTTP/2 with Custom Headers

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://example.local/FUZZ \
  -http2 \
  -H 'Accept: application/json'
```

**Purpose:** Send HTTP/2 requests with a custom header.

---

## 18. Common Mistakes

| Mistake | Explanation | Recommended Action |
|---|---|---|
| Forgetting `Content-Type` | The server may interpret the body incorrectly. | Set the appropriate content type. |
| Using `-d` without understanding the method | Request method behavior may differ from expectations. | Explicitly specify `-X` when necessary. |
| Incorrect cookie syntax | The server may reject the session. | Use `NAME=VALUE` pairs separated by semicolons. |
| Forgetting `-request-proto` | Raw requests default to HTTPS. | Specify HTTP when targeting a plain HTTP service. |
| Using `-raw` unnecessarily | URI characters may be interpreted differently. | Keep normal URI encoding unless raw transmission is required. |
| Using `-ignore-body` with body matchers | Body-based measurements are unavailable. | Download response bodies when needed. |
| Supplying only one client certificate option | Mutual TLS requires both certificate and key. | Supply `-cc` and `-ck` together. |
| Expecting `-sni` to accept FUZZ | SNI does not support the FUZZ keyword. | Use a fixed hostname. |
| Assuming redirects preserve status codes | The final response may have a different status. | Review redirect behavior and matching criteria. |

---

## 19. Practical Examples

The following examples use the local FFUF training environment where possible.

### Example 1 — GET Request

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -X GET
```

**Objective:** Discover available paths using GET requests.

### Example 2 — Custom Headers

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -H 'User-Agent: FFUF-Master-Academy' \
  -H 'Accept: application/json'
```

**Objective:** Send requests with custom HTTP headers.

### Example 3 — Query Parameter Fuzzing

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?q=FUZZ'
```

**Objective:** Test different search parameter values.

### Example 4 — POST Body Fuzzing

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H 'Content-Type: application/json' \
  -d '{"query":"FUZZ"}'
```

**Objective:** Insert payloads into a JSON request body.

### Example 5 — Raw Request File

Create `request.txt`:

```http
GET /FUZZ HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: FFUF-Master-Academy
Accept: */*
```

Execute:

```bash
ffuf \
  -w wordlists/directories.txt \
  -request request.txt \
  -request-proto http
```

**Objective:** Perform fuzzing using a request stored in a file.

### Example 6 — Response Body Optimization

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ignore-body
```

**Objective:** Evaluate response status codes and headers without downloading response bodies.

---

## 20. Quick Reference

| Category | Option | Function |
|---|---|---|
| Target | `-u` | Target URL |
| Method | `-X` | HTTP method |
| Headers | `-H` | Custom headers |
| Body | `-d` | Request body |
| Cookies | `-b` | Cookie data |
| Raw request | `-request` | Load HTTP request file |
| Protocol | `-request-proto` | HTTP or HTTPS for raw request |
| Redirects | `-r` | Follow redirects |
| URI | `-raw` | Disable URI encoding |
| HTTP/2 | `-http2` | Enable HTTP/2 |
| TLS | `-sni` | Set TLS SNI |
| Client authentication | `-cc` | Client certificate |
| Client authentication | `-ck` | Client private key |
| Response | `-ignore-body` | Skip response body download |
| Timeout | `-timeout` | Per-request timeout |

---

## 21. Related References

| File | Description |
|---|---|
| `01_FFUF_Commands.md` | General FFUF command reference. |
| `02_FFUF_CLI_Flags.md` | Complete CLI flag reference. |
| `03_FUZZ_Keyword_Reference.md` | Keyword placement and substitution. |
| `05_HTTP_Methods_Reference.md` | HTTP method reference. |
| `06_Matchers_Reference.md` | Response matching behavior. |
| `07_Filters_Reference.md` | Response filtering behavior. |
| `13_Authentication_Reference.md` | Authentication and session handling. |
| `14_Proxy_Reference.md` | Proxy configuration. |
| `17_Performance_Options_Reference.md` | Timeouts and performance controls. |

---

## 22. Official Resources

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Wiki — Request Options](https://github.com/ffuf/ffuf/wiki/Request-options)
- [FFUF Wiki — Main Documentation](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Options Parser](https://github.com/ffuf/ffuf/blob/master/pkg/ffuf/optionsparser.go)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Request Options Reference<br>
  Learn • Practice • Understand
</p>