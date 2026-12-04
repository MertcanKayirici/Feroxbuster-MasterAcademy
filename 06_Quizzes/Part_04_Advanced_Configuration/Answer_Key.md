
# Part 04 — Advanced Configuration Answer Key

This document contains the correct answers and explanations for the Part 04 Advanced Configuration Quiz.

**Total Questions:** 20  
**Passing Score:** 14/20 (70%)

---

## Answer Key

| Question | Correct Answer | Topic |
|---|---|---|
| Q1 | B | Custom HTTP Headers |
| Q2 | C | Cookie-Based Authentication |
| Q3 | A | Authenticated Discovery |
| Q4 | A | Proxy Configuration |
| Q5 | B | TLS Certificate Verification |
| Q6 | C | Request Timeout |
| Q7 | B | Response Size Limit |
| Q8 | B | Redirect Handling |
| Q9 | A | Request Templates |
| Q10 | C | JSON Output Format |
| Q11 | B | JSON Output Destination |
| Q12 | A | Quiet Mode |
| Q13 | B | Silent Mode |
| Q14 | B | TOML Configuration |
| Q15 | B | Configuration Precedence |
| Q16 | A | Diagnostic Logging |
| Q17 | B | Verbosity |
| Q18 | C | Sensitive Authentication Data |
| Q19 | A | Combined Advanced Options |
| Q20 | A | JSON Output to File |

---

## Detailed Explanations

### Q1. Custom HTTP Headers

**Correct Answer: B) `-H`**

The `-H` option adds custom HTTP headers to requests.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 -H "X-Lab-Token: academy-demo"
```

This is useful when a web application requires specific headers for access or request handling.

### Q2. Cookie-Based Authentication

**Correct Answer: C) `-b`**

The `-b` option supplies cookies with HTTP requests.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 -b "LABSESSID=academy-demo"
```

Cookies can be used to access resources that require an authenticated session.

### Q3. Authenticated Discovery

**Correct Answer: A**

```bash
feroxbuster -u http://127.0.0.1:8002 -H "X-Lab-Token: academy-demo"
```

The `-H` option supplies the required custom header. The other options do not represent the correct way to add this header.

### Q4. Proxy Configuration

**Correct Answer: A) `--proxy`**

The `--proxy` option specifies a proxy URL.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 --proxy http://127.0.0.1:8080
```

A proxy can help route traffic through an interception tool during authorized testing.

### Q5. TLS Certificate Verification

**Correct Answer: B) Disables TLS certificate verification**

The `--insecure` option allows connections when the server's TLS certificate cannot be verified.

Example:

```bash
feroxbuster -u https://127.0.0.1:8443 --insecure
```

It does not disable HTTPS encryption. It disables certificate verification, which can expose the connection to interception risks. Use it only when appropriate, such as controlled testing with a self-signed certificate.

### Q6. Request Timeout

**Correct Answer: C) `-T`**

The `-T` option controls the request timeout.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 -T 10
```

The timeout determines how long Feroxbuster waits for a request before treating it as timed out. The default is 7 seconds.

### Q7. Response Size Limit

**Correct Answer: B) Limits the response body size Feroxbuster processes**

The `--response-size-limit` option limits the size of response bodies.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 --response-size-limit 500000
```

This can help prevent excessively large responses from consuming unnecessary resources. The default limit is 4 MB.

### Q8. Redirect Handling

**Correct Answer: B) `-r`**

The `-r` option enables redirect following.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 -r
```

This allows Feroxbuster to follow HTTP redirects instead of simply reporting the redirect response.

### Q9. Request Templates

**Correct Answer: A) `--request-file`**

The `--request-file` option allows a request template to be loaded from a file.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 --request-file request.txt
```

This is useful when a scan requires a customized HTTP request structure.

### Q10. JSON Output

**Correct Answer: C) Newline-delimited JSON (NDJSON)**

Feroxbuster's JSON output uses NDJSON, where each JSON object is written on a separate line.

This format is useful for processing results with scripts, log processors, and other automation tools.

### Q11. JSON Output Destination

**Correct Answer: B**

JSON mode requires an output destination, such as `--output` and/or `--debug-log`.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 --json --output results.json
```

The resulting file contains newline-delimited JSON records rather than one JSON array.

### Q12. Quiet Mode

**Correct Answer: A) Hides the banner and progress output**

The `-q` / `--quiet` option reduces terminal output by hiding the banner and progress information.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 --quiet
```

Quiet mode is useful when you want less terminal noise.

### Q13. Silent Mode

**Correct Answer: B**

`--silent` and `--quiet` have different purposes:

- `--quiet`: Hides banner and progress output.
- `--silent`: Produces URL-only output in normal output mode.

Do not treat these options as interchangeable.

### Q14. Configuration Files

**Correct Answer: B) Feroxbuster supports TOML configuration files**

Feroxbuster supports TOML configuration files for storing reusable scan settings.

This allows frequently used options to be configured without entering every setting manually for each scan.

### Q15. Configuration Precedence

**Correct Answer: B) The command-line value**

When an option is defined both in the TOML configuration file and on the command line, the command-line value takes precedence.

This allows individual scans to override reusable configuration settings.

### Q16. Diagnostic Logging

**Correct Answer: A) `--debug-log`**

The `--debug-log` option specifies a file for debug logging.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 --debug-log debug.log
```

Debug logs can help investigate unexpected behavior and troubleshoot scan problems.

### Q17. Verbosity

**Correct Answer: B) `-v`**

The `-v` option controls the verbosity level.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 -v
```

Increasing verbosity provides additional information about Feroxbuster's operation.

### Q18. Sensitive Authentication Data

**Correct Answer: C**

Authentication cookies and tokens are sensitive credentials.

They should not be published in public repositories, screenshots, shared logs, or other exposed locations.

Use private configuration and credential-handling practices when working with authenticated scans.

### Q19. Combining Advanced Options

**Correct Answer: A**

```bash
feroxbuster -u https://127.0.0.1:8443 --insecure -H "X-Lab-Token: academy-demo" -r
```

This command combines three options:

- `--insecure`: Disables TLS certificate verification.
- `-H`: Adds a custom HTTP header.
- `-r`: Follows HTTP redirects.

The command is appropriate for a controlled HTTPS lab using a self-signed certificate.

### Q20. Practical Configuration

**Correct Answer: A**

```bash
feroxbuster -u http://127.0.0.1:8000 --json --output results.json
```

The `--json` option enables NDJSON output, while `--output` specifies the destination file.

This combination is useful when scan results need to be processed programmatically.

---

## Scoring Guide

| Correct Answers | Result |
|---|---|
| 18–20 | Excellent |
| 16–17 | Very Good |
| 14–15 | Passed |
| 10–13 | Needs Improvement |
| 0–9 | Review Required |

**Passing Score: 14/20 (70%)**

## Recommended Review Topics

If you scored below 14, revisit:

- Custom headers and cookie authentication
- Proxy configuration and TLS verification
- Request timeout and response size limits
- Redirect handling and request templates
- JSON/NDJSON output
- Quiet versus silent output
- TOML configuration and command-line precedence
- Debug logging and sensitive credential handling

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
