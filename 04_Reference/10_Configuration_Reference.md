
# Feroxbuster Configuration Reference

## 1. Introduction

Feroxbuster supports persistent configuration through a TOML file named `ferox-config.toml`.

Configuration files allow you to define commonly used settings once instead of specifying the same command-line options for every scan.

You can configure settings such as:

- Default wordlist
- Thread count and timeout
- HTTP status-code handling
- Proxy configuration
- Recursion behavior
- Output format and destination
- Request headers
- Response filtering

Only the settings you want to override need to be included.

> Configuration values are applied before command-line arguments. Explicit command-line options take precedence over configuration-file values.

---

## 2. Configuration File Locations

Feroxbuster searches for `ferox-config.toml` in the following locations, in this order:

| Location | Scope |
|---|---|
| `/etc/feroxbuster/` | Global configuration |
| `CONFIG_DIR/feroxbuster/` | Per-user configuration |
| Directory containing the Feroxbuster executable | Per-user configuration |
| Current working directory | Per-target configuration |

The `CONFIG_DIR` location depends on the operating system:

| Operating System | Configuration Directory |
|---|---|
| Linux | `$XDG_CONFIG_HOME` or `$HOME/.config` |
| macOS | `$HOME/Library/Application Support` |
| Windows | Roaming Application Data directory |

### Important Notes

- Multiple valid configuration files can be loaded.
- Later configuration files override values defined by earlier ones.
- If no configuration file is found, Feroxbuster uses its built-in defaults.
- A configuration file does not need to contain every available setting.

### Kali Linux Example

Kali Linux packages may install a configuration file under:

```bash
/etc/feroxbuster/ferox-config.toml
```

Inspect the directory:

```bash
ls -la /etc/feroxbuster/
```

---

## 3. TOML Configuration Syntax

Feroxbuster uses TOML (Tom's Obvious Minimal Language) for configuration.

TOML supports several basic value types.

| Type | Example |
|---|---|
| String | `proxy = "http://127.0.0.1:8080"` |
| Integer | `threads = 20` |
| Boolean | `quiet = true` |
| Array | `extensions = ["php", "html"]` |
| Inline table | `headers = {"Authorization" = "Bearer TOKEN"}` |

### Example

```toml
# ferox-config.toml

wordlist = "/usr/share/seclists/Discovery/Web-Content/common.txt"

threads = 20
timeout = 7

quiet = true
redirects = true

extensions = ["php", "html", "txt"]
```

Lines beginning with `#` are comments and are ignored.

---

## 4. Common Configuration Settings

The following table summarizes frequently used configuration keys.

### 4.1 General Settings

| Setting | Type | Description |
|---|---|---|
| `wordlist` | String | Path to the wordlist |
| `threads` | Integer | Number of concurrent threads |
| `timeout` | Integer | Request timeout in seconds |
| `verbosity` | Integer | Logging verbosity level |
| `user_agent` | String | Custom User-Agent value |
| `random_agent` | Boolean | Use a random User-Agent |
| `protocol` | String | Default request protocol |

### 4.2 HTTP and Network Settings

| Setting | Type | Description |
|---|---|---|
| `proxy` | String | Proxy used for requests |
| `replay_proxy` | String | Replay proxy |
| `redirects` | Boolean | Follow HTTP redirects |
| `insecure` | Boolean | Disable TLS certificate validation |
| `methods` | Array | HTTP methods to use |
| `headers` | Table | Custom HTTP headers |
| `queries` | Array | URL query parameters |
| `request_file` | String | Raw HTTP request file |
| `server_certs` | Array | Custom server certificate paths |
| `client_cert` | String | Client certificate path |
| `client_key` | String | Client private key path |

### 4.3 Discovery and Recursion Settings

| Setting | Type | Description |
|---|---|---|
| `extensions` | Array | File extensions to enumerate |
| `no_recursion` | Boolean | Disable recursive scanning |
| `depth` | Integer | Maximum recursion depth |
| `force_recursion` | Boolean | Force recursion attempts |
| `extract_links` | Boolean | Extract links from responses |
| `scan_dir_listings` | Boolean | Scan directory listings |
| `add_slash` | Boolean | Append a slash to requests |
| `collect_words` | Boolean | Discover words from responses |
| `collect_backups` | Boolean | Check likely backup extensions |
| `collect_extensions` | Boolean | Discover additional extensions |
| `dont_collect` | Array | Extensions excluded from collection |

### 4.4 Performance Settings

| Setting | Type | Description |
|---|---|---|
| `scan_limit` | Integer | Maximum concurrent directory scans |
| `parallel` | Integer | Parallel scans for stdin-supplied URLs |
| `rate_limit` | Integer | Request rate limit per directory scan |
| `auto_tune` | Boolean | Automatically reduce request rate when needed |
| `auto_bail` | Boolean | Stop scans when excessive errors occur |
| `time_limit` | String | Maximum scan duration |
| `response_size_limit` | Integer | Maximum response body size in bytes |

### 4.5 Filtering Settings

| Setting | Type | Description |
|---|---|---|
| `status_codes` | Array | Status codes to include |
| `filter_status` | Array | Status codes to exclude |
| `filter_size` | Array | Response sizes to exclude |
| `filter_word_count` | Array | Word counts to exclude |
| `filter_line_count` | Array | Line counts to exclude |
| `filter_regex` | Array | Regex patterns used for filtering |
| `filter_similar` | Array | Reference URLs for similarity filtering |
| `dont_filter` | Boolean | Disable automatic wildcard filtering |

### 4.6 Output and State Settings

| Setting | Type | Description |
|---|---|---|
| `json` | Boolean | Enable NDJSON output |
| `output` | String | Output file path |
| `debug_log` | String | Debug log file path |
| `quiet` | Boolean | Hide banner and status bars |
| `silent` | Boolean | Print URLs only |
| `unique` | Boolean | Display unique responses |
| `save_state` | Boolean | Enable state-file saving |
| `limit_bars` | Integer | Maximum number of displayed progress bars |

---

## 5. Practical Configuration Examples

The following examples are intended for authorized testing environments.

### 5.1 Custom Default Wordlist

```toml
wordlist = "/usr/share/seclists/Discovery/Web-Content/common.txt"
```

This changes the default wordlist used by Feroxbuster.

You no longer need to specify `-w` for every scan unless you want to use a different wordlist.

### 5.2 Performance Configuration

```toml
threads = 20
scan_limit = 2
rate_limit = 50
timeout = 10
```

This configuration defines:

- 20 threads
- A maximum of 2 concurrent directory scans
- A rate limit of 50 requests per second per directory scan
- A 10-second request timeout

Remember that `scan_limit` and `rate_limit` control different aspects of execution.

### 5.3 Filtering Configuration

```toml
status_codes = [200, 301, 302, 403]
filter_status = [404]
filter_size = [1234]
```

This configuration defines status codes to include and response characteristics to exclude.

Review the actual behavior of each filter before combining them.

### 5.4 Proxy Configuration

```toml
proxy = "http://127.0.0.1:8080"
```

This sends requests through a local proxy.

For example, the proxy could be Burp Suite configured to listen on port `8080`.

### 5.5 Custom HTTP Headers

Headers can be defined using an inline table:

```toml
headers = {"X-Test-Environment" = "Lab"}
```

Alternatively, use a dedicated TOML table:

```toml
[headers]
X-Test-Environment = "Lab"
Accept = "text/html"
```

All key-value pairs under `[headers]` belong to the headers table.

---

## 6. Complete Minimal Lab Configuration

The following configuration provides a reusable baseline for a local practice environment.

```toml
# ferox-config.toml

# Discovery
wordlist = "/usr/share/seclists/Discovery/Web-Content/common.txt"
extensions = ["php", "html", "txt"]

# Performance
threads = 20
timeout = 7
scan_limit = 2
rate_limit = 50

# HTTP
redirects = true
random_agent = false

# Output
quiet = true
json = false

# Recursion
depth = 2
no_recursion = false
```

Use it with a local test application:

```bash
feroxbuster -u http://127.0.0.1:8000
```

The configuration file supplies the persistent defaults.

---

## 7. Configuration vs. Command-Line Arguments

Feroxbuster combines configuration values in the following order:

1. Built-in defaults
2. Configuration-file values
3. Command-line arguments

The command line has the highest priority.

### Example

Configuration file:

```toml
threads = 10
timeout = 5
```

Command:

```bash
feroxbuster -u http://127.0.0.1:8000 -t 30 -T 15
```

Effective values:

| Setting | Configuration | Command Line | Effective Value |
|---|---:|---:|---:|
| Threads | 10 | 30 | 30 |
| Timeout | 5 | 15 | 15 |

This makes it possible to maintain convenient defaults while overriding individual settings for specific scans.

---

## 8. Common Configuration Mistakes

| Mistake | Explanation | Solution |
|---|---|---|
| Incorrect TOML syntax | Invalid formatting prevents parsing | Check quotes, arrays, and assignments |
| Wrong configuration location | Feroxbuster does not discover the file | Check the documented search locations |
| Incorrect value type | A setting receives an incompatible value | Use the expected TOML type |
| Unsupported key | The setting name does not match a supported option | Check the current example configuration |
| Unexpected scan behavior | A CLI argument overrides the file | Review the complete command |
| Incorrect wordlist path | The configured file does not exist | Verify the path and permissions |
| Proxy connection failure | The proxy is unavailable | Check the proxy listener and address |

### Verify a Wordlist Path

```bash
ls -l /usr/share/seclists/Discovery/Web-Content/common.txt
```

### Inspect the Configuration File

```bash
cat /etc/feroxbuster/ferox-config.toml
```

The exact path depends on where the configuration file is installed.

---

## 9. Security Best Practices

Configuration files may contain sensitive information, especially when they include authentication headers or custom request settings.

Follow these practices:

- Do not commit authentication tokens or passwords to public repositories.
- Keep private configuration files outside shared project directories when possible.
- Add private configuration files to `.gitignore`.
- Use restrictive file permissions on systems containing sensitive credentials.
- Avoid disabling TLS verification unless the testing environment requires it.
- Use only authorized targets and approved testing environments.
- Review configuration values before starting a scan.

Example `.gitignore` entry:

```gitignore
ferox-config.toml
```

If you need to share a configuration example, remove credentials and environment-specific paths first.

---

## 10. Configuration Troubleshooting Checklist

When configuration does not behave as expected:

1. Confirm the file is named `ferox-config.toml`.
2. Check the documented configuration search locations.
3. Validate TOML syntax.
4. Verify that setting names match the supported configuration keys.
5. Confirm that value types are correct.
6. Check whether command-line arguments override the settings.
7. Verify paths to wordlists, certificates, and request files.
8. Check the installed Feroxbuster version and its documentation.

---

## 11. Quick Reference

| Requirement | Configuration Example |
|---|---|
| Change default wordlist | `wordlist = "/path/to/wordlist.txt"` |
| Reduce thread count | `threads = 10` |
| Increase timeout | `timeout = 15` |
| Enable redirects | `redirects = true` |
| Use a proxy | `proxy = "http://127.0.0.1:8080"` |
| Enable JSON output | `json = true` |
| Set output file | `output = "results.json"` |
| Disable recursion | `no_recursion = true` |
| Set recursion depth | `depth = 2` |
| Enable automatic tuning | `auto_tune = true` |
| Enable automatic bail | `auto_bail = true` |

---

## 12. Official References

- [Feroxbuster Configuration File Documentation](https://epi052.github.io/feroxbuster-docs/configuration/ferox-config-toml/)
- [Feroxbuster Command-Line Reference](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster GitHub Repository](https://github.com/epi052/feroxbuster)
- [Feroxbuster Configuration Structure — docs.rs](https://docs.rs/feroxbuster/latest/feroxbuster/config/struct.Configuration.html)
- [TOML Documentation](https://toml.io/en/)

---

## 13. Key Takeaways

- Feroxbuster supports persistent configuration through `ferox-config.toml`.
- Configuration files use TOML syntax.
- Multiple configuration locations are supported.
- Only settings that need to change must be defined.
- Command-line arguments override configuration-file values.
- Sensitive values should never be committed to public repositories.
- Always verify configuration behavior against the installed Feroxbuster version.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
