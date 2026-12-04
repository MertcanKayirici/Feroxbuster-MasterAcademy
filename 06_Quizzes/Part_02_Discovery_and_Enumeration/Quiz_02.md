
# Quiz 02 — Discovery and Enumeration

## Overview

This quiz evaluates your understanding of Feroxbuster discovery and enumeration techniques, including wordlist selection, recursive scanning, recursion depth, file extensions, and advanced target enumeration.

**Difficulty:** Intermediate

**Question Count:** 20

**Question Type:** Multiple Choice

**Suggested Passing Score:** 14/20 (70%)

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

### Question 1 — Wordlist Selection

Why is choosing an appropriate wordlist important during directory enumeration?

A. It automatically disables HTTP errors.

B. It determines which potential paths and filenames are tested.

C. It increases the server's response size.

D. It removes the need for recursion.

---

### Question 2 — Wordlist Entries

Consider the following wordlist:

```text
admin
backup
dashboard
uploads
```

Which URL would Feroxbuster potentially request when scanning `http://127.0.0.1:8000`?

A. `http://127.0.0.1:8000/admin`

B. `http://127.0.0.1:8000/wordlist.txt`

C. `http://127.0.0.1:8000/feroxbuster`

D. `http://127.0.0.1:8000/scan`

---

### Question 3 — Recursive Scanning

What is the primary purpose of recursive scanning?

A. To scan only the website homepage.

B. To automatically follow every external link.

C. To discover additional content inside directories found during enumeration.

D. To disable requests to nested paths.

---

### Question 4 — Recursion Depth

What does the following option configure?

```bash
-d 3
```

A. Three HTTP requests per second.

B. A maximum recursion depth of three.

C. Three concurrent Feroxbuster processes.

D. Three file extensions.

---

### Question 5 — Disabling Recursion

Which option disables recursive scanning?

A. `--no-recursion`

B. `--no-extensions`

C. `--no-filter`

D. `--no-state`

---

### Question 6 — Extension Enumeration

Consider the following command:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -x html,php,txt
```

What does `-x html,php,txt` do?

A. Scans only files that already appear in the wordlist with those extensions.

B. Appends the specified extensions to wordlist entries.

C. Excludes HTML, PHP, and TXT responses.

D. Changes the target server's supported file types.

---

### Question 7 — Extension Limitations

A wordlist contains only the following entries:

```text
admin
dashboard
backup
```

The scan uses:

```bash
-x html,php
```

Which filename is a possible request candidate?

A. `config.json`

B. `admin.php`

C. `database.sql`

D. `secret.xml`

---

### Question 8 — Nested Directory Discovery

A scan discovers:

```text
/admin
```

Recursive enumeration may then test paths such as:

A. `/admin/dashboard`

B. `/external/admin`

C. `/admin/../`

D. `/dashboard/admin`

---

### Question 9 — Large Wordlists

What is a potential disadvantage of using an unnecessarily large wordlist?

A. It automatically disables recursion.

B. It can increase scan duration and generate additional requests.

C. It prevents HTTP status codes from being displayed.

D. It makes all discovered resources inaccessible.

---

### Question 10 — Directory Enumeration

Which command performs recursive enumeration with a maximum depth of two?

A.

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt -d 2
```

B.

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt -t 2
```

C.

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt -x 2
```

D.

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt -o 2
```

---

### Question 11 — Directory Depth Analysis

Consider the following discovered paths:

```text
/
├── admin/
│   └── dashboard/
│       └── reports/
├── docs/
│   └── api/
└── uploads/
```

Which path is deepest in this example?

A. `/admin`

B. `/docs/api`

C. `/admin/dashboard/reports`

D. `/uploads`

---

### Question 12 — Multiple Extensions

Which command correctly specifies multiple extensions?

A.

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt -x .html,.php,.txt
```

B.

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt -x html,php,txt
```

C.

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt --extensions html|php|txt
```

D.

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt -x html php txt
```

---

### Question 13 — Enumeration Strategy

You are assessing an authorized web application with a large number of possible directories.

Which approach is generally more reasonable?

A. Start with a suitable wordlist and controlled recursion settings, then expand based on findings.

B. Always use the largest available wordlist with unlimited recursion.

C. Disable all response filtering and ignore scan output.

D. Use the highest possible thread count regardless of server capacity.

---

### Question 14 — Target Paths

Which command targets a specific directory rather than only the website root?

A.

```bash
feroxbuster -u http://127.0.0.1:8000/admin \
  -w wordlist.txt
```

B.

```bash
feroxbuster -w http://127.0.0.1:8000/admin
```

C.

```bash
feroxbuster -x http://127.0.0.1:8000/admin
```

D.

```bash
feroxbuster -d http://127.0.0.1:8000/admin
```

---

### Question 15 — Wordlist and Extensions

A wordlist contains:

```text
login
config
backup
```

The scan uses:

```bash
-x php,txt
```

Which of the following is a possible generated candidate?

A. `login.php`

B. `index.html`

C. `database.sql`

D. `secret.xml`

---

### Question 16 — Enumeration Results

A scan discovers:

```text
/admin
/admin.php
/admin/dashboard
/admin/dashboard.php
```

What is the most appropriate interpretation?

A. Every discovered path is automatically a vulnerability.

B. The results indicate multiple discoverable resources that require further inspection and validation.

C. The server is definitely compromised.

D. The results prove that authentication is disabled.

---

### Question 17 — Scan Performance

Which factor can significantly influence enumeration performance?

A. Wordlist size and thread configuration.

B. The terminal background color.

C. The filename of the Feroxbuster executable.

D. The number of comments in the wordlist.

---

### Question 18 — Directory Listings

Why might discovering a directory be useful even if the directory itself does not return a successful response?

A. It may reveal a location worth investigating through additional enumeration.

B. It proves that the directory contains sensitive data.

C. It automatically grants access to the directory.

D. It disables the web server's access controls.

---

### Question 19 — Practical Command Analysis

Analyze the following command:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/wordlists/extended-directories.txt \
  -x html,txt \
  -d 3 \
  -t 25 \
  -o enumeration-results.txt
```

Which statement is correct?

A. It performs enumeration using the specified wordlist, appends HTML and TXT extensions, uses 25 threads, limits recursion depth to 3, and saves output to a file.

B. It scans exactly 25 directories and stops after three HTTP requests.

C. It scans only the root directory and disables recursive discovery.

D. It searches for PHP files and exports results as JSON.

---

### Question 20 — Enumeration Planning

You discover an `/api` directory during an authorized assessment.

What is a reasonable next step?

A. Assume that the API is vulnerable.

B. Investigate the discovered directory using an appropriate wordlist and controlled enumeration settings.

C. Immediately attempt to access unrelated external systems.

D. Stop the assessment because one directory was discovered.

---

## Scoring

| Correct Answers | Result |
|---|---|
| 0–9 | Needs Improvement |
| 10–13 | Developing |
| 14–16 | Good |
| 17–19 | Very Good |
| 20 | Excellent |

**Passing Score:** 14 out of 20 questions.

---

## After Completing the Quiz

1. Review all 20 questions.
2. Record your selected answers.
3. Open `Answer_Key.md`.
4. Compare your answers with the correct answers.
5. Review the explanations for incorrect answers.
6. Revisit the relevant enumeration lessons if necessary.

---

## Next Step

Continue with the answer key:

`Answer_Key.md`

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
