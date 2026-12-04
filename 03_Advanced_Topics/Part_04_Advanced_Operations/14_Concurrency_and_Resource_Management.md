
# 14. Concurrency and Resource Management

## Introduction

Feroxbuster can perform many HTTP requests while discovering directories and files. Its performance depends not only on the number of threads but also on how directory scans are scheduled, how quickly requests are sent, and how the target server responds.

Understanding concurrency and resource management helps you build efficient scans without overwhelming your own machine or an authorized target.

This lesson examines the relationship between threads, concurrent directory scans, parallel instances, and request rate limits.

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain concurrency and parallelism.
- Understand the purpose of `-t`, `-L`, and `--parallel`.
- Configure request rate limits correctly.
- Recognize resource bottlenecks.
- Balance scanning speed and reliability.
- Use automatic tuning and error handling options.
- Design conservative scanning profiles.

---

## 1. Concurrency vs. Parallelism

These concepts are related but are not interchangeable.

### Concurrency

Concurrency means managing multiple operations during overlapping periods.

For example, a scanner may have several HTTP requests in progress while waiting for responses from the target.

### Parallelism

Parallelism means executing multiple operations at the same time, potentially across multiple CPU cores or processes.

Feroxbuster exposes several controls that influence different parts of its scanning workflow.

| Option | Main purpose |
|---|---|
| `-t` | Number of threads |
| `-L` | Maximum concurrent directory scans |
| `--parallel` | Parallel child Feroxbuster instances for URLs supplied through stdin |
| `--rate-limit` | Request rate limit per directory scan |

Understanding these distinctions is essential before optimizing a scan.

---

## 2. Thread Configuration: `-t`

The `-t` option controls the number of threads.

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -t 10
```

A higher thread count can increase request concurrency.

However, more threads do not always mean better performance.

Potential consequences include:

- Increased memory consumption.
- More open network connections.
- Higher CPU usage.
- Increased server load.
- More timeouts and connection errors.

### Comparing Thread Counts

For an authorized local lab, you can compare different values:

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -t 5
```

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -t 10
```

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -t 20
```

Record the following for each run:

- Total execution time.
- Number of discovered endpoints.
- Number of errors.
- Timeout frequency.
- Resource consumption.

The objective is to identify a useful configuration, not simply the highest thread count.

---

## 3. Concurrent Directory Scans: `-L`

The `-L` or `--scan-limit` option controls the maximum number of concurrent directory scans.

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -L 2
```

Recursive discovery can introduce additional directories that need to be scanned.

The scan limit controls how many directory scans can be active concurrently.

### Why It Matters

Imagine a target with several discoverable directories:

```text
/
├── admin/
├── api/
├── assets/
└── backup/
```

As new directories are discovered, Feroxbuster may schedule additional scans.

A lower scan limit can reduce simultaneous scanning activity.

A higher scan limit can increase discovery throughput, but it can also increase resource consumption and target load.

### Important Distinction

`-t` and `-L` control different things:

- `-t` controls the thread count.
- `-L` controls concurrent directory scans.

Do not assume that multiplying these values gives a guaranteed number of simultaneous HTTP requests.

Actual behavior also depends on scheduling, request processing, network conditions, and other configuration settings.

---

## 4. Parallel Child Instances: `--parallel`

The `--parallel` option is different from both `-t` and `-L`.

It controls parallel child Feroxbuster instances when URLs are supplied through standard input.

Example:

```bash
cat targets.txt | feroxbuster --parallel 2
```

Example input file:

```text
http://127.0.0.1:8000
http://127.0.0.1:8001
```

This approach is useful when you want to process multiple authorized target URLs using separate child instances.

### Comparing the Three Controls

| Option | Controls |
|---|---|
| `-t 20` | Thread count |
| `-L 3` | Concurrent directory scans |
| `--parallel 2` | Parallel child instances for stdin URLs |

These options operate at different levels of the scanning workflow.

They should not be treated as interchangeable performance settings.

---

## 5. Request Rate Limiting

The `--rate-limit` option limits the request rate per directory scan.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --rate-limit 10
```

This configuration limits a directory scan to approximately 10 requests per second.

### Per-Directory vs. Aggregate Request Rate

A critical detail:

`--rate-limit` is not a global rate limit across every active directory scan.

When multiple directory scans run concurrently, their combined request rate may be higher than the configured per-scan limit.

For example, several active directory scans can each operate under their own rate limit.

Therefore:

- Do not interpret `--rate-limit 10` as a guaranteed global maximum of 10 requests per second.
- Consider the number of concurrent scans.
- Monitor the target's response and error rates.
- Use conservative settings for sensitive environments.

### Example

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -t 10 \
  -L 2 \
  --rate-limit 5
```

This configuration combines thread, scan-limit, and per-directory rate controls.

It does not guarantee a fixed aggregate request rate.

---

## 6. Resource Consumption

Scanning performance is affected by several system resources.

### CPU

CPU usage can increase when processing:

- Large numbers of responses.
- Response filtering.
- Regular expressions.
- Large wordlists.
- Concurrent scanning operations.

### Memory

Memory consumption can be affected by:

- Number of active requests.
- Response processing.
- Large wordlists.
- Concurrent scan activity.
- Output collection.

### Network Connections

High request concurrency may increase:

- Open sockets.
- Connection establishment activity.
- Network bandwidth usage.
- Connection failures.

### Target Server Resources

The target itself must process incoming requests.

Excessive scanning activity can cause:

- Increased response latency.
- HTTP 429 responses.
- HTTP 503 responses.
- Connection resets.
- Timeouts.

A successful optimization must consider both the scanner and the target.

---

## 7. Throughput vs. Reliability

A configuration that produces more requests per second is not necessarily better.

Consider two hypothetical scanning configurations:

| Metric | Configuration A | Configuration B |
|---|---:|---:|
| Threads | 10 | 40 |
| Requests per second | 8 | 30 |
| Errors | 1 | 45 |
| Timeouts | 0 | 18 |
| Result reliability | Higher | Lower |

Configuration B has higher throughput, but its error rate makes the results less reliable.

These values are illustrative, not benchmark results.

### Optimization Principle

The goal is to maximize useful discovery while maintaining:

- Stable connections.
- Acceptable response times.
- Low error rates.
- Reasonable resource consumption.
- Respect for target limits.

---

## 8. Automatic Tuning and Error Handling

Feroxbuster provides options that can help adapt scanning behavior.

### Auto Tune

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --auto-tune
```

`--auto-tune` attempts to reduce the request rate when necessary.

It can help when a target struggles with the current request rate.

### Auto Bail

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --auto-bail
```

`--auto-bail` can stop a directory scan when excessive errors occur.

This can prevent an unproductive scan from continuing under poor conditions.

### Smart Mode

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --smart
```

Smart mode enables:

- Auto tuning.
- Word collection.
- Backup file collection.

It is a convenience configuration, not a replacement for understanding individual options.

---

## 9. Practical Scanning Profiles

The following profiles are starting points for authorized environments, not universal performance recommendations.

### Profile A: Conservative Local Lab

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -t 5 \
  -L 1 \
  --rate-limit 5
```

Use this profile when learning how concurrency affects results.

### Profile B: Moderate Local Lab

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -t 10 \
  -L 2 \
  --rate-limit 10
```

Use this profile to compare throughput and resource consumption.

### Profile C: Adaptive Scanning

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --smart \
  --auto-bail
```

Use this profile to explore automatic tuning and error handling.

Always adjust settings according to the environment and its explicit authorization limits.

---

## 10. Common Mistakes

### Mistake 1: Increasing Threads Without Measuring

More threads can increase resource consumption and errors.

**Better approach:** Compare multiple configurations using the same wordlist and target.

### Mistake 2: Confusing `-t` and `-L`

Threads and concurrent directory scans are separate controls.

**Better approach:** Understand which part of the workflow each option affects.

### Mistake 3: Treating `--parallel` as a Thread Option

`--parallel` controls child instances for URLs supplied through stdin.

**Better approach:** Use it when processing multiple input URLs, not as a substitute for `-t`.

### Mistake 4: Assuming a Global Rate Limit

`--rate-limit` applies per directory scan.

**Better approach:** Consider concurrent scans when estimating aggregate traffic.

### Mistake 5: Ignoring HTTP Errors

A scan may appear fast while producing unreliable results.

**Better approach:** Monitor timeouts, HTTP errors, and connection failures.

### Mistake 6: Optimizing Only for Speed

Fast scanning can produce unnecessary load.

**Better approach:** Balance throughput, reliability, and resource usage.

---

## 11. Best Practices

1. Begin with conservative thread settings.
2. Increase concurrency gradually.
3. Change one major setting at a time during experiments.
4. Record execution time and error counts.
5. Understand the difference between threads, scan limits, and child instances.
6. Remember that rate limits apply per directory scan.
7. Use automatic tuning when appropriate.
8. Stop or reduce scanning activity when the target becomes unstable.
9. Respect the target's authorization and rate restrictions.
10. Prefer reliable discovery over maximum request throughput.

---

## 12. Practical Labs

All exercises should be performed against a local lab or an explicitly authorized target.

### Lab 1: Thread Comparison

Run the same scan with:

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -t 5
```

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -t 10
```

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -t 20
```

Record:

- Execution time.
- Discovered endpoints.
- Errors.
- Timeouts.

**Question:** Did increasing the thread count improve useful discovery?

### Lab 2: Scan Limit Comparison

Compare:

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -L 1
```

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -L 3
```

Observe how concurrent directory scanning affects the scan.

**Question:** What changed when the scan limit increased?

### Lab 3: Rate Limit Behavior

Run:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --rate-limit 5
```

Then compare it with:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --rate-limit 10
```

Observe the execution time and server response behavior.

**Question:** Why should you avoid interpreting these values as global request limits?

### Lab 4: Adaptive Scanning

Run:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --auto-tune \
  --auto-bail
```

Observe how the scanner behaves when errors occur.

**Question:** What is the difference between reducing request rate and stopping a scan because of excessive errors?

---

## 13. Knowledge Check

1. What does `-t` control?
2. What does `-L` control?
3. How is `--parallel` different from `-t`?
4. Is `--rate-limit` a global request limit?
5. Why can increasing concurrency reduce scan reliability?
6. What is the purpose of `--auto-tune`?
7. What is the purpose of `--auto-bail`?
8. Which metrics should you record when comparing scanning configurations?
9. Why should you avoid assuming that `threads × scan-limit` equals guaranteed simultaneous HTTP requests?
10. What should you prioritize: maximum throughput or reliable discovery?

---

## 14. Lesson Summary

In this lesson, you explored how Feroxbuster manages scanning activity and system resources.

Key concepts:

- `-t` controls the thread count.
- `-L` controls concurrent directory scans.
- `--parallel` controls child instances for URLs supplied through stdin.
- `--rate-limit` applies per directory scan.
- Multiple active scans can increase aggregate request activity.
- Higher throughput can introduce more errors and resource consumption.
- `--auto-tune` attempts to reduce request rate.
- `--auto-bail` can stop scans experiencing excessive errors.

The most effective scanning configuration is not necessarily the fastest one. It is the configuration that provides useful results reliably and responsibly.

---

## References

- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster Command-Line Options](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster GitHub Repository](https://github.com/epi052/feroxbuster)
- [Feroxbuster Source Code](https://github.com/epi052/feroxbuster/tree/main/src)

---

## Next Lesson

**15. Authentication and Session Handling**

You will learn how to perform authenticated directory discovery and work with cookies, headers, and session-related configuration.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
