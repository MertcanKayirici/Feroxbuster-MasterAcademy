
# Recursion Options Reference

## 1. Introduction

Recursion is one of Feroxbuster's core capabilities.

It allows Feroxbuster to discover directories and continue scanning inside them automatically.

For example, an initial scan may discover:

```text
/admin
/uploads
/assets
```

With recursion enabled, Feroxbuster can continue scanning:

```text
/admin/users
/admin/settings
/uploads/images
/uploads/documents
/assets/css
/assets/js
```

This process helps discover resources located several directory levels below the initial target.

Recursion should be configured carefully because deeper scans can generate significantly more HTTP requests.

---

## 2. How Recursion Works

Feroxbuster performs content discovery using a wordlist.

When it identifies a directory or another eligible endpoint, it can initiate additional scans against that location.

Conceptual example:

```text
http://127.0.0.1:8000/
│
├── admin/
│   ├── users/
│   └── settings/
│
├── uploads/
│   ├── images/
│   └── documents/
│
└── assets/
    ├── css/
    └── js/
```

The scanner can discover paths at multiple levels without requiring every directory to be specified manually.

**Important:** This is a conceptual representation. Actual recursion depends on discovered responses, filtering, scope restrictions, and scan configuration.

---

## 3. Enable or Disable Recursion

Recursion is enabled by default.

### 3.1 Default recursive scan

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt
```

Feroxbuster can recursively scan discovered directories.

### 3.2 Disable recursion

Use `-n` or `--no-recursion`:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --no-recursion
```

This performs discovery without recursively scanning discovered locations.

### When should recursion be disabled?

- When performing a quick initial scan.
- When you only need top-level paths.
- When the target has strict request limits.
- When you want to investigate directories separately.
- When you need to reduce the number of concurrent scans.

---

## 4. Control Recursion Depth

Use `-d` or `--depth` to control the maximum recursion depth.

The default depth is `4`.

A depth of `0` means unlimited recursion.

### 4.1 Limit depth to one level

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -d 1
```

### 4.2 Limit depth to two levels

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -d 2
```

### 4.3 Limit depth to three levels

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -d 3
```

### 4.4 Unlimited recursion

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -d 0
```

Use unlimited recursion carefully. Large or complex applications can generate substantial traffic.

### Depth reference

| Value | Meaning |
|---|---|
| `0` | Unlimited recursion |
| `1` | Maximum depth of one |
| `2` | Maximum depth of two |
| `3` | Maximum depth of three |
| `4` | Default maximum depth |

---

## 5. Force Recursion

Use `--force-recursion` to force recursion attempts on all found endpoints.

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --force-recursion
```

Normally, Feroxbuster uses its response handling and heuristics to determine which discovered endpoints should be recursively scanned.

`--force-recursion` changes this behavior by forcing recursion attempts on found endpoints.

### Important considerations

- The configured recursion depth still applies.
- More endpoints may generate additional scan activity.
- Not every discovered endpoint necessarily represents a useful directory.
- Forced recursion can increase unnecessary requests.

Use this option when you have a specific reason to explore endpoints more aggressively.

---

## 6. Scan Directory Listings

Use `--scan-dir-listings` to force scans to recurse into directory listings.

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --scan-dir-listings
```

This option is useful when directory-listing responses are present and you want Feroxbuster to attempt further discovery within them.

### Why can this matter?

Some web servers expose directory listings containing links to files and subdirectories.

A directory listing may reveal resources that are not obvious from the original wordlist.

**Note:** This option does not mean Feroxbuster downloads and recursively analyzes every file in a directory listing. It controls recursion behavior for directory-listing responses.

---

## 7. Extract Links from Responses

Feroxbuster can extract links from response bodies, including HTML and JavaScript content.

These discovered links can contribute additional URLs to the scanning process.

### Disable link extraction

Use `--dont-extract-links`:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --dont-extract-links
```

### When is this useful?

- When you want to reduce additional URL discovery.
- When you need more predictable scan behavior.
- When response bodies contain many irrelevant links.
- When you want to compare wordlist-based discovery with link-based discovery.

### Important distinction

Link extraction and wordlist-based recursion are related discovery capabilities, but they are not identical.

Disabling link extraction does not disable recursion itself.

---

## 8. Exclude URLs from Scanning

Use `--dont-scan` to exclude specific URLs or regular-expression patterns from recursion and scanning.

### Example: Exclude a specific URL

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --dont-scan http://127.0.0.1:8000/logout
```

### Example: Exclude a URL pattern

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --dont-scan "/logout.*"
```

### Why use exclusions?

Some paths may:

- Trigger logout actions.
- Start expensive operations.
- Generate unnecessary traffic.
- Lead to irrelevant application areas.
- Be explicitly excluded by the assessment scope.

Review exclusion patterns carefully to avoid accidentally excluding useful resources.

---

## 9. Control Concurrent Directory Scans

Recursion can create multiple directory scans.

Use `-L` or `--scan-limit` to limit the total number of concurrent scans.

### Example: Limit concurrent scans to two

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -L 2
```

### Example: Limit concurrent scans to five

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --scan-limit 5
```

The default value is `0`, meaning no explicit scan limit.

### Important distinction

`--scan-limit` controls concurrent directory scans.

It is different from:

- `-t` / `--threads`: Number of concurrent threads.
- `--parallel`: Number of parallel child Feroxbuster instances when URLs are supplied through standard input.

These options control different levels of concurrency.

---

## 10. Recursion and Request Rate

Recursive scans can increase the overall number of requests sent to a target.

Use `--rate-limit` to limit requests per second for each directory scan.

### Example

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --rate-limit 10
```

### Combining scan limits and rate limits

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -L 2 \
  --rate-limit 10
```

**Important:** The rate limit is applied per directory scan. Multiple concurrent directory scans can therefore increase the aggregate request rate.

Do not assume that `--rate-limit 10` guarantees a maximum of ten requests per second across every active scan.

---

## 11. Practical Recursion Profiles

### Profile A: Quick top-level discovery

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --no-recursion
```

Useful when you only need the initial directory structure.

### Profile B: Shallow recursion

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -d 2
```

Useful for controlled discovery with limited depth.

### Profile C: Deeper recursion

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -d 4
```

Useful when deeper directory discovery is within the assessment scope.

### Profile D: Controlled concurrency

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -d 3 \
  -L 2 \
  --rate-limit 10
```

Useful when you want to limit concurrent directory scans and request rates.

### Profile E: Forced recursion

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --force-recursion \
  -d 2
```

Useful when you specifically want recursion attempts on all found endpoints while retaining a depth limit.

---

## 12. Recursion Options Quick Reference

| Option | Long option | Purpose |
|---|---|---|
| `-n` | `--no-recursion` | Disable recursive scanning |
| `-d` | `--depth` | Set maximum recursion depth |
| N/A | `--force-recursion` | Force recursion attempts on found endpoints |
| N/A | `--scan-dir-listings` | Force scans to recurse into directory listings |
| N/A | `--dont-extract-links` | Disable link extraction from response bodies |
| N/A | `--dont-scan` | Exclude URLs or regex patterns from scanning |
| `-L` | `--scan-limit` | Limit concurrent directory scans |
| N/A | `--rate-limit` | Limit requests per second per directory scan |

---

## 13. Common Mistakes

| Mistake | Why it matters | Better approach |
|---|---|---|
| Using unlimited recursion immediately | Can generate excessive requests | Start with a limited depth |
| Confusing depth with thread count | They control different behavior | Configure `-d` and `-t` separately |
| Assuming `-L` limits total requests per second | It limits concurrent directory scans | Use `--rate-limit` as well |
| Assuming `--rate-limit` is global | It applies per directory scan | Account for concurrent scans |
| Using forced recursion without a reason | Can create unnecessary scan activity | Enable it selectively |
| Disabling link extraction and assuming recursion is off | These are separate features | Use `--no-recursion` to disable recursion |
| Ignoring excluded paths | Sensitive or disruptive actions may be triggered | Review scope and use `--dont-scan` |

---

## 14. Best Practices

1. Start with the default recursion behavior or a shallow depth.
2. Increase recursion depth only when useful.
3. Use `--no-recursion` for top-level discovery.
4. Understand the difference between threads and concurrent directory scans.
5. Configure `--scan-limit` when controlling concurrent scans.
6. Remember that `--rate-limit` applies per directory scan.
7. Use `--dont-scan` for paths that should not be requested.
8. Enable forced recursion only when justified.
9. Monitor target performance and stop scans if they cause disruption.
10. Follow the authorized assessment scope and request-rate restrictions.

---

## 15. References

- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster Command-Line Options](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster Configuration File](https://epi052.github.io/feroxbuster-docs/configuration/ferox-config-toml/)
- [Feroxbuster GitHub Repository](https://github.com/epi052/feroxbuster)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
