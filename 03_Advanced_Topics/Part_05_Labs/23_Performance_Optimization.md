
# 23. Performance Optimization

## Introduction

Scanning performance is an important consideration when working with Feroxbuster.

A scan that takes too long may waste resources, while an excessively aggressive configuration can overload the target, increase connection errors, or produce unreliable results.

Effective optimization is not simply about increasing the number of threads.

It requires understanding the relationship between:

- Thread count.
- Concurrent directory scans.
- Request rate.
- Network latency.
- Response size.
- Recursion depth.
- Wordlist size.
- Server response behavior.

In this lesson, we will investigate performance bottlenecks and develop practical strategies for improving scanning efficiency.

## Learning Objectives

By the end of this lesson, you will be able to:

- Identify common scanning bottlenecks.
- Understand how thread count affects performance.
- Evaluate concurrent directory scans.
- Configure request-rate limits.
- Understand automatic performance controls.
- Investigate timeout and connection errors.
- Evaluate wordlist and response-size impact.
- Compare different scanning configurations.
- Build a balanced performance configuration.

---

## 1. Understanding Scanning Performance

Feroxbuster performance depends on several interacting components.

A simplified conceptual model:

```text
                 Feroxbuster
                      |
          +-----------+-----------+
          |           |           |
       Wordlist    Concurrency   Filtering
          |           |           |
          +-----------+-----------+
                      |
                HTTP Requests
                      |
                 Network
                      |
                 Web Server
                      |
               HTTP Responses
                      |
               Result Processing
```

This diagram represents conceptual relationships, not an exact internal source-code execution sequence.

### 1.1 Common Performance Bottlenecks

| Bottleneck | Potential Impact |
|---|---|
| High network latency | Slower responses |
| Low thread count | Reduced request concurrency |
| Excessive concurrency | More resource contention |
| Large wordlists | More requests and processing |
| Deep recursion | Additional directory scans |
| Large response bodies | More network and processing overhead |
| Server rate limiting | Delays or rejected requests |
| Connection failures | Failed or repeated work |
| DNS problems | Delayed connection establishment |

The first step in optimization is identifying which bottleneck actually exists.

Increasing concurrency will not necessarily fix a DNS problem or a slow server.

---

## 2. Thread Count Optimization

Feroxbuster uses `-t` to control thread count.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -t 10
```

Increasing the thread count allows more requests to be processed concurrently within a scan.

### 2.1 Comparing Thread Counts

Test several configurations against the same local target.

Configuration A:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -t 5
```

Configuration B:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -t 10
```

Configuration C:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -t 20
```

Record:

- Scan duration.
- Number of completed requests.
- Number of errors.
- Average response time.
- Target responsiveness.

### 2.2 Why More Threads Are Not Always Better

Increasing thread count can cause:

- More simultaneous connections.
- Increased memory consumption.
- Higher CPU utilization.
- Greater server load.
- More connection failures.
- Rate limiting or temporary blocking.

A configuration with 20 threads may perform worse than one with 10 threads if the target cannot handle the additional load.

**Optimization principle:** Find the lowest concurrency level that provides acceptable performance and reliable results.

---

## 3. Concurrent Directory Scans

Feroxbuster provides:

```bash
-L
```

This controls the maximum number of concurrent directory scans.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -d 2 \
  -L 2
```

This becomes especially relevant during recursive discovery.

When several directories are discovered, multiple directory scans may become eligible to run concurrently.

### 3.1 Understanding the Difference

| Option | Controls |
|---|---|
| `-t` | Thread count |
| `-L` | Maximum concurrent directory scans |
| `--parallel` | Parallel child Feroxbuster instances for URLs supplied through standard input |

These options have different purposes.

Do not treat them as interchangeable concurrency settings.

### 3.2 Example Configuration

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -d 2 \
  -t 10 \
  -L 2
```

This configuration combines:

- A recursion depth of 2.
- A thread count of 10.
- A maximum of 2 concurrent directory scans.

Actual request concurrency depends on the workload and implementation.

---

## 4. Request-Rate Optimization

Feroxbuster provides:

```bash
--rate-limit
```

This option limits the request rate per directory scan.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  --rate-limit 10
```

### 4.1 Why Rate Limiting Matters

A target may become unstable when receiving too many requests.

Possible symptoms include:

- HTTP 429 responses.
- HTTP 503 responses.
- Increased response latency.
- Connection resets.
- Timeouts.
- Temporary access restrictions.

Rate limiting can help keep scanning within an acceptable request rate.

### 4.2 Per-Scan vs Aggregate Request Rate

An important detail:

`--rate-limit` applies per directory scan.

If multiple directory scans are running concurrently, the aggregate request rate can exceed the configured per-scan value.

For example, consider:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -d 2 \
  -L 3 \
  --rate-limit 10
```

The rate limit is not a guaranteed global limit of 10 requests per second across every active directory scan.

Account for concurrency when evaluating total request volume.

---

## 5. Automatic Performance Controls

Feroxbuster provides two useful automatic controls.

### 5.1 Automatic Tuning

```bash
--auto-tune
```

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  --auto-tune
```

This option attempts to reduce request rate when necessary.

It can help when the target struggles under the current scanning load.

### 5.2 Automatic Bail

```bash
--auto-bail
```

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  --auto-bail
```

This option can stop a directory scan when excessive errors occur.

It can prevent wasting resources on scans that are repeatedly failing.

### 5.3 Understanding the Difference

| Option | Main Purpose |
|---|---|
| `--auto-tune` | Attempts to reduce request rate |
| `--auto-bail` | Stops directory scans experiencing excessive errors |
| `--rate-limit` | Configures request rate per directory scan |

These options address different problems.

Neither `--auto-tune` nor `--auto-bail` should be confused with wildcard-response filtering.

---

## 6. Timeout Optimization

Feroxbuster provides:

```bash
-T
```

This controls the request timeout.

The documented default is 7 seconds.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -T 10
```

### 6.1 When Should You Change the Timeout?

Consider adjusting it when:

- The target responds slowly.
- Network latency is unusually high.
- The application performs expensive operations.
- Some endpoints consistently take longer to respond.

### 6.2 Avoid Excessively High Timeouts

A very high timeout can cause slow requests to occupy resources for longer.

A very low timeout can cause valid but slower responses to fail.

Choose a value based on observed response behavior.

---

## 7. Response-Size Optimization

Feroxbuster provides:

```bash
--response-size-limit
```

The documented default response-body limit is 4 MB.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  --response-size-limit 1048576
```

The example sets a response-body limit of 1 MiB.

### Why Does This Matter?

Large responses can increase:

- Network transfer.
- Memory consumption.
- Response-processing overhead.
- Overall scan duration.

A response-size limit can help control the impact of unusually large responses.

### Important Consideration

Do not reduce the limit without understanding the target.

Large responses may contain useful information.

A limit that is too restrictive can prevent you from examining legitimate resources fully.

---

## 8. Wordlist Optimization

The wordlist directly affects the number of candidate paths being tested.

A larger wordlist generally means more requests.

For example:

```text
small-wordlist.txt       100 entries
medium-wordlist.txt    5,000 entries
large-wordlist.txt    50,000 entries
```

These are illustrative sizes.

### 8.1 Why Wordlist Selection Matters

An unnecessarily large wordlist can:

- Increase scan duration.
- Generate unnecessary requests.
- Produce more noise.
- Increase target load.
- Make result analysis more difficult.

### 8.2 Practical Strategy

Instead of immediately using the largest available wordlist:

1. Start with a focused wordlist.
2. Analyze the discovered paths.
3. Identify the application's technology and structure.
4. Select additional relevant wordlists.
5. Expand coverage when justified.

A smaller, relevant wordlist can be more useful than a much larger, unfocused one.

### 8.3 Wordlist Selection Example

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/focused-wordlist.txt
```

After reviewing the results, perform additional authorized testing with a broader wordlist if necessary.

---

## 9. Recursion and Performance

Recursion can multiply the amount of scanning work.

Consider this simplified discovery tree:

```text
/
├── admin/
│   ├── config/
│   │   └── backups/
│   └── users/
├── assets/
│   ├── css/
│   └── js/
└── uploads/
    └── documents/
```

Every discovered directory can create additional scanning work.

### 9.1 Controlling Recursion

Use:

```bash
-d 2
```

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -d 2
```

Choose recursion depth according to the expected application structure.

### 9.2 Balance Recursion and Concurrency

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -d 2 \
  -t 10 \
  -L 2 \
  --rate-limit 10
```

This combines recursion, thread count, concurrent directory scans, and per-directory rate limiting.

It is an example configuration, not a universal recommendation.

---

## 10. Network and Connection Diagnostics

Not every performance problem originates in Feroxbuster.

Network problems can create delays and errors.

### 10.1 Test Basic Connectivity

```bash
ping 127.0.0.1
```

For a local service, verify that the expected port is listening:

```bash
ss -lntp
```

### 10.2 Measure Response Time with cURL

```bash
curl -o /dev/null \
  -sS \
  -w "HTTP: %{http_code}\nTotal: %{time_total}s\n" \
  http://127.0.0.1:8000/
```

This provides useful information about the HTTP status and total request duration.

### 10.3 Compare with Feroxbuster

If cURL requests are consistently slow, increasing Feroxbuster threads may not solve the underlying issue.

Investigate:

- Server responsiveness.
- Network latency.
- DNS resolution.
- Connection errors.
- Proxy configuration.
- TLS negotiation.
- Application processing time.

---

## 11. Practical Lab 1: Thread Count Comparison

### Objective

Measure how thread count affects scan performance.

### Requirements

- A local HTTP server.
- A fixed wordlist.
- An authorized target.
- A consistent test environment.

### Tasks

Run the same scan using three thread configurations.

Test A:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -t 5
```

Test B:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -t 10
```

Test C:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -t 20
```

Record:

| Threads | Duration | Errors | Results |
|---:|---:|---:|---:|
| 5 | Measure | Measure | Measure |
| 10 | Measure | Measure | Measure |
| 20 | Measure | Measure | Measure |

### Analysis

Answer:

1. Which configuration completed fastest?
2. Did increasing threads increase errors?
3. Did the target remain responsive?
4. Did the additional concurrency provide meaningful improvement?

Use multiple runs if you want to reduce the influence of temporary network variation.

---

## 12. Practical Lab 2: Rate-Limit Comparison

### Objective

Observe the impact of different per-directory rate limits.

Run:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  --rate-limit 5
```

Then:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  --rate-limit 10
```

Finally:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  --rate-limit 20
```

Record:

- Scan duration.
- HTTP errors.
- Timeout frequency.
- Target responsiveness.
- Number of completed requests.

### Analysis

Determine whether higher request rates improve throughput or simply increase errors.

---

## 13. Practical Lab 3: Recursive Performance Comparison

### Objective

Understand how recursion and concurrent scans affect performance.

Configuration A:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -d 1 \
  -t 10 \
  -L 1
```

Configuration B:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -d 2 \
  -t 10 \
  -L 2
```

Configuration C:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -d 3 \
  -t 10 \
  -L 3
```

Compare:

| Configuration | Depth | Threads | Scan Limit | Duration | Errors |
|---|---:|---:|---:|---:|---:|
| A | 1 | 10 | 1 | Measure | Measure |
| B | 2 | 10 | 2 | Measure | Measure |
| C | 3 | 10 | 3 | Measure | Measure |

### Analysis

- Which configuration discovered the most resources?
- Which configuration required the most time?
- Did the number of errors increase?
- Was the additional recursion useful?
- Which configuration offered the best balance?

---

## 14. Practical Lab 4: Build a Balanced Configuration

### Objective

Create a configuration that balances discovery coverage, performance, and target impact.

Use your previous lab observations.

Start with a conservative configuration:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/focused-wordlist.txt \
  -d 2 \
  -t 10 \
  -L 2 \
  --rate-limit 10 \
  -T 10
```

You may investigate automatic controls separately:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/focused-wordlist.txt \
  -d 2 \
  --auto-tune \
  --auto-bail
```

### Deliverable

Write a short performance report containing:

1. Target environment.
2. Wordlist used.
3. Recursion depth.
4. Thread count.
5. Concurrent scan limit.
6. Rate limit.
7. Scan duration.
8. Number of errors.
9. Number of meaningful discoveries.
10. Reasoning behind your final configuration.

Do not optimize for scan speed alone.

A fast scan that misses useful resources or produces unreliable results is not necessarily successful.

---

## 15. Common Mistakes

### Mistake 1: Increasing Threads Without Measuring

Higher concurrency may overload the target.

**Correction:** Compare configurations using the same target and wordlist.

### Mistake 2: Treating Rate Limit as a Global Limit

The configured rate limit applies per directory scan.

**Correction:** Consider the number of concurrent directory scans.

### Mistake 3: Using Excessively Deep Recursion

Deep recursion can generate substantial additional work.

**Correction:** Increase recursion depth progressively.

### Mistake 4: Ignoring Response Size

Large responses can consume additional network and processing resources.

**Correction:** Investigate `--response-size-limit` when appropriate.

### Mistake 5: Using an Unnecessarily Large Wordlist

A large wordlist can increase noise and scan duration.

**Correction:** Start with relevant wordlists and expand when necessary.

### Mistake 6: Reducing Timeout Too Aggressively

Slow but legitimate responses may fail.

**Correction:** Measure response times before adjusting `-T`.

### Mistake 7: Assuming the Scanner Is Always the Bottleneck

DNS, networking, proxies, and application processing can all affect performance.

**Correction:** Diagnose the complete request path.

---

## 16. Best Practices

- Establish a performance baseline.
- Use the same test conditions when comparing configurations.
- Start with conservative concurrency.
- Adjust `-t` and `-L` independently.
- Remember that rate limiting is per directory scan.
- Use focused wordlists.
- Limit recursion to useful depths.
- Monitor errors and response times.
- Investigate large response bodies.
- Use automatic performance controls when appropriate.
- Optimize for discovery quality, not just speed.
- Perform performance testing only against authorized systems.

---

## 17. Knowledge Check

Answer without looking back at the lesson.

### Question 1

Which Feroxbuster option controls thread count?

### Question 2

What does `-L` control?

### Question 3

Why does increasing thread count not always improve performance?

### Question 4

Is `--rate-limit` a guaranteed global request-rate limit?

### Question 5

What is the difference between `--auto-tune` and `--auto-bail`?

### Question 6

What is the documented default timeout?

### Question 7

What is the documented default response-size limit?

### Question 8

Why can a focused wordlist be more useful than an unnecessarily large wordlist?

### Question 9

Which network and server conditions should be investigated before changing concurrency settings?

### Question 10

What should be considered when evaluating the success of a performance optimization?

---

## 18. Lesson Summary

In this lesson, you learned how to analyze and optimize Feroxbuster scanning performance.

Key concepts:

- Performance bottlenecks.
- Thread count with `-t`.
- Concurrent directory scans with `-L`.
- Per-directory rate limiting.
- Automatic tuning and automatic bail.
- Request timeouts with `-T`.
- Response-size limits.
- Wordlist optimization.
- Recursive scan performance.
- Network diagnostics.
- Performance benchmarking.

The most important principle is:

**The best scanning configuration is not necessarily the fastest one. It is the configuration that provides reliable discoveries with acceptable resource consumption and target impact.**

---

## 19. References

- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster Command-Line Reference](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster Configuration Reference](https://epi052.github.io/feroxbuster-docs/configuration/ferox-config-toml/)
- [Feroxbuster GitHub Repository](https://github.com/epi052/feroxbuster)
- [curl Documentation](https://curl.se/docs/)

---

## Next Lesson

**24. Advanced Discovery Project**

In the final lesson of Part 05, we will combine the concepts from the previous labs into a complete authorized discovery project.

You will plan the scan, establish baselines, configure recursion, optimize filtering, analyze responses, and document your findings.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
