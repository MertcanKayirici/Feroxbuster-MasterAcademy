
# Lab 26 — Large Web Application Assessment

## 1. Lab Overview

Large web applications often contain hundreds or thousands of potential paths, multiple application modules, nested directories, static resources, and different content types.

Running a single scan with an excessively large wordlist is not always the most effective approach.

A structured assessment requires careful planning, appropriate wordlist selection, controlled concurrency, response filtering, and organized result management.

Feroxbuster provides several options that help manage larger content discovery assessments.

In this lab, you will simulate a larger web application assessment using the existing local environment and learn how to organize discovery into manageable stages.

### Learning Objectives

By the end of this lab, you should be able to:

- Plan a large-scale content discovery assessment.
- Divide an application into logical assessment areas.
- Select appropriate wordlists.
- Control scan concurrency.
- Configure request rates.
- Manage recursive enumeration.
- Reduce unnecessary requests.
- Identify response noise.
- Organize multiple scan outputs.
- Monitor scan performance.
- Build a repeatable assessment workflow.

---

## 2. Understanding Large Web Application Assessments

A large web application may contain multiple functional areas.

For example:

```text
Application
│
├── Public Website
│   ├── About
│   ├── Contact
│   └── Articles
│
├── Documentation
│   ├── Guides
│   └── API
│
├── Administration
│   ├── Dashboard
│   └── Settings
│
├── API
│   ├── v1
│   └── v2
│
├── Static Resources
│   ├── CSS
│   ├── JavaScript
│   └── Images
│
└── Uploads
    ├── Documents
    └── Media
```

Scanning every area with the same wordlist and configuration can generate unnecessary requests.

A better approach is to divide the application into logical assessment areas.

### 2.1 Assessment Strategy

| Assessment Area | Suggested Approach |
|---|---|
| Public Website | General directory discovery |
| Documentation | Documentation-oriented wordlist |
| Administration | Focused administrative paths |
| API | API-specific wordlist |
| Static Resources | File and extension discovery |
| Uploads | Focused file discovery |

The appropriate strategy depends on the application's architecture and authorized testing scope.

---

## 3. Prepare the Lab Environment

We will use the existing local web application.

### 3.1 Verify the Target

```bash
TARGET="http://127.0.0.1:8000"
```

Check connectivity:

```bash
curl -I "$TARGET/"
```

### 3.2 Define the Results Directory

```bash
RESULTS="$HOME/feroxbuster-lab/results/large-assessment"
```

Create the directory:

```bash
mkdir -p "$RESULTS"
```

### 3.3 Review Existing Wordlists

```bash
find ~/feroxbuster-lab/wordlists -type f -print
```

Inspect the available wordlists:

```bash
find ~/feroxbuster-lab/wordlists -type f -exec wc -l {} \;
```

This provides an overview of the available wordlists and their sizes.

### 3.4 Verify the Target Structure

Inspect the local application:

```bash
find ~/feroxbuster-lab/public -maxdepth 3 -type f -print
```

Identify the main application areas.

Your local environment may contain resources such as:

```text
/
├── assets/
├── docs/
├── admin/
├── backup/
├── api/
├── uploads/
├── internal/
└── cms-demo/
```

Use the actual structure present in your environment.

---

## 4. Stage 1 — Plan the Assessment

Before scanning, define the scope and assessment objectives.

### Assessment Scope

| Item | Value |
|---|---|
| Target | `127.0.0.1` |
| Port | `8000` |
| Protocol | HTTP |
| Tool | Feroxbuster |
| Assessment Type | Large-scale content discovery |
| Authorization | Local controlled environment |

### Assessment Objectives

The assessment will focus on:

1. General directory discovery.
2. Documentation discovery.
3. API discovery.
4. Administrative path discovery.
5. File and extension discovery.
6. Recursive enumeration.
7. Result comparison and analysis.

### Why Divide the Assessment?

Dividing the application into smaller areas helps you:

- Select more relevant wordlists.
- Reduce unnecessary requests.
- Understand scan results more easily.
- Identify which areas need additional enumeration.
- Troubleshoot individual scan stages.
- Maintain organized output files.

---

## 5. Stage 2 — Create an Organized Wordlist Structure

Create a dedicated directory for assessment wordlists:

```bash
mkdir -p ~/feroxbuster-lab/wordlists/large-assessment
```

Create a general wordlist:

```bash
cat > ~/feroxbuster-lab/wordlists/large-assessment/general.txt <<'EOF'
about
contact
docs
admin
api
assets
backup
uploads
internal
reports
dashboard
login
profile
settings
cms-demo
EOF
```

Create a documentation wordlist:

```bash
cat > ~/feroxbuster-lab/wordlists/large-assessment/documentation.txt <<'EOF'
docs
documentation
guides
manual
api
reference
getting-started
tutorials
examples
EOF
```

Create an API wordlist:

```bash
cat > ~/feroxbuster-lab/wordlists/large-assessment/api.txt <<'EOF'
v1
v2
users
products
orders
auth
status
health
version
docs
EOF
```

Create an administrative wordlist:

```bash
cat > ~/feroxbuster-lab/wordlists/large-assessment/admin.txt <<'EOF'
admin
administrator
dashboard
login
settings
users
reports
logs
config
management
EOF
```

Create a file-oriented wordlist:

```bash
cat > ~/feroxbuster-lab/wordlists/large-assessment/files.txt <<'EOF'
index
about
contact
readme
status
version
config
backup
report
EOF
```

Inspect the directory:

```bash
find ~/feroxbuster-lab/wordlists/large-assessment -type f -print
```

### Analysis

Compare the wordlists.

Answer:

1. Which wordlist contains the most general candidates?
2. Which wordlist is intended for API discovery?
3. Why should administrative paths use a focused wordlist?
4. How can wordlist organization improve assessment efficiency?

---

## 6. Stage 3 — Perform Initial Discovery

Start with a general discovery scan.

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  -t 20 \
  -o "$RESULTS/01-general-discovery.txt"
```

Inspect the results:

```bash
cat "$RESULTS/01-general-discovery.txt"
```

### What to Record

Record:

- Discovered directories.
- Discovered files.
- HTTP status codes.
- Response sizes.
- Redirect behavior.
- Potentially interesting application areas.

### Important

The thread count is a configuration choice, not a guarantee of scan performance.

Network conditions, server behavior, response times, and recursive scanning all affect the actual workload.

---

## 7. Stage 4 — Enumerate Individual Application Areas

Instead of using one wordlist for everything, perform focused scans.

### 7.1 Documentation Discovery

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/documentation.txt \
  -d 2 \
  -o "$RESULTS/02-documentation.txt"
```

Inspect:

```bash
cat "$RESULTS/02-documentation.txt"
```

### 7.2 API Discovery

```bash
feroxbuster -u "$TARGET/api" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/api.txt \
  -x json \
  -d 2 \
  -o "$RESULTS/03-api.txt"
```

Inspect:

```bash
cat "$RESULTS/03-api.txt"
```

### 7.3 Administrative Discovery

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/admin.txt \
  -d 2 \
  -o "$RESULTS/04-administration.txt"
```

Inspect:

```bash
cat "$RESULTS/04-administration.txt"
```

### 7.4 File Discovery

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/files.txt \
  -x html,txt,json \
  -o "$RESULTS/05-files.txt"
```

Inspect:

```bash
cat "$RESULTS/05-files.txt"
```

### Analysis

Compare the four scans.

Which assessment area produced the most relevant results?

Did any specialized wordlist identify resources that were not found during general discovery?

---

## 8. Stage 5 — Control Scan Concurrency

Large assessments can generate substantial request traffic.

Feroxbuster provides options for controlling concurrency.

### 8.1 Thread Count

The `-t` option controls the number of concurrent threads used by a scan.

Example:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  -t 10
```

Increase the thread count:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  -t 30
```

Compare the behavior.

Observe:

- Scan duration.
- Request activity.
- Response delays.
- Server resource usage.
- Error messages.

Do not assume that a higher thread count always improves performance.

### 8.2 Scan Limit

The `-L` option controls the maximum number of concurrent directory scans.

Example:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  -t 20 \
  -L 2
```

This can help control the number of concurrent directory scans during recursive enumeration.

### 8.3 Understand the Difference

| Option | Purpose |
|---|---|
| `-t` | Controls concurrent threads. |
| `-L` | Controls the maximum number of concurrent directory scans. |

These options influence different aspects of scan concurrency.

---

## 9. Stage 6 — Control Request Rates

A large assessment should not generate unnecessary traffic.

Feroxbuster provides:

```text
--rate-limit
```

This option limits requests per second for each directory scan.

Example:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  --rate-limit 10 \
  -o "$RESULTS/06-rate-limited.txt"
```

### Important: Per-Directory Behavior

The rate limit applies per directory scan.

When multiple directory scans are active, aggregate request traffic can be higher than the configured rate for a single directory.

For example, multiple concurrent directory scans can each generate requests within their own rate limit.

Therefore, consider:

- Number of concurrent scans.
- Recursion depth.
- Wordlist size.
- Target response times.
- Server capacity.

### 6.1 Compare Configurations

Run a small controlled comparison:

**Configuration A**

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  -t 10 \
  --rate-limit 5 \
  -o "$RESULTS/06-config-a.txt"
```

**Configuration B**

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  -t 20 \
  --rate-limit 10 \
  -o "$RESULTS/06-config-b.txt"
```

Record the observed differences.

Do not use scan duration alone as the measure of quality.

Also consider request volume, completeness, and server behavior.

---

## 10. Stage 7 — Manage Recursive Enumeration

Recursive scanning can significantly increase the number of requests.

A discovered directory may trigger another scan using the configured wordlist.

For a large application, uncontrolled recursion can create substantial additional work.

### 10.1 Limit Recursion Depth

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  -d 2 \
  -o "$RESULTS/07-depth-two.txt"
```

### 10.2 Increase Recursion Depth

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  -d 4 \
  -o "$RESULTS/07-depth-four.txt"
```

Compare the results.

### 10.3 Disable Recursion

For a non-recursive scan:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  --no-recursion \
  -o "$RESULTS/07-no-recursion.txt"
```

### Analysis

Answer:

1. How did increasing recursion depth affect the results?
2. Did deeper recursion discover additional resources?
3. Did the scan generate more requests?
4. When might disabling recursion be useful?

### Important

Choose recursion depth according to the target and assessment objective.

Deeper recursion does not guarantee better findings.

---

## 11. Stage 8 — Reduce Response Noise

Large scans may produce many responses that are not useful.

Filtering helps focus analysis on relevant results.

### 11.1 Exclude a Status Code

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  -C 404 \
  -o "$RESULTS/08-status-filtered.txt"
```

### 11.2 Exclude Empty Responses

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  -S 0 \
  -o "$RESULTS/08-size-filtered.txt"
```

### 11.3 Combine Filters

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  -C 404 \
  -S 0 \
  -o "$RESULTS/08-combined-filtering.txt"
```

### Important

Filtering can remove useful responses if the criteria are too broad.

Always preserve an unfiltered baseline.

Review the target's normal response behavior before choosing filters.

---

## 12. Stage 9 — Use Automatic Tuning Carefully

Feroxbuster provides options that can help adapt scanning behavior.

### 12.1 Automatic Tuning

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  --auto-tune \
  -o "$RESULTS/09-auto-tune.txt"
```

Automatic tuning attempts to reduce request rates when needed.

It does not replace careful assessment planning.

### 12.2 Automatic Bail

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  --auto-bail \
  -o "$RESULTS/09-auto-bail.txt"
```

Automatic bail can stop a directory scan when excessive errors are encountered.

### 12.3 Smart Mode

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  --smart \
  -o "$RESULTS/09-smart.txt"
```

Smart mode enables several adaptive and collection features, including:

- Automatic tuning.
- Word collection.
- Backup extension collection.

### 12.4 Thorough Mode

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  --thorough \
  -o "$RESULTS/09-thorough.txt"
```

Thorough mode enables the smart features and additional discovery behavior, including extension collection and directory listing scans.

These modes can change scan behavior and request volume.

Use them deliberately and understand their effects before applying them to larger targets.

---

## 13. Stage 10 — Monitor Scan Performance

Monitoring helps you understand whether a scan is progressing normally.

### 13.1 Observe Terminal Output

Run Feroxbuster normally and observe:

- Progress information.
- Discovered resources.
- Request errors.
- Response delays.
- Recursion activity.

### 13.2 Use Quiet Output When Appropriate

The `-q` option hides the banner and progress output.

Example:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  -q \
  -o "$RESULTS/10-quiet.txt"
```

### 13.3 Enable Verbose Output

The `-v` option increases output verbosity.

Example:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  -v \
  -o "$RESULTS/10-verbose.txt"
```

### 13.4 Use Debug Logging

For troubleshooting:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  --debug-log "$RESULTS/10-debug.log" \
  -o "$RESULTS/10-debug-scan.txt"
```

Debug logs can contain request-related information.

Review them before sharing or committing them.

---

## 14. Stage 11 — Organize Multiple Scan Results

A large assessment should maintain a predictable output structure.

Example:

```text
large-assessment/
├── 01-general-discovery.txt
├── 02-documentation.txt
├── 03-api.txt
├── 04-administration.txt
├── 05-files.txt
├── 06-rate-limited.txt
├── 06-config-a.txt
├── 06-config-b.txt
├── 07-depth-two.txt
├── 07-depth-four.txt
├── 07-no-recursion.txt
├── 08-status-filtered.txt
├── 08-size-filtered.txt
├── 08-combined-filtering.txt
├── 09-auto-tune.txt
├── 09-auto-bail.txt
├── 09-smart.txt
├── 09-thorough.txt
└── 10-debug.log
```

List the generated files:

```bash
find "$RESULTS" -maxdepth 1 -type f -print
```

Check their sizes:

```bash
du -h "$RESULTS"/*
```

Count lines in text outputs:

```bash
wc -l "$RESULTS"/*.txt
```

### Why Organize Results?

Organized output makes it easier to:

- Compare scan configurations.
- Reproduce findings.
- Identify missing assessment stages.
- Review false positives.
- Prepare reports.
- Troubleshoot errors.

---

## 15. Stage 12 — Export Structured Results

Feroxbuster supports JSON output.

JSON mode produces newline-delimited JSON (NDJSON), not one JSON array.

Use:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  --json \
  -o "$RESULTS/11-structured.json"
```

Each output line represents a JSON record.

### Inspect the Output

```bash
head -n 5 "$RESULTS/11-structured.json"
```

Validate individual lines:

```bash
python3 - "$RESULTS/11-structured.json" <<'PY'
import json
import sys

path = sys.argv[1]

with open(path, encoding="utf-8") as file:
    for line_number, line in enumerate(file, start=1):
        try:
            json.loads(line)
        except json.JSONDecodeError as error:
            print(f"Invalid JSON on line {line_number}: {error}")
PY
```

If the file contains diagnostic messages rather than valid JSON records, investigate the output and logging configuration.

### Important

JSON output requires an output destination such as `--output` or `--debug-log`.

Do not assume that the resulting file is a conventional JSON array.

---

## 16. Stage 13 — Build a Repeatable Assessment Workflow

A repeatable workflow reduces configuration mistakes.

Create a shell script:

```bash
cat > ~/feroxbuster-lab/run-large-assessment.sh <<'EOF'
#!/usr/bin/env bash

set -euo pipefail

TARGET="http://127.0.0.1:8000"
BASE="$HOME/feroxbuster-lab"
WORDLIST="$BASE/wordlists/large-assessment"
RESULTS="$BASE/results/large-assessment"

mkdir -p "$RESULTS"

echo "[1/4] General discovery"

feroxbuster -u "$TARGET" \
    -w "$WORDLIST/general.txt" \
    -t 20 \
    -o "$RESULTS/01-general.txt"

echo "[2/4] Documentation discovery"

feroxbuster -u "$TARGET" \
    -w "$WORDLIST/documentation.txt" \
    -d 2 \
    -o "$RESULTS/02-documentation.txt"

echo "[3/4] API discovery"

feroxbuster -u "$TARGET/api" \
    -w "$WORDLIST/api.txt" \
    -x json \
    -d 2 \
    -o "$RESULTS/03-api.txt"

echo "[4/4] File discovery"

feroxbuster -u "$TARGET" \
    -w "$WORDLIST/files.txt" \
    -x html,txt,json \
    -o "$RESULTS/04-files.txt"

echo "Assessment workflow completed."
echo "Results: $RESULTS"
EOF
```

Make it executable:

```bash
chmod +x ~/feroxbuster-lab/run-large-assessment.sh
```

Run it:

```bash
~/feroxbuster-lab/run-large-assessment.sh
```

### Important

This script executes scans sequentially.

Each stage starts after the previous stage finishes.

Review the target, wordlists, and scan configuration before execution.

For an actual assessment, adapt the script to the authorized scope and the target's response behavior.

---

## 17. Practical Assessment Tasks

Complete these tasks independently.

### Task 1 — Plan the Assessment

Identify the application's main functional areas.

Create an assessment scope document.

### Task 2 — Organize Wordlists

Create separate wordlists for:

- General directories.
- Documentation.
- APIs.
- Administrative paths.
- Files.

### Task 3 — Perform Initial Discovery

Run a general scan.

Record the main application areas.

### Task 4 — Perform Focused Scans

Run separate scans for documentation, APIs, administration, and files.

Compare their results.

### Task 5 — Test Concurrency

Run two controlled scans with different thread counts.

Compare the observed behavior.

### Task 6 — Test Scan Limits

Use `-L` to control concurrent directory scans.

Observe its effect during recursive discovery.

### Task 7 — Test Request Rate Limits

Compare two configurations using `--rate-limit`.

Explain why the configured limit does not necessarily represent the aggregate rate across every concurrent directory scan.

### Task 8 — Compare Recursion Strategies

Run scans with:

- `-d 2`
- `-d 4`
- `--no-recursion`

Compare the discovered resources and scan workload.

### Task 9 — Apply Filtering

Compare unfiltered and filtered results.

Explain which responses were excluded.

### Task 10 — Test Adaptive Features

Run separate scans using:

- `--auto-tune`
- `--auto-bail`
- `--smart`
- `--thorough`

Observe how their behavior differs.

### Task 11 — Export JSON Results

Generate NDJSON output.

Inspect and validate its records.

### Task 12 — Automate the Workflow

Build a shell script that executes at least three assessment stages.

Save each stage's results separately.

### Task 13 — Write an Assessment Report

Document:

- Assessment scope.
- Wordlist strategy.
- Scan configurations.
- Concurrency settings.
- Rate-limit settings.
- Recursion strategy.
- Filtering decisions.
- Discovered resources.
- Performance observations.
- Limitations.

---

## 18. Knowledge Check

Answer these questions before continuing.

1. Why should a large web application assessment be divided into logical stages?
2. Why might specialized wordlists be more effective than one generic wordlist?
3. What does the `-t` option control?
4. What does the `-L` option control?
5. What is the difference between thread count and scan limit?
6. How does `--rate-limit` behave across multiple concurrent directory scans?
7. Why can recursive enumeration increase request volume?
8. What does `--no-recursion` do?
9. Why should an unfiltered baseline be preserved?
10. What does `--auto-tune` attempt to do?
11. What is the purpose of `--auto-bail`?
12. What additional features does `--thorough` enable?
13. What is the difference between `-q` and `-v`?
14. What is NDJSON?
15. Why is structured output useful for automation?
16. Why should scan configurations be documented?
17. Why should scan performance not be evaluated only by duration?
18. What are the advantages of a repeatable assessment script?

---

## 19. Lab Completion Criteria

This lab is complete when:

- You have planned a structured assessment.
- You have organized specialized wordlists.
- You have performed general content discovery.
- You have performed focused application-area scans.
- You understand thread count and scan limits.
- You have tested request rate limiting.
- You have compared recursion configurations.
- You have applied response filtering.
- You understand adaptive scanning options.
- You have inspected debug and verbose output.
- You have generated and validated NDJSON output.
- You have created a repeatable shell workflow.
- You have documented your assessment results.

---

## 20. Next Lab

**Lab 27 — Full Content Discovery Assessment**

In the next lab, you will combine the techniques from the previous real-world labs into a complete content discovery assessment.

Topics include:

- Defining the complete assessment scope.
- Planning a multi-stage discovery workflow.
- Selecting wordlists based on application context.
- Performing directory and file discovery.
- Enumerating APIs and CMS-related paths.
- Handling authenticated resources.
- Applying filtering and recursion.
- Verifying discovered endpoints.
- Organizing evidence and results.
- Producing a final assessment report.

---

## References

- [Feroxbuster — Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster — Command-Line Options](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster — Configuration](https://epi052.github.io/feroxbuster-docs/configuration/ferox-config-toml/)
- [Feroxbuster — GitHub Repository](https://github.com/epi052/feroxbuster)
- [OWASP — Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [GNU Bash — Official Manual](https://www.gnu.org/software/bash/manual/)
- [Python — JSON Documentation](https://docs.python.org/3/library/json.html)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
