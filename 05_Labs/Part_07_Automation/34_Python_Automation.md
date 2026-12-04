
# Lab 34 — Python Automation

## Objective

Learn how to automate Feroxbuster scans using Python.

In this lab, you will use Python's standard library to execute Feroxbuster commands, validate inputs, manage scan configurations, and organize results.

By the end of this lab, you will be able to:

- Execute external commands with Python's `subprocess` module.
- Pass target URLs and wordlists as script arguments.
- Validate scan inputs.
- Build reusable scan functions.
- Save timestamped scan results.
- Process multiple authorized targets.
- Generate structured scan reports.

> **Scope:** Use these exercises only against your local training environment or systems for which you have explicit authorization.

---

## 1. Introduction to Python Automation

Python can automate command-line tools by executing external processes and managing their inputs and outputs.

The `subprocess` module allows Python programs to launch Feroxbuster and retrieve its exit status.

For example, the following command runs Feroxbuster manually:

```bash
feroxbuster -u http://127.0.0.1:8000 \
    -w ~/feroxbuster-lab/basic-wordlist.txt
```

Python can execute the same command:

```python
import subprocess

command = [
    "feroxbuster",
    "-u", "http://127.0.0.1:8000",
    "-w", "/home/user/feroxbuster-lab/basic-wordlist.txt"
]

subprocess.run(command)
```

Using a list of arguments is preferable to constructing a shell command string. It avoids unnecessary shell interpretation and makes argument handling more predictable.

---

## 2. Prepare the Lab Environment

Verify that Python is installed:

```bash
python3 --version
```

Verify that Feroxbuster is available:

```bash
feroxbuster --version
```

Create a directory for Python scripts:

```bash
mkdir -p ~/feroxbuster-lab/python
```

Create a directory for scan results:

```bash
mkdir -p ~/feroxbuster-lab/results/python
```

Use the local training server:

```text
http://127.0.0.1:8000
```

If the server is not running, start it:

```bash
cd ~/feroxbuster-lab/public
python3 -m http.server 8000 --bind 127.0.0.1
```

---

## 3. Your First Python Scan Script

Create a Python file:

```bash
nano ~/feroxbuster-lab/python/first_scan.py
```

Add:

```python
import subprocess

target = "http://127.0.0.1:8000"
wordlist = "/home/user/feroxbuster-lab/basic-wordlist.txt"

command = [
    "feroxbuster",
    "-u", target,
    "-w", wordlist
]

print("[+] Starting Feroxbuster...")

result = subprocess.run(command)

print(f"[+] Exit code: {result.returncode}")
```

Run:

```bash
python3 ~/feroxbuster-lab/python/first_scan.py
```

### Understanding the code

| Component | Purpose |
|---|---|
| `import subprocess` | Imports the module used to execute external processes. |
| `command` | Stores the executable and its arguments. |
| `subprocess.run()` | Executes the command and waits for it to finish. |
| `result.returncode` | Provides the process exit status. |

Replace `/home/user` with your actual Linux home directory if necessary.

A more portable version uses `Path.home()` instead of hardcoding the home directory. You will use that approach in the next section.

---

## 4. Using pathlib for File Paths

Hardcoded paths can make scripts difficult to reuse on different systems.

Python's `pathlib` module provides a convenient way to construct filesystem paths.

Create:

```bash
nano ~/feroxbuster-lab/python/pathlib_scan.py
```

Add:

```python
import subprocess
from pathlib import Path

home = Path.home()

target = "http://127.0.0.1:8000"
wordlist = home / "feroxbuster-lab" / "basic-wordlist.txt"

if not wordlist.is_file():
    raise FileNotFoundError(f"Wordlist not found: {wordlist}")

command = [
    "feroxbuster",
    "-u", target,
    "-w", str(wordlist)
]

subprocess.run(command)
```

Run:

```bash
python3 ~/feroxbuster-lab/python/pathlib_scan.py
```

### Why use pathlib?

- Avoids hardcoding the home directory.
- Makes path construction easier to read.
- Provides convenient file and directory checks.
- Works across different operating systems.

---

## 5. Accepting Command-Line Arguments

A reusable script should accept the target URL and wordlist as arguments.

Python provides the `argparse` module for this purpose.

Create:

```bash
nano ~/feroxbuster-lab/python/argument_scan.py
```

Add:

```python
import argparse
import subprocess
from pathlib import Path

parser = argparse.ArgumentParser(
    description="Run a Feroxbuster directory enumeration scan."
)

parser.add_argument(
    "-u",
    "--url",
    required=True,
    help="Target URL"
)

parser.add_argument(
    "-w",
    "--wordlist",
    required=True,
    help="Path to the wordlist"
)

args = parser.parse_args()

wordlist = Path(args.wordlist).expanduser()

if not wordlist.is_file():
    parser.error(f"Wordlist not found: {wordlist}")

if not wordlist.is_absolute():
    wordlist = wordlist.resolve()

command = [
    "feroxbuster",
    "-u", args.url,
    "-w", str(wordlist)
]

print(f"[+] Target: {args.url}")
print(f"[+] Wordlist: {wordlist}")

result = subprocess.run(command)

print(f"[+] Exit code: {result.returncode}")
```

Run:

```bash
python3 ~/feroxbuster-lab/python/argument_scan.py \
    -u http://127.0.0.1:8000 \
    -w ~/feroxbuster-lab/basic-wordlist.txt
```

Display help:

```bash
python3 ~/feroxbuster-lab/python/argument_scan.py --help
```

### Understanding argparse

| Argument | Purpose |
|---|---|
| `-u` | Short target URL option. |
| `--url` | Long target URL option. |
| `-w` | Short wordlist option. |
| `--wordlist` | Long wordlist option. |
| `required=True` | Makes the argument mandatory. |
| `parse_args()` | Reads and validates command-line arguments. |

---

## 6. Validating Dependencies and Inputs

Before launching Feroxbuster, a script should verify that the required executable and wordlist are available.

Create:

```bash
nano ~/feroxbuster-lab/python/validated_scan.py
```

Add:

```python
import argparse
import shutil
import subprocess
import sys
from pathlib import Path

def check_feroxbuster():
    executable = shutil.which("feroxbuster")

    if executable is None:
        print("[-] Feroxbuster was not found in PATH.")
        return None

    return executable


def validate_wordlist(path):
    wordlist = Path(path).expanduser()

    if not wordlist.is_file():
        print(f"[-] Wordlist not found: {wordlist}")
        return None

    if not wordlist.is_absolute():
        wordlist = wordlist.resolve()

    return wordlist


def main():
    parser = argparse.ArgumentParser(
        description="Validated Feroxbuster scan"
    )

    parser.add_argument("-u", "--url", required=True)
    parser.add_argument("-w", "--wordlist", required=True)

    args = parser.parse_args()

    executable = check_feroxbuster()

    if executable is None:
        return 1

    wordlist = validate_wordlist(args.wordlist)

    if wordlist is None:
        return 1

    if not wordlist.stat().st_size:
        print("[-] Wordlist is empty.")
        return 1

    command = [
        executable,
        "-u", args.url,
        "-w", str(wordlist)
    ]

    print("[+] Validation completed.")
    print("[+] Starting scan...")

    result = subprocess.run(command)

    return result.returncode


if __name__ == "__main__":
    sys.exit(main())
```

Run:

```bash
python3 ~/feroxbuster-lab/python/validated_scan.py \
    -u http://127.0.0.1:8000 \
    -w ~/feroxbuster-lab/basic-wordlist.txt
```

### Validation techniques

| Function | Purpose |
|---|---|
| `shutil.which()` | Checks whether an executable is available in `PATH`. |
| `Path.is_file()` | Checks whether a path points to a file. |
| `Path.stat()` | Retrieves file metadata, including its size. |
| `sys.exit()` | Returns the script's exit status to the operating system. |

The example checks whether the wordlist is empty. It does not verify that every entry is valid.

---

## 7. Capturing Scan Output

By default, `subprocess.run()` allows the child process to use the current terminal's standard output and standard error.

If you want to capture output inside Python, use `capture_output=True`.

Create:

```bash
nano ~/feroxbuster-lab/python/capture_output.py
```

Add:

```python
import subprocess
from pathlib import Path

target = "http://127.0.0.1:8000"
wordlist = Path.home() / "feroxbuster-lab" / "basic-wordlist.txt"

command = [
    "feroxbuster",
    "-u", target,
    "-w", str(wordlist)
]

result = subprocess.run(
    command,
    capture_output=True,
    text=True
)

print("=== STANDARD OUTPUT ===")
print(result.stdout)

print("=== STANDARD ERROR ===")
print(result.stderr)

print(f"Exit code: {result.returncode}")
```

Run:

```bash
python3 ~/feroxbuster-lab/python/capture_output.py
```

### Important distinction

| Attribute | Description |
|---|---|
| `result.stdout` | Captured standard output. |
| `result.stderr` | Captured standard error. |
| `result.returncode` | Process exit status. |

When using `capture_output=True`, output is collected in memory rather than displayed live in the terminal.

For large scans, consider redirecting output to a file instead of keeping all output in memory.

---

## 8. Saving Timestamped Results

You can use Python's `datetime` module to create unique output filenames.

Create:

```bash
nano ~/feroxbuster-lab/python/save_results.py
```

Add:

```python
import subprocess
from datetime import datetime
from pathlib import Path

home = Path.home()

target = "http://127.0.0.1:8000"
wordlist = home / "feroxbuster-lab" / "basic-wordlist.txt"

results_dir = home / "feroxbuster-lab" / "results" / "python"
results_dir.mkdir(parents=True, exist_ok=True)

timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")

output_file = results_dir / f"scan_{timestamp}.txt"

command = [
    "feroxbuster",
    "-u", target,
    "-w", str(wordlist),
    "-o", str(output_file)
]

print(f"[+] Target: {target}")
print(f"[+] Output: {output_file}")

result = subprocess.run(command)

if result.returncode == 0:
    print("[+] Scan completed.")
else:
    print(f"[-] Scan exited with code {result.returncode}.")

print(f"[+] Results location: {output_file}")
```

Run:

```bash
python3 ~/feroxbuster-lab/python/save_results.py
```

Check the output directory:

```bash
ls -lh ~/feroxbuster-lab/results/python/
```

Feroxbuster writes its output to the file specified by `-o`.

---

## 9. Building a Reusable Scan Function

Functions allow you to organize the scanning workflow into smaller components.

Create:

```bash
nano ~/feroxbuster-lab/python/scan_function.py
```

Add:

```python
import shutil
import subprocess
from pathlib import Path

def check_dependencies():
    executable = shutil.which("feroxbuster")

    if executable is None:
        raise RuntimeError("Feroxbuster is not installed or not in PATH.")

    return executable


def validate_wordlist(wordlist_path):
    wordlist = Path(wordlist_path).expanduser()

    if not wordlist.is_file():
        raise FileNotFoundError(f"Wordlist not found: {wordlist}")

    return wordlist.resolve()


def run_scan(target, wordlist, threads=20, depth=2):
    executable = check_dependencies()
    validated_wordlist = validate_wordlist(wordlist)

    command = [
        executable,
        "-u", target,
        "-w", str(validated_wordlist),
        "-t", str(threads),
        "-d", str(depth)
    ]

    print(f"[+] Starting scan against {target}")

    return subprocess.run(command)


def main():
    target = "http://127.0.0.1:8000"

    wordlist = (
        Path.home()
        / "feroxbuster-lab"
        / "basic-wordlist.txt"
    )

    result = run_scan(
        target=target,
        wordlist=wordlist,
        threads=20,
        depth=2
    )

    print(f"[+] Exit code: {result.returncode}")


if __name__ == "__main__":
    main()
```

Run:

```bash
python3 ~/feroxbuster-lab/python/scan_function.py
```

### Why use functions?

Functions separate responsibilities:

- Dependency checking.
- Wordlist validation.
- Scan execution.
- Main program flow.

This makes the code easier to maintain and extend.

---

## 10. Automating Multiple Targets

You can execute separate scans for multiple authorized targets.

For this exercise, use the local training server and its local HTTPS test server.

Create:

```bash
nano ~/feroxbuster-lab/python/multiple_targets.py
```

Add:

```python
import subprocess
from pathlib import Path

wordlist = (
    Path.home()
    / "feroxbuster-lab"
    / "basic-wordlist.txt"
)

targets = [
    "http://127.0.0.1:8000",
    "https://127.0.0.1:8443"
]

for target in targets:
    print("=" * 50)
    print(f"[+] Scanning: {target}")

    command = [
        "feroxbuster",
        "-u", target,
        "-w", str(wordlist),
        "-t", "10",
        "-d", "1"
    ]

    if target.startswith("https://127.0.0.1"):
        command.append("--insecure")

    result = subprocess.run(command)

    print(f"[+] Exit code: {result.returncode}")

print("[+] All target scans finished.")
```

Run:

```bash
python3 ~/feroxbuster-lab/python/multiple_targets.py
```

Make sure both local servers are running before executing the script.

The HTTPS example uses `--insecure` because the local training server uses a self-signed certificate.

This option disables certificate verification. It does not disable TLS encryption.

### Important considerations

- Each scan runs sequentially in this example.
- The script waits for each scan to finish.
- A failed scan does not automatically prevent the next scan from running.
- Multiple-target automation should always use an explicit authorized target list.

---

## 11. Processing Scan Results with Python

Feroxbuster supports JSON output through `--json`.

Its JSON output is newline-delimited JSON (NDJSON): each line is a separate JSON object, not one JSON array.

This makes it possible to process results line by line.

Create:

```bash
nano ~/feroxbuster-lab/python/process_json.py
```

Add:

```python
import json
import subprocess
from pathlib import Path

home = Path.home()

wordlist = home / "feroxbuster-lab" / "basic-wordlist.txt"

results_dir = home / "feroxbuster-lab" / "results" / "python"
results_dir.mkdir(parents=True, exist_ok=True)

json_file = results_dir / "scan.json"

command = [
    "feroxbuster",
    "-u", "http://127.0.0.1:8000",
    "-w", str(wordlist),
    "--json",
    "-o", str(json_file)
]

result = subprocess.run(command)

if result.returncode != 0:
    raise SystemExit(
        f"Feroxbuster exited with code {result.returncode}"
    )

print("[+] Reading NDJSON results...")

with json_file.open("r", encoding="utf-8") as file:
    for line_number, line in enumerate(file, start=1):
        if not line.strip():
            continue

        try:
            entry = json.loads(line)
        except json.JSONDecodeError:
            print(f"[-] Invalid JSON on line {line_number}")
            continue

        print(json.dumps(entry, indent=2))
```

Run:

```bash
python3 ~/feroxbuster-lab/python/process_json.py
```

### Understanding NDJSON processing

| Component | Purpose |
|---|---|
| `json.loads()` | Converts one JSON string into a Python object. |
| `json.dumps()` | Converts a Python object into a JSON string. |
| `enumerate()` | Tracks the current line number. |
| `line.strip()` | Removes surrounding whitespace. |
| `json.JSONDecodeError` | Handles invalid JSON lines. |

The example prints each JSON object without assuming a specific event structure.

### Important output requirement

Feroxbuster's `--json` mode requires an output destination through `-o` and/or `--debug-log`.

This example uses `-o` to save the NDJSON output.

---

## 12. Handling Timeouts and Execution Errors

External processes may fail because of missing dependencies, network errors, invalid arguments, or unexpected execution problems.

Python allows you to set a process timeout.

Create:

```bash
nano ~/feroxbuster-lab/python/timeout_scan.py
```

Add:

```python
import subprocess
from pathlib import Path

wordlist = (
    Path.home()
    / "feroxbuster-lab"
    / "basic-wordlist.txt"
)

command = [
    "feroxbuster",
    "-u", "http://127.0.0.1:8000",
    "-w", str(wordlist)
]

try:
    result = subprocess.run(
        command,
        timeout=120
    )

    print(f"[+] Exit code: {result.returncode}")

except subprocess.TimeoutExpired:
    print("[-] Scan exceeded the 120-second process timeout.")

except FileNotFoundError:
    print("[-] Feroxbuster executable was not found.")

except OSError as error:
    print(f"[-] Could not execute Feroxbuster: {error}")
```

Run:

```bash
python3 ~/feroxbuster-lab/python/timeout_scan.py
```

### Timeout distinction

Python's `subprocess.run(timeout=120)` limits how long Python waits for the child process.

Feroxbuster's `-T` / `--timeout` option controls the timeout for individual HTTP requests.

These settings have different purposes:

| Option | Purpose |
|---|---|
| Python `timeout=120` | Limits total process execution time. |
| Feroxbuster `-T 10` | Sets the HTTP request timeout in seconds. |

---

## 13. Practical Challenges

Complete the following challenges using the local training environment.

### Challenge 1 — First Python Script

Create a Python script that launches Feroxbuster against:

```text
http://127.0.0.1:8000
```

Use the basic wordlist.

### Challenge 2 — Command-Line Arguments

Modify your script to accept:

- Target URL.
- Wordlist path.

Use `argparse`.

### Challenge 3 — Dependency Validation

Check whether Feroxbuster is available using:

```python
shutil.which("feroxbuster")
```

Display an error if it is missing.

### Challenge 4 — Wordlist Validation

Use `pathlib` to check whether the supplied wordlist exists and is a regular file.

### Challenge 5 — Timestamped Output

Create a results directory and save each scan using a timestamped filename.

### Challenge 6 — Reusable Functions

Separate the following operations into functions:

- Dependency validation.
- Wordlist validation.
- Scan execution.
- Result directory creation.

### Challenge 7 — Multiple Targets

Create a list containing the local HTTP and HTTPS training targets.

Run each scan sequentially.

### Challenge 8 — JSON Processing

Execute Feroxbuster with `--json` and process the resulting NDJSON file line by line.

### Challenge 9 — Error Handling

Add handling for:

- Missing executable.
- Missing wordlist.
- Invalid JSON.
- Process timeout.
- Non-zero exit status.

### Challenge 10 — Final Automation Tool

Build a reusable Python program that:

- Accepts target and wordlist arguments.
- Validates dependencies.
- Validates the wordlist.
- Supports configurable thread count and recursion depth.
- Saves timestamped output.
- Reports the exit status.
- Handles execution errors.
- Keeps scan results organized.

---

## 14. Knowledge Check

Answer the following questions:

1. What is the purpose of Python's `subprocess` module?
2. Why is passing a list of arguments preferable to constructing a shell command string?
3. What does `subprocess.run()` do?
4. What does `result.returncode` represent?
5. What is the purpose of `argparse`?
6. Why is `pathlib` useful for filesystem operations?
7. What does `shutil.which()` check?
8. What is the difference between `capture_output=True` and redirecting output with Feroxbuster's `-o`?
9. What is NDJSON?
10. Why should NDJSON be processed line by line?
11. What is the difference between Python's process timeout and Feroxbuster's request timeout?
12. Why should automated target lists be explicitly authorized?

---

## 15. Completion Checklist

- [ ] Prepared the Python automation environment.
- [ ] Created a basic Python scan script.
- [ ] Used `subprocess.run()`.
- [ ] Used `pathlib` for filesystem paths.
- [ ] Accepted command-line arguments with `argparse`.
- [ ] Validated Feroxbuster availability.
- [ ] Validated wordlist files.
- [ ] Captured process output.
- [ ] Saved timestamped scan results.
- [ ] Created reusable Python functions.
- [ ] Automated multiple local targets.
- [ ] Processed NDJSON output.
- [ ] Added timeout and execution error handling.
- [ ] Completed the practical challenges.
- [ ] Answered the knowledge check.

---

## Key Takeaways

- Python can automate Feroxbuster through the `subprocess` module.
- `argparse` makes scripts configurable from the command line.
- `pathlib` simplifies filesystem operations.
- Functions help separate validation, execution, and reporting.
- Timestamped output makes scan results easier to organize.
- Feroxbuster JSON output is NDJSON and should be processed line by line.
- Python process timeouts and HTTP request timeouts serve different purposes.
- Automation does not remove the need for authorization and responsible scan configuration.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
