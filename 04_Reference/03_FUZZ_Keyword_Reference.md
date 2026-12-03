# FUZZ Keyword Reference

## Overview

The `FUZZ` keyword is the default payload placeholder used by FFUF.

It identifies where input values from a wordlist or input provider should be inserted into an HTTP request.

FFUF replaces the keyword with individual payloads during execution, allowing the same request template to be tested with multiple inputs.

This document explains keyword placement, custom keywords, multiple input sources, and practical usage patterns.

---

## 1. Understanding the FUZZ Keyword

The default keyword is:

```text
FUZZ
```

When FFUF encounters this keyword in a supported request component, it replaces it with values from the configured input source.

### Basic Example

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w directories.txt
```

If the wordlist contains:

```text
admin
dashboard
api
login
```

FFUF generates requests equivalent to:

```http
GET /admin HTTP/1.1
GET /dashboard HTTP/1.1
GET /api HTTP/1.1
GET /login HTTP/1.1
```

Each wordlist entry produces a separate request.

### Keyword Replacement Workflow

```text
Wordlist
   |
   v
Input Provider
   |
   v
Payload Selection
   |
   v
FUZZ Keyword Replacement
   |
   v
HTTP Request Construction
   |
   v
Request Execution
   |
   v
Response Analysis
```

The keyword acts as a connection between the input source and the request template.

---

## 2. Keyword Placement

The `FUZZ` keyword can be placed in different parts of an HTTP request.

The location determines which request component receives the payload.

### 2.1 URL Path

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w directories.txt
```

Example request:

```http
GET /admin HTTP/1.1
```

Useful for:

- Directory discovery
- File discovery
- Endpoint enumeration
- Resource discovery

### 2.2 URL Parameter Value

```bash
ffuf -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w values.txt
```

Example request:

```http
GET /search?q=admin HTTP/1.1
```

Useful for:

- Search parameter testing
- Input value discovery
- Parameter behavior analysis

### 2.3 HTTP Header Value

```bash
ffuf -u http://127.0.0.1:8000/ \
  -H "User-Agent: FUZZ" \
  -w user-agents.txt
```

Example request:

```http
GET / HTTP/1.1
User-Agent: Mozilla/5.0
```

Useful for:

- Header value testing
- Header-dependent application behavior
- Request variation analysis

### 2.4 HTTP Header Name

```bash
ffuf -u http://127.0.0.1:8000/ \
  -H "FUZZ: test" \
  -w headers.txt
```

Example request:

```http
GET / HTTP/1.1
X-Custom-Header: test
```

Useful for:

- Header name discovery
- Custom header behavior testing
- Header-based routing analysis

### 2.5 Cookie Value

```bash
ffuf -u http://127.0.0.1:8000/ \
  -b "session=FUZZ" \
  -w tokens.txt
```

Example request:

```http
GET / HTTP/1.1
Cookie: session=abc123
```

Useful for:

- Cookie value testing
- Session behavior analysis
- Application state testing

### 2.6 POST Request Body

```bash
ffuf -u http://127.0.0.1:8000/login \
  -X POST \
  -d "username=FUZZ&password=test" \
  -w usernames.txt
```

Example request:

```http
POST /login HTTP/1.1
Content-Type: application/x-www-form-urlencoded

username=admin&password=test
```

Useful for:

- Form input testing
- POST parameter testing
- Application input behavior analysis

### 2.7 JSON Request Body

```bash
ffuf -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"FUZZ"}' \
  -w values.txt
```

Example request:

```http
POST /api/search HTTP/1.1
Content-Type: application/json

{"query":"admin"}
```

Useful for:

- JSON API testing
- Request field value testing
- API input behavior analysis

### 2.8 HTTP Method

```bash
ffuf -u http://127.0.0.1:8000/ \
  -X FUZZ \
  -w methods.txt
```

Example request:

```http
GET /
POST /
PUT /
DELETE /
```

Useful for:

- HTTP method discovery
- Method handling analysis
- Endpoint behavior comparison

---

## 3. Custom Keywords

FFUF supports custom keyword names for wordlists.

This allows multiple input sources to be used in the same request without relying exclusively on the default `FUZZ` keyword.

### Syntax

```bash
-w wordlist.txt:KEYWORD
```

The keyword after the colon identifies the payload insertion point.

### Example

```bash
ffuf -u http://127.0.0.1:8000/WORD \
  -w directories.txt:WORD
```

Here:

- `directories.txt` is the input source.
- `WORD` is the custom keyword.
- `/WORD` is the insertion point.

### Multiple Custom Keywords

```bash
ffuf -u "http://127.0.0.1:8000/USER/ROLE" \
  -w users.txt:USER \
  -w roles.txt:ROLE \
  -mode clusterbomb
```

This configuration uses two independent input sources.

The first wordlist replaces `USER`, while the second replaces `ROLE`.

---

## 4. Multiple Keyword Placement

The same keyword can appear more than once in a request.

When a wordlist is associated with that keyword, the same payload is inserted at every occurrence.

### Example

```bash
ffuf -u "http://127.0.0.1:8000/FUZZ/FUZZ" \
  -w directories.txt
```

For a payload of `admin`, the resulting path is:

```text
/admin/admin
```

Both occurrences receive the same input value.

### Different Keywords

Different input sources can be assigned different keywords.

```bash
ffuf -u "http://127.0.0.1:8000/USER?role=ROLE" \
  -w users.txt:USER \
  -w roles.txt:ROLE \
  -mode clusterbomb
```

Example combination:

```text
/admin?role=administrator
```

This provides independent control over different request components.

---

## 5. FUZZ Keyword and Multiple Wordlist Modes

The keyword placement determines where payloads are inserted. The selected mode determines how multiple wordlists are combined.

### Clusterbomb

```bash
ffuf -u "http://127.0.0.1:8000/USER/ROLE" \
  -w users.txt:USER \
  -w roles.txt:ROLE \
  -mode clusterbomb
```

Clusterbomb tests every combination of the supplied inputs.

If the first list contains 3 entries and the second contains 2 entries:

\[
3 \times 2 = 6
\]

Total combinations: 6.

### Pitchfork

```bash
ffuf -u "http://127.0.0.1:8000/USER/ROLE" \
  -w users.txt:USER \
  -w roles.txt:ROLE \
  -mode pitchfork
```

Pitchfork processes corresponding entries from each wordlist together.

For example:

| USER | ROLE |
|---|---|
| admin | administrator |
| guest | viewer |
| editor | editor |

### Sniper

```bash
ffuf -u "http://127.0.0.1:8000/search?user=admin&role=§FUZZ§" \
  -w values.txt \
  -mode sniper
```

Sniper tests marked positions individually while keeping the other request values unchanged.

The `§` markers identify the positions that should be tested.

Sniper has different keyword handling from clusterbomb and pitchfork; it does not use arbitrary custom wordlist keywords in the same way.

---

## 6. Keyword Naming Rules

When working with custom keywords, use clear and consistent names.

Recommended examples:

| Keyword | Intended Purpose |
|---|---|
| `FUZZ` | Default payload |
| `USER` | Username |
| `PASS` | Password |
| `DIR` | Directory name |
| `FILE` | File name |
| `EXT` | Extension |
| `PARAM` | Parameter name |
| `VALUE` | Parameter value |
| `HEADER` | Header name |
| `TOKEN` | Token value |
| `ENDPOINT` | API endpoint |

These names are examples of a naming convention, not special built-in FFUF keywords.

The corresponding wordlist must be explicitly associated with each custom keyword.

### Example

```bash
ffuf -u "http://127.0.0.1:8000/ENDPOINT?PARAM=VALUE" \
  -w endpoints.txt:ENDPOINT \
  -w parameters.txt:PARAM \
  -w values.txt:VALUE \
  -mode clusterbomb
```

---

## 7. Keyword Processing and Encoding

FFUF supports payload transformations through its encoder functionality.

The `-enc` option associates encoders with a keyword.

### URL Encoding

```bash
ffuf -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w payloads.txt \
  -enc FUZZ:urlencode
```

### Base64 Encoding

```bash
ffuf -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w payloads.txt \
  -enc FUZZ:b64encode
```

### Multiple Encoders

```bash
ffuf -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w payloads.txt \
  -enc FUZZ:urlencode b64encode
```

Encoders are applied in sequence.

Refer to [09 — Encoders Reference](09_Encoders_Reference.md) for supported encoders and additional examples.

---

## 8. Common Mistakes

### 8.1 Missing Keyword

Incorrect:

```bash
ffuf -u http://127.0.0.1:8000/admin \
  -w directories.txt
```

The URL contains no payload insertion point.

Correct:

```bash
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w directories.txt
```

### 8.2 Keyword Name Mismatch

Incorrect:

```bash
ffuf -u http://127.0.0.1:8000/USER \
  -w users.txt:USERNAME
```

The URL contains `USER`, but the wordlist is associated with `USERNAME`.

Correct:

```bash
ffuf -u http://127.0.0.1:8000/USERNAME \
  -w users.txt:USERNAME
```

### 8.3 Incorrect Wordlist Association

When using custom keywords, make sure each keyword is associated with the intended wordlist.

```bash
-w users.txt:USER
-w roles.txt:ROLE
```

### 8.4 Incorrect Assumptions About Multiple Occurrences

Repeated occurrences of the same keyword receive the same payload for that input.

If independent values are required, use separate keywords and input sources.

### 8.5 Confusing Keyword Placement with Fuzzing Mode

Keyword placement determines where payloads are inserted.

Fuzzing mode determines how multiple wordlists are combined.

These are separate configuration concepts.

---

## 9. Quick Reference

| Use Case | Example |
|---|---|
| URL path | `/FUZZ` |
| GET parameter | `?q=FUZZ` |
| Header value | `User-Agent: FUZZ` |
| Header name | `FUZZ: test` |
| Cookie value | `session=FUZZ` |
| POST body | `username=FUZZ` |
| JSON value | `{"query":"FUZZ"}` |
| HTTP method | `-X FUZZ` |
| Custom keyword | `-w list.txt:USER` |
| Multiple wordlists | `-w users.txt:USER -w roles.txt:ROLE` |
| Encoding | `-enc FUZZ:urlencode` |

---

## 10. Related References

- [01 — FFUF Commands](01_FFUF_Commands.md)
- [02 — FFUF CLI Flags](02_FFUF_CLI_Flags.md)
- [04 — Wordlist Reference](04_Wordlist_Reference.md)
- [05 — HTTP Methods Reference](05_HTTP_Methods_Reference.md)
- [08 — Fuzzing Modes Reference](08_Fuzzing_Modes_Reference.md)
- [09 — Encoders Reference](09_Encoders_Reference.md)
- [11 — Input Options Reference](11_Input_Options_Reference.md)
- [12 — Request Options Reference](12_Request_Options_Reference.md)

## Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Input Methods](https://github.com/ffuf/ffuf/wiki/Input-methods)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  FUZZ Keyword Reference
</p>