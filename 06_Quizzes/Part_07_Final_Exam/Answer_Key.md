# Final Exam — Answer Key

## FFUF Master Academy

**Document:** Final Exam Answer Key  
**Coverage:** Sections 01–06  
**Question Count:** 120  
**Assessment Type:** Multiple Choice, True / False, and Practical Scenarios

---

## 1. Answer Key — Section 01: Fundamentals

### Multiple Choice

| Question | Answer | Explanation |
|---:|:---:|---|
| 1 | B | FFUF performs web fuzzing by replacing predefined input positions with supplied values. |
| 2 | B | `-w` supplies the wordlist, and `-u` specifies the target URL containing `FUZZ`. |
| 3 | B | FFUF replaces `FUZZ` with values from the configured input source. |
| 4 | C | Response characteristics must be compared with normal application behavior before interpreting results. |
| 5 | C | HTTP status codes provide useful information but do not independently prove resource existence. |
| 6 | B | `-mc` specifies HTTP status codes to match. |
| 7 | A | Response filters exclude results matching specified filtering conditions. |
| 8 | C | `-fs 1250` filters responses with a body size of 1,250 bytes. |
| 9 | B | A baseline helps identify normal responses and distinguish unusual behavior. |
| 10 | B | Wordlists should reflect the target and the assessment objective. |
| 11 | A | `-e` specifies extensions to append to fuzzing inputs. |
| 12 | C | HTTP 429 calls for reducing request pressure and respecting rate limits. |
| 13 | A | Matching selects responses; filtering excludes responses according to specified criteria. |
| 14 | B | Different paths can return similar-sized fallback or error responses. |
| 15 | C | A reliable workflow includes scope validation, baselines, controlled fuzzing, analysis, and verification. |

### True or False

| Question | Answer | Explanation |
|---:|:---:|---|
| 16 | True | `FUZZ` is replaced with values from the configured input source. |
| 17 | False | HTTP 200 can also represent a fallback page or another generic response. |
| 18 | True | Baselines help identify default application behavior and reduce false positives. |
| 19 | False | Matching and filtering have different purposes. |
| 20 | False | Successful execution does not prove that every result is valid or security-relevant. |

### Practical Scenarios — Expected Answers and Scoring

**Question 21 — Basic Directory Discovery**

Example:

```bash
ffuf -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Expected explanation:

- `-w directories.txt` loads candidate directory names.
- `-u` specifies the target URL.
- `FUZZ` identifies the position where each candidate is inserted.
- FFUF sends requests using the generated paths and records their responses.

Suggested scoring: 1 point for a working command, 1 for explaining `-w`, 1 for explaining `FUZZ`, and 1 for describing the request process.

**Question 22 — Baseline and False Positive Analysis**

Expected observations:

- `/random-test-path` is a useful baseline candidate because it is expected not to exist, yet returns HTTP 200 with a response size of 2,450.
- `/admin` and `/dashboard` return the same status and size as the random path. They may be generic fallback responses and require investigation.
- `/login` and `/api/status` have different response sizes and deserve further examination, but their status codes alone do not establish validity.

A suitable baseline procedure is to request one or more unpredictable paths, record their status, size, headers, body characteristics, and redirect behavior, then compare candidate paths against those observations.

Suggested scoring: 2 points for identifying suspicious results, 2 for explaining the baseline, 2 for describing comparisons, and 2 for explaining why HTTP 200 is insufficient.

**Question 23 — Matching and Filtering**

Example commands:

```bash
ffuf -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc 200
```

```bash
ffuf -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -fc 404
```

Expected explanation:

- `-mc 200` matches HTTP 200 responses.
- `-fc 404` filters HTTP 404 responses.
- Matching selects responses that satisfy the specified conditions.
- Filtering excludes responses that satisfy the specified conditions.
- Applying filters without understanding the baseline may hide meaningful responses.

Suggested scoring: 2 points for commands, 2 for explaining the options, and 2 for discussing filtering risks.

**Question 24 — File Extension Discovery**

Example:

```bash
ffuf -w files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.txt,.bak
```

Expected explanation:

- `files.txt` supplies candidate filenames.
- `FUZZ` is replaced with each candidate.
- `-e` appends the selected extensions.
- Responses must be analyzed against a baseline to distinguish actual files from generic application responses.

Suggested scoring: 2 points for a working command, 1 for explaining extension handling, and 1 for describing result verification.

**Question 25 — Controlled Enumeration Workflow**

A strong answer should include:

1. Confirming that the target and testing activities are authorized.
2. Establishing a baseline using a random nonexistent path.
3. Selecting a wordlist relevant to the discovery objective.
4. Using appropriate matching and filtering options.
5. Controlling concurrency and request rate.
6. Comparing candidate responses with baseline behavior.
7. Manually verifying interesting results.
8. Recording commands, timestamps, output, and limitations.

Suggested scoring: 1 point for each relevant element, up to 8 points.

---

## 2. Answer Key — Section 02: Web Enumeration

### Multiple Choice

| Question | Answer | Explanation |
|---:|:---:|---|
| 1 | B | Directory enumeration tests candidate paths to discover potentially accessible directories and routes. |
| 2 | B | A valid basic command uses `-w` for the wordlist and `-u` for the URL containing `FUZZ`. |
| 3 | B | File-oriented wordlists contain candidate filenames and names relevant to file discovery. |
| 4 | B | `-e` specifies extensions to append to fuzzing inputs. |
| 5 | B | Virtual host enumeration tests how HTTP requests behave with different hostnames. |
| 6 | C | The `Host` header is important for name-based virtual hosting. |
| 7 | A | DNS enumeration resolves names; virtual host enumeration tests HTTP host-based behavior. |
| 8 | A | `-H` specifies custom HTTP headers. |
| 9 | B | The command places wordlist values into the HTTP Host header. |
| 10 | B | Unknown hostnames may receive the default virtual host response. |
| 11 | A | Comparing responses against a known baseline helps identify meaningful differences. |
| 12 | B | API endpoint enumeration searches for potentially available API routes. |
| 13 | B | API-focused wordlists contain likely API route names and endpoint paths. |
| 14 | A | HTTP 401 and 403 may indicate that an endpoint exists but requires authentication or authorization. |
| 15 | B | Suitable wordlists, baselines, response analysis, and manual verification form a reliable workflow. |

### True or False

| Question | Answer | Explanation |
|---:|:---:|---|
| 16 | True | Directory enumeration can reveal potentially accessible application paths. |
| 17 | False | DNS enumeration and virtual host enumeration are different processes. |
| 18 | True | The Host header can influence which virtual host responds. |
| 19 | False | HTTP 403 may indicate an existing but restricted resource. |
| 20 | True | Default virtual host responses can create false positives. |

### Practical Scenarios — Expected Answers and Scoring

**Question 21 — Directory and File Enumeration**

A suitable directory enumeration command:

```bash
ffuf -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

A suitable file enumeration command:

```bash
ffuf -w files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.txt,.bak
```

Expected explanation:

- Directory enumeration tests likely directory and route names.
- File enumeration tests likely filenames, optionally with selected extensions.
- Different wordlists can be useful because directories and files have different naming patterns.
- Candidate responses must be compared against a baseline.

Suggested scoring: 2 points for each command, 2 for explaining the difference, and 2 for describing response analysis.

**Question 22 — Virtual Host Enumeration**

Example:

```bash
ffuf -w vhosts.txt \
  -u http://127.0.0.1:8000/ \
  -H "Host: FUZZ.example.local"
```

The hostname pattern must be adapted to the explicitly authorized test environment.

Expected explanation:

- `-H` supplies the HTTP Host header.
- `FUZZ` is replaced by candidate hostname values.
- A default virtual host may respond to invalid hostnames.
- A known baseline hostname should be tested and compared.
- Differences in status, response size, body, headers, and redirects can help identify candidates.
- DNS resolution and HTTP virtual host selection are separate concepts.

Suggested scoring: 2 points for a suitable command, 2 for explaining Host-header fuzzing, 2 for distinguishing DNS from virtual hosting, and 2 for baseline analysis.

**Question 23 — API Endpoint Discovery**

Example:

```bash
ffuf -w api-endpoints.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Expected explanation:

- An API-specific wordlist supplies likely endpoint paths.
- Results should be evaluated using status codes, response bodies, headers, and baseline behavior.
- HTTP 401 or 403 may indicate an existing endpoint with access restrictions.
- A discovered endpoint is not automatically a vulnerability.

Suggested scoring: 2 points for a suitable command, 2 for wordlist selection, 2 for interpreting responses, and 2 for verification methodology.

**Question 24 — False Positive Investigation**

Expected answer:

1. Establish a baseline using an invalid hostname or another authorized nonexistent-host test.
2. Record the default response characteristics.
3. Compare candidate hostnames against the baseline.
4. Investigate meaningful differences without assuming that every difference proves a valid virtual host.
5. Keep testing within the authorized scope.

Suggested scoring: 2 points for the baseline, 2 for comparison criteria, 2 for identifying possible false positives, and 2 for respecting scope.

**Question 25 — Complete Web Enumeration Workflow**

A strong answer should describe:

1. Scope confirmation.
2. Directory and file wordlist selection.
3. API-specific endpoint enumeration.
4. Virtual host testing only when explicitly authorized.
5. Appropriate FFUF command construction.
6. Baseline establishment.
7. Response comparison.
8. Manual verification and evidence recording.

Suggested scoring: 1 point for each element, up to 8 points.

---

## 3. Answer Key — Section 03: Request Fuzzing

### Multiple Choice

| Question | Answer | Explanation |
|---:|:---:|---|
| 1 | B | Request fuzzing tests application behavior using different HTTP request input values. |
| 2 | A | `-X` specifies the HTTP method. |
| 3 | A | The command places `FUZZ` in the GET query parameter value. |
| 4 | B | `-d` supplies request body data. |
| 5 | A | Content-Type describes the format or encoding of the request body. |
| 6 | A | `-H` supplies a custom HTTP header. |
| 7 | A | Header fuzzing tests how the application handles different header values. |
| 8 | B | Cookies can be supplied through the HTTP Cookie header. |
| 9 | B | The command fuzzes the value of the `X-Test` header. |
| 10 | B | Clusterbomb tests combinations of values from multiple wordlists. |
| 11 | B | Pitchfork pairs corresponding entries from multiple wordlists. |
| 12 | D | Clusterbomb generates \(10 \times 20 = 200\) combinations. |
| 13 | A | Baselines help distinguish normal behavior from unusual responses. |
| 14 | A | HTTP 400 may indicate malformed data or failed input validation. |
| 15 | B | Authentication-related tests must use authorized accounts and controlled test cases. |

### True or False

| Question | Answer | Explanation |
|---:|:---:|---|
| 16 | True | `FUZZ` can be placed in a GET query parameter. |
| 17 | True | `-d` supplies request body data. |
| 18 | True | Content-Type can be important when submitting structured request bodies. |
| 19 | False | Clusterbomb and Pitchfork use different input-combination strategies. |
| 20 | False | A different response is an observation that requires analysis, not proof of a vulnerability. |

### Practical Scenarios — Expected Answers and Scoring

**Question 21 — GET Parameter Fuzzing**

Example:

```bash
ffuf -w ids.txt \
  -u "http://127.0.0.1:8000/api/users?id=FUZZ"
```

Expected explanation:

- The wordlist provides candidate values.
- `FUZZ` occupies the `id` query parameter value.
- FFUF sends requests with each candidate value.
- Response differences must be interpreted against normal behavior.

Suggested scoring: 2 points for the command, 2 for explaining the URL position, and 2 for describing response analysis.

**Question 22 — POST Body Fuzzing**

Example:

```bash
ffuf -w values.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "query=FUZZ"
```

Expected explanation:

- `-X POST` selects the HTTP method.
- `-d` supplies request body data.
- `-H` supplies the Content-Type header.
- The body contains the fuzzing position.
- The request format must match what the application expects.

Suggested scoring: 2 points for the command, 2 for explaining the options, and 2 for describing request formatting.

**Question 23 — Header and Cookie Fuzzing**

Example header fuzzing:

```bash
ffuf -w values.txt \
  -u http://127.0.0.1:8000/api/users \
  -H "X-Test: FUZZ"
```

Example cookie fuzzing:

```bash
ffuf -w values.txt \
  -u http://127.0.0.1:8000/api/users \
  -H "Cookie: test=FUZZ"
```

Expected explanation:

- Header fuzzing replaces the selected header value.
- Cookie fuzzing can test a selected cookie value.
- Cookies are commonly sent through the Cookie request header.
- Any authentication-related testing must remain within the authorized scope and use approved test accounts.

Suggested scoring: 2 points for each suitable command, 2 for explaining the fuzzing position, and 2 for discussing authorization.

**Question 24 — Multiple Wordlist Strategies**

Expected explanation:

- Sniper tests fuzzing positions independently.
- Pitchfork pairs corresponding entries from multiple wordlists by index.
- Clusterbomb tests combinations of values from the supplied wordlists.
- For wordlists containing 10 and 20 entries, Clusterbomb generates 200 combinations.

Suggested scoring: 2 points for each strategy, 2 for explaining the difference, and 2 for the combination calculation.

**Question 25 — Complete Request Fuzzing Workflow**

A strong answer should include:

1. Confirming the target and permitted request types.
2. Selecting the appropriate HTTP method.
3. Identifying the correct fuzzing position.
4. Supplying required headers and request body data.
5. Using authorized test accounts if authentication is involved.
6. Establishing a baseline.
7. Selecting an appropriate wordlist and combination strategy.
8. Controlling request pressure.
9. Analyzing and manually verifying response differences.

Suggested scoring: 1 point for each element, up to 9 points.

---

## 4. Answer Key — Section 04: Advanced Features

### Multiple Choice

| Question | Answer | Explanation |
|---:|:---:|---|
| 1 | B | Recursive fuzzing continues discovery within paths found during earlier stages. |
| 2 | A | `-recursion` enables recursion. |
| 3 | B | `-recursion-depth` limits recursion depth. |
| 4 | B | Recursive fuzzing can substantially increase request volume. |
| 5 | B | Sniper tests one fuzzing position at a time. |
| 6 | C | Clusterbomb generates combinations across wordlists. |
| 7 | B | Pitchfork pairs corresponding entries by index. |
| 8 | A | Sniper is appropriate for testing positions independently. |
| 9 | A | `-enc` applies specified encoding operations to fuzzing inputs. |
| 10 | A | URL encoding represents characters that have special meanings in URLs. |
| 11 | B | Calibration helps identify baseline response behavior and reduce some false positives. |
| 12 | A | `-calibrate` enables automatic calibration. |
| 13 | A | Calibration cannot understand every application-specific response pattern. |
| 14 | B | `-t` controls the number of concurrent threads. |
| 15 | B | Thread count controls concurrency; request rate limits requests over time. |

### True or False

| Question | Answer | Explanation |
|---:|:---:|---|
| 16 | True | Recursion can continue discovery inside previously discovered paths. |
| 17 | False | Clusterbomb and Pitchfork generate different combinations. |
| 18 | True | Special characters may require URL encoding. |
| 19 | False | Calibration cannot guarantee that all false positives are eliminated. |
| 20 | True | Excessive concurrency can negatively affect the target. |

### Practical Scenarios — Expected Answers and Scoring

**Question 21 — Recursive Fuzzing**

Example:

```bash
ffuf -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2
```

Expected explanation:

- `-recursion` enables recursive discovery.
- `-recursion-depth 2` limits the configured depth.
- Recursion can discover nested paths.
- Request volume can increase considerably, so the target's capacity and assessment restrictions must be considered.

Suggested scoring: 2 points for the command, 2 for explaining recursion, 2 for explaining depth, and 2 for discussing operational impact.

**Question 22 — Multiple Wordlist Strategies**

Expected explanation:

- Sniper tests positions independently.
- Pitchfork pairs entries by index.
- Clusterbomb tests all combinations.
- The strategy should be selected according to the relationship between the input values and the test objective.

Suggested scoring: 2 points for each strategy and 2 for choosing an appropriate strategy for a described scenario.

**Question 23 — Encoding**

Example:

```bash
ffuf -w values.txt \
  -u "http://127.0.0.1:8000/search?q=FUZZ" \
  -enc "FUZZ:urlencode"
```

Expected explanation:

- Encoding transforms selected fuzzing input values.
- URL encoding is useful when characters have special meanings in URLs.
- Encoding does not encrypt the HTTP connection.
- The resulting behavior must be verified against the application's expected input format.

Suggested scoring: 2 points for the command, 2 for explaining encoding, and 2 for explaining when it is useful.

**Question 24 — Calibration and False Positives**

Example:

```bash
ffuf -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -calibrate
```

Expected explanation:

- Calibration helps identify common baseline response behavior.
- It can reduce some false positives.
- It does not replace manual analysis.
- Application-specific fallback pages and unusual response behavior may still require investigation.

Suggested scoring: 2 points for the command, 2 for explaining calibration, and 2 for describing its limitations.

**Question 25 — Execution Control**

Example:

```bash
ffuf -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 5 \
  -rate 10 \
  -maxtime 300
```

Expected explanation:

- `-t` controls concurrent threads.
- `-rate` controls the request rate.
- `-maxtime` limits the maximum execution time.
- The values should be selected according to the approved test conditions and target capacity.
- Increasing concurrency without considering request rate and target stability can cause unnecessary load.

Suggested scoring: 2 points for a suitable command, 2 for explaining the options, 2 for discussing target stability, and 2 for explaining controlled execution.

---

## 5. Answer Key — Section 05: Real-World Assessment

### Multiple Choice

| Question | Answer | Explanation |
|---:|:---:|---|
| 1 | C | Scope, permitted activities, and restrictions must be established first. |
| 2 | B | Scope validation prevents requests to unauthorized systems. |
| 3 | C | A related hostname is not automatically authorized. |
| 4 | A | A baseline describes normal application behavior. |
| 5 | B | Identical responses for unrelated nonexistent paths can indicate a generic fallback. |
| 6 | C | HTTP 429 requires reducing request pressure and respecting assessment rules. |
| 7 | A | HTTP 403 may indicate a resource exists but access is restricted. |
| 8 | B | Potentially sensitive findings should be verified with minimal authorized interaction. |
| 9 | B | Logs and scan output support reproducibility and investigation. |
| 10 | B | Good documentation includes the request, response, context, evidence, and verification status. |
| 11 | C | A response matching the generic fallback requires further investigation. |
| 12 | B | Uncoordinated high-volume scans can affect availability and violate restrictions. |
| 13 | B | HTTP 401 may indicate that authentication is required. |
| 14 | B | Findings require reproducible evidence and a clearly explained impact. |
| 15 | B | A disciplined workflow combines scope, baselines, controlled testing, analysis, verification, and reporting. |

### True or False

| Question | Answer | Explanation |
|---:|:---:|---|
| 16 | False | A hostname must be explicitly included in the authorized scope. |
| 17 | True | HTTP 429 may indicate rate limiting. |
| 18 | False | An endpoint is not a confirmed vulnerability without demonstrated security impact. |
| 19 | True | Logs and structured output support reproducibility and evidence collection. |
| 20 | True | Manual verification is necessary to interpret automated results and investigate false positives. |

### Practical Scenarios — Expected Answers and Scoring

**Question 21 — Scope and Assessment Preparation**

A strong answer should:

1. Define the approved target as `http://127.0.0.1:8000`.
2. List only the permitted activities: directory enumeration, file enumeration, API endpoint discovery, and controlled request fuzzing.
3. Exclude unrelated hosts and unapproved authentication or destructive tests.
4. Validate the complete target URL against an explicit allowlist before executing a scan.
5. Reject discovered hostnames outside the approved scope unless authorization is formally expanded.
6. Record authorization, target, permitted tests, restrictions, wordlists, execution limits, and assessment dates.

Example scope validation concept:

```bash
APPROVED_TARGET="http://127.0.0.1:8000"

if [[ "$TARGET" != "$APPROVED_TARGET" ]]; then
    echo "Target is outside the approved scope."
    exit 1
fi
```

This exact comparison is suitable for a single fixed target. A system supporting multiple targets should use a carefully defined allowlist and parse URLs rather than relying on loose substring matching.

Suggested scoring: 2 points for scope definition, 2 for target validation, 2 for wordlist and test selection, 2 for handling out-of-scope discoveries, and 2 for preparation records.

**Question 22 — False Positive Investigation**

Expected observations:

- `/random-path` and `/nonexistent-test` return the same status and size as `/admin` and `/dashboard`. This suggests a possible generic fallback response.
- `/admin` and `/dashboard` require comparison with the baseline.
- `/backup` returns HTTP 403 and may represent an access-restricted resource. It should not be treated as proof of a vulnerability.
- `/api/status` has a different response size and deserves further investigation.

A strong verification process should:

1. Request a random nonexistent path.
2. Record status, size, body, headers, and redirects.
3. Compare candidate paths against that baseline.
4. Inspect response content and application-specific behavior.
5. Use minimal, authorized checks for `/backup`.
6. Verify that `/api/status` behaves like a meaningful API route rather than a generic response.
7. Separate endpoint discovery from vulnerability confirmation.

Suggested scoring: 2 points for baseline identification, 2 for fallback analysis, 2 for response comparison, 2 for safe investigation, and 2 for explaining verification requirements.

**Question 23 — Rate Limiting and Target Stability**

A suitable revised command:

```bash
ffuf -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 5 \
  -rate 10
```

Expected explanation:

- HTTP 429 generally indicates that the target is rate limiting requests.
- `-t 40` allows a high number of concurrent threads.
- `-rate 100` permits a high request rate.
- Thread count controls concurrency; request rate controls how many requests are sent over time.
- Reduce request pressure, observe the target's behavior, and follow the assessment rules.
- Record the original and revised settings, timestamps, observed HTTP 429 responses, and any interruption or resumption decisions.

Suggested scoring: 2 points for explaining HTTP 429, 2 for identifying the configuration issues, 2 for the revised command, 2 for explaining the response, and 2 for documenting execution.

**Question 24 — Finding Verification and Evidence Collection**

Expected methodology:

1. Treat `/backup/config.bak` as a potential finding, not a confirmed vulnerability.
2. Confirm that the response is not a generic error or fallback page.
3. Use the minimum necessary authorized request to establish accessibility.
4. Avoid downloading or exposing more information than is required.
5. If permitted, determine whether the resource exposes sensitive configuration information using a proportionate verification method.
6. Record the request, response status, relevant headers, response characteristics, timestamp, and a carefully redacted evidence excerpt.
7. Explain the potential impact based on the information actually confirmed.
8. Store evidence securely and restrict access to it.

The tester should not assume that a backup filename is sensitive simply because of its name. The actual exposure and its impact must be established within the approved scope.

Suggested scoring: 2 points for distinguishing a potential finding from a confirmed vulnerability, 2 for safe verification, 2 for evidence collection, 2 for impact assessment, and 2 for secure evidence handling.

**Question 25 — Complete Real-World Assessment**

Example commands:

Directory enumeration:

```bash
ffuf -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 5 \
  -rate 10
```

File enumeration:

```bash
ffuf -w files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .php,.txt,.bak \
  -t 5 \
  -rate 10
```

API endpoint enumeration:

```bash
ffuf -w api-endpoints.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 5 \
  -rate 10
```

A complete answer should also cover:

- Authorization and scope validation.
- Baseline requests and response characteristics.
- Wordlist selection based on the discovery objective.
- Controlled concurrency and request rate.
- False-positive investigation.
- Manual verification of interesting results.
- Evidence collection and secure storage.
- Limitations and untested areas.
- Final recommendations and reproducible execution details.

Suggested scoring: 1 point for each of the 12 requested tasks, up to 12 points.

---

## 6. Answer Key — Section 06: Automation

### Multiple Choice

| Question | Answer | Explanation |
|---:|:---:|---|
| 1 | B | Automation improves consistency, repeatability, and efficiency. |
| 2 | B | `-o` specifies the output file. |
| 3 | C | `-of json` selects JSON output format. |
| 4 | B | JSON provides structured data for external processing. |
| 5 | B | `$1` is the first positional argument passed to a Bash script. |
| 6 | B | `-z` checks whether a string is empty. |
| 7 | A | `-f` checks whether a path is an existing regular file. |
| 8 | B | `$?` contains the exit status of the most recently executed command. |
| 9 | A | A later command can overwrite the value available through `$?`. |
| 10 | B | Timestamped filenames help prevent accidental overwriting and identify executions. |
| 11 | B | Targets must be compared against an explicitly defined authorized scope. |
| 12 | B | Post-processing extracts, organizes, validates, and analyzes scan results. |
| 13 | A | `jq` is a command-line JSON processor. |
| 14 | B | Logging records execution details and supports troubleshooting and reproducibility. |
| 15 | B | A reliable pipeline validates inputs, controls execution, handles errors, validates output, and preserves logs. |

### True or False

| Question | Answer | Explanation |
|---:|:---:|---|
| 16 | True | `-o` specifies the output file; `-of` specifies the output format. |
| 17 | False | A successful process exit status does not validate every discovered endpoint. |
| 18 | True | Input validation can prevent avoidable failures caused by missing or unreadable files. |
| 19 | True | The JSON structure should be validated before extracting fields. |
| 20 | True | A complete pipeline includes scope validation, controlled execution, error handling, result processing, and manual verification. |

### Practical Scenarios — Expected Answers and Scoring

**Question 21 — FFUF JSON Output**

Example:

```bash
ffuf -w directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -o ffuf-results.json \
  -of json
```

Expected explanation:

- `-o` specifies the output filename.
- `-of json` selects JSON format.
- JSON can be consumed by Python, `jq`, or other processing tools.
- Individual results may contain fields such as URL, status, response size, and other recorded response metadata.

Suggested scoring: 2 points for the command, 2 for distinguishing the options, 2 for explaining JSON, and 2 for identifying useful result fields.

**Question 22 — Bash Input Validation**

Example:

```bash
#!/usr/bin/env bash

WORDLIST="${1:-}"

if [[ -z "$WORDLIST" ]]; then
    echo "Error: wordlist path is required."
    exit 1
fi

if [[ ! -f "$WORDLIST" ]]; then
    echo "Error: wordlist file does not exist."
    exit 1
fi

if [[ ! -r "$WORDLIST" ]]; then
    echo "Error: wordlist file is not readable."
    exit 1
fi

echo "Wordlist validation successful: $WORDLIST"
```

Expected explanation:

- `$1` contains the first positional argument.
- `-z` checks whether a string is empty.
- `-f` checks whether a regular file exists.
- `-r` checks whether the file is readable.
- Validation must happen before FFUF execution so invalid input does not cause avoidable execution failures.

Suggested scoring: 3 points for working validation, 2 for explaining the Bash expressions, 2 for error handling, and 1 for explaining why validation comes first.

**Question 23 — Automated Scan Execution**

Example:

```bash
#!/usr/bin/env bash

set -u

TARGET="http://127.0.0.1:8000/FUZZ"
WORDLIST="directories.txt"
THREADS=5
RATE=10

if [[ ! -f "$WORDLIST" || ! -r "$WORDLIST" ]]; then
    echo "Error: wordlist is missing or unreadable."
    exit 1
fi

TIMESTAMP=$(date +"%Y%m%d_%H%M%S")
OUTPUT="ffuf-results_${TIMESTAMP}.json"

ffuf -w "$WORDLIST" \
    -u "$TARGET" \
    -t "$THREADS" \
    -rate "$RATE" \
    -o "$OUTPUT" \
    -of json

STATUS=$?

if [[ "$STATUS" -eq 0 ]]; then
    echo "FFUF completed successfully."
    echo "Output: $OUTPUT"
else
    echo "FFUF execution failed with exit status: $STATUS"
    exit "$STATUS"
fi
```

Expected explanation:

- `date` creates a timestamp for the output filename.
- `-t 5` sets five concurrent threads.
- `-rate 10` limits the request rate to ten requests per second.
- `-o` specifies the output file.
- `-of json` selects JSON output.
- `STATUS=$?` captures the FFUF exit status immediately after execution.
- The captured value is checked before other commands can overwrite `$?`.

Suggested scoring: 3 points for a working script, 1 for timestamp generation, 2 for FFUF options, 2 for exit-status handling, and 2 for explaining the behavior.

**Question 24 — JSON Post-Processing**

Example Python implementation:

```python
import json
from pathlib import Path

file_path = Path("ffuf-results.json")

if not file_path.is_file():
    raise SystemExit("Error: result file does not exist.")

try:
    with file_path.open("r", encoding="utf-8") as file:
        data = json.load(file)
except json.JSONDecodeError as error:
    raise SystemExit(f"Error: invalid JSON: {error}")

if not isinstance(data, dict):
    raise SystemExit("Error: expected a JSON object.")

results = data.get("results")

if not isinstance(results, list):
    raise SystemExit("Error: 'results' must exist and be a list.")

if not results:
    print("No results were recorded.")
    raise SystemExit(0)

for item in results:
    if not isinstance(item, dict):
        print("Skipping invalid result entry.")
        continue

    url = item.get("url")
    status = item.get("status")

    print(f"URL: {url} | Status: {status}")
```

Expected explanation:

- `Path.is_file()` checks whether the file exists as a regular file.
- `json.load()` parses the JSON document.
- `JSONDecodeError` handles malformed JSON.
- The top-level object and `results` list are validated before processing.
- An empty list is handled without attempting to iterate over nonexistent results.
- Extracted paths and status codes are observations, not automatic vulnerability confirmations.

Suggested scoring: 2 points for file validation, 2 for JSON parsing and error handling, 2 for structure validation, 2 for extracting fields, and 2 for explaining why results require verification.

**Question 25 — Complete Automation Pipeline**

A strong design should contain the following stages:

1. **Configuration:** Define the authorized target, wordlist, output directory, thread count, request rate, and execution limits.
2. **Scope validation:** Compare the requested target against an explicit allowlist. Reject targets outside the approved scope.
3. **Wordlist validation:** Check that the file exists, is a regular file, and is readable.
4. **Output preparation:** Create the output directory and generate a timestamped filename.
5. **Controlled execution:** Run FFUF using the configured concurrency and request-rate limits.
6. **Exit-status handling:** Capture `$?` immediately after FFUF and handle unsuccessful execution.
7. **Output validation:** Check that the expected JSON file exists and contains valid JSON.
8. **Structure validation:** Confirm that the top-level `results` property exists and is a list.
9. **Post-processing:** Extract useful fields such as URL and status while handling malformed or incomplete entries.
10. **Logging:** Record the target, wordlist, command settings, timestamp, exit status, output path, and errors.
11. **Historical preservation:** Keep separate timestamped outputs rather than overwriting previous scans.
12. **Manual verification:** Review interesting results against baseline behavior and confirm their relevance before reporting.

Representative command:

```bash
ffuf -w "$WORDLIST" \
  -u "$TARGET" \
  -t 5 \
  -rate 10 \
  -o "$OUTPUT_FILE" \
  -of json
```

A reliable pipeline must also distinguish between a process execution failure and an HTTP response returned by the target. These are different kinds of status information.

Suggested scoring: 1 point for each of the 12 requested design elements, up to 12 points.

---

## 7. Assessment and Scoring Guidance

The six exam sections contain 20 questions each:

- 15 multiple-choice questions.
- 5 True / False questions.
- 5 practical scenario questions.

**Total examination size: 120 questions.**

### Recommended scoring model

Use the following model consistently across all six sections:

| Question Type | Questions | Points per Question | Maximum Points |
|---|---:|---:|---:|
| Multiple Choice | 15 | 1 | 15 |
| True / False | 5 | 1 | 5 |
| Practical Scenarios | 5 | 10 | 50 |
| **Total** | **25** | | **70** |

Each section has a maximum score of 70 points.

The six-section examination therefore has a maximum score of 420 points.

### Practical response evaluation

Practical answers should be evaluated on:

- Technical correctness.
- Appropriate FFUF command construction.
- Understanding of the relevant options.
- Quality of technical reasoning.
- Scope and authorization awareness.
- Baseline and false-positive analysis.
- Safe verification methodology.
- Evidence and reporting quality.

Award partial credit when the candidate demonstrates correct reasoning but makes a minor syntax or implementation mistake. Do not award full credit for a command that is syntactically correct but violates the scenario's authorization restrictions.

### Recommended final examination threshold

| Result | Score |
|---|---:|
| Maximum | 420 |
| Recommended pass mark | 294 (70%) |

A passing total should not override serious safety or authorization failures. A candidate who knowingly performs out-of-scope or destructive testing should not be considered to have demonstrated professional assessment competence.

### General grading principles

1. Accept technically equivalent commands when they satisfy the question's requirements.
2. Accept alternative explanations when they demonstrate the same underlying concept.
3. Award partial credit for correct reasoning.
4. Do not treat HTTP status codes as independent proof of resource validity or vulnerability.
5. Require candidates to distinguish discovered endpoints from confirmed security findings.
6. Evaluate practical answers according to both technical correctness and responsible testing methodology.
7. Record the score for each section separately as well as the overall result.

**End of Final Exam Answer Key**