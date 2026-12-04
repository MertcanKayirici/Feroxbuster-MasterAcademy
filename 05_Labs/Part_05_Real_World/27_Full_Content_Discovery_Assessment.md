
# Lab 27 — Full Content Discovery Assessment

## 1. Lab Overview

This lab brings together the techniques covered throughout the Real-World Assessment section.

You will perform a structured content discovery assessment against the local web application, combining:

- Directory enumeration.
- File discovery.
- Extension discovery.
- Recursive scanning.
- CMS content discovery.
- API endpoint discovery.
- Authenticated discovery concepts.
- Response filtering.
- Scan configuration.
- Result verification.
- Evidence collection.
- Assessment reporting.

The objective is not simply to discover as many paths as possible.

The objective is to conduct a repeatable, organized, and evidence-based content discovery assessment.

### Learning Objectives

By the end of this lab, you should be able to:

- Define an assessment scope.
- Identify application entry points.
- Build an appropriate wordlist strategy.
- Perform multi-stage content discovery.
- Combine Feroxbuster techniques.
- Analyze and verify discovered resources.
- Identify limitations and potential false positives.
- Preserve structured scan evidence.
- Produce a final content discovery report.

---

## 2. Assessment Scenario

You have been authorized to assess a locally hosted web application.

The application contains several functional areas:

```text
http://127.0.0.1:8000/
│
├── Public Website
│   ├── index.html
│   ├── about.html
│   └── contact.html
│
├── Documentation
│   └── docs/
│       ├── index.html
│       ├── getting-started.html
│       └── api.html
│
├── Administration
│   └── admin/
│       ├── index.html
│       └── dashboard.html
│
├── Backup
│   └── backup/
│       └── old-site.html
│
├── API
│   └── api/
│       ├── status.json
│       ├── health.json
│       └── v1/
│           ├── version.json
│           ├── users/
│           │   └── list.json
│           └── products/
│               └── list.json
│
├── Uploads
│   └── uploads/
│       └── sample.txt
│
├── Internal Resources
│   └── internal/
│       └── reports/
│           └── quarterly.html
│
└── CMS Simulation
    └── cms-demo/
        ├── wp-login.php
        ├── wp-admin/
        ├── wp-content/
        └── wp-includes/
```

This is a controlled local environment.

The CMS and API structures are static simulations. They do not implement the full behavior of a production CMS or dynamic REST API.

### Assessment Scope

| Parameter | Value |
|---|---|
| Target | `http://127.0.0.1:8000` |
| Target Type | Local web application |
| Tool | Feroxbuster |
| Assessment | Content discovery |
| Authorization | Explicit local lab environment |
| Objective | Discover and document accessible resources |

---

## 3. Prepare the Environment

### 3.1 Start the Web Server

Open a terminal:

```bash
cd ~/feroxbuster-lab/public
```

Start the server:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Keep this terminal open.

### 3.2 Verify Connectivity

Open another terminal:

```bash
curl -I http://127.0.0.1:8000/
```

Expected result:

```text
HTTP/1.0 200 OK
```

The exact response headers may vary.

### 3.3 Define Assessment Variables

```bash
TARGET="http://127.0.0.1:8000"
BASE="$HOME/feroxbuster-lab"
WORDLIST="$BASE/wordlists/large-assessment"
RESULTS="$BASE/results/full-assessment"
```

Create the results directory:

```bash
mkdir -p "$RESULTS"
```

### 3.4 Verify Existing Wordlists

```bash
find "$WORDLIST" -maxdepth 1 -type f -print
```

If you completed Lab 26, you should have:

```text
general.txt
documentation.txt
api.txt
admin.txt
files.txt
```

### 3.5 Verify the Target Structure

```bash
find "$BASE/public" -maxdepth 4 -type f -print
```

Review the output before starting the assessment.

---

## 4. Stage 1 — Initial Application Reconnaissance

Before running extensive scans, collect basic information about the target.

### 4.1 Inspect the Root Page

```bash
curl -i "$TARGET/"
```

Observe:

- HTTP status code.
- Response headers.
- Content type.
- Page content.
- Server response behavior.

### 4.2 Inspect Common Application Resources

```bash
curl -I "$TARGET/robots.txt"
```

```bash
curl -I "$TARGET/sitemap.xml"
```

A missing resource is also useful information.

Do not assume that either file exists.

### 4.3 Inspect the Main HTML Page

```bash
curl -s "$TARGET/" | head -n 40
```

Look for:

- Navigation links.
- Referenced resources.
- Application sections.
- JavaScript files.
- CSS files.
- Links to documentation or APIs.

### 4.4 Create a Reconnaissance Record

Create:

```bash
cat > "$RESULTS/reconnaissance.txt" <<'EOF'
Target: http://127.0.0.1:8000
Assessment Type: Full Content Discovery

Initial Observations:
- Root page inspected.
- HTTP response inspected.
- Common metadata paths checked.
- Application structure reviewed.

Additional Observations:
EOF
```

Update the record with your actual observations.

---

## 5. Stage 2 — General Directory Discovery

Start with a broad directory discovery scan.

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST/general.txt" \
  -t 20 \
  -o "$RESULTS/01-general-discovery.txt"
```

Review the output:

```bash
cat "$RESULTS/01-general-discovery.txt"
```

### Record the Findings

Create a list of discovered paths.

Pay attention to:

- `/docs`
- `/admin`
- `/backup`
- `/api`
- `/uploads`
- `/internal`
- `/cms-demo`

These are expected candidates in the prepared environment, but your actual results depend on the wordlist and server configuration.

### Analysis

Answer:

1. Which paths were discovered?
2. Which paths returned HTTP 200?
3. Were any redirects observed?
4. Were any expected paths missing?
5. Did the scan identify additional directories through recursion?

---

## 6. Stage 3 — Recursive Directory Enumeration

The initial scan identifies potential directories.

Now investigate their contents.

### 6.1 Recursive Discovery

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST/general.txt" \
  -d 3 \
  -t 20 \
  -o "$RESULTS/02-recursive-discovery.txt"
```

### 6.2 Review Nested Resources

```bash
cat "$RESULTS/02-recursive-discovery.txt"
```

Look for nested paths such as:

```text
/docs/getting-started.html
/docs/api.html
/admin/dashboard.html
/internal/reports/
```

The actual output depends on which candidates are present in the wordlist and which directories are reached during recursion.

### 6.3 Investigate a Discovered Directory Separately

For example:

```bash
feroxbuster -u "$TARGET/docs" \
  -w "$WORDLIST/documentation.txt" \
  -d 2 \
  -o "$RESULTS/02-documentation-recursive.txt"
```

### Analysis

Explain:

- Why recursive scanning is useful.
- How recursion increases request volume.
- Why a maximum depth should be selected deliberately.
- Why a separate scan of an interesting directory may be useful.

---

## 7. Stage 4 — File and Extension Discovery

Directory discovery alone does not reveal every possible file.

Use a file-oriented wordlist and extension discovery.

### 7.1 Discover HTML, TXT, and JSON Files

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST/files.txt" \
  -x html,txt,json \
  -t 20 \
  -o "$RESULTS/03-file-discovery.txt"
```

### 7.2 Inspect Results

```bash
cat "$RESULTS/03-file-discovery.txt"
```

### 7.3 Understand Extension Appending

The `-x` option appends extensions to wordlist entries.

For example, a wordlist entry:

```text
status
```

with:

```bash
-x json,txt
```

can generate candidates such as:

```text
/status.json
/status.txt
```

It does not automatically discover every possible filename on the server.

The filename candidates must come from the wordlist or another discovery mechanism.

### Analysis

Answer:

1. Which extensions produced useful results?
2. Were any resources missed by directory-only discovery?
3. Why does wordlist content matter when using `-x`?
4. When would a dedicated file wordlist be more effective?

---

## 8. Stage 5 — Documentation Discovery

Documentation directories may contain useful information about application functionality.

Run a focused scan:

```bash
feroxbuster -u "$TARGET/docs" \
  -w "$WORDLIST/documentation.txt" \
  -d 2 \
  -x html,txt \
  -o "$RESULTS/04-documentation.txt"
```

Review the results:

```bash
cat "$RESULTS/04-documentation.txt"
```

Verify selected resources:

```bash
curl -i "$TARGET/docs/"
```

```bash
curl -i "$TARGET/docs/getting-started.html"
```

```bash
curl -i "$TARGET/docs/api.html"
```

### Investigation Questions

- Does the documentation expose application structure?
- Are API-related paths referenced?
- Are there links to other application areas?
- Can documentation help improve the next wordlist?

Document your observations without assuming that every discovered file contains sensitive information.

---

## 9. Stage 6 — API Endpoint Discovery

The local application contains a static API-like directory.

Run:

```bash
feroxbuster -u "$TARGET/api" \
  -w "$WORDLIST/api.txt" \
  -d 3 \
  -x json,html \
  -o "$RESULTS/05-api-discovery.txt"
```

Review:

```bash
cat "$RESULTS/05-api-discovery.txt"
```

### 9.1 Verify API-Like Resources

```bash
curl -i "$TARGET/api/status.json"
```

```bash
curl -i "$TARGET/api/health.json"
```

```bash
curl -i "$TARGET/api/v1/version.json"
```

### 9.2 Inspect JSON Content

```bash
curl -s "$TARGET/api/status.json" | python3 -m json.tool
```

Repeat for other discovered JSON resources.

### Important

Feroxbuster discovers paths and files.

It does not automatically understand the business logic of an API.

A discovered JSON file is not proof that a dynamic API endpoint exists.

Further API testing requires appropriate tools and a separate assessment methodology.

---

## 10. Stage 7 — CMS Content Discovery

The local environment contains a WordPress-like static simulation.

Target:

```text
http://127.0.0.1:8000/cms-demo
```

Run:

```bash
feroxbuster -u "$TARGET/cms-demo" \
  -w "$WORDLIST/general.txt" \
  -d 4 \
  -x php,txt,html \
  -o "$RESULTS/06-cms-discovery.txt"
```

Review:

```bash
cat "$RESULTS/06-cms-discovery.txt"
```

### 10.1 Verify Known CMS-Like Paths

```bash
curl -I "$TARGET/cms-demo/wp-login.php"
```

```bash
curl -I "$TARGET/cms-demo/wp-admin/admin.php"
```

```bash
curl -I "$TARGET/cms-demo/wp-content/themes/theme-info.txt"
```

```bash
curl -I "$TARGET/cms-demo/wp-content/plugins/plugin-info.txt"
```

### 10.2 Investigate the Results

Look for:

- Login-related resources.
- Administrative paths.
- Theme-related files.
- Plugin-related files.
- Upload directories.
- Version information.

### Important

This is a static simulation.

Discovering a WordPress-like path does not establish that WordPress is installed.

A real CMS assessment should also include technology identification and application-specific testing.

---

## 11. Stage 8 — Administrative Path Discovery

Perform a focused administrative discovery scan.

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST/admin.txt" \
  -d 3 \
  -x html,php,txt \
  -o "$RESULTS/07-administration.txt"
```

Review:

```bash
cat "$RESULTS/07-administration.txt"
```

Verify selected results:

```bash
curl -I "$TARGET/admin/"
```

```bash
curl -I "$TARGET/admin/dashboard.html"
```

### Investigation

Record:

- Discovered administrative paths.
- HTTP status codes.
- Redirects.
- Response behavior.
- Whether authentication appears to be required.

A discovered administrative path does not mean that the resource is accessible to unauthorized users in a real application.

---

## 12. Stage 9 — Authenticated Content Discovery

Some applications expose additional resources after authentication.

Feroxbuster can send cookies and custom headers during content discovery.

The existing cookie lab environment uses:

```text
Target: http://127.0.0.1:8003
Username: academy
Password: academy-demo
Cookie: LABSESSID
```

The protected resources include:

```text
/dashboard
/admin
/profile
```

### 12.1 Start the Cookie Lab Server

Use the environment created in Lab 18.

Follow its setup instructions to start the server.

### 12.2 Obtain a Valid Session

Authenticate using the login mechanism documented in the cookie lab.

Inspect `cookie_server.py` to identify the actual POST parameter names and authentication behavior.

Do not assume the form field names.

### 12.3 Run an Authenticated Scan

After obtaining a valid session cookie, use:

```bash
feroxbuster -u "http://127.0.0.1:8003" \
  -w "$WORDLIST/general.txt" \
  -b "LABSESSID=YOUR_SESSION_VALUE" \
  -o "$RESULTS/08-authenticated-discovery.txt"
```

Replace `YOUR_SESSION_VALUE` with the actual session value.

Do not place real session credentials in a public repository.

### 12.4 Compare Authenticated and Unauthenticated Results

Perform a second scan without the cookie.

Compare:

- Status codes.
- Response sizes.
- Discovered paths.
- Redirect behavior.
- Access restrictions.

### Important

A valid cookie may not be sufficient for every application.

Some applications also require CSRF tokens, additional headers, or other session-related information.

---

## 13. Stage 10 — Filtering and Response Analysis

Large discovery assessments can generate noisy results.

Filtering should be based on observed target behavior.

### 13.1 Preserve an Unfiltered Baseline

The previous stages already created unfiltered result files.

Keep them unchanged.

### 13.2 Apply Status Filtering

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST/general.txt" \
  -C 404 \
  -o "$RESULTS/09-status-filtered.txt"
```

### 13.3 Apply Response Size Filtering

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST/general.txt" \
  -S 0 \
  -o "$RESULTS/09-size-filtered.txt"
```

### 13.4 Combine Filters

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST/general.txt" \
  -C 404 \
  -S 0 \
  -o "$RESULTS/09-combined-filtering.txt"
```

### 13.5 Compare the Results

Consider:

- Which responses were excluded?
- Did filtering remove useful results?
- Were there repeated response patterns?
- Did the target return identical content for different paths?

Do not apply filters simply because they reduce output.

A filter is useful only when it improves the accuracy and relevance of the assessment.

---

## 14. Stage 11 — Investigate Wildcard Responses

Some web applications return similar responses for nonexistent paths.

This behavior can create false positives during content discovery.

Use the wildcard test server from Lab 15:

```text
http://127.0.0.1:8001
```

Run:

```bash
feroxbuster -u "http://127.0.0.1:8001" \
  -w "$WORDLIST/general.txt" \
  -o "$RESULTS/10-wildcard-test.txt"
```

Observe how Feroxbuster handles the repeated responses.

### 14.1 Investigate Automatic Filtering

Compare with:

```bash
feroxbuster -u "http://127.0.0.1:8001" \
  -w "$WORDLIST/general.txt" \
  --dont-filter \
  -o "$RESULTS/10-wildcard-unfiltered.txt"
```

`--dont-filter` disables automatic wildcard response filtering.

It does not disable manually configured filters.

### Analysis

Explain:

1. Why can wildcard responses produce false positives?
2. How does automatic wildcard handling help?
3. Why might disabling automatic filtering be useful for troubleshooting?
4. Why should wildcard behavior be understood before interpreting results?

---

## 15. Stage 12 — Configure a Controlled Assessment

A complete assessment should use deliberate scanning parameters.

Example configuration:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST/general.txt" \
  -t 15 \
  -L 2 \
  --rate-limit 10 \
  -d 3 \
  -C 404 \
  -o "$RESULTS/11-controlled-assessment.txt"
```

### Configuration Breakdown

| Option | Purpose |
|---|---|
| `-u` | Target URL |
| `-w` | Wordlist |
| `-t` | Concurrent threads |
| `-L` | Maximum concurrent directory scans |
| `--rate-limit` | Request rate limit per directory scan |
| `-d` | Maximum recursion depth |
| `-C` | Status codes to exclude |
| `-o` | Output file |

### Important

The rate limit applies per directory scan.

Concurrent directory scans can increase aggregate request traffic.

The selected values are examples for this controlled lab, not universal production recommendations.

Always consider target capacity and authorization constraints.

---

## 16. Stage 13 — Generate Structured Output

Feroxbuster supports newline-delimited JSON output.

Run:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST/general.txt" \
  --json \
  -o "$RESULTS/12-structured.json"
```

Inspect the first records:

```bash
head -n 10 "$RESULTS/12-structured.json"
```

Validate the JSON lines:

```bash
python3 - "$RESULTS/12-structured.json" <<'PY'
import json
import sys

path = sys.argv[1]

with open(path, encoding="utf-8") as file:
    for number, line in enumerate(file, start=1):
        try:
            json.loads(line)
        except json.JSONDecodeError as error:
            print(f"Line {number}: {error}")
PY
```

### Why Structured Output?

NDJSON can be processed by:

- Python scripts.
- Log processing tools.
- Data analysis workflows.
- Custom reporting utilities.

It is particularly useful when an assessment produces a large number of results.

---

## 17. Stage 14 — Verify Discovered Resources

Discovery results should be verified.

A scan result is evidence of a response, not necessarily evidence of a meaningful application resource.

### 17.1 Select Interesting Results

Choose at least five paths from your scan output.

### 17.2 Verify Them with curl

Example:

```bash
curl -i "$TARGET/docs/"
```

```bash
curl -i "$TARGET/admin/"
```

```bash
curl -i "$TARGET/api/status.json"
```

### 17.3 Record the Results

For every selected resource, record:

- Requested URL.
- HTTP status code.
- Content type.
- Response size.
- Redirect behavior.
- Whether the resource was confirmed.

### 17.4 Distinguish Discovery from Verification

| Discovery | Verification |
|---|---|
| Feroxbuster identifies a response. | curl retrieves the resource directly. |
| Results may contain false positives. | Response content can be inspected. |
| Useful for broad enumeration. | Useful for validating individual findings. |

Do not label a resource as sensitive or vulnerable without sufficient evidence.

---

## 18. Stage 15 — Organize Assessment Evidence

A professional assessment should preserve its evidence in a predictable structure.

Recommended layout:

```text
full-assessment/
│
├── reconnaissance.txt
│
├── 01-general-discovery.txt
├── 02-recursive-discovery.txt
├── 02-documentation-recursive.txt
├── 03-file-discovery.txt
├── 04-documentation.txt
├── 05-api-discovery.txt
├── 06-cms-discovery.txt
├── 07-administration.txt
├── 08-authenticated-discovery.txt
├── 09-status-filtered.txt
├── 09-size-filtered.txt
├── 09-combined-filtering.txt
├── 10-wildcard-test.txt
├── 10-wildcard-unfiltered.txt
├── 11-controlled-assessment.txt
├── 12-structured.json
│
├── verified-resources.txt
└── assessment-report.md
```

List all files:

```bash
find "$RESULTS" -maxdepth 1 -type f -print
```

Inspect output sizes:

```bash
du -h "$RESULTS"/*
```

Count lines:

```bash
wc -l "$RESULTS"/*.txt
```

### Evidence Handling

Remember:

- Preserve original scan outputs.
- Avoid overwriting earlier evidence.
- Record the command used for each scan.
- Keep timestamps where possible.
- Protect session cookies and authentication data.
- Review debug logs before sharing them.
- Never publish sensitive target information without authorization.

---

## 19. Stage 16 — Create the Final Assessment Report

Create a report:

```bash
cat > "$RESULTS/assessment-report.md" <<'EOF'
# Full Content Discovery Assessment Report

## 1. Assessment Overview

Target:
http://127.0.0.1:8000

Tool:
Feroxbuster

Assessment Type:
Web Content Discovery

Authorization:
Local controlled lab environment

## 2. Assessment Scope

Document the application areas included in the assessment.

## 3. Methodology

Describe the discovery stages:

- Initial reconnaissance
- General directory discovery
- Recursive enumeration
- File and extension discovery
- Documentation discovery
- API discovery
- CMS discovery
- Administrative path discovery
- Filtering and response analysis
- Resource verification

## 4. Scan Configuration

Record:

- Wordlists
- Thread count
- Scan limit
- Rate limit
- Recursion depth
- Status filters
- Output formats

## 5. Findings

Document verified resources.

## 6. Observations

Describe:

- Interesting application areas
- Response behavior
- Redirects
- Wildcard behavior
- Potential false positives
- Authentication requirements

## 7. Limitations

Document:

- Wordlist limitations
- Static simulation limitations
- Authentication limitations
- Scan coverage limitations
- Unverified resources

## 8. Conclusion

Summarize the assessment results and recommended next steps.
EOF
```

Open the report:

```bash
nano "$RESULTS/assessment-report.md"
```

Replace the placeholders with your actual observations.

Do not invent findings.

---

## 20. Practical Assessment Challenge

Complete the following challenge without copying the commands from earlier sections.

### Challenge 1 — Reconnaissance

Inspect the target and identify its main application areas.

### Challenge 2 — Wordlist Strategy

Select suitable wordlists for:

- General directories.
- Documentation.
- APIs.
- CMS resources.
- Files.

Explain why you selected each one.

### Challenge 3 — General Discovery

Perform an initial scan and identify accessible paths.

### Challenge 4 — Recursive Discovery

Investigate nested resources.

Choose an appropriate recursion depth.

### Challenge 5 — Specialized Discovery

Perform separate scans for API, documentation, and CMS-related resources.

### Challenge 6 — Authentication

Use the cookie lab environment to compare authenticated and unauthenticated discovery.

### Challenge 7 — Filtering

Identify unnecessary responses and apply appropriate filters.

Preserve the original output.

### Challenge 8 — Wildcard Analysis

Use the wildcard test server to investigate false positives.

### Challenge 9 — Structured Results

Export NDJSON and process its records.

### Challenge 10 — Verification

Select at least five discovered resources and verify them independently.

### Challenge 11 — Reporting

Prepare a final report with evidence and limitations.

### Challenge 12 — Independent Explanation

Explain the complete assessment workflow without referring to the commands.

You should be able to explain why each stage exists and when it is useful.

---

## 21. Knowledge Check

Answer these questions before completing the lab.

1. What is the difference between content discovery and vulnerability assessment?
2. Why should reconnaissance precede extensive enumeration?
3. Why is one generic wordlist insufficient for every application?
4. How does recursive enumeration work?
5. What does the `-x` option do?
6. Why can file discovery miss resources?
7. What is the difference between a static API simulation and a dynamic API?
8. Why should CMS-related findings be verified?
9. How does Feroxbuster send authentication cookies?
10. Why should authentication tokens not be committed to GitHub?
11. Why should unfiltered results be preserved?
12. What is a wildcard response?
13. What does `--dont-filter` change?
14. How do `-t` and `-L` differ?
15. How does `--rate-limit` behave across concurrent directory scans?
16. Why should scan depth be controlled?
17. What is NDJSON?
18. Why is resource verification necessary?
19. What makes an assessment report reproducible?
20. Why should limitations be documented?
21. What is the difference between a discovered path and a confirmed security finding?
22. Why is evidence important during a security assessment?

---

## 22. Lab Completion Criteria

This lab is complete when:

- You have started and verified the local target.
- You have documented the assessment scope.
- You have completed initial reconnaissance.
- You have performed general directory discovery.
- You have performed recursive enumeration.
- You have discovered files and extensions.
- You have assessed documentation resources.
- You have enumerated API-like resources.
- You have examined CMS-like resources.
- You have investigated administrative paths.
- You have compared authenticated and unauthenticated discovery.
- You have applied appropriate response filters.
- You have investigated wildcard responses.
- You have configured controlled scan parameters.
- You have generated structured output.
- You have verified selected resources.
- You have organized assessment evidence.
- You have written a final report.
- You can explain the complete workflow independently.

---

## 23. Part 05 Completion

You have completed the Real-World Assessment section.

The five main areas covered in this part were:

| Lab | Topic |
|---|---|
| 22 | Web Application Assessment |
| 23 | CMS Content Discovery |
| 24 | API Endpoint Discovery |
| 25 | Authenticated Web Assessment |
| 26 | Large Web Application Assessment |
| 27 | Full Content Discovery Assessment |

You should now understand how to apply Feroxbuster in a structured content discovery workflow.

The next section focuses on practical CTF and Hack The Box environments.

---

## 24. Next Section

**Part 06 — CTF and Hack The Box**

You will practice:

- Web enumeration fundamentals.
- Hidden content discovery.
- TryHackMe lab environments.
- Hack The Box web enumeration.
- CTF-oriented content discovery.

The goal is to apply your knowledge to realistic, authorized training environments.

---

## References

- [Feroxbuster — Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster — Command-Line Options](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster — GitHub Repository](https://github.com/epi052/feroxbuster)
- [OWASP — Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP — Web Security Testing Guide: Information Gathering](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/)
- [Python — JSON Documentation](https://docs.python.org/3/library/json.html)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
