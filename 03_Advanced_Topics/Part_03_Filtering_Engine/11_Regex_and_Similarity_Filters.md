
# 11 — Regex and Similarity Filters

## Introduction

Traditional response filters rely on measurable characteristics such as:

- HTTP status codes
- Response size
- Word count
- Line count

However, some applications generate dynamic responses.

For example, a nonexistent URL might return an error page containing a different request identifier or CSRF token on every request.

The response may change slightly while remaining functionally identical.

In these situations, exact size, word, and line filters may not be sufficient.

Feroxbuster provides two additional filtering capabilities:

- Regular expression filtering
- Similarity-based filtering

These features help identify and suppress unwanted responses based on their content.

---

## Learning Objectives

By the end of this lesson, you will be able to:

- Understand regular expressions in response filtering.
- Use the `-X` option.
- Identify response patterns.
- Understand similarity-based filtering.
- Use `--filter-similar-to`.
- Recognize the limitations of regex and similarity filters.
- Combine content filters into a practical workflow.

---

## 1. Understanding Regular Expressions

A regular expression (regex) is a pattern used to search text.

Regex can identify specific words, phrases, or text structures.

For example:

```regex
Access Denied
```

This pattern matches the text:

```text
Access Denied
```

Another example:

```regex
^Error
```

This pattern matches text beginning with `Error`.

### Common Regex Symbols

| Symbol | Meaning |
|---|---|
| `.` | Any character except newline by default |
| `*` | Zero or more repetitions |
| `+` | One or more repetitions |
| `?` | Zero or one repetition |
| `^` | Beginning of input |
| `$` | End of input |
| `[abc]` | Any listed character |
| `\d` | Digit |
| `\w` | Word character |
| `\s` | Whitespace |
| `(...)` | Capturing group |
| `\|` | Alternation |

Example:

```regex
(admin|login|dashboard)
```

This matches any of the listed words.

Regex syntax and behavior depend on the regex engine used by the application.

---

## 2. Feroxbuster Regex Filtering

Feroxbuster uses:

```text
-X, --filter-regex <REGEX>
```

This option filters out responses matching a regular expression.

The pattern is evaluated against response content.

### Example 1 — Filter an Error Message

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  -X "Page Not Found"
```

Responses matching the specified text pattern are filtered out.

### Example 2 — Filter Access Denied Pages

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  -X "Access Denied"
```

This can help suppress repetitive access-denied responses.

### Example 3 — Match Multiple Error Phrases

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  -X "(Page Not Found|Resource Missing|Invalid Request)"
```

This expression matches any of the three phrases.

### Example 4 — Match a Pattern at the Beginning

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  -X "^Access Denied"
```

This matches responses whose evaluated content begins with `Access Denied`.

The exact result depends on how the response content is represented during filtering.

---

## 3. Regex Filtering with Dynamic Error Pages

Consider an application that returns the following responses.

First request:

```html
<h1>Page Not Found</h1>
<p>Request ID: 84921</p>
```

Second request:

```html
<h1>Page Not Found</h1>
<p>Request ID: 19384</p>
```

Third request:

```html
<h1>Page Not Found</h1>
<p>Request ID: 67210</p>
```

The request identifier changes every time.

This can make exact response-size filtering unreliable.

However, the stable phrase remains:

```text
Page Not Found
```

A regex filter can target that common phrase:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  -X "Page Not Found"
```

### Important

Regex filtering is based on matching content, not understanding the meaning of a page.

If a legitimate resource contains the same phrase, it may also be filtered.

Always inspect the pattern and its impact.

---

## 4. Understanding Similarity Filtering

Regex filtering searches for a defined pattern.

Similarity filtering takes a different approach.

It compares response content against a reference page.

Feroxbuster provides:

```text
--filter-similar-to <UNWANTED_PAGE>
```

This option filters responses that are sufficiently similar to a specified page.

### Example Scenario

Imagine an application returns a generic registration page whenever an invalid path is requested.

```text
/random123
/missing
/unknown
/nonexistent
```

All these paths return nearly identical HTML.

However, each response includes a dynamic CSRF token.

Example:

```html
<h1>Registration</h1>
<input type="hidden" name="csrf" value="abc123">
```

Another response:

```html
<h1>Registration</h1>
<input type="hidden" name="csrf" value="xyz789">
```

The body changes, but the overall page structure remains similar.

A similarity filter can help identify these near-duplicate responses.

---

## 5. Using --filter-similar-to

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  --filter-similar-to http://127.0.0.1:8080/register
```

Feroxbuster requests the supplied reference URL and uses its response body as the comparison baseline.

Subsequent responses are compared against that reference.

Responses meeting the similarity threshold are filtered out.

### Important Technical Detail

Feroxbuster uses similarity hashing based on SSDeep for this feature.

The documented behavior uses a 95% similarity threshold.

This is not the same as exact text matching.

### When Is This Useful?

Similarity filtering can be useful when:

- Error pages contain dynamic identifiers.
- CSRF tokens change between requests.
- Timestamps alter response content.
- Generic fallback pages have slightly different bodies.
- Exact response-size filtering is insufficient.

### Reference URL Considerations

The reference page should:

- Be accessible to the scanning client.
- Represent a response you genuinely want to suppress.
- Be within the authorized assessment scope.
- Produce a representative response.

Do not use a legitimate application page as the reference without understanding the consequences.

---

## 6. Regex vs Similarity Filtering

These two filtering methods solve different problems.

| Feature | Regex Filter | Similarity Filter |
|---|---|---|
| Option | `-X` | `--filter-similar-to` |
| Input | Text pattern | Reference URL |
| Comparison | Pattern matching | Response similarity |
| Best use | Stable text markers | Near-duplicate pages |
| Dynamic content | Can tolerate changing unrelated content | Can tolerate some content differences |
| Main risk | Matching legitimate content | Filtering legitimate pages similar to the reference |

### Example: Regex

```bash
-X "Page Not Found"
```

The filter searches for the specified pattern.

### Example: Similarity

```bash
--filter-similar-to http://127.0.0.1:8080/missing
```

The filter compares responses with the reference page.

### Choosing the Right Method

Use regex when you have a stable and distinctive text pattern.

Use similarity filtering when responses are structurally similar but contain changing values.

---

## 7. Limitations of Similarity Filtering

Similarity filtering is powerful, but it is not perfect.

### 7.1 Very Small Responses

Similarity detection may be less reliable for very small response bodies.

There may not be enough content to produce a useful similarity comparison.

### 7.2 Legitimate Similar Pages

Two legitimate application pages may share a common layout.

A similarity filter could suppress a resource you wanted to discover.

### 7.3 Reference Page Selection

An unsuitable reference page can produce misleading results.

Choose a known unwanted response.

### 7.4 Performance Considerations

Using many similarity references may negatively affect scanning performance.

Avoid adding unnecessary reference pages.

### 7.5 Similarity Is Not Semantic Understanding

A similarity score does not establish that two pages have the same meaning.

It measures content similarity according to the implemented algorithm.

---

## 8. Combining Regex and Similarity Filters

Feroxbuster supports combining different response filters.

### Example 1 — Regex and Status Filtering

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  -C 404 \
  -X "Page Not Found"
```

This excludes:

- Responses with status code 404.
- Responses matching the regex pattern.

### Example 2 — Similarity and Size Filtering

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  -S 1250 \
  --filter-similar-to http://127.0.0.1:8080/missing
```

This combines exact size filtering with similarity-based filtering.

### Example 3 — Multiple Filtering Techniques

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  -C 404 \
  -S 1250 \
  -W 120 \
  -N 15 \
  -X "Page Not Found"
```

This configuration combines:

- Status filtering
- Size filtering
- Word filtering
- Line filtering
- Regex filtering

Add filters incrementally rather than enabling every filter without testing.

---

## 9. Practical Lab

### Lab Objective

Learn how to suppress repetitive responses using regex and similarity filtering.

### Environment

Use a local application that you own or have permission to test.

Target:

```text
http://127.0.0.1:8080
```

Wordlist:

```text
./status-lab.txt
```

### Exercise 1 — Identify a Stable Error Phrase

Run a baseline scan:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./status-lab.txt \
  --no-recursion
```

Identify repetitive error responses.

Record a stable phrase:

```text
Response Phrase:
Example URL:
Status Code:
```

### Exercise 2 — Apply Regex Filtering

Suppose the repeated response contains:

```text
Page Not Found
```

Run:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./status-lab.txt \
  --no-recursion \
  -X "Page Not Found"
```

Compare the output with the baseline.

### Exercise 3 — Test Multiple Patterns

Run:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./status-lab.txt \
  --no-recursion \
  -X "(Page Not Found|Resource Missing)"
```

Observe which responses disappear.

### Exercise 4 — Test Similarity Filtering

Identify a known unwanted page in your local application.

For example:

```text
http://127.0.0.1:8080/missing
```

Run:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./status-lab.txt \
  --no-recursion \
  --filter-similar-to http://127.0.0.1:8080/missing
```

Compare the results.

### Exercise 5 — Compare Both Methods

Create a table:

| Method | Configuration | Observation |
|---|---|---|
| Baseline | No custom filter | |
| Regex | `-X "Page Not Found"` | |
| Similarity | `--filter-similar-to <URL>` | |

Answer:

1. Which method removed more unwanted responses?
2. Did either method suppress a potentially legitimate resource?
3. Was the reference page suitable?
4. Which method was more appropriate for the application?
5. What additional validation would you perform?

---

## 10. Common Mistakes

### Mistake 1: Writing an Overly Broad Regex

A pattern such as:

```regex
error
```

may match legitimate application pages.

**Better approach:** Use distinctive phrases.

### Mistake 2: Forgetting Regex Escaping

Some characters have special meanings in regex.

For example:

```regex
.
```

matches any character except newline by default.

To match a literal period:

```regex
\.
```

**Better approach:** Understand regex metacharacters.

### Mistake 3: Using the Wrong Similarity Reference

A legitimate page may be selected accidentally.

**Better approach:** Establish that the reference page is genuinely unwanted.

### Mistake 4: Assuming Similarity Means Identical Content

Two pages may be similar without being identical.

**Better approach:** Inspect important results independently.

### Mistake 5: Adding Too Many Similarity References

Excessive similarity comparisons may negatively affect performance.

**Better approach:** Use only necessary reference pages.

### Mistake 6: Trusting Filters Without Validation

A filter may hide useful endpoints.

**Better approach:** Compare filtered output against a baseline scan.

---

## 11. Best Practices

- Start with a baseline scan.
- Identify stable text patterns before writing regex rules.
- Use specific regex expressions.
- Escape special regex characters when necessary.
- Select a representative unwanted page for similarity filtering.
- Be careful with very small responses.
- Avoid excessive similarity references.
- Compare results before and after filtering.
- Keep original scan output.
- Validate important findings manually.
- Test only against authorized targets.

---

## 12. Knowledge Check

Answer these questions without looking back.

1. What is a regular expression?
2. What does the `-X` option do?
3. What does `^` represent in regex?
4. What does `$` represent?
5. Why can a stable error phrase be useful?
6. What does `--filter-similar-to` do?
7. What is the purpose of a reference page?
8. Which similarity hashing algorithm does Feroxbuster use?
9. What similarity threshold is documented?
10. Why can similarity filtering struggle with very small responses?
11. What is the difference between regex and similarity filtering?
12. Why can broad filtering rules hide legitimate resources?

### Advanced Challenge

An application returns the following responses:

```text
/missing1
  Status: 200
  Body: Page Not Found
  Request ID: 1001

/missing2
  Status: 200
  Body: Page Not Found
  Request ID: 1002

/missing3
  Status: 200
  Body: Page Not Found
  Request ID: 1003

/register
  Status: 200
  Body: Registration Form
  CSRF Token: dynamic

/admin
  Status: 403
  Body: Access Restricted
```

Answer:

1. Which phrase could be used for regex filtering?
2. Why might exact size filtering be unreliable?
3. Which URL could serve as a similarity reference if it is confirmed to be an unwanted page?
4. Why should `/admin` not automatically be filtered?
5. Which filtering method would you choose for the missing pages?
6. How would you verify that your filters are not hiding valid resources?

---

## 13. Lesson Summary

In this lesson, we examined two advanced response filtering techniques.

You learned:

- Regular expression fundamentals
- Regex filtering with `-X`
- Matching stable response patterns
- Similarity filtering with `--filter-similar-to`
- Reference page selection
- SSDeep-based similarity comparison
- Limitations of similarity detection
- Combining different response filters

The central principle is:

**Use regex to identify known content patterns and similarity filtering to suppress near-duplicate responses.**

Neither technique replaces manual validation.

---

## 14. References

- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster Command-Line Reference](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster RegexFilter Documentation](https://docs.rs/feroxbuster/latest/feroxbuster/filters/struct.RegexFilter.html)
- [Feroxbuster Filtering Module](https://docs.rs/feroxbuster/latest/feroxbuster/filters/index.html)
- [SSDeep — Context Triggered Piecewise Hashing](https://ssdeep-project.github.io/ssdeep/index.html)
- [Regular Expressions — Rust Regex Documentation](https://docs.rs/regex/latest/regex/)

---

## Next Lesson

**12 — Auto Filtering and Calibration**

In the next lesson, we will examine how Feroxbuster detects wildcard responses and how automatic filtering can reduce false positives.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
