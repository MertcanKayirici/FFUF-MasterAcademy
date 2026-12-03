# 40 - Setting Up FFUF Lab

> **FFUF Master Academy — Part 05: Practical Labs**

## 1. Introduction

Before performing practical web fuzzing exercises, it is important to prepare a controlled testing environment.

A properly configured lab allows you to:

- Practice FFUF commands safely.
- Understand HTTP request and response behavior.
- Experiment with different fuzzing techniques.
- Observe how matchers and filters work.
- Test authentication and session handling.
- Reproduce results consistently.
- Troubleshoot configuration problems without affecting external systems.

This lesson focuses on preparing a local environment for the practical exercises in Part 05.

All fuzzing activities in this academy must be performed against applications and systems you own or have explicit permission to test.

## 2. Lab Architecture

The lab will use a local web application as its primary target.

The basic architecture:

```text
+-------------------------+
|      Your Computer      |
|                         |
|  +-------------------+  |
|  |      FFUF         |  |
|  +-------------------+  |
|            |            |
|            | HTTP       |
|            v            |
|  +-------------------+  |
|  |   Local Web App   |  |
|  | 127.0.0.1:8000    |  |
|  +-------------------+  |
|            |            |
|            v            |
|  +-------------------+  |
|  |    Test Data      |  |
|  +-------------------+  |
|                         |
+-------------------------+
```

### 2.1 Lab Components

| Component | Purpose |
|---|---|
| FFUF | Performs fuzzing operations |
| Go | Required to build FFUF from source |
| Local web application | Provides controlled HTTP endpoints |
| Wordlists | Supplies fuzzing payloads |
| Terminal | Executes commands |
| Browser or curl | Inspects application behavior |
| Results directory | Stores scan output |
| Interception proxy | Optional HTTP traffic inspection |

## 3. System Requirements

The lab can run on Linux, Windows, or macOS.

Recommended requirements:

| Component | Recommendation |
|---|---|
| Operating system | Linux, Windows, or macOS |
| Go | 1.20 or newer |
| FFUF | Current stable release |
| RAM | 4 GB or more |
| CPU | Any modern multi-core processor |
| Network | Localhost access |
| Storage | Approximately 1 GB of free space |

These are practical recommendations rather than strict minimum requirements.

### 3.1 Verify Go

Run:

```bash
go version
```

Expected output resembles:

```text
go version go1.23.0 linux/amd64
```

The exact version and platform will depend on your installation.

If Go is missing or outdated, install a compatible version using the official documentation:

https://go.dev/doc/install

## 4. Installing FFUF

There are two common ways to install FFUF.

### 4.1 Install Using Go

Run:

```bash
go install github.com/ffuf/ffuf/v2@latest
```

This downloads and builds the latest version.

Go normally places installed binaries in:

```text
$HOME/go/bin
```

Make sure this directory is included in your `PATH`.

For Linux:

```bash
export PATH="$PATH:$(go env GOPATH)/bin"
```

To make the change persistent, add it to your shell configuration file.

### 4.2 Install Using Prebuilt Releases

You can also download a prebuilt binary from:

https://github.com/ffuf/ffuf/releases

Choose the release appropriate for your operating system and architecture.

Extract the archive and place the executable in a directory available through your `PATH`.

### 4.3 Verify Installation

Run:

```bash
ffuf -V
```

Then:

```bash
ffuf -h
```

You should see version information and the command-line help.

If the command is not found, check:

- Whether FFUF was installed successfully.
- Whether the executable exists.
- Whether the installation directory is in `PATH`.
- Whether the executable has permission to run.

## 5. Preparing the Lab Directory

Create a dedicated directory for all academy exercises.

```bash
mkdir -p ffuf-master-academy
cd ffuf-master-academy
```

Create the following structure:

```bash
mkdir -p \
  wordlists \
  targets \
  results \
  requests \
  reports \
  scripts
```

The resulting structure:

```text
ffuf-master-academy/
├── wordlists/
├── targets/
├── results/
├── requests/
├── reports/
└── scripts/
```

### 5.1 Directory Responsibilities

| Directory | Purpose |
|---|---|
| `wordlists/` | Stores test wordlists |
| `targets/` | Stores local lab application files |
| `results/` | Stores FFUF output |
| `requests/` | Stores raw HTTP request files |
| `reports/` | Stores lab documentation |
| `scripts/` | Stores helper scripts |

Keeping these files organized makes it easier to reproduce exercises and compare results.

## 6. Preparing Wordlists

Wordlists provide candidate values for fuzzing.

For the first labs, small custom wordlists are sufficient.

### 6.1 Directory Wordlist

Create:

```text
wordlists/directories.txt
```

Example contents:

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

### 6.2 File Wordlist

Create:

```text
wordlists/files.txt
```

Example contents:

```text
index
login
dashboard
config
status
readme
robots
```

### 6.3 Parameter Wordlist

Create:

```text
wordlists/parameters.txt
```

Example contents:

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

### 6.4 API Endpoint Wordlist

Create:

```text
wordlists/api-endpoints.txt
```

Example contents:

```text
users
products
orders
status
health
settings
reports
```

These wordlists are intentionally small so that exercises remain easy to understand and quick to reproduce.

## 7. Setting Up a Local Web Application

A local application provides predictable endpoints for testing.

For this academy, the primary target will be:

```text
http://127.0.0.1:8000
```

You can use an existing local web application or create a small test server.

The following example uses Python's built-in HTTP server.

### 7.1 Create a Basic Lab Server

Create:

```text
targets/lab_server.py
```

Example implementation:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
from urllib.parse import urlparse, parse_qs
import json


class LabHandler(BaseHTTPRequestHandler):

    def send_response_body(self, status, content, content_type="text/html"):
        self.send_response(status)
        self.send_header("Content-Type", content_type)
        self.end_headers()
        self.wfile.write(content.encode())

    def do_GET(self):
        parsed = urlparse(self.path)
        path = parsed.path
        params = parse_qs(parsed.query)

        routes = {
            "/": "<h1>FFUF Academy Lab</h1>",
            "/admin": "<h1>Admin Lab Page</h1>",
            "/dashboard": "<h1>Dashboard</h1>",
            "/login": "<h1>Login Page</h1>",
            "/robots.txt": "User-agent: *\nDisallow: /admin",
            "/api/status": json.dumps({"status": "ok"}),
            "/api/users": json.dumps({"users": ["alice", "bob"]}),
            "/api/products": json.dumps({"products": ["book", "keyboard"]}),
        }

        if path == "/search":
            query = params.get("query", [""])[0]
            body = f"<h1>Search Results</h1><p>Query: {query}</p>"
            self.send_response_body(200, body)
            return

        if path in routes:
            content = routes[path]

            content_type = "application/json" if path.startswith("/api/") else "text/html"

            if path.endswith(".txt"):
                content_type = "text/plain"

            self.send_response_body(200, content, content_type)
            return

        self.send_response_body(404, "<h1>Not Found</h1>")

    def do_POST(self):
        length = int(self.headers.get("Content-Length", 0))
        body = self.rfile.read(length).decode("utf-8", errors="replace")

        if self.path == "/api/search":
            response = json.dumps({
                "received": True,
                "body": body
            })

            self.send_response_body(
                200,
                response,
                "application/json"
            )
            return

        self.send_response_body(404, "<h1>Not Found</h1>")


if __name__ == "__main__":
    server = HTTPServer(("127.0.0.1", 8000), LabHandler)

    print("FFUF Academy Lab running at http://127.0.0.1:8000")

    server.serve_forever()
```

This is a deliberately simple educational server. It does not implement production authentication or access control.

### 7.2 Start the Server

From the project root:

```bash
python targets/lab_server.py
```

Expected message:

```text
FFUF Academy Lab running at http://127.0.0.1:8000
```

Keep the terminal open while performing the exercises.

### 7.3 Verify the Application

Open another terminal and run:

```bash
curl -i http://127.0.0.1:8000/
```

Expected response:

```http
HTTP/1.0 200 OK
Content-Type: text/html

<h1>FFUF Academy Lab</h1>
```

Check another endpoint:

```bash
curl -i http://127.0.0.1:8000/api/status
```

The response should contain:

```json
{"status": "ok"}
```

### 7.4 Verify a Missing Resource

Run:

```bash
curl -i http://127.0.0.1:8000/nonexistent
```

The server should return:

```text
404 Not Found
```

This provides a baseline response for later matcher and filter exercises.

## 8. Understanding the Lab's Endpoints

The sample application provides several endpoints.

| Endpoint | Expected status | Purpose |
|---|---:|---|
| `/` | 200 | Main page |
| `/admin` | 200 | Administrative lab page |
| `/dashboard` | 200 | Dashboard |
| `/login` | 200 | Login page |
| `/robots.txt` | 200 | Text resource |
| `/api/status` | 200 | API status |
| `/api/users` | 200 | User data |
| `/api/products` | 200 | Product data |
| `/search` | 200 | Query parameter testing |
| `/api/search` | 200 | POST request testing |
| Unknown paths | 404 | Missing-resource behavior |

The application intentionally returns simple responses so that FFUF results are easy to interpret.

## 9. Testing FFUF Against the Lab

Now that the server is running, perform a basic test.

### 9.1 Basic Directory Fuzzing

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt
```

You should see matching responses for some of the existing routes.

### 9.2 Test File Extensions

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/files.txt \
  -e .txt,.html
```

Compare the responses with the previous test.

### 9.3 Test API Endpoints

```bash
ffuf \
  -u http://127.0.0.1:8000/api/FUZZ \
  -w wordlists/api-endpoints.txt
```

The API wordlist contains several routes that exist in the lab.

### 9.4 Test a Query Parameter

```bash
ffuf \
  -u "http://127.0.0.1:8000/search?FUZZ=test" \
  -w wordlists/parameters.txt
```

This exercise introduces parameter-name testing.

The sample server accepts `query` as a parameter, but other candidate names may still produce HTTP 200 responses because the server does not validate parameter names.

This is intentional: HTTP status alone does not prove that a parameter is meaningful.

## 10. Optional — Using an Interception Proxy

An interception proxy is useful for observing HTTP traffic.

Popular options include:

- Burp Suite Community Edition.
- OWASP ZAP.

Official websites:

- https://portswigger.net/burp/communitydownload
- https://www.zaproxy.org/

If your proxy listens on port `8080`, FFUF can route traffic through it:

```bash
ffuf \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/directories.txt \
  -x http://127.0.0.1:8080
```

The proxy must be running and configured to accept the connection.

For the initial lab exercises, proxy integration is optional.

## 11. Troubleshooting

### 11.1 FFUF Command Not Found

Possible causes:

- FFUF is not installed.
- The binary directory is missing from `PATH`.
- The executable has a different name.

Check:

```bash
which ffuf
```

On Windows PowerShell:

```powershell
Get-Command ffuf
```

### 11.2 Connection Refused

Possible causes:

- The Python server is not running.
- The server is listening on another port.
- The target URL is incorrect.

Check:

```bash
curl -i http://127.0.0.1:8000/
```

### 11.3 Port Already in Use

Another application may already be using port `8000`.

Check the listening processes using your operating system's network tools.

If necessary, change the port in the lab server and update the target URL in your FFUF commands.

### 11.4 No Results Found

Check:

- Whether the wordlist exists.
- Whether the wordlist contains the expected values.
- Whether the target is reachable.
- Whether the URL contains `FUZZ`.
- Whether matchers or filters exclude the responses.
- Whether the application routes match the tested paths.

### 11.5 Unexpected Results

Inspect a specific endpoint manually:

```bash
curl -i http://127.0.0.1:8000/admin
```

Compare its response with an unknown path:

```bash
curl -i http://127.0.0.1:8000/random-path
```

This helps establish whether the responses are meaningfully different.

## 12. Lab Safety and Scope

The lab should remain isolated and predictable.

Follow these rules:

1. Use the local target `127.0.0.1:8000`.
2. Do not replace the target with a public website unless you have explicit authorization.
3. Keep wordlists small during initial exercises.
4. Use conservative thread and request-rate settings.
5. Avoid unnecessary traffic.
6. Do not test systems outside the authorized scope.
7. Preserve results for later analysis.
8. Stop the server when the lab is complete.

To stop the Python server, return to its terminal and press:

```text
CTRL + C
```

## 13. Practical Lab Checklist

Use this checklist to confirm that the environment is ready.

- [ ] Go is installed and its version is compatible.
- [ ] FFUF is installed.
- [ ] `ffuf -V` works.
- [ ] `ffuf -h` displays help.
- [ ] Academy working directory exists.
- [ ] Wordlists are created.
- [ ] Python is available.
- [ ] Local lab server starts successfully.
- [ ] `127.0.0.1:8000` is reachable.
- [ ] Existing endpoints return expected responses.
- [ ] Unknown paths return HTTP 404.
- [ ] Basic FFUF directory fuzzing works.
- [ ] Results can be saved to JSON.

## 14. Knowledge Check

Answer these questions before moving to the next lab.

1. Why do we use a local web application for practical fuzzing?
2. What is the purpose of the `wordlists/` directory?
3. Why should the lab target be verified before fuzzing?
4. What is the purpose of the `FUZZ` keyword?
5. Why is a baseline 404 response useful?
6. How can you verify that FFUF is installed?
7. What is the difference between directory discovery and API endpoint discovery?
8. Why should initial wordlists remain small?
9. What should you check when a connection is refused?
10. Why is HTTP 200 alone insufficient to establish that a parameter is valid?

## 15. Key Takeaways

- A controlled lab is essential for learning FFUF safely.
- FFUF can be installed through Go or prebuilt releases.
- A structured working directory keeps lab resources organized.
- Small custom wordlists are sufficient for initial exercises.
- A local HTTP application provides predictable responses.
- Baseline responses help interpret fuzzing results.
- FFUF can test directories, files, parameters, and API paths against the local application.
- An interception proxy is optional but useful for HTTP inspection.
- Troubleshooting should begin with verifying the target and request.
- All academy fuzzing exercises must remain within authorized testing environments.

## 16. Next Lesson

**41 - First FFUF Scan**

In the next lesson, you will perform your first complete FFUF scan.

You will learn how to:

- Construct a basic FFUF command.
- Select a wordlist.
- Place the `FUZZ` keyword.
- Read terminal output.
- Interpret HTTP status codes.
- Save results.
- Analyze the first scan.

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>