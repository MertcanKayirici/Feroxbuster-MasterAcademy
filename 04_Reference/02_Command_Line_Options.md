
# 02. Command Line Options Reference

## Introduction

This document provides a categorized reference of Feroxbuster command-line options.

It is intended as a technical lookup resource for understanding configuration parameters, constructing commands, and identifying the correct options for different discovery scenarios.

Options are grouped by functionality rather than alphabetically.

> **Note:** Always verify option availability and behavior against the documentation for your installed Feroxbuster version.

---

## 1. Target Configuration

Options used to define the target and input sources.

| Option | Description | Example |
|---|---|---|
| `-u, --url` | Target URL | `-u http://127.0.0.1:8000` |
| `-w, --wordlist` | Wordlist file | `-w common.txt` |
| `-f, --add-slash` | Append a trailing slash to directory URLs | `-f` |
| `--stdin` | Read URLs from standard input | `--stdin` |
| `--dont-scan` | Prevent scanning specified URLs | `--dont-scan URL` |

### Example

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt
```

---

## 2. Discovery Options

Options that control directory, file, and resource discovery.

| Option | Description |
|---|---|
| `-x, --extensions` | Add file extensions to discovered words |
| `-d, --depth` | Maximum recursion depth |
| `-n, --no-recursion` | Disable recursive scanning |
| `--force-recursion` | Force recursion on found endpoints |
| `--scan-dir-listings` | Scan directory listings |
| `--dont-extract-links` | Disable link extraction |
| `--collect-extensions` | Collect discovered extensions |
| `--collect-backups` | Collect backup-related candidates |
| `--collect-words` | Collect words from responses |

### Example: Extension Discovery

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -x php,html,txt
```

### Example: Limited Recursion

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -d 2
```

---

## 3. HTTP Method and Request Options

Options used to customize HTTP requests.

| Option | Description |
|---|---|
| `-m, --methods` | HTTP methods to use |
| `-H, --headers` | Add custom HTTP headers |
| `-b, --cookies` | Add cookies |
| `-a, --user-agent` | Set User-Agent |
| `-A, --random-agent` | Use a random User-Agent |
| `--data` | Send request body data |
| `--data-json` | Send JSON request data |
| `--data-urlencoded` | Send URL-encoded form data |
| `--request-file` | Read a request template from a file |

### Example: Custom Header

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -H "Accept: application/json"
```

### Example: HTTP Method

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -m GET
```

### Example: JSON Request Body

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  --data-json '{"example":"value"}'
```

---

## 4. Authentication and Session Options

Options for supplying authentication information.

| Option | Description |
|---|---|
| `-H` | Add authorization headers |
| `-b` | Add session cookies |
| `--request-file` | Supply a custom HTTP request template |

### Example: Bearer Token

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Example: Session Cookie

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -b "session=YOUR_SESSION_VALUE"
```

Use only credentials belonging to an authorized test environment.

---

## 5. Filtering Options

Options for controlling which responses are displayed or processed.

| Option | Description |
|---|---|
| `-s, --status-codes` | Allow-list HTTP status codes |
| `-C, --filter-status` | Deny-list HTTP status codes |
| `-S, --filter-size` | Filter by response size |
| `-W, --filter-words` | Filter by word count |
| `-N, --filter-lines` | Filter by line count |
| `-X, --filter-regex` | Filter using a regular expression |
| `--filter-similar-to` | Filter responses similar to a reference URL |
| `--dont-filter` | Disable automatic wildcard-response filtering |

### Important: Status-Code Filters

`-s` and `-C` are mutually exclusive.

Use one of the following approaches:

```bash
# Allow-list
feroxbuster -u http://127.0.0.1:8000 -s 200 301 302
```

```bash
# Deny-list
feroxbuster -u http://127.0.0.1:8000 -C 404
```

Do not combine both options in the same command.

### Example: Response Size

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -S 1500
```

### Example: Regular Expression

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -X "Page Not Found"
```

Filtering thresholds should be based on observed response characteristics.

---

## 6. Concurrency and Performance Options

Options that influence scanning concurrency and resource consumption.

| Option | Description |
|---|---|
| `-t, --threads` | Number of threads |
| `-L, --scan-limit` | Maximum concurrent directory scans |
| `--parallel` | Parallel child instances for URLs supplied through stdin |
| `--rate-limit` | Request-rate limit per directory scan |
| `-T, --timeout` | Request timeout |
| `--auto-tune` | Automatically reduce request rate when needed |
| `--auto-bail` | Stop directory scans experiencing excessive errors |
| `--response-size-limit` | Maximum response body size |

### Example: Thread Configuration

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -t 10
```

### Example: Concurrent Directory Scan Limit

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -L 2
```

### Example: Request Rate Limit

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  --rate-limit 10
```

### Important Differences

| Option | Controls |
|---|---|
| `-t` | Request-processing threads |
| `-L` | Concurrent directory scans |
| `--parallel` | Parallel child instances processing stdin URLs |
| `--rate-limit` | Request rate for each directory scan |

Multiple concurrent directory scans can increase the aggregate request rate.

---

## 7. Automatic Scanning Profiles

Options that enable groups of automatic discovery and optimization behaviors.

| Option | Description |
|---|---|
| `--smart` | Enables automatic tuning, word collection, and backup collection |
| `--thorough` | Enables smart behavior plus extension collection and directory-listing scans |
| `--auto-tune` | Attempts to reduce request rate |
| `--auto-bail` | Stops scans experiencing excessive errors |

### Smart Mode

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  --smart
```

### Thorough Mode

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  --thorough
```

These profiles change multiple behaviors. Review their individual options before using them in a controlled assessment.

---

## 8. Proxy and Network Options

Options for proxy integration and network configuration.

| Option | Description |
|---|---|
| `-p, --proxy` | Configure an HTTP proxy |
| `-P, --replay-proxy` | Send qualifying requests through a replay proxy |
| `--replay-codes` | Configure status codes used for replay |
| `--burp` | Configure the default Burp proxy |
| `--burp-replay` | Configure Burp as a replay proxy |
| `--server-certs` | Specify custom server certificates |
| `--client-cert` | Specify a client certificate |
| `--client-key` | Specify a client private key |
| `-k, --insecure` | Disable TLS certificate validation |

### Example: Proxy

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -p http://127.0.0.1:8080
```

### Example: Burp Integration

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  --burp
```

`--burp` configures the default proxy at `http://127.0.0.1:8080` and enables insecure TLS validation.

### Example: Replay Proxy

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -P http://127.0.0.1:8081
```

A replay proxy receives requests that pass Feroxbuster's filtering conditions.

---

## 9. Redirect Options

| Option | Description |
|---|---|
| `-r, --redirects` | Follow HTTP redirects |

### Example

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -r
```

Redirect behavior can affect which resources are discovered and how responses are interpreted.

---

## 10. Output and Logging Options

Options for controlling output, reporting, and diagnostic information.

| Option | Description |
|---|---|
| `-o, --output` | Save results to a file |
| `--json` | Produce newline-delimited JSON output |
| `-q, --quiet` | Hide banner and progress bars |
| `--silent` | Display URLs only |
| `-v, --verbosity` | Set verbosity level |
| `--debug-log` | Write diagnostic logs |
| `--time-limit` | Set a maximum scan duration |
| `--extract-links` | Extract links from responses |

### Example: Save Output

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -o results.txt
```

### Example: JSON Output

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  --json \
  -o results.json
```

The JSON output is NDJSON. Each line contains an individual JSON object.

### Example: Quiet Mode

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -q
```

### Example: URL-Only Output

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  --silent
```

`-q` and `--silent` are not interchangeable.

---

## 11. Configuration and State Options

Options related to configuration files and scan state.

| Option | Description |
|---|---|
| `-c, --config` | Specify a configuration file |
| `--resume-from` | Resume from a Feroxbuster state file |
| `--auto-bail` | Automatically stop scans experiencing excessive errors |

### Example: Custom Configuration

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -c ferox-config.toml
```

### Example: Resume a Scan

```bash
feroxbuster \
  --resume-from ferox-state
```

`--resume-from` expects a Feroxbuster state file, not an arbitrary text or JSON output file.

---

## 12. Request and Response Behavior

Additional options affecting HTTP behavior.

| Option | Description |
|---|---|
| `--request-file` | Load a request template |
| `--response-size-limit` | Limit response body size |
| `-T` | Set request timeout |
| `-r` | Follow redirects |
| `-m` | Select HTTP methods |
| `--data-json` | Configure a JSON POST request |
| `--data-urlencoded` | Configure a URL-encoded POST request |

### Example: Custom Request Template

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  --request-file request.txt
```

The request file should follow the format expected by Feroxbuster. Consult the official documentation for the required request-template structure.

---

## 13. Option Selection Quick Guide

| Requirement | Relevant Option |
|---|---|
| Specify target | `-u` |
| Specify wordlist | `-w` |
| Search extensions | `-x` |
| Control recursion | `-d` |
| Disable recursion | `-n` |
| Set threads | `-t` |
| Limit directory scans | `-L` |
| Control request rate | `--rate-limit` |
| Set timeout | `-T` |
| Include status codes | `-s` |
| Exclude status codes | `-C` |
| Filter response size | `-S` |
| Filter word count | `-W` |
| Filter line count | `-N` |
| Filter response content | `-X` |
| Add HTTP header | `-H` |
| Add cookies | `-b` |
| Configure proxy | `-p` |
| Follow redirects | `-r` |
| Save results | `-o` |
| Produce JSON output | `--json` |
| Enable diagnostics | `--debug-log` |
| Load configuration | `-c` |
| Resume scan | `--resume-from` |

---

## 14. Important Configuration Notes

1. Always verify the option syntax against your installed version.
2. Do not confuse request threads with concurrent directory scans.
3. Remember that rate limits apply per directory scan.
4. Do not combine `-s` and `-C`.
5. Automatic wildcard filtering is different from manual filtering.
6. `--auto-tune` is not a wildcard calibration option.
7. JSON output is newline-delimited rather than a JSON array.
8. `--silent` is different from `--quiet`.
9. Resume operations require Feroxbuster state files.
10. TLS validation should not be disabled without a clear reason.

---

## References

- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Command-Line Options](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Configuration File Reference](https://epi052.github.io/feroxbuster-docs/configuration/ferox-config-toml/)
- [Feroxbuster GitHub Repository](https://github.com/epi052/feroxbuster)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
