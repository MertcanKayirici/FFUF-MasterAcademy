# 13 - Request Body and POST Fuzzing

> **FFUF Master Academy — Course 13**

## 1. Introduction

HTTP requests can carry data in their body. This is especially common when applications process login forms, registration forms, search requests, API operations, and other user-submitted information.

Unlike GET requests, which commonly pass parameters through the URL, POST requests often carry data inside the HTTP request body.

FFUF supports request body fuzzing through the `-d` option. By placing the `FUZZ` keyword inside the body, different payloads can be tested automatically.

In this lesson, we will explore request body fundamentals, POST requests, form data, JSON bodies, and practical fuzzing workflows.

## 2. Understanding the HTTP Request Body

An HTTP request body contains data sent from a client to a server.

Consider the following request:

```http
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 29

username=admin&password=test
```

The request contains several important components:

| Component | Description |
| --------- | ----------- |
| `POST` | HTTP request method |
| `/login` | Requested resource |
| `Content-Type` | Describes the body format |
| `Content-Length` | Indicates the body length |
| Request body | Contains submitted data |

The body in this example contains two parameters:

```text
username=admin
password=test
```

These parameters are sent to the server for processing.

## 3. Understanding POST Requests

POST is an HTTP method commonly used to submit data to a server.

Typical use cases include:

- User authentication.
- Account registration.
- Contact forms.
- Data submission.
- API operations.
- Search and filtering interfaces.

Example:

```http
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded

username=admin&password=test
```

The server processes the submitted information and generates a response.

### 3.1 GET vs POST

| Feature | GET | POST |
| ------- | --- | ---- |
| Common purpose | Retrieve resources | Submit data |
| Parameters | Commonly in URL query string | Commonly in request body |
| Request body | Not commonly used | Commonly used |
| Data visibility | Parameters may appear in URL | Body is not normally shown in URL |
| Caching | Can be cached under appropriate conditions | Not normally cached by default |
| Typical use | Search and resource retrieval | Forms and data submission |

**Important:** POST does not automatically make submitted data secure. HTTPS is still necessary to protect data in transit.

## 4. Using the -d Option

FFUF uses the `-d` option to define request body data.

General syntax:

```bash
-d "parameter=value"
```

Example:

```bash
ffuf -w values.txt \
-u http://127.0.0.1:8080/login \
-X POST \
-d "username=admin&password=FUZZ"
```

| Component | Description |
| --------- | ----------- |
| `-w values.txt` | Wordlist containing test values |
| `-u` | Target URL |
| `-X POST` | Explicitly selects the POST method |
| `-d` | Defines request body data |
| `FUZZ` | Payload injection point |

FFUF replaces `FUZZ` with each entry from the wordlist.

### 4.1 Understanding Default Method Behavior

FFUF uses GET by default when no request method is specified.

When `-d` is supplied without an explicit method, FFUF automatically selects POST.

Example:

```bash
ffuf -w values.txt \
-u http://127.0.0.1:8080/login \
-d "username=admin&password=FUZZ"
```

For clarity, explicitly specifying `-X POST` is often useful when reading or documenting commands.

If another method is explicitly selected with `-X`, FFUF uses that method instead.

## 5. Understanding Content-Type

The `Content-Type` header describes the format of the request body.

Applications often expect a specific content type when processing submitted data.

Common content types include:

| Content-Type | Description |
| ------------ | ----------- |
| `application/x-www-form-urlencoded` | URL-encoded form data |
| `multipart/form-data` | Form data containing multiple parts, commonly used for file uploads |
| `application/json` | JSON-formatted data |
| `text/plain` | Plain text data |
| `application/xml` | XML-formatted data |

FFUF does not automatically configure the appropriate `Content-Type` based on the body supplied through `-d`.

You must provide the required header when the application expects it.

### 5.1 Form URL-Encoded Data

A common HTML form submission uses:

```http
Content-Type: application/x-www-form-urlencoded
```

Example body:

```text
username=admin&password=test
```

FFUF command:

```bash
ffuf -w passwords.txt \
-u http://127.0.0.1:8080/login \
-X POST \
-H "Content-Type: application/x-www-form-urlencoded" \
-d "username=admin&password=FUZZ"
```

This command tests different password values while keeping the username constant.

## 6. Fuzzing POST Parameters

POST body fuzzing can target different parameters depending on the application's request structure.

Consider a login form:

```text
username=admin&password=test
```

You can test the password parameter by placing `FUZZ` in its value.

### 6.1 Fuzzing a Parameter Value

Example:

```bash
ffuf -w passwords.txt \
-u http://127.0.0.1:8080/login \
-X POST \
-H "Content-Type: application/x-www-form-urlencoded" \
-d "username=admin&password=FUZZ"
```

Example wordlist:

```text
password123
admin123
test123
welcome
```

Generated body examples:

```text
username=admin&password=password123
username=admin&password=admin123
username=admin&password=test123
username=admin&password=welcome
```

This tests how the application responds to different values.

### 6.2 Fuzzing a Parameter Name

FFUF can also test parameter names by placing `FUZZ` in the name position.

Example:

```bash
ffuf -w parameter-names.txt \
-u http://127.0.0.1:8080/profile \
-X POST \
-H "Content-Type: application/x-www-form-urlencoded" \
-d "FUZZ=test"
```

Example wordlist:

```text
id
username
email
role
status
```

Generated body examples:

```text
id=test
username=test
email=test
role=test
status=test
```

This can help identify parameters that an application recognizes.

## 7. Fuzzing Multiple Body Values

A request body may contain multiple parameters.

For example:

```text
username=admin&role=user&status=active
```

You can place a fuzzing keyword inside one parameter while keeping the others constant.

Example:

```bash
ffuf -w roles.txt \
-u http://127.0.0.1:8080/profile \
-X POST \
-H "Content-Type: application/x-www-form-urlencoded" \
-d "username=admin&role=FUZZ&status=active"
```

In this example:

| Parameter | Value | Behavior |
| --------- | ----- | -------- |
| `username` | `admin` | Constant |
| `role` | `FUZZ` | Fuzzed |
| `status` | `active` | Constant |

This approach helps isolate the behavior of an individual parameter.

## 8. Fuzzing JSON Request Bodies

Modern web applications frequently use JSON when communicating with APIs.

Example JSON body:

```json
{
  "username": "admin",
  "role": "user",
  "status": "active"
}
```

The request commonly includes:

```http
Content-Type: application/json
```

### 8.1 Basic JSON Body Fuzzing

FFUF can place `FUZZ` inside a JSON value.

Example:

```bash
ffuf -w values.txt \
-u http://127.0.0.1:8080/api/profile \
-X POST \
-H "Content-Type: application/json" \
-d '{"username":"FUZZ","role":"user"}'
```

If the wordlist contains:

```text
admin
guest
test
```

FFUF generates JSON bodies similar to:

```json
{"username":"admin","role":"user"}
```

```json
{"username":"guest","role":"user"}
```

```json
{"username":"test","role":"user"}
```

### 8.2 Fuzzing a JSON Parameter Name

The keyword can also be placed inside a JSON property name.

Example:

```bash
ffuf -w parameter-names.txt \
-u http://127.0.0.1:8080/api/profile \
-X POST \
-H "Content-Type: application/json" \
-d '{"FUZZ":"test"}'
```

This tests different JSON property names.

The application may ignore unknown properties, reject them, or process recognized properties.

## 9. Understanding URL Encoding in Form Data

Form URL-encoded data uses encoding rules to represent certain characters safely.

For example:

| Character | Encoded Form |
| --------- | ------------ |
| Space | `+` or `%20` |
| `&` | `%26` |
| `=` | `%3D` |
| `/` | `%2F` |
| `?` | `%3F` |

Consider this value:

```text
hello world
```

It may be represented as:

```text
hello+world
```

The exact encoding behavior depends on the request format and how the client constructs the request.

When testing form parameters, pay attention to special characters that may affect how the server parses the body.

## 10. Using Raw HTTP Requests

FFUF also supports loading a complete HTTP request from a file using the `-request` option.

This can be useful when a request contains several headers, cookies, and a complex body.

Example file: `request.txt`

```http
POST /login HTTP/1.1
Host: 127.0.0.1:8080
Content-Type: application/x-www-form-urlencoded

username=admin&password=FUZZ
```

Run:

```bash
ffuf -w passwords.txt \
-request request.txt \
-request-proto http
```

The raw request file contains:

1. The HTTP request line.
2. Request headers.
3. A blank line separating headers from the body.
4. The request body.

The `-request-proto` option specifies the protocol to use with the raw request. Its default is HTTPS.

Raw requests are especially useful when reproducing requests captured from a browser or an HTTP interception tool.

## 11. Analyzing POST Fuzzing Results

POST fuzzing results should be interpreted by comparing responses.

For example:

```text
admin123       [Status: 401, Size: 512]
password123    [Status: 401, Size: 512]
welcome        [Status: 200, Size: 2048]
test123        [Status: 401, Size: 512]
```

The different response may indicate that the application handled one input differently.

However, a `200` response does not automatically mean that the submitted data was accepted.

The application might return a generic page or an error message with a successful HTTP status.

### 11.1 Important Response Characteristics

| Field | What to Investigate |
| ----- | ------------------- |
| Status | Did the HTTP status change? |
| Size | Did the response body size change? |
| Words | Did the number of words change? |
| Lines | Did the response structure change? |
| Redirect | Did the server redirect the request? |
| Content | Did the application return a different message or resource? |

### 11.2 Establishing a Baseline

Before fuzzing, send a normal request with a known test value.

Example:

```bash
curl -i \
-X POST \
-H "Content-Type: application/x-www-form-urlencoded" \
-d "username=admin&password=invalid" \
http://127.0.0.1:8080/login
```

Record the response.

Then compare it with the responses generated by FFUF.

This helps identify meaningful differences instead of treating every response as an interesting result.

## 12. Practical POST Fuzzing Workflow

The following workflow combines the techniques covered in this lesson.

### Step 1 — Inspect the Request

Identify:

- Target endpoint.
- HTTP method.
- Request body.
- Content-Type.
- Required headers.
- Required cookies or session data.

### Step 2 — Reproduce the Request

Use `curl` to send a normal request to your local lab.

```bash
curl -i \
-X POST \
-H "Content-Type: application/x-www-form-urlencoded" \
-d "username=admin&password=test" \
http://127.0.0.1:8080/login
```

### Step 3 — Create a Wordlist

Create a file named `values.txt`:

```text
test
admin123
password123
welcome
```

### Step 4 — Construct the FFUF Command

```bash
ffuf -w values.txt \
-u http://127.0.0.1:8080/login \
-X POST \
-H "Content-Type: application/x-www-form-urlencoded" \
-d "username=admin&password=FUZZ"
```

### Step 5 — Review the Results

Compare:

- HTTP status codes.
- Response sizes.
- Redirects.
- Response content.

### Step 6 — Verify Interesting Responses

Reproduce interesting requests manually using `curl` or an HTTP interception tool.

Document the request and response behavior.

## 13. Common Mistakes

| Mistake | Why It Is a Problem | Solution |
| ------- | ------------------ | -------- |
| Forgetting `-d` | No request body is supplied | Define the body with `-d` |
| Using the wrong HTTP method | The application may not process the request as expected | Verify the original request method |
| Missing Content-Type | The server may parse the body incorrectly | Set the expected Content-Type |
| Placing FUZZ in the wrong location | The wrong body component is tested | Check the request structure |
| Breaking JSON syntax | The server may reject malformed JSON | Keep the body valid |
| Confusing parameter names and values | The fuzzing objective becomes unclear | Identify the intended injection point |
| Ignoring URL encoding | Special characters may change the body structure | Understand the expected encoding |
| Assuming HTTP 200 means success | The application may return an error page with status 200 | Inspect response content |
| Fuzzing without a baseline | Normal application behavior may be misinterpreted | Establish a baseline first |

## 14. Practical Exercise

Complete the following exercises using a local lab application.

**Exercise 1 — Basic POST Request**

Construct an FFUF command that sends:

```text
username=admin&password=FUZZ
```

Use the POST method and a suitable Content-Type header.

**Exercise 2 — Parameter Value Fuzzing**

Create a wordlist containing:

```text
test
admin123
password123
welcome
```

Use it to fuzz the password parameter.

**Exercise 3 — Parameter Name Fuzzing**

Create a wordlist containing:

```text
username
email
id
role
status
```

Construct a request that fuzzes the parameter name.

**Exercise 4 — JSON Body Fuzzing**

Construct an FFUF command that sends:

```json
{
  "username": "FUZZ",
  "role": "user"
}
```

Use the appropriate Content-Type header.

**Exercise 5 — Multiple Parameters**

Construct a request body containing:

```text
username=admin&role=FUZZ&status=active
```

Identify which parameter remains constant and which one is fuzzed.

**Exercise 6 — Raw Request Fuzzing**

Create a raw HTTP request file containing:

- A POST request line.
- A Host header.
- A Content-Type header.
- A request body containing `FUZZ`.

Run FFUF using the `-request` option.

**Exercise 7 — Response Analysis**

Compare the responses generated by your tests.

Identify which response differences are meaningful and explain why they require further investigation.

## 15. Key Takeaways

- HTTP request bodies carry data from clients to servers.
- POST requests commonly use request bodies to submit information.
- FFUF uses the `-d` option to define request body data.
- When `-d` is supplied without an explicit method, FFUF selects POST.
- The `Content-Type` header describes the format of the request body.
- FFUF does not automatically configure Content-Type based on body data.
- The `FUZZ` keyword can be placed inside form data and JSON bodies.
- Both parameter names and parameter values can be fuzzed.
- The `-request` option supports complete raw HTTP requests.
- Baseline comparison and manual verification are essential when analyzing POST fuzzing results.

## 16. Next Lesson

**Lesson 14 — JSON and API Fuzzing**

In the next lesson, we will focus on JSON-based APIs, API request structures, JSON parameter discovery, and practical techniques for testing API endpoints with FFUF.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Usage Examples](https://github.com/ffuf/ffuf#usage)
- [FFUF Official Documentation](https://github.com/ffuf/ffuf/wiki)
- [FFUF Request Configuration](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Request Options](https://github.com/ffuf/ffuf/wiki/Request-options)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>