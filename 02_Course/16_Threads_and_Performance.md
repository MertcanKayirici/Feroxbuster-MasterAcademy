
# 16. Wildcard Responses and Automatic Filtering

## 1. Introduction

During web content discovery, not every HTTP response represents a real resource.

Some web applications return the same response for almost every requested URL, including paths that do not exist.

For example:

```text
GET /admin       -> 200 OK
GET /backup      -> 200 OK
GET /random      -> 200 OK
GET /not-found   -> 200 OK
GET /anything    -> 200 OK
```

At first glance, these results may look like valid discoveries.

However, the server might be returning a generic page for every request.

This behavior is commonly associated with wildcard responses.

Feroxbuster includes automatic wildcard-response filtering to reduce this type of noise.

In this lesson, you will learn:

- What wildcard responses are.
- Why wildcard behavior creates false positives.
- How Feroxbuster detects wildcard responses.
- How automatic filtering works.
- How to use `-D` and `--dont-filter`.
- How to investigate wildcard behavior manually.
- How to test wildcard filtering in a local environment.

> **Important:** Perform these exercises only against your own systems or explicitly authorized environments.

---

## 2. Understanding Wildcard Responses

A wildcard response occurs when an application responds to arbitrary or nonexistent paths with a similar response.

Consider this example:

```text
http://127.0.0.1:8000/admin
http://127.0.0.1:8000/backup
http://127.0.0.1:8000/random
http://127.0.0.1:8000/does-not-exist
```

The server responds to every request with:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

And returns:

```html
<html>
    <body>
        <h1>Welcome to our website</h1>
        <p>Page requested successfully.</p>
    </body>
</html>
```

The requested paths are different, but the returned content is identical.

This can cause a content discovery tool to report many misleading results.

### 2.1 Normal Response vs. Wildcard Response

**Normal behavior:**

```text
/admin       -> 200 OK
/backup      -> 404 Not Found
/random      -> 404 Not Found
```

**Wildcard behavior:**

```text
/admin       -> 200 OK
/backup      -> 200 OK
/random      -> 200 OK
```

The second example requires additional investigation because the status code alone cannot distinguish valid resources from generic responses.

### 2.2 Why Does This Happen?

Possible reasons include:

- Custom error-page handling.
- Single-page application routing.
- URL rewriting.
- Reverse proxy configuration.
- Framework-level fallback routes.
- Applications that intentionally return the same response for unknown paths.

Wildcard behavior is not necessarily a vulnerability.

It is primarily a challenge for accurate content discovery.

---

## 3. Why Wildcard Responses Create False Positives

Imagine using this wordlist:

```text
admin
login
backup
config
dashboard
secret
```

The server returns:

```text
200 /admin
200 /login
200 /backup
200 /config
200 /dashboard
200 /secret
```

A scanner may report every path as discovered.

But what if every response contains the same generic landing page?

Then the results are not reliable evidence that those resources exist.

### Example

| Requested Path | Status | Response |
|---|---:|---|
| `/admin` | 200 | Generic landing page |
| `/login` | 200 | Generic landing page |
| `/backup` | 200 | Generic landing page |
| `/random` | 200 | Generic landing page |

The problem is not the HTTP status code.

The problem is that the response does not meaningfully differ based on the requested resource.

---

## 4. How Feroxbuster Handles Wildcard Responses

Feroxbuster includes automatic wildcard-response filtering.

When scanning, it examines responses to help identify patterns associated with nonexistent resources.

The detection process can identify response characteristics such as:

- HTTP status code.
- Response content length.
- Word count.
- Line count.
- Response similarity.

When a wildcard-like pattern is detected, Feroxbuster can add filters to reduce repetitive results.

This is different from manually configuring a filter such as:

```bash
-S 512
```

or:

```bash
-C 404
```

With automatic filtering, Feroxbuster attempts to identify the unwanted response pattern itself.

### 4.1 Simplified Detection Workflow

```text
Start scan
    |
    v
Request candidate URLs
    |
    v
Analyze responses
    |
    v
Identify wildcard-like behavior
    |
    v
Create response filters
    |
    v
Filter matching responses
    |
    v
Display remaining results
```

This is a conceptual overview of the process, not a complete description of the internal implementation.

### 4.2 Automatic Filtering Is Not Perfect

Wildcard detection can produce false positives or false negatives.

For example:

- A legitimate page may resemble a generic error page.
- A wildcard page may contain dynamic content.
- Different endpoints may return similar responses.
- The application's behavior may change during a scan.

Therefore, automatic filtering should assist analysis, not replace manual validation.

---

## 5. The -D Option: Disable Automatic Filtering

Feroxbuster provides:

```text
-D
```

or:

```text
--dont-filter
```

This option disables automatic wildcard-response filtering.

### 5.1 Basic Usage

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -D
```

With this option, Feroxbuster does not automatically filter wildcard responses.

### 5.2 When Should You Use It?

Use `-D` when:

- You want to inspect all responses.
- You suspect automatic filtering is hiding useful results.
- You are troubleshooting unexpected scan output.
- You want to compare filtered and unfiltered behavior.

### 5.3 Important Difference

`-D` disables automatic wildcard filtering.

It does not disable manually configured filters.

For example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -D \
  -C 404
```

Automatic wildcard filtering is disabled, but the manually configured `404` filter remains active.

---

## 6. Automatic Filtering vs. Manual Filtering

Feroxbuster supports several different filtering mechanisms.

| Mechanism | Purpose |
|---|---|
| Automatic wildcard filtering | Detect and suppress wildcard-like responses |
| `-C` | Exclude selected HTTP status codes |
| `-S` | Exclude selected response sizes |
| `-W` | Exclude selected word counts |
| `-N` | Exclude selected line counts |
| `-X` | Exclude responses matching regex patterns |
| `--filter-similar-to` | Exclude responses similar to a reference page |
| `-D` | Disable automatic wildcard filtering |

These mechanisms should not be confused.

### Example: Automatic Filtering

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt
```

Feroxbuster can automatically detect wildcard-like response patterns.

### Example: Manual Filtering

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -S 512
```

You explicitly instruct Feroxbuster to filter responses with a size of 512 bytes.

### Example: Disable Automatic Filtering

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -D
```

You instruct Feroxbuster not to automatically filter wildcard responses.

---

## 7. How to Investigate Wildcard Behavior Manually

Do not blindly trust either the presence or absence of results.

You can investigate wildcard behavior yourself.

### Step 1: Request a Known Path

```bash
curl -i http://127.0.0.1:8000/
```

Observe:

- HTTP status code.
- Response headers.
- Response body.

### Step 2: Request a Nonexistent Path

```bash
curl -i http://127.0.0.1:8000/this-path-should-not-exist
```

Compare the response with the previous request.

### Step 3: Request Another Random Path

```bash
curl -i http://127.0.0.1:8000/random-test-12345
```

Check whether the server returns the same content.

### Step 4: Compare Response Sizes

```bash
curl -s http://127.0.0.1:8000/random-test-12345 | wc -c
```

Repeat the command with another nonexistent path.

### Step 5: Compare Response Bodies

```bash
curl -s http://127.0.0.1:8000/random-test-12345
```

If multiple nonexistent paths return the same generic response, the application may exhibit wildcard behavior.

### Step 6: Run Feroxbuster With Automatic Filtering Disabled

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -D
```

Compare the output with the default scan.

---

## 8. Local Lab: Creating a Wildcard Application

In this lab, you will build a small Python HTTP server that returns the same page for every path.

### Step 1: Create the Lab Directory

```bash
mkdir -p ~/feroxbuster-labs/wildcard
cd ~/feroxbuster-labs/wildcard
```

### Step 2: Create the Python Server

Create `server.py`:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer

class Handler(BaseHTTPRequestHandler):

    def do_GET(self):

        body = """
        <html>
            <head>
                <title>Generic Application Page</title>
            </head>
            <body>
                <h1>Welcome</h1>
                <p>This is a generic response.</p>
            </body>
        </html>
        """

        response = body.encode()

        self.send_response(200)
        self.send_header("Content-Type", "text/html")
        self.send_header("Content-Length", str(len(response)))
        self.end_headers()

        self.wfile.write(response)

    def log_message(self, format, *args):
        pass


server = HTTPServer(("127.0.0.1", 8000), Handler)

print("Wildcard server running at http://127.0.0.1:8000")

server.serve_forever()
```

### Step 3: Start the Server

```bash
python3 server.py
```

Keep the server running.

### Step 4: Verify Wildcard Behavior

Open another terminal.

Test multiple paths:

```bash
curl -i http://127.0.0.1:8000/admin
curl -i http://127.0.0.1:8000/backup
curl -i http://127.0.0.1:8000/random
```

Observe the responses.

All three paths should return the same generic page with `200 OK`.

### Step 5: Create a Wordlist

Create `wordlist.txt`:

```text
admin
login
backup
config
dashboard
secret
random
```

### Step 6: Run the Default Scan

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -n
```

Observe how Feroxbuster handles the wildcard-like responses.

Depending on the version and detection behavior, it may identify and filter the repeated response pattern.

### Step 7: Disable Automatic Filtering

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -D \
  -n
```

Compare the output.

With automatic wildcard filtering disabled, the repeated responses should no longer be suppressed by that automatic mechanism.

### Step 8: Analyze the Results

Create a comparison:

| Scan | Automatic Wildcard Filtering |
|---|---|
| Default scan | Enabled |
| Scan with `-D` | Disabled |

Answer these questions:

1. Did Feroxbuster identify wildcard behavior?
2. Did the default scan display fewer results?
3. What changed after adding `-D`?
4. Why are all the paths potentially misleading?
5. Why should you manually inspect the responses?

---

## 9. Common Mistakes

### Mistake 1: Assuming Every 200 Response Is Valid

A `200 OK` response does not guarantee that the requested resource exists.

Always inspect the response body.

### Mistake 2: Disabling Automatic Filtering Without a Reason

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -D
```

This can produce large amounts of repetitive output.

Use it when you have a specific reason to inspect unfiltered responses.

### Mistake 3: Confusing Wildcard Filtering With Manual Filtering

`-D` disables automatic wildcard filtering.

It does not disable `-C`, `-S`, `-W`, `-N`, or `-X`.

### Mistake 4: Assuming Automatic Detection Is Perfect

Some applications generate dynamic responses or have unusual routing behavior.

Automatic filtering may not identify every wildcard response.

### Mistake 5: Treating Wildcard Behavior as a Vulnerability

Wildcard responses are not necessarily security vulnerabilities.

They are often application or server configuration behaviors that affect discovery accuracy.

---

## 10. Best Practices

1. Start with the default automatic filtering behavior.
2. Investigate unusual response patterns.
3. Compare known valid and nonexistent paths.
4. Inspect response bodies, not only status codes.
5. Use `-D` when troubleshooting automatic filtering.
6. Compare default and unfiltered results.
7. Validate interesting endpoints manually.
8. Avoid assuming that every `200` response represents a real resource.
9. Preserve baseline scan output.
10. Keep testing within authorized scope.

---

## 11. Knowledge Check

**Question 1:** What is a wildcard response?

A. A response that only contains JavaScript.

B. A similar response returned for arbitrary or nonexistent paths.

C. A response containing a redirect.

D. A response with a 500 status code.

**Question 2:** Which option disables automatic wildcard filtering?

A. `-n`

B. `-D`

C. `-S`

D. `-x`

**Question 3:** What does `-D` disable?

A. All HTTP requests.

B. Manual status-code filtering.

C. Automatic wildcard-response filtering.

D. Recursive scanning.

**Question 4:** Does `200 OK` always prove that a resource exists?

A. Yes.

B. No.

**Question 5:** What should you compare when investigating wildcard behavior?

A. Only the URL length.

B. Response status, headers, body, and measurements.

C. Only the server's IP address.

D. Only the HTTP method.

**Question 6:** Are wildcard responses necessarily vulnerabilities?

A. Yes.

B. No.

---

## 12. Essential Commands

| Command | Description |
|---|---|
| `feroxbuster -u URL -w WORDLIST` | Run with default behavior |
| `-D` | Disable automatic wildcard filtering |
| `--dont-filter` | Long form of `-D` |
| `curl -i URL` | Inspect response headers and body |
| `curl -s URL` | Retrieve response body |
| `curl -s URL \| wc -c` | Measure response body size |

### Reference Command: Default Filtering

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -t 20 \
  -o wildcard-default.txt
```

### Reference Command: Disable Automatic Filtering

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -D \
  -t 20 \
  -o wildcard-unfiltered.txt
```

---

## 13. Lesson Summary

In this lesson, you learned:

- What wildcard responses are.
- Why wildcard behavior creates false positives.
- How Feroxbuster automatically identifies wildcard-like patterns.
- How automatic filtering reduces repetitive results.
- How to use `-D` and `--dont-filter`.
- How to investigate wildcard behavior with curl.
- How to compare filtered and unfiltered scans.

The key lesson:

**A response is not a discovery simply because the server returned HTTP 200. Understand the response before trusting the result.**

---

## 14. Next Lesson

**Lesson 17 — Redirect Handling and URL Normalization**

In the next lesson, you will learn how Feroxbuster handles HTTP redirects, how to follow them, and how redirects affect content discovery.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
