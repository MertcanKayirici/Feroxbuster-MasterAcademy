
# 13. Status Code Filtering

## 1. Introduction

When performing web content discovery, Feroxbuster sends HTTP requests and receives responses from the target server.

Each HTTP response contains a status code that provides information about how the server handled the request.

For example:

```text
200 OK
301 Moved Permanently
302 Found
403 Forbidden
404 Not Found
500 Internal Server Error
```

During a scan, you may receive hundreds or thousands of responses.

Not all responses are equally useful.

Feroxbuster provides status-code filtering options that help you control which responses appear in the scan output.

In this lesson, you will learn:

- What HTTP status codes represent.
- How Feroxbuster handles status codes.
- How to use `-C` and `--filter-status`.
- How to use `-s` and `--status-codes`.
- The difference between allow-lists and deny-lists.
- How to combine status-code filtering with other response filters.

> **Important:** Filtering changes which results are displayed. It does not mean the underlying HTTP requests were never sent.

---

## 2. Understanding HTTP Status Codes

HTTP status codes are grouped into five categories.

| Range | Category | Description |
|---|---|---|
| 1xx | Informational | Request processing information |
| 2xx | Success | Request was successfully handled |
| 3xx | Redirection | Additional action or redirection |
| 4xx | Client Error | Request could not be fulfilled |
| 5xx | Server Error | Server encountered an error |

### 2.1 Common Status Codes

| Code | Name | Meaning |
|---|---|---|
| 200 | OK | Resource was successfully returned |
| 201 | Created | Resource was created |
| 204 | No Content | Request succeeded without a response body |
| 301 | Moved Permanently | Permanent redirection |
| 302 | Found | Temporary redirection |
| 307 | Temporary Redirect | Temporary redirection preserving the method |
| 308 | Permanent Redirect | Permanent redirection preserving the method |
| 400 | Bad Request | Invalid request |
| 401 | Unauthorized | Authentication is required or failed |
| 403 | Forbidden | Access is refused |
| 404 | Not Found | Resource was not found |
| 405 | Method Not Allowed | HTTP method is not supported |
| 429 | Too Many Requests | Rate limit was exceeded |
| 500 | Internal Server Error | Server-side error |
| 502 | Bad Gateway | Invalid response from an upstream server |
| 503 | Service Unavailable | Service is temporarily unavailable |

### 2.2 Why Status Codes Matter

Imagine a scan produces:

```text
200      /index.html
200      /login
301      /admin
403      /backup
404      /random
404      /nothing
500      /debug
```

These responses provide different kinds of information.

- `200`: The server returned a successful response.
- `301`: The requested path redirects somewhere else.
- `403`: The server refused access.
- `404`: The requested resource was not found.
- `500`: The server encountered an internal error.

A `403` response may still indicate an interesting resource.

A `404` response may also be misleading if the application uses custom error handling.

Never assume that only `200` responses are worth investigating.

---

## 3. Status Code Filtering in Feroxbuster

Feroxbuster provides two primary status-code options:

| Option | Behavior |
|---|---|
| `-C` / `--filter-status` | Excludes specified status codes |
| `-s` / `--status-codes` | Includes only specified status codes |

These options use two different filtering approaches.

- `-C` uses a deny-list.
- `-s` uses an allow-list.

They are mutually exclusive in current Feroxbuster versions.

---

## 4. Deny-List Filtering: -C

A deny-list specifies which status codes should be excluded from the displayed results.

### 4.1 Basic Usage

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -C 404
```

This excludes responses with status code `404`.

Other status codes can still appear.

### 4.2 Filtering Multiple Status Codes

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -C 404,500
```

This excludes:

- `404 Not Found`
- `500 Internal Server Error`

You can also repeat the option:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -C 404 -C 500
```

### 4.3 When Should You Use Deny-List Filtering?

Use `-C` when:

- You want to hide a specific noisy status code.
- You want to keep most response types visible.
- You already understand the target's response behavior.
- You want to reduce irrelevant output.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -C 404
```

This is useful when ordinary missing-resource responses dominate the output.

---

## 5. Allow-List Filtering: -s

An allow-list specifies which status codes should remain in the displayed results.

All status codes not included in the list are filtered out.

### 5.1 Basic Usage

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -s 200
```

Only responses with status code `200` are included.

### 5.2 Multiple Status Codes

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -s 200,301,302
```

This includes:

- `200 OK`
- `301 Moved Permanently`
- `302 Found`

Another valid form:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -s 200 -s 301 -s 302
```

### 5.3 When Should You Use Allow-List Filtering?

Use `-s` when:

- You want to focus on specific response types.
- You are investigating successful responses.
- You want to analyze redirects separately.
- You need a controlled output set.

**Important:** Do not use an allow-list that is too restrictive during initial discovery. You may hide interesting `401`, `403`, or other responses.

---

## 6. Deny-List vs. Allow-List

Consider these responses:

```text
200 /index
301 /admin
302 /login
403 /backup
404 /random
500 /debug
```

### Deny-List Example

```bash
-C 404
```

Expected visible status codes:

```text
200
301
302
403
500
```

Only `404` is excluded.

### Allow-List Example

```bash
-s 200,403
```

Expected visible status codes:

```text
200
403
```

Everything else is excluded.

### Comparison

| Feature | `-C` | `-s` |
|---|---|---|
| Filtering model | Deny-list | Allow-list |
| Purpose | Exclude selected codes | Include selected codes |
| Unspecified codes | Allowed | Excluded |
| Short option | `-C` | `-s` |
| Long option | `--filter-status` | `--status-codes` |

### Critical Rule

Do not combine these options:

```bash
# Invalid combination
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -C 404 \
  -s 200
```

Current Feroxbuster versions treat them as mutually exclusive.

Choose one filtering strategy per scan.

---

## 7. Status Codes and Discovery Strategy

A status code does not always tell the complete story.

For example, consider:

```text
403 /admin
403 /backup
403 /private
```

These paths may exist, but access is denied.

A `403` response should not automatically be discarded.

Similarly:

```text
301 /dashboard
302 /login
```

Redirects may reveal application structure.

### Recommended Initial Strategy

During initial discovery, avoid aggressive status-code filtering.

Start with:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt
```

Review the response patterns.

Then decide whether a deny-list or allow-list is appropriate.

### Important Distinction

A status code is not proof of:

- File existence.
- Authorization requirements.
- Application vulnerability.
- Successful authentication.
- Server technology.

Always validate interesting results.

---

## 8. Local Lab: Status Code Filtering

In this lab, you will create a local HTTP application that returns different status codes.

### Step 1: Create the Lab Directory

```bash
mkdir -p ~/feroxbuster-labs/status-codes
cd ~/feroxbuster-labs/status-codes
```

### Step 2: Create a Python HTTP Server

Create a file named `server.py`:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer

class Handler(BaseHTTPRequestHandler):

    def do_GET(self):
        routes = {
            "/": (200, "Welcome"),
            "/admin": (403, "Access denied"),
            "/login": (200, "Login page"),
            "/old": (301, ""),
            "/missing": (404, "Not found"),
            "/error": (500, "Internal server error")
        }

        status, content = routes.get(
            self.path,
            (404, "Not found")
        )

        self.send_response(status)

        if status == 301:
            self.send_header("Location", "/login")

        self.send_header("Content-Type", "text/plain")
        self.end_headers()

        if content:
            self.wfile.write(content.encode())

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

Keep this terminal running.

### Step 4: Create a Wordlist

In another terminal:

```bash
cd ~/feroxbuster-labs/status-codes
```

Create `wordlist.txt`:

```text
admin
login
old
missing
error
dashboard
```

### Step 5: Run Without Filtering

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -n
```

Observe the returned status codes.

### Step 6: Use Deny-List Filtering

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -C 404 \
  -n
```

Compare the output.

The `404` responses should no longer appear in the displayed results.

### Step 7: Use Allow-List Filtering

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -s 200,403 \
  -n
```

Only the specified status codes should remain visible.

### Step 8: Compare Results

Record the results:

| Scan | Expected Visible Codes |
|---|---|
| No filter | All returned codes |
| `-C 404` | All except 404 |
| `-s 200,403` | Only 200 and 403 |

### Lab Questions

1. Which paths returned `403`?
2. Which paths returned `301`?
3. What changed when you used `-C 404`?
4. What changed when you used `-s 200,403`?
5. Why might filtering `403` responses be a bad decision during initial discovery?

---

## 9. Common Mistakes

### Mistake 1: Confusing Allow-Lists and Deny-Lists

Incorrect assumption:

```text
-C 404 means only show 404.
```

Correct interpretation:

```text
-C 404 means exclude 404.
```

### Mistake 2: Filtering All Error Responses

Example:

```bash
-C 401,403,404,500
```

This may hide useful information.

A `401` or `403` response can reveal an interesting endpoint.

### Mistake 3: Using Both Options Together

Incorrect:

```bash
-C 404 -s 200
```

These options are mutually exclusive.

### Mistake 4: Assuming 200 Means a Valid Resource

A server may return a generic page with status `200` for nonexistent paths.

This behavior is sometimes called a soft 404.

### Mistake 5: Ignoring Redirects

A redirect may point to a login page, canonical path, or another useful endpoint.

Do not automatically discard `301` and `302` responses.

---

## 10. Best Practices

1. Start discovery without aggressive status-code filtering.
2. Inspect the target's response patterns first.
3. Use `-C` when you want to exclude specific status codes.
4. Use `-s` when you want to include only selected status codes.
5. Do not discard `401` and `403` without understanding their meaning.
6. Investigate redirects when they reveal useful paths.
7. Be aware of soft-404 behavior.
8. Validate interesting results manually.
9. Remember that filtering affects displayed results, not whether requests were sent.
10. Keep your scans within authorized scope.

---

## 11. Knowledge Check

**Question 1:** Which option excludes a status code?

A. `-s`

B. `-C`

C. `-d`

D. `-x`

**Question 2:** What does this command do?

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -C 404
```

A. Displays only 404 responses.

B. Excludes 404 responses.

C. Searches only directories.

D. Disables redirects.

**Question 3:** What does `-s 200,403` mean?

A. Exclude 200 and 403.

B. Include only 200 and 403.

C. Include every status code.

D. Disable HTTP status handling.

**Question 4:** Can a 403 response be useful during content discovery?

A. Yes.

B. No.

**Question 5:** Can `-C` and `-s` be used together in current Feroxbuster versions?

A. Yes.

B. No.

**Question 6:** Does filtering a status code prevent Feroxbuster from sending the corresponding request?

A. Yes.

B. No.

---

## 12. Essential Commands

| Command | Description |
|---|---|
| `-C 404` | Exclude 404 responses |
| `-C 404,500` | Exclude multiple status codes |
| `--filter-status 403` | Exclude 403 responses |
| `-s 200` | Include only 200 responses |
| `-s 200,301,302` | Include selected status codes |
| `--status-codes 200,403` | Long form of allow-list filtering |

### Reference Command: Deny-List

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -C 404 \
  -t 20 \
  -o deny-list-results.txt
```

### Reference Command: Allow-List

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -s 200,301,302,403 \
  -t 20 \
  -o allow-list-results.txt
```

---

## 13. Lesson Summary

In this lesson, you learned:

- How HTTP status codes work.
- Why status codes matter during content discovery.
- How to exclude responses with `-C`.
- How to include selected responses with `-s`.
- The difference between deny-lists and allow-lists.
- Why `401`, `403`, and redirect responses can be valuable.
- How to test status-code filtering in a local environment.

The key lesson:

**Do not judge an endpoint only by its HTTP status code. Understand the response before deciding whether to filter it.**

---

## 14. Next Lesson

**Lesson 14 — Response Size, Word Count, and Line Filtering**

In the next lesson, you will learn how to reduce noisy scan results by filtering responses according to their size, word count, and line count.


---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
