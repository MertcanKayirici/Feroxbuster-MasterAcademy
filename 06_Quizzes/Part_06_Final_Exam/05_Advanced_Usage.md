
# Final Exam — Section 05: Advanced Usage

This section evaluates your ability to configure Feroxbuster for advanced scenarios, including authentication, proxies, TLS settings, request handling, output formats, configuration files, and diagnostic logging.

## Exam Information

- **Exam:** Feroxbuster Master Academy — Final Exam
- **Section:** 05 — Advanced Usage
- **Questions:** 10
- **Question Type:** Multiple Choice
- **Difficulty:** Advanced

---

## Questions

### Q1. Custom HTTP Headers

You are testing an application that requires a custom authentication header.

Which option allows you to add that header to requests?

A) `-b`

B) `-H`

C) `-C`

D) `-S`

### Q2. Cookie Authentication

An application requires a valid session cookie to access protected directories.

Which command correctly supplies the cookie?

A) `feroxbuster -u http://127.0.0.1:8000 -b "LABSESSID=academy-demo"`

B) `feroxbuster -u http://127.0.0.1:8000 -H "LABSESSID=academy-demo"`

C) `feroxbuster -u http://127.0.0.1:8000 -C "LABSESSID=academy-demo"`

D) `feroxbuster -u http://127.0.0.1:8000 -S "LABSESSID=academy-demo"`

### Q3. Proxy Configuration

You want to route Feroxbuster traffic through an HTTP proxy running locally on port 8080.

Which command is correct?

A) `feroxbuster -u http://127.0.0.1:8000 --proxy http://127.0.0.1:8080`

B) `feroxbuster -u http://127.0.0.1:8000 --gateway 127.0.0.1:8080`

C) `feroxbuster -u http://127.0.0.1:8000 --route 127.0.0.1:8080`

D) `feroxbuster -u http://127.0.0.1:8000 --forward 127.0.0.1:8080`

### Q4. Self-Signed TLS Certificates

You are scanning a controlled HTTPS lab that uses a self-signed certificate.

Which option allows Feroxbuster to proceed without verifying the server's TLS certificate?

A) `--no-https`

B) `--insecure`

C) `--disable-encryption`

D) `--ignore-redirects`

### Q5. Request Timeout

A web application responds slowly. You want to increase the request timeout to 15 seconds.

Which command is correct?

A) `feroxbuster -u http://127.0.0.1:8000 --delay 15`

B) `feroxbuster -u http://127.0.0.1:8000 -T 15`

C) `feroxbuster -u http://127.0.0.1:8000 -d 15`

D) `feroxbuster -u http://127.0.0.1:8000 -t 15`

### Q6. Response Size Limit

You want to configure the maximum response body size Feroxbuster processes.

Which option should you use?

A) `--response-size-limit`

B) `--max-output-size`

C) `--body-filter`

D) `--request-size-limit`

### Q7. Request Templates

You have a customized HTTP request stored in `request.txt`. Which option allows Feroxbuster to use this request template?

A) `--request-file request.txt`

B) `--load-template request.txt`

C) `--http-template request.txt`

D) `--custom-request request.txt`

### Q8. JSON Output

You need structured scan results for a Python script. Which statement about Feroxbuster's JSON output is correct?

A) It produces a single JSON array by default.

B) It produces newline-delimited JSON (NDJSON).

C) It produces XML with JSON-compatible fields.

D) It only produces a terminal progress display.

### Q9. Configuration Precedence

A TOML configuration file defines a thread count of 20. You run Feroxbuster with `-t 5` on the command line.

Which value takes precedence?

A) 20, because configuration files always override command-line options.

B) 5, because command-line options override configuration values.

C) The default thread count.

D) Both values are applied simultaneously.

### Q10. Diagnostic Logging

You are troubleshooting unexpected behavior during an authorized scan and want to save debug information to a file.

Which option should you use?

A) `--debug-log`

B) `--error-output`

C) `--trace-file`

D) `--diagnostic-mode`

---

## Section Completion Checklist

- [ ] I answered all 10 questions.
- [ ] I understand custom headers and cookie authentication.
- [ ] I can configure an HTTP proxy.
- [ ] I understand TLS certificate verification.
- [ ] I know how to configure request timeouts and response size limits.
- [ ] I understand request templates.
- [ ] I can use NDJSON output for automated processing.
- [ ] I understand configuration precedence.
- [ ] I know how to enable diagnostic logging.

## Review Guidance

Review the following topics before continuing:

- Custom HTTP headers (`-H`)
- Cookie authentication (`-b`)
- Proxy configuration (`--proxy`)
- TLS certificate verification (`--insecure`)
- Request timeout (`-T`)
- Response size limit (`--response-size-limit`)
- Request templates (`--request-file`)
- JSON/NDJSON output
- TOML configuration and CLI precedence
- Diagnostic logging (`--debug-log`)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
