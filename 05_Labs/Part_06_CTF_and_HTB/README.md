
# Part 06 — CTF and Hack The Box

## Overview

This section focuses on applying Feroxbuster in Capture The Flag (CTF) challenges and practical cybersecurity training environments.

The goal is to develop a structured approach to web content discovery, combining enumeration techniques with manual investigation and result analysis.

You will practice identifying hidden directories, discovering files, exploring nested resources, and validating potentially interesting findings.

All exercises should be performed against local training environments or targets for which you have explicit authorization.

---

## Learning Objectives

By completing this section, you will be able to:

- Understand the role of Feroxbuster in CTF web enumeration.
- Perform initial web content discovery.
- Identify hidden directories and files.
- Build targeted wordlists for different applications.
- Discover backup and configuration artifacts.
- Combine extension discovery and recursive enumeration.
- Recognize generic responses and potential false positives.
- Investigate discovered resources manually.
- Apply enumeration workflows to TryHackMe and Hack The Box environments.
- Document findings in a structured assessment report.

---

## Labs

| # | Lab | Description |
|---|---|---|
| 28 | [Web Enumeration Basics](28_Web_Enumeration_Basics.md) | Learn the fundamentals of web enumeration in a CTF-style environment. |
| 29 | [Hidden Content Discovery](29_Hidden_Content_Discovery.md) | Discover hidden directories, files, backup artifacts, and nested resources. |
| 30 | [TryHackMe Labs](30_TryHackMe_Labs.md) | Apply Feroxbuster techniques in authorized TryHackMe training environments. |
| 31 | [HTB Web Enumeration](31_HTB_Web_Enumeration.md) | Practice structured web enumeration in Hack The Box environments. |
| 32 | [CTF Content Discovery](32_CTF_Content_Discovery.md) | Combine enumeration techniques into a complete CTF-style workflow. |

---

## Recommended Learning Path

Follow the labs in order:

1. **Web Enumeration Basics** — Understand the initial discovery process.
2. **Hidden Content Discovery** — Explore hidden directories and files.
3. **TryHackMe Labs** — Apply enumeration techniques in guided training environments.
4. **HTB Web Enumeration** — Practice on Hack The Box targets.
5. **CTF Content Discovery** — Combine the techniques into a structured workflow.

Each lab builds on concepts introduced in the previous exercises.

---

## Required Environment

The following tools and resources are recommended:

- Feroxbuster
- Linux environment
- Terminal
- `curl`
- Burp Suite (optional)
- Wordlists
- Authorized TryHackMe or Hack The Box environments

For local exercises, use the training environment created in Part 01.

Default local target:

```text
http://127.0.0.1:8000
```

---

## Important Feroxbuster Options

| Option | Description |
|---|---|
| `-u` | Specifies the target URL. |
| `-w` | Specifies the wordlist. |
| `-x` | Tests additional file extensions. |
| `-d` | Controls maximum recursion depth. |
| `-t` | Sets the number of threads. |
| `-H` | Adds a custom HTTP header. |
| `-b` | Sends cookies with requests. |
| `-r` | Follows redirects. |
| `-S` | Filters responses by size. |
| `-W` | Filters responses by word count. |
| `-N` | Filters responses by line count. |
| `-o` | Saves scan results to a file. |
| `--json` | Produces newline-delimited JSON output. |

Refer to the [official Feroxbuster documentation](https://epi052.github.io/feroxbuster-docs/) for complete option details.

---

## Practical Workflow

Use this workflow when performing authorized CTF web enumeration:

### 1. Reconnaissance

- Identify the target URL and port.
- Verify HTTP or HTTPS connectivity.
- Inspect response headers.
- Review the homepage and visible links.

### 2. Initial Enumeration

- Select a general wordlist.
- Run an initial Feroxbuster scan.
- Identify interesting directories and files.

### 3. Targeted Discovery

- Select wordlists based on application evidence.
- Test relevant extensions.
- Explore discovered directories recursively.

### 4. Response Analysis

- Inspect HTTP status codes.
- Compare suspicious responses with nonexistent paths.
- Identify generic responses and potential false positives.
- Review interesting resources manually.

### 5. Documentation

- Save scan results.
- Record commands and options.
- Document important discoveries.
- Separate confirmed findings from assumptions.

---

## Completion Criteria

Before moving to the next section, make sure you can:

- [ ] Perform an initial CTF-style web enumeration.
- [ ] Create and use targeted wordlists.
- [ ] Discover hidden directories and files.
- [ ] Identify backup and configuration artifacts.
- [ ] Perform recursive enumeration.
- [ ] Combine extensions and filtering options.
- [ ] Recognize potential false positives.
- [ ] Inspect discovered resources manually.
- [ ] Use Feroxbuster in authorized training environments.
- [ ] Produce a structured enumeration report.

---

## Expected Outcome

After completing Part 06, you should be comfortable using Feroxbuster as part of a CTF-oriented web enumeration workflow.

You should understand how to move from initial discovery to targeted enumeration, response validation, and documentation.

The next section focuses on automation, including Bash scripting, Python integration, batch target scanning, and output processing.

---

## Next Section

**[Part 07 — Automation](../Part_07_Automation/README.md)**

Learn how to automate Feroxbuster workflows and process enumeration results more efficiently.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
