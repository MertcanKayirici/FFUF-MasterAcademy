# 30 - Scrapers and Response Extraction

> **FFUF Master Academy — Course 30**

## 1. Introduction

During web fuzzing, discovering an endpoint is only part of the process.

The HTTP response may contain additional information that helps identify the application, understand its behavior, or reveal interesting content.

For example, a response body may contain:

- HTML page titles.
- URLs and external references.
- Software fingerprints.
- Email addresses.
- Exposed credentials in recognizable formats.
- Application-specific identifiers.
- Interesting metadata.

Manually inspecting every response can become time-consuming.

FFUF provides a built-in scraper system that extracts additional information from HTTP responses using predefined or custom rules.

This lesson explores how scrapers work, how to configure extraction rules, and how to analyze extracted data during fuzzing.

## 2. Understanding Response Extraction

Response extraction is the process of identifying and collecting specific information from an HTTP response.

Consider the following example response:

```html
<html>
<head>
    <title>Internal Admin Portal</title>
</head>
<body>
    <h1>Welcome</h1>
    <a href="https://docs.example.local">Documentation</a>
</body>
</html>
```

A normal FFUF result may show:

```text
admin              [Status: 200, Size: 1520]
```

However, a scraper can extract additional information:

```text
html_title: Internal Admin Portal
url: https://docs.example.local
```

The extracted information provides more context than the HTTP status and response size alone.

### Basic Extraction Workflow

```text
          HTTP Request
               |
               v
         Target Server
               |
               v
         HTTP Response
               |
               v
       Matcher and Filter
               |
               v
       Scraper Evaluation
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

FFUF uses scraper rules to determine what information should be extracted and displayed.

## 3. Understanding FFUF Scrapers

FFUF includes a built-in scraper that processes HTTP responses.

The scraper supports two main extraction approaches:

| Scraper Type | Description |
|---|---|
| `regexp` | Extracts data using regular expressions |
| `query` | Extracts data using jQuery-like selectors |

The scraper can inspect:

- HTTP response headers.
- HTTP response bodies.
- Both headers and bodies.

This makes it possible to create rules for different types of information.

### Common Use Cases

| Use Case | Example |
|---|---|
| Website fingerprinting | Extract page titles |
| URL extraction | Identify URLs inside responses |
| Credential discovery | Search for recognizable credential formats |
| Metadata extraction | Collect application-specific values |
| Response analysis | Identify interesting content automatically |

The scraper does not replace manual response analysis. It helps identify information that deserves further investigation.

## 4. Understanding Scraper Rule Storage

FFUF stores scraper rule groups as JSON files.

During initialization, FFUF loads JSON files from its scraper configuration directory.

The default directory is:

```text
$XDG_CONFIG_HOME/ffuf/scraper/
```

On common operating systems, the configuration directory defaults to:

| Operating System | Configuration Directory |
|---|---|
| Linux | `~/.config/ffuf/scraper/` |
| macOS | `~/Library/Application Support/ffuf/scraper/` |
| Windows | `%LOCALAPPDATA%\ffuf\scraper\` |

The exact path can depend on the environment and configuration.

### Example Directory Structure

```text
ffuf/
└── scraper/
    ├── website_info.json
    ├── http_urls.json
    ├── metadata.json
    └── custom_rules.json
```

Each JSON file represents a scraper rule group.

This organization allows different extraction rules to be maintained independently.

### Why Use Separate Rule Groups?

For example:

- `website_info.json` can contain HTML metadata rules.
- `http_urls.json` can contain URL extraction rules.
- `metadata.json` can contain application-specific rules.
- `custom_rules.json` can contain rules created for a particular testing environment.

This makes scraper configurations easier to maintain and reuse.

## 5. Understanding Scraper Rule Groups

A scraper rule group is a collection of related extraction rules.

Each group has a name and an activation setting.

Consider this example:

```json
{
    "active": true,
    "groupname": "website_info",
    "rules": []
}
```

### Understanding the Fields

| Field | Description |
|---|---|
| `active` | Determines whether the group is active by default |
| `groupname` | Identifies the scraper group |
| `rules` | Contains the extraction rules |

### Active Groups

When a scraper group has:

```json
"active": true
```

It is enabled by default.

When a group has:

```json
"active": false
```

It is disabled by default and can be explicitly activated through the `-scrapers` option.

### Example

```json
{
    "active": false,
    "groupname": "http_urls",
    "rules": []
}
```

This group will not run by default.

It can be activated with:

```bash
-scrapers "all,http_urls"
```

This loads the active-by-default groups and explicitly activates `http_urls`.

## 6. Understanding the `-scrapers` Option

The `-scrapers` option controls which scraper groups are active during a fuzzing operation.

### Basic Syntax

```bash
-scrapers GROUPS
```

By default, FFUF uses:

```text
all
```

This means all groups marked as active by default are loaded.

### Activating Default Groups

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -scrapers all
```

This uses the active-by-default scraper groups.

### Activating a Disabled Group

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -scrapers "all,http_urls"
```

This activates the default groups and the `http_urls` group.

### Activating Multiple Groups

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -scrapers "all,http_urls,website_info"
```

The group names are separated by commas.

### Important Consideration

The `-scrapers` option controls scraper groups, not individual rule names.

To organize individual rules, place them inside the appropriate JSON group.

## 7. Understanding Scraper Rule Structure

Each scraper rule defines what FFUF should search for and how the extracted information should be processed.

A typical rule looks like this:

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

### Understanding the Fields

| Field | Description |
|---|---|
| `name` | Name assigned to the extraction rule |
| `rule` | Expression used to identify information |
| `target` | Response component to inspect |
| `type` | Extraction method |
| `onlymatched` | Controls which FFUF responses are eligible |
| `action` | Defines what happens with extracted data |

These fields determine how each rule operates.

## 8. Understanding the `target` Field

The `target` field specifies which part of the HTTP response should be inspected.

FFUF supports three values:

| Value | Description |
|---|---|
| `headers` | Inspect HTTP response headers |
| `body` | Inspect HTTP response body |
| `all` | Inspect both headers and body |

### Example: Extracting from Response Headers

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

### Example: Extracting from Response Body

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

### Example: Inspecting Both

```json
{
    "name": "url",
    "rule": "https?:\\/\\/example\\.local[^\\s\"'<>]*",
    "target": "all",
    "type": "regexp",
    "onlymatched": true,
    "action": [
        "output"
    ]
}
```

This rule searches both response headers and body content.

## 9. Understanding Regular Expression Scrapers

Regular expressions are useful when the information you want to extract follows a recognizable text pattern.

FFUF uses the Go regular expression engine, which follows RE2 syntax.

### Basic Example

Suppose an HTTP response contains:

```text
Contact: admin@example.local
Support: support@example.local
```

A regular expression can identify email addresses:

```regex
[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}
```

### Creating a Scraper Rule

Create a file named:

```text
email_extraction.json
```

Add:

```json
{
    "active": false,
    "groupname": "email_extraction",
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

### Running the Rule

After placing the file in the scraper directory:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -scrapers "all,email_extraction"
```

FFUF searches eligible response bodies for matching email addresses.

### Important JSON Escaping Rule

Regular expressions stored in JSON must use valid JSON escaping.

For example:

```regex
\.
```

Must be represented as:

```json
"\\."
```

Otherwise, the JSON file may be invalid or the expression may not work as expected.

## 10. Understanding Query-Based Scrapers

Regular expressions are useful for text patterns, but they are often inconvenient for extracting structured HTML elements.

FFUF provides a second scraper type named:

```text
query
```

It uses jQuery-like selector syntax.

### Example HTML

```html
<html>
<head>
    <title>Admin Dashboard</title>
</head>
<body>
    <h1>Internal Portal</h1>
    <p>Welcome to the dashboard.</p>
</body>
</html>
```

To extract the page title, use:

```text
html>head>title
```

### Scraper Rule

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

### Example: Extracting Headings

To select heading elements, you can use:

```text
html>body>h1
```

A rule can be configured as:

```json
{
    "name": "page_heading",
    "rule": "html>body>h1",
    "target": "body",
    "type": "query",
    "onlymatched": true,
    "action": [
        "output"
    ]
}
```

### Comparing Extraction Methods

| Feature | `regexp` | `query` |
|---|---|---|
| Text pattern extraction | Yes | Not its primary purpose |
| HTML element selection | Possible but difficult | Yes |
| Response header extraction | Yes | No, use body for HTML selectors |
| Structured HTML inspection | Limited | More suitable |
| Custom text patterns | Yes | No |

Use regular expressions for recognizable text patterns and query selectors for HTML elements.

## 11. Understanding `onlymatched`

The `onlymatched` field controls which responses a scraper rule can inspect.

It accepts a Boolean value:

```json
"onlymatched": true
```

or:

```json
"onlymatched": false
```

### When `onlymatched` Is True

The scraper processes responses that pass FFUF's matching and filtering conditions.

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

This is useful when you only want to extract information from responses already considered interesting by FFUF.

### When `onlymatched` Is False

The scraper can inspect responses even when they would otherwise be filtered out by FFUF's normal matching and filtering rules.

For example, imagine that most responses return HTTP 404, but some of those responses contain interesting information.

A rule with:

```json
"onlymatched": false
```

can still inspect those responses.

If the rule finds information, that extraction can cause the response to be reported as a match.

### Comparison

| Setting | Behavior |
|---|---|
| `true` | Inspect responses that already qualify as FFUF matches |
| `false` | Inspect responses regardless of normal FFUF match/filter eligibility |

This distinction is particularly important when searching for information that may appear inside otherwise uninteresting responses.

## 12. Understanding the `action` Field

The `action` field defines what FFUF should do with extracted information.

Currently, the supported action is:

```json
"action": [
    "output"
]
```

This tells FFUF to display the extracted information in its output.

### Example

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

When the rule identifies a title, FFUF prints the extracted value.

### Important Limitation

The scraper's action system is currently limited.

It does not provide a general-purpose mechanism for automatically passing extracted values into later fuzzing requests.

The `action` field is structured to allow future functionality, but the currently documented action is `output`.

## 13. Creating a Complete Custom Scraper Group

Now combine the concepts from the previous sections into one custom scraper configuration.

Suppose you want to extract:

- HTML page titles.
- Email addresses.
- URLs.

Create a file named:

```text
custom_rules.json
```

Use the following configuration:

```json
{
    "active": false,
    "groupname": "custom_rules",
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
        },
        {
            "name": "email",
            "rule": "[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}",
            "target": "body",
            "type": "regexp",
            "onlymatched": true,
            "action": [
                "output"
            ]
        },
        {
            "name": "url",
            "rule": "https?:\\/\\/[^\\s\"'<>]+",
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

### Running the Custom Group

Place the file in:

```text
$XDG_CONFIG_HOME/ffuf/scraper/
```

Then execute:

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -scrapers "all,custom_rules"
```

FFUF loads the custom group and applies its extraction rules to eligible responses.

### Expected Extraction Categories

| Rule Name | Extracted Information |
|---|---|
| `html_title` | HTML page title |
| `email` | Email addresses |
| `url` | URLs |

The actual results depend on the content returned by the target application.

## 14. Using the `-scraperfile` Option

FFUF provides an option for specifying a custom scraper file path.

### Syntax

```bash
-scraperfile FILE
```

### Example

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -scraperfile ./custom_rules.json
```

This allows you to specify a custom scraper file without relying exclusively on the default scraper directory.

### When Is It Useful?

- Testing a temporary scraper configuration.
- Keeping engagement-specific rules in a project directory.
- Sharing custom scraper configurations.
- Separating personal rules from the default scraper collection.

The `-scrapers` option controls scraper groups, while `-scraperfile` specifies a custom scraper file path.

## 15. Understanding Scraper Output Limitations

Scraper results provide additional information, but they are not included in every output format.

An important limitation is that scraper data is not included in FFUF's CSV output.

This is because extracted values can have a variable number of results, which does not fit naturally into a conventional CSV structure.

### Example

One response might contain:

```text
email:
admin@example.local
```

Another response might contain:

```text
email:
admin@example.local
support@example.local
security@example.local
```

The number of extracted values differs between responses.

### Important Consideration

Do not assume that exporting FFUF results to CSV will preserve scraper output.

If extracted data is important, review the terminal output or use an appropriate output and logging workflow.

## 16. Practical Workflow

A structured workflow helps create and maintain scraper configurations.

### Step 1 — Identify the Information You Need

For example:

- Page titles.
- URLs.
- Email addresses.
- Application metadata.

### Step 2 — Choose the Extraction Method

Use:

```text
regexp
```

for recognizable text patterns.

Use:

```text
query
```

for HTML element selection.

### Step 3 — Choose the Response Target

Select:

```text
headers
```

```text
body
```

or:

```text
all
```

according to the information you want to extract.

### Step 4 — Configure `onlymatched`

Choose whether the rule should inspect only normal FFUF matches or also inspect responses that would otherwise be filtered.

### Step 5 — Create the JSON Rule Group

Create a JSON file containing the group definition and extraction rules.

### Step 6 — Validate the JSON

Use a JSON validator or Python:

```bash
python3 -m json.tool custom_rules.json
```

This checks whether the file contains valid JSON.

It does not guarantee that every regular expression or selector will behave as intended.

### Step 7 — Activate the Group

```bash
ffuf \
  -w wordlist.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -scrapers "all,custom_rules"
```

### Step 8 — Review Extracted Information

Examine the scraper output and investigate interesting findings manually.

## 17. Common Mistakes

| Mistake | Explanation | Solution |
|---|---|---|
| Invalid JSON | The scraper configuration cannot be parsed | Validate the JSON file |
| Incorrect regex escaping | JSON requires escaped backslashes | Use `\\` where necessary |
| Incorrect group name | The requested group cannot be activated as intended | Match `groupname` with the configured name |
| Group is inactive | The group is not loaded by default | Activate it through `-scrapers` |
| Incorrect `target` | The rule searches the wrong response component | Choose `headers`, `body`, or `all` |
| Incorrect extraction type | A selector is used as a regex or vice versa | Choose `regexp` or `query` |
| Unexpected missing results | `onlymatched` restricts eligible responses | Review its Boolean value |
| Expecting automatic token reuse | The current scraper action is limited to output | Use supported preflight/postflight features for dynamic request variables |
| Expecting scraper data in CSV | CSV output does not include scraper data | Review another suitable output workflow |
| Assuming extraction proves a vulnerability | Extracted text may be harmless or misleading | Verify findings manually |

## 18. Practical Exercise

Use a local test application or another explicitly authorized target.

### Task 1 — Create a Custom Scraper Directory

Locate FFUF's scraper configuration directory.

Create a new JSON file named:

```text
practice_scraper.json
```

### Task 2 — Extract HTML Titles

Create a rule that uses:

```text
html>head>title
```

Configure it with:

```json
"type": "query",
"target": "body",
"onlymatched": true
```

### Task 3 — Extract Email Addresses

Create a second rule using:

```regex
[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}
```

Use the `regexp` extraction type.

Remember to escape the backslashes correctly in JSON.

### Task 4 — Extract URLs

Create a rule that searches both response headers and bodies for URLs.

Use:

```json
"target": "all"
```

### Task 5 — Activate the Scraper Group

Run FFUF with:

```bash
-scrapers "all,practice_scraper"
```

Verify that the custom group is loaded.

### Task 6 — Compare `onlymatched` Settings

Create two versions of a rule:

```json
"onlymatched": true
```

and:

```json
"onlymatched": false
```

Compare which responses can be inspected.

### Task 7 — Compare Extraction Types

Use a query-based rule to extract an HTML title.

Use a regular-expression rule to extract an email address.

Explain why each method is appropriate for its task.

### Task 8 — Analysis

Answer these questions:

1. What is response extraction?
2. What is the purpose of FFUF's scraper system?
3. Where are scraper rules stored?
4. What is a scraper rule group?
5. What does the `active` field control?
6. What is the difference between `regexp` and `query`?
7. What does the `target` field define?
8. What is the purpose of `onlymatched`?
9. What does the `output` action do?
10. Why is scraper data not included in CSV output?
11. What is the purpose of `-scrapers`?
12. What does `-scraperfile` allow you to specify?

## 19. Key Takeaways

- FFUF includes a built-in response scraper.
- Scrapers extract additional information from HTTP responses.
- Scraper rules are stored in JSON files.
- Each JSON file represents a scraper rule group.
- `active` determines whether a group is enabled by default.
- `-scrapers` controls which groups are loaded.
- `-scraperfile` specifies a custom scraper file path.
- `regexp` extracts information using regular expressions.
- `query` uses jQuery-like selectors for HTML extraction.
- `target` selects response headers, body, or both.
- `onlymatched` controls whether normal FFUF matching and filtering conditions restrict extraction.
- The currently documented scraper action is `output`.
- Scraper data is not included in CSV output.
- Extracted information should always be reviewed and verified manually.

## 20. Next Lesson

In the next lesson, we will explore **Output Formats and Data Processing**.

We will learn how to save FFUF results in different formats, preserve useful response information, and process fuzzing output for further analysis.

## References

- [FFUF Official Documentation — Scraper](https://github.com/ffuf/ffuf/wiki/Scraper)
- [FFUF Official Documentation — Configuration](https://github.com/ffuf/ffuf/wiki/Configuration)
- [FFUF Official CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [Go Regular Expression Syntax — RE2](https://github.com/google/re2/wiki/Syntax)
- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>