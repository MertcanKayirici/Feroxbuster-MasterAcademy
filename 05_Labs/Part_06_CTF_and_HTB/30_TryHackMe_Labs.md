
# Lab 30 — TryHackMe Labs

## Objective

Practice using Feroxbuster in structured web enumeration exercises inspired by TryHackMe training environments.

By the end of this lab, you should be able to:

- Prepare Feroxbuster for a web enumeration exercise.
- Identify directories and files on an authorized target.
- Select appropriate wordlists for different applications.
- Use recursion and extension discovery effectively.
- Analyze discovered endpoints and verify interesting results.
- Document findings in a CTF-style workflow.

> **Important:** TryHackMe rooms and target environments can change over time. Follow the instructions and scope provided by the specific room you are completing. Only scan targets that you are explicitly authorized to test.

---

## 1. Understanding the TryHackMe Workflow

TryHackMe provides practical cybersecurity training environments.

Web enumeration exercises commonly involve identifying:

- Hidden directories.
- Administrative interfaces.
- Application files.
- Backup resources.
- API endpoints.
- Login pages.
- Development and staging paths.

Feroxbuster can help discover these resources by sending HTTP requests based on a wordlist.

However, enumeration is only one part of an assessment. You must also understand the application, inspect responses, and determine whether a discovered resource is relevant.

---

## 2. Prepare Your Environment

Verify that Feroxbuster is installed:

```bash
feroxbuster --version
```

Display the available command-line options:

```bash
feroxbuster --help
```

Prepare a directory for your TryHackMe results:

```bash
mkdir -p ~/feroxbuster-lab/results/tryhackme
```

Prepare a general wordlist:

```bash
ls -lh ~/feroxbuster-lab/basic-wordlist.txt
```

You can also use a larger wordlist when the exercise requires broader discovery:

```bash
ls -lh ~/feroxbuster-lab/wordlists/extended-directories.txt
```

Use the wordlist recommended by the room whenever one is provided.

---

## 3. Start with Target Reconnaissance

Before running Feroxbuster, identify the target URL supplied by the room.

For example, an authorized training target might look like:

```text
http://TARGET_IP
```

Replace `TARGET_IP` with the actual target address provided by your active room.

Check connectivity:

```bash
curl -I http://TARGET_IP
```

Inspect the homepage:

```bash
curl -i http://TARGET_IP
```

Observe:

- HTTP status code.
- Server response headers.
- Redirect behavior.
- Application title.
- Technologies or frameworks suggested by the response.
- Links and visible application paths.

Do not assume that a successful connection means the target is ready for scanning. Follow the room's instructions and confirm that the target is active.

---

## 4. Initial Directory Enumeration

Start with a basic scan:

```bash
feroxbuster \
  -u http://TARGET_IP \
  -w ~/feroxbuster-lab/basic-wordlist.txt
```

Review the output for:

- Accessible directories.
- Login pages.
- Documentation paths.
- Administrative resources.
- Unexpected files.

For a more detailed scan, save the results:

```bash
feroxbuster \
  -u http://TARGET_IP \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  -o ~/feroxbuster-lab/results/tryhackme/initial-scan.txt
```

### Exercise

Run an initial scan against an authorized TryHackMe target.

Record:

1. The number of discovered paths.
2. The HTTP status codes.
3. Any directories that may contain additional resources.
4. Any paths that deserve manual inspection.

---

## 5. Targeted Directory Enumeration

A general wordlist may not be sufficient for every application.

Create a targeted wordlist:

```bash
mkdir -p ~/feroxbuster-lab/wordlists/tryhackme
```

Create:

```bash
nano ~/feroxbuster-lab/wordlists/tryhackme/web-directories.txt
```

Add:

```text
admin
administrator
api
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
panel
private
profile
robots
server-status
staging
test
uploads
```

Run:

```bash
feroxbuster \
  -u http://TARGET_IP \
  -w ~/feroxbuster-lab/wordlists/tryhackme/web-directories.txt
```

### Why use targeted wordlists?

Different applications expose different types of resources.

For example:

- A content management system may contain administrative and plugin directories.
- An API application may expose versioned endpoint paths.
- A custom application may contain internal dashboards or development resources.

A targeted wordlist helps focus the enumeration process.

It does not guarantee complete discovery.

---

## 6. File and Extension Discovery

Some training environments expose files that are not linked from the homepage.

Create a file-focused wordlist:

```bash
nano ~/feroxbuster-lab/wordlists/tryhackme/web-files.txt
```

Add:

```text
index
login
dashboard
config
configuration
backup
database
debug
readme
robots
sitemap
status
version
```

Run Feroxbuster with common extensions:

```bash
feroxbuster \
  -u http://TARGET_IP \
  -w ~/feroxbuster-lab/wordlists/tryhackme/web-files.txt \
  -x php,html,txt,json,xml
```

The `-x` option appends extensions to entries from the wordlist.

For example, an entry named `config` can generate candidates such as:

```text
/config.php
/config.html
/config.txt
/config.json
/config.xml
```

Extension discovery does not automatically generate every possible filename.

Choose extensions based on evidence from the application and the room's instructions.

---

## 7. Recursive Enumeration

A discovered directory may contain additional resources.

Use recursion:

```bash
feroxbuster \
  -u http://TARGET_IP \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  -d 3
```

The `-d` option controls the maximum recursion depth.

For example:

```text
/
/admin/
/admin/dashboard/
/admin/dashboard/reports/
```

The scanner can explore discovered directories within the configured depth.

### Exercise

1. Identify a directory discovered during the initial scan.
2. Run a recursive scan.
3. Record any nested paths.
4. Inspect interesting results manually.

Do not increase recursion depth without considering the target's stability and the room's permitted activity.

---

## 8. Handling Unusual Responses

Some web applications return similar responses for nonexistent paths.

For example, a server might return HTTP 200 for every requested URL.

This can create false positives.

If you notice suspiciously similar responses, inspect a random path:

```bash
curl -i http://TARGET_IP/this-path-should-not-exist-92831
```

Compare its response with a discovered path.

Look at:

- Status code.
- Response length.
- Page title.
- Response body.
- Redirect destination.

Feroxbuster includes automatic wildcard response handling and filtering options.

If necessary, review:

```bash
feroxbuster --help
```

Do not assume that every HTTP 200 response represents a real resource.

---

## 9. Authentication and Session-Based Enumeration

Some TryHackMe exercises provide authenticated web applications.

An authenticated scan may require:

- A session cookie.
- Custom HTTP headers.
- A valid authentication token.
- Other application-specific request information.

For a cookie-based example:

```bash
feroxbuster \
  -u http://TARGET_IP \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  -b "session=YOUR_SESSION_VALUE"
```

Replace the example cookie with the session value obtained through the authorized training workflow.

A cookie may not be sufficient if the application also requires additional headers or CSRF-related values.

Never publish real session cookies, passwords, or authentication tokens in a GitHub repository.

---

## 10. Managing Scan Speed

Training targets may have limited resources.

Avoid using unnecessarily aggressive thread counts.

A controlled scan:

```bash
feroxbuster \
  -u http://TARGET_IP \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  -t 10
```

A scan with a request rate limit:

```bash
feroxbuster \
  -u http://TARGET_IP \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  --rate-limit 20
```

Remember:

- `-t` controls the number of threads.
- `--rate-limit` limits requests per directory scan.
- Concurrent directory scans can affect the aggregate request rate.

Follow the target's usage restrictions and avoid disrupting shared training infrastructure.

---

## 11. Save and Analyze Results

Save results to a dedicated file:

```bash
feroxbuster \
  -u http://TARGET_IP \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  -o ~/feroxbuster-lab/results/tryhackme/room-name.txt
```

Replace `room-name` with the actual room name.

Review the output:

```bash
cat ~/feroxbuster-lab/results/tryhackme/room-name.txt
```

Search for potentially interesting paths:

```bash
grep -Ei 'admin|backup|config|dashboard|internal|login|private' \
  ~/feroxbuster-lab/results/tryhackme/room-name.txt
```

For machine-readable output, Feroxbuster supports NDJSON:

```bash
feroxbuster \
  -u http://TARGET_IP \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  --json \
  -o ~/feroxbuster-lab/results/tryhackme/room-name.json
```

JSON output is newline-delimited JSON, not a single JSON array.

Protect result files if they contain sensitive target information.

---

## 12. Practical TryHackMe Workflow

Use this workflow when completing a web enumeration exercise:

### Phase 1 — Understand the room

- Read the room instructions.
- Identify the target address.
- Confirm the authorized scope.
- Start the target if required.

### Phase 2 — Inspect the application

- Check HTTP connectivity.
- Inspect the homepage.
- Identify redirects and visible links.
- Note technologies suggested by the response.

### Phase 3 — Discover content

- Run an initial directory scan.
- Use targeted wordlists.
- Test relevant file extensions.
- Explore discovered directories recursively.

### Phase 4 — Investigate findings

- Inspect interesting responses.
- Compare suspicious responses with nonexistent paths.
- Identify authentication requirements.
- Record useful endpoints.

### Phase 5 — Document the assessment

- Save scan output.
- Record discovered paths.
- Explain why each finding is interesting.
- Separate confirmed observations from assumptions.

---

## 13. Practical Challenges

Complete these challenges against an authorized TryHackMe room.

### Challenge 1 — Initial Enumeration

Perform a basic Feroxbuster scan.

Document:

- Target URL.
- Wordlist used.
- Scan duration.
- Discovered paths.
- Relevant HTTP status codes.

### Challenge 2 — Targeted Discovery

Create a targeted directory wordlist.

Compare its results with the initial scan.

Explain whether it discovered any additional resources.

### Challenge 3 — Extension Discovery

Choose extensions based on the target's observed technology.

Run an extension scan and document the results.

Explain why those extensions were selected.

### Challenge 4 — Recursive Enumeration

Identify a discovered directory and enumerate its contents recursively.

Record the deepest useful result.

### Challenge 5 — Manual Verification

Select three interesting findings.

Inspect each response with `curl` or Burp Suite.

Explain whether the result represents a real resource, a redirect, or a potentially misleading response.

### Challenge 6 — Assessment Report

Write a short report containing:

- Target scope.
- Enumeration commands.
- Wordlists and extensions used.
- Important discoveries.
- Manual verification results.
- Limitations and conclusions.

---

## 14. Knowledge Check

Answer the following questions:

1. What is the purpose of Feroxbuster during a TryHackMe web enumeration exercise?
2. Why should you inspect the target before starting a large scan?
3. What is the difference between a general and targeted wordlist?
4. What does the `-x` option do?
5. How does recursive enumeration help discover nested resources?
6. Why can HTTP 200 responses produce false positives?
7. What information may be required for authenticated enumeration?
8. Why should you control the request rate?
9. What is the difference between ordinary text output and NDJSON output?
10. Why is manual verification necessary after automated discovery?

---

## 15. Completion Checklist

- [ ] Verified the Feroxbuster installation.
- [ ] Read the TryHackMe room instructions.
- [ ] Confirmed the authorized target scope.
- [ ] Inspected the target application.
- [ ] Performed initial directory enumeration.
- [ ] Created and used a targeted wordlist.
- [ ] Performed file and extension discovery.
- [ ] Used recursive enumeration.
- [ ] Investigated unusual responses.
- [ ] Practiced authenticated enumeration where applicable.
- [ ] Saved and reviewed scan results.
- [ ] Completed the practical challenges.
- [ ] Answered the knowledge check.

---

## Key Takeaways

- TryHackMe provides a practical environment for developing web enumeration skills.
- Feroxbuster helps discover directories and files that may not be linked from the homepage.
- Targeted wordlists improve the focus of enumeration.
- Recursive scanning helps uncover nested resources.
- Authentication may be necessary to discover protected content.
- Request rate and recursion depth should be controlled.
- Automated findings must be manually verified.
- Clear documentation makes enumeration results reproducible and useful.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
