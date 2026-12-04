
# Quiz 03 — Filtering and Recursion

## Overview

This quiz evaluates your understanding of Feroxbuster filtering capabilities, HTTP response analysis, wildcard handling, and recursive enumeration control.

You will be tested on status code filtering, response size filtering, word and line count filtering, regular expressions, similarity filtering, and combined filtering strategies.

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

### Question 1 — Filtering Purpose

What is the primary purpose of filtering in Feroxbuster?

A. To increase the number of directories on the target.

B. To reduce irrelevant results and make scan output easier to analyze.

C. To bypass every server-side access restriction.

D. To automatically identify exploitable vulnerabilities.

---

### Question 2 — Status Code Deny-List

Which option specifies HTTP status codes that should be filtered out?

A. `-s`

B. `-C`

C. `-S`

D. `-W`

---

### Question 3 — Status Code Allow-List

Which option specifies HTTP status codes that should be included in the results?

A. `-s`

B. `-C`

C. `-N`

D. `-X`

---

### Question 4 — Deny-List Analysis

Consider the following command:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -C 404
```

What does `-C 404` configure?

A. Only HTTP 404 responses are displayed.

B. HTTP 404 responses are filtered out.

C. All responses are converted to HTTP 404.

D. The scan stops after 404 requests.

---

### Question 5 — Allow-List Analysis

What is the purpose of the following option?

```bash
-s 200,301,302
```

A. Filters out HTTP 200, 301, and 302 responses.

B. Includes only the specified HTTP status codes.

C. Changes the target server's HTTP status codes.

D. Sets the maximum number of redirects.

---

### Question 6 — Filtering Compatibility

Which statement about `-C` and `-s` is correct?

A. They must always be used together.

B. They are interchangeable options.

C. They are mutually exclusive status-code filtering options.

D. They control recursion depth.

---

### Question 7 — Response Size Filtering

Which option filters responses based on their response size?

A. `-S`

B. `-W`

C. `-N`

D. `-X`

---

### Question 8 — Word Count Filtering

Which option filters responses based on the number of words in their response bodies?

A. `-S`

B. `-W`

C. `-N`

D. `-C`

---

### Question 9 — Line Count Filtering

Which option filters responses based on the number of lines in their response bodies?

A. `-X`

B. `-s`

C. `-N`

D. `-S`

---

### Question 10 — Regex Filtering

What is the purpose of the `-X` option?

A. Filtering responses using a regular expression.

B. Enabling HTTPS certificate verification.

C. Specifying file extensions.

D. Configuring maximum recursion depth.

---

### Question 11 — Response Similarity

What does the `--filter-similar-to` option do?

A. Filters responses based on similarity to a reference response.

B. Compares the target URL with a wordlist filename.

C. Removes duplicate directory names from the wordlist.

D. Changes the response body returned by the server.

---

### Question 12 — Wildcard Responses

What is a wildcard response scenario in web content discovery?

A. The server returns a similar or identical response for many nonexistent paths.

B. The server blocks every HTTP request.

C. The server accepts only HTTPS connections.

D. The wordlist contains wildcard characters.

---

### Question 13 — Automatic Wildcard Filtering

What is the purpose of Feroxbuster's automatic wildcard filtering?

A. To automatically remove every HTTP 200 response.

B. To help identify and suppress responses that appear to represent wildcard behavior.

C. To disable all manual filtering options.

D. To prevent recursive scanning.

---

### Question 14 — Disabling Automatic Wildcard Filtering

Which option disables automatic wildcard filtering?

A. `--no-recursion`

B. `--dont-filter`

C. `--no-state`

D. `--quiet`

---

### Question 15 — Combined Filtering

Consider the following command:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -C 404 \
  -S 1234
```

What filtering behavior is configured?

A. Filters out HTTP 404 responses and responses with a size of 1234 bytes.

B. Includes only HTTP 404 responses and responses larger than 1234 bytes.

C. Sets the recursion depth to 404 and thread count to 1234.

D. Filters out all responses except HTTP 200.

---

### Question 16 — Filtering Interpretation

A scan produces many responses with identical response sizes.

What is the most appropriate next step?

A. Immediately conclude that every response is a valid resource.

B. Investigate whether the target uses wildcard responses and compare response characteristics.

C. Disable all filtering permanently.

D. Assume that the target contains no directories.

---

### Question 17 — Filtering Limitations

Why should filtering results be reviewed carefully?

A. Filtering can hide potentially relevant responses if the selected criteria are inappropriate.

B. Filtering always changes the target website.

C. Filtering automatically disables HTTP requests.

D. Filtering guarantees that every remaining result is a vulnerability.

---

### Question 18 — Recursive Scanning and Filtering

Which statement correctly describes recursion and filtering?

A. Filtering and recursion are the same feature.

B. Recursion controls how deeply Feroxbuster explores directories, while filtering controls which responses are displayed or retained.

C. Filtering always disables recursion.

D. Recursion only works when all filtering options are disabled.

---

### Question 19 — Practical Command Analysis

Analyze the following command:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -d 2 \
  -C 404 \
  -W 10 \
  -N 5 \
  -t 20
```

Which statement is correct?

A. It configures a recursion depth of 2, filters HTTP 404 responses, filters responses based on word count 10 and line count 5, and uses 20 threads.

B. It includes only HTTP 404 responses, scans five directories, and uses ten threads.

C. It disables recursion and filters responses based on their file extensions.

D. It performs two scans and stops after five HTTP requests.

---

### Question 20 — Filtering Strategy

During an authorized assessment, a target returns similar response bodies for nonexistent paths.

Which approach is most appropriate?

A. Ignore the behavior and treat every response as a valid discovery.

B. Investigate the wildcard behavior, compare response characteristics, and select appropriate filtering options.

C. Remove the wordlist and stop all testing.

D. Assume that every HTTP 200 response is a legitimate application page.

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
6. Revisit the relevant filtering and recursion lessons if necessary.

---

## Next Step

Continue with the answer key:

`Answer_Key.md`

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
