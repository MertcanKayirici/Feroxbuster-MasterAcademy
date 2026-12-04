
# 02 — Scanning Engine

## Introduction

The scanning engine is one of the central parts of Feroxbuster's web content discovery workflow.

It coordinates the process of turning candidate paths into HTTP requests, processing responses, and identifying potentially interesting resources.

Understanding the scanning engine helps explain why Feroxbuster behaves differently depending on wordlists, concurrency settings, recursion options, filters, and target responses.

In this lesson, we will examine the scanning workflow in greater technical detail.

> **Note:** This lesson explains the scanning engine conceptually. Implementation-specific claims should be verified against the corresponding Feroxbuster source code version.

---

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain the purpose of the scanning engine.
- Understand how candidate paths enter the scanning workflow.
- Describe request generation and execution.
- Understand concurrent request processing.
- Explain how responses are evaluated.
- Identify factors that influence scanning performance.
- Interpret scanning behavior through practical experiments.

---

## 1. What Is the Scanning Engine?

The scanning engine is the logical mechanism responsible for coordinating content discovery operations.

Its responsibilities can be understood through five major stages:

1. Candidate preparation
2. Request construction
3. Request execution
4. Response processing
5. Result handling

A simplified workflow:

```text
       Candidate Paths
              |
              v
     +------------------+
     | Request Creation |
     +------------------+
              |
              v
     +------------------+
     | Request Execution|
     +------------------+
              |
              v
     +------------------+
     | HTTP Response    |
     +------------------+
              |
              v
     +------------------+
     | Response Analysis|
     +------------------+
              |
              v
     +------------------+
     | Result Handling  |
     +------------------+
```

This is a conceptual representation, not an exact source-code call graph.

---

## 2. Candidate Preparation

A scan begins with candidate paths.

These candidates generally originate from the supplied wordlist and scanning configuration.

Example wordlist:

```text
admin
login
dashboard
backup
uploads
```

Target:

```text
http://127.0.0.1:8080
```

The scanning workflow prepares candidate URLs:

```text
http://127.0.0.1:8080/admin
http://127.0.0.1:8080/login
http://127.0.0.1:8080/dashboard
http://127.0.0.1:8080/backup
http://127.0.0.1:8080/uploads
```

Additional configuration can influence candidate generation.

For example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  -x php,txt,html
```

Extensions expand the candidate set.

A candidate such as `admin` may be tested with extension variants.

Conceptually:

```text
admin
admin.php
admin.txt
admin.html
```

The exact generated requests depend on Feroxbuster's processing rules.

### Important Concept

Candidate preparation determines what the scanner attempts to discover.

A poor wordlist can produce irrelevant requests, while a relevant wordlist can improve discovery efficiency.

---

## 3. Request Construction

Once a candidate URL is available, Feroxbuster must construct an HTTP request.

For example:

```text
http://127.0.0.1:8080/admin
```

A conceptual HTTP request:

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:8080
User-Agent: feroxbuster
```

The request may also include:

- Custom headers
- Cookies
- Authentication information
- Configured HTTP method
- Request body
- Proxy-related configuration
- TLS-related configuration

### Example: Custom Header

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  -H "X-Lab-Environment: training"
```

This adds a custom header to requests.

The receiving application may use that header when deciding how to process the request.

### Example: Cookie

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  -b "session=training-session"
```

This supplies a cookie with the requests.

Use only valid credentials and sessions belonging to an environment you are authorized to test.

---

## 4. Request Execution

After request construction, the scanner sends HTTP requests to the target.

Each request may result in different outcomes:

- Successful response
- Redirect
- Client error
- Server error
- Connection failure
- Timeout

Example:

```text
/admin       -> 200 OK
/login       -> 200 OK
/backup      -> 403 Forbidden
/missing     -> 404 Not Found
```

The scanner must handle these outcomes without assuming that every request succeeds.

### Factors Affecting Request Execution

| Factor | Effect |
|---|---|
| Network latency | Increases request completion time |
| Server response time | Influences scan duration |
| Thread count | Changes concurrent request capacity |
| Connection failures | Can prevent successful results |
| Timeouts | Limit how long requests wait |
| Rate limits | Restrict request frequency |
| Proxy configuration | Changes the network path |
| TLS configuration | Influences secure connections |

A scan is therefore influenced by both local execution and remote server behavior.

---

## 5. Concurrent Request Processing

Feroxbuster supports concurrent scanning.

Instead of waiting for every request to finish before starting the next one, multiple requests can be processed concurrently.

Conceptual example:

```text
Candidate Queue
      |
      v
+--------------------+
| Concurrent Workers |
+--------------------+
   |    |    |    |
   v    v    v    v
  Req1 Req2 Req3 Req4
   |    |    |    |
   v    v    v    v
 Response Processing
```

The diagram represents a simplified concurrency model.

### Thread Configuration

The `-t` option controls the number of threads.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  -t 20
```

This configures 20 threads.

### Why Concurrency Matters

Consider two hypothetical scans:

| Setting | Scan A | Scan B |
|---|---:|---:|
| Threads | 5 | 20 |
| Wordlist entries | 1,000 | 1,000 |
| Target | Same local application | Same local application |

Scan B has a higher configured thread count.

However, it is not guaranteed to finish four times faster.

Performance also depends on:

- Request latency
- Server processing capacity
- Connection behavior
- Resource availability
- Network conditions

### Important Distinction

Thread count is not the same as the total number of requests.

A scan with 20 threads can process a large number of requests over time.

---

## 6. Response Processing

When the server responds, Feroxbuster processes the HTTP response.

Important characteristics include:

```text
Status Code
Response Size
Word Count
Line Count
Redirect Information
Response Headers
```

Example:

```text
URL: http://127.0.0.1:8080/admin

Status: 200
Size: 1450
Words: 120
Lines: 45
```

These characteristics help determine whether a response is interesting.

### Example Comparison

```text
/admin       200  1450 bytes
/login       200  2100 bytes
/missing     404  1450 bytes
```

Notice that `/admin` and `/missing` have the same response size.

This may indicate that the application returns a common response template.

A status code alone is not enough to determine whether a resource is genuinely available.

---

## 7. Result Evaluation

The scanning workflow must distinguish potentially useful responses from irrelevant ones.

Filtering options can help reduce noise.

### Status Code Filtering

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  -C 404
```

This excludes responses with the specified status code.

### Response Size Filtering

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --filter-size 1450
```

This filters responses matching the specified size.

### Word Count Filtering

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --filter-words 120
```

### Line Count Filtering

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --filter-lines 45
```

### Important Warning

Do not apply filters without understanding the target's normal responses.

An incorrect filter can hide legitimate resources.

Filtering should be based on observed response behavior, not guesswork.

---

## 8. Recursive Scanning Integration

The scanning engine also participates in recursive discovery workflows.

Suppose the initial scan discovers:

```text
/admin
```

When recursion is enabled, Feroxbuster can scan within the discovered directory.

Possible additional findings:

```text
/admin/users
/admin/settings
/admin/logs
```

Conceptually:

```text
Initial Target
      |
      v
      /
      |
      v
   /admin
      |
      +------> /admin/users
      |
      +------> /admin/settings
      |
      +------> /admin/logs
```

Recursive discovery expands the scanning workload.

The number of requests can grow significantly depending on the number of discovered directories and the selected recursion settings.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  -d 2
```

This configures a recursion depth of 2.

Always understand the difference between recursion depth and other scanning limits.

---

## 9. Error Handling

Network requests do not always complete successfully.

Possible problems include:

- Connection refused
- Connection timeout
- DNS resolution failure
- TLS certificate errors
- Proxy connection failures
- Server rate limiting

Example:

```text
Connection refused
```

This usually indicates that the target is not accepting connections at the specified address and port.

Another example:

```text
Operation timed out
```

This indicates that an operation did not complete within the applicable timeout period.

### Troubleshooting Workflow

1. Verify the target URL.
2. Confirm that the application is running.
3. Test connectivity independently.
4. Check proxy settings.
5. Review TLS configuration.
6. Reduce scanning intensity if the target is overloaded.
7. Inspect Feroxbuster's error output.

Do not assume every failed request means that a resource does not exist.

---

## 10. Performance Considerations

Scanning performance depends on several interacting variables.

| Variable | Consideration |
|---|---|
| Wordlist size | Determines the number of candidate entries |
| Extensions | Can increase candidate requests |
| Threads | Controls concurrent request processing |
| Recursion | Expands the discovery workload |
| Network latency | Influences request completion |
| Server capacity | Limits sustainable request volume |
| Filtering | Helps reduce irrelevant findings |
| Time limits | Restrict scan duration |

### Example: Conservative Local Scan

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  -t 5 \
  --no-recursion
```

### Example: Higher-Concurrency Local Scan

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  -t 20 \
  --no-recursion
```

Compare the execution time and results.

Perform these tests only against a local application or an explicitly authorized environment.

---

## 11. Practical Lab

### Lab Objective

Observe how the scanning engine behaves when configuration changes.

### Environment

Use an application running locally:

```text
http://127.0.0.1:8080
```

Use a small wordlist containing:

```text
admin
login
dashboard
backup
uploads
api
```

### Exercise 1 — Baseline Scan

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/lab.txt \
  --no-recursion
```

Record:

- Total scan duration
- Discovered URLs
- Status codes
- Response sizes

### Exercise 2 — Change Thread Count

Run the same scan with:

```bash
-t 5
```

Then:

```bash
-t 10
```

Compare:

- Execution time
- Request behavior
- Errors
- Server responsiveness

Do not assume that a higher thread count always improves performance.

### Exercise 3 — Enable Extensions

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/lab.txt \
  -x php,txt \
  --no-recursion
```

Observe how the candidate set changes.

### Exercise 4 — Save Structured Output

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/lab.txt \
  --json \
  -o scanning-engine.json
```

Inspect the generated NDJSON records.

### Exercise 5 — Explain the Workflow

Document the lifecycle of one candidate path:

1. Wordlist entry
2. Candidate URL
3. HTTP request
4. Server response
5. Response analysis
6. Filtering decision
7. Final output

---

## 12. Common Mistakes

### Mistake 1: Increasing Threads Without Measuring Performance

Higher concurrency can increase resource consumption without improving overall scan time.

**Better approach:** Change thread count gradually and compare results.

### Mistake 2: Treating Every HTTP 200 Response as a Valid Finding

Applications can return identical responses for existing and nonexistent resources.

**Better approach:** Compare response characteristics and investigate suspicious results.

### Mistake 3: Applying Filters Too Early

Aggressive filters can hide legitimate discoveries.

**Better approach:** Run a baseline scan before introducing filters.

### Mistake 4: Ignoring Recursive Workload

Recursive scanning can generate substantially more requests than an initial scan.

**Better approach:** Configure recursion deliberately.

### Mistake 5: Confusing Request Failures with Missing Resources

Connection failures and timeouts do not prove that a path is unavailable.

**Better approach:** Investigate network and application behavior separately.

---

## 13. Best Practices

- Begin with a small, relevant wordlist.
- Establish baseline response behavior.
- Use conservative concurrency settings initially.
- Enable recursion only when appropriate.
- Introduce filters after observing responses.
- Save structured output for later analysis.
- Monitor local resource usage during experiments.
- Record configuration changes between scans.
- Use only authorized targets.
- Verify findings independently.

---

## 14. Knowledge Check

Answer the following questions:

1. What are the major stages of the scanning workflow?
2. What happens during candidate preparation?
3. How does request construction differ from request execution?
4. What does the `-t` option control?
5. Why does increasing thread count not guarantee proportional speed improvements?
6. Which response characteristics can help identify interesting resources?
7. Why should filtering be based on baseline response behavior?
8. How does recursive scanning affect the workload?
9. Why should connection failures not be interpreted as missing resources?
10. What is the purpose of saving NDJSON output?

### Advanced Challenge

You are scanning a local application and observe the following results:

```text
/admin       200  1450 bytes
/login       200  2100 bytes
/missing     404  1450 bytes
/backup      403  980 bytes
```

Answer:

1. Which response might require further investigation?
2. Why could `/admin` and `/missing` require additional comparison?
3. Would filtering all 1450-byte responses be a safe decision?
4. What additional evidence would you collect before classifying a path as a finding?

---

## 15. Lesson Summary

In this lesson, we examined the scanning engine as the central coordinator of Feroxbuster's discovery workflow.

You learned about:

- Candidate preparation
- Request construction
- HTTP request execution
- Concurrent processing
- Response analysis
- Result evaluation
- Recursive discovery
- Error handling
- Performance considerations

The most important principle is that scanning is not simply sending requests as quickly as possible.

Effective scanning requires understanding how candidates are generated, how the target responds, and how the results are evaluated.

---

## 16. References

- [Feroxbuster Official Repository](https://github.com/epi052/feroxbuster)
- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster Command-Line Reference](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster Source Code](https://github.com/epi052/feroxbuster/tree/main/src)
- [Rust Official Documentation](https://doc.rust-lang.org/book/)
- [HTTP Semantics — RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)

---

## Next Lesson

**03 — Request Response Lifecycle**

In the next lesson, we will follow an HTTP request from its creation to the final response-processing stage.

We will examine request preparation, transmission, server response handling, and the information available during response analysis.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
