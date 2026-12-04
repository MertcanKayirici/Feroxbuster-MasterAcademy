
# Lab 31 — Hack The Box Web Enumeration

## Objective

Learn how to use Feroxbuster during Hack The Box (HTB) web enumeration exercises.

By the end of this lab, you should be able to:

- Prepare an HTB target for web enumeration.
- Perform initial directory and file discovery.
- Identify potentially interesting application paths.
- Use targeted wordlists and extension discovery.
- Perform recursive enumeration.
- Recognize misleading HTTP responses.
- Document and validate enumeration findings.

> **Important:** Only scan HTB machines and services that are within your authorized active lab scope. Follow the platform's rules and avoid scanning unrelated infrastructure.

---

## 1. Understanding HTB Web Enumeration

Hack The Box provides practical cybersecurity environments where users investigate and assess intentionally vulnerable systems.

Web enumeration is often an important early step when a target exposes an HTTP or HTTPS service.

Potential discoveries include:

| Resource | Example |
|---|---|
| Administrative panel | `/admin/` |
| Login page | `/login.php` |
| API endpoint | `/api/` |
| Documentation | `/docs/` |
| Backup directory | `/backup/` |
| Development directory | `/dev/` |
| Uploaded files | `/uploads/` |
| Configuration artifacts | `/config.bak` |

Finding a path does not automatically mean that it is vulnerable.

Each discovery must be investigated and validated.

---

## 2. Prepare the HTB Target

Start an HTB machine or connect to an environment that explicitly permits your assessment.

Identify the target IP address provided by the platform.

For this lab, use the placeholder:

```text
TARGET_IP
```

Replace it with the actual target IP address.

Check whether the web service is reachable:

```bash
curl -I http://TARGET_IP
```

If the target uses HTTPS:

```bash
curl -k -I https://TARGET_IP
```

The `-k` option disables certificate verification. It does not disable TLS encryption.

If the service uses a non-standard port, include that port in the URL:

```text
http://TARGET_IP:PORT
```

For example:

```bash
curl -I http://TARGET_IP:8080
```

Do not assume that every HTB target uses port 80 or 443.

---

## 3. Inspect the Web Application

Before running Feroxbuster, inspect the application manually.

Request the homepage:

```bash
curl -i http://TARGET_IP
```

Inspect response headers:

```bash
curl -I http://TARGET_IP
```

Look for:

- HTTP status code.
- Server response headers.
- Redirects.
- Page title.
- Application framework indicators.
- Visible links.
- Authentication requirements.
- Interesting application paths.

You can also inspect the page using a browser or Burp Suite.

### Exercise

Write down:

1. The target URL.
2. The HTTP status code.
3. Whether the application redirects.
4. Any technologies suggested by the response.
5. Any visible directories or endpoints.

---

## 4. Initial Feroxbuster Scan

Start with a general wordlist:

```bash
feroxbuster \
  -u http://TARGET_IP \
  -w ~/feroxbuster-lab/basic-wordlist.txt
```

For HTTPS:

```bash
feroxbuster \
  -u https://TARGET_IP \
  -w ~/feroxbuster-lab/basic-wordlist.txt
```

If the target uses a self-signed or otherwise untrusted certificate, and the assessment permits ignoring certificate validation:

```bash
feroxbuster \
  -u https://TARGET_IP \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  --insecure
```

Review the results for:

- Discovered directories.
- Accessible files.
- Login pages.
- Documentation.
- Administrative resources.
- Redirects.
- Unexpected response codes.

### Exercise

Perform an initial scan and record the most interesting five results.

For each result, document its status code and why it deserves further investigation.

---

## 5. Targeted Directory Discovery

General wordlists may miss application-specific paths.

Create a dedicated HTB wordlist:

```bash
mkdir -p ~/feroxbuster-lab/wordlists/htb
```

Create the directory wordlist:

```bash
nano ~/feroxbuster-lab/wordlists/htb/directories.txt
```

Add:

```text
admin
administrator
api
app
assets
backup
config
dashboard
data
dev
development
docs
files
images
internal
login
management
panel
private
profile
server
staging
static
test
uploads
user
users
```

Run:

```bash
feroxbuster \
  -u http://TARGET_IP \
  -w ~/feroxbuster-lab/wordlists/htb/directories.txt
```

### Why targeted enumeration?

Different applications have different structures.

For example:

- A PHP application may expose `.php` files.
- A documentation portal may contain nested documentation directories.
- An API application may use versioned paths.
- A custom application may expose administrative or internal directories.

Use observations from the target to guide your wordlist selection.

---

## 6. File Discovery and Extension Testing

Create a file-focused wordlist:

```bash
nano ~/feroxbuster-lab/wordlists/htb/files.txt
```

Add:

```text
index
login
admin
dashboard
config
configuration
database
db
debug
install
readme
robots
sitemap
status
version
backup
```

Run an extension scan:

```bash
feroxbuster \
  -u http://TARGET_IP \
  -w ~/feroxbuster-lab/wordlists/htb/files.txt \
  -x php,html,txt,json,xml
```

### Understanding extension discovery

The `-x` option appends extensions to wordlist entries.

For example, the entry:

```text
config
```

combined with:

```bash
-x php,txt,bak
```

can generate candidates such as:

```text
/config.php
/config.txt
/config.bak
```

It does not automatically discover arbitrary filenames.

Select extensions based on the application and evidence gathered during reconnaissance.

---

## 7. Recursive Enumeration

A discovered directory may contain additional directories and files.

Use recursion:

```bash
feroxbuster \
  -u http://TARGET_IP \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  -d 3
```

The `-d` option sets the maximum recursion depth.

For example:

```text
/
/admin/
/admin/reports/
/admin/reports/archive/
```

A recursive scan can discover nested resources without requiring you to manually launch a separate scan for every directory.

### Exercise

1. Identify an interesting directory from your initial scan.
2. Run a recursive scan.
3. Record the nested paths.
4. Inspect the most relevant results.

---

## 8. Handling Virtual Hosts and Host-Based Applications

Some web applications respond differently depending on the HTTP `Host` header.

For example, a target might serve different applications for:

```text
example.htb
dev.example.htb
admin.example.htb
```

Feroxbuster can send a custom Host header:

```bash
feroxbuster \
  -u http://TARGET_IP \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  -H "Host: example.htb"
```

Replace `example.htb` with a hostname that is actually within your authorized target scope.

If the HTB exercise provides a hostname, configure local name resolution when required by the room instructions.

For example, an authorized lab mapping can be added to `/etc/hosts`:

```text
TARGET_IP example.htb
```

Then access the application using:

```text
http://example.htb
```

A custom Host header is not a substitute for understanding the target's virtual-host configuration.

---

## 9. Handling Redirects

Some applications redirect requests to another path or hostname.

By default, inspect the response before deciding whether to follow redirects.

Use the `-r` option to follow redirects:

```bash
feroxbuster \
  -u http://TARGET_IP \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  -r
```

Inspect a redirect manually:

```bash
curl -i http://TARGET_IP
```

Look for the `Location` response header.

A redirect may reveal:

- A canonical hostname.
- A login page.
- A different application path.
- A change from HTTP to HTTPS.

Do not assume that every redirect indicates a separate application.

---

## 10. Identifying False Positives

Some applications return generic responses for nonexistent paths.

For example, a web server may return HTTP 200 for every requested path.

Test a random path:

```bash
curl -i http://TARGET_IP/random-path-that-does-not-exist-93821
```

Compare it with an interesting result.

Check:

- HTTP status code.
- Response size.
- Number of words.
- Number of lines.
- Page title.
- Response body.
- Redirect behavior.

Feroxbuster provides several filtering options.

Examples:

```bash
# Filter a response size
feroxbuster -u http://TARGET_IP -w WORDLIST -S 1234
```

```bash
# Filter a word count
feroxbuster -u http://TARGET_IP -w WORDLIST -W 250
```

```bash
# Filter a line count
feroxbuster -u http://TARGET_IP -w WORDLIST -N 40
```

These examples use placeholder values. Determine appropriate filter values from the actual target responses.

Do not filter out responses without first understanding what they represent.

---

## 11. Authentication-Aware Enumeration

Some HTB web applications expose additional resources after authentication.

Depending on the application, you may need:

- A session cookie.
- A custom header.
- An authentication token.
- Other application-specific request data.

Example using a session cookie:

```bash
feroxbuster \
  -u http://TARGET_IP \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  -b "session=YOUR_SESSION_VALUE"
```

Example using a custom header:

```bash
feroxbuster \
  -u http://TARGET_IP \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  -H "Authorization: Bearer YOUR_TOKEN"
```

Replace the example values with credentials obtained through the authorized training exercise.

Important considerations:

- A session cookie may expire.
- Some applications require additional headers.
- Some endpoints require CSRF-related values.
- Authentication may be scoped to a specific hostname or path.

Never commit real credentials or session tokens to GitHub.

---

## 12. Controlling Enumeration Speed

HTB targets may have limited resources or shared infrastructure.

Use a controlled thread count:

```bash
feroxbuster \
  -u http://TARGET_IP \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  -t 10
```

You can also limit the request rate:

```bash
feroxbuster \
  -u http://TARGET_IP \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  --rate-limit 20
```

Remember:

- `-t` controls the number of threads.
- `--rate-limit` applies per directory scan.
- Concurrent directory scans can increase aggregate request traffic.

Choose settings that respect the target's stability and the platform's rules.

---

## 13. Saving Results

Create a dedicated results directory:

```bash
mkdir -p ~/feroxbuster-lab/results/htb
```

Run a scan and save the output:

```bash
feroxbuster \
  -u http://TARGET_IP \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  -o ~/feroxbuster-lab/results/htb/target-enumeration.txt
```

Review the results:

```bash
cat ~/feroxbuster-lab/results/htb/target-enumeration.txt
```

Search for potentially interesting paths:

```bash
grep -Ei 'admin|backup|config|dashboard|dev|internal|login|private' \
  ~/feroxbuster-lab/results/htb/target-enumeration.txt
```

For machine-readable output, use NDJSON:

```bash
feroxbuster \
  -u http://TARGET_IP \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  --json \
  -o ~/feroxbuster-lab/results/htb/target-enumeration.json
```

Feroxbuster's JSON output is newline-delimited JSON, not a single JSON array.

Keep assessment results private when they contain sensitive information.

---

## 14. Complete HTB Enumeration Workflow

Use this sequence during an authorized HTB web assessment.

### Phase 1 — Target Preparation

- Connect to the HTB environment.
- Identify the target IP and web service port.
- Confirm the target is active.
- Read the machine or challenge instructions.

### Phase 2 — Manual Inspection

- Inspect the homepage.
- Check response headers.
- Identify redirects.
- Note the application structure.
- Record any visible endpoints.

### Phase 3 — Initial Enumeration

- Run Feroxbuster with a general wordlist.
- Identify directories and files.
- Record interesting status codes.

### Phase 4 — Targeted Enumeration

- Select a relevant wordlist.
- Test appropriate extensions.
- Explore discovered directories recursively.
- Investigate virtual-host behavior when relevant.

### Phase 5 — Validation

- Inspect interesting responses.
- Compare suspicious responses with nonexistent paths.
- Check authentication requirements.
- Identify false positives.

### Phase 6 — Documentation

- Save the scan output.
- Record useful discoveries.
- Document commands and options.
- Separate confirmed findings from assumptions.

---

## 15. Practical Challenges

Complete these challenges against an authorized HTB target.

### Challenge 1 — Initial Discovery

Perform an initial Feroxbuster scan.

Document:

- Target URL.
- Port.
- Wordlist.
- Thread count.
- Discovered paths.
- Relevant status codes.

### Challenge 2 — Targeted Wordlist

Create a custom directory wordlist.

Compare its results with your initial scan.

Explain whether it discovered additional resources.

### Challenge 3 — Extension Discovery

Identify likely file extensions based on the application.

Perform an extension scan.

Document the discovered files and explain why those extensions were selected.

### Challenge 4 — Recursive Enumeration

Select an interesting directory.

Run a recursive scan and identify nested resources.

### Challenge 5 — Response Analysis

Choose one potentially interesting result.

Compare its response with a random nonexistent path.

Explain whether the result is a genuine resource or a possible false positive.

### Challenge 6 — Authenticated Discovery

If the exercise provides an authenticated application:

1. Obtain valid session information through the authorized workflow.
2. Perform an authenticated scan.
3. Compare the results with an unauthenticated scan.
4. Document any additional accessible resources.

If authentication is not part of the exercise, document why this challenge is not applicable.

### Challenge 7 — Enumeration Report

Write a short report containing:

- Target scope.
- Initial observations.
- Commands used.
- Wordlists and extensions.
- Discovered resources.
- Manual verification.
- Limitations.
- Final conclusions.

---

## 16. Knowledge Check

Answer the following questions:

1. What is the purpose of web enumeration during an HTB assessment?
2. Why should you inspect the homepage before running Feroxbuster?
3. What is the difference between a general and targeted wordlist?
4. What does the `-x` option do?
5. How does the `-d` option affect enumeration?
6. Why might a custom Host header be necessary?
7. What information can a redirect reveal?
8. Why should you compare suspicious responses with nonexistent paths?
9. How can authentication change enumeration results?
10. Why should thread count and request rate be controlled?
11. What is NDJSON?
12. Why must automated discoveries be manually validated?

---

## 17. Completion Checklist

- [ ] Prepared an authorized HTB target.
- [ ] Verified web service connectivity.
- [ ] Inspected the application manually.
- [ ] Performed initial directory enumeration.
- [ ] Created and used a targeted wordlist.
- [ ] Tested relevant file extensions.
- [ ] Performed recursive enumeration.
- [ ] Practiced custom Host header configuration.
- [ ] Investigated redirects.
- [ ] Compared suspicious responses with nonexistent paths.
- [ ] Practiced authenticated enumeration where applicable.
- [ ] Controlled scan speed.
- [ ] Saved and reviewed results.
- [ ] Completed the practical challenges.
- [ ] Answered the knowledge check.

---

## Key Takeaways

- HTB provides a practical environment for improving web enumeration skills.
- Feroxbuster helps identify directories and files that are not immediately visible.
- Wordlist selection should be based on the target application.
- Extension discovery and recursion improve content coverage.
- Custom Host headers can be useful when virtual hosting is involved.
- Authentication can reveal resources unavailable to unauthenticated users.
- Similar responses can produce false positives.
- Every interesting discovery requires manual verification.
- Clear documentation makes the assessment reproducible.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
