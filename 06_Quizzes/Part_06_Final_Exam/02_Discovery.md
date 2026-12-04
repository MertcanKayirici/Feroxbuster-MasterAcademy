
# Final Exam — Section 02: Discovery

This section evaluates your understanding of content discovery, wordlist selection, file extensions, recursive scanning, and techniques for identifying hidden web resources.

## Exam Information

- **Exam:** Feroxbuster Master Academy — Final Exam
- **Section:** 02 — Discovery
- **Questions:** 10
- **Question Type:** Multiple Choice
- **Difficulty:** Intermediate

---

## Questions

### Q1. Directory Discovery

What is the main purpose of directory discovery?

A) To identify hidden or unlinked directories and resources on a web server.

B) To modify server configuration files.

C) To analyze encrypted network traffic.

D) To identify user passwords.

### Q2. Wordlist Selection

You are testing a web application built with PHP. Which approach is most appropriate when selecting a wordlist?

A) Use an unrelated password list.

B) Choose a content discovery wordlist relevant to the application's technology and structure.

C) Use only IP addresses.

D) Avoid wordlists entirely.

### Q3. Extension Configuration

Which command tests wordlist entries with PHP and HTML extensions?

A) `feroxbuster -u http://127.0.0.1:8000 -x php,html`

B) `feroxbuster -u http://127.0.0.1:8000 -d php,html`

C) `feroxbuster -u http://127.0.0.1:8000 -t php,html`

D) `feroxbuster -u http://127.0.0.1:8000 -H php,html`

### Q4. Extension Behavior

What does the `-x php,html` option do?

A) Scans only files ending in `.php` and `.html`, regardless of the wordlist.

B) Appends the specified extensions to wordlist entries.

C) Changes the target server's file extensions.

D) Filters responses based on their content type.

### Q5. Recursive Enumeration

What happens when Feroxbuster discovers a directory during recursive scanning?

A) It can begin scanning inside that discovered directory.

B) It automatically deletes the directory.

C) It stops the entire scan.

D) It changes the target URL permanently.

### Q6. Recursion Depth

Which option limits the maximum recursion depth?

A) `-t`

B) `-d`

C) `-L`

D) `-x`

### Q7. Disabling Recursion

You want to discover resources only at the specified target level, without recursively scanning discovered directories.

Which option should you use?

A) `--no-recursion`

B) `--dont-filter`

C) `--no-state`

D) `--silent`

### Q8. Backup Discovery

Why can backup-file discovery be valuable during an authorized assessment?

A) Backup files may expose outdated application files or sensitive information.

B) Backup files always contain administrator passwords.

C) Backup files automatically reveal the server's physical location.

D) Backup files guarantee remote code execution.

### Q9. Extension Collection

Which option enables Feroxbuster to collect additional file extensions encountered during scanning?

A) `--collect-extensions`

B) `--extension-filter`

C) `--extension-only`

D) `--no-extensions`

### Q10. Discovery Strategy

You are testing an application with several nested sections and different file types. Which strategy is most appropriate?

A) Use one arbitrary wordlist and ignore discovered directories.

B) Select relevant wordlists, configure useful extensions, enable appropriate recursion, and monitor scan results.

C) Use only the root URL without any discovery options.

D) Increase request volume without considering application behavior.

---

## Section Completion Checklist

- [ ] I answered all 10 questions.
- [ ] I understand wordlist-based discovery.
- [ ] I can configure file extensions correctly.
- [ ] I understand recursive enumeration.
- [ ] I know how to control recursion depth.
- [ ] I understand the value of backup and extension discovery.

## Review Guidance

Review the following topics before continuing:

- Wordlist selection
- File extension configuration
- Recursive discovery
- Recursion depth
- Disabling recursion
- Backup-file collection
- Extension collection
- Responsible discovery strategies

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
