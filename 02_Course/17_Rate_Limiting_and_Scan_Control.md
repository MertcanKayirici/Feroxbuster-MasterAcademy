
# Lesson 17 — Redirect Handling and URL Normalization

## 1. Learning Objectives

By the end of this lesson, you will be able to:

- Understand HTTP redirects and common redirect status codes.
- Inspect redirect responses using `curl`.
- Control redirect handling with Feroxbuster.
- Understand the difference between redirect following and status code filtering.
- Recognize common URL normalization issues.
- Use Feroxbuster's `--add-slash` option.
- Restrict scanning to authorized URL scopes.
- Identify potential risks caused by redirects to other domains.

---

## 2. What Is an HTTP Redirect?

An HTTP redirect tells a client that a requested resource is available at another URL.

Instead of returning the requested content directly, the server responds with a redirect status code and usually includes a `Location` header.

Example:

```http
HTTP/1.1 301 Moved Permanently
Location: https://example.com/new-page
```

The client can use the `Location` header to make another request to the destination.

### Common Redirect Status Codes

| Status Code | Name | Description |
|---|---|---|
| 301 | Moved Permanently | The resource has permanently moved. |
| 302 | Found | Temporary redirect. |
| 303 | See Other | Redirects the client to another resource, commonly using GET. |
| 307 | Temporary Redirect | Temporary redirect that preserves the request method. |
| 308 | Permanent Redirect | Permanent redirect that preserves the request method. |

### Important Difference: 301/302 vs. 307/308

The most important distinction is how the HTTP method is handled.

- `301` and `302` may result in a POST request being changed to GET by common clients.
- `307` and `308` preserve the original request method.

The exact behavior depends on the client and request context.

For directory and file discovery, redirects commonly appear when:

- A directory is requested without a trailing slash.
- A resource has moved.
- An application redirects unauthenticated users to a login page.
- A web server redirects HTTP traffic to HTTPS.
- An application redirects users to a canonical URL.

---

## 3. Inspecting Redirects with cURL

Before using Feroxbuster, learn to inspect redirects manually.

### Inspect response headers

```bash
curl -I http://127.0.0.1:8000/old
```

The `-I` option requests headers without downloading the response body.

Example response:

```http
HTTP/1.0 302 Found
Server: BaseHTTP/0.6 Python/3.x
Location: /new
```

The important information is:

```http
Location: /new
```

This is a relative redirect. The client resolves it against the original URL.

### Display headers and response body

```bash
curl -i http://127.0.0.1:8000/old
```

The `-i` option includes response headers in the output.

### Follow redirects with cURL

```bash
curl -L -i http://127.0.0.1:8000/old
```

The `-L` option tells cURL to follow redirects.

Compare these commands:

| Command | Behavior |
|---|---|
| `curl -i URL` | Displays the initial response. |
| `curl -L -i URL` | Follows redirects and displays the response chain. |

**Remember:** cURL's `-L` and Feroxbuster's `-r` are separate options belonging to different tools.

---

## 4. Redirect Handling in Feroxbuster

Feroxbuster provides an option for following HTTP redirects.

### The `-r` / `--redirects` Option

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -r
```

Equivalent long-form command:

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt --redirects
```

This allows the HTTP client to follow redirects.

Without this option, Feroxbuster does not explicitly enable redirect following.

### What Changes When Redirects Are Followed?

Imagine the following application behavior:

```text
/old       → 302 → /new
/new       → 200
```

Without redirect following, the request to `/old` can expose the redirect response.

With redirect following, the client follows the redirect and receives the destination response.

This can change the status code and response content observed by the scanner.

### Why Does This Matter?

Consider this example:

```text
/admin → 302 → /login
```

If redirects are followed, you may see the login page response instead of the original redirect response.

This distinction matters when interpreting results.

A redirect does not automatically mean that the original endpoint is inaccessible or unimportant.

---

## 5. Redirect Following vs. Status Code Filtering

These are two different operations.

### Redirect Following

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -r
```

Controls whether the HTTP client follows redirects.

### Status Code Filtering

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -C 404
```

Excludes responses with status code `404`.

### Comparison

| Feature | Redirect Following | Status Filtering |
|---|---|---|
| Purpose | Follow another URL | Exclude selected responses |
| Option | `-r` | `-C` |
| Changes request flow | Yes | No |
| Changes which responses are displayed | Can | Yes |

Do not confuse these options.

Filtering a redirect response does not mean that the redirect was followed.

---

## 6. Relative and Absolute Redirect URLs

The `Location` header can contain different URL formats.

### Relative URL

```http
Location: /login
```

The destination is resolved relative to the current origin.

For example:

```text
http://127.0.0.1:8000/admin
```

Redirects to:

```text
http://127.0.0.1:8000/login
```

### Absolute URL

```http
Location: https://example.com/login
```

The destination explicitly identifies another URL.

### Why Should You Care?

An absolute redirect may point to:

- Another path on the same domain.
- A different subdomain.
- An external domain.
- An authentication provider.
- A completely different application.

When following redirects, always consider the destination and whether it belongs to the authorized testing scope.

---

## 7. Redirect Loops

A redirect loop happens when URLs repeatedly redirect to one another.

Example:

```text
/page-a → /page-b
/page-b → /page-a
```

The client cannot reach a final destination.

Common causes include:

- Incorrect reverse proxy configuration.
- HTTP-to-HTTPS configuration errors.
- Conflicting application routing rules.
- Incorrect authentication redirects.

### Manual Investigation

```bash
curl -L -i --max-redirs 5 http://127.0.0.1:8000/loop-a
```

The `--max-redirs` option limits the number of redirects cURL follows.

A redirect loop should be treated as an application behavior to investigate, not as evidence of a hidden directory.

---

## 8. URL Normalization

URL normalization refers to converting different representations of a URL into a consistent form.

Two URLs may look different but identify the same resource, depending on the server and application.

Examples:

```text
http://example.com/admin
http://example.com/admin/
```

These may resolve to the same application resource, but this is not guaranteed.

### Common URL Variations

#### 1. Trailing Slash

```text
/admin
/admin/
```

Some web servers redirect one form to the other.

#### 2. Duplicate Slashes

```text
/admin//users
/admin/users
```

Servers and frameworks may interpret these differently.

Do not assume they are always equivalent.

#### 3. URL Encoding

```text
/search?q=hello%20world
/search?q=hello world
```

Spaces and other special characters may be encoded in URLs.

#### 4. Case Sensitivity

```text
/Admin
/admin
```

Path case sensitivity depends on the web server, filesystem, framework, and routing configuration.

#### 5. Query Parameters

```text
/products?id=10
/products?id=20
```

These URLs share the same path but may return different resources.

### Important

URL normalization is not the same as redirect following.

- Normalization concerns URL representation.
- Redirect following concerns making another request after receiving a redirect response.

A server may redirect one URL representation to another, but normalization does not guarantee that behavior.

---

## 9. Feroxbuster's `--add-slash` Option

Feroxbuster provides an option to append a trailing slash to each request URL.

### Option

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -f
```

Equivalent:

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt --add-slash
```

This option appends `/` to each request URL.

### Example

Without the option, a discovered word may produce:

```text
http://127.0.0.1:8000/admin
```

With `--add-slash`, the request URL becomes:

```text
http://127.0.0.1:8000/admin/
```

### When Is It Useful?

It can be useful when:

- The target application expects directory-style paths.
- The server handles trailing slashes differently.
- You want to test slash-terminated paths consistently.

### Important Limitation

`--add-slash` does not automatically discover every possible URL variation.

It also does not guarantee that the server will treat `/admin` and `/admin/` as equivalent.

Use it deliberately and compare the results.

---

## 10. Controlling Scan Scope

Redirect following can introduce additional destinations into the request flow.

For authorized security testing, it is important to understand Feroxbuster's scope controls.

### `--scope`

Adds additional domains or URLs that are considered in-scope for scanning.

Example:

```bash
feroxbuster \
  -u https://app.example.test \
  -w wordlist.txt \
  -r \
  --scope https://api.example.test
```

This example explicitly adds the API host to the permitted scope.

### `--dont-scan`

Excludes specified URLs or regular-expression patterns from scanning or recursion.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --dont-scan http://127.0.0.1:8000/private
```

This is useful when a specific path should be excluded from the scan.

### Scope Management Checklist

Before enabling redirect following, ask:

1. Is the redirect destination part of the authorized target?
2. Does the destination belong to another domain?
3. Is the destination explicitly permitted by the engagement scope?
4. Should certain paths be excluded?
5. Could the redirect lead to a third-party authentication service?

**Important:** Never assume that a redirect makes another domain authorized for testing.

Use `--scope` only for destinations you are explicitly permitted to test.

---

## 11. Practical Lab — Build a Local Redirect Server

In this lab, you will create a small Python HTTP server with multiple redirect endpoints.

All requests will remain on localhost.

### Step 1 — Create the Python Server

Create a file named:

```text
redirect_lab.py
```

Add the following code:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer


class RedirectLabHandler(BaseHTTPRequestHandler):

    def do_GET(self):
        routes = {
            "/old": (301, "/new"),
            "/temporary": (302, "/new"),
            "/see-other": (303, "/new"),
            "/preserve": (307, "/new"),
            "/permanent": (308, "/new"),
            "/loop-a": (302, "/loop-b"),
            "/loop-b": (302, "/loop-a"),
        }

        if self.path in routes:
            status, destination = routes[self.path]

            self.send_response(status)
            self.send_header("Location", destination)
            self.end_headers()

            self.wfile.write(
                f"Redirecting to {destination}".encode()
            )

        elif self.path == "/new":
            self.send_response(200)
            self.end_headers()
            self.wfile.write(b"Welcome to the new endpoint!")

        elif self.path == "/admin/":
            self.send_response(200)
            self.end_headers()
            self.wfile.write(b"Admin directory")

        elif self.path == "/login":
            self.send_response(200)
            self.end_headers()
            self.wfile.write(b"Login page")

        else:
            self.send_response(404)
            self.end_headers()
            self.wfile.write(b"Not Found")


server = HTTPServer(("127.0.0.1", 8000), RedirectLabHandler)

print("Redirect Lab running at http://127.0.0.1:8000")

server.serve_forever()
```

### Step 2 — Start the Server

```bash
python redirect_lab.py
```

Expected output:

```text
Redirect Lab running at http://127.0.0.1:8000
```

### Step 3 — Inspect a Redirect

```bash
curl -i http://127.0.0.1:8000/old
```

Observe:

- The HTTP status code.
- The `Location` header.
- The response body.

### Step 4 — Follow the Redirect

```bash
curl -L -i http://127.0.0.1:8000/old
```

Compare the response with Step 3.

### Step 5 — Inspect the Redirect Chain

```bash
curl -L -i --max-redirs 5 http://127.0.0.1:8000/loop-a
```

Observe what happens when the server redirects between two endpoints.

### Step 6 — Create a Wordlist

Create a file named `redirect-words.txt`:

```text
old
temporary
see-other
preserve
permanent
new
admin
login
```

### Step 7 — Run Feroxbuster Without Redirect Following

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w redirect-words.txt \
  -n
```

Observe the responses for the redirect endpoints.

### Step 8 — Run Feroxbuster With Redirect Following

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w redirect-words.txt \
  -r \
  -n
```

Compare the output.

Questions to investigate:

- Which endpoints return redirect responses?
- What changes when `-r` is enabled?
- Does the destination endpoint return a successful response?
- How does redirect following affect your interpretation of the results?

### Step 9 — Test Trailing Slash Behavior

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w redirect-words.txt \
  -f \
  -n
```

Compare this run with the previous one.

Remember that the server in this lab serves `/admin/`, not `/admin`. This makes the slash behavior observable.

### Step 10 — Clean Up

Stop the Python server with:

```text
CTRL + C
```

---

## 12. Common Mistakes

### Mistake 1 — Assuming Every Redirect Is Safe to Follow

A redirect may point outside the authorized scope.

**Better approach:** Inspect the `Location` header and verify the destination.

### Mistake 2 — Treating a Redirect as a Successful Resource Discovery

A `302` response does not prove that the destination is accessible or that the original endpoint contains useful content.

**Better approach:** Inspect both the original response and the destination.

### Mistake 3 — Confusing `-r` With `-C`

These options serve different purposes.

- `-r`: follows redirects.
- `-C`: filters selected status codes.

### Mistake 4 — Assuming Trailing Slashes Are Always Equivalent

`/admin` and `/admin/` may behave differently.

**Better approach:** Test both forms when relevant.

### Mistake 5 — Ignoring Redirect Loops

Repeated redirects can prevent a client from reaching the final resource.

**Better approach:** Inspect the redirect chain and identify the loop.

---

## 13. Best Practices

- Inspect redirect responses before enabling redirect following.
- Use `-r` when following redirects is relevant to the authorized assessment.
- Verify redirect destinations before expanding scan scope.
- Use `--scope` to explicitly include authorized additional domains or URLs.
- Use `--dont-scan` to exclude paths that should not be tested.
- Compare trailing-slash behavior when investigating directory paths.
- Do not assume URL normalization behavior is identical across servers.
- Keep notes about redirect chains and final destinations.
- Avoid treating redirect responses as proof of a vulnerability.
- Prefer controlled, low-impact testing on authorized systems.

---

## 14. Knowledge Check

Answer these questions without looking back at the lesson.

1. What is the purpose of the HTTP `Location` header?
2. What is the difference between HTTP 301 and HTTP 302?
3. Which Feroxbuster option enables redirect following?
4. What happens when redirect following is enabled?
5. What is the difference between `-r` and `-C`?
6. What is a redirect loop?
7. What is the difference between a relative and an absolute redirect URL?
8. What does `--add-slash` do?
9. Are `/admin` and `/admin/` always equivalent?
10. What is the purpose of `--scope`?
11. How can `--dont-scan` help during an authorized assessment?
12. Why should you inspect redirect destinations before following them?

---

## 15. Essential Commands

| Command | Purpose |
|---|---|
| `curl -I URL` | Inspect response headers |
| `curl -i URL` | Display headers and body |
| `curl -L -i URL` | Follow redirects |
| `curl -L --max-redirs 5 URL` | Limit redirect following in cURL |
| `feroxbuster -u URL -w WORDLIST -r` | Follow redirects |
| `feroxbuster -u URL -w WORDLIST -f` | Append a trailing slash to request URLs |
| `feroxbuster -u URL -w WORDLIST --scope URL` | Add an authorized scope |
| `feroxbuster -u URL -w WORDLIST --dont-scan URL` | Exclude a URL or pattern |

---

## 16. Lesson Summary

In this lesson, you learned how redirects affect web content discovery and how to interpret them correctly.

You covered:

- HTTP redirect status codes.
- The `Location` header.
- Relative and absolute redirect URLs.
- Redirect following with `-r` / `--redirects`.
- The difference between redirect handling and status code filtering.
- URL normalization concepts.
- Trailing slash handling with `-f` / `--add-slash`.
- Scope management with `--scope` and `--dont-scan`.
- Redirect loops and their investigation.

The key takeaway:

**A redirect changes where the client goes next. It does not automatically change what you are authorized to test.**

---

## 17. Next Lesson

**Lesson 18 — Link Extraction and Spidering**

In the next lesson, you will learn how Feroxbuster extracts links from response bodies and how discovered links can contribute to content discovery.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
