
# 24. Advanced Scanning, Performance Optimization, and Final Assessment

## Learning Objectives

By the end of this lesson, you will be able to:

- Design a complete Feroxbuster scanning workflow.
- Select appropriate thread counts.
- Control concurrent directory scans.
- Apply request rate limits.
- Use automatic performance adjustment.
- Understand automatic scan termination.
- Optimize recursive scanning.
- Configure scan time limits.
- Collect additional discovery information.
- Save scan results in useful formats.
- Build repeatable scanning configurations.
- Complete a final practical assessment covering the academy.

---

## 1. Advanced Scanning Strategy

Throughout this academy, you have learned how to use Feroxbuster for web content discovery.

You have explored:

- Installation and configuration.
- Target selection.
- Wordlists.
- Recursive scanning.
- Recursion depth.
- File extensions.
- Status code filtering.
- Response filtering.
- Wildcard detection.
- Redirect handling.
- Link extraction.
- HTTP methods.
- Authentication and cookies.
- Query parameters and request bodies.
- API discovery.
- Proxy integration.
- TLS certificate handling.

Now it is time to combine these capabilities into a structured scanning workflow.

A professional discovery process should not begin by maximizing threads or using the largest available wordlist.

It should begin by understanding the target and defining the scope.

### 1.1 A Structured Workflow

A practical workflow can be divided into six stages:

```text
1. Scope Definition
       |
       v
2. Target Reconnaissance
       |
       v
3. Initial Content Discovery
       |
       v
4. Advanced Enumeration
       |
       v
5. Result Validation
       |
       v
6. Documentation
```

Each stage has a different purpose.

| Stage | Objective |
|---|---|
| Scope Definition | Identify authorized targets and boundaries |
| Target Reconnaissance | Understand the application |
| Initial Discovery | Identify accessible paths |
| Advanced Enumeration | Investigate promising findings |
| Result Validation | Verify and classify results |
| Documentation | Preserve findings and methodology |

Do not treat every discovered URL as a vulnerability.

Content discovery identifies resources. Further investigation is required to determine whether a security issue exists.

---

## 2. Understanding Scanning Performance

Feroxbuster uses concurrent requests to discover resources efficiently.

However, increasing concurrency does not always improve scanning performance.

High concurrency can cause:

- Server overload.
- Network congestion.
- Request timeouts.
- Increased error rates.
- Rate limiting.
- Unstable responses.
- Unnecessary resource consumption.

The goal is to find an appropriate balance between speed and reliability.

### 2.1 Threads

Feroxbuster provides:

```bash
-t, --threads <THREADS>
```

This controls the number of concurrent threads.

The documented default is:

```text
50
```

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -t 10
```

This configures ten concurrent threads.

You can also use:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --threads 25
```

### 2.2 Choosing a Thread Count

There is no universally optimal thread count.

The appropriate value depends on:

- Target capacity.
- Network latency.
- Server response times.
- Wordlist size.
- Number of concurrent directory scans.
- Authorized testing limits.

For a local development environment, a smaller thread count may be sufficient.

Example configurations:

| Configuration | Threads |
|---|---:|
| Conservative lab scan | 5 |
| Moderate lab scan | 10 |
| Larger controlled test | 25 |
| Default configuration | 50 |

These are illustrative starting points, not universal performance recommendations.

### 2.3 Why More Threads Can Be Worse

Imagine a local server that can comfortably process 10 concurrent requests.

Increasing the thread count to 100 may cause:

- More queued requests.
- More timeouts.
- Increased server load.
- Less reliable results.

A scan that produces many errors is not necessarily a successful scan.

**Remember:** Reliable results are more important than raw request volume.

---

## 3. Understanding Scan Limits

Feroxbuster provides:

```bash
-L, --scan-limit <SCAN_LIMIT>
```

This option limits the total number of concurrent directory scans.

The documented default is:

```text
0
```

A value of zero means no explicit scan limit.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -L 2
```

This limits the number of concurrent directory scans to two.

### 3.1 Threads vs Scan Limit

These options control different things.

| Option | Purpose |
|---|---|
| `-t` / `--threads` | Controls concurrent request threads |
| `-L` / `--scan-limit` | Controls concurrent directory scans |

For example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -t 10 \
  -L 2
```

This configures:

- 10 concurrent threads.
- A maximum of 2 concurrent directory scans.

Do not assume that setting `-L 2` means only two HTTP requests can be active.

### 3.2 Understanding `--parallel`

Feroxbuster also provides:

```bash
--parallel <PARALLEL_SCANS>
```

This is a different feature.

It runs parallel Feroxbuster instances, with one child process per URL supplied through standard input.

Example:

```bash
printf '%s\n' \
  http://127.0.0.1:8000 \
  http://127.0.0.1:8001 \
  | feroxbuster --stdin --parallel 2 -w wordlist.txt
```

This example assumes both local services are under your control.

### Important Distinction

| Option | Function |
|---|---|
| `-t` | Concurrent request threads |
| `-L` | Concurrent directory scans |
| `--parallel` | Parallel Feroxbuster instances for stdin URLs |

These three options are not interchangeable.

---

## 4. Request Rate Limiting

Feroxbuster provides:

```bash
--rate-limit <RATE_LIMIT>
```

This option limits the number of requests per second **per directory**.

The documented default is:

```text
0
```

This means no explicit rate limit.

### 4.1 Basic Example

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --rate-limit 5
```

This configures a limit of five requests per second per directory.

### 4.2 Why Rate Limiting Matters

Rate limiting can help:

- Reduce server load.
- Prevent unnecessary traffic spikes.
- Avoid overwhelming a local service.
- Keep scans within an authorized testing limit.
- Reduce the chance of triggering application-side throttling.

### 4.3 Per-Directory Behavior

An important detail:

The rate limit applies per directory, not necessarily to the entire scan as one aggregate limit.

If several directories are being scanned concurrently, the total request rate can be higher than the configured per-directory value.

For example, if several directory scans each operate at a configured limit, their combined traffic may exceed that number.

Plan thread counts and scan limits accordingly.

### 4.4 Combining Rate Limit and Threads

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -t 10 \
  --rate-limit 5
```

This configures:

- 10 concurrent threads.
- 5 requests per second per directory.

Use the values appropriate for the authorized environment.

---

## 5. Automatic Performance Adjustment

Feroxbuster provides two useful options:

```bash
--auto-tune
```

and:

```bash
--auto-bail
```

Both help respond to excessive errors during scanning.

However, they behave differently.

### 5.1 Auto-Tune

The `--auto-tune` option automatically attempts to lower the request rate when excessive errors are encountered.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --auto-tune
```

The goal is to reduce request pressure when the target starts responding poorly.

This can help stabilize scans against slower or less capable services.

### 5.2 Auto-Bail

The `--auto-bail` option automatically stops individual directory scans when excessive errors are encountered.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --auto-bail
```

This helps prevent continued scanning when a directory is producing too many errors.

### 5.3 Understanding Their Difference

| Option | Behavior |
|---|---|
| `--auto-tune` | Attempts to reduce request rate |
| `--auto-bail` | Stops affected directory scans when error thresholds are reached |

### 5.4 What Triggers These Policies?

Feroxbuster evaluates error conditions such as:

- Excessive general errors.
- High proportions of HTTP 403 responses.
- High proportions of HTTP 429 responses.

The documented policy logic uses thresholds evaluated after an initial request count.

The exact behavior should be understood from the version you are running.

### 5.5 Combining Both

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --auto-tune \
  --auto-bail
```

This enables both policies.

Use them when you want Feroxbuster to react to excessive errors rather than continuing without adjustment.

---

## 6. Smart and Thorough Scanning Modes

Feroxbuster provides two convenience options:

```bash
--smart
```

and:

```bash
--thorough
```

These options enable predefined combinations of features.

### 6.1 Smart Mode

The `--smart` option enables:

- `--auto-tune`
- `--collect-words`
- `--collect-backups`

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --smart
```

This combines adaptive scanning with additional word and backup-extension collection behavior.

### 6.2 Thorough Mode

The `--thorough` option includes the Smart configuration and additionally enables:

- `--collect-extensions`
- `--scan-dir-listings`

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --thorough
```

This is intended to perform a more comprehensive discovery process.

### 6.3 Comparison

| Feature | Smart | Thorough |
|---|---|---|
| Auto-tune | Yes | Yes |
| Collect words | Yes | Yes |
| Collect backups | Yes | Yes |
| Collect extensions | No | Yes |
| Scan directory listings | No | Yes |

### Important Notes

- These are convenience configurations.
- They do not replace scope definition.
- They do not guarantee that every resource will be discovered.
- They cannot replace manual validation.
- Their behavior should be checked against the installed Feroxbuster version.

---

## 7. Additional Discovery Features

Feroxbuster includes options that can help expand the discovery process.

### 7.1 Collect Words

```bash
-g, --collect-words
```

This collects words from responses to build additional discovery information.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --collect-words
```

This can help identify application-specific terminology.

### 7.2 Collect Backup Extensions

```bash
-B, --collect-backups
```

This automatically requests likely backup extensions for discovered URLs.

The documented default backup extensions include:

```text
~
.bak
.bak2
.old
.1
```

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --collect-backups
```

Backup files can expose sensitive information if they are accidentally accessible.

Only investigate them within authorized scope.

### 7.3 Collect Extensions

```bash
-E, --collect-extensions
```

This collects file extensions from responses and uses them to expand discovery.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --collect-extensions
```

### 7.4 Scan Directory Listings

```bash
-I, --scan-dir-listings
```

This option attempts recursion into directory listings.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --scan-dir-listings
```

### 7.5 Combining Discovery Features

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --collect-words \
  --collect-backups \
  --collect-extensions \
  --scan-dir-listings
```

These options can increase the number of requests.

Use them selectively.

---

## 8. Time Limits and Response Size

Two additional options are important when controlling scan behavior.

### 8.1 Time Limit

Feroxbuster provides:

```bash
--time-limit <TIME_SPEC>
```

This limits the total runtime of all scans.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --time-limit 10m
```

This configures a maximum runtime of ten minutes.

Other examples:

```bash
--time-limit 30s
```

```bash
--time-limit 1h
```

Use time limits when testing within a defined time window.

### 8.2 Response Size Limit

Feroxbuster provides:

```bash
--response-size-limit <BYTES>
```

The documented default is 4 MB.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --response-size-limit 1048576
```

This sets the response body reading limit to 1 MiB.

Large response bodies can consume unnecessary resources.

A response size limit helps control how much response data Feroxbuster reads.

---

## 9. Output Management

A successful scan should produce results that can be reviewed later.

Feroxbuster supports output files and JSON logging.

### 9.1 Save Results to a File

Feroxbuster provides:

```bash
-o, --output <FILE>
```

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -o results.txt
```

This saves the output to:

```text
results.txt
```

### 9.2 JSON Output

Feroxbuster provides:

```bash
--json
```

This enables JSON logging.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --json \
  -o results.json
```

JSON logs are useful for:

- Automated processing.
- Structured reporting.
- Custom analysis scripts.
- Integration with other tools.

The output is newline-delimited JSON (NDJSON), with one JSON log record per line.

Do not assume that the entire output file is one JSON array.

### 9.3 Debug Logs

Feroxbuster also supports:

```bash
--debug-log <FILE>
```

This option is used with JSON logging to write debug information to a separate file.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --json \
  -o results.json \
  --debug-log debug.json
```

Debug output can help troubleshoot unexpected behavior.

Be careful when sharing logs because they may contain sensitive request or response information.

### 9.4 Quiet vs Silent

These options have different purposes.

```bash
-q, --quiet
```

Hides the banner and progress bars.

```bash
--silent
```

Outputs URLs only, or JSON output when JSON mode is enabled, and disables logging.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --silent
```

Do not assume `--quiet` and `--silent` are interchangeable.

---

## 10. Resume and Scan State

Long-running scans may need to be interrupted and resumed.

Feroxbuster supports state management.

The default configuration saves scan state.

The following option disables state saving:

```bash
--no-state
```

When working with resumable scans, inspect the state file generated by your installed version and use the supported resume mechanism when applicable.

A resume command uses:

```bash
--resume-from <STATE_FILE>
```

Example:

```bash
feroxbuster \
  --resume-from ferox-state.state
```

The state file must exist and be compatible with the installed Feroxbuster version.

### Why Is State Management Useful?

It can help when:

- A scan takes a long time.
- A session is interrupted.
- You need to continue an incomplete scan.
- You want to avoid repeating completed work.

Do not delete state files before confirming that you no longer need them.

---

## 11. Building a Complete Scanning Command

Now combine the options covered throughout the academy.

### 11.1 Controlled Discovery Configuration

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -t 10 \
  -L 2 \
  --rate-limit 5 \
  -d 2 \
  --time-limit 10m \
  -o results.txt
```

This configuration includes:

| Option | Purpose |
|---|---|
| `-u` | Target URL |
| `-w` | Wordlist |
| `-t 10` | Ten concurrent request threads |
| `-L 2` | Maximum two concurrent directory scans |
| `--rate-limit 5` | Five requests per second per directory |
| `-d 2` | Maximum recursion depth of two |
| `--time-limit 10m` | Maximum runtime of ten minutes |
| `-o` | Save output |

This is an example configuration for a local lab.

It is not a universal production profile.

### 11.2 Adaptive Discovery Configuration

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -t 10 \
  --auto-tune \
  --auto-bail \
  --collect-backups \
  --collect-words \
  --json \
  -o results.json
```

This configuration combines:

- Controlled concurrency.
- Automatic rate adjustment.
- Automatic scan termination.
- Additional discovery.
- Structured output.

### 11.3 Thorough Discovery Configuration

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -t 10 \
  --thorough \
  --time-limit 15m \
  --json \
  -o thorough-results.json
```

This enables the predefined Thorough configuration and a time limit.

Remember that additional discovery features can generate more traffic.

---

## 12. Practical Lab: Complete Discovery Workflow

This final lab combines the most important Feroxbuster concepts.

All activities take place against a local application.

### Lab Objectives

You will:

1. Start a local web application.
2. Prepare a wordlist.
3. Perform initial discovery.
4. Configure recursive scanning.
5. Apply filters.
6. Control scan performance.
7. Save structured output.
8. Review and document results.

### 12.1 Create the Lab Directory

```bash
mkdir ferox-final-lab
cd ferox-final-lab
```

### 12.2 Create the Local Application

Create:

```text
server.py
```

Add:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
import json


class Handler(BaseHTTPRequestHandler):

    def send_response_body(self, status, body):
        self.send_response(status)
        self.send_header("Content-Type", "text/plain")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def do_GET(self):

        routes = {
            "/": "Welcome to the local lab",
            "/admin": "Local admin page",
            "/dashboard": "Local dashboard",
            "/api": "API entry point",
            "/api/health": json.dumps({
                "status": "healthy"
            }).encode("utf-8"),
            "/backup": "Local backup test",
            "/docs": "Documentation"
        }

        response = routes.get(self.path)

        if response is None:
            self.send_response_body(
                404,
                b"Not Found"
            )
            return

        if isinstance(response, str):
            response = response.encode("utf-8")

        self.send_response_body(200, response)


server = HTTPServer(("127.0.0.1", 8000), Handler)

print("Final Feroxbuster Lab running at http://127.0.0.1:8000")

server.serve_forever()
```

### 12.3 Start the Application

```bash
python3 server.py
```

Expected output:

```text
Final Feroxbuster Lab running at http://127.0.0.1:8000
```

### 12.4 Verify the Application

Open another terminal.

Run:

```bash
curl http://127.0.0.1:8000/
```

Then:

```bash
curl http://127.0.0.1:8000/api/health
```

Both should return successful responses.

### 12.5 Create the Wordlist

Create:

```text
final-wordlist.txt
```

Add:

```text
admin
dashboard
api
api/health
backup
docs
login
config
uploads
assets
```

### 12.6 Stage One: Initial Discovery

Run:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w final-wordlist.txt \
  --no-recursion
```

Observe:

- Which paths are found?
- Which paths return 404?
- Which responses have different sizes?
- Which endpoints appear useful?

Record your observations.

### 12.7 Stage Two: Recursive Discovery

Run:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w final-wordlist.txt \
  -d 2
```

Observe how recursive scanning behaves.

Compare the results with the initial scan.

### 12.8 Stage Three: Performance Control

Run:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w final-wordlist.txt \
  -t 5 \
  -L 1 \
  --rate-limit 3 \
  --time-limit 5m
```

This configuration uses conservative values for the local lab.

Record the effect of each setting.

### 12.9 Stage Four: Filtering

Run:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w final-wordlist.txt \
  -C 404
```

Observe which results remain.

Then experiment with response-size filtering:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w final-wordlist.txt \
  -S 10
```

This filters responses with the specified byte size.

Use your actual results to understand which responses are removed.

### 12.10 Stage Five: Structured Output

Run:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w final-wordlist.txt \
  --json \
  -o final-results.json
```

Inspect the output:

```bash
cat final-results.json
```

Each JSON record should be on its own line.

### 12.11 Stage Six: Final Report

Create:

```text
FINAL-REPORT.md
```

Use this structure:

```markdown
# Feroxbuster Final Lab Report

## 1. Target

- URL:
- Environment:
- Authorization:

## 2. Scan Configuration

- Wordlist:
- Threads:
- Scan Limit:
- Rate Limit:
- Recursion Depth:
- Time Limit:

## 3. Discovered Resources

| Path | Status | Notes |
|---|---|---|
| /admin | | |
| /dashboard | | |
| /api | | |
| /api/health | | |
| /backup | | |
| /docs | | |

## 4. Filtering

- Filters used:
- Results removed:
- Observations:

## 5. Performance

- Scan duration:
- Errors:
- Performance observations:

## 6. Output

- Output file:
- Format:
- Important findings:

## 7. Conclusion

Summarize what was discovered and what you learned.
```

This report is part of your final practical assessment.

---

## 13. Common Performance Mistakes

### Mistake 1: Increasing Threads Without Measuring

More threads do not guarantee faster results.

Observe server behavior and adjust gradually.

### Mistake 2: Confusing Scan Limit with Thread Count

`-t` controls concurrent request threads.

`-L` controls concurrent directory scans.

They solve different problems.

### Mistake 3: Ignoring Per-Directory Rate Limits

`--rate-limit` is not necessarily a global request-per-second limit.

Concurrent directories can increase the aggregate rate.

### Mistake 4: Using Unlimited Recursion Without Planning

A depth of zero means infinite recursion.

This can create an unexpectedly large scan.

Use a deliberate recursion strategy.

### Mistake 5: Treating Automatic Tuning as a Guarantee

`--auto-tune` can adjust request rates when error conditions are detected.

It cannot guarantee that a target will never become overloaded.

### Mistake 6: Ignoring Output Files

A scan that is not documented may be difficult to reproduce or review.

Save important results.

### Mistake 7: Confusing Results with Vulnerabilities

A discovered endpoint is not automatically a security vulnerability.

Validate findings and understand the application context.

---

## 14. Best Practices

1. Define the authorized scope before scanning.
2. Start with a small and relevant wordlist.
3. Use conservative thread counts initially.
4. Apply rate limits when appropriate.
5. Understand the difference between threads, scan limits, and parallel instances.
6. Choose recursion depth deliberately.
7. Use filtering to reduce noise.
8. Use automatic tuning when appropriate.
9. Use automatic bail when excessive errors should stop individual directory scans.
10. Use Smart and Thorough modes only when their additional behavior is appropriate.
11. Save important results.
12. Use JSON output for structured analysis.
13. Protect sensitive logs and authentication data.
14. Validate discovered endpoints manually.
15. Document scan settings so results can be reproduced.

---

# 15. FINAL ASSESSMENT

## Feroxbuster Master Academy — Final Examination

This assessment evaluates your understanding of the complete academy.

It includes theoretical questions, command analysis, and practical tasks.

Try to answer independently before consulting previous lessons.

### Part A — Fundamentals

**Question 1**

What is the primary purpose of Feroxbuster?

**Question 2**

What is content discovery?

**Question 3**

What is the difference between a URL path and a query parameter?

**Question 4**

What is the difference between HTTP and HTTPS?

**Question 5**

Why should a tester understand HTTP status codes before interpreting scan results?

### Part B — Installation and Basic Usage

**Question 6**

Which option specifies the target URL?

**Question 7**

Which option specifies a wordlist?

**Question 8**

What is the difference between `-q` and `--silent`?

**Question 9**

Why should a wordlist be relevant to the target technology?

**Question 10**

What does the `--no-recursion` option do?

### Part C — Recursive Scanning

**Question 11**

What does recursion mean in Feroxbuster?

**Question 12**

What does `-d 2` configure?

**Question 13**

What does a recursion depth of zero mean?

**Question 14**

What is the purpose of `--force-recursion`?

**Question 15**

Why can unlimited recursion create problems?

### Part D — Filtering

**Question 16**

What is the difference between `-s` and `-C`?

**Question 17**

Which option filters by response size?

**Question 18**

Which option filters by word count?

**Question 19**

Which option filters by line count?

**Question 20**

What is the purpose of `--filter-similar-to`?

**Question 21**

Why can wildcard responses produce misleading results?

### Part E — HTTP and Authentication

**Question 22**

What is the purpose of the User-Agent header?

**Question 23**

How can you provide custom headers in Feroxbuster?

**Question 24**

Which option sends cookies?

**Question 25**

What is the difference between authentication and authorization?

**Question 26**

Why might an authenticated scan produce different results from an unauthenticated scan?

### Part F — API Discovery

**Question 27**

What is the difference between `-Q` and `--data`?

**Question 28**

What does `--data-json` do?

**Question 29**

What does `--data-urlencoded` do?

**Question 30**

What does HTTP 405 indicate?

**Question 31**

Why might an API return HTTP 415?

### Part G — Proxy and TLS

**Question 32**

Which option configures a regular HTTP proxy?

**Question 33**

What is the difference between `--proxy` and `--replay-proxy`?

**Question 34**

What does `--burp` configure?

**Question 35**

What does `--insecure` do?

**Question 36**

What is the purpose of `--server-certs`?

**Question 37**

What is mutual TLS?

### Part H — Performance and Output

**Question 38**

What does `-t` control?

**Question 39**

What does `-L` control?

**Question 40**

What does `--parallel` do?

**Question 41**

What does `--rate-limit` control?

**Question 42**

What is the difference between `--auto-tune` and `--auto-bail`?

**Question 43**

What is the purpose of `--time-limit`?

**Question 44**

How can you save scan output?

**Question 45**

What is NDJSON?

---

## 16. Final Practical Examination

Complete the following tasks in your own local lab.

### Task 1 — Target Preparation

Create a local web application with at least five accessible paths.

Document the routes.

### Task 2 — Wordlist Preparation

Create a relevant wordlist.

Include:

- Common application paths.
- API paths.
- Administrative paths.
- Documentation paths.
- Static resource paths.

### Task 3 — Initial Scan

Perform a basic Feroxbuster scan.

Record:

- Command.
- Wordlist.
- Discovered paths.
- Status codes.

### Task 4 — Recursive Scan

Enable recursion.

Compare the results with the initial scan.

### Task 5 — Filtering

Apply at least two filtering techniques.

Explain why the filters were selected.

### Task 6 — Authentication

Create or use a local endpoint that requires a session cookie.

Compare authenticated and unauthenticated requests.

### Task 7 — API Discovery

Test an API endpoint using:

- Query parameters.
- JSON request bodies.
- Form-urlencoded request bodies.

Explain the differences.

### Task 8 — Proxy Integration

Route a local scan through Burp Suite.

Inspect at least three requests in HTTP history.

### Task 9 — TLS

Create a local HTTPS endpoint.

Test certificate validation using:

- Default configuration.
- `--insecure`.
- `--server-certs`.

Explain the results.

### Task 10 — Performance

Perform a controlled scan using:

- Custom thread count.
- Scan limit.
- Rate limit.
- Recursion depth.
- Time limit.

Explain the configuration.

### Task 11 — Output

Save results as JSON.

Inspect the output and document important findings.

### Task 12 — Final Report

Prepare a report containing:

- Target scope.
- Methodology.
- Commands.
- Configuration.
- Results.
- Observations.
- Limitations.
- Conclusion.

---

## 17. Final Command Reference

| Category | Option | Purpose |
|---|---|---|
| Target | `-u` | Target URL |
| Wordlist | `-w` | Wordlist |
| Threads | `-t` | Concurrent request threads |
| Recursion | `-d` | Maximum recursion depth |
| Recursion | `-n` | Disable recursion |
| Scan limit | `-L` | Limit concurrent directory scans |
| Parallel | `--parallel` | Run parallel instances for stdin URLs |
| Rate control | `--rate-limit` | Limit requests per second per directory |
| Time control | `--time-limit` | Limit total scan runtime |
| Filtering | `-s` | Allow-list status codes |
| Filtering | `-C` | Deny-list status codes |
| Filtering | `-S` | Filter by response size |
| Filtering | `-W` | Filter by word count |
| Filtering | `-N` | Filter by line count |
| Filtering | `-X` | Filter by regex |
| Filtering | `-D` | Disable automatic wildcard filtering |
| Proxy | `-p` | Regular proxy |
| Proxy | `-P` | Replay proxy |
| Proxy | `--burp` | Burp proxy shortcut |
| Authentication | `-b` | Cookies |
| Authentication | `-H` | Custom headers |
| API | `-Q` | Query parameters |
| API | `--data` | Raw request body |
| API | `--data-json` | JSON request body |
| API | `--data-urlencoded` | Form-urlencoded request body |
| TLS | `-k` | Disable certificate validation |
| TLS | `--server-certs` | Add custom trusted root certificates |
| TLS | `--client-cert` | Client certificate |
| TLS | `--client-key` | Client private key |
| Performance | `--auto-tune` | Automatically reduce request rate when errors increase |
| Performance | `--auto-bail` | Stop affected scans when errors increase |
| Discovery | `--collect-words` | Collect words |
| Discovery | `--collect-backups` | Collect backup extensions |
| Discovery | `--collect-extensions` | Collect extensions |
| Discovery | `--scan-dir-listings` | Scan directory listings |
| Output | `-o` | Save output |
| Output | `--json` | JSON logging |
| Output | `--debug-log` | Debug log file |
| Output | `-q` | Quiet output |
| Output | `--silent` | URL-only output |

---

## 18. Academy Completion Checklist

Use this checklist to evaluate your practical understanding.

### Fundamentals

- [ ] I understand content discovery.
- [ ] I understand HTTP methods.
- [ ] I can interpret common HTTP status codes.
- [ ] I understand URL paths and query parameters.

### Core Usage

- [ ] I can install Feroxbuster.
- [ ] I can select targets.
- [ ] I can use wordlists.
- [ ] I can perform basic scans.
- [ ] I can configure recursion.
- [ ] I can control recursion depth.

### Advanced Discovery

- [ ] I can configure file extensions.
- [ ] I can filter status codes.
- [ ] I can filter response sizes.
- [ ] I can filter word and line counts.
- [ ] I understand regex filtering.
- [ ] I understand wildcard responses.
- [ ] I understand redirects and link extraction.

### HTTP and APIs

- [ ] I can configure HTTP methods.
- [ ] I can add custom headers.
- [ ] I can send cookies.
- [ ] I understand session-based scanning.
- [ ] I can configure query parameters.
- [ ] I can send JSON request bodies.
- [ ] I can send form-urlencoded request bodies.
- [ ] I understand basic API discovery.

### Proxy and TLS

- [ ] I can configure Burp Suite as a proxy.
- [ ] I can inspect HTTP requests and responses.
- [ ] I understand replay proxies.
- [ ] I understand TLS certificate validation.
- [ ] I can use custom trusted certificates.
- [ ] I understand mTLS basics.

### Advanced Performance

- [ ] I can configure threads.
- [ ] I understand scan limits.
- [ ] I understand parallel instances.
- [ ] I can configure rate limiting.
- [ ] I understand automatic tuning.
- [ ] I understand automatic bail.
- [ ] I can configure time limits.
- [ ] I can save and review scan output.

---

## 19. Final Academy Summary

Congratulations on reaching the final lesson of Feroxbuster Master Academy.

Throughout this academy, you have learned how to use Feroxbuster as a web content discovery tool.

You have progressed from basic installation and scanning to more advanced concepts such as:

- Recursive discovery.
- Response filtering.
- Wildcard detection.
- Authentication.
- API discovery.
- Proxy integration.
- TLS configuration.
- Performance optimization.
- Structured output analysis.

But completing lessons is only one part of learning a security tool.

The next step is to become comfortable using it independently.

### Recommended Next Steps

1. Repeat the practical labs without copying the commands.
2. Build your own small wordlists.
3. Create local applications with different HTTP behaviors.
4. Compare Feroxbuster results with manual HTTP requests.
5. Practice interpreting unexpected responses.
6. Write your own scan reports.
7. Review the official documentation when encountering unfamiliar options.
8. Repeat the final assessment without consulting previous lessons.

### Final Principle

**A good security practitioner does not simply run commands. They understand what the commands do, why they are being used, and what the results actually mean.**

Use AI as a learning assistant, not as a replacement for understanding.

The goal is to reach a point where you can plan, execute, troubleshoot, and explain your own scans independently.

---

## 20. Official References

- [Feroxbuster Official GitHub Repository](https://github.com/epi052/feroxbuster)
- [Feroxbuster Command-Line Documentation](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster Configuration Documentation](https://epi052.github.io/feroxbuster-docs/configuration/)
- [Feroxbuster Docs.rs](https://docs.rs/feroxbuster/latest/feroxbuster/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security)

---

## 21. Course Completion

**FEROXBUSTER MASTER ACADEMY — 24 LESSONS COMPLETED**

You have completed the complete learning path, from fundamental concepts to advanced scanning and practical assessment.

Your next objective is to demonstrate independent tool usage through repeated practice and controlled labs.

**Learn. Practice. Analyze. Improve.**

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
