
# 08 — Discovery Strategies

## Introduction

Effective content discovery is not simply about running Feroxbuster with a large wordlist.

A successful discovery workflow requires selecting appropriate candidates, configuring recursion, choosing relevant extensions, controlling request volume, and interpreting the results.

Different applications require different scanning strategies.

For example:

- A static website may require directory and file discovery.
- A PHP application may benefit from PHP-specific extensions.
- A REST API may require API-oriented wordlists.
- A large application may require controlled recursive scanning.
- An application with wildcard responses may require careful filtering.

This lesson combines the concepts from the previous lessons into practical discovery strategies.

---

## Learning Objectives

By the end of this lesson, you will be able to:

- Design a discovery strategy based on application characteristics.
- Select appropriate wordlists and extensions.
- Choose suitable recursion settings.
- Control scan workload.
- Understand the trade-offs between discovery coverage and efficiency.
- Combine static and dynamic discovery features.
- Analyze discovery results.
- Build a repeatable discovery workflow.

---

## 1. Why Discovery Strategy Matters

Consider two scanning approaches.

### Approach A — Uncontrolled Discovery

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./huge-wordlist.txt \
  --depth 0 \
  --thorough
```

Potential problems:

- Large candidate volume
- Unlimited recursion
- Additional extension collection
- Backup discovery
- More directory listing scans
- Increased request workload

This configuration may be useful in some controlled assessments, but it is not automatically the best starting point.

### Approach B — Controlled Discovery

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./common-directories.txt \
  --depth 2 \
  --scan-limit 2 \
  --threads 20
```

Advantages:

- Focused wordlist
- Limited recursion depth
- Controlled concurrent directory scans
- Easier result analysis

### Key Principle

A discovery strategy should be selected according to the target, the assessment objective, and the available resources.

---

## 2. Identify the Target Before Scanning

Before selecting a wordlist, understand the application.

Useful information includes:

| Characteristic | Example |
|---|---|
| Application type | Traditional website |
| Backend technology | PHP |
| Frontend | HTML, JavaScript |
| API architecture | REST |
| Authentication | Session-based |
| Expected resources | Admin panel, uploads, API |
| Target boundary | Authorized application only |

The more you understand the target, the more relevant your discovery candidates become.

### Initial Questions

1. Is the target a website or an API?
2. Which technologies does it use?
3. Does it expose static resources?
4. Are there known application-specific routes?
5. Is authentication required?
6. What is the authorized scanning scope?
7. Are there request-rate restrictions?

Do not assume that every application has the same directory structure.

---

## 3. Strategy 1 — Basic Directory Discovery

### Objective

Identify common directories without expanding the scan into nested locations.

### Recommended Configuration

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common-directories.txt \
  --no-recursion
```

### Why Use This Strategy?

A non-recursive scan is useful for establishing an initial baseline.

It helps identify common resources such as:

```text
/admin
/api
/assets
/uploads
/dashboard
```

### When to Use It

- Initial application assessment
- Baseline discovery
- Troubleshooting
- Limited request budgets
- Understanding root-level application structure

### Analysis Checklist

After the scan, record:

- Discovered paths
- HTTP status codes
- Redirect behavior
- Response sizes
- Potential false positives
- Interesting directory names

Do not immediately assume that every result represents a valid application resource.

---

## 4. Strategy 2 — Controlled Recursive Discovery

### Objective

Identify nested resources while keeping recursion manageable.

### Recommended Configuration

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common-directories.txt \
  --depth 2 \
  --scan-limit 2 \
  --threads 20
```

### Why Use This Strategy?

Recursive scanning can discover additional resources inside directories identified during the initial scan.

Example:

```text
/
├── admin/
│   ├── users/
│   └── settings/
├── api/
│   └── v1/
└── assets/
    └── images/
```

A controlled recursion depth provides additional coverage without immediately enabling unlimited recursion.

### Important Configuration Details

| Option | Purpose |
|---|---|
| `--depth 2` | Limit recursion depth |
| `--scan-limit 2` | Limit concurrent directory scans |
| `--threads 20` | Configure concurrent request threads |

These options control different aspects of scanning.

### When to Use It

- Applications with nested directory structures
- Internal application assessments
- Authorized security labs
- Targets where deeper discovery is required

---

## 5. Strategy 3 — File Discovery with Extensions

### Objective

Identify files that may not be discovered through directory-only candidates.

### Example Wordlist

```text
index
login
config
backup
robots
sitemap
```

### Recommended Configuration

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common-files.txt \
  -x php html txt \
  --no-recursion
```

### Why Use This Strategy?

Some applications expose files with predictable extensions.

Examples:

```text
/login.php
/config.php
/robots.txt
/sitemap.xml
```

Extension selection should reflect the application's technology and resource types.

### When to Use It

- PHP applications
- Static websites
- Applications exposing structured files
- Authorized assessments focused on file discovery

### Extension Selection Checklist

- Identify the backend technology.
- Consider the resource types.
- Avoid irrelevant extensions.
- Use a focused extension list.
- Compare results with a scan that does not use extensions.

---

## 6. Strategy 4 — API-Oriented Discovery

### Objective

Identify API routes and related resources.

### Example Wordlist

```text
api
v1
v2
users
products
orders
health
metrics
docs
swagger
```

### Recommended Configuration

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/api-routes.txt \
  --depth 2 \
  --scan-limit 2
```

### Example Application Structure

```text
/api
    |
    +-- /v1
    |      |
    |      +-- /users
    |      +-- /products
    |
    +-- /docs
    |
    +-- /health
```

### What Should You Investigate?

- API versioning
- Documentation endpoints
- Health endpoints
- Resource collections
- Authentication requirements
- Unexpected response codes

### Important Note

Feroxbuster performs HTTP content discovery. It does not automatically understand an API's business logic or validate every API operation.

A discovered endpoint is a starting point for further authorized investigation.

---

## 7. Strategy 5 — Technology-Specific Discovery

### Objective

Select candidates based on the application's technology.

Example: PHP application.

Wordlist:

```text
admin
login
config
uploads
includes
install
```

Extensions:

```text
php
html
txt
```

Command:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/php-application.txt \
  -x php html txt \
  --depth 2
```

### Why Technology Awareness Matters

Different applications use different naming conventions and resource types.

A technology-oriented strategy reduces irrelevant candidates and helps focus the assessment.

### Example Categories

| Application | Discovery Focus |
|---|---|
| PHP application | PHP files and common application directories |
| Static website | HTML, CSS, JavaScript, and assets |
| REST API | API routes and JSON resources |
| Content management system | Platform-specific paths |
| Development application | Documentation and diagnostic resources |

Do not assume that a technology-specific wordlist guarantees discovery.

---

## 8. Strategy 6 — Dynamic Discovery

### Objective

Expand discovery using information collected during scanning.

Feroxbuster provides dynamic collection options.

### Collect Words

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --collect-words
```

### Collect Extensions

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --collect-extensions
```

### Collect Backups

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --collect-backups
```

### Combined Discovery

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --collect-words \
  --collect-extensions \
  --collect-backups \
  --depth 2
```

### Why Use Dynamic Discovery?

Static wordlists are limited to predefined candidates.

Dynamic collection can expand discovery using information observed in responses.

### Trade-Offs

| Advantage | Consideration |
|---|---|
| Additional candidate discovery | Increased workload |
| More application-specific candidates | More complex result analysis |
| Backup resource discovery | Additional requests |
| Extension discovery | Potentially more candidate combinations |

Enable these features when they support a clear assessment objective.

---

## 9. Strategy 7 — Smart and Thorough Modes

Feroxbuster provides composite configuration options.

### Smart Mode

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --smart
```

Smart mode enables:

- `--auto-tune`
- `--collect-words`
- `--collect-backups`

### Thorough Mode

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --thorough
```

Thorough mode includes the Smart settings and additionally enables:

- `--collect-extensions`
- `--scan-dir-listings`

### Comparison

| Feature | Smart | Thorough |
|---|---|---|
| Automatic rate tuning | Yes | Yes |
| Word collection | Yes | Yes |
| Backup collection | Yes | Yes |
| Extension collection | No | Yes |
| Directory listing scans | No | Yes |

### Selection Guidance

Use Smart when its combined discovery and rate-adjustment behavior fits the assessment.

Use Thorough when the additional extension collection and directory listing scans are justified.

Neither option guarantees complete discovery.

---

## 10. Strategy 8 — Managing Request Volume

A discovery strategy must account for the target's capacity.

Large wordlists, recursive scanning, and extension combinations can significantly increase workload.

### Example Controlled Scan

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --depth 2 \
  --threads 20 \
  --scan-limit 2 \
  --rate-limit 20
```

### Understanding the Controls

| Option | Controls |
|---|---|
| `--threads` | Concurrent request threads |
| `--scan-limit` | Concurrent directory scans |
| `--rate-limit` | Requests per second per directory scan |
| `--depth` | Recursive discovery depth |
| `--time-limit` | Total runtime limit |

### Important Rate-Limit Detail

`--rate-limit` applies per directory scan.

When multiple directory scans run concurrently, their combined request rate can exceed the configured per-scan value.

Do not interpret it as a guaranteed global rate limit.

### Automatic Rate Adjustment

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --auto-tune
```

`--auto-tune` automatically lowers the scan rate when excessive errors are encountered.

### Automatic Scan Termination

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --auto-bail
```

`--auto-bail` can stop scanning when excessive errors occur.

These features are useful for managing problematic target responses, but they do not replace deliberate scan planning.

---

## 11. Strategy 9 — Handling Wildcard Responses

Some applications return similar responses for valid and nonexistent paths.

Example:

```text
/admin       200
/dashboard   200
/random123   200
/nonexistent 200
```

This can create false positives.

### Investigation Workflow

1. Identify a known existing path.
2. Request a clearly nonexistent path.
3. Compare response status codes.
4. Compare response sizes.
5. Compare response content.
6. Determine whether the application uses a wildcard response.
7. Configure filtering based on observed behavior.

### Example: Filter by Size

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --filter-size 1234
```

### Example: Filter by Response Words

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --filter-words 150
```

### Example: Filter by Response Lines

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --filter-lines 35
```

The example values are placeholders. Determine actual filter values from the target's responses.

### Important Principle

Do not apply filters blindly.

A filter that removes a wildcard response may also hide legitimate resources with similar response characteristics.

---

## 12. Strategy 10 — Reproducible Discovery

A professional assessment should be repeatable.

Record:

- Target URL
- Assessment date
- Feroxbuster version
- Wordlist source
- Wordlist modifications
- Extensions
- Recursion depth
- Thread count
- Scan limit
- Rate limit
- Filtering configuration
- Output location

### Example: Save Results

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --depth 2 \
  --scan-limit 2 \
  --threads 20 \
  -o ./results/discovery.txt
```

### Example: JSON Output

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --depth 2 \
  --json \
  -o ./results/discovery.json
```

Feroxbuster's JSON output uses newline-delimited JSON (NDJSON), not a single JSON array.

### Why Reproducibility Matters

Recorded configuration helps you:

- Compare different scans.
- Investigate unexpected results.
- Explain assessment decisions.
- Repeat tests consistently.
- Track discovery improvements.

---

## 13. Building a Complete Discovery Workflow

A practical discovery workflow can be divided into five stages.

### Stage 1 — Reconnaissance

Understand the target and define the authorized scope.

Record:

- Application type
- Technology
- Known routes
- Authentication requirements
- Network restrictions

### Stage 2 — Baseline Discovery

Start with a focused wordlist and disable recursion.

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common-directories.txt \
  --no-recursion
```

### Stage 3 — Targeted File Discovery

Use relevant extensions.

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common-files.txt \
  -x php html txt \
  --no-recursion
```

### Stage 4 — Controlled Recursive Discovery

Expand into discovered directories.

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common-directories.txt \
  --depth 2 \
  --scan-limit 2
```

### Stage 5 — Analysis and Refinement

Review:

- Valid resources
- Redirects
- Forbidden resources
- Wildcard responses
- Duplicate findings
- Interesting files
- Additional naming patterns

Update the wordlist and repeat only when additional discovery is justified.

### Workflow Overview

```text
Define Authorized Scope
          |
          v
Identify Application
          |
          v
Select Wordlists
          |
          v
Baseline Discovery
          |
          v
Targeted File Discovery
          |
          v
Controlled Recursion
          |
          v
Analyze Responses
          |
          v
Refine Discovery Strategy
          |
          v
Document Findings
```

---

## 14. Practical Lab

### Lab Objective

Design and execute a complete discovery workflow against a local web application.

### Environment

Target:

```text
http://127.0.0.1:8080
```

Use an application that you own or have explicit permission to test.

### Exercise 1 — Define the Target

Document:

```text
Target:
Application Type:
Backend Technology:
Known Resources:
Expected File Types:
Authorized Scope:
```

### Exercise 2 — Create Directory Wordlist

Create:

```text
lab-directories.txt
```

Example:

```text
admin
dashboard
api
assets
uploads
images
docs
```

### Exercise 3 — Create File Wordlist

Create:

```text
lab-files.txt
```

Example:

```text
index
login
config
robots
sitemap
backup
```

### Exercise 4 — Run Baseline Discovery

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./lab-directories.txt \
  --no-recursion \
  -o ./results/baseline.txt
```

Record the findings.

### Exercise 5 — Run File Discovery

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./lab-files.txt \
  -x php html txt \
  --no-recursion \
  -o ./results/files.txt
```

Compare the results.

### Exercise 6 — Run Recursive Discovery

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./lab-directories.txt \
  --depth 2 \
  --scan-limit 2 \
  -o ./results/recursive.txt
```

Record nested discoveries.

### Exercise 7 — Analyze Wildcard Behavior

Compare a known resource with a nonexistent resource.

Record:

```text
Known Resource:
Status Code:
Response Size:

Nonexistent Resource:
Status Code:
Response Size:

Do the responses appear similar?
What filtering strategy would you investigate?
```

### Exercise 8 — Compare Smart and Thorough

Run:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./lab-directories.txt \
  --smart
```

Then:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./lab-directories.txt \
  --thorough
```

Compare the enabled features and resulting workload.

### Exercise 9 — Produce a Discovery Report

Create:

```text
discovery-report.md
```

Include:

1. Target description
2. Scope
3. Feroxbuster version
4. Wordlist information
5. Scan configurations
6. Discovered resources
7. Response analysis
8. Potential false positives
9. Limitations
10. Recommendations

---

## 15. Common Mistakes

### Mistake 1: Using the Same Strategy for Every Application

Different applications expose different resource structures.

**Better approach:** Adapt the wordlist and extensions to the target.

### Mistake 2: Starting with Unlimited Recursion

Unlimited recursion can create a large workload.

**Better approach:** Begin with a controlled depth.

### Mistake 3: Ignoring File Extensions

Relevant files may remain undiscovered.

**Better approach:** Use technology-aware extension selection.

### Mistake 4: Enabling Every Feature at Once

It becomes difficult to determine which feature produced a discovery.

**Better approach:** Introduce additional discovery features deliberately.

### Mistake 5: Applying Filters Without a Baseline

Filters may hide legitimate resources.

**Better approach:** Compare known and nonexistent responses first.

### Mistake 6: Treating HTTP Status Codes as Definitive Evidence

A status code alone does not establish resource validity.

**Better approach:** Analyze response content and behavior.

### Mistake 7: Ignoring Request Volume

Large wordlists and recursion can generate substantial traffic.

**Better approach:** Control depth, concurrency, and rate.

### Mistake 8: Failing to Record Configuration

Unrecorded scans are difficult to reproduce.

**Better approach:** Save commands, versions, wordlists, and output files.

---

## 16. Best Practices

- Define authorized scope before scanning.
- Identify the application's technology.
- Select focused wordlists.
- Separate directory and file discovery.
- Use relevant extensions.
- Start with a non-recursive baseline.
- Expand recursion gradually.
- Monitor concurrent scan workload.
- Understand per-directory rate limiting.
- Investigate wildcard responses.
- Use dynamic collection selectively.
- Save results in a structured format.
- Document every important configuration.
- Repeat scans only when the objective justifies additional requests.

---

## 17. Knowledge Check

Answer these questions without looking back at the lesson.

1. Why is discovery strategy important?
2. What should you identify before selecting a wordlist?
3. Why is a non-recursive baseline useful?
4. When should you use extension-based discovery?
5. How does API-oriented discovery differ from general directory discovery?
6. What does dynamic word collection provide?
7. What is the difference between Smart and Thorough modes?
8. Why can recursive scanning increase workload?
9. What does `--scan-limit` control?
10. What does `--rate-limit` control?
11. Why should wildcard responses be investigated before filtering?
12. Why should scan configuration be recorded?
13. What is the difference between candidate discovery and confirmed resource validation?
14. Why should discovery features be introduced deliberately?

### Advanced Challenge

You are assessing an authorized local PHP application.

The application has:

- A public website
- An administration panel
- A REST API
- Static assets
- Nested directories
- A limited request budget

Design a complete discovery strategy.

Your answer must include:

1. Initial reconnaissance steps.
2. Directory wordlist selection.
3. File wordlist selection.
4. Extension selection.
5. Baseline scan command.
6. Recursive scan command.
7. Concurrency and rate configuration.
8. Wildcard response investigation.
9. Dynamic discovery decisions.
10. Output and reporting strategy.

Explain why you selected each configuration.

---

## 18. Lesson Summary

In this lesson, we combined the main discovery capabilities of Feroxbuster into practical scanning strategies.

You learned how to:

- Identify application characteristics.
- Select relevant wordlists.
- Perform baseline directory discovery.
- Perform file discovery with extensions.
- Discover API resources.
- Use technology-specific candidates.
- Expand discovery dynamically.
- Select Smart and Thorough modes.
- Manage recursive scan workload.
- Investigate wildcard responses.
- Save reproducible results.
- Build a complete discovery workflow.

The central principle is:

**Effective discovery is a deliberate process of selecting candidates, controlling scan expansion, analyzing responses, and refining the strategy.**

More requests do not automatically mean better results.

A focused and reproducible approach produces findings that are easier to understand and validate.

---

## 19. References

- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster Command-Line Reference](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster Examples](https://epi052.github.io/feroxbuster-docs/docs/examples/)
- [Feroxbuster Configuration File](https://epi052.github.io/feroxbuster-docs/configuration/ferox-config-toml/)
- [Feroxbuster Official Repository](https://github.com/epi052/feroxbuster)
- [SecLists — Security Assessment Wordlists](https://github.com/danielmiessler/SecLists)

---

## Next Section

**Part 03 — Filtering Engine**

The next section focuses on how Feroxbuster analyzes HTTP responses and filters unwanted results.

Upcoming lessons:

- 09 — Status Code Filters
- 10 — Size, Word, and Line Filters
- 11 — Regex and Similarity Filters
- 12 — Auto Filtering and Calibration

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
