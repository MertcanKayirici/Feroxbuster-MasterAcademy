
# Final Exam — Section 03: Enumeration

This section evaluates your ability to configure and manage Feroxbuster enumeration, control scan concurrency, handle multiple targets, and interpret discovered resources.

## Exam Information

- **Exam:** Feroxbuster Master Academy — Final Exam
- **Section:** 03 — Enumeration
- **Questions:** 10
- **Question Type:** Multiple Choice
- **Difficulty:** Intermediate to Advanced

---

## Questions

### Q1. Thread Configuration

Which option controls the number of worker threads used by Feroxbuster?

A) `-d`

B) `-t`

C) `-L`

D) `-x`

### Q2. Concurrent Directory Scans

What does the `-L` option control?

A) Maximum recursion depth

B) Maximum concurrent directory scans

C) Number of file extensions

D) Maximum response size

### Q3. Thread Count vs. Scan Limit

What is the difference between `-t` and `-L`?

A) Both options control recursion depth.

B) `-t` controls worker threads, while `-L` controls concurrent directory scans.

C) `-t` controls response size, while `-L` controls timeout.

D) Both options control file extensions.

### Q4. Parallel Scanning

You have multiple authorized target URLs supplied through standard input. Which option launches parallel child Feroxbuster instances?

A) `--parallel`

B) `--recursive`

C) `--auto-tune`

D) `--scan-limit`

### Q5. Request Rate Management

Why should you configure an appropriate request rate during an assessment?

A) To guarantee that every hidden resource is discovered.

B) To control traffic volume and reduce the risk of disrupting the target.

C) To disable HTTP status codes.

D) To bypass authentication.

### Q6. Automatic Rate Adjustment

Which option enables Feroxbuster's automatic rate-tuning behavior?

A) `--auto-bail`

B) `--auto-tune`

C) `--collect-words`

D) `--no-recursion`

### Q7. Automatic Scan Termination

What is the purpose of `--auto-bail`?

A) To automatically increase the wordlist size.

B) To stop a directory scan when excessive errors are encountered.

C) To follow every redirect.

D) To disable all response filtering.

### Q8. Smart Scanning

Which statement correctly describes `--smart`?

A) It enables automatic tuning, word collection, and backup collection.

B) It disables recursion and all filtering.

C) It only changes the output format to JSON.

D) It launches parallel scans for every discovered directory.

### Q9. Thorough Scanning

How does `--thorough` relate to `--smart`?

A) It disables all features enabled by `--smart`.

B) It enables smart features and adds extension collection and directory-listing scanning.

C) It only increases the request timeout.

D) It replaces the wordlist with a password list.

### Q10. Interrupted Enumeration

A Feroxbuster scan was interrupted. You want to resume it using a previously saved Feroxbuster state file.

Which option should you use?

A) `--resume-from`

B) `--output`

C) `--debug-log`

D) `--request-file`

---

## Section Completion Checklist

- [ ] I answered all 10 questions.
- [ ] I understand worker thread configuration.
- [ ] I can distinguish thread count from concurrent directory scan limits.
- [ ] I understand parallel target scanning.
- [ ] I know how to manage request volume.
- [ ] I understand automatic tuning and scan termination.
- [ ] I can distinguish smart and thorough scanning.
- [ ] I understand how to resume an interrupted scan.

## Review Guidance

Review the following topics before continuing:

- Worker threads (`-t`)
- Concurrent directory scans (`-L`)
- Parallel scanning (`--parallel`)
- Request rate management
- Automatic tuning (`--auto-tune`)
- Automatic scan termination (`--auto-bail`)
- Smart scanning (`--smart`)
- Thorough scanning (`--thorough`)
- Scan state and resumption (`--resume-from`)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
