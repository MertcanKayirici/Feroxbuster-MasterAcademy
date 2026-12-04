
# Lab 14 — Regex Filtering

## 1. Lab Overview

Web applications can return responses that share similar content patterns.

For example, an application may display the same error message, page title, or template whenever a requested resource does not exist.

Response size, word count, and line count filters can help reduce unwanted results, but they do not directly identify specific text patterns.

Regular expressions provide a way to match patterns in response content.

Feroxbuster supports regex-based response filtering through the `-X` option.

In this lab, you will learn how to use regular expressions to identify and filter response patterns during content discovery.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand basic regular expression syntax.
- Use the `-X` option.
- Identify text patterns in HTTP responses.
- Build simple regex filtering patterns.
- Combine regex filtering with other enumeration options.
- Compare regex filtering with size, word, and line filtering.
- Recognize the limitations of regex-based filtering.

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

## 3. Understanding Regular Expressions

A regular expression, commonly called a regex, is a pattern used to match text.

Regex is useful when you want to identify specific words, phrases, or text structures in a response.

### Basic Regex Patterns

| Pattern | Meaning |
|---|---|
| `error` | Matches the text `error`. |
| `login` | Matches the text `login`. |
| `admin` | Matches the text `admin`. |
| `^Welcome` | Matches text beginning with `Welcome`. |
| `404` | Matches the text `404`. |
| `error\|failed` | Matches `error` or `failed`. |
| `.*error.*` | Matches text containing `error`. |

### Common Regex Metacharacters

| Character | Meaning |
|---|---|
| `.` | Matches any single character except a newline by default. |
| `*` | Matches zero or more repetitions of the preceding expression. |
| `+` | Matches one or more repetitions. |
| `?` | Makes the preceding expression optional. |
| `^` | Matches the beginning of a line or input. |
| `$` | Matches the end of a line or input. |
| `[]` | Matches one character from a character class. |
| `()` | Groups expressions. |
| `\|` | Alternation: matches either expression. |
| `\` | Escapes a metacharacter or introduces a special sequence. |

### Example

Consider the following response:

```text
Error: The requested page was not found.
Please return to the homepage.
```

The regex:

```regex
Error
```

matches the word `Error`.

The regex:

```regex
Error|Warning
```

matches either `Error` or `Warning`.

The regex:

```regex
^Error
```

matches `Error` when it appears at the beginning of the input or line.

### Important

Regex syntax can vary between implementations.

Feroxbuster uses Rust regular expression syntax. Some advanced features available in other regex engines, such as look-around and backreferences, are not supported.

---

## 4. Inspect Response Content Before Filtering

Before creating a regex filter, inspect the target response.

### Example 1 — Inspect the Homepage

```bash
curl -s "$TARGET/index.html"
```

### Example 2 — Inspect an Existing Page

```bash
curl -s "$TARGET/about.html"
```

### Example 3 — Inspect a Nonexistent Path

```bash
curl -s "$TARGET/does-not-exist"
```

Observe the returned content.

Look for:

- Repeated error messages.
- Common page titles.
- Standardized application messages.
- Text that distinguishes error pages from valid resources.

### Analysis

Record at least one text pattern that could help distinguish an unwanted response from a valid resource.

Do not create a regex filter based only on an assumption.

---

## 5. Understanding the `-X` Option

Feroxbuster provides the `-X` option for regular expression filtering.

### Basic Syntax

```bash
feroxbuster -u TARGET -w WORDLIST -X REGEX
```

Example:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -X "Page not found"
```

This filters responses whose content matches the supplied regular expression.

### Important

The `-X` option is a response-content filter.

It is not:

- A URL pattern filter.
- A filename extension option.
- A status code filter.
- A regular expression search against your local wordlist.

Do not confuse `-X` with the `-x` option.

| Option | Purpose |
|---|---|
| `-x` | Tests additional file extensions. |
| `-X` | Filters responses using a regular expression. |

---


## 6. Identify Repeated Response Patterns

Before applying a regex filter, identify a pattern that appears in unwanted responses.

The local Python HTTP server returns an error page for nonexistent resources.

Inspect it:

```bash
curl -s "$TARGET/does-not-exist"
```

You should see an error response containing text similar to:

```text
Error code: 404
Message: File not found.
Error code explanation: 404 - Nothing matches the given URI.
```

The exact formatting may vary depending on your Python version.

The following pattern can identify this error response:

```regex
Error code: 404
```

### Test the Pattern Manually

You can use `grep -E` to test a regular expression against saved response content.

```bash
curl -s "$TARGET/does-not-exist" | grep -E "Error code: 404"
```

If the pattern matches, the corresponding line will be displayed.

Inspect a valid resource as well:

```bash
curl -s "$TARGET/index.html" | grep -E "Error code: 404"
```

Compare the results.

### Analysis

Record:

- The text pattern found in the error response.
- Whether the pattern appears in valid resources.
- Why this pattern may be useful for filtering.

---

## 7. Apply a Simple Regex Filter

Use the pattern identified in the previous section.

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -X "Error code: 404"
```

This filters responses matching the supplied regular expression.

Save the results:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -X "Error code: 404" \
  -o ~/feroxbuster-lab/results/regex-filtered.txt
```

Inspect the output:

```bash
cat ~/feroxbuster-lab/results/regex-filtered.txt
```

### What to Observe

- Did unwanted error responses disappear?
- Were valid resources still reported?
- Did the regex match the expected response content?
- Are there other response patterns that should be investigated?

### Important

The regex filter removes matching responses from the results.

It does not modify the target application or change its HTTP response.

---

## 8. Match Multiple Text Patterns

Regular expressions support alternation, allowing you to match more than one pattern.

The `|` character represents OR.

### Example

```regex
Error|Warning
```

This pattern matches responses containing either:

- `Error`
- `Warning`

Use it in Feroxbuster:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -X "Error|Warning"
```

### Match Multiple Error Messages

Consider this pattern:

```regex
Error code: 404|Access denied
```

It matches either phrase.

Example command:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -X "Error code: 404|Access denied"
```

### Shell Quoting

Keep regex patterns inside quotes when they contain special characters.

For example:

```bash
-X "Error|Warning"
```

This prevents the shell from interpreting the pattern as a separate command or expression.

---

## 9. Use More Specific Regex Patterns

A broad pattern may match more responses than intended.

For example:

```regex
Error
```

This could match many different pages containing the word `Error`.

A more specific pattern can reduce unintended matches.

### Example 1 — Match an Exact Phrase

```regex
Page not found
```

### Example 2 — Match a Phrase at the Beginning

```regex
^Error code
```

### Example 3 — Match Either of Two Phrases

```regex
Error code: 404|File not found
```

### Example 4 — Match a Numeric Error Code

```regex
Error code: [0-9]+
```

This pattern matches `Error code:` followed by one or more digits.

### Example 5 — Match a Flexible Error Message

```regex
(Error|Warning): .+
```

This pattern matches either `Error:` or `Warning:` followed by one or more characters.

### Practical Recommendation

Start with a simple pattern and make it more specific only when necessary.

A complicated regex is not automatically better.

---

## 10. Compare Regex Filtering with Other Filters

Feroxbuster provides several response filtering options.

| Option | Filtering Method | Example |
|---|---|---|
| `-S` | Response body size | `-S 120` |
| `-W` | Word count | `-W 25` |
| `-N` | Line count | `-N 10` |
| `-X` | Regular expression | `-X "Error code: 404"` |
| `-C` | HTTP status code deny-list | `-C 404` |

Each filter examines a different response characteristic.

### Example Scenario

Imagine an application returns these responses:

```text
/random-one
Status: 200
Body: Error: Resource unavailable

/random-two
Status: 200
Body: Error: Resource unavailable

/admin
Status: 200
Body: Administration dashboard
```

All responses have the same HTTP status code.

A status code filter alone cannot distinguish the error pages from the administration page.

A regex filter can identify the repeated error phrase:

```bash
-X "Error: Resource unavailable"
```

This demonstrates why content-based filtering can be useful when status codes are misleading.

---

## 11. Combine Regex Filtering with Other Options

Regex filtering can be combined with other enumeration settings.

### Example 1 — Regex and Status Code Filtering

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -C 500 \
  -X "Error code: 404"
```

This configuration:

- Excludes HTTP `500` responses.
- Excludes responses matching the supplied regex.

### Example 2 — Regex and Multiple Extensions

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -x html,txt,json \
  -X "Error code: 404"
```

### Example 3 — Regex and Recursive Enumeration

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/recursive.txt \
  -d 2 \
  -X "Error code: 404"
```

### Example 4 — Combined Response Filtering

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/extended-directories.txt \
  -x html,txt,json \
  -d 2 \
  -C 500 \
  -S 120 \
  -W 25 \
  -N 10 \
  -X "Error code: 404" \
  -o ~/feroxbuster-lab/results/regex-combined.txt
```

The numerical filter values are examples. Replace them with values observed in your environment.

### Important

Every additional filter can remove more responses.

Test each filter independently before combining them.

---

## 12. Understand Regex Filter Limitations

Regex filtering is powerful, but it has limitations.

### 12.1 Overly Broad Patterns

Consider:

```regex
Error
```

This pattern may match both unwanted error pages and legitimate application pages.

Use more specific patterns when possible.

### 12.2 Dynamic Response Content

Some applications generate changing error messages.

For example:

```text
Request 12345 failed.
```

```text
Request 67890 failed.
```

A pattern such as:

```regex
Request [0-9]+ failed
```

can match both responses.

### 12.3 Case Sensitivity

A basic pattern such as:

```regex
error
```

does not necessarily match:

```text
ERROR
Error
```

Rust regex supports inline case-insensitive mode:

```regex
(?i)error
```

Example:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -X "(?i)error"
```

### 12.4 Performance Considerations

Complex regular expressions and large response bodies can increase filtering overhead.

Use simple patterns whenever possible.

### 12.5 Body and Header Matching

Current Feroxbuster command-line documentation describes regex filtering against response bodies and headers.

Therefore, a matching pattern may identify text in either part of the response.

Do not assume that every regex match necessarily came from the response body.

### Key Lesson

A regex filter should be based on observed response behavior and tested against both valid and unwanted resources.

---

## 13. Practical Tasks

Complete these exercises independently.

### Task 1 — Inspect Error Responses

Inspect:

```text
/does-not-exist
/random-one
/random-two
```

Identify a repeated text pattern.

### Task 2 — Create a Simple Regex

Write a regex that matches the error phrase you identified.

Test it with:

```bash
curl -s "$TARGET/does-not-exist" | grep -E "YOUR_PATTERN"
```

Replace `YOUR_PATTERN` with your expression.

### Task 3 — Run an Unfiltered Scan

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -o ~/feroxbuster-lab/results/regex-unfiltered.txt
```

Record the results.

### Task 4 — Apply Regex Filtering

Use your pattern:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -X "YOUR_PATTERN" \
  -o ~/feroxbuster-lab/results/regex-filtered.txt
```

Compare the output with Task 3.

### Task 5 — Test Alternation

Create a pattern that matches either of two phrases.

Example:

```regex
Error|Warning
```

Explain how alternation works.

### Task 6 — Test Case-Insensitive Matching

Use:

```regex
(?i)error
```

Explain how case-insensitive matching changes the result.

### Task 7 — Combine Filters

Combine:

- A custom wordlist.
- Multiple extensions.
- Recursive enumeration.
- Status code filtering.
- Response size filtering.
- Regex filtering.

Save the results.

### Task 8 — Investigate False Negatives

Find a legitimate response that contains the same phrase as your regex filter.

Explain why the resource may disappear from the results.

### Task 9 — Document Your Findings

Create a report containing:

- Target URL.
- Wordlist used.
- Regex patterns tested.
- Responses inspected.
- Results before filtering.
- Results after filtering.
- False positive observations.
- False negative observations.
- Final filtering configuration.

---

## 14. Knowledge Check

Answer these questions before continuing.

1. What is a regular expression?
2. What does the Feroxbuster `-X` option do?
3. What is the difference between `-x` and `-X`?
4. What does the `|` character represent in regex?
5. What does `^` represent?
6. What does `[0-9]+` match?
7. How can you perform case-insensitive matching?
8. Why should regex patterns be based on observed responses?
9. How can an overly broad regex create false negatives?
10. Can two different response bodies match the same regex?
11. What is the difference between regex filtering and response size filtering?
12. Why should regex filters be tested independently before combining them with other filters?

---

## 15. Lab Completion Criteria

This lab is complete when:

- You understand basic regular expression syntax.
- You have inspected actual HTTP responses.
- You have used the `-X` option.
- You have tested a simple regex pattern.
- You have tested alternation.
- You have tested case-insensitive matching.
- You have combined regex filtering with other options.
- You understand the limitations of regex filtering.
- You can create a response filter based on an observed pattern.

---

## 16. Next Lab

**Lab 15 — Wildcard Response Handling**

You will investigate how applications respond to nonexistent paths and how Feroxbuster handles wildcard responses.

Topics include:

- Understanding wildcard responses.
- Identifying soft 404 behavior.
- Recognizing false positives.
- Understanding automatic wildcard filtering.
- Using `--dont-filter`.
- Investigating unexpected scan results.

---

## References

- [Feroxbuster — Command Line Documentation](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster — Regex Filter Documentation](https://docs.rs/feroxbuster/latest/feroxbuster/filters/struct.RegexFilter.html)
- [Rust Regex Documentation](https://docs.rs/regex/latest/regex/)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
