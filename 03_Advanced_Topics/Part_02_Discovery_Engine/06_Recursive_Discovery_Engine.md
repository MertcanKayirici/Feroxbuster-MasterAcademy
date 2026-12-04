
# 06 — Recursive Discovery Engine

## Introduction

Recursive discovery is one of Feroxbuster's most important capabilities.

Instead of scanning only the initial target directory, Feroxbuster can discover directories and initiate additional scans against them.

This creates a discovery process in which newly identified directories become additional scanning targets.

For example:

```text
/
├── admin/
│   ├── users/
│   └── settings/
├── api/
│   └── v1/
└── assets/
    └── images/
```

A scan beginning at `/` may discover `/admin`, `/api`, and `/assets`.

With recursion enabled, these directories can become new scan locations.

This lesson explores recursive discovery, recursion depth, scope restrictions, and the relationship between recursion and scan management.

---

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain recursive discovery.
- Understand how discovered directories become additional scan targets.
- Configure recursion depth.
- Distinguish unlimited recursion from disabled recursion.
- Understand forced recursion.
- Explain how recursion interacts with response filtering.
- Control recursive scan scope.
- Analyze recursive scanning workload.
- Perform recursive discovery in a local lab.

---

## 1. What Is Recursive Discovery?

Recursive discovery is the process of scanning additional directories discovered during an initial enumeration.

Consider this initial target:

```text
http://127.0.0.1:8080
```

The scanner discovers:

```text
/admin
/api
/assets
```

Instead of stopping after these discoveries, recursive scanning can initiate additional scans:

```text
/admin
/api
/assets
```

Suppose the `/admin` scan discovers:

```text
/admin/users
/admin/settings
```

Those directories may also become scan targets.

### Conceptual Workflow

```text
Initial Target
     |
     v
  Scan Root
     |
     v
Discover Directories
     |
     +------> /admin
     |
     +------> /api
     |
     +------> /assets
                |
                v
       Additional Directory Scans
                |
                v
       Discover More Directories
                |
                v
          Continue Recursion
```

This is a conceptual representation of the discovery process, not an exact internal source-code call graph.

---

## 2. Why Is Recursion Important?

Without recursion, a scanner may identify a directory but never investigate its contents.

Example:

```text
/admin
```

The directory may contain:

```text
/admin/users
/admin/settings
/admin/logs
/admin/reports
```

A root-level scan alone may not identify these nested resources.

Recursive scanning expands the search into discovered directories.

### Non-Recursive vs. Recursive Discovery

| Feature | Non-Recursive | Recursive |
|---|---|---|
| Initial target scanned | Yes | Yes |
| Discovered directories scanned | No | Yes |
| Nested resources discovered | Limited | Expanded |
| Request workload | Lower | Potentially higher |
| Scan complexity | Simpler | More complex |

---

## 3. Enabling and Disabling Recursion

Recursive scanning is enabled by default.

To explicitly disable it, use:

```text
-n, --no-recursion
```

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --no-recursion
```

This scans the supplied target without recursively scanning discovered directories.

To enable recursion, simply omit `--no-recursion`.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt
```

---

## 4. Understanding Recursion Depth

Recursion depth controls how deeply Feroxbuster follows discovered directories.

The relevant option is:

```text
-d, --depth <RECURSION_DEPTH>
```

The documented default depth is `4`.

A depth of `0` means unlimited recursion.

### Example: Depth 1

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --depth 1
```

Conceptually:

```text
/
├── admin/
├── api/
└── assets/
```

The scan investigates the root and the first level of discovered directories.

### Example: Depth 2

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --depth 2
```

Conceptually:

```text
/
├── admin/
│   ├── users/
│   └── settings/
├── api/
│   └── v1/
└── assets/
    └── images/
```

The scan can continue into the next directory level.

### Example: Unlimited Recursion

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --depth 0
```

A depth of `0` allows unlimited recursion, subject to other scan restrictions and operational conditions.

### Important Distinction

| Setting | Meaning |
|---|---|
| `--no-recursion` | Disable recursive scanning |
| `--depth 1` | Limit recursion to one level |
| `--depth 2` | Allow two levels |
| `--depth 4` | Default maximum depth |
| `--depth 0` | Unlimited recursion |

Do not confuse unlimited recursion with disabled recursion.

---

## 5. How Discovered Directories Become New Scan Targets

Consider the following example.

Initial target:

```text
http://127.0.0.1:8080
```

The scanner identifies:

```text
/admin
/api
```

These discoveries may initiate additional scans.

The new scan targets become:

```text
http://127.0.0.1:8080/admin
http://127.0.0.1:8080/api
```

Each scan can use the configured wordlist to identify additional candidate paths.

For example:

```text
/admin
    |
    +-- /admin/users
    |
    +-- /admin/settings

/api
    |
    +-- /api/v1
    |
    +-- /api/docs
```

The process continues until recursion depth or another applicable restriction prevents additional scanning.

### Important Concept

Recursive discovery expands the number of scan locations.

It does not mean that every discovered URL is automatically a directory.

The scanner's discovery and recursion rules determine which findings are eligible for further scanning.

---

## 6. Forced Recursion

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
  -w ./wordlists/common.txt \
  --force-recursion \
  --depth 2
```

### Normal Recursion vs. Forced Recursion

| Behavior | Normal Recursion | Forced Recursion |
|---|---|---|
| Uses normal recursion eligibility | Yes | No, forces attempts |
| Attempts recursion on all found endpoints | Not necessarily | Yes |
| Respects depth limit | Yes | Yes |
| Can increase workload | Yes | Yes, potentially more |

Forced recursion can be useful when an application uses unusual routing behavior.

However, it can generate unnecessary requests when many discovered endpoints are not useful directory locations.

Use it deliberately.

---

## 7. Recursion and Response Filtering

Filtering determines which responses are displayed or excluded.

Recursion determines which discovered locations can become additional scan targets.

These are related, but they are not the same operation.

### Example

Suppose a scan produces:

```text
/admin       200
/api         301
/backup      403
/missing     404
```

A filter configuration may hide some responses from normal output.

However, it is incorrect to assume that every hidden result automatically prevents recursion, or that every displayed result automatically triggers recursion.

The exact outcome depends on Feroxbuster's discovery and recursion eligibility logic.

### Status Code Filters

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --filter-status 404
```

This excludes responses with the specified status code from normal result reporting.

### Allow-List Example

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --status-codes 200 301 302 403
```

This configures the status codes to include.

### Investigation Principle

When studying recursion behavior:

1. Establish the target's baseline responses.
2. Run a recursive scan without custom filters.
3. Record discovered directories.
4. Repeat with a controlled filter.
5. Compare output and additional scan activity.
6. Avoid assuming that output visibility alone describes internal scan behavior.

---

## 8. Recursion Scope and Exclusions

Recursive scanning can expand beyond the paths you initially expect.

Feroxbuster provides options to control scan scope.

### Excluding URLs

```text
--dont-scan <URL>...
```

This excludes specified URLs or regular expression patterns from recursion and scanning.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --dont-scan http://127.0.0.1:8080/uploads
```

### Adding In-Scope Locations

```text
--scope <URL>...
```

This adds additional domains or URLs to the allowed scanning scope.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --scope http://127.0.0.1:8080
```

Use scope configuration carefully.

An additional scope entry should only be added when the target owner has explicitly authorized testing that location.

### Scope Management Principles

- Define the authorized target boundary.
- Exclude irrelevant paths when necessary.
- Avoid unintended external requests.
- Review discovered redirects and links.
- Do not treat an application's links as permission to test another system.

---

## 9. Recursive Discovery and Link Extraction

Feroxbuster can discover paths through response content.

The relevant option is:

```text
--dont-extract-links
```

This disables link extraction from response bodies.

Link extraction and recursion are distinct mechanisms:

| Mechanism | Purpose |
|---|---|
| Wordlist discovery | Generates candidate paths from wordlist entries |
| Link extraction | Identifies links in response content |
| Recursive scanning | Scans additional discovered locations |
| Extension collection | Adds discovered extensions to the extension set |

### Example

An HTML response contains:

```html
<a href="/admin">Admin</a>
<a href="/api/">API</a>
<a href="/docs/">Documentation</a>
```

Link extraction may identify these paths.

Recursive scanning may then investigate eligible discovered directories.

### Disabling Link Extraction

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --dont-extract-links
```

This does not disable recursive scanning itself.

It disables one source of response-derived discovery.

---

## 10. Recursion and Resource Consumption

Recursive scanning can significantly increase the number of requests.

Consider:

```text
/
├── admin/
├── api/
├── assets/
├── backup/
└── uploads/
```

If several directories are discovered, each may initiate additional scanning work.

The workload depends on:

- Number of discovered directories
- Wordlist size
- Extension count
- Recursion depth
- Concurrent scan configuration
- Response behavior
- Network latency
- Server capacity

### Example Workload

Assume a hypothetical scan has:

- 1,000 wordlist entries
- 5 discovered directories
- 3 extension variants

The total workload can become substantially larger than a simple root-only scan.

This is an illustrative model, not an exact Feroxbuster request-count formula.

### Controlling Concurrent Scans

Feroxbuster provides:

```text
-L, --scan-limit <SCAN_LIMIT>
```

This limits the total number of concurrent directory scans.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --depth 3 \
  --scan-limit 2
```

The number of concurrent scans is different from the number of request threads.

```text
-t = Concurrent threads
-L = Concurrent directory scans
```

These options control different aspects of workload.

### Rate Limiting

```text
--rate-limit <RATE_LIMIT>
```

This limits requests per second per directory scan.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --depth 3 \
  --rate-limit 20
```

Remember that the rate limit is per directory scan, not a guaranteed global rate limit across all concurrent scans.

---

## 11. Recursive Discovery Strategies

Different applications require different recursion strategies.

### Strategy A — Shallow Discovery

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --depth 1
```

Useful when:

- The application has a simple directory structure.
- You want an initial overview.
- You need to limit request volume.

### Strategy B — Controlled Deep Discovery

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --depth 3 \
  --scan-limit 2
```

Useful when:

- The application has nested directories.
- You want deeper coverage.
- You need to control concurrent directory scans.

### Strategy C — Forced Recursion

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --force-recursion \
  --depth 2
```

Useful when:

- The application uses unusual endpoint structures.
- Normal recursion eligibility may miss relevant locations.
- You have a controlled environment for investigating behavior.

### Strategy D — Non-Recursive Baseline

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --no-recursion
```

Useful when:

- Establishing a baseline.
- Comparing root-level discoveries.
- Troubleshooting recursive behavior.

---

## 12. Practical Lab

### Lab Objective

Observe how Feroxbuster expands discovery through recursive scanning.

### Environment

Use a local web application that you own or have explicit permission to test.

Target:

```text
http://127.0.0.1:8080
```

Example application structure:

```text
/
├── admin/
│   ├── users/
│   └── settings/
├── api/
│   └── v1/
└── assets/
    └── images/
```

Create a wordlist:

```text
admin
api
assets
users
settings
v1
images
```

Save it as:

```text
recursive-lab.txt
```

### Exercise 1 — Non-Recursive Scan

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./recursive-lab.txt \
  --no-recursion
```

Record the discovered paths.

### Exercise 2 — Depth 1

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./recursive-lab.txt \
  --depth 1
```

Compare the results with Exercise 1.

### Exercise 3 — Depth 2

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./recursive-lab.txt \
  --depth 2
```

Identify any additional nested discoveries.

### Exercise 4 — Unlimited Recursion

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./recursive-lab.txt \
  --depth 0
```

Only perform this exercise against a controlled local target.

Observe how the scan behaves when no finite recursion depth is configured.

### Exercise 5 — Forced Recursion

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./recursive-lab.txt \
  --force-recursion \
  --depth 2
```

Compare its behavior with normal recursion.

### Exercise 6 — Scan Management

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./recursive-lab.txt \
  --depth 3 \
  --scan-limit 2 \
  --threads 20
```

Observe the relationship between:

- Concurrent threads
- Concurrent directory scans
- Total scan duration
- Number of discovered directories

---

## 13. Troubleshooting Recursive Scans

### Problem 1: No Nested Directories Are Discovered

Possible causes:

- Recursion is disabled.
- The configured depth is too low.
- The wordlist does not contain relevant paths.
- The server returns unexpected responses.
- Discovered endpoints are not eligible for recursion.

Investigation:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./recursive-lab.txt \
  --depth 3 \
  -vv
```

### Problem 2: The Scan Takes Too Long

Possible causes:

- Large wordlists
- Many discovered directories
- Excessive extension combinations
- High response latency
- Unlimited recursion

Possible adjustments:

```bash
--depth 2
--scan-limit 2
--rate-limit 20
```

### Problem 3: Too Many Requests Are Generated

Possible causes:

- Unlimited recursion
- Forced recursion
- Large candidate lists
- Excessive dynamic discovery

Use controlled recursion depth and review the wordlist.

### Problem 4: Some Paths Are Not Scanned

Investigate:

- Recursion depth
- `--dont-scan` exclusions
- Scope configuration
- Response behavior
- Whether the endpoint qualifies for recursion

Do not assume that a missing scan target is necessarily a tool failure.

---

## 14. Common Mistakes

### Mistake 1: Confusing Depth 0 with No Recursion

A depth of `0` means unlimited recursion.

**Correct approach:** Use `--no-recursion` to disable recursion.

### Mistake 2: Using Unlimited Recursion Without Understanding the Target

Unlimited recursion can produce a very large workload.

**Correct approach:** Start with a controlled depth.

### Mistake 3: Confusing Threads with Directory Scans

Threads and concurrent directory scans are separate controls.

**Correct approach:** Understand `-t` and `-L` independently.

### Mistake 4: Assuming Every Finding Triggers Recursion

Not every discovered endpoint necessarily becomes a recursive scan target.

**Correct approach:** Understand the tool's recursion eligibility behavior.

### Mistake 5: Confusing Link Extraction with Recursion

Link extraction identifies paths from response content. Recursion expands scanning into eligible locations.

**Correct approach:** Treat them as separate discovery mechanisms.

### Mistake 6: Ignoring Scan Scope

Recursive discovery can encounter paths outside the intended assessment boundary.

**Correct approach:** Define and enforce authorized scope.

---

## 15. Best Practices

- Begin with a non-recursive baseline when troubleshooting.
- Use a shallow depth for initial discovery.
- Increase depth gradually.
- Avoid unlimited recursion unless justified.
- Use `--scan-limit` to manage concurrent directory scans.
- Use `--rate-limit` to reduce request pressure per directory scan.
- Investigate why directories are or are not being scanned.
- Understand the difference between link extraction and recursion.
- Review exclusions and scope configuration.
- Record the exact scan configuration for reproducibility.
- Test only against authorized targets.

---

## 16. Knowledge Check

Answer these questions without looking back at the lesson.

1. What is recursive discovery?
2. Why is recursion useful during content discovery?
3. Is recursion enabled by default?
4. Which option disables recursion?
5. What does `--depth 0` mean?
6. What is the documented default recursion depth?
7. What does `--force-recursion` change?
8. Does forced recursion ignore the configured depth?
9. What is the difference between link extraction and recursive scanning?
10. What does `--dont-scan` control?
11. What does `--scope` control?
12. What is the difference between `-t` and `-L`?
13. Is `--rate-limit` a guaranteed global rate limit?
14. Why can unlimited recursion increase scan workload?

### Advanced Challenge

You are scanning an authorized local application.

The initial scan discovers:

```text
/admin
/api
/assets
```

The `/admin` scan discovers:

```text
/admin/users
/admin/settings
```

The `/api` scan discovers:

```text
/api/v1
/api/docs
```

Answer:

1. Draw the recursive discovery tree.
2. Which paths are discovered at the first level?
3. Which paths are discovered at the second level?
4. What would change if the depth were set to `1`?
5. What would change if `--no-recursion` were used?
6. Why might `--force-recursion` increase workload?
7. How would you limit concurrent directory scans?
8. Why should you avoid assuming that filtered output fully describes recursive scan behavior?

---

## 17. Lesson Summary

In this lesson, we examined Feroxbuster's recursive discovery model.

You learned:

- How recursive discovery expands scanning.
- How discovered directories become additional scan locations.
- How recursion depth controls scan expansion.
- Why depth `0` means unlimited recursion.
- How `--no-recursion` disables recursive scanning.
- How `--force-recursion` changes recursion attempts.
- How link extraction differs from recursion.
- How scan scope and exclusions work.
- How concurrency and rate limiting affect recursive workloads.

The central principle is:

**Recursive discovery expands coverage, but every additional scan location increases the potential workload.**

Effective scanning requires balancing discovery depth, target scope, and available resources.

---

## 18. References

- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster Command-Line Reference](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster Official Repository](https://github.com/epi052/feroxbuster)
- [Feroxbuster Source Code](https://github.com/epi052/feroxbuster/tree/main/src)
- [Feroxbuster Examples](https://epi052.github.io/feroxbuster-docs/docs/examples/)

---

## Next Lesson

**07 — Wordlist Processing**

In the next lesson, we will examine how wordlists influence candidate generation, how wordlist quality affects discovery, and how to organize and optimize wordlists for efficient enumeration.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
