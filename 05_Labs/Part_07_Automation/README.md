
# Part 07 — Automation

## Overview

Welcome to Part 07 of the Feroxbuster Master Academy.

This section focuses on automating Feroxbuster workflows using Bash and Python. You will learn how to execute scans programmatically, manage multiple targets, process scan output, and generate structured reports.

The goal is to move beyond manually executing individual commands and develop reusable automation workflows.

---

## Learning Objectives

By completing this section, you will learn how to:

- Automate Feroxbuster with Bash scripts.
- Execute Feroxbuster through Python.
- Validate command-line arguments and dependencies.
- Create reusable scanning functions.
- Manage predefined target lists.
- Perform sequential and parallel batch scans.
- Save timestamped scan results.
- Process standard and NDJSON output.
- Extract URLs and remove duplicate entries.
- Generate automated scan summaries.
- Handle execution errors and failed scans.

---

## Labs

| Lab | Topic | Description |
|---|---|---|
| 33 | Bash Automation | Automate Feroxbuster using Bash scripts, variables, arguments, functions, and menus. |
| 34 | Python Automation | Execute Feroxbuster with Python, manage subprocesses, validate inputs, and process JSON output. |
| 35 | Batch Target Scanning | Automate scans against predefined authorized targets using Bash, Python, and parallel execution. |
| 36 | Output Processing | Filter, extract, organize, and analyze Feroxbuster scan results. |

---

## Lab Details

### Lab 33 — Bash Automation

**File:** `33_Bash_Automation.md`

Topics covered:

- Introduction to Bash automation.
- Creating executable scripts.
- Using positional arguments.
- Accepting target URLs and wordlists.
- Validating dependencies and inputs.
- Generating timestamped output files.
- Configurable scan options.
- Reusable Bash functions.
- Interactive scan menus.

**Practical Goal:** Build a reusable Bash script that validates inputs, executes Feroxbuster, and automatically saves scan results.

### Lab 34 — Python Automation

**File:** `34_Python_Automation.md`

Topics covered:

- Python `subprocess` module.
- Filesystem operations with `pathlib`.
- Command-line arguments with `argparse`.
- Dependency and wordlist validation.
- Capturing process output.
- Timestamped result generation.
- Reusable Python functions.
- Sequential multiple-target execution.
- NDJSON processing.
- Timeout and execution error handling.

**Practical Goal:** Develop a Python-based Feroxbuster automation tool with configurable options and structured result handling.

### Lab 35 — Batch Target Scanning

**File:** `35_Batch_Target_Scanning.md`

Topics covered:

- Creating target lists.
- Bash-based sequential scanning.
- Organizing results by target.
- Scan status reporting.
- Python-based batch scanning.
- Target validation and deduplication.
- Feroxbuster parallel scanning.
- Sequential versus parallel execution.
- Batch scan summaries.

**Practical Goal:** Build a batch scanning workflow that processes predefined authorized targets and generates individual results and a summary report.

### Lab 36 — Output Processing

**File:** `36_Output_Processing.md`

Topics covered:

- Understanding Feroxbuster output formats.
- Standard output and file output.
- NDJSON output.
- Filtering with `grep`.
- URL extraction with regular expressions.
- Removing duplicates with `sort` and `uniq`.
- Counting results with `wc`.
- Processing JSON with `jq`.
- Processing NDJSON with Python.
- Generating URL reports.
- Searching for interesting paths.
- Building combined processing scripts.

**Practical Goal:** Create an output-processing workflow that extracts URLs, removes duplicates, identifies interesting paths, and generates a summary.

---

## Recommended Learning Order

Complete the labs in sequence:

1. **Lab 33 — Bash Automation:** Learn shell scripting and automate individual scans.
2. **Lab 34 — Python Automation:** Build more flexible automation with Python.
3. **Lab 35 — Batch Target Scanning:** Apply automation to multiple predefined targets.
4. **Lab 36 — Output Processing:** Turn raw scan results into organized information.

Each lab builds on concepts introduced in the previous exercises.

---

## Lab Environment

The exercises use the local Feroxbuster training environment.

| Component | Location |
|---|---|
| HTTP training target | `http://127.0.0.1:8000` |
| HTTPS training target | `https://127.0.0.1:8443` |
| Main lab directory | `~/feroxbuster-lab` |
| Bash scripts | `~/feroxbuster-lab/scripts` |
| Python scripts | `~/feroxbuster-lab/python` |
| Target lists | `~/feroxbuster-lab/targets` |
| Scan results | `~/feroxbuster-lab/results` |

### Start the HTTP Server

```bash
cd ~/feroxbuster-lab/public
python3 -m http.server 8000 --bind 127.0.0.1
```

### Start the HTTPS Server

```bash
cd ~/feroxbuster-lab/https
python3 https_server.py
```

The HTTPS training server uses a self-signed certificate. Certificate verification must be handled appropriately during local testing.

---

## Required Tools

| Tool | Purpose |
|---|---|
| Feroxbuster | Web content discovery |
| Bash | Shell automation |
| Python 3 | Programmatic automation |
| jq | JSON processing |
| grep | Text filtering |
| sort | Sorting and deduplication |
| uniq | Removing adjacent duplicate lines |
| wc | Counting lines and entries |

Python's `subprocess`, `pathlib`, `argparse`, `json`, `datetime`, and `urllib.parse` modules are used throughout the exercises.

Most of these modules are included in Python's standard library.

---

## Automation Workflow

The following diagram illustrates the general workflow covered in this section.

```text
                Authorized Targets
                       |
                       v
                Target Validation
                       |
                       v
                Scan Configuration
                       |
                       v
              Feroxbuster Execution
                       |
                       v
                Result Collection
                       |
                       v
                Output Processing
                       |
                       v
                Result Organization
                       |
                       v
                Summary Generation
```

---

## Completion Checklist

- [ ] Completed Lab 33 — Bash Automation.
- [ ] Completed Lab 34 — Python Automation.
- [ ] Completed Lab 35 — Batch Target Scanning.
- [ ] Completed Lab 36 — Output Processing.
- [ ] Created reusable Bash automation scripts.
- [ ] Created reusable Python automation scripts.
- [ ] Tested sequential batch scanning.
- [ ] Tested Feroxbuster parallel scanning.
- [ ] Processed NDJSON output.
- [ ] Extracted and deduplicated URLs.
- [ ] Generated automated scan summaries.
- [ ] Completed the practical challenges.
- [ ] Answered the knowledge checks.

---

## Expected Outcome

After completing Part 07, you should be able to create a basic automated Feroxbuster workflow that:

- Accepts predefined authorized targets.
- Validates required dependencies and input files.
- Executes scans using configurable options.
- Organizes output by target and execution time.
- Processes standard and structured scan results.
- Reports execution status and processing statistics.

The objective is not simply to automate commands, but to understand and control the complete workflow.

---

## Next Section

**Part 07 — Automation Completed**

Continue to the next available section of the Feroxbuster Master Academy roadmap.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
