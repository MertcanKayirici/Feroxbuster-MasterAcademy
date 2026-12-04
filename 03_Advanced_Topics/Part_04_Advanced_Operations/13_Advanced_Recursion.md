
# 13 — Advanced Recursion

## Introduction

Recursive scanning is one of Feroxbuster's most important capabilities.

Instead of scanning only the initial target directory, Feroxbuster can discover directories and continue scanning inside them.

For example:

```text
/
├── admin/
│   ├── config/
│   └── users/
├── api/
│   ├── v1/
│   └── v2/
└── assets/
    ├── css/
    └── js/
```

A basic scan may discover:

```text
/admin
/api
/assets
```

Recursive scanning can then investigate the discovered directories.

This creates a deeper view of the application's directory structure.

This lesson explores recursion depth, forced recursion, recursion control, and practical recursive discovery strategies.

---

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain recursive directory discovery.
- Understand how Feroxbuster creates additional directory scans.
- Configure recursion depth.
- Disable recursive scanning.
- Use forced recursion.
- Understand the relationship between recursion and concurrent scans.
- Identify recursion-related performance risks.
- Build controlled recursive scanning workflows.

---

## 1. Understanding Recursive Scanning

Recursive scanning means continuing discovery inside directories found during an initial scan.

Consider this example:

```text
http://127.0.0.1:8080/
```

The initial scan discovers:

```text
/admin
/api
/assets
```

Feroxbuster can initiate additional scans:

```text
http://127.0.0.1:8080/admin/
http://127.0.0.1:8080/api/
http://127.0.0.1:8080/assets/
```

Suppose the `/admin/` scan discovers:

```text
/admin/config
/admin/users
```

The process can continue:

```text
/admin/config/
/admin/users/
```

This process continues until the configured recursion depth is reached or no further recursive scans are initiated.

### Conceptual Structure

```text
/
├── admin/
│   ├── config/
│   │   └── database/
│   └── users/
├── api/
│   ├── v1/
│   └── v2/
└── assets/
    ├── css/
    └── js/
```

Each discovered directory may become the starting point for another scan.

---

## 2. How Recursion Works in Feroxbuster

Feroxbuster performs discovery against a target URL using a wordlist.

When a response identifies an endpoint that qualifies for recursion, Feroxbuster can create another directory scan.

Conceptually:

1. Start scanning the target.
2. Generate candidate paths from the wordlist.
3. Send HTTP requests.
4. Process the responses.
5. Identify endpoints eligible for recursion.
6. Create additional scans for discovered directories.
7. Continue until recursion limits or other scan conditions stop the process.

### Example

Initial target:

```text
http://127.0.0.1:8080/
```

Discovered directory:

```text
/admin/
```

New recursive scan:

```text
http://127.0.0.1:8080/admin/
```

Further discovery:

```text
/admin/config/
```

Another recursive scan may be initiated:

```text
http://127.0.0.1:8080/admin/config/
```

This allows Feroxbuster to explore nested directory structures automatically.

### Important

Recursive scanning does not mean that every discovered URL will always create another scan.

Recursion behavior depends on the endpoint, configuration, depth limit, and other scanning conditions.

---

## 3. Recursion Depth

Feroxbuster controls maximum recursion depth with:

```text
-d, --depth <RECURSION_DEPTH>
```

The default recursion depth is:

```text
4
```

A depth of `0` means unlimited recursion.

### Example 1 — Default Depth

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt
```

The default maximum recursion depth is four.

### Example 2 — Limit Depth to Two

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  -d 2
```

This limits recursion depth to two.

### Example 3 — Limit Depth to Three

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  --depth 3
```

This is equivalent to:

```bash
-d 3
```

### Example 4 — Unlimited Recursion

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  -d 0
```

A depth of zero removes the configured depth limit.

Use this carefully because deeply nested applications can generate substantial scan workloads.

### Depth Overview

| Configuration | Behavior |
|---|---|
| `-d 1` | Maximum recursion depth of one |
| `-d 2` | Maximum recursion depth of two |
| `-d 3` | Maximum recursion depth of three |
| `-d 4` | Default maximum depth |
| `-d 0` | Unlimited recursion |

---

## 4. Disabling Recursive Scanning

Sometimes you only want to inspect the initial target directory.

Feroxbuster provides:

```text
-n, --no-recursion
```

### Example

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  --no-recursion
```

This disables recursive directory scanning.

### When Is It Useful?

Use non-recursive scanning when:

- Establishing an initial baseline.
- Testing a small wordlist.
- Comparing top-level endpoints.
- Reducing scan workload.
- Investigating a specific directory separately.

### Important

`--no-recursion` disables recursive scanning. It does not prevent Feroxbuster from discovering paths in the initial scan.

---

## 5. Forced Recursion

Feroxbuster provides:

```text
--force-recursion
```

This option forces recursion attempts on all found endpoints.

It still respects the configured recursion depth.

### Example

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  --force-recursion \
  -d 3
```

This forces recursion attempts on discovered endpoints while retaining the maximum depth of three.

### Why Is This Useful?

Some applications have unusual endpoint structures.

An endpoint may be worth investigating recursively even when its response does not resemble a conventional directory.

Forced recursion can help explore these cases.

### Important Considerations

- It can increase the number of requests.
- It may create additional directory scans.
- It still respects recursion depth.
- It should be tested against a controlled target.
- It does not guarantee that every endpoint contains useful content.

---

## 6. Directory Scanning and File Discovery

Recursive scanning is primarily concerned with discovering and exploring directories.

File discovery is a related but different activity.

Example:

```text
/admin/
/admin/config.php
/admin/users.php
```

The directory `/admin/` can become a recursive scan target.

A file such as `/admin/config.php` is a discovered resource, but it should not automatically be treated as a directory.

### Practical Distinction

| Resource | Typical Purpose |
|---|---|
| `/admin/` | Directory discovery |
| `/admin/config.php` | File discovery |
| `/api/` | Directory discovery |
| `/api/users.json` | File discovery |

Feroxbuster also provides `--force-recursion` for cases where you want recursion attempts on all found endpoints.

Do not confuse discovering a file with discovering a directory.

---

## 7. Extracted Links and Recursive Discovery

Feroxbuster can extract links from response bodies.

The relevant options are:

```text
-e, --extract-links
--dont-extract-links
```

Link extraction is enabled by default.

### Extract Links

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  --extract-links
```

This enables link extraction from supported response content, including HTML and JavaScript.

### Disable Link Extraction

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  --dont-extract-links
```

This prevents link extraction from response bodies.

### Why Does This Matter?

A page may contain links to resources that are not present in the wordlist.

Link extraction can identify additional URLs and generate further requests.

### Important Distinction

Link extraction and directory recursion are related discovery capabilities, but they are not identical.

- Recursion explores discovered endpoints through additional scans.
- Link extraction discovers URLs from response content.

Do not assume that every extracted link becomes a recursive directory scan.

---

## 8. Recursion and Concurrent Scan Management

Recursive scanning can create multiple directory scans.

Consider:

```text
/
├── admin/
├── api/
├── assets/
├── backup/
└── config/
```

Several directories may be scanned concurrently.

Feroxbuster provides:

```text
-L, --scan-limit <SCAN_LIMIT>
```

This controls the maximum number of concurrent directory scans.

### Example — Limit Concurrent Scans

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  -L 3
```

This limits the number of concurrent scans to three.

### Default Behavior

The default scan limit is zero, meaning no explicit limit is imposed.

### Important Distinction

The following options control different things:

| Option | Controls |
|---|---|
| `-t` | Concurrent request threads |
| `-L` | Concurrent directory scans |
| `-d` | Maximum recursion depth |
| `--parallel` | Parallel child Feroxbuster instances for URLs supplied through stdin |

Do not confuse these settings.

For example, `-L 3` does not mean three HTTP requests per second.

It limits concurrent directory scans.

---

## 9. Recursion and Request Volume

Recursive discovery can increase request volume significantly.

Suppose the wordlist contains:

```text
1000 entries
```

The initial scan uses the wordlist against the root directory.

If several directories are discovered, additional scans may use the same wordlist against those directories.

### Conceptual Example

```text
Root scan:       1000 candidate paths
Admin scan:      1000 candidate paths
API scan:        1000 candidate paths
Assets scan:     1000 candidate paths
```

This example illustrates how recursive scanning can expand the workload.

Actual request volume depends on:

- Number of discovered endpoints
- Recursion depth
- Response behavior
- Filtering
- Wordlist size
- Scan limits
- Request errors
- Other configuration settings

### Rate Limiting

Feroxbuster provides:

```text
--rate-limit <RATE_LIMIT>
```

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  -d 3 \
  -L 3 \
  --rate-limit 10
```

The rate limit applies per directory scan.

With multiple concurrent directory scans, aggregate request rate can be higher than the configured per-scan value.

Use conservative settings for shared or production environments.

---

## 10. Practical Recursive Scanning Strategies

### Strategy 1 — Shallow Discovery

Start with a limited recursion depth.

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  -d 1
```

Useful for obtaining a quick overview.

### Strategy 2 — Controlled Deep Discovery

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  -d 3 \
  -L 3
```

This combines a depth limit with a concurrent scan limit.

### Strategy 3 — Top-Level Enumeration

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  -n
```

Useful for initial reconnaissance.

### Strategy 4 — Forced Recursion

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  --force-recursion \
  -d 2
```

Useful when investigating unusual endpoint structures.

### Strategy 5 — Conservative Recursive Discovery

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  -d 2 \
  -L 2 \
  --rate-limit 5 \
  -o ./results/recursive-scan.txt
```

This configuration is suitable for a controlled, lower-intensity lab exercise.

---

## 11. Practical Lab

### Lab Objective

Understand how recursion depth and scan limits affect directory discovery.

### Environment

Use a local application that you own or are authorized to test.

Target:

```text
http://127.0.0.1:8080
```

Wordlist:

```text
./wordlist.txt
```

### Exercise 1 — Non-Recursive Scan

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  --no-recursion
```

Record all discovered paths.

### Exercise 2 — Depth One

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  -d 1
```

Compare the results with Exercise 1.

### Exercise 3 — Depth Two

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  -d 2
```

Identify newly discovered nested paths.

### Exercise 4 — Limit Concurrent Scans

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  -d 2 \
  -L 2
```

Observe how the scan behaves with a concurrency limit.

### Exercise 5 — Forced Recursion

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  --force-recursion \
  -d 2
```

Compare the results with the normal recursive scan.

### Exercise 6 — Disable Link Extraction

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  --dont-extract-links
```

Observe whether extracted URLs affect the results.

### Exercise 7 — Compare Configurations

Create a table:

| Configuration | New Discoveries | Scan Behavior |
|---|---|---|
| `--no-recursion` | | |
| `-d 1` | | |
| `-d 2` | | |
| `-d 2 -L 2` | | |
| `--force-recursion -d 2` | | |
| `--dont-extract-links` | | |

Explain the differences.

---

## 12. Common Mistakes

### Mistake 1: Using Unlimited Recursion Without a Reason

A depth of zero means unlimited recursion.

This can create a large workload.

**Better approach:** Begin with a limited depth.

### Mistake 2: Confusing Depth with Scan Limit

`-d` controls recursion depth.

`-L` controls concurrent directory scans.

**Better approach:** Configure each according to its purpose.

### Mistake 3: Confusing Threads with Concurrent Scans

`-t` and `-L` are not interchangeable.

**Better approach:** Understand request concurrency versus directory scan concurrency.

### Mistake 4: Assuming Every File Is a Directory

A discovered file does not automatically represent a directory.

**Better approach:** Understand the endpoint type and use forced recursion only when appropriate.

### Mistake 5: Ignoring Link Extraction

Response content can reveal additional URLs.

**Better approach:** Understand whether link extraction is enabled and relevant to the assessment.

### Mistake 6: Using Aggressive Recursive Settings

Deep recursion and unrestricted concurrency can create unnecessary traffic.

**Better approach:** Use controlled depth, scan limits, and rate limits.

---

## 13. Best Practices

- Start with non-recursive or shallow discovery when establishing a baseline.
- Increase recursion depth gradually.
- Use `-d 0` only when unlimited recursion is justified.
- Use `-L` to control concurrent directory scans.
- Understand the difference between `-t`, `-L`, and `--parallel`.
- Use `--force-recursion` selectively.
- Understand link extraction behavior.
- Monitor request errors.
- Use rate limits appropriate to the environment.
- Save scan output for comparison.
- Test only against authorized targets.

---

## 14. Knowledge Check

Answer these questions without looking back.

1. What is recursive scanning?
2. How does Feroxbuster discover nested directories?
3. What does `-d` control?
4. What is the default recursion depth?
5. What does a depth of zero mean?
6. What does `--no-recursion` do?
7. What does `--force-recursion` do?
8. Does forced recursion ignore the configured depth?
9. What does `--extract-links` do?
10. What is the difference between link extraction and directory recursion?
11. What does `-L` control?
12. What does `-t` control?
13. Why can recursive scanning increase request volume?
14. Why should unlimited recursion be used carefully?

### Advanced Challenge

You are assessing an authorized local application.

The initial scan discovers:

```text
/admin/
/api/
/assets/
```

The `/admin/` scan discovers:

```text
/admin/config/
/admin/users/
```

The `/api/` scan discovers:

```text
/api/v1/
/api/v2/
```

Answer:

1. How would you limit discovery to two recursion levels?
2. How would you limit concurrent directory scans to two?
3. Which option disables recursion entirely?
4. Which option forces recursion attempts on all found endpoints?
5. What is the difference between `-t 20` and `-L 2`?
6. Why might `--rate-limit 5` not guarantee a total rate of five requests per second across all directory scans?
7. Which configuration would you choose for a conservative local lab?
8. How would you compare the results of different recursion settings?

---

## 15. Lesson Summary

In this lesson, we examined advanced recursive scanning in Feroxbuster.

You learned:

- Recursive directory discovery
- Recursion depth with `-d`
- Unlimited recursion with depth `0`
- Disabling recursion with `-n`
- Forced recursion
- Link extraction
- Concurrent directory scan management with `-L`
- Request concurrency with `-t`
- Rate limiting
- Practical recursive scanning strategies

The central principle is:

**Recursive scanning expands discovery beyond the initial directory, but depth and concurrency must be controlled to keep the process efficient and predictable.**

---

## 16. References

- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster Command-Line Reference](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster Configuration Documentation](https://docs.rs/feroxbuster/latest/feroxbuster/config/struct.Configuration.html)
- [Feroxbuster Parser Source Code](https://docs.rs/feroxbuster/latest/src/feroxbuster/parser.rs.html)
- [Feroxbuster Official Repository](https://github.com/epi052/feroxbuster)

---

## Next Lesson

**14 — Concurrency and Resource Management**

In the next lesson, we will examine request threads, concurrent directory scans, rate limits, resource consumption, and performance optimization.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
