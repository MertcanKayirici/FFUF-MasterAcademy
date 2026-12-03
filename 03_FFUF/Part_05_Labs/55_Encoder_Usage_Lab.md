# 55 - Encoder Usage Lab

> **FFUF Master Academy — Part 05: Practical Labs**

## 1. Introduction

FFUF supports payload encoding through its `-enc` option.

Encoding allows you to transform wordlist values before they are inserted into HTTP requests.

For example, a wordlist may contain:

```text
admin user test
```

Instead of sending these values directly, you can encode them using:

- URL encoding.
- Base64 encoding.
- Hex encoding.
- JSON escaping.
- XML escaping.
- Unicode encoding.
- Hash transformations.

FFUF integrates the `pencode` library to provide these transformations.

In this lesson, you will learn how to:

- Understand payload encoding.
- Use the `-enc` option.
- Apply individual encoders.
- Build encoding chains.
- Encode multiple keywords independently.
- Compare encoded and unencoded requests.
- Analyze encoding behavior.
- Understand the limitations of encoding.

All exercises use controlled local examples. Only perform fuzzing against systems you own or have explicit authorization to test.

## 2. Understanding Payload Encoding

Consider this input:

```text
hello world
```

When inserted directly into a URL, certain characters may require encoding.

URL encoding transforms characters into a representation suitable for URL transmission.

For example:

```text
hello world
```

Becomes:

```text
hello%20world
```

Another example is Base64 encoding.

```text
admin
```

Becomes:

```text
YWRtaW4=
```

The original wordlist remains unchanged. FFUF transforms the input during request generation.

Conceptual workflow:

```text
Wordlist
   |
   v
Original Payload
   |
   v
Encoder
   |
   v
Encoded Payload
   |
   v
HTTP Request
   |
   v
Target Application
```

Encoding changes the representation of a value, not necessarily its meaning.

## 3. Understanding the `-enc` Option

FFUF uses:

```text
-enc
```

The general syntax is:

```text
-enc 'KEYWORD:encoder'
```

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/query-values.txt \
  -enc 'FUZZ:urlencode'
```

In this example:

- `FUZZ` identifies the input position.
- `urlencode` identifies the transformation.
- Each wordlist entry is encoded before being inserted into the request.

The keyword must correspond to the keyword used in the request and input definition.

## 4. Preparing the Lab

Create a dedicated wordlist:

```text
wordlists/encoder-values.txt
```

Contents:

```text
admin
hello world
test@example.com
user+admin
search/value
```

These values contain different characters that are useful for observing encoding behavior.

You can also inspect individual transformations using Python.

Example:

```bash
python -c "import urllib.parse; print(urllib.parse.quote('hello world', safe=''))"
```

Expected output:

```text
hello%20world
```

For Base64:

```bash
python -c "import base64; print(base64.b64encode(b'admin').decode())"
```

Expected output:

```text
YWRtaW4=
```

These commands help you understand the transformation before using FFUF.

## 5. URL Encoding

URL encoding transforms reserved or otherwise significant characters into percent-encoded representations.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/encoder-values.txt \
  -enc 'FUZZ:urlencode'
```

The `urlencode` encoder handles characters that normally require URL encoding.

### 5.1 URL Encode All Characters

FFUF also supports:

```text
urlencodeall
```

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/encoder-values.txt \
  -enc 'FUZZ:urlencodeall'
```

The difference:

| Encoder | Behavior |
|---|---|
| `urlencode` | Encodes characters that require URL encoding |
| `urlencodeall` | Encodes every character |

This distinction matters when testing how an application handles different representations of input.

## 6. Base64 Encoding

Base64 transforms binary data into a printable text representation.

FFUF supports:

```text
b64encode
```

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/encoder-values.txt \
  -enc 'FUZZ:b64encode'
```

For an input value:

```text
admin
```

The encoded representation is:

```text
YWRtaW4=
```

Base64 is commonly used in applications for data representation and transmission.

However, Base64 is not encryption. It does not provide confidentiality or authentication.

## 7. Hex Encoding

Hex encoding represents bytes using hexadecimal characters.

FFUF supports:

```text
hexencode
```

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/encoder-values.txt \
  -enc 'FUZZ:hexencode'
```

For example:

```text
admin
```

Becomes:

```text
61646d696e
```

Hex encoding is useful when an application expects hexadecimal representations of input values.

## 8. JSON Escaping

JSON strings have special character requirements.

FFUF supports:

```text
jsonescape
```

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/search \
  -w wordlists/encoder-values.txt \
  -H "Content-Type: application/json" \
  -d '{"query":"FUZZ"}' \
  -enc 'FUZZ:jsonescape'
```

JSON escaping transforms characters that require escaping inside a JSON string.

For example, a quotation mark must be represented correctly inside a JSON string.

**Important:** JSON escaping does not automatically construct a valid JSON document. The surrounding request template must still be valid.

## 9. XML Escaping

XML uses special characters that have structural meaning.

FFUF supports:

```text
xmlescape
```

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/encoder-values.txt \
  -enc 'FUZZ:xmlescape'
```

XML escaping transforms characters such as:

- `&`
- `<`
- `>`
- `"`

The exact output depends on the input.

XML escaping is useful when testing applications that process XML-based input.

## 10. Unicode and UTF-16 Encoders

FFUF provides several Unicode-related transformations.

| Encoder | Purpose |
|---|---|
| `unicodeencodeall` | Unicode-escapes all characters |
| `utf16` | Encodes input as UTF-16 little-endian |
| `utf16be` | Encodes input as UTF-16 big-endian |

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/encoder-values.txt \
  -enc 'FUZZ:unicodeencodeall'
```

UTF-16 little-endian:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/encoder-values.txt \
  -enc 'FUZZ:utf16'
```

UTF-16 big-endian:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/encoder-values.txt \
  -enc 'FUZZ:utf16be'
```

These transformations can produce representations that differ significantly from the original input.

Do not assume that every application accepts every character encoding.

## 11. Lowercase and Uppercase Transformations

FFUF also supports:

```text
lower
upper
```

These transformations change the letter case of the input.

Lowercase example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/encoder-values.txt \
  -enc 'FUZZ:lower'
```

Uppercase example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/encoder-values.txt \
  -enc 'FUZZ:upper'
```

This is useful when testing whether an application treats input values as case-sensitive or case-insensitive.

## 12. Hash Transformations

FFUF supports several hash transformations.

| Encoder | Algorithm |
|---|---|
| `md5` | MD5 |
| `sha1` | SHA-1 |
| `sha224` | SHA-224 |
| `sha256` | SHA-256 |
| `sha384` | SHA-384 |
| `sha512` | SHA-512 |

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/encoder-values.txt \
  -enc 'FUZZ:sha256'
```

Each input is transformed into its SHA-256 digest.

Hash transformations are not reversible encoding operations.

Also, a plain hash is not automatically a secure password-storage mechanism. Password storage requires appropriate password-hashing algorithms and parameters.

## 13. Understanding Encoding Chains

FFUF allows multiple encoders to be applied sequentially.

This is called an encoding chain.

General syntax:

```text
-enc 'KEYWORD:encoder1 encoder2 encoder3'
```

Each encoder is applied to the output of the previous encoder.

For example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/encoder-values.txt \
  -enc 'FUZZ:b64encode urlencode'
```

Execution order:

```text
Original Input
      |
      v
Base64 Encoding
      |
      v
URL Encoding
      |
      v
Final Request Value
```

The order matters.

These two chains are not equivalent:

```text
b64encode urlencode
```

```text
urlencode b64encode
```

The first chain performs Base64 encoding before URL encoding.

The second performs URL encoding before Base64 encoding.

Always consider the expected input format of the application.

## 14. Encoding Different Keywords Independently

When multiple wordlists are used, different keywords can have different encoding configurations.

Example request:

```text
http://127.0.0.1:8000/search?user=USER&token=TOKEN
```

Command:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?user=USER&token=TOKEN" \
  -w wordlists/users.txt:USER \
  -w wordlists/tokens.txt:TOKEN \
  -enc 'USER:urlencode,TOKEN:b64encode'
```

Here:

- `USER` receives URL encoding.
- `TOKEN` receives Base64 encoding.

Multiple encoding groups are separated by commas.

This allows different input positions to use different transformations.

## 15. Understanding Decoders

The `pencode` ecosystem also provides decoding operations.

Examples include:

| Decoder | Purpose |
|---|---|
| `b64decode` | Base64 decoding |
| `hexdecode` | Hex decoding |
| `jsonunescape` | JSON unescaping |
| `xmlunescape` | XML unescaping |
| `urldecode` | URL decoding |
| `unicodedecode` | Unicode decoding |

These operations can be useful when working with encoded data and understanding transformation chains.

However, FFUF's `-enc` option is intended for transforming input values before sending requests.

Do not confuse an encoder used during request generation with decoding performed during response analysis.

## 16. Comparing Encoded and Unencoded Requests

To understand the effect of encoding, compare two scans.

### Original Input

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/encoder-values.txt
```

### URL-Encoded Input

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/encoder-values.txt \
  -enc 'FUZZ:urlencode'
```

Compare:

- Generated request values.
- HTTP status codes.
- Response sizes.
- Response bodies.
- Redirect behavior.
- Error messages.

The academy `/search` route does not meaningfully validate query parameter values.

Therefore, identical responses are expected.

This exercise demonstrates request construction and encoding behavior, not application-level validation.

## 17. Understanding Encoding Limitations

Encoding does not guarantee that an application will accept a payload.

Several factors affect the result:

- The application may decode the input automatically.
- The server may reject invalid representations.
- The framework may normalize characters.
- The request context may require a different encoding.
- The application may validate the decoded value.
- Multiple decoding stages may produce unexpected results.

Encoding is not equivalent to bypassing security controls.

A secure application should validate input according to its intended data format and context.

## 18. Practical Lab Exercises

### Exercise 1 — Prepare an Encoder Wordlist

Create:

```text
wordlists/encoder-values.txt
```

Add:

```text
admin
hello world
test@example.com
user+admin
search/value
```

### Exercise 2 — Run URL Encoding

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/encoder-values.txt \
  -enc 'FUZZ:urlencode'
```

Record the encoding configuration.

### Exercise 3 — Compare URL Encoding Modes

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/encoder-values.txt \
  -enc 'FUZZ:urlencodeall'
```

Compare the transformation behavior with `urlencode`.

### Exercise 4 — Run Base64 Encoding

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/encoder-values.txt \
  -enc 'FUZZ:b64encode'
```

Select one input and calculate its Base64 representation independently.

### Exercise 5 — Run Hex Encoding

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/encoder-values.txt \
  -enc 'FUZZ:hexencode'
```

Compare the output representation with the original input.

### Exercise 6 — Build an Encoding Chain

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/encoder-values.txt \
  -enc 'FUZZ:b64encode urlencode'
```

Explain the execution order.

### Exercise 7 — Reverse the Encoding Order

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/encoder-values.txt \
  -enc 'FUZZ:urlencode b64encode'
```

Compare the conceptual transformation order with Exercise 6.

### Exercise 8 — Encode Multiple Keywords

Create two wordlists:

```text
wordlists/users.txt
wordlists/tokens.txt
```

Use this request:

```text
http://127.0.0.1:8000/search?user=USER&token=TOKEN
```

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?user=USER&token=TOKEN" \
  -w wordlists/users.txt:USER \
  -w wordlists/tokens.txt:TOKEN \
  -enc 'USER:urlencode,TOKEN:b64encode'
```

Identify which encoder applies to each keyword.

### Exercise 9 — Test Hash Transformations

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/encoder-values.txt \
  -enc 'FUZZ:sha256'
```

Explain why the output cannot be treated as reversible encoding.

### Exercise 10 — Verify Available Encoders

Run:

```bash
ffuf -h
```

Inspect the encoder option and compare the available functionality with the official FFUF encoder documentation.

## 19. Lab Report

Create:

```text
reports/encoder-usage-lab.md
```

Use this template:

```markdown
# Encoder Usage Lab Report

## 1. Environment
- Target:
- FFUF version:
- Operating system:

## 2. Wordlist
- File:
- Number of entries:
- Example input:

## 3. Individual Encoders
- URL encoding:
- URL encode all:
- Base64:
- Hex:
- JSON escaping:
- XML escaping:

## 4. Character Transformations
- Unicode:
- UTF-16:
- Lowercase:
- Uppercase:

## 5. Hash Transformations
- MD5:
- SHA-1:
- SHA-256:

## 6. Encoding Chains
- Chain 1:
- Chain 2:
- Execution order:
- Output comparison:

## 7. Multiple Keywords
- Keyword 1:
- Keyword 2:
- Encoder configuration:

## 8. Response Analysis
- Status codes:
- Response sizes:
- Response differences:
- Baseline comparison:

## 9. Observations
- Which encoders were tested?
- Which transformations changed the representation?
- Did encoding affect application responses?

## 10. Conclusion
- What is the purpose of payload encoding?
- How do encoding chains work?
- Why does execution order matter?
```

## 20. Common Mistakes

### Mistake 1 — Using the Wrong Keyword

The keyword in the `-enc` configuration must correspond to an active input keyword.

### Mistake 2 — Incorrect Encoding Chain Order

Encoders execute from left to right.

Changing their order can produce a different result.

### Mistake 3 — Confusing Encoding With Encryption

Base64 and URL encoding do not provide confidentiality.

### Mistake 4 — Assuming Encoding Guarantees Acceptance

An application may reject or normalize encoded input.

### Mistake 5 — Ignoring Request Context

URL, JSON, XML, and other contexts have different formatting requirements.

### Mistake 6 — Applying the Same Encoder to Every Keyword

Different input positions may require different transformations.

### Mistake 7 — Confusing Hashing With Reversible Encoding

Hash transformations produce digests, not reversible representations.

### Mistake 8 — Assuming Identical Responses Mean Encoding Failed

The academy server does not validate the tested values. Identical responses are expected.

## 21. Knowledge Check

1. What does the `-enc` option do?
2. What is the general syntax for configuring an encoder?
3. What is the difference between `urlencode` and `urlencodeall`?
4. How does Base64 encoding work at a high level?
5. What is the purpose of hex encoding?
6. What does `jsonescape` transform?
7. What is the difference between `utf16` and `utf16be`?
8. What is an encoding chain?
9. In which order are chained encoders executed?
10. How can different keywords use different encoders?
11. What is the difference between hashing and reversible encoding?
12. Why does encoding not guarantee application acceptance?

## 22. Key Takeaways

- FFUF supports payload transformations through `-enc`.
- Encoder configurations use the `KEYWORD:encoder` format.
- URL encoding transforms characters for URL representation.
- Base64 and hexadecimal provide alternative representations.
- JSON and XML escaping handle context-specific characters.
- Unicode and UTF-16 provide additional character representations.
- Lowercase and uppercase transformations change letter case.
- Hash transformations produce digests.
- Encoding chains execute from left to right.
- Different keywords can use independent encoder configurations.
- Encoding does not provide encryption or guarantee application acceptance.
- Always compare results against a known baseline.

## 23. References

- [FFUF Official Documentation — Encoders](https://github.com/ffuf/ffuf/wiki/Encoders)
- [FFUF Project Repository](https://github.com/ffuf/ffuf)
- [Pencode Project Repository](https://github.com/ffuf/pencode)

## 24. Next Lesson

**56 - Custom Input Lab**

In the next lesson, you will practice generating FFUF input dynamically.

You will learn how to:

- Use `-input-cmd`.
- Configure `-input-num`.
- Understand the `FFUF_NUM` environment variable.
- Generate inputs from external commands.
- Use custom input providers.
- Analyze dynamically generated payloads.

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>