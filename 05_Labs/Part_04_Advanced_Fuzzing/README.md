# Part 04 — Advanced Fuzzing

## Overview

Welcome to Part 04 of the FFUF Master Academy.

In this section, you will move beyond basic web enumeration and learn advanced fuzzing techniques.

You will explore how FFUF combines multiple input sources, executes different fuzzing modes, analyzes HTTP responses, calibrates results, performs recursive discovery, transforms payloads, generates custom inputs, and reuses raw HTTP requests.

The goal is to develop a structured approach to advanced web fuzzing.

This section contains **10 practical labs**, progressing from multiple wordlist operations to complete raw HTTP request fuzzing workflows.

---

## Learning Objectives

By completing this section, you will learn how to:

- Use multiple wordlists in a single fuzzing operation.
- Understand Clusterbomb, Pitchfork, and Sniper modes.
- Calculate request counts and estimate scan volume.
- Combine advanced matchers and filters.
- Reduce false positives with automatic calibration.
- Perform recursive directory fuzzing.
- Transform payloads using built-in encoders.
- Generate inputs dynamically with custom commands.
- Reuse raw HTTP requests for complex fuzzing operations.
- Analyze results and verify interesting responses.
- Build controlled and reproducible fuzzing workflows.

---

## Labs

| Lab | Title | Difficulty | Status |
|---:|---|---|---|
| 18 | Multiple Wordlist Fuzzing | Intermediate | Completed |
| 19 | Clusterbomb Operations | Intermediate | Completed |
| 20 | Pitchfork Operations | Intermediate | Completed |
| 21 | Sniper Operations | Intermediate | Completed |
| 22 | Advanced Matching and Filtering | Intermediate | Completed |
| 23 | Autocalibration | Intermediate | Completed |
| 24 | Recursive Fuzzing | Advanced | Completed |
| 25 | Encoding and Payload Transformation | Advanced | Completed |
| 26 | Custom Input Sources | Advanced | Completed |
| 27 | Raw HTTP Request Fuzzing | Advanced | Completed |

---

## Learning Path

Follow the labs in order.

### Stage 1 — Multiple Input Sources

**Labs 18–20**

Learn how FFUF handles multiple wordlists and combines their values.

Topics:

- Multiple `-w` arguments.
- Custom keyword assignment.
- Clusterbomb mode.
- Pitchfork mode.
- Cartesian product combinations.
- Lockstep input pairing.
- Request count calculations.

**Expected outcome:** Understand how multiple input sources affect the generated requests.

### Stage 2 — Advanced Fuzzing Modes

**Lab 21**

Learn how Sniper mode operates across multiple fuzzing positions.

Topics:

- Sniper mode.
- Multiple fuzzing positions.
- One-at-a-time testing.
- Request count estimation.
- Comparison with Clusterbomb and Pitchfork.

**Expected outcome:** Select the appropriate fuzzing mode based on the relationship between input values and request positions.

### Stage 3 — Response Analysis and Calibration

**Labs 22–23**

Learn how to distinguish meaningful responses from noise.

Topics:

- Status-code matchers.
- Response-size filters.
- Word-count and line-count filters.
- Regular-expression matching.
- Matcher and filter combinations.
- Automatic calibration.
- Per-host calibration.
- False-positive reduction.

**Expected outcome:** Build more reliable response-analysis workflows.

### Stage 4 — Recursive Discovery

**Lab 24**

Learn how to discover additional content through recursive fuzzing.

Topics:

- Recursive fuzzing.
- Recursion depth.
- Default recursion strategy.
- Greedy recursion strategy.
- Recursive request volume.
- Performance considerations.
- Result verification.

**Expected outcome:** Understand how FFUF can discover additional directories through recursive enumeration.

### Stage 5 — Payload Transformation

**Lab 25**

Learn how to transform payloads before sending them.

Topics:

- URL encoding.
- Base64 encoding and decoding.
- Hex encoding and decoding.
- JSON escaping.
- XML escaping.
- Unicode transformations.
- Encoder chains.
- Multiple keyword transformations.
- Pencode integration.

**Expected outcome:** Understand how payload representation can affect HTTP requests and application behavior.

### Stage 6 — Custom Input Generation

**Lab 26**

Learn how to generate fuzzing inputs dynamically.

Topics:

- `-input-cmd`.
- `-input-num`.
- `FFUF_NUM`.
- Custom keyword assignment.
- Shell selection.
- Python input generators.
- External tool integration.
- Generator validation.

**Expected outcome:** Build custom input sources without relying exclusively on static wordlists.

### Stage 7 — Raw HTTP Request Fuzzing

**Lab 27**

Learn how to reuse complete HTTP requests.

Topics:

- Raw HTTP request structure.
- `-request`.
- `-request-proto`.
- Request path fuzzing.
- Query parameter fuzzing.
- Header fuzzing.
- Cookie fuzzing.
- POST body fuzzing.
- JSON request fuzzing.
- Capturing requests from intercepting proxies.

**Expected outcome:** Perform fuzzing against realistic request structures while preserving important HTTP metadata.

---

## Recommended Lab Workspace

Continue using the workspace created in Part 01.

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
│   ├── sort-values.txt
│   ├── auth-usernames.txt
│   ├── auth-passwords.txt
│   ├── auth-parameter-names.txt
│   ├── auth-password-parameters.txt
│   ├── http-methods.txt
│   ├── user-agents.txt
│   ├── cookie-values.txt
│   ├── session-values.txt
│   └── roles.txt
├── requests/
│   ├── search-request.txt
│   ├── path-request.txt
│   ├── query-request.txt
│   ├── header-request.txt
│   ├── cookie-request.txt
│   ├── post-request.txt
│   └── json-request.txt
├── results/
└── README.md
```

**Note:** Some wordlists and request templates are created during the exercises. The workspace listing represents the recommended structure, not a guarantee that every file already exists.

---

## Local Training Environment

The local training application runs at:

```text
http://127.0.0.1:8000
```

Known routes include:

| Route | Purpose |
|---|---|
| `/` | Application root |
| `/admin` | Administrative route |
| `/dashboard` | Dashboard route |
| `/login` | Login route |
| `/robots.txt` | Robots file |
| `/api/status` | API status |
| `/api/users` | User endpoint |
| `/api/products` | Product endpoint |
| `/search` | Search route |
| `/api/search` | API search route |

### Starting the Server

Navigate to:

```bash
cd ffuf-lab/server
```

Linux:

```bash
python3 server.py
```

Windows:

```powershell
python server.py
```

Verify connectivity:

```bash
curl -i http://127.0.0.1:8000/
```

### Environment Limitations

The training server is intentionally limited.

It does not provide:

- A complete authentication and session-management system.
- Comprehensive POST parameter processing.
- General-purpose JSON request-body processing.
- Meaningful Host-header-based virtual-host routing.
- A full REST API with arbitrary resource identifiers.
- Realistic nested directory structures for recursive discovery.
- Comprehensive application-level validation for every header and cookie.

Some exercises therefore focus on request construction, input generation, and response comparison rather than guaranteed application behavior.

Do not treat an HTTP 200 response as proof that a resource exists or that a payload was successfully processed.

---

## Essential Commands

### Multiple Wordlists

```bash
ffuf \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -u "http://127.0.0.1:8000/search?category=CATEGORY&page=PAGE"
```

### Clusterbomb

```bash
ffuf \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -u "http://127.0.0.1:8000/search?category=CATEGORY&page=PAGE" \
  -mode clusterbomb
```

### Pitchfork

```bash
ffuf \
  -w wordlists/auth-usernames.txt:USER \
  -w wordlists/auth-passwords.txt:PASS \
  -u "http://127.0.0.1:8000/login?username=USER&password=PASS" \
  -mode pitchfork
```

### Sniper

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u "http://127.0.0.1:8000/search?query=FUZZ&page=FUZZ" \
  -mode sniper
```

### Advanced Filtering

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -fc 404 \
  -fs 0
```

### Autocalibration

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -ac
```

### Recursive Fuzzing

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2
```

### Payload Encoding

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -enc 'FUZZ:urlencode'
```

### Custom Input Generation

```bash
ffuf \
  -input-cmd 'seq 1 20' \
  -input-num 20 \
  -u "http://127.0.0.1:8000/search?q=FUZZ"
```

### Raw HTTP Request

```bash
ffuf \
  -w wordlists/query-values.txt \
  -request requests/search-request.txt \
  -request-proto http
```

These commands are starting points. Adjust the input source, request template, matchers, filters, and rate according to the authorized target and test objective.

---

## Core Concepts

| Concept | Description |
|---|---|
| Multiple Wordlists | Uses multiple input collections in one operation. |
| Clusterbomb | Tests combinations from multiple input lists. |
| Pitchfork | Pairs inputs by their corresponding positions. |
| Sniper | Tests fuzzing positions one at a time. |
| Matchers | Select responses based on configured conditions. |
| Filters | Exclude responses that match configured conditions. |
| Autocalibration | Helps identify and suppress common baseline responses. |
| Recursive Fuzzing | Continues discovery into identified directories. |
| Encoding | Transforms payloads before sending requests. |
| Custom Input | Generates payloads through commands. |
| Raw Requests | Uses saved HTTP request templates. |

---

## Response Analysis Workflow

Advanced fuzzing produces more requests and potentially more response noise.

Use a consistent analysis process:

1. Establish a baseline response.
2. Select an appropriate input source.
3. Choose the correct fuzzing mode.
4. Estimate the expected request count.
5. Configure matchers and filters.
6. Use calibration when appropriate.
7. Run a controlled scan.
8. Save results in JSON format.
9. Identify unusual responses.
10. Verify interesting results manually.
11. Document findings and limitations.

### Recommended Output Format

```bash
-o results/advanced-scan.json -of json
```

JSON output is particularly useful for later automation and structured reporting.

---

## Performance and Request Management

Advanced fuzzing can significantly increase request volume.

Before executing a scan, consider:

- Number of entries in each wordlist.
- Number of fuzzing positions.
- Selected fuzzing mode.
- Recursive depth.
- Number of discovered directories.
- Number of generated payloads.
- Thread count.
- Request rate.
- Response time and server capacity.

Useful options include:

| Option | Purpose |
|---|---|
| `-t` | Controls concurrent threads. |
| `-rate` | Limits requests per second. |
| `-maxtime` | Limits total scan duration. |
| `-maxtime-job` | Limits individual job duration. |

Start with small inputs and conservative settings.

Increase scan volume only when the target can safely handle it.

---

## Responsible Fuzzing

Advanced fuzzing can generate a large number of requests and may affect application availability.

Always:

- Test only authorized targets.
- Use synthetic credentials and session values.
- Avoid destructive HTTP methods on real resources.
- Keep request rates appropriate.
- Avoid exposing captured tokens and cookies.
- Validate generated payloads.
- Stop scans when unexpected service impact occurs.
- Preserve logs and document your testing scope.

The purpose of this academy is to build technical understanding and responsible assessment practices.

---

## Completion Checklist

### Input Sources and Fuzzing Modes

- [ ] Completed Lab 18 — Multiple Wordlist Fuzzing.
- [ ] Completed Lab 19 — Clusterbomb Operations.
- [ ] Completed Lab 20 — Pitchfork Operations.
- [ ] Completed Lab 21 — Sniper Operations.

### Response Analysis

- [ ] Completed Lab 22 — Advanced Matching and Filtering.
- [ ] Completed Lab 23 — Autocalibration.

### Advanced Techniques

- [ ] Completed Lab 24 — Recursive Fuzzing.
- [ ] Completed Lab 25 — Encoding and Payload Transformation.
- [ ] Completed Lab 26 — Custom Input Sources.
- [ ] Completed Lab 27 — Raw HTTP Request Fuzzing.

### Practical Skills

- [ ] Can calculate request volume for multiple input sources.
- [ ] Can select an appropriate fuzzing mode.
- [ ] Can configure matchers and filters.
- [ ] Can use automatic calibration.
- [ ] Can perform recursive fuzzing.
- [ ] Can transform payloads.
- [ ] Can generate custom inputs.
- [ ] Can reuse raw HTTP requests.
- [ ] Can save and analyze JSON results.
- [ ] Can verify findings manually.
- [ ] Can manage request volume responsibly.

---

## Knowledge Review

Before moving to Part 05, make sure you can explain:

1. The difference between Clusterbomb, Pitchfork, and Sniper.
2. How multiple wordlists affect request volume.
3. How matchers and filters affect result visibility.
4. Why baseline responses matter.
5. How automatic calibration helps reduce noise.
6. How recursive fuzzing discovers additional paths.
7. How encoding changes payload representation.
8. How custom input commands generate payloads.
9. How `FFUF_NUM` can be used in input generation.
10. How raw HTTP request files preserve request structure.
11. Why manual verification is necessary.
12. How to control scan performance and request volume.

---

## Next Section

**Part 05 — Real-World Web Assessment**

In the next section, you will apply the techniques learned so far to more realistic assessment workflows.

You will work through:

- Web application assessment.
- API endpoint discovery.
- Authentication and session assessment.
- Virtual host assessment.
- Hidden content discovery.
- Advanced parameter assessment.
- Multi-stage web enumeration.
- Complete web assessment workflows.

The focus will shift from learning individual FFUF features to combining them in practical assessment scenarios.

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Part 04 — Advanced Fuzzing<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>