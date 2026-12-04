
# Part 04 — Advanced Configuration Quiz

Test your understanding of Feroxbuster's advanced configuration options, authentication, proxy settings, request handling, output formats, and diagnostics.

## Quiz Information

- **Part:** 04 — Advanced Configuration
- **Questions:** 20
- **Passing Score:** 14/20 (70%)
- **Question Type:** Multiple Choice
- **Difficulty:** Advanced

---

## Questions

### Q1. Custom HTTP Headers

Which option allows you to add a custom HTTP header to every request?

A) `-b`

B) `-H`

C) `-C`

D) `-X`

### Q2. Cookie-Based Authentication

Which option is used to send cookies with requests?

A) `--cookie`

B) `--session`

C) `-b`

D) `-a`

### Q3. Authenticated Discovery

A directory requires the following header:

```http
X-Lab-Token: academy-demo
```

Which command correctly supplies this header?

A) `feroxbuster -u http://127.0.0.1:8002 -H "X-Lab-Token: academy-demo"`

B) `feroxbuster -u http://127.0.0.1:8002 -b "X-Lab-Token: academy-demo"`

C) `feroxbuster -u http://127.0.0.1:8002 -C "X-Lab-Token: academy-demo"`

D) `feroxbuster -u http://127.0.0.1:8002 -x "X-Lab-Token: academy-demo"`

### Q4. Proxy Configuration

Which option specifies an HTTP proxy for Feroxbuster?

A) `--proxy`

B) `--route`

C) `--forward`

D) `--gateway`

### Q5. TLS Certificate Verification

What does the `--insecure` option do?

A) Disables HTTPS encryption

B) Disables TLS certificate verification

C) Forces HTTP instead of HTTPS

D) Encrypts HTTP requests

### Q6. Request Timeout

Which option controls the maximum time Feroxbuster waits for an individual request?

A) `--delay`

B) `--wait`

C) `-T`

D) `--duration`

### Q7. Response Size Limit

What is the purpose of `--response-size-limit`?

A) Limits the number of requests

B) Limits the response body size Feroxbuster processes

C) Limits the number of discovered directories

D) Limits the output file size

### Q8. Redirect Handling

Which option tells Feroxbuster to follow HTTP redirects?

A) `--follow`

B) `-r`

C) `--redirect-only`

D) `-R`

### Q9. Request Templates

Which option allows Feroxbuster to use a request template from a file?

A) `--request-file`

B) `--template`

C) `--request-template`

D) `--load-request`

### Q10. JSON Output

What format does Feroxbuster produce when JSON output mode is enabled?

A) A single JSON array

B) XML

C) Newline-delimited JSON (NDJSON)

D) YAML

### Q11. JSON Output Destination

Which statement about JSON output is correct?

A) JSON output is automatically written to the terminal as a JSON array.

B) JSON mode requires an output destination such as `--output` and/or `--debug-log`.

C) JSON mode disables all HTTP requests.

D) JSON mode only works with HTTPS targets.

### Q12. Quiet Mode

What does `-q` / `--quiet` primarily do?

A) Hides the banner and progress output

B) Displays only JSON results

C) Disables recursive scanning

D) Disables all output

### Q13. Silent Mode

What is the main difference between `--silent` and `--quiet`?

A) They are identical.

B) `--silent` produces URL-only output, while `--quiet` hides banner and progress output.

C) `--quiet` disables HTTP requests.

D) `--silent` enables recursion.

### Q14. Configuration Files

Which statement about Feroxbuster configuration is correct?

A) Configuration can only be supplied through command-line arguments.

B) Feroxbuster supports TOML configuration files.

C) Configuration files cannot contain scan options.

D) Command-line options are always ignored when a configuration file is used.

### Q15. Configuration Precedence

If an option is defined in both the configuration file and the command line, which value takes precedence?

A) The configuration file value

B) The command-line value

C) The default value

D) The first value alphabetically

### Q16. Diagnostic Logging

Which option specifies a file for debug logging?

A) `--debug-log`

B) `--error-file`

C) `--trace-output`

D) `--log-errors`

### Q17. Verbosity

Which option controls Feroxbuster's verbosity level?

A) `--detail`

B) `-v`

C) `--verbose-level`

D) `-d`

### Q18. Sensitive Authentication Data

You need to perform an authenticated scan using a session cookie. Which practice is safest?

A) Publish the session cookie in a public GitHub repository.

B) Store the cookie in a publicly shared command history file.

C) Keep credentials private and avoid exposing them in logs, screenshots, or shared files.

D) Use the same session cookie for every target.

### Q19. Combining Advanced Options

You need to scan an HTTPS target with a self-signed certificate, send a custom header, and follow redirects. Which command is appropriate?

A) `feroxbuster -u https://127.0.0.1:8443 --insecure -H "X-Lab-Token: academy-demo" -r`

B) `feroxbuster -u https://127.0.0.1:8443 --no-tls -b "X-Lab-Token: academy-demo" -R`

C) `feroxbuster -u https://127.0.0.1:8443 --disable-https -H "X-Lab-Token: academy-demo"`

D) `feroxbuster -u https://127.0.0.1:8443 --insecure -C "X-Lab-Token: academy-demo" --no-redirect`

### Q20. Practical Configuration

You want to save scan results to a file while using JSON output mode. Which combination is appropriate?

A) `--json --output results.json`

B) `--json --no-output`

C) `--xml --output results.json`

D) `--json --disable-file`

---

## Completion Checklist

- [ ] I answered all 20 questions.
- [ ] I reviewed the questions I was unsure about.
- [ ] I checked my answers against the answer key.
- [ ] I achieved at least 14 correct answers.

## Scoring

| Correct Answers | Result |
|---|---|
| 18–20 | Excellent |
| 16–17 | Very Good |
| 14–15 | Passed |
| 10–13 | Needs Improvement |
| 0–9 | Review Required |

**Passing Score: 14/20 (70%)**

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
