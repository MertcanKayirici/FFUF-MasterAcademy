# Lab 30 — Authentication and Session Assessment

## 1. Lab Overview

Authentication and session management are essential components of modern web applications.

Authentication determines whether a user can prove their identity. Session management maintains the authenticated state across multiple HTTP requests.

During a web application assessment, these mechanisms introduce several areas worth examining:

- Login endpoints.
- Username and password parameters.
- Authentication-related headers.
- Session cookies.
- Token-based authentication.
- Password reset interfaces.
- Session-related API routes.
- Authentication error responses.
- Differences between authenticated and unauthenticated requests.

In this lab, you will use FFUF to examine authentication-related request structures and discover potentially relevant authentication endpoints.

The exercises focus on controlled request construction, endpoint discovery, and response analysis.

### Learning Objectives

By completing this lab, you will learn how to:

- Identify common authentication endpoints.
- Understand authentication and authorization differences.
- Discover login-related API routes.
- Identify authentication parameter names.
- Examine login request structures.
- Understand session cookies.
- Examine Bearer token request headers.
- Compare authentication-related responses.
- Identify session-management endpoints.
- Analyze authentication error behavior.
- Preserve and document assessment results.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| Assessment type | Authentication and session assessment |
| Target application | Local training server |
| Output format | JSON |

**Authorization requirement:** Only assess authentication systems that you own or have explicit permission to test. Use synthetic credentials and test accounts.

---

## 2. Authentication vs. Authorization

Authentication and authorization are related but different concepts.

### Authentication

Authentication answers:

> Who are you?

Examples:

- Username and password.
- API key.
- Bearer token.
- Session cookie.
- Multi-factor authentication.

### Authorization

Authorization answers:

> What are you allowed to access?

Examples:

- User-level permissions.
- Administrator privileges.
- Resource ownership.
- Role-based access control.
- Restricted application functionality.

### Example

Consider an application with two users:

| User | Role |
|---|---|
| `demo_user` | Standard user |
| `demo_admin` | Administrator |

Both users may successfully authenticate, but their authorization privileges can differ.

Finding an authentication endpoint does not establish whether its authorization controls are secure.

This lab primarily focuses on discovering and examining authentication-related interfaces.

---

## 3. Common Authentication Endpoints

Authentication functionality is often exposed through predictable routes.

Examples include:

```text
/login
/logout
/register
/signin
/signup
/auth
/auth/login
/auth/logout
/auth/register
/api/auth
/api/auth/login
/api/auth/register
/api/token
/api/session
/api/sessions
/api/password/reset
/api/password/forgot
```

These are common naming patterns, not guaranteed application routes.

### Existing Local Endpoint

The local training application includes:

```text
/login
```

Inspect it:

```bash
curl -i http://127.0.0.1:8000/login
```

Record:

- HTTP status.
- Response headers.
- Content-Type.
- Response body.
- Redirect behavior.

The local server provides a limited login-related route, not a complete authentication system.

It does not implement a complete real-world authentication and session lifecycle.

---

## 4. Establish an Authentication Baseline

Before fuzzing authentication endpoints, establish how the application responds to known and unknown routes.

### Known Login Route

```bash
curl -i http://127.0.0.1:8000/login
```

### Unknown Authentication Route

```bash
curl -i http://127.0.0.1:8000/authentication-does-not-exist
```

### Unknown API Authentication Route

```bash
curl -i http://127.0.0.1:8000/api/authentication-does-not-exist
```

Record the results:

| Attribute | Login Route | Unknown Route |
|---|---|---|
| Status code | Record observation | Record observation |
| Response size | Record observation | Record observation |
| Content-Type | Record observation | Record observation |
| Response body | Record observation | Record observation |
| Redirect | Record observation | Record observation |

### Why Is This Important?

Authentication systems sometimes return similar responses for:

- Invalid usernames.
- Invalid passwords.
- Unknown routes.
- Missing credentials.
- Expired sessions.

Baseline comparison helps distinguish meaningful differences from generic application behavior.

---

## 5. Prepare an Authentication Wordlist

Authentication endpoint discovery benefits from targeted input lists.

Create:

```text
wordlists/auth-endpoints.txt
```

Add:

```text
login
logout
signin
signout
register
signup
auth
authentication
session
sessions
token
tokens
password
password-reset
password-reset-request
forgot-password
reset-password
verify
verification
refresh
refresh-token
```

This wordlist is intended for endpoint discovery.

### Existing Authentication Wordlists

Earlier labs introduced:

```text
wordlists/auth-usernames.txt
wordlists/auth-passwords.txt
wordlists/auth-parameter-names.txt
wordlists/auth-password-parameters.txt
```

Use synthetic values only.

Do not add real passwords, leaked credentials, or credentials belonging to other people.

---

## 6. Authentication Endpoint Discovery

Start by searching for authentication-related routes.

### Basic Authentication Discovery

```bash
ffuf \
  -w wordlists/auth-endpoints.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab30-auth-endpoints.json \
  -of json
```

### API Authentication Discovery

```bash
ffuf \
  -w wordlists/auth-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -mc all \
  -o results/lab30-api-auth-endpoints.json \
  -of json
```

### Analyze the Results

Look for:

- Different status codes.
- Redirects.
- Different response sizes.
- Authentication-related error messages.
- JSON responses.
- Different Content-Type values.

### Manual Verification

For example:

```bash
curl -i http://127.0.0.1:8000/login
```

Compare the response with the FFUF result.

### Important

The local application has a predefined set of routes.

It does not guarantee that the additional authentication candidates exist.

A response difference is an observation that requires verification, not proof of an authentication vulnerability.

---

## 7. Discover Authentication Parameter Names

Login forms and authentication APIs commonly accept parameters such as:

```text
username
user
email
password
pass
passwd
login
identifier
account
```

Different applications use different names.

### Inspect the Existing Parameter Wordlist

```text
wordlists/auth-parameter-names.txt
```

If it does not exist, create it with:

```text
username
user
email
identifier
login
account
```

Create a separate password parameter wordlist if needed:

```text
wordlists/auth-password-parameters.txt
```

Example contents:

```text
password
pass
passwd
secret
user_password
```

### Fuzz a Login Parameter Name

The following command demonstrates how to fuzz a parameter name in a POST request:

```bash
ffuf \
  -w wordlists/auth-parameter-names.txt \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "FUZZ=demo" \
  -mc all \
  -o results/lab30-auth-parameter-names.json \
  -of json
```

### What Happens?

FFUF substitutes `FUZZ` with each parameter name.

Example requests:

```text
username=demo
user=demo
email=demo
identifier=demo
login=demo
```

### Important

The local training server does not implement comprehensive POST parameter processing.

These requests demonstrate request construction and response comparison, not successful parameter discovery.

---

## 8. Authentication Value Fuzzing

Authentication forms may accept different values for usernames and passwords.

In a controlled assessment, synthetic values can help identify how the application responds to different inputs.

### Prepare Synthetic Username Values

Example:

```text
demo
test
guest
administrator
invalid-user
```

Save these values in:

```text
wordlists/auth-usernames.txt
```

### Prepare Synthetic Password Values

Example:

```text
DemoPassword123!
TestPassword123!
InvalidPassword123!
TrainingPassword123!
```

Save these values in:

```text
wordlists/auth-passwords.txt
```

These are artificial training values, not real credentials.

### Username Value Fuzzing

```bash
ffuf \
  -w wordlists/auth-usernames.txt \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=FUZZ&password=TrainingPassword123!" \
  -mc all \
  -o results/lab30-username-values.json \
  -of json
```

### Password Value Fuzzing

```bash
ffuf \
  -w wordlists/auth-passwords.txt \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=demo&password=FUZZ" \
  -mc all \
  -o results/lab30-password-values.json \
  -of json
```

### Response Analysis

Compare:

- HTTP status codes.
- Response sizes.
- Error messages.
- Redirect behavior.
- Response headers.
- Application-level error fields.

### Important

Do not interpret response differences as proof that a username or password is valid.

The local server does not provide a complete authentication implementation.

Do not use this exercise for credential stuffing, password spraying, or testing credentials against accounts you do not own.

---

## 9. Username and Password Combination Testing

Sometimes an assessment requires examining how an application processes multiple authentication inputs.

FFUF supports multiple wordlists and different fuzzing modes.

For controlled testing, use a very small synthetic dataset.

### Clusterbomb Example

```bash
ffuf \
  -w wordlists/auth-usernames.txt:USER \
  -w wordlists/auth-passwords.txt:PASS \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=USER&password=PASS" \
  -mode clusterbomb \
  -mc all \
  -o results/lab30-auth-clusterbomb.json \
  -of json
```

### Understanding Clusterbomb

Clusterbomb tests every combination of the supplied inputs.

If:

- Username list contains 5 entries.
- Password list contains 4 entries.

Then:

\[
5 \times 4 = 20
\]

requests are generated.

The actual request count depends on the wordlists.

### Pitchfork Comparison

Pitchfork pairs entries by their position in each wordlist.

```bash
ffuf \
  -w wordlists/auth-usernames.txt:USER \
  -w wordlists/auth-passwords.txt:PASS \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=USER&password=PASS" \
  -mode pitchfork \
  -mc all \
  -o results/lab30-auth-pitchfork.json \
  -of json
```

### Important

These examples demonstrate FFUF's request-generation modes.

They are not instructions to guess real credentials.

Use small, synthetic datasets in an isolated training environment.

---

## 10. Session Management Fundamentals

HTTP is stateless.

By default, each HTTP request is independent.

Applications often use session mechanisms to maintain user state across requests.

### Common Session Mechanisms

| Mechanism | Description |
|---|---|
| Session Cookie | Identifies an application session. |
| Bearer Token | Carries an authentication token. |
| API Key | Identifies or authorizes an API client. |
| JWT | A token format often used for claims and authentication workflows. |
| Server-side Session | Session state maintained by the application. |

### Example Cookie

```http
Cookie: session=EXAMPLE_SESSION_VALUE
```

### Example Authorization Header

```http
Authorization: Bearer EXAMPLE_TOKEN
```

These examples use placeholder values.

A cookie or token is not necessarily valid simply because the server accepts the HTTP request.

---

## 11. Cookie-Based Session Assessment

Applications may use cookies to maintain session state.

Common cookie names include:

```text
session
sessionid
PHPSESSID
JSESSIONID
auth
token
access_token
refresh_token
```

These names are examples only.

### Inspect Response Cookies

Use:

```bash
curl -i http://127.0.0.1:8000/login
```

Look for:

```http
Set-Cookie: session=...
```

The local training server may not issue a real authentication session cookie.

### Construct a Cookie Fuzzing Request

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/dashboard \
  -H "Cookie: session=FUZZ" \
  -mc all \
  -o results/lab30-session-cookie.json \
  -of json
```

### Analyze the Results

Compare:

- Status codes.
- Redirect behavior.
- Response sizes.
- Response body differences.
- Cookie-related response headers.

### Session Security Attributes

When a real application issues session cookies, examine relevant attributes.

| Attribute | Purpose |
|---|---|
| Secure | Restricts cookie transmission to secure connections. |
| HttpOnly | Prevents JavaScript access through `document.cookie`. |
| SameSite | Controls cross-site cookie sending behavior. |
| Path | Restricts the cookie's applicable URL path. |
| Domain | Defines the cookie's applicable domain. |
| Expires / Max-Age | Controls cookie lifetime. |

### Important

FFUF can fuzz cookie values, but it does not automatically establish whether a session is valid or whether a session-management implementation is secure.

The local server does not implement a complete session lifecycle.

---

## 12. Bearer Token Assessment

APIs commonly use Bearer tokens in the Authorization header.

Example:

```http
Authorization: Bearer TOKEN
```

### Construct a Synthetic Token Request

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/api/users \
  -H "Authorization: Bearer FUZZ" \
  -mc all \
  -o results/lab30-bearer-token.json \
  -of json
```

### Examine the Responses

Record:

- Status code.
- Response size.
- Authentication-related errors.
- Response headers.
- JSON error fields.

### Important

Use only artificial token values.

Do not place real production tokens in shared wordlists or repository files.

The local training application does not validate a complete Bearer token workflow.

---

## 13. Authentication Header Discovery

Authentication-related applications may use additional headers.

Examples:

```http
Authorization
X-API-Key
X-Auth-Token
X-Access-Token
```

### Create a Header Name Wordlist

Create:

```text
wordlists/auth-header-names.txt
```

Add:

```text
Authorization
X-API-Key
X-Auth-Token
X-Access-Token
```

### Construct a Header Fuzzing Request

```bash
ffuf \
  -w wordlists/auth-header-names.txt:HEADER \
  -u http://127.0.0.1:8000/api/users \
  -H "HEADER: training-value" \
  -mc all \
  -o results/lab30-auth-headers.json \
  -of json
```

### Analyze the Results

- Does the response change?
- Are any authentication errors returned?
- Is a different status code observed?
- Does the response include relevant headers?
- Is the behavior repeatable?

### Important

A response difference does not prove that a header is an accepted authentication mechanism.

The local server does not implement comprehensive authentication-header validation.

---

## 14. Authentication Error Analysis

Authentication systems can return different errors depending on the request.

Common examples include:

| Response | Possible Meaning |
|---|---|
| 400 | Malformed request. |
| 401 | Authentication required or unsuccessful. |
| 403 | Access denied. |
| 404 | Route or resource not found. |
| 405 | HTTP method not supported. |
| 429 | Rate limit reached. |
| 500 | Server-side failure. |

### What Should You Examine?

- Are error responses consistent?
- Do they expose internal implementation details?
- Are stack traces returned?
- Are filesystem paths disclosed?
- Do responses expose unnecessary account information?
- Are authentication failures handled consistently?

### Example

An application might return:

```json
{
  "error": "invalid_credentials"
}
```

Another application might return:

```json
{
  "error": "authentication_required"
}
```

These are illustrative examples.

### Important

Do not assume that every HTTP 401 response indicates an incorrect password.

It may simply mean that authentication is required.

---

## 15. Password Reset and Account Recovery Discovery

Account recovery functionality may be exposed through routes such as:

```text
/password/reset
/password/forgot
/forgot-password
/reset-password
/api/password/reset
/api/password/forgot
/api/auth/recover
```

### Create a Dedicated Wordlist

Create:

```text
wordlists/password-recovery-endpoints.txt
```

Add the candidate routes as individual endpoint names, or create a route-specific wordlist that matches the target prefix.

For example:

```text
password/reset
password/forgot
forgot-password
reset-password
auth/recover
```

### API Recovery Discovery

```bash
ffuf \
  -w wordlists/password-recovery-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -mc all \
  -o results/lab30-password-recovery.json \
  -of json
```

### What Should You Record?

- Candidate recovery endpoints.
- HTTP status codes.
- Content-Type.
- Error response structure.
- Redirect behavior.
- Whether the route appears to exist.

### Important

Do not trigger password reset messages for real users during testing.

Use an isolated test account and a controlled environment when assessing an actual recovery workflow.

The local training server does not provide a complete account recovery system.

---

## 16. Session-Related Endpoint Discovery

Some applications expose session-related API endpoints.

Examples:

```text
/api/session
/api/sessions
/api/auth/session
/api/auth/refresh
/api/token
/api/token/refresh
/api/logout
```

### Run Session Endpoint Discovery

```bash
ffuf \
  -w wordlists/auth-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -mc all \
  -o results/lab30-session-endpoints.json \
  -of json
```

### Inspect Interesting Candidates

For example:

```bash
curl -i http://127.0.0.1:8000/api/session
```

### Assessment Questions

- Does the route appear to exist?
- Does it require authentication?
- Does it return JSON?
- Does it redirect?
- Does it return an error?
- Does the response differ from the unknown-route baseline?

### Important

Endpoint discovery does not establish whether a session can be created, refreshed, invalidated, or hijacked.

Those questions require a complete, authorized session-management assessment.

---

## 17. Authentication and Session Response Filtering

Authentication endpoints often return repetitive responses.

Use baseline measurements to identify useful differences.

### Match All Status Codes

```bash
-mc all
```

### Exclude a Known Status Code

```bash
-fc 404
```

### Exclude a Known Response Size

```bash
-fs SIZE
```

Replace `SIZE` with the response size measured from the baseline.

### Exclude a Common Error Pattern

```bash
-fr "not found"
```

### Example

```bash
ffuf \
  -w wordlists/auth-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -mc all \
  -fc 404 \
  -o results/lab30-auth-filtered.json \
  -of json
```

### Important

Do not automatically discard 401, 403, or 405 responses.

These may indicate useful authentication or authorization behavior.

Always inspect the actual response.

---

## 18. Rate Limiting and Request Impact

Authentication endpoints deserve particular care.

Repeated login attempts may:

- Trigger account lockouts.
- Activate rate limits.
- Generate security alerts.
- Send notifications.
- Increase application load.
- Affect real users.

### Use Conservative Request Settings

Example:

```bash
ffuf \
  -w wordlists/auth-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -rate 5 \
  -t 2 \
  -mc all \
  -o results/lab30-auth-rate-limited.json \
  -of json
```

### Important Options

| Option | Purpose |
|---|---|
| `-rate` | Limits requests per second. |
| `-t` | Controls concurrent threads. |
| `-maxtime` | Limits the total running time. |
| `-maxtime-job` | Limits the duration of an individual job. |

Use low request rates when assessing authentication functionality.

Do not attempt to bypass real account lockouts or authentication protections.

---

## 19. Organizing Assessment Results

Use a dedicated output structure:

```text
results/
├── lab30-auth-endpoints.json
├── lab30-api-auth-endpoints.json
├── lab30-auth-parameter-names.json
├── lab30-username-values.json
├── lab30-password-values.json
├── lab30-auth-clusterbomb.json
├── lab30-auth-pitchfork.json
├── lab30-session-cookie.json
├── lab30-bearer-token.json
├── lab30-auth-headers.json
├── lab30-password-recovery.json
├── lab30-session-endpoints.json
├── lab30-auth-filtered.json
├── lab30-auth-rate-limited.json
└── lab30-assessment-report.md
```

### Inspect JSON Results

```bash
python3 -m json.tool results/lab30-auth-endpoints.json
```

### Report Template

Your assessment report should contain:

```markdown
# Authentication and Session Assessment

## 1. Assessment Scope

## 2. Target Information

## 3. Authentication Baseline

## 4. Discovered Authentication Endpoints

## 5. Authentication Parameter Observations

## 6. Username and Password Request Analysis

## 7. Session Cookie Observations

## 8. Bearer Token Observations

## 9. Authentication Header Observations

## 10. Password Recovery Observations

## 11. Session-Related Endpoint Observations

## 12. Response Analysis

## 13. False Positive Considerations

## 14. Manual Verification

## 15. Environment Limitations

## 16. Final Conclusions
```

Clearly distinguish:

- Confirmed observations.
- Unverified endpoint candidates.
- Response differences.
- Actual security findings.

Do not label an endpoint as vulnerable based only on its response status or name.

---

## 20. Practical Exercises

Complete the following exercises using the local training application.

### Exercise 1 — Inspect the Login Endpoint

Run:

```bash
curl -i http://127.0.0.1:8000/login
```

Tasks:

- Record the response status.
- Inspect response headers.
- Examine the response body.
- Determine whether a real session cookie is issued.
- Document the limitations of the local login implementation.

### Exercise 2 — Establish the Authentication Baseline

Inspect:

```bash
curl -i http://127.0.0.1:8000/login
```

```bash
curl -i http://127.0.0.1:8000/authentication-does-not-exist
```

Tasks:

- Compare both responses.
- Record status codes and response sizes.
- Identify response differences.
- Explain why baseline comparison matters.

### Exercise 3 — Discover Authentication Endpoints

Create:

```text
wordlists/auth-endpoints.txt
```

Run:

```bash
ffuf \
  -w wordlists/auth-endpoints.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab30-endpoints.json \
  -of json
```

Tasks:

- Record endpoint candidates.
- Identify interesting response differences.
- Verify candidates using `curl`.
- Document false positives.

### Exercise 4 — Discover API Authentication Routes

Run:

```bash
ffuf \
  -w wordlists/auth-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -mc all \
  -o results/lab30-api-endpoints.json \
  -of json
```

Tasks:

- Compare API routes with root-level routes.
- Identify potentially relevant candidates.
- Explain why a route name does not prove functionality.

### Exercise 5 — Discover Authentication Parameters

Prepare:

```text
wordlists/auth-parameter-names.txt
```

Run:

```bash
ffuf \
  -w wordlists/auth-parameter-names.txt \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "FUZZ=demo" \
  -mc all \
  -o results/lab30-parameter-names.json \
  -of json
```

Tasks:

- Identify the tested parameter names.
- Compare responses.
- Explain the limitations of the local POST implementation.

### Exercise 6 — Examine Synthetic Username Values

Run:

```bash
ffuf \
  -w wordlists/auth-usernames.txt \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=FUZZ&password=TrainingPassword123!" \
  -mc all \
  -o results/lab30-usernames.json \
  -of json
```

Tasks:

- Record response differences.
- Explain why they do not establish valid usernames.
- Document the request structure.

### Exercise 7 — Examine Synthetic Password Values

Run:

```bash
ffuf \
  -w wordlists/auth-passwords.txt \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=demo&password=FUZZ" \
  -mc all \
  -o results/lab30-passwords.json \
  -of json
```

Tasks:

- Record response differences.
- Explain why they do not establish valid passwords.
- Describe how authentication error responses should be analyzed.

### Exercise 8 — Compare Clusterbomb and Pitchfork

Run both authentication request examples with small synthetic wordlists.

Tasks:

- Calculate the expected Clusterbomb request count.
- Calculate the Pitchfork request count.
- Compare the generated combinations.
- Explain when each mode is appropriate.

### Exercise 9 — Examine Session Cookies

Run:

```bash
curl -i http://127.0.0.1:8000/login
```

Tasks:

- Look for `Set-Cookie`.
- Record cookie attributes if present.
- Explain Secure, HttpOnly, and SameSite.
- State whether the local server implements a complete session lifecycle.

### Exercise 10 — Construct a Bearer Token Request

Run:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/api/users \
  -H "Authorization: Bearer FUZZ" \
  -mc all \
  -o results/lab30-bearer.json \
  -of json
```

Tasks:

- Inspect the response behavior.
- Record authentication-related errors.
- Explain why the local server cannot validate a real token workflow.

### Exercise 11 — Discover Password Recovery Routes

Create:

```text
wordlists/password-recovery-endpoints.txt
```

Run:

```bash
ffuf \
  -w wordlists/password-recovery-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -mc all \
  -o results/lab30-recovery.json \
  -of json
```

Tasks:

- Record candidate endpoints.
- Compare their responses.
- Explain the importance of controlled test accounts in recovery assessments.

### Exercise 12 — Prepare the Final Report

Create:

```text
results/lab30-assessment-report.md
```

Include:

- Authentication baseline.
- Endpoint discovery results.
- Parameter observations.
- Session cookie observations.
- Bearer token observations.
- Password recovery candidates.
- Response comparisons.
- False-positive considerations.
- Local environment limitations.
- Final conclusions.

---

## 21. Knowledge Check

Answer these questions before continuing.

**Q1.** What is the difference between authentication and authorization?

**Q2.** What is the purpose of a login endpoint?

**Q3.** Why should you establish an authentication baseline?

**Q4.** What are common authentication endpoint naming patterns?

**Q5.** What is the purpose of the Authorization header?

**Q6.** What is a session cookie?

**Q7.** What is the difference between a session cookie and a Bearer token?

**Q8.** What do Secure, HttpOnly, and SameSite cookie attributes do?

**Q9.** Why should synthetic credentials be used in this lab?

**Q10.** What is the difference between Clusterbomb and Pitchfork?

**Q11.** Why does an HTTP 401 response not necessarily indicate an incorrect password?

**Q12.** What is the purpose of a password recovery endpoint?

**Q13.** What information can authentication error responses reveal?

**Q14.** Why should authentication testing use conservative request rates?

**Q15.** Does discovering `/api/session` prove that a valid session can be created?

**Q16.** Why is manual verification necessary?

**Q17.** Why should authentication-related findings be separated from unverified candidates?

**Q18.** What limitations does the local training server have regarding authentication and session management?

---

## 22. Completion Checklist

### Authentication Fundamentals

- [ ] Understand authentication and authorization.
- [ ] Understand common authentication mechanisms.
- [ ] Understand session management.
- [ ] Understand Bearer token structures.

### Endpoint Discovery

- [ ] Inspected the existing login endpoint.
- [ ] Established an authentication baseline.
- [ ] Prepared an authentication endpoint wordlist.
- [ ] Discovered authentication endpoint candidates.
- [ ] Examined API authentication routes.
- [ ] Investigated password recovery candidates.
- [ ] Investigated session-related endpoint candidates.

### Request Construction

- [ ] Tested authentication parameter names.
- [ ] Used synthetic username values.
- [ ] Used synthetic password values.
- [ ] Compared Clusterbomb and Pitchfork.
- [ ] Constructed cookie fuzzing requests.
- [ ] Constructed Bearer token requests.
- [ ] Examined authentication-related headers.

### Analysis and Reporting

- [ ] Examined authentication error responses.
- [ ] Reviewed session cookie attributes.
- [ ] Used conservative request settings.
- [ ] Saved JSON results.
- [ ] Verified interesting candidates manually.
- [ ] Documented false positives.
- [ ] Documented environment limitations.
- [ ] Created the final assessment report.
- [ ] Completed the knowledge check.

---

## 23. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 11 | POST Parameter Discovery | Login request construction. |
| Lab 13 | Cookie Fuzzing | Session cookie requests. |
| Lab 14 | POST Body Fuzzing | Authentication request bodies. |
| Lab 15 | JSON Request Fuzzing | JSON authentication requests. |
| Lab 16 | HTTP Method Fuzzing | Authentication endpoint methods. |
| Lab 17 | Authentication Fuzzing | Authentication request analysis. |
| Lab 22 | Advanced Matching and Filtering | Response comparison. |
| Lab 25 | Encoding and Payload Transformation | Encoded request values. |
| Lab 27 | Raw HTTP Request Fuzzing | Complete authentication request templates. |
| Lab 28 | Web Application Assessment | Integrated application assessment. |
| Lab 29 | API Endpoint Discovery | API authentication endpoint discovery. |

---

## 24. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [OWASP API Security Project](https://owasp.org/www-project-api-security/)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 30 — Authentication and Session Assessment<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>