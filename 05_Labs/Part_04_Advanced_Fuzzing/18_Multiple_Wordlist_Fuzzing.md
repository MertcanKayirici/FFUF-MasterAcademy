# Lab 18 — Multiple Wordlist Fuzzing

## 1. Lab Overview

In this lab, you will learn how to use multiple wordlists in a single FFUF command.

Until now, most exercises used one wordlist to replace a single `FUZZ` keyword.

However, real-world web applications often contain multiple input locations that need to be tested together.

For example, an API request may contain:

```http
GET /api/search?category=electronics&page=1 HTTP/1.1
Host: example.com
```

You may want to test different category values and page values in the same fuzzing operation.

FFUF supports multiple wordlists and custom keywords, allowing you to control several input locations within one request.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand multiple wordlist fuzzing.
- Use multiple `-w` arguments.
- Define custom keywords for each wordlist.
- Place multiple keywords in a single request.
- Understand the default multi-wordlist behavior.
- Calculate the number of generated requests.
- Use multiple wordlists in query parameters.
- Use multiple wordlists in POST request bodies.
- Analyze combinations of input values.
- Recognize the impact of large wordlists.
- Save and document multiple-wordlist results.

### Lab Environment

| Component | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Tool | FFUF |
| Main option | `-w` |
| Keyword syntax | `wordlist.txt:KEYWORD` |
| Request examples | URL parameters and POST bodies |
| Target type | Local training application |

**Authorization requirement:** Perform these exercises only against systems you own or have explicit permission to assess. Use small wordlists and controlled request rates.

---

## 2. Understanding Multiple Wordlists

A single wordlist can replace one or more occurrences of the same keyword.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Here, FFUF replaces `FUZZ` with each entry in the wordlist.

But what happens when you need to test two different input locations?

Consider this request:

```text
/api/search?category=CATEGORY&page=PAGE
```

There are two independent input locations:

- `CATEGORY`
- `PAGE`

You can assign a separate wordlist to each keyword.

Example:

```bash
ffuf \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -u "http://127.0.0.1:8000/api/search?category=CATEGORY&page=PAGE"
```

FFUF replaces both keywords using their corresponding wordlists.

### Why Use Multiple Wordlists?

Multiple wordlists are useful when:

- Testing several query parameters.
- Combining usernames and identifiers in a controlled test dataset.
- Testing different API input combinations.
- Investigating relationships between request parameters.
- Testing multiple path components.
- Combining different input types in one request.

The important concept is that each wordlist can have its own keyword.

---

## 3. Understanding Custom Keywords

FFUF supports custom keywords through the `-w` option.

The syntax is:

```text
-w wordlist.txt:KEYWORD
```

For example:

```bash
-w wordlists/categories.txt:CATEGORY
```

This tells FFUF to use the entries in `categories.txt` wherever `CATEGORY` appears in the request.

You can define multiple wordlists:

```bash
-w wordlists/categories.txt:CATEGORY
-w wordlists/page-values.txt:PAGE
```

The request can then contain both keywords:

```text
category=CATEGORY&page=PAGE
```

### Keyword Mapping

| Wordlist | Keyword | Request Location |
|---|---|---|
| `categories.txt` | `CATEGORY` | Category parameter |
| `page-values.txt` | `PAGE` | Page parameter |

Each keyword is associated with its own input source.

### Important Rule

When using multiple wordlists, assign distinct custom keywords to them.

For example:

```bash
-w wordlists/categories.txt:CATEGORY
-w wordlists/page-values.txt:PAGE
```

Avoid assigning the same keyword to multiple wordlists when you intend to control their input positions independently.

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

Check the existing wordlists:

```text
wordlists/
├── categories.txt
├── page-values.txt
└── parameters.txt
```

These files are used in the following exercises.

If they do not exist, create them.

### Example: categories.txt

```text
electronics
books
clothing
sports
```

### Example: page-values.txt

```text
1
2
3
4
```

### Example: parameters.txt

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

For the first exercises, use the small four-entry wordlists.

---

## 5. Establishing a Baseline

Before using multiple wordlists, inspect the target endpoint.

Run:

```bash
curl -i "http://127.0.0.1:8000/api/search"
```

Now test the endpoint with two query parameters:

```bash
curl -i "http://127.0.0.1:8000/api/search?category=electronics&page=1"
```

Record the response.

| Metric | Observation |
|---|---|
| HTTP Status | Actual value |
| Response Size | Actual value |
| Response Body | Actual content |
| Redirect | Actual behavior |
| Query Parameters | `category`, `page` |

### Why Is a Baseline Important?

A baseline provides a reference for comparing responses generated by different input combinations.

Without a baseline, it becomes harder to distinguish:

- Normal endpoint behavior.
- Parameter-related differences.
- Validation errors.
- Routing behavior.
- Generic application responses.

The local training server has limited parameter-processing functionality. Do not assume that a successful response means the parameters were processed.

---

## 6. Your First Multiple-Wordlist Command

Now combine two wordlists in one FFUF command.

Run:

```bash
ffuf \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -u "http://127.0.0.1:8000/api/search?category=CATEGORY&page=PAGE" \
  -mc all
```

### Command Breakdown

| Option | Description |
|---|---|
| First `-w` | Defines the category wordlist. |
| `CATEGORY` | Custom keyword for category values. |
| Second `-w` | Defines the page wordlist. |
| `PAGE` | Custom keyword for page values. |
| `-u` | Defines the target URL. |
| `-mc all` | Matches all HTTP status codes. |

FFUF replaces both keywords when generating requests.

Example request:

```text
/api/search?category=electronics&page=1
```

Another possible request:

```text
/api/search?category=electronics&page=2
```

Another:

```text
/api/search?category=books&page=1
```

The exact order and total number of requests depend on the selected operation mode.

By default, FFUF uses `clusterbomb` mode for multiple wordlists.

You will study that mode in detail in Lab 19.

---

## 7. Understanding the Number of Requests

Multiple wordlists can significantly increase the number of generated requests.

For two wordlists, the number of combinations in clusterbomb mode is:

\[
N = L_1 \times L_2
\]

Where:

- \(L_1\) is the number of entries in the first wordlist.
- \(L_2\) is the number of entries in the second wordlist.

### Example

Suppose:

| Wordlist | Entries |
|---|---:|
| `categories.txt` | 4 |
| `page-values.txt` | 4 |

The total number of combinations is:

\[
N = 4 \times 4 = 16
\]

FFUF generates 16 combinations in clusterbomb mode.

### Three Wordlists

Suppose you add another wordlist:

| Wordlist | Entries |
|---|---:|
| `categories.txt` | 4 |
| `page-values.txt` | 4 |
| `parameters.txt` | 8 |

The total number of combinations becomes:

\[
N = 4 \times 4 \times 8 = 128
\]

### General Formula

For multiple wordlists in clusterbomb mode:

\[
N = \prod_{i=1}^{k} L_i
\]

Where:

- \(k\) is the number of wordlists.
- \(L_i\) is the number of entries in each wordlist.

### Why Does This Matter?

Adding wordlists can increase the number of requests very quickly.

Before starting a scan:

1. Count the entries in each wordlist.
2. Calculate the expected number of combinations.
3. Consider the target's capacity.
4. Use an appropriate request rate.
5. Start with small datasets.

Do not combine large wordlists without understanding the expected request volume.

---

## 8. Multiple Wordlists in Query Parameters

One common use case is testing multiple query parameters together.

Example URL:

```text
http://127.0.0.1:8000/api/search?category=CATEGORY&page=PAGE
```

Run:

```bash
ffuf \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -u "http://127.0.0.1:8000/api/search?category=CATEGORY&page=PAGE" \
  -mc all \
  -o results/multiple-query-wordlists.json \
  -of json
```

### What Happens?

FFUF substitutes the values from both wordlists into the URL.

Conceptually, requests may include:

```text
/api/search?category=electronics&page=1
/api/search?category=electronics&page=2
/api/search?category=books&page=1
/api/search?category=books&page=2
```

The complete combination set depends on the operation mode.

### What Should You Analyze?

- HTTP status codes.
- Response sizes.
- Word counts.
- Line counts.
- Redirect behavior.
- Response body differences.

Remember that the local training server does not implement comprehensive query parameter validation.

---

## 9. Multiple Wordlists in POST Request Bodies

Multiple wordlists can also be used in POST request bodies.

Consider this form-based request:

```http
POST /api/search HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/x-www-form-urlencoded

category=electronics&page=1
```

You can fuzz both values with FFUF.

Run:

```bash
ffuf \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "category=CATEGORY&page=PAGE" \
  -mc all
```

### Command Breakdown

| Component | Purpose |
|---|---|
| `CATEGORY` | Replaces the category value. |
| `PAGE` | Replaces the page value. |
| `-X POST` | Sends a POST request. |
| `-H` | Defines the request Content-Type. |
| `-d` | Defines the POST request body. |

This approach is useful when an application accepts multiple values through a form submission.

### Important Limitation

The local training server does not implement general-purpose POST parameter processing.

This exercise demonstrates how to construct requests with multiple input values. It does not guarantee that the application processes those values.

---

## 10. Using Multiple Wordlists with Three Keywords

FFUF supports more than two wordlists.

Consider a request with three query parameters:

```text
/api/search?category=CATEGORY&page=PAGE&sort=SORT
```

Create a third wordlist:

```text
wordlists/sort-values.txt
```

Example contents:

```text
name
date
price
relevance
```

Run:

```bash
ffuf \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -w wordlists/sort-values.txt:SORT \
  -u "http://127.0.0.1:8000/api/search?category=CATEGORY&page=PAGE&sort=SORT" \
  -mc all
```

### Calculate the Request Count

Each wordlist contains four entries.

\[
N = 4 \times 4 \times 4
\]

\[
N = 64
\]

FFUF generates 64 combinations in the default clusterbomb mode.

### Practical Consideration

Every additional wordlist increases the possible combinations.

Use additional inputs only when they serve a clear testing objective.

---

## 11. Multiple Wordlists in HTTP Headers and URLs

You can place custom keywords in different parts of a request.

For example, one wordlist can supply a query parameter value while another supplies a header value.

```bash
ffuf \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/output-lab.txt:HEADER_VALUE \
  -u "http://127.0.0.1:8000/api/search?category=CATEGORY" \
  -H "X-Lab-Value: HEADER_VALUE" \
  -mc all
```

This command combines:

- A query parameter value.
- A custom HTTP header value.

### Why Is This Useful?

Applications may process information from several request components.

Testing multiple locations together can help investigate how the application responds to different combinations.

However, response differences do not automatically identify a vulnerability.

Establish a baseline and verify observations manually.

---

## 12. Understanding Multiple-Wordlist Operation Modes

FFUF supports different modes for handling multiple input sources.

The available modes are:

| Mode | Behavior |
|---|---|
| `clusterbomb` | Tests combinations of entries across wordlists. |
| `pitchfork` | Uses entries from wordlists in parallel, by position. |
| `sniper` | Tests marked request positions individually using one input source. |

The default mode for multiple wordlists is `clusterbomb`.

You can explicitly select a mode with:

```bash
-mode clusterbomb
```

Example:

```bash
ffuf \
  -mode clusterbomb \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -u "http://127.0.0.1:8000/api/search?category=CATEGORY&page=PAGE" \
  -mc all
```

### Clusterbomb

Tests combinations of entries across wordlists.

For four category values and four page values:

\[
4 \times 4 = 16
\]

### Pitchfork

Uses entries from different wordlists in parallel.

For example:

| Request | Category | Page |
|---|---|---|
| 1 | electronics | 1 |
| 2 | books | 2 |
| 3 | clothing | 3 |
| 4 | sports | 4 |

This is useful when entries are related by position.

### Sniper

Sniper is different from the other two modes.

It uses one input source and tests marked positions individually.

You will study these modes in separate labs:

- Lab 19 — Clusterbomb Operations.
- Lab 20 — Pitchfork Operations.
- Lab 21 — Sniper Operations.

---

## 13. Controlling Request Volume

Multiple wordlists can generate a large number of requests.

Before running a scan, estimate the total workload.

For example:

| Wordlist | Entries |
|---|---:|
| Categories | 100 |
| Pages | 50 |
| Sort values | 10 |

In clusterbomb mode:

\[
N = 100 \times 50 \times 10
\]

\[
N = 50,000
\]

That is 50,000 generated combinations.

### Use a Controlled Rate

You can limit the request rate with `-rate`.

Example:

```bash
ffuf \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -u "http://127.0.0.1:8000/api/search?category=CATEGORY&page=PAGE" \
  -rate 5 \
  -mc all
```

The `-rate` option controls the maximum number of requests per second.

### Reduce Concurrency

You can also control the number of concurrent threads with `-t`.

Example:

```bash
ffuf \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -u "http://127.0.0.1:8000/api/search?category=CATEGORY&page=PAGE" \
  -t 5 \
  -mc all
```

### Recommended Workflow

1. Start with small wordlists.
2. Calculate the expected request count.
3. Use a conservative rate.
4. Monitor the target's responses.
5. Stop if the application becomes unstable.
6. Increase scope only when justified and authorized.

---

## 14. Saving Multiple-Wordlist Results

Save the results in JSON format.

```bash
ffuf \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -u "http://127.0.0.1:8000/api/search?category=CATEGORY&page=PAGE" \
  -mc all \
  -o results/multiple-wordlist-fuzzing.json \
  -of json
```

Inspect the output.

**Linux:**

```bash
cat results/multiple-wordlist-fuzzing.json
```

**Windows PowerShell:**

```powershell
Get-Content results/multiple-wordlist-fuzzing.json
```

### Documenting Results

| Test | Category | Page | Status | Observation |
|---|---|---|---|---|
| 1 | electronics | 1 | Actual value | Record behavior |
| 2 | electronics | 2 | Actual value | Record behavior |
| 3 | books | 1 | Actual value | Record behavior |
| 4 | books | 2 | Actual value | Record behavior |

Replace illustrative values with your actual observations.

Do not assume that every generated request produced a meaningful application-level result.

---

## 15. Common Mistakes

| Mistake | Why It Is a Problem | Recommended Action |
|---|---|---|
| Using the same keyword for independent wordlists | Input locations become ambiguous. | Assign distinct custom keywords. |
| Forgetting a keyword in the request | The intended input location may not be fuzzed. | Check every keyword against the request. |
| Forgetting a second `-w` argument | Only one input source is configured. | Add each required wordlist explicitly. |
| Ignoring the operation mode | The generated combinations may differ from expectations. | Understand clusterbomb and pitchfork behavior. |
| Using large wordlists immediately | Request volume can grow rapidly. | Start with small wordlists. |
| Not calculating combinations | The scan may generate far more requests than expected. | Calculate the workload before execution. |
| Assuming wordlists are paired | Clusterbomb is the default, not pitchfork. | Select the intended mode explicitly. |
| Ignoring response baselines | Normal responses may be misinterpreted. | Establish a baseline first. |
| Treating every response as a finding | Generic responses may not indicate parameter behavior. | Verify results manually. |
| Ignoring request limits | High request volumes can affect availability. | Use controlled rates and concurrency. |

---

## 16. Practical Exercises

Complete these exercises using the local training environment.

### Exercise 1 — Review Existing Wordlists

Inspect:

```text
wordlists/categories.txt
wordlists/page-values.txt
```

Tasks:

- Count the entries in each file.
- Identify the type of values stored.
- Explain why separate wordlists are useful.

### Exercise 2 — Define Custom Keywords

Create a command with:

```text
CATEGORY
PAGE
```

Tasks:

- Assign a wordlist to each keyword.
- Place both keywords in a URL.
- Explain how FFUF replaces them.

### Exercise 3 — Perform Basic Multiple-Wordlist Fuzzing

Run:

```bash
ffuf \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -u "http://127.0.0.1:8000/api/search?category=CATEGORY&page=PAGE" \
  -mc all
```

Tasks:

- Identify both input sources.
- Calculate the expected number of combinations.
- Record the response characteristics.
- Compare the results with your baseline.

### Exercise 4 — Add a Third Wordlist

Create:

```text
wordlists/sort-values.txt
```

Add:

```text
name
date
price
relevance
```

Run:

```bash
ffuf \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -w wordlists/sort-values.txt:SORT \
  -u "http://127.0.0.1:8000/api/search?category=CATEGORY&page=PAGE&sort=SORT" \
  -mc all
```

Tasks:

- Identify all three keywords.
- Calculate the expected number of combinations.
- Explain how adding a wordlist affects request volume.

### Exercise 5 — Use Multiple Wordlists in a POST Body

Run:

```bash
ffuf \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -u http://127.0.0.1:8000/api/search \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "category=CATEGORY&page=PAGE" \
  -mc all
```

Tasks:

- Identify both input locations.
- Explain the role of `-X POST`.
- Explain the purpose of the Content-Type header.
- Record response differences.

### Exercise 6 — Combine a Header and a Query Parameter

Run:

```bash
ffuf \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/output-lab.txt:HEADER_VALUE \
  -u "http://127.0.0.1:8000/api/search?category=CATEGORY" \
  -H "X-Lab-Value: HEADER_VALUE" \
  -mc all
```

Tasks:

- Identify the query parameter keyword.
- Identify the header keyword.
- Explain why different request components can be fuzzed together.

### Exercise 7 — Control Request Volume

Run a small multiple-wordlist test with:

```bash
-rate 5
```

Then repeat with:

```bash
-t 5
```

Tasks:

- Explain the difference between request rate and thread count.
- Calculate the expected request volume.
- Explain why controlling request volume matters.

### Exercise 8 — Save JSON Results

Run:

```bash
ffuf \
  -w wordlists/categories.txt:CATEGORY \
  -w wordlists/page-values.txt:PAGE \
  -u "http://127.0.0.1:8000/api/search?category=CATEGORY&page=PAGE" \
  -mc all \
  -o results/multiple-wordlist-fuzzing.json \
  -of json
```

Tasks:

- Verify the output file.
- Inspect the generated results.
- Record interesting response differences.
- Explain why manual verification is necessary.

---

## 17. Knowledge Check

Answer these questions before continuing.

**Q1.** What is multiple wordlist fuzzing?

**Q2.** What does the syntax `wordlist.txt:KEYWORD` mean?

**Q3.** Why should different wordlists use different custom keywords?

**Q4.** What is the default multi-wordlist mode in FFUF?

**Q5.** How many combinations are generated by two wordlists containing 5 and 10 entries in clusterbomb mode?

**Q6.** What happens to the request count when another wordlist is added?

**Q7.** What is the difference between clusterbomb and pitchfork?

**Q8.** Can multiple wordlists be used in POST request bodies?

**Q9.** Can different wordlists target different HTTP request components?

**Q10.** Why should you calculate the expected request count before running a scan?

**Q11.** What does the `-rate` option control?

**Q12.** Why is a baseline important when analyzing multiple-wordlist results?

---

## 18. Completion Checklist

- [ ] Started the local training server.
- [ ] Reviewed existing wordlists.
- [ ] Understood custom FFUF keywords.
- [ ] Used multiple `-w` arguments.
- [ ] Fuzzed multiple query parameters.
- [ ] Used multiple wordlists in a POST body.
- [ ] Combined a header and query parameter.
- [ ] Calculated the number of combinations.
- [ ] Understood the default clusterbomb mode.
- [ ] Reviewed pitchfork and sniper concepts.
- [ ] Controlled request volume.
- [ ] Applied response matching.
- [ ] Saved JSON output.
- [ ] Documented observations.
- [ ] Completed practical exercises.
- [ ] Completed the knowledge check.

---

## 19. Related Labs

| Lab | Topic | Connection |
|---|---|---|
| Lab 10 | GET Parameter Discovery | Introduces query parameter fuzzing. |
| Lab 11 | POST Parameter Discovery | Introduces POST parameter fuzzing. |
| Lab 14 | POST Body Fuzzing | Introduces request body manipulation. |
| Lab 15 | JSON Request Fuzzing | Introduces JSON request structures. |
| Lab 19 | Clusterbomb Operations | Explores combination-based fuzzing. |
| Lab 20 | Pitchfork Operations | Explores position-based input pairing. |
| Lab 21 | Sniper Operations | Explores individual marked input positions. |
| Lab 22 | Advanced Matching and Filtering | Develops response analysis techniques. |

---

## 20. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Wiki — Multiple Wordlists](https://github.com/ffuf/ffuf/wiki)
- [FFUF CLI Flags Reference](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Changelog](https://github.com/ffuf/ffuf/blob/master/CHANGELOG.md)
- [SecLists Wordlists](https://github.com/danielmiessler/SecLists)
- [OneListForAll](https://github.com/six2dez/OneListForAll)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 18 — Multiple Wordlist Fuzzing<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>