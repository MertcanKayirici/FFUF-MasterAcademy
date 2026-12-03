# Answer Key — Quiz 03: Request Fuzzing

## FFUF Master Academy

**Part:** 03 — Request Fuzzing  
**Assessment:** Quiz 03  
**Total Questions:** 25  
**Passing Score:** 70%

---

## Important Notes

This document contains the official answer key and explanations for Quiz 03.

Students should complete `Quiz_03.md` before reviewing this document.

The answer key is divided into three sections:

1. Multiple Choice
2. True / False
3. Practical Scenarios

Equivalent technically correct explanations and valid FFUF command variations should receive credit.

---

# Section 1 — Multiple Choice Answers

### Question 1

**Correct Answer: B — To test how an application responds to variations in HTTP request components.**

**Explanation:**

Request fuzzing involves modifying selected parts of HTTP requests and observing how an application responds.

Request components that can be fuzzed include:

- URL paths.
- Query parameter names.
- Query parameter values.
- HTTP methods.
- Request body values.
- HTTP headers.
- Cookies.

The objective is to identify differences in application behavior under controlled input variations.

Request fuzzing does not automatically establish that a vulnerability exists.

### Question 2

**Correct Answer: B — `-X`**

**Explanation:**

The `-X` option specifies the HTTP request method.

Example:

```bash
ffuf -X POST -w query-values.txt -u http://127.0.0.1:8000/search
```

This instructs FFUF to use POST requests.

### Question 3

**Correct Answer: B — POST**

**Explanation:**

POST is commonly used to submit data to a server.

Examples include:

- Submitting forms.
- Sending application data.
- Creating resources through an API.
- Submitting JSON request bodies.

The exact behavior depends on the endpoint implementation.

### Question 4

**Correct Answer: A — To specify the request body data.**

**Explanation:**

The `-d` option supplies request body data.

Example:

```bash
ffuf -X POST -d "query=FUZZ" -w query-values.txt -u http://127.0.0.1:8000/search
```

Here, FFUF replaces `FUZZ` with values from the wordlist.

### Question 5

**Correct Answer: C — The query parameter name.**

**Explanation:**

Given:

```text
http://127.0.0.1:8000/search?FUZZ=test
```

FFUF replaces `FUZZ` with each wordlist entry.

For example, if the wordlist contains:

```text
id
page
search
category
```

The generated URLs include:

```text
http://127.0.0.1:8000/search?id=test
http://127.0.0.1:8000/search?page=test
http://127.0.0.1:8000/search?search=test
http://127.0.0.1:8000/search?category=test
```

This technique is useful for discovering potential parameter names.

### Question 6

**Correct Answer: A — `-H`**

**Explanation:**

The `-H` option adds an HTTP header to requests.

Example:

```bash
-H "User-Agent: FUZZ"
```

When combined with a wordlist, FFUF can replace the keyword with different header values.

### Question 7

**Correct Answer: A — Headers can influence how an application processes or interprets a request.**

**Explanation:**

HTTP headers provide additional information about a request.

Examples include:

- `Host`: Identifies the requested hostname.
- `User-Agent`: Identifies the client software.
- `Content-Type`: Describes the request body media type.
- `Authorization`: Carries authentication credentials or tokens.
- `Cookie`: Sends stored application cookie values.
- `Accept`: Indicates acceptable response media types.

Applications may behave differently depending on header values.

### Question 8

**Correct Answer: C — Content-Type**

**Explanation:**

The Content-Type header describes the media type of the request body.

For example:

```http
Content-Type: application/json
```

This indicates that the request body is JSON.

### Question 9

**Correct Answer: B — `application/json`**

**Explanation:**

The following header is commonly used for JSON request bodies:

```http
Content-Type: application/json
```

Example:

```bash
-H "Content-Type: application/json"
```

The server must still support and correctly process the submitted format.

### Question 10

**Correct Answer: A — How an application responds to variations in cookie values.**

**Explanation:**

Cookie fuzzing investigates how applications behave when cookie values change.

Cookies may contain:

- Session identifiers.
- Preferences.
- Application state.
- Non-sensitive tracking identifiers.
- Other application-specific values.

A change in response behavior does not automatically establish a vulnerability. The result requires careful interpretation.

### Question 11

**Correct Answer: A — Cookie**

**Explanation:**

Many web applications use cookies to maintain session-related state.

A browser sends stored cookies with applicable requests.

For example:

```http
Cookie: sessionid=example-value
```

Applications may use the value to associate requests with a session.

Not every cookie is an authentication or session cookie.

### Question 12

**Correct Answer: C — Clusterbomb**

**Explanation:**

When multiple wordlists are supplied without explicitly selecting another mode, FFUF uses Clusterbomb mode by default.

Clusterbomb generates combinations across the supplied wordlists.

The total number of combinations depends on the number of entries in each list.

### Question 13

**Correct Answer: B — It tests combinations of values across the supplied wordlists.**

**Explanation:**

Clusterbomb combines values from multiple wordlists.

For example:

- Username list: 3 entries.
- Password list: 4 entries.

The number of generated combinations is:

\[
3 \times 4 = 12
\]

This describes request generation behavior, not permission to perform credential testing.

### Question 14

**Correct Answer: B — It pairs corresponding entries from multiple wordlists.**

**Explanation:**

Pitchfork uses corresponding positions from multiple wordlists.

For example:

| Position | Username | Password |
|---|---|---|
| 1 | admin | password1 |
| 2 | test | password2 |
| 3 | user | password3 |

The lists are paired position by position.

Pitchfork generates requests up to the length of the shortest wordlist.

### Question 15

**Correct Answer: B — It helps identify ordinary responses so that unusual behavior can be investigated.**

**Explanation:**

A baseline provides a reference for normal application behavior.

Without a baseline, it may be difficult to distinguish meaningful response differences from ordinary application responses.

Baseline comparisons can use:

- Status codes.
- Response sizes.
- Word counts.
- Line counts.
- Response headers.
- Response bodies.
- Redirect behavior.

---

# Section 2 — True or False Answers

### Question 16

**Correct Answer: True**

**Explanation:**

FFUF supports fuzzing query parameter names and values.

Example:

```text
http://127.0.0.1:8000/search?FUZZ=test
```

The keyword can be placed in the parameter name.

### Question 17

**Correct Answer: True**

**Explanation:**

The `-d` option supplies request body data.

Example:

```bash
ffuf -X POST -d "query=FUZZ" -w query-values.txt -u http://127.0.0.1:8000/search
```

This example constructs POST requests containing different query values in the request body.

### Question 18

**Correct Answer: False**

**Explanation:**

An endpoint does not necessarily support every HTTP method.

For example, an endpoint may support GET while rejecting POST or DELETE.

The supported methods depend on the server and application implementation.

### Question 19

**Correct Answer: True**

**Explanation:**

Content-Type helps the server interpret the request body.

An incorrect or unsupported Content-Type may result in:

- A parsing error.
- An unsupported media type response.
- Different application behavior.
- A rejected request.

The exact outcome depends on server implementation.

### Question 20

**Correct Answer: False**

**Explanation:**

A changed response indicates that the application may process the cookie value differently.

It does not automatically prove a vulnerability.

Additional investigation is needed to determine whether the behavior has a security impact.

---

# Section 3 — Practical Scenario Answers

## Question 21 — GET Parameter Name Fuzzing

**Expected Answer:**

```bash
ffuf -w parameters.txt -u "http://127.0.0.1:8000/search?FUZZ=test"
```

**Explanation:**

This command tests possible query parameter names.

- `-w parameters.txt`: Loads candidate parameter names.
- `-u`: Specifies the target URL.
- `FUZZ`: Marks the parameter-name position.
- `test`: Supplies a constant parameter value.

For example, a wordlist entry named `search` produces:

```text
http://127.0.0.1:8000/search?search=test
```

**Scoring Criteria:**

| Requirement | Points |
|---|---:|
| Correct wordlist | 1 |
| Correct endpoint | 1 |
| FUZZ in parameter-name position | 2 |
| Constant parameter value | 1 |
| **Total** | **5** |

Equivalent valid command formatting is acceptable.

## Question 22 — POST Request Construction

**Expected Answer:**

```bash
ffuf -X POST -d "query=FUZZ" -H "Content-Type: application/x-www-form-urlencoded" -w query-values.txt -u http://127.0.0.1:8000/search
```

**Explanation:**

This command constructs POST requests with different values for the `query` field.

- `-X POST`: Selects the POST method.
- `-d`: Defines request body data.
- `query=FUZZ`: Places the fuzzing keyword in the parameter value.
- `-H`: Sets the Content-Type header.
- `-w`: Supplies the wordlist.
- `-u`: Specifies the endpoint.

The request body uses URL-encoded form syntax.

Example generated body:

```text
query=admin
```

**Scoring Criteria:**

| Requirement | Points |
|---|---:|
| Correct POST method | 1 |
| Correct request body option | 1 |
| Correct `query=FUZZ` structure | 2 |
| Correct Content-Type header | 1 |
| Correct wordlist and target | 1 |
| **Total** | **6** |

Equivalent valid commands are acceptable.

## Question 23 — Header Fuzzing

**Expected Answer:**

```bash
ffuf -w user-agents.txt -u http://127.0.0.1:8000/ -H "User-Agent: FUZZ"
```

**Explanation:**

This command tests different User-Agent values.

- `-w user-agents.txt`: Loads the candidate values.
- `-u`: Defines the local application root.
- `-H`: Adds the User-Agent header.
- `FUZZ`: Identifies the value to replace.

The application may respond differently to different User-Agent values, but the behavior must be verified.

**Scoring Criteria:**

| Requirement | Points |
|---|---:|
| Correct wordlist | 1 |
| Correct target URL | 1 |
| Correct User-Agent header | 2 |
| Correct FUZZ placement | 1 |
| **Total** | **5** |

## Question 24 — Understanding Multiple Wordlists

**Expected Answers:**

### 1. Which FFUF mode is used by default?

**Clusterbomb.**

When multiple wordlists are supplied without an explicit mode selection, Clusterbomb is the default.

### 2. How many combinations would Clusterbomb generate?

The username list contains 3 entries.

The password list contains 4 entries.

\[
3 \times 4 = 12
\]

**Expected Result: 12 combinations.**

### 3. How many paired requests would Pitchfork generate?

Pitchfork pairs corresponding entries from each list.

The shortest wordlist contains 3 entries.

**Expected Result: 3 paired combinations.**

### 4. What is the difference between the modes?

**Clusterbomb:**

Generates all possible combinations between the supplied wordlists.

**Pitchfork:**

Pairs entries by their position in each wordlist.

Example:

| Mode | Generated Combinations |
|---|---:|
| Clusterbomb | 12 |
| Pitchfork | 3 |

### 5. Why should wordlist combinations not be treated as permission for unauthorized credential testing?

The ability to construct combinations does not grant permission to test credentials.

Credential-related testing must be explicitly authorized and appropriately scoped.

Uncontrolled attempts can cause:

- Account lockouts.
- Service disruption.
- Security alerts.
- Unauthorized access attempts.
- Operational and legal consequences.

The mode explanation is about FFUF request generation, not authorization.

**Scoring Criteria:**

| Requirement | Points |
|---|---:|
| Identifies Clusterbomb as the default | 1 |
| Correct Clusterbomb calculation | 2 |
| Correct Pitchfork calculation | 2 |
| Explains the difference between the modes | 2 |
| Explains authorization and operational risks | 2 |
| **Total** | **9** |

## Question 25 — Request Fuzzing Strategy

**Expected Answer:**

A structured request fuzzing workflow should proceed through the following stages.

### 1. Identify the Endpoint and Supported Method

Determine:

- The authorized target URL.
- The endpoint being tested.
- The expected request method.
- Relevant request headers.
- Whether the endpoint requires a request body.

This prevents testing arbitrary request structures without understanding the endpoint.

### 2. Establish a Normal Request Baseline

Send a normal request before changing any input values.

For example:

```bash
curl -i http://127.0.0.1:8000/search
```

Record the response status, headers, body, and other useful measurements.

The baseline provides a reference for later comparisons.

### 3. Test GET Parameters

Use an appropriate wordlist to test parameter names or values.

Example:

```bash
ffuf -w parameters.txt -u "http://127.0.0.1:8000/search?FUZZ=test"
```

This helps identify potential query parameters and changes in application behavior.

### 4. Test POST Request Bodies

Where appropriate, construct POST requests using the correct request format.

Example:

```bash
ffuf -X POST -d "query=FUZZ" -H "Content-Type: application/x-www-form-urlencoded" -w query-values.txt -u http://127.0.0.1:8000/search
```

Use the request format expected by the application.

Do not assume that every endpoint accepts form data or JSON.

### 5. Investigate Headers and Cookies

Test relevant headers or cookie values only when they are meaningful to the endpoint and permitted by the testing scope.

Examples:

```bash
-H "User-Agent: FUZZ"
```

```bash
-H "Cookie: preference=FUZZ"
```

Compare the resulting behavior with the baseline.

Do not expose real session tokens or sensitive authentication material in reports.

### 6. Compare and Verify Responses

Investigate unusual responses by comparing:

- Status codes.
- Response sizes.
- Word counts.
- Line counts.
- Headers.
- Response bodies.
- Redirects.
- Application behavior.

A different response is a candidate observation, not a confirmed security finding.

### 7. Document Results and Limitations

Record:

- Target endpoint.
- HTTP method.
- Request structure.
- Wordlists.
- Relevant headers.
- Fuzzing configuration.
- Observed response behavior.
- Verification steps.
- Operational limitations.

Clearly distinguish confirmed observations from assumptions.

**Scoring Criteria:**

| Requirement | Points |
|---|---:|
| Endpoint and method identification | 2 |
| Baseline establishment | 2 |
| GET parameter testing | 2 |
| POST body testing | 2 |
| Header or cookie testing | 2 |
| Response comparison and verification | 2 |
| Documentation and limitations | 2 |
| **Total** | **14** |

Full credit requires a coherent workflow and technically sound reasoning.

---

# Scoring Summary

| Section | Questions | Maximum Points |
|---|---:|---:|
| Multiple Choice | 1–15 | 15 |
| True / False | 16–20 | 5 |
| Practical Scenarios | 21–25 | 39 |
| **Total** | **25** | **59** |

## Score Calculation

\[
\text{Score} =
\frac{\text{Points Earned}}{59}
\times 100
\]

**Passing Score:** 70%

The minimum passing result is 42 points out of 59.

### Performance Levels

| Score | Result |
|---|---|
| 90–100% | Excellent |
| 80–89% | Strong |
| 70–79% | Pass |
| Below 70% | Review Required |

---

# Review Recommendations

Use the following table to identify topics that require further study.

| Topic | Related Questions |
|---|---|
| Request fuzzing fundamentals | 1, 15, 25 |
| HTTP methods | 2–3, 18, 21–22 |
| Request body construction | 4, 9, 17, 22 |
| GET parameter fuzzing | 5, 16, 21 |
| HTTP headers | 6–9, 19, 23, 25 |
| Cookie behavior | 10–11, 20, 25 |
| Multiple wordlists | 12–14, 24 |
| Baseline and verification | 15, 20, 25 |
| Authorization and safe testing | 20, 24–25 |

---

# Instructor Notes

- Accept equivalent valid FFUF commands when they satisfy the requested request structure.
- Check that `FUZZ` appears in the intended request component.
- Do not award full credit for a POST command that omits the requested body or Content-Type header.
- Evaluate Clusterbomb and Pitchfork calculations using the actual wordlist lengths.
- Distinguish request construction from successful application-side processing.
- Do not assume the local training application implements general-purpose JSON body parsing, comprehensive cookie/session validation, or every parameter behavior.
- For Question 25, evaluate whether the student understands baseline comparison, controlled testing, manual verification, and documentation.

---

**End of Answer Key — Quiz 03: Request Fuzzing**