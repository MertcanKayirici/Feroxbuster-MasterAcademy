
# 22. Recursive Scan Analysis

## Introduction

Recursive scanning is one of Feroxbuster's most powerful discovery capabilities.

When Feroxbuster discovers a directory, it can automatically scan that directory for additional files and subdirectories.

For example:

```text
/
├── admin/
│   ├── login.php
│   └── config/
│       └── backup.php
├── assets/
│   └── images/
└── uploads/
    └── documents/
```

A scan that discovers `/admin/` can continue by scanning that directory. If it discovers `/admin/config/`, another scan can follow.

This creates a discovery process in which newly discovered directories become additional scan targets.

However, recursion also introduces complexity:

- More HTTP requests.
- Additional concurrent directory scans.
- Increased resource consumption.
- Larger result sets.
- Potentially longer scan times.

In this lesson, we will analyze recursive scanning behavior and learn how to evaluate its impact.

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain how recursive discovery works.
- Understand parent and child directory scans.
- Analyze recursive scan depth.
- Understand how recursion affects request volume.
- Distinguish recursion depth from scan concurrency.
- Use Feroxbuster recursion options effectively.
- Identify recursion-related performance problems.
- Evaluate recursive scan results.

---

## 1. Understanding Recursive Discovery

A normal directory discovery scan checks paths from a wordlist against a target.

For example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt
```

A recursive scan can continue into directories discovered during the initial scan.

Consider this simplified discovery process:

```text
Initial Target
     |
     v
    /
     |
     +---- /admin/
     |        |
     |        +---- /admin/login.php
     |        |
     |        +---- /admin/config/
     |                    |
     |                    +---- /admin/config/backup.php
     |
     +---- /assets/
     |
     +---- /uploads/
```

The initial scan discovers directories.

Those directories can become additional scan targets.

This process continues according to the configured recursion depth and other scanning conditions.

### Important Concept

A recursive scan is not simply a single wordlist being applied once.

It can involve multiple directory scans, each generating additional discoveries.

---

## 2. Parent and Child Scans

To understand recursion, distinguish between the original scan and the scans created from discovered directories.

### Parent Scan

The initial scan starts against the original target.

Example:

```text
http://127.0.0.1:8000/
```

It may discover:

```text
/admin/
/assets/
/uploads/
```

### Child Scans

The discovered directories can become new scan targets.

For example:

```text
http://127.0.0.1:8000/admin/
http://127.0.0.1:8000/assets/
http://127.0.0.1:8000/uploads/
```

Each child scan can discover more resources.

### Example Discovery Tree

```text
/
├── admin/
│   ├── login.php
│   └── config/
│       └── settings.php
├── assets/
│   └── css/
│       └── style.css
└── uploads/
    └── images/
```

The tree represents a conceptual discovery structure.

It does not represent an exact internal Feroxbuster execution trace.

---

## 3. Controlling Recursion Depth

Feroxbuster provides the `-d` option:

```bash
-d
```

It controls the maximum recursion depth.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -d 2
```

This limits recursive discovery to the configured depth.

### Conceptual Depth Example

Consider:

```text
/
└── admin/
    └── config/
        └── backups/
            └── database.sql
```

A conceptual depth representation:

| Level | Path |
|---|---|
| 0 | `/` |
| 1 | `/admin/` |
| 2 | `/admin/config/` |
| 3 | `/admin/config/backups/` |

A depth limit of `2` prevents recursion from continuing beyond the configured level.

The original scan and recursion levels should be understood separately when interpreting the depth setting.

### Why Limit Depth?

A large depth can:

- Generate many additional requests.
- Discover deeply nested resources.
- Increase scan duration.
- Consume more memory and network resources.
- Produce a large amount of output.

Choose a depth based on the target and the purpose of the assessment.

---

## 4. Recursion and Request Volume

Recursive discovery can increase the number of requests significantly.

Consider a simplified model.

Assume:

- Each directory scan uses 100 wordlist entries.
- The initial scan discovers 3 directories.
- Each child scan discovers 2 additional directories.

A conceptual scan tree might look like this:

```text
Level 0: 1 scan
Level 1: 3 scans
Level 2: 6 scans
```

Total directory scans:

```text
1 + 3 + 6 = 10
```

If every scan processes 100 wordlist entries, the theoretical request count is:

```text
10 × 100 = 1000 requests
```

This is a simplified model.

Actual request counts can differ because of:

- Filtering.
- Failed requests.
- Redirect handling.
- Response handling.
- Wordlist processing.
- Recursion behavior.
- Other scan configuration.

### Key Principle

Recursion can multiply the work performed by a scan.

A small wordlist does not necessarily mean a small total request count when many directories are discovered.

---

## 5. Understanding Scan Concurrency

Feroxbuster provides options that control different aspects of concurrency.

Two important options are:

| Option | Purpose |
|---|---|
| `-t` | Controls the number of threads |
| `-L` | Controls the maximum number of concurrent directory scans |

These options are not interchangeable.

### 5.1 Thread Count: `-t`

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -t 20
```

The thread setting controls request-level concurrency within a scan.

Increasing thread count can improve throughput, but it can also increase resource usage and server load.

### 5.2 Scan Limit: `-L`

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -L 2
```

The scan limit controls how many directory scans can run concurrently.

This is particularly important when recursion discovers many directories.

### 5.3 Understanding the Difference

Consider:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -t 20 \
  -L 2
```

Conceptually:

- Each active directory scan can use the configured thread count.
- At most the configured number of directory scans can run concurrently.

Do not interpret `-t 20 -L 2` as a guaranteed total of exactly 40 active requests.

Actual concurrency depends on the implementation and current workload.

### Important Distinction: `--parallel`

Feroxbuster also provides:

```bash
--parallel
```

This option is intended for running parallel child Feroxbuster instances for URLs supplied through standard input.

It is not the same as:

- `-t`, which controls thread count.
- `-L`, which controls concurrent directory scans during scanning.

Do not confuse these three controls.

---

## 6. Recursive Scanning and Rate Limiting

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

### Important Consideration

The rate limit applies per directory scan.

When multiple directory scans run concurrently, the aggregate request rate can be higher than the configured per-scan limit.

For example, if several directory scans are active, each can contribute requests within its own rate limit.

Therefore:

- `--rate-limit` controls request rate per directory scan.
- `-L` controls concurrent directory scans.
- `-t` controls thread count.

These settings should be considered together.

### Practical Recommendation

When investigating a resource-sensitive target:

1. Start with conservative concurrency.
2. Use a reasonable rate limit.
3. Observe response times and errors.
4. Increase concurrency only when justified.
5. Avoid overwhelming the target.

---

## 7. Automatic Performance Controls

Feroxbuster provides additional options that can influence scan behavior.

### 7.1 Automatic Tuning

```bash
--auto-tune
```

This option attempts to reduce request rate when necessary.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  --auto-tune
```

It can be useful when the target becomes slow or starts returning errors under load.

### 7.2 Automatic Bail

```bash
--auto-bail
```

This option can stop a directory scan when excessive errors occur.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  --auto-bail
```

It can help avoid spending resources on scans that are producing excessive errors.

### Important Difference

`--auto-tune` and `--auto-bail` are performance and error-handling controls.

They are not wildcard-response calibration options.

---

## 8. Analyzing Recursive Scan Output

During a recursive scan, pay attention to:

- Newly discovered directories.
- URLs associated with each discovery.
- Repeated response patterns.
- Number of results.
- Errors and timeouts.
- Scan duration.
- Resource consumption.

Example command:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -d 2 \
  -t 10 \
  -L 2
```

### Questions to Ask

When reviewing the output:

1. Which directories were discovered first?
2. Which discoveries generated additional scans?
3. Did recursion reveal resources that a shallow scan missed?
4. Did deeper scans generate mostly irrelevant results?
5. Were there repeated errors?
6. Did scan duration increase significantly?

A successful recursive scan is not necessarily the scan with the most results.

The quality of the discoveries matters more than the raw result count.

---

## 9. Practical Lab 1: Observe Recursive Discovery

### Objective

Observe how discovering a directory can lead to additional scans.

### Requirements

Use a local application that contains nested directories.

Example structure:

```text
lab-web/
├── index.html
├── admin/
│   ├── index.html
│   └── config/
│       └── settings.html
├── assets/
│   └── css/
│       └── style.css
└── uploads/
    └── documents/
```

Start a local HTTP server from the appropriate directory:

```bash
python3 -m http.server 8000
```

### Tasks

Run a basic scan:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt
```

Then enable a recursion depth:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -d 2
```

Compare the results.

### Analysis Questions

- Were nested directories discovered?
- Did the recursive scan reveal additional files?
- Did the number of requests increase?
- Which discoveries were made only through recursion?

Actual discoveries depend on the wordlist and server configuration.

---

## 10. Practical Lab 2: Compare Recursion Depth

### Objective

Understand how recursion depth affects discovery.

Run three scans against the same local target.

Depth 1:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -d 1
```

Depth 2:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -d 2
```

Depth 3:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -d 3
```

Record:

| Depth | Discovered Directories | Additional Findings | Duration |
|---|---:|---:|---:|
| 1 | Measure | Measure | Measure |
| 2 | Measure | Measure | Measure |
| 3 | Measure | Measure | Measure |

### Analysis

Answer:

1. Which depth discovered the most resources?
2. How did scan duration change?
3. Did deeper recursion produce meaningful findings?
4. Was the additional scan effort justified?

---

## 11. Practical Lab 3: Compare Scan Concurrency

### Objective

Understand the effect of thread count and concurrent directory scans.

Use the same local target and wordlist for every experiment.

Experiment A:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -d 2 \
  -t 10 \
  -L 1
```

Experiment B:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -d 2 \
  -t 10 \
  -L 3
```

Experiment C:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -d 2 \
  -t 20 \
  -L 3
```

Record:

- Scan duration.
- Number of discovered resources.
- Number of errors.
- Server responsiveness.
- Resource consumption.

### Analysis

Consider:

- Did increasing `-L` affect scan duration?
- Did increasing `-t` affect throughput?
- Did higher concurrency produce more errors?
- Which configuration provided the best balance?

Do not assume that increasing concurrency always improves performance.

---

## 12. Practical Lab 4: Investigate Rate Limiting

### Objective

Understand how request-rate settings interact with recursive scans.

Run a conservative scan:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -d 2 \
  -L 2 \
  --rate-limit 5
```

Then compare it with:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -d 2 \
  -L 4 \
  --rate-limit 5
```

### Analysis

Observe:

1. Did the number of concurrent directory scans change?
2. Did the aggregate request rate change?
3. Did response times change?
4. Did the server return more errors?
5. Why does a per-directory rate limit not necessarily represent a global rate limit?

Use a local environment so that you can safely observe the effects.

---

## 13. Common Mistakes

### Mistake 1: Assuming Recursion Is Free

Every additional directory scan can generate more requests.

**Correction:** Estimate the potential request volume before increasing depth.

### Mistake 2: Confusing `-t` and `-L`

These options control different aspects of scanning.

**Correction:** Remember that `-t` controls threads and `-L` controls concurrent directory scans.

### Mistake 3: Confusing `--parallel` with Recursive Concurrency

`--parallel` is intended for parallel child instances processing URLs from standard input.

**Correction:** Use the appropriate option for the specific concurrency behavior you need.

### Mistake 4: Increasing Recursion Depth Without a Reason

Deeper scans may generate large amounts of irrelevant output.

**Correction:** Increase depth progressively.

### Mistake 5: Assuming Rate Limit Is Global

`--rate-limit` applies per directory scan.

**Correction:** Consider concurrent scans when estimating aggregate request volume.

### Mistake 6: Increasing Concurrency to Fix Every Slow Scan

Higher concurrency may increase errors or server load.

**Correction:** Investigate network conditions, response times, and target limitations first.

### Mistake 7: Ignoring Recursive Scan Errors

A scan may continue generating requests even when some directories are consistently failing.

**Correction:** Investigate error patterns and consider `--auto-bail` when appropriate.

---

## 14. Best Practices

- Start with a shallow recursive scan.
- Increase depth only when necessary.
- Understand the distinction between threads and directory scans.
- Consider aggregate request volume.
- Use conservative rate limits on sensitive systems.
- Monitor response times and errors.
- Validate important discoveries manually.
- Compare scan configurations using the same target and wordlist.
- Keep records of scan settings and results.
- Perform testing only against authorized systems.

---

## 15. Knowledge Check

Answer without looking back at the lesson.

### Question 1

What happens when Feroxbuster discovers a directory during recursive scanning?

### Question 2

What does the `-d` option control?

### Question 3

What is the difference between `-t` and `-L`?

### Question 4

What is the purpose of `--parallel`?

### Question 5

Why can recursive scanning significantly increase request volume?

### Question 6

Does `--rate-limit` represent a guaranteed global request limit across all concurrent directory scans?

### Question 7

What is the difference between `--auto-tune` and `--auto-bail`?

### Question 8

Why might a deeper recursive scan produce more noise without improving discovery quality?

---

## 16. Lesson Summary

In this lesson, you learned how to analyze recursive scanning behavior.

Key concepts:

- Parent and child scans.
- Recursive discovery trees.
- Recursion depth with `-d`.
- Thread count with `-t`.
- Concurrent directory scans with `-L`.
- Parallel child instances with `--parallel`.
- Per-directory rate limiting.
- Automatic performance controls.
- Recursive scan analysis and optimization.

The most important principle is:

**Recursive scanning expands discovery, but every additional scan must be balanced against time, resources, and target impact.**

---

## 17. References

- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster Command-Line Reference](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster Configuration Reference](https://epi052.github.io/feroxbuster-docs/configuration/ferox-config-toml/)
- [Feroxbuster GitHub Repository](https://github.com/epi052/feroxbuster)

---

## Next Lesson

**23. Performance Optimization**

In the next lesson, we will investigate scan performance, analyze bottlenecks, evaluate concurrency settings, and develop practical strategies for improving scanning efficiency without unnecessarily increasing target load.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
