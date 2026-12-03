# 38 - Advanced FFUF Workflows

> **FFUF Master Academy — Part 04: Advanced Features**

## 1. Introduction

Individual FFUF features are useful on their own, but real-world web fuzzing often requires combining multiple techniques into a structured workflow.

A single directory fuzzing command may identify accessible paths, but it does not necessarily reveal:

- Additional files.
- Hidden API endpoints.
- Virtual hosts.
- Parameters.
- Authentication-dependent resources.
- Resources discovered through recursive testing.
- Application-specific behavior.

Advanced FFUF workflows combine different input sources, request configurations, matchers, filters, and execution strategies.

The objective is not simply to generate more requests. It is to organize testing so that each operation produces useful information for the next stage.

This lesson explores how to design, execute, and document advanced FFUF workflows.

All practical exercises must be performed against authorized lab targets.

## 2. Understanding Workflow-Based Fuzzing

A workflow is a sequence of related testing operations.

Each operation has a specific objective and produces information that can guide subsequent testing.

A basic workflow might look like this:

```text
Target Identification
        |
        v
Directory Discovery
        |
        v
File Discovery
        |
        v
Parameter Discovery
        |
        v
API Discovery
        |
        v
Response Analysis
        |
        v
Final Documentation
```

This approach is more structured than running unrelated fuzzing commands.

### 2.1 Why Use Structured Workflows?

Structured workflows help testers:

- Maintain a clear testing objective.
- Avoid unnecessary repeated requests.
- Reuse previously discovered information.
- Organize results by testing stage.
- Identify gaps in coverage.
- Reproduce testing operations.

### 2.2 Discovery Is Iterative

Web application discovery is rarely a strictly linear process.

A discovered endpoint may reveal another directory.

An API response may contain additional resource paths.

A virtual host may expose a completely different application.

Therefore, advanced fuzzing often follows an iterative process:

```text
Discover
   |
   v
Analyze
   |
   v
Generate New Inputs
   |
   v
Test Again
   |
   v
Validate
   |
   +------> Discover More
```

## 3. Stage One — Target Preparation

Before starting a fuzzing workflow, establish the testing scope.

Document:

- Target hostname.
- Target IP address, if relevant.
- Application protocol.
- Authorized ports.
- Testing environment.
- Authentication requirements.
- Permitted request rate.
- Testing restrictions.

Example lab target:

```text
http://127.0.0.1:8000
```

Create a working directory:

```bash
mkdir -p ffuf-workflow/{wordlists,results,requests,reports}
```

Example structure:

```text
ffuf-workflow/
├── wordlists/
├── results/
├── requests/
└── reports/
```

This is a project organization strategy, not a required FFUF directory structure.

### 3.1 Verify the Target

Before fuzzing, verify that the application is reachable.

For example:

```bash
curl -i http://127.0.0.1:8000/
```

Review:

- HTTP status code.
- Response headers.
- Response body.
- Redirect behavior.
- Server response time.

Understanding the baseline response helps when configuring matchers and filters.

## 4. Stage Two — Directory Discovery

Directory discovery is often a useful starting point.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -mc 200,204,301,302,307,401,403 \
  -o results/directories.json \
  -of json
```

This operation tests candidate directory paths.

### 4.1 Analyze the Results

Review:

- Discovered paths.
- HTTP status codes.
- Response sizes.
- Redirect destinations.
- Authentication-related responses.

A `403` response, for example, may indicate that a resource exists but access is restricted.

However, status codes alone do not establish that a path is valid or interesting.

### 4.2 Create a Follow-Up List

Store potentially interesting paths for later investigation.

Example:

```text
admin
dashboard
api
uploads
reports
```

The discovered paths can guide subsequent tests.

## 5. Stage Three — File and Extension Discovery

After identifying potentially interesting directories, investigate file resources.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/files.txt \
  -e .php,.html,.txt,.json \
  -mc 200,301,302,403 \
  -o results/files.json \
  -of json
```

The `-e` option adds extensions to the candidate inputs.

### 5.1 Directory-Specific Testing

Suppose the previous stage identified an application directory.

You can perform a focused test:

```bash
ffuf \
  -u http://127.0.0.1:8000/admin/FUZZ \
  -w wordlists/files.txt \
  -e .php,.html,.json
```

This focuses the operation on a known location rather than repeating a broad discovery process.

### 5.2 Why Separate Directory and File Testing?

Separating these operations provides:

- Clearer results.
- Easier troubleshooting.
- More targeted wordlists.
- Better reporting.
- Less unnecessary duplication.

## 6. Stage Four — Recursive Discovery

Recursive fuzzing can discover additional paths based on previously identified results.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -recursion \
  -recursion-depth 2
```

The recursion depth controls how deeply FFUF follows its recursive discovery strategy.

### 6.1 Recursive Strategies

FFUF provides two recursion strategies:

| Strategy | Behavior |
|---|---|
| `default` | Uses redirect-based directory detection |
| `greedy` | Recursively processes every match |

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -recursion \
  -recursion-strategy greedy \
  -recursion-depth 2
```

Use the strategy that matches the testing objective.

### 6.2 Recursion Considerations

Recursive fuzzing can generate many requests.

Control the operation with:

- A suitable wordlist.
- A limited recursion depth.
- Appropriate thread settings.
- A conservative request rate.
- Runtime limits.

Remember that FFUF recursion requires the URL to end with the default `FUZZ` keyword.

## 7. Stage Five — Parameter Discovery

After identifying application endpoints, investigate their parameters.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?FUZZ=test" \
  -w wordlists/parameters.txt \
  -mc 200
```

This tests parameter names.

### 7.1 Testing Parameter Values

Parameter value fuzzing is another useful operation.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?query=FUZZ" \
  -w wordlists/search-values.txt \
  -mc 200
```

The two operations answer different questions:

| Operation | Objective |
|---|---|
| Parameter name fuzzing | Identify accepted parameter names |
| Parameter value fuzzing | Observe application behavior for different values |

### 7.2 POST Parameter Testing

For applications that accept POST requests:

```bash
ffuf \
  -u http://127.0.0.1:8000/search \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "query=FUZZ" \
  -w wordlists/search-values.txt
```

Always match the request format expected by the application.

## 8. Stage Six — API Discovery

APIs often expose structured resources and endpoints.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/FUZZ \
  -w wordlists/api-endpoints.txt \
  -mc 200,201,204,301,302,401,403
```

Potential API paths may include:

```text
users
products
orders
reports
status
settings
```

These are illustrative candidate paths, not guaranteed endpoints.

### 8.1 JSON Request Testing

For an API that expects JSON:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"FUZZ"}' \
  -w wordlists/search-values.txt
```

Observe:

- Status codes.
- Response structure.
- Error messages.
- Response sizes.
- Application behavior.

### 8.2 API Workflow Considerations

API fuzzing may require:

- Authentication tokens.
- Specific headers.
- JSON request bodies.
- Correct HTTP methods.
- Session information.

Use a known-valid baseline request before changing individual values.

## 9. Stage Seven — Virtual Host Discovery

Some applications serve different content depending on the requested hostname.

FFUF can test virtual host candidates through the HTTP `Host` header.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ.example.test" \
  -w wordlists/vhosts.txt \
  -mc 200,301,302,403
```

This tests candidate hostnames against an authorized lab application.

### 9.1 Why Virtual Host Discovery Matters

A server may host multiple applications behind the same IP address.

Different hostnames may expose different:

- Application interfaces.
- API routes.
- Development environments.
- Administrative portals.
- Static resources.

### 9.2 Analyze Hostname Responses

Compare:

- Status codes.
- Response sizes.
- Titles.
- Redirect destinations.
- Response bodies.

A different response may indicate different virtual host behavior, but it must be verified.

## 10. Stage Eight — Authentication-Aware Testing

Some endpoints are only accessible after authentication.

FFUF can include authentication information through headers, cookies, or client certificates.

### 10.1 Bearer Token

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/FUZZ \
  -w wordlists/api-endpoints.txt \
  -H "Authorization: Bearer LAB_TOKEN"
```

### 10.2 Session Cookie

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -b "session=LAB_SESSION"
```

Use synthetic credentials in educational environments.

### 10.3 Authentication Considerations

Authentication-aware fuzzing should account for:

- Token expiration.
- Session expiration.
- CSRF requirements.
- Role-based access.
- Redirects to login pages.
- Rate limits.

A `401` or `403` response should be interpreted in the context of the application's authentication model.

## 11. Stage Nine — Matcher and Filter Optimization

Large fuzzing operations may produce many responses.

Matchers and filters help reduce unnecessary output.

### 11.1 Matchers

Matchers select responses.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -mc 200,301,302,403
```

### 11.2 Filters

Filters exclude responses.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -fc 404 \
  -fs 0
```

### 11.3 Combining Them

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -mc 200,301,302,403 \
  -fs 0
```

The final result set depends on both selection mechanisms.

### 11.4 Autocalibration

Autocalibration can help identify default or baseline responses.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -ac
```

It is useful when applications return similar responses for nonexistent paths.

However, autocalibration does not understand application semantics. Review its effects before trusting the final result set.

## 12. Stage Ten — Proxy-Based Analysis

An interception proxy can provide additional visibility into selected requests.

### 12.1 Ordinary Proxy

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -x http://127.0.0.1:8080
```

This routes the main fuzzing traffic through the configured proxy.

### 12.2 Replay Proxy

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -mc 200 \
  -replay-proxy http://127.0.0.1:8081
```

This forwards requests associated with selected results through the replay proxy.

### 12.3 Why Integrate Proxies?

Proxy integration helps when you need to:

- Inspect request formatting.
- Review authentication headers.
- Investigate selected responses.
- Debug unexpected application behavior.
- Examine request and response details.

## 13. Stage Eleven — Performance Management

Advanced workflows may involve large wordlists and multiple fuzzing stages.

Performance settings should be selected carefully.

### 13.1 Thread Count

The `-t` option controls the number of concurrent threads.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -t 20
```

### 13.2 Request Rate

The `-rate` option limits the number of requests per second.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -rate 10
```

### 13.3 Runtime Limits

FFUF provides runtime controls such as:

- `-maxtime`
- `-maxtime-job`

These options can help prevent operations from running indefinitely.

### 13.4 Stop Conditions

FFUF also provides stop conditions:

| Option | Purpose |
|---|---|
| `-sf` | Stop when more than 95% of responses return `403` |
| `-se` | Stop when spurious errors exceed the configured threshold |
| `-sa` | Enable all available stop conditions, including the `429` threshold |

These controls can help identify situations where continued fuzzing is unnecessary or undesirable.

## 14. Stage Twelve — Result Storage and Analysis

A complete workflow should preserve its results.

JSON is particularly useful for structured processing.

Example:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -o results/directories.json \
  -of json
```

### 14.1 Organize Results by Stage

Example:

```text
results/
├── directories.json
├── files.json
├── parameters.json
├── api-endpoints.json
├── virtual-hosts.json
└── authenticated-resources.json
```

This makes it easier to understand where each discovery originated.

### 14.2 Preserve Testing Context

For every result file, record:

- FFUF version.
- Target.
- Command.
- Wordlist.
- Configuration.
- Date of execution.
- Testing stage.

### 14.3 Avoid Unverified Conclusions

A response that matches a matcher is not necessarily a valid resource.

A discovered path is not automatically a vulnerability.

Validate interesting findings manually.

## 15. Complete Advanced Workflow

The following example illustrates how the individual stages can be organized into a single assessment process.

```text
                 Target Preparation
                        |
                        v
                 Baseline Inspection
                        |
                        v
                 Directory Discovery
                        |
                        v
                 File Discovery
                        |
                        v
                 Recursive Discovery
                        |
                        v
                Parameter Discovery
                        |
                        v
                   API Discovery
                        |
                        v
              Virtual Host Discovery
                        |
                        v
             Authentication-Aware Tests
                        |
                        v
              Matcher / Filter Tuning
                        |
                        v
                Proxy-Based Analysis
                        |
                        v
                Result Preservation
                        |
                        v
                  Manual Validation
                        |
                        v
                  Final Reporting
```

This is a suggested workflow, not a mandatory sequence.

The actual order depends on the application architecture and testing objectives.

## 16. Practical Lab

### Lab Environment

Prepare:

- FFUF.
- A local web application.
- Several small wordlists.
- An interception proxy.
- A terminal.
- A directory for storing results.

Target:

```text
http://127.0.0.1:8000
```

Create the project structure:

```bash
mkdir -p ffuf-advanced-lab/{wordlists,results,reports}
```

### Task 1 — Prepare the Wordlists

Create separate wordlists for:

```text
wordlists/
├── directories.txt
├── files.txt
├── parameters.txt
├── api-endpoints.txt
└── vhosts.txt
```

Use a small number of controlled test values.

### Task 2 — Perform Directory Discovery

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -mc 200,301,302,403 \
  -o results/directories.json \
  -of json
```

Record interesting results.

### Task 3 — Perform File Discovery

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/files.txt \
  -e .html,.json,.txt \
  -o results/files.json \
  -of json
```

Compare the results with directory discovery.

### Task 4 — Perform Recursive Discovery

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -recursion \
  -recursion-depth 2 \
  -o results/recursive.json \
  -of json
```

Document:

- Discovered paths.
- Recursion depth.
- Additional requests.
- Interesting responses.

### Task 5 — Perform Parameter Discovery

Use a known local search endpoint:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?FUZZ=test" \
  -w wordlists/parameters.txt \
  -o results/parameters.json \
  -of json
```

Analyze the responses.

### Task 6 — Perform API Discovery

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/FUZZ \
  -w wordlists/api-endpoints.txt \
  -mc 200,201,204,401,403 \
  -o results/api-endpoints.json \
  -of json
```

Identify potentially valid API paths.

### Task 7 — Test Virtual Hosts

For a controlled lab hostname:

```bash
ffuf \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ.example.test" \
  -w wordlists/vhosts.txt \
  -o results/virtual-hosts.json \
  -of json
```

Compare the responses.

### Task 8 — Test Authentication

Use a synthetic lab token:

```bash
ffuf \
  -u http://127.0.0.1:8000/api/FUZZ \
  -w wordlists/api-endpoints.txt \
  -H "Authorization: Bearer LAB_TOKEN" \
  -o results/authenticated-resources.json \
  -of json
```

Compare the results with the unauthenticated test.

### Task 9 — Optimize Result Selection

Repeat a controlled scan using:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -ac \
  -mc 200,301,302,403 \
  -fs 0
```

Compare the results with the initial directory discovery.

### Task 10 — Integrate an Interception Proxy

Run:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -x http://127.0.0.1:8080
```

Inspect selected requests and responses.

### Task 11 — Manage Performance

Run a small test using:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -t 10 \
  -rate 5 \
  -timeout 10 \
  -maxtime 60
```

Observe the effects of the execution settings.

### Task 12 — Analyze All Results

Review the JSON files generated during the lab.

Create a summary containing:

- Total operations.
- Discovered paths.
- Discovered files.
- Candidate parameters.
- API endpoints.
- Virtual host responses.
- Authentication differences.
- Interesting response patterns.

### Task 13 — Build the Final Workflow

Document the complete sequence of commands.

Explain:

- Why each stage was performed.
- Which results influenced subsequent stages.
- Which wordlists were used.
- Which matchers and filters were selected.
- How performance was controlled.
- Which findings required manual validation.

### Task 14 — Write a Technical Report

Your report should include:

1. Testing scope.
2. Target information.
3. Environment configuration.
4. FFUF version.
5. Directory discovery.
6. File discovery.
7. Recursive discovery.
8. Parameter discovery.
9. API discovery.
10. Virtual host discovery.
11. Authentication testing.
12. Matcher and filter configuration.
13. Proxy integration.
14. Performance observations.
15. Result analysis.
16. Validated findings.
17. Limitations.
18. Final conclusions.

## 17. Key Takeaways

- Advanced FFUF workflows combine multiple fuzzing techniques.
- Structured testing makes results easier to understand and reproduce.
- Directory discovery can guide file and recursive discovery.
- Parameter discovery and parameter value testing are different operations.
- API fuzzing often requires specific HTTP methods, headers, and request bodies.
- Virtual host discovery uses the HTTP `Host` header.
- Authentication-aware fuzzing can reveal resources unavailable to unauthenticated users.
- Matchers and filters help control result selection.
- Autocalibration can help identify baseline responses.
- Proxies provide additional visibility into HTTP traffic.
- Thread counts, request rates, and runtime limits help manage performance.
- JSON output supports structured result analysis.
- Every interesting response requires validation.
- A complete workflow should preserve its commands, configuration, inputs, and results.

## 18. Next Lesson

The next lesson explores:

**39 - FFUF Internals and Extensibility**

Topics will include:

- FFUF's internal architecture.
- Core packages and components.
- Request processing.
- Input providers.
- Response evaluation.
- Matcher and filter processing.
- Scraper integration.
- Extensibility concepts.
- Understanding FFUF's source code.

## References

- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF Official CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Source Code](https://github.com/ffuf/ffuf/tree/master)
- [FFUF Official README](https://github.com/ffuf/ffuf/blob/master/README.md)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>