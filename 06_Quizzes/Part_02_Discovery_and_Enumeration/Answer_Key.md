
# Answer Key — Quiz 02: Discovery and Enumeration

## Overview

This document contains the correct answers and explanations for Quiz 02 — Discovery and Enumeration.

**Total Questions:** 20

**Passing Score:** 14/20 (70%)

Review the explanations to understand the reasoning behind each correct answer.

---

## Correct Answers

| Question | Correct Answer | Topic |
|---|---|---|
| 1 | B | Wordlist Selection |
| 2 | A | Wordlist Entries |
| 3 | C | Recursive Scanning |
| 4 | B | Recursion Depth |
| 5 | A | Disabling Recursion |
| 6 | B | Extension Enumeration |
| 7 | B | Extension Limitations |
| 8 | A | Nested Directory Discovery |
| 9 | B | Large Wordlists |
| 10 | A | Directory Enumeration |
| 11 | C | Directory Depth Analysis |
| 12 | B | Multiple Extensions |
| 13 | A | Enumeration Strategy |
| 14 | A | Target Paths |
| 15 | A | Wordlist and Extensions |
| 16 | B | Enumeration Results |
| 17 | A | Scan Performance |
| 18 | A | Directory Discovery |
| 19 | A | Practical Command Analysis |
| 20 | B | Enumeration Planning |

---

## Detailed Explanations

### Question 1 — Wordlist Selection

**Correct Answer: B**

A wordlist determines which potential paths and filenames Feroxbuster tests during enumeration.

Choosing an appropriate wordlist helps balance discovery coverage, scan duration, and request volume.

### Question 2 — Wordlist Entries

**Correct Answer: A**

The wordlist contains the entry:

```text
admin
```

When the target is:

```text
http://127.0.0.1:8000
```

Feroxbuster can construct the following request URL:

```text
http://127.0.0.1:8000/admin
```

### Question 3 — Recursive Scanning

**Correct Answer: C**

Recursive scanning allows Feroxbuster to discover additional content inside directories identified during enumeration.

For example, after discovering `/admin`, it may continue scanning paths under `/admin/`.

### Question 4 — Recursion Depth

**Correct Answer: B**

The `-d` option controls the maximum recursion depth.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -d 3
```

This configures a maximum recursion depth of three.

### Question 5 — Disabling Recursion

**Correct Answer: A**

The `--no-recursion` option disables recursive scanning.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --no-recursion
```

This is useful when you want to limit enumeration to the initial target directory.

### Question 6 — Extension Enumeration

**Correct Answer: B**

The `-x` option specifies extensions to append to wordlist entries.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -x html,php,txt
```

For a wordlist entry such as `admin`, possible candidates include:

```text
admin
admin.html
admin.php
admin.txt
```

### Question 7 — Extension Limitations

**Correct Answer: B**

The wordlist contains `admin`, and the scan appends `php` and `html` extensions.

Therefore, `admin.php` is a possible request candidate.

The extension option does not independently discover arbitrary filenames such as `config.json`.

### Question 8 — Nested Directory Discovery

**Correct Answer: A**

If Feroxbuster discovers `/admin`, recursive enumeration may investigate paths such as:

```text
/admin/dashboard
```

This allows the tool to explore nested content.

### Question 9 — Large Wordlists

**Correct Answer: B**

Large wordlists can increase the number of requests and the total time required to complete a scan.

Wordlist selection should consider the target, assessment scope, expected content, and available resources.

### Question 10 — Directory Enumeration

**Correct Answer: A**

The `-d 2` option configures a maximum recursion depth of two.

The `-t` option controls threads, while `-x` specifies extensions and `-o` specifies an output file.

### Question 11 — Directory Depth Analysis

**Correct Answer: C**

The path:

```text
/admin/dashboard/reports
```

contains three nested directory levels.

It is the deepest path in the provided example.

### Question 12 — Multiple Extensions

**Correct Answer: B**

Feroxbuster accepts multiple extensions as a comma-separated list without leading dots.

Correct example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -x html,php,txt
```

### Question 13 — Enumeration Strategy

**Correct Answer: A**

A controlled enumeration strategy is generally more effective than immediately using the largest wordlist and unlimited recursion.

Start with suitable wordlists and reasonable settings, review the findings, and expand the assessment based on evidence.

### Question 14 — Target Paths

**Correct Answer: A**

The target URL can include a specific directory.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000/admin \
  -w wordlist.txt
```

This starts enumeration at the specified `/admin` path.

### Question 15 — Wordlist and Extensions

**Correct Answer: A**

The wordlist contains `login`, and the `-x php,txt` option appends the specified extensions.

Therefore, `login.php` is a possible generated candidate.

### Question 16 — Enumeration Results

**Correct Answer: B**

Discovered paths represent resources that should be investigated further.

Their existence does not automatically indicate a security vulnerability.

Additional validation is required to understand access controls, functionality, and potential security impact.

### Question 17 — Scan Performance

**Correct Answer: A**

Wordlist size and thread configuration can significantly influence scanning performance.

- Larger wordlists generally generate more requests.
- Higher thread counts can increase concurrent activity.
- Target capacity and network conditions also affect scan behavior.

### Question 18 — Directory Discovery

**Correct Answer: A**

A discovered directory may provide a useful starting point for further enumeration.

Even when the directory itself does not return a successful response, its location may be worth investigating through additional authorized testing.

### Question 19 — Practical Command Analysis

**Correct Answer: A**

The command:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/wordlists/extended-directories.txt \
  -x html,txt \
  -d 3 \
  -t 25 \
  -o enumeration-results.txt
```

Uses the following configuration:

| Option | Purpose | Value |
|---|---|---|
| `-u` | Target URL | `http://127.0.0.1:8000` |
| `-w` | Wordlist | `extended-directories.txt` |
| `-x` | Extensions | `html,txt` |
| `-d` | Maximum recursion depth | `3` |
| `-t` | Thread count | `25` |
| `-o` | Output file | `enumeration-results.txt` |

### Question 20 — Enumeration Planning

**Correct Answer: B**

Discovering an `/api` directory provides an opportunity for further investigation.

A reasonable next step is to use an appropriate wordlist and controlled enumeration settings to identify additional API-related paths.

Discovery alone does not prove that the API contains a vulnerability.

---

## Score Interpretation

| Score | Result | Recommendation |
|---|---|---|
| 0–9 | Needs Improvement | Review discovery and enumeration fundamentals. |
| 10–13 | Developing | Practice wordlists, extensions, and recursion. |
| 14–16 | Good | Continue to more advanced topics. |
| 17–19 | Very Good | Review minor mistakes and proceed. |
| 20 | Excellent | Demonstrated strong understanding of discovery and enumeration. |

**Passing Score:** 14/20.

---

## Recommended Review Topics

If you answered any questions incorrectly, revisit these topics:

- Wordlist selection and usage.
- Recursive enumeration.
- Recursion depth control.
- Disabling recursion.
- File extension enumeration.
- Nested directory discovery.
- Target path configuration.
- Scan performance considerations.
- Enumeration result interpretation.
- Practical command construction.

---

## Next Step

Continue with:

**Quiz 03 — Filtering and Recursion**

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
