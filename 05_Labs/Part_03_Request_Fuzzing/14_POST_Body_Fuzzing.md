# Lab 14 — POST Body Fuzzing

## 1. Lab Overview

In this lab, you will learn how to fuzz HTTP POST request bodies using FFUF.

POST requests are commonly used to submit data to web applications and APIs.

Typical use cases include:

- User authentication.
- Registration forms.
- Search forms.
- Data submission.
- API requests.
- Resource creation and modification.

A POST request can contain multiple parameters:

```http
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded

username=admin&password=test123
```

FFUF can replace specific values inside the request body using the `FUZZ` keyword.

This allows you to test different input values without manually creating each request.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand HTTP POST request bodies.
- Identify different POST body formats.
- Use `-X POST` and `-d`.
- Fuzz individual POST body values.
- Fuzz multiple body parameters.
- Use custom keywords.
- Work with form-encoded request bodies.
- Understand JSON body fuzzing basics.
- Establish response baselines.
- Analyze and filter responses.
- Verify candidate behavior with curl.
- Save and document fuzzing results.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| HTTP method | POST |
| Main option | `-d` |
| Wordlist | `wordlists/output-lab.txt` |
| Target type | Local training application |

**Authorization requirement:** Perform these exercises only against systems you own or have explicit permission to assess. Use synthetic data and avoid submitting real credentials or personal information.

---

## 2. Understanding HTTP POST Requests

HTTP POST is commonly used to send data to a server.

Unlike a typical GET request, where query parameters are commonly included in the URL, POST data is generally transmitted in the request body.

Example:

```http
POST /login HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/x-www-form-urlencoded
Content-Length: 29

username=admin&password=test
```

### POST Request Structure

| Component | Description |
|---|---|
| Request Method | POST |
| Request Path | `/login` |
| Host | `127.0.0.1:8000` |
| Content-Type | Defines the body format |
| Request Body | Contains submitted data |

### Common POST Body Formats

| Format | Content-Type | Example |
|---|---|---|
| URL-encoded form | `application/x-www-form-urlencoded` | `username=admin&password=test` |
| JSON | `application/json` | `{"username":"admin"}` |
| Multipart form | `multipart/form-data` | Form fields and file content |
| Plain text | `text/plain` | Arbitrary text |

Different formats require different request headers and body structures.

This lab primarily focuses on URL-encoded form data. JSON body fuzzing will be explored further in Lab 15.

---

## 3. Understanding FFUF POST Body Fuzzing

FFUF uses the `-d` option to specify request body data.

Basic syntax:

```bash
ffuf \
  -w wordlists/output-lab.txt \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -d "username=admin&password=FUZZ" \
  -H "Content-Type: application/x-www-form-urlencoded"
```

### Command Breakdown

| Option | Description |
|---|---|
| `-w` | Specifies the wordlist. |
| `-u` | Defines the target URL. |
| `-X POST` | Sets the HTTP method to POST. |
| `-d` | Defines the request body. |
| `-H` | Adds an HTTP header. |
| `FUZZ` | Identifies the insertion point. |

FFUF replaces `FUZZ` with every entry in the wordlist.

For example, if the wordlist contains:

```text
admin
dashboard
api
login
unknown
```

The generated request bodies will look like:

```text
username=admin&password=admin
```

```text
username=admin&password=dashboard
```

```text
username=admin&password=api
```

Only the value associated with `password` changes.

**Important:** FFUF does not automatically select the correct Content-Type based on the request body. You must provide the appropriate header yourself.

---

## 4. Preparing the Environment

Start the local training server.

Navigate to:

```bash
cd ffuf-lab/server
```

Start the server.

**Linux:**

```bash
python3 server.py
```

**Windows:**

```powershell
python server.py
```

Open another terminal and verify connectivity:

```bash
curl -i http://127.0.0.1:8000/
```

Return to the workspace:

```bash
cd ffuf-lab
```

Inspect the existing wordlist:

```bash
cat wordlists/output-lab.txt
```

Windows PowerShell:

```powershell
Get-Content wordlists/output-lab.txt
```

For the exercises, create a dedicated wordlist:

```text
wordlists/post-values.txt
```

Example contents:

```text
admin
guest
user
test
invalid
```

These values are synthetic training inputs.

---

## 5. Manual POST Request Testing

Before fuzzing, understand how the target responds to a normal POST request.

Use curl:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=admin&password=test" \
  http://127.0.0.1:8000/login
```

### Understanding the Command

| Component | Purpose |
|---|---|
| `curl -i` | Displays response headers and body. |
| `-X POST` | Sends a POST request. |
| `-H` | Defines the Content-Type header. |
| `-d` | Sends request body data. |
| Target URL | Defines the endpoint. |

### What Should You Observe?

- Does the endpoint respond?
- What status code is returned?
- Does the server return a redirect?
- Is the response body different from a GET request?
- Does the application return an error?
- Does the response contain any useful information?

Record the response before starting fuzzing.

**Environment limitation:** The local `/login` route does not implement a complete authentication system. This request demonstrates POST construction and response inspection, not a real login operation.

---

## 6. Establishing a POST Baseline

A baseline is a reference response used to compare subsequent fuzzing requests.

Send a request with a synthetic invalid value:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=admin&password=invalid-test-value" \
  http://127.0.0.1:8000/login
```

Record:

| Metric | Observation |
|---|---|
| HTTP Status | Record actual value |
| Response Size | Record actual value |
| Word Count | Record actual value |
| Line Count | Record actual value |
| Redirect | Record actual behavior |
| Response Body | Record relevant content |

### Why Is a Baseline Important?

Suppose every POST request returns the same response:

```text
Status: 200
Size: 1200
```

This may mean the application ignores the submitted data.

It does not mean that every tested value is valid.

The baseline helps identify response differences that deserve further investigation.

---

## 7. Basic POST Body Value Fuzzing

Now use FFUF to fuzz the password value.

Run:

```bash
ffuf \
  -w wordlists/post-values.txt \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -d "username=admin&password=FUZZ" \
  -H "Content-Type: application/x-www-form-urlencoded"
```

### What Happens?

The request body remains structurally identical.

Only the password value changes.

| Request | Username | Password |
|---|---|---|
| 1 | admin | admin |
| 2 | admin | guest |
| 3 | admin | user |
| 4 | admin | test |
| 5 | admin | invalid |

FFUF sends one request for each wordlist entry.

### Analyze the Results

Observe:

- HTTP status codes.
- Response sizes.
- Word counts.
- Line counts.
- Redirect behavior.
- Response content.

Do not interpret an HTTP 200 response as proof of successful authentication.

---

## 8. Fuzzing Different POST Parameters

A POST body may contain multiple parameters.

For example:

```text
username=admin&password=test&role=guest
```

You can choose which parameter to fuzz.

### Fuzzing the Username

```bash
ffuf \
  -w wordlists/post-values.txt \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -d "username=FUZZ&password=test" \
  -H "Content-Type: application/x-www-form-urlencoded"
```

### Fuzzing the Password

```bash
ffuf \
  -w wordlists/post-values.txt \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -d "username=admin&password=FUZZ" \
  -H "Content-Type: application/x-www-form-urlencoded"
```

### Fuzzing a Role Parameter

```bash
ffuf \
  -w wordlists/post-values.txt \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -d "username=admin&role=FUZZ" \
  -H "Content-Type: application/x-www-form-urlencoded"
```

These commands demonstrate how to change different fields in a POST body.

Whether the application processes those fields depends on its implementation.

---

## 9. Using Custom Keywords

FFUF supports custom keywords when multiple input sources or insertion points are required.

Instead of using the default `FUZZ` keyword, you can define your own.

Example:

```bash
ffuf \
  -w wordlists/post-values.txt:USERNAME \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -d "username=USERNAME&password=test" \
  -H "Content-Type: application/x-www-form-urlencoded"
```

Here, `USERNAME` is the custom insertion point.

### Why Use Custom Keywords?

Custom keywords are useful when:

- A request contains multiple fuzzing positions.
- Different wordlists are required.
- Each parameter needs a separate input source.
- You want to make complex requests easier to understand.

### Multiple Custom Keywords

```bash
ffuf \
  -w wordlists/post-values.txt:USERNAME \
  -w wordlists/post-values.txt:PASSWORD \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -d "username=USERNAME&password=PASSWORD" \
  -H "Content-Type: application/x-www-form-urlencoded"
```

FFUF uses clusterbomb mode by default when multiple wordlists are provided.

If each wordlist contains five entries:

\[
5 \times 5 = 25
\]

The command generates 25 combinations.

Use small wordlists when testing multiple insertion points.

The advanced multiple-wordlist modes are covered in Part 04.

---

## 10. URL Encoding in POST Bodies

Form URL-encoded data has specific encoding rules.

Some characters must be encoded when they are used as parameter values.

For example:

| Character | Encoded Form |
|---|---|
| Space | `%20` or `+` |
| `&` | `%26` |
| `=` | `%3D` |
| `+` | `%2B` |
| `/` | `%2F` |

Consider:

```text
username=admin&comment=hello%26world
```

The encoded `%26` represents an ampersand inside the value rather than a parameter separator.

### Why Does Encoding Matter?

Incorrect encoding can change how the server interprets a request.

A payload containing reserved characters may be interpreted as multiple parameters or malformed data.

### Example

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "username=admin" \
  --data-urlencode "comment=hello&world" \
  http://127.0.0.1:8000/login
```

When using FFUF, consider the payload format and encoding behavior. Do not assume every wordlist entry will be interpreted as the intended value.

---

## 11. Fuzzing JSON Request Bodies

Some APIs accept JSON instead of form-encoded data.

Example:

```json
{
  "username": "admin",
  "role": "guest"
}
```

The appropriate Content-Type is:

```http
Content-Type: application/json
```

FFUF can fuzz a JSON body:

```bash
ffuf \
  -w wordlists/post-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"FUZZ"}'
```

### Important Notes

- JSON keys and values must follow JSON syntax.
- String values must be enclosed in double quotes.
- The Content-Type must match the expected request format.
- Special characters may require appropriate handling.
- A syntactically valid JSON request does not guarantee that the endpoint supports it.

This is an introductory example. Lab 15 focuses specifically on JSON request fuzzing.

**Local environment limitation:** The training server does not provide general-purpose JSON body processing. This example demonstrates FFUF request construction, not guaranteed API functionality.

---

## 12. Response Matching and Filtering

POST fuzzing can generate many similar responses.

Matching and filtering help identify responses that deserve further investigation.

### Match All Status Codes

```bash
ffuf \
  -w wordlists/post-values.txt \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -d "username=admin&password=FUZZ" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -mc all
```

### Filter a Known Response Size

Suppose your baseline response size is 1200 bytes.

```bash
ffuf \
  -w wordlists/post-values.txt \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -d "username=admin&password=FUZZ" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -fs 1200
```

The response size is illustrative. Always measure your actual baseline.

### Filter by Status Code

```bash
ffuf \
  -w wordlists/post-values.txt \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -d "username=admin&password=FUZZ" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -fc 404
```

### Filter by Response Words

```bash
ffuf \
  -w wordlists/post-values.txt \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -d "username=admin&password=FUZZ" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -fw 10
```

The word count is an example, not a recommended universal value.

### Important Considerations

- A different status code does not automatically indicate a valid parameter.
- A different response size may result from dynamic content.
- Filtering can hide potentially interesting responses.
- Always compare filtered output with the original results.
- Verify candidate responses manually.

---

## 13. Manual Verification with curl

Suppose FFUF reports an interesting response for a particular payload.

Repeat the request manually.

Example:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=admin&password=guest" \
  http://127.0.0.1:8000/login
```

Compare it with your baseline:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=admin&password=invalid-test-value" \
  http://127.0.0.1:8000/login
```

### Verification Checklist

1. Is the response difference reproducible?
2. Does the response body contain different information?
3. Does the status code change consistently?
4. Does the server redirect to another location?
5. Is the difference caused by the submitted value?
6. Does the application actually process the parameter?

Do not report a successful login, authentication bypass, or valid credential based solely on an FFUF response.

---

## 14. Saving POST Fuzzing Results

Save the results in JSON format:

```bash
ffuf \
  -w wordlists/post-values.txt \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -d "username=admin&password=FUZZ" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -o results/post-body-fuzzing.json \
  -of json
```

Inspect the output.

**Linux:**

```bash
cat results/post-body-fuzzing.json
```

**Windows PowerShell:**

```powershell
Get-Content results/post-body-fuzzing.json
```

### Documenting Findings

| Parameter | Tested Value | Status | Response Size | Observation |
|---|---|---|---|---|
| `username` | `admin` | Actual value | Actual value | Record behavior |
| `password` | `guest` | Actual value | Actual value | Record behavior |
| `password` | `test` | Actual value | Actual value | Record behavior |

Replace example values with your actual observations.

Avoid storing real credentials, personal information, or sensitive request bodies in public repositories.

---

## 15. Common Mistakes

| Mistake | Why It Is a Problem | Recommended Action |
|---|---|---|
| Forgetting `-X POST` | The request may use the default GET method. | Specify `-X POST`. |
| Forgetting `-d` | No POST body is supplied. | Define the request body. |
| Missing Content-Type | The server may interpret the body incorrectly. | Set the appropriate header. |
| Incorrect body syntax | The server may reject or misinterpret the request. | Validate the body format. |
| Fuzzing the wrong parameter | The intended value is not being tested. | Place the keyword carefully. |
| Using the wrong encoding | Special characters may change the request structure. | Apply appropriate encoding. |
| Using HTTP 200 as proof | The application may return the same response for every value. | Establish a baseline and verify behavior. |
| Testing many parameters simultaneously | It becomes difficult to identify the cause of a difference. | Start with one insertion point. |
| Ignoring response filtering | Output may contain excessive noise. | Measure a baseline and filter carefully. |
| Skipping manual verification | False positives may be reported as discoveries. | Reproduce candidate requests with curl. |
| Assuming the local server processes all POST data | The training application has limited request processing. | Treat unsupported scenarios as request-construction exercises. |

---

## 16. Practical Exercises

Complete these exercises using the local training environment.

### Exercise 1 — Inspect a POST Endpoint

Send a POST request:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=admin&password=test" \
  http://127.0.0.1:8000/login
```

Tasks:

- Identify the HTTP method.
- Identify the request body.
- Identify the Content-Type.
- Record the response status.
- Explain how POST differs from GET.

### Exercise 2 — Establish a Baseline

Send:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=admin&password=invalid-test-value" \
  http://127.0.0.1:8000/login
```

Tasks:

- Record the response status.
- Record the response size.
- Inspect the response body.
- Explain why this response is useful as a baseline.

### Exercise 3 — Perform Basic POST Fuzzing

Run:

```bash
ffuf \
  -w wordlists/post-values.txt \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -d "username=admin&password=FUZZ" \
  -H "Content-Type: application/x-www-form-urlencoded"
```

Tasks:

- Identify the fuzzing position.
- Explain which parameter is changing.
- Record response characteristics.
- Compare results with your baseline.

### Exercise 4 — Fuzz the Username

Run:

```bash
ffuf \
  -w wordlists/post-values.txt \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -d "username=FUZZ&password=test" \
  -H "Content-Type: application/x-www-form-urlencoded"
```

Tasks:

- Explain which parameter is being tested.
- Compare the results with Exercise 3.
- Explain why testing one parameter at a time is useful.

### Exercise 5 — Use Custom Keywords

Run:

```bash
ffuf \
  -w wordlists/post-values.txt:USERNAME \
  -w wordlists/post-values.txt:PASSWORD \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -d "username=USERNAME&password=PASSWORD" \
  -H "Content-Type: application/x-www-form-urlencoded"
```

Tasks:

- Identify both custom keywords.
- Explain how each wordlist is used.
- Calculate the total number of combinations.
- Explain the default multiple-wordlist behavior.

### Exercise 6 — Test URL Encoding

Send:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "username=admin" \
  --data-urlencode "comment=hello&world" \
  http://127.0.0.1:8000/login
```

Tasks:

- Identify the special character.
- Explain why encoding matters.
- Compare the encoded request with a manually constructed request body.

### Exercise 7 — Test JSON Request Construction

Run:

```bash
ffuf \
  -w wordlists/post-values.txt \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query":"FUZZ"}'
```

Tasks:

- Identify the JSON insertion point.
- Explain the purpose of Content-Type.
- Explain why a valid JSON request does not guarantee endpoint support.
- Record the server response.

### Exercise 8 — Save Results

Run:

```bash
ffuf \
  -w wordlists/post-values.txt \
  -u http://127.0.0.1:8000/login \
  -X POST \
  -d "username=admin&password=FUZZ" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -o results/post-body-fuzzing.json \
  -of json
```

Tasks:

- Verify that the JSON file was created.
- Inspect the results.
- Identify response differences.
- Document manually verified observations.

---

## 17. Knowledge Check

Answer these questions before continuing.

**Q1.** What is the purpose of an HTTP POST request?

**Q2.** What is the difference between GET parameters and POST body parameters?

**Q3.** Which FFUF option defines the request body?

**Q4.** Why is `-X POST` used?

**Q5.** What is the purpose of the Content-Type header?

**Q6.** Where should `FUZZ` be placed to fuzz a password parameter?

**Q7.** What are custom keywords?

**Q8.** Why should you establish a baseline before fuzzing?

**Q9.** Why is URL encoding important for form data?

**Q10.** Why is an HTTP 200 response insufficient to prove that a submitted value was accepted?

**Q11.** What is the difference between URL-encoded form data and JSON request bodies?

**Q12.** Why should candidate responses be verified manually?

---

## 18. Completion Checklist

- [ ] Started the local training server.
- [ ] Verified the target URL.
- [ ] Inspected a POST endpoint.
- [ ] Understood POST request structure.
- [ ] Reviewed common POST body formats.
- [ ] Created `wordlists/post-values.txt`.
- [ ] Used `-X POST`.
- [ ] Used `-d` to define request body data.
- [ ] Set the correct Content-Type.
- [ ] Established a response baseline.
- [ ] Performed basic POST body fuzzing.
- [ ] Tested different POST parameters.
- [ ] Used custom keywords.
- [ ] Tested multiple insertion points.
- [ ] Reviewed URL encoding.
- [ ] Tested JSON request construction.
- [ ] Applied matching and filtering.
- [ ] Verified candidate behavior with curl.
- [ ] Saved JSON output.
- [ ] Documented observations.
- [ ] Completed practical exercises.
- [ ] Completed the knowledge check.

---

## 19. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 10 | GET Parameter Discovery | Introduces query parameter fuzzing. |
| Lab 11 | POST Parameter Discovery | Introduces POST parameter name discovery. |
| Lab 12 | Header Fuzzing | Covers HTTP header fuzzing. |
| Lab 13 | Cookie Fuzzing | Covers cookie value fuzzing. |
| Lab 15 | JSON Request Fuzzing | Focuses on JSON request bodies. |
| Lab 17 | Authentication Fuzzing | Explores authentication-related request behavior. |
| Lab 19 | Clusterbomb Operations | Explains combinations of multiple wordlists. |

---

## 20. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [MDN — HTTP Request Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)
- [MDN — Content-Type Header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Type)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 14 — POST Body Fuzzing<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>