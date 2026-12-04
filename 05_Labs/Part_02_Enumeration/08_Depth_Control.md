
# Lab 08 — Depth Control

## 1. Lab Overview

Recursive enumeration allows Feroxbuster to explore directories discovered during a scan. However, unrestricted exploration may generate unnecessary requests and increase scan duration.

Depth control helps manage how far recursive enumeration can continue.

In this lab, you will investigate the `-d` option, compare different depth settings, and learn how to choose an appropriate recursion depth for an assessment.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand recursion depth.
- Configure maximum recursion depth with `-d`.
- Compare different depth settings.
- Understand the relationship between depth and request volume.
- Identify when deeper enumeration is useful.
- Choose a reasonable depth for a target.
- Verify nested resources manually.

---

## 2. Lab Environment

Start the local web server:

```bash
cd ~/feroxbuster-lab/public

python3 -m http.server 8000 --bind 127.0.0.1
```

Open a second terminal.

Set the target:

```bash
TARGET="http://127.0.0.1:8000"
```

Set the wordlist:

```bash
WORDLIST="$HOME/feroxbuster-lab/wordlists/recursive.txt"
```

Verify connectivity:

```bash
curl -I "$TARGET"
```

Create the results directory if it does not exist:

```bash
mkdir -p ~/feroxbuster-lab/results
```

---

## 3. Understanding Recursion Depth

Recursion depth determines how deeply Feroxbuster can explore discovered directories.

Consider this directory structure:

```text
/
└── internal/
    └── reports/
        └── archive/
            └── quarterly.html
```

A simplified representation of the directory levels:

```text
Depth 0: /
   |
Depth 1: /internal/
   |
Depth 2: /internal/reports/
   |
Depth 3: /internal/reports/archive/
```

The `-d` option controls the maximum recursion depth.

### Basic Syntax

```bash
feroxbuster -u TARGET -w WORDLIST -d DEPTH
```

For example:

```bash
feroxbuster -u "$TARGET" -w "$WORDLIST" -d 2
```

This configures the maximum recursion depth to 2.

### Important

The initial target is the starting point of the scan. The depth limit controls recursive exploration from that starting point.

Do not confuse recursion depth with the number of directories discovered. A single directory can contain many resources without increasing the recursion depth.

---

## 4. Scan with Depth 1

Run:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -x html,json \
  -d 1 \
  -o ~/feroxbuster-lab/results/depth-1.txt
```

Inspect the results:

```bash
cat ~/feroxbuster-lab/results/depth-1.txt
```

Observe:

- Which directories were discovered?
- Which files were found?
- Were nested directories explored?
- Did the scan reach the deeper resources?

Record your findings.

---

## 5. Scan with Depth 2

Now increase the depth:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -x html,json \
  -d 2 \
  -o ~/feroxbuster-lab/results/depth-2.txt
```

Inspect the output:

```bash
cat ~/feroxbuster-lab/results/depth-2.txt
```

Compare it with the depth 1 scan:

```bash
diff -u \
  ~/feroxbuster-lab/results/depth-1.txt \
  ~/feroxbuster-lab/results/depth-2.txt
```

Look for additional discoveries.

### Analysis

A deeper scan may discover resources that were not reached during the previous scan.

However, increasing the depth does not guarantee additional findings. The result depends on whether the necessary parent directories and candidate names are discovered.

---

## 6. Scan with Depth 3

Run:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -x html,json \
  -d 3 \
  -o ~/feroxbuster-lab/results/depth-3.txt
```

Inspect the results:

```bash
cat ~/feroxbuster-lab/results/depth-3.txt
```

Compare depth 2 and depth 3:

```bash
diff -u \
  ~/feroxbuster-lab/results/depth-2.txt \
  ~/feroxbuster-lab/results/depth-3.txt
```

Record any additional paths.

### Key Observation

The relationship between depth and discovery coverage is not linear.

A higher depth gives Feroxbuster permission to explore further, but useful discoveries still depend on:

- Wordlist quality.
- Parent directory discovery.
- File extension configuration.
- Target structure.
- Server responses.

---

## 7. Understand the Role of Parent Directories

Consider this resource:

```text
/internal/reports/quarterly.html
```

To discover it through recursive enumeration, Feroxbuster needs to reach the relevant directory levels.

A simplified discovery sequence:

```text
/
|
|-- internal/
      |
      |-- reports/
            |
            |-- quarterly.html
```

If `/internal/` is not discovered, recursive scanning cannot automatically reach `/internal/reports/` through that parent directory.

If `/internal/reports/` is discovered but the wordlist does not contain `quarterly`, the file may remain undiscovered.

### Verify the Target Manually

Check the parent directory:

```bash
curl -I "$TARGET/internal/"
```

Check the nested directory:

```bash
curl -I "$TARGET/internal/reports/"
```

Check the file:

```bash
curl -I "$TARGET/internal/reports/quarterly.html"
```

These requests help you distinguish between:

- A resource that does not exist.
- A resource that exists but was not discovered.
- A resource that was not reached because of the scan configuration.

---

## 8. Compare Depth Settings

You have generated three result files:

```text
results/
├── depth-1.txt
├── depth-2.txt
└── depth-3.txt
```

Inspect their sizes:

```bash
wc -l \
  ~/feroxbuster-lab/results/depth-1.txt \
  ~/feroxbuster-lab/results/depth-2.txt \
  ~/feroxbuster-lab/results/depth-3.txt
```

This provides a basic comparison of the saved output line counts.

Remember that output line count is not necessarily the same as the number of HTTP requests.

### Create a Comparison Table

Record your observations:

| Setting | Discovered Resources | Additional Findings | Notes |
|---|---:|---:|---|
| Depth 1 | Record your result | — | Initial recursive level |
| Depth 2 | Record your result | Compare with depth 1 | Deeper exploration |
| Depth 3 | Record your result | Compare with depth 2 | Further exploration |

Use your actual scan results instead of assuming that every depth will produce additional discoveries.

---

## 9. When Should You Use Different Depths?

The appropriate depth depends on the target and assessment objectives.

### Depth 1

Useful when:

- Performing an initial assessment.
- Exploring a relatively flat website.
- Limiting the scope of a scan.
- Testing a new target carefully.

### Depth 2

Useful when:

- The application contains nested sections.
- Initial discoveries reveal additional directories.
- You need broader coverage without exploring excessively deep paths.

### Depth 3 and Beyond

Useful when:

- The application has a deeply nested structure.
- Previous scans reveal meaningful deeper directories.
- The assessment scope justifies additional exploration.

### No Universal Best Value

There is no single recursion depth suitable for every application.

Start with a manageable depth and increase it when the results justify deeper exploration.

---

## 10. Understand the Cost of Deeper Scans

Increasing recursion depth can increase the number of requests.

Consider a simplified structure:

```text
/
├── admin/
│   ├── users/
│   └── reports/
├── docs/
│   ├── api/
│   └── guides/
└── internal/
    └── reports/
```

Every discovered directory can become another scan target.

The total workload depends on:

- Number of discovered directories.
- Wordlist size.
- Number of configured extensions.
- Maximum recursion depth.
- Concurrent scan configuration.

For this reason, deeper scans should be planned rather than enabled without considering the target.

### Responsible Scanning

When testing an authorized environment:

1. Begin with a limited depth.
2. Review discovered directories.
3. Identify paths that justify further exploration.
4. Increase depth gradually.
5. Monitor request volume and target behavior.

---

## 11. Common Depth Control Mistakes

| Mistake | Explanation | Better Approach |
|---|---|---|
| Setting an unnecessarily high depth | May generate excessive requests | Increase depth gradually |
| Using too little depth | Deeper resources may remain undiscovered | Review the directory structure |
| Ignoring parent directories | Recursive discovery depends on reaching them | Verify parent discovery |
| Assuming depth guarantees coverage | Wordlist candidates still determine what is tested | Improve candidate coverage |
| Comparing only output line counts | Output lines do not represent total HTTP requests | Review scan statistics and findings |
| Ignoring target scope | Deep scanning may exceed the intended assessment | Follow the authorized scope |

---

## 12. Practical Tasks

Complete these exercises independently.

### Task 1 — Depth 1 Enumeration

Run a scan with:

```bash
-d 1
```

Save the results and identify discovered directories.

### Task 2 — Depth 2 Enumeration

Repeat the scan with:

```bash
-d 2
```

Compare the results with Task 1.

### Task 3 — Depth 3 Enumeration

Repeat the scan with:

```bash
-d 3
```

Identify any additional resources.

### Task 4 — Investigate a Nested Resource

Investigate:

```text
/internal/reports/quarterly.html
```

Use `curl` to verify each directory level and the final file.

Explain which conditions must be satisfied for recursive enumeration to reach the file.

### Task 5 — Choose an Appropriate Depth

Imagine that an authorized web application contains:

```text
/
├── portal/
│   ├── users/
│   └── reports/
├── documentation/
│   └── api/
└── assets/
```

Choose an initial recursion depth.

Explain why you selected it and what evidence would justify increasing it.

### Task 6 — Document Your Findings

Create a short report containing:

- Target URL.
- Wordlist used.
- Recursion depth.
- Discovered directories.
- Discovered files.
- Differences between depth settings.
- Your recommended depth for this lab.

---

## 13. Knowledge Check

Answer these questions before continuing.

1. What does the `-d` option control?
2. What is the starting point of a recursive scan?
3. Why does discovering a parent directory matter?
4. How does depth 1 differ from depth 3?
5. Does increasing depth guarantee more discoveries?
6. Why can deeper scans generate more HTTP requests?
7. How does wordlist quality affect depth-based discovery?
8. When would you choose a lower recursion depth?
9. What should you investigate before increasing the depth?
10. Why should scan depth be selected according to the assessment scope?

---

## 14. Lab Completion Criteria

This lab is complete when:

- You understand recursion depth.
- You have used `-d 1`, `-d 2`, and `-d 3`.
- You have compared the resulting scans.
- You understand the importance of parent directory discovery.
- You have verified a nested resource manually.
- You can explain the relationship between depth and request volume.
- You can justify an appropriate depth for a target.

---

## 15. Next Lab

**Lab 09 — Multiple Extensions**

You will explore extension-based discovery in more detail, learn how to test multiple file types, and understand how extension selection affects enumeration coverage and request volume.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
