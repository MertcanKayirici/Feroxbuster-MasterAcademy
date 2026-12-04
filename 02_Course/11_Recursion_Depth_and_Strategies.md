
# Feroxbuster Master Academy

# Course 02 — Core Usage and Scanning Techniques

# Lesson 11 — Recursion Depth and Strategies

## Course Information

| Field | Details |
|---|---|
| Course | Feroxbuster Master Academy |
| Course Number | 02 |
| Lesson | 11 |
| Difficulty | Beginner to Intermediate |
| Topic | Recursion Depth and Strategies |
| Tool | Feroxbuster |
| Estimated Time | 40–50 minutes |

---

## 1. Introduction

Recursive scanning allows Feroxbuster to explore directories discovered during content discovery.

However, deeper scanning is not always better.

A scan with unlimited recursion and a large wordlist can generate a substantial number of requests. This may increase scan duration, consume resources, and produce large amounts of output.

The goal is to choose a strategy that provides useful coverage without generating unnecessary traffic.

In this lesson, you will learn:

- How recursion depth affects scan behavior.
- How to choose an appropriate depth.
- How to plan multi-stage discovery.
- How wordlist size influences recursive scans.
- How to control concurrent scans.
- How to combine recursion with rate limiting.
- How to recognize when deeper scanning is useful.
- How to design practical scanning strategies.

---

## 2. Understanding Recursion Depth in Practice

The `-d` or `--depth` option controls the maximum recursion depth.

Basic syntax:

```bash
feroxbuster -u <TARGET_URL> -w <WORDLIST> -d <DEPTH>
```

The documented default recursion depth is `4`.

A depth of `0` means infinite recursion.

### 2.1 Understanding the Levels

Consider this example directory structure:

```text
/
└── company/
    └── departments/
        └── finance/
            └── reports/
                └── annual/
```

The conceptual levels are:

| Level | Path |
|---|---|
| Initial location | `/` |
| Depth 1 | `/company/` |
| Depth 2 | `/company/departments/` |
| Depth 3 | `/company/departments/finance/` |
| Depth 4 | `/company/departments/finance/reports/` |
| Depth 5 | `/company/departments/finance/reports/annual/` |

The table illustrates directory nesting. It does not mean that every path will necessarily be discovered.

### 2.2 Depth 1

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -d 1
```

Use this when you want limited recursive exploration.

### 2.3 Depth 2

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -d 2
```

This allows another level of recursive discovery.

### 2.4 Depth 4

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -d 4
```

This is the documented default.

### 2.5 Infinite Depth

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -d 0
```

This removes the configured recursion-depth limit.

It does not guarantee that every possible path will be discovered.

The scan still depends on the wordlist, server responses, recursion behavior, and other configuration options.

---

## 3. Choosing an Appropriate Recursion Depth

There is no universally correct recursion depth.

The appropriate value depends on the application and assessment objective.

### 3.1 When to Use Depth 1

Depth 1 is useful when:

- You want a quick initial assessment.
- The application has a relatively flat structure.
- You want to limit recursive expansion.
- You are testing a resource-constrained lab.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -d 1
```

### 3.2 When to Use Depth 2

Depth 2 can be useful when:

- The application contains a few nested modules.
- You want broader discovery than a single recursive level.
- Initial results indicate additional directories worth exploring.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -d 2
```

### 3.3 When to Use Depth 3 or 4

Deeper recursion may be appropriate when:

- The application has a complex directory structure.
- Initial results reveal several nested application areas.
- The authorized scope permits deeper discovery.
- You have enough time and resources for a broader scan.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -d 4
```

### 3.4 When to Use Infinite Recursion

Infinite recursion should be an intentional decision.

It may be useful in a controlled lab where:

- The application structure is known.
- The target is designed for testing.
- Request volume is manageable.
- You have no requirement to stop at a fixed depth.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w small.txt \
  -d 0
```

Do not use infinite recursion simply because it is available.

### 3.5 Depth Selection Table

| Situation | Suggested starting point |
|---|---|
| Quick initial discovery | Depth 1 |
| Small application | Depth 1–2 |
| Application with nested modules | Depth 2–3 |
| Complex authorized application | Depth 3–4 |
| Controlled recursive lab | Depth 0 when justified |

These are practical starting recommendations, not mandatory settings.

---

## 4. Understanding Scan Expansion

Recursive scanning can increase the number of requests significantly.

Consider a simplified scenario:

- One initial directory.
- Three directories discovered.
- Each directory is scanned with the same wordlist.
- The wordlist contains 500 entries.

The approximate number of candidate requests in the first two levels could look like this:

| Scan level | Number of scan locations | Entries per location | Candidate requests |
|---|---:|---:|---:|
| Initial | 1 | 500 | 500 |
| First recursive level | 3 | 500 | 1,500 |
| Total | 4 | 500 | 2,000 |

This is a simplified model.

Actual request counts depend on the number of discovered locations, scan behavior, filtering, link extraction, and other factors.

### 4.1 Why Expansion Matters

Suppose a scan discovers:

```text
/admin/
/api/
/uploads/
/assets/
```

Each discovered directory may lead to additional scanning.

If several nested directories are discovered, the total number of scan locations can grow.

This means that a recursive scan with a large wordlist may generate far more requests than the initial scan alone.

### 4.2 The Relationship Between Depth and Requests

In general:

- Increasing depth allows deeper exploration.
- More discovered directories can create more scan locations.
- Larger wordlists increase the number of candidates tested at each location.
- Higher concurrency can increase simultaneous activity.

**Important:** Depth alone does not determine the total request count.

---

## 5. Wordlist Size and Recursion Strategy

Wordlist size has a major influence on recursive scanning.

Consider three hypothetical lists:

| Wordlist | Entries |
|---|---:|
| Small | 500 |
| Medium | 10,000 |
| Large | 100,000 |

These values are illustrative.

### 5.1 Small Wordlist with Shallow Recursion

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w small.txt \
  -d 1
```

Advantages:

- Lower candidate volume.
- Faster initial exploration.
- Easier output analysis.
- Useful for basic discovery.

Disadvantages:

- Limited candidate coverage.
- May miss uncommon paths.

### 5.2 Medium Wordlist with Moderate Recursion

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w medium.txt \
  -d 2
```

Advantages:

- Broader discovery.
- More opportunities to identify nested resources.
- Useful for many controlled assessments.

Disadvantages:

- More requests.
- Longer execution time.
- Larger result sets.

### 5.3 Large Wordlist with Deep Recursion

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w large.txt \
  -d 4
```

Advantages:

- Broader candidate coverage.
- More opportunities to discover uncommon paths.

Disadvantages:

- Potentially very high request volume.
- Longer scan duration.
- More resource consumption.
- More results to review.
- Greater possibility of unnecessary traffic.

### 5.4 Recommended Approach

Do not automatically combine the largest wordlist with the deepest recursion.

A better approach is:

1. Start with a relevant small wordlist.
2. Use limited recursion.
3. Review the discoveries.
4. Identify promising application areas.
5. Expand the wordlist or depth only when necessary.

---

## 6. Multi-Stage Scanning Strategy

A multi-stage strategy separates discovery into manageable phases.

Instead of immediately running a large, deep scan, you gradually expand the assessment.

### Stage 1 — Initial Discovery

Start with a small, general-purpose wordlist.

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w small.txt \
  -d 1 \
  -o stage1-results.txt
```

Objectives:

- Identify common directories.
- Understand the application's top-level structure.
- Collect initial results.

### Stage 2 — Review Results

Inspect the saved output:

```bash
cat stage1-results.txt
```

Identify discovered application areas.

For example:

```text
/admin/
/api/
/uploads/
```

These results may indicate where deeper exploration is useful.

### Stage 3 — Expand Discovery

Use a more relevant wordlist and a greater recursion depth.

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w medium.txt \
  -d 2 \
  -o stage2-results.txt
```

Objectives:

- Explore nested paths.
- Identify additional application modules.
- Improve coverage.

### Stage 4 — Focused Assessment

If a particular application area is important, assess it separately within the authorized scope.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000/admin/ \
  -w admin-wordlist.txt \
  -d 2 \
  -o admin-results.txt
```

This focuses discovery on the admin path.

### Stage 5 — Compare Results

Review the saved outputs:

```bash
cat stage1-results.txt
cat stage2-results.txt
cat admin-results.txt
```

You can compare:

- Newly discovered paths.
- Previously identified resources.
- Different scan configurations.
- Changes in response behavior.

**Key takeaway:** Multi-stage scanning makes it easier to understand and control the discovery process.

---

## 7. Limiting Concurrent Scans

Feroxbuster provides the `-L` or `--scan-limit` option.

This controls the total number of concurrent scans.

Basic syntax:

```bash
feroxbuster -u <TARGET_URL> \
  -w <WORDLIST> \
  -L <SCAN_LIMIT>
```

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -d 3 \
  -L 2
```

This limits concurrent scans to two.

### 7.1 Why Use a Scan Limit?

A scan limit can help when:

- The target has limited resources.
- Recursive discovery creates many scan locations.
- You want more predictable scan activity.
- You are testing a sensitive application.
- You need to control simultaneous scan workloads.

### 7.2 Understanding the Default

The documented default is:

```text
--scan-limit 0
```

A value of `0` means no explicit concurrent scan limit is imposed.

This does not mean that the tool has unlimited network capacity. Other settings and system constraints still apply.

### 7.3 Scan Limit vs. Thread Count

These options are different:

| Option | Purpose |
|---|---|
| `-t` / `--threads` | Number of concurrent threads |
| `-L` / `--scan-limit` | Maximum number of concurrent scans |

Do not treat them as interchangeable.

A scan limit controls scan concurrency, while thread count controls the concurrent worker threads.

---

## 8. Rate Limiting and Recursive Scanning

Feroxbuster provides:

```text
--rate-limit
```

This limits the number of requests per second per directory.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -d 2 \
  --rate-limit 10
```

This configures a rate limit of 10 requests per second per directory.

### 8.1 Why Rate Limiting Matters

Rate limiting is useful when:

- Testing an application with limited capacity.
- Working in a shared lab.
- Avoiding excessive request volume.
- Following an organization's testing restrictions.
- Keeping scan activity predictable.

### 8.2 Rate Limit Is Per Directory

An important detail is that the rate limit applies per directory.

If multiple directories are scanned concurrently, the combined request rate can be higher than the configured per-directory limit.

For example:

```text
Directory A: 10 requests/second
Directory B: 10 requests/second
Directory C: 10 requests/second
```

The combined activity could reach approximately 30 requests per second.

This is an illustrative example, not a guaranteed throughput measurement.

### 8.3 Combining Rate Limit and Scan Limit

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -d 2 \
  --rate-limit 10 \
  -L 1
```

This configuration:

- Limits recursion depth to two.
- Limits requests to 10 per second per directory.
- Allows one concurrent scan.

Using one concurrent scan can make the per-directory rate limit easier to interpret as an overall rate ceiling for that scan process.

---

## 9. When Should You Use Force Recursion?

Feroxbuster provides:

```text
--force-recursion
```

This option forces recursion attempts on all discovered endpoints while respecting the configured recursion depth.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -d 2 \
  --force-recursion
```

### 9.1 Normal Recursion

Under normal behavior, Feroxbuster uses its discovery logic to determine when recursion should be attempted.

### 9.2 Forced Recursion

With `--force-recursion`, recursion attempts are forced on all found endpoints.

This can be useful in specific testing scenarios where you want to broaden recursive exploration.

### 9.3 Considerations

- It does not bypass the configured depth.
- It can increase scan volume.
- It may generate additional requests for endpoints that do not benefit from recursion.
- It should be used only when the behavior is understood.

Do not enable it by default without a clear reason.

---

## 10. Practical Strategy Comparison

Consider an authorized local application with the following structure:

```text
/
├── admin/
│   ├── users/
│   └── reports/
├── api/
│   └── v1/
├── assets/
│   ├── css/
│   └── js/
└── uploads/
    └── documents/
```

Here are four possible approaches.

### Strategy A — Quick Discovery

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w small.txt \
  -d 1
```

Use when you want an initial overview.

### Strategy B — Moderate Discovery

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w medium.txt \
  -d 2
```

Use when you need more coverage.

### Strategy C — Controlled Deep Discovery

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w medium.txt \
  -d 3 \
  --rate-limit 10 \
  -L 2
```

Use when deeper exploration is justified but scan activity should remain controlled.

### Strategy D — Focused Application Discovery

```bash
feroxbuster -u http://127.0.0.1:8000/admin/ \
  -w admin-wordlist.txt \
  -d 2
```

Use when you already know which application area deserves attention.

### Comparison

| Strategy | Wordlist | Depth | Primary objective |
|---|---|---:|---|
| A | Small | 1 | Initial overview |
| B | Medium | 2 | Broader discovery |
| C | Medium | 3 | Controlled deep discovery |
| D | Application-specific | 2 | Focused exploration |

No strategy is universally best. Choose based on the authorized scope and the information you already have.

---

## 11. Practical Lab — Compare Recursion Strategies

In this lab, you will use the local application created in Lesson 10.

### 11.1 Start the Lab Server

If the directory still exists:

```bash
cd ~/feroxbuster-lab
python3 -m http.server 8000
```

Keep the server running.

### 11.2 Create a Small Wordlist

In another terminal:

```bash
cat > ~/feroxbuster-lab/small.txt << 'EOF'
admin
users
settings
api
v1
uploads
documents
EOF
```

### 11.3 Run Strategy A

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/small.txt \
  -d 1 \
  -o ~/feroxbuster-lab/depth1.txt
```

### 11.4 Run Strategy B

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/small.txt \
  -d 2 \
  -o ~/feroxbuster-lab/depth2.txt
```

### 11.5 Run Strategy C

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/small.txt \
  -d 2 \
  --rate-limit 5 \
  -L 1 \
  -o ~/feroxbuster-lab/controlled.txt
```

### 11.6 Compare Results

Inspect the files:

```bash
cat ~/feroxbuster-lab/depth1.txt
cat ~/feroxbuster-lab/depth2.txt
cat ~/feroxbuster-lab/controlled.txt
```

Answer:

1. Which scan explored the greatest configured depth?
2. Did the deeper scan discover additional nested resources?
3. What effect did the rate-limit setting have on scan activity?
4. Why was the scan limit set to one?
5. Which strategy would you choose for an initial assessment?
6. Would you always use the deepest available recursion setting? Why?

### 11.7 Stop the Lab Server

Return to the terminal running the Python HTTP server.

Press:

```text
CTRL + C
```

---

## 12. Common Strategy Mistakes

### Mistake 1: Always Using Infinite Recursion

Incorrect assumption:

```text
More recursion always means better results.
```

Infinite recursion can increase request volume without providing meaningful additional discoveries.

Choose depth based on the objective.

### Mistake 2: Combining a Huge Wordlist with Deep Recursion Immediately

Example of an unnecessarily aggressive starting configuration:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w very-large-wordlist.txt \
  -d 0
```

Start smaller, review results, and expand only when justified.

### Mistake 3: Confusing Scan Limit with Rate Limit

These options have different purposes:

```text
-L / --scan-limit
--rate-limit
```

- Scan limit controls concurrent scans.
- Rate limit controls requests per second per directory.

### Mistake 4: Confusing Scan Limit with Thread Count

```text
-t / --threads
-L / --scan-limit
```

These settings control different aspects of execution.

### Mistake 5: Ignoring the Application Structure

A flat application may not need deep recursion.

A nested application may benefit from a greater depth.

Understand the target before choosing a strategy.

### Mistake 6: Treating Every Result as a Finding

A discovered endpoint is not automatically a vulnerability.

Discovery and vulnerability validation are separate activities.

---

## 13. Knowledge Check

Answer these questions without looking at the previous sections.

**1. What does `-d 0` mean?**

- A) Recursion is disabled.
- B) Infinite recursion depth.
- C) Scan only the root.
- D) Zero threads.

**2. What is the documented default recursion depth?**

- A) 1
- B) 2
- C) 4
- D) 10

**3. Which option limits total concurrent scans?**

- A) `-t`
- B) `-L`
- C) `-w`
- D) `-u`

**4. What does `--rate-limit` control?**

- A) Maximum recursion depth.
- B) Requests per second per directory.
- C) Number of wordlist entries.
- D) Output file size.

**5. Why can a large wordlist combined with deep recursion be expensive?**

- A) It disables HTTP.
- B) It can multiply the number of candidate requests.
- C) It automatically removes results.
- D) It prevents nested discovery.

**6. Which approach is generally suitable for initial discovery?**

- A) Start with a relevant small wordlist and limited depth.
- B) Always use infinite recursion.
- C) Always use the largest wordlist.
- D) Disable all request controls.

**7. What is the difference between `-t` and `-L`?**

- A) They are identical.
- B) `-t` controls threads, while `-L` limits concurrent scans.
- C) `-t` controls recursion, while `-L` controls wordlists.
- D) `-t` disables recursion.

**8. What does `--force-recursion` do?**

- A) Forces recursion attempts on discovered endpoints while respecting depth.
- B) Sets recursion depth to zero.
- C) Disables all recursive scans.
- D) Increases the wordlist size.

---

## 14. Best Practices

1. Choose recursion depth according to the application structure.
2. Begin with limited depth during initial discovery.
3. Use relevant wordlists.
4. Review initial results before expanding the scan.
5. Avoid infinite recursion unless justified.
6. Understand the difference between threads and concurrent scans.
7. Use scan limits when recursive expansion needs to be controlled.
8. Use rate limits according to the target's capacity and testing restrictions.
9. Monitor request volume during deeper scans.
10. Separate broad discovery from focused application testing.
11. Keep all recursive scanning within the authorized scope.
12. Document the settings used in each assessment.

---

## 15. Lesson Summary

In this lesson, you learned:

- How recursion depth works in practice.
- How to choose an appropriate depth.
- How scan expansion increases request volume.
- How wordlist size affects recursive scanning.
- How to build a multi-stage scanning strategy.
- How to control concurrent scans with `-L`.
- How to control request rates with `--rate-limit`.
- How to use `--force-recursion`.
- How to compare different scanning strategies.
- How to avoid unnecessarily aggressive configurations.

### Essential Commands

**Depth 1:**

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -d 1
```

**Depth 2:**

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -d 2
```

**Default depth:**

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -d 4
```

**Infinite recursion:**

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -d 0
```

**Limit concurrent scans:**

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -L 2
```

**Limit requests per second per directory:**

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt --rate-limit 10
```

**Combine recursion and scan controls:**

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -d 2 \
  --rate-limit 10 \
  -L 1
```

**Force recursion:**

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -d 2 \
  --force-recursion
```

---

## 16. Next Lesson

**Lesson 12 — File Extensions**

In the next lesson, you will learn:

- Why file extensions matter in content discovery.
- How to use `-x` and `--extensions`.
- How to test multiple extensions.
- How extensions affect candidate paths.
- How to choose extensions based on application technology.
- How to combine extensions with recursive scanning.
- How to avoid unnecessary extension combinations.

**End of Lesson 11**

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
