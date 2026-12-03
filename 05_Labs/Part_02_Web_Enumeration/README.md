# Part 02 — Web Enumeration

## Overview

This section focuses on discovering web application resources beyond basic directory and file fuzzing.

You will use FFUF to enumerate directories, files, extensions, virtual hosts, and HTTP parameters. The labs gradually introduce different HTTP request components and explain how to analyze responses to identify potentially interesting results.

The objective is not simply to generate requests. You will learn how to establish baselines, recognize false positives, verify candidate discoveries, and document your findings.

All practical exercises are designed around the local training environment:

```text
http://127.0.0.1:8000
```

**Authorization requirement:** Perform enumeration only against systems you own or have explicit permission to assess.

---

## Learning Objectives

By completing this section, you should be able to:

- Perform directory and file enumeration.
- Discover files with different extensions.
- Understand virtual hosting and Host-header fuzzing.
- Discover HTTP GET parameter names and values.
- Discover HTTP POST parameter names and values.
- Use appropriate wordlists for different enumeration tasks.
- Understand where FFUF inserts the `FUZZ` keyword.
- Establish response baselines.
- Use matchers and filters to reduce noise.
- Recognize false positives and misleading HTTP responses.
- Verify candidate discoveries manually.
- Save enumeration results in JSON format.
- Document findings in a structured manner.

---

## Lab Roadmap

| Lab | Title | Main Focus |
|---|---|---|
| 06 | [Directory Enumeration](06_Directory_Enumeration.md) | Discovering directories and application paths |
| 07 | [File Enumeration](07_File_Enumeration.md) | Discovering files and common resources |
| 08 | [Extension Enumeration](08_Extension_Enumeration.md) | Identifying files through extension fuzzing |
| 09 | [Virtual Host Discovery](09_Virtual_Host_Discovery.md) | Discovering virtual hosts through HTTP Host headers |
| 10 | [GET Parameter Discovery](10_GET_Parameter_Discovery.md) | Discovering query parameter names and values |
| 11 | [POST Parameter Discovery](11_POST_Parameter_Discovery.md) | Discovering parameters inside POST request bodies |

---

## Learning Path

Follow the labs in order.

### Stage 1 — Resource Discovery

**Labs 06–08**

Start with resources exposed through application paths.

You will investigate:

- Common directory names.
- Potentially exposed files.
- File extensions.
- Response differences between valid and invalid paths.

By the end of this stage, you should understand how to perform structured path-based enumeration.

### Stage 2 — Virtual Host Discovery

**Lab 09**

Move from URL path fuzzing to HTTP header fuzzing.

You will investigate:

- Virtual hosting.
- HTTP Host headers.
- DNS subdomain enumeration vs. VHost discovery.
- Default-host response behavior.
- Response baselines and filtering.
- FFUF autocalibration.

### Stage 3 — HTTP Parameter Discovery

**Labs 10–11**

Move from resource discovery to input discovery.

You will investigate:

- GET query parameters.
- POST request-body parameters.
- Parameter name discovery.
- Parameter value fuzzing.
- Multiple wordlists and custom keywords.
- Content-Type headers.
- Response verification.

---

## Lab Details

### Lab 06 — Directory Enumeration

**File:** `06_Directory_Enumeration.md`

Learn how to discover directories and application paths using FFUF.

Key topics:

- Directory wordlists.
- Basic directory fuzzing.
- Path prefixes.
- HTTP status codes.
- Response filtering.
- False-positive identification.
- Manual verification with curl.

### Lab 07 — File Enumeration

**File:** `07_File_Enumeration.md`

Learn how to identify potentially exposed files and common web resources.

Key topics:

- File wordlists.
- File discovery.
- Extension-based file enumeration.
- Common files such as `robots.txt` and `sitemap.xml`.
- Backup and configuration filename patterns.
- Response analysis.
- JSON output.

### Lab 08 — Extension Enumeration

**File:** `08_Extension_Enumeration.md`

Learn how to discover files by testing different extensions.

Key topics:

- The `-e` option.
- Multiple file extensions.
- Extension-only wordlists.
- DirSearch-compatible wordlists.
- The `-D` option.
- Custom keyword considerations.
- False-positive reduction.

### Lab 09 — Virtual Host Discovery

**File:** `09_Virtual_Host_Discovery.md`

Learn how to identify potential virtual hosts by changing the HTTP Host header.

Key topics:

- Virtual hosting.
- HTTP Host headers.
- DNS subdomain enumeration vs. VHost discovery.
- The `-H` option.
- Hostname wordlists.
- Default-host baselines.
- Response filtering.
- Autocalibration with `-ac` and `-ach`.
- Manual verification.

**Environment limitation:** The local training server does not implement meaningful Host-header-based virtual host routing. The local exercises demonstrate request construction and response comparison, not guaranteed virtual host discoveries.

### Lab 10 — GET Parameter Discovery

**File:** `10_GET_Parameter_Discovery.md`

Learn how to discover parameters transmitted through URL query strings.

Key topics:

- GET query strings.
- Parameter names vs. parameter values.
- Parameter name fuzzing.
- Parameter value fuzzing.
- Custom keywords.
- Multiple parameter combinations.
- URL encoding.
- Baseline comparison.
- Manual verification.

### Lab 11 — POST Parameter Discovery

**File:** `11_POST_Parameter_Discovery.md`

Learn how to discover parameters transmitted inside POST request bodies.

Key topics:

- POST request structure.
- The `-X` option.
- The `-d` option.
- Form URL-encoded data.
- Content-Type headers.
- POST parameter name discovery.
- POST parameter value fuzzing.
- Multiple wordlists.
- JSON request construction.
- Baseline comparison and manual verification.

**Environment limitation:** The local training server does not implement a comprehensive POST parameter processing system or general-purpose JSON request-body processing. Some exercises demonstrate request construction and response comparison rather than complete application behavior.

---

## Local Lab Environment

The labs use the following local target:

```text
http://127.0.0.1:8000
```

Start the training server:

```bash
cd ffuf-lab/server
python3 server.py
```

On Windows:

```powershell
cd ffuf-lab/server
python server.py
```

Verify connectivity:

```bash
curl -i http://127.0.0.1:8000/
```

Return to the workspace:

```bash
cd ffuf-lab
```

### Workspace Structure

```text
ffuf-lab/
├── server/
│   └── server.py
├── wordlists/
│   ├── directories.txt
│   ├── files.txt
│   ├── parameters.txt
│   ├── api-endpoints.txt
│   ├── output-lab.txt
│   ├── query-values.txt
│   ├── page-values.txt
│   ├── categories.txt
│   └── vhosts.txt
├── results/
└── README.md
```

Some wordlists are introduced or created during the exercises. Make sure the required wordlist exists before running its corresponding command.

### Known Application Routes

The local training application includes the following known routes:

| Route | Purpose |
|---|---|
| `/` | Main page |
| `/admin` | Administrative route |
| `/dashboard` | Dashboard route |
| `/login` | Login route |
| `/robots.txt` | Robots resource |
| `/api/status` | API status |
| `/api/users` | User API |
| `/api/products` | Product API |
| `/search` | Search route |
| `/api/search` | API search route |

These routes describe the known training environment. They do not imply that every route implements production-level application behavior.

---

## Essential FFUF Commands

### Directory Enumeration

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

### File Enumeration

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ
```

### Extension Enumeration

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.html,.txt,.json
```

### Virtual Host Discovery

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ.example.test"
```

### GET Parameter Name Discovery

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u 'http://127.0.0.1:8000/search?FUZZ=test'
```

### GET Parameter Value Fuzzing

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u 'http://127.0.0.1:8000/search?category=FUZZ'
```

### POST Parameter Name Discovery

```bash
ffuf \
  -w wordlists/parameters.txt \
  -X POST \
  -d 'FUZZ=test' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -u http://127.0.0.1:8000/login
```

### POST Parameter Value Fuzzing

```bash
ffuf \
  -w wordlists/query-values.txt \
  -X POST \
  -d 'username=FUZZ' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -u http://127.0.0.1:8000/login
```

### JSON Output

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o results/enumeration.json \
  -of json
```

---

## Core Concepts

| Concept | Description |
|---|---|
| Wordlist | A collection of candidate inputs used during fuzzing. |
| `FUZZ` | The default keyword identifying an insertion point. |
| Custom Keyword | A named insertion point associated with a wordlist. |
| Directory Enumeration | Discovering potential application directories. |
| File Enumeration | Discovering potentially accessible files. |
| Extension Enumeration | Testing file extensions. |
| Virtual Host | A hostname served by a web server through virtual hosting. |
| GET Parameter | A parameter commonly transmitted in a URL query string. |
| POST Parameter | A parameter transmitted inside a POST request body. |
| Baseline | A reference response used for comparison. |
| Matcher | A rule used to include responses based on selected characteristics. |
| Filter | A rule used to exclude responses based on selected characteristics. |
| False Positive | A result that appears interesting but is not a genuine discovery. |
| Manual Verification | Repeating and inspecting a candidate request independently. |

---

## Response Analysis

Do not rely on a single HTTP status code when interpreting FFUF results.

Consider multiple response characteristics:

| Characteristic | What to Investigate |
|---|---|
| Status code | Does the response indicate a different outcome? |
| Size | Does the response body length change? |
| Word count | Does the amount of returned text change? |
| Line count | Does the response structure change? |
| Response time | Is there a meaningful timing difference? |
| Headers | Are there different content types or application headers? |
| Body | Does the returned content differ meaningfully? |
| Redirect | Does the application redirect to another resource? |

A successful HTTP response does not automatically prove that a directory, file, virtual host, or parameter exists.

Establish a baseline, compare responses, and manually verify interesting results.

---

## Local Environment Limitations

The training server is intentionally limited and should not be treated as a complete production web application.

| Area | Limitation |
|---|---|
| Virtual Hosts | No meaningful Host-header-based virtual host routing. |
| POST Processing | No comprehensive POST parameter processing system. |
| Authentication | No complete real authentication and session implementation. |
| JSON Requests | No general-purpose JSON request-body processing. |
| Parameter Validation | No comprehensive parameter validation. |
| Recursive Discovery | No realistic nested path structure for extensive recursive enumeration. |
| File Discovery | Not every illustrative filename corresponds to a physical file. |
| API Behavior | API routes are predefined rather than a complete production API. |

Some exercises focus on understanding FFUF request construction and response analysis.

Do not report a feature as discovered or verified when the local application does not implement the corresponding behavior.

---

## Recommended Workflow

Use the following process when performing web enumeration:

1. Identify the authorized target.
2. Verify that the target is reachable.
3. Identify the resource or request component to investigate.
4. Select an appropriate wordlist.
5. Establish a baseline response.
6. Run a controlled FFUF scan.
7. Compare response characteristics.
8. Apply appropriate matchers or filters.
9. Investigate interesting results manually.
10. Save the results.
11. Document verified observations.
12. Continue with the next enumeration stage.

This workflow helps keep enumeration structured and reproducible.

---

## Completion Checklist

### Directory and File Discovery

- [ ] Completed Lab 06 — Directory Enumeration.
- [ ] Completed Lab 07 — File Enumeration.
- [ ] Completed Lab 08 — Extension Enumeration.

### Virtual Host Discovery

- [ ] Completed Lab 09 — Virtual Host Discovery.
- [ ] Understood the HTTP Host header.
- [ ] Distinguished VHost discovery from DNS enumeration.
- [ ] Tested response baselines.
- [ ] Explored autocalibration.

### Parameter Discovery

- [ ] Completed Lab 10 — GET Parameter Discovery.
- [ ] Completed Lab 11 — POST Parameter Discovery.
- [ ] Distinguished parameter names from values.
- [ ] Tested GET parameter fuzzing.
- [ ] Tested POST parameter fuzzing.
- [ ] Used custom keywords.
- [ ] Compared form-encoded and JSON request formats.

### Analysis and Documentation

- [ ] Established response baselines.
- [ ] Used appropriate matchers and filters.
- [ ] Identified potential false positives.
- [ ] Verified interesting responses manually.
- [ ] Saved results in JSON format.
- [ ] Documented observations.
- [ ] Reviewed local environment limitations.

---

## Knowledge Review

Before moving to Part 03, make sure you can answer these questions:

1. What is the difference between directory enumeration and file enumeration?
2. How does extension enumeration work?
3. What is the purpose of the HTTP Host header?
4. How does VHost discovery differ from DNS subdomain enumeration?
5. What is the difference between GET and POST parameters?
6. How can you fuzz parameter names and values separately?
7. Why is a response baseline important?
8. What is the difference between a matcher and a filter?
9. Why is manual verification necessary?
10. Why should enumeration results be documented?

---

## Next Section

<text-placeholder></text-placeholder>

**Part 03 — Request Fuzzing**

In the next section, you will move beyond paths and parameters and begin fuzzing different components of HTTP requests.

Topics include:

- HTTP header fuzzing.
- Cookie fuzzing.
- POST body fuzzing.
- JSON request fuzzing.
- HTTP method fuzzing.
- Authentication fuzzing.

You will learn how to manipulate request components systematically and understand how applications respond to different HTTP inputs.

---

## Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Request Options](https://github.com/ffuf/ffuf/wiki/Request-options)
- [FFUF Matching and Filtering](https://github.com/ffuf/ffuf/wiki#matching-and-filtering)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Part 02 — Web Enumeration<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>