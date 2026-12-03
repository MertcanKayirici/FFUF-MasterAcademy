# Lab 33 — Advanced Parameter Assessment

## 1. Lab Overview

Web applications frequently rely on parameters to control application behavior, retrieve records, filter information, and process user input.

Parameters can appear in different parts of an HTTP request:

- URL query strings.
- POST form bodies.
- JSON request bodies.
- HTTP headers.
- Cookies.
- API request paths.

Advanced parameter assessment involves systematically identifying parameter names, testing candidate values, examining response differences, and determining whether parameters influence application behavior.

In this lab, you will use FFUF to perform structured parameter discovery and assessment against the local training application.

### Learning Objectives

By completing this lab, you will learn how to:

- Identify different parameter locations.
- Discover undocumented parameter names.
- Test parameter values systematically.
- Analyze numeric, string, and boolean inputs.
- Combine multiple parameter wordlists.
- Use Sniper, Clusterbomb, and Pitchfork modes appropriately.
- Identify response differences.
- Investigate parameter-related error behavior.
- Examine API parameter candidates.
- Recognize false positives.
- Document parameter assessment results.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| Assessment type | Advanced parameter assessment |
| Input sources | Parameter and value wordlists |
| Output format | JSON |

**Authorization requirement:** Perform these exercises only against systems you own or are explicitly authorized to test. Use synthetic values and avoid destructive operations.

---

## 2. Understanding Application Parameters

Parameters provide information to an application.

Consider:

```http
GET /search?query=ffuf&page=1 HTTP/1.1
Host: 127.0.0.1:8000
```

This request contains two parameters:

| Parameter | Value |
|---|---|
| `query` | `ffuf` |
| `page` | `1` |

The application may use these parameters to:

- Search for content.
- Select a page.
- Filter records.
- Control sorting.
- Limit returned results.
- Select a category.

### Parameter Locations

| Location | Example |
|---|---|
| URL query | `?id=10` |
| POST form body | `id=10` |
| JSON body | `{"id":10}` |
| Header | `X-Role: user` |
| Cookie | `session=example` |
| URL path | `/users/10` |

Different locations require different FFUF request configurations.

### Parameter Names vs. Parameter Values

These are two different assessment activities.

**Parameter name discovery:**

```text
?id=test
?page=test
?debug=test
?category=test
```

**Parameter value discovery:**

```text
?id=1
?id=2
?id=3
```

Finding a parameter does not prove that the application processes it.

Likewise, receiving HTTP 200 does not prove that a tested value has an effect.

---

## 3. Review the Local Application

Before testing parameters, identify the known routes.

| Route | Purpose |
|---|---|
| `/` | Main page |
| `/admin` | Administrative route |
| `/dashboard` | Dashboard route |
| `/login` | Login route |
| `/robots.txt` | Metadata |
| `/api/status` | API status |
| `/api/users` | User API |
| `/api/products` | Product API |
| `/search` | Search route |
| `/api/search` | API search route |

### Inspect the Search Route

```bash
curl -i "http://127.0.0.1:8000/search?query=test"
```

### Inspect the API Search Route

```bash
curl -i "http://127.0.0.1:8000/api/search?query=test"
```

### Inspect an Existing API Route

```bash
curl -i "http://127.0.0.1:8000/api/users"
```

Record:

- Status code.
- Response size.
- Content-Type.
- Response body.
- Redirect behavior.

These observations will serve as your baseline.

### Environment Limitation

The local training application has predefined routes and limited parameter processing.

It does not implement comprehensive validation for every query parameter or request body.

The examples in this lab demonstrate request construction and response analysis. Do not interpret every successful HTTP response as proof that a parameter exists or affects application behavior.

---

## 4. Prepare Parameter Wordlists

Existing wordlists include:

```text
wordlists/parameters.txt
wordlists/query-values.txt
wordlists/page-values.txt
wordlists/categories.txt
```

The known entries in `parameters.txt` include:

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

### Create an Expanded Parameter Wordlist

Create:

```text
wordlists/advanced-parameters.txt
```

Add:

```text
id
user
user_id
account
account_id
page
per_page
limit
offset
query
search
keyword
term
category
type
sort
order
filter
status
debug
format
include
fields
```

### Create a Numeric Value Wordlist

Create:

```text
wordlists/numeric-values.txt
```

Add:

```text
0
1
2
3
5
10
25
50
100
-1
```

### Create a Boolean Value Wordlist

Create:

```text
wordlists/boolean-values.txt
```

Add:

```text
true
false
1
0
yes
no
```

### Create a String Value Wordlist

Create:

```text
wordlists/string-values.txt
```

Add:

```text
test
admin
guest
user
demo
public
active
inactive
```

These values are synthetic test inputs.

Use wordlists that match the application and the authorized assessment scope.

---

## 5. Discover GET Parameter Names

GET parameters are commonly included in the URL query string.

Example:

```text
/search?query=ffuf
```

To discover possible parameter names, place `FUZZ` in the parameter-name position.

### Basic Parameter Name Discovery

```bash
ffuf \
  -w wordlists/advanced-parameters.txt \
  -u "http://127.0.0.1:8000/search?FUZZ=test" \
  -mc all \
  -o results/lab33-get-parameter-names.json \
  -of json
```

### Example Requests

```text
/search?id=test
/search?user=test
/search?page=test
/search?category=test
/search?debug=test
```

### Analyze the Results

Compare:

- Status codes.
- Response sizes.
- Word counts.
- Line counts.
- Response content.
- Redirect behavior.

### Important

A parameter name appearing in the request does not establish that the application recognizes it.

You need additional evidence, such as a reproducible response difference or documented application behavior.

---

## 6. Discover GET Parameter Values

After identifying a parameter candidate, test different values.

For example:

```text
/search?category=FUZZ
```

### Category Value Discovery

```bash
ffuf \
  -w wordlists/categories.txt \
  -u "http://127.0.0.1:8000/search?category=FUZZ" \
  -mc all \
  -o results/lab33-category-values.json \
  -of json
```

### Numeric Value Discovery

```bash
ffuf \
  -w wordlists/numeric-values.txt \
  -u "http://127.0.0.1:8000/api/users?id=FUZZ" \
  -mc all \
  -o results/lab33-numeric-values.json \
  -of json
```

### Boolean Value Discovery

```bash
ffuf \
  -w wordlists/boolean-values.txt \
  -u "http://127.0.0.1:8000/search?debug=FUZZ" \
  -mc all \
  -o results/lab33-boolean-values.json \
  -of json
```

### What Should You Examine?

| Observation | Possible Meaning |
|---|---|
| Different response size | Input may influence output |
| Different response body | Application behavior may differ |
| Different status code | Validation or routing behavior may differ |
| Redirect change | Application flow may be affected |
| Identical responses | Parameter may be ignored or normalized |

These observations are hypotheses, not proof.

---

## 7. Test Multiple GET Parameters

Applications may accept multiple parameters in a single request.

Example:

```text
/api/search?query=phone&page=1
```

You can test multiple parameter positions using custom keywords.

### Example: Search Query and Page

```bash
ffuf \
  -w wordlists/string-values.txt:QUERY \
  -w wordlists/page-values.txt:PAGE \
  -u "http://127.0.0.1:8000/api/search?query=QUERY&page=PAGE" \
  -mode clusterbomb \
  -mc all \
  -o results/lab33-query-page.json \
  -of json
```

### Understanding Clusterbomb

Clusterbomb tests every possible combination of the supplied wordlists.

If:

- `string-values.txt` contains 8 entries.
- `page-values.txt` contains 5 entries.

Then:

\[
8 \times 5 = 40
\]

requests are generated.

### Why Test Multiple Parameters?

You may want to understand whether:

- Two parameters interact.
- One parameter changes the behavior of another.
- Pagination affects search results.
- A filter changes the returned content.

The local training server has limited parameter handling, so these examples demonstrate request construction rather than guaranteed application behavior.

---

## 8. Parameter Discovery Under API Endpoints

APIs commonly use query parameters to control resource retrieval.

Examples:

```text
/api/users?page=1
/api/users?limit=10
/api/products?category=electronics
/api/search?query=keyboard
```

### Discover API Parameter Names

```bash
ffuf \
  -w wordlists/advanced-parameters.txt \
  -u "http://127.0.0.1:8000/api/users?FUZZ=test" \
  -mc all \
  -o results/lab33-api-parameter-names.json \
  -of json
```

### Test API Pagination Candidates

```bash
ffuf \
  -w wordlists/numeric-values.txt \
  -u "http://127.0.0.1:8000/api/users?page=FUZZ" \
  -mc all \
  -o results/lab33-api-pagination.json \
  -of json
```

### Test API Filtering Candidates

```bash
ffuf \
  -w wordlists/categories.txt \
  -u "http://127.0.0.1:8000/api/products?category=FUZZ" \
  -mc all \
  -o results/lab33-api-categories.json \
  -of json
```

### API Parameter Assessment

For each candidate, record:

- Endpoint.
- Parameter name.
- Tested value.
- HTTP method.
- Response status.
- Response size.
- Response content.
- Verification status.

Do not assume that a parameter is supported simply because the API returns a successful response.

---

## 9. POST Parameter Name Discovery

POST requests often send parameters in the request body.

For example:

```http
POST /search HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/x-www-form-urlencoded

query=test
```

### Discover POST Parameter Names

```bash
ffuf \
  -w wordlists/advanced-parameters.txt \
  -X POST \
  -d "FUZZ=test" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -u http://127.0.0.1:8000/search \
  -mc all \
  -o results/lab33-post-parameter-names.json \
  -of json
```

### Example Requests

```text
query=test
search=test
keyword=test
category=test
debug=test
```

### Important

The local training server does not implement comprehensive POST parameter processing.

The command demonstrates how FFUF places candidate parameter names into the request body.

A response difference must be verified before concluding that the application processes a particular parameter.

---

## 10. POST Parameter Value Discovery

After selecting a candidate parameter, test different values.

### Example: POST Query Values

```bash
ffuf \
  -w wordlists/string-values.txt \
  -X POST \
  -d "query=FUZZ" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -u http://127.0.0.1:8000/search \
  -mc all \
  -o results/lab33-post-query-values.json \
  -of json
```

### Example: POST Numeric Values

```bash
ffuf \
  -w wordlists/numeric-values.txt \
  -X POST \
  -d "id=FUZZ" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -u http://127.0.0.1:8000/api/users \
  -mc all \
  -o results/lab33-post-numeric-values.json \
  -of json
```

### Analysis

Compare:

- Response status.
- Response length.
- Response body.
- Error messages.
- Redirect behavior.

Use synthetic values and avoid submitting destructive data.

---

## 11. JSON Parameter Assessment

Modern APIs frequently accept JSON request bodies.

Example:

```json
{
  "query": "keyboard",
  "page": 1,
  "limit": 10
}
```

FFUF can fuzz values inside JSON request bodies.

### JSON Value Fuzzing

```bash
ffuf \
  -w wordlists/string-values.txt \
  -X POST \
  -d '{"query":"FUZZ","page":1}' \
  -H "Content-Type: application/json" \
  -u http://127.0.0.1:8000/api/search \
  -mc all \
  -o results/lab33-json-values.json \
  -of json
```

### JSON Numeric Value Fuzzing

```bash
ffuf \
  -w wordlists/numeric-values.txt \
  -X POST \
  -d '{"query":"test","page":FUZZ}' \
  -H "Content-Type: application/json" \
  -u http://127.0.0.1:8000/api/search \
  -mc all \
  -o results/lab33-json-numeric.json \
  -of json
```

Notice that `FUZZ` is not surrounded by quotation marks in the numeric example.

This allows the generated request to contain JSON numbers rather than JSON strings.

### JSON Parameter Name Fuzzing

```bash
ffuf \
  -w wordlists/advanced-parameters.txt \
  -X POST \
  -d '{"FUZZ":"test"}' \
  -H "Content-Type: application/json" \
  -u http://127.0.0.1:8000/api/search \
  -mc all \
  -o results/lab33-json-parameter-names.json \
  -of json
```

### Important Environment Limitation

The local training server does not implement general-purpose JSON body processing.

These commands demonstrate how to construct JSON requests and inspect responses.

They do not guarantee that the server recognizes or processes the supplied JSON parameters.

---

## 12. Parameter Assessment with Sniper Mode

Sniper mode is useful when one wordlist is applied to multiple FUZZ positions.

It tests one position at a time while leaving the other positions at their baseline values.

### Example

```bash
ffuf \
  -w wordlists/string-values.txt \
  -u "http://127.0.0.1:8000/api/search?query=FUZZ&category=FUZZ" \
  -mode sniper \
  -mc all \
  -o results/lab33-sniper.json \
  -of json
```

### Understanding the Workflow

Suppose the request contains two fuzzing positions.

Sniper tests:

1. The first position while the second remains at its baseline.
2. The second position while the first remains at its baseline.

If the wordlist contains 8 entries and there are 2 positions:

\[
8 \times 2 = 16
\]

requests are generated.

### When Is Sniper Useful?

- Testing one parameter position at a time.
- Comparing the individual influence of different inputs.
- Reducing combinations compared with Clusterbomb.
- Investigating several possible input locations.

### Important

Sniper is not equivalent to testing every possible combination.

Use Clusterbomb when you specifically need Cartesian combinations.

---

## 13. Parameter Assessment with Pitchfork Mode

Pitchfork mode pairs entries from multiple wordlists by position.

For example:

| Username | Value |
|---|---|
| user1 | 1 |
| user2 | 2 |
| user3 | 3 |

### Example Command

```bash
ffuf \
  -w wordlists/string-values.txt:QUERY \
  -w wordlists/page-values.txt:PAGE \
  -u "http://127.0.0.1:8000/api/search?query=QUERY&page=PAGE" \
  -mode pitchfork \
  -mc all \
  -o results/lab33-pitchfork.json \
  -of json
```

### Understanding Pitchfork

Pitchfork combines entries by their positions.

For example:

```text
First list:  A B C
Second list: 1 2 3
```

The generated pairs are:

```text
A + 1
B + 2
C + 3
```

The request count is determined by the shortest input list.

### When Is Pitchfork Useful?

- Testing corresponding values.
- Pairing predefined input combinations.
- Comparing related parameter values.
- Replaying structured test datasets.

Do not use Pitchfork when you need every possible combination.

---

## 14. Parameter Assessment with Clusterbomb Mode

Clusterbomb tests all combinations of multiple wordlists.

### Example

```bash
ffuf \
  -w wordlists/string-values.txt:QUERY \
  -w wordlists/page-values.txt:PAGE \
  -u "http://127.0.0.1:8000/api/search?query=QUERY&page=PAGE" \
  -mode clusterbomb \
  -mc all \
  -o results/lab33-clusterbomb.json \
  -of json
```

### Compare the Three Modes

| Mode | Behavior | Typical Use |
|---|---|---|
| Sniper | Tests one position at a time | Individual input analysis |
| Pitchfork | Pairs entries by position | Related input pairs |
| Clusterbomb | Tests every combination | Combination analysis |

### Request Count

For two lists containing 8 and 5 entries:

| Mode | Request Count |
|---|---:|
| Sniper with 2 positions | 16 |
| Pitchfork | 5 |
| Clusterbomb | 40 |

The Sniper calculation assumes two fuzzing positions and the same 8-entry wordlist applied to both.

Always calculate the request volume before launching larger scans.

---

## 15. Parameter Type Assessment

Different parameter types may require different test values.

### Numeric Parameters

Examples:

```text
id
page
limit
offset
```

Potential test values:

```text
0
1
2
10
100
-1
```

### String Parameters

Examples:

```text
query
search
keyword
category
```

Potential test values:

```text
test
admin
guest
public
```

### Boolean Parameters

Examples:

```text
debug
enabled
active
```

Potential test values:

```text
true
false
1
0
yes
no
```

### Format Parameters

Examples:

```text
format=json
format=xml
format=html
```

### Important

These are candidate input types, not guaranteed application specifications.

The application may reject, ignore, normalize, or transform the values.

Use response differences and application documentation to determine actual behavior.

---

## 16. Header and Cookie Parameters

Some application inputs are transmitted through HTTP headers or cookies.

### Header Fuzzing

```bash
ffuf \
  -w wordlists/string-values.txt \
  -H "X-Custom-Value: FUZZ" \
  -u http://127.0.0.1:8000/api/status \
  -mc all \
  -o results/lab33-header-values.json \
  -of json
```

### Cookie Fuzzing

```bash
ffuf \
  -w wordlists/string-values.txt \
  -H "Cookie: preference=FUZZ" \
  -u http://127.0.0.1:8000/ \
  -mc all \
  -o results/lab33-cookie-values.json \
  -of json
```

### What Should You Examine?

- Response status.
- Response size.
- Redirect behavior.
- Response headers.
- Application-generated messages.

### Important

The local server does not implement comprehensive custom-header processing or full session management.

These examples demonstrate HTTP request construction, not guaranteed authorization or cookie behavior.

---

## 17. Parameter Encoding

Parameters may contain special characters that need URL encoding.

For example:

```text
hello world
```

May be transmitted as:

```text
hello%20world
```

### URL Encoding Example

```bash
ffuf \
  -w wordlists/string-values.txt \
  -enc 'FUZZ:urlencode' \
  -u "http://127.0.0.1:8000/search?query=FUZZ" \
  -mc all \
  -o results/lab33-url-encoded.json \
  -of json
```

### Full URL Encoding

```bash
-enc 'FUZZ:urlencodeall'
```

### Why Is Encoding Important?

It helps ensure that input values are transmitted in the intended representation.

Encoding can also affect how an application interprets a parameter.

### Important

Encoding does not bypass authorization or prove that an application has a vulnerability.

Always compare encoded and unencoded requests against a known baseline.

---

## 18. Response Analysis and False Positives

Parameter discovery can produce many responses that appear interesting but are not meaningful.

### Common False-Positive Sources

- Generic HTTP 200 responses.
- Application fallback routes.
- Identical error pages.
- Ignored parameters.
- Redirects to a common location.
- Framework-generated error pages.
- Parameter normalization.
- Cached responses.

### Useful FFUF Options

| Option | Purpose |
|---|---|
| `-mc` | Match status codes. |
| `-fc` | Filter status codes. |
| `-ms` | Match response size. |
| `-fs` | Filter response size. |
| `-mw` | Match word count. |
| `-fw` | Filter word count. |
| `-ml` | Match line count. |
| `-fl` | Filter line count. |
| `-mr` | Match response regex. |
| `-fr` | Filter response regex. |
| `-ac` | Enable automatic calibration. |

### Example

```bash
ffuf \
  -w wordlists/advanced-parameters.txt \
  -u "http://127.0.0.1:8000/search?FUZZ=test" \
  -mc all \
  -fc 404 \
  -ac \
  -o results/lab33-filtered.json \
  -of json
```

### Manual Verification

Use curl to reproduce interesting requests.

```bash
curl -i "http://127.0.0.1:8000/search?query=test"
```

Compare it with:

```bash
curl -i "http://127.0.0.1:8000/search?debug=true"
```

Look for reproducible differences.

A single response difference is not necessarily a security issue.

---

## 19. Safe Parameter Testing

Parameter assessment should remain controlled and non-destructive.

### Recommended Practices

- Use synthetic values.
- Keep requests within the authorized scope.
- Avoid destructive HTTP operations.
- Avoid high-volume credential testing.
- Do not attempt to extract private records.
- Do not access data belonging to other users.
- Use conservative request rates.
- Record reproducible observations.
- Stop if the application becomes unstable.

### Avoid Unnecessary Sensitive Testing

This lab focuses on parameter discovery and behavior analysis.

It does not require:

- Extracting database contents.
- Accessing private user records.
- Testing real credentials.
- Modifying production data.
- Bypassing authentication.
- Performing destructive actions.

A parameter candidate should be documented as a candidate until its behavior is confirmed within the authorized scope.

---

## 20. Saving and Organizing Results

Save individual assessment stages as JSON files.

Recommended structure:

```text
results/
├── lab33-get-parameter-names.json
├── lab33-category-values.json
├── lab33-numeric-values.json
├── lab33-boolean-values.json
├── lab33-query-page.json
├── lab33-api-parameter-names.json
├── lab33-api-pagination.json
├── lab33-api-categories.json
├── lab33-post-parameter-names.json
├── lab33-post-query-values.json
├── lab33-post-numeric-values.json
├── lab33-json-values.json
├── lab33-json-numeric.json
├── lab33-json-parameter-names.json
├── lab33-sniper.json
├── lab33-pitchfork.json
├── lab33-clusterbomb.json
├── lab33-header-values.json
├── lab33-cookie-values.json
├── lab33-url-encoded.json
├── lab33-filtered.json
└── lab33-parameter-assessment-report.md
```

### Inspect JSON Output

```bash
python3 -m json.tool results/lab33-get-parameter-names.json
```

### Report Template

Create:

```text
results/lab33-parameter-assessment-report.md
```

Use:

```markdown
# Advanced Parameter Assessment Report

## 1. Assessment Scope

## 2. Target Information

## 3. Baseline Responses

## 4. GET Parameter Discovery

## 5. GET Parameter Value Assessment

## 6. Multiple Parameter Testing

## 7. API Parameter Assessment

## 8. POST Parameter Discovery

## 9. JSON Parameter Assessment

## 10. Fuzzing Mode Comparison

## 11. Header and Cookie Testing

## 12. Encoding Tests

## 13. Response Analysis

## 14. False Positive Considerations

## 15. Manual Verification

## 16. Environment Limitations

## 17. Final Conclusions
```

For every interesting result, record:

- Endpoint.
- HTTP method.
- Parameter location.
- Parameter name.
- Tested value.
- Response status.
- Response size.
- Observed behavior.
- Verification status.

Separate observations from conclusions.

---

## 21. Practical Exercises

Complete the following exercises using the local training application.

### Exercise 1 — GET Parameter Name Discovery

Run:

```bash
ffuf \
  -w wordlists/advanced-parameters.txt \
  -u "http://127.0.0.1:8000/search?FUZZ=test" \
  -mc all \
  -o results/lab33-get-parameter-names.json \
  -of json
```

Tasks:

- Record candidate parameter names.
- Compare response characteristics.
- Identify generic responses.
- Explain why a candidate name is not automatically a confirmed parameter.

### Exercise 2 — GET Value Testing

Run:

```bash
ffuf \
  -w wordlists/categories.txt \
  -u "http://127.0.0.1:8000/search?category=FUZZ" \
  -mc all \
  -o results/lab33-category-values.json \
  -of json
```

Tasks:

- Record tested values.
- Compare response sizes.
- Inspect response bodies.
- Identify whether any reproducible behavior changes occur.

### Exercise 3 — Numeric Parameter Assessment

Run:

```bash
ffuf \
  -w wordlists/numeric-values.txt \
  -u "http://127.0.0.1:8000/api/users?id=FUZZ" \
  -mc all \
  -o results/lab33-numeric-values.json \
  -of json
```

Tasks:

- Identify the numeric inputs.
- Compare responses.
- Explain why a numeric parameter may require type validation.
- Document the limitations of the local application.

### Exercise 4 — Boolean Parameter Assessment

Run:

```bash
ffuf \
  -w wordlists/boolean-values.txt \
  -u "http://127.0.0.1:8000/search?debug=FUZZ" \
  -mc all \
  -o results/lab33-boolean-values.json \
  -of json
```

Tasks:

- Compare boolean representations.
- Record response differences.
- Explain why `true`, `false`, `1`, and `0` may be interpreted differently.

### Exercise 5 — Multiple Parameter Testing

Run:

```bash
ffuf \
  -w wordlists/string-values.txt:QUERY \
  -w wordlists/page-values.txt:PAGE \
  -u "http://127.0.0.1:8000/api/search?query=QUERY&page=PAGE" \
  -mode clusterbomb \
  -mc all \
  -o results/lab33-query-page.json \
  -of json
```

Tasks:

- Calculate the request count.
- Explain the Clusterbomb combination process.
- Compare different query and page values.
- Record any observable differences.

### Exercise 6 — API Parameter Discovery

Run:

```bash
ffuf \
  -w wordlists/advanced-parameters.txt \
  -u "http://127.0.0.1:8000/api/users?FUZZ=test" \
  -mc all \
  -o results/lab33-api-parameter-names.json \
  -of json
```

Tasks:

- Record API parameter candidates.
- Compare responses.
- Explain why API parameters may differ from website parameters.
- Document unverified candidates.

### Exercise 7 — POST Parameter Discovery

Run:

```bash
ffuf \
  -w wordlists/advanced-parameters.txt \
  -X POST \
  -d "FUZZ=test" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -u http://127.0.0.1:8000/search \
  -mc all \
  -o results/lab33-post-parameter-names.json \
  -of json
```

Tasks:

- Explain the POST request structure.
- Identify the position of `FUZZ`.
- Compare the command with GET parameter discovery.
- Document the local server's POST processing limitation.

### Exercise 8 — JSON Parameter Assessment

Run:

```bash
ffuf \
  -w wordlists/string-values.txt \
  -X POST \
  -d '{"query":"FUZZ","page":1}' \
  -H "Content-Type: application/json" \
  -u http://127.0.0.1:8000/api/search \
  -mc all \
  -o results/lab33-json-values.json \
  -of json
```

Tasks:

- Explain how the JSON body is constructed.
- Identify the JSON parameter being tested.
- Explain the difference between JSON strings and numbers.
- Document why a response does not prove JSON parameter processing.

### Exercise 9 — Compare Fuzzing Modes

Use the same two wordlists to run:

- Sniper.
- Pitchfork.
- Clusterbomb.

Tasks:

- Calculate the request count for each mode.
- Compare their input combinations.
- Explain when each mode is useful.
- Record which mode is most appropriate for individual parameter analysis.

### Exercise 10 — Header and Cookie Testing

Run the header and cookie examples from this lab.

Tasks:

- Identify where `FUZZ` is inserted.
- Compare request construction.
- Inspect response headers.
- Explain the local server's limitations.

### Exercise 11 — Parameter Encoding

Run:

```bash
ffuf \
  -w wordlists/string-values.txt \
  -enc 'FUZZ:urlencode' \
  -u "http://127.0.0.1:8000/search?query=FUZZ" \
  -mc all \
  -o results/lab33-url-encoded.json \
  -of json
```

Tasks:

- Explain URL encoding.
- Compare encoded and unencoded requests.
- Record any observable differences.
- Explain why encoding is not equivalent to security validation.

### Exercise 12 — Final Parameter Assessment Report

Create:

```text
results/lab33-parameter-assessment-report.md
```

Include:

- Baseline responses.
- GET parameter candidates.
- GET value tests.
- API parameter candidates.
- POST request tests.
- JSON request tests.
- Sniper, Pitchfork, and Clusterbomb comparisons.
- Header and cookie tests.
- Encoding tests.
- False-positive considerations.
- Manual verification.
- Environment limitations.
- Final conclusions.

---

## 22. Knowledge Check

Answer these questions before continuing.

**Q1.** What is the difference between parameter name discovery and parameter value discovery?

**Q2.** Where can HTTP parameters appear?

**Q3.** Why should you establish a baseline before fuzzing?

**Q4.** How do you place `FUZZ` when discovering GET parameter names?

**Q5.** How does GET parameter value fuzzing differ from parameter name discovery?

**Q6.** Why might an application ignore an unknown parameter?

**Q7.** What is the purpose of `-X POST`?

**Q8.** Why is the Content-Type header important when testing form data?

**Q9.** How does JSON value fuzzing work?

**Q10.** What is the difference between a JSON string and a JSON number?

**Q11.** How does Sniper mode test multiple FUZZ positions?

**Q12.** How does Pitchfork combine multiple wordlists?

**Q13.** How does Clusterbomb combine multiple wordlists?

**Q14.** Which mode is suitable for testing all possible combinations?

**Q15.** Why should request volume be calculated before a large scan?

**Q16.** What is the purpose of URL encoding?

**Q17.** Why can response size differences be useful?

**Q18.** Why is a response difference not automatically proof of a vulnerability?

**Q19.** What limitations does the local training server have for POST and JSON parameter processing?

**Q20.** What information should be included in a parameter assessment report?

---

## 23. Completion Checklist

### Fundamentals

- [ ] Understand parameter locations.
- [ ] Distinguish parameter names from values.
- [ ] Established a response baseline.
- [ ] Prepared parameter and value wordlists.

### GET Assessment

- [ ] Performed GET parameter name discovery.
- [ ] Tested numeric values.
- [ ] Tested string values.
- [ ] Tested boolean values.
- [ ] Tested multiple parameters.
- [ ] Tested API query parameters.

### POST and JSON Assessment

- [ ] Performed POST parameter name discovery.
- [ ] Tested POST parameter values.
- [ ] Constructed JSON requests.
- [ ] Tested JSON values.
- [ ] Understood the local server's limitations.

### Advanced Fuzzing

- [ ] Used Sniper mode.
- [ ] Used Pitchfork mode.
- [ ] Used Clusterbomb mode.
- [ ] Calculated request volumes.
- [ ] Tested header inputs.
- [ ] Tested cookie inputs.
- [ ] Tested URL encoding.

### Analysis and Reporting

- [ ] Compared response characteristics.
- [ ] Identified potential false positives.
- [ ] Verified interesting results manually.
- [ ] Saved JSON outputs.
- [ ] Created the assessment report.
- [ ] Completed the knowledge check.

---

## 24. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 10 | GET Parameter Discovery | GET parameter fundamentals. |
| Lab 11 | POST Parameter Discovery | POST parameter fundamentals. |
| Lab 15 | JSON Request Fuzzing | JSON request construction. |
| Lab 18 | Multiple Wordlist Fuzzing | Multiple input sources. |
| Lab 19 | Clusterbomb Operations | Cartesian combinations. |
| Lab 20 | Pitchfork Operations | Position-based combinations. |
| Lab 21 | Sniper Operations | Individual input-position testing. |
| Lab 22 | Advanced Matching and Filtering | Response analysis. |
| Lab 25 | Encoding and Payload Transformation | Input encoding. |
| Lab 29 | API Endpoint Discovery | API enumeration. |
| Lab 30 | Authentication and Session Assessment | Authentication-related inputs. |
| Lab 34 | Multi-Stage Web Enumeration | Combining assessment techniques. |

---

## 25. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP API Security Project](https://owasp.org/www-project-api-security/)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 33 — Advanced Parameter Assessment<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>