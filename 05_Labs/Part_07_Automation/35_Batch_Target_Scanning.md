
# Lab 35 — Batch Target Scanning

## Objective

Learn how to perform batch web content discovery with Feroxbuster.

Instead of launching scans manually against individual targets, you will build workflows that process multiple authorized targets from a predefined list.

By the end of this lab, you will be able to:

- Understand batch scanning workflows.
- Maintain target lists.
- Scan multiple targets with Bash.
- Scan multiple targets with Python.
- Organize results by target.
- Handle failed scans without interrupting the entire workflow.
- Use Feroxbuster's parallel scanning capabilities.
- Generate a basic batch scan summary.

> **Scope:** All exercises must use local training targets or systems for which you have explicit authorization. Do not scan arbitrary hosts or networks.

---

## 1. Introduction to Batch Target Scanning

Batch scanning means running a predefined scanning workflow against multiple targets.

For example, instead of executing these commands individually:

```bash
feroxbuster -u http://127.0.0.1:8000 -w ~/feroxbuster-lab/basic-wordlist.txt

feroxbuster -u https://127.0.0.1:8443 -w ~/feroxbuster-lab/basic-wordlist.txt
```

You can create a target list and automate the process.

Batch scanning is useful when:

- Assessing multiple authorized web applications.
- Repeating the same scan configuration.
- Keeping results organized by target.
- Reducing repetitive command execution.
- Creating consistent assessment workflows.

A batch scanning workflow typically contains:

1. Target collection.
2. Target validation.
3. Scan configuration.
4. Scan execution.
5. Result storage.
6. Execution status reporting.

---

## 2. Prepare the Lab Environment

Use the local HTTP and HTTPS training servers.

HTTP target:

```text
http://127.0.0.1:8000
```

HTTPS target:

```text
https://127.0.0.1:8443
```

Start the HTTP server:

```bash
cd ~/feroxbuster-lab/public
python3 -m http.server 8000 --bind 127.0.0.1
```

Start the HTTPS server in another terminal:

```bash
cd ~/feroxbuster-lab/https
python3 https_server.py
```

Create the target and result directories:

```bash
mkdir -p ~/feroxbuster-lab/targets
mkdir -p ~/feroxbuster-lab/results/batch
```

Verify both servers:

```bash
curl -I http://127.0.0.1:8000
```

```bash
curl -k -I https://127.0.0.1:8443
```

The `-k` option skips certificate verification for the local self-signed certificate.

It does not disable TLS encryption.

---

## 3. Creating a Target List

Create a file containing the authorized training targets:

```bash
nano ~/feroxbuster-lab/targets/targets.txt
```

Add:

```text
http://127.0.0.1:8000
https://127.0.0.1:8443
```

Save the file.

Inspect its contents:

```bash
cat ~/feroxbuster-lab/targets/targets.txt
```

Count the targets:

```bash
wc -l ~/feroxbuster-lab/targets/targets.txt
```

### Target list considerations

A target list should:

- Contain one target per line.
- Exclude blank lines.
- Contain only authorized targets.
- Avoid duplicate entries.
- Use the correct URL scheme.
- Be reviewed before execution.

For this lab, the list contains only two local training targets.

---

## 4. Manual Batch Scanning with a Bash Loop

The simplest batch scanning method is a Bash loop.

Create:

```bash
nano ~/feroxbuster-lab/scripts/batch-scan.sh
```

Add:

```bash
#!/usr/bin/env bash

set -u

TARGET_FILE="$HOME/feroxbuster-lab/targets/targets.txt"
WORDLIST="$HOME/feroxbuster-lab/basic-wordlist.txt"
RESULTS_DIR="$HOME/feroxbuster-lab/results/batch"

if ! command -v feroxbuster >/dev/null 2>&1; then
    echo "[-] Feroxbuster is not installed or not in PATH."
    exit 1
fi

if [[ ! -f "$TARGET_FILE" || ! -r "$TARGET_FILE" ]]; then
    echo "[-] Target file is missing or unreadable."
    exit 1
fi

if [[ ! -f "$WORDLIST" || ! -r "$WORDLIST" ]]; then
    echo "[-] Wordlist is missing or unreadable."
    exit 1
fi

mkdir -p "$RESULTS_DIR"

while IFS= read -r TARGET || [[ -n "$TARGET" ]]; do

    [[ -z "$TARGET" ]] && continue
    [[ "$TARGET" =~ ^[[:space:]]*# ]] && continue

    SAFE_NAME=$(printf '%s' "$TARGET" | sed 's|https\?://||; s|[^a-zA-Z0-9_-]|_|g')

    OUTPUT_FILE="$RESULTS_DIR/${SAFE_NAME}.txt"

    echo "========================================"
    echo "[+] Target: $TARGET"
    echo "[+] Output: $OUTPUT_FILE"
    echo "========================================"

    COMMAND=(
        feroxbuster
        -u "$TARGET"
        -w "$WORDLIST"
        -t 10
        -d 1
        -o "$OUTPUT_FILE"
    )

    if [[ "$TARGET" == https://127.0.0.1:* ]]; then
        COMMAND+=(--insecure)
    fi

    "${COMMAND[@]}"

    EXIT_CODE=$?

    echo "[+] Finished: $TARGET"
    echo "[+] Exit code: $EXIT_CODE"

done < "$TARGET_FILE"

echo "[+] Batch scanning workflow finished."
```

Make it executable:

```bash
chmod +x ~/feroxbuster-lab/scripts/batch-scan.sh
```

Run:

```bash
~/feroxbuster-lab/scripts/batch-scan.sh
```

### Understanding the Bash loop

| Component | Purpose |
|---|---|
| `while` | Repeats the scan workflow for each target. |
| `IFS=` | Prevents leading and trailing whitespace from being removed during reading. |
| `read -r` | Reads a line without interpreting backslashes. |
| `continue` | Skips blank lines and comments. |
| `COMMAND=(...)` | Builds a Bash array of command arguments. |
| `"${COMMAND[@]}"` | Executes the command while preserving argument boundaries. |
| `EXIT_CODE=$?` | Captures the exit status of the last command. |

The script runs scans sequentially.

The HTTPS training target receives `--insecure` because it uses a self-signed certificate.

---

## 5. Organizing Results by Target

The previous script creates a separate output file for each target.

Inspect the results:

```bash
ls -lh ~/feroxbuster-lab/results/batch/
```

Example structure:

```text
results/
└── batch/
    ├── 127_0_0_1_8000.txt
    └── 127_0_0_1_8443.txt
```

The filenames are generated from the target URL.

This makes it easier to identify which scan produced each result.

### Why separate output files?

Combining all scan results into one file can make analysis more difficult.

Separate files provide:

- Clear target identification.
- Easier result comparison.
- Independent troubleshooting.
- Simpler report generation.
- Better organization for repeated assessments.

For repeated runs, consider adding a timestamp to each filename to avoid overwriting previous results.

---

## 6. Adding Scan Status Reporting

A batch workflow should report whether each scan completed successfully.

Create:

```bash
nano ~/feroxbuster-lab/scripts/batch-status.sh
```

Add:

```bash
#!/usr/bin/env bash

set -u

TARGET_FILE="$HOME/feroxbuster-lab/targets/targets.txt"
WORDLIST="$HOME/feroxbuster-lab/basic-wordlist.txt"
RESULTS_DIR="$HOME/feroxbuster-lab/results/batch"

SUCCESS_COUNT=0
FAILED_COUNT=0

if ! command -v feroxbuster >/dev/null 2>&1; then
    echo "[-] Feroxbuster is not available."
    exit 1
fi

if [[ ! -r "$TARGET_FILE" || ! -r "$WORDLIST" ]]; then
    echo "[-] Required input files are missing or unreadable."
    exit 1
fi

mkdir -p "$RESULTS_DIR"

SUMMARY_FILE="$RESULTS_DIR/batch-summary.txt"

: > "$SUMMARY_FILE"

while IFS= read -r TARGET || [[ -n "$TARGET" ]]; do

    [[ -z "$TARGET" ]] && continue
    [[ "$TARGET" =~ ^[[:space:]]*# ]] && continue

    SAFE_NAME=$(printf '%s' "$TARGET" | sed 's|https\?://||; s|[^a-zA-Z0-9_-]|_|g')

    OUTPUT_FILE="$RESULTS_DIR/${SAFE_NAME}.txt"

    echo "[+] Scanning: $TARGET"

    COMMAND=(
        feroxbuster
        -u "$TARGET"
        -w "$WORDLIST"
        -t 10
        -d 1
        -o "$OUTPUT_FILE"
    )

    if [[ "$TARGET" == https://127.0.0.1:* ]]; then
        COMMAND+=(--insecure)
    fi

    if "${COMMAND[@]}"; then
        SUCCESS_COUNT=$((SUCCESS_COUNT + 1))
        STATUS="SUCCESS"
    else
        FAILED_COUNT=$((FAILED_COUNT + 1))
        STATUS="FAILED"
    fi

    printf '%s | %s\n' "$STATUS" "$TARGET" >> "$SUMMARY_FILE"

done < "$TARGET_FILE"

echo "========================================"
echo "Batch Scan Summary"
echo "========================================"
echo "Successful scans: $SUCCESS_COUNT"
echo "Failed scans: $FAILED_COUNT"
echo "Summary file: $SUMMARY_FILE"

if [[ "$FAILED_COUNT" -gt 0 ]]; then
    exit 1
fi

exit 0
```

Make it executable:

```bash
chmod +x ~/feroxbuster-lab/scripts/batch-status.sh
```

Run:

```bash
~/feroxbuster-lab/scripts/batch-status.sh
```

Inspect the summary:

```bash
cat ~/feroxbuster-lab/results/batch/batch-summary.txt
```

Example:

```text
SUCCESS | http://127.0.0.1:8000
SUCCESS | https://127.0.0.1:8443
```

The summary reports process completion status.

A successful exit code does not mean that every expected endpoint was discovered. It means the Feroxbuster process completed with a zero exit status.

---

## 7. Batch Scanning with Python

Python can provide more control over target validation, execution, and reporting.

Create:

```bash
nano ~/feroxbuster-lab/python/batch_scan.py
```

Add:

```python
import shutil
import subprocess
from datetime import datetime
from pathlib import Path
from urllib.parse import urlparse

HOME = Path.home()

TARGET_FILE = HOME / "feroxbuster-lab" / "targets" / "targets.txt"
WORDLIST = HOME / "feroxbuster-lab" / "basic-wordlist.txt"

RESULTS_DIR = HOME / "feroxbuster-lab" / "results" / "batch-python"


def check_dependencies():
    executable = shutil.which("feroxbuster")

    if executable is None:
        raise RuntimeError("Feroxbuster was not found in PATH.")

    return executable


def validate_wordlist():
    if not WORDLIST.is_file():
        raise FileNotFoundError(f"Wordlist not found: {WORDLIST}")

    if not WORDLIST.stat().st_size:
        raise ValueError("Wordlist is empty.")

    return WORDLIST.resolve()


def validate_target(target):
    parsed = urlparse(target)

    if parsed.scheme not in ("http", "https"):
        return False

    if not parsed.hostname:
        return False

    return True


def load_targets():
    if not TARGET_FILE.is_file():
        raise FileNotFoundError(f"Target file not found: {TARGET_FILE}")

    targets = []

    with TARGET_FILE.open("r", encoding="utf-8") as file:
        for line in file:
            target = line.strip()

            if not target or target.startswith("#"):
                continue

            if not validate_target(target):
                print(f"[-] Invalid target entry: {target}")
                continue

            targets.append(target)

    return list(dict.fromkeys(targets))


def create_output_name(target):
    parsed = urlparse(target)

    hostname = parsed.hostname.replace(".", "_")
    port = parsed.port or (443 if parsed.scheme == "https" else 80)

    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")

    return f"{hostname}_{port}_{timestamp}.txt"


def scan_target(executable, target, wordlist):
    output_file = RESULTS_DIR / create_output_name(target)

    command = [
        executable,
        "-u", target,
        "-w", str(wordlist),
        "-t", "10",
        "-d", "1",
        "-o", str(output_file)
    ]

    if target.startswith("https://127.0.0.1:8443"):
        command.append("--insecure")

    print("=" * 50)
    print(f"[+] Target: {target}")
    print(f"[+] Output: {output_file}")

    try:
        result = subprocess.run(command)

        return {
            "target": target,
            "status": "SUCCESS" if result.returncode == 0 else "FAILED",
            "exit_code": result.returncode,
            "output": str(output_file)
        }

    except OSError as error:
        return {
            "target": target,
            "status": "ERROR",
            "exit_code": None,
            "output": str(output_file),
            "error": str(error)
        }


def main():
    RESULTS_DIR.mkdir(parents=True, exist_ok=True)

    executable = check_dependencies()
    wordlist = validate_wordlist()
    targets = load_targets()

    if not targets:
        raise ValueError("No valid targets were found.")

    results = []

    for target in targets:
        result = scan_target(executable, target, wordlist)
        results.append(result)

    print("\n========== BATCH SUMMARY ==========")

    for result in results:
        print(
            f"{result['status']} | "
            f"{result['target']} | "
            f"Exit: {result['exit_code']}"
        )

    successful = sum(
        item["status"] == "SUCCESS" for item in results
    )

    failed = len(results) - successful

    print(f"\nSuccessful: {successful}")
    print(f"Failed or errored: {failed}")

    return 1 if failed else 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Run:

```bash
python3 ~/feroxbuster-lab/python/batch_scan.py
```

### Understanding the Python workflow

| Function | Responsibility |
|---|---|
| `check_dependencies()` | Checks whether Feroxbuster is available. |
| `validate_wordlist()` | Validates the wordlist. |
| `validate_target()` | Checks the URL structure. |
| `load_targets()` | Reads and deduplicates targets. |
| `create_output_name()` | Generates a unique output filename. |
| `scan_target()` | Executes one scan and returns its status. |
| `main()` | Coordinates the complete workflow. |

The URL validation checks basic structure only. It does not establish that a target is authorized or reachable.

The script intentionally uses a fixed local training target list. Do not turn an arbitrary URL list into an unrestricted scanning workflow.

---

## 8. Using Feroxbuster's Parallel Scanning

Feroxbuster provides a `--parallel` option for launching multiple child Feroxbuster processes when URLs are supplied through standard input.

This differs from the Bash and Python loops in previous sections.

A sequential loop starts one scan, waits for it to finish, and then starts the next scan.

The `--parallel` option allows multiple child scans to run concurrently.

For this exercise, use the local target list:

```bash
cat ~/feroxbuster-lab/targets/targets.txt
```

Run:

```bash
cat ~/feroxbuster-lab/targets/targets.txt | \
feroxbuster \
    --parallel 2 \
    -w ~/feroxbuster-lab/basic-wordlist.txt \
    -t 10 \
    -d 1 \
    --insecure
```

### Important considerations

- `--parallel` controls the number of child Feroxbuster instances.
- Each child performs its own scan.
- `-t` controls the thread count within each scan.
- Parallel scans can increase aggregate request volume.
- The total request load can be higher than the thread count of a single scan.
- Use conservative settings in shared or resource-constrained environments.

The command above uses `--insecure` for the local HTTPS target. This also disables certificate verification for the HTTP target, where it has no practical effect.

For a mixed HTTP/HTTPS target list, the Bash or Python approaches provide more control over per-target TLS settings.

---

## 9. Sequential vs. Parallel Scanning

Both approaches are useful, but they have different operational characteristics.

| Feature | Sequential loop | Parallel scanning |
|---|---|---|
| Execution | One scan at a time | Multiple child scans |
| Resource usage | Generally lower | Potentially higher |
| Output management | Easy to customize per target | Requires deliberate output planning |
| Error handling | Easy to handle per target | Requires additional process-level planning |
| Target-specific options | Straightforward | Less convenient for mixed configurations |
| Execution time | Can be longer | Can be shorter |

### Choosing an approach

Use sequential execution when:

- You need predictable request volume.
- Targets require different configurations.
- You want simple per-target reporting.
- You need to troubleshoot individual scans.

Consider parallel execution when:

- The target list is controlled.
- The environment can handle concurrent scans.
- Scan configurations are compatible.
- You have considered the combined request volume.

Parallel execution is not automatically better. It should be selected based on the assessment requirements.

---

## 10. Practical Challenges

Complete these challenges using the local training environment.

### Challenge 1 — Create a Target List

Create a target file containing the local HTTP and HTTPS servers.

### Challenge 2 — Bash Batch Scanner

Write a Bash script that:

- Reads targets from a file.
- Skips blank lines.
- Skips comment lines.
- Runs Feroxbuster sequentially.
- Saves separate output files.

### Challenge 3 — Result Organization

Modify your Bash script to:

- Generate timestamped filenames.
- Create the output directory automatically.
- Keep results from different targets separate.

### Challenge 4 — Status Reporting

Add counters for:

- Successful scans.
- Failed scans.

Generate a summary file.

### Challenge 5 — Python Batch Scanner

Build a Python script that:

- Loads targets from a file.
- Validates URL structure.
- Removes duplicate entries.
- Checks the wordlist.
- Executes Feroxbuster.
- Reports process exit codes.

### Challenge 6 — Error Handling

Add handling for:

- Missing target file.
- Missing wordlist.
- Missing Feroxbuster executable.
- Invalid target entries.
- Process execution errors.

### Challenge 7 — Parallel Scanning

Use Feroxbuster's `--parallel` option with the local target list.

Compare its execution behavior with the sequential approach.

### Challenge 8 — Final Batch Scanner

Build a reusable batch scanning workflow that:

- Uses a predefined authorized target list.
- Supports configurable wordlists.
- Uses conservative thread and recursion settings.
- Saves separate timestamped results.
- Reports success and failure counts.
- Generates a batch summary.
- Handles individual scan failures.
- Keeps the target scope explicit.

---

## 11. Knowledge Check

Answer the following questions:

1. What is batch target scanning?
2. Why is a target list useful?
3. Why should target lists be reviewed before execution?
4. What does `while IFS= read -r` accomplish in Bash?
5. Why should each target have a separate output file?
6. What is the purpose of `continue` in a loop?
7. How can Bash capture a command's exit status?
8. What does `urlparse()` help validate?
9. Why should duplicate targets be removed?
10. What is the difference between sequential and parallel scanning?
11. What does Feroxbuster's `--parallel` option do?
12. How does the `-t` option differ from `--parallel`?
13. Why can parallel scanning increase aggregate request volume?
14. Why does a successful process exit status not guarantee complete content discovery?

---

## 12. Completion Checklist

- [ ] Prepared the local HTTP and HTTPS targets.
- [ ] Created a target list.
- [ ] Executed a Bash-based batch scan.
- [ ] Saved separate results for each target.
- [ ] Added scan status reporting.
- [ ] Generated a batch summary.
- [ ] Created a Python batch scanner.
- [ ] Added target validation.
- [ ] Added duplicate removal.
- [ ] Added execution error handling.
- [ ] Tested Feroxbuster's `--parallel` option.
- [ ] Compared sequential and parallel execution.
- [ ] Completed the practical challenges.
- [ ] Answered the knowledge check.

---

## Key Takeaways

- Batch scanning automates repetitive scans across predefined targets.
- Target lists make scan scope easier to manage.
- Bash loops provide a straightforward sequential workflow.
- Python offers more control over validation and reporting.
- Separate output files simplify result analysis.
- Exit statuses help identify process-level failures.
- Feroxbuster's `--parallel` option launches multiple child scans.
- Thread count and parallel process count affect different levels of concurrency.
- Parallel scanning can increase aggregate request volume.
- Every automated target must remain within an explicitly authorized scope.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
