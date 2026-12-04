
# Lab 15 — Wildcard Response Handling

## 1. Lab Overview

Some web applications return a response even when a requested resource does not exist.

For example, an application may return the same homepage, custom error page, or generic response for every unknown URL.

This behavior is commonly associated with wildcard responses and soft 404 pages.

During content discovery, wildcard responses can create false positives because Feroxbuster may report paths that do not represent real resources.

Feroxbuster includes automatic filtering to help identify and handle wildcard responses.

In this lab, you will learn how to recognize wildcard behavior, investigate unexpected results, and control automatic filtering.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand wildcard responses.
- Explain the difference between a normal 404 and a soft 404.
- Identify applications that return similar responses for nonexistent paths.
- Understand Feroxbuster's automatic wildcard filtering.
- Use `--dont-filter` to disable automatic filtering.
- Investigate false positives during content discovery.
- Validate discovered paths manually.

---

## 2. Lab Environment

You will use two local test environments:

1. The existing static website on port `8000`.
2. A controlled wildcard-response server on port `8001`.

### 2.1 Start the Existing Website

Open a terminal:

```bash
cd ~/feroxbuster-lab/public

python3 -m http.server 8000 --bind 127.0.0.1
```

Keep this terminal running.

### 2.2 Create a Wildcard Test Server

Open another terminal.

Create a separate directory:

```bash
mkdir -p ~/feroxbuster-lab/wildcard
cd ~/feroxbuster-lab/wildcard
```

Create a Python server:

```bash
nano wildcard_server.py
```

Add the following code:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer


class WildcardHandler(BaseHTTPRequestHandler):

    def do_GET(self):
        body = b"""
        <!DOCTYPE html>
        <html>
        <head>
            <title>Example Application</title>
        </head>
        <body>
            <h1>Welcome to Example Application</h1>
            <p>The requested resource is unavailable.</p>
        </body>
        </html>
        """

        self.send_response(200)
        self.send_header("Content-Type", "text/html")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()

        self.wfile.write(body)

    def log_message(self, format, *args):
        pass


server = HTTPServer(("127.0.0.1", 8001), WildcardHandler)

print("Wildcard test server running at http://127.0.0.1:8001")

server.serve_forever()
```

Save the file.

Start the server:

```bash
python3 wildcard_server.py
```

This server intentionally returns the same HTTP response for every requested path.

It is designed to simulate wildcard behavior in a controlled environment.

### 2.3 Configure the Targets

In another terminal:

```bash
STATIC_TARGET="http://127.0.0.1:8000"
WILDCARD_TARGET="http://127.0.0.1:8001"
```

Set the wordlist:

```bash
WORDLIST="$HOME/feroxbuster-lab/wordlists/extended-directories.txt"
```

Create the results directory:

```bash
mkdir -p ~/feroxbuster-lab/results
```

---

## 3. Understanding Wildcard Responses

A wildcard response occurs when an application responds to different requested paths using the same or a similar response.

Consider these requests:

```text
http://example.local/random-one
http://example.local/random-two
http://example.local/does-not-exist
```

A typical application might return:

```text
/random-one  -> 404 Not Found
/random-two  -> 404 Not Found
/does-not-exist -> 404 Not Found
```

However, a wildcard-configured application might return:

```text
/random-one  -> 200 OK
/random-two  -> 200 OK
/does-not-exist -> 200 OK
```

The application may return the same page regardless of whether the requested resource exists.

### Why Is This a Problem?

Imagine Feroxbuster discovers:

```text
/admin
/dashboard
/backup
/private
/config
```

If all these paths return the same generic response, they may not represent actual resources.

This can produce misleading enumeration results.

### Key Concept

A successful HTTP response does not automatically mean that a valid resource exists.

You must investigate the response content and behavior.

---

## 4. Normal 404 vs. Soft 404

A normal 404 response uses the HTTP status code `404` to indicate that the requested resource was not found.

A soft 404 occurs when an application displays an error or not-found page but returns another status code, commonly `200 OK`.

### Comparison

| Behavior | HTTP Status | Response |
|---|---:|---|
| Normal 404 | 404 | Resource not found |
| Soft 404 | 200 | Not-found page |
| Wildcard response | Often 200 | Similar response for multiple unknown paths |

### Example: Normal 404

```bash
curl -i "$STATIC_TARGET/does-not-exist"
```

The Python static server should return an HTTP 404 response.

### Example: Wildcard Response

```bash
curl -i "$WILDCARD_TARGET/does-not-exist"
```

The wildcard server returns HTTP 200 with its generic page.

Try another path:

```bash
curl -i "$WILDCARD_TARGET/random-directory"
```

The response should have the same status and content as the previous request.

### Analysis

Compare:

- HTTP status codes.
- Response body content.
- Response sizes.
- Page titles.
- Differences between requested paths.

---

## 5. Detect Wildcard Behavior Manually

Before running Feroxbuster, test several nonexistent paths.

### Request 1

```bash
curl -s "$WILDCARD_TARGET/random-one"
```

### Request 2

```bash
curl -s "$WILDCARD_TARGET/random-two"
```

### Request 3

```bash
curl -s "$WILDCARD_TARGET/does-not-exist"
```

All three responses should contain the same HTML.

### Compare Response Sizes

```bash
curl -s "$WILDCARD_TARGET/random-one" | wc -c
```

```bash
curl -s "$WILDCARD_TARGET/random-two" | wc -c
```

```bash
curl -s "$WILDCARD_TARGET/does-not-exist" | wc -c
```

The response sizes should be identical because the server returns the same body.

### Compare Response Hashes

```bash
curl -s "$WILDCARD_TARGET/random-one" | sha256sum
```

```bash
curl -s "$WILDCARD_TARGET/random-two" | sha256sum
```

```bash
curl -s "$WILDCARD_TARGET/does-not-exist" | sha256sum
```

The hashes should match.

### Important

Matching hashes indicate identical response bodies for these requests.

In real applications, responses may contain dynamic values such as timestamps, request IDs, or session information. Therefore, identical hashes are not required to identify similar response behavior.

---

## 6. Run Feroxbuster Against the Wildcard Server

Start with a normal scan:

```bash
feroxbuster -u "$WILDCARD_TARGET" \
  -w "$WORDLIST"
```

Observe the results and terminal output.

Feroxbuster attempts to identify wildcard behavior automatically.

Depending on the detected response behavior, it may filter responses that appear to be wildcard responses.

### Questions

- Did Feroxbuster identify wildcard behavior?
- Did it report a wildcard warning?
- Were responses filtered?
- Did the output differ from your expectations?

### Important

Automatic wildcard detection is heuristic.

Its behavior depends on the target's responses and the current scan configuration. Do not assume every wildcard application will be detected perfectly.

---

## 7. Disable Automatic Wildcard Filtering

Feroxbuster provides the following option:

```text
--dont-filter
```

This disables automatic wildcard response filtering.

Run:

```bash
feroxbuster -u "$WILDCARD_TARGET" \
  -w "$WORDLIST" \
  --dont-filter
```

Observe the output.

Because the test server returns the same response for every path, the scan may report many paths that are not actual resources.

### Compare the Results

| Configuration | Purpose |
|---|---|
| Default behavior | Allows automatic wildcard filtering |
| `--dont-filter` | Disables automatic wildcard filtering |

### Important Distinction

`--dont-filter` disables automatic wildcard filtering.

It does not disable every manually configured filter.

For example, explicitly configured filters such as `-S`, `-W`, `-N`, and `-X` remain separate filtering mechanisms.

---

## 8. Investigate False Positives

A false positive occurs when a scan reports a result that appears interesting but does not represent a valid resource.

Consider this example:

```text
/admin
/dashboard
/backup
/config
```

All four paths return the same generic application page.

These results should not automatically be treated as valid directories.

### Step 1 — Inspect a Reported Path

```bash
curl -i "$WILDCARD_TARGET/admin"
```

### Step 2 — Inspect Another Path

```bash
curl -i "$WILDCARD_TARGET/dashboard"
```

### Step 3 — Compare the Bodies

```bash
curl -s "$WILDCARD_TARGET/admin" | sha256sum
```

```bash
curl -s "$WILDCARD_TARGET/dashboard" | sha256sum
```

### Step 4 — Inspect the Status Code

```bash
curl -s -o /dev/null -w "%{http_code}\n" \
  "$WILDCARD_TARGET/admin"
```

### Step 5 — Validate the Result

Determine whether the response indicates a real resource or simply the application's generic fallback page.

### Analysis

Document why the reported paths should not automatically be considered valid discoveries.

---

## 9. Compare Static and Wildcard Targets

Now compare both environments.

### Static Website Scan

```bash
feroxbuster -u "$STATIC_TARGET" \
  -w "$WORDLIST" \
  -o ~/feroxbuster-lab/results/static-target.txt
```

### Wildcard Website Scan

```bash
feroxbuster -u "$WILDCARD_TARGET" \
  -w "$WORDLIST" \
  -o ~/feroxbuster-lab/results/wildcard-target.txt
```

### Wildcard Scan Without Automatic Filtering

```bash
feroxbuster -u "$WILDCARD_TARGET" \
  -w "$WORDLIST" \
  --dont-filter \
  -o ~/feroxbuster-lab/results/wildcard-unfiltered.txt
```

Inspect the files:

```bash
cat ~/feroxbuster-lab/results/static-target.txt
```

```bash
cat ~/feroxbuster-lab/results/wildcard-target.txt
```

```bash
cat ~/feroxbuster-lab/results/wildcard-unfiltered.txt
```

### Comparison Questions

1. Which target returned meaningful discoveries?
2. Which target returned generic responses?
3. Did automatic filtering change the results?
4. What happened when `--dont-filter` was used?
5. Why is manual validation important?

---

## 10. Understanding Automatic Filtering Limitations

Automatic wildcard filtering is useful, but it should not be treated as a perfect detection mechanism.

### 10.1 Dynamic Responses

An application may include dynamic content:

```text
Request ID: 12345
```

```text
Request ID: 67890
```

The responses are different even though the application is returning the same generic page.

### 10.2 Similar but Not Identical Responses

Two responses may have slightly different content while still representing the same fallback page.

### 10.3 Valid Resources with Similar Content

Some legitimate resources may intentionally share a common template.

Filtering based on similarity can hide meaningful results if used without investigation.

### 10.4 Incorrect Assumptions

A `200 OK` response does not guarantee that the requested resource exists.

Likewise, a `404` response should not always be interpreted without inspecting the application behavior.

### 10.5 Manual Verification

When results look suspicious:

1. Request the path manually.
2. Inspect the HTTP status.
3. Inspect the response body.
4. Compare it with a known nonexistent path.
5. Investigate whether the application uses a fallback route.

---

## 11. Practical Tasks

Complete these exercises independently.

### Task 1 — Identify Normal 404 Behavior

Request a nonexistent path from the static website.

Record:

- HTTP status.
- Response body.
- Response size.

### Task 2 — Identify Wildcard Behavior

Request at least three random paths from the wildcard server.

Determine whether the responses are identical.

### Task 3 — Compare Response Hashes

Use `sha256sum` to compare the response bodies.

Explain what identical hashes indicate.

### Task 4 — Run a Default Scan

Run Feroxbuster against the wildcard server without additional filtering options.

Record the output and any wildcard-related messages.

### Task 5 — Disable Automatic Filtering

Run the same scan with:

```bash
--dont-filter
```

Compare the results.

### Task 6 — Investigate a False Positive

Choose one reported path.

Manually inspect its response and explain why it may not represent a valid resource.

### Task 7 — Compare Both Targets

Run the same wordlist against:

- The static website.
- The wildcard website.

Document the differences.

### Task 8 — Write a Short Assessment

Prepare a report containing:

- Target URLs.
- Wordlist used.
- HTTP response observations.
- Wildcard detection results.
- Results with default filtering.
- Results with `--dont-filter`.
- Identified false positives.
- Manual verification findings.

---

## 12. Knowledge Check

Answer these questions before continuing.

1. What is a wildcard response?
2. What is the difference between a normal 404 and a soft 404?
3. Why can wildcard responses create false positives?
4. Does HTTP 200 guarantee that a resource exists?
5. How can you compare two response bodies?
6. What does Feroxbuster's automatic wildcard filtering attempt to accomplish?
7. What does `--dont-filter` do?
8. Does `--dont-filter` disable manually configured response filters?
9. Why might dynamic content make wildcard detection more difficult?
10. Can legitimate resources have similar response bodies?
11. Why should suspicious discoveries be manually verified?
12. Why is automatic filtering not a substitute for understanding application behavior?

---

## 13. Lab Completion Criteria

This lab is complete when:

- You understand wildcard response behavior.
- You can distinguish normal 404 responses from soft 404 responses.
- You have created and tested a controlled wildcard server.
- You have compared multiple HTTP responses.
- You have used Feroxbuster's automatic wildcard filtering.
- You have tested `--dont-filter`.
- You understand how false positives occur.
- You can manually validate suspicious discoveries.
- You can explain the limitations of automatic wildcard detection.

---

## 14. Next Lab

**Lab 16 — Combined Filtering**

You will combine the filtering techniques learned throughout Part 03.

Topics include:

- Status code filtering.
- Response size filtering.
- Word and line filtering.
- Regex filtering.
- Wildcard response handling.
- Building a complete filtering configuration.
- Investigating false negatives.
- Creating a repeatable filtering workflow.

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
