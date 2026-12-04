
# Part 05 — Real-World Scenarios Answer Key

This document contains the correct answers and explanations for the Part 05 Real-World Scenarios Quiz.

**Total Questions:** 20  
**Passing Score:** 14/20 (70%)

---

## Answer Key

| Question | Correct Answer | Topic |
|---|---|---|
| Q1 | A | Defining the Target |
| Q2 | B | Choosing a Wordlist |
| Q3 | B | Extension Discovery |
| Q4 | A | Recursive Discovery |
| Q5 | B | Limiting Recursion |
| Q6 | B | Reducing Request Volume |
| Q7 | A | Thread Configuration |
| Q8 | B | Status Code Filtering |
| Q9 | C | Response Size Filtering |
| Q10 | B | Wildcard Filtering |
| Q11 | A | Backup Collection |
| Q12 | A | Extension Collection |
| Q13 | A | Parallel Target Scanning |
| Q14 | B | Concurrent Directory Scans |
| Q15 | B | Resuming a Scan |
| Q16 | A | Saving Results |
| Q17 | B | Structured Output |
| Q18 | A | Cookie Authentication |
| Q19 | B | Interpreting HTTP 403 |
| Q20 | C | Responsible Scanning |

---

## Detailed Explanations

### Q1. Defining the Target

**Correct Answer: A**

```bash
feroxbuster -u http://127.0.0.1:8000
```

The `-u` option specifies the target URL. It is required when providing a single target directly through the command line.

### Q2. Choosing a Wordlist

**Correct Answer: B) A directory and file wordlist**

Feroxbuster performs word-based discovery. It uses entries from a wordlist to construct candidate paths and request them against the target.

The quality and relevance of the wordlist can significantly affect discovery results.

### Q3. Extension Discovery

**Correct Answer: B**

```bash
feroxbuster -u http://127.0.0.1:8000 -x php,html,txt
```

The `-x` option specifies file extensions to append to wordlist entries.

Extensions are provided as comma-separated values without leading dots.

### Q4. Recursive Discovery

**Correct Answer: A) Recursive scanning**

Recursive scanning allows Feroxbuster to continue discovering content inside directories it finds.

For example, discovering `/admin/` can lead to additional requests under that directory.

### Q5. Limiting Recursion

**Correct Answer: B) `-d 2`**

The `-d` option controls the maximum recursion depth.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 -d 2
```

This limits how deeply Feroxbuster follows discovered directory paths.

### Q6. Reducing Request Volume

**Correct Answer: B**

Reducing concurrency and configuring an appropriate request rate limit helps control traffic sent to the application.

This is particularly important when testing systems with limited resources or strict operational requirements.

A responsible scan should avoid unnecessary load.

### Q7. Understanding Thread Configuration

**Correct Answer: A) `-t`**

The `-t` option controls the number of worker threads.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 -t 10
```

Reducing the thread count can help lower concurrent request activity.

### Q8. Filtering Common Responses

**Correct Answer: B) `-C 404`**

The `-C` option excludes specified HTTP status codes.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 -C 404
```

This is useful when the target returns predictable 404 responses for nonexistent resources.

### Q9. Filtering by Response Size

**Correct Answer: C) `-S 1200`**

The `-S` option filters responses by size.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 -S 1200
```

This can help remove repetitive responses that are not useful during enumeration.

### Q10. Wildcard Responses

**Correct Answer: B) `--dont-filter`**

Feroxbuster uses automatic filtering to help identify wildcard responses.

The `--dont-filter` option disables this automatic filtering behavior.

It does not disable manually configured filters.

### Q11. Discovering Backup Files

**Correct Answer: A) `--collect-backups`**

The `--collect-backups` option enables collection of potential backup-file extensions during scanning.

Backup files can sometimes expose old application versions, configuration information, or other sensitive content.

Discovery does not automatically mean that a file is vulnerable or contains sensitive information.

### Q12. Discovering Additional Extensions

**Correct Answer: A) `--collect-extensions`**

The `--collect-extensions` option enables extension collection.

Feroxbuster can use discovered extension information to expand its enumeration process.

This can help identify file types that were not initially included in the extension list.

### Q13. Scanning Multiple Targets

**Correct Answer: A) `--parallel`**

The `--parallel` option launches parallel child Feroxbuster instances for URLs supplied through standard input.

Example:

```bash
cat targets.txt | feroxbuster --parallel
```

This is useful when processing multiple authorized targets.

### Q14. Limiting Concurrent Directory Scans

**Correct Answer: B) `-L`**

The `-L` option controls the maximum number of concurrent directory scans.

It is different from `-t`, which controls worker threads.

Understanding this distinction is important when tuning recursive scans.

### Q15. Resuming an Interrupted Scan

**Correct Answer: B) `--resume-from`**

The `--resume-from` option allows Feroxbuster to continue from a previously saved state file.

Example:

```bash
feroxbuster --resume-from ferox-state
```

The option expects a Feroxbuster state file, not an ordinary results file.

### Q16. Saving Results

**Correct Answer: A) `--output`**

The `--output` option specifies the file where scan results are saved.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 --output results.txt
```

This makes it easier to review findings after the scan finishes.

### Q17. Processing Results Automatically

**Correct Answer: B) NDJSON output**

NDJSON stores one JSON object per line.

This format is convenient for scripts because each result can be processed independently.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 --json --output results.json
```

The output file contains newline-delimited JSON records rather than a single JSON array.

### Q18. Authenticated Discovery

**Correct Answer: A**

```bash
feroxbuster -u http://127.0.0.1:8000 -b "LABSESSID=academy-demo"
```

The `-b` option supplies cookies with HTTP requests.

This allows Feroxbuster to access resources that require an authenticated session, provided the supplied cookie is valid.

### Q19. Interpreting Scan Results

**Correct Answer: B) The server returned Forbidden**

HTTP 403 means the server understood the request but refused access.

It does not prove that the path is vulnerable or that the resource is nonexistent.

A 403 response can indicate access restrictions, authorization requirements, or server-side access policies.

### Q20. Planning a Responsible Scan

**Correct Answer: C**

A responsible scanning process should include:

- Confirming the authorized testing scope.
- Selecting suitable wordlists.
- Configuring appropriate concurrency and request limits.
- Monitoring application behavior.
- Recording and documenting findings.
- Avoiding unnecessary requests outside the approved scope.

The goal is to perform useful discovery without causing avoidable disruption.

---

## Scoring Guide

| Correct Answers | Result |
|---|---|
| 18–20 | Excellent |
| 16–17 | Very Good |
| 14–15 | Passed |
| 10–13 | Needs Improvement |
| 0–9 | Review Required |

**Passing Score: 14/20 (70%)**

## Recommended Review Topics

If you scored below 14, revisit:

- Target selection and wordlists
- Extensions and recursive discovery
- Thread count and concurrent directory scans
- Status code and response size filtering
- Wildcard response handling
- Backup and extension collection
- Parallel scanning and scan resumption
- Output formats and authenticated discovery
- HTTP status code interpretation
- Responsible scanning practices

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
