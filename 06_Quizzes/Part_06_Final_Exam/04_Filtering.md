
# Final Exam — Section 04: Filtering

This section evaluates your understanding of Feroxbuster's response filtering capabilities, including status codes, response size, word count, line count, regular expressions, and wildcard response handling.

## Exam Information

- **Exam:** Feroxbuster Master Academy — Final Exam
- **Section:** 04 — Filtering
- **Questions:** 10
- **Question Type:** Multiple Choice
- **Difficulty:** Intermediate to Advanced

---

## Questions

### Q1. Status Code Filtering

Which option excludes specified HTTP status codes from Feroxbuster's results?

A) `-s`

B) `-C`

C) `-S`

D) `-N`

### Q2. Status Code Allowlist

You want to display only responses with HTTP status codes 200 and 301.

Which command is appropriate?

A) `feroxbuster -u http://127.0.0.1:8000 -s 200,301`

B) `feroxbuster -u http://127.0.0.1:8000 -C 200,301`

C) `feroxbuster -u http://127.0.0.1:8000 -S 200,301`

D) `feroxbuster -u http://127.0.0.1:8000 -N 200,301`

### Q3. Status Code Filtering Rules

Which statement about `-s` and `-C` is correct?

A) Both options enable recursion.

B) `-s` allows specified status codes, while `-C` denies specified status codes.

C) `-s` filters response sizes, while `-C` filters word counts.

D) Both options filter responses using regular expressions.

### Q4. Response Size Filtering

Which option filters responses based on their size?

A) `-S`

B) `-W`

C) `-N`

D) `-X`

### Q5. Word Count Filtering

You want to filter responses based on the number of words they contain.

Which option should you use?

A) `-S`

B) `-W`

C) `-N`

D) `-C`

### Q6. Line Count Filtering

Which option filters responses according to their line count?

A) `-X`

B) `-S`

C) `-N`

D) `-W`

### Q7. Regular Expression Filtering

You want to exclude responses matching a specific regular expression.

Which option supports this behavior?

A) `-X`

B) `-x`

C) `-H`

D) `-L`

### Q8. Similar Response Filtering

What is the purpose of `--filter-similar-to`?

A) It filters responses based on similarity to a reference response.

B) It filters responses by HTTP status code only.

C) It disables all automatic filtering.

D) It changes the target URL.

### Q9. Wildcard Response Handling

A web application returns similar responses for nonexistent paths. You want to disable Feroxbuster's automatic wildcard filtering.

Which option should you use?

A) `--no-recursion`

B) `--dont-filter`

C) `--no-state`

D) `--quiet`

### Q10. Filtering Strategy

During an authorized scan, you discover that many nonexistent paths return responses with identical sizes and word counts.

What is the most appropriate approach?

A) Ignore all response characteristics and increase thread count.

B) Analyze the response patterns and apply suitable filters, then verify that meaningful results are not being excluded.

C) Disable recursion and stop the scan immediately.

D) Assume every response is a valid resource.

---

## Section Completion Checklist

- [ ] I answered all 10 questions.
- [ ] I understand status code allowlists and denylists.
- [ ] I can distinguish `-s` from `-C`.
- [ ] I understand response size filtering.
- [ ] I understand word and line count filtering.
- [ ] I know how regular expression filtering works.
- [ ] I understand similarity and wildcard filtering.
- [ ] I know why filters should be validated against actual responses.

## Review Guidance

Review the following topics before continuing:

- Status code filtering (`-s`, `-C`)
- Response size filtering (`-S`)
- Word count filtering (`-W`)
- Line count filtering (`-N`)
- Regular expression filtering (`-X`)
- Similarity filtering (`--filter-similar-to`)
- Automatic wildcard filtering
- Disabling automatic filtering (`--dont-filter`)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
