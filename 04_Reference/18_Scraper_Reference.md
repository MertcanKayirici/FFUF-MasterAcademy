# FFUF Scraper Reference

## 1. Overview

FFUF includes a built-in scraper that extracts useful information from HTTP responses during fuzzing operations.

Instead of manually inspecting every response, scraper rules can automatically identify and extract specific data.

Common use cases include:

- Extracting HTML page titles.
- Identifying URLs inside responses.
- Fingerprinting web technologies or applications.
- Searching for exposed credentials matching known patterns.
- Extracting interesting values from HTTP response headers.
- Identifying information that may be relevant to further investigation.

FFUF supports two scraper rule formats:

- Regular expressions (`regexp`).
- jQuery-like selectors (`query`).

Scraper rules are stored in JSON files and organized into rule groups.

This document explains how the scraper system works, how to configure custom rules, and how to use the `-scrapers` and `-scraperfile` options.

---

## 2. Scraper Options Overview

| Option | Description |
|---|---|
| `-scrapers` | Selects active scraper groups. Defaults to `all`. |
| `-scraperfile` | Specifies a custom scraper file path. |

These options control which scraper rules FFUF loads and where it obtains custom scraper definitions.

### Basic Syntax

```bash
ffuf -scrapers GROUP_NAME -w WORDLIST -u URL
```

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -scrapers all
```

This enables the default active scraper groups.

---

## 3. How the Scraper System Works

FFUF loads scraper rules during initialization and applies the selected rules to HTTP responses.

The general workflow is:

```text
FFUF Initialization
        |
        v
Load Scraper Rule Files
        |
        v
Select Active Rule Groups
        |
        v
Send HTTP Request
        |
        v
Receive HTTP Response
        |
        v
Apply Scraper Rules
        |
        v
Extract Matching Data
        |
        v
Display Scraper Results
```

Scraping is performed against response data.

Depending on the rule configuration, FFUF can inspect:

- HTTP response headers.
- HTTP response bodies.
- Both headers and bodies.

### Important Concepts

| Concept | Description |
|---|---|
| Scraper | A rule that extracts information from a response. |
| Rule group | A collection of scraper rules stored in a JSON file. |
| Rule name | Identifies an individual scraper rule. |
| Group name | Identifies a collection of rules. |
| Target | Determines which part of the response is inspected. |
| Type | Defines the extraction method. |
| Action | Defines what FFUF does with extracted information. |
| `onlymatched` | Controls whether the rule is restricted to responses that survive normal matching and filtering. |

---

## 4. Scraper Configuration Directory

FFUF stores scraper definitions in its configuration directory.

The default scraper directory is:

```text
$XDG_CONFIG_HOME/ffuf/scraper/
```

If `XDG_CONFIG_HOME` is not explicitly defined, the conventional locations are:

| Operating System | Typical Directory |
|---|---|
| Linux | `~/.config/ffuf/scraper/` |
| macOS | `~/Library/Application Support/ffuf/scraper/` |
| Windows | `%LOCALAPPDATA%\ffuf\scraper\` |

FFUF reads JSON scraper files from this directory.

### 4.1 Directory Structure

An example scraper directory:

```text
~/.config/ffuf/
└── scraper/
    ├── website_info.json
    ├── http_urls.json
    ├── technology_fingerprints.json
    └── custom_credentials.json
```

Each JSON file represents a scraper rule group.

### 4.2 Inspecting the Directory

On Linux:

```bash
ls -la ~/.config/ffuf/scraper/
```

### 4.3 Creating the Directory

```bash
mkdir -p ~/.config/ffuf/scraper/
```

You can then create custom JSON scraper definitions inside it.

**Important:** The configuration directory is shared with other FFUF features. The scraper definitions belong specifically in its `scraper/` subdirectory.

---

## 5. Rule Groups

A rule group is a collection of scraper rules stored in one JSON file.

Each rule group has two important properties:

- `active`
- `groupname`

Example:

```json
{
  "active": true,
  "groupname": "website_info",
  "rules": []
}
```

### 5.1 The `active` Property

The `active` property determines whether a rule group is enabled by default.

| Value | Behavior |
|---|---|
| `true` | The group is active by default. |
| `false` | The group is loaded only when explicitly selected through `-scrapers`. |

### 5.2 The `groupname` Property

The `groupname` property identifies the rule group.

For example:

```json
{
  "active": false,
  "groupname": "http_urls",
  "rules": []
}
```

The group can be selected by its name:

```bash
ffuf -scrapers http_urls -w wordlists/directories.txt -u http://127.0.0.1:8000/FUZZ
```

### 5.3 Selecting Multiple Groups

The `-scrapers` option accepts comma-separated group names.

Example:

```bash
ffuf \
  -scrapers "all,website_info,http_urls" \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

This selects the active-by-default groups and explicitly activates the named groups.

### 5.4 Group Selection Reference

| Configuration | Result |
|---|---|
| `-scrapers all` | Uses active-by-default groups. |
| `-scrapers website_info` | Selects the named group. |
| `-scrapers all,http_urls` | Uses active groups and explicitly selects `http_urls`. |
| `-scrapers all,website_info,http_urls` | Uses active groups and explicitly selects both named groups. |

**Important:** A group with `active: false` is not automatically enabled just because its JSON file exists.

---

## 6. Scraper Rule Structure

Each rule group contains a `rules` array.

An individual rule can contain the following properties:

| Property | Description |
|---|---|
| `name` | Name of the individual rule. |
| `rule` | Regex pattern or selector expression. |
| `target` | Response data to inspect. |
| `type` | Extraction method. |
| `onlymatched` | Whether the rule is restricted to normally matched responses. |
| `action` | Action performed when data is extracted. |

### Basic Rule Structure

```json
{
  "active": true,
  "groupname": "example_group",
  "rules": [
    {
      "name": "example_rule",
      "rule": "example_pattern",
      "target": "body",
      "type": "regexp",
      "onlymatched": true,
      "action": [
        "output"
      ]
    }
  ]
}
```

This is a structural example. The actual `rule` value must be appropriate for the selected scraper type.

---

## 7. Match Targets

The `target` property controls which part of an HTTP response is inspected.

FFUF supports three target values.

| Target | Description |
|---|---|
| `headers` | Inspects HTTP response headers. |
| `body` | Inspects the HTTP response body. |
| `all` | Inspects both headers and body. |

### 7.1 Headers

Example:

```json
{
  "name": "server_header",
  "rule": "Server:\\s*(.+)",
  "target": "headers",
  "type": "regexp",
  "onlymatched": true,
  "action": [
    "output"
  ]
}
```

This rule searches response headers for a `Server` header.

### 7.2 Body

Example:

```json
{
  "name": "html_title",
  "rule": "html>head>title",
  "target": "body",
  "type": "query",
  "onlymatched": true,
  "action": [
    "output"
  ]
}
```

This rule searches the response body for the HTML title element.

### 7.3 All

Example:

```json
{
  "name": "url_extractor",
  "rule": "https?://[^\\s\"'<>]+",
  "target": "all",
  "type": "regexp",
  "onlymatched": true,
  "action": [
    "output"
  ]
}
```

This rule searches both response headers and body for URL-like strings.

**Important:** Searching both targets can produce duplicate or additional matches. Choose the narrowest target that satisfies the extraction requirement.

---

## 8. Regular Expression Scrapers

The `regexp` type uses Go-compatible regular expressions based on the RE2 syntax.

It is useful when extracting information that follows a recognizable text pattern.

Common examples include:

- URLs.
- Email addresses.
- Version strings.
- Server identifiers.
- Token-like strings.
- Application-specific values.

### 8.1 Basic Syntax

```json
{
  "name": "example",
  "rule": "PATTERN",
  "target": "body",
  "type": "regexp",
  "onlymatched": true,
  "action": [
    "output"
  ]
}
```

### 8.2 Example: Extracting URLs

Create:

```text
http_urls.json
```

Content:

```json
{
  "active": false,
  "groupname": "http_urls",
  "rules": [
    {
      "name": "url",
      "rule": "https?://[^\\s\"'<>]+",
      "target": "all",
      "type": "regexp",
      "onlymatched": true,
      "action": [
        "output"
      ]
    }
  ]
}
```

This rule searches response data for HTTP and HTTPS URL patterns.

Activate it:

```bash
ffuf \
  -scrapers "all,http_urls" \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

### 8.3 Example: Extracting Email Addresses

```json
{
  "active": false,
  "groupname": "email_addresses",
  "rules": [
    {
      "name": "email",
      "rule": "[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}",
      "target": "body",
      "type": "regexp",
      "onlymatched": true,
      "action": [
        "output"
      ]
    }
  ]
}
```

This searches response bodies for strings matching a common email-address pattern.

It does not guarantee that every extracted string represents a valid or active email account.

### 8.4 Example: Extracting Server Information

```json
{
  "active": false,
  "groupname": "server_info",
  "rules": [
    {
      "name": "server",
      "rule": "Server:\\s*([^\\r\\n]+)",
      "target": "headers",
      "type": "regexp",
      "onlymatched": true,
      "action": [
        "output"
      ]
    }
  ]
}
```

This searches HTTP response headers for server identification information.

### 8.5 Go Regular Expression Compatibility

FFUF uses Go's regular expression implementation.

The syntax is based on RE2.

Some advanced regex features available in other engines may not be supported.

For example, do not assume that PCRE-specific lookbehind or backreference features will work.

Official syntax reference:

[RE2 Syntax](https://github.com/google/re2/wiki/Syntax)

---

## 9. jQuery-Like Selector Scrapers

The `query` type uses a jQuery-like selector syntax to extract information from HTML responses.

It is particularly useful when the target information is part of a structured HTML document.

### 9.1 Basic Syntax

```json
{
  "name": "html_title",
  "rule": "html>head>title",
  "target": "body",
  "type": "query",
  "onlymatched": true,
  "action": [
    "output"
  ]
}
```

The selector:

```text
html>head>title
```

targets the HTML title element through its parent-child hierarchy.

### 9.2 Example: Extracting Page Titles

Create:

```text
website_info.json
```

Content:

```json
{
  "active": true,
  "groupname": "website_info",
  "rules": [
    {
      "name": "html_title",
      "rule": "html>head>title",
      "target": "body",
      "type": "query",
      "onlymatched": true,
      "action": [
        "output"
      ]
    }
  ]
}
```

This group is active by default.

Run FFUF:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

FFUF applies the active `website_info` rule group and extracts matching page titles from eligible responses.

### 9.3 Other Selector Examples

| Selector | Intended Target |
|---|---|
| `html>head>title` | HTML page title. |
| `html>body` | Body element. |
| `html>head>meta` | Meta elements inside the head. |
| `html>body>a` | Anchor elements inside the body. |
| `html>body>h1` | First-level headings inside the body. |

These examples illustrate selector structure. Actual extraction depends on the response HTML and the selector implementation.

### 9.4 When to Use Selectors

Use `query` when:

- Extracting HTML elements.
- Identifying page titles.
- Inspecting structured page metadata.
- Extracting links or headings.
- Working with predictable HTML structures.

For unstructured text or header values, regular expressions may be more appropriate.

---

## 10. The `onlymatched` Property

The `onlymatched` property controls which responses a scraper rule is allowed to inspect.

It is one of the most important scraper settings.

| Value | Behavior |
|---|---|
| `true` | The rule is applied only to responses that survive normal FFUF matching and filtering. |
| `false` | The rule can inspect responses regardless of normal matching and filtering. |

### 10.1 `onlymatched: true`

Example:

```json
{
  "name": "html_title",
  "rule": "html>head>title",
  "target": "body",
  "type": "query",
  "onlymatched": true,
  "action": [
    "output"
  ]
}
```

This is useful when you only want additional information from responses already considered interesting by FFUF.

### 10.2 `onlymatched: false`

Example:

```json
{
  "name": "credential_pattern",
  "rule": "example-pattern",
  "target": "body",
  "type": "regexp",
  "onlymatched": false,
  "action": [
    "output"
  ]
}
```

This allows the rule to inspect responses that would otherwise be excluded by generic FFUF matchers or filters.

If the scraper finds a match in a normally filtered response, that response is considered a match and is printed.

### 10.3 Choosing the Correct Value

| Requirement | Recommended Value |
|---|---|
| Extract titles from normally matched pages | `true` |
| Inspect every response for a specific pattern | `false` |
| Search filtered responses for sensitive information | `false` |
| Extract metadata only from interesting results | `true` |

**Important:** Setting `onlymatched` to `false` can produce additional output because scraper matches can cause otherwise filtered responses to be reported.

Use it deliberately.

---

## 11. Scraper Actions

The `action` property defines what FFUF does when a rule extracts information.

The currently documented action is:

```json
"action": [
  "output"
]
```

This prints the scraper results.

### Example

```json
{
  "name": "page_title",
  "rule": "html>head>title",
  "target": "body",
  "type": "query",
  "onlymatched": true,
  "action": [
    "output"
  ]
}
```

### Important Limitations

- `output` is the currently documented supported action.
- Do not assume that arbitrary action names will work.
- Scraper actions are not a general-purpose automation engine.
- Do not assume extracted values are automatically inserted into subsequent requests.

The FFUF documentation describes future possibilities such as using extracted CSRF tokens in subsequent requests, but that should not be treated as an available scraper action.

For request preparation and token extraction workflows, see:

`12_Request_Options_Reference.md`

---

## 12. Custom Scraper Files with `-scraperfile`

The `-scraperfile` option specifies a custom scraper file path.

### Syntax

```bash
-scraperfile FILE
```

### Example

```bash
ffuf \
  -scraperfile ./custom-scrapers.json \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

This tells FFUF to use the specified scraper file.

### 12.1 When to Use It

Use `-scraperfile` when:

- Testing custom scraper definitions.
- Maintaining a project-specific scraper file.
- Experimenting with extraction rules.
- Using a scraper file outside the default configuration directory.

### 12.2 Example Custom Scraper File

```json
{
  "active": true,
  "groupname": "academy_custom",
  "rules": [
    {
      "name": "html_title",
      "rule": "html>head>title",
      "target": "body",
      "type": "query",
      "onlymatched": true,
      "action": [
        "output"
      ]
    }
  ]
}
```

Run:

```bash
ffuf \
  -scraperfile ./academy-scraper.json \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

**Important:** `-scraperfile` is a custom scraper file path option. Do not assume it behaves like a directory containing multiple independent rule groups. The file must follow the expected scraper JSON structure.

---

## 13. Combining Scrapers with Matchers and Filters

Scrapers interact with FFUF's normal matching and filtering system.

The important distinction is whether a scraper rule uses:

```json
"onlymatched": true
```

or:

```json
"onlymatched": false
```

### Example: Extract Titles from HTTP 200 Responses

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200
```

With a title scraper using `onlymatched: true`, the rule operates on responses that survive the normal matcher and filter processing.

### Example: Inspect Responses Normally Excluded by Filters

Suppose you want to inspect response bodies for a particular pattern even when their status codes do not match the normal result criteria.

Use a rule with:

```json
"onlymatched": false
```

This allows the scraper to identify information in otherwise filtered responses.

### Processing Concept

```text
HTTP Request
     |
     v
HTTP Response
     |
     v
Normal Matcher / Filter Processing
     |
     +--------------------------+
     |                          |
     v                          v
Normally Matched           Normally Filtered
     |                          |
     v                          v
onlymatched: true          onlymatched: false
     |                          |
     +------------+-------------+
                  |
                  v
           Scraper Extraction
                  |
                  v
           Output Extracted Data
```

This is a conceptual illustration of scraper eligibility, not a complete internal execution diagram.

---

## 14. Scraper Output and Result Formats

Scraper output is intended to display extracted information during a fuzzing operation.

However, scraper data is not supported in every structured output format.

### Important CSV Limitation

The official FFUF documentation explicitly states that scraper data is not included in CSV output.

The reason is that scraper rules can return a variable number of extracted values, which does not fit cleanly into a fixed CSV structure.

### Output Compatibility

| Output Method | Scraper Data |
|---|---|
| Terminal output | Yes |
| CSV (`csv`) | Not included |
| Other structured formats | Do not assume scraper data is included unless verified for the installed version. |

If scraper extraction is important to your workflow, inspect terminal output and test the chosen output format before building an automated parser around it.

For general result storage, see:

`15_Output_Formats_Reference.md`

---

## 15. JSON Escaping and Common Pitfalls

Scraper rules are stored in JSON.

This means regular expressions must be escaped according to JSON string rules.

### 15.1 Backslash Escaping

In a regular expression, the pattern:

```text
\d+
```

must be represented in JSON as:

```json
"\\d+"
```

Similarly:

```text
\s+
```

becomes:

```json
"\\s+"
```

### 15.2 Example

Correct:

```json
{
  "name": "digits",
  "rule": "\\d+",
  "target": "body",
  "type": "regexp",
  "onlymatched": true,
  "action": [
    "output"
  ]
}
```

Incorrect:

```json
{
  "name": "digits",
  "rule": "\d+",
  "target": "body",
  "type": "regexp",
  "onlymatched": true,
  "action": [
    "output"
  ]
}
```

The second example contains an invalid JSON escape sequence.

### 15.3 Other Common Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Scraper does not run | Group is inactive | Activate it with `-scrapers`. |
| No extracted values | Incorrect pattern | Test the regex or selector against sample response data. |
| Invalid scraper file | Malformed JSON | Validate the JSON structure. |
| Regex behaves unexpectedly | Incorrect escaping | Escape backslashes for JSON. |
| HTML selector returns nothing | HTML structure differs | Inspect the actual response body. |
| Filtered responses are ignored | `onlymatched` is `true` | Use `false` if inspecting filtered responses is intentional. |
| Scraper output missing from CSV | CSV limitation | Use terminal output or another verified workflow. |

---

## 16. Practical Examples

All examples use the local FFUF Academy environment.

### Example A — Enable Default Scrapers

```bash
ffuf \
  -scrapers all \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

**Objective:** Run FFUF with its active-by-default scraper groups.

### Example B — Extract HTML Titles

Create a `website_info.json` file containing:

```json
{
  "active": true,
  "groupname": "website_info",
  "rules": [
    {
      "name": "html_title",
      "rule": "html>head>title",
      "target": "body",
      "type": "query",
      "onlymatched": true,
      "action": [
        "output"
      ]
    }
  ]
}
```

Then run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

**Objective:** Extract HTML titles from eligible responses.

**Note:** The local training server must return HTML containing a title element for this example to produce title values.

### Example C — Extract URLs

Create a rule group named `http_urls`:

```json
{
  "active": false,
  "groupname": "http_urls",
  "rules": [
    {
      "name": "url",
      "rule": "https?://[^\\s\"'<>]+",
      "target": "all",
      "type": "regexp",
      "onlymatched": true,
      "action": [
        "output"
      ]
    }
  ]
}
```

Run:

```bash
ffuf \
  -scrapers "all,http_urls" \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

**Objective:** Search response headers and bodies for URL-like strings.

### Example D — Extract Server Headers

Create a rule group:

```json
{
  "active": false,
  "groupname": "server_info",
  "rules": [
    {
      "name": "server",
      "rule": "Server:\\s*([^\\r\\n]+)",
      "target": "headers",
      "type": "regexp",
      "onlymatched": true,
      "action": [
        "output"
      ]
    }
  ]
}
```

Run:

```bash
ffuf \
  -scrapers "all,server_info" \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

**Objective:** Extract server identification information from response headers.

### Example E — Inspect Normally Filtered Responses

Create a scraper rule with:

```json
"onlymatched": false
```

Then use an appropriate matcher or filter:

```bash
ffuf \
  -mc 200 \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

**Objective:** Allow the scraper to identify matching data even in responses excluded by normal matching or filtering.

Use this behavior only when inspecting those responses is part of the authorized test.

### Example F — Load a Custom Scraper File

```bash
ffuf \
  -scraperfile ./academy-scraper.json \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

**Objective:** Test a custom scraper definition stored outside the default scraper directory.

---

## 17. Scraper Best Practices

### 17.1 Start with Simple Rules

Begin with simple patterns such as:

- HTML titles.
- Server headers.
- URLs.
- Known application identifiers.

Expand the rules only when the basic extraction works correctly.

### 17.2 Keep Rule Groups Focused

Create separate groups for different extraction purposes.

Example:

```text
scraper/
├── website_info.json
├── http_urls.json
├── server_info.json
└── custom_patterns.json
```

This makes scraper configurations easier to maintain.

### 17.3 Use Appropriate Targets

Avoid scanning both headers and bodies when only one is needed.

For example:

- Server information: `headers`.
- HTML titles: `body`.
- URLs potentially present in either: `all`.

### 17.4 Test Regular Expressions Independently

Validate patterns against representative response data before using them in a large fuzzing operation.

Remember that FFUF uses Go-compatible regular expressions.

### 17.5 Validate JSON

Malformed JSON prevents scraper definitions from being interpreted correctly.

Use a JSON validator or a local JSON parsing tool before executing FFUF.

### 17.6 Use `onlymatched` Deliberately

Use `true` for ordinary result enrichment.

Use `false` when the purpose is to inspect responses that normal FFUF filtering would otherwise discard.

### 17.7 Protect Extracted Information

Scraper results may contain:

- Internal URLs.
- Email addresses.
- Application metadata.
- Sensitive response values.
- Credential-like strings.

Treat extracted information as potentially sensitive assessment data.

---

## 18. Quick Reference

| Property / Option | Purpose | Example |
|---|---|---|
| `-scrapers` | Select scraper groups | `-scrapers all,website_info` |
| `-scraperfile` | Specify a custom scraper file | `-scraperfile ./custom.json` |
| `active` | Enable a group by default | `"active": true` |
| `groupname` | Identify a scraper group | `"groupname": "website_info"` |
| `name` | Identify a rule | `"name": "html_title"` |
| `rule` | Define extraction pattern | `"rule": "html>head>title"` |
| `target` | Select response data | `"target": "body"` |
| `type` | Select extraction method | `"type": "query"` |
| `onlymatched` | Control response eligibility | `"onlymatched": true` |
| `action` | Define supported action | `"action": ["output"]` |

### Supported Rule Types

| Type | Description |
|---|---|
| `regexp` | Go-compatible regular expressions. |
| `query` | jQuery-like selectors for HTML extraction. |

### Supported Targets

| Target | Description |
|---|---|
| `headers` | Response headers. |
| `body` | Response body. |
| `all` | Both headers and body. |

---

## 19. Related References

| File | Description |
|---|---|
| `01_FFUF_Commands.md` | General FFUF command usage. |
| `02_FFUF_CLI_Flags.md` | Complete command-line option reference. |
| `03_FUZZ_Keyword_Reference.md` | Understanding FUZZ and custom keywords. |
| `06_Matchers_Reference.md` | Response matching behavior. |
| `07_Filters_Reference.md` | Response filtering behavior. |
| `12_Request_Options_Reference.md` | HTTP request configuration. |
| `13_Authentication_Reference.md` | Authentication and session handling. |
| `15_Output_Formats_Reference.md` | Saving results and output formats. |
| `16_Configuration_Reference.md` | FFUF configuration directories. |

---

## 20. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Wiki — Scraper](https://github.com/ffuf/ffuf/wiki/Scraper)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Wiki — Configuration](https://github.com/ffuf/ffuf/wiki/Configuration)
- [RE2 Regular Expression Syntax](https://github.com/google/re2/wiki/Syntax)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Scraper Reference<br>
  Learn • Practice • Understand
</p>