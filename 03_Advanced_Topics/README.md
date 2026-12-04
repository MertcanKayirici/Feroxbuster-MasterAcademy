
# Feroxbuster Advanced Topics

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Advanced Concepts • Technical Analysis • Practical Labs
</p>

---

## Overview

The Advanced Topics section provides an in-depth exploration of Feroxbuster's internal concepts, discovery capabilities, filtering mechanisms, advanced operations, and practical workflows.

This section is designed to move beyond basic command execution and develop a deeper understanding of how to plan, configure, analyze, and optimize content discovery assessments.

The curriculum contains **24 lessons across 5 learning modules**.

## Learning Objectives

By completing this section, learners will be able to:

- Understand Feroxbuster's conceptual architecture and scanning model.
- Analyze HTTP request and response behavior.
- Explain recursive discovery and wordlist processing.
- Configure advanced filtering strategies.
- Manage concurrency and scanning resources.
- Work with authentication, sessions, and proxies.
- Troubleshoot scanning issues.
- Analyze wildcard and soft 404 responses.
- Optimize discovery performance.
- Conduct a structured content discovery assessment.

---

## Curriculum

### Part 01 — Architecture

<badge color="success">4/4 Completed</badge>

Understand the conceptual architecture and operational model of Feroxbuster.

| # | Lesson |
|---|---|
| 01 | [Feroxbuster Architecture](Part_01_Architecture/01_Feroxbuster_Architecture.md) |
| 02 | [Scanning Engine](Part_01_Architecture/02_Scanning_Engine.md) |
| 03 | [Request Response Lifecycle](Part_01_Architecture/03_Request_Response_Lifecycle.md) |
| 04 | [Concurrent Scanning Model](Part_01_Architecture/04_Concurrent_Scanning_Model.md) |

### Part 02 — Discovery Engine

<badge color="success">4/4 Completed</badge>

Explore how Feroxbuster discovers directories, files, and nested resources.

| # | Lesson |
|---|---|
| 05 | [Directory and File Discovery](Part_02_Discovery_Engine/05_Directory_and_File_Discovery.md) |
| 06 | [Recursive Discovery Engine](Part_02_Discovery_Engine/06_Recursive_Discovery_Engine.md) |
| 07 | [Wordlist Processing](Part_02_Discovery_Engine/07_Wordlist_Processing.md) |
| 08 | [Discovery Strategies](Part_02_Discovery_Engine/08_Discovery_Strategies.md) |

### Part 03 — Filtering Engine

<badge color="success">4/4 Completed</badge>

Learn how to interpret HTTP responses and reduce irrelevant discovery results.

| # | Lesson |
|---|---|
| 09 | [Status Code Filters](Part_03_Filtering_Engine/09_Status_Code_Filters.md) |
| 10 | [Size, Word and Line Filters](Part_03_Filtering_Engine/10_Size_Word_and_Line_Filters.md) |
| 11 | [Regex and Similarity Filters](Part_03_Filtering_Engine/11_Regex_and_Similarity_Filters.md) |
| 12 | [Auto Filtering and Calibration](Part_03_Filtering_Engine/12_Auto_Filtering_and_Calibration.md) |

### Part 04 — Advanced Operations

<badge color="success">6/6 Completed</badge>

Apply advanced configuration techniques for complex scanning environments.

| # | Lesson |
|---|---|
| 13 | [Advanced Recursion](Part_04_Advanced_Operations/13_Advanced_Recursion.md) |
| 14 | [Concurrency and Resource Management](Part_04_Advanced_Operations/14_Concurrency_and_Resource_Management.md) |
| 15 | [Authentication and Session Handling](Part_04_Advanced_Operations/15_Authentication_and_Session_Handling.md) |
| 16 | [Proxy and Network Integration](Part_04_Advanced_Operations/16_Proxy_and_Network_Integration.md) |
| 17 | [Configuration Priority](Part_04_Advanced_Operations/17_Configuration_Priority.md) |
| 18 | [Advanced Troubleshooting](Part_04_Advanced_Operations/18_Advanced_Troubleshooting.md) |

### Part 05 — Labs

<badge color="success">6/6 Completed</badge>

Apply the concepts from previous modules through practical analysis and a complete discovery project.

| # | Lab |
|---|---|
| 19 | [Analyzing HTTP Responses](Part_05_Labs/19_Analyzing_HTTP_Responses.md) |
| 20 | [Identifying Wildcard Responses](Part_05_Labs/20_Identifying_Wildcard_Responses.md) |
| 21 | [Optimizing Filter Rules](Part_05_Labs/21_Optimizing_Filter_Rules.md) |
| 22 | [Recursive Scan Analysis](Part_05_Labs/22_Recursive_Scan_Analysis.md) |
| 23 | [Performance Optimization](Part_05_Labs/23_Performance_Optimization.md) |
| 24 | [Advanced Discovery Project](Part_05_Labs/24_Advanced_Discovery_Project.md) |

---

## Recommended Learning Path

Follow the modules in order:

```text
Architecture
    |
    v
Discovery Engine
    |
    v
Filtering Engine
    |
    v
Advanced Operations
    |
    v
Practical Labs
    |
    v
Advanced Topics Completed
```

Each module builds upon the concepts introduced in the previous one.

The practical labs are intended to reinforce understanding through observation, experimentation, and evidence-based analysis.

---

## Practical Learning Guidelines

During the exercises:

1. Use authorized targets and controlled laboratory environments.
2. Understand each command before executing it.
3. Record important configuration choices.
4. Compare HTTP responses instead of relying only on status codes.
5. Validate interesting discoveries manually.
6. Avoid aggressive scanning configurations without a clear reason.
7. Document false positives and limitations.
8. Prioritize accuracy over the number of discovered URLs.

---

## Completion Status

| Module | Lessons | Status |
|---|---:|---|
| Part 01 — Architecture | 4/4 | Completed |
| Part 02 — Discovery Engine | 4/4 | Completed |
| Part 03 — Filtering Engine | 4/4 | Completed |
| Part 04 — Advanced Operations | 6/6 | Completed |
| Part 05 — Labs | 6/6 | Completed |
| **Total** | **24/24** | **Completed** |

<badge color="success">Advanced Topics — 100% Complete</badge>

---

## What Comes Next?

After completing Advanced Topics:

- Review the practical exercises.
- Revisit concepts that require additional practice.
- Verify commands against the official documentation.
- Consolidate useful findings in your personal notes.
- Continue with independent laboratory exercises.

The goal is to develop the ability to select appropriate techniques, interpret results, and make technical decisions without relying entirely on predefined commands.

---

## References

- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster GitHub Repository](https://github.com/epi052/feroxbuster)
- [Feroxbuster Command-Line Reference](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster Configuration Reference](https://epi052.github.io/feroxbuster-docs/configuration/ferox-config-toml/)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
```
