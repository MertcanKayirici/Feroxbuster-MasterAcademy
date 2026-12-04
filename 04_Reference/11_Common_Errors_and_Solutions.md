
# Feroxbuster Common Errors and Solutions

## 1. Introduction

This reference covers common errors and unexpected behaviors encountered when using Feroxbuster.

It provides practical troubleshooting steps for:

- Installation and execution problems
- Network and connection errors
- HTTP response issues
- Wordlist and file errors
- Authentication problems
- Filtering and recursion behavior
- Configuration and output problems
- Performance and resource limitations

The examples use localhost or authorized lab environments.

---

## 2. Installation and Execution Errors

### 2.1 `command not found`

**Possible error:**

```text
feroxbuster: command not found
```

**Cause:**

Feroxbuster is not installed, or its executable directory is not included in the system's `PATH`.

**Solutions:**

Check whether the executable is available:

```bash
which feroxbuster
```

Check the version:

```bash
feroxbuster --version
```

If installed manually, verify the executable location and add its directory to `PATH` if necessary.

### 2.2 Permission Denied

**Possible error:**

```text
Permission denied
```

**Cause:**

The current user does not have permission to execute the binary or access a required file.

**Solutions:**

Check executable permissions:

```bash
ls -l "$(which feroxbuster)"
```

Make a manually installed binary executable:

```bash
chmod +x feroxbuster
```

Check permissions on the configured wordlist and output directory.

Avoid running Feroxbuster with elevated privileges unless there is a specific operational requirement.

### 2.3 Unsupported or Invalid Command-Line Argument

**Possible error:**

```text
error: unexpected argument
```

**Cause:**

The supplied option may be misspelled, unsupported by the installed version, or used with an incorrect value.

**Solutions:**

Display the available options:

```bash
feroxbuster --help
```

Check the installed version:

```bash
feroxbuster --version
```

Compare the command with the documentation for that version.

---

## 3. Wordlist and File Errors

### 3.1 Wordlist Does Not Exist

**Possible error:**

```text
No such file or directory
```

**Cause:**

The wordlist path is incorrect or the file is unavailable.

**Solutions:**

Check the file:

```bash
ls -l /usr/share/seclists/Discovery/Web-Content/common.txt
```

Search for the wordlist:

```bash
find /usr/share -iname "common.txt" 2>/dev/null
```

Specify the correct path:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt
```

### 3.2 Permission Denied When Reading a Wordlist

**Cause:**

The current user cannot read the selected wordlist.

**Solution:**

Inspect its permissions:

```bash
ls -l /path/to/wordlist.txt
```

Use a readable file or correct its permissions according to your system's security requirements.

### 3.3 Empty Wordlist

**Symptom:**

The scan finishes without making meaningful discovery attempts.

**Possible causes:**

- The wordlist is empty.
- The file contains only blank lines.
- The selected wordlist is unsuitable for the target.

**Solutions:**

Check the line count:

```bash
wc -l /path/to/wordlist.txt
```

Inspect its contents:

```bash
head -n 20 /path/to/wordlist.txt
```

Choose a wordlist appropriate for the application and testing scope.

---

## 4. Network and Connection Errors

### 4.1 Connection Refused

**Possible error:**

```text
Connection refused
```

**Cause:**

The target is not accepting connections on the specified port.

**Solutions:**

Check whether the local application is running:

```bash
curl -I http://127.0.0.1:8000
```

Check listening ports:

```bash
ss -lntp
```

Verify the hostname, port, and protocol.

### 4.2 Connection Timeout

**Symptom:**

Requests take too long and eventually fail.

**Possible causes:**

- The target is slow or unavailable.
- Network connectivity is unstable.
- A firewall is dropping requests.
- The configured timeout is too short.

**Solutions:**

Test connectivity:

```bash
curl -I --max-time 10 http://127.0.0.1:8000
```

Increase the request timeout:

```bash
feroxbuster -u http://127.0.0.1:8000 -T 15
```

Reducing concurrency may also help:

```bash
feroxbuster -u http://127.0.0.1:8000 -t 10
```

### 4.3 DNS Resolution Failure

**Possible error:**

```text
Name or service not known
```

**Cause:**

The hostname cannot be resolved.

**Solutions:**

Check DNS resolution:

```bash
nslookup example.test
```

Test the hostname:

```bash
ping example.test
```

For a local lab, verify the hostname mapping in the system's hosts file.

### 4.4 TLS Certificate Error

**Symptom:**

The HTTPS connection fails because certificate validation cannot be completed.

**Possible causes:**

- The certificate is self-signed.
- The certificate is expired.
- The certificate hostname does not match the target.
- The certificate authority is not trusted.

**Solutions:**

Inspect the certificate:

```bash
openssl s_client -connect 127.0.0.1:443 \
  -servername localhost
```

For an authorized lab using an untrusted certificate, Feroxbuster supports:

```bash
feroxbuster -u https://127.0.0.1 -k
```

The `-k` option disables TLS certificate verification.

Do not use this option as a default for production environments.

---

## 5. HTTP Response Problems

### 5.1 Too Many 404 Responses

**Symptom:**

The output contains many `404 Not Found` responses.

**Possible causes:**

- The requested resources do not exist.
- The wordlist is unsuitable.
- The application returns different responses for nonexistent resources.
- The target uses custom routing behavior.

**Solutions:**

Inspect a known nonexistent path:

```bash
curl -i http://127.0.0.1:8000/this-path-should-not-exist
```

Compare the response with a known existing resource.

Review status-code and response-size filtering settings.

### 5.2 Soft 404 Responses

**Symptom:**

Nonexistent paths return `200 OK` instead of `404 Not Found`.

**Cause:**

Some applications return a normal HTTP status code while displaying an error page.

This is commonly known as a soft 404.

**Solutions:**

Compare response characteristics:

```bash
curl -s http://127.0.0.1:8000/nonexistent-one | wc -c
curl -s http://127.0.0.1:8000/nonexistent-two | wc -c
```

Use response-size filtering where appropriate:

```bash
feroxbuster -u http://127.0.0.1:8000 -S 1234
```

The value above is only an example. Determine the actual unwanted response size before applying the filter.

### 5.3 Unexpected Redirects

**Symptom:**

The scan reports redirects or appears to discover unexpected destination URLs.

**Possible causes:**

- The application redirects unauthenticated users.
- The server redirects HTTP requests to HTTPS.
- A trailing-slash rule changes the requested URL.
- Redirect following is enabled.

**Solutions:**

Inspect the response without following redirects:

```bash
curl -i http://127.0.0.1:8000/admin
```

Check the `Location` header.

If appropriate, disable redirect following:

```bash
feroxbuster -u http://127.0.0.1:8000 --no-recursion
```

Note: `--no-recursion` disables recursive scanning; it does not disable HTTP redirect following.

Use the appropriate redirect option for your installed version.

### 5.4 Unexpected HTTP Status Codes

**Symptom:**

Expected resources are missing from the output.

**Possible cause:**

The configured status-code filters exclude responses that you wanted to inspect.

**Solutions:**

Review the status-code options:

```bash
feroxbuster --help
```

For example, include selected status codes:

```bash
feroxbuster -u http://127.0.0.1:8000 -s 200,301,302,403
```

Remember:

- `-s` specifies status codes to include.
- `-C` specifies status codes to exclude.
- These options are mutually exclusive.

---

## 6. Authentication and Header Errors

### 6.1 HTTP 401 Unauthorized

**Cause:**

The server requires authentication, but the request does not contain valid credentials.

**Solutions:**

Inspect the authentication requirement:

```bash
curl -i http://127.0.0.1:8000/private
```

For an authorized lab, provide the required header:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -H "Authorization: Bearer LAB_TOKEN"
```

### 6.2 HTTP 403 Forbidden

**Cause:**

The server understands the request but refuses access.

Possible explanations include:

- Missing permissions
- Authentication restrictions
- Application access-control rules
- Server-side security policies

A `403` response does not necessarily mean that a resource does not exist.

**Solution:**

Inspect the response and verify the permissions associated with the authorized test account.

Do not assume that changing headers will legitimately grant access.

### 6.3 Session Cookie Not Accepted

**Symptom:**

The application redirects to a login page or returns an authentication error.

**Cause:**

The session cookie may be missing, expired, or invalid.

**Solution:**

Use a valid session cookie from your authorized test session:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -H "Cookie: session=LAB_SESSION"
```

Check that the application accepts the same cookie with a direct request:

```bash
curl -i \
  -H "Cookie: session=LAB_SESSION" \
  http://127.0.0.1:8000/private
```

Never publish real session tokens in logs or repositories.

---

## 7. Filtering and Recursion Problems

### 7.1 Too Many Results

**Possible causes:**

- The target returns similar responses for nonexistent paths.
- Wildcard behavior is present.
- The selected wordlist is too broad.
- Filters are not configured appropriately.

**Solutions:**

Inspect representative responses and identify stable differences.

Apply an appropriate filter:

```bash
feroxbuster -u http://127.0.0.1:8000 -S 1234
```

Use similarity filtering when a suitable reference URL is available:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  --filter-similar-to http://127.0.0.1:8000/nonexistent
```

Do not apply arbitrary filters without validating their effect.

### 7.2 No Results Found

**Possible causes:**

- Incorrect target URL
- Wrong wordlist
- Overly restrictive filters
- Authentication requirements
- Application-specific routing
- Incorrect extensions

**Troubleshooting steps:**

1. Verify that the target responds.
2. Check the wordlist path.
3. Test a known resource manually.
4. Review status-code filters.
5. Review size, word-count, and line-count filters.
6. Confirm authentication requirements.
7. Try a smaller, relevant wordlist.

### 7.3 Recursion Does Not Continue

**Possible causes:**

- Recursive scanning is disabled.
- The maximum depth has been reached.
- No directories have been discovered.
- Filtering removes responses that would otherwise trigger recursion.

**Solutions:**

Check recursion-related options:

```bash
feroxbuster --help
```

Set a recursion depth:

```bash
feroxbuster -u http://127.0.0.1:8000 -d 3
```

Use force recursion only when necessary:

```bash
feroxbuster -u http://127.0.0.1:8000 --force-recursion
```

### 7.4 Scan Stops Unexpectedly

**Possible causes:**

- Automatic bail behavior
- Request errors
- Time limits
- Resource exhaustion
- External interruption

**Solutions:**

Review the terminal output and debug log.

Check whether `--auto-bail` is enabled.

Review the configured time limit and resource usage.

Do not immediately increase concurrency; first identify the reason for the interruption.

---

## 8. Proxy and Output Errors

### 8.1 Proxy Connection Failure

**Symptom:**

Feroxbuster cannot connect to the configured proxy.

**Possible causes:**

- Proxy application is not running.
- Incorrect proxy address or port.
- Proxy listener is bound to another interface.
- Firewall restrictions.

**Solutions:**

Check the local listener:

```bash
ss -lntp | grep 8080
```

Test the proxy:

```bash
curl -x http://127.0.0.1:8080 \
  -I http://127.0.0.1:8000
```

Verify the proxy address in the Feroxbuster command or configuration file.

### 8.2 Output File Cannot Be Created

**Possible error:**

```text
Permission denied
```

**Cause:**

The current user cannot write to the selected output directory.

**Solutions:**

Check directory permissions:

```bash
ls -ld ./results
```

Create a writable directory:

```bash
mkdir -p ./results
```

Specify an output file:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -o ./results/scan.txt
```

### 8.3 JSON Output Is Not Validated as Expected

**Symptom:**

A JSON parser reports an error when reading the output file as one JSON document.

**Cause:**

Feroxbuster's `--json` output is newline-delimited JSON (NDJSON), not a single JSON array.

**Solution:**

Parse each line independently:

```python
import json

with open("results.json", "r", encoding="utf-8") as file:
    for line in file:
        if line.strip():
            record = json.loads(line)
            print(record)
```

Do not assume the entire file is one JSON object or array.

### 8.4 Resume File Not Accepted

**Symptom:**

Feroxbuster cannot resume from the specified file.

**Cause:**

The supplied file is not a compatible Feroxbuster state file.

**Solution:**

Use the state file generated by Feroxbuster with the appropriate resume option:

```bash
feroxbuster --resume-from ./ferox-config.state
```

The example filename is illustrative. Use the actual state-file path generated by your installation.

An ordinary text or JSON results file is not a substitute for a state file.

---

## 9. Performance Problems

### 9.1 Scan Is Too Slow

**Possible causes:**

- High network latency
- Low thread count
- Strict rate limits
- Slow target responses
- Large wordlists
- Frequent request timeouts

**Solutions:**

Review the thread count:

```bash
feroxbuster -u http://127.0.0.1:8000 -t 20
```

Review the rate limit:

```bash
feroxbuster -u http://127.0.0.1:8000 --rate-limit 50
```

Choose values appropriate for the target and testing authorization.

### 9.2 Target Becomes Unresponsive

**Possible cause:**

The request rate or concurrent workload exceeds what the lab application can handle.

**Solutions:**

Reduce concurrency:

```bash
feroxbuster -u http://127.0.0.1:8000 -t 5 -L 1
```

Use a conservative rate limit:

```bash
feroxbuster -u http://127.0.0.1:8000 --rate-limit 10
```

Consider automatic tuning:

```bash
feroxbuster -u http://127.0.0.1:8000 --auto-tune
```

Monitor the target's resource usage and response times.

### 9.3 High Memory Usage

**Possible causes:**

- Large wordlists
- Many concurrent scans
- Large response bodies
- Excessive result collection

**Solutions:**

- Reduce thread count.
- Reduce concurrent directory scans.
- Use a smaller, targeted wordlist.
- Review response-size limits.
- Avoid enabling unnecessary collection features.

---

## 10. Diagnostic Commands

Use these commands to investigate common problems.

| Command | Purpose |
|---|---|
| `feroxbuster --version` | Check installed version |
| `feroxbuster --help` | Review supported options |
| `which feroxbuster` | Locate executable |
| `curl -I URL` | Inspect HTTP response headers |
| `curl -i URL` | Inspect response headers and body |
| `ss -lntp` | Inspect listening TCP ports |
| `nslookup HOST` | Test DNS resolution |
| `ls -l FILE` | Inspect file permissions |
| `wc -l WORDLIST` | Count wordlist lines |
| `openssl s_client` | Inspect TLS connection |

### Debug Logging

Use the debug log option to collect additional diagnostic information:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  --debug-log ./feroxbuster-debug.log
```

Review the generated log:

```bash
less ./feroxbuster-debug.log
```

Debug logs may contain sensitive request information. Review them before sharing.

---

## 11. Troubleshooting Workflow

When a scan does not behave as expected, follow a structured process.

### Step 1 — Verify the Installation

```bash
feroxbuster --version
```

### Step 2 — Verify Target Connectivity

```bash
curl -I http://127.0.0.1:8000
```

### Step 3 — Verify the Wordlist

```bash
ls -l /usr/share/seclists/Discovery/Web-Content/common.txt
```

### Step 4 — Run a Minimal Scan

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w /usr/share/seclists/Discovery/Web-Content/common.txt
```

### Step 5 — Review Filters and Authentication

Check whether the target requires authentication or returns unusual HTTP responses.

### Step 6 — Review Logs and Configuration

Inspect debug output and the active configuration files.

### Step 7 — Change One Variable at a Time

Avoid changing multiple options simultaneously. Isolate the cause before modifying the scan.

---

## 12. Best Practices

- Verify connectivity before starting a large scan.
- Use a relevant wordlist.
- Validate filtering assumptions with direct HTTP requests.
- Keep concurrency appropriate for the target.
- Use debug logs when diagnosing unexpected behavior.
- Check the installed version before following older tutorials.
- Protect authentication credentials and session cookies.
- Do not treat every `403` or `404` as proof that a resource is absent.
- Keep testing within authorized scope.
- Change one configuration variable at a time during troubleshooting.

---

## 13. Official References

- [Feroxbuster Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Command-Line Reference](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Configuration File Reference](https://epi052.github.io/feroxbuster-docs/configuration/ferox-config-toml/)
- [Feroxbuster GitHub Repository](https://github.com/epi052/feroxbuster)
- [HTTP Semantics — RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)

---

## 14. Key Takeaways

- Most Feroxbuster errors can be investigated by checking installation, connectivity, wordlists, and configuration.
- HTTP status codes must be interpreted in the context of the application.
- Soft 404 responses and wildcard behavior can affect discovery results.
- Authentication, proxy, and TLS settings can change scan behavior.
- NDJSON output must be parsed line by line.
- State files and result files serve different purposes.
- Structured troubleshooting is more effective than randomly changing options.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
