# Part 03 — Request Fuzzing

## Overview

This section focuses on fuzzing different components of HTTP requests using FFUF.

In the previous section, you explored web enumeration techniques to discover directories, files, extensions, virtual hosts, and parameters.

In this section, you will move beyond URL-based fuzzing and investigate how different parts of an HTTP request can be modified and analyzed.

HTTP requests contain several components that influence how a server processes a request:

- HTTP headers.
- Cookies.
- Request bodies.
- JSON data.
- HTTP methods.
- Authentication information.

FFUF allows you to place the `FUZZ` keyword or custom keywords in these request components and replace them with values from wordlists.

By completing this section, you will understand how to construct more flexible fuzzing requests and interpret the responses they generate.

---

## Learning Objectives

After completing this section, you should be able to:

- Understand HTTP request structure.
- Fuzz HTTP headers.
- Investigate cookie values.
- Fuzz POST request bodies.
- Modify JSON request structures.
- Investigate HTTP method behavior.
- Construct authentication-related requests.
- Use custom FFUF keywords.
- Establish response baselines.
- Analyze status codes, response sizes, and headers.
- Identify false positives.
- Verify observations manually with curl.
- Save and document fuzzing results.

---

## Labs

| Lab | Title | Main Focus |
|---|---|---|
| 12 | [Header Fuzzing](12_Header_Fuzzing.md) | HTTP request header manipulation |
| 13 | [Cookie Fuzzing](13_Cookie_Fuzzing.md) | Cookie values and session-related requests |
| 14 | [POST Body Fuzzing](14_POST_Body_Fuzzing.md) | Form-based POST request bodies |
| 15 | [JSON Request Fuzzing](15_JSON_Request_Fuzzing.md) | JSON keys, values, and data types |
| 16 | [HTTP Method Fuzzing](16_HTTP_Method_Fuzzing.md) | HTTP method behavior |
| 17 | [Authentication Fuzzing](17_Authentication_Fuzzing.md) | Authentication-related request structures |

---

## Learning Path

Follow the labs in order.

### Stage 1 — Request Headers and Cookies

**Lab 12 — Header Fuzzing**

Learn how to modify HTTP request headers with FFUF.

Topics:

- HTTP request headers.
- User-Agent fuzzing.
- Accept header fuzzing.
- Custom headers.
- X-Forwarded-For.
- Multiple custom keywords.
- Header response analysis.

**Lab 13 — Cookie Fuzzing**

Explore how cookies are transmitted through HTTP requests.

Topics:

- Cookie and Set-Cookie headers.
- Cookie names and values.
- Session-related request behavior.
- Cookie fuzzing with FFUF.
- Response comparison.
- Manual verification.

### Stage 2 — Request Body Fuzzing

**Lab 14 — POST Body Fuzzing**

Learn how to modify POST request bodies.

Topics:

- POST request structure.
- Form URL encoding.
- Content-Type headers.
- Parameter value fuzzing.
- Parameter name fuzzing.
- Custom keywords.
- Response analysis.

**Lab 15 — JSON Request Fuzzing**

Explore JSON-based HTTP requests.

Topics:

- JSON request structures.
- JSON keys and values.
- String, number, boolean, and null values.
- JSON request body fuzzing.
- Multiple custom keywords.
- Response analysis.

### Stage 3 — HTTP Methods and Authentication

**Lab 16 — HTTP Method Fuzzing**

Investigate how endpoints respond to different HTTP methods.

Topics:

- GET, HEAD, POST, PUT, PATCH, DELETE, OPTIONS, and TRACE.
- Safe and idempotent methods.
- HTTP 405 responses.
- Allow response header.
- Method-specific behavior.
- Manual verification.

**Lab 17 — Authentication Fuzzing**

Explore authentication-related HTTP request structures.

Topics:

- Authentication and authorization.
- Username and password parameters.
- Synthetic credential values.
- Bearer authentication headers.
- Session cookies.
- Authentication response analysis.
- Preflight and postflight concepts.
- Rate limiting and responsible testing.

---

## Lab Environment

All practical exercises in this section use the local training environment.

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| Verification | curl |
| Results directory | `results/` |
| Wordlist directory | `wordlists/` |

### Known Local Endpoints

| Endpoint | Description |
|---|---|
| `/` | Main application |
| `/login` | Login-related route |
| `/admin` | Administration-related route |
| `/dashboard` | Dashboard-related route |
| `/api/status` | API status endpoint |
| `/api/users` | User-related API endpoint |
| `/api/products` | Product-related API endpoint |
| `/search` | Search route |
| `/api/search` | API search route |

The server has predefined routes and limited request-processing behavior.

Not every feature demonstrated in this section is fully implemented by the local application.

Some exercises demonstrate request construction and response comparison rather than complete application functionality.

---

## Workspace Structure

The following workspace contains the files used throughout the academy.

```text
ffuf-lab/
├── server/
│   └── server.py
├── wordlists/
│   ├── directories.txt
│   ├── files.txt
│   ├── parameters.txt
│   ├── api-endpoints.txt
│   ├── output-lab.txt
│   ├── query-values.txt
│   ├── page-values.txt
│   ├── categories.txt
│   ├── auth-usernames.txt
│   ├── auth-passwords.txt
│   ├── auth-parameter-names.txt
│   ├── auth-password-parameters.txt
│   └── http-methods.txt
├── results/
└── README.md
```

Additional wordlists introduced in individual labs should be created when required.

---

## Essential FFUF Commands

### Header Fuzzing

```bash
ffuf \
  -w wordlists/output-lab.txt:VALUE \
  -u http://127.0.0.1:8000/ \
  -H "User-Agent: VALUE" \
  -mc all
```

### Cookie Fuzzing

```bash
ffuf \
  -w wordlists/output-lab.txt:COOKIE \
  -u http://127.0.0.1:8000/ \
  -H "Cookie: session=COOKIE" \
  -mc all
```

### POST Body Fuzzing

```bash
ffuf \
  -w wordlists/output-lab.txt:VALUE \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=VALUE&password=training-password" \
  -mc all
```

### JSON Request Fuzzing

```bash
ffuf \
  -w wordlists/output-lab.txt:VALUE \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"VALUE"}' \
  -mc all
```

### HTTP Method Fuzzing

```bash
ffuf \
  -w wordlists/http-methods.txt:METHOD \
  -u http://127.0.0.1:8000/api/status \
  -X METHOD \
  -mc all
```

### Authentication Request Fuzzing

```bash
ffuf \
  -w wordlists/auth-usernames.txt:USERNAME \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=USERNAME&password=training-password" \
  -mc all
```

These commands demonstrate request construction. Their results depend on the actual behavior of the local training server.

---

## Core Concepts

### 1. Custom Keywords

FFUF supports custom keywords that can be used in different request components.

Example:

```bash
-w wordlist.txt:USERNAME
```

The keyword can then be placed in a request:

```bash
-d "username=USERNAME"
```

This allows more flexible request construction than using only the default `FUZZ` keyword.

### 2. HTTP Headers

Headers provide additional information about a request.

Examples:

- User-Agent
- Accept
- Host
- Cookie
- Authorization
- Content-Type
- X-Forwarded-For

### 3. Cookies

Cookies allow applications to maintain information across HTTP requests.

Session cookies are commonly used to maintain authenticated state.

### 4. Request Bodies

POST requests commonly carry data in their request bodies.

Common formats include:

- `application/x-www-form-urlencoded`
- `application/json`
- `multipart/form-data`

### 5. HTTP Methods

HTTP methods describe the intended operation for a request.

Different methods may produce different responses depending on the endpoint and application implementation.

### 6. Authentication

Authentication verifies identity, while authorization determines which actions an identity can perform.

Authentication-related requests may contain credentials, tokens, or session information.

---

## Response Analysis

Do not rely on HTTP status codes alone.

During this section, pay attention to:

| Metric | Purpose |
|---|---|
| Status Code | Indicates the HTTP response status. |
| Response Size | Helps identify response differences. |
| Word Count | Helps compare response content. |
| Line Count | Helps identify structural differences. |
| Location | Identifies redirect destinations. |
| Set-Cookie | Indicates whether the server issued cookies. |
| Allow | Indicates methods advertised for a resource. |
| Response Body | Provides application-level information. |

### Important Response Codes

| Status | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 301 | Moved Permanently |
| 302 | Found |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 501 | Not Implemented |

Always consider the request context and response headers when interpreting results.

---

## Baseline and Verification Workflow

Use a consistent process for each lab.

1. Identify the endpoint and request component.
2. Send a normal request.
3. Record the baseline response.
4. Prepare a small, relevant wordlist.
5. Place the `FUZZ` or custom keyword in the intended request component.
6. Run FFUF.
7. Compare response characteristics.
8. Investigate interesting results.
9. Verify observations manually with curl.
10. Save and document the results.

### Example Baseline Request

```bash
curl -i http://127.0.0.1:8000/api/status
```

### Example Manual Verification

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"training"}' \
  http://127.0.0.1:8000/api/search
```

---

## Environment Limitations

The local training server is designed for introductory and controlled FFUF exercises.

It does not implement every behavior expected from a production web application.

Important limitations include:

- No comprehensive cookie or session validation.
- No complete authentication system.
- No comprehensive authorization model.
- No general-purpose JSON request-body processing.
- No comprehensive POST parameter validation.
- No meaningful Host-header-based virtual-host routing.
- No full REST API implementation.
- Predefined routes rather than unrestricted resource creation.
- Limited application-level behavior for different HTTP methods.

Consequently:

- A `200 OK` response does not prove that an operation succeeded.
- A response difference does not automatically prove a vulnerability.
- A cookie being accepted by the server does not prove that it represents a valid session.
- A token appearing in a request does not prove that authentication was performed.
- A method returning a response does not prove that the endpoint supports its intended operation.

Use these labs to understand FFUF and HTTP request analysis.

---

## Responsible Testing

Request fuzzing can generate repeated requests and may affect application availability.

Follow these rules:

- Test only authorized systems.
- Prefer local or dedicated training environments.
- Use small and relevant wordlists.
- Avoid uncontrolled request rates.
- Respect application rate limits.
- Do not use real credentials or stolen tokens.
- Avoid destructive HTTP methods against real resources.
- Do not expose session identifiers or API keys.
- Verify observations before reporting findings.

Authentication-related exercises must use synthetic training values.

---

## Section Completion Checklist

- [ ] Completed Lab 12 — Header Fuzzing.
- [ ] Completed Lab 13 — Cookie Fuzzing.
- [ ] Completed Lab 14 — POST Body Fuzzing.
- [ ] Completed Lab 15 — JSON Request Fuzzing.
- [ ] Completed Lab 16 — HTTP Method Fuzzing.
- [ ] Completed Lab 17 — Authentication Fuzzing.
- [ ] Understand custom FFUF keywords.
- [ ] Understand HTTP request components.
- [ ] Can fuzz headers and cookies.
- [ ] Can fuzz POST and JSON request bodies.
- [ ] Can investigate HTTP methods.
- [ ] Understand authentication-related request structures.
- [ ] Can establish a response baseline.
- [ ] Can interpret response differences.
- [ ] Can verify results with curl.
- [ ] Can save and document JSON results.
- [ ] Understand the limitations of the local training server.
- [ ] Follow responsible testing practices.

---

## Knowledge Review

Before moving to the next section, make sure you can answer these questions:

1. Where can FFUF place its `FUZZ` keyword?
2. What is the purpose of a custom keyword?
3. What is the difference between a request header and a request body?
4. What is the difference between Cookie and Set-Cookie?
5. What is the difference between form URL encoding and JSON?
6. Why can HTTP methods produce different responses?
7. What does the Allow response header indicate?
8. What is the difference between authentication and authorization?
9. Why is a baseline important?
10. Why should FFUF findings be verified manually?

---

## Next Section — Part 04: Advanced Fuzzing

After completing Request Fuzzing, continue with:

**Part 04 — Advanced Fuzzing**

In the next section, you will explore more advanced FFUF features and learn how to combine multiple input sources.

Topics include:

- Multiple wordlist fuzzing.
- Clusterbomb operations.
- Pitchfork operations.
- Sniper operations.
- Advanced matching and filtering.
- Autocalibration.
- Recursive fuzzing.
- Encoding and payload transformation.
- Custom input sources.
- Raw HTTP request fuzzing.

The next lab is:

**Lab 18 — Multiple Wordlist Fuzzing**

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Part 03 — Request Fuzzing<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>