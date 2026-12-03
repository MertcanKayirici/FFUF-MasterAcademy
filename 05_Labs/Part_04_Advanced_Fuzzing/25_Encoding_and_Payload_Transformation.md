# Lab 25 — Encoding and Payload Transformation

## 1. Lab Overview

In this lab, you will learn how to transform fuzzing payloads before FFUF sends them to a target application.

Sometimes the raw value in a wordlist is not the value that an application expects to receive.

For example:

- A URL parameter may require URL encoding.
- An API may expect Base64-encoded input.
- A JSON request body may require escaped characters.
- An application may compare hexadecimal representations.
- An assessment may require multiple transformations in sequence.

FFUF supports payload transformation through its `-enc` option.

This allows you to keep wordlists readable while transforming their values during request generation.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand payload encoding and transformation.
- Explain the difference between encoding and encryption.
- Use the `-enc` option.
- Apply URL encoding.
- Apply Base64 and hexadecimal encoding.
- Use JSON and XML escaping.
- Apply multiple encoders in sequence.
- Assign different encoders to different keywords.
- Understand how encoding affects HTTP requests.
- Inspect transformed payloads.
- Save and document fuzzing results.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| Main option | `-enc` |
| Main keyword | `FUZZ` |
| Input source | Wordlists |
| Target type | Local training application |

**Authorization requirement:** Perform payload transformation and fuzzing only against systems you own or have explicit permission to assess.

---

## 2. Understanding Payload Encoding

Encoding transforms data into another representation.

Consider the following input:

```text
hello world
```

Depending on the required encoding, it can be represented differently.

| Transformation | Example Output |
|---|---|
| Raw | `hello world` |
| URL encoding | `hello%20world` |
| Base64 | `aGVsbG8gd29ybGQ=` |
| Hexadecimal | `68656c6c6f20776f726c64` |

The original information can generally be recovered using the corresponding decoding operation.

### Encoding vs Encryption vs Hashing

These concepts are different.

| Concept | Purpose | Reversible? |
|---|---|---|
| Encoding | Changes data representation | Usually yes |
| Encryption | Protects information using cryptographic keys | Yes, with the appropriate key |
| Hashing | Produces a digest of input data | Not designed to be reversible |

For example:

- Base64 is an encoding.
- AES is an encryption algorithm.
- SHA-256 is a cryptographic hash function.

### Why Does Encoding Matter in Fuzzing?

Applications may interpret input differently depending on how it is represented.

For example, a server may receive:

```text
search=hello%20world
```

and decode the parameter into:

```text
hello world
```

Understanding these transformations helps you test how an application handles different input representations.

---

## 3. Understanding FFUF's `-enc` Option

FFUF provides the `-enc` option to apply encoders to fuzzing keywords.

General syntax:

```bash
-enc 'KEYWORD:encoder'
```

Example:

```bash
ffuf \
  -w wordlists/values.txt \
  -u http://127.0.0.1:8000/search?q=FUZZ \
  -enc 'FUZZ:urlencode'
```

### Command Breakdown

| Component | Description |
|---|---|
| `-w` | Loads the input wordlist. |
| `-u` | Defines the target URL. |
| `FUZZ` | Marks the fuzzing position. |
| `-enc` | Applies a transformation to a keyword. |
| `FUZZ:urlencode` | URL-encodes the FUZZ payload. |

### Important Concept

FFUF applies the transformation when preparing the request.

Your original wordlist remains unchanged.

For example, the wordlist can contain:

```text
hello world
admin panel
test/value
```

FFUF transforms each entry when it is used in the request.

This keeps the input source clean and reusable.

---

## 4. URL Encoding

URL encoding represents characters using percent-encoded values.

It is commonly used when sending special characters in URLs and query parameters.

Consider:

```text
hello world
```

URL-encoded:

```text
hello%20world
```

### Using `urlencode`

Run:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -enc 'FUZZ:urlencode' \
  -mc all
```

### Understanding the Transformation

| Original Input | URL-Encoded Representation |
|---|---|
| `hello world` | `hello%20world` |
| `admin panel` | `admin%20panel` |
| `test/value` | `test%2Fvalue` |

The exact treatment of some characters depends on the encoder's rules.

### URL Encoding All Characters

FFUF also supports:

```text
urlencodeall
```

This encoder applies percent encoding to every character rather than only characters that normally require it.

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -enc 'FUZZ:urlencodeall' \
  -mc all
```

### Difference

| Encoder | Behavior |
|---|---|
| `urlencode` | Encodes characters that require URL encoding. |
| `urlencodeall` | Encodes every character. |

Use the encoder that matches the representation you want to test.

---

## 5. Base64 Encoding

Base64 converts binary data into a textual representation using a set of 64 characters.

It is commonly used when an application expects Base64-encoded values.

Example:

```text
admin
```

Base64:

```text
YWRtaW4=
```

### Using `b64encode`

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -enc 'FUZZ:b64encode' \
  -mc all
```

### Example Transformation

| Original Input | Base64 |
|---|---|
| `admin` | `YWRtaW4=` |
| `test` | `dGVzdA==` |
| `hello` | `aGVsbG8=` |

### Base64 Decoding

FFUF's encoder library also provides:

```text
b64decode
```

This is a decoding operation, not an encoding operation.

For example:

```text
YWRtaW4=
```

decoded from Base64 becomes:

```text
admin
```

**Important:** Base64 is not encryption. It does not provide confidentiality or protect sensitive data.

---

## 6. Hexadecimal Encoding

Hexadecimal encoding represents data using hexadecimal characters.

Each byte is represented by two hexadecimal digits.

Example:

```text
admin
```

Hexadecimal:

```text
61646d696e
```

### Using `hexencode`

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -enc 'FUZZ:hexencode' \
  -mc all
```

### Example Transformation

| Original Input | Hexadecimal |
|---|---|
| `admin` | `61646d696e` |
| `test` | `74657374` |
| `hello` | `68656c6c6f` |

### Hexadecimal Decoding

The corresponding decoder is:

```text
hexdecode
```

This converts hexadecimal representations back into their original data.

---

## 7. JSON and XML Escaping

Applications frequently accept structured data.

When fuzzing JSON or XML request bodies, special characters may need to be escaped.

FFUF provides the following encoders:

| Encoder | Purpose |
|---|---|
| `jsonescape` | Escapes characters for JSON string content. |
| `jsonunescape` | Reverses JSON escaping. |
| `xmlescape` | Escapes XML-sensitive characters. |
| `xmlunescape` | Reverses XML escaping. |

### JSON Escaping Example

Suppose the original input is:

```text
hello "world"
```

The quotation marks need to be escaped when placed inside a JSON string.

A JSON-escaped representation is:

```text
hello \"world\"
```

Run:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"FUZZ"}' \
  -enc 'FUZZ:jsonescape' \
  -mc all
```

### XML Escaping Example

Consider:

```text
A & B
```

An XML-escaped representation is:

```text
A &amp; B
```

Run:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/search?q=FUZZ \
  -enc 'FUZZ:xmlescape' \
  -mc all
```

### Important

Escaping a value does not automatically construct a complete valid JSON or XML document.

You must still ensure that the surrounding request structure is correct.

---

## 8. Understanding Encoder Chains

FFUF allows multiple encoders to be applied sequentially.

General syntax:

```bash
-enc 'KEYWORD:encoder1 encoder2 encoder3'
```

Encoders are applied from left to right.

Consider:

```text
admin
```

First, Base64 encoding:

```text
YWRtaW4=
```

Then, URL encoding:

```text
YWRtaW4%3D
```

### Base64 Followed by URL Encoding

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -enc 'FUZZ:b64encode urlencode' \
  -mc all
```

### Transformation Order

```text
Original input
      |
      v
Base64 encoding
      |
      v
URL encoding
      |
      v
Final request value
```

### Why Does Order Matter?

Encoding operations are not always interchangeable.

For example:

```text
b64encode urlencode
```

is not equivalent to:

```text
urlencode b64encode
```

The first operation changes the input received by the second operation.

Always choose the transformation order deliberately.

---

## 9. Applying Different Encoders to Different Keywords

FFUF can use multiple wordlists with different keywords.

Each keyword can have its own encoder configuration.

Example wordlists:

```text
wordlists/
├── auth-usernames.txt
└── auth-passwords.txt
```

Example request:

```text
username=USER
password=PASS
```

Run:

```bash
ffuf \
  -w wordlists/auth-usernames.txt:USER \
  -w wordlists/auth-passwords.txt:PASS \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=USER&password=PASS" \
  -enc 'USER:urlencode,PASS:b64encode' \
  -mode clusterbomb \
  -mc all
```

### Understanding the Configuration

| Keyword | Input Source | Encoder |
|---|---|---|
| `USER` | `auth-usernames.txt` | `urlencode` |
| `PASS` | `auth-passwords.txt` | `b64encode` |

### Important Syntax

Different encoder groups are separated by commas.

Within one group, multiple encoders are separated by spaces.

Example:

```bash
-enc 'USER:urlencode b64encode,PASS:hexencode'
```

This means:

- Encode `USER` using URL encoding, then Base64.
- Encode `PASS` using hexadecimal encoding.

### Important Limitation

The local `/login` endpoint does not implement a complete authentication system.

This exercise demonstrates keyword-specific payload transformation and request construction. It does not test real authentication behavior.

---

## 10. Understanding the Available Encoders

FFUF integrates the `pencode` library for payload transformation.

The documented encoder set includes:

### Encoders

| Encoder | Description |
|---|---|
| `b64encode` | Base64 encoding. |
| `hexencode` | Hexadecimal encoding. |
| `jsonescape` | JSON string escaping. |
| `xmlescape` | XML escaping. |
| `urlencode` | URL encoding of characters that require it. |
| `urlencodeall` | URL encoding of all characters. |
| `unicodeencodeall` | Unicode escape encoding for all characters. |
| `utf16` | UTF-16 little-endian transformation. |
| `utf16be` | UTF-16 big-endian transformation. |
| `lower` | Converts input to lowercase. |
| `upper` | Converts input to uppercase. |

### Decoders

| Decoder | Description |
|---|---|
| `b64decode` | Base64 decoding. |
| `hexdecode` | Hexadecimal decoding. |
| `jsonunescape` | Reverses JSON escaping. |
| `xmlunescape` | Reverses XML escaping. |
| `urldecode` | URL decoding. |
| `unicodedecode` | Unicode escape decoding. |

### Hashes

| Encoder | Description |
|---|---|
| `md5` | MD5 digest. |
| `sha1` | SHA-1 digest. |
| `sha224` | SHA-224 digest. |
| `sha256` | SHA-256 digest. |
| `sha384` | SHA-384 digest. |
| `sha512` | SHA-512 digest. |

### Important Distinction

Hash functions are not reversible encodings.

For example:

```text
admin
```

can be transformed into a SHA-256 digest.

The original text cannot be directly recovered from that digest.

Use hash transformations only when the application or test scenario expects a hash representation.

---

## 11. Testing Case Transformations

FFUF also supports case transformations.

### Lowercase

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -enc 'FUZZ:lower' \
  -mc all
```

### Uppercase

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -enc 'FUZZ:upper' \
  -mc all
```

### Why Is This Useful?

Applications may handle case differently.

For example:

```text
Admin
ADMIN
admin
```

may be interpreted differently by a case-sensitive application.

Case transformations let you test these representations without maintaining separate wordlists.

---

## 12. Inspecting Payload Transformations

Before running a large scan, inspect the transformation itself.

You can use the standalone `pencode` utility for this purpose.

### Installation

If you have Go installed:

```bash
go install github.com/ffuf/pencode/cmd/pencode@latest
```

Verify the installation:

```bash
pencode
```

### Test URL Encoding

```bash
echo -n "hello world" | pencode urlencode
```

### Test Base64 Encoding

```bash
echo -n "admin" | pencode b64encode
```

### Test an Encoder Chain

```bash
echo -n "admin" | pencode b64encode urlencode
```

### Test Hexadecimal Encoding

```bash
echo -n "admin" | pencode hexencode
```

### Why Inspect First?

Testing the transformation independently helps you:

- Confirm the expected output.
- Detect incorrect encoder order.
- Identify unsupported encoder names.
- Avoid sending unexpected payloads.
- Understand what the target actually receives.

The standalone `pencode` utility is useful for learning and validating transformations. FFUF performs its own request-time encoding when `-enc` is used.

---

## 13. Common Mistakes

| Mistake | Why It Is a Problem | Recommended Action |
|---|---|---|
| Confusing encoding with encryption | They serve different purposes. | Understand the transformation type. |
| Forgetting the keyword name | FFUF cannot apply the encoder to the intended input. | Use the correct keyword. |
| Using an unsupported encoder | FFUF reports an error instead of silently using the raw input. | Check the documented encoder list. |
| Reversing encoder order | The final payload may be different. | Apply transformations in the intended sequence. |
| Forgetting commas between keyword groups | Different keyword configurations may not be parsed as intended. | Separate groups with commas. |
| Assuming Base64 protects sensitive data | Base64 is not encryption. | Treat it as a representation change. |
| Assuming JSON escaping builds valid JSON | Escaping one value does not validate the entire request. | Inspect the complete request body. |
| Encoding an already encoded value | The server may receive an unexpected representation. | Understand the application's decoding behavior. |
| Ignoring character encoding | UTF-8 and UTF-16 representations differ. | Select the correct transformation. |
| Trusting status codes alone | A response does not prove that the application interpreted the payload as intended. | Verify the request and response manually. |

---

## 14. Practical Exercises

Complete these exercises using the local training environment.

### Exercise 1 — Prepare a Wordlist

Inspect:

```text
wordlists/query-values.txt
```

Add several test values containing:

- Spaces.
- Slashes.
- Special characters.
- Uppercase letters.
- Lowercase letters.

Tasks:

- Record the original values.
- Identify which characters may require encoding.
- Explain why keeping the original wordlist readable is useful.

### Exercise 2 — URL Encoding

Run:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -enc 'FUZZ:urlencode' \
  -mc all
```

Tasks:

- Explain what `urlencode` does.
- Identify values containing special characters.
- Compare the original and encoded representations.

### Exercise 3 — URL Encode All Characters

Run:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -enc 'FUZZ:urlencodeall' \
  -mc all
```

Tasks:

- Compare the behavior with `urlencode`.
- Explain why encoding every character produces a different representation.
- Record the differences.

### Exercise 4 — Base64 Encoding

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -enc 'FUZZ:b64encode' \
  -mc all
```

Tasks:

- Explain Base64 encoding.
- Record several transformed values.
- Explain why Base64 is not encryption.

### Exercise 5 — Hexadecimal Encoding

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -enc 'FUZZ:hexencode' \
  -mc all
```

Tasks:

- Explain hexadecimal representation.
- Compare the transformed values with Base64.
- Identify the difference between the two encodings.

### Exercise 6 — Create an Encoder Chain

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -enc 'FUZZ:b64encode urlencode' \
  -mc all
```

Tasks:

- Identify the first transformation.
- Identify the second transformation.
- Explain why encoder order matters.
- Record the final representation of one input.

### Exercise 7 — Test JSON Escaping

Run:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"FUZZ"}' \
  -enc 'FUZZ:jsonescape' \
  -mc all
```

Tasks:

- Explain the purpose of JSON escaping.
- Identify characters that need escaping inside JSON strings.
- Inspect the request construction.
- Explain why a successful HTTP response does not prove JSON processing.

### Exercise 8 — Apply Different Encoders to Different Keywords

Use two wordlists:

```text
wordlists/auth-usernames.txt
wordlists/auth-passwords.txt
```

Run:

```bash
ffuf \
  -w wordlists/auth-usernames.txt:USER \
  -w wordlists/auth-passwords.txt:PASS \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=USER&password=PASS" \
  -enc 'USER:urlencode,PASS:b64encode' \
  -mode clusterbomb \
  -mc all
```

Tasks:

- Identify both custom keywords.
- Explain which encoder applies to each keyword.
- Explain why encoder groups are separated by commas.
- Calculate the expected Clusterbomb combination count.
- Document the local authentication limitation.

### Exercise 9 — Test Case Transformations

Run separate scans using:

```bash
-enc 'FUZZ:lower'
```

and:

```bash
-enc 'FUZZ:upper'
```

Tasks:

- Compare the transformed values.
- Explain how case sensitivity can affect applications.
- Record any differences in response behavior.

### Exercise 10 — Inspect Transformations with Pencode

Install or verify the standalone `pencode` utility.

Run:

```bash
echo -n "admin" | pencode b64encode
```

Then:

```bash
echo -n "admin" | pencode b64encode urlencode
```

Tasks:

- Compare the output with FFUF's `-enc` behavior.
- Explain how the encoder chain is applied.
- Document the transformation order.

---

## 15. Knowledge Check

Answer these questions before continuing.

**Q1.** What is payload encoding?

**Q2.** What is the difference between encoding and encryption?

**Q3.** What does the `-enc` option do?

**Q4.** Does FFUF modify the original wordlist when applying an encoder?

**Q5.** What is the difference between `urlencode` and `urlencodeall`?

**Q6.** What is Base64 encoding?

**Q7.** Why is Base64 not encryption?

**Q8.** What is hexadecimal encoding?

**Q9.** What does `jsonescape` do?

**Q10.** How does an encoder chain work?

**Q11.** In which order are chained encoders applied?

**Q12.** How can you assign different encoders to different keywords?

**Q13.** What is the purpose of the `pencode` utility?

**Q14.** Why should you inspect transformed payloads before a large scan?

**Q15.** Why does an HTTP 200 response not prove that a transformed payload was processed correctly?

---

## 16. Completion Checklist

- [ ] Understood payload encoding.
- [ ] Distinguished encoding, encryption, and hashing.
- [ ] Used the `-enc` option.
- [ ] Applied URL encoding.
- [ ] Applied URL encoding to all characters.
- [ ] Applied Base64 encoding.
- [ ] Applied hexadecimal encoding.
- [ ] Tested JSON escaping.
- [ ] Tested XML escaping.
- [ ] Created an encoder chain.
- [ ] Applied different encoders to different keywords.
- [ ] Tested lowercase and uppercase transformations.
- [ ] Inspected transformations using `pencode`.
- [ ] Verified transformed request values.
- [ ] Documented response observations.
- [ ] Completed practical exercises.
- [ ] Completed the knowledge check.

---

## 17. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 10 | GET Parameter Discovery | Uses query parameter fuzzing. |
| Lab 14 | POST Body Fuzzing | Explores request body construction. |
| Lab 15 | JSON Request Fuzzing | Introduces JSON payload handling. |
| Lab 18 | Multiple Wordlist Fuzzing | Uses multiple input sources. |
| Lab 21 | Sniper Operations | Tests multiple input positions independently. |
| Lab 26 | Custom Input Sources | Explores alternative payload sources. |

---

## 18. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki — Encoders](https://github.com/ffuf/ffuf/wiki/Encoders)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [Pencode GitHub Repository](https://github.com/ffuf/pencode)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 25 — Encoding and Payload Transformation<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>