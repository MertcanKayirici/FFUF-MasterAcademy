# 24 - Encoders and Payload Transformation

> **FFUF Master Academy — Course 24**

## 1. Introduction

During fuzzing, the values provided by a wordlist are not always suitable for direct transmission.

A web application may expect input in a specific format, such as:

- URL-encoded values
- Base64-encoded strings
- Hexadecimal values
- JSON-escaped characters
- Hashed values

For example, a wordlist may contain:

```text
admin
user@example.com
hello world
```

However, the application may expect these values to be encoded before processing them.

FFUF provides the `-enc` option to transform payloads at request time.

This allows you to keep your original wordlists readable while sending transformed values to the target.

## 2. Understanding Payload Transformation

Payload transformation is the process of converting an input value into another representation before it is sent.

Consider the following example:

```text
Original Payload:
hello world

URL Encoded:
hello%20world

Base64 Encoded:
aGVsbG8gd29ybGQ=

Hex Encoded:
68656c6c6f20776f726c64
```

Each representation contains the same original text in a different format.

The transformation does not necessarily change the meaning of the original value. It changes how that value is represented.

### Why Is Transformation Useful?

Different applications process input differently.

For example:

| Application Requirement | Possible Transformation |
|---|---|
| URL parameter value | URL encoding |
| Base64 token | Base64 encoding |
| Hexadecimal identifier | Hex encoding |
| JSON string content | JSON escaping |
| Hashed input value | Hash transformation |

The correct transformation depends on the application's expected input format.

## 3. Understanding the `-enc` Option

FFUF uses the `-enc` option to apply encoders to fuzzing keywords.

The general syntax is:

```bash
-enc 'KEYWORD:encoder'
```

Where:

| Component | Description |
|---|---|
| `-enc` | Enables payload encoding |
| `KEYWORD` | The fuzzing keyword to transform |
| `encoder` | The transformation to apply |

### Basic Example

```bash
ffuf \
  -w wordlist.txt \
  -u 'http://127.0.0.1:8080/FUZZ' \
  -enc 'FUZZ:urlencode'
```

In this example:

1. FFUF reads values from `wordlist.txt`.
2. Each value is assigned to `FUZZ`.
3. The `urlencode` encoder transforms the value.
4. FFUF sends the transformed value in the request.

The original wordlist remains unchanged.

## 4. URL Encoding

URL encoding converts characters into a representation suitable for use in a URI.

Characters that have special meaning in URLs may need to be percent-encoded.

For example:

| Original Character | URL Encoded |
|---|---|
| Space | `%20` |
| `@` | `%40` |
| `#` | `%23` |
| `/` | `%2F` |
| `?` | `%3F` |
| `&` | `%26` |
| `=` | `%3D` |

### Using `urlencode`

```bash
ffuf \
  -w wordlist.txt \
  -u 'http://127.0.0.1:8080/search?q=FUZZ' \
  -enc 'FUZZ:urlencode'
```

This transforms characters that normally require URL encoding.

### Using `urlencodeall`

FFUF also supports `urlencodeall`.

Unlike `urlencode`, this encoder percent-encodes every character.

Example:

```bash
ffuf \
  -w wordlist.txt \
  -u 'http://127.0.0.1:8080/search?q=FUZZ' \
  -enc 'FUZZ:urlencodeall'
```

### Comparison

| Encoder | Behavior |
|---|---|
| `urlencode` | Encodes characters that normally require URL encoding |
| `urlencodeall` | Encodes every character |

This distinction can be useful when testing how an application handles encoded input.

## 5. Base64 Encoding

Base64 converts binary data into a textual representation using a set of 64 characters.

It is commonly used in:

- API data
- Encoded tokens
- Application parameters
- Data transmission formats

### Example

Original value:

```text
admin
```

Base64 representation:

```text
YWRtaW4=
```

### Using `b64encode`

```bash
ffuf \
  -w wordlist.txt \
  -u 'http://127.0.0.1:8080/token/FUZZ' \
  -enc 'FUZZ:b64encode'
```

FFUF transforms each wordlist entry into Base64 before sending it.

### Understanding Base64 Transformation

| Original Value | Base64 Value |
|---|---|
| `admin` | `YWRtaW4=` |
| `user` | `dXNlcg==` |
| `test` | `dGVzdA==` |

Base64 is an encoding format, not encryption.

It does not provide confidentiality or security by itself.

## 6. Hexadecimal Encoding

Hexadecimal encoding represents data using characters from `0-9` and `a-f`.

Each byte is represented by two hexadecimal characters.

### Example

Original value:

```text
admin
```

Hexadecimal representation:

```text
61646d696e
```

### Using `hexencode`

```bash
ffuf \
  -w wordlist.txt \
  -u 'http://127.0.0.1:8080/lookup/FUZZ' \
  -enc 'FUZZ:hexencode'
```

FFUF converts each input value into its hexadecimal representation before transmission.

This can be useful when an application expects hexadecimal identifiers or encoded input.

## 7. JSON and XML Escaping

Some applications expect values to be represented inside structured data formats.

JSON and XML have special characters that may require escaping.

FFUF provides encoders for these formats.

### JSON Escaping

The `jsonescape` encoder escapes characters according to JSON string escaping rules.

Example:

```bash
ffuf \
  -w wordlist.txt \
  -u 'http://127.0.0.1:8080/api/search?q=FUZZ' \
  -enc 'FUZZ:jsonescape'
```

This is useful when testing values that contain characters with special meaning in JSON strings.

### XML Escaping

The `xmlescape` encoder transforms special XML characters into their escaped representations.

For example:

| Character | XML Escaped |
|---|---|
| `&` | `&amp;` |
| `<` | `&lt;` |
| `>` | `&gt;` |
| `"` | `&quot;` |
| `'` | `&apos;` |

Example:

```bash
ffuf \
  -w wordlist.txt \
  -u 'http://127.0.0.1:8080/xml/search/FUZZ' \
  -enc 'FUZZ:xmlescape'
```

The application must interpret the resulting value in the expected XML context for the transformation to be useful.

## 8. Character Case Transformation

FFUF also provides encoders for changing character case.

| Encoder | Description |
|---|---|
| `lower` | Converts characters to lowercase |
| `upper` | Converts characters to uppercase |

### Lowercase Example

```bash
ffuf \
  -w wordlist.txt \
  -u 'http://127.0.0.1:8080/FUZZ' \
  -enc 'FUZZ:lower'
```

### Uppercase Example

```bash
ffuf \
  -w wordlist.txt \
  -u 'http://127.0.0.1:8080/FUZZ' \
  -enc 'FUZZ:upper'
```

For example:

```text
Original:
AdminPanel

lower:
adminpanel

upper:
ADMINPANEL
```

These transformations can help test whether an application handles input case-sensitively.

## 9. Hash Transformations

FFUF supports several hash encoders.

Hashing transforms an input into a fixed-format digest.

Available hash encoders include:

| Encoder | Description |
|---|---|
| `md5` | MD5 digest |
| `sha1` | SHA-1 digest |
| `sha224` | SHA-224 digest |
| `sha256` | SHA-256 digest |
| `sha384` | SHA-384 digest |
| `sha512` | SHA-512 digest |

### SHA-256 Example

```bash
ffuf \
  -w wordlist.txt \
  -u 'http://127.0.0.1:8080/verify/FUZZ' \
  -enc 'FUZZ:sha256'
```

FFUF calculates the SHA-256 digest of each wordlist entry before sending it.

For example, the SHA-256 digest of `admin` is:

```text
8c6976e5b5410415bde908bd4dee15dfb167a9c873fc4bb8a81f6f2ab448a918
```

### Important Difference: Encoding vs. Hashing

Encoding and hashing are different operations.

| Encoding | Hashing |
|---|---|
| Changes data representation | Produces a digest |
| Can often be reversed | Generally designed to be one-way |
| Examples: Base64, URL encoding | Examples: SHA-256, SHA-512 |

A hash is not encryption and does not provide a reversible representation of the original input.

## 10. Chaining Multiple Encoders

FFUF allows multiple encoders to be applied to the same keyword.

Encoders are separated by spaces.

The transformations are applied from left to right.

### Basic Example

```bash
ffuf \
  -w wordlist.txt \
  -u 'http://127.0.0.1:8080/FUZZ' \
  -enc 'FUZZ:b64encode urlencode'
```

The transformation sequence is:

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
HTTP Request
```

For example:

```text
Original:
hello world

After Base64:
aGVsbG8gd29ybGQ=

After URL Encoding:
aGVsbG8gd29ybGQ%3D
```

The second encoder receives the output of the first encoder.

### Why Encoder Order Matters

Consider these two sequences:

```text
b64encode urlencode
```

And:

```text
urlencode b64encode
```

They do not necessarily produce the same result.

The first sequence:

1. Converts the original input to Base64.
2. URL-encodes the Base64 result.

The second sequence:

1. URL-encodes the original input.
2. Converts the encoded representation to Base64.

Always choose the transformation order according to the format expected by the application.

## 11. Encoding Multiple Keywords

FFUF can also apply different encoders to different keywords.

This is useful when a request contains multiple fuzzing positions.

### Example

Suppose you have two wordlists:

```text
users.txt
tokens.txt
```

The request contains two keywords:

```text
USER
TOKEN
```

You can configure separate transformations:

```bash
ffuf \
  -w users.txt:USER \
  -w tokens.txt:TOKEN \
  -u 'http://127.0.0.1:8080/login?user=USER&token=TOKEN' \
  -enc 'USER:urlencode,TOKEN:b64encode'
```

In this example:

- `USER` is URL-encoded.
- `TOKEN` is Base64-encoded.

The comma separates encoder groups for different keywords.

### Understanding the Structure

```text
users.txt  ---> USER  ---> urlencode
tokens.txt ---> TOKEN ---> b64encode
```

Each keyword follows its own transformation sequence.

## 12. Available Encoder and Decoder Families

FFUF integrates the pencode library to provide payload transformations.

The available operations include:

| Category | Operations |
|---|---|
| Encoding | `b64encode`, `hexencode`, `jsonescape`, `xmlescape` |
| URL Encoding | `urlencode`, `urlencodeall` |
| Unicode | `unicodeencodeall`, `utf16`, `utf16be` |
| Case Transformation | `lower`, `upper` |
| Decoding | `b64decode`, `hexdecode`, `jsonunescape`, `xmlunescape`, `urldecode`, `unicodedecode` |
| Hashing | `md5`, `sha1`, `sha224`, `sha256`, `sha384`, `sha512` |

These operations provide different ways to transform input values.

Not every operation is appropriate for every application.

The transformation should match the expected input representation.

## 13. Practical Workflow

A structured workflow helps determine which transformation is appropriate.

### Step 1 — Start with Original Values

Create a simple wordlist:

```text
admin
user
hello world
```

Run a normal fuzzing command:

```bash
ffuf \
  -w wordlist.txt \
  -u 'http://127.0.0.1:8080/FUZZ'
```

Observe the application's behavior.

### Step 2 — Test URL Encoding

```bash
ffuf \
  -w wordlist.txt \
  -u 'http://127.0.0.1:8080/search?q=FUZZ' \
  -enc 'FUZZ:urlencode'
```

### Step 3 — Test Base64 Encoding

```bash
ffuf \
  -w wordlist.txt \
  -u 'http://127.0.0.1:8080/search?q=FUZZ' \
  -enc 'FUZZ:b64encode'
```

### Step 4 — Test Hash Transformation

```bash
ffuf \
  -w wordlist.txt \
  -u 'http://127.0.0.1:8080/verify/FUZZ' \
  -enc 'FUZZ:sha256'
```

### Step 5 — Combine Encoders

```bash
ffuf \
  -w wordlist.txt \
  -u 'http://127.0.0.1:8080/search?q=FUZZ' \
  -enc 'FUZZ:b64encode urlencode'
```

### Step 6 — Compare Responses

Compare:

- HTTP status codes
- Response sizes
- Response content
- Redirect behavior
- Application errors

Determine which representation the application accepts.

## 14. Common Mistakes

| Mistake | Explanation | Solution |
|---|---|---|
| Using the wrong keyword | Encoder is assigned to a keyword that is not present | Check keyword names |
| Incorrect encoder name | FFUF cannot find the requested encoder | Verify the encoder name |
| Incorrect transformation order | The final payload differs from the expected format | Review the sequence |
| Confusing encoding with encryption | Encoding does not provide confidentiality | Understand the transformation |
| Confusing hashes with encoding | Hashes are not generally reversible | Choose the correct operation |
| Applying URL encoding unnecessarily | The application may receive a different representation than expected | Compare encoded and unencoded requests |
| Modifying the original wordlist | Unnecessary duplication of payload data | Use `-enc` at request time |

## 15. Practical Exercise

Use a local test application or another explicitly authorized target.

### Task 1 — URL Encoding

Run:

```bash
ffuf \
  -w wordlist.txt \
  -u 'http://127.0.0.1:8080/FUZZ' \
  -enc 'FUZZ:urlencode'
```

Observe how special characters are transformed.

### Task 2 — Base64 Encoding

Run:

```bash
ffuf \
  -w wordlist.txt \
  -u 'http://127.0.0.1:8080/FUZZ' \
  -enc 'FUZZ:b64encode'
```

Compare the transformed values with the original wordlist.

### Task 3 — Hexadecimal Encoding

Run:

```bash
ffuf \
  -w wordlist.txt \
  -u 'http://127.0.0.1:8080/FUZZ' \
  -enc 'FUZZ:hexencode'
```

Identify the hexadecimal representation of each input.

### Task 4 — Encoder Chaining

Run:

```bash
ffuf \
  -w wordlist.txt \
  -u 'http://127.0.0.1:8080/FUZZ' \
  -enc 'FUZZ:b64encode urlencode'
```

Explain the order in which transformations are applied.

### Task 5 — Multiple Keywords

Create two wordlists and assign them to `USER` and `TOKEN`.

Apply different encoders to each keyword.

Explain why separate encoder groups are useful.

### Task 6 — Analysis

Answer these questions:

1. What is payload transformation?
2. What does the `-enc` option do?
3. What is the difference between `urlencode` and `urlencodeall`?
4. What does Base64 encoding do?
5. What is the difference between encoding and hashing?
6. How are multiple encoders chained?
7. In which direction are chained encoders applied?
8. How can different encoders be assigned to multiple keywords?

## 16. Key Takeaways

- Payload transformation changes the representation of fuzzing inputs.
- FFUF uses `-enc` to transform keywords at request time.
- `urlencode` and `urlencodeall` provide different URL encoding behaviors.
- `b64encode` converts input into Base64 representation.
- `hexencode` converts input into hexadecimal representation.
- JSON and XML escaping support structured data formats.
- Case transformation can be performed with `lower` and `upper`.
- Hash encoders include MD5 and SHA-family algorithms.
- Multiple encoders can be chained using spaces.
- Chained transformations are applied from left to right.
- Different keywords can use different encoder groups.
- Encoding, hashing, and encryption are different concepts.

## 17. Next Lesson

In the next lesson, we will explore **Custom Inputs and Input Commands**.

We will learn how FFUF can generate payloads from external commands, use dynamic input sources, and work with values that are not stored in traditional wordlist files.

## References

- [FFUF Official Documentation — Encoders](https://github.com/ffuf/ffuf/wiki/Encoders)
- [FFUF Official Documentation — Input Methods](https://github.com/ffuf/ffuf/wiki/Input-methods)
- [FFUF Official CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [Pencode — Payload Encoding Library](https://github.com/ffuf/pencode)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>