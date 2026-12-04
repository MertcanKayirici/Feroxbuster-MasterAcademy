
# Feroxbuster Master Academy — Final Exam Answer Key

This document contains the correct answers and explanations for all five sections of the Feroxbuster Master Academy Final Exam.

**Total Questions:** 50  
**Passing Score:** 35/50 (70%)  
**Assessment Type:** Multiple Choice

---

## 1. Complete Answer Sheet

### Section 01 — Fundamentals

| Question | Answer | Topic |
|---|---|---|
| Q1 | B | Tool Purpose |
| Q2 | C | Core Technology |
| Q3 | A | Target Specification |
| Q4 | B | Wordlist Selection |
| Q5 | A | Basic Command |
| Q6 | B | Wordlist Behavior |
| Q7 | A | HTTP 200 |
| Q8 | B | HTTP 403 |
| Q9 | B | Thread Configuration |
| Q10 | C | Responsible Usage |

### Section 02 — Discovery

| Question | Answer | Topic |
|---|---|---|
| Q1 | A | Directory Discovery |
| Q2 | B | Wordlist Selection |
| Q3 | A | Extension Configuration |
| Q4 | B | Extension Behavior |
| Q5 | A | Recursive Enumeration |
| Q6 | B | Recursion Depth |
| Q7 | A | Disabling Recursion |
| Q8 | A | Backup Discovery |
| Q9 | A | Extension Collection |
| Q10 | B | Discovery Strategy |

### Section 03 — Enumeration

| Question | Answer | Topic |
|---|---|---|
| Q1 | B | Thread Configuration |
| Q2 | B | Concurrent Directory Scans |
| Q3 | B | Thread Count vs. Scan Limit |
| Q4 | A | Parallel Scanning |
| Q5 | B | Request Rate Management |
| Q6 | B | Automatic Rate Adjustment |
| Q7 | B | Automatic Scan Termination |
| Q8 | A | Smart Scanning |
| Q9 | B | Thorough Scanning |
| Q10 | A | Resuming Enumeration |

### Section 04 — Filtering

| Question | Answer | Topic |
|---|---|---|
| Q1 | B | Status Code Denylist |
| Q2 | A | Status Code Allowlist |
| Q3 | B | Status Code Filtering Rules |
| Q4 | A | Response Size Filtering |
| Q5 | B | Word Count Filtering |
| Q6 | C | Line Count Filtering |
| Q7 | A | Regular Expression Filtering |
| Q8 | A | Similar Response Filtering |
| Q9 | B | Wildcard Response Handling |
| Q10 | B | Filtering Strategy |

### Section 05 — Advanced Usage

| Question | Answer | Topic |
|---|---|---|
| Q1 | B | Custom HTTP Headers |
| Q2 | A | Cookie Authentication |
| Q3 | A | Proxy Configuration |
| Q4 | B | TLS Certificate Verification |
| Q5 | B | Request Timeout |
| Q6 | A | Response Size Limit |
| Q7 | A | Request Templates |
| Q8 | B | JSON Output |
| Q9 | B | Configuration Precedence |
| Q10 | A | Diagnostic Logging |

---

## 2. Detailed Explanations

### Section 01 — Fundamentals

**Q1 — B: Web content discovery and directory enumeration**

Feroxbuster is a command-line tool used to discover web content, including directories and files that may not be directly linked from a website.

**Q2 — C: Rust**

Feroxbuster is primarily written in Rust.

**Q3 — A: `-u`**

The `-u` option specifies the target URL.

```bash
feroxbuster -u http://127.0.0.1:8000
```

**Q4 — B: `-w`**

The `-w` option specifies the wordlist used for content discovery.

**Q5 — A**

```bash
feroxbuster -u http://127.0.0.1:8000
```

This is a valid basic command for starting a scan against the specified target.

**Q6 — B: Generates candidate paths and requests them**

Feroxbuster uses wordlist entries to construct candidate URLs and sends requests to discover existing resources.

**Q7 — A: The requested resource was successfully served**

HTTP 200 generally indicates that the request succeeded.

**Q8 — B: The server refused access**

HTTP 403 means the server understood the request but refused access to the resource.

**Q9 — B: `-t`**

The `-t` option controls the number of worker threads.

**Q10 — C: Establish authorization and testing scope**

Scanning should only be performed against systems for which you have permission. The approved scope should be clear before testing begins.

---

### Section 02 — Discovery

**Q1 — A: Identify hidden or unlinked resources**

Directory discovery helps identify web resources that may not be visible through normal website navigation.

**Q2 — B: Select a relevant content discovery wordlist**

Wordlists should be selected according to the target application's technology, structure, and testing objectives.

**Q3 — A**

```bash
feroxbuster -u http://127.0.0.1:8000 -x php,html
```

The `-x` option specifies extensions to append to wordlist entries.

**Q4 — B: Appends extensions to wordlist entries**

For example, a wordlist entry named `admin` can be tested with extensions such as `.php` and `.html`.

**Q5 — A: Scans inside discovered directories**

Recursive scanning allows Feroxbuster to continue enumeration inside directories it discovers.

**Q6 — B: `-d`**

The `-d` option controls maximum recursion depth.

```bash
feroxbuster -u http://127.0.0.1:8000 -d 2
```

**Q7 — A: `--no-recursion`**

This option disables recursive scanning.

**Q8 — A: Backup files may expose outdated files or sensitive information**

Backup files can contain old application versions, source code, configuration data, or other information that should not be publicly accessible.

**Q9 — A: `--collect-extensions`**

This option enables Feroxbuster to collect additional file extensions encountered during scanning.

**Q10 — B: Use relevant wordlists, extensions, and recursion**

An effective discovery strategy combines appropriate wordlists, extension configuration, and recursion while monitoring the results.

---

### Section 03 — Enumeration

**Q1 — B: `-t`**

The `-t` option controls worker thread count.

**Q2 — B: Maximum concurrent directory scans**

The `-L` option controls the maximum number of concurrent directory scans.

**Q3 — B**

- `-t`: Controls worker threads.
- `-L`: Controls concurrent directory scans.

These options control different aspects of scan concurrency.

**Q4 — A: `--parallel`**

This option launches parallel child Feroxbuster instances for URLs supplied through standard input.

**Q5 — B: Control traffic volume**

Rate management helps reduce unnecessary traffic and lowers the risk of disrupting the target application.

**Q6 — B: `--auto-tune`**

This option enables automatic request-rate tuning.

**Q7 — B: Stops a directory scan when excessive errors occur**

`--auto-bail` can stop a directory scan when Feroxbuster encounters excessive errors.

**Q8 — A**

`--smart` enables:

- `--auto-tune`
- `--collect-words`
- `--collect-backups`

**Q9 — B**

`--thorough` enables the smart features and adds:

- `--collect-extensions`
- `--scan-dir-listings`

**Q10 — A: `--resume-from`**

This option resumes a scan from a previously saved Feroxbuster state file.

```bash
feroxbuster --resume-from ferox-state
```

An ordinary results file is not a substitute for the state file.

---

### Section 04 — Filtering

**Q1 — B: `-C`**

The `-C` option excludes specified HTTP status codes.

**Q2 — A**

```bash
feroxbuster -u http://127.0.0.1:8000 -s 200,301
```

The `-s` option allows only the specified status codes.

**Q3 — B**

- `-s`: Status code allowlist.
- `-C`: Status code denylist.

These options are mutually exclusive.

**Q4 — A: `-S`**

The `-S` option filters responses based on response size.

**Q5 — B: `-W`**

The `-W` option filters responses by word count.

**Q6 — C: `-N`**

The `-N` option filters responses by line count.

**Q7 — A: `-X`**

The `-X` option supports regular expression-based response filtering.

**Q8 — A: Filters responses by similarity to a reference response**

`--filter-similar-to` compares responses against a reference response to help identify similar content.

**Q9 — B: `--dont-filter`**

This option disables automatic wildcard filtering. It does not disable manually configured filters.

**Q10 — B: Analyze response patterns and apply suitable filters**

Filtering should be based on observed response behavior. Always verify that useful results are not being excluded.

---

### Section 05 — Advanced Usage

**Q1 — B: `-H`**

The `-H` option adds custom HTTP headers.

```bash
feroxbuster -u http://127.0.0.1:8000 -H "X-Lab-Token: academy-demo"
```

**Q2 — A: `-b`**

The `-b` option supplies cookies with HTTP requests.

```bash
feroxbuster -u http://127.0.0.1:8000 -b "LABSESSID=academy-demo"
```

**Q3 — A: `--proxy`**

The `--proxy` option specifies a proxy URL.

```bash
feroxbuster -u http://127.0.0.1:8000 --proxy http://127.0.0.1:8080
```

**Q4 — B: `--insecure`**

This option disables TLS certificate verification. It does not disable HTTPS encryption.

**Q5 — B: `-T 15`**

The `-T` option controls the request timeout.

```bash
feroxbuster -u http://127.0.0.1:8000 -T 15
```

**Q6 — A: `--response-size-limit`**

This option limits the response body size Feroxbuster processes.

**Q7 — A: `--request-file request.txt`**

This option loads a request template from a file.

**Q8 — B: Newline-delimited JSON (NDJSON)**

Feroxbuster's JSON output consists of individual JSON objects separated by newlines, rather than a single JSON array.

**Q9 — B: The command-line value**

Command-line options override values defined in the TOML configuration file.

**Q10 — A: `--debug-log`**

This option specifies a file for debug logging and helps investigate unexpected behavior.

---

## 3. Final Scoring

| Score | Percentage | Result |
|---|---:|---|
| 45–50 | 90–100% | Outstanding |
| 40–44 | 80–88% | Excellent |
| 35–39 | 70–78% | Passed |
| 25–34 | 50–68% | Needs Improvement |
| 0–24 | 0–48% | Not Passed |

**Passing Requirement: 35 correct answers out of 50.**

## 4. Final Exam Completion Record

```text
FEROXBUSTER MASTER ACADEMY — FINAL EXAM

Candidate: __________________________

Section 01 — Fundamentals:       ____ / 10
Section 02 — Discovery:           ____ / 10
Section 03 — Enumeration:         ____ / 10
Section 04 — Filtering:           ____ / 10
Section 05 — Advanced Usage:      ____ / 10

------------------------------------------
TOTAL SCORE:                     ____ / 50
PERCENTAGE:                      ____ %
RESULT:                          __________

Completion Date:                 __________
```

## 5. Next Step

After completing the examination:

1. Compare your answers with this answer key.
2. Calculate your total score.
3. Review incorrect answers.
4. If you achieve at least 35/50, you meet the academy's final examination requirement.
5. Review the certificate template in `Certificate.md`.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
