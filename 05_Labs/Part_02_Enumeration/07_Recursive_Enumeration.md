
# Lab 07 — Recursive Enumeration

## 1. Lab Overview

Web applications often contain resources organized across multiple directory levels.

A basic scan against a website root may identify directories such as:

```text
/admin/
/docs/
/assets/
/internal/
```

However, these directories may contain additional directories and files that are not immediately visible from the root.

Recursive enumeration allows Feroxbuster to continue scanning discovered directories.

In this lab, you will explore how recursive scanning works and how it improves content discovery.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand recursive enumeration.
- Explain how Feroxbuster discovers nested resources.
- Run recursive scans.
- Disable recursion when necessary.
- Compare recursive and non-recursive results.
- Understand how wordlists affect recursive discovery.
- Identify the advantages and limitations of recursive scanning.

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

Verify connectivity:

```bash
curl -I "$TARGET"
```

Your target:

```text
http://127.0.0.1:8000
```

The lab contains several nested directories:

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

---

## 3. Understanding Recursive Enumeration

Recursive enumeration is the process of discovering resources inside directories that have already been identified.

Consider this simplified structure:

```text
/
├── admin/
│   ├── index.html
│   └── dashboard.html
├── docs/
│   ├── index.html
│   └── api.html
└── assets/
    ├── style.css
    └── app.js
```

A non-recursive scan focuses on the initial target.

A recursive scan can continue into discovered directories:

```text
/
|
|-- admin/
|     |-- index.html
|     |-- dashboard.html
|
|-- docs/
|     |-- index.html
|     |-- api.html
|
|-- assets/
      |-- style.css
      |-- app.js
```

### Why Is Recursion Useful?

Without recursion, you may discover a directory but miss the resources located inside it.

Recursive enumeration helps expand discovery coverage without requiring you to manually specify every directory.

---

## 4. Run a Recursive Scan

Feroxbuster supports recursive enumeration.

Run a basic scan:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/basic-wordlist.txt
```

Observe the output.

When Feroxbuster discovers directories, it can start additional scans against those directories.

For example:

```text
http://127.0.0.1:8000/admin/
http://127.0.0.1:8000/docs/
http://127.0.0.1:8000/assets/
```

The discovered directories become additional scan targets.

### Important

Recursive enumeration depends on discovering the parent directory first.

If the wordlist does not contain `internal`, Feroxbuster may not discover that directory through the initial root scan.

This can prevent it from reaching:

```text
/internal/reports/
```

A recursive scan is only as effective as the discoveries that lead to deeper paths.

---

## 5. Disable Recursive Enumeration

Sometimes you only want to scan the initial target without following discovered directories.

Use:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  --no-recursion
```

The `--no-recursion` option disables recursive scanning.

### When Is This Useful?

Disabling recursion can be useful when:

- You want to inspect only the website root.
- You are comparing scan results.
- You want to control request volume.
- You are testing a specific directory separately.
- You want to avoid scanning deeper paths.

### Compare the Commands

Recursive scanning:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/basic-wordlist.txt
```

Non-recursive scanning:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  --no-recursion
```

Compare the discovered paths and the number of requests.

---

## 6. Use a Wordlist Suitable for Recursive Discovery

Create a dedicated wordlist:

```bash
mkdir -p ~/feroxbuster-lab/wordlists
```

Create the file:

```bash
cat > ~/feroxbuster-lab/wordlists/recursive.txt << 'EOF'
admin
assets
backup
docs
internal
api
uploads
reports
dashboard
index
getting-started
old-site
quarterly
status
sample
style
app
EOF
```

Inspect the wordlist:

```bash
cat ~/feroxbuster-lab/wordlists/recursive.txt
```

Run a recursive scan:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/recursive.txt \
  -x html,txt,json,css,js
```

Observe which directories are discovered and which additional paths are tested.

### Understanding the Discovery Process

Suppose Feroxbuster discovers:

```text
/docs/
```

It can then scan that directory using the configured wordlist.

Likewise, if it discovers:

```text
/internal/
```

it can continue exploring that directory.

If the next level contains:

```text
/internal/reports/
```

Feroxbuster must discover that directory before it can recursively scan its contents.

---

## 7. Understand Recursion with a Nested Directory

The local lab contains:

```text
/internal/reports/quarterly.html
```

To understand this structure, inspect each level manually:

```bash
curl -I "$TARGET/internal/"
```

```bash
curl -I "$TARGET/internal/reports/"
```

```bash
curl -I "$TARGET/internal/reports/quarterly.html"
```

Now consider the discovery sequence:

```text
/
|
|-- internal/
      |
      |-- reports/
            |
            |-- quarterly.html
```

For recursive discovery to reach the final file:

1. Feroxbuster must discover `/internal/`.
2. It must discover `/internal/reports/`.
3. It must test the `quarterly` candidate with the appropriate extension.

### Important Distinction

A directory being reachable does not mean every file inside it will automatically be discovered.

The wordlist must contain suitable candidates, and the configured extensions must match the resource names.

---

## 8. Control Recursion Depth

Recursive enumeration can explore multiple directory levels.

Feroxbuster provides the `-d` option to control the maximum recursion depth.

### Basic Syntax

```bash
feroxbuster -u TARGET -w WORDLIST -d DEPTH
```

### Example — Depth 1

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/recursive.txt \
  -d 1
```

### Example — Depth 2

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/recursive.txt \
  -d 2
```

### Example — Depth 3

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/recursive.txt \
  -d 3
```

### Understanding Depth

The initial target is the starting point.

Discovered directories create deeper scan levels.

A simplified example:

```text
Depth 0: /
         |
Depth 1: /internal/
         |
Depth 2: /internal/reports/
```

The maximum depth determines how far recursive enumeration can continue.

### Why Control Depth?

A higher depth may increase:

- The number of requests.
- The total scan duration.
- The number of discovered paths.
- The amount of output that requires analysis.

Use a depth appropriate for your assessment.

---

## 9. Compare Different Recursion Depths

Run three scans and save their results.

### Depth 1

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/recursive.txt \
  -x html,json \
  -d 1 \
  -o ~/feroxbuster-lab/results/recursion-depth-1.txt
```

### Depth 2

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/recursive.txt \
  -x html,json \
  -d 2 \
  -o ~/feroxbuster-lab/results/recursion-depth-2.txt
```

### Depth 3

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/recursive.txt \
  -x html,json \
  -d 3 \
  -o ~/feroxbuster-lab/results/recursion-depth-3.txt
```

Compare the output files:

```bash
diff -u \
  ~/feroxbuster-lab/results/recursion-depth-1.txt \
  ~/feroxbuster-lab/results/recursion-depth-2.txt
```

Then compare depth 2 and depth 3:

```bash
diff -u \
  ~/feroxbuster-lab/results/recursion-depth-2.txt \
  ~/feroxbuster-lab/results/recursion-depth-3.txt
```

### Analysis

Record:

- Which scan discovered more resources?
- Did increasing depth reveal additional directories?
- Did the number of requests increase?
- Did the additional discoveries provide meaningful information?

Do not assume that a higher depth always produces better results.

---

## 10. Recursive Enumeration and Request Volume

Recursive enumeration can generate significantly more requests than a basic scan.

Consider a simplified example:

```text
Root directory
    |
    |-- admin/
    |     |
    |     |-- reports/
    |     |-- users/
    |
    |-- docs/
    |     |
    |     |-- api/
    |     |-- guides/
    |
    |-- assets/
```

Each discovered directory can become another scan target.

The total number of requests depends on several factors:

- Wordlist size.
- Number of discovered directories.
- Recursion depth.
- Number of extensions.
- Concurrent scanning configuration.
- Response filtering and server behavior.

### Responsible Scanning

When working against an authorized environment:

- Start with a small wordlist.
- Use a reasonable recursion depth.
- Monitor request volume.
- Avoid unnecessary traffic.
- Respect the target's testing limits.

---

## 11. Common Recursive Enumeration Mistakes

| Mistake | Explanation | Better Approach |
|---|---|---|
| Forgetting that recursion is enabled | Additional directory scans may occur | Use `--no-recursion` when needed |
| Setting an unnecessarily high depth | Can generate excessive requests | Increase depth gradually |
| Using an incomplete wordlist | Parent directories may remain undiscovered | Improve candidate coverage |
| Expecting every nested file to appear | File candidates and extensions still matter | Include relevant names and extensions |
| Ignoring scan output | Deeper discoveries can be overlooked | Review results carefully |
| Assuming recursion guarantees full coverage | Unknown paths may never be tested | Combine recursion with relevant wordlists |

---

## 12. Practical Tasks

Complete these exercises independently.

### Task 1 — Run a Recursive Scan

Use:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/recursive.txt
```

Identify the directories discovered by Feroxbuster.

### Task 2 — Disable Recursion

Run the same scan with:

```bash
--no-recursion
```

Compare the results.

### Task 3 — Test Recursion Depth

Run scans with:

```bash
-d 1
```

```bash
-d 2
```

```bash
-d 3
```

Record the differences.

### Task 4 — Discover Nested Resources

Investigate:

```text
/internal/reports/quarterly.html
```

Determine which directory levels must be discovered before recursive enumeration can reach the file.

### Task 5 — Improve the Wordlist

Add relevant directory and file candidates to your recursive wordlist.

Run the scan again.

Record whether the updated wordlist improves discovery coverage.

### Task 6 — Analyze Request Volume

Compare scans using different recursion depths.

Explain why deeper recursive scans may generate more requests.

---

## 13. Knowledge Check

Answer these questions before continuing.

1. What is recursive enumeration?
2. Why is recursion useful during web content discovery?
3. What does `--no-recursion` do?
4. What is the purpose of the `-d` option?
5. Why must a parent directory be discovered before Feroxbuster can recursively scan it?
6. Does recursive enumeration guarantee that every file will be found?
7. How does wordlist quality affect recursive discovery?
8. Why can increasing recursion depth increase request volume?
9. When would you disable recursion?
10. How would you investigate a resource located three directory levels below the website root?

---

## 14. Lab Completion Criteria

This lab is complete when:

- You understand recursive enumeration.
- You have executed a recursive scan.
- You have disabled recursion using `--no-recursion`.
- You have tested different recursion depths.
- You understand how discovered directories become additional scan targets.
- You have investigated a nested resource.
- You have compared scan results.
- You understand the relationship between recursion depth and request volume.

---

## 15. Next Lab

**Lab 08 — Depth Control**

You will explore recursion depth in greater detail, understand how to plan depth limits, and learn how to balance discovery coverage with scan efficiency.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
