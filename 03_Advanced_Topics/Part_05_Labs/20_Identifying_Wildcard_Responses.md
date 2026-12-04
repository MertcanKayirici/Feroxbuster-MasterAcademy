
# 20. Identifying Wildcard Responses

## Introduction

Wildcard responses are one of the most common challenges in web content discovery.

Some web applications return a valid-looking response for almost every requested path, even when the requested resource does not exist.

For example:

```text
/admin          → 200 OK
/dashboard      → 200 OK
/random-path    → 200 OK
/anything-here  → 200 OK
```

At first glance, these results may appear to indicate that every endpoint exists.

However, the server might be returning the same fallback page for all requests.

In this lesson, we will investigate wildcard responses, establish reliable baselines, and understand how Feroxbuster handles automatic filtering.

## Learning Objectives

By the end of this lesson, you will be able to:

- Understand wildcard HTTP responses.
- Distinguish wildcard responses from legitimate resources.
- Identify wildcard behavior through controlled requests.
- Compare response status codes, sizes, and content.
- Understand Feroxbuster's automatic wildcard filtering.
- Use `--dont-filter` when investigating automatic filtering behavior.
- Avoid filtering out legitimate discoveries.

---

## 1. What Are Wildcard Responses?

A wildcard response occurs when an application responds to arbitrary paths using a common fallback behavior.

Consider this example:

```http
GET /admin HTTP/1.1
Host: localhost
```

Response:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

Now request a path that should not exist:

```http
GET /this-path-does-not-exist HTTP/1.1
Host: localhost
```

Response:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

Both requests return the same response.

This may indicate that the application uses a fallback route.

### Common Causes

Wildcard behavior can occur because of:

- Single-page application routing.
- Custom error handling.
- Reverse proxy configuration.
- Application-level fallback routes.
- Default server responses.
- Authentication middleware.
- Framework routing behavior.

Not every application with wildcard responses is misconfigured.

For example, a single-page application may intentionally serve the same `index.html` file for many client-side routes.

---

## 2. Why Wildcard Responses Matter

Imagine scanning a target with a wordlist containing 10,000 entries.

The server returns:

```text
Status: 200
Size: 1500
Words: 120
Lines: 45
```

for almost every requested path.

The scanner may report thousands of results that do not represent independent resources.

This creates several problems:

- False positives.
- Noisy scan output.
- Difficulty identifying valid endpoints.
- Increased investigation time.
- Misleading conclusions.

The objective is not to collect the largest number of responses.

The objective is to identify meaningful resources.

---

## 3. Establishing a Baseline

Before running Feroxbuster, test several unpredictable paths.

Use an authorized local application.

```bash
curl -i http://127.0.0.1:8000/
```

Request several random paths:

```bash
curl -i http://127.0.0.1:8000/random-alpha-9281
curl -i http://127.0.0.1:8000/random-beta-4729
curl -i http://127.0.0.1:8000/random-gamma-1836
```

Record the following characteristics:

| Characteristic | What to Observe |
|---|---|
| Status code | Is it consistent? |
| Response size | Are body sizes similar? |
| Word count | Are word counts similar? |
| Line count | Are line counts similar? |
| Response body | Is the content identical? |
| Headers | Are the headers consistent? |
| Redirects | Do paths redirect to the same destination? |

### 3.1 Save Responses for Comparison

```bash
curl -sS -D alpha_headers.txt \
  -o alpha_body.txt \
  http://127.0.0.1:8000/random-alpha-9281

curl -sS -D beta_headers.txt \
  -o beta_body.txt \
  http://127.0.0.1:8000/random-beta-4729
```

Measure the response bodies:

```bash
wc -c alpha_body.txt beta_body.txt
wc -w alpha_body.txt beta_body.txt
wc -l alpha_body.txt beta_body.txt
```

Compare hashes:

```bash
sha256sum alpha_body.txt beta_body.txt
```

Compare actual content:

```bash
diff -u alpha_body.txt beta_body.txt
```

### Interpretation

Possible observations:

**Case A: Identical responses**

The application may be returning a common fallback page.

**Case B: Similar sizes but different content**

The application may include dynamic values, timestamps, or request identifiers.

**Case C: Different status codes**

The application may distinguish between different categories of paths.

**Case D: Different redirect destinations**

The application may apply path-specific routing or authentication behavior.

No single observation is sufficient to prove wildcard behavior.

---

## 4. Identifying Wildcard Responses with Feroxbuster

Feroxbuster includes automatic filtering intended to reduce results caused by wildcard responses.

Start a scan:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt
```

Observe the output.

Feroxbuster may identify and automatically filter responses that match its wildcard-response detection behavior.

This helps reduce false positives without requiring you to manually create every filtering rule.

### Important Distinction

Automatic wildcard filtering is not the same as manually filtering:

- HTTP status codes.
- Response sizes.
- Word counts.
- Line counts.
- Regular expressions.
- Similarity matches.

These mechanisms serve related but different purposes.

---

## 5. Understanding `--dont-filter`

Feroxbuster provides:

```bash
--dont-filter
```

This option disables automatic wildcard-response filtering.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  --dont-filter
```

### Why Use It?

It can be useful when:

- Investigating automatic wildcard detection.
- Comparing filtered and unfiltered output.
- Debugging unexpected filtering behavior.
- Examining responses that may have been automatically excluded.

### Important Warning

Disabling automatic wildcard filtering can significantly increase noisy results.

Do not use it as a default solution to every discovery problem.

First understand why responses are being filtered.

---

## 6. Automatic Filtering vs Manual Filtering

These approaches should not be confused.

| Mechanism | Purpose |
|---|---|
| Automatic wildcard filtering | Detects and suppresses certain wildcard responses |
| `--dont-filter` | Disables automatic wildcard filtering |
| `-S` | Filters by response size |
| `-W` | Filters by word count |
| `-N` | Filters by line count |
| `-X` | Filters using a regular expression |
| `-C` | Excludes specified HTTP status codes |
| `-s` | Includes specified HTTP status codes |
| `--filter-similar-to` | Filters responses similar to a reference URL |

### Example: Manual Size Filtering

Suppose your baseline tests show that nonexistent paths consistently return a response body of 1500 bytes.

You can investigate size filtering:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -S 1500
```

This is an illustrative example.

Do not assume that every response with the same size is a false positive.

Two different resources can have identical response sizes.

### Example: Status Code Filtering

Exclude responses with status code 404:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -C 404
```

Alternatively, explicitly include selected status codes:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -s 200,301,302
```

`-C` and `-s` are mutually exclusive filtering approaches. When one is supplied, the other is ignored.

Remember: status-code filtering alone does not solve every wildcard-response problem.

---

## 7. Wildcard Responses and Single-Page Applications

Single-page applications frequently use fallback routing.

For example:

```text
/                 → index.html
/dashboard        → index.html
/profile          → index.html
/settings         → index.html
/random-path      → index.html
```

The server may return the same HTML document for all these paths.

However, the frontend application may interpret each route differently after the browser loads the page.

### How to Investigate

Inspect the response:

```bash
curl -sS http://127.0.0.1:8000/dashboard
```

Compare it with:

```bash
curl -sS http://127.0.0.1:8000/random-path
```

If the bodies are identical, investigate further.

Consider:

- Does the application use client-side routing?
- Are JavaScript bundles responsible for rendering pages?
- Does the server serve the same fallback document?
- Are API endpoints available separately?

A repeated HTML response does not necessarily mean that every frontend route is invalid.

---

## 8. Practical Lab 1: Establish a Wildcard Baseline

### Objective

Determine whether a local application returns similar responses for nonexistent paths.

### Tasks

1. Start a local web application.
2. Request its homepage.
3. Request at least five random paths.
4. Save response headers and bodies.
5. Measure body sizes.
6. Compare response hashes.
7. Record your observations.

Example:

```bash
mkdir -p wildcard-lab
cd wildcard-lab
```

```bash
curl -sS -D response1.headers \
  -o response1.body \
  http://127.0.0.1:8000/random-one
```

Repeat for additional paths.

Then:

```bash
wc -c response*.body
sha256sum response*.body
```

### Questions

- Do all paths return the same status?
- Are the response bodies identical?
- Are the response sizes consistent?
- Are dynamic values present?
- What evidence supports your conclusion?

---

## 9. Practical Lab 2: Compare Automatic Filtering Behavior

### Objective

Observe how Feroxbuster behaves with and without automatic wildcard filtering.

### Tasks

Run a normal scan:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt
```

Then run:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  --dont-filter
```

Compare:

- Number of reported results.
- Status codes.
- Response sizes.
- URLs reported.
- Any automatic filtering messages.

### Analysis

Answer these questions:

1. Did the number of reported results change?
2. Did previously hidden responses become visible?
3. Were the additional responses meaningful?
4. Did disabling automatic filtering introduce more noise?
5. Which result set is more useful for your target?

Actual results depend on the application and Feroxbuster version.

---

## 10. Practical Lab 3: Investigate a Potential Single-Page Application

### Objective

Distinguish server-side wildcard behavior from meaningful application routes.

### Tasks

1. Identify a local single-page application or create a small test application.
2. Request its homepage.
3. Request several known frontend routes.
4. Request random nonexistent routes.
5. Compare their HTML response bodies.
6. Identify whether the server uses a common fallback document.

Useful commands:

```bash
curl -sS -o homepage.html \
  http://127.0.0.1:8000/
```

```bash
curl -sS -o dashboard.html \
  http://127.0.0.1:8000/dashboard
```

```bash
curl -sS -o random.html \
  http://127.0.0.1:8000/random-path
```

Compare:

```bash
sha256sum homepage.html dashboard.html random.html
```

Inspect the application source or browser behavior if necessary.

### Expected Outcome

You should be able to explain why identical server responses do not always imply that every client-side route is meaningless.

---

## 11. Common Mistakes

### Mistake 1: Assuming Every HTTP 200 Response Is Valid

A fallback page may return `200 OK` for nonexistent paths.

**Correction:** Establish a baseline using unpredictable paths.

### Mistake 2: Treating Similar Response Sizes as Proof

Different resources can have identical sizes.

**Correction:** Compare body content and additional response characteristics.

### Mistake 3: Disabling Automatic Filtering Without Investigation

This can produce excessive noise.

**Correction:** Understand the filtering behavior before disabling it.

### Mistake 4: Confusing Automatic and Manual Filtering

Automatic wildcard filtering and manual filters are separate mechanisms.

**Correction:** Learn what each filter evaluates.

### Mistake 5: Ignoring Client-Side Routing

Single-page applications may intentionally return the same HTML document for multiple routes.

**Correction:** Investigate frontend routing and application behavior.

### Mistake 6: Assuming Every Wildcard Response Is Identical

Dynamic values can make fallback responses appear different.

**Correction:** Inspect the actual differences before drawing conclusions.

---

## 12. Best Practices

- Establish a baseline before scanning.
- Use several unpredictable paths.
- Compare response bodies, not only status codes.
- Check for dynamic response content.
- Understand automatic wildcard filtering.
- Use `--dont-filter` for controlled investigation.
- Avoid arbitrary filtering values.
- Investigate single-page application behavior.
- Validate interesting discoveries manually.
- Keep scans within authorized environments.

---

## 13. Knowledge Check

Answer without looking back at the lesson.

### Question 1

What is a wildcard response?

### Question 2

Why can wildcard responses produce false positives?

### Question 3

What is the purpose of Feroxbuster's `--dont-filter` option?

### Question 4

Is automatic wildcard filtering equivalent to response-size filtering?

### Question 5

Why should you request several random paths before starting a scan?

### Question 6

How can a single-page application produce wildcard-like responses?

### Question 7

Why is matching response size insufficient to prove that two responses are identical?

### Question 8

When would disabling automatic wildcard filtering be useful?

---

## 14. Lesson Summary

In this lesson, you learned how to investigate wildcard responses and understand their impact on content discovery.

Key concepts:

- Wildcard HTTP behavior.
- False positives.
- Baseline response analysis.
- Response comparison.
- Automatic wildcard filtering.
- `--dont-filter`.
- Manual response filters.
- Single-page application fallback behavior.

The most important principle is:

**Before trusting a discovery result, understand how the target responds to paths that should not exist.**

---

## 15. References

- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster Command-Line Reference](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster Configuration Reference](https://epi052.github.io/feroxbuster-docs/configuration/ferox-config-toml/)
- [Feroxbuster GitHub Repository](https://github.com/epi052/feroxbuster)
- [MDN - HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)

---

## Next Lesson

**21. Optimizing Filter Rules**

In the next lesson, we will build practical filtering strategies, compare filtering combinations, and learn how to reduce false positives without hiding valuable discoveries.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
