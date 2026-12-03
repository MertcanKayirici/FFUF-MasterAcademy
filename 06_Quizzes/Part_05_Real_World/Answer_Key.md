# Answer Key — Quiz 05: Real-World FFUF Scenarios

## FFUF Master Academy

**Part:** 05 — Real-World  
**Assessment Type:** Knowledge and Practical Reasoning  
**Total Questions:** 25

---

## Section 1 — Multiple Choice Answers

### Question 1

**Correct Answer: B — The assessment scope and authorization**

Before running FFUF, a tester must understand which systems, hosts, applications, and paths are included in the authorized assessment.

Scope definition prevents accidental testing of unrelated infrastructure.

A proper assessment scope should identify:

- Authorized target hosts and applications.
- Permitted testing activities.
- Excluded systems and resources.
- Testing time windows, where applicable.
- Rate or concurrency restrictions.
- Reporting and escalation procedures.

Technical preparation should never replace authorization.

### Question 2

**Correct Answer: C — Inspect the responses and compare them with baseline behavior.**

An HTTP 200 response indicates that the server returned a successful HTTP response. It does not independently prove that the requested path represents a meaningful application resource.

The application might return:

- A generic fallback page.
- A custom error page.
- A single-page application entry point.
- A redirect-related response.
- The same content for nonexistent paths.

The tester should inspect response bodies, headers, lengths, and application behavior before classifying a result.

### Question 3

**Correct Answer: B — Establish a baseline and identify response characteristics that distinguish meaningful results.**

A baseline describes how the application normally responds to known requests.

For example, a nonexistent path might return a generic page with a consistent response size and body.

Comparing candidate responses against that baseline can help identify meaningful differences.

However, response differences alone are not proof of a vulnerability. They require interpretation and verification.

### Question 4

**Correct Answer: C — Record the finding and perform only authorized, non-destructive verification.**

Discovering an administrative endpoint is an observation, not automatically a vulnerability.

A responsible tester should:

1. Record the endpoint.
2. Preserve relevant request and response evidence.
3. Verify the endpoint's behavior within the assessment scope.
4. Avoid modifying application data.
5. Follow the agreed reporting procedure.

Testing should remain within the authorized boundaries.

### Question 5

**Correct Answer: B — They can increase request volume, noise, and execution time.**

Large wordlists can generate many requests.

Potential consequences include:

- Longer execution time.
- Increased network traffic.
- More difficult result analysis.
- Increased application load.
- More false-positive candidates.

A focused wordlist is often a better starting point than immediately using an enormous list.

### Question 6

**Correct Answer: A — Use a relevant API endpoint wordlist and an appropriate FUZZ position.**

API discovery is more effective when the wordlist reflects the application's likely API structure.

For example:

```bash
ffuf -w api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ
```

A relevant list can contain resource names such as:

- `users`
- `products`
- `orders`
- `status`
- `health`

The resulting responses must still be analyzed to determine whether the endpoint is meaningful.

### Question 7

**Correct Answer: B — The application may be returning a common fallback response.**

Repeated response sizes and similar bodies can indicate that the application is handling different paths through the same fallback mechanism.

This is especially important when an application returns HTTP 200 for nonexistent paths.

The tester should establish a baseline and compare the candidate responses against it.

### Question 8

**Correct Answer: B — Automated discovery results may contain false positives or ambiguous responses.**

FFUF identifies response patterns according to the configured matchers, filters, and fuzzing strategy.

It does not automatically understand the business meaning of every discovered endpoint.

Manual verification helps determine:

- Whether the resource actually exists.
- Whether the response is generic.
- Whether a redirect is meaningful.
- Whether the endpoint exposes relevant information.
- Whether the observation has security implications.

### Question 9

**Correct Answer: B — The server is requesting that the client reduce its request rate.**

HTTP 429 means **Too Many Requests**.

It commonly indicates that the client has exceeded a request-rate threshold.

The correct response during an authorized assessment is to respect the application's limits and follow the agreed testing procedure.

Do not automatically interpret HTTP 429 as evidence of a vulnerability.

### Question 10

**Correct Answer: C — Stop or reduce the test activity and follow the agreed assessment procedure.**

Application stability is part of responsible testing.

If a scan starts affecting availability, the tester should stop or reduce activity and notify the appropriate contact when required.

Increasing concurrency or ignoring service impact can cause unnecessary disruption.

### Question 11

**Correct Answer: B — The redirect destination, headers, and resulting application behavior.**

HTTP 302 indicates a temporary redirect.

The tester should inspect:

- The `Location` header.
- The destination URL.
- Whether the destination is within scope.
- Whether the redirect is expected.
- Whether the destination returns meaningful content.

A redirect should not be interpreted as proof that the original endpoint provides access to a resource.

### Question 12

**Correct Answer: B — It makes the test reproducible and supports result verification.**

Recording the exact FFUF command allows another tester to understand how the result was produced.

Useful command documentation includes:

- Target URL.
- Wordlist.
- HTTP method.
- Request body and headers.
- Matchers and filters.
- Fuzzing mode.
- Rate and concurrency settings.
- Recursion configuration.

Reproducibility improves the reliability of assessment findings.

### Question 13

**Correct Answer: B — It is a potential finding that requires authorized verification of exposure and impact.**

A configuration-related filename can be interesting, but its discovery does not automatically prove sensitive information disclosure.

The tester must establish:

- Whether the resource is accessible.
- Whether the response contains meaningful content.
- Whether sensitive information is actually exposed.
- Whether the observation falls within the assessment scope.

Avoid retrieving or disclosing real secrets.

### Question 14

**Correct Answer: B — The exact URL, request context, response behavior, verification evidence, and impact where established.**

A useful finding contains enough information for another person to reproduce and understand the observation.

A report should distinguish confirmed facts from assumptions.

The HTTP status code alone is not sufficient evidence.

### Question 15

**Correct Answer: B — Define scope, establish a baseline, perform controlled discovery, analyze responses, verify findings, and document evidence.**

A responsible workflow combines technical execution with careful interpretation.

FFUF is a discovery tool. Its output must be analyzed and verified before conclusions are drawn.

---

## Section 2 — True or False Answers

### Question 16

**Correct Answer: False**

HTTP 200 means that the server successfully handled the HTTP request according to its response semantics.

It does not guarantee that the requested resource is a real application endpoint.

Applications may return HTTP 200 for:

- Generic fallback pages.
- Single-page application routes.
- Custom error pages.
- Unknown paths handled by a catch-all route.

The response body and application behavior must be examined.

### Question 17

**Correct Answer: True**

A baseline provides a reference for normal application behavior.

It helps identify patterns such as:

- Common response sizes.
- Generic response bodies.
- Default redirects.
- Standard error behavior.
- Normal response headers.

Baseline analysis improves the interpretation of fuzzing results.

### Question 18

**Correct Answer: False**

An administrative path is not automatically a vulnerability.

It may be:

- Publicly accessible but harmless.
- Protected by authentication.
- A generic fallback response.
- An unused route.
- A legitimate application feature.

A vulnerability requires evidence of an actual security weakness and its impact.

### Question 19

**Correct Answer: True**

Request volume and application stability are important considerations.

Excessive requests can affect:

- Server performance.
- Application availability.
- Network resources.
- Rate-limiting systems.
- Other users of the application.

A responsible tester configures suitable limits and monitors the target.

### Question 20

**Correct Answer: True**

A reproducible command and supporting evidence make findings easier to review.

Useful evidence includes:

- Exact command configuration.
- Request method and URL.
- Relevant request headers.
- Response status.
- Response headers.
- Relevant response content.
- Timestamp and testing context.
- Verification steps.

Evidence should be collected and stored according to the assessment's handling requirements.

---

# Section 3 — Practical Scenario Solutions

## Question 21 — Initial Discovery Workflow

### Example Solution

```bash
ffuf -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 5 \
  -rate 10
```

### Explanation

| Option | Purpose |
|---|---|
| `-w directories.txt` | Loads the directory wordlist. |
| `-u` | Specifies the target URL. |
| `FUZZ` | Defines the directory-name insertion point. |
| `-t 5` | Uses five concurrent threads. |
| `-rate 10` | Limits the request rate to 10 requests per second. |

### Three Steps Before Interpreting Results

**1. Establish a baseline**

Request a known nonexistent path and inspect the response.

For example:

```bash
curl -i http://127.0.0.1:8000/nonexistent-baseline-123
```

Record the status code, response headers, body, and size.

**2. Compare candidate responses**

Identify results that differ meaningfully from the baseline.

Consider:

- HTTP status.
- Response size.
- Response body.
- Redirect destination.
- Headers.

**3. Verify interesting candidates**

Manually request selected paths and inspect their behavior.

A candidate should not be considered confirmed merely because it produced HTTP 200.

### Evaluation Criteria

| Requirement | Points |
|---|---:|
| Correct wordlist | 1 |
| Correct target and FUZZ placement | 1 |
| Correct thread count | 1 |
| Correct request rate | 1 |
| Three relevant verification steps | 6 |
| **Total** | **10** |

---

## Question 22 — False Positive Investigation

### 1. Why Might These Results Be False Positives?

All four candidates return:

- HTTP 200.
- Response size of 1250 bytes.

The unknown paths return the same response characteristics as the potentially valid paths.

This suggests that the application may be returning a common fallback page for different requests.

The identical response characteristics do not prove that all four paths are invalid, but they are a strong reason to investigate further.

### 2. Establishing a Baseline

Request a path that is highly unlikely to exist:

```bash
curl -i http://127.0.0.1:8000/random-baseline-path-987
```

Record its response.

The baseline provides a reference for comparing candidate paths.

If the unknown path produces the same response as the candidates, the results require additional investigation.

### 3. Response Characteristics to Compare

| Characteristic | What to Examine |
|---|---|
| HTTP status | Does the response status differ? |
| Response size | Are there meaningful size differences? |
| Response body | Does the content identify a real resource? |
| Headers | Are there meaningful application-specific headers? |
| Redirects | Does the application redirect to another location? |
| Content structure | Does the response contain meaningful endpoint-specific data? |

### 4. Why Is the Status Code Insufficient?

HTTP status codes describe the server's response to a request.

They do not independently describe the business meaning of a route.

A server may return HTTP 200 for nonexistent paths because of:

- Catch-all routing.
- Single-page application behavior.
- Custom fallback handling.
- Generic application responses.

The tester must compare and verify the actual response behavior.

### Evaluation Criteria

| Requirement | Points |
|---|---:|
| Identifies the common response pattern | 2 |
| Explains baseline identification | 2 |
| Lists relevant response characteristics | 3 |
| Explains why HTTP 200 is insufficient | 2 |
| **Total** | **9** |

---

## Question 23 — API Discovery

### Example Solution

```bash
ffuf -w api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -t 5 \
  -rate 10
```

### Explanation

| Option | Purpose |
|---|---|
| `-w api-endpoints.txt` | Loads API endpoint candidates. |
| `-u` | Specifies the API discovery URL. |
| `FUZZ` | Defines where endpoint names are inserted. |
| `-t 5` | Uses five concurrent threads. |
| `-rate 10` | Limits requests to 10 per second. |

Example candidate paths include:

```text
/api/users
/api/products
/api/orders
/api/status
/api/health
```

These are candidate paths, not guaranteed discoveries.

### Distinguishing Meaningful API Responses

A tester should compare candidate responses against a known nonexistent API path.

Useful indicators include:

- JSON response structure.
- Endpoint-specific fields.
- Different status codes.
- Meaningful error messages.
- Consistent application behavior.
- Relevant response headers.

For example, a structured JSON response may indicate a real API route, but the content must still be interpreted.

A generic JSON error response can also be returned by a fallback handler.

### Evaluation Criteria

| Requirement | Points |
|---|---:|
| Correct API wordlist | 2 |
| Correct `/api/FUZZ` target | 2 |
| Correct thread count | 1 |
| Correct request rate | 1 |
| Explains baseline comparison | 2 |
| Identifies useful API response characteristics | 2 |
| **Total** | **10** |

---

## Question 24 — Investigating a Potential Finding

### Example Verification Process

**1. Preserve the original evidence**

Record the discovery context:

- Exact endpoint.
- HTTP method.
- Request URL.
- Relevant request headers.
- FFUF configuration.
- Response status.
- Response headers.
- Response size.
- Timestamp.

Keep an original copy of the relevant request and response evidence according to the assessment's evidence-handling requirements.

**2. Inspect the response**

Review the response for:

- Resource type.
- Content type.
- Unexpected configuration data.
- Internal application information.
- Error messages.
- Access-control behavior.

Do not automatically classify a file as sensitive based on its name.

**3. Determine whether sensitive information is exposed**

Establish whether the response contains information that should not be publicly accessible.

Examples of potentially sensitive categories include:

- Internal configuration details.
- Private application metadata.
- Internal service addresses.
- Non-public system information.

Do not retrieve, reproduce, or disclose actual credentials, tokens, or secrets.

If sensitive information appears, follow the agreed reporting and escalation procedure.

**4. Avoid Modifying the Application**

Use non-destructive verification methods.

Avoid:

- Editing configuration files.
- Uploading test content.
- Deleting resources.
- Changing application settings.
- Attempting to use exposed credentials.
- Performing unrelated actions against the system.

The objective is to establish the observation and its impact without creating unnecessary risk.

**5. Prepare the Assessment Report**

A useful finding should contain:

| Field | Description |
|---|---|
| Title | Short description of the observation |
| Affected Resource | Exact endpoint or resource |
| Severity | Risk classification supported by evidence |
| Description | What was observed |
| Evidence | Relevant request and response details |
| Verification | Steps used to confirm the observation |
| Impact | Demonstrated or reasonably established security impact |
| Recommendation | Appropriate remediation guidance |

### Important Distinction

Finding a potentially sensitive filename is not the same as confirming sensitive information disclosure.

The assessment must establish the actual exposure and impact without exceeding its authorization.

### Evaluation Criteria

| Requirement | Points |
|---|---:|
| Preserves original request and response evidence | 2 |
| Identifies relevant response characteristics | 2 |
| Explains safe sensitivity verification | 3 |
| Avoids destructive or unauthorized actions | 2 |
| Describes appropriate reporting information | 3 |
| **Total** | **12** |

---

## Question 25 — Complete Real-World Assessment Strategy

### Example Solution

A responsible FFUF assessment should follow a structured process.

The following workflow provides an example.

### Stage 1 — Scope and Authorization

**Purpose**

Define exactly what may be tested.

Identify:

- Authorized target URLs.
- Included applications.
- Excluded systems.
- Permitted techniques.
- Request-rate restrictions.
- Testing windows.
- Reporting contacts.

**Potential Mistake**

Assuming that authorization for one application also covers every host or service associated with the same organization.

### Stage 2 — Initial Reconnaissance

**Purpose**

Understand the target's visible application structure before fuzzing.

Identify:

- Main application routes.
- Publicly visible API paths.
- Common resource types.
- Existing navigation structure.
- Relevant application behavior.

**Potential Mistake**

Immediately launching large scans without understanding the target or assessment boundaries.

### Stage 3 — Baseline Identification

**Purpose**

Understand how the application handles known valid and nonexistent paths.

Example:

```bash
curl -i http://127.0.0.1:8000/
```

Compare this with a nonexistent path:

```bash
curl -i http://127.0.0.1:8000/nonexistent-baseline-987
```

Record the response characteristics.

**Potential Mistake**

Assuming that a status code or response size alone is enough to classify a path.

### Stage 4 — Directory and File Discovery

**Purpose**

Identify potentially relevant application resources.

Example:

```bash
ffuf -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 5 \
  -rate 10
```

Use focused wordlists and appropriate response analysis.

**Potential Mistake**

Using an excessively large wordlist without considering request volume or result quality.

### Stage 5 — API Endpoint Discovery

**Purpose**

Identify candidate API resources.

Example:

```bash
ffuf -w api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ \
  -t 5 \
  -rate 10
```

Inspect response structures and compare them with baseline API behavior.

**Potential Mistake**

Treating every response containing JSON as proof of a valid API resource.

### Stage 6 — Request Rate and Concurrency Control

**Purpose**

Keep the assessment within acceptable operational limits.

Relevant FFUF options include:

| Option | Purpose |
|---|---|
| `-rate` | Controls requests per second |
| `-t` | Controls concurrent threads |
| `-maxtime` | Limits total execution time |
| `-maxtime-job` | Limits execution time for an individual job |

**Potential Mistake**

Increasing concurrency simply to finish the assessment faster without considering application capacity.

### Stage 7 — False-Positive Analysis

**Purpose**

Separate meaningful responses from generic application behavior.

Compare:

- Status codes.
- Response sizes.
- Response word counts.
- Response line counts.
- Headers.
- Redirects.
- Response body content.

Use calibration and filters where appropriate, but do not depend on them exclusively.

**Potential Mistake**

Assuming that automatic calibration or a single filter eliminates every false positive.

### Stage 8 — Manual Verification

**Purpose**

Determine whether interesting candidates represent meaningful application resources or security issues.

Example:

```bash
curl -i http://127.0.0.1:8000/admin
```

Use non-destructive verification and remain within the authorized scope.

**Potential Mistake**

Treating a discovered endpoint as a vulnerability without establishing access-control behavior or security impact.

### Stage 9 — Evidence Collection

**Purpose**

Preserve sufficient information for review and reproducibility.

Collect:

- Exact command.
- Target URL.
- Wordlist.
- Request method.
- Relevant headers.
- Response status.
- Response headers.
- Relevant response content.
- Timestamp.
- Verification notes.

FFUF supports output options that can help preserve scan results. Sensitive evidence must be handled according to the assessment requirements.

**Potential Mistake**

Saving only a list of endpoint names without the context needed to reproduce or verify the observations.

### Stage 10 — Reporting and Cleanup

**Purpose**

Communicate findings accurately and leave the environment in the expected state.

The report should distinguish:

- Confirmed observations.
- Potential findings.
- False positives.
- Unverified assumptions.
- Demonstrated security impact.

Follow the agreed procedure for evidence retention and cleanup.

Do not make application changes unless they are explicitly authorized.

**Potential Mistake**

Reporting every discovered path as a vulnerability or failing to distinguish evidence from assumptions.

### Evaluation Criteria

| Requirement | Points |
|---|---:|
| Scope and authorization | 2 |
| Initial reconnaissance | 2 |
| Baseline identification | 2 |
| Directory and file discovery | 2 |
| API endpoint discovery | 2 |
| Rate and concurrency control | 2 |
| False-positive analysis | 2 |
| Manual verification | 2 |
| Evidence collection | 2 |
| Reporting and cleanup | 2 |
| **Total** | **20** |

A strong answer should describe a coherent assessment process rather than simply listing FFUF commands.

---

# Final Scoring

## Question Point Distribution

| Section | Questions | Points |
|---|---|---:|
| Multiple Choice | 1–15 | 15 |
| True / False | 16–20 | 5 |
| Practical Scenarios | 21–25 | 61 |
| **Total** | **1–25** | **81** |

**Passing Score:** 70%

\[
81 \times 0.70 = 56.7
\]

**Minimum passing score: 57 / 81**

## Performance Levels

| Score | Level | Interpretation |
|---|---|---|
| 73–81 | Excellent | Strong real-world assessment methodology |
| 65–72 | Very Good | Good practical reasoning |
| 57–64 | Passed | Core concepts understood; review weaker areas |
| 0–56 | Not Passed | Revisit Part 05 and repeat the assessment |

## Recommended Review Areas

| Topic | Review Focus |
|---|---|
| Authorization | Scope definition and testing boundaries |
| Reconnaissance | Understanding the application before fuzzing |
| Baseline Analysis | Identifying normal and fallback responses |
| Directory Discovery | Focused wordlists and controlled scanning |
| API Discovery | Endpoint patterns and response analysis |
| Rate Control | Request rate and concurrency |
| False Positives | Baseline comparison and filtering |
| Verification | Non-destructive manual inspection |
| Evidence | Reproducibility and documentation |
| Reporting | Accurate findings and impact assessment |

---

## Final Knowledge Check

Before moving to Part 06, you should be able to explain:

1. Why authorization and scope come first.
2. How to establish a response baseline.
3. Why HTTP 200 does not confirm a resource.
4. How to discover directories and API endpoints.
5. How to identify common false-positive patterns.
6. Why request rate and concurrency matter.
7. How to verify interesting results safely.
8. What evidence belongs in an assessment report.
9. How to distinguish observations from confirmed vulnerabilities.
10. Why responsible testing includes application stability and cleanup.

---

**End of Answer Key — Quiz 05: Real-World FFUF Scenarios**