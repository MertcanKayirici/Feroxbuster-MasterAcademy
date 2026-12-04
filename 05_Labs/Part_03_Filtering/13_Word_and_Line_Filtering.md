
# Lab 13 — Word and Line Filtering

## 1. Lab Overview

HTTP responses can contain different amounts of text, even when they share the same status code or response size.

Some web applications generate standardized error pages for nonexistent resources. These pages may contain similar word counts or line counts, making them useful signals during content discovery.

Feroxbuster provides two options for filtering responses based on their content:

- `-W` — Filters by response word count.
- `-N` — Filters by response line count.

In this lab, you will inspect response content, identify repeated word and line counts, and apply these filters to improve enumeration results.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand response word counts.
- Understand response line counts.
- Measure word and line counts using command-line tools.
- Use the `-W` option.
- Use the `-N` option.
- Compare word, line, and response size filtering.
- Identify potential false positives and false negatives.
- Combine multiple filtering techniques.

---

## 2. Lab Environment

Start the local web server:

```bash
cd ~/feroxbuster-lab/public

python3 -m http.server 8000 --bind 127.0.0.1
```

Open a second terminal.

Set the target:

```bash
TARGET="http://127.0.0.1:8000"
```

Set the wordlist:

```bash
WORDLIST="$HOME/feroxbuster-lab/wordlists/files.txt"
```

Create the results directory:

```bash
mkdir -p ~/feroxbuster-lab/results
```

Verify connectivity:

```bash
curl -I "$TARGET"
```

---

## 3. Understanding Word Counts

A word count represents the number of words in a response body.

Consider this example:

```text
Welcome to the application.
This is a demonstration page.
Explore the available resources.
```

The response contains multiple words distributed across three lines.

Word counts can help distinguish responses that contain different amounts of text.

### Why Word Counts Matter

Imagine an application that returns the same error message for every nonexistent path.

```text
Page not found.
The requested resource does not exist.
```

If the application returns this same content repeatedly, the responses may have identical word counts.

This pattern can help identify unwanted responses during enumeration.

---

## 4. Measure Word Counts Manually

Use `curl` and `wc -w` to inspect response word counts.

### Example 1 — Inspect the Homepage

```bash
curl -s "$TARGET/index.html" | wc -w
```

### Example 2 — Inspect Another Page

```bash
curl -s "$TARGET/about.html" | wc -w
```

### Example 3 — Inspect a Nonexistent Resource

```bash
curl -s "$TARGET/does-not-exist" | wc -w
```

### Example 4 — Inspect Another Nonexistent Resource

```bash
curl -s "$TARGET/random-path" | wc -w
```

Compare the results.

### What to Record

- Word count of the homepage.
- Word count of the about page.
- Word count of a nonexistent resource.
- Whether multiple nonexistent paths return identical word counts.

### Important

`wc -w` counts whitespace-separated words in the input.

Its output is useful for manually examining responses, but Feroxbuster performs its own response analysis during scanning.

---

## 5. Understanding the `-W` Option

Feroxbuster provides the `-W` option for word count filtering.

### Basic Syntax

```bash
feroxbuster -u TARGET -w WORDLIST -W WORD_COUNT
```

Example:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -W 25
```

This excludes responses whose word count matches the specified value.

### Important

The `-W` option filters an exact word count.

It does not define:

- A minimum word count.
- A maximum word count.
- A range of word counts.

Do not confuse it with the response size filter `-S`.

---

## 6. Perform an Unfiltered Scan

Start with a baseline scan.

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -o ~/feroxbuster-lab/results/words-unfiltered.txt
```

Inspect the output:

```bash
cat ~/feroxbuster-lab/results/words-unfiltered.txt
```

Record the word counts reported by Feroxbuster.

Look for repeated values.

### Analysis

Answer these questions:

1. Which word counts appear frequently?
2. Do different paths have identical word counts?
3. Could repeated counts indicate a standardized response?
4. Should every repeated word count automatically be filtered?

---

## 7. Apply Word Count Filtering

First, identify a word count from your scan results.

For example, suppose several unwanted responses have a word count of `25`.

Run:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -W 25 \
  -o ~/feroxbuster-lab/results/words-filtered.txt
```

Inspect the filtered results:

```bash
cat ~/feroxbuster-lab/results/words-filtered.txt
```

Compare them with the baseline:

```bash
diff -u \
  ~/feroxbuster-lab/results/words-unfiltered.txt \
  ~/feroxbuster-lab/results/words-filtered.txt
```

### What to Observe

- Which responses disappeared?
- Did the repeated word count disappear?
- Did any legitimate resources disappear?
- Did the results become easier to interpret?

### Important

The value `25` is only an example.

Use a word count that you have actually observed in your environment.

---

## 8. Understanding Line Counts

A line count represents the number of lines in a response body.

Consider this example:

```text
Welcome to the application.
Explore the documentation.
Contact the administrator.
```

This response contains three lines.

Line counts can help identify repeated response templates.

For example, an application may return a three-line error page for every nonexistent path.

```text
Page not found.
The requested resource does not exist.
Please try another URL.
```

If multiple nonexistent paths return the same number of lines, line count filtering may help reduce noise.

### Why Line Counts Matter

Two responses can have:

- Different word counts.
- Different response sizes.
- Identical line counts.

Line count is another independent characteristic that can help analyze responses.

---

## 9. Measure Line Counts Manually

Use `curl` and `wc -l`.

### Example 1 — Inspect the Homepage

```bash
curl -s "$TARGET/index.html" | wc -l
```

### Example 2 — Inspect Another Page

```bash
curl -s "$TARGET/about.html" | wc -l
```

### Example 3 — Inspect a Nonexistent Resource

```bash
curl -s "$TARGET/does-not-exist" | wc -l
```

### Example 4 — Inspect Another Nonexistent Resource

```bash
curl -s "$TARGET/random-path" | wc -l
```

Compare the results.

### What to Record

- Line count of the homepage.
- Line count of the about page.
- Line count of a nonexistent resource.
- Whether nonexistent paths share the same line count.

### Important

`wc -l` counts newline characters.

Its result may differ from the number of visually displayed lines when the final line does not end with a newline character.

---

## 10. Understanding the `-N` Option

Feroxbuster provides the `-N` option for line count filtering.

### Basic Syntax

```bash
feroxbuster -u TARGET -w WORDLIST -N LINE_COUNT
```

Example:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -N 10
```

This excludes responses whose line count matches the specified value.

### Important

The `-N` option filters an exact line count.

It does not define a minimum or maximum line count.

---

## 11. Apply Line Count Filtering

First, identify a repeated line count from your baseline scan.

For example, suppose unwanted responses have a line count of `10`.

Run:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -N 10 \
  -o ~/feroxbuster-lab/results/lines-filtered.txt
```

Inspect the output:

```bash
cat ~/feroxbuster-lab/results/lines-filtered.txt
```

Compare it with the unfiltered scan:

```bash
diff -u \
  ~/feroxbuster-lab/results/words-unfiltered.txt \
  ~/feroxbuster-lab/results/lines-filtered.txt
```

### Analysis

Determine:

1. Which responses were excluded?
2. Did line count filtering produce different results from word count filtering?
3. Were any potentially useful resources removed?
4. Which filter provided more useful results?

### Important

The value `10` is an example.

Use an observed line count from your own scan.

---

## 12. Compare Word and Line Filtering

Word and line counts measure different response characteristics.

Consider the following hypothetical responses:

| Resource | Word Count | Line Count |
|---|---:|---:|
| `/page-one` | 20 | 5 |
| `/page-two` | 20 | 8 |
| `/page-three` | 35 | 5 |
| `/missing-one` | 20 | 5 |
| `/missing-two` | 20 | 5 |

If you apply:

```bash
-W 20
```

Responses with 20 words are excluded.

If you apply:

```bash
-N 5
```

Responses with five lines are excluded.

### Comparison

| Filter | Measures | Potential Use |
|---|---|---|
| `-S` | Response body size | Identifying repeated response sizes |
| `-W` | Word count | Identifying responses with repeated word counts |
| `-N` | Line count | Identifying responses with repeated line counts |

### Key Lesson

Different response characteristics may reveal different patterns.

A response that has a unique size may still share a word count or line count with other responses.

Use these filters based on observed application behavior.

---

## 13. Combine Word and Line Filters

Feroxbuster allows multiple response filters to be used together.

### Example 1 — Word Count and Line Count

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -W 25 \
  -N 10
```

This excludes responses matching either configured filter.

### Example 2 — Combine Size, Word, and Line Filtering

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -S 120 \
  -W 25 \
  -N 10
```

This combines three different response characteristics.

### Example 3 — Combine with Status Code Filtering

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -C 404 \
  -S 120 \
  -W 25 \
  -N 10
```

### Example 4 — Save Combined Results

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -x html,txt,json \
  -d 2 \
  -C 404 \
  -S 120 \
  -W 25 \
  -N 10 \
  -o ~/feroxbuster-lab/results/combined-content-filters.txt
```

Replace the example filter values with values observed in your environment.

### Important

Combining filters can remove useful findings if the selected values match legitimate resources.

Start with individual filters, examine their effects, and combine them only when justified.

---

## 14. False Positives and False Negatives

Word and line filtering can reduce noise, but they are not perfect.

### False Positive

A nonexistent path may produce a response that appears interesting.

Example:

```text
/random-one     200     20 words
/random-two     200     20 words
/random-three   200     20 words
```

The application may return the same generic page for every nonexistent path.

### False Negative

A legitimate resource may share a word count or line count with an unwanted response.

Example:

```text
/admin/help.html    200    20 words
/random-path        200    20 words
```

Applying:

```bash
-W 20
```

may exclude both responses.

### Key Lesson

A matching word or line count does not prove that two response bodies are identical.

Always inspect important resources before deciding that a filter is safe.

---

## 15. Common Filtering Mistakes

| Mistake | Explanation | Better Approach |
|---|---|---|
| Guessing word counts | The filter may remove useful responses | Inspect baseline results |
| Guessing line counts | Incorrect values can hide findings | Measure responses first |
| Confusing `-W` and `-N` | They measure different characteristics | Understand each option |
| Treating matching counts as identical content | Different responses can share counts | Inspect response bodies |
| Applying every filter immediately | Useful resources may disappear | Test filters separately |
| Ignoring false negatives | Legitimate paths may be excluded | Verify important discoveries |
| Reusing old filter values | Application responses may change | Measure current responses |

---

## 16. Practical Tasks

Complete these exercises independently.

### Task 1 — Measure Word Counts

Use `curl` and `wc -w` to inspect:

```text
/index.html
/about.html
/contact.html
/does-not-exist
/random-path
```

Record the results.

### Task 2 — Measure Line Counts

Use `curl` and `wc -l` to inspect the same resources.

Compare the line counts.

### Task 3 — Perform a Baseline Scan

Run Feroxbuster without word or line filters.

Save the results to:

```text
results/words-unfiltered.txt
```

### Task 4 — Apply Word Count Filtering

Identify a repeated word count and apply:

```bash
-W VALUE
```

Save the results to:

```text
results/words-filtered.txt
```

### Task 5 — Apply Line Count Filtering

Identify a repeated line count and apply:

```bash
-N VALUE
```

Save the results to:

```text
results/lines-filtered.txt
```

### Task 6 — Compare the Filters

Compare:

- Unfiltered results.
- Word-filtered results.
- Line-filtered results.

Explain how the result sets differ.

### Task 7 — Combine Filters

Combine:

```bash
-S VALUE
-W VALUE
-N VALUE
```

Use values observed in your own environment.

### Task 8 — Investigate False Negatives

Identify a legitimate resource that could be excluded by one of your filters.

Explain why this happens and how you would detect it.

### Task 9 — Document Your Findings

Create a short report containing:

- Target URL.
- Wordlist used.
- Measured response sizes.
- Measured word counts.
- Measured line counts.
- Filter configurations.
- Results before and after filtering.
- Potential false positives and false negatives.

---

## 17. Knowledge Check

Answer these questions before continuing.

1. What does a response word count represent?
2. What does the `-W` option do?
3. Does `-W` define a minimum or maximum word count?
4. What does the `-N` option do?
5. How can you measure word counts using `curl`?
6. How can you measure line counts using `curl`?
7. What is the difference between `-W` and `-N`?
8. Can two different responses have identical word counts?
9. Can two different responses have identical line counts?
10. What is the difference between response size, word count, and line count filtering?
11. Why should you test filters individually before combining them?
12. How can word and line filtering create false negatives?

---

## 18. Lab Completion Criteria

This lab is complete when:

- You understand response word counts.
- You understand response line counts.
- You have measured both characteristics manually.
- You have performed an unfiltered scan.
- You have used the `-W` option.
- You have used the `-N` option.
- You have compared word and line filtering.
- You have combined multiple response filters.
- You understand filtering-related false positives and false negatives.
- You can explain when each filter is useful.

---

## 19. Next Lab

**Lab 14 — Regex Filtering**

You will learn how to filter responses using regular expressions.

Topics include:

- Understanding regular expressions.
- Using the `-X` option.
- Matching response content.
- Creating simple filtering patterns.
- Comparing regex filtering with other response filters.
- Understanding regex filtering limitations.

---

## References

- [Feroxbuster — Command Line Documentation](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster — Official Documentation](https://epi052.github.io/feroxbuster-docs/)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
