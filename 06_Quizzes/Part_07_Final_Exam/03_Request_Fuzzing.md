# Final Exam — Section 03: Request Fuzzing

## FFUF Master Academy

**Exam Section:** 03 — Request Fuzzing  
**Topic:** HTTP Request Fuzzing  
**Difficulty:** Intermediate to Advanced  
**Question Count:** 20  
**Assessment Type:** Multiple Choice, True / False, and Practical Scenarios

---

## Section 1 — Multiple Choice

**Instructions:** Select the single best answer for each question.

### Question 1

What is the primary purpose of request fuzzing?

A. To automatically modify the target application's source code.

B. To test how an application responds to different input values placed in HTTP requests.

C. To replace the HTTP protocol with a custom protocol.

D. To automatically obtain administrative privileges.

### Question 2

Which FFUF option specifies the HTTP method?

A. `-X`

B. `-H`

C. `-d`

D. `-e`

### Question 3

Which command correctly fuzzes a GET parameter named `id`?

A.

```bash
ffuf -w ids.txt -u "http://127.0.0.1:8000/api/users?id=FUZZ"
```

B.

```bash
ffuf -w ids.txt -u "http://127.0.0.1:8000/api/users" -X FUZZ
```

C.

```bash
ffuf -w ids.txt -H "id: FUZZ" -u http://127.0.0.1:8000/api/users
```

D.

```bash
ffuf -w ids.txt -e id -u http://127.0.0.1:8000/api/users
```

### Question 4

Which option supplies data in the HTTP request body?

A. `-H`

B. `-d`

C. `-mc`

D. `-w`

### Question 5

Why might a POST request require a `Content-Type` header?

A. It tells the server how the request body is encoded or formatted.

B. It changes the destination IP address.

C. It automatically enables authentication.

D. It defines the HTTP response status code.

### Question 6

Which command correctly specifies a custom HTTP header?

A.

```bash
-H "User-Agent: Example"
```

B.

```bash
-d "User-Agent: Example"
```

C.

```bash
-w "User-Agent: Example"
```

D.

```bash
-fc "User-Agent: Example"
```

### Question 7

What is the purpose of fuzzing an HTTP header value?

A. To test how the application behaves when a selected header contains different values.

B. To change the operating system of the target server.

C. To remove all HTTP response headers.

D. To bypass every network security control.

### Question 8

Which statement about cookies is correct?

A. Cookies are always transmitted in the HTTP request body.

B. Cookies can be supplied through the HTTP `Cookie` header.

C. Cookies cannot contain session-related information.

D. FFUF cannot send custom HTTP headers.

### Question 9

Consider this command:

```bash
ffuf -w values.txt \
  -u http://127.0.0.1:8000/api/users \
  -H "X-Test: FUZZ"
```

What is being fuzzed?

A. The destination hostname.

B. The value of the `X-Test` HTTP header.

C. The HTTP response body.

D. The server's listening port.

### Question 10

What does the Clusterbomb strategy do when multiple wordlists are used?

A. It tests corresponding entries only.

B. It tests combinations of entries from the supplied wordlists.

C. It disables all wordlists except the first one.

D. It randomly selects one wordlist for each request.

### Question 11

What does the Pitchfork strategy do when multiple wordlists are used?

A. It combines every possible value from every wordlist.

B. It tests corresponding entries from the supplied wordlists together.

C. It ignores the second wordlist.

D. It automatically discovers additional wordlists.

### Question 12

A tester supplies two wordlists containing 10 and 20 entries respectively and uses Clusterbomb.

How many combinations are generated before accounting for other execution conditions?

A. 10

B. 20

C. 30

D. 200

### Question 13

Why is it important to establish a baseline before request fuzzing?

A. To understand normal application behavior and distinguish unusual responses.

B. To guarantee that every input value is accepted.

C. To automatically identify the application's database schema.

D. To prevent the server from returning HTTP errors.

### Question 14

Why might a fuzzed POST request return HTTP 400?

A. The request may contain malformed data or fail the application's input validation.

B. The server always returns 400 when a POST request succeeds.

C. The response proves that the target is vulnerable.

D. The request was necessarily sent using the wrong IP address.

### Question 15

Which approach is most appropriate when fuzzing authentication-related request inputs?

A. Attempt unrestricted credential guessing against any reachable service.

B. Use only explicitly authorized test accounts and controlled test cases, respecting the assessment scope.

C. Ignore rate limits because authentication testing requires speed.

D. Assume that every HTTP 401 response reveals a valid account.

---

## Section 2 — True or False

**Instructions:** Mark each statement as True or False.

### Question 16

FFUF can fuzz values inside GET query parameters.

- True
- False

### Question 17

The `-d` option can be used to provide request body data.

- True
- False

### Question 18

The `Content-Type` header can be important when submitting structured request bodies.

- True
- False

### Question 19

Clusterbomb and Pitchfork always generate the same combinations when multiple wordlists are supplied.

- True
- False

### Question 20

A different HTTP response from a fuzzed request automatically proves that the supplied input exposed a vulnerability.

- True
- False

---

## Section 3 — Practical Scenarios

**Instructions:** Provide complete commands and explain the purpose of the relevant request components. All exercises must remain within the explicitly authorized local training environment.

### Question 21 — GET Parameter Fuzzing

You are testing an authorized local API endpoint.

Target:

```text
http://127.0.0.1:8000/api/users
```

Wordlist:

```text
ids.txt
```

You want to test different values for the `id` query parameter.

**Tasks:**

1. Write a complete FFUF command.
2. Explain where the `FUZZ` keyword is placed.
3. Explain how the wordlist values are inserted into the query parameter.
4. Describe which response characteristics you would examine.
5. Explain why a different response does not automatically establish a security vulnerability.

### Question 22 — POST Body Fuzzing

An authorized local training endpoint accepts a POST request containing a username field.

Target:

```text
http://127.0.0.1:8000/login
```

Wordlist:

```text
usernames.txt
```

Expected request body format:

```text
username=VALUE
```

**Tasks:**

1. Write a complete FFUF command that fuzzes the username field.
2. Explain the purpose of `-X POST`.
3. Explain the purpose of `-d`.
4. Explain why the `Content-Type` header is included.
5. Describe how you would compare responses without assuming that a different response means successful authentication.

### Question 23 — HTTP Header Fuzzing

You are testing an authorized local endpoint that accepts a custom HTTP header.

Target:

```text
http://127.0.0.1:8000/api/status
```

Wordlist:

```text
header-values.txt
```

Header:

```text
X-Test
```

**Tasks:**

1. Write a complete FFUF command that fuzzes the `X-Test` header value.
2. Explain the purpose of `-H`.
3. Explain how `FUZZ` is replaced.
4. Describe how you would identify meaningful response differences.
5. Explain why the application must be known to process the tested header before conclusions are drawn.

### Question 24 — Multiple Wordlists

You are testing a local application with two input fields:

```text
username
role
```

Available wordlists:

```text
usernames.txt
roles.txt
```

**Tasks:**

1. Explain how Clusterbomb combines two wordlists.
2. Explain how Pitchfork combines two wordlists.
3. If the first wordlist has 5 entries and the second has 8 entries, calculate the number of Clusterbomb combinations.
4. Explain how many paired requests Pitchfork can generate when the wordlists have different lengths.
5. Write a basic FFUF command using the Clusterbomb strategy.
6. Explain why the strategy should be selected according to the testing objective.

### Question 25 — Complete Request Fuzzing Assessment

You are conducting an authorized request-fuzzing exercise against a local training application.

The assessment includes:

- A GET query parameter.
- A POST request body.
- A custom HTTP header.
- A baseline request.
- Response comparison.
- Controlled execution.
- Result documentation.

**Tasks:**

1. Explain how you would identify the correct request format before fuzzing.
2. Describe how you would establish a baseline for each request type.
3. Write a basic GET parameter fuzzing command.
4. Write a basic POST body fuzzing command.
5. Write a basic HTTP header fuzzing command.
6. Explain how you would compare response status, size, and content.
7. Describe how you would investigate unexpected responses.
8. Explain why authentication, authorization, and business-logic conclusions require separate verification.
9. Describe how you would document the results.

---

## Assessment Notes

- Select only one answer for each multiple-choice question.
- Answer every True / False question.
- Practical answers must include commands and technical reasoning.
- Explain the role of HTTP methods, headers, query parameters, and request bodies.
- Demonstrate a clear understanding of Clusterbomb and Pitchfork.
- Use controlled test inputs and an explicitly authorized target.
- Do not interpret a response difference as proof of a vulnerability without additional verification.

**End of Final Exam — Section 03: Request Fuzzing**