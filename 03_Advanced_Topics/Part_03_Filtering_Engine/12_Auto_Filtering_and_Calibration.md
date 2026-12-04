
# 12 — Auto Filtering and Calibration

## Introduction

Web applications do not always return a meaningful error response when a requested resource does not exist.

Some applications return the same generic page for almost every requested URL.

This behavior is commonly associated with wildcard responses or soft 404 pages.

For example:

```text
/admin          200 OK
/dashboard      200 OK
/random123      200 OK
/nonexistent    200 OK
```

A scanner may interpret all these responses as interesting discoveries.

However, some of them may simply be generic fallback pages.

Feroxbuster includes automatic wildcard filtering to help reduce this problem.

This lesson explains how automatic filtering works, how to control it, and how to validate its results.

---

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain wildcard responses.
- Understand soft 404 behavior.
- Describe Feroxbuster's automatic wildcard filtering.
- Use `--dont-filter` to disable automatic filtering.
- Understand the difference between automatic filtering and manual filters.
- Establish a response baseline.
- Investigate false positives and false negatives.
- Build a reliable filtering workflow.

---

## 1. Understanding Wildcard Responses

A wildcard response occurs when an application responds similarly to requests for different paths, including nonexistent ones.

Example:

```text
GET /admin
GET /dashboard
GET /random123
GET /does-not-exist
```

The application returns:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

for every request.

The response body may contain:

```html
<h1>Welcome</h1>
<p>Application is running.</p>
```

The application may be configured to serve the same fallback page for unknown routes.

### Why Is This a Problem?

Content discovery relies on identifying differences between responses.

When nonexistent paths produce the same response as valid paths, automated discovery can produce false positives.

### Example

| Requested Path | Status | Response |
|---|---:|---|
| `/admin` | 200 | Generic fallback |
| `/dashboard` | 200 | Generic fallback |
| `/random123` | 200 | Generic fallback |
| `/api` | 200 | Generic fallback |

The status code alone cannot distinguish these paths.

---

## 2. Understanding Soft 404 Responses

A traditional 404 response looks like this:

```http
HTTP/1.1 404 Not Found
```

A soft 404 occurs when a nonexistent resource returns a response that does not use the expected 404 status code.

For example:

```http
HTTP/1.1 200 OK
```

Response body:

```html
<h1>Page Not Found</h1>
<p>The requested resource does not exist.</p>
```

The application communicates that the resource is missing through its content, but the HTTP status code is still `200`.

### Why Does This Matter?

A scanner that only considers status codes may report the path as a successful discovery.

Therefore, response analysis should consider:

- HTTP status
- Response size
- Word count
- Line count
- Response body
- Redirect behavior
- Similarity to known fallback pages

---

## 3. Feroxbuster Automatic Wildcard Filtering

Feroxbuster includes automatic filtering for wildcard responses.

The purpose is to identify response patterns associated with nonexistent paths and prevent repetitive results from overwhelming the scan output.

Feroxbuster maintains wildcard-related information through its filtering system.

The documented wildcard filter data includes:

- Response content length
- Response line count
- Response word count
- HTTP method
- HTTP status code
- Whether automatic filtering is disabled

These values help the application manage wildcard filtering.

### Important Principle

Automatic wildcard filtering is a heuristic.

It does not understand whether a URL represents a legitimate business resource.

A response that resembles a wildcard response may be filtered even when further investigation would have been useful.

Always validate important results.

---

## 4. Controlling Automatic Filtering

Feroxbuster provides:

```text
-D, --dont-filter
```

This option disables automatic wildcard filtering.

### Example

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  --dont-filter
```

This tells Feroxbuster not to automatically filter wildcard responses.

### When Should You Use It?

Consider disabling automatic filtering when:

- You suspect legitimate resources are being suppressed.
- You want to inspect the application's raw response behavior.
- You are comparing automatic filtering with manual filtering.
- You are troubleshooting unexpected scan results.

### Important

`--dont-filter` disables automatic wildcard filtering.

It does not disable every manually configured response filter.

For example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  --dont-filter \
  -C 404
```

Automatic wildcard filtering is disabled, but the manually configured `404` exclusion remains active.

---

## 5. Automatic Filtering vs Manual Filtering

Feroxbuster supports both automatic and manually configured filtering.

| Feature | Automatic Wildcard Filtering | Manual Filtering |
|---|---|---|
| Configuration | Built into scanning behavior | Configured by the user |
| Purpose | Handle wildcard responses | Suppress known response patterns |
| Example | Automatic wildcard detection | `-C 404` |
| Control | `--dont-filter` disables it | Configure or remove filter options |
| Validation | Required | Required |

### Manual Filtering Examples

Status code:

```bash
-C 404
```

Response size:

```bash
-S 1250
```

Word count:

```bash
-W 120
```

Line count:

```bash
-N 15
```

Regex:

```bash
-X "Page Not Found"
```

Similarity:

```bash
--filter-similar-to http://127.0.0.1:8080/missing
```

These options provide explicit filtering rules.

---

## 6. Calibration: Establishing a Response Baseline

Calibration means observing normal response behavior before selecting filtering rules.

The objective is to understand how the application responds to valid and invalid paths.

### Step 1 — Select a Valid Path

Choose a resource that you know exists.

Example:

```text
http://127.0.0.1:8080/login
```

Record its response characteristics.

### Step 2 — Select a Nonexistent Path

Request a path that should not exist.

Example:

```text
http://127.0.0.1:8080/random-invalid-path-92831
```

### Step 3 — Compare the Responses

Record:

| Metric | Valid Resource | Nonexistent Resource |
|---|---|---|
| Status code | | |
| Response size | | |
| Word count | | |
| Line count | | |
| Body structure | | |
| Redirect | | |

### Step 4 — Repeat the Test

Use multiple nonexistent paths.

Example:

```text
/random-invalid-001
/random-invalid-002
/random-invalid-003
```

Observe whether the application returns consistent responses.

### Step 5 — Identify the Response Pattern

If multiple invalid paths produce nearly identical responses, you may have identified a wildcard or soft 404 behavior.

### Step 6 — Select a Filtering Strategy

Possible approaches include:

- Automatic wildcard filtering
- Status code filtering
- Size filtering
- Word filtering
- Line filtering
- Regex filtering
- Similarity filtering

Choose the strategy that best matches the observed behavior.

---

## 7. Investigating False Positives

A false positive occurs when the scanner reports something as interesting even though it does not represent the expected resource.

Example:

```text
200  /admin
200  /random123
200  /missing
```

All three paths may return the same fallback page.

### Investigation Workflow

1. Select the reported URL.
2. Request the URL manually.
3. Compare its response with a known invalid path.
4. Inspect the response body.
5. Examine response headers.
6. Check whether the page is a generic fallback.
7. Apply an appropriate filter if necessary.

### Important

A `200` response is not proof that a valid resource exists.

Likewise, a `403` response is not definitive proof that a resource exists.

Interpret findings using multiple signals.

---

## 8. Investigating False Negatives

A false negative occurs when a legitimate resource is missed or hidden.

This can happen when filtering rules are too aggressive.

Example:

```text
/admin       200  1250 bytes
/missing     200  1250 bytes
```

Suppose `/missing` is a generic fallback page.

You configure:

```bash
-S 1250
```

This removes both responses.

The legitimate `/admin` endpoint is now hidden as well.

### How to Investigate

1. Run a baseline scan.
2. Run a scan with automatic filtering disabled.
3. Compare the outputs.
4. Inspect the suppressed responses.
5. Identify whether legitimate paths were removed.
6. Adjust the filtering configuration.

### Key Principle

Filtering should reduce noise without hiding meaningful discoveries.

---

## 9. Practical Calibration Workflow

The following workflow can be used during an authorized assessment.

### Phase 1 — Baseline

Run a normal scan:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  --no-recursion \
  -o baseline.txt
```

### Phase 2 — Observe Automatic Filtering

Run another scan with automatic wildcard filtering disabled:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  --no-recursion \
  --dont-filter \
  -o unfiltered.txt
```

Compare the results.

### Phase 3 — Identify Repetitive Responses

Look for:

- Repeated status codes
- Identical response sizes
- Identical word counts
- Identical line counts
- Similar response bodies

### Phase 4 — Apply Manual Filters

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  --no-recursion \
  -C 404 \
  -S 1250 \
  -o calibrated.txt
```

Use only values supported by your observations.

### Phase 5 — Validate Results

Compare:

```text
baseline.txt
unfiltered.txt
calibrated.txt
```

Determine whether the filtering configuration improves the quality of the results.

---

## 10. Understanding --auto-tune and --auto-bail

These options are related to scan stability, not wildcard response calibration.

They should not be confused with automatic wildcard filtering.

### --auto-tune

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  --auto-tune
```

Feroxbuster automatically attempts to lower the request rate when excessive errors are encountered.

Its purpose is to reduce errors caused by excessive request pressure.

### --auto-bail

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  --auto-bail
```

Feroxbuster automatically stops scanning when excessive errors are encountered.

### Comparison

| Option | Purpose |
|---|---|
| Automatic wildcard filtering | Suppress wildcard responses |
| `--dont-filter` | Disable automatic wildcard filtering |
| `--auto-tune` | Reduce request rate when excessive errors occur |
| `--auto-bail` | Stop scanning when excessive errors occur |

These options solve different problems.

### Important

`--auto-tune` does not automatically identify false-positive directories.

`--auto-bail` does not calibrate response filters.

Do not treat them as interchangeable.

---

## 11. Common Mistakes

### Mistake 1: Trusting Every 200 Response

A generic fallback page may return `200 OK`.

**Better approach:** Compare responses with known invalid paths.

### Mistake 2: Assuming Automatic Filtering Is Perfect

Wildcard filtering uses heuristics.

**Better approach:** Validate important discoveries manually.

### Mistake 3: Confusing --dont-filter with Disabling All Filters

This option disables automatic wildcard filtering, not manually configured filters.

**Better approach:** Understand the difference between automatic and manual filtering.

### Mistake 4: Applying Filters Without a Baseline

Arbitrary filters can hide legitimate resources.

**Better approach:** Measure first, filter second.

### Mistake 5: Confusing --auto-tune with Wildcard Filtering

These features solve different problems.

**Better approach:** Use `--auto-tune` for excessive request errors and wildcard filtering for repetitive response behavior.

### Mistake 6: Ignoring False Negatives

A filtered response may contain an important resource.

**Better approach:** Compare filtered and unfiltered scan output.

---

## 12. Best Practices

- Establish a baseline before filtering.
- Test multiple nonexistent paths.
- Compare valid and invalid responses.
- Understand wildcard behavior.
- Use `--dont-filter` when troubleshooting automatic filtering.
- Add manual filters incrementally.
- Keep unfiltered scan results for comparison.
- Investigate unexpected response patterns.
- Avoid aggressive filtering.
- Use `--auto-tune` when excessive request errors require rate reduction.
- Use `--auto-bail` when scanning should stop after excessive errors.
- Test only against authorized targets.

---

## 13. Knowledge Check

Answer these questions without looking back.

1. What is a wildcard response?
2. What is a soft 404?
3. Why can wildcard responses create false positives?
4. What is the purpose of automatic wildcard filtering?
5. What does `--dont-filter` do?
6. Does `--dont-filter` disable manually configured filters?
7. What is calibration?
8. Why should you test multiple nonexistent paths?
9. What is a false positive?
10. What is a false negative?
11. What does `--auto-tune` do?
12. What does `--auto-bail` do?
13. How are wildcard filtering and request-rate tuning different?
14. Why should you compare baseline and filtered results?

### Advanced Challenge

An application returns:

```text
/admin       200  1250 bytes
/dashboard   200  1250 bytes
/random001   200  1250 bytes
/random002   200  1250 bytes
/login       200  4820 bytes
```

Answer:

1. What behavior might be occurring?
2. Which paths could be false positives?
3. Why should `/admin` not immediately be discarded?
4. How would you establish a baseline?
5. When would you use `--dont-filter`?
6. What information would you compare?
7. How would you validate your final filtering configuration?

---

## 14. Lesson Summary

In this lesson, we examined automatic wildcard filtering and calibration.

You learned:

- Wildcard responses
- Soft 404 behavior
- Automatic wildcard filtering
- The `--dont-filter` option
- Manual versus automatic filtering
- Baseline measurement
- False positives and false negatives
- Practical calibration workflows
- The difference between `--auto-tune` and `--auto-bail`

The central principle is:

**Never trust a filtering configuration without validating what it removes.**

A reliable discovery process requires understanding both the responses you see and the responses your filters suppress.

---

## 15. References

- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster Command-Line Reference](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster WildcardFilter — API Documentation](https://docs.rs/feroxbuster/latest/feroxbuster/filters/struct.WildcardFilter.html)
- [Feroxbuster Filters Module](https://docs.rs/feroxbuster/latest/feroxbuster/filters/index.html)
- [Feroxbuster Configuration](https://docs.rs/feroxbuster/latest/feroxbuster/config/struct.Configuration.html)
- [Feroxbuster Parser Source Code](https://docs.rs/feroxbuster/latest/src/feroxbuster/parser.rs.html)

---

## Next Section

**Part 04 — Advanced Operations**

The next lesson is:

**13 — Advanced Recursion**

We will examine recursive discovery behavior, recursion depth, directory scanning, and advanced recursion strategies.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
