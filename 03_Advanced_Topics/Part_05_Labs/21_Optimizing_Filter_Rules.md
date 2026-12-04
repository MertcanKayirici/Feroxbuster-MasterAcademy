
# 21. Optimizing Filter Rules

## Introduction

Filtering is one of the most important parts of an efficient Feroxbuster scan.

A scan can generate thousands of responses, but not every response represents a useful discovery. Some results may be caused by custom error pages, wildcard behavior, redirects, or repetitive application responses.

Filtering helps reduce this noise.

However, aggressive filtering can also hide legitimate resources.

The objective is to build filtering rules that remove irrelevant results while preserving potentially valuable discoveries.

In this lesson, we will analyze response characteristics, test individual filters, and develop a practical filtering strategy.

## Learning Objectives

By the end of this lesson, you will be able to:

- Understand the purpose of response filtering.
- Establish a reliable response baseline.
- Use status-code filters.
- Apply size, word-count, and line-count filters.
- Understand regular-expression filtering.
- Investigate response similarity filtering.
- Combine filtering techniques carefully.
- Validate filtering rules before using them in larger scans.

---

## 1. Why Filter Optimization Matters

Consider a scan that produces the following results:

```text
200      1500l      120w      8500c      /admin
200      1500l      120w      8500c      /dashboard
200      1500l      120w      8500c      /random-one
200      1500l      120w      8500c      /random-two
403         12l        8w       450c      /private
301          0l        0w         0c      /old-panel
```

The first four responses share the same characteristics.

This may indicate that the application returns a common fallback page for nonexistent paths.

However:

- `/admin` might be a real resource.
- `/dashboard` might be a real resource.
- `/random-one` might be a fallback response.
- `/random-two` might be a fallback response.

The table alone does not establish which paths are valid.

Filtering must be based on observed application behavior, not assumptions.

### The Filtering Objective

A useful filtering strategy should:

1. Identify common irrelevant responses.
2. Preserve unusual or meaningful responses.
3. Reduce unnecessary output.
4. Avoid removing results without sufficient evidence.

---

## 2. Establish a Baseline Before Filtering

Never begin by guessing filter values.

First, inspect the target.

Request the homepage:

```bash
curl -i http://127.0.0.1:8000/
```

Request several nonexistent paths:

```bash
curl -i http://127.0.0.1:8000/random-alpha-123
curl -i http://127.0.0.1:8000/random-beta-456
curl -i http://127.0.0.1:8000/random-gamma-789
```

Save response bodies:

```bash
curl -sS -o response1.txt \
  http://127.0.0.1:8000/random-alpha-123

curl -sS -o response2.txt \
  http://127.0.0.1:8000/random-beta-456
```

Measure the responses:

```bash
wc -c response1.txt response2.txt
wc -w response1.txt response2.txt
wc -l response1.txt response2.txt
```

Compare their contents:

```bash
diff -u response1.txt response2.txt
```

Record the observed characteristics.

| Characteristic | Baseline Observation |
|---|---|
| Status code | Record the returned status |
| Response size | Record body size |
| Word count | Record word count |
| Line count | Record line count |
| Response body | Identify common content |
| Redirect behavior | Record destination if applicable |

These measurements provide evidence for selecting filters.

---

## 3. Status-Code Filtering

Status-code filtering controls which HTTP response codes are displayed.

Feroxbuster provides two relevant options:

- `-s`: Include specified status codes.
- `-C`: Exclude specified status codes.

### 3.1 Include Selected Status Codes

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -s 200,301,302
```

This selects responses with the specified status codes.

### 3.2 Exclude Selected Status Codes

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -C 404
```

This excludes responses with status code `404`.

### 3.3 When Should You Use Them?

Status-code filtering is useful when the target has predictable response behavior.

For example:

- Excluding common `404` responses.
- Investigating only successful responses.
- Focusing on redirects.
- Separating forbidden responses from other results.

### Important

`-s` and `-C` are mutually exclusive filtering approaches.

If both are supplied, one is ignored according to Feroxbuster's command-line behavior.

Do not assume that status-code filtering solves wildcard responses. A server may return `200 OK` for every nonexistent path.

---

## 4. Response-Size Filtering

Feroxbuster provides:

```bash
-S
```

This filters responses by response size.

Suppose your baseline tests indicate that nonexistent paths consistently return bodies of 1500 bytes.

You can investigate this behavior with:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -S 1500
```

### When Is Size Filtering Useful?

It can help when:

- A fallback page has a consistent size.
- Repeated error pages generate noisy output.
- Several responses share an identifiable size pattern.

### Important Limitation

Response size does not prove that two pages contain identical information.

For example:

```text
/admin       → 1500 bytes
/dashboard   → 1500 bytes
```

These responses may contain completely different content.

Always validate the results before relying on size filtering.

---

## 5. Word-Count Filtering

Feroxbuster provides:

```bash
-W
```

This filters responses based on word count.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -W 120
```

This is useful when a fallback page consistently contains a predictable number of words.

### Why Word Count?

Two responses may have different byte sizes but similar word counts.

For example, dynamic identifiers or formatting changes can alter body size without significantly changing the page structure.

Word-count filtering provides another way to distinguish common responses.

However, word count is not a reliable measure of semantic similarity.

---

## 6. Line-Count Filtering

Feroxbuster provides:

```bash
-N
```

This filters responses by line count.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -N 45
```

This can be useful when an application returns a consistent multiline error page.

### Important Detail

Line count is based on newline characters.

A large HTML document may contain only a few lines if it is minified.

Therefore, line count should be evaluated together with other response characteristics.

---

## 7. Regular-Expression Filtering

Feroxbuster supports regular-expression filtering through:

```bash
-X
```

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -X "Page Not Found"
```

This example illustrates filtering responses based on a matching text pattern.

### Potential Applications

Regular-expression filtering can help investigate:

- Repeated error messages.
- Common fallback-page text.
- Known application-generated messages.
- Responses containing predictable identifiers or markers.

### Why Use Regular Expressions?

A response may have different sizes because of dynamic content while still containing the same recognizable error message.

A content-based rule may be more useful than a strict size rule in that situation.

### Warning

A regular expression can match legitimate pages as well as error pages.

Test the expression against representative responses before using it in a large scan.

---

## 8. Similarity-Based Filtering

Feroxbuster provides:

```bash
--filter-similar-to
```

This option uses a reference URL to identify responses similar to that reference.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  --filter-similar-to http://127.0.0.1:8000/random-missing-path
```

### How It Helps

Imagine that the application returns a custom error page for nonexistent paths.

The reference URL can represent that response.

Feroxbuster can then filter responses that meet its documented similarity criteria.

The documented implementation uses SSDeep-based similarity with a 95% threshold.

### Important Considerations

- The reference URL should represent the response you want to exclude.
- The reference response should be stable.
- Dynamic content can affect similarity.
- Similarity does not establish whether a resource is legitimate.
- A legitimate page may resemble the reference response.

Use this feature as an additional filtering mechanism, not as a replacement for investigation.

---

## 9. Comparing Filtering Strategies

Different filters evaluate different response characteristics.

| Filter | Evaluates | Typical Use |
|---|---|---|
| `-s` | Status codes | Include selected responses |
| `-C` | Status codes | Exclude selected responses |
| `-S` | Response size | Exclude known size patterns |
| `-W` | Word count | Exclude common word-count patterns |
| `-N` | Line count | Exclude common line-count patterns |
| `-X` | Regular expression | Exclude matching responses |
| `--filter-similar-to` | Response similarity | Exclude responses resembling a reference |

No single filter is appropriate for every application.

The best approach depends on the target's actual response behavior.

---

## 10. Building a Filtering Strategy

Use a progressive approach.

### Stage 1: Observe

Run a baseline scan without introducing unnecessary manual filters.

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt
```

Record the response patterns.

### Stage 2: Investigate

Select several results and compare them manually.

```bash
curl -i http://127.0.0.1:8000/random-one
curl -i http://127.0.0.1:8000/random-two
curl -i http://127.0.0.1:8000/discovered-path
```

Determine which responses are likely to be irrelevant.

### Stage 3: Apply One Filter

For example, test a known response size:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -S 1500
```

### Stage 4: Compare Results

Compare the filtered output with the original scan.

Ask:

- Which responses disappeared?
- Were they actually irrelevant?
- Did any potentially meaningful endpoint disappear?
- Did the filter reduce noise?

### Stage 5: Add More Rules Only When Necessary

If size filtering is insufficient, investigate word count, line count, regular expressions, or similarity filtering.

Do not add filters simply because more filtering options are available.

---

## 11. Practical Lab 1: Build a Response Baseline

### Objective

Measure the behavior of a local application before applying filters.

### Tasks

1. Start an authorized local application.
2. Request its homepage.
3. Request five random nonexistent paths.
4. Save the response bodies.
5. Record their status codes.
6. Measure size, words, and lines.
7. Compare the response bodies.

Example:

```bash
mkdir -p filter-lab
cd filter-lab
```

```bash
curl -sS -D missing1.headers \
  -o missing1.body \
  http://127.0.0.1:8000/random-one
```

Repeat with additional paths.

Measure:

```bash
wc -c missing*.body
wc -w missing*.body
wc -l missing*.body
```

### Deliverable

Create a table containing:

| Path | Status | Size | Words | Lines |
|---|---:|---:|---:|---:|
| Random path 1 | Your result | Your result | Your result | Your result |
| Random path 2 | Your result | Your result | Your result | Your result |
| Random path 3 | Your result | Your result | Your result | Your result |
| Random path 4 | Your result | Your result | Your result | Your result |
| Random path 5 | Your result | Your result | Your result | Your result |

Do not fill the table with assumed values.

Use your actual measurements.

---

## 12. Practical Lab 2: Test Individual Filters

### Objective

Observe how individual filters affect scan output.

### Tasks

Run the same scan using different filtering options.

Baseline:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt
```

Status-code filter:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -C 404
```

Size filter:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -S 1500
```

Word-count filter:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -W 120
```

Line-count filter:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -N 45
```

Regular-expression filter:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -X "Page Not Found"
```

Use values that match your actual baseline when performing the lab.

### Analysis

For each scan, record:

- Number of reported results.
- Which response patterns disappeared.
- Whether any meaningful result was removed.
- Whether the filter improved the output.

---

## 13. Practical Lab 3: Combine Filtering Rules Carefully

### Objective

Build a filtering strategy using evidence from previous experiments.

### Tasks

1. Review your baseline measurements.
2. Identify the most consistent irrelevant response pattern.
3. Select one appropriate filter.
4. Run the scan.
5. Inspect the remaining results.
6. Decide whether another filter is necessary.
7. Compare the final output with the baseline.

Example of combining filters:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -C 404 \
  -S 1500
```

This example demonstrates the command structure.

Do not use these values blindly. A filter combination that works on one application may hide valid results on another.

### Final Analysis

Write a short report answering:

1. What response pattern did you identify?
2. Which filters did you apply?
3. Why did you choose them?
4. How did the result set change?
5. How did you validate that useful discoveries were preserved?

---

## 14. Common Mistakes

### Mistake 1: Guessing Filter Values

Arbitrary values can hide useful results.

**Correction:** Measure actual responses before choosing filters.

### Mistake 2: Applying Too Many Filters

Every additional rule can remove potentially valuable results.

**Correction:** Introduce filters progressively.

### Mistake 3: Confusing Size with Content

Equal response sizes do not mean identical content.

**Correction:** Compare actual response bodies.

### Mistake 4: Ignoring Dynamic Content

Dynamic values can affect size, word count, and similarity.

**Correction:** Investigate the response structure before creating rules.

### Mistake 5: Using Only Status-Code Filtering

A wildcard application may return `200 OK` for nonexistent paths.

**Correction:** Evaluate additional response characteristics.

### Mistake 6: Forgetting to Validate Filtered Results

A smaller output is not automatically a better output.

**Correction:** Compare filtered and unfiltered results.

---

## 15. Best Practices

- Establish a baseline before filtering.
- Use real measurements instead of guessed values.
- Understand what each filter evaluates.
- Apply one filter at a time during initial testing.
- Compare results before and after filtering.
- Investigate dynamic response content.
- Validate interesting endpoints manually.
- Keep notes about your filtering decisions.
- Prefer explainable filtering rules over arbitrary combinations.
- Only test authorized targets.

---

## 16. Knowledge Check

Answer without looking back at the lesson.

### Question 1

What is the difference between `-s` and `-C`?

### Question 2

Which option filters responses by size?

### Question 3

Which options filter by word count and line count?

### Question 4

Why should you establish a baseline before applying filters?

### Question 5

What is the purpose of `--filter-similar-to`?

### Question 6

Why can a regular expression accidentally remove legitimate discoveries?

### Question 7

Why is a scan with fewer results not necessarily more accurate?

### Question 8

What is the advantage of testing filters individually before combining them?

---

## 17. Lesson Summary

In this lesson, you learned how to optimize Feroxbuster filtering rules.

Key concepts:

- Baseline response analysis.
- Status-code filtering with `-s` and `-C`.
- Response-size filtering with `-S`.
- Word-count filtering with `-W`.
- Line-count filtering with `-N`.
- Regular-expression filtering with `-X`.
- Similarity filtering with `--filter-similar-to`.
- Progressive filter testing.
- Validation of filtered results.

The most important principle is:

**Good filtering reduces noise without sacrificing meaningful discoveries.**

---

## 18. References

- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster Command-Line Reference](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster Configuration Reference](https://epi052.github.io/feroxbuster-docs/configuration/ferox-config-toml/)
- [Feroxbuster GitHub Repository](https://github.com/epi052/feroxbuster)

---

## Next Lesson

**22. Recursive Scan Analysis**

In the next lesson, we will analyze recursive scanning behavior, investigate how discovered directories generate additional scans, and evaluate the impact of recursion depth and scan concurrency.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
