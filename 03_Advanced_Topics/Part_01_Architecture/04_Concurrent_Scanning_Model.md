
# 04 — Concurrent Scanning Model

## Introduction

Feroxbuster is designed to perform web content discovery efficiently by processing multiple HTTP requests concurrently.

Concurrency is one of the most important concepts to understand when analyzing Feroxbuster's performance.

A scan may involve thousands of candidate paths. Processing every request strictly one after another can be inefficient, especially when the target takes time to respond.

Concurrent processing allows multiple operations to remain in progress at the same time.

However, concurrency introduces additional considerations:

- Resource consumption
- Request scheduling
- Connection management
- Server capacity
- Network latency
- Rate limiting
- Recursive scan coordination

This lesson explores Feroxbuster's concurrent scanning model and the relationship between its performance-related options.

> **Technical note:** The diagrams in this lesson illustrate conceptual concurrency. They are not intended to represent an exact internal thread or task implementation.

---

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain concurrency and parallelism.
- Understand why concurrent scanning improves throughput.
- Describe the relationship between threads and concurrent requests.
- Understand Feroxbuster's directory scan concurrency.
- Distinguish `-t`, `-L`, and `--parallel`.
- Explain how recursion affects concurrency.
- Identify resource limitations.
- Measure scanning performance.
- Configure conservative scanning parameters.

---

## 1. What Is Concurrency?

Concurrency is the ability to manage multiple operations during overlapping periods of time.

Consider a scan with five candidate paths:

```text
/admin
/login
/dashboard
/backup
/uploads
```

A sequential scanning model processes one request at a time.

```text
Sequential Processing

Request 1
   |
   v
Response 1
   |
   v
Request 2
   |
   v
Response 2
   |
   v
Request 3
   |
   v
Response 3
```

A concurrent model allows multiple requests to be in progress simultaneously.

```text
Concurrent Processing

Request 1 -------- Response 1
Request 2 ---- Response 2
Request 3 ---------- Response 3
Request 4 ----- Response 4
Request 5 -------- Response 5
```

The second model can improve throughput because the scanner does not need to wait for every request to finish before progressing with other work.

### Concurrency vs. Parallelism

These concepts are related but not identical.

| Concept | Meaning |
|---|---|
| Concurrency | Managing multiple operations with overlapping execution |
| Parallelism | Executing multiple operations simultaneously |

A concurrent application can manage many network operations even when those operations are not all executing on separate CPU cores.

For network scanning, this distinction matters because much of the time may be spent waiting for network responses.

---

## 2. Why Does Feroxbuster Use Concurrency?

Imagine that a local web application takes approximately 500 milliseconds to respond to each request.

A strictly sequential workflow would spend substantial time waiting for responses.

A concurrent workflow can have multiple requests in progress while others are waiting.

Conceptually:

```text
Target Response Time: 500 ms

Sequential:

Request 1: [------]
Request 2:             [------]
Request 3:                         [------]

Concurrent:

Request 1: [------]
Request 2: [------]
Request 3: [------]
```

Actual completion time depends on connection behavior, server processing, concurrency limits, and other factors.

### Benefits

Concurrency can:

- Increase request throughput.
- Reduce idle waiting time.
- Improve network utilization.
- Accelerate content discovery.
- Make large wordlists more practical to process.

### Limitations

Concurrency can also:

- Increase memory consumption.
- Increase CPU utilization.
- Create more simultaneous connections.
- Increase server load.
- Trigger rate limiting.
- Increase the number of failed requests when resources are exhausted.

The goal is not maximum concurrency. The goal is appropriate concurrency.

---

## 3. Feroxbuster Thread Configuration

Feroxbuster provides the `-t` option to configure the number of threads.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  -t 20
```

This configures 20 threads.

The default thread count depends on the installed version and its configuration.

Always check the installed version's help output:

```bash
feroxbuster --help
```

### Comparing Thread Counts

Consider three configurations:

| Configuration | Thread Count |
|---|---:|
| Conservative | 5 |
| Moderate | 20 |
| Higher concurrency | 50 |

These are illustrative values, not universal recommendations.

A higher thread count can improve throughput when the target and network can handle additional requests.

However, it can also increase errors or reduce performance when the target becomes overloaded.

### Practical Principle

Start with a conservative configuration.

Increase the thread count gradually while measuring:

- Scan duration
- Successful responses
- Connection errors
- Timeouts
- Target responsiveness
- Local resource consumption

---

## 4. Directory Scan Concurrency

Feroxbuster also provides the `-L` option.

This option controls the maximum number of concurrent directory scans.

It is different from the thread count.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  -t 20 \
  -L 2
```

In this example:

- `-t 20` configures the thread count.
- `-L 2` limits concurrent directory scans to two.

### Why Does This Matter?

Recursive scanning can discover multiple directories.

For example:

```text
/
|
+-- admin/
|
+-- api/
|
+-- uploads/
|
+-- backup/
```

These directories may create additional scanning work.

The directory scan limit helps control how many directory scans can be active concurrently.

### Conceptual Model

```text
              Root Scan
                  |
          +-------+-------+
          |               |
          v               v
       /admin            /api
          |               |
          v               v
      Directory       Directory
       Scan 1          Scan 2

       Maximum Active Directory Scans: 2
```

This diagram illustrates the purpose of the limit, not an exact internal scheduling implementation.

---

## 5. Understanding `-t` and `-L`

These options control different dimensions of scanning behavior.

| Option | Purpose |
|---|---|
| `-t` | Configures the number of threads |
| `-L` | Configures the maximum number of concurrent directory scans |

They should not be treated as interchangeable.

### Example A — Thread Configuration

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  -t 10
```

This configures the thread count.

### Example B — Directory Scan Configuration

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  -L 2
```

This configures the maximum number of concurrent directory scans.

### Example C — Combined Configuration

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  -t 10 \
  -L 2
```

This configures both values independently.

The effective request workload depends on the interaction between active scans, threads, and other runtime constraints.

Do not assume that multiplying `-t` by `-L` gives a guaranteed request count or exact concurrency value.

---

## 6. Parallel URL Scanning with `--parallel`

Feroxbuster provides another concurrency-related option:

```text
--parallel
```

This option is used when multiple URLs are supplied through standard input.

It controls the number of parallel child Feroxbuster instances.

This is different from `-t` and `-L`.

### Example Input

Create a file containing authorized local targets:

```text
http://127.0.0.1:8080
http://127.0.0.1:8081
http://127.0.0.1:8082
```

Run:

```bash
cat targets.txt | feroxbuster \
  --stdin \
  --parallel 2 \
  -w ./wordlists/common.txt
```

The example illustrates parallel processing of multiple supplied URLs.

### Understanding the Difference

| Option | Controls |
|---|---|
| `-t` | Thread count |
| `-L` | Concurrent directory scans |
| `--parallel` | Parallel child instances for URLs supplied through stdin |

These options operate at different levels.

### Important Consideration

Multiple child instances can increase total resource consumption.

Each instance has its own scanning workload and configuration.

Use conservative values when processing multiple targets.

---

## 7. How Recursion Changes the Workload

Recursive discovery can increase the number of active scanning operations.

Consider this directory structure:

```text
/
|
+-- admin/
|   |
|   +-- users/
|   |
|   +-- settings/
|
+-- api/
|   |
|   +-- v1/
|
+-- uploads/
```

An initial scan may discover several directories.

Recursive scanning can then create additional work for those discovered paths.

### Conceptual Expansion

```text
Initial Scan
     |
     v
Discovered Directories
     |
     +--------+
     |        |
     v        v
  /admin     /api
     |        |
     v        v
 Recursive  Recursive
   Scan       Scan
```

The number of requests can grow depending on:

- Number of discovered directories
- Wordlist size
- Recursion depth
- File extensions
- Scan limits
- Filtering configuration

### Practical Implication

A recursive scan with a large wordlist can generate substantially more traffic than a non-recursive scan.

Directory concurrency limits help manage this workload.

---

## 8. Rate Limiting and Concurrency

Concurrency and request rate are related, but they are not the same.

Concurrency describes how many operations can be in progress.

Request rate describes how frequently requests are sent or completed.

Feroxbuster provides:

```text
--rate-limit
```

This option limits request frequency per directory scan.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --rate-limit 10
```

This configures a rate limit of 10 requests per second per directory scan.

### Important Interaction

When multiple directory scans are active, their combined request rate may be higher than the per-directory limit.

For example, two active directory scans each configured for a rate limit of 10 requests per second may collectively generate more than 10 requests per second.

Therefore:

- `-t` controls threads.
- `-L` controls concurrent directory scans.
- `--rate-limit` controls request frequency per directory scan.

These options should be considered together.

---

## 9. Resource Management

Concurrency requires system resources.

Important resources include:

### CPU

Request preparation, response processing, and other application operations consume CPU time.

### Memory

Concurrent operations and response handling require memory.

### Network

Multiple simultaneous requests increase network activity.

### File Descriptors

Network connections and other operating system resources consume file descriptors.

### Target Capacity

The remote application must process incoming requests.

### Resource Overview

| Resource | Potential Problem |
|---|---|
| CPU | High processing utilization |
| Memory | Increased memory consumption |
| Network | Congestion |
| File descriptors | Connection resource exhaustion |
| Target server | Overload or service degradation |

A scan should be configured according to the available resources and the authorized target's capacity.

---

## 10. Understanding Performance Bottlenecks

A bottleneck is a resource or operation that limits overall throughput.

Consider a scan with a high thread count.

If the target server responds slowly, increasing the number of threads may not improve performance.

Similarly, if the local machine reaches a resource limit, additional concurrency can make the scan less efficient.

### Common Bottlenecks

| Bottleneck | Possible Symptom |
|---|---|
| Slow server | Long response times |
| Network latency | Delayed request completion |
| Server rate limiting | HTTP 429 responses |
| CPU limitation | High CPU utilization |
| Memory pressure | Increased memory consumption |
| Connection limits | Connection errors |
| Proxy limitation | Delayed or failed requests |

### Diagnostic Approach

1. Run a baseline scan.
2. Record the execution time.
3. Observe response behavior.
4. Check local resource usage.
5. Increase concurrency gradually.
6. Compare the results.
7. Stop increasing concurrency when performance degrades.

---

## 11. Practical Performance Experiment

### Objective

Measure how thread count influences scanning performance in a local environment.

### Environment

Use an application you own:

```text
http://127.0.0.1:8080
```

Use a consistent wordlist for all experiments.

### Test A — Five Threads

```bash
time feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/lab.txt \
  -t 5 \
  --no-recursion
```

Record:

- Execution time
- Number of results
- Errors
- CPU utilization

### Test B — Ten Threads

```bash
time feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/lab.txt \
  -t 10 \
  --no-recursion
```

Record the same measurements.

### Test C — Twenty Threads

```bash
time feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/lab.txt \
  -t 20 \
  --no-recursion
```

Compare the results.

### Experiment Table

| Metric | 5 Threads | 10 Threads | 20 Threads |
|---|---|---|---|
| Execution Time | | | |
| Result Count | | | |
| Connection Errors | | | |
| CPU Usage | | | |
| Memory Usage | | | |

### Analysis Questions

1. Did execution time decrease?
2. Did resource consumption increase?
3. Did the number of errors change?
4. Did the target remain responsive?
5. Which configuration provided the best balance?

Do not assume the highest thread count is the best configuration.

---

## 12. Practical Lab — Multiple Local Targets

### Objective

Understand the difference between scanning one target with multiple threads and scanning multiple targets using parallel instances.

Use only local applications that you control.

### Step 1 — Prepare Targets

Create `targets.txt`:

```text
http://127.0.0.1:8080
http://127.0.0.1:8081
```

Make sure both applications are running.

### Step 2 — Run Parallel Scanning

```bash
cat targets.txt | feroxbuster \
  --stdin \
  --parallel 2 \
  -w ./wordlists/lab.txt
```

### Step 3 — Observe

Record:

- Number of targets
- Number of child instances
- Results from each target
- Resource consumption
- Errors

### Step 4 — Compare

Compare the experiment with a scan that processes each target separately.

Explain the operational differences.

---

## 13. Common Mistakes

### Mistake 1: Treating `-t` and `-L` as the Same Option

They control different aspects of scanning.

**Better approach:** Understand thread count and concurrent directory scan limits separately.

### Mistake 2: Assuming `--parallel` Controls Threads

It controls parallel child instances for URLs supplied through standard input.

**Better approach:** Use the correct option for the intended level of concurrency.

### Mistake 3: Increasing All Concurrency Options Simultaneously

This makes performance changes difficult to analyze.

**Better approach:** Change one variable at a time.

### Mistake 4: Ignoring Recursive Workload

Recursive discovery can create additional scanning activity.

**Better approach:** Use appropriate recursion and directory scan limits.

### Mistake 5: Assuming Rate Limits Are Always Global

Feroxbuster's `--rate-limit` applies per directory scan.

**Better approach:** Consider the number of concurrent directory scans when estimating total request activity.

### Mistake 6: Ignoring Target Capacity

An overloaded target may return errors or become unavailable.

**Better approach:** Use conservative settings and monitor target responsiveness.

---

## 14. Best Practices

- Begin with conservative thread settings.
- Measure before increasing concurrency.
- Understand the difference between `-t`, `-L`, and `--parallel`.
- Consider recursion when estimating total workload.
- Use rate limiting when appropriate.
- Monitor local resource consumption.
- Monitor target responsiveness.
- Avoid changing several performance options simultaneously.
- Use small wordlists during initial experiments.
- Document the configuration used in each scan.
- Perform testing only in authorized environments.

---

## 15. Knowledge Check

Answer the following questions:

1. What is concurrency?
2. How does concurrency differ from parallelism?
3. Why can concurrent scanning improve throughput?
4. What does `-t` control?
5. What does `-L` control?
6. What does `--parallel` control?
7. Why are these three options not interchangeable?
8. How does recursive scanning affect resource consumption?
9. What is the difference between concurrency and request rate?
10. Why can a high thread count reduce scanning efficiency?
11. How does `--rate-limit` interact with multiple directory scans?
12. What measurements should be collected during a performance experiment?

### Advanced Challenge

You are scanning two local applications.

Your configuration is:

```bash
feroxbuster \
  --stdin \
  --parallel 2 \
  -t 10 \
  -L 2 \
  --rate-limit 10 \
  -w ./wordlists/lab.txt
```

Answer:

1. What does `--parallel 2` control?
2. What does `-t 10` control?
3. What does `-L 2` control?
4. Does `--rate-limit 10` guarantee a maximum of 10 requests per second across all instances?
5. What resources could become bottlenecks?
6. How would you determine whether this configuration is appropriate?

---

## 16. Lesson Summary

In this lesson, we explored Feroxbuster's concurrent scanning model.

Key concepts:

- Concurrency allows multiple operations to remain in progress.
- Parallelism refers to simultaneous execution.
- `-t` controls thread count.
- `-L` controls concurrent directory scans.
- `--parallel` controls parallel child instances for URLs supplied through standard input.
- Recursive scanning can increase the workload.
- Rate limiting and concurrency influence request activity differently.
- CPU, memory, network, and target capacity affect performance.
- Benchmarking is more reliable than guessing.

The most important principle is to optimize for stable and effective discovery rather than maximum request volume.

---

## 17. References

- [Feroxbuster Official Repository](https://github.com/epi052/feroxbuster)
- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster Command-Line Reference](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster Source Code](https://github.com/epi052/feroxbuster/tree/main/src)
- [Rust Official Documentation](https://doc.rust-lang.org/book/)
- [Tokio Documentation](https://docs.rs/tokio/latest/tokio/)

---

## Next Lesson

**05 — Directory and File Discovery**

In the next lesson, we will move from scanning architecture to the discovery engine.

We will examine how directory and file candidates are generated, how resource names are tested, and how different discovery strategies affect the results.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
