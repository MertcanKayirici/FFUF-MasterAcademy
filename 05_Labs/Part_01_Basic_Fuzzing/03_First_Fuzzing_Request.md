# First Fuzzing Request

## 1. Overview

This lab introduces the first practical FFUF fuzzing operation.

The objective is to understand how FFUF takes input from a wordlist, inserts each value into an HTTP request, sends the request to a target, and analyzes the responses.

All exercises in this lab use the local training application:

```text
http://127.0.0.1:8000
```

By the end of this lab, you will understand:

- What fuzzing means in the context of FFUF.
- How the `FUZZ` keyword works.
- How to provide a wordlist using `-w`.
- How to define a target URL using `-u`.
- How FFUF generates individual HTTP requests.
- How to interpret basic FFUF output.
- How to identify common mistakes in a fuzzing command.

---

## 2. What Is Fuzzing?

Fuzzing is a testing technique in which different input values are automatically supplied to an application to observe its behavior.

In web application testing, these inputs can be placed in different parts of an HTTP request, including:

- URL paths.
- Query parameters.
- HTTP headers.
- Cookies.
- Request bodies.

FFUF automates this process by reading input values and inserting them into a specified location in the request.

### 2.1 Manual Testing vs. Automated Fuzzing

Imagine that you want to check whether the following paths exist:

```text
/admin
/dashboard
/login
/api
/uploads
```

You could manually send five HTTP requests:

```bash
curl http://127.0.0.1:8000/admin
curl http://127.0.0.1:8000/dashboard
curl http://127.0.0.1:8000/login
curl http://127.0.0.1:8000/api
curl http://127.0.0.1:8000/uploads
```

This works, but manually testing hundreds or thousands of possible paths is inefficient.

FFUF automates the same process using a wordlist.

Instead of writing every request separately, you define:

1. A list of input values.
2. A location where those values should be inserted.
3. A target URL.

FFUF handles the remaining requests.

---

## 3. Understanding the Two Essential Components

A basic FFUF command requires two essential components:

| Component | Option | Purpose |
|---|---|---|
| Wordlist | `-w` | Defines the input values. |
| Target URL | `-u` | Defines the URL to test. |

The request must also contain a keyword that identifies the fuzzing position.

By default, this keyword is:

```text
FUZZ
```

### 3.1 The `-w` Option

The `-w` option specifies the wordlist file.

Example:

```bash
-w wordlists/directories.txt
```

This tells FFUF to read the input values from:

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

Each line represents a separate input value.

### 3.2 The `-u` Option

The `-u` option specifies the target URL.

Example:

```bash
-u http://127.0.0.1:8000/FUZZ
```

The URL contains the `FUZZ` keyword, which identifies where FFUF should insert each wordlist entry.

### 3.3 The `FUZZ` Keyword

`FUZZ` is the default placeholder used by FFUF.

Consider this URL:

```text
http://127.0.0.1:8000/FUZZ
```

If the wordlist contains:

```text
admin
dashboard
login
```

FFUF generates the following requests:

```text
http://127.0.0.1:8000/admin
http://127.0.0.1:8000/dashboard
http://127.0.0.1:8000/login
```

The keyword is replaced with one input value at a time.

**Important:** `FUZZ` is case-sensitive. Use the exact keyword in the request.

---

## 4. Preparing the Lab

Before executing the first fuzzing command, verify that the local environment is ready.

### 4.1 Start the Training Server

Navigate to the server directory:

```bash
cd ffuf-lab/server
```

Start the server:

```bash
python3 server.py
```

On Windows:

```powershell
python server.py
```

Keep the server running.

### 4.2 Verify the Server

Open another terminal and execute:

```bash
curl -i http://127.0.0.1:8000/
```

The server should return an HTTP response.

### 4.3 Verify the Wordlist

Navigate to the lab workspace:

```bash
cd ffuf-lab
```

Display the directory wordlist:

```bash
cat wordlists/directories.txt
```

On Windows PowerShell:

```powershell
Get-Content wordlists/directories.txt
```

Verify that the file contains the expected input values.

### 4.4 Verify FFUF

Execute:

```bash
ffuf -V
```

If FFUF displays its version information, the executable is accessible.

---

## 5. Your First FFUF Command

Now execute your first fuzzing operation.

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

### 5.1 Understanding the Command

Let's examine each component.

```bash
ffuf
```

Starts the FFUF application.

```bash
-w wordlists/directories.txt
```

Loads the directory wordlist.

```bash
-u http://127.0.0.1:8000/FUZZ
```

Defines the target URL and the position where each input value will be inserted.

The complete operation can be represented as:

```text
Wordlist
   |
   v
admin
dashboard
api
login
uploads
   |
   v
Replace FUZZ
   |
   v
http://127.0.0.1:8000/FUZZ
   |
   v
Generate HTTP Requests
   |
   v
Send Requests to Local Server
   |
   v
Analyze HTTP Responses
   |
   v
Display Matching Results
```

---

## 6. How FFUF Generates Requests

FFUF reads the wordlist sequentially and uses each entry as a replacement for the `FUZZ` keyword.

Consider this simplified wordlist:

```text
admin
dashboard
login
```

The target URL is:

```text
http://127.0.0.1:8000/FUZZ
```

FFUF constructs three separate requests.

### Request 1

Input:

```text
admin
```

Generated URL:

```text
http://127.0.0.1:8000/admin
```

### Request 2

Input:

```text
dashboard
```

Generated URL:

```text
http://127.0.0.1:8000/dashboard
```

### Request 3

Input:

```text
login
```

Generated URL:

```text
http://127.0.0.1:8000/login
```

Each input produces an individual HTTP request.

For a wordlist containing ten entries and one fuzzing position, FFUF normally generates ten requests.

The number of requests can increase when multiple wordlists or multiple fuzzing positions are involved. Those operations are covered in the advanced labs.

---

## 7. Understanding FFUF Output

After executing the command, FFUF displays a summary and the results that pass its active matching and filtering criteria.

A simplified example:

```text
        /'___\  /'___\           /'___\
       /\ \__/ /\ \__/  __  __  /\ \__/
       \ \ ,__\\ \ ,__\/\ \/\ \ \ \ ,__\
        \ \ \_/ \ \ \_/\ \ \_\ \ \ \ \_/
         \ \_\   \ \_\  \ \____/  \ \_\
          \/_/    \/_/   \/___/    \/_/

       v2.x.x

:: Method           : GET
:: URL              : http://127.0.0.1:8000/FUZZ
:: Wordlist         : wordlists/directories.txt
:: Follow redirects : false
:: Calibration      : false
:: Timeout          : 10
:: Threads          : 40
:: Matcher          : Response status: 200,204,301,302,307,401,403,405,500
::

admin                   [Status: 200, Size: 120, Words: 12, Lines: 5]
dashboard               [Status: 200, Size: 135, Words: 14, Lines: 6]
login                   [Status: 200, Size: 110, Words: 11, Lines: 5]
```

**Note:** This is illustrative output. Actual response codes, sizes, word counts, line counts, and displayed entries depend on the training server implementation and FFUF version.

### 7.1 Method

```text
Method : GET
```

The HTTP method used for the requests.

GET is the default HTTP method when no other method is specified.

### 7.2 URL

```text
URL : http://127.0.0.1:8000/FUZZ
```

The target URL supplied to FFUF.

### 7.3 Status

Example:

```text
Status: 200
```

The HTTP response status code returned by the server.

Common HTTP status codes include:

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 301 | Moved Permanently |
| 302 | Found |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 500 | Internal Server Error |

A status code alone does not establish whether a resource is useful, accessible, or vulnerable.

### 7.4 Size

Example:

```text
Size: 120
```

Represents the response content size reported by FFUF.

Response sizes can help distinguish different application responses.

### 7.5 Words

Example:

```text
Words: 12
```

Represents the number of words in the response body.

### 7.6 Lines

Example:

```text
Lines: 5
```

Represents the number of lines in the response body.

These response attributes become particularly useful when learning matchers and filters.

---

## 8. Understanding Default Matching Behavior

FFUF does not necessarily display every response.

By default, it matches a predefined set of HTTP status codes:

```text
200, 204, 301, 302, 307, 401, 403, 405, 500
```

Responses outside the default matching criteria may not appear in the results.

For example, a 404 response is not included in the default status-code matcher.

This does not mean FFUF did not send the request. It means the response did not satisfy the active matching configuration.

You can explicitly match all response codes using:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all
```

The `-mc all` option tells FFUF to match all HTTP response status codes.

This is useful when you want to inspect how the application responds to both existing and nonexistent paths.

Detailed matcher behavior is covered later in the academy.

---

## 9. Changing the Fuzzing Input

You are not limited to one wordlist.

You can replace the directory wordlist with another input file.

### 9.1 Using the File Wordlist

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ
```

This uses the file discovery wordlist.

### 9.2 Using the API Endpoint Wordlist

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ
```

The generated URLs will look like:

```text
http://127.0.0.1:8000/api/users
http://127.0.0.1:8000/api/products
http://127.0.0.1:8000/api/orders
http://127.0.0.1:8000/api/status
```

### 9.3 Using a Custom Wordlist

Create a file named:

```text
custom.txt
```

Example contents:

```text
admin
backup
private
internal
```

Execute:

```bash
ffuf \
  -w custom.txt \
  -u http://127.0.0.1:8000/FUZZ
```

The input values are determined by the contents of the wordlist.

---

## 10. Understanding the Fuzzing Position

The `FUZZ` keyword does not have to appear only at the end of a URL.

It can be placed anywhere in the request where an input value should be tested.

For example:

### At the Beginning of a Path

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ/dashboard
```

### In the Middle of a Path

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/api/FUZZ/status
```

### At the End of a Path

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/api/FUZZ
```

The position of the keyword determines which part of the request changes.

For the initial exercises, keep the keyword at the end of the URL unless the lab specifies otherwise.

---

## 11. Common Mistakes

### Mistake 1 — Forgetting the FUZZ Keyword

Incorrect:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/
```

The URL does not contain a fuzzing position.

Correct:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

### Mistake 2 — Incorrect Wordlist Path

Incorrect:

```bash
ffuf -w directories.txt -u http://127.0.0.1:8000/FUZZ
```

This command fails if `directories.txt` is not in the current directory.

Correct:

```bash
ffuf -w wordlists/directories.txt -u http://127.0.0.1:8000/FUZZ
```

The path must point to the actual file location.

### Mistake 3 — Incorrect Keyword Capitalization

Incorrect:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/fuzz
```

Correct:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

### Mistake 4 — Training Server Is Not Running

Example:

```text
connection refused
```

Start the local server and verify its availability:

```bash
curl -i http://127.0.0.1:8000/
```

### Mistake 5 — Misinterpreting HTTP Status Codes

A displayed HTTP 200 response does not automatically prove that the requested resource exists as a meaningful application feature.

Always inspect the response and compare it with known routes and nonexistent paths.

### Mistake 6 — Using the Wrong Working Directory

Relative wordlist paths are resolved from the directory where the command is executed.

Check your current directory:

```bash
pwd
```

Then adjust the wordlist path accordingly.

---

## 12. Practical Exercises

Complete the following exercises using the local training environment.

### Exercise 1 — First Directory Fuzzing

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Answer:

1. Which wordlist is being used?
2. What does `-w` represent?
3. What does `-u` represent?
4. Where is the fuzzing position?
5. How many entries are in the wordlist?

### Exercise 2 — File Discovery

Run:

```bash
ffuf \
  -w wordlists/files.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Answer:

1. What changed compared to Exercise 1?
2. Did the target URL change?
3. Did the input source change?
4. Why might the results differ?

### Exercise 3 — API Endpoint Discovery

Run:

```bash
ffuf \
  -w wordlists/api-endpoints.txt \
  -u http://127.0.0.1:8000/api/FUZZ
```

Answer:

1. What does `/api/` represent in this URL?
2. What part of the URL is being fuzzed?
3. What would happen if `FUZZ` were placed before `/api/`?

### Exercise 4 — Match All Status Codes

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -mc all
```

Answer:

1. What does `-mc all` do?
2. How does this change the displayed results?
3. Why can matching all responses be useful?

### Exercise 5 — Create a Custom Wordlist

Create:

```text
custom.txt
```

Add:

```text
admin
private
backup
internal
```

Execute:

```bash
ffuf \
  -w custom.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Answer:

1. How many input values are being tested?
2. Which URLs will FFUF generate?
3. Why is a custom wordlist useful?

---

## 13. Knowledge Check

**Question 1:** Which option specifies the wordlist?

- A) `-u`
- B) `-w`
- C) `-H`
- D) `-X`

**Question 2:** What is the default FFUF fuzzing keyword?

- A) `FUZZ`
- B) `INPUT`
- C) `WORD`
- D) `PAYLOAD`

**Question 3:** What does the following command do?

```bash
ffuf -w directories.txt -u http://127.0.0.1:8000/FUZZ
```

- A) Downloads the website.
- B) Tests each wordlist entry as part of the URL.
- C) Starts a web server.
- D) Creates a new wordlist.

**Question 4:** What does `-mc all` mean?

- A) Match only HTTP 200.
- B) Match only HTTP errors.
- C) Match all HTTP status codes.
- D) Disable HTTP requests.

**Question 5:** If a wordlist contains 20 entries and there is one fuzzing position, how many requests will normally be generated?

- A) 1
- B) 10
- C) 20
- D) 40

---

## 14. Completion Checklist

- [ ] Understand the purpose of fuzzing.
- [ ] Understand the difference between manual testing and automated fuzzing.
- [ ] Understand the `-w` option.
- [ ] Understand the `-u` option.
- [ ] Understand the `FUZZ` keyword.
- [ ] Execute the first FFUF command.
- [ ] Understand how FFUF generates HTTP requests.
- [ ] Interpret basic FFUF output.
- [ ] Understand default matching behavior.
- [ ] Complete the practical exercises.
- [ ] Complete the knowledge check.

---

## 15. Related Labs

| File | Description |
|---|---|
| `01_Lab_Environment.md` | Preparing the local training environment. |
| `02_FFUF_Installation.md` | Installing and verifying FFUF. |
| `04_Basic_Directory_Fuzzing.md` | Performing directory discovery with FFUF. |
| `05_File_and_Extension_Discovery.md` | Discovering files and testing extensions. |

---

## 16. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF Usage and Examples](https://github.com/ffuf/ffuf#usage)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  First Fuzzing Request<br>
  Learn • Practice • Understand
</p>