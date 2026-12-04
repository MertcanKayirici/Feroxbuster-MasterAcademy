
# Answer Key — Quiz 01: Fundamentals

## Overview

This document contains the correct answers and explanations for Quiz 01 — Fundamentals.

**Total Questions:** 15

**Passing Score:** 11/15 (70%)

Review the explanations to understand the reasoning behind each correct answer.

---

## Correct Answers

| Question | Correct Answer | Topic |
|---|---|---|
| 1 | B | Feroxbuster Purpose |
| 2 | C | Tool Category |
| 3 | C | Target Specification |
| 4 | A | Wordlists |
| 5 | B | Basic Command |
| 6 | C | File Extensions |
| 7 | B | Thread Configuration |
| 8 | A | Recursion Depth |
| 9 | C | Output File |
| 10 | A | HTTP 200 |
| 11 | B | HTTP 403 |
| 12 | C | HTTPS |
| 13 | B | Quiet Mode |
| 14 | C | Responsible Usage |
| 15 | A | Command Analysis |

---

## Detailed Explanations

### Question 1 — What Is Feroxbuster?

**Correct Answer: B**

Feroxbuster is a web content discovery tool that uses forced browsing to discover directories and files on web servers.

It sends HTTP requests using entries from a wordlist and analyzes the responses.

### Question 2 — Tool Category

**Correct Answer: C**

Feroxbuster belongs to the web content discovery category.

It is commonly used during web application assessments to identify accessible resources that may not be linked directly from the website.

### Question 3 — Target Specification

**Correct Answer: C**

The `-u` option specifies the target URL.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000
```

The target can be an HTTP or HTTPS URL.

### Question 4 — Wordlists

**Correct Answer: A**

The `-w` option specifies the wordlist used during enumeration.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt
```

Feroxbuster uses the entries in the wordlist to construct requests.

### Question 5 — Basic Command

**Correct Answer: B**

The following command provides both the target URL and the wordlist:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt
```

The other options either use incorrect arguments or do not represent valid basic command structures.

### Question 6 — Extensions

**Correct Answer: C**

The `-x` option specifies extensions to append to wordlist entries.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -x html,php,txt
```

Feroxbuster can test entries such as:

```text
admin
admin.html
admin.php
admin.txt
```

Extensions are appended to wordlist entries; this does not automatically discover every possible filename.

### Question 7 — Thread Configuration

**Correct Answer: B**

The `-t` option controls the number of threads.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -t 20
```

Higher thread counts can increase request activity and resource consumption.

### Question 8 — Recursion Depth

**Correct Answer: A**

The `-d` option controls the maximum recursion depth.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -d 2
```

This limits how deeply Feroxbuster recursively scans discovered directories.

### Question 9 — Output File

**Correct Answer: C**

The `-o` option specifies an output file.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -o results.txt
```

The results are saved to the specified file.

### Question 10 — HTTP Status Code 200

**Correct Answer: A**

HTTP 200 means the request was successfully processed.

During enumeration, it generally indicates that the server returned a successful response for the requested resource.

However, a 200 response alone does not prove that the discovered resource contains useful or sensitive information.

### Question 11 — HTTP Status Code 403

**Correct Answer: B**

HTTP 403 Forbidden means the server understood the request but refuses to authorize access.

A 403 response does not necessarily mean the resource does not exist.

### Question 12 — HTTPS

**Correct Answer: C**

Feroxbuster supports HTTPS targets, including targets using non-standard ports.

Example:

```bash
feroxbuster -u https://127.0.0.1:8443 \
  -w wordlist.txt
```

Certificate verification is a separate consideration. HTTPS scanning does not automatically disable certificate verification.

### Question 13 — Quiet Mode

**Correct Answer: B**

The `-q` option hides the banner and progress output.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -q
```

Quiet mode helps reduce terminal output during scans.

### Question 14 — Responsible Usage

**Correct Answer: C**

You must obtain explicit authorization before scanning systems that you do not own or administer.

Public accessibility does not automatically grant permission to perform security testing.

Use local labs, authorized training platforms, and approved assessment environments.

### Question 15 — Practical Command Analysis

**Correct Answer: A**

The command:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  -x html,php,txt \
  -t 20 \
  -d 2 \
  -o results.txt
```

Uses the following configuration:

| Option | Purpose | Value |
|---|---|---|
| `-u` | Target URL | `http://127.0.0.1:8000` |
| `-w` | Wordlist | `basic-wordlist.txt` |
| `-x` | File extensions | `html,php,txt` |
| `-t` | Thread count | `20` |
| `-d` | Maximum recursion depth | `2` |
| `-o` | Output file | `results.txt` |

The command performs web content discovery using the specified wordlist and extensions, limits recursion depth to 2, and saves its output.

---

## Score Interpretation

| Score | Result | Recommendation |
|---|---|---|
| 0–7 | Needs Improvement | Review the fundamentals lessons. |
| 8–10 | Developing | Practice basic commands and options. |
| 11–12 | Good | Continue with enumeration concepts. |
| 13–14 | Very Good | Review minor mistakes and proceed. |
| 15 | Excellent | Demonstrated strong understanding of the fundamentals. |

**Passing Score:** 11/15.

---

## Recommended Review Topics

If you answered any questions incorrectly, revisit these topics:

- Feroxbuster purpose and workflow.
- Basic command structure.
- Wordlist configuration.
- File extension discovery.
- Thread and recursion configuration.
- Output management.
- HTTP status code interpretation.
- HTTPS scanning.
- Responsible security testing.

---

## Next Step

After reviewing the answers, continue with:

**Part 01 — Fundamentals Quiz**

The next document is `README.md`, which introduces the quiz structure and completion requirements for this section.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
