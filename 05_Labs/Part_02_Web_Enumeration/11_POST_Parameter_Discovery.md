# Lab 11 — POST Parameter Discovery

## 1. Lab Overview

In this lab, you will learn how to discover HTTP POST parameters using FFUF.

Web applications frequently receive user input through POST requests. Login forms, registration pages, search forms, profile updates, and API endpoints commonly use POST data.

Unlike GET parameters, which are typically transmitted in the URL query string, POST parameters are commonly transmitted inside the HTTP request body.

For example:

```http
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded

username=admin&password=secret
```

FFUF can fuzz individual parts of this request by placing the `FUZZ` keyword inside the POST body.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand POST request parameters.
- Distinguish GET and POST parameter discovery.
- Use `-X POST` and `-d` with FFUF.
- Discover POST parameter names.
- Fuzz POST parameter values.
- Specify the appropriate Content-Type header.
- Establish response baselines.
- Identify false positives.
- Verify results using curl.
- Save and document enumeration results.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| Parameter wordlist | `wordlists/parameters.txt` |
| Value wordlist | `wordlists/query-values.txt` |
| HTTP method | POST |
| Fuzzing location | Request body |
| Target type | Local training application |

**Authorization requirement:** Perform these exercises only against your own training environment or systems for which you have explicit permission.

---

## 2. Understanding POST Parameters

POST parameters are commonly transmitted in the HTTP request body.

Consider the following request:

```http
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded

username=admin&password=secret
```

The request contains two parameters:

| Parameter | Value |
|---|---|
| `username` | `admin` |
| `password` | `secret` |

The application receives these values and processes them according to its implementation.

### GET vs. POST

| Feature | GET | POST |
|---|---|---|
| Common input location | URL query string | Request body |
| Typical syntax | `?id=25` | `id=25` in body |
| FFUF insertion point | `-u` | `-d` |
| Common use cases | Search, pagination, filtering | Login, registration, data submission |
| HTTP method | GET | POST |

Both methods can carry parameters. The main difference for this lab is where the parameters are placed in the request.

### Common POST Parameter Names

| Parameter | Typical Purpose |
|---|---|
| `username` | Account name |
| `password` | Password input |
| `email` | Email address |
| `name` | User or resource name |
| `id` | Resource identifier |
| `token` | Application token |
| `action` | Requested operation |
| `submit` | Form submission value |
| `search` | Search input |
| `category` | Category selection |

These are examples, not guaranteed application parameters.

---

## 3. Understanding FFUF POST Options

Two important options are used for POST fuzzing.

| Option | Description |
|---|---|
| `-X POST` | Specifies the HTTP request method. |
| `-d` | Specifies the request body data. |

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -X POST \
  -d 'username=admin&password=FUZZ' \
  -u http://127.0.0.1:8000/login
```

FFUF replaces `FUZZ` with each wordlist entry.

Generated request bodies may look like:

```text
username=admin&password=value1
username=admin&password=value2
username=admin&password=value3
```

Only the password value changes.

### Content-Type Header

When sending form data, the request commonly uses:

```http
Content-Type: application/x-www-form-urlencoded
```

Specify it explicitly:

```bash
-H 'Content-Type: application/x-www-form-urlencoded'
```

This tells the server how to interpret the request body.

The correct Content-Type depends on the application's expected request format.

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

Return to the lab workspace:

```bash
cd ffuf-lab
```

Inspect the parameter wordlist:

```bash
cat wordlists/parameters.txt
```

Windows PowerShell:

```powershell
Get-Content wordlists/parameters.txt
```

Inspect the value wordlist:

```bash
cat wordlists/query-values.txt
```

These wordlists will be used throughout the exercises.

---

## 5. Discovering POST Parameter Names

The first task is to identify possible parameter names accepted by a POST endpoint.

For this exercise, use the following example request:

```http
POST /login

username=FUZZ&value=test
```

The parameter name is the fuzzing target.

### Basic POST Parameter Name Fuzzing

Run:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -X POST \
  -d 'FUZZ=test' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -u http://127.0.0.1:8000/login
```

FFUF generates requests similar to:

```text
id=test
page=test
search=test
query=test
category=test
```

Each request tests a different candidate parameter name.

### Command Breakdown

| Option | Description |
|---|---|
| `-w` | Loads the parameter wordlist. |
| `-X POST` | Sends POST requests. |
| `-d` | Defines the POST request body. |
| `FUZZ` | Marks the parameter name insertion point. |
| `-H` | Specifies the Content-Type header. |
| `-u` | Defines the target endpoint. |

### Important Observation

The local training server does not implement a comprehensive POST parameter processing system.

This command demonstrates how FFUF constructs POST requests. It does not guarantee that the application will recognize or process every tested parameter.

---

## 6. Establishing a POST Baseline

Before interpreting results, determine how the application responds to an unknown POST parameter.

Send a request manually:

```bash
curl -i \
  -X POST \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'invalid_parameter=test' \
  http://127.0.0.1:8000/login
```

Record the following:

- HTTP status code.
- Response size.
- Response body.
- Content-Type.
- Redirect behavior.

Now compare it with another request:

```bash
curl -i \
  -X POST \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'username=test' \
  http://127.0.0.1:8000/login
```

### Why Establish a Baseline?

An application may return the same response regardless of which parameter is submitted.

For example:

```text
invalid_parameter=test
username=test
email=test
```

All three requests might return HTTP 200 with identical response bodies.

This does not prove that all three parameters are recognized.

A baseline helps identify responses that differ from normal or invalid input behavior.

---

## 7. Filtering POST Parameter Results

Suppose an invalid POST parameter consistently returns a response size of 950 bytes.

You can filter that response size:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -X POST \
  -d 'FUZZ=test' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -u http://127.0.0.1:8000/login \
  -fs 950
```

### Understanding `-fs`

| Option | Description |
|---|---|
| `-fs` | Filters responses by content size. |
| `950` | Example baseline response size. |

The value `950` is illustrative. Measure the actual response size from your target.

### Matching All Responses

For initial analysis, you may want to inspect every HTTP status code:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -X POST \
  -d 'FUZZ=test' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -u http://127.0.0.1:8000/login \
  -mc all
```

You can combine matching and filtering:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -X POST \
  -d 'FUZZ=test' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -u http://127.0.0.1:8000/login \
  -mc all \
  -fs 950
```

Do not assume that a response remaining after filtering is automatically valid. Inspect it manually.

---

## 8. Discovering POST Parameter Values

Once you have identified a possible parameter name, you can test different values.

Suppose the parameter name is:

```text
username
```

You can fuzz its value.

### Basic POST Value Fuzzing

Run:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -X POST \
  -d 'username=FUZZ' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -u http://127.0.0.1:8000/login
```

Generated request bodies:

```text
username=value1
username=value2
username=value3
```

The exact values depend on your wordlist.

### Testing Multiple Fields

You can preserve one parameter while fuzzing another.

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -X POST \
  -d 'username=admin&password=FUZZ' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -u http://127.0.0.1:8000/login
```

Here:

- `username` remains constant.
- `password` changes with each wordlist entry.

This technique is useful when investigating how an application responds to different values in a known POST field.

**Scope note:** This exercise uses harmless local test values. It is not an instruction to perform password guessing against real accounts.

---

## 9. Fuzzing Multiple POST Parameters

FFUF supports custom keywords, allowing you to fuzz multiple positions within the same request body.

For example:

```text
username=PARAM&role=VALUE
```

Create or reuse two wordlists:

```text
wordlists/parameters.txt
wordlists/query-values.txt
```

Run:

```bash
ffuf \
  -w wordlists/parameters.txt:PARAM \
  -w wordlists/query-values.txt:VALUE \
  -X POST \
  -d 'PARAM=VALUE' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -u http://127.0.0.1:8000/login
```

### Understanding the Command

| Element | Purpose |
|---|---|
| `PARAM` | Custom keyword for parameter names. |
| `VALUE` | Custom keyword for parameter values. |
| `-w` | Associates each wordlist with its keyword. |
| `-X POST` | Uses the POST method. |
| `-d` | Places both keywords inside the request body. |

### Clusterbomb Mode

When multiple wordlists are supplied, FFUF uses clusterbomb mode by default.

It tests every combination of the supplied entries.

Suppose:

```text
PARAM:
username
email
```

And:

```text
VALUE:
admin
test
```

Generated bodies:

```text
username=admin
username=test
email=admin
email=test
```

The request count is:

\[
2 \times 2 = 4
\]

Large wordlists can generate many requests. Start with small, controlled inputs.

---

## 10. Testing Different POST Content Types

Not every POST request uses form-encoded data.

Two common formats are:

### Form URL-Encoded

```http
Content-Type: application/x-www-form-urlencoded
```

Example body:

```text
username=admin&email=test@example.com
```

FFUF example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -X POST \
  -d 'username=FUZZ' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -u http://127.0.0.1:8000/login
```

### JSON

```http
Content-Type: application/json
```

Example body:

```json
{
  "username": "admin",
  "email": "test@example.com"
}
```

FFUF example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -X POST \
  -d '{"username":"FUZZ"}' \
  -H 'Content-Type: application/json' \
  -u http://127.0.0.1:8000/api/search
```

The JSON example demonstrates request construction only.

The local training server does not provide comprehensive JSON request-body processing. Do not interpret a successful HTTP response as proof that the JSON field was processed.

For a dedicated investigation of JSON request bodies, continue to Lab 15 — JSON Request Fuzzing.

---

## 11. URL Encoding and POST Data

Form-encoded POST bodies use URL-style encoding.

Certain characters have special meanings and may need encoding.

| Character | Encoded Form |
|---|---|
| Space | `%20` |
| `&` | `%26` |
| `=` | `%3D` |
| `#` | `%23` |
| `+` | `%2B` |

For example:

```text
search=web%20security
```

represents a value containing a space.

When using FFUF, understand how the tool encodes input and how the target application parses it.

The `-raw` option changes URI encoding behavior. Use it only when you have a specific reason to preserve raw input.

### Important Shell Consideration

When using `&` inside request data, quote the entire argument:

```bash
-d 'username=admin&email=test@example.com'
```

Without appropriate quoting, the shell may interpret special characters instead of passing the complete body to FFUF.

---

## 12. Verifying Results with curl

FFUF helps identify candidate parameter names and values.

Manual verification is necessary to understand their actual behavior.

Suppose you want to test:

```text
username=admin
```

Run:

```bash
curl -i \
  -X POST \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'username=admin' \
  http://127.0.0.1:8000/login
```

Compare it with:

```bash
curl -i \
  -X POST \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'invalid_parameter=admin' \
  http://127.0.0.1:8000/login
```

Investigate:

- Does the HTTP status change?
- Does the response body change?
- Does the application reflect the supplied value?
- Does the application behave differently?
- Can the result be reproduced?

### Important Distinction

A parameter name appearing in a request does not prove that the application recognizes it.

A parameter producing a different response does not automatically indicate a vulnerability.

Always separate discovery, verification, and security assessment.

---

## 13. Saving POST Fuzzing Results

Save parameter name discovery results:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -X POST \
  -d 'FUZZ=test' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -u http://127.0.0.1:8000/login \
  -o results/post-parameter-names.json \
  -of json
```

Save parameter value discovery results:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -X POST \
  -d 'username=FUZZ' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -u http://127.0.0.1:8000/login \
  -o results/post-parameter-values.json \
  -of json
```

Inspect the results.

**Linux:**

```bash
cat results/post-parameter-names.json
```

**Windows PowerShell:**

```powershell
Get-Content results/post-parameter-names.json
```

### Documenting Findings

| Endpoint | Method | Parameter | Test Value | Observation |
|---|---|---|---|---|
| `/login` | POST | `username` | `admin` | Record actual behavior |
| `/login` | POST | `email` | `test@example.com` | Record actual behavior |
| `/api/search` | POST | `query` | `test` | Record actual behavior |

Replace the examples with your own observations.

Avoid storing real passwords, session tokens, or other sensitive data in training reports.

---

## 14. Common Mistakes

| Mistake | Why It Is a Problem | Recommended Action |
|---|---|---|
| Forgetting `-X POST` | The request may use GET instead. | Explicitly specify the intended HTTP method. |
| Forgetting `-d` | No POST body is supplied. | Define the request body. |
| Placing `FUZZ` in the wrong location | You may fuzz a value instead of a parameter name. | Identify the intended insertion point. |
| Omitting Content-Type | The server may interpret the body incorrectly. | Specify the expected Content-Type. |
| Assuming every endpoint accepts POST | Some endpoints only support other methods. | Verify the endpoint's expected method. |
| Ignoring the baseline | Normal responses may look like valid discoveries. | Test an invalid parameter first. |
| Treating HTTP 200 as confirmation | The application may ignore the request data. | Compare response content and behavior. |
| Using the wrong body format | Form data and JSON are not interchangeable. | Match the application's expected format. |
| Forgetting to quote `&` | The shell may interpret it as a control operator. | Quote the complete body argument. |
| Using oversized wordlists | Unnecessary requests increase target load. | Begin with small, targeted lists. |

---

## 15. Practical Exercises

Complete these exercises using the local training environment.

### Exercise 1 — Inspect the Target

Run:

```bash
curl -i http://127.0.0.1:8000/login
```

Tasks:

- Record the response status.
- Inspect the response headers.
- Identify whether the endpoint provides a useful response.
- Explain why the response alone does not establish POST support.

### Exercise 2 — Send a Basic POST Request

Run:

```bash
curl -i \
  -X POST \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'username=test' \
  http://127.0.0.1:8000/login
```

Tasks:

- Identify the HTTP method.
- Identify the request body.
- Explain the purpose of Content-Type.
- Record the response.

### Exercise 3 — Discover POST Parameter Names

Run:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -X POST \
  -d 'FUZZ=test' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -u http://127.0.0.1:8000/login
```

Tasks:

- Identify the parameter name insertion point.
- Explain how FFUF constructs each request.
- Record the response characteristics.

### Exercise 4 — Establish a Baseline

Run:

```bash
curl -i \
  -X POST \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'invalid_parameter=test' \
  http://127.0.0.1:8000/login
```

Tasks:

- Record the response size.
- Compare it with a request containing `username`.
- Determine whether the responses differ meaningfully.

### Exercise 5 — Filter Results

Assume the invalid-parameter baseline is 950 bytes.

Run:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -X POST \
  -d 'FUZZ=test' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -u http://127.0.0.1:8000/login \
  -fs 950
```

Tasks:

- Explain what `-fs` does.
- Replace the example size with your measured baseline.
- Compare filtered and unfiltered output.

### Exercise 6 — Fuzz POST Values

Run:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -X POST \
  -d 'username=FUZZ' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -u http://127.0.0.1:8000/login
```

Tasks:

- Explain why `FUZZ` is after the equals sign.
- Record interesting responses.
- Compare the behavior of different values.

### Exercise 7 — Test JSON Request Construction

Run:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -X POST \
  -d '{"username":"FUZZ"}' \
  -H 'Content-Type: application/json' \
  -u http://127.0.0.1:8000/api/search
```

Tasks:

- Explain why the Content-Type changed.
- Identify the JSON insertion point.
- Explain why a successful response does not prove that the JSON field was processed.

### Exercise 8 — Save Results

Run:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -X POST \
  -d 'FUZZ=test' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -u http://127.0.0.1:8000/login \
  -o results/post-parameter-names.json \
  -of json
```

Tasks:

- Verify that the JSON file was created.
- Record candidate parameter names.
- Compare results against the baseline.
- Document your observations.

---

## 16. Knowledge Check

Answer these questions before continuing.

**Q1.** Where are POST parameters commonly transmitted?

**Q2.** What does the `-X POST` option do?

**Q3.** What is the purpose of the `-d` option?

**Q4.** Where should `FUZZ` be placed when discovering POST parameter names?

**Q5.** Where should `FUZZ` be placed when discovering POST parameter values?

**Q6.** What does `Content-Type: application/x-www-form-urlencoded` indicate?

**Q7.** Why should you establish a baseline before filtering responses?

**Q8.** What is the difference between form-encoded data and JSON request data?

**Q9.** Why is an HTTP 200 response insufficient to confirm a discovered parameter?

**Q10.** How can you verify a candidate parameter manually?

---

## 17. Completion Checklist

- [ ] Started the local training server.
- [ ] Verified the target endpoint.
- [ ] Reviewed the parameter wordlist.
- [ ] Understood POST request structure.
- [ ] Distinguished GET and POST parameters.
- [ ] Used `-X POST`.
- [ ] Used `-d` to define POST data.
- [ ] Specified the Content-Type header.
- [ ] Performed POST parameter name discovery.
- [ ] Established an invalid-parameter baseline.
- [ ] Applied response filtering.
- [ ] Performed POST parameter value fuzzing.
- [ ] Used custom keywords.
- [ ] Tested multiple parameter combinations.
- [ ] Compared form-encoded and JSON request formats.
- [ ] Verified requests with curl.
- [ ] Saved JSON output.
- [ ] Documented observations.
- [ ] Completed the practical exercises.
- [ ] Completed the knowledge check.

---

## 18. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 06 | Directory Enumeration | Introduces path-based discovery. |
| Lab 09 | Virtual Host Discovery | Explores HTTP header fuzzing. |
| Lab 10 | GET Parameter Discovery | Covers query-string parameter discovery. |
| Lab 12 | Header Fuzzing | Moves to HTTP header insertion points. |
| Lab 14 | POST Body Fuzzing | Explores request-body fuzzing in greater detail. |
| Lab 15 | JSON Request Fuzzing | Focuses on JSON payloads. |
| Lab 17 | Authentication Fuzzing | Explores authentication-related request behavior. |
| Lab 19 | Clusterbomb Operations | Explains combinations of multiple wordlists. |

---

## 19. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF POST Data Fuzzing Example](https://github.com/ffuf/ffuf#post-data-fuzzing)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Request Options](https://github.com/ffuf/ffuf/wiki/Request-options)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 11 — POST Parameter Discovery<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>