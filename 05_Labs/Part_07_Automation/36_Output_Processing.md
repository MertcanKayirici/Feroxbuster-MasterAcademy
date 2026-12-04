
# Lab 36 — Output Processing

## Objective

Learn how to process, filter, analyze, and organize Feroxbuster scan results.

Feroxbuster can generate different types of output. Understanding how to process these results is essential when working with large enumeration datasets.

By the end of this lab, you will be able to:

- Understand Feroxbuster output formats.
- Filter scan results with command-line utilities.
- Extract URLs and HTTP status codes.
- Process NDJSON output with Python.
- Identify interesting discovered paths.
- Remove duplicate entries.
- Generate structured reports.
- Build a reusable output-processing workflow.

> **Scope:** Use scan results generated from your local training environment or explicitly authorized assessments.

---

## 1. Introduction to Output Processing

A Feroxbuster scan can discover many paths and resources.

For example:

```text
200      GET      12l      45w      512c http://127.0.0.1:8000/
200      GET       8l      30w      350c http://127.0.0.1:8000/about.html
200      GET      15l      60w      720c http://127.0.0.1:8000/docs/
403      GET       4l      10w      120c http://127.0.0.1:8000/admin/
```

The output contains useful information:

- HTTP status codes.
- HTTP methods.
- Response line counts.
- Response word counts.
- Response sizes.
- Discovered URLs.

Processing helps transform raw scan output into information that is easier to investigate.

Typical processing tasks include:

1. Filtering responses.
2. Extracting URLs.
3. Grouping results by status code.
4. Finding interesting paths.
5. Removing duplicates.
6. Generating reports.

---

## 2. Prepare the Lab Environment

Use the local training server:

```text
http://127.0.0.1:8000
```

Start it if necessary:

```bash
cd ~/feroxbuster-lab/public
python3 -m http.server 8000 --bind 127.0.0.1
```

Create the processing directories:

```bash
mkdir -p ~/feroxbuster-lab/results/processing
mkdir -p ~/feroxbuster-lab/python
```

Generate a scan result:

```bash
feroxbuster \
    -u http://127.0.0.1:8000 \
    -w ~/feroxbuster-lab/wordlists/extended-directories.txt \
    -d 2 \
    -o ~/feroxbuster-lab/results/processing/scan.txt
```

Inspect the output:

```bash
cat ~/feroxbuster-lab/results/processing/scan.txt
```

You now have a result file to use throughout this lab.

---

## 3. Understanding Output Formats

Feroxbuster supports different output modes.

### Standard output

The default output is designed for terminal readability.

Example:

```text
200      GET      12l      45w      512c http://127.0.0.1:8000/
200      GET       8l      30w      350c http://127.0.0.1:8000/about.html
403      GET       4l      10w      120c http://127.0.0.1:8000/admin/
```

### File output

Use `-o` to save scan output:

```bash
feroxbuster \
    -u http://127.0.0.1:8000 \
    -w ~/feroxbuster-lab/basic-wordlist.txt \
    -o ~/feroxbuster-lab/results/processing/scan.txt
```

### JSON output

Use `--json` to produce newline-delimited JSON (NDJSON):

```bash
feroxbuster \
    -u http://127.0.0.1:8000 \
    -w ~/feroxbuster-lab/basic-wordlist.txt \
    --json \
    -o ~/feroxbuster-lab/results/processing/scan.json
```

NDJSON is not a single JSON array.

Each line is an independent JSON object, which makes it suitable for line-by-line processing.

Inspect the output:

```bash
cat ~/feroxbuster-lab/results/processing/scan.json
```

---

## 4. Filtering Results with grep

The `grep` command searches text for matching patterns.

For example, find URLs containing `admin`:

```bash
grep -i "admin" \
    ~/feroxbuster-lab/results/processing/scan.txt
```

Find paths containing `backup`:

```bash
grep -i "backup" \
    ~/feroxbuster-lab/results/processing/scan.txt
```

Find paths containing documentation-related terms:

```bash
grep -Ei "docs|documentation|api" \
    ~/feroxbuster-lab/results/processing/scan.txt
```

### Useful grep options

| Option | Purpose |
|---|---|
| `-i` | Case-insensitive matching. |
| `-E` | Enables extended regular expressions. |
| `-n` | Displays line numbers. |
| `-v` | Displays lines that do not match. |
| `-c` | Counts matching lines. |
| `-o` | Displays only matching portions. |

Example:

```bash
grep -in "admin" \
    ~/feroxbuster-lab/results/processing/scan.txt
```

This displays matching lines with their line numbers.

---

## 5. Extracting URLs with grep

Feroxbuster standard output contains additional information alongside each discovered URL.

You can use a regular expression to extract HTTP and HTTPS URLs.

```bash
grep -Eo 'https?://[^[:space:]]+' \
    ~/feroxbuster-lab/results/processing/scan.txt
```

Save the extracted URLs:

```bash
grep -Eo 'https?://[^[:space:]]+' \
    ~/feroxbuster-lab/results/processing/scan.txt \
    > ~/feroxbuster-lab/results/processing/urls.txt
```

Inspect:

```bash
cat ~/feroxbuster-lab/results/processing/urls.txt
```

### Understanding the expression

```regex
https?://[^[:space:]]+
```

| Component | Meaning |
|---|---|
| `http` | Matches the HTTP prefix. |
| `s?` | Makes the `s` optional. |
| `://` | Matches the URL separator. |
| `[^[:space:]]` | Matches any non-whitespace character. |
| `+` | Matches one or more characters. |

This is a simple extraction expression, not a complete URL parser.

---

## 6. Removing Duplicate Results

The `sort` and `uniq` commands can help remove duplicate lines.

First, sort the extracted URLs:

```bash
sort ~/feroxbuster-lab/results/processing/urls.txt
```

Remove duplicate URLs:

```bash
sort -u \
    ~/feroxbuster-lab/results/processing/urls.txt \
    > ~/feroxbuster-lab/results/processing/unique-urls.txt
```

Inspect the result:

```bash
cat ~/feroxbuster-lab/results/processing/unique-urls.txt
```

Count the original entries:

```bash
wc -l ~/feroxbuster-lab/results/processing/urls.txt
```

Count unique entries:

```bash
wc -l ~/feroxbuster-lab/results/processing/unique-urls.txt
```

### Understanding sort and uniq

| Command | Purpose |
|---|---|
| `sort` | Sorts input lines. |
| `sort -u` | Sorts and removes duplicate lines. |
| `uniq` | Removes adjacent duplicate lines. |
| `wc -l` | Counts lines. |

`uniq` normally requires identical lines to be adjacent. Sorting first ensures duplicates are grouped together.

---

## 7. Counting Results

Counting results helps estimate the size of an enumeration.

Count all lines:

```bash
wc -l ~/feroxbuster-lab/results/processing/scan.txt
```

Count matching administrative paths:

```bash
grep -i "admin" \
    ~/feroxbuster-lab/results/processing/scan.txt \
    | wc -l
```

Count documentation-related paths:

```bash
grep -Ei "docs|documentation" \
    ~/feroxbuster-lab/results/processing/scan.txt \
    | wc -l
```

Count backup-related paths:

```bash
grep -i "backup" \
    ~/feroxbuster-lab/results/processing/scan.txt \
    | wc -l
```

These commands count matching output lines, not necessarily unique endpoints.

---

## 8. Understanding HTTP Status Codes in Results

HTTP status codes provide information about server responses.

Common codes encountered during content discovery include:

| Status | Meaning | General interpretation |
|---|---|---|
| 200 | OK | Resource was successfully returned. |
| 301 | Moved Permanently | Resource redirects permanently. |
| 302 | Found | Resource redirects temporarily. |
| 401 | Unauthorized | Authentication is required or has failed. |
| 403 | Forbidden | Access is refused. |
| 404 | Not Found | Requested resource was not found. |
| 405 | Method Not Allowed | HTTP method is not supported for the resource. |
| 500 | Internal Server Error | Server encountered an error. |

A status code alone does not establish whether a resource contains sensitive information or represents a vulnerability.

Always investigate the actual response and application behavior within the authorized assessment scope.

---

## 9. Processing NDJSON with jq

`jq` is a command-line JSON processor.

Check whether it is installed:

```bash
jq --version
```

If it is unavailable on Ubuntu or Debian:

```bash
sudo apt update
sudo apt install jq
```

Generate Feroxbuster JSON output:

```bash
feroxbuster \
    -u http://127.0.0.1:8000 \
    -w ~/feroxbuster-lab/basic-wordlist.txt \
    --json \
    -o ~/feroxbuster-lab/results/processing/scan.json
```

Inspect the JSON structure:

```bash
head -n 5 ~/feroxbuster-lab/results/processing/scan.json
```

Pretty-print each JSON object:

```bash
jq '.' ~/feroxbuster-lab/results/processing/scan.json
```

### Extracting a field

NDJSON contains multiple independent JSON objects.

Use `jq` to process them one at a time.

For example:

```bash
jq -r '.url? // empty' \
    ~/feroxbuster-lab/results/processing/scan.json
```

The `?` operator prevents an error when an object does not contain the requested field.

The `// empty` expression omits null or missing values.

### Important note

The exact fields depend on the JSON event structure emitted by your installed Feroxbuster version.

Inspect actual objects before relying on a field name in an automation script.

---

## 10. Processing NDJSON with Python

Python's `json` module can process NDJSON files line by line.

Create:

```bash
nano ~/feroxbuster-lab/python/process_results.py
```

Add:

```python
import json
from pathlib import Path

results_file = (
    Path.home()
    / "feroxbuster-lab"
    / "results"
    / "processing"
    / "scan.json"
)

if not results_file.is_file():
    raise FileNotFoundError(results_file)

processed = 0
invalid = 0

with results_file.open("r", encoding="utf-8") as file:
    for line_number, line in enumerate(file, start=1):

        if not line.strip():
            continue

        try:
            entry = json.loads(line)

        except json.JSONDecodeError:
            invalid += 1
            print(f"[-] Invalid JSON on line {line_number}")
            continue

        processed += 1

        print(f"\n[+] JSON object #{processed}")
        print(json.dumps(entry, indent=2))

print("\n========== PROCESSING SUMMARY ==========")
print(f"Processed objects: {processed}")
print(f"Invalid lines: {invalid}")
```

Run:

```bash
python3 ~/feroxbuster-lab/python/process_results.py
```

### Understanding the workflow

| Component | Purpose |
|---|---|
| `json.loads()` | Parses an individual JSON line. |
| `json.dumps()` | Formats a Python object as JSON text. |
| `enumerate()` | Tracks line numbers. |
| `JSONDecodeError` | Handles invalid JSON data. |
| `Path.open()` | Opens the result file. |

This approach avoids loading the entire NDJSON file into memory.

---

## 11. Extracting Data from JSON Objects

After inspecting your actual JSON output, you can extract fields that are present in the objects.

For example, if an object contains a `url` field:

```python
url = entry.get("url")

if url:
    print(url)
```

If an object contains a `status` field:

```python
status = entry.get("status")

if status is not None:
    print(status)
```

If the structure contains nested objects, access them carefully:

```python
response = entry.get("response", {})

if isinstance(response, dict):
    print(response)
```

### Why inspect the schema first?

Different event types may contain different fields.

Assuming every JSON object has the same structure can cause errors or incorrect reports.

A reliable processing workflow should:

1. Inspect sample objects.
2. Identify the event types.
3. Confirm the available fields.
4. Handle missing values.
5. Validate the extracted data.

---

## 12. Generating a URL Report with Python

Create a small report containing unique URLs.

This exercise uses the `url` field only when it is present in the JSON object.

Create:

```bash
nano ~/feroxbuster-lab/python/url_report.py
```

Add:

```python
import json
from pathlib import Path

home = Path.home()

input_file = (
    home
    / "feroxbuster-lab"
    / "results"
    / "processing"
    / "scan.json"
)

output_file = (
    home
    / "feroxbuster-lab"
    / "results"
    / "processing"
    / "url-report.txt"
)

urls = set()

with input_file.open("r", encoding="utf-8") as file:
    for line_number, line in enumerate(file, start=1):

        if not line.strip():
            continue

        try:
            entry = json.loads(line)

        except json.JSONDecodeError:
            print(f"[-] Invalid JSON on line {line_number}")
            continue

        if not isinstance(entry, dict):
            continue

        url = entry.get("url")

        if isinstance(url, str) and url:
            urls.add(url)

with output_file.open("w", encoding="utf-8") as file:
    for url in sorted(urls):
        file.write(url + "\n")

print(f"[+] Unique URLs extracted: {len(urls)}")
print(f"[+] Report saved: {output_file}")
```

Run:

```bash
python3 ~/feroxbuster-lab/python/url_report.py
```

Inspect:

```bash
cat ~/feroxbuster-lab/results/processing/url-report.txt
```

If your installed version emits URL information under a different field or event structure, adapt the extraction logic after inspecting the actual JSON output.

---

## 13. Searching for Interesting Paths

Certain path names may deserve closer investigation during an authorized assessment.

Examples include:

- `admin`
- `backup`
- `config`
- `internal`
- `uploads`
- `private`
- `docs`
- `api`

Search the standard output:

```bash
grep -Ei 'admin|backup|config|internal|uploads|private|docs|api' \
    ~/feroxbuster-lab/results/processing/scan.txt
```

Save the matching lines:

```bash
grep -Ei 'admin|backup|config|internal|uploads|private|docs|api' \
    ~/feroxbuster-lab/results/processing/scan.txt \
    > ~/feroxbuster-lab/results/processing/interesting-paths.txt
```

Inspect:

```bash
cat ~/feroxbuster-lab/results/processing/interesting-paths.txt
```

### Important distinction

A path name is not evidence of a vulnerability.

For example:

- `/admin/` may be a normal administrative interface.
- `/backup/` may contain harmless public documentation.
- `/config/` may be inaccessible.
- `/uploads/` may contain ordinary user content.

Use response behavior and application context to determine whether further investigation is appropriate.

---

## 14. Creating a Combined Processing Script

You can combine several processing operations into one Bash script.

Create:

```bash
nano ~/feroxbuster-lab/scripts/process-results.sh
```

Add:

```bash
#!/usr/bin/env bash

set -u

INPUT_FILE="$HOME/feroxbuster-lab/results/processing/scan.txt"
OUTPUT_DIR="$HOME/feroxbuster-lab/results/processing"

if [[ ! -f "$INPUT_FILE" ]]; then
    echo "[-] Input file not found: $INPUT_FILE"
    exit 1
fi

URL_FILE="$OUTPUT_DIR/urls.txt"
UNIQUE_FILE="$OUTPUT_DIR/unique-urls.txt"
INTERESTING_FILE="$OUTPUT_DIR/interesting-paths.txt"
SUMMARY_FILE="$OUTPUT_DIR/processing-summary.txt"

echo "[+] Extracting URLs..."

grep -Eo 'https?://[^[:space:]]+' "$INPUT_FILE" \
    > "$URL_FILE" || true

echo "[+] Removing duplicate URLs..."

sort -u "$URL_FILE" > "$UNIQUE_FILE"

echo "[+] Searching for interesting paths..."

grep -Ei 'admin|backup|config|internal|uploads|private|docs|api' \
    "$INPUT_FILE" > "$INTERESTING_FILE" || true

TOTAL_LINES=$(wc -l < "$INPUT_FILE")
TOTAL_URLS=$(wc -l < "$URL_FILE")
UNIQUE_URLS=$(wc -l < "$UNIQUE_FILE")
INTERESTING_COUNT=$(wc -l < "$INTERESTING_FILE")

{
    echo "Feroxbuster Output Processing Summary"
    echo "======================================"
    echo "Input file: $INPUT_FILE"
    echo "Total output lines: $TOTAL_LINES"
    echo "Extracted URL entries: $TOTAL_URLS"
    echo "Unique URLs: $UNIQUE_URLS"
    echo "Interesting path matches: $INTERESTING_COUNT"
} > "$SUMMARY_FILE"

echo "[+] Processing completed."
echo "[+] Summary: $SUMMARY_FILE"
```

Make it executable:

```bash
chmod +x ~/feroxbuster-lab/scripts/process-results.sh
```

Run:

```bash
~/feroxbuster-lab/scripts/process-results.sh
```

Inspect the generated files:

```bash
ls -lh ~/feroxbuster-lab/results/processing/
```

Read the summary:

```bash
cat ~/feroxbuster-lab/results/processing/processing-summary.txt
```

This script performs basic text processing. It does not interpret every Feroxbuster response field or replace manual verification.

---

## 15. Practical Challenges

Complete these challenges using your local scan results.

### Challenge 1 — Inspect Standard Output

Generate a standard Feroxbuster output file and identify:

- HTTP status codes.
- Response sizes.
- Discovered URLs.
- Different response types.

### Challenge 2 — Extract URLs

Use `grep` to extract URLs from standard output.

Save the results to a separate file.

### Challenge 3 — Remove Duplicates

Use `sort -u` to generate a unique URL list.

Compare the original and unique entry counts.

### Challenge 4 — Search Interesting Paths

Find paths containing:

- `admin`
- `backup`
- `docs`
- `api`
- `internal`

Save the matches separately.

### Challenge 5 — Generate JSON Output

Run Feroxbuster with `--json`.

Inspect the resulting NDJSON file.

Identify the actual fields present in the output.

### Challenge 6 — Python JSON Processing

Write a Python script that:

- Opens the NDJSON file.
- Processes it line by line.
- Handles invalid JSON.
- Counts processed objects.

### Challenge 7 — URL Extraction

Modify the Python script to extract unique URLs from the actual JSON field containing URL information.

Do not assume the field name without inspecting the output.

### Challenge 8 — Combined Processing Tool

Build a reusable processing script that:

- Accepts an input file.
- Extracts URLs.
- Removes duplicates.
- Searches interesting path names.
- Generates a summary.
- Saves all output files in a dedicated directory.

---

## 16. Knowledge Check

Answer the following questions:

1. What is output processing?
2. What is the purpose of Feroxbuster's `-o` option?
3. What is the difference between standard output and NDJSON?
4. Why is NDJSON processed line by line?
5. What does `grep -i` do?
6. What is the purpose of `grep -Eo`?
7. What is the difference between `sort -u` and `uniq`?
8. What does `wc -l` calculate?
9. What is `jq` used for?
10. Why should JSON fields be inspected before writing extraction logic?
11. Why should missing JSON fields be handled safely?
12. Why is a discovered path name not sufficient evidence of a vulnerability?
13. What is the benefit of generating a structured report?
14. Why should raw scan results be preserved?

---

## 17. Completion Checklist

- [ ] Prepared the output-processing environment.
- [ ] Generated standard Feroxbuster output.
- [ ] Generated NDJSON output.
- [ ] Inspected standard output.
- [ ] Filtered results with `grep`.
- [ ] Extracted URLs.
- [ ] Removed duplicate entries.
- [ ] Counted scan results.
- [ ] Processed NDJSON with `jq`.
- [ ] Processed NDJSON with Python.
- [ ] Inspected the actual JSON structure.
- [ ] Generated a URL report.
- [ ] Searched for interesting paths.
- [ ] Created a combined processing script.
- [ ] Completed the practical challenges.
- [ ] Answered the knowledge check.

---

## Key Takeaways

- Feroxbuster output can be processed using standard command-line utilities and Python.
- Standard output is convenient for human inspection.
- NDJSON is useful for structured processing and automation.
- `grep`, `sort`, `uniq`, and `wc` provide useful text-processing capabilities.
- `jq` and Python can process structured JSON data.
- Inspect actual JSON fields before building extraction logic.
- Preserve raw scan results for later verification.
- A discovered endpoint is an observation, not automatically a vulnerability.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
