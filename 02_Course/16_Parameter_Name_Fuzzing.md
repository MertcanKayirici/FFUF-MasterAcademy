# 16 - Parameter Name Fuzzing

> **FFUF Master Academy — Course 16**

## 1. Introduction

Web applications frequently use parameters to receive information from users, process requests, and control application behavior.

Some parameters are visible in URLs, forms, or API documentation. Others may be undocumented, hidden, or accessible only through specific request methods.

Parameter name fuzzing is the process of testing candidate parameter names to identify which ones an application recognizes.

FFUF can automate this process by replacing the `FUZZ` keyword with entries from a wordlist.

In this lesson, we will explore GET and POST parameter name discovery, wordlist selection, response analysis, filtering, and practical fuzzing workflows.

## 2. Understanding HTTP Parameters

An HTTP parameter is a named value supplied to a web application through a request.

For example:

```text
https://example.com/profile?id=10
```

This URL contains:

| Component | Value |
| --------- | ----- |
| Endpoint | `/profile` |
| Parameter name | `id` |
| Parameter value | `10` |

The application may use the `id` parameter to identify a user profile.

Another example:

```text
https://example.com/search?q=security
```

Here:

- `q` is the parameter name.
- `security` is the parameter value.

Parameters can influence application behavior, determine which data is retrieved, or select specific functionality.

## 3. What Is Parameter Name Fuzzing?

Parameter name fuzzing tests multiple possible parameter names against an application.

Consider an endpoint:

```text
https://example.com/profile
```

We do not know which parameters it accepts.

Potential parameter names might include:

```text
id
user
username
debug
admin
page
token
```

Instead of testing each parameter manually, FFUF can automatically insert these candidates into a request.

The basic idea is:

```text
FUZZ=value
```

FFUF replaces `FUZZ` with every entry in the selected wordlist.

Example:

```text
id=value
user=value
username=value
debug=value
admin=value
```

The application responses can then be compared to identify interesting differences.

## 4. Understanding GET Parameter Name Fuzzing

GET parameters are commonly supplied through the URL query string.

The query string begins with `?`.

Example:

```text
https://example.com/profile?id=10
```

The parameter is:

```text
id=10
```

To discover unknown parameter names, place `FUZZ` where the parameter name should appear.

### 4.1 Basic GET Parameter Fuzzing

General command:

```bash
ffuf -w parameters.txt \
-u "https://example.com/profile?FUZZ=test"
```

| Component | Description |
| --------- | ----------- |
| `-w parameters.txt` | Parameter name wordlist |
| `-u` | Target URL |
| `?FUZZ=test` | Fuzzing location |
| `FUZZ` | Replaced with each candidate parameter name |
| `test` | Fixed test value |

For example, FFUF generates requests similar to:

```text
https://example.com/profile?id=test
https://example.com/profile?user=test
https://example.com/profile?username=test
https://example.com/profile?debug=test
```

Each request tests a different parameter name while keeping the value constant.

### 4.2 Example Wordlist

Create a file named `parameters.txt`:

```text
id
user
username
email
page
search
debug
admin
token
action
```

Run:

```bash
ffuf -w parameters.txt \
-u "https://example.com/profile?FUZZ=test"
```

The results should be analyzed to identify responses that differ from the application's normal behavior.

## 5. Establishing a Baseline Response

Before interpreting parameter fuzzing results, understand how the application responds to invalid parameter names.

For example:

```text
https://example.com/profile?invalidparameter=test
```

Send a baseline request:

```bash
curl -i \
"https://example.com/profile?invalidparameter=test"
```

Record the response characteristics.

| Characteristic | Example |
| -------------- | ------- |
| Status code | `200` |
| Response size | `3500` |
| Word count | `420` |
| Line count | `75` |
| Response content | Default profile page |

These values are illustrative.

The purpose of a baseline is to understand the application's behavior when a parameter is not recognized.

### 5.1 Why Baselines Matter

Some applications return the same page regardless of whether a parameter exists.

For example:

```text
?invalid1=test
?invalid2=test
?invalid3=test
```

All three requests might return identical responses.

Without a baseline, FFUF may produce many results that appear interesting but do not represent valid parameters.

Compare candidate responses against the baseline rather than relying only on HTTP status codes.

## 6. Filtering GET Parameter Results

FFUF provides several options for reducing response noise.

### 6.1 Filtering by Response Size

The `-fs` option filters responses with a specified size.

Example:

```bash
ffuf -w parameters.txt \
-u "https://example.com/profile?FUZZ=test" \
-fs 3500
```

This excludes responses whose size is exactly `3500` bytes.

Use the actual baseline size measured from the target.

### 6.2 Filtering by Status Code

The `-fc` option filters specific HTTP status codes.

Example:

```bash
ffuf -w parameters.txt \
-u "https://example.com/profile?FUZZ=test" \
-fc 404
```

This excludes responses returning HTTP `404`.

### 6.3 Matching Specific Status Codes

The `-mc` option matches selected status codes.

Example:

```bash
ffuf -w parameters.txt \
-u "https://example.com/profile?FUZZ=test" \
-mc 200,301,302,403
```

This displays responses with the specified status codes.

A recognized parameter does not necessarily return HTTP `200`. Some applications may return `400`, `401`, or `403` depending on their validation and authorization logic.

### 6.4 Filtering Reference

| Option | Function |
| ------ | -------- |
| `-mc` | Match HTTP status codes |
| `-fc` | Filter HTTP status codes |
| `-ms` | Match response sizes |
| `-fs` | Filter response sizes |
| `-mw` | Match response word counts |
| `-fw` | Filter response word counts |
| `-ml` | Match response line counts |
| `-fl` | Filter response line counts |
| `-mr` | Match response content using a regular expression |
| `-fr` | Filter response content using a regular expression |

Use these options according to the behavior of the target application.

## 7. Understanding POST Parameter Name Fuzzing

Not all parameters are transmitted through the URL.

Applications frequently receive parameters inside the HTTP request body.

For example, a login form might send:

```http
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded

username=admin&password=secret
```

Here, `username` and `password` are POST parameter names.

To discover unknown POST parameter names, place `FUZZ` inside the request body.

### 7.1 Basic POST Parameter Fuzzing

General command:

```bash
ffuf -w parameters.txt \
-u https://example.com/login \
-X POST \
-d "FUZZ=test" \
-H "Content-Type: application/x-www-form-urlencoded"
```

| Component | Description |
| --------- | ----------- |
| `-w parameters.txt` | Parameter name wordlist |
| `-u` | Target endpoint |
| `-X POST` | Uses the POST method |
| `-d "FUZZ=test"` | Places the fuzzing keyword in the request body |
| `-H` | Defines the request Content-Type |

FFUF replaces `FUZZ` with each candidate parameter name.

Example generated bodies:

```text
username=test
password=test
email=test
debug=test
```

This allows multiple possible POST parameter names to be tested automatically.

### 7.2 Important Content-Type Consideration

The request Content-Type must match the format expected by the application.

Common examples:

| Content-Type | Typical Use |
| ------------- | ----------- |
| `application/x-www-form-urlencoded` | Standard HTML form submissions |
| `multipart/form-data` | Form submissions containing files |
| `application/json` | JSON-based API requests |

Using an incorrect Content-Type may cause the application to ignore the submitted parameters.

## 8. GET vs POST Parameter Name Fuzzing

GET and POST parameter fuzzing follow the same basic concept, but the parameter location is different.

| Feature | GET | POST |
| ------- | --- | ---- |
| Parameter location | URL query string | Request body |
| Common syntax | `?FUZZ=value` | `FUZZ=value` |
| FFUF option | `-u` | `-d` |
| HTTP method | Usually GET | POST |
| Content-Type | Usually unnecessary for query parameters | Depends on body format |

### GET Example

```bash
ffuf -w parameters.txt \
-u "https://example.com/search?FUZZ=test"
```

### POST Example

```bash
ffuf -w parameters.txt \
-u https://example.com/search \
-X POST \
-d "FUZZ=test" \
-H "Content-Type: application/x-www-form-urlencoded"
```

The important difference is where the `FUZZ` keyword is placed.

## 9. Fuzzing Parameter Names with Existing Parameters

An endpoint may already contain known parameters.

For example:

```text
https://example.com/search?q=security
```

You may want to discover additional parameters without removing `q`.

Example:

```bash
ffuf -w parameters.txt \
-u "https://example.com/search?q=security&FUZZ=test"
```

FFUF generates requests such as:

```text
/search?q=security&id=test
/search?q=security&page=test
/search?q=security&debug=test
```

This approach preserves the existing query parameter while testing additional names.

It is useful when an endpoint requires a known parameter to function correctly.

## 10. Selecting Parameter Wordlists

Wordlist quality has a direct impact on parameter discovery.

A wordlist containing common application parameter names is generally more useful than an unrelated directory or filename wordlist.

### 10.1 Common Parameter Names

Example:

```text
id
user
username
email
password
token
page
limit
offset
search
query
action
debug
redirect
callback
```

### 10.2 SecLists Parameter Wordlists

The SecLists collection includes wordlists designed for web content discovery and parameter testing.

A commonly used file is:

```text
Discovery/Web-Content/burp-parameter-names.txt
```

Example command:

```bash
ffuf -w /usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt \
-u "https://example.com/profile?FUZZ=test"
```

The exact local path depends on how SecLists is installed.

### 10.3 Choosing a Wordlist

| Wordlist Type | Suitable Situation |
| ------------- | ------------------ |
| Common parameter names | General web application testing |
| API parameter names | REST API endpoints |
| Application-specific names | Known framework or application |
| Custom wordlist | Parameters suggested by application behavior |
| Large combined wordlists | Broader discovery when smaller lists are insufficient |

Start with relevant, manageable wordlists before moving to larger collections.

## 11. Interpreting Parameter Discovery Results

A response that differs from the baseline may indicate that the application recognizes a parameter.

However, response differences do not automatically prove that a parameter is valid or useful.

Consider this example:

```text
id          [Status: 200, Size: 3500]
user        [Status: 200, Size: 4100]
debug       [Status: 200, Size: 3500]
page        [Status: 302, Size: 250]
```

Possible observations:

- `user` returns a response with a different size.
- `page` returns a redirect.
- `id` and `debug` appear similar to the baseline.

These observations are clues, not final conclusions.

### 11.1 What to Investigate

| Characteristic | Investigation |
| -------------- | ------------ |
| Status code | Did the response status change? |
| Response size | Is the body different from the baseline? |
| Response content | Does the application display different information? |
| Redirect | Does the parameter trigger navigation? |
| Error message | Does the application reveal parameter validation behavior? |
| Headers | Are there changes in application response headers? |

### 11.2 Recognized vs Useful Parameters

A recognized parameter is not necessarily security-sensitive.

For example:

```text
?theme=dark
```

The application may accept this parameter but only use it to change the page appearance.

A parameter becomes more interesting when it affects application functionality, data access, authorization, or request processing.

Further testing is required to understand its purpose.

## 12. Common Reasons for False Positives

Parameter fuzzing can produce results that appear valid but are not meaningful.

Common causes include:

| Cause | Explanation |
| ----- | ----------- |
| Generic error pages | Unknown parameters may trigger a shared error response |
| Dynamic content | Timestamps or random values change response sizes |
| Session-dependent responses | Responses vary according to session state |
| Redirect behavior | Different URLs may redirect to the same location |
| Application defaults | Unknown parameters may be silently ignored |
| Incorrect test values | A valid parameter may require a specific value format |

Do not classify a parameter as valid based on a single response characteristic.

Compare multiple requests and investigate the application behavior.

## 13. Practical Parameter Discovery Workflow

The following workflow provides a structured approach to parameter name fuzzing.

### Step 1 — Identify the Endpoint

Choose an endpoint that you are authorized to test.

Example:

```text
https://example.com/profile
```

### Step 2 — Understand Existing Parameters

Inspect the URL, application forms, API documentation, and normal browser requests.

Identify any parameters already known.

### Step 3 — Establish a Baseline

Send a request using an invalid parameter name.

Example:

```bash
curl -i \
"https://example.com/profile?invalidparameter=test"
```

Record the response characteristics.

### Step 4 — Select a Wordlist

Choose a parameter-focused wordlist.

Example:

```text
parameters.txt
```

### Step 5 — Run GET Parameter Fuzzing

```bash
ffuf -w parameters.txt \
-u "https://example.com/profile?FUZZ=test"
```

### Step 6 — Reduce Response Noise

If the invalid parameter consistently returns a response size of `3500` bytes:

```bash
ffuf -w parameters.txt \
-u "https://example.com/profile?FUZZ=test" \
-fs 3500
```

Replace the example size with the measured baseline.

### Step 7 — Test POST Parameters

If the endpoint accepts form submissions, test the request body:

```bash
ffuf -w parameters.txt \
-u https://example.com/profile \
-X POST \
-d "FUZZ=test" \
-H "Content-Type: application/x-www-form-urlencoded"
```

### Step 8 — Verify Interesting Results

Send individual requests using the candidate parameter names.

Compare the responses against the baseline.

### Step 9 — Document Findings

Record:

- Endpoint.
- HTTP method.
- Candidate parameter name.
- Test value.
- Response status.
- Response size.
- Observed behavior.
- Verification result.

## 14. Common Mistakes

| Mistake | Why It Is a Problem | Solution |
| ------- | ------------------ | -------- |
| Placing `FUZZ` in the parameter value | Tests values instead of names | Put `FUZZ` before `=` |
| Ignoring the baseline | Creates false positives | Establish a reference response |
| Using directory wordlists | Candidate names may be irrelevant | Use parameter-focused wordlists |
| Forgetting `-X POST` | Sends the wrong request method | Specify POST when required |
| Using the wrong Content-Type | The application may not parse the body | Match the expected request format |
| Filtering only HTTP `200` | May hide recognized parameters with other responses | Analyze multiple response characteristics |
| Ignoring existing parameters | The endpoint may require them | Preserve known parameters |
| Assuming every response difference is valid | Dynamic behavior can create noise | Verify results individually |
| Ignoring authentication | The endpoint may require a valid session | Reproduce the authorized request context |

## 15. Practical Exercise

Complete the following exercises using a local application or an explicitly authorized training environment.

**Exercise 1 — Understanding Parameters**

Given this URL:

```text
https://example.com/search?q=security&page=2
```

Identify:

- The endpoint.
- The first parameter name and value.
- The second parameter name and value.

**Exercise 2 — GET Parameter Name Fuzzing**

Create a wordlist:

```text
id
user
username
email
debug
page
token
```

Construct an FFUF command that tests these names against:

```text
https://example.com/profile
```

Use `test` as the fixed parameter value.

**Exercise 3 — POST Parameter Name Fuzzing**

Construct an FFUF command that:

- Uses POST.
- Sends `FUZZ=test` in the request body.
- Uses `application/x-www-form-urlencoded`.
- Reads candidate names from `parameters.txt`.

**Exercise 4 — Baseline Analysis**

Send a request using an invalid parameter name.

Record its:

- HTTP status.
- Response size.
- Response content.

Explain why this response is useful during fuzzing.

**Exercise 5 — Response Filtering**

Assume the baseline response size is `3500` bytes.

Modify your GET fuzzing command to filter responses of this size.

**Exercise 6 — Existing Parameters**

Given:

```text
https://example.com/search?q=security
```

Construct an FFUF command that preserves `q=security` while fuzzing additional parameter names.

**Exercise 7 — Result Verification**

Assume FFUF reports that `user` produces a different response size.

Describe how you would verify whether `user` is actually recognized by the application.

## 16. Key Takeaways

- HTTP parameters provide information to web applications.
- Parameter name fuzzing discovers undocumented or unknown parameter names.
- GET parameters are commonly transmitted through URL query strings.
- POST parameters can be transmitted through the request body.
- FFUF replaces the `FUZZ` keyword with entries from a wordlist.
- GET parameter name fuzzing places `FUZZ` before the equals sign in the URL.
- POST parameter name fuzzing places `FUZZ` inside the request body.
- The `-X` option specifies the HTTP method.
- The `-d` option supplies request body data.
- The Content-Type must match the format expected by the application.
- Baseline responses help identify and reduce false positives.
- Response status, size, content, redirects, and headers should be analyzed together.
- Interesting parameters must be verified before being documented as valid findings.

## 17. Next Lesson

**Lesson 17 — Parameter Value Fuzzing**

In the next lesson, we will explore how to test different values for known parameter names, understand application responses, and use FFUF to investigate parameter behavior systematically.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Usage Examples](https://github.com/ffuf/ffuf#usage)
- [FFUF Official Documentation](https://github.com/ffuf/ffuf/wiki)
- [SecLists — Web Content Discovery Wordlists](https://github.com/danielmiessler/SecLists)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>