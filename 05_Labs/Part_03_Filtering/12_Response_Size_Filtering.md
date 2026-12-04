
# Lab 12 — Response Size Filtering

## 1. Lab Overview

During web content discovery, different URLs may return responses with identical or similar body sizes.

This can happen when an application uses custom error pages, wildcard responses, or standardized templates.

Even when a requested resource does not exist, the server may return a response that looks similar to a valid page.

Feroxbuster provides response size filtering to help reduce irrelevant results.

In this lab, you will learn how to inspect response sizes, use the `-S` option, compare filtered and unfiltered results, and understand the limitations of size-based filtering.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand HTTP response body size.
- Inspect response sizes using command-line tools.
- Use the `-S` option in Feroxbuster.
- Identify repeated response sizes.
- Compare filtered and unfiltered scan results.
- Recognize potential false positive patterns.
- Understand when size filtering is useful and when it is insufficient.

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

## 3. Understanding Response Size

An HTTP response can contain:

- Status line.
- Response headers.
- Response body.

Response size filtering in Feroxbuster focuses on the response body size.

For example, consider these hypothetical responses:

| Requested Resource | Status Code | Body Size |
|---|---:|---:|
| `/index.html` | 200 | 850 bytes |
| `/about.html` | 200 | 620 bytes |
| `/contact.html` | 200 | 740 bytes |
| `/random-one` | 404 | 120 bytes |
| `/random-two` | 404 | 120 bytes |

Notice that two different nonexistent paths return responses with the same body size.

Repeated response sizes can be a useful indication of standardized error responses.

However, identical response sizes do not prove that two responses contain identical content.

### Why Response Size Matters

Imagine a web application that returns the same custom error page for every nonexistent path.

A wordlist scan may produce many results that are not actual resources.

If these responses share a common body size, filtering by size may help reduce the noise.

---

## 4. Inspect Response Sizes with curl

Before using Feroxbuster filtering, inspect individual responses manually.

### Example 1 — Inspect a Valid Resource

```bash
curl -s "$TARGET/index.html" | wc -c
```

This command:

1. Sends an HTTP request.
2. Retrieves the response body.
3. Counts the number of bytes.

### Example 2 — Inspect Another Resource

```bash
curl -s "$TARGET/about.html" | wc -c
```

Compare the result with the previous command.

### Example 3 — Inspect a Nonexistent Resource

```bash
curl -s "$TARGET/does-not-exist" | wc -c
```

Observe the returned body size.

### Example 4 — Inspect Another Nonexistent Resource

```bash
curl -s "$TARGET/another-missing-page" | wc -c
```

Compare the two nonexistent paths.

### Analysis

Record:

- The size of `index.html`.
- The size of `about.html`.
- The size of a nonexistent path.
- Whether the nonexistent paths have identical response sizes.

### Important

The exact response sizes depend on the server implementation and response content.

Do not assume that every web server returns identical error pages.

---

## 5. Understanding the `-S` Option

Feroxbuster provides the `-S` option to filter responses by body size.

### Basic Syntax

```bash
feroxbuster -u TARGET -w WORDLIST -S SIZE
```

Example:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -S 120
```

This excludes responses whose body size matches the specified value.

### Important

The `-S` option is a size filter, not a minimum or maximum size setting.

It filters responses matching the specified body size.

Do not confuse it with:

- `-W` — Word count filtering.
- `-N` — Line count filtering.
- `-X` — Regular expression filtering.

Each option evaluates a different response characteristic.

---

## 6. Perform an Unfiltered Scan

Start with a baseline scan.

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -o ~/feroxbuster-lab/results/size-unfiltered.txt
```

Inspect the results:

```bash
cat ~/feroxbuster-lab/results/size-unfiltered.txt
```

Observe the reported response sizes.

### What to Record

- Which paths were discovered?
- Which status codes appeared?
- Are there repeated response sizes?
- Do any responses appear suspiciously similar?

This scan will be used for comparison.

---

## 7. Filter a Specific Response Size

First, identify a response size from your scan results.

For example, suppose you identify a repeated body size of `120` bytes.

Run:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -S 120 \
  -o ~/feroxbuster-lab/results/size-filtered.txt
```

Inspect the output:

```bash
cat ~/feroxbuster-lab/results/size-filtered.txt
```

Compare it with the unfiltered results.

### What to Observe

- Which responses disappeared?
- Were repeated-size responses removed?
- Did any potentially useful resources disappear?
- Did the result set become easier to analyze?

### Important

The value `120` is an example.

Use the actual response size observed in your own environment.

---

## 8. Compare Filtered and Unfiltered Results

Compare the two result files:

```bash
diff -u \
  ~/feroxbuster-lab/results/size-unfiltered.txt \
  ~/feroxbuster-lab/results/size-filtered.txt
```

Review the differences.

You can also inspect the number of result lines:

```bash
wc -l ~/feroxbuster-lab/results/size-unfiltered.txt
```

```bash
wc -l ~/feroxbuster-lab/results/size-filtered.txt
```

### Analysis

Answer these questions:

1. How many results were reported before filtering?
2. How many results remained after filtering?
3. Which response size was excluded?
4. Did filtering remove only irrelevant responses?
5. Could a legitimate resource have the same body size?

---

## 9. Understand False Positives and False Negatives

Size filtering can improve result quality, but it is not a perfect detection method.

### False Positive

A false positive occurs when a response is reported as an interesting finding even though it does not represent a valid resource.

Example:

```text
/random-one    200    120 bytes
/random-two    200    120 bytes
/random-three  200    120 bytes
```

An application may return the same custom error page for every nonexistent path.

These responses may create noise during enumeration.

### False Negative

A false negative occurs when a legitimate resource is excluded from the results.

Example:

```text
/admin/help.html    200    120 bytes
/random-path        200    120 bytes
```

Both responses have the same body size.

If you exclude responses of that size, you may also hide the legitimate resource.

### Key Lesson

Response size is one useful signal, not proof of resource validity.

Always verify important findings before excluding or dismissing them.

---

## 10. Combine Size Filtering with Other Enumeration Options

Size filtering can be combined with other Feroxbuster options.

### Example 1 — Size and Status Code Filtering

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -C 404 \
  -S 120
```

This configuration:

- Excludes HTTP `404` responses.
- Excludes responses matching the specified body size.

### Example 2 — Size Filtering with Extensions

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -x html,txt,json \
  -S 120
```

### Example 3 — Size Filtering with Recursion

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/recursive.txt \
  -d 2 \
  -S 120
```

### Example 4 — Save Combined Results

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/extended-directories.txt \
  -x html,txt,json \
  -d 2 \
  -C 404 \
  -S 120 \
  -o ~/feroxbuster-lab/results/size-combined.txt
```

Replace `120` with a size that you have actually identified in your environment.

---

## 11. When Should You Use Response Size Filtering?

Size filtering is particularly useful when:

- The application returns standardized error pages.
- Multiple nonexistent paths produce identical response sizes.
- A scan contains many repeated responses.
- You want to reduce obvious response noise.
- You have identified a specific unwanted body size.

It may be less useful when:

- The application dynamically generates error pages.
- Response sizes change between requests.
- Legitimate resources share sizes with unwanted responses.
- The target uses highly variable response templates.

### Practical Recommendation

Do not apply a size filter blindly.

First inspect the target's response behavior, identify the unwanted response pattern, and then decide whether filtering is appropriate.

---

## 12. Common Response Size Filtering Mistakes

| Mistake | Explanation | Better Approach |
|---|---|---|
| Guessing the response size | The filter may exclude the wrong responses | Measure the response first |
| Treating size as proof | Identical sizes do not mean identical content | Inspect response bodies |
| Ignoring false negatives | Legitimate resources may be filtered out | Verify important paths |
| Confusing `-S` with `-W` | They measure different characteristics | Understand each filter |
| Applying filters too early | You may lose useful baseline information | Run an initial unfiltered scan |
| Reusing an old size value | The application may return different content later | Recheck the current response |
| Filtering every repeated size | Some valid resources may share a size | Investigate before excluding |

---

## 13. Practical Tasks

Complete these exercises independently.

### Task 1 — Measure Response Sizes

Use `curl` to measure the body sizes of:

```text
/index.html
/about.html
/contact.html
```

Record the results.

### Task 2 — Inspect Missing Resources

Measure the body sizes of:

```text
/does-not-exist
/random-one
/random-two
```

Determine whether the responses share a common size.

### Task 3 — Perform a Baseline Scan

Run Feroxbuster without a size filter.

Save the results to:

```text
results/size-unfiltered.txt
```

### Task 4 — Apply a Size Filter

Choose a response size observed during your investigation.

Use `-S` to exclude it.

Save the results to:

```text
results/size-filtered.txt
```

### Task 5 — Compare Results

Use `diff` and `wc -l` to compare the output files.

Explain what changed.

### Task 6 — Investigate a Potential False Negative

Identify a legitimate resource whose body size could match the size you excluded.

Explain why this resource might disappear from the filtered results.

### Task 7 — Build a Combined Scan

Combine:

- A custom wordlist.
- Multiple extensions.
- Recursive enumeration.
- Status code filtering.
- Response size filtering.
- Output file generation.

Document your configuration and findings.

---

## 14. Knowledge Check

Answer these questions before continuing.

1. What does response size represent during HTTP enumeration?
2. What does the Feroxbuster `-S` option do?
3. Does `-S` define a minimum or maximum response size?
4. How can you measure an HTTP response body using `curl`?
5. Why might multiple nonexistent paths return identical response sizes?
6. What is a false positive?
7. What is a false negative?
8. Why can size filtering hide legitimate resources?
9. What is the difference between `-S` and `-W`?
10. Why should you perform an unfiltered scan before applying size filters?
11. When is response size filtering particularly useful?
12. Why should important findings be manually verified?

---

## 15. Lab Completion Criteria

This lab is complete when:

- You understand HTTP response body size.
- You have measured response sizes with `curl`.
- You have performed an unfiltered Feroxbuster scan.
- You have used the `-S` option.
- You have compared filtered and unfiltered results.
- You understand size-based false positives and false negatives.
- You have combined size filtering with other enumeration options.
- You can explain when size filtering is useful and when it can be misleading.

---

## 16. Next Lab

**Lab 13 — Word and Line Filtering**

You will learn how to filter responses based on their word and line counts.

Topics include:

- Understanding response word counts.
- Understanding response line counts.
- Using the `-W` option.
- Using the `-N` option.
- Comparing different response filtering techniques.
- Combining size, word, and line filters.

---

## References

- [Feroxbuster — Command Line Documentation](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster — Official Documentation](https://epi052.github.io/feroxbuster-docs/)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
