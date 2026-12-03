# 36 - Scrapers and Data Extraction

> **FFUF Master Academy — Part 04: Advanced Features**

## 1. Introduction

Web fuzzing generates a large number of HTTP requests and responses.

However, identifying interesting responses is only one part of the testing process. Sometimes, the response body contains additional information that should be extracted and analyzed.

For example, a response may contain:

- Email addresses.
- URLs.
- API endpoints.
- HTML links.
- Resource paths.
- Technology identifiers.
- Other application-specific values.

Manually inspecting every response can become inefficient, especially during larger fuzzing operations.

FFUF provides a scraper mechanism that can extract additional information from matched HTTP responses.

This lesson explores:

- Understanding the scraper mechanism.
- Default scraper groups.
- Custom scraper configuration.
- Regular expression extraction.
- CSS-style selectors.
- Extracted data analysis.
- Practical scraping workflows.

All exercises must be performed against authorized lab applications.

## 2. What Is a Scraper?

A scraper is a component that extracts additional information from response content.

In FFUF, scrapers operate on matched responses and can identify useful data beyond the standard result fields.

Consider an HTTP response:

```html
<html>
<head>
    <title>Internal Portal</title>
</head>
<body>
    <a href="/dashboard">Dashboard</a>
    <a href="/admin">Administration</a>
    <a href="/api/users">User API</a>
</body>
</html>
```

A normal fuzzing result may tell you:

- The requested URL.
- The HTTP status code.
- The response size.
- The number of words.
- The response time.

A scraper can extract additional information, such as the links contained in the response.

This gives the tester more information for subsequent investigation.

## 3. How FFUF Scraping Works

Scraping is integrated into FFUF's response-processing workflow.

A simplified workflow:

```text
             Wordlist
                |
                v
          FFUF Input Engine
                |
                v
          HTTP Request
                |
                v
         Target Application
                |
                v
          HTTP Response
                |
                v
        Matcher and Filter
                |
                v
         Matched Response
                |
                v
           Scraper
                |
                v
       Extracted Information
                |
                v
        Result Processing
```

The important distinction is that scraping is performed on matched responses.

This means that matcher and filter configuration can influence which responses are available for extraction.

### 3.1 Why This Matters

Suppose a fuzzing operation generates 5,000 responses.

Only a small number may be interesting.

Instead of treating every response equally, FFUF can use its matching and filtering logic to identify relevant responses and extract additional information from them.

This helps reduce unnecessary analysis.

## 4. Default Scraper Groups

FFUF supports scraper groups.

The `-scrapers` option controls which scraper groups are active.

Syntax:

```text
-scrapers GROUPS
```

The default configuration activates all available scraper groups.

This allows FFUF to perform its configured extraction operations without requiring the user to manually select every group.

### 4.1 Selecting Scraper Groups

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -scrapers all
```

The `all` value activates all available scraper groups.

The actual groups and extraction rules depend on the installed FFUF version and its scraper definitions.

Do not assume that every FFUF installation has identical custom scraper definitions.

### 4.2 Inspecting Available Groups

To understand which scraper groups are available in your environment:

1. Check the installed FFUF documentation.
2. Inspect the scraper configuration directory.
3. Review the definitions supplied with your installed release.
4. Run a controlled test against a known response.

This is especially important when using a custom installation or configuration.

## 5. The `-scraperfile` Option

FFUF supports custom scraper configuration through the `-scraperfile` option.

Syntax:

```text
-scraperfile FILE_PATH
```

This option specifies a custom scraper file.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -scraperfile ./custom-scrapers.yaml
```

The file path points to the custom scraper definition used by FFUF.

### 5.1 Why Use Custom Scrapers?

Default extraction rules may not cover every application-specific requirement.

For example, a local application may expose custom identifiers:

```html
<div data-user-id="1024">
    User Profile
</div>
```

A custom scraper can be designed to identify application-specific patterns.

Other examples include:

- Internal resource identifiers.
- Custom API route formats.
- Application-specific metadata.
- Unique HTML attributes.
- Special response markers.

Custom scraping makes FFUF more adaptable to different application structures.

## 6. Understanding Regular Expression Extraction

Regular expressions provide a flexible way to identify text patterns.

A regular expression defines a pattern that can match specific strings.

For example, consider this response:

```html
<p>Contact: security@example.test</p>
<p>Support: support@example.test</p>
```

A regular expression can identify email-like strings:

```regex
[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}
```

The pattern contains several components:

| Component | Purpose |
|---|---|
| `[A-Za-z0-9._%+-]+` | Matches characters commonly used in the local part |
| `@` | Matches the separator |
| `[A-Za-z0-9.-]+` | Matches the domain portion |
| `\.` | Matches a literal dot |
| `[A-Za-z]{2,}` | Matches a suffix containing at least two letters |

The expression is illustrative and does not guarantee that every match is a valid email address.

### 6.1 Regex-Based Scraping

Regex-based extraction is useful when the information follows a recognizable text pattern.

Examples:

- Email-like strings.
- Version numbers.
- Resource identifiers.
- Custom tokens.
- URL patterns.

However, regular expressions do not understand the semantic meaning of the extracted content.

A match must still be validated.

## 7. Understanding CSS-Style Selectors

HTML documents have a structured representation.

CSS selectors can identify elements based on their tags, classes, IDs, and attributes.

Consider:

```html
<div class="user">
    <span class="username">alice</span>
</div>
```

The following selectors identify different elements:

| Selector | Target |
|---|---|
| `div` | All div elements |
| `.user` | Elements with the user class |
| `.username` | Elements with the username class |
| `#profile` | Element with the profile ID |
| `[data-user-id]` | Elements containing that attribute |

FFUF's scraper functionality supports CSS-style selectors as part of its extraction capabilities.

### 7.1 When CSS-Style Extraction Is Useful

CSS-style selectors are useful when the response contains structured HTML.

For example:

- Extracting links.
- Identifying page titles.
- Finding elements with specific classes.
- Extracting attribute values.
- Identifying application-specific HTML components.

Compared with regular expressions, selectors are often easier to maintain when the target information is tied to HTML structure.

## 8. Regular Expressions vs CSS-Style Selectors

Both approaches can extract information, but they are suited to different situations.

| Characteristic | Regular Expressions | CSS-Style Selectors |
|---|---|---|
| Primary purpose | Match text patterns | Identify HTML elements |
| Input structure | Text | Structured HTML |
| Pattern flexibility | Very flexible | Based on document structure |
| HTML awareness | No inherent HTML structure awareness | Uses element structure |
| Common use | Identifiers, emails, custom patterns | Links, classes, IDs, attributes |
| Main limitation | Complex patterns can become difficult to maintain | Depends on HTML structure |

### 8.1 Choosing the Right Approach

Use regular expressions when:

- The target value follows a predictable text pattern.
- The response is not necessarily HTML.
- You need to identify custom identifiers.

Use CSS-style selectors when:

- The response contains HTML.
- The information is associated with specific elements.
- You need to extract element content or attributes.

The best approach depends on the structure of the response.

## 9. Understanding the Scraper Configuration Directory

FFUF maintains configuration and supporting files under its application configuration directory.

On systems using the XDG configuration convention, the default location is:

```text
$XDG_CONFIG_HOME/ffuf/
```

When `XDG_CONFIG_HOME` is not explicitly configured, the common Linux default is:

```text
~/.config/ffuf/
```

The scraper-related directory is:

```text
$XDG_CONFIG_HOME/ffuf/scraper/
```

This directory is used to store scraper rules and definitions.

### 9.1 Why This Directory Matters

Understanding the configuration directory helps when:

- Inspecting available scraper definitions.
- Managing custom scraper files.
- Understanding how FFUF organizes supporting configuration.
- Troubleshooting scraper-related problems.

The directory layout may differ across operating systems because the XDG configuration location is platform-dependent.

## 10. Scraping and Matcher Configuration

Scrapers work with FFUF's response-selection process.

Matchers determine which responses qualify as results.

Filters exclude responses from the result set.

This distinction matters because scraping matched responses is not the same as scraping every response received by the application.

### 10.1 Example

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -mc 200 \
  -scrapers all
```

In this example:

1. FFUF processes the input wordlist.
2. Requests are sent to the target.
3. Responses are evaluated.
4. The matcher selects responses with status code `200`.
5. The scraper processes the matched responses.

### 10.2 Adding Filters

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -mc 200 \
  -fs 0 \
  -scrapers all
```

Here:

- `-mc 200` selects status code `200`.
- `-fs 0` excludes responses with a size of zero.
- `-scrapers all` enables all available scraper groups.

The final result set depends on the combined selection logic.

## 11. Scraping and Output Processing

Scraping is only one part of a complete data extraction workflow.

After extracting information, you may want to:

- Save the results.
- Organize extracted values.
- Remove duplicates.
- Compare values across responses.
- Generate reports.
- Perform additional validation.

FFUF provides several output formats.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -scrapers all \
  -o results.json \
  -of json
```

This saves the fuzzing results in JSON format.

### 11.1 JSON Output

JSON is useful for structured analysis.

A processing script can read the saved output and organize the information for reporting.

For example, Python can be used to:

- Read the JSON file.
- Extract result URLs.
- Collect status codes.
- Organize response metadata.
- Generate summaries.

Do not assume that every scraper extraction is automatically represented in every output format.

Inspect the actual output produced by your installed FFUF version.

### 11.2 Preserving Response Bodies

The `-od` option stores matched response bodies in a directory.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -od ./matched-responses
```

This can be useful when you need to revisit the actual response content after the fuzzing operation.

It provides a separate way to preserve material for later inspection.

## 12. Practical Data Extraction Workflow

A structured extraction workflow can be organized into several stages.

### Stage 1 — Identify the Target

Determine which local application and endpoints are included in the test.

### Stage 2 — Generate Requests

Use FFUF with an appropriate wordlist and FUZZ position.

### Stage 3 — Select Responses

Configure matchers and filters to identify relevant responses.

### Stage 4 — Extract Additional Information

Use available scraper groups or a custom scraper definition.

### Stage 5 — Preserve Results

Save the output in a suitable format and preserve response bodies when necessary.

### Stage 6 — Analyze Extracted Values

Review extracted information and remove irrelevant or duplicate values.

### Stage 7 — Validate Findings

Confirm that extracted values are meaningful and relevant to the application.

Workflow:

```text
Target Application
        |
        v
    FFUF Scan
        |
        v
 Response Selection
        |
        v
     Scraping
        |
        v
 Extracted Values
        |
        v
   Data Storage
        |
        v
  Data Analysis
        |
        v
    Validation
```

## 13. Common Problems

| Problem | Possible explanation |
|---|---|
| No extracted information | Responses may not contain matching patterns |
| Custom scraper is not loaded | Incorrect file path or configuration |
| Expected values are missing | Matcher or filter configuration may exclude relevant responses |
| Unexpected values are extracted | The extraction pattern may be too broad |
| HTML extraction behaves unexpectedly | The response structure may differ from the selector assumptions |
| Output does not contain expected data | The selected output format may not preserve the information you expected |

### 13.1 Incorrect Scraper File Path

Verify that the file exists and that FFUF can read it.

### 13.2 No Matching Content

A scraper cannot extract a value that does not exist in the response.

Inspect the actual response body before changing the extraction rule.

### 13.3 Overly Broad Regular Expressions

A broad regular expression may identify many irrelevant values.

Refine the expression and validate the extracted results.

### 13.4 Incorrect HTML Assumptions

A CSS selector depends on the structure of the HTML document.

Inspect the actual response rather than assuming that every page uses the same element structure.

## 14. Security and Data Handling

Scraping can expose information that is not immediately obvious from a normal fuzzing summary.

For example, response bodies may contain:

- Email addresses.
- Internal application paths.
- User identifiers.
- Session-related information.
- Configuration details.
- Sensitive application metadata.

### 14.1 Handle Extracted Data Carefully

Extracted values should be treated as application data.

Do not publish sensitive information in reports or repositories.

### 14.2 Validate Before Reporting

An extracted string is not automatically a security finding.

For example, an email-like string may be:

- A placeholder.
- A documentation example.
- A test value.
- An outdated reference.

Validate the information before drawing conclusions.

### 14.3 Authorized Testing

Perform extraction only against systems you own or are explicitly authorized to assess.

## 15. Practical Lab

### Lab Environment

Prepare:

- FFUF.
- A local web application.
- A small wordlist.
- A response containing HTML links.
- A response containing email-like strings.
- A custom scraper definition for the installed FFUF version.

Example target:

```text
http://127.0.0.1:8000
```

Example HTML response:

```html
<html>
<head>
    <title>Academy Lab</title>
</head>
<body>
    <a href="/dashboard">Dashboard</a>
    <a href="/admin">Admin</a>
    <a href="/api/status">API Status</a>

    <p>Contact: security@example.test</p>
</body>
</html>
```

### Task 1 — Run a Basic Scraping Scan

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -scrapers all
```

Observe the output.

Questions:

1. What information does FFUF display?
2. Does the response contain extractable information?
3. How does scraping complement ordinary fuzzing results?

### Task 2 — Inspect Available Scraper Definitions

Locate the FFUF configuration directory.

Inspect:

```text
$XDG_CONFIG_HOME/ffuf/scraper/
```

If the environment uses the default Linux configuration location, inspect:

```text
~/.config/ffuf/scraper/
```

Document:

- Available scraper files.
- Their organization.
- The types of extraction rules they contain.

### Task 3 — Examine Regular Expression Extraction

Use the example response containing email-like strings.

Study this expression:

```regex
[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}
```

Questions:

1. Which characters can appear before `@`?
2. What does `\.` represent?
3. Why should extracted values be validated?

### Task 4 — Examine CSS-Style Selectors

Use the HTML response from the lab.

Identify the elements using:

```css
a
```

```css
title
```

```css
[href]
```

```css
body
```

Document which elements each selector identifies.

### Task 5 — Configure a Custom Scraper

Create a custom scraper definition using the syntax supported by your installed FFUF version.

Use:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -scraperfile ./custom-scrapers.yaml
```

Verify that the custom file is loaded.

Do not assume that an arbitrary YAML structure is valid. Follow the scraper definition format provided by the installed FFUF release.

### Task 6 — Compare Scraper Selection

Run one scan with:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -scrapers all
```

Then run a scan using a selected scraper group supported by your installation.

Compare the extracted information.

### Task 7 — Combine Scraping with Matchers

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -mc 200 \
  -scrapers all
```

Observe how response selection affects the scraping workflow.

### Task 8 — Save Results

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w paths.txt \
  -scrapers all \
  -o results.json \
  -of json \
  -od ./matched-responses
```

Inspect:

- JSON output.
- Stored response bodies.
- Available result metadata.

Compare the stored response content with the extracted information.

### Task 9 — Analyze Extracted Data

Create a small analysis workflow.

Your analysis should:

- Identify extracted values.
- Remove duplicates.
- Separate URLs from other strings.
- Identify email-like values.
- Validate the results against the original response.

### Task 10 — Write a Technical Report

Include:

- Target configuration.
- Wordlist.
- Active scraper groups.
- Custom scraper configuration.
- Extraction patterns.
- Matcher and filter configuration.
- Extracted values.
- JSON output.
- Stored response bodies.
- Validation results.
- Final conclusions.

## 16. Key Takeaways

- Scrapers extract additional information from matched HTTP responses.
- Scraping complements normal FFUF result analysis.
- `-scrapers` controls active scraper groups.
- The default configuration activates all available scraper groups.
- `-scraperfile` specifies a custom scraper file.
- FFUF supports extraction using regular expressions and CSS-style selectors.
- Regular expressions identify text patterns.
- CSS-style selectors identify elements in structured HTML.
- Matcher and filter configuration influences which responses are available for scraping.
- The scraper configuration directory is located under the FFUF application configuration directory.
- JSON output can support further data analysis.
- `-od` can preserve matched response bodies.
- Extracted information must be validated before reporting.
- Always protect sensitive information collected during authorized testing.

## 17. Next Lesson

The next lesson explores:

**37 - Configuration and Environment**

Topics will include:

- Understanding FFUF configuration files.
- Default configuration locations.
- The `ffufrc` file.
- Loading custom configuration files.
- Configuration precedence.
- Environment-specific settings.
- Managing reusable configurations.
- Practical configuration exercises.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki — Scraper](https://github.com/ffuf/ffuf/wiki/Scraper)
- [FFUF Official Wiki — Configuration](https://github.com/ffuf/ffuf/wiki/Configuration)
- [FFUF Official CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Source Code — Scraper Package](https://github.com/ffuf/ffuf/tree/master/pkg/scraper)
- [MDN — Regular Expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions)
- [MDN — CSS Selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_selectors)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>