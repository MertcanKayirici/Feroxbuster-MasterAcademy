
# Lab 16 — Combined Filtering

## 1. Lab Overview

During web content discovery, a single filtering technique may not be sufficient to identify meaningful resources.

A target application can return:

- Multiple HTTP status codes.
- Responses with similar sizes.
- Generic error messages.
- Repeated page templates.
- Wildcard responses.
- Responses containing different amounts of text.

Feroxbuster provides several filtering options that can be combined to reduce unwanted results.

In this lab, you will bring together the filtering techniques covered throughout Part 03 and build a practical filtering workflow.

### Learning Objectives

By the end of this lab, you should be able to:

- Combine multiple Feroxbuster filtering options.
- Apply status code filtering.
- Filter responses by size, word count, and line count.
- Use regex filtering alongside other filters.
- Investigate wildcard responses.
- Compare filtered and unfiltered results.
- Recognize false positives and false negatives.
- Build a repeatable filtering configuration.

---

## 2. Lab Environment

Start the local website:

```bash
cd ~/feroxbuster-lab/public

python3 -m http.server 8000 --bind 127.0.0.1
```

If you completed Lab 15, you can also start the wildcard server:

```bash
cd ~/feroxbuster-lab/wildcard

python3 wildcard_server.py
```

Keep the servers running in separate terminals.

### Configure the Target

In another terminal:

```bash
TARGET="http://127.0.0.1:8000"
```

Set the wordlist:

```bash
WORDLIST="$HOME/feroxbuster-lab/wordlists/extended-directories.txt"
```

Create the results directory:

```bash
mkdir -p ~/feroxbuster-lab/results/combined-filtering
```

Verify connectivity:

```bash
curl -I "$TARGET"
```

---

## 3. Review Filtering Options

Before combining filters, understand the purpose of each option.

| Option | Purpose |
|---|---|
| `-s` | Include specified HTTP status codes. |
| `-C` | Exclude specified HTTP status codes. |
| `-S` | Filter by response body size. |
| `-W` | Filter by response word count. |
| `-N` | Filter by response line count. |
| `-X` | Filter using a response regex. |
| `--filter-similar-to` | Filter responses based on similarity to a reference response. |
| `--dont-filter` | Disable automatic wildcard filtering. |

### Important Rules

- `-s` and `-C` are mutually exclusive.
- `-S`, `-W`, `-N`, and `-X` are independent filtering mechanisms.
- `--dont-filter` disables automatic wildcard filtering, not manually configured filters.
- A filter can remove legitimate resources if its criteria are too broad.

### Filtering Strategy

A reliable filtering workflow should follow this order:

1. Observe the target's normal responses.
2. Identify unwanted response patterns.
3. Test each filter independently.
4. Compare results.
5. Combine only filters that have been validated.
6. Manually inspect suspicious discoveries.

---

## 4. Establish an Unfiltered Baseline

Before applying any filters, run a baseline scan.

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -o ~/feroxbuster-lab/results/combined-filtering/baseline.txt
```

Inspect the results:

```bash
cat ~/feroxbuster-lab/results/combined-filtering/baseline.txt
```

Record:

- Discovered paths.
- HTTP status codes.
- Response sizes.
- Unexpected responses.
- Possible false positives.

### Why Is a Baseline Important?

Without a baseline, you cannot reliably determine whether a filter improved your results or removed useful discoveries.

Always preserve an unfiltered scan for comparison.

---

## 5. Inspect Target Responses

Before configuring filters, inspect several known paths.

### Existing Homepage

```bash
curl -i "$TARGET/"
```

### Existing Directory

```bash
curl -i "$TARGET/docs/"
```

### Existing File

```bash
curl -i "$TARGET/about.html"
```

### Nonexistent Resource

```bash
curl -i "$TARGET/does-not-exist"
```

### Inspect Response Size

```bash
curl -s "$TARGET/does-not-exist" | wc -c
```

### Inspect Word Count

```bash
curl -s "$TARGET/does-not-exist" | wc -w
```

### Inspect Line Count

```bash
curl -s "$TARGET/does-not-exist" | wc -l
```

Record the observations.

Do not assume that all nonexistent paths produce identical responses.

---

## 6. Combine Status Code Filtering

Status code filtering helps control which HTTP responses appear in the results.

### Include Specific Status Codes

Use `-s` to include selected status codes:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -s 200,204,301,302
```

### Exclude Specific Status Codes

Use `-C` to exclude selected status codes:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -C 404,500
```

### Save the Results

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -C 404,500 \
  -o ~/feroxbuster-lab/results/combined-filtering/status-filtered.txt
```

### Analysis

Compare the status-filtered results with the baseline.

Ask yourself:

- Which responses disappeared?
- Were any useful status codes excluded?
- Did the filter reduce irrelevant results?

---

## 7. Combine Response Size Filtering

Response size filtering helps identify responses with unwanted body sizes.

Use `-S` to configure a response size filter.

### Inspect a Reference Response

```bash
curl -s "$TARGET/does-not-exist" | wc -c
```

Suppose the observed response body contains 450 bytes.

This is only an example. Use the actual size observed in your environment.

### Apply a Size Filter

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -S 450
```

This filters responses with the specified body size.

### Save the Results

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -S 450 \
  -o ~/feroxbuster-lab/results/combined-filtering/size-filtered.txt
```

### Analysis

- Did responses with the selected size disappear?
- Were other responses affected?
- Could two legitimate resources have the same size?

Remember that response size alone does not determine whether a resource is valid.

---

## 8. Combine Word and Line Filtering

Word and line filters provide additional ways to distinguish responses.

### Word Count Filtering

Use `-W`:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -W 30
```

This filters responses with the specified word count.

### Line Count Filtering

Use `-N`:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -N 15
```

This filters responses with the specified line count.

### Inspect the Results

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -W 30 \
  -N 15 \
  -o ~/feroxbuster-lab/results/combined-filtering/word-line-filtered.txt
```

The numerical values above are examples.

Use measurements from your own target when designing filters.

### Analysis

Explain why response size, word count, and line count can provide different filtering results.

---

## 9. Combine Regex Filtering

Regex filtering identifies responses containing specific patterns.

Use `-X`:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -X "Error code: 404"
```

The supplied expression is an example.

Replace it with a pattern observed in your target's responses.

### Combine Regex with Status Filtering

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -C 500 \
  -X "Error code: 404"
```

### Combine Regex with Size Filtering

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -S 450 \
  -X "Error code: 404"
```

### Analysis

Determine whether the regex filter removes responses that were not excluded by the other filters.

---

## 10. Build a Combined Filtering Configuration

Now combine multiple filtering techniques into one command.

### Example Configuration

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -x html,txt,json \
  -d 2 \
  -C 404,500 \
  -S 450 \
  -W 30 \
  -N 15 \
  -X "Error code: 404" \
  -o ~/feroxbuster-lab/results/combined-filtering/combined.txt
```

This configuration combines:

- Multiple file extensions.
- Recursive enumeration.
- Status code filtering.
- Response size filtering.
- Word count filtering.
- Line count filtering.
- Regex filtering.
- Output file generation.

### Important

The filter values are illustrative, not universal recommendations.

The command may remove valid resources if the chosen criteria are inappropriate.

In particular, multiple filters can make the final output much smaller than the original scan.

### Recommended Approach

Do not begin with every possible filter enabled.

Start with a baseline, test each filter independently, and add only filters supported by your observations.

---

## 11. Investigate Wildcard Responses

If your target uses wildcard responses, investigate that behavior before trusting the combined filtering results.

Use the wildcard server from Lab 15:

```bash
WILDCARD_TARGET="http://127.0.0.1:8001"
```

### Default Filtering Behavior

```bash
feroxbuster -u "$WILDCARD_TARGET" \
  -w "$WORDLIST"
```

### Disable Automatic Wildcard Filtering

```bash
feroxbuster -u "$WILDCARD_TARGET" \
  -w "$WORDLIST" \
  --dont-filter
```

### Combine Manual Filtering with Disabled Automatic Filtering

```bash
feroxbuster -u "$WILDCARD_TARGET" \
  -w "$WORDLIST" \
  --dont-filter \
  -C 500 \
  -S 450
```

Observe the results.

### Important

Disabling automatic wildcard filtering does not make the results more accurate.

It simply allows responses that would otherwise be removed by automatic wildcard filtering to remain eligible for display.

Manual verification is still necessary.

---

## 12. Detect False Positives and False Negatives

Filtering introduces two important risks.

### 12.1 False Positives

A false positive is an irrelevant result that appears in the scan output.

Example:

```text
/admin
/dashboard
/random-page
```

All three paths may return the same generic fallback page.

The paths appear in the output but may not represent actual resources.

### 12.2 False Negatives

A false negative occurs when a legitimate resource is removed from the results.

Example:

```text
/admin
```

Suppose this legitimate resource returns a response body with the same size as a generic error page.

A size filter may remove it even though the resource exists.

### 12.3 Investigate Suspicious Results

Use curl to inspect a reported path:

```bash
curl -i "$TARGET/admin"
```

Compare it with a nonexistent path:

```bash
curl -i "$TARGET/random-nonexistent-path"
```

Inspect:

- HTTP status.
- Response body.
- Response size.
- Page title.
- Redirect behavior.
- Application-specific content.

### Key Lesson

Filtering improves signal quality, but aggressive filtering can hide important discoveries.

---

## 13. Create a Repeatable Filtering Workflow

Use the following workflow during future assessments.

### Step 1 — Baseline Scan

Run the scan without custom filters.

### Step 2 — Response Inspection

Inspect existing and nonexistent resources.

### Step 3 — Status Code Analysis

Identify relevant and irrelevant status codes.

### Step 4 — Response Characteristic Analysis

Measure response sizes, word counts, and line counts.

### Step 5 — Content Analysis

Identify repeated phrases or patterns.

### Step 6 — Wildcard Investigation

Determine whether the application returns generic responses for unknown paths.

### Step 7 — Independent Filter Testing

Test each filter separately.

### Step 8 — Combined Filtering

Combine only validated filters.

### Step 9 — Manual Verification

Inspect suspicious discoveries and potentially excluded resources.

### Step 10 — Documentation

Record the final command and explain why each filter was selected.

---

## 14. Practical Tasks

Complete these exercises independently.

### Task 1 — Baseline Enumeration

Run an unfiltered scan and save the results.

### Task 2 — Status Code Filtering

Create a scan using `-C` and compare its results with the baseline.

### Task 3 — Response Size Filtering

Inspect a nonexistent path, identify its response size, and test `-S`.

### Task 4 — Word and Line Filtering

Test `-W` and `-N` independently.

### Task 5 — Regex Filtering

Identify a repeated response pattern and create a suitable `-X` filter.

### Task 6 — Combined Configuration

Combine at least four filtering options in a single command.

### Task 7 — Wildcard Investigation

Run a scan against the wildcard server with default behavior and with `--dont-filter`.

### Task 8 — False Positive Investigation

Identify a result that appears valid but returns a generic response.

### Task 9 — False Negative Investigation

Find a filter configuration that could hide a legitimate resource.

Explain why it happens.

### Task 10 — Final Assessment

Create a final filtering configuration for the static website.

Document:

- Target URL.
- Wordlist.
- Extensions.
- Recursion depth.
- Status code filters.
- Size filters.
- Word and line filters.
- Regex pattern.
- Wildcard behavior.
- Results before filtering.
- Results after filtering.
- False positive observations.
- False negative observations.

---

## 15. Knowledge Check

Answer these questions before continuing.

1. Why is an unfiltered baseline scan important?
2. What is the difference between `-s` and `-C`?
3. Can `-s` and `-C` be used together?
4. What does `-S` filter?
5. What is the difference between `-W` and `-N`?
6. What does `-X` do?
7. What does `--filter-similar-to` help identify?
8. What is the purpose of `--dont-filter`?
9. Does `--dont-filter` disable manually configured filters?
10. What is a false positive?
11. What is a false negative?
12. Why can combining too many filters be dangerous?
13. Why should each filter be tested independently?
14. Why should suspicious results be manually verified?
15. How would you design a filtering configuration for an application with soft 404 responses?

---

## 16. Lab Completion Criteria

This lab is complete when:

- You understand all filtering options covered in Part 03.
- You have performed an unfiltered baseline scan.
- You have tested status code filtering.
- You have tested response size filtering.
- You have tested word and line filtering.
- You have tested regex filtering.
- You have investigated wildcard responses.
- You have combined multiple filters.
- You understand false positives and false negatives.
- You can explain why a filter was selected.
- You can produce a documented filtering configuration.

---

## 17. Part 03 Completion

Congratulations!

You have completed **Part 03 — Filtering**.

You have learned how to:

- Filter responses by HTTP status code.
- Filter responses by body size.
- Filter responses by word and line count.
- Identify response patterns using regular expressions.
- Investigate wildcard responses.
- Combine multiple filtering techniques.
- Reduce irrelevant scan results.
- Recognize filtering-related false negatives.

### Next Part

**Part 04 — Authentication and Configuration**

In the next section, you will learn how to configure Feroxbuster for applications that require authentication and additional request settings.

Upcoming labs:

- Lab 17 — Custom Headers
- Lab 18 — Cookie-Based Authentication
- Lab 19 — Authenticated Discovery
- Lab 20 — Proxy Configuration
- Lab 21 — TLS and HTTPS

---

## References

- [Feroxbuster — Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster — Command Line Documentation](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster — GitHub Repository](https://github.com/epi052/feroxbuster)
- [Python — http.server Documentation](https://docs.python.org/3/library/http.server.html)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
