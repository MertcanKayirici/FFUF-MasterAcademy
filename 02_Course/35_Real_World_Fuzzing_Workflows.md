# 35 - Real World Fuzzing Workflows

> **FFUF Master Academy — Course 35**

## 1. Introduction

Throughout this academy, we have explored FFUF's core features, request construction, input methods, response analysis, filtering, authentication, and operational security.

The next step is combining these techniques into complete fuzzing workflows.

In real-world assessments, fuzzing rarely consists of a single command. A structured workflow usually involves:

1. Understanding the target application.
2. Identifying the authorized attack surface.
3. Selecting an appropriate fuzzing technique.
4. Preparing wordlists and requests.
5. Executing controlled fuzzing operations.
6. Analyzing responses.
7. Validating interesting results.
8. Documenting findings.

This lesson demonstrates how to organize those activities into practical workflows.

All examples use fictional targets. Execute them only against systems you own or have explicit authorization to test.

## 2. Workflow Planning

Before running FFUF, define the objective of the assessment.

Different objectives require different input locations, request structures, and analysis techniques.

### Common Fuzzing Objectives

| Objective | Input Location | Typical Technique |
|---|---|---|
| Directory discovery | URL path | Directory fuzzing |
| File discovery | URL path and extension | Extension fuzzing |
| Virtual host discovery | HTTP Host header | Header fuzzing |
| Parameter discovery | URL query or request body | Parameter-name fuzzing |
| Parameter testing | Parameter value | Parameter-value fuzzing |
| API endpoint discovery | URL path | API fuzzing |
| JSON input testing | Request body | JSON fuzzing |
| Authenticated discovery | Headers or cookies | Authenticated fuzzing |

### Example Assessment Structure

```text
Web Application Assessment
│
├── 01 - Scope Definition
│
├── 02 - Application Mapping
│
├── 03 - Directory Discovery
│
├── 04 - File Discovery
│
├── 05 - Virtual Host Discovery
│
├── 06 - Parameter Discovery
│
├── 07 - API Discovery
│
├── 08 - Response Analysis
│
└── 09 - Reporting
```

This structure provides a logical sequence for organizing the work.

Not every assessment requires every stage. Select only the activities relevant to the authorized scope and objective.

## 3. Prepare the Testing Environment

A consistent environment makes fuzzing operations easier to reproduce.

### Step 1 — Verify FFUF

```bash
ffuf -V
```

### Step 2 — Review Available Options

```bash
ffuf -h
```

### Step 3 — Prepare a Working Directory

```bash
mkdir -p ffuf-assessment/{wordlists,results,logs,configs}
```

Resulting structure:

```text
ffuf-assessment/
│
├── wordlists/
│
├── results/
│
├── logs/
│
└── configs/
```

### Step 4 — Prepare a Focused Wordlist

Example:

```text
admin
login
dashboard
api
assets
uploads
backup
docs
```

Save it as:

```text
wordlists/directories.txt
```

### Step 5 — Record the Target

```text
Target:
    https://staging.example.local

Authorization:
    Approved staging environment

Testing Objective:
    Content discovery

Request Limit:
    5 requests per second
```

The target and limits must come from the actual assessment authorization.

## 4. Workflow 01 — Directory Discovery

Directory discovery is one of the most common FFUF workflows.

The objective is to identify accessible paths that may not be linked from the application's visible navigation.

### Step 1 — Select a Wordlist

```bash
cat wordlists/directories.txt
```

### Step 2 — Run Basic Directory Fuzzing

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://staging.example.local/FUZZ
```

The `FUZZ` keyword represents each candidate path.

### Step 3 — Apply Response Matching

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://staging.example.local/FUZZ \
  -mc 200,204,301,302,403
```

This displays responses with the selected status codes.

### Step 4 — Reduce Known Noise

Suppose the application returns a consistent response size for nonexistent paths.

You can exclude that response size:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://staging.example.local/FUZZ \
  -mc all \
  -fs 1234
```

The value `1234` is illustrative. Determine the actual baseline from the authorized target.

### Step 5 — Save Results

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://staging.example.local/FUZZ \
  -mc 200,204,301,302,403 \
  -o results/directories.json \
  -of json
```

### Step 6 — Review Interesting Responses

Pay attention to:

- Unexpected HTTP status codes.
- Redirect destinations.
- Different response sizes.
- Different response word counts.
- Authentication requirements.
- Application-specific error messages.

A discovered path is an observation, not automatically a vulnerability.

## 5. Workflow 02 — File and Extension Discovery

Some applications expose files with predictable extensions.

The objective is to identify files associated with the application's technology and functionality.

### Step 1 — Prepare a Filename Wordlist

Example:

```text
config
database
backup
settings
robots
sitemap
```

### Step 2 — Test Common Extensions

```bash
ffuf \
  -w wordlists/files.txt \
  -u https://staging.example.local/FUZZ \
  -e .txt,.json,.xml,.bak
```

The `-e` option adds the specified extensions to the input candidates.

### Step 3 — Analyze Results

Review:

- Response status.
- Content type.
- Content length.
- Redirect behavior.
- Whether the response is an application page or an actual file.

### Step 4 — Handle Sensitive Findings Carefully

If a potential backup or configuration file is discovered, document its URL and response metadata.

Do not download or distribute sensitive contents unless explicitly authorized.

## 6. Workflow 03 — Recursive Directory Discovery

Recursive fuzzing can identify additional paths inside discovered directories.

For example, discovering `/admin/` may justify testing paths beneath that directory when the assessment scope permits it.

### Basic Recursive Scan

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://staging.example.local/FUZZ \
  -recursion \
  -recursion-depth 2
```

### Important Requirements

FFUF recursion has two important constraints:

- The supported keyword is `FUZZ`.
- The URL must end with `FUZZ`.

### Why Limit Recursion?

Recursive discovery can significantly increase the number of requests.

Use a reasonable depth and monitor the target.

### Example Workflow

```text
Initial Target
      |
      v
Directory Discovery
      |
      v
Found: /admin/
      |
      v
Recursive Job
      |
      v
/admin/FUZZ
      |
      v
Review Additional Results
```

Do not assume that every discovered directory should automatically be explored without checking its relevance and authorization.

## 7. Workflow 04 — Virtual Host Discovery

Virtual hosting allows multiple applications or hostnames to share the same server infrastructure.

A web server may return different content depending on the HTTP Host header.

### Step 1 — Establish a Baseline

```bash
curl -i https://staging.example.local/
```

Record the normal response characteristics.

### Step 2 — Prepare a Hostname Wordlist

Example:

```text
admin
api
dev
test
portal
internal
```

### Step 3 — Fuzz the Host Header

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -u https://staging.example.local/ \
  -H "Host: FUZZ.example.local" \
  -fs 1234
```

The response-size filter is illustrative. Replace it with a measured baseline.

### Step 4 — Compare Responses

Look for:

- Different response sizes.
- Different page titles.
- Different status codes.
- Different redirect locations.
- Different application content.

### Important Consideration: Host Header vs SNI

Changing the HTTP Host header does not automatically change TLS Server Name Indication (SNI).

The URL hostname determines the SNI value during the TLS handshake.

Therefore, HTTP Host header fuzzing and TLS hostname testing are related but separate activities.

## 8. Workflow 05 — GET Parameter Name Discovery

Applications frequently accept parameters that are not visible in their main navigation.

Parameter-name fuzzing tests possible parameter names.

### Step 1 — Identify a Candidate Endpoint

Example:

```text
https://staging.example.local/search
```

### Step 2 — Prepare Parameter Names

Example:

```text
id
page
debug
format
category
sort
```

### Step 3 — Fuzz Parameter Names

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u "https://staging.example.local/search?FUZZ=test"
```

### Step 4 — Compare Responses

Review:

- Response status.
- Response size.
- Response words.
- Response lines.
- Error messages.
- Application behavior.

### Step 5 — Reduce False Positives

If invalid parameter names produce a stable response size, use a filter:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u "https://staging.example.local/search?FUZZ=test" \
  -fs 1234
```

The filter value must be based on actual observations.

## 9. Workflow 06 — GET Parameter Value Discovery

After identifying a parameter, test values that are appropriate for the application's expected data type.

Example endpoint:

```text
https://staging.example.local/products?id=FUZZ
```

### Step 1 — Prepare a Value Wordlist

Example:

```text
1
2
10
25
100
```

### Step 2 — Run Parameter-Value Fuzzing

```bash
ffuf \
  -w wordlists/ids.txt \
  -u "https://staging.example.local/products?id=FUZZ"
```

### Step 3 — Analyze Response Differences

Compare:

| Response Characteristic | Possible Observation |
|---|---|
| HTTP status | Different application behavior |
| Content size | Different response content |
| Content words | Additional or missing information |
| Redirect | Different application flow |
| Response time | Different processing behavior |

### Step 4 — Validate Findings

A different response does not prove that a security vulnerability exists.

Confirm the behavior using an authorized test account and the application's documented functionality.

## 10. Workflow 07 — POST Form Fuzzing

POST requests commonly submit data to application endpoints.

FFUF can fuzz values inside the request body.

### Example Form Request

```bash
ffuf \
  -w wordlists/search-values.txt \
  -u https://staging.example.local/search \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "query=FUZZ"
```

### Explanation

| Component | Purpose |
|---|---|
| `-X POST` | Selects the HTTP method |
| `-H` | Defines the content type |
| `-d` | Defines the request body |
| `FUZZ` | Marks the variable input |

### Important Consideration

POST requests can modify application state.

Use a test environment and approved test data. Do not assume that a search-like endpoint is harmless simply because of its name.

## 11. Workflow 08 — JSON API Fuzzing

Modern web applications often communicate with APIs using JSON.

FFUF can fuzz values inside JSON request bodies.

### Example API Request

```bash
ffuf \
  -w wordlists/ids.txt \
  -u https://staging.example.local/api/products \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"productId":"FUZZ"}'
```

### Fuzz Multiple JSON Fields

```bash
ffuf \
  -w wordlists/names.txt:NAME \
  -w wordlists/ids.txt:ID \
  -u https://staging.example.local/api/products/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"name":"NAME","productId":"ID"}' \
  -mode clusterbomb
```

### Understand the Input Mode

| Mode | Behavior |
|---|---|
| `clusterbomb` | Tests every combination |
| `pitchfork` | Uses corresponding entries together |
| `sniper` | Tests marked positions separately |

Choose the mode based on the test objective and expected request volume.

### API Response Analysis

Review:

- HTTP status.
- JSON structure.
- Error messages.
- Missing fields.
- Data types.
- Response size.
- Authentication behavior.

Avoid treating an unexpected API response as proof of unauthorized data access without proper validation.

## 12. Workflow 09 — Authenticated Fuzzing

Some application paths are accessible only after authentication.

Authenticated fuzzing allows FFUF to send approved session information with each request.

### Step 1 — Obtain an Authorized Test Session

Use a dedicated test account.

### Step 2 — Prepare the Request

Example using a session cookie:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://staging.example.local/FUZZ \
  -b "session=TEST_SESSION_VALUE"
```

Example using a Bearer token:

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u https://staging.example.local/api/FUZZ \
  -H "Authorization: Bearer TEST_TOKEN"
```

### Step 3 — Compare Authenticated and Unauthenticated Responses

Record the differences.

| Condition | Observation |
|---|---|
| Unauthenticated | Login page or access denied |
| Authenticated | Application content |
| Expired session | Session timeout or authentication error |
| Insufficient permissions | Authorization error |

### Step 4 — Monitor Session Validity

An expired session may cause every request to return the same login response.

This can make the results misleading.

### Step 5 — Protect Credentials

Never publish real session cookies or tokens in course documentation, screenshots, repositories, or shared logs.

## 13. Workflow 10 — Multiple Wordlists and Input Modes

Some assessments require multiple input locations.

FFUF supports multiple wordlists with custom keywords.

### Example

```bash
ffuf \
  -w wordlists/names.txt:NAME \
  -w wordlists/ids.txt:ID \
  -u "https://staging.example.local/api/NAME/ID"
```

### Clusterbomb

```bash
ffuf \
  -w wordlists/names.txt:NAME \
  -w wordlists/ids.txt:ID \
  -u "https://staging.example.local/api/NAME/ID" \
  -mode clusterbomb
```

All combinations are tested.

### Pitchfork

```bash
ffuf \
  -w wordlists/names.txt:NAME \
  -w wordlists/ids.txt:ID \
  -u "https://staging.example.local/api/NAME/ID" \
  -mode pitchfork
```

Entries are paired by their position.

### Request Volume

For clusterbomb:

\[
R = W_1 \times W_2
\]

For pitchfork:

\[
R = \max(W_1,W_2)
\]

where \(W_1\) and \(W_2\) represent the wordlist sizes.

Estimate the request count before executing a large combination.

## 14. Workflow 11 — Response Analysis and Noise Reduction

A real-world fuzzing workflow should not stop when FFUF displays results.

The response data must be interpreted.

### Step 1 — Establish a Baseline

Send a request using a deliberately nonexistent path:

```bash
curl -i https://staging.example.local/this-path-should-not-exist
```

Record:

- HTTP status.
- Content length.
- Word count.
- Line count.
- Response structure.

### Step 2 — Select Matchers

Example:

```bash
-mc 200,301,302,403
```

### Step 3 — Apply Filters

Example:

```bash
-fs 1234
```

Other useful filters include:

| Option | Filters By |
|---|---|
| `-fc` | HTTP status |
| `-fs` | Response size |
| `-fw` | Word count |
| `-fl` | Line count |
| `-fr` | Regular expression |
| `-ft` | Response time |

### Step 4 — Use Autocalibration When Appropriate

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://staging.example.local/FUZZ \
  -ac
```

Autocalibration helps identify common responses that should be filtered.

It does not guarantee that every false positive will be removed.

### Step 5 — Review the Results Again

Look for meaningful differences rather than relying on one status code.

## 15. Workflow 12 — Proxy-Based Inspection

A proxy can help inspect requests and responses generated by FFUF.

This is useful when debugging request construction or reviewing application behavior.

### Example: Burp Suite Proxy

```bash
ffuf \
  -x http://127.0.0.1:8080 \
  -w wordlists/directories.txt \
  -u https://staging.example.local/FUZZ
```

### Inspection Workflow

```text
FFUF
  |
  v
Local Proxy
  |
  v
Request Inspection
  |
  v
Target Application
  |
  v
Response Inspection
  |
  v
FFUF Analysis
```

### Replay Proxy

The `-replay-proxy` option can send matching requests through a separate proxy.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://staging.example.local/FUZZ \
  -mc 200 \
  -replay-proxy http://127.0.0.1:8080
```

This allows selected matching requests to be inspected separately from the main fuzzing traffic.

Use proxy infrastructure that is approved for the assessment.

## 16. Workflow 13 — Output and Reporting

A fuzzing operation should produce structured results that can be reviewed later.

### JSON Output

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://staging.example.local/FUZZ \
  -o results/directory-scan.json \
  -of json
```

### CSV Output

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://staging.example.local/FUZZ \
  -o results/directory-scan.csv \
  -of csv
```

### HTML Output

```bash
ffuf \
  -w wordlists/directories.txt \
  -u https://staging.example.local/FUZZ \
  -o results/directory-scan.html \
  -of html
```

### Suggested Assessment Structure

```text
assessment/
│
├── README.md
│
├── wordlists/
│   ├── directories.txt
│   ├── files.txt
│   └── parameters.txt
│
├── results/
│   ├── directories.json
│   ├── files.json
│   ├── parameters.json
│   └── api.json
│
├── logs/
│   └── audit.log
│
└── report/
    └── findings.md
```

### Suggested Finding Format

```text
Finding ID:
    FFUF-001

Title:
    Potentially exposed application endpoint

Target:
    https://staging.example.local

Discovered Path:
    /admin/

HTTP Status:
    200

Evidence:
    Response metadata and authorized screenshot

Impact:
    Requires further validation.

Recommendation:
    Review access controls and confirm intended exposure.

Notes:
    Discovery alone does not establish a vulnerability.
```

Protect assessment outputs because they may contain sensitive application information.

## 17. Complete Assessment Workflow

The following diagram combines the major stages into one practical process.

```text
          START
            |
            v
    Define Authorization
            |
            v
      Verify Scope
            |
            v
   Prepare FFUF Environment
            |
            v
   Map Application Entry Points
            |
            v
    Select Fuzzing Objective
            |
            v
      Prepare Wordlists
            |
            v
   Configure Request Limits
            |
            v
      Execute FFUF Scan
            |
            v
     Analyze Responses
            |
            v
   Interesting Result Found?
         /       \
       No         Yes
       |           |
       v           v
  Review Input   Validate Safely
  and Baseline       |
       |             v
       |        Document Finding
       |             |
       +------<------+
            |
            v
     Save Assessment Results
            |
            v
      Secure the Evidence
            |
            v
       Final Reporting
            |
            v
           END
```

### Operational Sequence

| Stage | Main Activity | Expected Output |
|---|---|---|
| Preparation | Authorization and scope review | Approved testing plan |
| Mapping | Identify application entry points | Application map |
| Discovery | Directory, file, and vhost fuzzing | Discovered resources |
| Input testing | Parameter and API fuzzing | Input-point observations |
| Analysis | Matchers, filters, calibration | Reduced result set |
| Validation | Review relevant responses | Confirmed observations |
| Documentation | Save output and evidence | Assessment report |

## 18. Common Workflow Mistakes

| Mistake | Consequence | Better Approach |
|---|---|---|
| Starting without mapping the application | Poor wordlist and target selection | Identify entry points first |
| Running every fuzzing technique immediately | Unnecessary traffic | Select techniques based on objectives |
| Ignoring the baseline response | False positives | Compare against normal behavior |
| Using large wordlists too early | Excessive request volume | Start with focused inputs |
| Forgetting authentication | Misleading results | Verify session validity |
| Ignoring response content | Misinterpreted findings | Analyze more than status codes |
| Using incorrect input modes | Unexpected combinations | Understand clusterbomb and pitchfork |
| Failing to save output | Lost assessment evidence | Use structured output |
| Treating discovery as a confirmed vulnerability | Inaccurate reporting | Validate findings |
| Ignoring operational limits | Target disruption | Monitor and control request volume |

## 19. Practical Final Exercise

This exercise combines the concepts from the entire academy.

Use a local lab or an explicitly authorized staging application.

### Scenario

You have been asked to perform a controlled content and input-point discovery assessment.

The authorized target is:

```text
https://staging.example.local
```

The approved conditions are:

```text
HTTP Methods:
    GET and approved POST requests

Maximum Request Rate:
    5 requests per second

Maximum Concurrent Threads:
    5

Testing Environment:
    Staging only

Restrictions:
    No destructive operations
    No production systems
    No unauthorized data access
```

### Task 1 — Environment Preparation

- Verify the FFUF version.
- Create the assessment directory.
- Prepare focused wordlists.
- Record the approved scope.

### Task 2 — Directory Discovery

Run a controlled directory scan.

Requirements:

- Use the `FUZZ` keyword.
- Use five threads.
- Limit the request rate to five requests per second.
- Save JSON output.

### Task 3 — File Discovery

Test a small list of approved file extensions.

Compare the responses and document interesting results.

### Task 4 — Virtual Host Discovery

Prepare a hostname wordlist.

Fuzz the HTTP Host header and compare responses against the baseline.

### Task 5 — Parameter Discovery

Use an approved search endpoint to test possible GET parameter names.

Record response differences.

### Task 6 — Parameter Value Testing

Select an identified parameter and test a small set of appropriate values.

Explain the response differences.

### Task 7 — POST and JSON Testing

Use a test endpoint that does not modify important application data.

Fuzz one value in a form request and one value in a JSON request.

### Task 8 — Authenticated Discovery

If the lab provides an approved test account:

- Authenticate.
- Obtain a test session.
- Run a limited authenticated discovery scan.
- Compare authenticated and unauthenticated responses.

### Task 9 — Response Analysis

Use:

- Matchers.
- Filters.
- Baseline comparisons.
- Autocalibration when appropriate.

Explain which results appear interesting and why.

### Task 10 — Reporting

Create a final report containing:

- Assessment scope.
- FFUF version.
- Commands used.
- Wordlists used.
- Request limits.
- Discovered paths.
- Relevant response metadata.
- Validation notes.
- Limitations.
- Recommendations.

### Final Review Questions

1. Why should application mapping happen before active fuzzing?
2. How do you choose between directory, parameter, and API fuzzing?
3. Why is a baseline response important?
4. How can recursive fuzzing increase request volume?
5. What is the difference between HTTP Host header fuzzing and TLS SNI?
6. When should clusterbomb be used instead of pitchfork?
7. Why can an expired session produce misleading results?
8. What is the purpose of autocalibration?
9. How can a proxy improve request inspection?
10. Why should JSON output be preserved?
11. Why does a discovered endpoint require validation?
12. Which operational conditions should cause a scan to stop?
13. Why should assessment evidence be protected?
14. What information should a professional fuzzing report contain?

## 20. Key Takeaways

- Real-world fuzzing is a structured assessment process, not just command execution.
- Begin with authorization, scope definition, and application mapping.
- Choose fuzzing techniques according to the testing objective.
- Use focused wordlists and controlled request settings.
- Directory and file discovery help identify application resources.
- Virtual host discovery can reveal additional applications on shared infrastructure.
- Parameter and API fuzzing help identify application input points.
- Authenticated fuzzing requires valid, approved credentials.
- Matchers, filters, and autocalibration help reduce noise.
- Proxies support request inspection and debugging.
- Structured output improves analysis and reporting.
- Interesting responses must be validated before being reported as vulnerabilities.
- Protect credentials, logs, and assessment evidence.
- Monitor target stability throughout the operation.
- Respect authorization boundaries and stop conditions.

## 21. Course Completion

You have reached the end of the FFUF Master Academy course material.

Throughout these lessons, you explored:

- Web application and HTTP fundamentals.
- FFUF installation and architecture.
- Command structure and FUZZ keywords.
- Wordlists and payloads.
- Directory, file, and extension discovery.
- HTTP methods and request construction.
- Headers, cookies, and authentication.
- POST requests and JSON APIs.
- Virtual host and parameter discovery.
- Multiple wordlists and fuzzing modes.
- Matchers, filters, and autocalibration.
- Recursive fuzzing and payload transformation.
- Custom inputs and authentication handling.
- Proxies and performance controls.
- Interactive console and job management.
- Response extraction and output processing.
- Configuration and troubleshooting.
- Operational security and real-world workflows.

### Final Recommendation

Do not measure your progress by how many commands you can memorize.

Measure it by whether you can:

1. Understand an application's request structure.
2. Select the right fuzzing strategy.
3. Construct a correct FFUF command.
4. Control the impact of your testing.
5. Interpret responses accurately.
6. Identify meaningful results.
7. Document your work clearly.

The objective is not simply to run FFUF.

The objective is to understand what you are testing, why you are testing it, and what the results actually mean.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF Usage Examples](https://github.com/ffuf/ffuf#usage)
- [FFUF Input Methods](https://github.com/ffuf/ffuf/wiki/Input-methods)
- [FFUF Recursion](https://github.com/ffuf/ffuf/wiki/Recursion)
- [FFUF Performance and Rate](https://github.com/ffuf/ffuf/wiki/Performance-and-rate)
- [FFUF Output](https://github.com/ffuf/ffuf/wiki/Output)
- [OWASP Web Security Testing Guide](https://wstg.owasp.org/)
- [OWASP Information Gathering](https://wstg.owasp.org/latest/05-Information_Gathering/00-Information_Gathering_Overview/)
- [OWASP Identify Application Entry Points](https://wstg.owasp.org/stable/4-Web_Application_Security_Testing/01-Information_Gathering/06-Identify_Application_Entry_Points/)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>