
# Lab 28 — Web Enumeration Basics

## 1. Lab Overview

Content discovery is an important part of web enumeration during Capture The Flag (CTF) exercises and authorized penetration testing labs.

In these environments, web servers may expose:

- Hidden directories.
- Unlinked files.
- Administrative interfaces.
- Application documentation.
- Backup files.
- Configuration-related resources.
- API paths.
- Login pages.
- Additional application functionality.

Feroxbuster helps identify these resources by sending HTTP requests using wordlists and analyzing server responses.

In this lab, you will learn how to approach web enumeration systematically, interpret discovery results, and use Feroxbuster in a controlled CTF-style environment.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand the purpose of web enumeration in CTF environments.
- Perform initial web reconnaissance.
- Identify potential application entry points.
- Select appropriate wordlists.
- Discover hidden directories and files.
- Interpret HTTP response codes.
- Investigate redirects and response behavior.
- Use recursive enumeration effectively.
- Verify discovered resources.
- Document findings for further investigation.

---

## 2. Understanding Web Enumeration in CTFs

CTF environments often provide a target machine or web application with an intentionally exposed attack surface.

The objective of enumeration is to understand what the target exposes before deciding which areas require further investigation.

A typical web enumeration workflow looks like this:

```text
Target Discovery
       |
       v
Initial HTTP Reconnaissance
       |
       v
Identify Application Structure
       |
       v
Directory and File Discovery
       |
       v
Recursive Enumeration
       |
       v
Response Verification
       |
       v
Identify Interesting Resources
       |
       v
Further Investigation
```

### 2.1 Common Discovery Targets

| Resource | Why It Matters |
|---|---|
| `/admin` | May expose an administrative interface |
| `/login` | May reveal an authentication entry point |
| `/backup` | May contain old application files |
| `/uploads` | May expose uploaded content |
| `/docs` | May contain application documentation |
| `/api` | May expose API-related resources |
| `/config` | May reveal configuration-related paths |
| `/robots.txt` | May disclose paths intentionally excluded from crawlers |
| `/sitemap.xml` | May list publicly accessible URLs |

These are examples of common paths, not guaranteed findings.

A discovered path is not automatically a vulnerability.

---

## 3. Prepare the Lab Environment

We will use the existing local Feroxbuster lab environment to simulate a CTF-style target.

### 3.1 Start the Web Server

Open a terminal:

```bash
cd ~/feroxbuster-lab/public
```

Start the server:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Keep the server running.

### 3.2 Define the Target

Open another terminal:

```bash
TARGET="http://127.0.0.1:8000"
```

### 3.3 Verify Connectivity

```bash
curl -I "$TARGET/"
```

Expected result:

```text
HTTP/1.0 200 OK
```

The exact headers may vary.

### 3.4 Create a Results Directory

```bash
RESULTS="$HOME/feroxbuster-lab/results/ctf-basics"
mkdir -p "$RESULTS"
```

### 3.5 Verify Feroxbuster

```bash
feroxbuster --version
```

Inspect available options:

```bash
feroxbuster --help
```

---

## 4. Stage 1 — Initial HTTP Reconnaissance

Before running Feroxbuster, inspect the target manually.

### 4.1 Inspect the Root Response

```bash
curl -i "$TARGET/"
```

Observe:

- HTTP status code.
- Response headers.
- Content type.
- Server information, if disclosed.
- HTML content.
- Redirect behavior.

### 4.2 Inspect the HTML Source

```bash
curl -s "$TARGET/" | head -n 60
```

Look for:

- Navigation links.
- Referenced CSS files.
- JavaScript files.
- Application paths.
- Comments.
- References to other resources.

### 4.3 Check Common Metadata Files

```bash
curl -i "$TARGET/robots.txt"
```

```bash
curl -i "$TARGET/sitemap.xml"
```

These requests may return `404` if the resources do not exist.

Do not assume that every web application provides these files.

### 4.4 Record Initial Observations

Create a reconnaissance file:

```bash
cat > "$RESULTS/reconnaissance.txt" <<'EOF'
# Initial Web Reconnaissance

Target: http://127.0.0.1:8000

## Observations

- Root page inspected.
- HTTP response headers inspected.
- HTML source inspected.
- robots.txt checked.
- sitemap.xml checked.

## Additional Notes
EOF
```

Update the file with your actual observations.

---

## 5. Stage 2 — Identify the Application Surface

Before choosing a wordlist, identify the areas that may require enumeration.

For example:

```text
Web Application
│
├── Public Pages
│   ├── About
│   └── Contact
│
├── Documentation
│   └── Docs
│
├── Administration
│   └── Admin
│
├── API
│   └── API Resources
│
├── Static Resources
│   └── Assets
│
└── Additional Content
    ├── Backup
    ├── Uploads
    └── Internal
```

### 5.1 Review the Local Application

Inspect the lab directory:

```bash
find ~/feroxbuster-lab/public -maxdepth 3 -type f -print
```

Compare the physical structure with the resources visible from the web server.

### Important

The filesystem listing is available because this is your own local lab.

During a remote CTF, you generally do not have direct access to the target's filesystem.

You must infer the application structure from authorized network responses and other available evidence.

---

## 6. Stage 3 — Basic Directory Discovery

Start with a general wordlist.

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  -o "$RESULTS/01-directory-discovery.txt"
```

Inspect the output:

```bash
cat "$RESULTS/01-directory-discovery.txt"
```

### 6.1 Interpret the Results

Pay attention to:

- Discovered URLs.
- HTTP status codes.
- Response sizes.
- Redirects.
- Directory paths.
- File extensions.

Example result interpretation:

| Status | General Meaning |
|---|---|
| `200` | The server returned a successful response |
| `301` | Permanent redirect |
| `302` | Temporary redirect |
| `401` | Authentication required |
| `403` | Access forbidden |
| `404` | Resource not found |

The exact meaning of a response depends on the application and server configuration.

For example, a `403` response may indicate that a resource exists but access is restricted. It can also be produced by a server rule or security control.

### 6.2 Record Interesting Paths

Create a list of resources that deserve further investigation.

```bash
nano "$RESULTS/interesting-paths.txt"
```

Example:

```text
/docs/
/admin/
/api/
/backup/
/uploads/
```

Only include paths that you actually discovered or independently verified.

---

## 7. Stage 4 — Discover Hidden Files

Directory discovery is only one part of web enumeration.

Files can also reveal application functionality and additional resources.

### 7.1 Use a File Wordlist

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/files.txt \
  -x html,txt,json \
  -o "$RESULTS/02-file-discovery.txt"
```

### 7.2 Understand Extension Discovery

The `-x` option appends extensions to wordlist entries.

For example:

```text
index
config
backup
```

With:

```bash
-x html,txt,json
```

Feroxbuster can test candidates such as:

```text
/index.html
/index.txt
/index.json
/config.html
/config.txt
/config.json
```

It does not automatically discover every possible filename.

The base filename must be represented by a wordlist entry or reached through another discovery mechanism.

### 7.3 Investigate File Responses

Use `curl` to inspect selected results:

```bash
curl -i "$TARGET/docs/index.html"
```

```bash
curl -i "$TARGET/api/status.json"
```

```bash
curl -i "$TARGET/uploads/sample.txt"
```

Adjust the paths according to your actual findings.

### Analysis

Answer:

1. Why are file wordlists important?
2. What does extension discovery actually test?
3. Why should discovered files be inspected individually?
4. Can an HTTP 200 response guarantee that a file contains useful information?

---

## 8. Stage 5 — Recursive Enumeration

A CTF target may contain nested directories.

Recursive enumeration helps investigate discovered directories automatically.

### 8.1 Run a Recursive Scan

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  -d 3 \
  -t 20 \
  -o "$RESULTS/03-recursive-discovery.txt"
```

### 8.2 Inspect Nested Results

```bash
cat "$RESULTS/03-recursive-discovery.txt"
```

Look for resources such as:

```text
/docs/getting-started.html
/docs/api.html
/admin/dashboard.html
/internal/reports/
```

The actual results depend on the available candidates and discovered directories.

### 8.3 Investigate a Specific Directory

If `/docs/` is discovered, run a focused scan:

```bash
feroxbuster -u "$TARGET/docs" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/documentation.txt \
  -d 2 \
  -o "$RESULTS/03-docs-recursive.txt"
```

### 8.4 Control Recursion

Use:

```bash
-d 2
```

to limit recursion depth.

Use:

```bash
--no-recursion
```

to disable recursive scanning.

### Analysis

Explain:

- Why recursive discovery is useful.
- Why unlimited or unnecessarily deep recursion can be inefficient.
- When a focused scan is preferable.
- How recursion affects request volume.

---

## 9. Stage 6 — Investigate Interesting Resources

Not every discovered path deserves equal attention.

Prioritize resources based on their relevance to the application.

### 9.1 Documentation

```bash
curl -i "$TARGET/docs/"
```

Questions:

- Does the documentation reveal application features?
- Does it reference other URLs?
- Does it describe API resources?
- Does it expose additional directory names?

### 9.2 Administration

```bash
curl -i "$TARGET/admin/"
```

Questions:

- Does the path redirect?
- Does it display an administrative page?
- Does it require authentication?
- Does the server return an access-denied response?

### 9.3 Backup Resources

```bash
curl -i "$TARGET/backup/"
```

Questions:

- Is the resource accessible?
- Does it expose old application content?
- Are there references to additional files?

### 9.4 API Resources

```bash
curl -i "$TARGET/api/"
```

Questions:

- Does the path expose documentation?
- Are JSON resources available?
- Are there versioned API directories?

### Important

Do not attempt to access or retrieve information outside the authorized scope of a CTF or assessment.

Discovery should be followed by careful verification, not uncontrolled exploration.

---

## 10. Stage 7 — Use a Focused Wordlist Strategy

A common mistake is using the same wordlist for every application area.

A better approach is to select wordlists according to the target.

### 10.1 General Discovery

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  -o "$RESULTS/04-general-focused.txt"
```

### 10.2 Documentation Discovery

```bash
feroxbuster -u "$TARGET/docs" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/documentation.txt \
  -o "$RESULTS/04-documentation-focused.txt"
```

### 10.3 API Discovery

```bash
feroxbuster -u "$TARGET/api" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/api.txt \
  -x json \
  -o "$RESULTS/04-api-focused.txt"
```

### 10.4 Administrative Discovery

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/admin.txt \
  -o "$RESULTS/04-admin-focused.txt"
```

### Wordlist Selection Principles

Consider:

- Application type.
- Technology clues.
- Existing directory names.
- Naming conventions.
- File extensions.
- Scope and assessment constraints.

A focused wordlist can improve relevance, but it may also miss resources that are not represented in its entries.

---

## 11. Stage 8 — Understand False Positives

A discovery result should not automatically be treated as a valid resource.

Some applications return similar responses for nonexistent paths.

This behavior is commonly associated with wildcard responses or custom error pages.

### 11.1 Test the Wildcard Environment

Use the existing wildcard server:

```text
http://127.0.0.1:8001
```

Run:

```bash
feroxbuster -u "http://127.0.0.1:8001" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  -o "$RESULTS/05-wildcard-test.txt"
```

### 11.2 Compare Response Behavior

Observe:

- Status codes.
- Response sizes.
- Similarity between responses.
- Automatic wildcard filtering.

### 11.3 Disable Automatic Wildcard Filtering

For troubleshooting:

```bash
feroxbuster -u "http://127.0.0.1:8001" \
  -w ~/feroxbuster-lab/wordlists/large-assessment/general.txt \
  --dont-filter \
  -o "$RESULTS/05-wildcard-unfiltered.txt"
```

`--dont-filter` disables automatic wildcard response filtering.

It does not disable manually configured filters.

### Analysis

Answer:

1. What is a false positive in content discovery?
2. Why can custom error pages cause misleading results?
3. Why is response verification necessary?
4. When might disabling automatic filtering help?

---

## 12. Stage 9 — Verify Results Independently

Feroxbuster identifies responses that match its discovery process.

You should verify important findings independently.

### 12.1 Select Five Results

Choose five discovered paths.

### 12.2 Inspect Their HTTP Responses

For each path:

```bash
curl -i "http://127.0.0.1:8000/REPLACE_WITH_PATH"
```

Replace the example path with an actual result.

### 12.3 Inspect Response Headers

```bash
curl -I "http://127.0.0.1:8000/REPLACE_WITH_PATH"
```

### 12.4 Record the Evidence

For each resource, document:

| Field | Description |
|---|---|
| URL | Discovered resource |
| Status | HTTP response code |
| Content Type | Response media type |
| Size | Response size |
| Verification | Whether direct inspection confirmed the resource |
| Notes | Additional observations |

### Important

A successful response does not necessarily mean the resource is sensitive, misconfigured, or vulnerable.

Further testing requires separate evidence.

---

## 13. Stage 10 — Create a CTF Enumeration Checklist

Use this checklist during authorized CTF exercises.

### Initial Reconnaissance

- [ ] Confirm the target URL.
- [ ] Verify HTTP connectivity.
- [ ] Inspect response headers.
- [ ] Inspect the root page.
- [ ] Review HTML source.
- [ ] Check common metadata resources.

### Content Discovery

- [ ] Select an appropriate wordlist.
- [ ] Perform general directory discovery.
- [ ] Perform file discovery.
- [ ] Test relevant extensions.
- [ ] Investigate nested directories.
- [ ] Run focused scans against interesting paths.

### Response Analysis

- [ ] Review status codes.
- [ ] Investigate redirects.
- [ ] Compare response sizes.
- [ ] Check for wildcard behavior.
- [ ] Identify potential false positives.
- [ ] Verify interesting resources.

### Evidence and Reporting

- [ ] Save scan outputs.
- [ ] Record scan commands.
- [ ] Document discovered resources.
- [ ] Preserve relevant evidence.
- [ ] Record limitations.
- [ ] Summarize the enumeration process.

---

## 14. Practical CTF Challenge

Complete this exercise without copying the full commands from earlier sections.

### Challenge Scenario

You have been given access to a local web application.

Your objective is to identify its accessible content and prepare an enumeration report.

### Task 1 — Reconnaissance

Inspect the root page.

Identify useful information from its headers and HTML source.

### Task 2 — General Discovery

Select a wordlist and discover the main application directories.

### Task 3 — File Discovery

Perform file enumeration using at least three extensions.

### Task 4 — Recursive Discovery

Investigate nested application resources.

Choose an appropriate recursion depth.

### Task 5 — Focused Enumeration

Perform separate scans for:

- Documentation.
- API resources.
- Administrative paths.

### Task 6 — False Positive Investigation

Use the wildcard test server.

Explain how its responses differ from the normal target.

### Task 7 — Verification

Select five discovered resources and inspect them with `curl`.

### Task 8 — Reporting

Create a report containing:

- Target information.
- Reconnaissance observations.
- Wordlist selection.
- Scan configurations.
- Discovered paths.
- Verification results.
- Limitations.
- Final observations.

---

## 15. Knowledge Check

Answer these questions before continuing.

1. What is the purpose of web enumeration in a CTF?
2. Why should HTTP reconnaissance come before extensive content discovery?
3. What information can HTML source reveal?
4. What is the purpose of `robots.txt`?
5. What is the difference between directory discovery and file discovery?
6. What does the `-x` option do?
7. How does recursive enumeration work?
8. What does `-d` control?
9. What is the difference between a general and a focused wordlist?
10. What can an HTTP `403` response indicate?
11. Why should redirects be investigated?
12. What is a wildcard response?
13. What is a false positive in directory enumeration?
14. Why should discovered resources be verified?
15. Does HTTP `200` prove that a resource is important?
16. Why should scan results be saved?
17. Why should a CTF enumeration report include limitations?
18. What is the difference between discovering a path and identifying a vulnerability?

---

## 16. Lab Completion Criteria

This lab is complete when:

- You have started the local web application.
- You have verified target connectivity.
- You have performed initial HTTP reconnaissance.
- You have inspected HTML source.
- You have checked common metadata resources.
- You have performed general directory discovery.
- You have discovered files and extensions.
- You have performed recursive enumeration.
- You have investigated interesting resources.
- You have used focused wordlists.
- You have investigated wildcard responses.
- You have verified selected results independently.
- You have completed the CTF enumeration checklist.
- You have written an enumeration report.
- You can explain your methodology without relying on copied commands.

---

## 17. Next Lab

**Lab 29 — Hidden Content Discovery**

In the next lab, you will focus on discovering less obvious web resources.

Topics include:

- Hidden directory discovery.
- Backup and temporary file discovery.
- Alternative extensions.
- Nested path enumeration.
- Wordlist customization.
- Candidate prioritization.
- Response analysis.
- False positive reduction.
- Verification of discovered resources.

---

## References

- [Feroxbuster — Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster — Command-Line Options](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster — GitHub Repository](https://github.com/epi052/feroxbuster)
- [OWASP — Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP — Information Gathering](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/)
- [curl — Official Documentation](https://curl.se/docs/)
- [Python — HTTP Server Documentation](https://docs.python.org/3/library/http.server.html)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
