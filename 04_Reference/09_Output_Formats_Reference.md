
# Output Formats Reference

## 1. Introduction

Feroxbuster provides several output controls for displaying, saving, and processing scan results.

Proper output management is important when:

- Reviewing findings after a scan.
- Keeping assessment records.
- Sharing results with a team.
- Processing discovered URLs with other tools.
- Troubleshooting scan behavior.
- Comparing results from multiple scans.

Feroxbuster supports normal terminal output, file output, JSON logging, and diagnostic logging.

---

## 2. Standard Terminal Output

By default, Feroxbuster displays scan information and discovered results in the terminal.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt
```

The output typically includes:

- Scan configuration.
- Discovered URLs.
- HTTP status codes.
- Response information.
- Progress information.
- Scan completion information.

Standard output is useful for interactive scanning and immediate result review.

---

## 3. Save Results to a File

Use `-o` or `--output` to save results to a file.

### Example

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -o results.txt
```

### Alternative syntax

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --output results.txt
```

### Important behavior

Feroxbuster appends results to the specified output file.

- If the file does not exist, Feroxbuster creates it.
- If the file already exists, its existing contents are preserved.
- Results from the current scan are appended.

Use a different filename for each assessment or remove an old results file before starting a new report.

### Example: Use a dedicated results directory

```bash
mkdir -p results

feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -o results/scan-01.txt
```

---

## 4. JSON Output

Use `--json` together with `--output` or `--debug-log` to emit JSON log entries instead of normal text.

### Basic syntax

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --json \
  -o results.json
```

### Important behavior

Feroxbuster's JSON output is newline-delimited JSON (NDJSON).

Each line contains a separate JSON object.

It is not a single JSON array containing all results.

### Conceptual NDJSON example

```json
{"type":"result","url":"http://127.0.0.1:8000/admin","status":200}
{"type":"result","url":"http://127.0.0.1:8000/login","status":200}
```

The example illustrates the NDJSON structure. Actual fields and event types depend on the Feroxbuster version and emitted event.

### Why use JSON?

JSON output is useful when:

- Processing results programmatically.
- Building custom reporting scripts.
- Integrating scan results into a pipeline.
- Storing structured assessment data.
- Comparing results automatically.

---

## 5. Process NDJSON with Python

Because each line is a separate JSON object, process the file line by line.

Example:

```python
import json

with open("results.json", "r", encoding="utf-8") as file:
    for line in file:
        if not line.strip():
            continue

        event = json.loads(line)
        print(event)
```

### Extract result URLs

The following example checks for result events and extracts their URLs:

```python
import json

with open("results.json", "r", encoding="utf-8") as file:
    for line in file:
        if not line.strip():
            continue

        event = json.loads(line)

        if event.get("type") == "result":
            print(event.get("url"))
```

This example assumes the current output contains result events with a `type` and `url` field. Check the actual event structure before relying on a parser.

---

## 6. Silent Output

Use `--silent` to print only URLs, or JSON output when used with `--json`, while disabling normal logging.

### Example

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --silent
```

### When is silent mode useful?

- Sending discovered URLs into another command.
- Reducing terminal output.
- Building shell pipelines.
- Extracting URL-only results.

### Important distinction

`--silent` and `--quiet` are different options.

| Option | Behavior |
|---|---|
| `--silent` | Prints only URLs, or JSON when JSON mode is enabled, and turns off logging |
| `-q`, `--quiet` | Hides the banner and progress bars |

---

## 7. Quiet Output

Use `-q` or `--quiet` to hide the banner and progress bars.

### Example

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --quiet
```

Quiet mode is useful when you want to reduce visual clutter while retaining normal result output.

It does not mean that only URLs will be printed.

---

## 8. Verbosity Levels

Use `-v` or `--verbosity` to increase diagnostic output.

### Example: Increase verbosity

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -v
```

### Example: Increase verbosity further

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -vv
```

Additional verbosity levels can expose more diagnostic information.

Use them when investigating:

- Unexpected HTTP responses.
- Request behavior.
- Scan configuration.
- Application connectivity problems.
- Unexpected scan results.

Avoid unnecessarily high verbosity in routine scans. Excessive diagnostic output can make important information harder to identify.

---

## 9. Debug Log Output

Use `--debug-log` to write log entries to a separate file.

### Example

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --debug-log debug.log \
  -v
```

### JSON debug logging

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --json \
  --debug-log debug.json
```

### When is a debug log useful?

- Investigating unexpected behavior.
- Preserving diagnostic information.
- Troubleshooting scan failures.
- Reviewing events after a scan.

The verbosity setting influences the amount of diagnostic information recorded.

Treat debug logs as potentially sensitive assessment artifacts. Review them before sharing.

---

## 10. Disable State File Creation

Feroxbuster can create state files used for scan resumption.

Use `--no-state` to disable state file output.

### Example

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --no-state
```

Use this option when you do not need state-file generation.

**Note:** State files and result files serve different purposes. A state file is not a substitute for a normal scan report.

---

## 11. Limit Progress Bars

Use `--limit-bars` to control how many directory scan progress bars are displayed at once.

### Example

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --limit-bars 5
```

This option affects terminal presentation rather than the number of requests or discovered resources.

It can make output easier to read during recursive scans.

---

## 12. Output Modes Comparison

| Option | Purpose | Typical use |
|---|---|---|
| Default output | Standard terminal output | Interactive scans |
| `-o` | Save results to a file | Assessment records |
| `--json` | Emit JSON logs to output files | Programmatic processing |
| `--silent` | URL-only output, or JSON in JSON mode | Shell pipelines |
| `-q` | Hide banner and progress bars | Cleaner terminal |
| `-v` | Increase verbosity | Diagnostics |
| `--debug-log` | Save diagnostic log entries | Troubleshooting |
| `--no-state` | Disable state file output | Scans without state files |
| `--limit-bars` | Limit displayed progress bars | Terminal readability |

---

## 13. Practical Output Profiles

### Profile A: Save a normal text report

```bash
mkdir -p results

feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -o results/scan.txt
```

### Profile B: Save JSON results

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --json \
  -o results/scan.json
```

### Profile C: URL-only output

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --silent
```

### Profile D: Quiet terminal output

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --quiet
```

### Profile E: Save diagnostic information

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -v \
  --debug-log results/debug.log
```

### Profile F: JSON results and debug logging

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --json \
  -o results/scan.json \
  --debug-log results/debug.json
```

---

## 14. Common Mistakes

| Mistake | Why it matters | Better approach |
|---|---|---|
| Assuming `--json` creates a JSON file automatically | JSON mode needs an output destination | Use `--output` or `--debug-log` |
| Treating NDJSON as a JSON array | Standard array parsing will fail | Parse one line at a time |
| Confusing `--silent` and `--quiet` | They produce different output behavior | Choose based on the desired output |
| Reusing an old output file unintentionally | New results are appended | Use a unique filename per scan |
| Using `--no-state` to disable result output | State and result files are separate | Configure `--output` independently |
| Assuming verbosity changes scan coverage | Verbosity controls logging detail | Use discovery options to change coverage |
| Sharing debug logs without review | Logs may contain sensitive information | Sanitize before sharing |

---

## 15. Best Practices

1. Save important scan results to a dedicated directory.
2. Use unique filenames for separate assessments.
3. Use JSON output when results need programmatic processing.
4. Remember that JSON output is NDJSON.
5. Parse NDJSON one line at a time.
6. Use `--silent` for URL-oriented pipelines.
7. Use `--quiet` when you only want to hide the banner and progress bars.
8. Enable verbosity when troubleshooting.
9. Keep debug logs separate from final reports.
10. Protect output files that may contain sensitive URLs or assessment details.

---

## 16. References

- [Feroxbuster Command-Line Documentation](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster Configuration File](https://epi052.github.io/feroxbuster-docs/configuration/ferox-config-toml/)
- [Feroxbuster GitHub Repository](https://github.com/epi052/feroxbuster)
- [Feroxbuster Configuration API](https://docs.rs/feroxbuster/latest/feroxbuster/config/struct.Configuration.html)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
