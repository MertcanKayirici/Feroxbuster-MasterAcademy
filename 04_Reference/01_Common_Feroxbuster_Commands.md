
# 01. Common Feroxbuster Commands

## Introduction

This reference provides commonly used Feroxbuster commands for web content discovery.

It is designed as a quick-reference guide for learners who need to recall command syntax, understand common options, and build scanning configurations.

All examples use local laboratory targets or explicitly authorized environments.

**Example target:** `http://127.0.0.1:8000`

---

## 1. Installation and Verification

### Check Version

```bash
feroxbuster --version
```

### Display Help

```bash
feroxbuster --help
```

### Update Feroxbuster

```bash
feroxbuster --update
```

### Verify Installation Path

```bash
which feroxbuster
```

---

## 2. Basic Scanning Commands

### Basic Content Discovery

```bash
feroxbuster -u http://127.0.0.1:8000
```

### Specify a Wordlist

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt
```

### Use Multiple Wordlists

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -w directories.txt
```

### Search for Specific File Extensions

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -x php
```

### Search for Multiple Extensions

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -x php,html,txt,js
```

### Search Without Recursive Scanning

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  --no-recursion
```

---

## 3. Directory and File Discovery

### Discover Directories and Files

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt
```

### Search for PHP Files

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -x php
```

### Search for Configuration-Related Extensions

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -x ini,conf,config
```

### Search for Backup-Related Extensions

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -x bak,old,backup
```

**Note:** These extension examples only define discovery candidates. Finding a path does not establish that it contains sensitive information or represents a vulnerability.

---

## 4. Recursive Scanning

### Default Recursive Discovery

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt
```

Feroxbuster recursively scans discovered directories by default.

### Set Maximum Recursion Depth

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -d 2
```

### Disable Recursion

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -n
```

### Force Recursion on Found Endpoints

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  --force-recursion
```

This option attempts recursion on all endpoints considered found, while still respecting the configured depth.

### Scan Directory Listings

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  --scan-dir-listings
```

---

## 5. Filtering Commands

### Include Specific HTTP Status Codes

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -s 200 301 302
```

### Exclude Specific HTTP Status Codes

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -C 404
```

`-s` is an allow-list. `-C` is a deny-list.

These options are mutually exclusive. Do not combine them in the same command.

### Filter by Response Size

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -S 1500
```

### Filter by Word Count

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -W 120
```

### Filter by Line Count

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -N 45
```

### Filter Using a Regular Expression

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -X "Page Not Found"
```

### Filter Responses Similar to a Reference URL

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  --filter-similar-to http://127.0.0.1:8000/random-missing-path
```

Choose a reference response that has been manually verified as representative of a nonexistent resource.

### Disable Automatic Wildcard Filtering

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  --dont-filter
```

This disables automatic wildcard-response filtering. It does not disable manually configured filters.

---

## 6. Performance and Concurrency

### Set Thread Count

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -t 10
```

### Limit Concurrent Directory Scans

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -L 2
```

### Set a Per-Directory Request Rate Limit

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  --rate-limit 10
```

The rate limit applies per directory scan. Multiple concurrent directory scans can increase the aggregate request rate.

### Set Request Timeout

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -T 10
```

### Enable Automatic Rate Tuning

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  --auto-tune
```

### Enable Automatic Bail

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  --auto-bail
```

### Use Smart Scanning

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  --smart
```

`--smart` enables automatic tuning, word collection, and backup collection.

### Use Thorough Scanning

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  --thorough
```

`--thorough` includes the smart settings and additionally enables extension collection and directory-listing scans.

---

## 7. Authentication and HTTP Headers

### Add a Custom Header

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -H "Accept: application/json"
```

### Add an Authorization Header

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Add Cookies

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -b "session=YOUR_SESSION_VALUE"
```

### Change User-Agent

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -a "CustomLabAgent/1.0"
```

### Use a Random User-Agent

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -A
```

Only use credentials and session values belonging to an authorized test environment.

---

## 8. HTTP Methods and Request Bodies

### Specify an HTTP Method

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -m GET
```

### Use POST with JSON Data

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  --data-json '{"example":"value"}'
```

### Read JSON Data from a File

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  --data-json @payload.json
```

### Use URL-Encoded Form Data

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  --data-urlencoded 'username=test&role=user'
```

The `--data-json` and `--data-urlencoded` options configure the corresponding Content-Type and POST method automatically.

Use these options only when the authorized application is designed to accept the supplied request format.

---

## 9. Proxy Integration

### Use an HTTP Proxy

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -p http://127.0.0.1:8080
```

### Use Burp Suite's Default Proxy Configuration

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  --burp
```

`--burp` configures the proxy at `http://127.0.0.1:8080` and disables TLS certificate validation.

### Use a Replay Proxy

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -P http://127.0.0.1:8081
```

A replay proxy receives requests that pass Feroxbuster's filtering conditions.

---

## 10. Output and Reporting

### Save Results to a File

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -o results.txt
```

### Enable JSON Output

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  --json \
  -o results.json
```

JSON output is newline-delimited JSON (NDJSON), not a single JSON array.

### Hide Banner and Progress Bars

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -q
```

### Print URLs Only

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  --silent
```

`-q` and `--silent` have different purposes:

| Option | Behavior |
|---|---|
| `-q` / `--quiet` | Hides the banner and progress bars |
| `--silent` | Prints URLs only and disables logging |

### Increase Verbosity

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -vv
```

### Save Diagnostic Logs

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  --debug-log debug.log
```

---

## 11. Multiple Targets

### Read Targets from a File

```bash
cat targets.txt | feroxbuster --stdin
```

### Process URLs with Parallel Child Instances

```bash
cat targets.txt | feroxbuster --stdin --parallel 2
```

`--parallel` controls parallel child Feroxbuster instances for URLs supplied through standard input.

It is not the same as `-L`, which controls concurrent directory scans.

Only include targets within the authorized assessment scope.

---

## 12. Redirect and TLS Options

### Follow Redirects

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -r
```

### Disable TLS Certificate Validation

```bash
feroxbuster \
  -u https://127.0.0.1:8000 \
  -w common.txt \
  -k
```

Use `-k` only when necessary in a controlled environment.

### Use a Custom Server Certificate

```bash
feroxbuster \
  -u https://127.0.0.1:8000 \
  -w common.txt \
  --server-certs certificate.pem
```

---

## 13. Practical Command Examples

### Example A: Conservative Local Scan

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/common.txt \
  -t 10 \
  -L 2 \
  --rate-limit 10 \
  -T 10 \
  -o results.txt
```

### Example B: Extension-Based Discovery

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/common.txt \
  -x php,html,txt,js \
  -d 2
```

### Example C: Response Filtering

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/common.txt \
  -C 404 \
  -S 1500
```

The example size threshold must be adjusted to match actual baseline measurements.

### Example D: Structured JSON Collection

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/common.txt \
  --json \
  -o scan-output.json
```

### Example E: Authenticated Local Application

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/common.txt \
  -H "Authorization: Bearer YOUR_TEST_TOKEN" \
  -b "session=YOUR_TEST_SESSION"
```

---

## 14. Common Mistakes

| Mistake | Explanation | Recommendation |
|---|---|---|
| Using an unsuitable wordlist | Produces irrelevant requests | Select a target-appropriate wordlist |
| Setting excessive threads | Can overload the target | Start conservatively |
| Confusing `-t` and `-L` | They control different concurrency dimensions | Understand each option |
| Combining `-s` and `-C` | They are mutually exclusive | Choose an allow-list or deny-list |
| Filtering without a baseline | May hide legitimate resources | Measure responses first |
| Confusing `-q` and `--silent` | They produce different output behavior | Select the required output mode |
| Treating JSON as an array | Feroxbuster produces NDJSON | Process one JSON object per line |
| Trusting every discovery | Some results may be false positives | Validate with HTTP requests |
| Ignoring authorization scope | Can result in unauthorized testing | Use approved targets only |

---

## 15. Best Practices

- Verify the installed version before using advanced options.
- Review `feroxbuster --help` when option behavior is uncertain.
- Start with a small, relevant wordlist.
- Establish an HTTP response baseline.
- Use conservative concurrency settings.
- Configure filters using measured response characteristics.
- Validate important discoveries manually.
- Save scan output and diagnostic logs.
- Keep credentials out of shared command histories and reports.
- Record the exact command used for each assessment.
- Stay within the authorized scope.

---

## 16. Quick Command Index

| Task | Command / Option |
|---|---|
| Basic scan | `feroxbuster -u URL` |
| Set wordlist | `-w wordlist.txt` |
| Search extensions | `-x php,txt` |
| Set threads | `-t 10` |
| Set recursion depth | `-d 2` |
| Disable recursion | `-n` |
| Set scan limit | `-L 2` |
| Set rate limit | `--rate-limit 10` |
| Include status codes | `-s 200 301 302` |
| Exclude status codes | `-C 404` |
| Filter response size | `-S 1500` |
| Filter word count | `-W 120` |
| Filter line count | `-N 45` |
| Filter using regex | `-X "pattern"` |
| Follow redirects | `-r` |
| Add header | `-H "Header: value"` |
| Add cookies | `-b "name=value"` |
| Use proxy | `-p http://127.0.0.1:8080` |
| Save output | `-o results.txt` |
| JSON output | `--json` |
| Quiet output | `-q` |
| URLs only | `--silent` |
| Show help | `--help` |
| Show version | `--version` |

---

## References

- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Command-Line Reference](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Configuration Reference](https://epi052.github.io/feroxbuster-docs/configuration/ferox-config-toml/)
- [Feroxbuster GitHub Repository](https://github.com/epi052/feroxbuster)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
