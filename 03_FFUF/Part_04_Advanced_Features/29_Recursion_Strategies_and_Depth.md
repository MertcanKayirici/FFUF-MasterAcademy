# 29 - Recursion Strategies and Depth

> **FFUF Master Academy — Part 04: Advanced Features**

## 1. Introduction

Recursive fuzzing allows FFUF to discover directories and automatically continue fuzzing inside them.

However, enabling recursion is only the beginning.

A successful recursive workflow requires understanding three important concepts:

1. **Recursion strategy:** Determines which discovered responses qualify for recursive scanning.
2. **Recursion depth:** Determines how deeply FFUF can explore the directory tree.
3. **Execution management:** Controls the number of recursive jobs, request volume, and total runtime.

Choosing the wrong strategy can produce unnecessary jobs or miss directories that do not behave like conventional web directories.

Choosing an inappropriate depth can either limit discovery too early or generate excessive requests.

This lesson examines these decisions in detail and develops a structured approach to recursive fuzzing.

All practical examples use local lab environments or systems explicitly authorized for testing.

## 2. Understanding Recursion Strategy

FFUF provides two recursion strategies:

- `default`
- `greedy`

They are controlled through:

```bash
-recursion-strategy
```

The selected strategy determines which discovered matches are considered candidates for recursive execution.

### 2.1 Default Strategy

The default strategy uses redirect-based directory detection.

It looks for a response indicating that a path redirects to the same path with a trailing slash.

Consider:

```text
/admin
```

The server responds:

```http
HTTP/1.1 301 Moved Permanently
Location: /admin/
```

This behavior suggests that `/admin/` is a directory.

FFUF can create a new recursive job:

```text
http://127.0.0.1:8000/admin/FUZZ
```

Example:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy default
```

The default strategy is suitable for applications that expose directories through conventional trailing-slash redirects.

### 2.2 Greedy Strategy

The greedy strategy recursively processes every match.

It does not require the application to provide a directory-style redirect.

Consider these results:

```text
/admin       [Status: 200]
/dashboard   [Status: 200]
/api         [Status: 200]
/settings    [Status: 200]
```

With greedy recursion, FFUF can create jobs for these matches by appending `/FUZZ`.

For example:

```text
/admin/FUZZ
/dashboard/FUZZ
/api/FUZZ
/settings/FUZZ
```

Example:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy greedy
```

This approach can be useful when the application does not use conventional directory redirects.

However, it can also generate many unnecessary recursive jobs.

### 2.3 Strategy Comparison

| Characteristic | Default | Greedy |
|---|---|---|
| Detection approach | Redirect-based | Every match |
| Requires directory-style redirect | Yes | No |
| Recursive job creation | More selective | More aggressive |
| Potential request volume | Lower | Higher |
| Suitable for conventional directories | Yes | Yes |
| Suitable for non-redirecting matches | Limited | Yes |

### 2.4 Strategy Selection

Use the default strategy when:

- The application uses conventional directory redirects.
- You want to keep the recursive job queue relatively small.
- Your primary objective is directory discovery.

Consider greedy when:

- The application returns successful responses without trailing-slash redirects.
- You want to explore every matched path recursively.
- You have a controlled request budget and can manage additional jobs.

Neither strategy guarantees that every discovered path represents a real directory.

A response match is a candidate for further investigation, not proof of resource existence.

## 3. Understanding Directory Detection

Before selecting a strategy, understand how the application handles directory paths.

Different applications can respond differently to the same URL structure.

### 3.1 Conventional Directory Redirect

Request:

```http
GET /admin HTTP/1.1
Host: localhost
```

Response:

```http
HTTP/1.1 301 Moved Permanently
Location: /admin/
```

The server redirects the request to the trailing-slash version.

This is the behavior that the default recursion strategy uses to identify directory candidates.

### 3.2 Direct Directory Response

Request:

```http
GET /admin/ HTTP/1.1
Host: localhost
```

Response:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

The application serves the directory directly.

This response alone does not demonstrate the redirect behavior required by the default strategy.

Greedy recursion can be useful in this situation if the response qualifies as a match.

### 3.3 Generic Application Response

Request:

```http
GET /random-path HTTP/1.1
Host: localhost
```

Response:

```http
HTTP/1.1 200 OK
Content-Type: text/html

Welcome to the application.
```

The application returns a generic response even though the requested path may not exist.

Greedy recursion may create additional jobs for such matches.

This is one reason why response filtering and manual verification are important.

### 3.4 Understanding the Difference

| Application behavior | Default | Greedy |
|---|---|---|
| Redirects `/admin` to `/admin/` | Recursive candidate | Recursive candidate |
| Returns 200 for `/admin` | Not selected through redirect detection | Recursive candidate |
| Returns generic 200 for invalid paths | Not selected through redirect detection | May become a recursive candidate |
| Returns 404 for invalid paths | Depends on matching and redirect behavior | Only if the response qualifies as a match |

The selected matchers and filters also influence which responses are considered matches.

## 4. Understanding Recursion Depth

Recursion depth determines how many levels FFUF can explore below the initial URL.

The relevant option is:

```bash
-recursion-depth
```

Its default value is:

```text
0
```

A depth of `0` means unlimited recursion depth.

### 4.1 Directory Tree Example

Consider this application structure:

```text
/
└── admin/
    ├── dashboard/
    │   ├── reports/
    │   │   └── monthly/
    │   └── users/
    └── settings/
```

The hierarchy can be represented as:

| Depth | Path |
|---:|---|
| 0 | `/` |
| 1 | `/admin/` |
| 2 | `/admin/dashboard/` |
| 3 | `/admin/dashboard/reports/` |
| 4 | `/admin/dashboard/reports/monthly/` |

The initial job is depth zero.

Each additional recursive directory increases the depth.

### 4.2 Depth One

Command:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 1
```

The scan can explore:

```text
/
└── admin/
```

It does not continue into another recursive level below `/admin/`.

### 4.3 Depth Two

Command:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2
```

The scan can explore:

```text
/
└── admin/
    └── dashboard/
```

### 4.4 Unlimited Depth

Command:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 0
```

FFUF continues creating recursive jobs without a configured depth boundary.

Execution still depends on whether additional qualifying matches are discovered and whether other execution limits are reached.

### 4.5 Depth Comparison

| Configuration | Maximum recursive levels |
|---|---:|
| `-recursion-depth 1` | 1 |
| `-recursion-depth 2` | 2 |
| `-recursion-depth 3` | 3 |
| `-recursion-depth 5` | 5 |
| `-recursion-depth 0` | Unlimited |

## 5. Choosing an Appropriate Depth

There is no universally correct recursion depth.

The appropriate value depends on the application structure and the testing objective.

### 5.1 Shallow Applications

Some applications have a relatively flat structure:

```text
/
├── admin/
├── api/
├── assets/
└── uploads/
```

A depth of one may be sufficient for an initial discovery operation.

### 5.2 Moderately Nested Applications

Other applications contain multiple levels:

```text
/
├── admin/
│   ├── dashboard/
│   └── users/
├── api/
│   ├── v1/
│   └── v2/
└── uploads/
    ├── images/
    └── documents/
```

A depth of two may provide a useful starting point.

### 5.3 Deeply Nested Applications

Some applications contain complex directory structures:

```text
/
└── application/
    └── modules/
        └── reporting/
            └── exports/
                └── archive/
```

Deeper recursion may be necessary.

However, a larger depth also increases the potential number of jobs.

### 5.4 Practical Depth Selection

| Testing objective | Suggested starting depth |
|---|---:|
| Initial directory discovery | 1 |
| Exploring common nested directories | 2 |
| Exploring moderately complex structures | 3 |
| Deep application exploration | 4–5 |
| Unknown structure with controlled execution | 0, with appropriate limits |

These are planning suggestions, not mandatory FFUF settings.

## 6. How Recursion Strategy and Depth Work Together

The recursion strategy and depth are independent settings that influence the same execution process.

- Strategy determines which matches can generate recursive jobs.
- Depth determines how far those jobs can continue.

### 6.1 Default Strategy with Depth Two

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy default \
  -recursion-depth 2
```

This configuration:

1. Uses redirect-based directory detection.
2. Creates jobs for qualifying directory redirects.
3. Allows up to two recursive levels.
4. Stops creating deeper jobs when the limit is reached.

### 6.2 Greedy Strategy with Depth Two

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy greedy \
  -recursion-depth 2
```

This configuration:

1. Considers every match for recursive execution.
2. Creates additional jobs for qualifying matches.
3. Allows up to two recursive levels.
4. Stops creating deeper jobs after the configured limit.

### 6.3 Comparing Both Configurations

| Property | Default + Depth 2 | Greedy + Depth 2 |
|---|---|---|
| Directory detection | Redirect-based | Every match |
| Maximum depth | 2 | 2 |
| Job creation | Selective | Aggressive |
| Potential request volume | Lower | Higher |
| False-positive job risk | Lower | Higher |

The depth limit does not make greedy equivalent to default.

Greedy can still create substantially more jobs within the same depth boundary.

## 7. Estimating Recursive Request Volume

Recursive fuzzing can multiply the number of requests.

The total request volume depends on:

- Wordlist size.
- Number of recursive jobs.
- Selected strategy.
- Recursion depth.
- Number of qualifying matches.

### 7.1 Basic Calculation

Suppose:

- Wordlist size: 500 entries.
- Initial job: 1.
- First level: 4 recursive jobs.
- Second level: 8 recursive jobs.

The simplified request calculation is:

| Level | Jobs | Requests per job | Total |
|---|---:|---:|---:|
| Initial | 1 | 500 | 500 |
| Level 1 | 4 | 500 | 2,000 |
| Level 2 | 8 | 500 | 4,000 |
| **Total** | **13** | | **6,500** |

This is an illustrative model assuming every listed job completes the entire wordlist.

Actual execution may differ due to time limits, errors, interruptions, filtering, and other conditions.

### 7.2 Why Greedy Can Increase Request Volume

Suppose the initial scan discovers:

```text
/admin
/dashboard
/api
/settings
/profile
/reports
```

With greedy recursion, every match can become a recursive candidate.

If each new job discovers more matches, the number of jobs can grow rapidly.

This is why strategy selection should happen before increasing the recursion depth.

### 7.3 Planning Before Execution

Before starting a recursive operation, estimate:

1. The wordlist size.
2. The expected number of recursive directories.
3. The maximum depth.
4. The expected request volume.
5. The acceptable execution time.

Use a smaller wordlist during initial testing.

## 8. Managing the Recursive Job Queue

Every recursive directory that FFUF processes becomes a job.

The interactive console provides commands for inspecting and controlling the queue.

### 8.1 Displaying Queued Jobs

```text
queueshow
```

This displays the jobs waiting to be processed.

Example conceptual queue:

```text
Job 1: /admin/FUZZ
Job 2: /api/FUZZ
Job 3: /uploads/FUZZ
Job 4: /dashboard/FUZZ
```

### 8.2 Removing a Job

```text
queuedel
```

This removes a queued job that you do not want to process.

### 8.3 Skipping a Job

```text
queueskip
```

This skips the current job and moves execution to the next queued job.

### 8.4 When Queue Management Is Useful

Queue management is especially useful when:

- Greedy recursion creates too many jobs.
- Some discovered paths are not relevant to the testing objective.
- You want to control the remaining scan scope.
- You need to prioritize particular directories.

Queue management does not replace choosing an appropriate recursion strategy and depth before execution.

## 9. Controlling Execution Time

Recursive jobs can take longer than expected.

FFUF provides two important time-limit options.

### 9.1 Maximum Total Runtime

```bash
-maxtime 300
```

This limits the complete FFUF execution to 300 seconds.

Example:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -maxtime 300
```

When the total limit is reached, the complete operation stops, including queued jobs.

### 9.2 Maximum Runtime Per Job

```bash
-maxtime-job 60
```

This limits an individual job to 60 seconds.

Example:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -maxtime-job 60
```

When a job reaches its time limit, FFUF abandons that job and can continue with the next queued job.

### 9.3 Combining Both Limits

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -maxtime 300 \
  -maxtime-job 60
```

This configuration provides two boundaries:

- Maximum total execution: 300 seconds.
- Maximum execution per job: 60 seconds.

The total limit takes precedence over continuing additional queued jobs once the overall runtime is exhausted.

## 10. Recursive Fuzzing and Filtering

Filtering is important when recursive scans encounter applications that return generic responses.

For example:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -ac
```

This combines recursion with automatic calibration.

You can also use manual filters:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2 \
  -fc 404
```

The matcher and filter configuration affects which responses are considered matches.

Remember:

- Matchers determine which responses qualify as results.
- Filters exclude responses.
- Recursion strategy determines which matches become recursive candidates.

Filtering improves result quality, but it does not prove that a discovered path is a valid resource.

## 11. Common Configuration Patterns

### 11.1 Conservative Directory Discovery

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy default \
  -recursion-depth 2
```

Use this when the application follows conventional directory redirect behavior.

### 11.2 Aggressive Discovery with a Depth Boundary

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy greedy \
  -recursion-depth 2
```

Use this when the application has non-standard directory behavior and you need to explore all matched paths.

### 11.3 Controlled Runtime

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy default \
  -recursion-depth 3 \
  -maxtime 300 \
  -maxtime-job 60
```

Use this when you want to control both depth and execution time.

### 11.4 Recursive Discovery with Calibration

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy default \
  -recursion-depth 2 \
  -ac
```

Use this when the application returns generic responses for nonexistent resources.

## 12. Troubleshooting Recursive Fuzzing

### Problem 1 — No Recursive Jobs Are Created

Possible causes:

- The application does not use directory-style redirects.
- No responses qualify as matches.
- The selected matcher excludes relevant responses.
- The recursion depth has already been reached.

Possible approach:

- Inspect the raw HTTP responses.
- Verify the redirect behavior.
- Test greedy recursion in a controlled environment.

### Problem 2 — Too Many Recursive Jobs

Possible causes:

- Greedy recursion is enabled.
- The application returns generic successful responses.
- Filters are not configured appropriately.
- The wordlist is too broad.

Possible approach:

- Use the default strategy.
- Review matchers and filters.
- Reduce the wordlist.
- Set a smaller recursion depth.

### Problem 3 — Scan Stops Too Early

Possible causes:

- The configured depth is too low.
- The total time limit is too restrictive.
- Individual jobs reach their time limits.

Possible approach:

- Review the execution output.
- Increase the depth only when justified.
- Reassess time limits.

### Problem 4 — Deep Directories Are Not Discovered

Possible causes:

- The application does not expose conventional directory redirects.
- The selected strategy is too restrictive for its routing behavior.
- The required parent directory was not discovered.

Possible approach:

- Inspect the parent directory response.
- Consider greedy recursion.
- Verify that the path is actually accessible.

### Problem 5 — Results Contain Many False Positives

Possible causes:

- Generic HTTP 200 responses.
- Wildcard routing.
- Dynamic error pages.
- Overly broad greedy recursion.

Possible approach:

- Establish a baseline.
- Use autocalibration where appropriate.
- Apply carefully selected filters.
- Verify interesting paths manually.

## 13. Practical Lab

This lab compares recursion strategies and depth configurations using a local application.

Example target:

```text
http://127.0.0.1:8000/FUZZ
```

Example directory structure:

```text
/
├── admin/
│   ├── dashboard/
│   │   └── reports/
│   ├── users/
│   └── settings/
├── api/
│   ├── v1/
│   └── v2/
└── uploads/
    ├── images/
    └── documents/
```

Create `paths.txt`:

```text
admin
dashboard
reports
users
settings
api
v1
v2
uploads
images
documents
profile
```

### Task 1 — Baseline Discovery

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Record:

- Discovered paths.
- HTTP status codes.
- Redirect behavior.
- Response characteristics.

### Task 2 — Default Strategy

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy default \
  -recursion-depth 2
```

Questions:

1. Which paths generated recursive jobs?
2. Did the application use trailing-slash redirects?
3. How many recursive levels were explored?

### Task 3 — Greedy Strategy

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy greedy \
  -recursion-depth 2
```

Questions:

1. How did the job count change?
2. Were non-directory matches also considered?
3. Did the request volume increase?

### Task 4 — Compare Depth One and Two

Run both configurations:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 1
```

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 2
```

Questions:

1. Which additional paths appeared at depth two?
2. How many more jobs were created?
3. Was the additional request volume justified?

### Task 5 — Explore Unlimited Depth

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-depth 0 \
  -maxtime 180
```

Questions:

1. What does depth zero represent?
2. Did the time limit stop the complete operation?
3. Why should unlimited recursion be used carefully?

### Task 6 — Combine Strategy and Time Limits

Run:

```bash
ffuf \
  -w paths.txt \
  -u http://127.0.0.1:8000/FUZZ \
  -recursion \
  -recursion-strategy greedy \
  -recursion-depth 2 \
  -maxtime 180 \
  -maxtime-job 45
```

Questions:

1. What does each limit control?
2. What happens when an individual job reaches its limit?
3. What happens when the overall time limit is reached?

### Task 7 — Compare Request Volume

Create a comparison table:

| Configuration | Recursive Jobs | Total Requests | Runtime |
|---|---:|---:|---:|
| Default, depth 1 | | | |
| Default, depth 2 | | | |
| Greedy, depth 1 | | | |
| Greedy, depth 2 | | | |

Use actual observations from your lab.

### Task 8 — Inspect Queue Management

During an interactive scan, explore:

```text
queueshow
```

```text
queuedel
```

```text
queueskip
```

Document how queue management changes the remaining execution.

### Task 9 — Design a Recursive Strategy

Based on your observations, select an appropriate configuration for the lab.

Explain:

- Why you selected default or greedy.
- Why you selected the chosen depth.
- How you controlled request volume.
- How you handled generic responses.
- How you verified discovered directories.

### Task 10 — Write a Technical Report

Include:

- Lab target.
- Initial discovery results.
- Strategy comparison.
- Depth comparison.
- Recursive job counts.
- Request-volume observations.
- Runtime observations.
- Queue-management observations.
- False-positive analysis.
- Final configuration and rationale.

Perform all tests within the authorized lab environment.

## 14. Key Takeaways

- FFUF supports two recursion strategies: `default` and `greedy`.
- The default strategy uses redirect-based directory detection.
- Greedy recursion considers every match.
- Greedy can create significantly more recursive jobs.
- `-recursion-depth` controls maximum recursive depth.
- A depth of `0` means unlimited recursion.
- Strategy and depth control different aspects of recursive execution.
- The same depth can produce very different request volumes depending on the strategy.
- Recursive jobs are managed through an internal queue.
- `queueshow`, `queuedel`, and `queueskip` provide queue-management capabilities.
- `-maxtime` limits the complete operation.
- `-maxtime-job` limits individual jobs.
- Matchers and filters influence which responses qualify for further processing.
- Autocalibration can help reduce generic responses.
- Every interesting result should be verified manually.

## 15. Next Lesson

The next lesson explores:

**30 - Encoders and Encoding Chains**

Topics will include:

- Understanding input encoding.
- URL encoding.
- Base64 encoding.
- Multiple encoders.
- Encoder chaining.
- Encoding behavior during payload injection.
- Practical encoder configuration.

## References

- [FFUF Official Wiki — Recursion](https://github.com/ffuf/ffuf/wiki/Recursion)
- [FFUF Official Wiki — CLI Flags](https://github.com/ffuf/ffuf/wiki/CLI-flags)
- [FFUF Official Wiki — Performance and Rate](https://github.com/ffuf/ffuf/wiki/Performance-and-rate)
- [FFUF Official GitHub Repository](https://github.com/ffuf/ffuf)

---

<p align="center">
  <strong>FFUF MASTER ACADEMY</strong><br>
  Learn • Discover • Analyze • Improve
</p>