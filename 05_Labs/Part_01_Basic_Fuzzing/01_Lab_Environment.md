# Lab Environment

## 1. Overview

The FFUF Master Academy uses a controlled local environment to demonstrate web fuzzing techniques through practical exercises.

Instead of sending requests to public websites, learners will perform the initial exercises against a locally hosted training application.

This approach provides a predictable environment where learners can:

- Install and configure FFUF.
- Send HTTP requests.
- Discover directories and files.
- Enumerate URL paths.
- Test HTTP methods.
- Fuzz request headers and parameters.
- Experiment with matching and filtering.
- Understand how different responses affect fuzzing results.

The environment is intentionally lightweight. It does not require a cloud server, public domain, or external web application.

All exercises in the basic labs are designed to use:

```text
http://127.0.0.1:8000
```

---

## 2. Lab Environment Architecture

The training environment consists of three primary components:

| Component | Purpose |
|---|---|
| FFUF | Performs HTTP fuzzing operations. |
| Local Training Server | Receives requests and returns predefined responses. |
| Wordlists | Provide the payloads used during fuzzing. |

### 2.1 Architecture Diagram

```text
+---------------------------+
|        Learner            |
|                           |
|  Terminal / Command Line  |
+-------------+-------------+
              |
              v
+---------------------------+
|           FFUF            |
|                           |
|  - Wordlist Processing    |
|  - Request Generation     |
|  - Response Analysis      |
+-------------+-------------+
              |
              | HTTP Requests
              v
+---------------------------+
|    Local Training Server  |
|                           |
|    127.0.0.1:8000         |
|                           |
|  - Directories            |
|  - API Routes              |
|  - Search Endpoints        |
|  - Static Resources        |
+-------------+-------------+
              |
              | HTTP Responses
              v
+---------------------------+
|       FFUF Results        |
|                           |
|  - Status Codes           |
|  - Response Sizes         |
|  - Word Counts            |
|  - Line Counts            |
+---------------------------+
```

### 2.2 Localhost

The address:

```text
127.0.0.1
```

refers to the local machine.

The port:

```text
8000
```

is used by the training server.

The complete base URL is:

```text
http://127.0.0.1:8000
```

Because the server runs locally, requests do not need to be sent to an external website.

---

## 3. Required Tools

The following tools are required for the initial exercises.

| Tool | Purpose | Requirement |
|---|---|---|
| FFUF | Web fuzzing | Required |
| Python 3 | Running the local training server | Required |
| Terminal | Executing commands | Required |
| Wordlists | Supplying fuzzing payloads | Required |
| Web Browser | Manually inspecting responses | Recommended |
| curl | Testing HTTP endpoints | Recommended |

### 3.1 FFUF

FFUF is the primary tool used throughout the academy.

Verify that it is installed:

```bash
ffuf -V
```

Display available options:

```bash
ffuf -h
```

Installation instructions are provided in:

`02_FFUF_Installation.md`

### 3.2 Python

Python is used to run the local training server.

Check the installed version:

```bash
python3 --version
```

On Windows:

```powershell
python --version
```

Python 3 is sufficient for the lightweight HTTP server used in these exercises.

### 3.3 curl

`curl` is useful for testing whether the training server responds correctly.

Example:

```bash
curl -i http://127.0.0.1:8000/
```

The `-i` option includes HTTP response headers in the output.

---

## 4. Training Environment Structure

The academy uses a dedicated training directory.

A recommended structure is:

```text
ffuf-lab/
│
├── server/
│   └── server.py
│
├── wordlists/
│   ├── directories.txt
│   ├── files.txt
│   ├── parameters.txt
│   ├── api-endpoints.txt
│   ├── output-lab.txt
│   ├── query-values.txt
│   ├── page-values.txt
│   └── categories.txt
│
├── results/
│
└── README.md
```

### Directory Responsibilities

| Directory / File | Description |
|---|---|
| `server/` | Contains the local training server. |
| `server.py` | Implements the training application's HTTP routes. |
| `wordlists/` | Contains the payload files used by the labs. |
| `results/` | Stores generated scan results. |
| `README.md` | Contains local environment instructions. |

This is the recommended lab workspace layout. It is separate from the academy's documentation directory.

---

## 5. Training Server

The local training server provides predefined HTTP routes for the exercises.

The server listens on:

```text
127.0.0.1:8000
```

It is designed to provide a small set of predictable responses.

### 5.1 Available Routes

The following routes are part of the training environment:

| Route | Purpose |
|---|---|
| `/` | Main application page. |
| `/admin` | Administrative route. |
| `/dashboard` | Dashboard route. |
| `/login` | Login-related route. |
| `/robots.txt` | Robots information. |
| `/api/status` | API status endpoint. |
| `/api/users` | User-related API endpoint. |
| `/api/products` | Product-related API endpoint. |
| `/search` | Search route. |
| `/api/search` | API search endpoint. |

These routes provide known targets for the initial fuzzing exercises.

### 5.2 Example Requests

The following commands can be used to test the server manually.

Main page:

```bash
curl -i http://127.0.0.1:8000/
```

Administrative route:

```bash
curl -i http://127.0.0.1:8000/admin
```

Dashboard:

```bash
curl -i http://127.0.0.1:8000/dashboard
```

API status:

```bash
curl -i http://127.0.0.1:8000/api/status
```

Products endpoint:

```bash
curl -i http://127.0.0.1:8000/api/products
```

Unknown route:

```bash
curl -i http://127.0.0.1:8000/does-not-exist
```

The unknown route is useful for understanding how the application responds to nonexistent paths.

---

## 6. Wordlists

Wordlists provide the input values that FFUF tests against the application.

The academy uses separate wordlists for different exercises.

### 6.1 Available Wordlists

| File | Purpose |
|---|---|
| `directories.txt` | Directory discovery. |
| `files.txt` | File discovery. |
| `parameters.txt` | Parameter-name discovery. |
| `api-endpoints.txt` | API endpoint discovery. |
| `output-lab.txt` | Matching and filtering exercises. |
| `query-values.txt` | Query parameter value testing. |
| `page-values.txt` | Page parameter value testing. |
| `categories.txt` | Category parameter testing. |

### 6.2 Directory Wordlist

File:

```text
wordlists/directories.txt
```

Contents:

```text
admin
dashboard
api
login
uploads
assets
backup
config
docs
reports
```

### 6.3 File Wordlist

File:

```text
wordlists/files.txt
```

Contents:

```text
index
login
dashboard
config
status
readme
robots
```

### 6.4 Parameter Wordlist

File:

```text
wordlists/parameters.txt
```

Contents:

```text
id
page
search
query
category
sort
limit
debug
```

### 6.5 API Endpoint Wordlist

File:

```text
wordlists/api-endpoints.txt
```

Contents:

```text
users
products
orders
status
health
settings
reports
```

### 6.6 Output Lab Wordlist

File:

```text
wordlists/output-lab.txt
```

Contents:

```text
admin
dashboard
api
login
robots.txt
search
unknown
```

**Important:** The wordlists are deliberately small. Their purpose is to make the behavior of FFUF easier to observe and understand, not to provide comprehensive production enumeration coverage.

---

## 7. Starting the Training Server

Before running any fuzzing exercise, start the local training server.

Navigate to the server directory:

```bash
cd ffuf-lab/server
```

Start the application:

```bash
python3 server.py
```

On Windows:

```powershell
python server.py
```

The server should begin listening on:

```text
127.0.0.1:8000
```

Keep this terminal session open while performing the labs.

### 7.1 Verify Server Availability

Open another terminal and execute:

```bash
curl -i http://127.0.0.1:8000/
```

You can also open the following address in a browser:

```text
http://127.0.0.1:8000/
```

If the server is running correctly, it should return an HTTP response.

### 7.2 Stop the Server

To stop the local server, return to the terminal where it is running and press:

```text
CTRL + C
```

---

## 8. Testing FFUF Against the Lab

Once the server is running, perform a basic fuzzing request.

Navigate to the lab workspace:

```bash
cd ffuf-lab
```

Execute:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

### Expected Behavior

FFUF will:

1. Read entries from `directories.txt`.
2. Replace the `FUZZ` keyword with each entry.
3. Send HTTP requests to the local server.
4. Receive HTTP responses.
5. Process the responses using its default matching and filtering behavior.
6. Display results that meet the active criteria.

Example request sequence:

```text
http://127.0.0.1:8000/admin
http://127.0.0.1:8000/dashboard
http://127.0.0.1:8000/api
http://127.0.0.1:8000/login
http://127.0.0.1:8000/uploads
```

The exact output depends on the training server's response behavior and the installed FFUF version.

---

## 9. Understanding the Training Environment's Limitations

The local training application is intentionally simplified.

It is designed to teach request construction and response analysis, not to reproduce every behavior of a production web application.

### 9.1 Supported Learning Scenarios

The environment can be used to demonstrate:

- Basic directory fuzzing.
- Basic file discovery.
- Extension testing.
- HTTP request generation.
- GET parameter-name testing.
- Basic POST request construction.
- Header and cookie request construction.
- HTTP method testing.
- API route discovery.
- Matcher and filter behavior.
- Basic output processing.

### 9.2 Known Limitations

The training server does not provide a complete implementation of every web application feature.

In particular:

| Feature | Limitation |
|---|---|
| Authentication | No complete real authentication or login session system. |
| Cookies | No comprehensive cookie or session validation. |
| JSON Requests | No general-purpose JSON request-body processing. |
| Virtual Hosts | No meaningful Host-header-based routing. |
| Parameters | No comprehensive application-level parameter validation. |
| Recursive Paths | No realistic nested directory structure for recursive discovery. |
| File Discovery | No complete physical file system exposed through HTTP. |
| API Behavior | API routes are predefined and do not represent a full production API. |

### 9.3 Interpreting Results Correctly

A successful HTTP response does not automatically mean that a real resource or vulnerability has been discovered.

For example:

- An HTTP 200 response does not prove that an endpoint performs the expected operation.
- An HTTP 404 response does not always mean that the application has no related functionality.
- Identical response sizes may indicate generic application behavior.
- A POST request being accepted does not prove that its body was processed.
- A cookie being transmitted does not prove that the application validated it.

Always interpret FFUF results in the context of the training server's actual implementation.

Some exercises demonstrate how FFUF constructs requests rather than testing complete application functionality.

---

## 10. Lab Safety Rules

The academy's initial exercises are designed for a local environment.

Follow these rules throughout the labs:

1. Use the provided local training server for exercises unless a lab explicitly defines another authorized target.
2. Do not replace the local target with an arbitrary public website.
3. Do not fuzz systems without authorization.
4. Avoid unnecessary request rates.
5. Stop a scan if the target behaves unexpectedly.
6. Keep generated results in the designated results directory.
7. Do not publish credentials, tokens, or sensitive response data.
8. Verify the target URL before executing a fuzzing command.

### Target Verification

Before starting a scan, inspect the target:

```bash
curl -I http://127.0.0.1:8000/
```

Confirm that the response comes from the intended local environment.

---

## 11. Troubleshooting

### Problem 1 — Connection Refused

Example:

```text
connection refused
```

**Possible cause:** The training server is not running or is listening on another port.

**Solution:**

1. Start the server.
2. Verify that it is listening on port `8000`.
3. Test the endpoint with `curl`.

### Problem 2 — FFUF Command Not Found

Example:

```text
ffuf: command not found
```

**Possible cause:** FFUF is not installed or its executable directory is not included in `PATH`.

**Solution:** Follow the installation instructions in:

`02_FFUF_Installation.md`

### Problem 3 — Wordlist Not Found

Example:

```text
Could not open wordlist
```

**Possible cause:** The command was executed from the wrong directory or the wordlist path is incorrect.

**Solution:**

Check the current directory:

```bash
pwd
```

List the wordlists:

```bash
ls wordlists/
```

Use the correct relative or absolute path.

### Problem 4 — Port Already in Use

**Possible cause:** Another process is already listening on port `8000`.

**Solution:**

Identify the process using the port and stop it if appropriate, or configure the training server to use an available port.

If the port changes, update the target URL in subsequent lab commands accordingly.

### Problem 5 — No Expected Results

**Possible causes:**

- The server is not using the expected route configuration.
- The wrong wordlist is being used.
- The command targets the wrong port.
- The response behavior differs from the exercise assumptions.
- Matcher or filter settings exclude the responses.

**Solution:**

Test individual routes with `curl` before running FFUF.

---

## 12. Lab Readiness Checklist

Complete the following checks before moving to the next lab.

- [ ] Python 3 is installed.
- [ ] FFUF is installed.
- [ ] The lab workspace is available.
- [ ] The training server starts successfully.
- [ ] The server responds at `127.0.0.1:8000`.
- [ ] The root route responds.
- [ ] The predefined routes can be tested.
- [ ] The wordlist directory is available.
- [ ] FFUF can execute a basic request against the local server.
- [ ] The results directory is available.

---

## 13. Related Labs

| File | Description |
|---|---|
| `02_FFUF_Installation.md` | Installing and verifying FFUF. |
| `03_First_Fuzzing_Request.md` | Sending the first fuzzing request. |
| `04_Basic_Directory_Fuzzing.md` | Performing basic directory discovery. |
| `05_File_and_Extension_Discovery.md` | Discovering files and testing extensions. |

---

## 14. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF Releases](https://github.com/ffuf/ffuf/releases)
- [Python Documentation](https://docs.python.org/3/)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab Environment<br>
  Learn • Practice • Understand
</p>