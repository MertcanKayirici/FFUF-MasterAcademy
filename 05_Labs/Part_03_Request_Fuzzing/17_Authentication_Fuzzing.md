# Lab 17 — Authentication Fuzzing

## 1. Lab Overview

In this lab, you will learn how to investigate authentication-related HTTP requests using FFUF.

Authentication is the process of verifying the identity of a user or client.

Web applications commonly implement authentication through:

- Username and password forms.
- Login API endpoints.
- Session cookies.
- Bearer tokens.
- API keys.
- HTTP Basic Authentication.
- Multi-factor authentication.

Authentication endpoints are important components of web applications because they control access to protected resources.

FFUF can help investigate authentication request structures, parameter behavior, response differences, and authentication-related input handling.

Example login request:

```http
POST /login HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/x-www-form-urlencoded

username=test&password=test123
```

In this lab, you will use synthetic training values and a local environment.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand common web authentication mechanisms.
- Identify login request parameters.
- Inspect authentication-related HTTP requests.
- Fuzz username and password fields using synthetic values.
- Use FFUF with POST requests.
- Investigate authentication response differences.
- Understand session cookies and authentication tokens.
- Use HTTP headers in authentication requests.
- Understand FFUF preflight and postflight concepts.
- Establish authentication response baselines.
- Recognize misleading authentication responses.
- Save and document authentication fuzzing results.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Login endpoint | `/login` |
| Tool | FFUF |
| HTTP Method | POST |
| Main options | `-X`, `-d`, `-H` |
| Target type | Local training application |

**Authorization requirement:** Only test systems you own or have explicit permission to assess. Do not use leaked credentials, real account passwords, stolen session cookies, or unauthorized credential lists. This lab uses synthetic values and does not require credential brute forcing.

---

## 2. Understanding Authentication

Authentication verifies who is making a request.

It is different from authorization.

| Concept | Meaning | Example |
|---|---|---|
| Authentication | Verifies identity. | Logging in with a username and password. |
| Authorization | Determines permitted actions. | Accessing an administrator-only resource. |
| Session Management | Maintains authenticated state across requests. | Using a session cookie. |

### Common Authentication Mechanisms

#### 2.1 Username and Password

A user submits credentials to an authentication endpoint.

```http
POST /login HTTP/1.1
Content-Type: application/x-www-form-urlencoded

username=test&password=test123
```

#### 2.2 Session-Based Authentication

After successful authentication, an application may issue a session cookie.

Example:

```http
Set-Cookie: session=lab-session-001; HttpOnly; Secure; SameSite=Lax
```

The client sends the cookie in subsequent requests:

```http
Cookie: session=lab-session-001
```

#### 2.3 Token-Based Authentication

Some APIs use bearer tokens.

Example:

```http
Authorization: Bearer example-training-token
```

The token is included in requests to protected endpoints.

#### 2.4 HTTP Basic Authentication

Basic Authentication sends a Base64-encoded username and password in the Authorization header.

Example:

```http
Authorization: Basic dGVzdDp0ZXN0MTIz
```

Base64 is encoding, not encryption. Basic Authentication should be protected by HTTPS.

---

## 3. Understanding Authentication Requests

Before fuzzing an authentication endpoint, understand its request structure.

Example form request:

```http
POST /login HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/x-www-form-urlencoded

username=admin&password=example123
```

The request contains:

| Component | Value |
|---|---|
| Method | POST |
| Endpoint | `/login` |
| Content-Type | `application/x-www-form-urlencoded` |
| Username parameter | `username` |
| Password parameter | `password` |

An application may use different parameter names.

For example:

```text
user
username
email
login
account
```

And:

```text
pass
password
passwd
secret
```

The parameter names must be identified from the application's actual request structure.

Do not assume that every login endpoint uses `username` and `password`.

---

## 4. Preparing the Environment

Start the local training server.

Navigate to:

```bash
cd ffuf-lab/server
```

Start the server.

**Linux:**

```bash
python3 server.py
```

**Windows:**

```powershell
python server.py
```

Open another terminal and verify connectivity:

```bash
curl -i http://127.0.0.1:8000/
```

Return to the workspace:

```bash
cd ffuf-lab
```

Check that the login endpoint is reachable:

```bash
curl -i http://127.0.0.1:8000/login
```

The response may vary depending on the server implementation.

### Important Local Environment Limitation

The training server has a predefined `/login` route, but it does not implement a complete authentication system.

It does not provide comprehensive:

- Credential validation.
- Password verification.
- Session creation.
- Session expiration.
- Role-based authorization.
- Authentication token issuance.

Therefore, this lab focuses on request construction, response inspection, and authentication testing methodology.

Do not interpret a successful HTTP response as proof that authentication succeeded.

---

## 5. Establishing an Authentication Baseline

Before fuzzing, send a controlled request using synthetic credentials.

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=training-user&password=training-password" \
  http://127.0.0.1:8000/login
```

Record the response.

| Metric | Observation |
|---|---|
| HTTP Status | Actual value |
| Response Size | Actual value |
| Response Body | Actual content |
| Redirect | Actual behavior |
| Set-Cookie | Present or absent |
| Authentication Result | Not assumed |

### Why Is a Baseline Important?

Authentication endpoints may return different responses depending on:

- Request method.
- Content-Type.
- Parameter names.
- Missing parameters.
- Invalid input.
- Authentication state.
- Session state.

A baseline helps identify changes during later tests.

### Test a Request with Missing Parameters

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "" \
  http://127.0.0.1:8000/login
```

Compare the response with the previous request.

Record any differences.

---

## 6. Understanding Authentication Parameter Fuzzing

Authentication parameter fuzzing investigates how an endpoint responds to different parameter names or values.

There are two important approaches:

1. Parameter name fuzzing.
2. Parameter value fuzzing.

These techniques are different.

### Parameter Name Fuzzing

This investigates which parameter names an endpoint recognizes.

Example:

```text
username=training-user
password=training-password
```

Possible alternative parameter names include:

```text
user
login
email
account
```

### Parameter Value Fuzzing

This keeps the parameter names fixed and changes their values.

Example:

```text
username=admin
password=training-password
```

Then:

```text
username=guest
password=training-password
```

For this academy, use only synthetic values. Do not attempt to discover real users or passwords.

---

## 7. Creating Authentication Wordlists

Create a username wordlist:

```text
wordlists/auth-usernames.txt
```

Example contents:

```text
training-user
test-user
demo-user
guest-user
```

Create a password wordlist:

```text
wordlists/auth-passwords.txt
```

Example contents:

```text
training-password
demo-password
example-password
invalid-password
```

These are synthetic training values.

Do not populate these files with leaked credentials, real user passwords, or credentials obtained from unauthorized sources.

---

## 8. Fuzzing a Username Parameter

Use a custom keyword for the username value.

```bash
ffuf \
  -w wordlists/auth-usernames.txt:USERNAME \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=USERNAME&password=training-password" \
  -mc all
```

### Command Breakdown

| Option | Description |
|---|---|
| `-w` | Specifies the wordlist. |
| `:USERNAME` | Defines a custom keyword. |
| `-u` | Defines the login endpoint. |
| `-X POST` | Uses the POST method. |
| `-H` | Defines the Content-Type header. |
| `-d` | Defines the request body. |
| `-mc all` | Matches all HTTP status codes. |

FFUF replaces `USERNAME` with each entry.

Example request:

```text
username=training-user&password=training-password
```

Another request:

```text
username=demo-user&password=training-password
```

### What Should You Observe?

- HTTP status codes.
- Response sizes.
- Response body differences.
- Redirect behavior.
- Response headers.

A different response does not prove that a username exists.

---

## 9. Fuzzing a Password Parameter with Synthetic Values

For this exercise, use a dedicated synthetic training account identifier and a small set of non-real test values.

```bash
ffuf \
  -w wordlists/auth-passwords.txt:PASSWORD \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=training-user&password=PASSWORD" \
  -mc all
```

### Understanding the Request

The username remains constant:

```text
username=training-user
```

Only the password value changes:

```text
password=training-password
```

```text
password=demo-password
```

```text
password=example-password
```

### Important Security Considerations

This exercise demonstrates how FFUF constructs requests. It is not an instruction to brute-force accounts.

For real security assessments:

- Obtain explicit authorization.
- Agree on test accounts.
- Use a limited test dataset.
- Respect rate limits.
- Avoid triggering account lockouts.
- Never use real user credentials without explicit authorization.

---

## 10. Fuzzing Authentication Parameter Names

Parameter name discovery can help investigate an undocumented login request format.

Create:

```text
wordlists/auth-parameter-names.txt
```

Example contents:

```text
username
user
email
login
account
```

Use a custom keyword:

```bash
ffuf \
  -w wordlists/auth-parameter-names.txt:PARAM \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "PARAM=training-user&password=training-password" \
  -mc all
```

This changes the first parameter name while keeping the password parameter constant.

### Investigating Password Parameter Names

A separate test can investigate the second parameter name.

Create:

```text
wordlists/auth-password-parameters.txt
```

Example contents:

```text
password
pass
passwd
secret
```

Run:

```bash
ffuf \
  -w wordlists/auth-password-parameters.txt:PASS_PARAM \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=training-user&PASS_PARAM=training-password" \
  -mc all
```

### Important Limitation

The local training server does not implement comprehensive parameter validation or real credential verification.

These exercises demonstrate how to construct and compare requests. They do not establish that any parameter name is accepted by a real authentication system.

---

## 11. Authentication Headers

Authentication information is not always submitted through a form.

Some applications use HTTP headers.

### Bearer Token

Example:

```http
Authorization: Bearer example-training-token
```

A request can be constructed with FFUF:

```bash
ffuf \
  -w wordlists/output-lab.txt:TOKEN \
  -u http://127.0.0.1:8000/api/status \
  -H "Authorization: Bearer TOKEN" \
  -mc all
```

This demonstrates header insertion using synthetic values.

It does not validate real bearer tokens.

### Custom Authentication Header

Some applications use custom headers.

Example:

```http
X-API-Key: example-training-key
```

FFUF example:

```bash
ffuf \
  -w wordlists/output-lab.txt:APIKEY \
  -u http://127.0.0.1:8000/api/status \
  -H "X-API-Key: APIKEY" \
  -mc all
```

### Important Considerations

- Do not use real API keys.
- Do not test tokens belonging to other users.
- Do not assume a response difference confirms authentication.
- Verify the actual endpoint behavior and authorization requirements.

---

## 12. Session Cookies and Authentication State

Session-based authentication commonly uses cookies.

Example response:

```http
HTTP/1.1 200 OK
Set-Cookie: session=lab-session-001; HttpOnly; Secure; SameSite=Lax
```

The browser may send the cookie on subsequent requests:

```http
Cookie: session=lab-session-001
```

### Important Cookie Attributes

| Attribute | Purpose |
|---|---|
| Secure | Restricts cookie transmission to secure connections. |
| HttpOnly | Prevents JavaScript access through common browser cookie APIs. |
| SameSite | Controls cross-site cookie sending behavior. |
| Path | Restricts the request paths where the cookie is sent. |
| Domain | Controls the cookie's domain scope. |
| Max-Age | Specifies the cookie lifetime in seconds. |
| Expires | Specifies an expiration date. |

### Session Handling

A real authentication workflow may look like this:

1. Client sends login credentials.
2. Server validates credentials.
3. Server creates a session.
4. Server returns a session cookie.
5. Client stores the cookie.
6. Client sends the cookie on subsequent requests.
7. Server validates the session.

### Security Reminder

Session identifiers are sensitive authentication material.

Do not expose real session cookies in logs, screenshots, reports, or shared wordlists.

The local training server does not implement a complete session system. This section explains the concepts rather than claiming that the local endpoint issues valid sessions.

---

## 13. Understanding FFUF Preflight and Postflight

Some authentication workflows require multiple requests.

For example:

1. Request a login page.
2. Retrieve a CSRF token.
3. Submit credentials with the token.
4. Receive a session cookie.

FFUF provides preflight and postflight configuration capabilities for workflows that need preparation or cleanup around fuzzing requests.

### Preflight

A preflight request can prepare the environment before fuzzing.

Potential uses include:

- Retrieving a CSRF token.
- Establishing a required session.
- Preparing a test resource.
- Retrieving dynamic request data.

### Postflight

A postflight request can perform cleanup or follow-up actions after a fuzzing workflow.

Potential uses include:

- Cleaning up temporary test data.
- Ending a controlled test session.
- Performing authorized cleanup tasks.

### Important Considerations

- Preflight and postflight are advanced features.
- Their exact configuration depends on the FFUF version.
- A dynamic token may need to be extracted and reused.
- Do not assume a token remains valid indefinitely.
- Never automate destructive cleanup without verifying its scope.

Consult the official FFUF documentation before implementing a preflight or postflight workflow.

---

## 14. Response Matching and Filtering

Authentication endpoints may produce many similar responses.

FFUF provides matchers and filters to help analyze them.

### Match All Status Codes

```bash
ffuf \
  -w wordlists/auth-usernames.txt:USERNAME \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=USERNAME&password=training-password" \
  -mc all
```

### Match Selected Status Codes

```bash
ffuf \
  -w wordlists/auth-usernames.txt:USERNAME \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=USERNAME&password=training-password" \
  -mc 200,302,400,401,403,500
```

### Filter a Known Response Size

Suppose the baseline response size is 1200 bytes.

```bash
ffuf \
  -w wordlists/auth-usernames.txt:USERNAME \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=USERNAME&password=training-password" \
  -mc all \
  -fs 1200
```

The response size is illustrative. Measure the actual baseline first.

### Important Considerations

Authentication responses can be intentionally similar.

For example, an application may return the same message for:

- Unknown username.
- Incorrect password.
- Invalid credentials.

This can help reduce account enumeration risks.

A different response may also be caused by:

- Redirect behavior.
- Input validation.
- Rate limiting.
- CSRF validation.
- Session state.
- Application errors.

Do not treat response differences as proof of valid credentials.

---

## 15. Manual Verification with curl

Suppose FFUF reports a response difference for a synthetic username.

Repeat the request manually:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=training-user&password=training-password" \
  http://127.0.0.1:8000/login
```

Compare it with the baseline:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=invalid-test-user&password=invalid-test-password" \
  http://127.0.0.1:8000/login
```

### Verification Checklist

1. Is the response difference reproducible?
2. Is the same endpoint being tested?
3. Is the Content-Type correct?
4. Are the submitted parameters correct?
5. Does the response include a Set-Cookie header?
6. Does the application issue a session?
7. Does the session grant access to a protected resource?
8. Could the difference be caused by validation or rate limiting?

A successful HTTP response alone does not prove successful authentication.

---

## 16. Saving Authentication Fuzzing Results

Save the results in JSON format:

```bash
ffuf \
  -w wordlists/auth-usernames.txt:USERNAME \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=USERNAME&password=training-password" \
  -mc all \
  -o results/authentication-fuzzing.json \
  -of json
```

Inspect the output.

**Linux:**

```bash
cat results/authentication-fuzzing.json
```

**Windows PowerShell:**

```powershell
Get-Content results/authentication-fuzzing.json
```

### Documenting Findings

| Test | Input | Status | Response Size | Observation |
|---|---|---|---|---|
| Username test | `training-user` | Actual value | Actual value | Record behavior |
| Username test | `demo-user` | Actual value | Actual value | Record behavior |
| Parameter test | `username` | Actual value | Actual value | Record behavior |
| Header test | Synthetic token | Actual value | Actual value | Record behavior |

Never store real credentials, session identifiers, or API secrets in public result files.

---

## 17. Authentication Security Considerations

Authentication fuzzing can reveal weaknesses in how an application handles identity and access.

Important areas to understand include:

### Account Enumeration

An application may reveal whether a username exists through different error messages or response characteristics.

### Brute-Force Protection

Applications should implement appropriate controls against repeated authentication attempts.

Examples include:

- Rate limiting.
- Progressive delays.
- Monitoring.
- Risk-based challenges.
- Appropriate account protection mechanisms.

### Session Security

Session identifiers should be protected against unauthorized access and misuse.

### Token Security

Tokens should be protected, scoped appropriately, and validated by the server.

### Authentication vs Authorization

A valid identity does not automatically grant access to every resource.

Authentication and authorization must be assessed separately.

---

## 18. Common Mistakes

| Mistake | Why It Is a Problem | Recommended Action |
|---|---|---|
| Confusing authentication with authorization | They answer different security questions. | Evaluate them separately. |
| Using the wrong Content-Type | The server may parse the request incorrectly. | Inspect the actual login request. |
| Guessing parameter names without a baseline | Results may be difficult to interpret. | Establish a known request first. |
| Treating HTTP 200 as successful login | The endpoint may return a generic page. | Verify authenticated state. |
| Treating HTTP 302 as proof of authentication | Redirects can have multiple causes. | Inspect cookies and follow-up behavior. |
| Ignoring Set-Cookie | Session creation may be relevant. | Inspect response headers. |
| Exposing real tokens | Tokens can grant access to accounts or services. | Use synthetic values and redact secrets. |
| Using large credential lists | This can cause account lockouts and service disruption. | Use small authorized test datasets. |
| Ignoring rate limits | Repeated requests can affect availability. | Follow agreed testing limits. |
| Skipping manual verification | False positives may be reported as findings. | Reproduce observations with curl. |

---

## 19. Practical Exercises

Complete these exercises using the local training environment.

### Exercise 1 — Inspect the Login Endpoint

Run:

```bash
curl -i http://127.0.0.1:8000/login
```

Tasks:

- Record the HTTP status.
- Inspect the response headers.
- Inspect the response body.
- Determine whether the endpoint provides a login form or another response.

### Exercise 2 — Send a Synthetic Login Request

Run:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=training-user&password=training-password" \
  http://127.0.0.1:8000/login
```

Tasks:

- Identify the HTTP method.
- Identify the Content-Type.
- Identify the submitted parameters.
- Record the response.
- Explain why the response does not prove authentication success.

### Exercise 3 — Establish a Baseline

Run:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "" \
  http://127.0.0.1:8000/login
```

Tasks:

- Record the response status.
- Record the response size.
- Compare the result with Exercise 2.
- Explain why a baseline is necessary.

### Exercise 4 — Create Synthetic Wordlists

Create:

```text
wordlists/auth-usernames.txt
```

Example contents:

```text
training-user
test-user
demo-user
guest-user
```

Create:

```text
wordlists/auth-passwords.txt
```

Example contents:

```text
training-password
demo-password
example-password
invalid-password
```

Tasks:

- Explain why separate wordlists are useful.
- Identify which file contains username values.
- Identify which file contains password values.
- Explain why the values should remain synthetic.

### Exercise 5 — Perform Username Value Fuzzing

Run:

```bash
ffuf \
  -w wordlists/auth-usernames.txt:USERNAME \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=USERNAME&password=training-password" \
  -mc all
```

Tasks:

- Identify the custom keyword.
- Explain which field changes.
- Record response characteristics.
- Compare them with the baseline.

### Exercise 6 — Perform Authentication Parameter Name Fuzzing

Create:

```text
wordlists/auth-parameter-names.txt
```

Example contents:

```text
username
user
email
login
account
```

Run:

```bash
ffuf \
  -w wordlists/auth-parameter-names.txt:PARAM \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "PARAM=training-user&password=training-password" \
  -mc all
```

Tasks:

- Explain what changes in each request.
- Record response differences.
- Explain why a response difference does not prove parameter support.

### Exercise 7 — Inspect Authentication Headers

Run:

```bash
curl -i \
  -H "Authorization: Bearer example-training-token" \
  http://127.0.0.1:8000/api/status
```

Tasks:

- Identify the Authorization header.
- Explain the Bearer authentication scheme.
- Explain why the synthetic token should not be treated as valid.

### Exercise 8 — Save Results

Run:

```bash
ffuf \
  -w wordlists/auth-usernames.txt:USERNAME \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=USERNAME&password=training-password" \
  -mc all \
  -o results/authentication-fuzzing.json \
  -of json
```

Tasks:

- Verify that the output file was created.
- Inspect the JSON results.
- Document response differences.
- Identify which observations require additional verification.

---

## 20. Knowledge Check

Answer these questions before continuing.

**Q1.** What is authentication?

**Q2.** What is the difference between authentication and authorization?

**Q3.** What is session-based authentication?

**Q4.** What is a bearer token?

**Q5.** What is the purpose of the Authorization header?

**Q6.** What is the difference between parameter name fuzzing and parameter value fuzzing?

**Q7.** Why should authentication tests use synthetic credentials?

**Q8.** Why is HTTP 200 insufficient to confirm successful authentication?

**Q9.** What is the purpose of a session cookie?

**Q10.** What does the HttpOnly cookie attribute do?

**Q11.** What is the purpose of FFUF preflight functionality?

**Q12.** Why should authentication response differences be manually verified?

**Q13.** What is account enumeration?

**Q14.** Why should rate limiting be considered during authentication testing?

---

## 21. Completion Checklist

- [ ] Started the local training server.
- [ ] Verified the login endpoint.
- [ ] Reviewed authentication concepts.
- [ ] Distinguished authentication from authorization.
- [ ] Reviewed common authentication mechanisms.
- [ ] Established a baseline.
- [ ] Created synthetic username values.
- [ ] Created synthetic password values.
- [ ] Performed username parameter value fuzzing.
- [ ] Reviewed parameter name fuzzing.
- [ ] Inspected authentication headers.
- [ ] Reviewed session cookies.
- [ ] Reviewed bearer tokens.
- [ ] Studied preflight and postflight concepts.
- [ ] Applied response matching and filtering.
- [ ] Verified observations with curl.
- [ ] Saved JSON output.
- [ ] Documented findings.
- [ ] Completed practical exercises.
- [ ] Completed the knowledge check.

---

## 22. Part 03 Completion

You have completed Part 03 — Request Fuzzing.

In this section, you explored how FFUF can test different parts of an HTTP request.

| Lab | Topic | Main Concept |
|---|---|---|
| Lab 12 | Header Fuzzing | HTTP request headers |
| Lab 13 | Cookie Fuzzing | Cookie values and session concepts |
| Lab 14 | POST Body Fuzzing | Form-based request bodies |
| Lab 15 | JSON Request Fuzzing | JSON keys and values |
| Lab 16 | HTTP Method Fuzzing | HTTP method behavior |
| Lab 17 | Authentication Fuzzing | Authentication request structures |

### Skills Acquired

You should now understand how to:

- Modify HTTP request headers.
- Test cookie-related request behavior.
- Fuzz POST request bodies.
- Modify JSON request structures.
- Investigate HTTP method behavior.
- Analyze authentication-related requests.
- Compare responses against a baseline.
- Verify observations manually.
- Save results for further analysis.

### Important Reminder

The local training server does not implement complete authentication, session management, or general-purpose request validation.

The labs demonstrate FFUF request construction and analysis techniques. They do not claim that every tested feature is fully implemented by the training application.

---

## 23. Next Section — Part 04: Advanced Fuzzing

The next section introduces advanced FFUF capabilities.

You will explore:

- Multiple wordlist operations.
- Clusterbomb mode.
- Pitchfork mode.
- Sniper mode.
- Advanced matchers and filters.
- Autocalibration.
- Recursive fuzzing.
- Encoding and payload transformation.
- Custom input sources.
- Raw HTTP request fuzzing.

The next lab is:

**Lab 18 — Multiple Wordlist Fuzzing**

---

## 24. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Preflight and Postflight Documentation](https://github.com/ffuf/ffuf/wiki)
- [MDN — HTTP Authentication](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Authentication)
- [MDN — Authorization Header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Authorization)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 17 — Authentication Fuzzing<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>