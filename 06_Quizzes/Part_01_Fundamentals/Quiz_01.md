
# Quiz 01 — Fundamentals

## Overview

This quiz evaluates your understanding of Feroxbuster fundamentals, including its purpose, installation, basic command structure, target configuration, and common command-line options.

**Difficulty:** Beginner

**Question Count:** 15

**Question Type:** Multiple Choice

**Suggested Passing Score:** 70%

---

## Instructions

- Read each question carefully.
- Select only one answer for each question.
- Each question has four possible answers.
- Each correct answer is worth 1 point.
- There is no penalty for incorrect answers.
- Check your answers using the separate `Answer_Key.md` file after completing the quiz.

---

## Questions

### Question 1 — What Is Feroxbuster?

What is the primary purpose of Feroxbuster?

A. Performing SQL injection attacks.

B. Discovering directories and files on web servers through forced browsing.

C. Capturing and analyzing network packets.

D. Cracking password hashes.

---

### Question 2 — Tool Category

Which category best describes Feroxbuster?

A. Network packet analyzer.

B. Password auditing tool.

C. Web content discovery tool.

D. Exploitation framework.

---

### Question 3 — Target Specification

Which option specifies the target URL in a basic Feroxbuster command?

A. `-w`

B. `-x`

C. `-u`

D. `-t`

---

### Question 4 — Wordlists

What is the purpose of the `-w` option?

A. Specifies the wordlist used for enumeration.

B. Specifies the output filename.

C. Defines the maximum recursion depth.

D. Enables wildcard filtering.

---

### Question 5 — Basic Command

Which command correctly performs a basic directory discovery scan against a local web server?

A. `feroxbuster -w http://127.0.0.1:8000`

B. `feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt`

C. `feroxbuster -x http://127.0.0.1:8000 -t wordlist.txt`

D. `feroxbuster --scan wordlist.txt`

---

### Question 6 — Extensions

What does the `-x` option do?

A. Excludes specified directories.

B. Enables HTTPS certificate verification.

C. Appends specified file extensions to wordlist entries.

D. Exports scan results to XML.

---

### Question 7 — Thread Configuration

Which option controls the number of threads used by a Feroxbuster scan?

A. `-d`

B. `-t`

C. `-w`

D. `-o`

---

### Question 8 — Recursion Depth

What does the `-d` option control?

A. Maximum recursion depth.

B. Request timeout.

C. Number of wordlists.

D. Response size limit.

---

### Question 9 — Output File

Which option specifies a file where Feroxbuster should save its output?

A. `-w`

B. `-x`

C. `-o`

D. `-d`

---

### Question 10 — HTTP Status Codes

A Feroxbuster scan discovers a resource that returns HTTP 200.

What does this status code generally indicate?

A. The requested resource was successfully served.

B. The server requires authentication.

C. The resource was permanently moved.

D. The server encountered an internal error.

---

### Question 11 — HTTP 403

What does HTTP status code 403 generally mean?

A. The requested resource was not found.

B. The server understood the request but refuses to authorize it.

C. The request was successfully completed.

D. The server is temporarily unavailable.

---

### Question 12 — HTTPS

Which statement about scanning HTTPS targets is correct?

A. Feroxbuster cannot scan HTTPS targets.

B. HTTPS targets must always use port 443.

C. Feroxbuster can scan HTTPS targets, including targets using non-standard ports.

D. HTTPS scanning automatically disables certificate verification.

---

### Question 13 — Quiet Mode

What is the purpose of the `-q` option?

A. Disables recursive scanning.

B. Hides the banner and progress output.

C. Disables all HTTP requests.

D. Removes discovered URLs from the output.

---

### Question 14 — Responsible Usage

Which of the following is the correct approach before scanning a public web application?

A. Scan it immediately if the website is publicly accessible.

B. Increase the thread count to avoid detection.

C. Obtain explicit authorization or use an environment where testing is permitted.

D. Assume that directory discovery is harmless in every situation.

---

### Question 15 — Practical Command Analysis

Consider the following command:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  -x html,php,txt \
  -t 20 \
  -d 2 \
  -o results.txt
```

What does this command do?

A. Scans the target using the specified wordlist, appends the listed extensions, uses 20 threads, limits recursion depth to 2, and saves output to `results.txt`.

B. Scans only PHP files, disables recursion, and saves results as JSON.

C. Performs 20 separate scans with a recursion depth of 20.

D. Scans the local filesystem and exports discovered files to `results.txt`.

---

## Scoring

| Correct Answers | Result |
|---|---|
| 0–7 | Needs Improvement |
| 8–10 | Developing |
| 11–12 | Good |
| 13–14 | Very Good |
| 15 | Excellent |

**Passing Score:** 11 out of 15 questions.

---

## After Completing the Quiz

1. Review your selected answers.
2. Open `Answer_Key.md`.
3. Compare your answers with the correct answers.
4. Review the explanations for questions you answered incorrectly.
5. Revisit the relevant fundamentals lessons if necessary.

---

## Next Step

Continue with the answer key:

`Answer_Key.md`

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
