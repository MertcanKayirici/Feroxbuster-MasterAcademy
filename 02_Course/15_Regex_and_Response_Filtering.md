
# 15. Regex Filtering and Similar Response Detection

## 1. Introduction

During content discovery, response size, word count, and line count are not always enough to identify unwanted responses.

Two pages may have different sizes but contain the same generic error message.

For example:

```text
/admin     -> Access denied. Please contact support.
/backup    -> Access denied. Please contact support.
/config    -> Access denied. Please contact support.
```

Alternatively, a server may return a generic page containing a predictable phrase:

```html
<html>
    <body>
        <h1>Page Not Found</h1>
        <p>The requested resource does not exist.</p>
    </body>
</html>
```

Feroxbuster provides two useful capabilities:

- Regex filtering with `-X`.
- Similar-response filtering with `--filter-similar-to`.

These options help reduce repetitive or unwanted responses.

In this lesson, you will learn:

- Regular expression fundamentals.
- How to use `-X` and `--filter-regex`.
- How to filter response bodies and headers.
- How to use `--filter-similar-to`.
- The difference between regex and similarity filtering.
- How to test both techniques in a local lab.

> **Important:** Only perform discovery against systems you own or have explicit permission to test.

---

## 2. Understanding Regular Expressions

A regular expression (regex) is a pattern used to identify matching text.

Regex can be used to search for:

- Specific words.
- Error messages.
- HTML elements.
- Repeated text patterns.
- Identifiable response content.

For example, consider this response:

```html
<html>
    <body>
        <h1>Access Denied</h1>
        <p>You are not allowed to access this page.</p>
    </body>
</html>
```

A simple regex pattern could be:

```regex
Access Denied
```

This pattern matches text containing `Access Denied`.

### 2.1 Common Regex Symbols

| Symbol | Meaning | Example |
|---|---|---|
| `.` | Any single character | `a.c` |
| `*` | Zero or more repetitions | `ab*` |
| `+` | One or more repetitions | `ab+` |
| `?` | Zero or one repetition | `colou?r` |
| `^` | Start of text | `^Error` |
| `$` | End of text | `Denied$` |
| `[]` | Character set | `[abc]` |
| `\d` | Digit | `\d+` |
| `\w` | Word character | `\w+` |
| `\s` | Whitespace | `\s+` |
| `()` | Grouping | `(admin|user)` |
| `|` | Alternative | `error|denied` |

### 2.2 Practical Examples

Match the word `Forbidden`:

```regex
Forbidden
```

Match either `Forbidden` or `Access Denied`:

```regex
Forbidden|Access Denied
```

Match a response beginning with `Error`:

```regex
^Error
```

Match text containing a numeric error code:

```regex
Error \d+
```

These patterns are useful for understanding how regex works before applying it to Feroxbuster.

---

## 3. Regex Filtering with -X

Feroxbuster uses:

```text
-X
```

or:

```text
--filter-regex
```

This option filters out responses based on regular expression matching against response body or header content.

### 3.1 Basic Usage

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -X "Access Denied"
```

Responses matching the specified pattern are excluded from the results.

### 3.2 Filtering Multiple Patterns

You can provide multiple regex patterns:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -X "Access Denied" \
  -X "Page Not Found"
```

This filters responses matching either pattern.

### 3.3 Using the Long Option

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --filter-regex "Access Denied"
```

The long option performs the same filtering operation as `-X`.

---

## 4. Practical Regex Filtering Examples

### Example 1: Generic Error Message

Suppose the application returns:

```html
<h1>Page Not Found</h1>
```

Use:

```bash
-X "Page Not Found"
```

### Example 2: Multiple Error Messages

Suppose responses contain either:

```text
Access Denied
```

or:

```text
Resource Unavailable
```

Use:

```bash
-X "Access Denied|Resource Unavailable"
```

### Example 3: Error Messages With Variable Numbers

Suppose the application returns:

```text
Error 100
Error 200
Error 300
```

Use:

```bash
-X "Error \d+"
```

The pattern matches the word `Error` followed by one or more digits.

### Example 4: Case Sensitivity

Consider:

```text
Access Denied
access denied
ACCESS DENIED
```

Do not assume that a pattern matches every capitalization variant.

You can use an inline case-insensitive flag:

```bash
-X "(?i)access denied"
```

This makes the regex case-insensitive.

### Example 5: Anchored Matching

Consider:

```text
Page Not Found
```

To match a response body consisting of exactly that text, you could use:

```bash
-X "^Page Not Found$"
```

However, anchoring depends on the actual response content. HTML tags, whitespace, and newlines can affect matching.

Start with simple patterns and test them against actual responses.

---

## 5. Regex Filtering: Important Considerations

### 5.1 Regex Is Not a Wordlist

A wordlist generates candidate paths.

Regex filtering examines response content.

| Feature | Purpose |
|---|---|
| Wordlist | Generates paths to request |
| `-x` | Adds file-extension candidates |
| `-X` | Filters responses using regex |
| `-S` | Filters responses by size |
| `-W` | Filters responses by word count |
| `-N` | Filters responses by line count |

### 5.2 Avoid Overly Broad Patterns

Consider:

```bash
-X "error"
```

This may exclude useful pages that contain the word `error` as part of legitimate content.

A more specific pattern is often preferable:

```bash
-X "404 - Page Not Found"
```

### 5.3 Inspect Before Filtering

Before applying regex filters:

1. Run an initial scan.
2. Inspect interesting responses.
3. Identify repetitive text.
4. Create a specific regex pattern.
5. Run the scan again.
6. Compare the results.

Regex filtering should be based on observed response content, not guesses.

---

## 6. Similar Response Filtering

Regex filtering is useful when you know what text to search for.

But what happens when multiple responses are similar without containing an exact matching phrase?

Feroxbuster provides:

```text
--filter-similar-to
```

This option filters pages that are similar to a supplied reference page.

### 6.1 Basic Usage

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --filter-similar-to http://127.0.0.1:8000/not-found
```

Feroxbuster uses the supplied page as a reference and filters responses considered similar to it.

### 6.2 Why Is This Useful?

Imagine that the application returns a generic page for nonexistent paths:

```text
/random-one
/random-two
/random-three
```

All three responses may contain slightly different dynamic values, timestamps, or identifiers.

An exact regex pattern may not be sufficient.

A reference-page similarity filter can help identify responses that resemble the known unwanted page.

### 6.3 Choosing a Reference Page

The reference page should represent an unwanted response.

For example:

```text
http://127.0.0.1:8000/not-found
```

Before using it:

1. Request the URL manually.
2. Confirm that it returns the unwanted page.
3. Check whether its content represents the generic response pattern.
4. Use it as the similarity reference.

Do not use a legitimate application page as the reference unless you intentionally want to filter responses resembling it.

---

## 7. Regex vs. Similarity Filtering

These features solve related but different problems.

| Feature | Regex Filtering | Similarity Filtering |
|---|---|---|
| Option | `-X` | `--filter-similar-to` |
| Input | Regex pattern | Reference URL |
| Matching basis | Pattern matching | Response similarity |
| Best use | Known text or patterns | Similar generic pages |
| Requires a reference page | No | Yes |

### When Should You Use Regex?

Use regex when:

- You know the unwanted message.
- The response contains a predictable phrase.
- You want to filter specific text patterns.
- The unwanted content can be described with a regex.

### When Should You Use Similarity Filtering?

Use similarity filtering when:

- The application returns generic pages.
- Response content changes slightly between requests.
- Exact text matching is unreliable.
- You have a known unwanted reference page.

You can also use these approaches independently and compare their results.

---

## 8. Local Lab: Regex Filtering

In this lab, you will create a local HTTP server that returns different messages.

### Step 1: Create the Lab Directory

```bash
mkdir -p ~/feroxbuster-labs/regex-filtering
cd ~/feroxbuster-labs/regex-filtering
```

### Step 2: Create the Python Server

Create `server.py`:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer

class Handler(BaseHTTPRequestHandler):

    def do_GET(self):

        routes = {
            "/admin": (200, "<h1>Access Denied</h1>"),
            "/backup": (200, "<h1>Access Denied</h1>"),
            "/config": (200, "<h1>Access Denied</h1>"),
            "/login": (200, "<h1>Welcome to Login</h1>"),
            "/dashboard": (200, "<h1>Dashboard</h1>"),
            "/error": (200, "<h1>Error 500</h1>")
        }

        status, content = routes.get(
            self.path,
            (404, "<h1>Page Not Found</h1>")
        )

        body = content.encode()

        self.send_response(status)
        self.send_header("Content-Type", "text/html")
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

### Step 4: Create a Wordlist

In another terminal:

```bash
cd ~/feroxbuster-labs/regex-filtering
```

Create `wordlist.txt`:

```text
admin
backup
config
login
dashboard
error
missing
random
```

### Step 5: Run Without Regex Filtering

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -n
```

Observe the results.

### Step 6: Filter Access Denied Responses

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -X "Access Denied" \
  -n
```

The responses from `/admin`, `/backup`, and `/config` should be filtered out.

### Step 7: Filter Error Messages

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -X "Error \d+" \
  -n
```

Observe what happens to `/error`.

### Step 8: Filter Multiple Patterns

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -X "Access Denied" \
  -X "Page Not Found" \
  -n
```

Compare the results with the original scan.

### Lab Questions

1. Which endpoints contained `Access Denied`?
2. Which endpoint matched `Error \d+`?
3. Why did `/login` remain visible?
4. What is the difference between filtering by exact text and filtering by regex?
5. What could happen if your regex pattern is too broad?

---

## 9. Local Lab: Similar Response Filtering

This lab demonstrates how to use a known unwanted page as a similarity reference.

### Step 1: Use the Existing Local Server

Keep the server from the previous lab running.

### Step 2: Verify the Reference Page

Open:

```text
http://127.0.0.1:8000/missing
```

The page should return:

```html
<h1>Page Not Found</h1>
```

This is our reference page.

### Step 3: Run Similarity Filtering

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --filter-similar-to http://127.0.0.1:8000/missing \
  -n
```

Feroxbuster will use the reference response to filter similar pages.

### Step 4: Compare Results

Compare:

- The original scan.
- The regex-filtered scan.
- The similarity-filtered scan.

Record which endpoints remain visible.

### Important Lab Note

The local server returns identical content for several paths, so similarity filtering may remove more results than expected.

This is intentional: the lab demonstrates why reference-page selection matters.

Similarity filtering is not a guarantee that every false positive will disappear or that every legitimate result will remain.

---

## 10. Common Mistakes

### Mistake 1: Using Regex Without Understanding It

Incorrect:

```bash
-X ".*"
```

This broad pattern can match almost any response content and may filter out far more results than intended.

Better approach:

Use a specific pattern based on observed response content.

### Mistake 2: Forgetting Shell Quoting

Patterns containing spaces or special characters should generally be quoted.

Example:

```bash
-X "Access Denied"
```

### Mistake 3: Choosing the Wrong Similarity Reference

If the reference page is a legitimate dashboard, pages resembling that dashboard may be filtered out.

Use a known unwanted response instead.

### Mistake 4: Assuming Similarity Means Identical

Two responses can be similar without being identical.

A similarity filter is not an exact-content comparison.

### Mistake 5: Filtering Before Understanding the Target

Do not immediately apply regex or similarity filtering.

First inspect the baseline results and identify the unwanted response pattern.

---

## 11. Best Practices

1. Inspect response bodies before creating regex patterns.
2. Prefer specific patterns over broad expressions.
3. Quote regex arguments in shell commands.
4. Test regex patterns against known responses.
5. Use an unwanted response as the similarity reference.
6. Validate the results after filtering.
7. Compare filtered results with an unfiltered baseline.
8. Do not assume similarity filtering eliminates every false positive.
9. Avoid filtering potentially important application responses.
10. Use these techniques only within authorized testing scope.

---

## 12. Knowledge Check

**Question 1:** Which option enables regex-based response filtering?

A. `-S`

B. `-X`

C. `-N`

D. `-d`

**Question 2:** What does this command do?

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -X "Access Denied"
```

A. Searches for directories named Access Denied.

B. Filters responses matching the pattern.

C. Changes the HTTP method.

D. Enables recursive scanning.

**Question 3:** What does `\d+` represent in a regex?

A. One or more digits.

B. One or more letters.

C. A directory separator.

D. An HTTP status code.

**Question 4:** Which option filters responses similar to a reference page?

A. `--filter-size`

B. `--filter-words`

C. `--filter-similar-to`

D. `--dont-scan`

**Question 5:** What should you use as the similarity reference?

A. Any random URL.

B. A known unwanted response.

C. A legitimate dashboard.

D. A URL from an unrelated domain.

**Question 6:** Are regex filtering and similarity filtering identical?

A. Yes.

B. No.

---

## 13. Essential Commands

| Command | Description |
|---|---|
| `-X "Access Denied"` | Filter responses matching a regex |
| `--filter-regex "pattern"` | Long form of regex filtering |
| `-X "Error \d+"` | Filter responses containing an error followed by digits |
| `-X "error\|denied"` | Match either alternative |
| `-X "(?i)access denied"` | Case-insensitive matching |
| `--filter-similar-to URL` | Filter pages similar to a reference page |

### Reference Command: Regex

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -X "Access Denied" \
  -X "Page Not Found" \
  -t 20 \
  -o regex-results.txt
```

### Reference Command: Similarity

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --filter-similar-to http://127.0.0.1:8000/missing \
  -t 20 \
  -o similarity-results.txt
```

---

## 14. Lesson Summary

In this lesson, you learned:

- What regular expressions are.
- How to use basic regex syntax.
- How to filter responses using `-X`.
- How to match multiple patterns.
- How to use case-insensitive matching.
- How to use `--filter-similar-to`.
- The difference between regex and similarity filtering.
- How to test both techniques in a local environment.

The key lesson:

**Regex filtering identifies known patterns. Similarity filtering helps remove responses that resemble a known unwanted page.**

---

## 15. Next Lesson

**Lesson 16 — Wildcard Responses and Automatic Filtering**

In the next lesson, you will learn how Feroxbuster identifies wildcard responses, why wildcard behavior creates false positives, and how automatic filtering works.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
