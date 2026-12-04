
# Feroxbuster Master Academy

## Feroxbuster Cheat Sheet

**Version:** 1.0

**Document Type:** Quick Reference Guide

**Language:** English

**Difficulty Level:** Beginner • Intermediate • Advanced

**Compatible With:** Feroxbuster 2.x

---

### Description

This cheat sheet provides a concise reference to the most commonly used Feroxbuster commands, scanning options, content discovery techniques, filtering methods, and best practices.

It is designed for cybersecurity students, penetration testers, web application security analysts, and security professionals who need a fast and reliable reference during learning, labs, or authorized security assessments.

---

**Master Academy**

Professional Cybersecurity Documentation Series

---

# 1. Basic Syntax

Feroxbuster is a fast, recursive web content discovery tool written in Rust. It uses wordlists and HTTP requests to identify directories, files, and other resources that may not be directly linked from a web application.

### Basic Command

```bash
feroxbuster -u <TARGET_URL>
```

### General Syntax

```bash
feroxbuster [OPTIONS]
```

### Common Commands

| Command | Description |
|---|---|
| `feroxbuster -u <URL>` | Scan a target URL. |
| `feroxbuster -u <URL> -w <WORDLIST>` | Scan using a specified wordlist. |
| `feroxbuster -u <URL> -x php` | Search for PHP files. |
| `feroxbuster -u <URL> -x php,txt,html` | Search for multiple file extensions. |
| `feroxbuster -u <URL> --no-recursion` | Disable recursive scanning. |
| `feroxbuster -u <URL> -d 2` | Limit recursion depth to 2. |
| `feroxbuster -u <URL> -o results.txt` | Save results to a file. |
| `feroxbuster -u <URL> --json -o results.json` | Save JSON-formatted results. |

### General Structure

```text
feroxbuster
    |
    v
Target Selection
    |
    v
Wordlist Configuration
    |
    v
Request Configuration
    |
    v
Scanning Options
    |
    v
Filtering Options
    |
    v
Output Configuration
```

### Example

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    -w /path/to/wordlist.txt \
    -x php,html,txt
```

### Notes

- The target is specified using `-u` or `--url`.
- A wordlist can be supplied using `-w` or `--wordlist`.
- Recursive scanning is enabled by default.
- The default recursion depth is 4.
- The default HTTP method is GET.
- The default thread count is 50.
- Actual defaults and available options may vary between releases.
- Always verify the installed version and its supported arguments.

---

# 2. Target Specification

Target specification determines which web application or URL Feroxbuster will enumerate.

Feroxbuster supports individual URLs, multiple URLs through input streams, and raw HTTP request files.

---

## Single Target

| Command | Description |
|---|---|
| `feroxbuster -u http://127.0.0.1` | Scan a local web application. |
| `feroxbuster -u https://example.com` | Scan an authorized HTTPS target. |
| `feroxbuster -u http://192.168.1.10` | Scan a web server using its IP address. |
| `feroxbuster -u http://example.com/app` | Scan a specific application path. |

---

## Multiple Targets

Feroxbuster can receive multiple target URLs through standard input.

```bash
cat targets.txt | feroxbuster --stdin
```

Example `targets.txt`:

```text
http://192.168.1.10
http://192.168.1.20
http://192.168.1.30
```

---

## Reading Targets from STDIN

| Command | Description |
|---|---|
| `cat targets.txt \| feroxbuster --stdin` | Read target URLs from a file. |
| `echo http://127.0.0.1 \| feroxbuster --stdin` | Pass a single target through STDIN. |
| `cat targets.txt \| feroxbuster --stdin --silent` | Read targets and suppress normal logging. |

---

## Raw HTTP Request File

Feroxbuster supports using a raw HTTP request as a template.

```bash
feroxbuster --request-file request.txt
```

The request file can contain:

- HTTP method
- Request path
- HTTP headers
- Cookies
- Authentication information

Example request structure:

```http
GET / HTTP/1.1
Host: 127.0.0.1
User-Agent: Mozilla/5.0
Connection: close
```

---

## Target Selection Options

| Option | Description |
|---|---|
| `-u, --url` | Specify the target URL. |
| `--stdin` | Read target URLs from standard input. |
| `--request-file` | Use a raw HTTP request file. |
| `--resume-from` | Resume a previously interrupted scan. |
| `--protocol` | Specify the protocol when using a domain-only target or request file. |

---

## Scope Configuration

| Option | Description |
|---|---|
| `--scope` | Add additional domains or URLs to the scan scope. |
| `--dont-scan` | Exclude URLs or regex-matched paths from scanning. |

Example:

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --dont-scan /logout
```

### Best Practices

- Verify the target URL before starting a scan.
- Use a clearly defined assessment scope.
- Avoid scanning external domains unless explicitly authorized.
- Use input files for multiple authorized targets.
- Exclude sensitive or out-of-scope paths when necessary.

### Notes

- A URL may include a specific application directory.
- Recursive discovery can expand beyond the initial path.
- Scope restrictions should be configured before large assessments.
- Always verify the resulting URLs remain within the authorized scope.

---

# 3. Wordlists

Wordlists are one of the most important components of content discovery.

Feroxbuster uses words from a wordlist to construct HTTP requests and identify potentially accessible resources.

---

## Wordlist Selection

| Command | Description |
|---|---|
| `-w wordlist.txt` | Use a local wordlist. |
| `-w /path/to/wordlist.txt` | Specify an absolute wordlist path. |
| `-w wordlist1.txt -w wordlist2.txt` | Use multiple wordlists. |
| `-w wordlist1.txt,wordlist2.txt` | Supply multiple wordlists as a comma-separated list. |
| `-w https://example.org/wordlist.txt` | Use a wordlist URL. |

---

## Common Wordlist Resources

| Resource | Description |
|---|---|
| SecLists | Collection of security testing wordlists. |
| Assetnote Wordlists | Wordlists generated for content discovery and other security research. |
| Custom Wordlists | Wordlists created for specific applications. |

### SecLists

SecLists is a widely used collection of wordlists for penetration testing.

Repository:

https://github.com/danielmiessler/SecLists

Common directories include:

```text
Discovery/
    |
    ├── Web-Content/
    |
    ├── DNS/
    |
    ├── Content/
    |
    └── Other/
```

### Example

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    -w /usr/share/seclists/Discovery/Web-Content/common.txt
```

---

## Wordlist Best Practices

- Start with a smaller wordlist during initial enumeration.
- Use application-specific wordlists when appropriate.
- Select wordlists based on the target technology.
- Avoid unnecessary duplicate entries.
- Consider the size of the wordlist before increasing concurrency.
- Keep custom wordlists organized.

---

## Notes

- Larger wordlists can significantly increase scan duration.
- Wordlist quality directly affects discovery coverage.
- A missing result does not prove that a resource does not exist.
- Wordlists should be selected according to the assessment objective.

---

# 4. File Extension Discovery

File extension discovery allows Feroxbuster to test additional resource names by appending extensions to wordlist entries.

---

## Common Extension Options

| Command | Description |
|---|---|
| `-x php` | Search for PHP files. |
| `-x html` | Search for HTML files. |
| `-x txt` | Search for text files. |
| `-x js,css` | Search for JavaScript and CSS files. |
| `-x php,html,txt` | Search for multiple extensions. |
| `-x php -x bak` | Specify extensions using repeated options. |
| `-x @extensions.txt` | Read extensions from a file. |

---

## Example Commands

```bash
feroxbuster -u http://127.0.0.1:8080 -x php
```

```bash
feroxbuster -u http://127.0.0.1:8080 -x php,html,txt
```

```bash
feroxbuster -u http://127.0.0.1:8080 \
    -x php -x js -x json
```

Example `extensions.txt`:

```text
php
html
txt
json
bak
```

Use the file:

```bash
feroxbuster -u http://127.0.0.1:8080 -x @extensions.txt
```

---

## Dynamic Extension Collection

| Option | Description |
|---|---|
| `-E, --collect-extensions` | Discover extensions automatically from responses and add them to the extension list. |
| `-I, --dont-collect` | Ignore specified extensions during automatic extension collection. |

Example:

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --collect-extensions
```

---

## Common File Extensions

| Extension | Common Purpose |
|---|---|
| `.php` | PHP application files |
| `.html` | HTML documents |
| `.js` | JavaScript files |
| `.css` | Stylesheets |
| `.json` | JSON resources |
| `.xml` | XML documents |
| `.txt` | Text files |
| `.bak` | Backup files |
| `.old` | Older file versions |
| `.zip` | Archive files |
| `.config` | Configuration files |
| `.sql` | SQL files |

### Best Practices

- Choose extensions according to the application's technology.
- Avoid using every possible extension without a reason.
- Use extension collection when it is appropriate for the assessment.
- Validate discovered files manually.

---

# 5. Recursive Scanning

Recursive scanning is one of Feroxbuster's core features.

When Feroxbuster discovers a directory or eligible endpoint, it can automatically start additional scans against that location.

---

## Common Recursion Options

| Command | Description |
|---|---|
| `-n, --no-recursion` | Disable recursive scanning. |
| `-d, --depth <NUMBER>` | Set maximum recursion depth. |
| `--force-recursion` | Force recursion attempts on all discovered endpoints. |
| `--scan-dir-listings` | Force scans to recurse into directory listings. |
| `--dont-extract-links` | Disable link extraction from response bodies. |

---

## Default Recursion

```bash
feroxbuster -u http://127.0.0.1:8080
```

Recursive scanning is enabled by default.

---

## Disable Recursion

```bash
feroxbuster -u http://127.0.0.1:8080 --no-recursion
```

Useful when only the initial directory needs to be examined.

---

## Set Recursion Depth

```bash
feroxbuster -u http://127.0.0.1:8080 -d 2
```

Limits recursive scanning to a maximum depth of 2.

---

## Unlimited Recursion Depth

```bash
feroxbuster -u http://127.0.0.1:8080 -d 0
```

A depth of 0 represents unlimited recursion.

Use this setting carefully because it can significantly increase the number of requests.

---

## Force Recursion

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --force-recursion
```

Forces recursion attempts on discovered endpoints while respecting the configured depth.

---

## Directory Listing Scanning

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --scan-dir-listings
```

Forces scans to recurse into directory listings.

---

## Link Extraction

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --dont-extract-links
```

Disables extraction of links from response bodies such as HTML and JavaScript.

---

## Recursion Depth Comparison

| Depth | Description |
|---|---|
| `-d 0` | Unlimited recursion |
| `-d 1` | Maximum depth of 1 |
| `-d 2` | Maximum depth of 2 |
| `-d 3` | Maximum depth of 3 |
| `-d 4` | Default maximum depth |

---

## Example Discovery Structure

```text
/
|
├── admin/
|   |
|   ├── login/
|   |
|   └── dashboard/
|
├── assets/
|   |
|   ├── css/
|   |
|   └── js/
|
└── uploads/
    |
    └── documents/
```

### Best Practices

- Begin with the default recursion depth.
- Use limited depth for large applications.
- Increase depth when the assessment requires deeper discovery.
- Monitor the number of concurrent scans.
- Avoid unlimited recursion unless it is justified.
- Validate discovered endpoints.

---

# 6. HTTP Status Code Filtering

Feroxbuster uses HTTP response status codes to help identify accessible and potentially interesting resources.

Filtering allows users to control which responses appear in the results.

---

## Status Code Options

| Command | Description |
|---|---|
| `-s, --status-codes` | Include specified HTTP status codes. |
| `-C, --filter-status` | Exclude specified HTTP status codes. |
| `-r, --redirects` | Follow HTTP redirects. |

---

## Include Specific Status Codes

```bash
feroxbuster -u http://127.0.0.1:8080 \
    -s 200 204 301 302
```

Only the specified status codes are included in the results.

---

## Exclude Specific Status Codes

```bash
feroxbuster -u http://127.0.0.1:8080 \
    -C 404
```

Excludes responses with status code 404.

---

## Multiple Status Codes

```bash
feroxbuster -u http://127.0.0.1:8080 \
    -s 200 301 302 403 500
```

---

## Follow Redirects

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --redirects
```

Allows the HTTP client to follow redirects.

---

## Common HTTP Status Codes

| Code | Meaning | Interpretation |
|---|---|---|
| 200 | OK | Request succeeded. |
| 201 | Created | Resource created. |
| 204 | No Content | Successful response without a body. |
| 301 | Moved Permanently | Permanent redirect. |
| 302 | Found | Temporary redirect. |
| 304 | Not Modified | Cached representation remains valid. |
| 400 | Bad Request | Invalid request. |
| 401 | Unauthorized | Authentication required or failed. |
| 403 | Forbidden | Access denied. |
| 404 | Not Found | Resource not found. |
| 405 | Method Not Allowed | HTTP method is not supported. |
| 429 | Too Many Requests | Rate limiting may be active. |
| 500 | Internal Server Error | Server-side error. |
| 502 | Bad Gateway | Gateway received an invalid response. |
| 503 | Service Unavailable | Server temporarily unavailable. |

### Best Practices

- Do not assume every 200 response is an important resource.
- Investigate 403 responses rather than automatically ignoring them.
- Pay attention to redirects.
- Compare status codes with response sizes and content.
- Consider application-specific behavior when filtering.

---

# 7. Response Filtering

Web applications may return similar responses for existing and nonexistent resources.

Response filtering helps remove unwanted results and improve discovery accuracy.

---

## Common Filtering Options

| Command | Description |
|---|---|
| `-S, --filter-size` | Exclude responses with specified body sizes. |
| `-W, --filter-words` | Exclude responses with specified word counts. |
| `-N, --filter-lines` | Exclude responses with specified line counts. |
| `-X, --filter-regex` | Exclude responses matching regular expressions. |
| `--filter-similar-to` | Exclude responses similar to a reference page. |
| `--unique` | Display only unique responses. |
| `-D, --dont-filter` | Disable automatic wildcard response filtering. |

---

## Filter by Response Size

```bash
feroxbuster -u http://127.0.0.1:8080 \
    -S 1234
```

Excludes responses with a body size of 1234 bytes.

Multiple sizes:

```bash
feroxbuster -u http://127.0.0.1:8080 \
    -S 1234 2048
```

---

## Filter by Word Count

```bash
feroxbuster -u http://127.0.0.1:8080 \
    -W 50
```

Excludes responses containing the specified number of words.

---

## Filter by Line Count

```bash
feroxbuster -u http://127.0.0.1:8080 \
    -N 25
```

Excludes responses with the specified number of lines.

---

## Filter by Regular Expression

```bash
feroxbuster -u http://127.0.0.1:8080 \
    -X "Access Denied"
```

Excludes responses whose body or headers match the specified regular expression.

---

## Filter Similar Responses

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --filter-similar-to http://127.0.0.1:8080/not-found
```

Uses a reference page to filter similar responses.

---

## Unique Responses

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --unique
```

Displays only unique responses.

---

## Wildcard Response Filtering

Feroxbuster automatically filters wildcard responses.

A wildcard response occurs when an application returns a similar response for many different paths, including paths that do not actually exist.

Example:

```text
/random-path-123  -> 200 OK
/random-path-456  -> 200 OK
/random-path-789  -> 200 OK
```

If all responses are effectively identical, they may represent a custom soft-404 page rather than real resources.

Disable automatic filtering:

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --dont-filter
```

### Best Practices

- Investigate wildcard responses before trusting scan results.
- Compare response size, words, lines, and body content.
- Use filtering options only after understanding the target's response behavior.
- Avoid excessive filtering that may hide legitimate resources.
- Validate important findings manually.

---

# 8. Request Methods, Headers and Authentication

Feroxbuster supports custom HTTP methods, headers, cookies, and query parameters.

These features are useful when assessing applications that require authentication or specific request configurations.

---

## HTTP Methods

| Command | Description |
|---|---|
| `-m GET` | Send GET requests. |
| `-m POST` | Send POST requests. |
| `-m PUT` | Send PUT requests. |
| `-m DELETE` | Send DELETE requests. |
| `-m GET POST` | Use multiple HTTP methods. |

Example:

```bash
feroxbuster -u http://127.0.0.1:8080 \
    -m GET POST
```

The default method is GET.

---

## Custom Headers

```bash
feroxbuster -u http://127.0.0.1:8080 \
    -H "Accept: application/json"
```

Multiple headers:

```bash
feroxbuster -u http://127.0.0.1:8080 \
    -H "Accept: application/json" \
    -H "Authorization: Bearer <TOKEN>"
```

---

## Cookies

```bash
feroxbuster -u http://127.0.0.1:8080 \
    -b "session=<SESSION_VALUE>"
```

Multiple cookies:

```bash
feroxbuster -u http://127.0.0.1:8080 \
    -b "session=<SESSION_VALUE>" \
    -b "theme=dark"
```

---

## Query Parameters

```bash
feroxbuster -u http://127.0.0.1:8080 \
    -Q "token=<TOKEN>"
```

Multiple query parameters:

```bash
feroxbuster -u http://127.0.0.1:8080 \
    -Q "token=<TOKEN>" \
    -Q "lang=en"
```

---

## Custom User-Agent

```bash
feroxbuster -u http://127.0.0.1:8080 \
    -a "Mozilla/5.0"
```

Use a random User-Agent:

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --random-agent
```

---

## Request Body

```bash
feroxbuster -u http://127.0.0.1:8080 \
    -m POST \
    --data "username=test&password=test"
```

Read request data from a file:

```bash
feroxbuster -u http://127.0.0.1:8080 \
    -m POST \
    --data @payload.txt
```

---

## JSON Requests

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --data-json '{"username":"test","password":"test"}'
```

Read JSON data from a file:

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --data-json @payload.json
```

---

## URL-Encoded Requests

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --data-urlencoded "username=test&password=test"
```

---

## Trailing Slash

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --add-slash
```

Appends a trailing slash to each request URL.

### Best Practices

- Use valid authentication data from an authorized test account.
- Keep tokens and session cookies private.
- Use the correct HTTP method for the application.
- Understand the impact of POST, PUT, and DELETE requests.
- Avoid modifying application data during discovery unless explicitly authorized.

---

# 9. Proxy and TLS Configuration

Proxy and TLS options allow Feroxbuster traffic to be routed through intermediary systems and support custom certificate configurations.

---

## Proxy Options

| Command | Description |
|---|---|
| `-p, --proxy` | Configure a proxy for requests. |
| `-P, --replay-proxy` | Send selected unfiltered requests through a replay proxy. |
| `-R, --replay-codes` | Select status codes to send through the replay proxy. |
| `--burp` | Configure the default Burp proxy and disable certificate verification. |
| `--burp-replay` | Configure Burp as the replay proxy. |

---

## HTTP Proxy

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --proxy http://127.0.0.1:8081
```

---

## Burp Suite Proxy

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --burp
```

The `--burp` option configures:

```text
Proxy: http://127.0.0.1:8080
TLS Verification: Disabled
```

---

## SOCKS Proxy

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --proxy socks5://127.0.0.1:9050
```

SOCKS5 with remote DNS resolution:

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --proxy socks5h://127.0.0.1:9050
```

---

## Replay Proxy

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --replay-proxy http://127.0.0.1:8081 \
    --replay-codes 200 302
```

Only selected unfiltered responses are sent through the replay proxy.

---

## TLS Options

| Command | Description |
|---|---|
| `-k, --insecure` | Disable TLS certificate validation. |
| `--server-certs` | Add custom server root certificates. |
| `--client-cert` | Specify a client certificate for mutual TLS. |
| `--client-key` | Specify the corresponding client private key. |

Disable TLS verification:

```bash
feroxbuster -u https://127.0.0.1:8443 \
    --insecure
```

Custom server certificate:

```bash
feroxbuster -u https://127.0.0.1:8443 \
    --server-certs certificate.pem
```

Mutual TLS:

```bash
feroxbuster -u https://127.0.0.1:8443 \
    --client-cert client.pem \
    --client-key client-key.pem
```

### Best Practices

- Use a proxy when inspecting HTTP requests and responses.
- Use certificate validation whenever possible.
- Avoid disabling TLS verification unless required by the authorized lab.
- Protect client certificates and private keys.
- Verify proxy configuration before starting a large scan.

---

# 10. Performance and Scan Control

Feroxbuster uses concurrent requests and recursive scans to improve content discovery speed.

Performance options help control request volume, concurrency, and scan duration.

---

## Thread Configuration

| Command | Description |
|---|---|
| `-t 10` | Use 10 concurrent threads. |
| `-t 25` | Use 25 concurrent threads. |
| `-t 50` | Use 50 concurrent threads. |
| `-t 100` | Use 100 concurrent threads. |

Example:

```bash
feroxbuster -u http://127.0.0.1:8080 \
    -t 25
```

Default thread count: 50.

---

## Scan Limits

| Command | Description |
|---|---|
| `-L, --scan-limit` | Limit concurrent directory scans. |
| `--parallel` | Run parallel Feroxbuster instances for URLs supplied through STDIN. |
| `--rate-limit` | Limit requests per second per directory. |
| `--response-size-limit` | Limit the response body size read. |
| `--time-limit` | Limit the total duration of all scans. |
| `-T, --timeout` | Set the request timeout. |

---

## Rate Limiting

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --rate-limit 50
```

Limits requests to 50 per second per directory.

---

## Scan Limit

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --threads 30 \
    --scan-limit 2
```

Limits the total number of concurrent directory scans.

---

## Request Timeout

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --timeout 10
```

Sets the request timeout to 10 seconds.

---

## Response Size Limit

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --response-size-limit 1048576
```

Limits the response body size read to 1 MB.

---

## Time Limit

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --time-limit 10m
```

Limits the total scan duration to 10 minutes.

---

## Automatic Scan Control

| Option | Description |
|---|---|
| `--auto-tune` | Automatically reduce scan rate when excessive errors occur. |
| `--auto-bail` | Stop scanning when excessive errors occur. |
| `--smart` | Enable auto-tuning, word collection, and backup collection. |
| `--thorough` | Enable smart settings plus extension collection and directory listing scans. |

Example:

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --auto-tune
```

---

## Performance Best Practices

- Begin with a moderate thread count.
- Monitor server response times.
- Use rate limiting when necessary.
- Reduce concurrency when errors increase.
- Avoid excessive parallel scans.
- Use automatic scan controls when appropriate.
- Respect the target's operational limits.

### Notes

- More threads do not always mean faster scans.
- Server capacity and network latency affect performance.
- Recursive scanning can create additional concurrent workloads.
- Rate limits are applied per directory scan.
- Use conservative settings on production systems.

---

# 11. Dynamic Collection Settings

Feroxbuster can dynamically collect additional information from discovered responses.

These options can expand the discovery process beyond the original wordlist.

---

## Available Options

| Option | Description |
|---|---|
| `-E, --collect-extensions` | Automatically discover file extensions. |
| `-B, --collect-backups` | Request likely backup extensions for discovered URLs. |
| `-g, --collect-words` | Collect important words from response bodies. |
| `-I, --dont-collect` | Ignore selected extensions during extension collection. |

---

## Automatic Extension Collection

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --collect-extensions
```

---

## Backup File Collection

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --collect-backups
```

Default backup extensions include:

```text
~
.bak
.bak2
.old
.1
```

Custom backup extensions:

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --collect-backups bak old backup
```

---

## Word Collection

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --collect-words
```

---

## Ignore Extensions During Collection

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --collect-extensions \
    --dont-collect jpg png gif
```

### Best Practices

- Use dynamic collection when the target may reveal useful additional patterns.
- Review automatically discovered extensions.
- Avoid unnecessary backup enumeration.
- Consider response size and scan duration.

---

# 12. Output and Reporting

Feroxbuster supports multiple output and logging options.

These options help preserve results, process output, and integrate with other tools.

---

## Output Options

| Command | Description |
|---|---|
| `-o, --output` | Write results to a file. |
| `--json` | Generate JSON-formatted log output. |
| `--debug-log` | Write log entries to a separate file. |
| `--no-state` | Disable state file generation. |
| `--silent` | Display only discovered URLs or JSON output. |
| `-q, --quiet` | Hide the banner and progress bars. |
| `-v, --verbosity` | Increase output verbosity. |

---

## Save Results

```bash
feroxbuster -u http://127.0.0.1:8080 \
    -o results.txt
```

---

## JSON Output

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --json \
    -o results.json
```

---

## Debug Log

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --debug-log debug.log
```

---

## Silent Mode

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --silent
```

Useful for piping discovered URLs into other tools.

---

## Quiet Mode

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --quiet
```

Hides the banner and progress bars.

---

## Verbose Output

```bash
feroxbuster -u http://127.0.0.1:8080 \
    -v
```

Increase verbosity:

```bash
feroxbuster -u http://127.0.0.1:8080 \
    -vv
```

---

## Resume an Interrupted Scan

```bash
feroxbuster --resume-from ferox-state.state
```

Resumes scanning from a previously generated state file.

---

## Disable State File Generation

```bash
feroxbuster -u http://127.0.0.1:8080 \
    --no-state
```

---

## Typical Workflow

```text
Run Scan
    |
    v
Review Results
    |
    v
Save Output
    |
    v
Validate Findings
    |
    v
Process JSON Data
    |
    v
Generate Report
    |
    v
Archive Assessment
```

---

## File Naming Best Practices

Good Examples:

```text
internal-web-discovery.txt

internal-web-discovery.json

production-app-2026-12-04.json

lab-recursive-scan.txt

authenticated-assessment.json
```

Avoid:

```text
scan1.txt

test.txt

newscan.txt

temp.json
```

---

## Output Best Practices

- Save important scan results.
- Use JSON when structured output is required.
- Keep debug logs when troubleshooting.
- Use descriptive filenames.
- Preserve original results before processing.
- Protect reports containing sensitive information.

---

# 13. Directory and File Discovery Workflows

The following commands combine common Feroxbuster options for practical discovery scenarios.

These examples are intended for authorized web application assessments.

---

## Basic Directory Discovery

```bash
feroxbuster -u http://127.0.0.1:8080
```

---

## Custom Wordlist

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    -w /path/to/wordlist.txt
```

---

## File Discovery

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    -x php,html,txt
```

---

## Non-Recursive Scan

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    --no-recursion
```

---

## Limited Recursive Scan

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    -d 2
```

---

## Authenticated Discovery

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    -H "Authorization: Bearer <TOKEN>"
```

---

## Cookie-Based Discovery

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    -b "session=<SESSION_VALUE>"
```

---

## Filtered Discovery

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    -s 200 301 302 \
    -C 404
```

---

## Proxy-Based Discovery

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    --proxy http://127.0.0.1:8081
```

---

## Comprehensive Discovery

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    -w /path/to/wordlist.txt \
    -x php,html,js,json,txt \
    -d 3 \
    -t 30 \
    --rate-limit 50 \
    -o results.txt
```

---

# 14. Common Command Combinations

This section provides practical combinations of Feroxbuster options.

---

## Quick Discovery

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    --no-recursion
```

---

## Recursive Discovery

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    -d 3
```

---

## Extension-Based Discovery

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    -x php,txt,bak
```

---

## Authenticated Scan

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    -H "Authorization: Bearer <TOKEN>" \
    -d 2
```

---

## Filtered Results

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    -s 200 301 302 403 \
    -S 1234
```

---

## Rate-Limited Scan

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    -t 20 \
    --rate-limit 30
```

---

## Burp-Assisted Discovery

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    --burp
```

---

## JSON Reporting

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    --json \
    -o assessment.json
```

---

## Comprehensive Assessment

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    -w /path/to/wordlist.txt \
    -x php,html,js,json,txt \
    -d 3 \
    -t 30 \
    --rate-limit 50 \
    --auto-tune \
    --json \
    -o assessment.json
```

---

# 15. Configuration and Updating

Feroxbuster supports configuration files and command-line arguments.

Configuration files can store commonly used settings and reduce repetitive command-line configuration.

---

## Help

```bash
feroxbuster --help
```

Displays available command-line options.

---

## Version

```bash
feroxbuster --version
```

Displays the installed version.

---

## Update

```bash
feroxbuster --update
```

Attempts to update Feroxbuster to the latest release.

---

## Configuration File

Feroxbuster supports a TOML configuration file.

Typical configuration file:

```text
ferox-config.toml
```

Example configuration:

```toml
threads = 30
depth = 2
timeout = 10
quiet = true
```

Configuration options should be checked against the installed release.

### Configuration Priority

```text
Built-in Defaults
       |
       v
Configuration File
       |
       v
Command-Line Arguments
       |
       v
Final Configuration
```

Command-line arguments override values defined by built-in defaults or the configuration file.

### Best Practices

- Keep configuration files organized.
- Verify option names against the current documentation.
- Avoid storing secrets in shared configuration files.
- Use command-line overrides when a specific assessment requires different settings.

---

# 16. Common Errors and Troubleshooting

| Error / Symptom | Possible Cause | Recommended Check |
|---|---|---|
| Connection refused | Target service is unavailable | Verify target and port. |
| Connection timeout | Network delay or filtering | Check connectivity and timeout. |
| DNS resolution failure | Incorrect hostname or DNS issue | Verify DNS resolution. |
| TLS certificate error | Untrusted or invalid certificate | Inspect certificate configuration. |
| Invalid URL | Incorrect URL format | Verify scheme and hostname. |
| Wordlist not found | Incorrect file path | Verify wordlist location. |
| Permission denied | Insufficient file permissions | Check file access. |
| Too many errors | Server or network instability | Consider `--auto-tune`. |
| Unexpected 200 responses | Wildcard or soft-404 behavior | Investigate response filtering. |
| Excessive scan duration | Large wordlist or deep recursion | Adjust wordlist and depth. |
| Module or option unavailable | Version difference | Check `--help` and installed version. |

---

## Troubleshooting Workflow

```text
Scan Problem
    |
    v
Verify Target URL
    |
    v
Check Connectivity
    |
    v
Verify Wordlist
    |
    v
Inspect HTTP Responses
    |
    v
Review Filtering Options
    |
    v
Check Recursion Settings
    |
    v
Review Logs
    |
    v
Adjust Configuration
```

---

## Useful Diagnostic Commands

Check version:

```bash
feroxbuster --version
```

Display help:

```bash
feroxbuster --help
```

Enable verbose output:

```bash
feroxbuster -u http://127.0.0.1:8080 -vv
```

Save debug logs:

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    --debug-log debug.log
```

---

# 17. Best Practices

### 17.1 Define the Scope

- Verify target URLs.
- Establish authorized assessment boundaries.
- Exclude out-of-scope resources.
- Avoid unintended external scanning.

### 17.2 Choose Appropriate Wordlists

- Start with common wordlists.
- Select technology-specific wordlists.
- Avoid unnecessary duplicate entries.
- Consider wordlist size and scan duration.

### 17.3 Control Scan Performance

- Use moderate thread counts.
- Configure request rate limits.
- Monitor server responses.
- Use automatic tuning when appropriate.

### 17.4 Configure Recursion Carefully

- Start with the default recursion depth.
- Increase depth when necessary.
- Avoid unlimited recursion without justification.
- Monitor recursive scan growth.

### 17.5 Analyze HTTP Responses

- Review status codes.
- Compare response sizes.
- Investigate wildcard responses.
- Validate discovered endpoints.

### 17.6 Protect Sensitive Information

- Protect authentication tokens.
- Secure cookies and session values.
- Store reports appropriately.
- Avoid exposing sensitive application data.

### 17.7 Preserve Assessment Results

- Save output files.
- Use JSON for structured processing.
- Keep useful debug logs.
- Document relevant findings.

---

# 18. One-Liners Cheat Sheet

Basic scan:

```bash
feroxbuster -u http://127.0.0.1:8080
```

Custom wordlist:

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt
```

Multiple extensions:

```bash
feroxbuster -u http://127.0.0.1:8080 -x php,html,txt
```

Disable recursion:

```bash
feroxbuster -u http://127.0.0.1:8080 -n
```

Set recursion depth:

```bash
feroxbuster -u http://127.0.0.1:8080 -d 2
```

Set threads:

```bash
feroxbuster -u http://127.0.0.1:8080 -t 30
```

Rate limit:

```bash
feroxbuster -u http://127.0.0.1:8080 --rate-limit 50
```

Include status codes:

```bash
feroxbuster -u http://127.0.0.1:8080 -s 200 301 302
```

Exclude status codes:

```bash
feroxbuster -u http://127.0.0.1:8080 -C 404
```

Filter response size:

```bash
feroxbuster -u http://127.0.0.1:8080 -S 1234
```

Filter word count:

```bash
feroxbuster -u http://127.0.0.1:8080 -W 50
```

Filter line count:

```bash
feroxbuster -u http://127.0.0.1:8080 -N 25
```

Filter using regex:

```bash
feroxbuster -u http://127.0.0.1:8080 -X "Access Denied"
```

Authenticated request:

```bash
feroxbuster -u http://127.0.0.1:8080 -H "Authorization: Bearer <TOKEN>"
```

Cookie-based request:

```bash
feroxbuster -u http://127.0.0.1:8080 -b "session=<VALUE>"
```

Proxy:

```bash
feroxbuster -u http://127.0.0.1:8080 --proxy http://127.0.0.1:8081
```

Burp Suite:

```bash
feroxbuster -u http://127.0.0.1:8080 --burp
```

JSON output:

```bash
feroxbuster -u http://127.0.0.1:8080 --json -o results.json
```

Resume scan:

```bash
feroxbuster --resume-from ferox-state.state
```

Automatic tuning:

```bash
feroxbuster -u http://127.0.0.1:8080 --auto-tune
```

---

# 19. Quick Option Reference

| Option | Function |
|---|---|
| `-u` | Target URL |
| `--stdin` | Read URLs from STDIN |
| `-w` | Wordlist |
| `-x` | File extensions |
| `-m` | HTTP methods |
| `-H` | HTTP headers |
| `-b` | Cookies |
| `-Q` | Query parameters |
| `-a` | User-Agent |
| `-A` | Random User-Agent |
| `-d` | Recursion depth |
| `-n` | Disable recursion |
| `-t` | Thread count |
| `-L` | Concurrent scan limit |
| `-s` | Include status codes |
| `-C` | Exclude status codes |
| `-S` | Filter response sizes |
| `-W` | Filter word counts |
| `-N` | Filter line counts |
| `-X` | Filter using regex |
| `-D` | Disable wildcard auto-filtering |
| `-p` | Proxy |
| `-P` | Replay proxy |
| `-k` | Disable TLS validation |
| `-T` | Request timeout |
| `-r` | Follow redirects |
| `-o` | Output file |
| `-v` | Verbosity |
| `-q` | Quiet output |
| `-E` | Collect extensions |
| `-B` | Collect backup extensions |
| `-g` | Collect words |
| `-I` | Ignore collected extensions |
| `-U` | Update |

---

# 20. Notes and References

## Important Notes

- Feroxbuster is designed for web content discovery and forced browsing.
- Recursive scanning is a core feature of the tool.
- Wordlist quality affects discovery results.
- Filtering can reduce false positives but may also hide valid resources.
- HTTP status codes must be interpreted in application context.
- More threads do not always improve scan performance.
- Authentication data must be protected.
- Always use Feroxbuster against systems you own or are explicitly authorized to assess.
- CLI options and default values can change between releases.

## Official References

- [Feroxbuster GitHub Repository](https://github.com/epi052/feroxbuster)
- [Official Feroxbuster Documentation](https://epi052.github.io/feroxbuster-docs/overview/)
- [Command Line Interface](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Configuration File](https://epi052.github.io/feroxbuster-docs/configuration/ferox-config-toml/)
- [Feroxbuster Examples](https://epi052.github.io/feroxbuster-docs/examples/)
- [SecLists Wordlists](https://github.com/danielmiessler/SecLists)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Improve
</p>
