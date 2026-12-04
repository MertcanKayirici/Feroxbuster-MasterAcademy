
# Part 05 — Real-World Scenarios Quiz

This quiz evaluates your ability to apply Feroxbuster in realistic web content discovery and enumeration scenarios.

## Quiz Information

- **Part:** 05 — Real-World Scenarios
- **Questions:** 20
- **Passing Score:** 14/20 (70%)
- **Question Type:** Multiple Choice
- **Difficulty:** Advanced

---

## Questions

### Q1. Defining the Target

You have permission to test a web application hosted at:

```text
http://127.0.0.1:8000
```

Which command correctly starts a basic directory discovery scan?

A) `feroxbuster -u http://127.0.0.1:8000`

B) `feroxbuster -d http://127.0.0.1:8000`

C) `feroxbuster -x http://127.0.0.1:8000`

D) `feroxbuster --target-file http://127.0.0.1:8000`

### Q2. Choosing a Wordlist

You are testing a web application and want to discover common directories and files.

Which resource is essential for Feroxbuster's word-based discovery process?

A) A password database

B) A directory and file wordlist

C) A packet capture file

D) A database backup

### Q3. Extension Discovery

You want to test each wordlist entry with the extensions `php`, `html`, and `txt`.

Which command is correct?

A) `feroxbuster -u http://127.0.0.1:8000 -x .php,.html,.txt`

B) `feroxbuster -u http://127.0.0.1:8000 -x php,html,txt`

C) `feroxbuster -u http://127.0.0.1:8000 --extensions .php/.html/.txt`

D) `feroxbuster -u http://127.0.0.1:8000 -e php html txt`

### Q4. Recursive Discovery

You discover a directory named `/admin/`. You want Feroxbuster to continue discovering content inside discovered directories.

Which behavior should you use?

A) Recursive scanning

B) Silent mode

C) JSON output

D) TLS verification

### Q5. Limiting Recursion

A target contains deeply nested directories. You want to limit recursive discovery to a maximum depth of two.

Which option should you use?

A) `-t 2`

B) `-d 2`

C) `-L 2`

D) `-x 2`

### Q6. Reducing Request Volume

During an authorized test, the application becomes unstable under heavy request traffic.

Which approach is most appropriate?

A) Increase the thread count immediately.

B) Reduce concurrency and configure an appropriate request rate limit.

C) Disable all response filtering.

D) Enable every available extension.

### Q7. Understanding Thread Configuration

You want to reduce the number of concurrent worker threads used by Feroxbuster.

Which option controls the thread count?

A) `-t`

B) `-d`

C) `-x`

D) `-C`

### Q8. Filtering Common Responses

A target returns HTTP 404 for nonexistent paths. You want to exclude these responses from the results.

Which option should you use?

A) `-s 404`

B) `-C 404`

C) `-S 404`

D) `-N 404`

### Q9. Filtering by Response Size

During enumeration, you discover that nonexistent paths consistently return responses with a size of 1200 bytes.

Which option can exclude responses matching that size?

A) `-W 1200`

B) `-N 1200`

C) `-S 1200`

D) `-C 1200`

### Q10. Wildcard Responses

A web application returns the same generic response for many nonexistent paths. Feroxbuster's automatic wildcard filtering may help.

What should you do if you need to disable this automatic filtering behavior?

A) `--no-recursion`

B) `--dont-filter`

C) `--silent`

D) `--no-state`

### Q11. Discovering Backup Files

You want Feroxbuster to collect potential backup-file extensions during scanning.

Which option is associated with this feature?

A) `--collect-backups`

B) `--backup-only`

C) `--save-backups`

D) `--find-archives`

### Q12. Discovering Additional Extensions

During a scan, you want Feroxbuster to collect extensions it encounters and use that information to improve discovery.

Which option enables extension collection?

A) `--collect-extensions`

B) `--extension-mode`

C) `--auto-extensions-only`

D) `--extension-filter`

### Q13. Scanning Multiple Targets

You have a list of authorized URLs and want to launch parallel child Feroxbuster instances for URLs supplied through standard input.

Which option supports this behavior?

A) `--parallel`

B) `--threads`

C) `--scan-limit`

D) `--recursive`

### Q14. Limiting Concurrent Directory Scans

A large recursive scan is generating too many simultaneous directory scans.

Which option controls the maximum concurrent directory scans?

A) `-t`

B) `-L`

C) `-d`

D) `-x`

### Q15. Resuming an Interrupted Scan

Your scan was interrupted, and you want to continue from a previously saved Feroxbuster state file.

Which option should you use?

A) `--continue`

B) `--resume-from`

C) `--restore-output`

D) `--load-results`

### Q16. Saving Results

You want to save scan results to a file for later analysis.

Which option should you use?

A) `--output`

B) `--save-session`

C) `--export-results`

D) `--write-log`

### Q17. Processing Results Automatically

You want to process Feroxbuster findings with a custom Python script.

Which output format is most suitable for line-by-line structured processing?

A) Plain terminal banner output

B) NDJSON output

C) An HTML screenshot

D) A terminal progress bar

### Q18. Authenticated Discovery

A web application requires a valid session cookie before showing protected directories.

Which command correctly supplies a session cookie?

A) `feroxbuster -u http://127.0.0.1:8000 -b "LABSESSID=academy-demo"`

B) `feroxbuster -u http://127.0.0.1:8000 -C "LABSESSID=academy-demo"`

C) `feroxbuster -u http://127.0.0.1:8000 -S "LABSESSID=academy-demo"`

D) `feroxbuster -u http://127.0.0.1:8000 -x "LABSESSID=academy-demo"`

### Q19. Interpreting Scan Results

During a scan, Feroxbuster reports a discovered path with HTTP status code 403.

What is the most appropriate interpretation?

A) The path definitely does not exist.

B) The server returned Forbidden; access is restricted or denied.

C) The server is offline.

D) The path is automatically vulnerable.

### Q20. Planning a Responsible Scan

You are preparing to enumerate a production application for which you have written authorization.

Which approach demonstrates the best operational practice?

A) Start with maximum threads and no request limits.

B) Scan every discovered external host without checking scope.

C) Confirm the authorized scope, choose suitable wordlists, control request volume, monitor application behavior, and document findings.

D) Disable all filtering and ignore server errors.

---

## Completion Checklist

- [ ] I answered all 20 questions.
- [ ] I considered the practical implications of each scenario.
- [ ] I reviewed the questions I was unsure about.
- [ ] I checked my answers against the answer key.
- [ ] I achieved at least 14 correct answers.

## Scoring

| Correct Answers | Result |
|---|---|
| 18–20 | Excellent |
| 16–17 | Very Good |
| 14–15 | Passed |
| 10–13 | Needs Improvement |
| 0–9 | Review Required |

**Passing Score: 14/20 (70%)**

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
