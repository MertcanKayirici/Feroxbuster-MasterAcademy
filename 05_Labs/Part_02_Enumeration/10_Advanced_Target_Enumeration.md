
# Lab 10 — Advanced Target Enumeration

## 1. Lab Overview

In previous labs, you learned how to perform basic directory discovery, use custom wordlists, control recursion depth, and discover files with multiple extensions.

In this lab, you will combine those techniques into a structured enumeration workflow.

The objective is not simply to run a large scan. It is to understand the target, select appropriate scan parameters, organize the results, and investigate discovered resources systematically.

### Learning Objectives

By the end of this lab, you should be able to:

- Combine multiple enumeration techniques.
- Select appropriate wordlists for different target structures.
- Configure recursive scans with depth control.
- Combine directory and extension discovery.
- Organize scan results into separate output files.
- Investigate discovered directories and files.
- Build a repeatable enumeration workflow.
- Evaluate scan coverage and limitations.

---

## 2. Lab Environment

Start the local web server:

```bash
cd ~/feroxbuster-lab/public

python3 -m http.server 8000 --bind 127.0.0.1
```

Open a second terminal.

Define the target:

```bash
TARGET="http://127.0.0.1:8000"
```

Define the lab directories:

```bash
LAB="$HOME/feroxbuster-lab"
RESULTS="$LAB/results"
WORDLISTS="$LAB/wordlists"
```

Create the results directory if necessary:

```bash
mkdir -p "$RESULTS"
```

Verify that the target is reachable:

```bash
curl -I "$TARGET"
```

---

## 3. Review the Target Structure

Before starting an advanced enumeration workflow, understand the resources already available in the lab.

The website contains the following structure:

```text
public/
├── index.html
├── about.html
├── contact.html
├── assets/
│   ├── style.css
│   └── app.js
├── docs/
│   ├── index.html
│   ├── getting-started.html
│   └── api.html
├── admin/
│   ├── index.html
│   └── dashboard.html
├── backup/
│   └── old-site.html
├── api/
│   └── status.json
├── uploads/
│   └── sample.txt
└── internal/
    └── reports/
        └── quarterly.html
```

Your objective is to rediscover as many of these resources as possible through enumeration.

Do not assume that knowing the structure in advance means every resource will automatically be discovered.

The wordlist, scan location, recursion settings, and extensions all influence the results.

---

## 4. Phase One — Basic Directory Enumeration

Start with a directory-focused scan.

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLISTS/directories.txt" \
  -d 2 \
  -o "$RESULTS/advanced-directories.txt"
```

### What to Observe

Look for directories such as:

```text
/assets/
/docs/
/admin/
/backup/
/api/
/uploads/
/internal/
```

Record which directories were discovered.

### Analysis

Ask yourself:

1. Which directories were found?
2. Were any expected directories missing?
3. Did recursive scanning discover nested paths?
4. Could the wordlist be improved?

---

## 5. Phase Two — File Enumeration

Now focus on files.

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLISTS/files.txt" \
  -x html,txt,json \
  -o "$RESULTS/advanced-files.txt"
```

This scan combines:

- A file-oriented wordlist.
- HTML extension discovery.
- Text file discovery.
- JSON file discovery.

### Important

The scan does not automatically generate every possible filename.

For example, if the wordlist contains:

```text
about
contact
status
```

The extension candidates include:

```text
about.html
about.txt
about.json

contact.html
contact.txt
contact.json

status.html
status.txt
status.json
```

The results depend on the actual wordlist entries and target paths.

---

## 6. Phase Three — Combined Directory and File Enumeration

Run a scan using a broader wordlist and multiple extensions.

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLISTS/extended-directories.txt" \
  -x html,txt,json,css,js \
  -d 2 \
  -o "$RESULTS/advanced-combined.txt"
```

This configuration combines:

- Extended wordlist coverage.
- Multiple file extensions.
- Recursive directory discovery.
- Maximum recursion depth of 2.
- Persistent output.

### What to Observe

Compare the combined results with the previous scans.

Look for additional discoveries under:

```text
/docs/
/admin/
/backup/
/api/
/uploads/
/internal/
```

### Analysis

Determine whether the combined scan found resources that were not discovered in the earlier phases.

A combined scan is useful, but it does not replace targeted enumeration.

---

## 7. Phase Four — Targeted Enumeration

Broad scans are useful for initial discovery.

Once you identify interesting directories, investigate them individually.

### 7.1 Documentation Directory

```bash
feroxbuster -u "$TARGET/docs/" \
  -w "$WORDLISTS/files.txt" \
  -x html,txt,json
```

Expected resources include:

```text
/index.html
/getting-started.html
/api.html
```

### 7.2 Administration Directory

```bash
feroxbuster -u "$TARGET/admin/" \
  -w "$WORDLISTS/files.txt" \
  -x html,php,txt
```

Investigate:

```text
/index.html
/dashboard.html
```

### 7.3 Backup Directory

```bash
feroxbuster -u "$TARGET/backup/" \
  -w "$WORDLISTS/files.txt" \
  -x html,txt,bak,old
```

Investigate:

```text
/old-site.html
```

### 7.4 API Directory

```bash
feroxbuster -u "$TARGET/api/" \
  -w "$WORDLISTS/files.txt" \
  -x json,xml,txt
```

Investigate:

```text
/status.json
```

### 7.5 Internal Directory

```bash
feroxbuster -u "$TARGET/internal/" \
  -w "$WORDLISTS/recursive.txt" \
  -x html,txt,json \
  -d 2
```

Investigate the nested reports directory:

```text
/reports/quarterly.html
```

### Why Targeted Enumeration Matters

Different directories may contain different types of resources.

Using a focused extension list and appropriate wordlist can make an investigation more efficient.

---

## 8. Phase Five — Control Recursion Depth

Recursion can discover nested resources, but unrestricted recursive enumeration may increase request volume.

Compare these configurations.

### Scan A — Depth 1

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLISTS/recursive.txt" \
  -x html,txt,json \
  -d 1
```

### Scan B — Depth 2

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLISTS/recursive.txt" \
  -x html,txt,json \
  -d 2
```

### Scan C — Depth 3

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLISTS/recursive.txt" \
  -x html,txt,json \
  -d 3
```

Compare the results.

| Configuration | Purpose |
|---|---|
| `-d 1` | Restricts recursion to one level |
| `-d 2` | Allows deeper directory discovery |
| `-d 3` | Explores an additional directory level |

### Analysis

Answer these questions:

1. Which scan discovered the most nested resources?
2. Did increasing depth provide useful findings?
3. Did it increase the scan workload?
4. When would a lower depth be preferable?

---

## 9. Phase Six — Organize Scan Results

A professional enumeration workflow should preserve its results.

Use separate files for different scan objectives.

Example structure:

```text
results/
├── advanced-directories.txt
├── advanced-files.txt
├── advanced-combined.txt
├── docs-enumeration.txt
├── admin-enumeration.txt
├── backup-enumeration.txt
├── api-enumeration.txt
└── internal-enumeration.txt
```

For example:

```bash
feroxbuster -u "$TARGET/docs/" \
  -w "$WORDLISTS/files.txt" \
  -x html,txt,json \
  -o "$RESULTS/docs-enumeration.txt"
```

For the administration directory:

```bash
feroxbuster -u "$TARGET/admin/" \
  -w "$WORDLISTS/files.txt" \
  -x html,txt,json \
  -o "$RESULTS/admin-enumeration.txt"
```

Review the results:

```bash
ls -lh "$RESULTS"
```

Inspect an individual result:

```bash
cat "$RESULTS/docs-enumeration.txt"
```

### Why Separate Results?

Separate output files make it easier to:

- Compare scan configurations.
- Identify where a resource was discovered.
- Review findings later.
- Build assessment reports.
- Repeat scans without mixing unrelated results.

---

## 10. Phase Seven — Verify Discovered Resources

Enumeration results should be investigated rather than blindly trusted.

Use `curl` to verify selected findings.

### Verify Documentation

```bash
curl -I "$TARGET/docs/getting-started.html"
```

### Verify Administration

```bash
curl -I "$TARGET/admin/dashboard.html"
```

### Verify Backup

```bash
curl -I "$TARGET/backup/old-site.html"
```

### Verify API

```bash
curl -i "$TARGET/api/status.json"
```

### Verify Internal Reports

```bash
curl -I "$TARGET/internal/reports/quarterly.html"
```

Compare the HTTP responses with the paths reported by Feroxbuster.

Remember that an HTTP status code alone does not establish whether a resource contains sensitive information or represents a security vulnerability.

---

## 11. Phase Eight — Build a Repeatable Workflow

A structured enumeration workflow can be divided into five stages.

### Stage 1 — Initial Discovery

Identify directories using a suitable directory wordlist.

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLISTS/directories.txt" \
  -d 1
```

### Stage 2 — File Discovery

Search for common file extensions.

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLISTS/files.txt" \
  -x html,txt,json
```

### Stage 3 — Recursive Discovery

Explore nested directories.

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLISTS/recursive.txt" \
  -x html,txt,json \
  -d 2
```

### Stage 4 — Targeted Investigation

Select interesting directories and scan them separately.

```bash
feroxbuster -u "$TARGET/docs/" \
  -w "$WORDLISTS/files.txt" \
  -x html,txt,json
```

### Stage 5 — Verification and Documentation

Verify findings with HTTP requests and organize the results.

A repeatable workflow helps reduce missed steps and makes findings easier to explain.

---

## 12. Common Advanced Enumeration Mistakes

| Mistake | Explanation | Better Approach |
|---|---|---|
| Using an unsuitable wordlist | Relevant paths may not be tested | Select wordlists based on the target |
| Increasing recursion without a reason | Can increase request volume | Start with a reasonable depth |
| Using unrelated extensions | Produces unnecessary candidates | Select relevant file types |
| Scanning only the root directory | Nested resources may be missed | Use recursion and targeted scans |
| Ignoring discovered directories | Interesting resources may remain unexplored | Investigate promising directories |
| Combining every option immediately | Makes troubleshooting difficult | Add options incrementally |
| Not saving results | Findings become difficult to reproduce | Use separate output files |
| Trusting every result without verification | A response does not prove a vulnerability | Verify resources manually |

---

## 13. Practical Assessment

Perform a complete enumeration assessment against the local lab.

### Task 1 — Initial Discovery

Identify the directories available on the target.

### Task 2 — File Discovery

Search for HTML, TXT, and JSON resources.

### Task 3 — Recursive Enumeration

Use a maximum recursion depth of 2.

### Task 4 — Static Resource Discovery

Investigate the assets directory and identify CSS and JavaScript files.

### Task 5 — Targeted Enumeration

Investigate these directories separately:

```text
/docs/
/admin/
/backup/
/api/
/internal/
```

### Task 6 — Result Comparison

Compare your initial, recursive, and targeted scan results.

Identify resources that were discovered only after changing the scan configuration.

### Task 7 — Manual Verification

Use `curl` to verify at least five discovered resources.

### Task 8 — Assessment Report

Create a report containing:

- Target information.
- Enumeration methodology.
- Wordlists used.
- Extensions tested.
- Recursion settings.
- Discovered directories.
- Discovered files.
- Verification results.
- Limitations and recommendations.

---

## 14. Knowledge Check

Answer these questions before continuing.

1. Why should initial discovery and targeted enumeration be separate stages?
2. What is the relationship between wordlists and extension discovery?
3. How does recursion improve enumeration coverage?
4. What is the purpose of `-d`?
5. Why might increasing recursion depth produce diminishing returns?
6. Why should different scan objectives have separate output files?
7. How can you verify a discovered resource?
8. Why is a successful HTTP response not automatically a security vulnerability?
9. When should you use a targeted scan instead of a broad scan?
10. Describe a complete Feroxbuster enumeration workflow from initial discovery to reporting.

---

## 15. Lab Completion Criteria

This lab is complete when:

- You have performed initial directory enumeration.
- You have performed file enumeration with multiple extensions.
- You have combined extensions with recursion.
- You have investigated individual directories.
- You have compared different recursion depths.
- You have saved scan results separately.
- You have verified discovered resources manually.
- You have documented your findings.
- You can explain your enumeration workflow without relying on a prepared command.

---

## 16. Part 02 Completion

You have completed **Part 02 — Enumeration**.

You should now understand:

- Wordlist-based enumeration.
- Recursive directory discovery.
- Recursion depth control.
- Multiple extension discovery.
- Combined enumeration workflows.
- Targeted directory investigation.
- Result organization and verification.

The next part focuses on filtering.

You will learn how to reduce irrelevant responses, identify meaningful findings, and handle applications that return misleading or unusual HTTP responses.

---

## 17. Next Part

**Part 03 — Filtering**

The next lab is:

`05_Labs/Part_03_Filtering/11_Status_Code_Filtering.md`

Topics include:

- HTTP status codes.
- Allowing specific status codes.
- Excluding status codes.
- Understanding response behavior.
- Improving result analysis.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
