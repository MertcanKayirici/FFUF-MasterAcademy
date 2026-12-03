# 09 — Encoders Reference

## 1. Overview

FFUF supports transforming input values before they are inserted into HTTP requests.

This functionality is provided through the `-enc` option and is powered by the pencode library.

Encoding can be useful when an application expects input in a particular representation.

Common examples include:

- URL-encoded values.
- Base64-encoded values.
- Hexadecimal representations.
- JSON-escaped strings.
- XML-escaped strings.
- Unicode and UTF-16 representations.
- Hashed input values.
- Multiple transformations applied in sequence.

The main advantage is that the original wordlist can remain readable while FFUF transforms each value during request generation.

### 1.1 Encoder Option

| Option | Description |
|---|---|
| `-enc` | Apply one or more transformations to a fuzzing keyword. |

Basic syntax:

```bash
-enc 'KEYWORD:ENCODER'
```

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=FUZZ' \
  -enc 'FUZZ:urlencode'
```

The values from the wordlist are URL-encoded before being inserted into the request.

---

## 2. Encoder Syntax

The general syntax is:

```text
KEYWORD:encoder1 encoder2 encoder3
```

The keyword identifies the input source that should be transformed.

Example:

```bash
-enc 'FUZZ:b64encode'
```

This applies Base64 encoding to the `FUZZ` input.

### 2.1 Custom Keywords

FFUF also supports encoding custom keywords.

Example:

```bash
ffuf \
  -w wordlists/query-values.txt:VALUE \
  -u 'http://127.0.0.1:8000/search?query=VALUE' \
  -enc 'VALUE:urlencode'
```

The `VALUE` keyword is associated with the supplied wordlist and its encoding configuration.

### 2.2 Multiple Keywords

Different input sources can use different encoding chains.

Separate keyword configurations with commas.

Example:

```bash
ffuf \
  -w wordlists/query-values.txt:VALUE \
  -w wordlists/parameters.txt:PARAM \
  -u 'http://127.0.0.1:8000/search?PARAM=VALUE' \
  -enc 'VALUE:urlencode,PARAM:lower'
```

In this example:

- `VALUE` is URL-encoded.
- `PARAM` is converted to lowercase.

Each keyword has its own transformation chain.

---

## 3. Available Encoders

The FFUF Encoders reference documents the following pencode functions.

### 3.1 Encoding Functions

| Encoder | Description |
|---|---|
| `b64encode` | Base64 encoding. |
| `hexencode` | Hexadecimal encoding. |
| `jsonescape` | JSON string escaping. |
| `xmlescape` | XML escaping. |
| `urlencode` | URL-encode reserved characters. |
| `urlencodeall` | URL-encode all characters. |
| `unicodeencodeall` | Unicode escape encoding for all characters. |
| `utf16` | UTF-16 little-endian encoding. |
| `utf16be` | UTF-16 big-endian encoding. |
| `lower` | Convert input to lowercase. |
| `upper` | Convert input to uppercase. |

### 3.2 Decoding Functions

| Decoder | Description |
|---|---|
| `b64decode` | Base64 decoding. |
| `hexdecode` | Hexadecimal decoding. |
| `jsonunescape` | JSON unescaping. |
| `xmlunescape` | XML unescaping. |
| `urldecode` | URL decoding. |
| `unicodedecode` | Unicode escape decoding. |

### 3.3 Hash Functions

| Function | Description |
|---|---|
| `md5` | MD5 digest. |
| `sha1` | SHA-1 digest. |
| `sha224` | SHA-224 digest. |
| `sha256` | SHA-256 digest. |
| `sha384` | SHA-384 digest. |
| `sha512` | SHA-512 digest. |

**Important:** These functions are transformations of input data. They do not automatically identify the encoding or hashing algorithm expected by the target application.

---

## 4. URL Encoding

URL encoding represents characters using percent-encoded sequences where required.

The primary functions are:

- `urlencode`
- `urlencodeall`

### 4.1 `urlencode`

Encodes characters that normally require URL encoding.

Syntax:

```bash
-enc 'FUZZ:urlencode'
```

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=FUZZ' \
  -enc 'FUZZ:urlencode'
```

This is useful when input values contain characters that have special meanings in URLs.

### 4.2 `urlencodeall`

Encodes every character rather than only characters that normally require URL encoding.

Syntax:

```bash
-enc 'FUZZ:urlencodeall'
```

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=FUZZ' \
  -enc 'FUZZ:urlencodeall'
```

### 4.3 Difference Between the Two

| Function | Behavior |
|---|---|
| `urlencode` | Encodes reserved characters that require URL encoding. |
| `urlencodeall` | Encodes all characters. |

The resulting representation depends on the input value.

---

## 5. Base64 Encoding

Base64 represents binary data using a printable character set.

FFUF provides:

- `b64encode`
- `b64decode`

### 5.1 Base64 Encoding

Syntax:

```bash
-enc 'FUZZ:b64encode'
```

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=FUZZ' \
  -enc 'FUZZ:b64encode'
```

Each input value is Base64-encoded before being inserted into the request.

### 5.2 Base64 Decoding

Syntax:

```bash
-enc 'FUZZ:b64decode'
```

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=FUZZ' \
  -enc 'FUZZ:b64decode'
```

This transforms Base64 input into its decoded representation.

**Important:** A decoding function expects input in the corresponding encoded format. Invalid input may cause a transformation error.

### 5.3 Base64 Is Not Encryption

Base64 is an encoding scheme, not encryption.

It does not provide confidentiality or authentication.

---

## 6. Hexadecimal Encoding

Hexadecimal encoding represents data using hexadecimal characters.

FFUF provides:

- `hexencode`
- `hexdecode`

### 6.1 Hex Encoding

Syntax:

```bash
-enc 'FUZZ:hexencode'
```

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=FUZZ' \
  -enc 'FUZZ:hexencode'
```

### 6.2 Hex Decoding

Syntax:

```bash
-enc 'FUZZ:hexdecode'
```

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=FUZZ' \
  -enc 'FUZZ:hexdecode'
```

The decoder expects hexadecimal input.

---

## 7. JSON Escaping

JSON escaping transforms characters into representations suitable for JSON strings.

FFUF provides:

- `jsonescape`
- `jsonunescape`

### 7.1 JSON Escaping

Syntax:

```bash
-enc 'FUZZ:jsonescape'
```

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -X POST \
  -u http://127.0.0.1:8000/api/search \
  -H 'Content-Type: application/json' \
  -d '{"query":"FUZZ"}' \
  -enc 'FUZZ:jsonescape'
```

This applies JSON escaping to the fuzzing input.

### 7.2 JSON Unescaping

Syntax:

```bash
-enc 'FUZZ:jsonunescape'
```

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -X POST \
  -u http://127.0.0.1:8000/api/search \
  -H 'Content-Type: application/json' \
  -d '{"query":"FUZZ"}' \
  -enc 'FUZZ:jsonunescape'
```

This applies JSON unescaping to the input.

**Important:** JSON escaping is not the same as constructing or validating an entire JSON document. The surrounding request body must still have valid JSON syntax.

---

## 8. XML Escaping

XML escaping transforms special characters into XML-compatible representations.

FFUF provides:

- `xmlescape`
- `xmlunescape`

### 8.1 XML Escaping

Syntax:

```bash
-enc 'FUZZ:xmlescape'
```

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -X POST \
  -u http://127.0.0.1:8000/api/search \
  -H 'Content-Type: application/xml' \
  -d '<search><query>FUZZ</query></search>' \
  -enc 'FUZZ:xmlescape'
```

### 8.2 XML Unescaping

Syntax:

```bash
-enc 'FUZZ:xmlunescape'
```

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -X POST \
  -u http://127.0.0.1:8000/api/search \
  -H 'Content-Type: application/xml' \
  -d '<search><query>FUZZ</query></search>' \
  -enc 'FUZZ:xmlunescape'
```

The unescape function expects XML-escaped input.

---

## 9. Unicode and UTF-16 Transformations

FFUF supports several Unicode-related transformations.

| Function | Description |
|---|---|
| `unicodeencodeall` | Unicode escape encoding for all characters. |
| `unicodedecode` | Unicode escape decoding. |
| `utf16` | UTF-16 little-endian encoding. |
| `utf16be` | UTF-16 big-endian encoding. |

### 9.1 Unicode Encoding

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=FUZZ' \
  -enc 'FUZZ:unicodeencodeall'
```

### 9.2 Unicode Decoding

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=FUZZ' \
  -enc 'FUZZ:unicodedecode'
```

### 9.3 UTF-16 Little-Endian

```bash
-enc 'FUZZ:utf16'
```

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=FUZZ' \
  -enc 'FUZZ:utf16'
```

### 9.4 UTF-16 Big-Endian

```bash
-enc 'FUZZ:utf16be'
```

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=FUZZ' \
  -enc 'FUZZ:utf16be'
```

**Important:** Character encoding and URL encoding are different operations. A UTF-16 transformation does not automatically guarantee that the resulting bytes are represented correctly in every HTTP request context.

---

## 10. Case Transformations

FFUF supports lowercase and uppercase transformations.

### 10.1 Lowercase

```bash
-enc 'FUZZ:lower'
```

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=FUZZ' \
  -enc 'FUZZ:lower'
```

### 10.2 Uppercase

```bash
-enc 'FUZZ:upper'
```

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=FUZZ' \
  -enc 'FUZZ:upper'
```

These transformations can be useful when testing applications that process input differently depending on letter case.

---

## 11. Hash Functions

FFUF supports several hash functions through pencode.

Available functions:

```text
md5
sha1
sha224
sha256
sha384
sha512
```

### 11.1 SHA-256 Example

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/verify/FUZZ' \
  -enc 'FUZZ:sha256'
```

Each input value is transformed into its SHA-256 digest before being inserted into the request.

### 11.2 MD5 Example

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/verify/FUZZ' \
  -enc 'FUZZ:md5'
```

### 11.3 When Hash Transformations Are Useful

Hash transformations may be useful when an application expects:

- A digest instead of the original value.
- A deterministic identifier.
- A hash-based lookup value.
- A known hash representation.

**Security note:** MD5 and SHA-1 are not suitable choices for modern password storage. These examples describe input transformation capabilities, not recommended password-storage designs.

---

## 12. Chaining Encoders

FFUF supports applying multiple transformations to the same keyword.

Syntax:

```bash
-enc 'FUZZ:encoder1 encoder2 encoder3'
```

The transformations are applied from left to right.

### 12.1 Base64 Followed by URL Encoding

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=FUZZ' \
  -enc 'FUZZ:b64encode urlencode'
```

Processing order:

1. Base64-encode the original input.
2. URL-encode the Base64 result.
3. Insert the transformed value into the request.

### 12.2 URL Encoding Followed by Base64

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=FUZZ' \
  -enc 'FUZZ:urlencode b64encode'
```

Processing order:

1. URL-encode the original input.
2. Base64-encode the resulting representation.
3. Insert the transformed value into the request.

The order matters because encoding operations are not generally interchangeable.

### 12.3 Hashing Followed by Encoding

Example:

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/verify/FUZZ' \
  -enc 'FUZZ:sha256 urlencode'
```

This applies SHA-256 first and URL encoding second.

---

## 13. Encoding Multiple Keywords

FFUF allows separate encoding configurations for different keywords.

Example:

```bash
ffuf \
  -w wordlists/query-values.txt:VALUE \
  -w wordlists/parameters.txt:PARAM \
  -u 'http://127.0.0.1:8000/search?PARAM=VALUE' \
  -enc 'VALUE:urlencode,PARAM:lower'
```

Processing:

| Keyword | Input source | Transformation |
|---|---|---|
| `VALUE` | `query-values.txt` | URL encoding |
| `PARAM` | `parameters.txt` | Lowercase |

Multiple keyword configurations are separated with commas.

Each keyword can have its own chain.

### 13.1 Example with Two Chains

```bash
-enc 'USER:lower,TOKEN:b64encode urlencode'
```

This configuration:

- Converts `USER` to lowercase.
- Base64-encodes `TOKEN`.
- URL-encodes the Base64 result.

---

## 14. Encoder Errors and Troubleshooting

### 14.1 Unknown Encoder

**Symptom:** FFUF reports an error when an encoder name is invalid.

Possible causes:

- Misspelled function name.
- Unsupported function.
- Incorrect encoding chain syntax.

Check the documented function names and correct the configuration.

FFUF does not silently treat an unknown encoder as an unencoded value.

### 14.2 Incorrect Transformation Order

**Symptom:** The generated value differs from the expected representation.

Possible cause:

- Encoders were chained in the wrong order.

**Solution:**

Write down the required transformation sequence before configuring `-enc`.

Remember that chains execute from left to right.

### 14.3 Incorrect Keyword

**Symptom:** The intended input is not transformed.

Possible causes:

- The keyword in `-enc` does not match the request.
- The wordlist uses a different custom keyword.
- The configuration references the wrong input source.

**Solution:**

Compare the `-w` declaration, request template, and `-enc` configuration.

### 14.4 Decoder Receives Invalid Input

**Symptom:** A decoding transformation fails or produces an unexpected result.

Possible cause:

- The input is not valid for the selected decoder.

**Solution:**

Verify the input representation before using a decoding function.

### 14.5 Unexpected Characters in the Request

**Symptom:** The application receives a value different from the expected one.

Possible causes:

- URL encoding was applied in the wrong context.
- The request contains multiple encoding layers.
- The server performs additional decoding.
- The selected character encoding is not supported by the application.

**Solution:**

Inspect the actual request and response behavior. Do not assume that the target decodes every representation automatically.

---

## 15. Practical Examples

All examples use the local training environment.

### Example 1 — URL Encoding

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=FUZZ' \
  -enc 'FUZZ:urlencode'
```

**Objective:** Apply URL encoding to each input value.

### Example 2 — Base64 Encoding

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=FUZZ' \
  -enc 'FUZZ:b64encode'
```

**Objective:** Apply Base64 encoding before sending each request.

### Example 3 — Hexadecimal Encoding

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=FUZZ' \
  -enc 'FUZZ:hexencode'
```

**Objective:** Transform each input into its hexadecimal representation.

### Example 4 — Lowercase Transformation

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=FUZZ' \
  -enc 'FUZZ:lower'
```

**Objective:** Convert every input value to lowercase.

### Example 5 — Chained Transformations

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?query=FUZZ' \
  -enc 'FUZZ:b64encode urlencode'
```

**Objective:** Apply Base64 encoding followed by URL encoding.

### Example 6 — Different Transformations for Different Keywords

```bash
ffuf \
  -w wordlists/query-values.txt:VALUE \
  -w wordlists/parameters.txt:PARAM \
  -u 'http://127.0.0.1:8000/search?PARAM=VALUE' \
  -enc 'VALUE:urlencode,PARAM:lower'
```

**Objective:** Apply separate transformations to two independent input sources.

The local lab may not interpret every encoded representation. These examples demonstrate FFUF's transformation behavior rather than guaranteeing a particular application response.

---

## 16. Best Practices

- Keep original wordlists readable and apply transformations through `-enc`.
- Verify the expected representation before using an encoder.
- Remember that encoder chains execute from left to right.
- Use the correct keyword for each input source.
- Separate multiple keyword configurations with commas.
- Do not confuse encoding with encryption.
- Do not assume the target automatically decodes every representation.
- Use decoding functions only with inputs in the expected format.
- Avoid unnecessary transformation chains.
- Test configurations with small input lists before larger runs.
- Inspect request and response behavior when results are unexpected.

---

## 17. Quick Reference

### Encoding and Decoding

| Function | Category | Purpose |
|---|---|---|
| `b64encode` | Encoder | Base64 encoding |
| `b64decode` | Decoder | Base64 decoding |
| `hexencode` | Encoder | Hexadecimal encoding |
| `hexdecode` | Decoder | Hexadecimal decoding |
| `urlencode` | Encoder | URL encoding of reserved characters |
| `urlencodeall` | Encoder | URL encoding of all characters |
| `urldecode` | Decoder | URL decoding |
| `jsonescape` | Encoder | JSON escaping |
| `jsonunescape` | Decoder | JSON unescaping |
| `xmlescape` | Encoder | XML escaping |
| `xmlunescape` | Decoder | XML unescaping |
| `unicodeencodeall` | Encoder | Unicode escape encoding |
| `unicodedecode` | Decoder | Unicode escape decoding |
| `utf16` | Encoder | UTF-16 little-endian |
| `utf16be` | Encoder | UTF-16 big-endian |

### Other Transformations

| Function | Purpose |
|---|---|
| `lower` | Convert to lowercase |
| `upper` | Convert to uppercase |
| `md5` | MD5 digest |
| `sha1` | SHA-1 digest |
| `sha224` | SHA-224 digest |
| `sha256` | SHA-256 digest |
| `sha384` | SHA-384 digest |
| `sha512` | SHA-512 digest |

### Syntax

| Syntax | Purpose |
|---|---|
| `-enc 'FUZZ:urlencode'` | Encode the default keyword |
| `-enc 'VALUE:b64encode'` | Encode a custom keyword |
| `-enc 'FUZZ:b64encode urlencode'` | Apply a transformation chain |
| `-enc 'A:urlencode,B:lower'` | Configure multiple keywords |

---

## 18. Related References

| File | Description |
|---|---|
| `01_FFUF_Commands.md` | General FFUF command reference. |
| `02_FFUF_CLI_Flags.md` | Command-line option reference. |
| `03_FUZZ_Keyword_Reference.md` | Keyword placement and behavior. |
| `04_Wordlist_Reference.md` | Wordlist preparation and usage. |
| `08_Fuzzing_Modes_Reference.md` | Multiple input and fuzzing modes. |
| `11_Input_Options_Reference.md` | Input sources and configuration. |
| `12_Request_Options_Reference.md` | HTTP request configuration. |

---

## 19. Official Resources

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Wiki — Encoders](https://github.com/ffuf/ffuf/wiki/Encoders)
- [FFUF — Pencode Repository](https://github.com/ffuf/pencode)
- [Pencode Go Package Documentation](https://pkg.go.dev/github.com/ffuf/pencode)

---

\<p align="center">   \<strong>FFUF Master Academy\</strong>\<br>   Encoders Reference\<br>   Learn • Practice • Understand \</p>