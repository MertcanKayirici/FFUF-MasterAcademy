# Lab 41 — HTB Web Enumeration

## 1. Lab Overview

Hack The Box (HTB) provides hands-on cybersecurity environments where learners investigate vulnerable machines, identify exposed services, and understand how applications behave under different conditions.

Web enumeration is often an important part of an HTB machine assessment. A machine may expose a web application on a standard port, an alternate port, or multiple virtual hosts. The application may also contain hidden directories, exposed files, API endpoints, and authentication-related resources.

FFUF helps automate content discovery by sending controlled HTTP requests and analyzing the responses.

However, FFUF is only one part of the assessment process. Effective HTB enumeration requires understanding the target, identifying web services, establishing response baselines, selecting appropriate wordlists, and manually verifying discoveries.

In this lab, you will develop a structured workflow for using FFUF during authorized HTB machine assessments.

### Learning Objectives

- Understand where FFUF fits into an HTB web assessment.
- Identify web services and target URLs.
- Establish HTTP response baselines.
- Perform directory and file discovery.
- Investigate alternative web ports.
- Discover virtual hosts.
- Enumerate API endpoints.
- Identify parameter candidates.
- Analyze HTTP status codes and response characteristics.
- Reduce false positives.
- Verify interesting findings manually.
- Organize evidence for an HTB machine report.

**Target:** An authorized HTB machine or an academy-controlled local training environment.

**Authorization:** Only assess machines and services assigned to your active HTB environment. Follow the platform's rules and the machine's intended scope.

---

## 2. Understanding the HTB Web Enumeration Workflow

An HTB machine may expose multiple services. Web enumeration begins after identifying a web service and determining how to communicate with it.

A typical workflow:

```text
       Identify Assigned Machine
                |
                v
       Discover Exposed Services
                |
                v
       Identify Web Ports
                |
                v
       Inspect HTTP Applications
                |
                v
       Establish Response Baselines
                |
                v
       Select Enumeration Strategy
                |
                v
       Run Focused FFUF Scans
                |
                v
       Verify Interesting Findings
                |
                v
       Document Evidence
```

FFUF is most useful after you have identified a relevant HTTP service.

Do not assume that every machine exposes a web server on port 80.

### Common Web Ports

| Port | Common Service |
|---|---|
| 80 | HTTP |
| 443 | HTTPS |
| 8000 | Alternative HTTP |
| 8080 | Alternative HTTP |
| 8443 | Alternative HTTPS |
| 3000 | Common development web service |
| 5000 | Common development web service |

These are common conventions, not guarantees. Always verify the actual service.

---

## 3. Stage 1 — Identify the Target and Scope

Start by reviewing the assigned HTB machine.

Record:

- Machine name.
- Assigned IP address.
- Machine status.
- Permitted target scope.
- Relevant platform instructions.
- Any provided credentials or connection requirements.

Use the actual IP address assigned by HTB.

For the examples in this lab, the following address is illustrative:

```bash
TARGET_IP="10.10.10.10"
```

Do not use this example address as an actual target.

### Identify Web Services

If service discovery has already identified an HTTP service, record its port.

For example:

```bash
TARGET="http://10.10.10.10"
```

For an alternate HTTP port:

```bash
TARGET="http://10.10.10.10:8080"
```

For HTTPS:

```bash
TARGET="https://10.10.10.10"
```

The target URL must match the actual service.

### Important

Do not assume that a port is running HTTP solely because it is commonly associated with web services.

Verify the protocol and service before beginning FFUF enumeration.

---

## 4. Stage 2 — Prepare the Workspace

Create a directory for the machine:

```bash
mkdir -p results/htb-machine/{reconnaissance,directories,files,vhosts,api,parameters,verification}
```

Set the target URL:

```bash
TARGET="http://10.10.10.10"
```

Use appropriate wordlists from the academy or an installed collection such as SecLists.

Example:

```text
wordlists/
├── directories.txt
├── files.txt
├── extensions.txt
├── hidden-files.txt
├── backup-files.txt
├── vhosts.txt
├── api-endpoints.txt
├── parameters.txt
└── http-methods.txt
```

The exact wordlist depends on the target and the assessment objective.

### Record Machine Information

Create:

```text
results/htb-machine/machine-notes.md
```

Template:

```markdown
# HTB Machine Notes

## Machine Name

## Target IP

## Web Services

## HTTP Ports

## HTTPS Ports

## Application Technologies

## Initial Observations

## Enumeration Hypotheses

## Findings

## Verification Notes
```

Keep the machine's observations and evidence organized from the beginning.

---

## 5. Stage 3 — Initial Web Reconnaissance

Inspect the root page of the identified web service.

```bash
curl -i "$TARGET/"
```

Review:

- HTTP status code.
- Server headers.
- Content type.
- Redirect behavior.
- Page title.
- Application content.
- Visible links.
- Cookies.
- Authentication prompts.

Inspect headers separately:

```bash
curl -I "$TARGET/"
```

### Inspect the Application in a Browser

Open the target in a browser and investigate:

- Homepage content.
- Navigation links.
- Login forms.
- HTML source.
- JavaScript references.
- Browser Network requests.
- Error messages.
- Application-specific routes.

JavaScript files may reveal endpoint names or application paths that can guide FFUF wordlist selection.

### Save Initial Observations

Create:

```text
results/htb-machine/reconnaissance/initial-observations.md
```

Record the application behavior without assuming that an observed technology or header is accurate proof of the underlying software.

---

## 6. Stage 4 — Establish a Response Baseline

Before running a large wordlist, compare a known path with an unlikely path.

Known path:

```bash
curl -i "$TARGET/"
```

Unknown path:

```bash
curl -i "$TARGET/this-path-should-not-exist"
```

Compare:

| Property | Known Path | Unknown Path |
|---|---|---|
| Status code | Record | Record |
| Response size | Record | Record |
| Content type | Record | Record |
| Redirect behavior | Record | Record |
| Response body | Inspect | Inspect |

Some web applications return a custom page for every unknown route.

This can cause FFUF to report many false positives.

### Example: Generic Response Behavior

An application might return:

```text
HTTP/1.1 200 OK
Content-Type: text/html
```

for both valid and invalid paths.

The status code alone is therefore insufficient.

### Save the Baseline

```text
results/htb-machine/reconnaissance/baseline.md
```

Record the actual response characteristics observed on the machine.

---

## 7. Stage 5 — Directory Enumeration

Directory discovery is one of the most common FFUF use cases in HTB web assessments.

Use a suitable directory wordlist:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u "$TARGET/FUZZ" \
  -mc all \
  -o results/htb-machine/directories/directories.json \
  -of json
```

### What to Investigate

Potential paths may include:

```text
/admin
/dashboard
/dev
/backup
/uploads
/assets
/docs
```

These are examples, not guaranteed findings.

Inspect results for:

- Different status codes.
- Distinct response sizes.
- Redirects.
- Authentication-related responses.
- Application-specific content.

### Verify Interesting Candidates

If FFUF reports a candidate such as `/admin`:

```bash
curl -i "$TARGET/admin"
```

Compare the response with the unknown-path baseline.

### Targeted Directory Enumeration

If a directory is verified and the assessment scope permits further enumeration:

```bash
ffuf \
  -w wordlists/files.txt \
  -u "$TARGET/admin/FUZZ" \
  -mc all \
  -o results/htb-machine/directories/admin-files.json \
  -of json
```

Targeted scans are often more useful than repeatedly running large wordlists against the entire application.

---

## 8. Stage 6 — File and Extension Discovery

Some HTB machines expose useful files through the web root.

Possible examples:

```text
robots.txt
sitemap.xml
readme.txt
config.php
backup.zip
```

Use a filename wordlist:

```bash
ffuf \
  -w wordlists/files.txt \
  -u "$TARGET/FUZZ" \
  -mc all \
  -o results/htb-machine/files/files.json \
  -of json
```

Test extensions:

```bash
ffuf \
  -w wordlists/files.txt \
  -u "$TARGET/FUZZ" \
  -e .txt,.html,.php,.json \
  -mc all \
  -o results/htb-machine/files/extensions.json \
  -of json
```

### Verify a File Candidate

```bash
curl -i "$TARGET/robots.txt"
```

Inspect:

- Content type.
- Response body.
- File content.
- Redirects.
- Whether the response is a real resource or a generic application page.

Do not assume that a successful response represents an existing physical file.

---

## 9. Stage 7 — Enumerate Alternative Web Ports

An HTB machine may expose more than one web application.

For example:

```text
http://10.10.10.10/
http://10.10.10.10:8080/
http://10.10.10.10:8000/
```

Treat each confirmed web service as a separate application until evidence shows that they share the same content or backend.

Set a separate target variable:

```bash
TARGET_8080="http://10.10.10.10:8080"
```

Inspect the service:

```bash
curl -i "$TARGET_8080/"
```

Run a focused directory scan:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u "$TARGET_8080/FUZZ" \
  -mc all \
  -o results/htb-machine/directories/port-8080.json \
  -of json
```

### Why Separate Results?

Different ports may host:

- Different applications.
- Development interfaces.
- Administrative panels.
- API services.
- Reverse proxies.
- Different authentication systems.

Keep their results separate to avoid mixing findings from different services.

---

## 10. Stage 8 — Virtual Host Discovery

Some HTB machines use virtual hosting.

Multiple hostnames may resolve to the same IP address while exposing different applications.

If the machine provides a domain or a hostname pattern, use it to guide discovery.

Example:

```bash
ffuf \
  -w wordlists/vhosts.txt \
  -H "Host: FUZZ.example.htb" \
  -u http://10.10.10.10/ \
  -mc all \
  -o results/htb-machine/vhosts/vhosts.json \
  -of json
```

Replace `example.htb` with the actual domain or hostname pattern associated with the machine.

### Understand the Difference

| Mechanism | Purpose |
|---|---|
| DNS | Resolves a hostname to an IP address |
| HTTP Host header | Identifies the requested hostname to the web server |
| TLS SNI | Indicates the hostname during TLS negotiation |

A Host header response does not automatically prove that the hostname exists in DNS.

### Establish a Host Header Baseline

Test an unlikely hostname:

```bash
curl -i \
  -H "Host: nonexistent.example.htb" \
  http://10.10.10.10/
```

Compare it with the normal request:

```bash
curl -i http://10.10.10.10/
```

### Verify a Candidate

```bash
curl -i \
  -H "Host: candidate.example.htb" \
  http://10.10.10.10/
```

Look for meaningful differences in:

- Application content.
- Response size.
- Status code.
- Redirect behavior.
- Headers.

If the room or machine instructions require local hostname resolution, follow the provided setup procedure.

---

## 11. Stage 9 — API Endpoint Discovery

Some HTB applications expose APIs that are not directly linked from the homepage.

Start by identifying an API prefix through browser requests, application source code, or visible documentation.

Common examples:

```text
/api
/api/v1
/api/v2
/rest
```

Use an endpoint wordlist:

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u "$TARGET/api/FUZZ" \
  -mc all \
  -o results/htb-machine/api/api-endpoints.json \
  -of json
```

Potential endpoint names:

```text
users
products
orders
status
health
settings
reports
```

### Verify a Candidate

```bash
curl -i "$TARGET/api/status"
```

If the response is JSON:

```bash
curl -s "$TARGET/api/status" | python3 -m json.tool
```

### Investigate

- Response content type.
- JSON structure.
- Error messages.
- Resource names.
- Authentication requirements.
- API version patterns.
- Nested resource paths.

A route returning HTTP 200 is not automatically a valid API endpoint. Inspect the response content and compare it with the baseline.

---

## 12. Stage 10 — Parameter Discovery

Applications may accept parameters that change their behavior.

For example:

```text
/search?query=example
/products?category=books
/users?page=1
```

Use the parameter wordlist:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -u "$TARGET/search?FUZZ=test" \
  -mc all \
  -o results/htb-machine/parameters/get-parameters.json \
  -of json
```

### Test Parameter Values

After identifying a parameter candidate, investigate how it behaves with controlled values.

```bash
ffuf \
  -w wordlists/query-values.txt \
  -u "$TARGET/search?query=FUZZ" \
  -mc all \
  -o results/htb-machine/parameters/query-values.json \
  -of json
```

Compare:

- Response size.
- Status code.
- Returned content.
- Error messages.
- Redirect behavior.

### POST Parameter Discovery

If the room objective and endpoint support form-encoded POST requests:

```bash
ffuf \
  -w wordlists/parameters.txt \
  -X POST \
  -d "FUZZ=test" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -u "$TARGET/login" \
  -mc all \
  -o results/htb-machine/parameters/post-parameters.json \
  -of json
```

Use the request format supported by the actual application.

Do not assume that every POST endpoint accepts form data.

---

## 13. Stage 11 — Response Filtering and False Positive Reduction

HTB machines may use custom error pages, redirects, or fallback routes.

Use automatic calibration:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u "$TARGET/FUZZ" \
  -mc all \
  -ac \
  -o results/htb-machine/directories/calibrated.json \
  -of json
```

If a generic response size has been identified, filter it:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u "$TARGET/FUZZ" \
  -mc all \
  -fs 1234 \
  -o results/htb-machine/directories/filtered.json \
  -of json
```

Replace `1234` with the actual baseline response size.

### Important Response Codes

| Status | Interpretation |
|---|---|
| 200 | Successful HTTP response; inspect content |
| 301 | Permanent redirect |
| 302 | Temporary redirect |
| 401 | Authentication required |
| 403 | Access forbidden |
| 404 | Resource not found |
| 405 | HTTP method not allowed |
| 429 | Rate limit exceeded |
| 500 | Server-side error |

Do not automatically discard 401 or 403 responses. They may identify resources that require authorization.

Do not classify a resource as confirmed based only on its HTTP status.

---

## 14. Stage 12 — Manual Verification

Every important FFUF result should be manually verified.

For a candidate directory:

```bash
curl -i "$TARGET/admin"
```

For a candidate file:

```bash
curl -i "$TARGET/robots.txt"
```

For an API endpoint:

```bash
curl -i "$TARGET/api/status"
```

For a virtual host:

```bash
curl -i \
  -H "Host: candidate.example.htb" \
  http://10.10.10.10/
```

### Verification Procedure

1. Identify the exact candidate.
2. Reproduce the request manually.
3. Inspect response headers.
4. Inspect the response body.
5. Compare it with the baseline.
6. Check whether the response is consistent.
7. Record the evidence.
8. Assign an appropriate confidence level.

### Finding Classification

| Classification | Meaning |
|---|---|
| Confirmed | Behavior manually verified |
| Candidate | Interesting response requiring more investigation |
| False Positive | Generic or misleading response |
| Inconclusive | Available evidence is insufficient |

A confirmed endpoint does not automatically represent a vulnerability.

---

## 15. Stage 13 — Controlled Enumeration

Use conservative request settings during enumeration.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u "$TARGET/FUZZ" \
  -mc all \
  -rate 10 \
  -t 5 \
  -maxtime 120 \
  -o results/htb-machine/directories/controlled-scan.json \
  -of json
```

Relevant options:

| Option | Purpose |
|---|---|
| `-rate` | Limits requests per second |
| `-t` | Controls concurrent threads |
| `-maxtime` | Limits total scan duration |
| `-p` | Adds a delay between requests |

Monitor:

- Request volume.
- Response times.
- HTTP 429 responses.
- Server stability.
- Unexpected errors.

If the target becomes unstable or rate limits are encountered, stop and reassess the scan.

Use only the request volume permitted by the environment.

---

## 16. Stage 14 — Evidence Organization

Keep raw FFUF output and manual verification notes separate.

Recommended directory structure:

```text
results/htb-machine/
├── reconnaissance/
│   ├── initial-observations.md
│   └── baseline.md
├── directories/
│   ├── directories.json
│   ├── admin-files.json
│   ├── calibrated.json
│   └── port-8080.json
├── files/
│   ├── files.json
│   └── extensions.json
├── vhosts/
│   └── vhosts.json
├── api/
│   └── api-endpoints.json
├── parameters/
│   ├── get-parameters.json
│   ├── query-values.json
│   └── post-parameters.json
├── verification/
│   └── findings.md
├── machine-notes.md
└── report.md
```

Only create directories for techniques actually used.

### Inspect JSON Results

```bash
python3 -m json.tool results/htb-machine/directories/directories.json
```

### Findings Template

Create:

```text
results/htb-machine/verification/findings.md
```

```markdown
# HTB Web Enumeration Findings

## Machine

## Target

## Web Services

## Finding 1

- Type:
- URL:
- Discovery Method:
- HTTP Status:
- Content Type:
- Response Characteristics:
- Manual Verification:
- Confidence:

## Finding 2

- Type:
- URL:
- Discovery Method:
- HTTP Status:
- Content Type:
- Response Characteristics:
- Manual Verification:
- Confidence:

## False Positives

## Inconclusive Results

## Limitations

## Conclusion
```

Preserve original JSON results so that findings can be reproduced.

Do not include passwords, private keys, tokens, or other secrets in reports unless the authorized reporting format explicitly requires controlled evidence handling.

---

## 17. Practical HTB-Style Scenario

### Scenario

You are assigned an HTB machine with a web application running on an identified HTTP service.

The initial page contains a basic application interface. The machine's objective suggests that an additional web resource may be available.

Your task is to use FFUF to investigate the web application systematically.

The following target is illustrative:

```bash
TARGET="http://10.10.10.10"
```

Replace it with the actual assigned machine address.

### Task 1 — Initial Reconnaissance

Inspect the homepage:

```bash
curl -i "$TARGET/"
```

Inspect an unknown path:

```bash
curl -i "$TARGET/not-a-real-resource"
```

Record the response baseline.

### Task 2 — Directory Discovery

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u "$TARGET/FUZZ" \
  -mc all \
  -o results/htb-machine/directories/scenario.json \
  -of json
```

Identify candidates and verify them manually.

### Task 3 — File Discovery

Run:

```bash
ffuf \
  -w wordlists/files.txt \
  -u "$TARGET/FUZZ" \
  -mc all \
  -o results/htb-machine/files/scenario.json \
  -of json
```

Inspect any interesting file candidates.

### Task 4 — Specialized Enumeration

Based on the application's behavior, choose one:

- Virtual host discovery.
- API endpoint discovery.
- GET parameter discovery.
- Alternative web port enumeration.

Explain why your chosen technique is relevant.

### Task 5 — Verification

Manually request the most interesting candidates.

Compare their behavior with the baseline and classify the findings.

### Task 6 — Reporting

Create:

```text
results/htb-machine/report.md
```

Include:

- Target and scope.
- Web services.
- Enumeration methodology.
- FFUF commands.
- Candidate results.
- Manual verification.
- False positives.
- Limitations.
- Conclusion.

---

## 18. Practical Exercises

### Exercise 1 — Machine Preparation

- Select an authorized HTB machine.
- Record its assigned IP address.
- Identify the permitted scope.
- Prepare a results directory.
- Record the web service ports.

### Exercise 2 — Baseline Analysis

- Inspect the homepage.
- Request an unknown path.
- Compare status codes and response sizes.
- Record redirects and content types.

### Exercise 3 — Directory Enumeration

- Select an appropriate wordlist.
- Run a focused scan.
- Identify interesting candidates.
- Verify them manually.

### Exercise 4 — File Discovery

- Enumerate common filenames.
- Test suitable extensions.
- Inspect response bodies.
- Distinguish real files from generic responses.

### Exercise 5 — Alternative Port Assessment

- Identify another confirmed web service.
- Set a separate target URL.
- Inspect the application.
- Run a focused enumeration scan.
- Compare its behavior with the first web service.

### Exercise 6 — Virtual Host Assessment

- Identify a relevant hostname pattern.
- Establish a Host header baseline.
- Run a focused virtual host scan.
- Verify interesting candidates.

### Exercise 7 — API and Parameter Discovery

- Identify an API prefix if present.
- Enumerate endpoint candidates.
- Test relevant parameter names.
- Inspect JSON responses.
- Record meaningful behavior changes.

### Exercise 8 — Evidence and Reporting

- Save raw JSON output.
- Record manual requests.
- Classify findings.
- Document false positives.
- Create a final report.

---

## 19. Common Mistakes

### 19.1 Assuming Every Machine Uses Port 80

A machine may expose its web application on an alternative port.

**Better approach:** Identify and verify the actual web service before setting the target URL.

### 19.2 Running FFUF Before Inspecting the Application

Blind enumeration may miss useful information already visible in the application.

**Better approach:** Inspect the homepage, source code, browser requests, and response headers first.

### 19.3 Ignoring the Baseline

A generic fallback response may cause many false positives.

**Better approach:** Compare known and unknown paths before interpreting results.

### 19.4 Treating Every 403 Response as a Vulnerability

A 403 response may simply indicate access restrictions.

**Better approach:** Record the response as a candidate and investigate only within the authorized scope.

### 19.5 Ignoring Alternative Ports

Different ports may host entirely different applications.

**Better approach:** Keep separate notes and results for each confirmed web service.

### 19.6 Confusing DNS Subdomains with Virtual Hosts

A Host header result does not automatically establish public DNS resolution.

**Better approach:** Distinguish DNS, HTTP Host headers, and TLS SNI.

### 19.7 Running Oversized Wordlists Without a Hypothesis

Large scans can produce unnecessary traffic and noisy results.

**Better approach:** Use application clues to select focused wordlists.

### 19.8 Failing to Verify Findings

FFUF reports response characteristics, not confirmed vulnerabilities.

**Better approach:** Reproduce interesting requests manually and inspect the actual response.

### 19.9 Mixing Results from Different Services

Combining outputs from several ports can make the assessment difficult to reproduce.

**Better approach:** Keep evidence organized by target service and port.

---

## 20. Knowledge Check

1. What role does FFUF play in an HTB web assessment?
2. Why should the assigned target and scope be recorded first?
3. Why might a machine expose multiple web services?
4. What is a response baseline?
5. How can a generic fallback page create false positives?
6. When should directory enumeration be used?
7. What is the purpose of file and extension discovery?
8. How does virtual host discovery differ from DNS subdomain discovery?
9. Why should different web ports have separate result directories?
10. What information can an API response reveal?
11. Why should 401 and 403 responses not automatically be discarded?
12. What does HTTP 429 indicate?
13. Why should interesting FFUF results be manually verified?
14. What information should be preserved in a web enumeration report?
15. Why is a confirmed endpoint not automatically a vulnerability?

---

## 21. Completion Checklist

- [ ] Identified the assigned machine and scope.
- [ ] Identified the web service and port.
- [ ] Prepared a dedicated workspace.
- [ ] Inspected the application manually.
- [ ] Established a response baseline.
- [ ] Performed directory enumeration.
- [ ] Performed file and extension discovery.
- [ ] Investigated relevant alternative web ports.
- [ ] Investigated virtual hosts when relevant.
- [ ] Investigated API endpoints when relevant.
- [ ] Tested parameter candidates when relevant.
- [ ] Applied calibration or filtering where appropriate.
- [ ] Controlled request volume.
- [ ] Verified interesting candidates manually.
- [ ] Saved JSON evidence.
- [ ] Classified findings and false positives.
- [ ] Created a final report.

---

## 22. Local Environment Limitations

The academy's local training server runs at:

```text
http://127.0.0.1:8000
```

It contains predefined routes, including:

```text
/
/admin
/dashboard
/login
/robots.txt
/api/status
/api/users
/api/products
/search
/api/search
```

It is not a complete HTB machine.

The local environment does not provide:

- Multiple independently configured web services.
- Realistic alternative-port applications.
- Meaningful virtual host routing.
- Arbitrary hidden files or directories.
- A complete production API.
- General-purpose nested resource routing.
- A complete authentication and authorization system.
- A realistic CTF flag or machine completion workflow.

Use the local server to practice FFUF command construction, response comparison, and evidence organization.

For actual HTB assessments, use the machine assigned by the platform and follow its rules.

---

## 23. Related Labs

| Lab | Topic |
|---|---|
| Lab 04 | Basic Directory Fuzzing |
| Lab 05 | File and Extension Discovery |
| Lab 09 | Virtual Host Discovery |
| Lab 10 | GET Parameter Discovery |
| Lab 11 | POST Parameter Discovery |
| Lab 22 | Advanced Matching and Filtering |
| Lab 28 | Web Application Assessment |
| Lab 29 | API Endpoint Discovery |
| Lab 31 | Virtual Host Assessment |
| Lab 34 | Multi-Stage Web Enumeration |
| Lab 35 | Complete Web Assessment |
| Lab 36 | Basic Web Enumeration |
| Lab 37 | Directory and File Discovery |
| Lab 38 | Virtual Host Challenges |
| Lab 39 | API Enumeration Challenges |
| Lab 40 | TryHackMe FFUF Workflows |

---

## 24. Official Resources

- [Hack The Box](https://www.hackthebox.com/)
- [HTB Academy](https://academy.hackthebox.com/)
- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 41 — HTB Web Enumeration<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>