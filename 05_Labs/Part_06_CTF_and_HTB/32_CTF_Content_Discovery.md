
# Lab 32 — CTF Content Discovery

## Objective

Learn how to approach CTF-style web content discovery using Feroxbuster.

This lab combines the techniques covered throughout the previous exercises into a structured enumeration workflow.

By the end of this lab, you should be able to:

- Plan a content discovery strategy for a CTF target.
- Select wordlists based on available evidence.
- Discover hidden directories, files, and nested resources.
- Combine recursion, extension discovery, and filtering.
- Identify potentially interesting backup and configuration artifacts.
- Analyze HTTP responses and recognize false positives.
- Document findings in a structured CTF report.

> **Scope:** Use only local training environments, authorized CTF challenges, or systems for which you have explicit permission to perform security testing.

---

## 1. Understanding CTF Content Discovery

CTF challenges often require participants to investigate web applications and identify resources that are not immediately visible.

Examples include:

| Resource type | Example |
|---|---|
| Administrative paths | `/admin/` |
| Hidden directories | `/private/` |
| Backup files | `/backup.zip` |
| Configuration artifacts | `/config.bak` |
| Documentation | `/docs/` |
| API resources | `/api/v1/` |
| Development paths | `/dev/` |
| Uploaded files | `/uploads/` |
| Old application content | `/old/` |

The objective is not simply to generate a large list of URLs.

A good enumeration process should identify meaningful resources while minimizing unnecessary requests.

---

## 2. Prepare the Local CTF Environment

This lab uses the local web server from Part 01.

Target:

```text
http://127.0.0.1:8000
```

Start the server:

```bash
cd ~/feroxbuster-lab/public
python3 -m http.server 8000 --bind 127.0.0.1
```

Verify connectivity:

```bash
curl -I http://127.0.0.1:8000
```

Prepare a directory for CTF-specific wordlists:

```bash
mkdir -p ~/feroxbuster-lab/wordlists/ctf
```

Prepare a directory for scan results:

```bash
mkdir -p ~/feroxbuster-lab/results/ctf
```

Verify that the required wordlists are available:

```bash
ls -lh ~/feroxbuster-lab/wordlists/
```

---

## 3. Phase One — Initial Reconnaissance

Before running Feroxbuster, inspect the application manually.

Request the homepage:

```bash
curl -i http://127.0.0.1:8000
```

Inspect the response headers:

```bash
curl -I http://127.0.0.1:8000
```

Look for:

- HTTP status codes.
- Server response headers.
- Redirects.
- Application titles.
- Visible links.
- Technology indicators.
- Interesting paths.

Inspect the website's publicly accessible resource files:

```bash
curl -i http://127.0.0.1:8000/robots.txt
```

If the resource does not exist, record the response rather than assuming it is available.

### Exercise

Record the following information:

| Item | Observation |
|---|---|
| Target URL | |
| HTTP status | |
| Server header | |
| Redirect behavior | |
| Application type | |
| Interesting paths | |

---

## 4. Phase Two — Initial Content Discovery

Start with a general wordlist:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/basic-wordlist.txt
```

Save the results:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  -o ~/feroxbuster-lab/results/ctf/initial-enumeration.txt
```

Review the discovered resources.

Look for directories such as:

```text
/admin/
/backup/
/docs/
/uploads/
/internal/
```

These are examples of paths present in the training environment. Your actual results depend on the wordlist and target structure.

### Exercise

Identify at least five interesting results.

For each result, record:

- URL.
- HTTP status code.
- Whether it is a file or directory.
- Why it may be worth investigating.

---

## 5. Phase Three — Targeted Wordlist Selection

A general wordlist is useful for initial discovery, but it may not contain application-specific names.

Create a CTF-focused wordlist:

```bash
nano ~/feroxbuster-lab/wordlists/ctf/ctf-directories.txt
```

Add:

```text
admin
administrator
api
archive
assets
backup
backups
config
dashboard
data
debug
dev
development
docs
files
internal
login
old
private
profile
reports
secret
staging
test
uploads
users
```

Run the targeted scan:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/wordlists/ctf/ctf-directories.txt
```

### Wordlist selection strategy

Choose wordlists according to the information available:

| Target observation | Useful wordlist focus |
|---|---|
| Administrative application | Admin and dashboard paths |
| Documentation portal | Documentation and API paths |
| File upload functionality | Upload and file paths |
| Older application | Backup and archive names |
| API-oriented application | API and versioned paths |
| Unknown application | General directory wordlist |

A targeted wordlist improves focus, but it can miss resources that are not represented by its entries.

---

## 6. Phase Four — File and Extension Discovery

Create a file-focused wordlist:

```bash
nano ~/feroxbuster-lab/wordlists/ctf/ctf-files.txt
```

Add:

```text
index
admin
backup
config
configuration
database
debug
install
license
readme
robots
sitemap
status
version
```

Run the scan with relevant extensions:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/wordlists/ctf/ctf-files.txt \
  -x html,txt,json,xml,bak
```

The `-x` option appends extensions to the candidate names in the wordlist.

For example, the entry:

```text
config
```

with:

```bash
-x txt,bak,json
```

can generate:

```text
/config.txt
/config.bak
/config.json
```

It does not automatically generate arbitrary filenames.

### Exercise

Discover these resources in the local training environment:

```text
/api/status.json
/docs/getting-started.html
/backup/old-site.html
```

Record the wordlist entries and extensions that made each discovery possible.

---

## 7. Phase Five — Recursive Enumeration

Once a directory is discovered, investigate its contents.

Run:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/wordlists/ctf/ctf-directories.txt \
  -d 3
```

The `-d` option controls the maximum recursion depth.

For example, a discovered directory may contain:

```text
/internal/
/internal/reports/
/internal/reports/quarterly.html
```

Recursive enumeration helps discover nested resources without manually launching a separate scan for every directory.

### Exercise

Find the following nested resource:

```text
/internal/reports/quarterly.html
```

Record:

- The parent directory.
- The discovered file.
- The recursion depth.
- The HTTP response.

---

## 8. Phase Six — Combining Enumeration Techniques

A combined scan can use a targeted wordlist, extension discovery, recursion, and a controlled thread count.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/wordlists/ctf/ctf-directories.txt \
  -x html,txt,json \
  -d 3 \
  -t 20 \
  -o ~/feroxbuster-lab/results/ctf/combined-scan.txt
```

This configuration:

- Uses a targeted directory wordlist.
- Tests selected extensions.
- Recursively explores discovered directories.
- Uses 20 threads.
- Saves the results to a file.

A larger scan is not automatically a better scan.

Select options according to the target, the assessment scope, and the information you have already gathered.

---

## 9. Phase Seven — Response Analysis and False Positives

Not every discovered URL represents a real application resource.

Some applications return generic responses for nonexistent paths.

Test a random path:

```bash
curl -i http://127.0.0.1:8000/path-that-does-not-exist-92831
```

Compare it with an interesting discovery.

Examine:

- HTTP status code.
- Response size.
- Number of words.
- Number of lines.
- Response body.
- Page title.
- Redirect destination.

Feroxbuster supports several filtering options.

### Filter by response size

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  -S 1234
```

### Filter by word count

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  -W 250
```

### Filter by line count

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  -N 40
```

The values above are examples, not universal filter settings.

Determine suitable values by inspecting the target's actual responses.

---

## 10. Phase Eight — Investigating Interesting Resources

After discovering a potentially useful path, inspect it manually.

Example:

```bash
curl -i http://127.0.0.1:8000/backup/old-site.html
```

Inspect a JSON resource:

```bash
curl -i http://127.0.0.1:8000/api/status.json
```

Inspect a nested resource:

```bash
curl -i http://127.0.0.1:8000/internal/reports/quarterly.html
```

During manual investigation, ask:

1. Is the resource accessible?
2. Does the response contain meaningful content?
3. Does it reveal additional application paths?
4. Is it an old or backup resource?
5. Does it expose information that should not be public?
6. Is the result relevant to the challenge?

Do not assume that a resource is vulnerable simply because its name looks interesting.

---

## 11. Phase Nine — Saving and Processing Results

Review the combined scan:

```bash
cat ~/feroxbuster-lab/results/ctf/combined-scan.txt
```

Search for potentially interesting paths:

```bash
grep -Ei 'admin|backup|config|internal|private|secret|upload' \
  ~/feroxbuster-lab/results/ctf/combined-scan.txt
```

You can also use NDJSON output:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/wordlists/ctf/ctf-directories.txt \
  --json \
  -o ~/feroxbuster-lab/results/ctf/combined-scan.json
```

Feroxbuster JSON output is newline-delimited JSON (NDJSON), not a single JSON array.

Keep sensitive assessment results out of public repositories.

---

## 12. CTF Investigation Methodology

Use the following methodology when approaching an authorized CTF web challenge.

### Step 1 — Understand the target

- Read the challenge description.
- Identify the target URL and port.
- Confirm the authorized scope.
- Check whether authentication is required.

### Step 2 — Inspect manually

- Request the homepage.
- Review response headers.
- Inspect visible links.
- Identify redirects.
- Note application technologies.

### Step 3 — Perform initial discovery

- Run a general wordlist.
- Identify directories and files.
- Record interesting status codes.

### Step 4 — Refine enumeration

- Select a targeted wordlist.
- Test relevant extensions.
- Explore discovered directories recursively.
- Adjust filtering when necessary.

### Step 5 — Validate findings

- Inspect interesting URLs manually.
- Compare responses with nonexistent paths.
- Identify generic error pages and false positives.
- Determine whether a resource contains meaningful information.

### Step 6 — Document the results

- Save the scan output.
- Record the commands used.
- Explain important discoveries.
- Separate confirmed observations from assumptions.

---

## 13. Practical CTF Challenges

Complete the following challenges using the local lab environment.

### Challenge 1 — Initial Enumeration

Run a basic scan against:

```text
http://127.0.0.1:8000
```

Identify at least five discovered paths.

### Challenge 2 — Custom Wordlist

Create a wordlist containing administrative, backup, documentation, and internal directory candidates.

Compare its results with the initial scan.

### Challenge 3 — Hidden File Discovery

Use a file-focused wordlist and appropriate extensions to discover:

```text
/api/status.json
/docs/getting-started.html
```

Explain how the wordlist and extension options generated the requests.

### Challenge 4 — Nested Resource Discovery

Use recursion to discover:

```text
/internal/reports/quarterly.html
```

Explain how recursion helped locate the resource.

### Challenge 5 — Backup Investigation

Discover:

```text
/backup/old-site.html
```

Inspect its response and explain what information it contains.

### Challenge 6 — False Positive Analysis

Request a random nonexistent path.

Compare its response with at least one discovered resource.

Explain whether the responses are meaningfully different.

### Challenge 7 — Final CTF Report

Create a short assessment report containing:

- Target information.
- Enumeration commands.
- Wordlists used.
- Extensions tested.
- Discovered paths.
- Manual verification results.
- Interesting observations.
- Limitations and conclusions.

---

## 14. Knowledge Check

Answer the following questions:

1. What is the main purpose of content discovery during a CTF?
2. Why should reconnaissance happen before large-scale enumeration?
3. How does targeted wordlist selection improve an assessment?
4. What does the `-x` option do?
5. What does the `-d` option control?
6. Why are backup files interesting during web enumeration?
7. How can a generic response create false positives?
8. Why should discovered paths be manually inspected?
9. What is the difference between a confirmed observation and an assumption?
10. Why should scan results be documented?
11. What is the advantage of saving results in NDJSON format?
12. Why is request rate control important?

---

## 15. Completion Checklist

- [ ] Prepared the local CTF environment.
- [ ] Inspected the target manually.
- [ ] Performed initial content discovery.
- [ ] Created a targeted directory wordlist.
- [ ] Created a file-focused wordlist.
- [ ] Tested relevant file extensions.
- [ ] Performed recursive enumeration.
- [ ] Combined enumeration options.
- [ ] Investigated potentially interesting resources.
- [ ] Compared responses with nonexistent paths.
- [ ] Saved and reviewed scan results.
- [ ] Completed all practical challenges.
- [ ] Prepared a CTF assessment report.
- [ ] Answered the knowledge check.

---

## Key Takeaways

- CTF content discovery requires a structured and evidence-driven approach.
- Initial reconnaissance helps guide wordlist selection.
- Targeted wordlists can improve enumeration efficiency.
- Extension discovery tests candidate filenames.
- Recursive enumeration helps reveal nested resources.
- Response filtering can reduce noise, but incorrect filters can hide useful results.
- Every interesting discovery requires manual validation.
- Documentation makes findings reproducible and easier to investigate.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
