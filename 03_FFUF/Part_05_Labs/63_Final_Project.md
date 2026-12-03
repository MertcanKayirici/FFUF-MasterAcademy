# 63 - Final Project

> **FFUF Master Academy — Part 05: Practical Labs**

## 1. Project Overview

Welcome to the final project of FFUF Master Academy.

Throughout this academy, you have studied FFUF from its fundamentals to advanced functionality and practical workflows.

You have learned how to:

- Understand FFUF architecture and execution.
- Perform directory and file fuzzing.
- Test HTTP headers and cookies.
- Fuzz GET and POST parameters.
- Work with JSON APIs.
- Discover virtual hosts.
- Combine multiple wordlists.
- Configure matchers and filters.
- Use autocalibration.
- Perform recursive fuzzing.
- Apply encoding chains.
- Create custom input providers.
- Manage authentication and sessions.
- Configure HTTP proxies.
- Process structured output.
- Optimize performance.
- Troubleshoot common problems.

The final project brings these topics together in one structured assessment.

Your task is to perform an authorized web fuzzing assessment, analyze the responses, validate interesting observations, and produce a professional technical report.

## 2. Project Objectives

By completing this project, you should be able to:

1. Prepare an authorized web fuzzing environment.
2. Define testing scope and objectives.
3. Verify target connectivity.
4. Establish baseline response behavior.
5. Perform directory and file discovery.
6. Test different HTTP request components.
7. Configure multiple wordlist operations.
8. Apply matchers and filters.
9. Use advanced FFUF features appropriately.
10. Control request rates and execution time.
11. Interpret and validate results.
12. Produce structured assessment documentation.

The objective is not to execute every FFUF option without a reason.

The objective is to understand when and why a particular feature should be used.

## 3. Project Environment

This project uses the academy's local Python HTTP server.

Target:

```text
http://127.0.0.1:8000
```

### 3.1 Required Tools

| Tool | Purpose |
|---|---|
| FFUF | Web fuzzing |
| Go | FFUF installation and execution |
| Python | Academy HTTP server and result processing |
| curl | Manual HTTP verification |
| jq | Optional JSON inspection |
| Burp Suite or another HTTP proxy | Optional request inspection |
| Linux or WSL | Recommended working environment |

### 3.2 Verify FFUF

Run:

```bash
ffuf -V
```

Then:

```bash
ffuf -h
```

Record the installed version.

### 3.3 Verify the Academy Server

Run:

```bash
curl -i http://127.0.0.1:8000/
```

If the request fails, start the academy server before continuing.

### 3.4 Prepare the Project Directory

Create:

```bash
mkdir -p reports/final-project
```

The final directory will contain:

```text
reports/
└── final-project/
    ├── baseline/
    ├── discovery/
    ├── request-testing/
    ├── advanced/
    ├── validation/
    └── final-report.md
```

Create the subdirectories:

```bash
mkdir -p reports/final-project/{baseline,discovery,request-testing,advanced,validation}
```

## 4. Project Scope

The assessment is restricted to:

```text
http://127.0.0.1:8000
```

Only the local academy application is in scope.

### 4.1 In-Scope Activities

- HTTP route discovery.
- Directory and file path testing.
- Extension testing.
- Header and cookie request construction.
- GET parameter testing.
- POST request construction.
- JSON request construction.
- API endpoint discovery.
- Virtual host request construction.
- Response analysis.
- Matcher and filter configuration.
- Controlled performance experiments.
- Output processing and reporting.

### 4.2 Out-of-Scope Activities

- Testing unrelated external websites.
- Scanning public infrastructure.
- Testing systems without authorization.
- Attempting to access real user accounts.
- Disruptive performance testing.
- Bypassing access controls or rate limits.
- Destructive application testing.

## 5. Phase 1 — Environment Preparation

### Task 1.1 — Verify the Environment

Check the installed tools:

```bash
ffuf -V
go version
python3 --version
curl --version
```

Record the versions.

### Task 1.2 — Inspect Wordlists

Review the existing academy wordlists:

```bash
ls -lh wordlists/
```

Inspect:

```bash
cat wordlists/directories.txt
cat wordlists/files.txt
cat wordlists/parameters.txt
cat wordlists/api-endpoints.txt
```

### Task 1.3 — Prepare Reporting Directories

Create the required directory structure.

Verify:

```bash
find reports/final-project -type d
```

**Expected result:** The project environment is ready for controlled testing.

## 6. Phase 2 — Target Verification and Baseline Analysis

### Task 2.1 — Verify the Root Endpoint

Run:

```bash
curl -i http://127.0.0.1:8000/
```

Record:

- HTTP status code.
- Response headers.
- Response body.
- Connection behavior.

### Task 2.2 — Verify Known Routes

Test:

```bash
curl -i http://127.0.0.1:8000/admin
```

```bash
curl -i http://127.0.0.1:8000/dashboard
```

```bash
curl -i http://127.0.0.1:8000/api/status
```

### Task 2.3 — Establish an Unknown-Path Baseline

Run:

```bash
curl -i http://127.0.0.1:8000/unknown-final-project-path
```

Compare the response with known routes.

### Task 2.4 — Save Baseline Results

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -o reports/final-project/baseline/baseline.json \
  -of json
```

Inspect the result:

```bash
python3 -m json.tool reports/final-project/baseline/baseline.json
```

**Expected result:** You understand the application's normal response behavior and have saved an initial baseline.

## 7. Phase 3 — Directory and Route Discovery

### Task 3.1 — Basic Directory Discovery

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -t 5 \
  -rate 5 \
  -o reports/final-project/discovery/directories.json \
  -of json
```

### Task 3.2 — Analyze the Results

Inspect:

- HTTP status codes.
- Response sizes.
- Candidate paths.
- Differences from the baseline.

### Task 3.3 — Validate Interesting Candidates

Use `curl` to inspect selected paths.

For example:

```bash
curl -i http://127.0.0.1:8000/admin
```

Document whether the response is distinct from the unknown-path baseline.

**Expected result:** A documented list of candidate routes and their validation status.

## 8. Phase 4 — File and Extension Discovery

### Task 4.1 — File Discovery

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/files.txt \
  -t 5 \
  -rate 5 \
  -o reports/final-project/discovery/files.json \
  -of json
```

### Task 4.2 — Extension Testing

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/files.txt \
  -e .txt,.json,.php,.bak \
  -t 5 \
  -rate 5 \
  -o reports/final-project/discovery/extensions.json \
  -of json
```

### Task 4.3 — Analyze File Responses

Compare:

- Candidate filenames.
- HTTP status codes.
- Response sizes.
- Baseline behavior.

Do not classify a filename as a confirmed resource based only on its status code.

**Expected result:** A file discovery report containing candidate paths and validation observations.

## 9. Phase 5 — HTTP Request Testing

This phase examines different parts of HTTP requests.

### Task 5.1 — Header Fuzzing

Test:

```bash
ffuf \
  -u "http://127.0.0.1:8000/" \
  -w wordlists/output-lab.txt \
  -H "User-Agent: FUZZ" \
  -o reports/final-project/request-testing/headers.json \
  -of json
```

### Task 5.2 — Cookie Fuzzing

Test:

```bash
ffuf \
  -u "http://127.0.0.1:8000/" \
  -w wordlists/output-lab.txt \
  -b "session_id=FUZZ" \
  -o reports/final-project/request-testing/cookies.json \
  -of json
```

### Task 5.3 — GET Parameter Fuzzing

Test parameter names:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?FUZZ=test" \
  -w wordlists/parameters.txt \
  -o reports/final-project/request-testing/get-parameters.json \
  -of json
```

### Task 5.4 — GET Parameter Value Fuzzing

Test:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/query-values.txt \
  -o reports/final-project/request-testing/get-values.json \
  -of json
```

### Task 5.5 — POST Request Testing

Test:

```bash
ffuf \
  -u "http://127.0.0.1:8000/login" \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=FUZZ&password=test" \
  -w wordlists/output-lab.txt \
  -o reports/final-project/request-testing/post.json \
  -of json
```

### Task 5.6 — JSON Request Testing

Test:

```bash
ffuf \
  -u "http://127.0.0.1:8000/api/users" \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"username":"FUZZ"}' \
  -w wordlists/output-lab.txt \
  -o reports/final-project/request-testing/json.json \
  -of json
```

### Task 5.7 — Virtual Host Request Testing

Test:

```bash
ffuf \
  -u "http://127.0.0.1:8000/" \
  -H "Host: FUZZ" \
  -w wordlists/output-lab.txt \
  -o reports/final-project/request-testing/virtual-hosts.json \
  -of json
```

### Phase 5 Analysis

Compare the responses produced by each test.

Document:

- Which request component was modified.
- Which wordlist was used.
- Which response characteristics changed.
- Whether the application meaningfully processed the input.

**Important academy limitation:** The local server does not implement real session validation, meaningful header-based behavior, virtual-host routing, POST credential validation, or JSON body processing. Identical responses are expected in several exercises. These tests demonstrate request construction and analysis, not confirmed vulnerabilities.

## 10. Phase 6 — Multiple Wordlist Operations

This phase demonstrates how different input sources can be combined.

### Task 6.1 — Clusterbomb

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=QUERY&page=PAGE" \
  -w wordlists/query-values.txt:QUERY \
  -w wordlists/page-values.txt:PAGE \
  -mode clusterbomb \
  -o reports/final-project/advanced/clusterbomb.json \
  -of json
```

Clusterbomb tests combinations of the input lists.

### Task 6.2 — Pitchfork

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=QUERY&page=PAGE" \
  -w wordlists/query-values.txt:QUERY \
  -w wordlists/page-values.txt:PAGE \
  -mode pitchfork \
  -o reports/final-project/advanced/pitchfork.json \
  -of json
```

Pitchfork pairs values in lockstep.

### Task 6.3 — Compare the Results

Document:

- Number of input lists.
- Number of entries in each list.
- Selected mode.
- Expected request count.
- Observed request count.

**Expected result:** A comparison of Clusterbomb and Pitchfork behavior.

## 11. Phase 7 — Matchers, Filters, and Autocalibration

### Task 7.1 — Configure Matchers

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -mc 200,301,302 \
  -o reports/final-project/advanced/matchers.json \
  -of json
```

### Task 7.2 — Configure Filters

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -fc 404 \
  -o reports/final-project/advanced/filters.json \
  -of json
```

### Task 7.3 — Enable Autocalibration

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -ac \
  -o reports/final-project/advanced/autocalibration.json \
  -of json
```

### Task 7.4 — Compare the Configurations

Explain:

- How matchers select responses.
- How filters exclude responses.
- How autocalibration identifies baseline-like responses.
- Why automatic calibration does not replace manual validation.

**Expected result:** A documented comparison of response-selection strategies.

## 12. Phase 8 — Advanced Features

This phase evaluates additional FFUF functionality.

### Task 8.1 — Recursive Fuzzing

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -recursion \
  -recursion-depth 2 \
  -o reports/final-project/advanced/recursion.json \
  -of json
```

Document the recursion behavior.

The academy server does not provide a realistic nested directory structure, so extensive recursive discovery is not expected.

### Task 8.2 — Encoding

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -w wordlists/query-values.txt \
  -enc 'FUZZ:urlencode' \
  -o reports/final-project/advanced/encoding.json \
  -of json
```

Document the encoding configuration and intended payload transformation.

### Task 8.3 — Custom Input Provider

Run:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -input-cmd 'printf "admin\ndashboard\napi\n"' \
  -input-num 3 \
  -o reports/final-project/advanced/custom-input.json \
  -of json
```

Document how the external command supplies input to FFUF.

### Task 8.4 — Authentication Request Construction

Use a synthetic test value:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -H "Authorization: Bearer TEST_TOKEN" \
  -o reports/final-project/advanced/authentication.json \
  -of json
```

Explain how authorization information is included in HTTP requests.

### Task 8.5 — Proxy Configuration

If a local proxy is available, use:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/output-lab.txt \
  -x http://127.0.0.1:8080 \
  -o reports/final-project/advanced/proxy.json \
  -of json
```

If no proxy is available, document the configuration without executing it.

**Expected result:** A record of the advanced features tested and their observed behavior.

## 13. Phase 9 — Performance Configuration

The final assessment should use controlled performance settings.

Example:

```bash
ffuf \
  -u "http://127.0.0.1:8000/FUZZ" \
  -w wordlists/directories.txt \
  -t 5 \
  -rate 5 \
  -timeout 10 \
  -maxtime 120 \
  -sa \
  -o reports/final-project/advanced/performance.json \
  -of json
```

Record:

- Thread count.
- Request rate.
- Timeout.
- Maximum runtime.
- Automatic stop conditions.
- Execution duration.
- Any connection errors.

Do not increase traffic simply to achieve a faster result.

## 14. Phase 10 — Result Validation

This is one of the most important stages.

FFUF reports response characteristics. It does not automatically prove that a discovered resource is meaningful.

### Task 10.1 — Select Candidate Results

Choose several candidate paths from the discovery output.

### Task 10.2 — Inspect Candidates Manually

Use:

```bash
curl -i http://127.0.0.1:8000/admin
```

Replace the path with each candidate being validated.

### Task 10.3 — Compare Against the Baseline

For each candidate, compare:

- HTTP status.
- Response headers.
- Response size.
- Response body.
- Redirect behavior.

### Task 10.4 — Classify Each Candidate

Use the following classifications:

| Classification | Meaning |
|---|---|
| Confirmed route | A distinct application route was verified |
| Candidate | A response appears interesting but needs further validation |
| Baseline-like | Response resembles the unknown-path baseline |
| Not confirmed | Available evidence does not establish the resource |
| Lab limitation | The application does not implement the behavior needed for validation |

Do not report unverified candidates as confirmed findings.

## 15. Phase 11 — Final Output Review

Inspect the generated output files.

Example:

```bash
find reports/final-project -type f
```

Validate a JSON file:

```bash
python3 -m json.tool reports/final-project/discovery/directories.json
```

If `jq` is installed:

```bash
jq '.results | length' reports/final-project/discovery/directories.json
```

Review the files and confirm that:

- Expected output files exist.
- JSON is valid.
- The output corresponds to the intended scan.
- The original results have been preserved.

## 16. Final Project Deliverables

The final submission must contain:

### Deliverable 1 — Environment Record

A record of:

- FFUF version.
- Operating system.
- Lab target.
- Tool availability.
- Wordlist inventory.

### Deliverable 2 — Baseline Report

A description of:

- Known routes.
- Unknown-path behavior.
- HTTP response characteristics.
- Baseline scan output.

### Deliverable 3 — Discovery Results

Results from:

- Directory discovery.
- File discovery.
- Extension testing.
- API endpoint discovery.

### Deliverable 4 — Request Testing Results

Results from:

- Header testing.
- Cookie testing.
- GET parameter testing.
- POST request testing.
- JSON request testing.
- Virtual host request testing.

### Deliverable 5 — Advanced Feature Results

Documentation of:

- Multiple wordlist operations.
- Matchers and filters.
- Autocalibration.
- Recursion.
- Encoding.
- Custom input.
- Authentication request construction.
- Proxy configuration.

### Deliverable 6 — Performance Report

A record of the selected performance settings and observed behavior.

### Deliverable 7 — Validation Report

A classification of candidate responses and the evidence supporting each classification.

### Deliverable 8 — Final Technical Report

A complete report explaining the methodology, observations, limitations, and conclusions.

## 17. Final Technical Report Template

Create:

```text
reports/final-project/final-report.md
```

Use this structure:

```markdown
# FFUF Master Academy — Final Project Report

## 1. Executive Summary

Briefly describe the assessment and its objectives.

## 2. Assessment Information

- Target:
- FFUF version:
- Operating system:
- Assessment date:
- Authorization scope:

## 3. Environment

- Tools:
- Lab server:
- Wordlists:
- Reporting structure:

## 4. Methodology

Describe the testing stages and the reasoning behind each technique.

## 5. Baseline Analysis

- Known routes:
- Unknown-path response:
- HTTP behavior:
- Baseline observations:

## 6. Discovery Results

### 6.1 Directory Discovery

### 6.2 File Discovery

### 6.3 Extension Testing

### 6.4 API Endpoint Discovery

## 7. Request Testing

### 7.1 HTTP Headers

### 7.2 Cookies

### 7.3 GET Parameters

### 7.4 POST Requests

### 7.5 JSON Requests

### 7.6 Virtual Hosts

## 8. Advanced Features

### 8.1 Multiple Wordlist Operations

### 8.2 Matchers and Filters

### 8.3 Autocalibration

### 8.4 Recursive Fuzzing

### 8.5 Encoding

### 8.6 Custom Input Providers

### 8.7 Authentication

### 8.8 Proxy Configuration

## 9. Performance Configuration

- Threads:
- Request rate:
- Timeout:
- Maximum runtime:
- Stop conditions:
- Observations:

## 10. Result Validation

Describe the candidates inspected and the evidence collected.

## 11. Findings and Observations

For each meaningful observation:

- Title:
- Description:
- Evidence:
- Validation status:
- Limitations:

## 12. Lab Limitations

Document features not implemented by the academy server and explain how these limitations affected the results.

## 13. Troubleshooting

Document any errors, their causes, and the corrections applied.

## 14. Conclusion

Summarize the assessment and the most important lessons learned.

## 15. Appendix

List commands, output files, and supporting evidence.
```

## 18. Evaluation Criteria

The project is evaluated on methodology, technical understanding, result interpretation, and documentation.

| Category | Weight |
|---|---:|
| Environment preparation | 10% |
| Baseline analysis | 10% |
| Directory and file discovery | 15% |
| HTTP request testing | 15% |
| Advanced FFUF features | 15% |
| Performance configuration | 10% |
| Result validation | 15% |
| Technical documentation | 10% |
| **Total** | **100%** |

### Evaluation Guidance

**Environment preparation — 10%**

The environment is configured correctly and the target is verified.

**Baseline analysis — 10%**

Known and unknown responses are compared and documented.

**Discovery — 15%**

Directory, file, extension, and API discovery commands are configured appropriately.

**HTTP request testing — 15%**

Different HTTP request components are tested with suitable input sources.

**Advanced features — 15%**

Advanced FFUF options are applied with a clear understanding of their purpose.

**Performance — 10%**

Traffic is controlled using appropriate thread, rate, and timeout settings.

**Validation — 15%**

Candidate results are manually checked and classified accurately.

**Documentation — 10%**

The final report is structured, understandable, and reproducible.

## 19. Final Knowledge Assessment

Answer the following questions in your own words.

### Fundamentals

1. What problem does FFUF solve?
2. How does FFUF insert payloads into requests?
3. What is the role of the `FUZZ` keyword?
4. Why are wordlists important?

### HTTP and Fuzzing

5. What is the difference between a GET and POST request?
6. How can HTTP headers be fuzzed?
7. How can cookies be included in a request?
8. What is parameter fuzzing?
9. What is virtual host fuzzing?

### Advanced Features

10. What is the difference between Clusterbomb and Pitchfork?
11. What is Sniper mode?
12. How do matchers and filters differ?
13. What does autocalibration do?
14. What is recursive fuzzing?
15. How are encoding chains applied?
16. How do custom input providers work?

### Operations

17. What is the purpose of authentication headers?
18. What is the difference between `-x` and `-replay-proxy`?
19. How do threads and request rates differ?
20. What does `-maxtime` control?
21. What does `-sa` enable?

### Analysis

22. Why is baseline analysis important?
23. Why can HTTP 200 responses be misleading?
24. How should an interesting candidate be validated?
25. Why should original output files be preserved?
26. Why must lab limitations be documented?

## 20. Completion Criteria

The final project is complete when:

- [ ] The local target has been verified.
- [ ] Baseline behavior has been documented.
- [ ] Directory discovery has been performed.
- [ ] File and extension testing has been performed.
- [ ] HTTP request components have been tested.
- [ ] Multiple wordlist operations have been demonstrated.
- [ ] Matchers and filters have been configured.
- [ ] Autocalibration has been tested.
- [ ] Advanced features have been documented.
- [ ] Performance settings have been recorded.
- [ ] Candidate results have been manually validated.
- [ ] Output files have been preserved.
- [ ] Lab limitations have been documented.
- [ ] The final technical report has been completed.
- [ ] Knowledge assessment questions have been answered.

## 21. Final Reflection

After completing the project, answer these questions:

1. Which FFUF feature was the most useful?
2. Which feature required the most practice?
3. Which mistakes did you encounter?
4. How did baseline analysis change your interpretation of results?
5. How did you distinguish a candidate from a confirmed route?
6. Which performance settings worked best in the local environment?
7. What would you improve in the academy lab environment?
8. Can you now plan and execute a basic authorized fuzzing assessment independently?

Your answers should demonstrate understanding rather than simply repeat command syntax.

## 22. Academy Completion

<badge color="success">Final Project</badge>

Congratulations on reaching the final project of FFUF Master Academy.

You have progressed through five major learning areas:

1. Introduction — Understanding FFUF and its purpose.
2. Architecture — Understanding internal components and execution.
3. Core Concepts — Learning HTTP fuzzing techniques.
4. Advanced Features — Exploring FFUF's advanced capabilities.
5. Practical Labs — Applying the knowledge in controlled exercises.

Completing this project demonstrates that you can organize a structured FFUF assessment, select suitable techniques, interpret results, and document your work.

Remember:

- A command is only useful when you understand what it does.
- A response is only meaningful when you understand its context.
- A candidate is not a confirmed finding until it is validated.
- A good assessment is controlled, reproducible, and documented.

**The objective is not to run more requests. It is to understand the results.**

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>