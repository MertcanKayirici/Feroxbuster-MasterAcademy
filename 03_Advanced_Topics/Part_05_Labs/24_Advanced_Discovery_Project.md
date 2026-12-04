
# 24. Advanced Discovery Project

## Introduction

This lesson brings together the concepts covered throughout the Advanced Topics section of Feroxbuster Master Academy.

Instead of focusing on a single command or feature, you will perform a complete web content discovery assessment in an authorized laboratory environment.

You will follow a structured workflow:

1. Prepare the testing environment.
2. Establish an HTTP response baseline.
3. Identify wildcard behavior.
4. Select an appropriate wordlist.
5. Configure recursive discovery.
6. Optimize filtering rules.
7. Evaluate scanning performance.
8. Validate discovered resources.
9. Document and report your findings.

The objective is not simply to execute Feroxbuster successfully.

You must understand why you selected each configuration, what the results indicate, and how you validated your discoveries.

## Learning Objectives

By the end of this project, you will be able to:

- Plan a structured content discovery assessment.
- Establish a response baseline.
- Identify potential wildcard and soft 404 behavior.
- Configure advanced recursive scanning.
- Select appropriate filtering strategies.
- Balance threads, scan concurrency, and request rates.
- Investigate HTTP responses manually.
- Validate discovered endpoints.
- Analyze scanning performance.
- Produce a professional technical report.

---

## 1. Project Overview

### Project Name

**Advanced Web Content Discovery Assessment**

### Scenario

You have been assigned to perform an authorized content discovery assessment against a local web application.

Your objective is to identify accessible directories, files, and application endpoints while minimizing false positives and unnecessary requests.

### Target Environment

Use a local application that you own or have permission to test.

Example:

```text
http://127.0.0.1:8000
```

### Project Requirements

| Requirement | Description |
|---|---|
| Target | Authorized local web application |
| Discovery tool | Feroxbuster |
| Response analysis | cURL |
| Wordlist | Selected and documented |
| Recursion | Enabled and evaluated |
| Filtering | Based on measured responses |
| Performance | Benchmarked |
| Validation | Manual HTTP inspection |
| Reporting | Markdown report |

### Important

Do not use an arbitrary public website as the project target.

All practical scanning activities must remain within an environment you own or have explicit authorization to assess.

---

## 2. Phase 1: Environment Preparation

### Objective

Prepare the laboratory and verify that the target is accessible.

### Step 1: Verify Feroxbuster

```bash
feroxbuster --version
```

Display available command-line options:

```bash
feroxbuster --help
```

### Step 2: Verify the Target

```bash
curl -i http://127.0.0.1:8000/
```

Check whether the application returns an HTTP response.

### Step 3: Verify the Listening Port

On Linux:

```bash
ss -lntp
```

Confirm that the expected local service is listening on port `8000`.

### Step 4: Prepare a Project Directory

```bash
mkdir -p feroxbuster-advanced-project
cd feroxbuster-advanced-project
```

Create directories for your findings:

```bash
mkdir -p \
  evidence \
  responses \
  reports \
  scan-output
```

Recommended structure:

```text
feroxbuster-advanced-project/
├── evidence/
├── responses/
├── reports/
└── scan-output/
```

### Phase 1 Checklist

- [ ] Feroxbuster is installed.
- [ ] The local application is running.
- [ ] The target responds to HTTP requests.
- [ ] The project directory is prepared.
- [ ] The target is authorized for testing.

---

## 3. Phase 2: Establish the HTTP Baseline

### Objective

Understand how the application responds before starting content discovery.

A baseline helps identify normal application behavior and potential false positives.

### Step 1: Inspect the Homepage

```bash
curl -i http://127.0.0.1:8000/
```

Record:

- HTTP status code.
- Response headers.
- Content-Type.
- Redirect behavior.
- Response body.

### Step 2: Inspect Nonexistent Paths

Request several unpredictable paths:

```bash
curl -i http://127.0.0.1:8000/random-alpha-9281
```

```bash
curl -i http://127.0.0.1:8000/random-beta-4729
```

```bash
curl -i http://127.0.0.1:8000/random-gamma-1836
```

### Step 3: Save Responses

```bash
curl -sS \
  -D responses/missing1.headers \
  -o responses/missing1.body \
  http://127.0.0.1:8000/random-alpha-9281
```

Repeat for additional paths.

### Step 4: Measure Response Characteristics

```bash
wc -c responses/missing*.body
wc -w responses/missing*.body
wc -l responses/missing*.body
```

Compare hashes:

```bash
sha256sum responses/missing*.body
```

Compare response content:

```bash
diff -u \
  responses/missing1.body \
  responses/missing2.body
```

### Baseline Documentation

Record your observations:

| Test | Status | Size | Words | Lines |
|---|---|---:|---:|---:|
| Homepage | Record | Record | Record | Record |
| Missing path 1 | Record | Record | Record | Record |
| Missing path 2 | Record | Record | Record | Record |
| Missing path 3 | Record | Record | Record | Record |

### Analysis Questions

1. Does the application return consistent responses for nonexistent paths?
2. Does it use a custom error page?
3. Are dynamic values present?
4. Is there evidence of wildcard behavior?
5. What response characteristics could help distinguish valid resources?

Do not assume that a wildcard response exists without sufficient evidence.

---

## 4. Phase 3: Select and Prepare a Wordlist

### Objective

Choose a wordlist that is appropriate for the target.

A wordlist determines which paths Feroxbuster will test.

An unnecessarily large wordlist may increase request volume and produce irrelevant results.

### Step 1: Identify Available Wordlists

If using SecLists, inspect the relevant directory:

```bash
find /usr/share/seclists/Discovery/Web-Content \
  -maxdepth 1 -type f
```

If SecLists is not installed, use another suitable wordlist available in your laboratory.

### Step 2: Inspect the Wordlist

```bash
wc -l /path/to/wordlist.txt
```

Display a sample:

```bash
head -n 20 /path/to/wordlist.txt
```

Inspect the end:

```bash
tail -n 20 /path/to/wordlist.txt
```

### Step 3: Document Your Selection

Record:

- Wordlist name.
- File location.
- Number of entries.
- Reason for selection.
- Expected coverage.

### Example

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt
```

### Analysis Questions

1. Is the wordlist relevant to the application?
2. Does it contain unnecessary entries?
3. Is a focused wordlist sufficient for the initial assessment?
4. Would additional wordlists provide meaningful coverage?

---

## 5. Phase 4: Initial Content Discovery

### Objective

Perform an initial scan and understand the application's response behavior.

Start with a basic configuration:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt
```

Observe:

- Discovered paths.
- HTTP status codes.
- Response sizes.
- Word counts.
- Line counts.
- Redirects.
- Error messages.
- Automatic filtering behavior.

### Save Scan Output

Use the output options documented by your installed Feroxbuster version.

For example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -o scan-output/initial-scan.txt
```

### Analysis

Do not immediately classify every result as a valid resource.

Select several findings and inspect them manually.

```bash
curl -i http://127.0.0.1:8000/discovered-path
```

Compare them with a random nonexistent path.

Your initial scan provides a list of candidates for further investigation.

---

## 6. Phase 5: Wildcard and False-Positive Analysis

### Objective

Determine whether the initial results contain misleading responses.

### Step 1: Compare Candidate Responses

For each interesting discovery, inspect:

- Status code.
- Response headers.
- Body content.
- Response size.
- Redirect destination.

### Step 2: Compare with a Random Path

```bash
curl -i http://127.0.0.1:8000/random-path-928374
```

### Step 3: Investigate Automatic Filtering

Run a normal scan:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt
```

For controlled investigation, compare it with:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  --dont-filter
```

### Step 4: Document Your Findings

Answer:

1. Did Feroxbuster automatically filter any responses?
2. Did disabling automatic filtering increase the output?
3. Were the additional responses meaningful?
4. Did you identify a potential soft 404?
5. What evidence supports your conclusion?

### Important

`--dont-filter` disables automatic wildcard-response filtering.

It does not disable manually configured filters.

---

## 7. Phase 6: Recursive Discovery

### Objective

Investigate nested resources using recursive scanning.

Start with a limited recursion depth:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -d 2
```

Record:

- Initial discoveries.
- Newly discovered directories.
- Additional recursive discoveries.
- Scan duration.
- Errors.

### Step 1: Understand the Discovery Tree

Create a conceptual representation of your findings:

```text
/
├── admin/
│   ├── login.php
│   └── config/
├── assets/
│   └── css/
└── uploads/
    └── documents/
```

Replace these example paths with actual discoveries from your laboratory.

### Step 2: Compare Recursion Depth

Run controlled tests:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -d 1
```

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -d 2
```

Compare the results.

### Step 3: Analyze Concurrency

Test:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -d 2 \
  -t 10 \
  -L 2
```

Remember:

- `-t` controls thread count.
- `-L` controls maximum concurrent directory scans.
- `--parallel` is for parallel child Feroxbuster instances processing URLs supplied through standard input.

### Analysis Questions

1. Which directories generated additional scans?
2. Did increased depth reveal meaningful resources?
3. Did scan duration increase?
4. Did concurrency affect errors or target responsiveness?
5. Was the additional scanning effort justified?

---

## 8. Phase 7: Optimize Filtering Rules

### Objective

Reduce irrelevant results using evidence from previous tests.

Do not introduce arbitrary filtering values.

Use the baseline measurements to decide which rules are appropriate.

### Step 1: Test Status-Code Filtering

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -C 404
```

### Step 2: Test Response-Size Filtering

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -S 1500
```

Replace the example value with a measured response size.

### Step 3: Test Word-Count Filtering

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -W 120
```

### Step 4: Test Line-Count Filtering

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -N 45
```

### Step 5: Investigate Content-Based Filtering

Regular-expression example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -X "Page Not Found"
```

Similarity-filtering example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  --filter-similar-to http://127.0.0.1:8000/random-missing-path
```

Use a reference response that you have already inspected.

### Step 6: Compare Results

Create a filtering comparison:

| Test | Filter | Results | Meaningful Findings |
|---|---|---:|---:|
| Baseline | None manually configured | Measure | Measure |
| Test A | Status code | Measure | Measure |
| Test B | Response size | Measure | Measure |
| Test C | Word count | Measure | Measure |
| Test D | Line count | Measure | Measure |
| Test E | Regex | Measure | Measure |
| Test F | Similarity | Measure | Measure |

### Analysis Questions

1. Which filter removed the most irrelevant results?
2. Which filter preserved the most useful discoveries?
3. Did any filter hide a legitimate resource?
4. Which combination produced the most useful output?
5. Can you explain why every selected rule is necessary?

---

## 9. Phase 8: Performance Optimization

### Objective

Build a balanced scanning configuration.

Evaluate the following settings:

| Option | Purpose |
|---|---|
| `-t` | Thread count |
| `-L` | Concurrent directory scans |
| `-d` | Recursion depth |
| `--rate-limit` | Per-directory request-rate limit |
| `-T` | Request timeout |
| `--auto-tune` | Attempts to reduce request rate |
| `--auto-bail` | Stops directory scans experiencing excessive errors |
| `--response-size-limit` | Limits response body size |

### Step 1: Start Conservatively

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -d 2 \
  -t 10 \
  -L 2 \
  --rate-limit 10 \
  -T 10
```

### Step 2: Observe Performance

Record:

- Scan duration.
- Number of completed requests.
- Number of errors.
- Response times.
- Target responsiveness.
- Number of useful discoveries.

### Step 3: Investigate Automatic Controls

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -d 2 \
  --auto-tune \
  --auto-bail
```

Compare the behavior with your previous configuration.

### Step 4: Select a Final Configuration

Your final configuration should balance:

- Discovery coverage.
- Scan duration.
- Request volume.
- Error frequency.
- Target stability.

Do not optimize for speed alone.

---

## 10. Phase 9: Manual Validation

### Objective

Verify that important discoveries represent meaningful resources.

A scanner result is a candidate, not a confirmed security finding.

### Step 1: Select Interesting Results

Choose several discovered paths from your scan output.

Prioritize resources with:

- Unusual response codes.
- Different response sizes.
- Distinct response bodies.
- Interesting redirect behavior.
- Application-specific content.

### Step 2: Inspect Each Resource

```bash
curl -i http://127.0.0.1:8000/discovered-path
```

### Step 3: Save the Response

```bash
curl -sS \
  -D responses/discovered.headers \
  -o responses/discovered.body \
  http://127.0.0.1:8000/discovered-path
```

### Step 4: Compare Against a Baseline

```bash
sha256sum \
  responses/discovered.body \
  responses/missing1.body
```

Inspect differences:

```bash
diff -u \
  responses/missing1.body \
  responses/discovered.body
```

### Step 5: Classify the Discovery

Use these categories:

| Classification | Meaning |
|---|---|
| Confirmed resource | Response behavior supports the resource's existence |
| Potential resource | Requires additional investigation |
| Redirect | Redirect behavior needs inspection |
| Authentication required | Resource may require valid credentials |
| Likely false positive | Response resembles the fallback behavior |
| Inconclusive | Available evidence is insufficient |

Do not label a resource as vulnerable merely because it was discovered.

---

## 11. Phase 10: Final Assessment Report

### Objective

Produce a clear technical report documenting the assessment.

Create:

```text
reports/advanced-discovery-report.md
```

Use the following template.

### Report Template

```markdown
# Advanced Web Content Discovery Report

## 1. Assessment Overview

- Project:
- Assessment Date:
- Target:
- Tool:
- Feroxbuster Version:
- Authorization Scope:

## 2. Environment

- Operating System:
- Target Application:
- Target URL:
- Wordlist:
- Wordlist Entry Count:

## 3. Baseline Analysis

- Homepage Status:
- Nonexistent Path Status:
- Baseline Response Size:
- Baseline Word Count:
- Baseline Line Count:
- Wildcard Behavior Observed:

## 4. Initial Discovery

- Initial Scan Configuration:
- Discovered Resources:
- Redirects:
- Potential False Positives:

## 5. Recursive Discovery

- Recursion Depth:
- Concurrent Directory Scan Limit:
- Additional Directories:
- Additional Findings:

## 6. Filtering Strategy

- Status-Code Filters:
- Size Filters:
- Word Filters:
- Line Filters:
- Regex Filters:
- Similarity Filtering:
- Reasoning:

## 7. Performance Analysis

- Thread Count:
- Scan Limit:
- Rate Limit:
- Request Timeout:
- Scan Duration:
- Errors:
- Performance Observations:

## 8. Manual Validation

| Resource | Status | Response Analysis | Classification |
|---|---|---|---|
| | | | |

## 9. Key Findings

1.
2.
3.

## 10. Limitations

- 
- 

## 11. Conclusion

Summarize the discovery process, important observations,
filtering decisions, and final results.
```

### Reporting Principles

- Document actual observations.
- Separate confirmed resources from potential discoveries.
- Include the exact scan configuration.
- Explain why filters were selected.
- Record unexpected behavior.
- Do not invent results.
- Avoid claiming vulnerabilities without validation.

---

## 12. Final Project Checklist

### Environment

- [ ] Feroxbuster version verified.
- [ ] Local target verified.
- [ ] Project directory prepared.
- [ ] Authorization confirmed.

### Response Analysis

- [ ] Homepage inspected.
- [ ] Nonexistent paths inspected.
- [ ] Response headers recorded.
- [ ] Response bodies saved.
- [ ] Baseline measurements documented.
- [ ] Wildcard behavior investigated.

### Discovery

- [ ] Wordlist selected.
- [ ] Initial scan completed.
- [ ] Recursive scanning evaluated.
- [ ] Discovery tree documented.
- [ ] Interesting resources selected.

### Filtering

- [ ] Status-code filtering tested.
- [ ] Size filtering evaluated.
- [ ] Word-count filtering evaluated.
- [ ] Line-count filtering evaluated.
- [ ] Regex filtering investigated.
- [ ] Similarity filtering investigated.
- [ ] Filtered results validated.

### Performance

- [ ] Thread count evaluated.
- [ ] Concurrent scan limit evaluated.
- [ ] Rate limiting evaluated.
- [ ] Timeout behavior investigated.
- [ ] Automatic controls investigated.
- [ ] Final configuration documented.

### Reporting

- [ ] Manual validation completed.
- [ ] Findings classified.
- [ ] Limitations documented.
- [ ] Final report written.

---

## 13. Knowledge Check

Answer these questions without looking back at the previous lessons.

### Question 1

Why should you establish an HTTP response baseline before running a large discovery scan?

### Question 2

What is the difference between a wildcard response and a normal resource response?

### Question 3

Which Feroxbuster option controls recursion depth?

### Question 4

What is the difference between `-t` and `-L`?

### Question 5

Why can `--rate-limit` fail to represent the total request rate of a recursive scan?

### Question 6

What is the difference between automatic wildcard filtering and manual response filtering?

### Question 7

Why should filtering values be based on measured responses?

### Question 8

When would `--filter-similar-to` be useful?

### Question 9

What is the difference between `--auto-tune` and `--auto-bail`?

### Question 10

Why is manual validation necessary after Feroxbuster discovers a resource?

### Question 11

What information should be included in a professional discovery report?

### Question 12

Why is the number of discovered URLs not a reliable measure of assessment quality?

---

## 14. Final Project Evaluation

Use this evaluation table to assess your work.

| Category | Evaluation |
|---|---|
| Environment preparation | Completed / Incomplete |
| HTTP response analysis | Completed / Incomplete |
| Wildcard identification | Completed / Incomplete |
| Wordlist selection | Completed / Incomplete |
| Recursive discovery | Completed / Incomplete |
| Filtering optimization | Completed / Incomplete |
| Performance analysis | Completed / Incomplete |
| Manual validation | Completed / Incomplete |
| Technical reporting | Completed / Incomplete |

### Completion Criteria

The project is complete when you can:

1. Explain your scanning configuration.
2. Justify your wordlist selection.
3. Identify misleading HTTP responses.
4. Explain your recursion settings.
5. Justify your filtering rules.
6. Evaluate scanning performance.
7. Validate important discoveries.
8. Produce a report based on actual evidence.

---

## 15. Final Summary

You have completed the Advanced Topics laboratory sequence.

Throughout this project, you applied the following concepts:

- Feroxbuster architecture.
- Scanning engine behavior.
- HTTP request and response lifecycle.
- Concurrent scanning.
- Directory and file discovery.
- Recursive discovery.
- Wordlist processing.
- Discovery strategies.
- Status-code filtering.
- Size, word, and line filtering.
- Regex and similarity filtering.
- Automatic wildcard filtering.
- Advanced recursion.
- Resource management.
- Authentication and session handling.
- Proxy and network integration.
- Configuration priority.
- Troubleshooting.
- HTTP response analysis.
- Wildcard identification.
- Filter optimization.
- Recursive scan analysis.
- Performance optimization.

The most important lesson is:

**A professional discovery assessment is not defined by how many URLs a tool finds. It is defined by the quality of the methodology, the reliability of the evidence, and the ability to explain the results.**

---

## 16. References

- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster Command-Line Reference](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster Configuration Reference](https://epi052.github.io/feroxbuster-docs/configuration/ferox-config-toml/)
- [Feroxbuster GitHub Repository](https://github.com/epi052/feroxbuster)
- [MDN - HTTP Documentation](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- [curl Documentation](https://curl.se/docs/)

---

## Next Section

**03_Advanced_Topics — Advanced Topics Completed**

You have completed all 24 lessons in the Advanced Topics section.

The next step is to review the section README and consolidate your practical findings before moving to another learning area.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
```
