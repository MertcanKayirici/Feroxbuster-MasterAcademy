
# Lab 22 — Web Application Assessment

## 1. Lab Overview

In previous labs, you learned how to use Feroxbuster's individual features, including directory discovery, recursion, filtering, authentication, proxy configuration, and HTTPS support.

In a real assessment, these techniques are not used independently. They are combined into a structured workflow to discover application content, identify interesting endpoints, and document findings.

This lab introduces a practical web application assessment workflow using Feroxbuster.

You will assess a local web application, identify its directory structure, discover files, investigate nested paths, and organize your findings into a report.

### Learning Objectives

By the end of this lab, you should be able to:

- Define the scope of a web content discovery assessment.
- Identify the target application's structure.
- Select appropriate wordlists.
- Perform initial content discovery.
- Enumerate nested directories.
- Discover files using extensions.
- Apply filtering techniques.
- Investigate interesting responses.
- Save and organize scan results.
- Build a repeatable assessment workflow.
- Document findings professionally.

---

## 2. Assessment Scenario

You have been authorized to assess a local web application.

Your objective is to discover publicly accessible content and document the application's exposed structure.

The application is hosted locally and contains several directories, files, and nested resources.

### Assessment Target

```text
http://127.0.0.1:8000
```

### Scope

| Item | Value |
|---|---|
| Target | `127.0.0.1` |
| Protocol | HTTP |
| Port | `8000` |
| Application | Local test website |
| Tool | Feroxbuster |
| Assessment Type | Web content discovery |
| Authorization | Local controlled environment |

### Assessment Boundaries

For this exercise:

- Scan only the local target.
- Do not scan external websites.
- Do not attempt credential attacks.
- Do not modify or delete application data.
- Do not perform denial-of-service testing.
- Keep request rates appropriate for the local environment.

The objective is content discovery, not exploitation.

---

## 3. Prepare the Assessment Environment

### 3.1 Start the Web Server

Open a terminal:

```bash
cd ~/feroxbuster-lab/public
python3 -m http.server 8000 --bind 127.0.0.1
```

Keep the server running.

### 3.2 Verify Connectivity

Open another terminal:

```bash
curl -i http://127.0.0.1:8000/
```

You should receive an HTTP response from the local web server.

### 3.3 Define Assessment Variables

```bash
TARGET="http://127.0.0.1:8000"
WORDLIST="$HOME/feroxbuster-lab/wordlists/extended-directories.txt"
RESULTS="$HOME/feroxbuster-lab/results/web-assessment"
```

Create the results directory:

```bash
mkdir -p "$RESULTS"
```

### 3.4 Verify the Wordlist

```bash
wc -l "$WORDLIST"
```

Inspect the first entries:

```bash
head -n 20 "$WORDLIST"
```

A wordlist should be appropriate for the target and assessment objective.

A larger wordlist is not automatically better. Wordlist quality, application context, and scan configuration all affect discovery results.

---

## 4. Define the Assessment Methodology

A structured assessment helps prevent unnecessary requests and makes results easier to reproduce.

This lab uses the following workflow:

```text
Define Scope
     |
     v
Verify Target
     |
     v
Initial Discovery
     |
     v
Directory Enumeration
     |
     v
File and Extension Discovery
     |
     v
Recursive Enumeration
     |
     v
Response Analysis
     |
     v
Manual Verification
     |
     v
Report Findings
```

Each stage has a specific objective.

| Stage | Objective |
|---|---|
| Scope Definition | Confirm the authorized target. |
| Target Verification | Confirm that the application is reachable. |
| Initial Discovery | Identify obvious resources. |
| Directory Enumeration | Discover application directories. |
| File Discovery | Identify accessible files. |
| Recursive Enumeration | Investigate nested directories. |
| Response Analysis | Identify interesting responses. |
| Manual Verification | Confirm discovered resources. |
| Reporting | Document results and limitations. |

---

## 5. Stage 1 — Initial Content Discovery

Start with a basic scan to understand the application's exposed content.

```bash
feroxbuster -u "$TARGET" \
  -w "$HOME/feroxbuster-lab/basic-wordlist.txt" \
  -o "$RESULTS/01-initial-discovery.txt"
```

Inspect the results:

```bash
cat "$RESULTS/01-initial-discovery.txt"
```

### What to Look For

Pay attention to:

- HTTP status codes.
- Discovered directories.
- HTML files.
- Static resources.
- Redirects.
- Unexpected response sizes.

### Analysis

Record at least five interesting observations from the initial scan.

Do not assume that every discovered endpoint is sensitive or vulnerable.

At this stage, the goal is to understand the application's visible structure.

---

## 6. Stage 2 — Directory Enumeration

Use a directory-focused wordlist to expand discovery.

```bash
feroxbuster -u "$TARGET" \
  -w "$HOME/feroxbuster-lab/wordlists/directories.txt" \
  -o "$RESULTS/02-directory-discovery.txt"
```

Inspect the results:

```bash
cat "$RESULTS/02-directory-discovery.txt"
```

Look for directories such as:

```text
/assets/
/docs/
/admin/
/backup/
/api/
/uploads/
/internal/
```

These are examples of paths present in the local lab environment. Your actual results depend on the wordlist and server behavior.

### Analysis

For every discovered directory, record:

- Directory path.
- HTTP status code.
- Response size.
- Whether the directory contains additional resources.
- Whether access appears restricted.

### Important

A discovered directory does not automatically mean that directory listing is enabled.

A server may return a response for a directory without exposing its contents.

---

## 7. Stage 3 — File and Extension Discovery

Web applications frequently expose files with different extensions.

Examples include:

```text
.html
.txt
.json
.php
.js
.css
```

Use Feroxbuster's extension option:

```text
-x
```

### Run an Extension-Based Scan

```bash
feroxbuster -u "$TARGET" \
  -w "$HOME/feroxbuster-lab/wordlists/files.txt" \
  -x html,txt,json,js,css \
  -o "$RESULTS/03-file-discovery.txt"
```

Inspect the output:

```bash
cat "$RESULTS/03-file-discovery.txt"
```

### Understand Extension Discovery

Feroxbuster appends the configured extensions to wordlist entries.

For example, a wordlist entry such as:

```text
config
```

can produce candidates such as:

```text
/config.html
/config.txt
/config.json
```

The extension option does not automatically discover arbitrary filenames that are absent from the wordlist.

### Analysis

Identify:

- Discovered HTML files.
- Text files.
- JSON resources.
- JavaScript files.
- CSS files.

Record which extensions produced useful results.

---

## 8. Stage 4 — Recursive Enumeration

A web application may contain multiple directory levels.

For example:

```text
/internal/
/internal/reports/
/docs/
/docs/api/
```

A basic scan may identify the first directory without discovering every nested resource.

Feroxbuster supports recursive discovery.

### Run a Recursive Scan

```bash
feroxbuster -u "$TARGET" \
  -w "$HOME/feroxbuster-lab/wordlists/recursive.txt" \
  -d 3 \
  -o "$RESULTS/04-recursive-discovery.txt"
```

The `-d` option controls the maximum recursion depth.

In this example:

```text
-d 3
```

limits recursive discovery to a maximum depth of three.

### Inspect Nested Results

```bash
cat "$RESULTS/04-recursive-discovery.txt"
```

Look for paths such as:

```text
/docs/
/docs/index.html
/docs/api.html
/internal/
/internal/reports/
/internal/reports/quarterly.html
```

### Analysis

Answer these questions:

1. Which nested directories were discovered?
2. How many levels were identified?
3. Did recursion reveal resources that were not visible in the initial scan?
4. What would happen if the recursion depth were increased?

---

## 9. Stage 5 — Apply Response Filtering

Large scans may produce many responses that are not useful.

Filtering can make results easier to analyze.

### Filter by Status Code

For example, exclude common unsuccessful responses:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -C 404 \
  -o "$RESULTS/05-status-filtered.txt"
```

### Filter by Response Size

If you identify a known response size that creates noise, you can exclude it:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -S 0 \
  -o "$RESULTS/05-size-filtered.txt"
```

This example excludes responses with a body size of zero.

### Combine Filters

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -C 404 \
  -S 0 \
  -o "$RESULTS/05-combined-filtering.txt"
```

### Important

Filters can hide useful resources if configured incorrectly.

Always understand the application's response behavior before excluding response categories.

Keep an unfiltered baseline so you can revisit results when necessary.

---

## 10. Stage 6 — Investigate Interesting Responses

A status code alone does not explain what a resource contains.

Investigate interesting endpoints manually.

### Example: Inspect the API Resource

```bash
curl -i "$TARGET/api/status.json"
```

### Example: Inspect the Documentation Page

```bash
curl -i "$TARGET/docs/api.html"
```

### Example: Inspect the Backup Resource

```bash
curl -i "$TARGET/backup/old-site.html"
```

### Example: Inspect the Internal Report

```bash
curl -i "$TARGET/internal/reports/quarterly.html"
```

These requests allow you to inspect:

- HTTP status.
- Response headers.
- Content type.
- Response body.
- Redirect behavior.

### Analysis

For each interesting resource, answer:

1. Does the resource exist?
2. Is it accessible?
3. What type of content does it return?
4. Does the response reveal additional application structure?
5. Is the resource expected to be public?

Do not classify a resource as a security vulnerability based only on its name.

---

## 11. Stage 7 — Verify Discovered Resources

Automated discovery produces candidate paths.

Manual verification helps distinguish real application resources from misleading responses.

Use curl to inspect a discovered endpoint:

```bash
curl -i "$TARGET/docs/"
```

Check its content type:

```bash
curl -s -D - -o /dev/null "$TARGET/docs/"
```

Inspect only the response headers:

```bash
curl -I "$TARGET/docs/"
```

### Verification Checklist

For each interesting result:

- [ ] Confirm the endpoint responds.
- [ ] Record the HTTP status.
- [ ] Inspect the response headers.
- [ ] Inspect the response body when appropriate.
- [ ] Identify whether the response is a redirect.
- [ ] Check whether the content is expected to be public.
- [ ] Record any uncertainty.

### Important

Automated scanners can produce false positives.

A response may be generated by a wildcard route, custom error page, or application fallback.

Manual verification is an essential part of a reliable assessment.

---

## 12. Stage 8 — Organize Assessment Results

A professional assessment should preserve the commands and results used during testing.

The results directory should now contain files similar to:

```text
web-assessment/
├── 01-initial-discovery.txt
├── 02-directory-discovery.txt
├── 03-file-discovery.txt
├── 04-recursive-discovery.txt
├── 05-status-filtered.txt
└── 05-size-filtered.txt
```

List the files:

```bash
find "$RESULTS" -maxdepth 1 -type f -print
```

Check file sizes:

```bash
du -h "$RESULTS"/*
```

### Preserve Scan Configuration

Record the following information:

- Target URL.
- Feroxbuster version.
- Wordlist path.
- Scan date and time.
- Recursion depth.
- Extensions.
- Filters.
- Thread configuration.
- Output file.
- Any errors or limitations.

This information makes your assessment easier to reproduce.

---

## 13. Build a Combined Assessment Command

Once you understand the individual stages, combine appropriate options into a single scan.

Example:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -x html,txt,json \
  -d 3 \
  -t 20 \
  -C 404 \
  -o "$RESULTS/06-combined-assessment.txt"
```

### Command Breakdown

| Option | Purpose |
|---|---|
| `-u` | Defines the target URL. |
| `-w` | Selects the wordlist. |
| `-x` | Adds file extensions. |
| `-d` | Controls recursion depth. |
| `-t` | Sets the thread count. |
| `-C` | Excludes specified HTTP status codes. |
| `-o` | Saves scan output. |

### Important

This is an example configuration, not a universal best-practice command.

Choose the wordlist, recursion depth, thread count, and filters according to the application and the authorized testing scope.

More threads do not automatically produce better results.

---

## 14. Assessment Reporting

A web content discovery assessment should produce a clear report.

Use the following structure.

### Assessment Report Template

```markdown
# Web Application Content Discovery Report

## 1. Assessment Information

- Target:
- Assessment Date:
- Tool:
- Tool Version:
- Assessment Type:

## 2. Scope

- Authorized Target:
- Included Paths:
- Excluded Paths:
- Testing Limitations:

## 3. Methodology

- Initial Discovery:
- Directory Enumeration:
- File Discovery:
- Recursive Enumeration:
- Response Filtering:
- Manual Verification:

## 4. Findings

| Path | Status | Content Type | Observation |
|------|--------|--------------|-------------|
|      |        |              |             |

## 5. Interesting Resources

### Resource 1

- Path:
- HTTP Status:
- Description:
- Verification:

## 6. Limitations

- Wordlist limitations:
- Authentication limitations:
- Scan configuration:
- Other observations:

## 7. Conclusion

Summarize the discovered application structure and
the important observations from the assessment.
```

### Reporting Guidelines

- Use accurate descriptions.
- Separate observations from conclusions.
- Do not report every discovered path as a vulnerability.
- Do not include session cookies or credentials.
- Include relevant scan configuration.
- Document limitations.
- Avoid unsupported security claims.

---

## 15. Practical Assessment Tasks

Complete the following tasks independently.

### Task 1 — Prepare the Environment

Start the local web server and verify that the target is reachable.

### Task 2 — Initial Discovery

Run a basic scan and identify the application's visible structure.

### Task 3 — Directory Enumeration

Use a directory-focused wordlist and record discovered paths.

### Task 4 — File Discovery

Use extension discovery to identify accessible files.

### Task 5 — Recursive Enumeration

Perform recursive discovery with a maximum depth of three.

### Task 6 — Response Filtering

Apply status-code and response-size filters.

Compare filtered results with the original scan.

### Task 7 — Manual Verification

Use curl to inspect at least four interesting endpoints.

### Task 8 — Result Organization

Save each scan to a separate output file.

### Task 9 — Combined Assessment

Construct your own Feroxbuster command using appropriate options.

Do not copy the example command immediately. Decide which options are necessary and explain why.

### Task 10 — Write the Report

Create a report using the template above.

Your report should explain what was discovered, how it was discovered, and what limitations affected the assessment.

---

## 16. Knowledge Check

Answer these questions before continuing.

1. Why should an assessment begin with scope definition?
2. What is the purpose of an initial discovery scan?
3. How does directory enumeration differ from file discovery?
4. What does Feroxbuster's `-x` option do?
5. Why is recursion useful during content discovery?
6. What does the `-d` option control?
7. Why should you preserve an unfiltered scan?
8. Why are HTTP status codes insufficient for confirming a finding?
9. What is a false positive in content discovery?
10. Why is manual verification important?
11. Why should scan configurations be documented?
12. Why should a discovered endpoint not automatically be classified as a vulnerability?
13. What information should be included in a professional assessment report?
14. How can wordlist selection affect discovery results?

---

## 17. Lab Completion Criteria

This lab is complete when:

- You have defined an authorized assessment scope.
- You have verified the local target.
- You have performed initial content discovery.
- You have enumerated directories.
- You have discovered files using extensions.
- You have performed recursive enumeration.
- You have applied response filtering.
- You have manually verified interesting resources.
- You have organized scan results.
- You have constructed a combined assessment command.
- You have produced a structured assessment report.

---

## 18. Next Lab

**Lab 23 — CMS Content Discovery**

In the next lab, you will investigate content discovery techniques for Content Management Systems (CMS).

Topics include:

- Understanding CMS structures.
- Identifying common CMS paths.
- Selecting CMS-oriented wordlists.
- Discovering publicly accessible CMS resources.
- Investigating themes and plugin directories.
- Identifying exposed backup and configuration paths.
- Understanding the limitations of automated CMS discovery.
- Documenting CMS content discovery results.

---

## References

- [Feroxbuster — Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster — GitHub Repository](https://github.com/epi052/feroxbuster)
- [OWASP — Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP — Information Gathering](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/)
- [curl — Official Documentation](https://curl.se/docs/)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
