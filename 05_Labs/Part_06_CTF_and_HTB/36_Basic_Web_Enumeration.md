# Lab 36 — Basic Web Enumeration

## 1. Lab Overview

Capture The Flag (CTF) environments provide controlled scenarios for practicing web enumeration and security assessment techniques.

Unlike isolated exercises, CTF challenges often require you to investigate an unfamiliar application, identify its structure, discover exposed resources, and determine where further testing may be useful.

In this lab, you will learn how to approach an unfamiliar web target and perform basic enumeration with FFUF.

### Learning Objectives

By completing this lab, you will be able to:

- Understand the role of web enumeration in CTF challenges.
- Identify the target and define the testing scope.
- Perform initial HTTP reconnaissance.
- Establish response baselines.
- Discover directories and files.
- Analyze HTTP status codes and response behavior.
- Identify potentially interesting resources.
- Organize findings for later investigation.

**Target:** An authorized CTF target or the local training server.

**Authorization:** Only test the assigned CTF target or systems you are explicitly authorized to assess.

---

## 2. Understanding CTF Web Enumeration

A typical CTF web challenge may contain:

- A homepage with limited information.
- Hidden directories.
- Unlinked application pages.
- API endpoints.
- Configuration or documentation files.
- Authentication pages.
- Backup file candidates.
- Interesting HTTP response behavior.

The objective of enumeration is to understand the application's exposed attack surface.

Enumeration does not automatically mean exploitation. First, identify and understand the available resources.

### Typical Workflow

```text
        Identify Target
              |
              v
      Initial Reconnaissance
              |
              v
       Response Baseline
              |
              v
       Directory Discovery
              |
              v
         File Discovery
              |
              v
       Analyze Interesting
           Responses
              |
              v
       Manual Verification
              |
              v
       Further Investigation
```

---

## 3. Prepare the Environment

For local practice, use the existing training environment:

```text
http://127.0.0.1:8000
```

For an actual CTF, replace the target with the URL assigned by the platform.

Create a dedicated results directory:

```bash
mkdir -p results/lab36
```

Recommended structure:

```text
results/lab36/
├── reconnaissance/
├── directories/
├── files/
├── verification/
└── notes.md
```

Use existing wordlists:

```text
wordlists/
├── directories.txt
├── files.txt
└── extensions.txt
```

---

## 4. Stage 1 — Identify the Target

Before running FFUF, inspect the target manually.

Start with:

```bash
curl -i http://127.0.0.1:8000/
```

Inspect the response.

Pay attention to:

- HTTP status code.
- Server response headers.
- Content type.
- Page title and HTML content.
- Redirect behavior.
- Application-specific information.

You can also inspect response headers separately:

```bash
curl -I http://127.0.0.1:8000/
```

### Browser Inspection

Open the target in a browser and examine:

- Homepage content.
- Navigation links.
- Login forms.
- Visible application features.
- Links to other resources.
- Page source.

Do not begin with a large wordlist before understanding the target's basic behavior.

---

## 5. Stage 2 — Establish a Response Baseline

A baseline helps identify how the application responds to valid and invalid paths.

Request a known route:

```bash
curl -i http://127.0.0.1:8000/login
```

Request an unknown route:

```bash
curl -i http://127.0.0.1:8000/this-path-should-not-exist
```

Compare:

| Property | Known Route | Unknown Route |
|---|---|---|
| Status code | Record result | Record result |
| Content length | Record result | Record result |
| Content type | Record result | Record result |
| Response body | Inspect | Inspect |
| Redirect | Record result | Record result |

### Why This Matters

Some web applications return a custom error page for nonexistent resources.

Others return the same generic page with HTTP 200.

Without a baseline, FFUF may report many misleading candidates.

Save your observations:

```text
results/lab36/reconnaissance/baseline.md
```

---

## 6. Stage 3 — Directory Discovery

Directory discovery is one of the most common first steps in CTF web enumeration.

Run FFUF with the existing directory wordlist:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab36/directories/directory-scan.json \
  -of json
```

### Analyze the Results

Look for potentially interesting paths:

```text
/admin
/dashboard
/api
/uploads
/backup
/config
/docs
```

These are candidate paths, not guaranteed discoveries.

### Manual Verification

If FFUF reports an interesting candidate:

```bash
curl -i http://127.0.0.1:8000/admin
```

Inspect the actual response before classifying it.

### Questions to Ask

- Does the resource return a distinct response?
- Is it a redirect?
- Does it require authentication?
- Is the response identical to an unknown path?
- Does the resource contain useful application information?

---

## 7. Stage 4 — File Discovery

After directory discovery, search for common files.

Run:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -o results/lab36/files/file-scan.json \
  -of json
```

Test common extensions:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -e .html,.txt,.json,.php \
  -mc all \
  -o results/lab36/files/extension-scan.json \
  -of json
```

### Interesting File Candidates

During authorized CTF assessments, files worth investigating may include:

- `robots.txt`
- `sitemap.xml`
- `readme.txt`
- `config.php`
- `backup.zip`
- `index.html`

These names are discovery candidates, not evidence that such files exist.

Do not assume that a successful HTTP status confirms a physical file.

---

## 8. Stage 5 — Analyze HTTP Responses

FFUF provides several options for analyzing responses.

| Option | Purpose |
|---|---|
| `-mc` | Match status codes |
| `-fc` | Filter status codes |
| `-fs` | Filter response sizes |
| `-fw` | Filter word counts |
| `-fl` | Filter line counts |
| `-fr` | Filter response patterns |
| `-ac` | Automatic calibration |

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all \
  -ac \
  -o results/lab36/directories/calibrated.json \
  -of json
```

### Common HTTP Status Codes

| Status | Meaning | Possible Interpretation |
|---|---|---|
| 200 | OK | Request returned successfully |
| 301 | Moved Permanently | Resource redirects |
| 302 | Found | Temporary redirect |
| 401 | Unauthorized | Authentication may be required |
| 403 | Forbidden | Access is restricted |
| 404 | Not Found | Resource was not found |
| 405 | Method Not Allowed | Requested HTTP method is unsupported |
| 500 | Internal Server Error | Server encountered an error |

A 403 response may still indicate an interesting resource. Do not automatically filter it out.

---

## 9. Stage 6 — Investigate Interesting Resources

After directory and file discovery, select interesting candidates for manual investigation.

For each candidate:

1. Send a direct HTTP request.
2. Inspect the response headers.
3. Read the response body.
4. Compare it with the baseline.
5. Record whether the result is reproducible.

Example:

```bash
curl -i http://127.0.0.1:8000/robots.txt
```

If a page links to additional resources, inspect those links and use them to guide further enumeration.

### Follow the Evidence

Use discoveries to create new hypotheses.

For example:

```text
/api
 |
 +-- /api/status
 |
 +-- /api/users
 |
 +-- /api/products
```

A discovered API prefix can guide a more targeted endpoint scan in a later lab.

Do not assume that every guessed endpoint exists.

---

## 10. Stage 7 — Save and Review Results

FFUF JSON output preserves useful information for later analysis.

Format a result file:

```bash
python3 -m json.tool \
  results/lab36/directories/directory-scan.json
```

Review your workspace:

```bash
find results/lab36 -type f
```

Record the following in `notes.md`:

```markdown
# Lab 36 — Enumeration Notes

## Target

## Initial Observations

## Response Baseline

## Directory Candidates

## File Candidates

## Interesting Responses

## False Positives

## Manually Verified Resources

## Further Investigation
```

Keep raw scan output separate from your written analysis.

---

## 11. Practical Exercises

### Exercise 1 — Initial Reconnaissance

- Inspect the homepage.
- Examine response headers.
- Identify visible application features.
- Request an unknown path.
- Establish a response baseline.

### Exercise 2 — Directory Discovery

- Run FFUF using `directories.txt`.
- Save the JSON output.
- Identify interesting candidates.
- Verify candidates with curl.

### Exercise 3 — File Discovery

- Run file enumeration.
- Test common extensions.
- Compare results with the baseline.
- Record potentially interesting files.

### Exercise 4 — Response Analysis

- Identify different HTTP status codes.
- Compare response sizes.
- Use automatic calibration.
- Identify possible false positives.

### Exercise 5 — Investigation

- Select at least three interesting candidates.
- Verify them manually.
- Record their behavior.
- Explain which candidates deserve further investigation.

### Exercise 6 — Reporting

Create:

```text
results/lab36/report.md
```

Include:

- Target information.
- Reconnaissance observations.
- Directory discovery results.
- File discovery results.
- Verified resources.
- False positives.
- Further investigation ideas.

---

## 12. Knowledge Check

1. What is the purpose of web enumeration in a CTF?
2. Why should you inspect the target before running FFUF?
3. What is a response baseline?
4. Why can HTTP 200 responses produce false positives?
5. What is the difference between directory discovery and file discovery?
6. Why should interesting candidates be manually verified?
7. What can a 403 response indicate?
8. Why is `robots.txt` worth checking?
9. What does automatic calibration help identify?
10. Why should raw JSON results be preserved?
11. How can one discovery guide the next enumeration stage?
12. What is the difference between an interesting candidate and a confirmed resource?

---

## 13. Completion Checklist

- [ ] Identified the target.
- [ ] Inspected the homepage and response headers.
- [ ] Established a response baseline.
- [ ] Performed directory discovery.
- [ ] Performed file discovery.
- [ ] Tested common extensions.
- [ ] Analyzed HTTP status codes.
- [ ] Used automatic calibration.
- [ ] Investigated interesting candidates manually.
- [ ] Identified false positives.
- [ ] Saved JSON output.
- [ ] Created an enumeration report.

---

## 14. Local Environment Limitations

The local training server contains predefined routes and limited application behavior.

It does not represent a complete CTF challenge environment and may not contain:

- Arbitrary hidden directories.
- Real backup or configuration files.
- Complex application routing.
- Real authentication mechanisms.
- Challenge-specific flags.
- Dynamic content discovery behavior.

Use the local environment to practice commands and response analysis. Actual CTF challenges may behave differently.

---

## 15. Related Labs

| Lab | Topic |
|---|---|
| Lab 01 | Lab Environment |
| Lab 04 | Basic Directory Fuzzing |
| Lab 05 | File and Extension Discovery |
| Lab 06 | Directory Enumeration |
| Lab 07 | File Enumeration |
| Lab 28 | Web Application Assessment |
| Lab 35 | Complete Web Assessment |

---

## 16. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 36 — Basic Web Enumeration<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>