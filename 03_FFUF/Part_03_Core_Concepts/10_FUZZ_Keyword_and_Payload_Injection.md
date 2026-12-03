# 10 - FUZZ Keyword and Payload Injection

> **FFUF Master Academy — Part 03: Core Concepts**

## 1. Introduction

One of the most important concepts in FFUF is the `FUZZ` keyword.

FFUF uses fuzzing keywords to identify positions where input values should be inserted into HTTP requests.

A fuzzing keyword acts as a placeholder.

When FFUF processes a wordlist, it replaces the configured keyword with individual payloads and generates corresponding requests.

For example:

```text
https://lab.local/FUZZ
```

If the current payload is:

```text
admin
```

FFUF generates:

```text
https://lab.local/admin
```

The next payload might be:

```text
login
```

Which produces:

```text
https://lab.local/login
```

This substitution mechanism is the foundation of FFUF's fuzzing functionality.

## 2. What Is the FUZZ Keyword?

`FUZZ` is FFUF's default fuzzing keyword.

It identifies a position in a request where FFUF should insert a payload.

Consider:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ
```

The command contains two important components:

| Component | Purpose |
|---|---|
| `-w paths.txt` | Supplies candidate values |
| `FUZZ` | Identifies the substitution position |

Example wordlist:

```text
admin
login
dashboard
api
```

FFUF processes the values and generates requests conceptually equivalent to:

```text
https://lab.local/admin
https://lab.local/login
https://lab.local/dashboard
https://lab.local/api
```

Each input value is inserted into the same position.

## 3. Understanding Payload Injection

Payload injection is the process of inserting an input value into a selected location within a request.

In FFUF, the payload is supplied by an input provider and inserted where a fuzzing keyword appears.

Consider this request template:

```text
https://lab.local/search?q=FUZZ
```

The wordlist:

```text
keyboard
mouse
monitor
```

Produces the following requests:

```text
https://lab.local/search?q=keyboard
https://lab.local/search?q=mouse
https://lab.local/search?q=monitor
```

The request structure remains the same, but the payload changes.

### 3.1 Request Template

A request template defines the structure of the request before payload substitution.

Example:

```text
https://lab.local/products/FUZZ
```

### 3.2 Payload

A payload is an individual input value.

Example:

```text
keyboard
```

### 3.3 Substitution

Substitution replaces the fuzzing keyword with the selected payload.

```text
Template:
https://lab.local/products/FUZZ

Payload:
keyboard

Generated Request:
https://lab.local/products/keyboard
```

The relationship can be represented as:

```text
Request Template + Payload
           |
           v
    Keyword Replacement
           |
           v
     Generated Request
```

## 4. Where Can FUZZ Be Used?

The `FUZZ` keyword is not limited to URL paths.

It can be placed in different parts of an HTTP request.

### 4.1 URL Path Fuzzing

Example:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/FUZZ
```

The payload is inserted into the URL path.

Example generated request:

```text
https://lab.local/admin
```

### 4.2 Query Parameter Value Fuzzing

Example:

```bash
ffuf \
  -w values.txt \
  -u "https://lab.local/search?id=FUZZ"
```

Wordlist:

```text
1
2
3
100
```

Generated requests:

```text
https://lab.local/search?id=1
https://lab.local/search?id=2
https://lab.local/search?id=3
https://lab.local/search?id=100
```

### 4.3 HTTP Header Fuzzing

Example:

```bash
ffuf \
  -w values.txt \
  -u https://lab.local/ \
  -H "X-Custom-Header: FUZZ"
```

The payload is inserted into the custom header value.

Conceptual request:

```http
GET / HTTP/1.1
Host: lab.local
X-Custom-Header: test-value
```

### 4.4 Cookie Fuzzing

Example:

```bash
ffuf \
  -w sessions.txt \
  -u https://lab.local/profile \
  -b "session=FUZZ"
```

The payload is inserted into the cookie value.

Conceptual request:

```http
GET /profile HTTP/1.1
Host: lab.local
Cookie: session=abc123
```

### 4.5 POST Body Fuzzing

Example:

```bash
ffuf \
  -w usernames.txt \
  -X POST \
  -d "username=FUZZ" \
  -u https://lab.local/login
```

The payload is inserted into the request body.

Conceptual request:

```http
POST /login HTTP/1.1
Host: lab.local
Content-Type: application/x-www-form-urlencoded

username=admin
```

### 4.6 JSON Body Fuzzing

Example:

```bash
ffuf \
  -w ids.txt \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"id":"FUZZ"}' \
  -u https://lab.local/api/items
```

The payload is inserted into the JSON value.

Conceptual request:

```http
POST /api/items HTTP/1.1
Host: lab.local
Content-Type: application/json

{
  "id": "1001"
}
```

## 5. Custom Fuzzing Keywords

The default keyword is `FUZZ`, but FFUF also supports custom keywords.

Custom keywords are especially useful when multiple input sources are involved.

The general syntax is:

```text
-w wordlist.txt:KEYWORD
```

Example:

```bash
ffuf \
  -w users.txt:USER \
  -u https://lab.local/profile/USER
```

Here:

- `users.txt` is the input source.
- `USER` is the custom keyword.
- FFUF replaces `USER` with values from the wordlist.

Example wordlist:

```text
admin
operator
guest
```

Generated URLs:

```text
https://lab.local/profile/admin
https://lab.local/profile/operator
https://lab.local/profile/guest
```

Custom keywords make requests easier to understand when several inputs are required.

## 6. Using Multiple Fuzzing Positions

A request can contain more than one fuzzing keyword.

For example:

```text
https://lab.local/USER/ROLE
```

To provide values for both positions, use separate input sources.

```bash
ffuf \
  -w users.txt:USER \
  -w roles.txt:ROLE \
  -u https://lab.local/USER/ROLE
```

Example `users.txt`:

```text
admin
guest
operator
```

Example `roles.txt`:

```text
viewer
editor
manager
```

The resulting requests depend on the selected multiple-wordlist mode.

FFUF provides three important modes:

- Clusterbomb.
- Pitchfork.
- Sniper.

These modes determine how values from multiple input sources are combined.

They are covered in detail in Part 04.

### 6.1 Why Custom Keywords Matter

Compare these two examples.

**Default keyword:**

```bash
ffuf \
  -w users.txt \
  -u https://lab.local/FUZZ
```

**Custom keyword:**

```bash
ffuf \
  -w users.txt:USERNAME \
  -u https://lab.local/USERNAME
```

Both examples use one input source.

The custom keyword makes the request template more descriptive.

With multiple input sources, descriptive keywords make the request structure easier to understand.

## 7. Payload Encoding

Payload values may need encoding before they are transmitted.

For example, a URL query parameter may contain characters that require percent-encoding.

Consider:

```text
hello world
```

Its URL-encoded representation is:

```text
hello%20world
```

FFUF provides the `-enc` option for applying encoders to fuzzing keywords.

Example:

```bash
ffuf \
  -w values.txt \
  -u "https://lab.local/search?q=FUZZ" \
  -enc FUZZ:urlencode
```

Encoding can be useful when testing applications that receive values through URLs or other structured request components.

FFUF also supports encoding chains.

Example:

```bash
ffuf \
  -w values.txt \
  -u "https://lab.local/search?q=FUZZ" \
  -enc FUZZ:urlencode
```

The encoder configuration determines how the selected payload is transformed before substitution.

The exact encoding requirements depend on the application and the request context.

## 8. Understanding Multiple Occurrences of a Keyword

A fuzzing keyword can appear more than once in a request template.

Example:

```text
https://lab.local/search?query=FUZZ&filter=FUZZ
```

With the payload:

```text
keyboard
```

The generated URL is:

```text
https://lab.local/search?query=keyboard&filter=keyboard
```

Both occurrences are associated with the same fuzzing input.

This is useful when the same value needs to be tested in multiple positions.

If two independent values are required, use different custom keywords and input sources.

Example:

```bash
ffuf \
  -w products.txt:PRODUCT \
  -w categories.txt:CATEGORY \
  -u "https://lab.local/search?product=PRODUCT&category=CATEGORY"
```

Now the product and category values are supplied independently.

## 9. Common FUZZ Keyword Mistakes

Understanding keyword placement is important because incorrect placement can produce unexpected results.

### 9.1 Missing Fuzzing Keyword

Example:

```bash
ffuf \
  -w paths.txt \
  -u https://lab.local/
```

The command provides a wordlist but does not specify a fuzzing position.

For ordinary wordlist-based fuzzing, FFUF needs a location where the input can be inserted.

### 9.2 Incorrect Keyword Name

Example:

```bash
ffuf \
  -w users.txt:USERNAME \
  -u https://lab.local/FUZZ
```

The input source is associated with `USERNAME`, but the URL contains `FUZZ`.

The configured custom keyword and the request template do not match.

Correct example:

```bash
ffuf \
  -w users.txt:USERNAME \
  -u https://lab.local/USERNAME
```

### 9.3 Incorrect Request Context

Consider:

```bash
ffuf \
  -w values.txt \
  -u https://lab.local/search?q=FUZZ
```

If the target expects a JSON body rather than a query parameter, the request may not test the intended functionality.

Always understand the application's expected request format.

### 9.4 Incorrect Quoting

Shells interpret certain characters, including spaces and special symbols.

For example:

```bash
ffuf \
  -w values.txt \
  -u "https://lab.local/search?q=FUZZ"
```

Quoting the URL helps prevent shell parsing problems.

### 9.5 Incorrect Payload Assumptions

A payload is not automatically valid simply because FFUF can insert it into a request.

The target application may reject it because of:

- Input validation.
- Data type requirements.
- Authentication requirements.
- Request format.
- Encoding expectations.

Successful substitution does not guarantee successful application processing.

## 10. Practical Exercise

Use a local web application that you own or have permission to test.

Create `paths.txt`:

```text
admin
login
dashboard
api
```

### Task 1 — Basic Keyword Substitution

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Write down the four generated paths.

### Task 2 — Query Parameter Injection

Create `values.txt`:

```text
1
2
3
100
```

Run:

```bash
ffuf \
  -w values.txt \
  -u "http://127.0.0.1:8000/products?id=FUZZ"
```

Explain where each payload is inserted.

### Task 3 — Custom Keyword

Create `users.txt`:

```text
admin
guest
operator
```

Run:

```bash
ffuf \
  -w users.txt:USERNAME \
  -u http://127.0.0.1:8000/profile/USERNAME
```

Explain the difference between `FUZZ` and `USERNAME`.

### Task 4 — Multiple Input Sources

Create two files.

`users.txt`:

```text
admin
guest
```

`roles.txt`:

```text
viewer
editor
```

Use:

```bash
ffuf \
  -w users.txt:USER \
  -w roles.txt:ROLE \
  -u "http://127.0.0.1:8000/USER/ROLE"
```

Identify:

1. The two input sources.
2. The two custom keywords.
3. Where each keyword appears.
4. Why multiple-wordlist modes matter.

### Task 5 — Request Body Injection

Run this against an appropriate local test endpoint:

```bash
ffuf \
  -w users.txt \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=FUZZ" \
  -u http://127.0.0.1:8000/login
```

Explain how the request differs from URL path fuzzing.

### Task 6 — Troubleshooting

Consider this command:

```bash
ffuf \
  -w users.txt:USER \
  -u http://127.0.0.1:8000/profile/FUZZ
```

Identify the keyword configuration problem and provide a corrected command.

## 11. Key Takeaways

- `FUZZ` is FFUF's default fuzzing keyword.
- A fuzzing keyword identifies where a payload is inserted.
- Payloads originate from input providers.
- FFUF can insert payloads into URL paths, query parameters, headers, cookies, and request bodies.
- Custom keywords can be defined using `-w wordlist.txt:KEYWORD`.
- Multiple input sources can use separate keywords.
- Multiple-wordlist modes determine how input values are combined.
- The `-enc` option supports payload encoding.
- A keyword can appear multiple times in a request template.
- Correct keyword placement is essential for meaningful fuzzing.
- Payload substitution does not guarantee that the application accepts the supplied value.

## 12. Next Lesson

In the next lesson, we will examine **Wordlists and Input Sources**.

We will explore:

- What wordlists are.
- How to select appropriate wordlists.
- Common wordlist categories.
- File-based input.
- Standard input.
- Generated input.
- Multiple input sources.
- Input quality and efficiency.

Understanding input sources will help you design more effective fuzzing operations.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official README](https://github.com/ffuf/ffuf/blob/master/README.md)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [RFC 3986 — Uniform Resource Identifier (URI): Generic Syntax](https://www.rfc-editor.org/rfc/rfc3986)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>