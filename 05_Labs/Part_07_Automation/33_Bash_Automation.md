
# Lab 33 — Bash Automation

## Objective

Learn how to automate Feroxbuster scans using Bash scripting.

This lab introduces practical automation techniques for reducing repetitive command-line work and organizing scan results.

By the end of this lab, you will be able to:

- Understand how Bash automation works with Feroxbuster.
- Create reusable scan scripts.
- Pass target URLs and wordlists as script arguments.
- Configure scan options through variables.
- Save results automatically.
- Add basic error handling.
- Build a reusable web enumeration workflow.

> **Scope:** Run automated scans only against local training environments or systems for which you have explicit authorization.

---

## 1. Introduction to Bash Automation

Bash is a command-line shell and scripting language commonly used in Linux environments.

Instead of manually entering the same Feroxbuster command repeatedly, you can create a script that accepts parameters and executes the scan.

For example, a manual scan:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  -t 20 \
  -d 2
```

The same workflow can be automated with a Bash script.

Automation is useful when:

- You frequently scan different authorized targets.
- You use the same wordlists and options.
- You need consistent output filenames.
- You want to organize scan results.
- You need to repeat a controlled enumeration workflow.

---

## 2. Prepare the Lab Environment

Use the local web server from Part 01.

Start the server:

```bash
cd ~/feroxbuster-lab/public
python3 -m http.server 8000 --bind 127.0.0.1
```

Verify connectivity:

```bash
curl -I http://127.0.0.1:8000
```

Create a directory for automation scripts:

```bash
mkdir -p ~/feroxbuster-lab/scripts
```

Create a directory for scan results:

```bash
mkdir -p ~/feroxbuster-lab/results/automation
```

Verify that Feroxbuster is installed:

```bash
feroxbuster --version
```

---

## 3. Your First Bash Script

Create a script:

```bash
nano ~/feroxbuster-lab/scripts/first-scan.sh
```

Add:

```bash
#!/usr/bin/env bash

TARGET="http://127.0.0.1:8000"
WORDLIST="$HOME/feroxbuster-lab/basic-wordlist.txt"

feroxbuster \
    -u "$TARGET" \
    -w "$WORDLIST"
```

Save the file.

Make it executable:

```bash
chmod +x ~/feroxbuster-lab/scripts/first-scan.sh
```

Run it:

```bash
~/feroxbuster-lab/scripts/first-scan.sh
```

The script executes the Feroxbuster scan using the predefined target and wordlist.

### Understanding the script

| Element | Purpose |
|---|---|
| `#!/usr/bin/env bash` | Selects Bash as the script interpreter. |
| `TARGET` | Stores the target URL. |
| `WORDLIST` | Stores the wordlist path. |
| `"$TARGET"` | Expands the variable safely as one argument. |
| `chmod +x` | Makes the script executable. |

Using quotes around variables helps prevent problems when paths contain spaces.

---

## 4. Accepting Target URLs as Arguments

Hardcoding a target makes a script less reusable.

Instead, allow the user to provide a target URL.

Create:

```bash
nano ~/feroxbuster-lab/scripts/scan-target.sh
```

Add:

```bash
#!/usr/bin/env bash

TARGET="$1"
WORDLIST="$HOME/feroxbuster-lab/basic-wordlist.txt"

if [[ -z "$TARGET" ]]; then
    echo "Usage: $0 <target-url>"
    exit 1
fi

feroxbuster \
    -u "$TARGET" \
    -w "$WORDLIST"
```

Make it executable:

```bash
chmod +x ~/feroxbuster-lab/scripts/scan-target.sh
```

Run:

```bash
~/feroxbuster-lab/scripts/scan-target.sh http://127.0.0.1:8000
```

### Understanding positional arguments

| Variable | Meaning |
|---|---|
| `$0` | Script name. |
| `$1` | First argument. |
| `$2` | Second argument. |
| `$#` | Number of arguments. |
| `$@` | All arguments. |

The script uses `$1` to receive the target URL.

---

## 5. Accepting Multiple Arguments

A reusable script should allow the target and wordlist to be selected independently.

Create:

```bash
nano ~/feroxbuster-lab/scripts/custom-scan.sh
```

Add:

```bash
#!/usr/bin/env bash

TARGET="$1"
WORDLIST="$2"

if [[ $# -ne 2 ]]; then
    echo "Usage: $0 <target-url> <wordlist>"
    exit 1
fi

if [[ ! -f "$WORDLIST" ]]; then
    echo "Error: Wordlist not found: $WORDLIST"
    exit 1
fi

feroxbuster \
    -u "$TARGET" \
    -w "$WORDLIST"
```

Make it executable:

```bash
chmod +x ~/feroxbuster-lab/scripts/custom-scan.sh
```

Run:

```bash
~/feroxbuster-lab/scripts/custom-scan.sh \
    http://127.0.0.1:8000 \
    ~/feroxbuster-lab/basic-wordlist.txt
```

Now the same script can be used with different wordlists.

---

## 6. Adding Error Handling

Scripts should check their dependencies before starting a scan.

Create:

```bash
nano ~/feroxbuster-lab/scripts/validated-scan.sh
```

Add:

```bash
#!/usr/bin/env bash

set -u

TARGET="${1:-}"
WORDLIST="${2:-}"

if [[ -z "$TARGET" || -z "$WORDLIST" ]]; then
    echo "Usage: $0 <target-url> <wordlist>"
    exit 1
fi

if ! command -v feroxbuster >/dev/null 2>&1; then
    echo "Error: Feroxbuster is not installed or not in PATH."
    exit 1
fi

if [[ ! -f "$WORDLIST" ]]; then
    echo "Error: Wordlist does not exist: $WORDLIST"
    exit 1
fi

if [[ ! -r "$WORDLIST" ]]; then
    echo "Error: Wordlist is not readable: $WORDLIST"
    exit 1
fi

echo "[+] Target: $TARGET"
echo "[+] Wordlist: $WORDLIST"
echo "[+] Starting Feroxbuster..."

feroxbuster \
    -u "$TARGET" \
    -w "$WORDLIST"

EXIT_CODE=$?

if [[ "$EXIT_CODE" -eq 0 ]]; then
    echo "[+] Scan completed."
else
    echo "[-] Feroxbuster exited with code: $EXIT_CODE"
fi

exit "$EXIT_CODE"
```

Make it executable:

```bash
chmod +x ~/feroxbuster-lab/scripts/validated-scan.sh
```

Run:

```bash
~/feroxbuster-lab/scripts/validated-scan.sh \
    http://127.0.0.1:8000 \
    ~/feroxbuster-lab/basic-wordlist.txt
```

### What does error handling provide?

- Detects missing arguments.
- Checks whether Feroxbuster is available.
- Checks whether the wordlist exists.
- Checks whether the wordlist is readable.
- Reports the command's exit status.

The script uses `set -u` to detect references to unset variables.

---

## 7. Automating Output Filenames

When running multiple scans, saving results under unique filenames is useful.

Create:

```bash
nano ~/feroxbuster-lab/scripts/save-scan.sh
```

Add:

```bash
#!/usr/bin/env bash

set -u

TARGET="${1:-}"
WORDLIST="${2:-}"

if [[ -z "$TARGET" || -z "$WORDLIST" ]]; then
    echo "Usage: $0 <target-url> <wordlist>"
    exit 1
fi

if ! command -v feroxbuster >/dev/null 2>&1; then
    echo "Error: Feroxbuster is not installed."
    exit 1
fi

if [[ ! -f "$WORDLIST" || ! -r "$WORDLIST" ]]; then
    echo "Error: Wordlist is missing or unreadable."
    exit 1
fi

RESULTS_DIR="$HOME/feroxbuster-lab/results/automation"

mkdir -p "$RESULTS_DIR"

TIMESTAMP=$(date +"%Y%m%d_%H%M%S")
OUTPUT_FILE="$RESULTS_DIR/scan_$TIMESTAMP.txt"

echo "[+] Target: $TARGET"
echo "[+] Output: $OUTPUT_FILE"

feroxbuster \
    -u "$TARGET" \
    -w "$WORDLIST" \
    -o "$OUTPUT_FILE"

EXIT_CODE=$?

if [[ "$EXIT_CODE" -eq 0 ]]; then
    echo "[+] Scan completed successfully."
    echo "[+] Results saved to: $OUTPUT_FILE"
else
    echo "[-] Scan exited with code: $EXIT_CODE"
fi

exit "$EXIT_CODE"
```

Make it executable:

```bash
chmod +x ~/feroxbuster-lab/scripts/save-scan.sh
```

Run:

```bash
~/feroxbuster-lab/scripts/save-scan.sh \
    http://127.0.0.1:8000 \
    ~/feroxbuster-lab/basic-wordlist.txt
```

A timestamped output file will be created automatically.

Example:

```text
results/automation/
└── scan_20261204_143000.txt
```

The timestamp above is illustrative.

---

## 8. Adding Configurable Scan Options

A script can expose common Feroxbuster options through variables.

Create:

```bash
nano ~/feroxbuster-lab/scripts/configurable-scan.sh
```

Add:

```bash
#!/usr/bin/env bash

set -u

TARGET="${1:-}"
WORDLIST="${2:-}"

THREADS=20
DEPTH=2
EXTENSIONS="html,txt,json"

RESULTS_DIR="$HOME/feroxbuster-lab/results/automation"

if [[ -z "$TARGET" || -z "$WORDLIST" ]]; then
    echo "Usage: $0 <target-url> <wordlist>"
    exit 1
fi

if ! command -v feroxbuster >/dev/null 2>&1; then
    echo "Error: Feroxbuster is not installed."
    exit 1
fi

if [[ ! -f "$WORDLIST" || ! -r "$WORDLIST" ]]; then
    echo "Error: Wordlist is missing or unreadable."
    exit 1
fi

mkdir -p "$RESULTS_DIR"

TIMESTAMP=$(date +"%Y%m%d_%H%M%S")
OUTPUT_FILE="$RESULTS_DIR/configurable_$TIMESTAMP.txt"

echo "[+] Target: $TARGET"
echo "[+] Threads: $THREADS"
echo "[+] Recursion depth: $DEPTH"
echo "[+] Extensions: $EXTENSIONS"

feroxbuster \
    -u "$TARGET" \
    -w "$WORDLIST" \
    -t "$THREADS" \
    -d "$DEPTH" \
    -x "$EXTENSIONS" \
    -o "$OUTPUT_FILE"

EXIT_CODE=$?

echo "[+] Output file: $OUTPUT_FILE"

exit "$EXIT_CODE"
```

Run:

```bash
chmod +x ~/feroxbuster-lab/scripts/configurable-scan.sh

~/feroxbuster-lab/scripts/configurable-scan.sh \
    http://127.0.0.1:8000 \
    ~/feroxbuster-lab/basic-wordlist.txt
```

### Configuration variables

| Variable | Purpose |
|---|---|
| `THREADS` | Number of scan threads. |
| `DEPTH` | Maximum recursion depth. |
| `EXTENSIONS` | Extensions to test. |
| `RESULTS_DIR` | Output directory. |

Adjust these values according to the target and the permitted testing scope.

---

## 9. Using Bash Functions

Functions help avoid repeating the same validation and execution logic.

Create:

```bash
nano ~/feroxbuster-lab/scripts/functions-scan.sh
```

Add:

```bash
#!/usr/bin/env bash

set -u

check_dependencies() {
    if ! command -v feroxbuster >/dev/null 2>&1; then
        echo "Error: Feroxbuster is not installed."
        return 1
    fi

    return 0
}

check_wordlist() {
    local wordlist="$1"

    if [[ ! -f "$wordlist" || ! -r "$wordlist" ]]; then
        echo "Error: Wordlist is missing or unreadable."
        return 1
    fi

    return 0
}

run_scan() {
    local target="$1"
    local wordlist="$2"

    echo "[+] Scanning: $target"

    feroxbuster \
        -u "$target" \
        -w "$wordlist"
}

main() {
    local target="${1:-}"
    local wordlist="${2:-}"

    if [[ -z "$target" || -z "$wordlist" ]]; then
        echo "Usage: $0 <target-url> <wordlist>"
        return 1
    fi

    check_dependencies || return 1
    check_wordlist "$wordlist" || return 1

    run_scan "$target" "$wordlist"
}

main "$@"
```

Make it executable:

```bash
chmod +x ~/feroxbuster-lab/scripts/functions-scan.sh
```

Run:

```bash
~/feroxbuster-lab/scripts/functions-scan.sh \
    http://127.0.0.1:8000 \
    ~/feroxbuster-lab/basic-wordlist.txt
```

### Why use functions?

Functions make scripts:

- Easier to maintain.
- Easier to read.
- More reusable.
- Simpler to extend.
- Less repetitive.

---

## 10. Creating a Simple Scan Menu

You can use a menu to select predefined scan configurations.

Create:

```bash
nano ~/feroxbuster-lab/scripts/scan-menu.sh
```

Add:

```bash
#!/usr/bin/env bash

TARGET="http://127.0.0.1:8000"

BASIC_WORDLIST="$HOME/feroxbuster-lab/basic-wordlist.txt"
EXTENDED_WORDLIST="$HOME/feroxbuster-lab/wordlists/extended-directories.txt"

echo "================================"
echo "     FEROXBUSTER SCAN MENU"
echo "================================"
echo "1. Basic scan"
echo "2. Extended directory scan"
echo "3. Recursive scan"
echo "4. Exit"
echo "================================"

read -r -p "Select an option: " OPTION

case "$OPTION" in
    1)
        feroxbuster \
            -u "$TARGET" \
            -w "$BASIC_WORDLIST"
        ;;
    2)
        feroxbuster \
            -u "$TARGET" \
            -w "$EXTENDED_WORDLIST"
        ;;
    3)
        feroxbuster \
            -u "$TARGET" \
            -w "$BASIC_WORDLIST" \
            -d 3
        ;;
    4)
        echo "Exiting..."
        exit 0
        ;;
    *)
        echo "Invalid option."
        exit 1
        ;;
esac
```

Make it executable:

```bash
chmod +x ~/feroxbuster-lab/scripts/scan-menu.sh
```

Run:

```bash
~/feroxbuster-lab/scripts/scan-menu.sh
```

The menu allows you to select one of three predefined scan configurations.

This example intentionally uses the local training target.

---

## 11. Reviewing Bash Script Results

List the automation scripts:

```bash
ls -lh ~/feroxbuster-lab/scripts/
```

List saved results:

```bash
ls -lh ~/feroxbuster-lab/results/automation/
```

Inspect a result:

```bash
cat ~/feroxbuster-lab/results/automation/scan_TIMESTAMP.txt
```

Replace `scan_TIMESTAMP.txt` with the actual filename.

Search for interesting paths:

```bash
grep -Ei 'admin|backup|docs|internal|uploads' \
    ~/feroxbuster-lab/results/automation/scan_TIMESTAMP.txt
```

Bash utilities such as `grep`, `find`, `sort`, and `wc` can help process scan output.

---

## 12. Practical Challenges

Complete these challenges using the local training environment.

### Challenge 1 — First Automation Script

Create a Bash script that launches Feroxbuster against:

```text
http://127.0.0.1:8000
```

Use the basic wordlist.

### Challenge 2 — Argument Handling

Modify the script to accept:

- Target URL.
- Wordlist path.

The script should display usage instructions if either argument is missing.

### Challenge 3 — Validation

Add checks for:

- Feroxbuster installation.
- Wordlist existence.
- Wordlist readability.

### Challenge 4 — Automatic Output

Modify the script to:

- Create the results directory.
- Generate a timestamp.
- Save the scan output automatically.

### Challenge 5 — Configurable Options

Add variables for:

- Thread count.
- Recursion depth.
- Extensions.

Use these variables in the Feroxbuster command.

### Challenge 6 — Reusable Functions

Refactor your script into separate functions for:

- Dependency checking.
- Wordlist validation.
- Scan execution.

### Challenge 7 — Scan Menu

Create a menu with at least three scan configurations.

Ensure every option uses the local training target.

### Challenge 8 — Final Automation Script

Combine the previous challenges into one reusable script.

Your final script should:

- Accept a target URL and wordlist.
- Validate required inputs.
- Check dependencies.
- Configure scan options.
- Save timestamped results.
- Display the scan status.
- Exit with an appropriate status code.

---

## 13. Knowledge Check

Answer the following questions:

1. What is Bash automation?
2. Why is a reusable script better than repeatedly entering the same command?
3. What does `$1` represent?
4. What does `$@` represent?
5. Why should variables containing paths be quoted?
6. What is the purpose of `chmod +x`?
7. How can `command -v` help validate dependencies?
8. What is the purpose of `mkdir -p`?
9. Why are timestamps useful for scan output filenames?
10. What are the benefits of Bash functions?
11. Why should a script validate its arguments?
12. Why should automated scans use an explicitly authorized target?

---

## 14. Completion Checklist

- [ ] Prepared the Bash automation environment.
- [ ] Created and executed a basic Bash script.
- [ ] Used positional arguments.
- [ ] Accepted multiple script arguments.
- [ ] Added dependency validation.
- [ ] Added wordlist validation.
- [ ] Automated output filenames.
- [ ] Added configurable Feroxbuster options.
- [ ] Created reusable Bash functions.
- [ ] Built a scan selection menu.
- [ ] Reviewed generated scan results.
- [ ] Completed the practical challenges.
- [ ] Answered the knowledge check.

---

## Key Takeaways

- Bash can automate repetitive Feroxbuster commands.
- Positional arguments make scripts reusable.
- Input validation prevents common execution errors.
- Functions improve script organization and maintainability.
- Timestamped output files help organize assessment results.
- Configurable variables make scan behavior easier to manage.
- Automation should preserve the same authorization and scope restrictions as manual testing.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
