# Feroxbuster Master Academy — Course 02

**A Practical Guide to Web Content Discovery and Directory Enumeration**

Welcome to Course 02 of **Feroxbuster Master Academy**.

This course provides a structured, hands-on learning path for understanding web content discovery and mastering Feroxbuster. It starts with fundamental web concepts and gradually progresses toward advanced scanning strategies, request configuration, performance optimization, troubleshooting, and practical workflows.

The goal is not simply to memorize commands. It is to understand how Feroxbuster works, interpret its results, configure scans effectively, and apply the tool responsibly in authorized environments.

---

## Course Overview

| Detail | Description |
|---|---|
| Course | Course 02 |
| Tool | Feroxbuster |
| Category | Web Content Discovery |
| Level | Beginner to Advanced |
| Lessons | 24 |
| Format | Documentation + Practical Labs |
| Environment | Localhost / Authorized Lab |
| Status | Completed |

## Learning Objectives

By completing this course, you will be able to:

- Understand web content discovery and directory enumeration.
- Explain the HTTP concepts behind web scanning.
- Install and configure Feroxbuster.
- Perform basic and recursive content discovery.
- Select and customize wordlists.
- Control recursion depth and scanning strategies.
- Discover files using extensions.
- Filter responses using status codes, response size, words, and lines.
- Apply regular expressions for advanced filtering.
- Optimize threads and scanning performance.
- Configure rate limits and scanning controls.
- Work with authentication headers and cookies.
- Configure proxies, TLS, and HTTP requests.
- Generate and interpret scan reports.
- Troubleshoot common scanning problems.
- Apply responsible and efficient scanning workflows.

---

## Course Structure

### Module 01 — Fundamentals

Build the foundation required to understand web content discovery and Feroxbuster.

| # | Lesson |
|---|---|
| 01 | Introduction |
| 02 | Web Content Discovery |
| 03 | HTTP Basics |
| 04 | URLs, Paths, and Endpoints |
| 05 | HTTP Status Codes |

### Module 02 — Installation and Basic Usage

Install Feroxbuster and understand its essential command-line workflow.

| # | Lesson |
|---|---|
| 06 | Installing Feroxbuster |
| 07 | Basic Usage |
| 08 | Target Selection |
| 09 | Wordlists |

### Module 03 — Discovery and Enumeration

Explore recursive scanning, extensions, and response filtering techniques.

| # | Lesson |
|---|---|
| 10 | Recursive Scanning |
| 11 | Recursion Depth and Strategies |
| 12 | File Extensions |
| 13 | Status Code Filtering |
| 14 | Response Size, Word, and Line Filtering |
| 15 | Regex and Response Filtering |

### Module 04 — Performance and Request Configuration

Learn how to control scanning behavior and configure HTTP requests.

| # | Lesson |
|---|---|
| 16 | Threads and Performance |
| 17 | Rate Limiting and Scan Control |
| 18 | Authentication, Headers, and Cookies |
| 19 | Proxy, TLS, and Request Configuration |

### Module 05 — Professional Workflows

Develop practical skills for reporting, maintenance, troubleshooting, and efficient scanning.

| # | Lesson |
|---|---|
| 20 | Output Formats and Reporting |
| 21 | Configuration and Updates |
| 22 | Troubleshooting |
| 23 | Best Practices |
| 24 | Real-World Workflows |

---

## Recommended Learning Path

Follow the lessons in numerical order.

1. **Understand:** Read the concepts before executing commands.
2. **Practice:** Run commands in a local or explicitly authorized environment.
3. **Observe:** Examine HTTP responses and Feroxbuster output.
4. **Experiment:** Change one parameter at a time and compare results.
5. **Review:** Complete the knowledge checks and practical exercises.

Do not skip the fundamentals. Understanding HTTP, URLs, response codes, and wordlists makes advanced enumeration significantly easier.

---

## Lab Environment

All practical exercises should be performed against:

- Localhost applications.
- Intentionally vulnerable training applications.
- CTF environments where testing is explicitly permitted.
- Systems for which you have written authorization.

Example local target:

```bash
http://127.0.0.1:8080
```

Example basic scan:

```bash
feroxbuster -u http://127.0.0.1:8080
```

Use only targets you own or have explicit permission to test.

---

## Prerequisites

Recommended knowledge:

- Basic Linux command-line usage.
- Basic networking concepts.
- Fundamental HTTP knowledge.
- Familiarity with URLs and web applications.

No previous Feroxbuster experience is required.

---

## Completion Checklist

Use this checklist to track your progress.

- [x] 01 — Introduction
- [x] 02 — Web Content Discovery
- [x] 03 — HTTP Basics
- [x] 04 — URLs, Paths, and Endpoints
- [x] 05 — HTTP Status Codes
- [x] 06 — Installing Feroxbuster
- [x] 07 — Basic Usage
- [x] 08 — Target Selection
- [x] 09 — Wordlists
- [x] 10 — Recursive Scanning
- [x] 11 — Recursion Depth and Strategies
- [x] 12 — File Extensions
- [x] 13 — Status Code Filtering
- [x] 14 — Response Size, Word, and Line Filtering
- [x] 15 — Regex and Response Filtering
- [x] 16 — Threads and Performance
- [x] 17 — Rate Limiting and Scan Control
- [x] 18 — Authentication, Headers, and Cookies
- [x] 19 — Proxy, TLS, and Request Configuration
- [x] 20 — Output Formats and Reporting
- [x] 21 — Configuration and Updates
- [x] 22 — Troubleshooting
- [x] 23 — Best Practices
- [x] 24 — Real-World Workflows

<details>
<summary><strong>Course Completion</strong></summary>

**Course 02 — Completed**

All 24 lessons have been completed.

</details>

---

## References

- [Feroxbuster — Official GitHub Repository](https://github.com/epi052/feroxbuster)
- [Feroxbuster — Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster — Command-Line Reference](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster — docs.rs](https://docs.rs/feroxbuster/latest/feroxbuster/)

---

## Disclaimer

This course is intended for educational purposes.

Feroxbuster is a powerful web content discovery tool. Use it responsibly and only against systems you own or have explicit authorization to test.

The author does not support unauthorized access, disruption, or malicious activity.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>