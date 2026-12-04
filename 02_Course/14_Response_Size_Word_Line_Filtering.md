
# 14. Response Size, Word Count, and Line Filtering

## 1. Introduction

During web content discovery, Feroxbuster may return many HTTP responses that appear different but contain similar content.

For example:

```text
200      12l      45w      512c  /admin
200      12l      45w      512c  /dashboard
200      12l      45w      512c  /backup
200      80l     320w     4200c  /login
```

The first three responses have identical line counts, word counts, and response sizes.

This may indicate that the application returns the same generic page for multiple paths.

Feroxbuster provides response filters that help identify and remove repetitive results.

In this lesson, you will learn:

- How response size filtering works.
- How word-count filtering works.
- How line-count filtering works.
- How to identify repetitive responses.
- How to combine multiple filters.
- How to avoid filtering potentially interesting resources.

> **Important:** Response filtering changes which results are displayed. It does not prevent the corresponding HTTP requests from being sent.

---

## 2. Understanding Feroxbuster Response Information

Feroxbuster displays useful information about discovered resources.

Example:

```text
200      10l      212w      38437c  http://127.0.0.1:8000/index.html
```

The columns represent:

| Field | Meaning |
|---|---|
| `200` | HTTP status code |
| `10l` | Number of lines |
| `212w` | Number of words |
| `38437c` | Response size in bytes |
| URL | Discovered resource |

These values help you compare responses.

For example:

```text
200      10l      212w      38437c  /index.html
200       2l        5w         40c  /admin
200       2l        5w         40c  /backup
200      50l      500w      12000c  /dashboard
```

The `/admin` and `/backup` responses have identical measurements.

This does not prove that they are false positives, but it gives you a reason to investigate them.

---

## 3. Response Size Filtering

Feroxbuster uses `-S` or `--filter-size` to exclude responses with a particular size.

Response size is measured in bytes.

### 3.1 Basic Usage

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -S 512
```

This filters out responses whose size is 512 bytes.

### 3.2 Filtering Multiple Sizes

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -S 512,1024,2048
```

You can also repeat the option:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -S 512 \
  -S 1024
```

Both examples exclude responses matching the specified sizes.

### 3.3 When Should You Use Size Filtering?

Use `-S` when:

- Many responses have identical sizes.
- The application returns a generic error page.
- You have identified a repetitive response size.
- You want to remove known noisy responses.

**Important:** A response size alone does not establish whether a resource is valid.

Two different pages can have identical sizes.

---

## 4. Word Count Filtering

Feroxbuster uses `-W` or `--filter-words` to exclude responses based on their word count.

### 4.1 Basic Usage

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -W 45
```

This filters out responses containing 45 words.

### 4.2 Filtering Multiple Word Counts

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -W 45,60,100
```

You can also repeat the option:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -W 45 \
  -W 60
```

### 4.3 Why Word Count Matters

Consider these responses:

```text
/admin      45 words
/backup     45 words
/config     45 words
/dashboard  320 words
```

If you determine that the 45-word responses are generic error pages, you can filter them:

```bash
-W 45
```

The goal is to reduce repetitive output without hiding meaningful content.

---

## 5. Line Count Filtering

Feroxbuster uses `-N` or `--filter-lines` to exclude responses based on the number of lines in their response bodies.

### 5.1 Basic Usage

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -N 12
```

This filters out responses containing 12 lines.

### 5.2 Filtering Multiple Line Counts

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -N 12,20,35
```

You can also repeat the option:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -N 12 \
  -N 20
```

### 5.3 When Should You Use Line Filtering?

Use `-N` when:

- Several responses have identical line counts.
- Generic error pages dominate the results.
- You have identified a repetitive response structure.

Remember that line count and word count measure different properties.

A page can contain many words on a single line or very few words spread across many lines.

---

## 6. Comparing the Three Filters

Consider the following response measurements:

| URL | Lines | Words | Size |
|---|---:|---:|---:|
| `/admin` | 12 | 45 | 512 |
| `/backup` | 12 | 45 | 512 |
| `/config` | 12 | 45 | 512 |
| `/login` | 30 | 180 | 2400 |
| `/dashboard` | 80 | 320 | 4200 |

You can filter the repetitive responses using any of the following:

### Filter by Size

```bash
-S 512
```

### Filter by Word Count

```bash
-W 45
```

### Filter by Line Count

```bash
-N 12
```

All three filters would exclude the first three responses in this example.

However, they are not interchangeable.

| Option | Measures |
|---|---|
| `-S` | Response size in bytes |
| `-W` | Number of words |
| `-N` | Number of lines |

Choose the measurement that best identifies the unwanted response pattern.

---

## 7. Combining Response Filters

Feroxbuster allows you to combine different response filters.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -S 512 \
  -W 45 \
  -N 12
```

This excludes responses matching the specified size, word count, or line count filters.

You can also combine response filters with status-code filtering:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -C 404 \
  -S 512 \
  -W 45
```

This excludes:

- Responses with status code `404`.
- Responses with size `512` bytes.
- Responses with `45` words.

### Important Consideration

Do not combine filters randomly.

A response might be interesting even if it matches one of your filtering conditions.

First observe the target's behavior. Then introduce filters based on evidence.

---

## 8. Understanding False Positives and Generic Responses

Some applications return the same response for nonexistent paths.

For example:

```text
GET /random-one
GET /random-two
GET /random-three
```

The server might return:

```text
200 OK
```

for every request, with an identical error page.

This behavior can make ordinary content discovery difficult.

Consider:

```text
200      10l      30w      450c  /admin
200      10l      30w      450c  /backup
200      10l      30w      450c  /random
200      10l      30w      450c  /anything
```

These responses may indicate that the server is returning a generic page regardless of whether the requested resource exists.

### How to Investigate

1. Request a known valid path.
2. Request a path that should not exist.
3. Compare their response status codes.
4. Compare response sizes.
5. Compare word counts and line counts.
6. Inspect the response bodies.
7. Decide whether filtering is appropriate.

Do not assume that identical measurements always indicate identical content.

---

## 9. Local Lab: Response Filtering

In this lab, you will create a local Python server that returns responses with different sizes, word counts, and line counts.

### Step 1: Create the Lab Directory

```bash
mkdir -p ~/feroxbuster-labs/response-filters
cd ~/feroxbuster-labs/response-filters
```

### Step 2: Create the Python Server

Create a file named `server.py`:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer

class Handler(BaseHTTPRequestHandler):

    def do_GET(self):

        routes = {
            "/small": "Access denied",
            "/small-copy": "Access denied",
            "/medium": "This is a medium response containing several words for testing.",
            "/large": "\n".join(
                ["This is a larger response with multiple lines."] * 20
            ),
            "/dashboard": "\n".join(
                ["Dashboard content with useful information."] * 40
            )
        }

        content = routes.get(
            self.path,
            "Not found"
        )

        status = 404 if self.path not in routes else 200

        body = content.encode()

        self.send_response(status)
        self.send_header("Content-Type", "text/plain")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()

        self.wfile.write(body)

    def log_message(self, format, *args):
        pass


server = HTTPServer(("127.0.0.1", 8000), Handler)

print("Server running at http://127.0.0.1:8000")

server.serve_forever()
```

### Step 3: Start the Server

```bash
python3 server.py
```

Keep the server running.

### Step 4: Create a Wordlist

Open another terminal:

```bash
cd ~/feroxbuster-labs/response-filters
```

Create `wordlist.txt`:

```text
small
small-copy
medium
large
dashboard
unknown
missing
```

### Step 5: Run Without Filtering

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -n
```

Observe the response measurements.

### Step 6: Test Size Filtering

First, inspect the output and identify the response size of `/small`.

Then use that exact size:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -S 13 \
  -n
```

The value `13` corresponds to the body size of the `Access denied` response in this lab.

### Step 7: Test Word Filtering

Inspect the word count of `/small` and `/small-copy`.

Then run:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -W 2 \
  -n
```

### Step 8: Test Line Filtering

Run:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -N 1 \
  -n
```

Observe which responses disappear.

### Step 9: Compare the Results

Create a small comparison table:

| Scan | What You Investigate |
|---|---|
| No filtering | Baseline response measurements |
| `-S` | Response size |
| `-W` | Word count |
| `-N` | Line count |
| Combined filters | Multiple response characteristics |

### Lab Questions

1. Which responses had identical sizes?
2. Which responses had identical word counts?
3. Did line filtering produce the same results as size filtering?
4. Why should you inspect the baseline scan before filtering?
5. What could happen if you filter a legitimate endpoint with the same measurements as a generic error page?

---

## 10. Common Mistakes

### Mistake 1: Guessing Filter Values

Incorrect approach:

```bash
-S 500
```

Using a random size without examining the target may hide useful responses.

Better approach:

1. Run an initial scan.
2. Observe response sizes.
3. Identify repetitive patterns.
4. Apply the filter.

### Mistake 2: Confusing Bytes, Words, and Lines

These measurements represent different properties.

- `-S` measures bytes.
- `-W` measures words.
- `-N` measures lines.

Do not use them interchangeably.

### Mistake 3: Filtering Without Validation

Two different resources can have identical response measurements.

A legitimate page may have the same size as an error page.

Always validate important findings.

### Mistake 4: Applying Too Many Filters

Combining multiple filters can make output cleaner, but excessive filtering can hide useful endpoints.

Start with one filter and evaluate its impact.

### Mistake 5: Forgetting That Requests Are Still Sent

Response filters do not prevent Feroxbuster from sending requests.

They determine which responses are excluded from the displayed results.

---

## 11. Best Practices

1. Run an initial scan before applying response filters.
2. Observe response sizes, word counts, and line counts.
3. Identify generic response patterns.
4. Use `-S` for response-size filtering.
5. Use `-W` for word-count filtering.
6. Use `-N` for line-count filtering.
7. Apply filters incrementally.
8. Validate potentially interesting endpoints manually.
9. Preserve baseline scan output for comparison.
10. Use response filtering only within authorized testing scope.

---

## 12. Knowledge Check

**Question 1:** Which option filters responses by byte size?

A. `-W`

B. `-N`

C. `-S`

D. `-C`

**Question 2:** Which option filters responses by word count?

A. `-W`

B. `-S`

C. `-d`

D. `-x`

**Question 3:** Which option filters responses by line count?

A. `-C`

B. `-N`

C. `-s`

D. `-t`

**Question 4:** What does this command do?

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -S 512
```

A. Includes only 512-byte responses.

B. Excludes responses with a size of 512 bytes.

C. Limits the scan to 512 requests.

D. Sets the maximum file size to 512 MB.

**Question 5:** Can two different endpoints have identical response sizes?

A. Yes.

B. No.

**Question 6:** Do response filters prevent HTTP requests from being sent?

A. Yes.

B. No.

---

## 13. Essential Commands

| Command | Description |
|---|---|
| `-S 512` | Filter responses with a size of 512 bytes |
| `-S 512,1024` | Filter multiple response sizes |
| `-W 45` | Filter responses containing 45 words |
| `-W 45,60` | Filter multiple word counts |
| `-N 12` | Filter responses containing 12 lines |
| `-N 12,20` | Filter multiple line counts |
| `--filter-size` | Long form of `-S` |
| `--filter-words` | Long form of `-W` |
| `--filter-lines` | Long form of `-N` |

### Reference Command

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -C 404 \
  -S 512 \
  -W 45 \
  -N 12 \
  -t 20 \
  -o filtered-results.txt
```

This command combines status-code, size, word-count, and line-count filtering.

Use these values only after observing the target's actual response patterns.

---

## 14. Lesson Summary

In this lesson, you learned:

- How Feroxbuster displays response measurements.
- How to filter responses by byte size.
- How to filter responses by word count.
- How to filter responses by line count.
- How to identify repetitive and generic responses.
- How to combine response filters.
- Why filtering without validation can hide useful resources.

The key lesson:

**Effective filtering starts with understanding the target's normal responses. Measure first, filter second, validate always.**

---

## 15. Next Lesson

**Lesson 15 — Regex Filtering and Similar Response Detection**

In the next lesson, you will learn how to filter responses using regular expressions and identify pages that contain repetitive content.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
