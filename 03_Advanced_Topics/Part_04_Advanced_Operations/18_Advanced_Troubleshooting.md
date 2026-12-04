
# 18. Advanced Troubleshooting

## Introduction

Feroxbuster scans can produce unexpected results even when the command appears to be configured correctly.

Common problems include:

- Connection failures.
- Request timeouts.
- Unexpected HTTP status codes.
- Wildcard responses.
- Authentication failures.
- TLS certificate errors.
- Proxy connection problems.
- Excessive resource consumption.
- Missing or misleading discoveries.

Troubleshooting is not simply about changing options until a scan works.

A reliable approach requires identifying the source of the problem, collecting evidence, testing one variable at a time, and verifying the results.

This lesson introduces a systematic troubleshooting methodology for Feroxbuster.

## Learning Objectives

By the end of this lesson, you will be able to:

- Diagnose common connection and request errors.
- Investigate unexpected HTTP responses.
- Identify wildcard response behavior.
- Troubleshoot TLS and proxy problems.
- Understand the impact of timeouts and response sizes.
- Use verbosity and debug logging.
- Recognize unreliable scan results.
- Build a repeatable troubleshooting workflow.

---

## 1. A Systematic Troubleshooting Method

When a scan produces unexpected results, avoid changing several options simultaneously.

Use a structured process:

```text
1. Identify the symptom
        |
        v
2. Check the target
        |
        v
3. Verify connectivity
        |
        v
4. Inspect HTTP responses
        |
        v
5. Review Feroxbuster settings
        |
        v
6. Change one variable
        |
        v
7. Repeat the test
        |
        v
8. Verify the result
```

### Example

Suppose Feroxbuster returns connection errors.

Do not immediately increase the timeout or thread count.

First investigate:

- Is the target reachable?
- Is the target service running?
- Is the port correct?
- Does another HTTP client reach the application?
- Is a proxy involved?
- Is the server rejecting connections?

The objective is to identify the actual cause rather than hide the symptom.

---

## 2. Connection Errors

Connection errors occur when Feroxbuster cannot establish or maintain communication with the target.

### Common Causes

| Cause | Possible symptom |
|---|---|
| Target unavailable | Connection refused |
| Incorrect port | Connection failure |
| Network interruption | Connection reset |
| Firewall restrictions | Connection timeout |
| Server overload | Intermittent failures |
| Proxy unavailable | Proxy connection error |

### Step 1: Verify the Target

Check whether the application is running.

For a local HTTP service:

```bash
curl -I http://127.0.0.1:8000
```

If the service does not respond, investigate the application before troubleshooting Feroxbuster.

### Step 2: Verify the Port

On Linux:

```bash
ss -lntp
```

This displays listening TCP sockets and associated process information where available.

### Step 3: Test Feroxbuster with a Small Wordlist

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w small-wordlist.txt \
  -t 1
```

Using a small wordlist and a single thread reduces the number of variables during initial testing.

### Diagnostic Principle

If basic connectivity fails, optimizing scan settings is unlikely to solve the underlying problem.

---

## 3. Request Timeouts

A timeout occurs when a request does not complete within the configured time.

Feroxbuster provides:

```text
-T, --timeout
```

The timeout is specified in seconds.

### Example

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -T 15
```

This sets the request timeout to 15 seconds.

### Why Do Timeouts Occur?

Possible causes include:

- Slow application responses.
- Network latency.
- Server overload.
- Unstable connections.
- Proxy delays.
- Large response processing.

### Troubleshooting Strategy

1. Test the target with `curl`.
2. Compare response times.
3. Check whether timeouts affect every request or only certain paths.
4. Reduce scanning concurrency if the target is struggling.
5. Adjust the timeout only when the evidence supports doing so.

### Important Distinction

A timeout is not the same as an HTTP error response.

An HTTP 500 response means the server returned an HTTP response.

A timeout means the request did not complete within the configured time.

---

## 4. Unexpected HTTP Status Codes

Feroxbuster uses HTTP status codes to classify responses.

Sometimes the returned status code is different from what you expect.

### Common Status Codes

| Status | Meaning |
|---|---|
| 200 | OK |
| 301 | Moved Permanently |
| 302 | Found |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

### Example

Suppose a scan produces many 403 responses.

Possible explanations:

- The endpoint exists but access is restricted.
- The application uses a global access-control rule.
- A reverse proxy blocks certain requests.
- The application returns the same response for multiple paths.

A 403 response should not automatically be interpreted as proof that a directory contains useful content.

### Inspect a Specific Endpoint

```bash
curl -i http://127.0.0.1:8000/admin
```

Inspect:

- HTTP status code.
- Response headers.
- Response body.
- Redirect behavior.
- Content length.

Compare the result with a known nonexistent path.

### Filtering Consideration

Feroxbuster provides:

```text
-s, --status-codes
-C, --filter-status
```

`-s` defines the status codes to include.

`-C` defines status codes to filter out.

These are different filtering strategies.

Use the appropriate option based on the response patterns you observe.

---

## 5. Wildcard Responses and False Positives

Wildcard responses are one of the most important sources of misleading discovery results.

A server may return a similar response for paths that do not actually exist.

For example:

```text
/random-path-123       -> 200 OK
/another-random-path   -> 200 OK
/does-not-exist        -> 200 OK
```

The server may be returning a custom fallback page rather than a real resource.

### Example

A target responds with:

```text
HTTP/1.1 200 OK
Content-Length: 1250
```

For multiple nonexistent paths, the response body is nearly identical.

Feroxbuster may report these paths as discoveries unless the behavior is handled appropriately.

### Step 1: Test Random Paths

```bash
curl -i http://127.0.0.1:8000/random-path-987654
```

Then test another random path:

```bash
curl -i http://127.0.0.1:8000/another-random-path-123456
```

Compare the responses.

### Step 2: Inspect Response Similarity

Look at:

- Status codes.
- Response sizes.
- Word counts.
- Line counts.
- Response body structure.

### Step 3: Use Automatic Wildcard Filtering

Feroxbuster automatically attempts to filter wildcard responses.

The option:

```text
-D, --dont-filter
```

disables automatic wildcard filtering.

Use this option only when you intentionally need to inspect responses that would otherwise be automatically filtered.

It does not disable manually configured filters.

### Important

Automatic wildcard detection is heuristic.

It may not identify every unusual fallback response.

Always validate interesting findings manually.

---

## 6. Response Filtering Problems

Sometimes a scan appears to miss resources because filtering rules are too aggressive.

Feroxbuster supports several filtering options.

| Option | Purpose |
|---|---|
| `-S` | Filter by response size |
| `-W` | Filter by word count |
| `-N` | Filter by line count |
| `-X` | Filter by response-content regex |
| `--filter-similar-to` | Filter responses similar to a reference URL |
| `-C` | Filter out selected status codes |

### Example: Size Filtering

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -S 1250
```

This filters responses with the specified size.

### Example: Word Count Filtering

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -W 150
```

### Example: Line Count Filtering

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -N 25
```

### Example: Regex Filtering

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -X "Page Not Found"
```

### Troubleshooting Filtering Rules

If an expected endpoint is missing:

1. Review all active filters.
2. Repeat the scan without the suspected manual filter.
3. Inspect the endpoint directly with `curl`.
4. Compare its response with the filtering criteria.
5. Reintroduce only the filters that are justified.

Do not assume that every missing result is a discovery failure.

It may have been filtered intentionally.

---

## 7. Authentication and Session Problems

Authenticated scans can fail when the application rejects the supplied credentials or session.

### Common Symptoms

- Unexpected 401 responses.
- Unexpected 403 responses.
- Redirects to login pages.
- Identical responses across protected paths.
- Successful requests followed by authentication failures.

### Verify the Cookie

Example:

```bash
curl \
  -H "Cookie: session_id=lab-session" \
  -i http://127.0.0.1:8000/dashboard
```

Compare this with an unauthenticated request:

```bash
curl -i http://127.0.0.1:8000/dashboard
```

### Verify the Bearer Token

```bash
curl \
  -H "Authorization: Bearer lab-token" \
  -i http://127.0.0.1:8000/api/profile
```

### Troubleshooting Checklist

- Is the token valid?
- Has the session expired?
- Is the cookie name correct?
- Is the Authorization header formatted correctly?
- Does the application require additional headers?
- Is the endpoint actually accessible to the test account?

A valid session does not automatically grant access to every resource.

---

## 8. TLS and Certificate Problems

HTTPS connections can fail when certificate validation does not succeed.

### Common Causes

- Self-signed certificates.
- Expired certificates.
- Untrusted certificate authorities.
- Incorrect certificate chains.
- Hostname mismatches.

### Inspect the Certificate

```bash
openssl s_client \
  -connect 127.0.0.1:8443 \
  -servername localhost
```

This can help inspect the TLS connection and certificate chain.

### Option A: Trust a Custom Certificate

Feroxbuster supports:

```text
--server-certs
```

Example:

```bash
feroxbuster \
  -u https://127.0.0.1:8443 \
  -w wordlist.txt \
  --server-certs lab-ca.pem
```

### Option B: Disable Certificate Validation

```bash
feroxbuster \
  -u https://127.0.0.1:8443 \
  -w wordlist.txt \
  --insecure
```

This disables TLS certificate validation.

Use it only in controlled testing environments.

### Best Practice

Prefer configuring the correct trusted certificate over disabling certificate validation.

---

## 9. Proxy Problems

A proxy can introduce another point of failure.

### Common Symptoms

- Connection refused.
- Proxy authentication errors.
- TLS certificate errors.
- Missing requests in Burp history.
- Unexpected proxy-generated responses.

### Verify the Proxy

Check that Burp Suite is running and its listener is active.

A typical local configuration is:

```text
127.0.0.1:8080
```

### Test with a Small Scan

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w small-wordlist.txt \
  --proxy http://127.0.0.1:8080 \
  -t 1
```

### Compare Direct and Proxied Requests

Direct:

```bash
curl -i http://127.0.0.1:8000
```

Proxied:

```bash
curl \
  --proxy http://127.0.0.1:8080 \
  -i http://127.0.0.1:8000
```

If the results differ, inspect the proxy configuration and captured traffic.

### Important

Do not assume the proxy is forwarding requests correctly just because the listener is active.

Verify the actual request and response flow.

---

## 10. Resource and Performance Problems

High resource consumption can make scans unreliable.

### Symptoms

- Increasing timeouts.
- Connection resets.
- High CPU usage.
- Memory pressure.
- Server overload.
- Large numbers of HTTP 429 or 503 responses.

### Reduce Concurrency

Start with a conservative configuration:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -t 5 \
  -L 1 \
  --rate-limit 5
```

### Use Automatic Tuning

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --auto-tune
```

`--auto-tune` attempts to lower the scan rate when excessive errors occur.

### Use Automatic Bail

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --auto-bail
```

`--auto-bail` can stop scanning when excessive errors occur.

These options have different purposes:

- Auto tune attempts to reduce request rate.
- Auto bail attempts to stop an unhealthy scan.

---

## 11. Response Size Limits

Large responses can increase memory and processing costs.

Feroxbuster provides:

```text
--response-size-limit
```

This option limits the size of response bodies read by the client.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --response-size-limit 1048576
```

This sets a response body limit of 1 MiB.

### Why Use It?

Large responses may include:

- Large HTML pages.
- Downloadable documents.
- Large API responses.
- Unexpected binary content.

A response size limit can help control resource consumption.

### Important

A response body limit can affect how much content is available for inspection and filtering.

Do not use it without considering the target application's response characteristics.

---

## 12. Verbosity and Debug Logging

When ordinary output does not provide enough information, increase verbosity.

Feroxbuster supports:

```text
-v, --verbosity
```

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w small-wordlist.txt \
  -v
```

You can increase verbosity further:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w small-wordlist.txt \
  -vv
```

### Debug Log

Feroxbuster also supports:

```text
--debug-log
```

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w small-wordlist.txt \
  --debug-log debug.log \
  -vv
```

The debug log provides additional information for investigating scan behavior.

### When to Use Debug Logging

Use it when:

- Requests fail unexpectedly.
- A proxy behaves incorrectly.
- Configuration problems are suspected.
- The scan behaves differently between environments.
- You need evidence for a reproducible bug report.

### Protect Sensitive Data

Debug logs may contain sensitive request or environment information.

Review them before sharing publicly.

Remove authentication tokens, session cookies, private URLs, and other secrets.

---

## 13. Interrupted Scans and Recovery

Long-running scans may be interrupted because of:

- Terminal closure.
- System shutdown.
- Network interruption.
- Manual cancellation.

Feroxbuster supports scan state files and resuming through:

```text
--resume-from
```

Example:

```bash
feroxbuster --resume-from ferox-state.state
```

The state file must be a valid state file produced by Feroxbuster.

### Important

Do not assume every interrupted process can be resumed from an arbitrary text output file.

A results file and a scan state file serve different purposes.

Use the state file generated for resuming a scan.

---

## 14. Common Mistakes

### Mistake 1: Changing Several Options at Once

Changing threads, timeout, filters, and recursion simultaneously makes diagnosis difficult.

**Better approach:** Change one variable at a time.

### Mistake 2: Assuming Every 404 Means the Resource Does Not Exist

Applications can implement custom routing and fallback behavior.

**Better approach:** Compare response bodies and headers.

### Mistake 3: Ignoring Wildcard Responses

Wildcard behavior can produce misleading discovery results.

**Better approach:** Test random nonexistent paths and compare their responses.

### Mistake 4: Increasing Timeout Without Investigating

A longer timeout does not solve every connectivity problem.

**Better approach:** Identify whether the issue comes from the server, network, or proxy.

### Mistake 5: Disabling TLS Validation Immediately

This may hide a certificate configuration problem.

**Better approach:** Inspect the certificate and configure trust correctly.

### Mistake 6: Ignoring Authentication Failures

Protected endpoints may appear inaccessible because the supplied session is invalid.

**Better approach:** Verify authentication independently.

### Mistake 7: Ignoring Resource Consumption

A scan may become unstable under excessive load.

**Better approach:** Reduce concurrency and monitor error rates.

### Mistake 8: Sharing Debug Logs Without Reviewing Them

Logs can contain sensitive information.

**Better approach:** Sanitize logs before publishing or sharing them.

---

## 15. Best Practices

1. Reproduce problems with a small wordlist.
2. Confirm basic target connectivity first.
3. Use `curl` to inspect individual responses.
4. Compare known existing and nonexistent paths.
5. Review wildcard behavior.
6. Inspect all active filtering options.
7. Verify authentication independently.
8. Validate TLS certificates before disabling verification.
9. Test proxy connectivity separately.
10. Increase verbosity when necessary.
11. Use debug logs for reproducible troubleshooting.
12. Reduce concurrency when the target becomes unstable.
13. Keep a record of configuration changes.
14. Protect sensitive information in logs.
15. Verify that a proposed fix actually resolves the original symptom.

---

## 16. Practical Labs

All labs must use a local application or an explicitly authorized environment.

### Lab 1: Diagnose a Connection Failure

1. Start a local web application.
2. Run Feroxbuster against its correct port.
3. Change the port to an unused port.
4. Observe the resulting error.
5. Verify listening ports using:

```bash
ss -lntp
```

6. Restore the correct port.

**Question:** What evidence confirmed the cause of the failure?

### Lab 2: Identify Wildcard Responses

1. Select a local test application.
2. Request a known existing path.
3. Request two random nonexistent paths.

```bash
curl -i http://127.0.0.1:8000/known-path
```

```bash
curl -i http://127.0.0.1:8000/random-path-12345
```

```bash
curl -i http://127.0.0.1:8000/random-path-98765
```

4. Compare response codes, sizes, and bodies.

**Question:** How can you distinguish a real discovery from a wildcard response?

### Lab 3: Investigate Filtering

1. Run a scan with your current filtering rules.
2. Record the results.
3. Remove one manual filter.
4. Run the same scan again.
5. Compare the results.

**Question:** Which filter caused the expected endpoint to disappear?

### Lab 4: Investigate Timeouts

Run:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w small-wordlist.txt \
  -t 1 \
  -T 5
```

Then compare with:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w small-wordlist.txt \
  -t 5 \
  -T 15
```

Observe:

- Execution time.
- Error count.
- Timeout frequency.
- Target response behavior.

**Question:** Which change affected the scan, and what evidence supports your conclusion?

### Lab 5: Generate a Debug Log

Run:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w small-wordlist.txt \
  -vv \
  --debug-log ferox-debug.log
```

Inspect the generated log.

Before sharing it, remove any sensitive information.

**Question:** What additional information did debug logging provide?

---

## 17. Knowledge Check

1. What should you verify before changing Feroxbuster settings?
2. What is the difference between a timeout and an HTTP 500 response?
3. Why can wildcard responses create false positives?
4. What does `--dont-filter` change?
5. Which option filters responses by size?
6. What is the purpose of `--response-size-limit`?
7. How can you investigate an unexpected 401 response?
8. What should you check when Burp does not receive requests?
9. What is the difference between `--auto-tune` and `--auto-bail`?
10. Which option enables additional debug logging?
11. Why should debug logs be reviewed before sharing?
12. What is the difference between a results file and a scan state file?

---

## 18. Lesson Summary

In this lesson, you explored a systematic approach to troubleshooting Feroxbuster.

Key concepts:

- Verify target connectivity before optimizing scans.
- Distinguish network failures from HTTP responses.
- Investigate timeout behavior.
- Compare known existing and nonexistent paths.
- Identify wildcard responses.
- Review filtering rules when results appear missing.
- Validate authentication and session information.
- Inspect TLS certificates and proxy configurations.
- Use response size limits to manage large responses.
- Use verbosity and debug logs to investigate complex problems.
- Use scan state files when resuming supported interrupted scans.
- Change one variable at a time and verify the result.

Reliable troubleshooting is an essential skill for producing accurate and reproducible security assessment results.

---

## References

- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster Command-Line Documentation](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster Configuration Documentation](https://epi052.github.io/feroxbuster-docs/configuration/ferox-config-toml/)
- [Feroxbuster GitHub Repository](https://github.com/epi052/feroxbuster)
- [Feroxbuster Configuration Reference](https://docs.rs/feroxbuster/latest/feroxbuster/config/struct.Configuration.html)

---

## Next Lesson

**19. Analyzing HTTP Responses**

You will move into the advanced labs section and learn how to analyze HTTP responses, compare response behavior, and identify meaningful discoveries.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
