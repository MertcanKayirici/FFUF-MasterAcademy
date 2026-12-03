# Lab 45 — Rate Limiting and Request Impact

## 1. Lab Overview

HTTP fuzzing can generate a large number of requests in a relatively short period of time.

Although FFUF is designed to perform efficient web fuzzing, the speed of a scan must always be considered in relation to the target application's capacity and the assessment's authorization.

Excessive request rates can create unnecessary load, trigger defensive controls, increase log volume, and negatively affect application availability.

Professional security testing requires understanding not only how to generate requests, but also how to control their impact.

This lab explores the relationship between request rate, concurrency, application performance, and rate limiting.

You will learn how to:

- Understand request rate and concurrency.
- Configure FFUF request limits.
- Measure the approximate impact of HTTP requests.
- Recognize HTTP 429 responses.
- Understand common rate-limiting strategies.
- Distinguish rate limiting from other server errors.
- Design controlled rate-testing experiments.
- Identify signs of application degradation.
- Document operational impact.
- Select responsible request settings.

**Target:** An authorized local training application or explicitly permitted assessment environment.

**Primary Tool:** FFUF.

**Supporting Tools:** curl, Bash, Python, and available server-monitoring utilities.

---

## 2. Understanding Request Rate

Request rate describes how many requests are sent within a period of time.

It is commonly expressed as requests per second (RPS).

For example:

```text
10 requests per second
```

means that approximately ten requests are sent during each second over the measured interval.

The average request rate can be calculated using:

\[
R = \frac{N}{T}
\]

Where:

- \(R\) = Average request rate.
- \(N\) = Number of requests.
- \(T\) = Elapsed time in seconds.

### Example

Suppose a scan sends 100 requests over 20 seconds.

\[
R = \frac{100}{20} = 5
\]

The average request rate is five requests per second.

### Why Request Rate Matters

A web application must process incoming requests.

Each request may consume resources such as:

- CPU time.
- Memory.
- Network bandwidth.
- Database connections.
- Application worker capacity.
- Reverse proxy resources.
- Logging and monitoring capacity.

The actual cost of a request depends on the application.

A lightweight static resource may be inexpensive to serve, while an endpoint that performs database queries or complex calculations may be considerably more expensive.

Therefore, request count alone is not enough to determine impact.

---

## 3. Understanding Concurrency

Concurrency describes how many operations can be in progress at the same time.

In FFUF, the `-t` option controls the number of concurrent threads.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -t 10
```

This configures FFUF to use ten threads.

### Request Rate vs. Concurrency

These concepts are related, but they are not interchangeable.

| Concept | Meaning |
|---|---|
| Request rate | Requests sent per second |
| Concurrency | Number of simultaneous operations |
| Latency | Time taken to receive a response |
| Throughput | Amount of work completed over time |

A scan can have high concurrency but a relatively low request rate if responses are slow or requests are otherwise constrained.

Similarly, a scan can produce a high request rate without requiring a large number of concurrent requests when responses are very fast.

### Example

Consider two hypothetical scans:

| Configuration | Scan A | Scan B |
|---|---:|---:|
| Threads | 5 | 20 |
| Average latency | 200 ms | 1 second |
| Request rate | Depends on execution conditions | Depends on execution conditions |

The thread count alone does not tell us the actual request rate.

Always evaluate observed behavior instead of assuming that a particular thread count produces a fixed number of requests per second.

---

## 4. FFUF Rate Control

FFUF provides the `-rate` option to control the maximum number of requests per second.

Example:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -rate 5
```

This configures FFUF to send no more than approximately five requests per second.

The option is useful when:

- Testing a production-like application.
- Avoiding unnecessary request bursts.
- Operating under an assessment rate limit.
- Reducing the operational impact of fuzzing.
- Keeping scan traffic predictable.

### Combining Rate and Thread Settings

You can configure both options:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -rate 5 \
  -t 5
```

This configures a maximum request rate and a concurrency level.

Neither setting should be selected without considering the target environment.

### Conservative Starting Point

For a small local training application, you can begin with:

```bash
-rate 2 -t 2
```

This is an example of a conservative configuration, not a universal safe limit.

The appropriate settings depend on the application, its infrastructure, and the authorization provided.

---

## 5. Understanding Rate Limiting

Rate limiting is a mechanism that restricts how frequently a client can make requests.

It is commonly used to protect applications from excessive traffic and automated abuse.

A rate limiter may evaluate:

- Client IP address.
- Authenticated user.
- API key.
- Session identifier.
- Request path.
- HTTP method.
- Request frequency.
- Time window.

### Example

An application might enforce a hypothetical policy:

```text
Maximum requests: 60
Time window: 60 seconds
Scope: Per client IP
```

A client that exceeds the configured limit may receive an HTTP 429 response.

The actual policy varies between applications.

### Common Rate-Limiting Strategies

#### 5.1 Fixed Window

A fixed-window limiter counts requests within predefined time intervals.

Example:

```text
13:00:00 - 13:00:59
```

The counter resets when the next interval begins.

A limitation of this approach is that requests near a window boundary can produce bursts across adjacent windows.

#### 5.2 Sliding Window

A sliding-window limiter evaluates requests across a continuously moving time interval.

For example, it may consider all requests received during the previous 60 seconds.

This can provide more consistent enforcement than a simple fixed window.

#### 5.3 Token Bucket

A token-bucket limiter maintains a number of available tokens.

Each request consumes a token.

Tokens are replenished over time according to the configured policy.

Depending on the implementation, this approach can permit short bursts while enforcing an average request rate.

#### 5.4 Leaky Bucket

A leaky-bucket mechanism processes incoming requests at a controlled rate.

Requests may be queued or rejected when the system cannot process them within its configured capacity.

### Comparison

| Strategy | Main Idea |
|---|---|
| Fixed Window | Count requests in fixed intervals |
| Sliding Window | Count requests in a moving interval |
| Token Bucket | Consume replenished tokens |
| Leaky Bucket | Process requests at a controlled rate |

These strategies are common implementation patterns. Real systems may combine multiple controls.

---

## 6. Understanding HTTP 429

HTTP status code `429 Too Many Requests` indicates that the client has sent too many requests within a given period according to the server's policy.

Example:

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Retry-After: 30
```

The response may include a `Retry-After` header.

This header can communicate how long the client should wait before retrying.

However, implementations differ.

Some rate limiters may return:

- HTTP 429.
- HTTP 403.
- A custom error response.
- A connection reset.
- A delayed response.
- A response generated by an upstream proxy.

Do not assume every rate limiter uses HTTP 429.

Likewise, a 429 response should not automatically be interpreted as evidence of a security vulnerability.

### Rate-Limit Indicators

Potential indicators include:

- Repeated 429 responses.
- A sudden increase in response latency.
- A `Retry-After` header.
- Responses changing after a certain number of requests.
- Temporary request rejection.
- Documented API rate-limit headers.

These observations should be interpreted in the context of the application.

---

## 7. Stage 1 — Establish a Baseline

Before evaluating request impact, establish a baseline using a small number of requests.

Start with:

```bash
curl -i http://127.0.0.1:8000/
```

Measure the response time:

```bash
curl \
  -o /dev/null \
  -s \
  -w 'HTTP Status: %{http_code}\nTotal Time: %{time_total}s\n' \
  http://127.0.0.1:8000/
```

The command records:

- HTTP status code.
- Total request duration.

Repeat the request a small number of times.

Example:

```bash
for i in {1..5}; do
  curl \
    -o /dev/null \
    -s \
    -w 'Status: %{http_code} Time: %{time_total}s\n' \
    http://127.0.0.1:8000/
done
```

Record the observations.

### Baseline Record

| Measurement | Value |
|---|---|
| Target | `http://127.0.0.1:8000/` |
| Requests | 5 |
| Status codes | Record actual observations |
| Response times | Record actual observations |
| Measurement time | Record actual timestamp |

Do not insert example values into your report as if they were measured results.

---

## 8. Stage 2 — Run a Controlled Low-Rate Scan

Create a dedicated results directory:

```bash
mkdir -p results/lab45
```

Run FFUF with a low request rate:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -rate 2 \
  -t 2 \
  -mc all \
  -o results/lab45/low-rate.json \
  -of json
```

Record:

- FFUF version.
- Start time.
- End time.
- Wordlist.
- Rate setting.
- Thread count.
- Exit status.
- Output file.

This scan provides a controlled reference point.

Do not assume the actual average rate will be exactly two requests per second.

The configured rate is a maximum, and actual throughput depends on execution conditions.

---

## 9. Stage 3 — Compare Controlled Configurations

If the assessment scope permits it, you can compare two conservative configurations against the same local target.

For example:

### Configuration A

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -rate 2 \
  -t 2 \
  -o results/lab45/config-a.json \
  -of json
```

### Configuration B

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -rate 5 \
  -t 5 \
  -o results/lab45/config-b.json \
  -of json
```

Both configurations are examples for a controlled local experiment.

Do not increase settings repeatedly to find the maximum possible server load.

### Comparison Table

| Measurement | Configuration A | Configuration B |
|---|---|---|
| Request rate setting | 2 | 5 |
| Thread count | 2 | 5 |
| Actual duration | Measure | Measure |
| Observed status codes | Record | Record |
| Response latency | Measure | Measure |
| Server errors | Inspect | Inspect |
| Rate-limit events | Inspect | Inspect |

### Questions

- Did the scan duration change?
- Did the response latency change?
- Were the same resources discovered?
- Did any status codes change?
- Were server errors observed?
- Did any rate-limit indicators appear?

A faster scan is not necessarily a better scan.

The goal is to select a configuration that completes the authorized assessment without creating unnecessary impact.

---

## 10. Stage 4 — Measure Response Latency

Latency is the time required for a request to receive a response.

A simple curl measurement:

```bash
curl \
  -o /dev/null \
  -s \
  -w '%{time_total}\n' \
  http://127.0.0.1:8000/
```

For a small sample:

```bash
for i in {1..10}; do
  curl \
    -o /dev/null \
    -s \
    -w '%{time_total}\n' \
    http://127.0.0.1:8000/
done
```

You can redirect the output into a file:

```bash
for i in {1..10}; do
  curl \
    -o /dev/null \
    -s \
    -w '%{time_total}\n' \
    http://127.0.0.1:8000/
done > results/lab45/latency.txt
```

### Analyze the Measurements

Useful measurements include:

- Minimum latency.
- Maximum latency.
- Average latency.
- Median latency.

The average can be calculated as:

\[
\bar{x} = \frac{\sum_{i=1}^{n}x_i}{n}
\]

The median is the middle value after sorting the observations.

For an even number of observations, it is the average of the two middle values.

### Why Median Matters

A small number of unusually slow requests can significantly affect the average.

The median helps describe the typical observation without being as sensitive to extreme values.

For meaningful comparisons, use similar sample sizes and consistent measurement conditions.

---

## 11. Stage 5 — Understand Resource Impact

Request impact is not determined by request rate alone.

Different endpoints can have different processing costs.

Consider these hypothetical examples:

| Endpoint | Possible Processing Cost |
|---|---|
| `/robots.txt` | Low |
| `/assets/logo.png` | Low |
| `/search` | Depends on query processing |
| `/api/users` | Depends on data retrieval |
| `/reports/generate` | Potentially high |

The table describes possible differences, not measured properties of the academy's local server.

### Factors Affecting Application Load

- Database query complexity.
- Response size.
- Application logic.
- Authentication and authorization checks.
- Cache availability.
- Network latency.
- Number of concurrent requests.
- Upstream service dependencies.

A high request rate against a lightweight static endpoint may have a different impact from the same rate against an expensive reporting endpoint.

### Important

Do not use FFUF to stress-test an application unless the engagement explicitly authorizes performance or load testing.

This academy lab is about understanding and controlling operational impact, not conducting an uncontrolled load test.

---

## 12. Stage 6 — Understand Rate-Limit Headers

Some applications expose rate-limit information through HTTP headers.

Examples of possible headers include:

```http
Retry-After: 30
```

Some implementations may also provide headers describing:

- The configured request limit.
- Remaining request capacity.
- The time until a limit resets.

Header names and formats are implementation-dependent.

Do not assume that every application exposes rate-limit metadata.

### Inspect Response Headers

Use:

```bash
curl -I http://127.0.0.1:8000/api/status
```

The command requests response headers.

For a full request and response exchange:

```bash
curl -i http://127.0.0.1:8000/api/status
```

Review the returned headers if they are available.

Do not assume that the local training application implements a rate limiter or returns rate-limit headers.

---

## 13. Stage 7 — Interpret Unexpected Responses

A change in response behavior does not always mean that rate limiting has occurred.

Consider these possible causes:

| Observation | Possible Explanation |
|---|---|
| HTTP 429 | Rate limiting |
| HTTP 403 | Access policy or authorization restriction |
| HTTP 503 | Service unavailable |
| HTTP 502 | Upstream communication failure |
| Increased latency | Application or network delay |
| Connection timeout | Network or service responsiveness problem |
| Connection reset | Connection terminated by an intermediary or server |

### Investigation Process

When an unexpected response occurs:

1. Record the timestamp.
2. Preserve the exact response.
3. Compare it with the baseline.
4. Inspect relevant server logs if authorized.
5. Check whether the response is consistent.
6. Determine whether the behavior is documented.
7. Stop or reduce traffic if the target shows signs of degradation.

Do not continue increasing request volume to force a particular response.

---

## 14. Stage 8 — Define a Conservative Scanning Policy

A responsible assessment should define request constraints before scanning.

Example policy:

```text
Target:
Authorized local training application

Allowed Methods:
GET

Request Rate:
Maximum 5 requests per second

Concurrency:
Maximum 5 threads

Wordlist:
Predefined academy wordlist

Destructive Testing:
Not permitted

Load Testing:
Not permitted

Stop Conditions:
Unexpected service degradation
Repeated infrastructure errors
Owner request to stop
Scope changes
```

This is an example policy for a controlled training exercise.

Actual limits must come from the engagement authorization.

### Stop Conditions

Stop the scan if:

- The application becomes unresponsive.
- Response latency increases unexpectedly.
- Server errors appear repeatedly.
- A monitoring or infrastructure alert indicates impact.
- The system owner requests that testing stop.
- The target is found to be outside the authorized scope.

Operational safety takes priority over completing a scan.

---

## 15. Stage 9 — Document Request Impact

Create:

```text
results/lab45/request-impact-report.md
```

Suggested template:

```markdown
# Request Impact Report

## Assessment Information

- Assessment ID:
- Target:
- Operator:
- Date:
- Authorization Reference:

## Scan Configuration

- FFUF Version:
- Wordlist:
- Request Rate:
- Thread Count:
- HTTP Method:
- Start Time:
- End Time:

## Baseline

- Baseline Request Count:
- Baseline Response Times:
- Baseline Status Codes:

## Scan Observations

- Actual Scan Duration:
- Observed Response Times:
- Status Code Distribution:
- Rate-Limit Indicators:
- Server Errors:
- Monitoring Events:

## Operational Impact

- Observed Degradation:
- Application Availability:
- Infrastructure Warnings:
- Stop Conditions Triggered:

## Limitations

## Conclusion
```

### Evidence-Based Reporting

Distinguish between:

**Measured facts**

Information directly observed during the experiment.

**Interpretations**

Possible explanations supported by the observations.

**Unknowns**

Information that could not be verified.

For example:

> The scan received multiple HTTP 429 responses during the recorded execution window.

This is a factual observation if supported by the captured responses.

A separate interpretation might be:

> The responses are consistent with a rate-limiting policy.

Do not claim to know the exact rate-limiting algorithm unless it has been established.

---

## 16. Practical Exercises

### Exercise 1 — Request Rate Calculation

Calculate the average request rate.

Scenario:

```text
Total Requests: 120
Elapsed Time: 30 seconds
```

Use:

\[
R = \frac{N}{T}
\]

Explain what the result means.

### Exercise 2 — Baseline Measurement

Measure the response time of:

```text
http://127.0.0.1:8000/
```

Tasks:

- Send five requests.
- Record each response time.
- Calculate the average.
- Calculate the median.
- Record the status codes.

### Exercise 3 — Low-Rate FFUF Scan

Run:

```bash
ffuf \
  -w wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -rate 2 \
  -t 2 \
  -o results/lab45/exercise3.json \
  -of json
```

Tasks:

- Record the execution time.
- Record the result count.
- Preserve the output.
- Document any errors.

### Exercise 4 — Configuration Comparison

Compare the two controlled configurations from Stage 3.

Tasks:

- Compare total duration.
- Compare response behavior.
- Compare result consistency.
- Explain why higher concurrency does not guarantee a proportional increase in throughput.

### Exercise 5 — Rate-Limiting Analysis

Study these hypothetical responses:

```http
HTTP/1.1 200 OK
```

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

```http
HTTP/1.1 503 Service Unavailable
```

Tasks:

- Explain the meaning of each response.
- Identify which response directly indicates rate limiting.
- Explain why a 503 response needs additional investigation.

### Exercise 6 — Latency Analysis

Collect ten response-time measurements.

Tasks:

- Record the measurements.
- Calculate the minimum.
- Calculate the maximum.
- Calculate the average.
- Calculate the median.
- Explain why a single slow request is not enough to prove application degradation.

### Exercise 7 — Final Request Impact Report

Create:

```text
results/lab45/request-impact-report.md
```

Include:

- Scan configuration.
- Baseline measurements.
- Actual execution duration.
- Response behavior.
- Rate-limit observations.
- Server-side observations if available.
- Operational impact.
- Limitations.
- Conclusion.

---

## 17. Common Mistakes

### 17.1 Increasing Threads Without Understanding the Impact

More threads do not automatically produce better results.

**Better approach:** Select concurrency based on the target's capacity and assessment constraints.

### 17.2 Treating `-rate` and `-t` as the Same Setting

One controls request frequency; the other controls concurrency.

**Better approach:** Understand both independently.

### 17.3 Assuming Every 429 Response Has the Same Meaning

Rate-limit implementations may have different policies and scopes.

**Better approach:** Review the response headers and application documentation.

### 17.4 Treating Every 503 Response as Rate Limiting

A 503 may result from many different infrastructure problems.

**Better approach:** Inspect relevant server-side evidence.

### 17.5 Ignoring Latency

A scan may produce successful responses while application response times increase.

**Better approach:** Compare response-time observations with a baseline.

### 17.6 Assuming All Endpoints Have Equal Processing Cost

Different application functions consume different resources.

**Better approach:** Evaluate endpoint behavior and authorization constraints.

### 17.7 Continuing After Unexpected Degradation

Continuing can make the situation worse.

**Better approach:** Stop the scan and coordinate with the system owner.

### 17.8 Reporting Assumptions as Measured Results

Example values are not actual observations.

**Better approach:** Clearly distinguish measurements, interpretations, and unknowns.

---

## 18. Knowledge Check

1. What is request rate?
2. How is average request rate calculated?
3. What is concurrency?
4. What is the difference between request rate and concurrency?
5. What does FFUF's `-rate` option control?
6. What does FFUF's `-t` option control?
7. What is HTTP 429?
8. What is the purpose of the `Retry-After` header?
9. How does a fixed-window rate limiter work?
10. What is the main concept behind a sliding-window limiter?
11. What is a token bucket?
12. What is a leaky bucket?
13. Why does request count alone not determine application impact?
14. Why should baseline response times be measured?
15. Why might higher concurrency fail to improve throughput proportionally?
16. What are possible causes of HTTP 503?
17. When should a scan be stopped?
18. Why should measured results be separated from interpretations?
19. Why is uncontrolled load testing different from ordinary fuzzing?
20. What information belongs in a request impact report?

---

## 19. Completion Checklist

- [ ] Understand request rate.
- [ ] Understand concurrency.
- [ ] Distinguish latency from throughput.
- [ ] Calculate average request rate.
- [ ] Configure FFUF with `-rate`.
- [ ] Configure FFUF with `-t`.
- [ ] Establish a response-time baseline.
- [ ] Run a controlled low-rate scan.
- [ ] Compare conservative configurations.
- [ ] Understand HTTP 429.
- [ ] Recognize common rate-limiting headers.
- [ ] Understand fixed-window and sliding-window approaches.
- [ ] Understand token-bucket and leaky-bucket approaches.
- [ ] Identify potential application degradation.
- [ ] Define scan stop conditions.
- [ ] Document actual observations.
- [ ] Complete the request impact report.

---

## 20. Related Labs

| Lab | Topic |
|---|---|
| Lab 28 | Web Application Assessment |
| Lab 35 | Complete Web Assessment |
| Lab 43 | FFUF Logging and Auditing |
| Lab 44 | Web Server Monitoring and Detection |
| Lab 46 | Responsible Fuzzing |
| Lab 51 | Automated Reporting |

---

## 21. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [MDN — HTTP 429 Too Many Requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/429)
- [MDN — Retry-After](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Retry-After)
- [RFC 6585 — Additional HTTP Status Codes](https://www.rfc-editor.org/rfc/rfc6585)
- [OWASP Denial of Service Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Denial_of_Service_Cheat_Sheet.html)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  Lab 45 — Rate Limiting and Request Impact<br>
  <em>Learn. Practice. Analyze. Improve.</em>
</p>