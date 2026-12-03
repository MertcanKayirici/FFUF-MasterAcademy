# 10 - HTTP Methods and Request Construction

> **FFUF Master Academy — Course 10**

## 1. Introduction

HTTP is the communication protocol used by web applications to exchange requests and responses between clients and servers.

During web fuzzing, identifying a target URL is only part of the process. The HTTP method, headers, and request body can also determine how an application processes incoming requests.

FFUF provides several options for customizing HTTP requests, allowing testers to investigate different application behaviors.

In this lesson, we will explore HTTP methods, request construction, custom headers, request bodies, and how these components work together during fuzzing.

## 2. Understanding HTTP Requests

An HTTP request is a message sent by a client to a server to request a resource or perform an operation.

A typical HTTP request contains several components:

```http
POST /api/users HTTP/1.1
Host: example.com
Content-Type: application/json
Accept: application/json
Content-Length: 35

{"username":"admin","active":true}
```

The main components are:

| Component | Description |
|---|---|
| Method | Defines the intended operation |
| Request target | Identifies the requested resource |
| HTTP version | Defines the protocol version |
| Headers | Provide additional request information |
| Body | Contains optional data sent to the server |

FFUF allows these components to be customized through command-line options.

## 3. Understanding HTTP Methods

HTTP methods describe the intended action of a request.

Different methods can cause the same endpoint to behave differently.

The most commonly encountered HTTP methods include:

| Method | General Purpose |
|---|---|
| `GET` | Retrieve a resource |
| `POST` | Submit data or initiate processing |
| `PUT` | Create or replace a resource |
| `PATCH` | Partially modify a resource |
| `DELETE` | Request resource deletion |
| `HEAD` | Retrieve response headers without the response body |
| `OPTIONS` | Discover communication options supported by a resource |

The actual behavior depends on the server-side application.

For example, a `GET` request to `/users` may retrieve user information, while a `POST` request to the same endpoint may submit a new user record.

### 3.1 GET Method

The `GET` method is commonly used to retrieve resources.

Example:

```http
GET /products HTTP/1.1
Host: example.com
```

A basic FFUF command:

```bash
ffuf -w wordlist.txt -u http://127.0.0.1:8080/FUZZ
```

FFUF uses GET as its default method when no alternative method is specified.

### 3.2 POST Method

The `POST` method is commonly used to submit data to an application.

Example:

```http
POST /api/users HTTP/1.1
Host: example.com
Content-Type: application/json

{"username":"admin"}
```

FFUF can construct POST requests using `-X` and `-d`.

```bash
ffuf -w usernames.txt \
-u http://127.0.0.1:8080/api/users \
-X POST \
-d '{"username":"FUZZ"}' \
-H "Content-Type: application/json"
```

Each wordlist entry replaces `FUZZ` in the request body.

### 3.3 PUT Method

The `PUT` method is generally used to create or replace a resource at a specified location.

Example:

```http
PUT /api/users/10 HTTP/1.1
Host: example.com
Content-Type: application/json

{"username":"test-user"}
```

FFUF command:

```bash
ffuf -w payloads.txt \
-u http://127.0.0.1:8080/api/users/10 \
-X PUT \
-H "Content-Type: application/json" \
-d '{"username":"FUZZ"}'
```

### 3.4 PATCH Method

The `PATCH` method is used to apply partial modifications to a resource.

Example:

```http
PATCH /api/users/10 HTTP/1.1
Host: example.com
Content-Type: application/json

{"role":"editor"}
```

FFUF command:

```bash
ffuf -w roles.txt \
-u http://127.0.0.1:8080/api/users/10 \
-X PATCH \
-H "Content-Type: application/json" \
-d '{"role":"FUZZ"}'
```

### 3.5 DELETE Method

The `DELETE` method requests the removal of a resource.

Example:

```http
DELETE /api/users/10 HTTP/1.1
Host: example.com
```

FFUF can send DELETE requests:

```bash
ffuf -w ids.txt \
-u http://127.0.0.1:8080/api/users/FUZZ \
-X DELETE
```

**Important:** DELETE, PUT, and PATCH requests can modify application data. Never test them against production resources unless the authorization and testing scope explicitly permit it. Prefer a disposable local lab.

### 3.6 HEAD and OPTIONS Methods

The `HEAD` method requests response headers without the response body.

```bash
ffuf -w paths.txt \
-u http://127.0.0.1:8080/FUZZ \
-X HEAD
```

The `OPTIONS` method can be used to inspect communication options supported by a resource.

```bash
ffuf -w paths.txt \
-u http://127.0.0.1:8080/FUZZ \
-X OPTIONS
```

An application may return an `Allow` response header listing supported methods.

For example:

```http
HTTP/1.1 204 No Content
Allow: GET, POST, OPTIONS
```

This is useful when investigating how an endpoint handles different HTTP methods.

## 4. Using the -X Option

FFUF provides the `-X` option to specify the HTTP method.

Syntax:

```bash
-X METHOD
```

Example:

```bash
ffuf -w wordlist.txt \
-u http://127.0.0.1:8080/FUZZ \
-X POST
```

In this command:

| Component | Description |
|---|---|
| `-X` | Specifies the HTTP method |
| `POST` | Selected method |
| `-u` | Target URL |
| `-w` | Input wordlist |

You can use standard HTTP methods or other method names supported by the target server.

The selected method should match the behavior you want to investigate.

## 5. Understanding HTTP Headers

HTTP headers provide additional information about a request or response.

For example:

```http
GET /api/users HTTP/1.1
Host: example.com
Accept: application/json
User-Agent: Mozilla/5.0
Authorization: Bearer example-token
```

Headers can communicate:

- Accepted response formats.
- Authentication information.
- Content types.
- Client information.
- Session or application metadata.

FFUF uses the `-H` option to define custom request headers.

### 5.1 Basic Header Construction

Syntax:

```bash
-H "Header-Name: Header-Value"
```

Example:

```bash
ffuf -w wordlist.txt \
-u http://127.0.0.1:8080/FUZZ \
-H "Accept: application/json"
```

This adds the following header:

```http
Accept: application/json
```

### 5.2 Multiple Headers

FFUF accepts multiple `-H` options.

Example:

```bash
ffuf -w wordlist.txt \
-u http://127.0.0.1:8080/FUZZ \
-H "Accept: application/json" \
-H "User-Agent: FFUF-Master-Academy"
```

The resulting request contains both headers:

```http
GET /FUZZ HTTP/1.1
Host: 127.0.0.1:8080
Accept: application/json
User-Agent: FFUF-Master-Academy
```

### 5.3 Content-Type Header

The `Content-Type` header describes the format of the request body.

Common values include:

| Content-Type | Description |
|---|---|
| `application/json` | JSON request body |
| `application/x-www-form-urlencoded` | URL-encoded form data |
| `multipart/form-data` | Form data containing multiple parts |
| `text/plain` | Plain-text data |
| `application/xml` | XML request body |

The correct value depends on what the application expects.

For example, a JSON API may reject a request if the body is JSON but the `Content-Type` header is missing or incorrect.

## 6. Understanding the -d Option

The `-d` option defines request body data.

It is commonly used when testing POST, PUT, and PATCH requests.

Syntax:

```bash
-d "REQUEST_BODY"
```

Example:

```bash
ffuf -w usernames.txt \
-u http://127.0.0.1:8080/login \
-X POST \
-d "username=FUZZ&password=test"
```

For each wordlist entry, FFUF replaces `FUZZ` in the request body.

Example wordlist:

```text
admin
manager
developer
support
```

Generated request bodies:

```text
username=admin&password=test
username=manager&password=test
username=developer&password=test
username=support&password=test
```

**Important:** FFUF does not automatically configure the `Content-Type` header based on the request body. You must specify the appropriate header when the application requires it.

## 7. Constructing Form-Based Requests

Many web applications use URL-encoded form data.

A typical form request looks like this:

```http
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded

username=admin&password=example
```

FFUF can reproduce this request:

```bash
ffuf -w usernames.txt \
-u http://127.0.0.1:8080/login \
-X POST \
-H "Content-Type: application/x-www-form-urlencoded" \
-d "username=FUZZ&password=example"
```

The `FUZZ` keyword identifies the value being tested.

The request body can contain multiple parameters:

```text
username=FUZZ&password=example&remember=true
```

Only the value associated with `username` changes between requests.

## 8. Constructing JSON Requests

Modern web applications frequently communicate through JSON APIs.

A JSON request body might look like this:

```json
{
  "username": "admin",
  "role": "user",
  "active": true
}
```

To fuzz the username field:

```bash
ffuf -w usernames.txt \
-u http://127.0.0.1:8080/api/users \
-X POST \
-H "Content-Type: application/json" \
-d '{"username":"FUZZ","role":"user","active":true}'
```

For every payload, FFUF generates a different JSON request body.

Example:

```json
{"username":"admin","role":"user","active":true}
```

```json
{"username":"manager","role":"user","active":true}
```

```json
{"username":"developer","role":"user","active":true}
```

The surrounding JSON structure remains unchanged.

## 9. Placing FUZZ in Different Request Components

One of FFUF's important capabilities is the ability to place the `FUZZ` keyword in different parts of an HTTP request.

The keyword can be used in:

- URL paths.
- Query parameters.
- HTTP headers.
- Request body data.

### 9.1 Fuzzing the URL

```bash
ffuf -w wordlist.txt \
-u http://127.0.0.1:8080/FUZZ
```

### 9.2 Fuzzing a Header Value

```bash
ffuf -w hosts.txt \
-u http://127.0.0.1:8080/ \
-H "Host: FUZZ"
```

### 9.3 Fuzzing a Header Name

```bash
ffuf -w headers.txt \
-u http://127.0.0.1:8080/ \
-H "FUZZ: test"
```

### 9.4 Fuzzing Request Body Data

```bash
ffuf -w values.txt \
-u http://127.0.0.1:8080/api/test \
-X POST \
-d '{"value":"FUZZ"}' \
-H "Content-Type: application/json"
```

The following diagram summarizes the available locations:

```text
             HTTP Request
                  |
       +----------+----------+
       |          |          |
       v          v          v
      URL       Headers     Body
       |          |          |
       v          v          v
    /FUZZ     Name: FUZZ  {"id":"FUZZ"}
       |          |          |
       +----------+----------+
                  |
                  v
          Payload Replacement
                  |
                  v
           HTTP Request Sent
```

This flexibility allows FFUF to test application inputs beyond URL paths.

## 10. Understanding Request Construction Order

A complete FFUF request can combine multiple options.

Consider:

```bash
ffuf -w usernames.txt \
-u http://127.0.0.1:8080/api/login \
-X POST \
-H "Content-Type: application/json" \
-H "Accept: application/json" \
-d '{"username":"FUZZ","password":"example"}'
```

The request contains:

| Component | Value |
|---|---|
| Method | `POST` |
| URL | `/api/login` |
| Content-Type | `application/json` |
| Accept | `application/json` |
| Body | JSON object |
| Input position | `username` |

Conceptually, the generated HTTP request looks like this:

```http
POST /api/login HTTP/1.1
Host: 127.0.0.1:8080
Content-Type: application/json
Accept: application/json

{"username":"admin","password":"example"}
```

The next request uses the next wordlist entry.

The order of command-line options does not represent the order of HTTP transmission. FFUF combines the supplied configuration to construct each request.

## 11. Understanding Default Method Behavior

FFUF uses GET when no alternative method is specified.

When request body data is supplied with `-d`, FFUF uses POST by default unless another method is explicitly selected.

For example:

```bash
ffuf -w values.txt \
-u http://127.0.0.1:8080/api/test \
-d '{"value":"FUZZ"}' \
-H "Content-Type: application/json"
```

This request uses POST.

You can explicitly select another method with `-X`:

```bash
ffuf -w values.txt \
-u http://127.0.0.1:8080/api/test \
-X PUT \
-d '{"value":"FUZZ"}' \
-H "Content-Type: application/json"
```

Explicitly specifying the method makes complex commands easier to understand and maintain.

## 12. Practical Fuzzing Workflow

The following workflow demonstrates how to construct and execute different request types.

### Step 1 — Identify the Endpoint

Start with the endpoint you want to investigate:

```text
http://127.0.0.1:8080/api/users
```

### Step 2 — Identify the Expected Method

Determine whether the endpoint expects GET, POST, PUT, PATCH, or another method.

### Step 3 — Identify Required Headers

For a JSON endpoint, the application may require:

```http
Content-Type: application/json
Accept: application/json
```

### Step 4 — Identify the Request Body

Example:

```json
{
  "username": "FUZZ",
  "active": true
}
```

### Step 5 — Construct the FFUF Command

```bash
ffuf -w usernames.txt \
-u http://127.0.0.1:8080/api/users \
-X POST \
-H "Content-Type: application/json" \
-H "Accept: application/json" \
-d '{"username":"FUZZ","active":true}'
```

### Step 6 — Analyze Responses

Review:

- HTTP status codes.
- Response sizes.
- Response headers.
- Response body structure.
- Differences between payloads.
- Application errors.

A response difference can indicate that the application processes particular inputs differently. It should be investigated rather than automatically treated as a vulnerability.

## 13. Common Mistakes

| Mistake | Why It Is a Problem | Solution |
|---|---|---|
| Using the wrong HTTP method | The endpoint may reject or process the request differently | Verify the expected method |
| Forgetting `-X` when a specific method is required | FFUF may use GET or the body-related default | Specify the method explicitly |
| Forgetting `Content-Type` | The server may not interpret the request body correctly | Add the appropriate header |
| Using invalid JSON | The application may reject the request | Validate the JSON structure |
| Incorrect quotation marks | The shell may interpret special characters unexpectedly | Quote request bodies carefully |
| Placing `FUZZ` in the wrong location | The intended input is not tested | Verify the request structure |
| Assuming `-d` automatically sets headers | FFUF does not infer the required Content-Type | Configure headers explicitly |
| Sending destructive methods to production | Data may be modified or deleted | Use an authorized disposable lab |

## 14. Practical Exercise

Complete the following exercises using a local lab application.

**Exercise 1 — GET Request**

Construct a command that:

- Uses `paths.txt`.
- Targets `http://127.0.0.1:8080/FUZZ`.
- Uses the default HTTP method.

Identify which method FFUF uses.

**Exercise 2 — POST Request**

Construct a command that:

- Uses `usernames.txt`.
- Targets `/login`.
- Uses POST.
- Places `FUZZ` in the `username` parameter.
- Uses `example` as the password.

**Exercise 3 — Custom Headers**

Modify the previous command to include:

```http
Content-Type: application/x-www-form-urlencoded
Accept: application/json
```

**Exercise 4 — JSON Request**

Construct a POST request with this body:

```json
{
  "username": "FUZZ",
  "role": "user"
}
```

Include the appropriate Content-Type header.

**Exercise 5 — PUT and PATCH**

Using a disposable local test resource, construct:

1. A PUT request that fuzzes a JSON field.
2. A PATCH request that fuzzes a JSON field.

Explain the difference between the two methods.

**Exercise 6 — Request Analysis**

Given the following request:

```http
POST /api/search HTTP/1.1
Host: 127.0.0.1:8080
Content-Type: application/json
Accept: application/json

{"query":"FUZZ","limit":10}
```

Identify:

1. HTTP method.
2. Request path.
3. Content-Type.
4. Accept header.
5. Request body.
6. Fuzzing position.

## 15. Key Takeaways

- HTTP methods define the intended operation of a request.
- FFUF uses GET by default when no alternative method is selected.
- The `-X` option specifies the HTTP method.
- The `-H` option adds custom request headers and can be repeated.
- The `-d` option defines request body data.
- Supplying `-d` implies POST unless another method is explicitly selected.
- FFUF does not automatically determine the correct Content-Type header.
- The `FUZZ` keyword can be placed in URLs, headers, and request bodies.
- Correct request construction is essential for meaningful fuzzing results.
- Destructive HTTP methods should only be tested within an explicitly authorized scope.

## 16. Next Lesson

**Lesson 11 — Header Fuzzing**

In the next lesson, we will focus on HTTP headers as fuzzing locations, including header values, header names, custom headers, and practical header discovery techniques.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Documentation — Request Construction](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Request Options](https://github.com/ffuf/ffuf/wiki/Request-options)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>