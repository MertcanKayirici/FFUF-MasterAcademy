# 30 - Encoders and Encoding Chains

> **FFUF Master Academy — Part 04: Advanced Features**

## 1. Introduction

During web fuzzing, the raw values stored in a wordlist are not always the exact values an application expects to receive.

An application may expect:

- URL-encoded input.
- Base64-encoded values.
- Hexadecimal representations.
- JSON-escaped strings.
- Unicode-encoded input.
- Hashed values.

Manually creating separate wordlists for every encoding format would be inefficient.

FFUF solves this problem through its encoder functionality.

The `-enc` option transforms input values before they are inserted into HTTP requests.

It also supports **encoding chains**, allowing multiple transformations to be applied sequentially.

This lesson explores FFUF's encoder system, supported transformations, keyword-specific encoding, encoder chains, and practical applications.

All examples are intended for authorized testing and local lab environments.

## 2. What Is an Encoder?

An encoder transforms an input value from one representation into another.

Consider this input:

```text
admin panel
```

Depending on the application, you may need to transform it before sending it.

Examples:

| Transformation | Result |
|---|---|
| Original | `admin panel` |
| URL encoding | `admin%20panel` |
| Base64 | `YWRtaW4gcGFuZWw=` |
| Hexadecimal | `61646d696e2070616e656c` |
| Uppercase | `ADMIN PANEL` |
| Lowercase | `admin panel` |

These transformations do not necessarily change the underlying meaning of the original value.

They change how the value is represented.

### 2.1 Why Encoding Matters in Fuzzing

Applications may process input differently depending on its representation.

For example:

- A URL parameter may require percent encoding.
- An API may expect a Base64 value.
- A JSON request may require escaped characters.
- A legacy application may process UTF-16 input.
- A system may compare a supplied hash rather than the original value.

FFUF allows you to test these representations without manually modifying the original wordlist.

## 3. Understanding the `-enc` Option

The primary encoder option is:

```bash
-enc
```

Its general syntax is:

```text
KEYWORD:encoder
```

Example:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -enc 'FUZZ:urlencode'
```

In this example:

- `FUZZ` identifies the input keyword.
- `urlencode` identifies the transformation.
- Each wordlist entry is URL-encoded before insertion into the request.

### 3.1 Basic Example

Create `paths.txt`:

```text
admin panel
user profile
system settings
```

Run:

```bash
ffuf \
  -w paths.txt \
  -u 'http://127.0.0.1:8000/search?q=FUZZ' \
  -enc 'FUZZ:urlencode'
```

The input values are transformed before being placed into the request.

For example:

```text
admin panel
```

Becomes:

```text
admin%20panel
```

The original wordlist remains unchanged.

### 3.2 Keyword-Specific Encoding

The encoder configuration must reference the correct keyword.

If your wordlist uses a custom keyword:

```bash
-w users.txt:USER
```

Then the corresponding encoder should reference `USER`:

```bash
-enc 'USER:urlencode'
```

Complete example:

```bash
ffuf \
  -w users.txt:USER \
  -u 'http://127.0.0.1:8000/profile?user=USER' \
  -enc 'USER:urlencode'
```

The keyword connects the input provider to its encoder configuration.

## 4. URL Encoding

URL encoding represents characters using percent-encoded byte sequences.

It is commonly used when input values are inserted into URL components.

Example input:

```text
admin panel
```

URL-encoded representation:

```text
admin%20panel
```

FFUF command:

```bash
ffuf \
  -w paths.txt \
  -u 'http://127.0.0.1:8000/search?q=FUZZ' \
  -enc 'FUZZ:urlencode'
```

### 4.1 `urlencode`

The `urlencode` encoder encodes characters that normally require URL encoding.

### 4.2 `urlencodeall`

The `urlencodeall` encoder encodes every character rather than only characters that normally require encoding.

For example, an ordinary alphanumeric string may remain mostly unchanged with `urlencode`, while `urlencodeall` transforms its characters into percent-encoded representations.

Example:

```bash
ffuf \
  -w paths.txt \
  -u 'http://127.0.0.1:8000/search?q=FUZZ' \
  -enc 'FUZZ:urlencodeall'
```

### 4.3 Comparing URL Encoders

| Encoder | Purpose |
|---|---|
| `urlencode` | Encodes characters requiring URL encoding |
| `urlencodeall` | Encodes every character |

Use the encoder that matches the representation expected by the application.

Do not assume that every URL component handles encoded characters identically.

## 5. Base64 Encoding

Base64 converts binary data into a textual representation using a defined character set.

It is frequently used in APIs, tokens, and data-transfer formats.

Example:

```text
admin
```

Base64:

```text
YWRtaW4=
```

FFUF command:

```bash
ffuf \
  -w users.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -enc 'FUZZ:b64encode'
```

The input is Base64-encoded before being inserted into the request.

### 5.1 Base64 Decoding

FFUF's encoder library also includes decoding transformations.

Example encoder configuration:

```bash
-enc 'FUZZ:b64decode'
```

This applies Base64 decoding to the input before request insertion.

Decoding is useful when the test scenario requires a decoded representation rather than an encoded one.

## 6. Hexadecimal Encoding

Hexadecimal encoding represents data using hexadecimal characters.

For example:

```text
admin
```

Can be represented as:

```text
61646d696e
```

FFUF command:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -enc 'FUZZ:hexencode'
```

The encoder converts the original input into its hexadecimal representation.

### 6.1 Hexadecimal Decoding

The corresponding decoder is:

```text
hexdecode
```

Example:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -enc 'FUZZ:hexdecode'
```

Encoding and decoding are different operations.

Always consider which representation the application expects.

## 7. JSON and XML Escaping

Applications frequently receive structured input through JSON and XML.

Special characters may need to be escaped before the application can interpret the data correctly.

### 7.1 JSON Escaping

The encoder:

```text
jsonescape
```

escapes characters according to JSON string escaping rules.

Example:

```bash
ffuf \
  -w values.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -enc 'FUZZ:jsonescape'
```

The corresponding decoding operation is:

```text
jsonunescape
```

### 7.2 XML Escaping

The encoder:

```text
xmlescape
```

escapes special XML characters.

For example, characters such as:

```text
<
>
&
```

have special meanings in XML and may need escaping.

Example:

```bash
ffuf \
  -w values.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -enc 'FUZZ:xmlescape'
```

The corresponding decoding operation is:

```text
xmlunescape
```

### 7.3 JSON vs XML Escaping

| Encoder | Intended format |
|---|---|
| `jsonescape` | JSON strings |
| `jsonunescape` | JSON string decoding |
| `xmlescape` | XML escaping |
| `xmlunescape` | XML unescaping |

JSON and XML have different escaping rules.

Do not treat their encoders as interchangeable.

## 8. Unicode and UTF-16 Encoders

FFUF supports several Unicode-related transformations.

These can be useful when an application expects a particular character representation.

Available transformations include:

| Encoder | Purpose |
|---|---|
| `unicodeencodeall` | Unicode escape representation for all characters |
| `unicodedecode` | Unicode escape decoding |
| `utf16` | UTF-16 encoding |
| `utf16be` | UTF-16 big-endian encoding |

Example:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -enc 'FUZZ:utf16'
```

Another example:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -enc 'FUZZ:utf16be'
```

### 8.1 Why Character Encoding Matters

Different systems may interpret character data differently.

The expected representation depends on:

- Application implementation.
- Request format.
- Character encoding configuration.
- Server-side decoding behavior.

A UTF-16 representation is not interchangeable with ordinary UTF-8 text.

Use the format appropriate for the application being tested.

## 9. Case Transformation

FFUF supports transformations that change the case of input characters.

Available encoders:

```text
lower
upper
```

### 9.1 Lowercase

Example:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -enc 'FUZZ:lower'
```

Input:

```text
AdminPanel
```

Output:

```text
adminpanel
```

### 9.2 Uppercase

Example:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -enc 'FUZZ:upper'
```

Input:

```text
AdminPanel
```

Output:

```text
ADMINPANEL
```

Case transformations can be useful when testing application behavior that depends on case-sensitive comparisons.

## 10. Hash Encoders

FFUF also supports hash transformations.

Available hash encoders include:

| Encoder | Hash algorithm |
|---|---|
| `md5` | MD5 |
| `sha1` | SHA-1 |
| `sha224` | SHA-224 |
| `sha256` | SHA-256 |
| `sha384` | SHA-384 |
| `sha512` | SHA-512 |

These transformations convert an input into its corresponding hexadecimal digest.

Example:

```bash
ffuf \
  -w values.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -enc 'FUZZ:sha256'
```

### 10.1 Example Use Case

Imagine a local test API that accepts a SHA-256 digest rather than a raw value.

You have a wordlist:

```text
alpha
beta
gamma
```

Instead of creating a separate hash wordlist, FFUF can apply the transformation to every input.

The wordlist remains readable and reusable.

### 10.2 Important Hashing Distinction

Hashing and encoding are not the same thing.

Encoding changes representation and may be reversible.

Cryptographic hashing produces a digest and is generally not reversible.

For example:

- Base64 is an encoding.
- URL encoding is an encoding.
- SHA-256 is a hash function.

Do not describe SHA-256 as encryption or reversible encoding.

## 11. Encoder Chains

One of FFUF's most useful encoder features is the ability to combine multiple transformations.

This is called an **encoder chain**.

The syntax is:

```text
KEYWORD:encoder1 encoder2 encoder3
```

Example:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -enc 'FUZZ:b64encode urlencode'
```

The transformations are applied from left to right.

### 11.1 Understanding Execution Order

Suppose the original input is:

```text
admin panel
```

First transformation:

```text
b64encode
```

Result:

```text
YWRtaW4gcGFuZWw=
```

Second transformation:

```text
urlencode
```

The Base64 result is URL-encoded.

The chain is therefore:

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

### 11.2 Reversing the Order

Consider this chain:

```bash
-enc 'FUZZ:urlencode b64encode'
```

The execution order is now:

1. URL encoding.
2. Base64 encoding.

This produces a different result.

Encoder order matters because transformations are not generally interchangeable.

### 11.3 Three-Stage Encoder Chain

Example:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -enc 'FUZZ:urlencode b64encode hexencode'
```

Execution:

```text
Original Input
      |
      v
URL Encoding
      |
      v
Base64 Encoding
      |
      v
Hexadecimal Encoding
      |
      v
Final Value
```

Each stage receives the output of the previous stage.

## 12. Encoding Multiple Keywords Differently

FFUF supports multiple input providers with different keywords.

Each keyword can have its own encoder configuration.

The syntax separates keyword configurations with commas.

Example:

```bash
ffuf \
  -w users.txt:USER \
  -w tokens.txt:TOKEN \
  -u 'http://127.0.0.1:8000/api?user=USER&token=TOKEN' \
  -enc 'USER:urlencode,TOKEN:b64encode'
```

In this example:

- `USER` is URL-encoded.
- `TOKEN` is Base64-encoded.

Each input provider is transformed independently.

### 12.1 Different Encoder Chains for Different Inputs

You can also apply different chains to different keywords.

Example:

```bash
ffuf \
  -w users.txt:USER \
  -w values.txt:VALUE \
  -u 'http://127.0.0.1:8000/api?user=USER&value=VALUE' \
  -enc 'USER:urlencode,VALUE:b64encode urlencode'
```

The transformations are:

| Keyword | Encoder chain |
|---|---|
| `USER` | `urlencode` |
| `VALUE` | `b64encode` → `urlencode` |

This provides flexibility when testing APIs with multiple input formats.

## 13. Available Encoders Reference

The following table summarizes the encoder and decoder functions provided by FFUF's underlying `pencode` library.

| Category | Function | Purpose |
|---|---|---|
| Encoding | `b64encode` | Base64 encoding |
| Encoding | `hexencode` | Hexadecimal encoding |
| Encoding | `jsonescape` | JSON escaping |
| Encoding | `xmlescape` | XML escaping |
| Encoding | `urlencode` | URL encoding |
| Encoding | `urlencodeall` | Encode all URL characters |
| Encoding | `unicodeencodeall` | Unicode escape encoding |
| Encoding | `utf16` | UTF-16 encoding |
| Encoding | `utf16be` | UTF-16 big-endian encoding |
| Transformation | `lower` | Convert to lowercase |
| Transformation | `upper` | Convert to uppercase |
| Decoding | `b64decode` | Base64 decoding |
| Decoding | `hexdecode` | Hexadecimal decoding |
| Decoding | `jsonunescape` | JSON unescaping |
| Decoding | `xmlunescape` | XML unescaping |
| Decoding | `urldecode` | URL decoding |
| Decoding | `unicodedecode` | Unicode decoding |
| Hashing | `md5` | MD5 digest |
| Hashing | `sha1` | SHA-1 digest |
| Hashing | `sha224` | SHA-224 digest |
| Hashing | `sha256` | SHA-256 digest |
| Hashing | `sha384` | SHA-384 digest |
| Hashing | `sha512` | SHA-512 digest |

The available functions depend on the `pencode` implementation bundled with the FFUF version being used.

For exact behavior, consult the documentation and source code corresponding to your installed release.

## 14. How FFUF Applies Encoders Internally

FFUF integrates encoding into its input-provider system.

A simplified execution flow:

```text
Wordlist
   |
   v
Input Provider
   |
   v
Keyword Mapping
   |
   v
Encoder Chain
   |
   v
Transformed Input
   |
   v
Request Construction
   |
   v
HTTP Request
```

### 14.1 Input Provider

The input provider supplies values from the configured wordlist or input source.

### 14.2 Keyword Mapping

Each input value is associated with a keyword such as:

```text
FUZZ
USER
TOKEN
```

### 14.3 Encoder Chain

FFUF looks for an encoder configuration associated with the keyword.

If one exists, the value is passed through the configured chain.

### 14.4 Request Construction

The transformed value is inserted into the corresponding request position.

### 14.5 Request Execution

The resulting HTTP request is sent to the target.

This process allows the original wordlist to remain unchanged while FFUF generates transformed values at runtime.

## 15. Common Encoder Mistakes

### 15.1 Incorrect Keyword

Incorrect:

```bash
-w users.txt:USER
-enc 'FUZZ:urlencode'
```

The wordlist uses `USER`, but the encoder references `FUZZ`.

Correct:

```bash
-w users.txt:USER
-enc 'USER:urlencode'
```

### 15.2 Incorrect Encoder Name

Example:

```bash
-enc 'FUZZ:url-encode'
```

If the specified encoder does not exist, FFUF reports an initialization error instead of silently sending the original value.

Use the exact encoder names.

### 15.3 Incorrect Encoder Order

These chains are different:

```bash
-enc 'FUZZ:b64encode urlencode'
```

```bash
-enc 'FUZZ:urlencode b64encode'
```

Always consider the order in which transformations are applied.

### 15.4 Forgetting the Comma Between Keywords

Incorrect:

```bash
-enc 'USER:urlencode TOKEN:b64encode'
```

Correct:

```bash
-enc 'USER:urlencode,TOKEN:b64encode'
```

The comma separates keyword-specific encoder configurations.

### 15.5 Confusing Encoding with Encryption

Encoding is not automatically a security mechanism.

Base64, URL encoding, and hexadecimal encoding do not provide confidentiality.

Hashing is a separate operation.

### 15.6 Encoding the Wrong Request Component

The representation expected by an application depends on the location of the input.

For example:

- URL path.
- Query parameter.
- HTTP header.
- Cookie.
- JSON body.

An encoder may transform the value correctly while the overall HTTP request still uses the wrong format.

Inspect the actual request representation.

### 15.7 Assuming Every Encoder Is Reversible

Some transformations are reversible, while hashing is not.

Do not expect `sha256` to be reversed using a decoding operation.

## 16. Practical Encoder Workflow

Use the following process when configuring encoders.

### Stage 1 — Identify the Input

Determine which value is being supplied to FFUF.

### Stage 2 — Identify the Expected Representation

Determine whether the application expects:

- Raw text.
- URL-encoded text.
- Base64.
- Hexadecimal.
- JSON-escaped text.
- Another supported representation.

### Stage 3 — Map the Correct Keyword

Identify the keyword associated with the input provider.

### Stage 4 — Select an Encoder

Choose the transformation that matches the expected format.

### Stage 5 — Determine the Execution Order

If multiple transformations are required, place them in the correct sequence.

### Stage 6 — Configure FFUF

Use:

```bash
-enc 'KEYWORD:encoder'
```

or:

```bash
-enc 'KEYWORD:encoder1 encoder2'
```

### Stage 7 — Verify the Result

Compare the transformed value with the expected representation.

### Stage 8 — Execute the Lab Test

Run the operation against the local test application.

### Stage 9 — Analyze the Response

Inspect the result and determine whether the application interpreted the input as expected.

## 17. Practical Lab

This lab focuses on understanding transformations and verifying encoder chains.

Use a local application designed to receive different input representations.

Create `values.txt`:

```text
admin
user
guest
admin panel
test-value
```

### Task 1 — URL Encoding

Run:

```bash
ffuf \
  -w values.txt \
  -u 'http://127.0.0.1:8000/search?q=FUZZ' \
  -enc 'FUZZ:urlencode'
```

Questions:

1. What does `urlencode` transform?
2. Why is URL encoding useful?
3. Does the original wordlist change?

### Task 2 — URL Encode All Characters

Run:

```bash
ffuf \
  -w values.txt \
  -u 'http://127.0.0.1:8000/search?q=FUZZ' \
  -enc 'FUZZ:urlencodeall'
```

Questions:

1. How does `urlencodeall` differ from `urlencode`?
2. Why might encoding all characters matter?
3. Which representation does the application expect?

### Task 3 — Base64 Encoding

Run:

```bash
ffuf \
  -w values.txt \
  -u 'http://127.0.0.1:8000/search?q=FUZZ' \
  -enc 'FUZZ:b64encode'
```

Questions:

1. What is Base64?
2. Is Base64 encryption?
3. How can you verify the transformed value?

### Task 4 — Hexadecimal Encoding

Run:

```bash
ffuf \
  -w values.txt \
  -u 'http://127.0.0.1:8000/search?q=FUZZ' \
  -enc 'FUZZ:hexencode'
```

Questions:

1. How does hexadecimal encoding represent data?
2. What is the difference between hexadecimal and Base64?
3. When might an application expect hexadecimal input?

### Task 5 — JSON Escaping

Run:

```bash
ffuf \
  -w values.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -enc 'FUZZ:jsonescape'
```

Questions:

1. What does JSON escaping accomplish?
2. Which characters can require escaping?
3. Why is JSON escaping different from URL encoding?

### Task 6 — Unicode and UTF-16

Run:

```bash
ffuf \
  -w values.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -enc 'FUZZ:utf16'
```

Then:

```bash
ffuf \
  -w values.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -enc 'FUZZ:utf16be'
```

Questions:

1. What is UTF-16?
2. What is the difference between UTF-16 and UTF-16BE?
3. Why does character representation matter?

### Task 7 — Create a Two-Stage Encoder Chain

Run:

```bash
ffuf \
  -w values.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -enc 'FUZZ:b64encode urlencode'
```

Questions:

1. Which transformation happens first?
2. Which transformation happens second?
3. Why does encoder order matter?

### Task 8 — Reverse the Encoder Order

Run:

```bash
ffuf \
  -w values.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -enc 'FUZZ:urlencode b64encode'
```

Compare the output with Task 7.

Questions:

1. Are the final representations identical?
2. Why are the results different?
3. How would you determine the required order?

### Task 9 — Encode Multiple Keywords

Create two wordlists:

`users.txt`:

```text
admin
guest
operator
```

`tokens.txt`:

```text
alpha
beta
gamma
```

Run:

```bash
ffuf \
  -w users.txt:USER \
  -w tokens.txt:TOKEN \
  -u 'http://127.0.0.1:8000/api?user=USER&token=TOKEN' \
  -enc 'USER:urlencode,TOKEN:b64encode'
```

Questions:

1. Why does each input use a different keyword?
2. Which encoder applies to `USER`?
3. Which encoder applies to `TOKEN`?
4. Why is the comma necessary?

### Task 10 — Create an Encoder Comparison Report

Create a table:

| Input | Encoder | Transformed Representation |
|---|---|---|
| `admin` | `urlencode` | |
| `admin panel` | `urlencode` | |
| `admin` | `b64encode` | |
| `admin` | `hexencode` | |
| `admin` | `sha256` | |

Use actual transformation results.

### Task 11 — Build a Complete Encoder Workflow

Select a local test endpoint that expects an encoded value.

Document:

- Original input.
- Input keyword.
- Expected representation.
- Selected encoder.
- Encoder chain, if applicable.
- Transformation order.
- Final request value.
- HTTP response.
- Verification result.

Perform all testing within the authorized lab environment.

## 18. Key Takeaways

- FFUF uses `-enc` to transform input values before request insertion.
- Encoder configuration uses the `KEYWORD:encoder` syntax.
- URL encoding is useful for URL components.
- `urlencodeall` encodes every character.
- Base64 and hexadecimal provide alternative data representations.
- JSON and XML have their own escaping rules.
- Unicode and UTF-16 encoders change character representation.
- `lower` and `upper` transform character case.
- Hash encoders include MD5 and SHA-family algorithms.
- Encoder chains apply transformations sequentially.
- Encoder chains execute from left to right.
- Different keywords can have different encoder configurations.
- A comma separates keyword-specific configurations.
- Encoder transformations are applied at runtime.
- The original wordlist remains unchanged.
- Encoding is not the same as encryption or hashing.
- Always verify the representation expected by the application.

## 19. Next Lesson

The next lesson explores:

**31 - Custom Input Providers**

Topics will include:

- Understanding FFUF input providers.
- Wordlist-based input.
- Command-generated input.
- The `-input-cmd` option.
- The `-input-num` option.
- The `FFUF_NUM` environment variable.
- Generating dynamic input values.
- Practical custom input exercises.

## References

- [FFUF Official Wiki — Encoders](https://github.com/ffuf/ffuf/wiki/Encoders)
- [FFUF Official Wiki — Input Methods](https://github.com/ffuf/ffuf/wiki/Input-methods)
- [FFUF Official CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Official Source Code — Input Provider](https://github.com/ffuf/ffuf/blob/master/pkg/input/input.go)
- [Pencode — Official GitHub Repository](https://github.com/ffuf/pencode)
- [Pencode — Go Package Documentation](https://pkg.go.dev/github.com/ffuf/pencode)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>