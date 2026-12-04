
# Lesson 18 — Link Extraction and Spidering

## 1. Learning Objectives

By the end of this lesson, you will be able to:

- Understand link extraction and web spidering.
- Explain the difference between wordlist-based discovery and link-based discovery.
- Understand how Feroxbuster extracts links from HTTP responses.
- Use `--extract-links` and `--dont-extract-links`.
- Recognize absolute, relative, and root-relative links.
- Understand how recursion and link extraction work together.
- Control which URLs are permitted through scope settings.
- Build a local lab to observe link extraction behavior.

---

## 2. What Is Link Extraction?

Link extraction is the process of examining a web response and identifying URLs or paths contained in its content.

For example, consider this HTML page:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Example Application</title>
</head>
<body>
    <h1>Welcome</h1>

    <a href="/about">About</a>
    <a href="/contact">Contact</a>
    <a href="/admin/">Admin</a>

    <script src="/assets/app.js"></script>
</body>
</html>
```

A link extractor can identify these references:

```text
/about
/contact
/admin/
/assets/app.js
```

These paths may not exist in your original wordlist.

This is why link extraction is useful: it can reveal additional resources referenced by the application itself.

### Why Is It Important?

Imagine that your wordlist contains:

```text
index
login
admin
```

But the homepage references:

```text
/dashboard
/api/users
/assets/app.js
```

A wordlist-only scan might not discover these paths.

Link extraction can provide another source of discovery.

---

## 3. What Is Web Spidering?

Web spidering is the process of exploring a website by following links from one page to another.

A simplified workflow looks like this:

```text
Homepage
   |
   +---- /about
   |
   +---- /contact
   |
   +---- /products
              |
              +---- /products/details
              |
              +---- /products/categories
```

A spider starts from an initial URL, examines its content, identifies links, and visits eligible destinations.

This process can continue across multiple pages.

### Spidering vs. Directory Brute-Forcing

These techniques discover content differently.

| Feature | Wordlist-Based Discovery | Link-Based Discovery |
|---|---|---|
| Input | Wordlist | Links found in responses |
| Discovery source | Candidate names | Application content |
| Can find unlinked paths | Yes, if guessed | No, unless referenced elsewhere |
| Depends on page content | Not necessarily | Yes |
| Main limitation | Wordlist coverage | Link visibility and extraction support |

The two techniques complement each other.

---

## 4. How Feroxbuster Extracts Links

Feroxbuster can inspect response bodies and extract links from supported content, including HTML and JavaScript.

The extracted URLs can generate additional requests.

### Important CLI Options

| Option | Description |
|---|---|
| `-e` | Extract links from response bodies |
| `--extract-links` | Long form of the extraction option |
| `--dont-extract-links` | Disable link extraction |

**Important:** In current Feroxbuster versions, link extraction is enabled by default.

You do not need to specify `-e` for the default behavior.

### Enable Link Extraction Explicitly

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --extract-links
```

Short form:

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -e
```

### Disable Link Extraction

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --dont-extract-links
```

This prevents Feroxbuster from extracting links from response bodies.

### When Should You Disable It?

Consider disabling link extraction when:

- You want to isolate wordlist-based results.
- You are comparing two scanning strategies.
- The application contains a large number of irrelevant links.
- You want to reduce additional requests.
- You are troubleshooting unexpected discovered URLs.

---

## 5. Types of Links

Understanding URL formats is important when analyzing extracted links.

### 5.1 Absolute URLs

An absolute URL contains the complete address, including the scheme and host.

Example:

```text
https://example.test/products
```

Components:

```text
Scheme: https
Host:   example.test
Path:   /products
```

### 5.2 Root-Relative URLs

A root-relative URL begins with `/`.

Example:

```text
/admin
```

It points to a path from the root of the current origin.

If the current page is:

```text
https://example.test/about
```

The root-relative link resolves to:

```text
https://example.test/admin
```

### 5.3 Relative URLs

A relative URL does not begin with `/` and does not contain a complete origin.

Example:

```text
images/logo.png
```

Its destination depends on the current page's URL.

For example, if the current page is:

```text
https://example.test/products/
```

The relative URL may resolve to:

```text
https://example.test/products/images/logo.png
```

### 5.4 Protocol-Relative URLs

A protocol-relative URL begins with `//`.

Example:

```text
//cdn.example.test/library.js
```

The browser resolves it using the current page's scheme.

If the current page uses HTTPS, the resulting URL is:

```text
https://cdn.example.test/library.js
```

### Comparison

| Link Type | Example |
|---|---|
| Absolute | `https://example.test/admin` |
| Root-relative | `/admin` |
| Relative | `admin` |
| Protocol-relative | `//cdn.example.test/app.js` |

---

## 6. Link Extraction and Recursion

Link extraction and recursive scanning are related, but they are not identical.

### Recursion

Recursion explores discovered directories and continues scanning their paths.

Example:

```text
/admin
   |
   +---- /admin/users
   |
   +---- /admin/settings
```

### Link Extraction

Link extraction identifies URLs referenced in response bodies.

Example:

```html
<a href="/dashboard">Dashboard</a>
<a href="/reports">Reports</a>
```

### How They Work Together

A simplified workflow:

```text
1. Request a URL
       |
2. Receive an HTTP response
       |
3. Examine the response body
       |
4. Extract eligible links
       |
5. Apply scope and scan rules
       |
6. Schedule eligible requests
       |
7. Continue discovery
```

The important distinction:

- Recursion explores discovered paths.
- Link extraction obtains additional paths from response content.

A discovered link does not necessarily mean every possible child path will be scanned. Recursion settings, scope restrictions, and other scan rules still matter.

### Controlling Recursion

Disable recursive scanning:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -n
```

Remember:

`-n` disables recursion. It is not the same as `--dont-extract-links`.

If you want to disable link extraction specifically, use:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --dont-extract-links
```

---

## 7. Link Extraction and Scope Management

A web application may reference resources on multiple domains.

Example:

```html
<a href="/dashboard">Dashboard</a>

<a href="https://api.example.test/users">API</a>

<script src="https://cdn.example.test/app.js"></script>
```

These references point to different destinations.

When testing an application, you must distinguish between:

- The primary target.
- Explicitly authorized additional hosts.
- Third-party resources.
- Out-of-scope destinations.

### Using `--scope`

Feroxbuster supports `--scope` to define additional allowed domains or URLs for redirects and link extraction.

Example:

```bash
feroxbuster \
  -u https://app.example.test \
  -w wordlist.txt \
  --scope https://api.example.test
```

Only add additional destinations that are explicitly authorized.

### Excluding URLs

You can use `--dont-scan` to exclude URLs or patterns from scanning and recursion.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --dont-scan http://127.0.0.1:8000/private
```

### Scope Checklist

Before running a scan with link extraction:

1. Identify the primary target.
2. Review the application's external links.
3. Identify authorized additional domains.
4. Configure scope restrictions where necessary.
5. Exclude paths that should not be tested.
6. Monitor discovered URLs during the scan.

**Remember:** A URL appearing in a webpage does not automatically make its destination authorized for testing.

---

## 8. Practical Lab — Build a Local Link Extraction Application

In this lab, you will create a local web application containing HTML links and JavaScript references.

All testing will take place on localhost.

### Step 1 — Create the Project Directory

```bash
mkdir ferox-link-lab
cd ferox-link-lab
```

### Step 2 — Create the Python Server

Create a file named:

```text
link_lab.py
```

Add the following code:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer


class LinkLabHandler(BaseHTTPRequestHandler):

    def send_html(self, content):
        self.send_response(200)
        self.send_header("Content-Type", "text/html; charset=utf-8")
        self.end_headers()
        self.wfile.write(content.encode("utf-8"))

    def do_GET(self):

        if self.path == "/":
            self.send_html("""
            <!DOCTYPE html>
            <html>
            <head>
                <title>Feroxbuster Link Lab</title>
            </head>
            <body>
                <h1>Link Extraction Lab</h1>

                <a href="/about">About</a>
                <a href="/contact">Contact</a>
                <a href="/admin/">Admin</a>

                <script src="/assets/app.js"></script>
            </body>
            </html>
            """)

        elif self.path == "/about":
            self.send_html("""
            <html>
            <body>
                <h1>About</h1>
                <a href="/team">Our Team</a>
            </body>
            </html>
            """)

        elif self.path == "/contact":
            self.send_html("""
            <html>
            <body>
                <h1>Contact</h1>
            </body>
            </html>
            """)

        elif self.path == "/admin/":
            self.send_html("""
            <html>
            <body>
                <h1>Admin Directory</h1>
                <a href="/admin/settings">Settings</a>
            </body>
            </html>
            """)

        elif self.path == "/admin/settings":
            self.send_html("""
            <html>
            <body>
                <h1>Admin Settings</h1>
            </body>
            </html>
            """)

        elif self.path == "/team":
            self.send_html("""
            <html>
            <body>
                <h1>Our Team</h1>
            </body>
            </html>
            """)

        elif self.path == "/assets/app.js":
            self.send_response(200)
            self.send_header(
                "Content-Type",
                "application/javascript"
            )
            self.end_headers()

            self.wfile.write(
                b"console.log('Feroxbuster link lab');"
            )

        else:
            self.send_response(404)
            self.end_headers()
            self.wfile.write(b"Not Found")


server = HTTPServer(
    ("127.0.0.1", 8000),
    LinkLabHandler
)

print("Link Lab running at http://127.0.0.1:8000")

server.serve_forever()
```

### Step 3 — Start the Server

```bash
python link_lab.py
```

Expected output:

```text
Link Lab running at http://127.0.0.1:8000
```

### Step 4 — Inspect the Homepage

Open:

```text
http://127.0.0.1:8000
```

You should see links to:

```text
/about
/contact
/admin/
/assets/app.js
```

You can also inspect the HTML with:

```bash
curl -i http://127.0.0.1:8000/
```

### Step 5 — Create a Wordlist

Create a file named `link-words.txt`:

```text
index
login
dashboard
```

This wordlist intentionally does not contain most of the paths referenced by the homepage.

### Step 6 — Run Feroxbuster With Link Extraction

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w link-words.txt
```

Link extraction is enabled by default.

Observe whether Feroxbuster discovers additional paths from the response bodies.

### Step 7 — Run Feroxbuster Without Link Extraction

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w link-words.txt \
  --dont-extract-links
```

Compare the output with Step 6.

### Step 8 — Compare the Results

Create a small table in your notes:

| Observation | Extraction Enabled | Extraction Disabled |
|---|---|---|
| Wordlist candidates requested | | |
| Links discovered in HTML | | |
| Additional requests generated | | |
| Total discovered paths | | |

Your goal is to identify which results came from the wordlist and which came from response-body links.

### Step 9 — Clean Up

Stop the server:

```text
CTRL + C
```

---

## 9. Common Mistakes

### Mistake 1 — Assuming Link Extraction Finds Every Endpoint

Link extraction can only discover references that are present in content the tool can inspect.

**Better approach:** Combine link extraction with suitable wordlists.

### Mistake 2 — Confusing Link Extraction With Recursion

They are related but different mechanisms.

**Better approach:** Understand what each setting controls and compare scans with different configurations.

### Mistake 3 — Ignoring External Links

A page may reference third-party domains.

**Better approach:** Review scope before testing additional destinations.

### Mistake 4 — Assuming Every JavaScript Endpoint Is Extracted

JavaScript can contain dynamically generated routes, encoded strings, and complex application logic.

A simple URL reference is not the same as a dynamically executed application.

**Better approach:** Treat link extraction as an additional discovery method, not a complete JavaScript analysis engine.

### Mistake 5 — Disabling Extraction Without Understanding the Impact

Using `--dont-extract-links` can reduce additional requests, but it also removes a source of discovery.

**Better approach:** Use it when you intentionally want to isolate wordlist-based scanning.

---

## 10. Best Practices

- Use link extraction as a complement to wordlist-based discovery.
- Inspect homepage and application responses to understand their link structure.
- Understand absolute, relative, and root-relative URLs.
- Review discovered external destinations.
- Configure authorized scope before testing additional hosts.
- Use `--dont-extract-links` when comparing discovery methods.
- Keep recursion depth under control.
- Monitor unexpected requests and discovered paths.
- Do not assume that every extracted URL is accessible.
- Document the source of important findings.

---

## 11. Knowledge Check

Answer these questions without looking back at the lesson.

1. What is link extraction?
2. What is web spidering?
3. How does link-based discovery differ from wordlist-based discovery?
4. Which Feroxbuster option enables link extraction?
5. Is link extraction enabled by default in current Feroxbuster versions?
6. Which option disables link extraction?
7. What is the difference between a relative and a root-relative URL?
8. How does recursion differ from link extraction?
9. Why might a discovered link point outside the authorized scope?
10. What is the purpose of `--scope`?
11. Why should you not assume that all JavaScript routes will be extracted?
12. Why is combining wordlists with link extraction useful?

---

## 12. Essential Commands

| Command | Purpose |
|---|---|
| `feroxbuster -u URL -w WORDLIST` | Run with default link extraction behavior |
| `feroxbuster -u URL -w WORDLIST -e` | Explicitly enable link extraction |
| `feroxbuster -u URL -w WORDLIST --extract-links` | Enable link extraction using the long option |
| `feroxbuster -u URL -w WORDLIST --dont-extract-links` | Disable link extraction |
| `feroxbuster -u URL -w WORDLIST -n` | Disable recursive scanning |
| `feroxbuster -u URL -w WORDLIST --scope URL` | Add an authorized scope |
| `feroxbuster -u URL -w WORDLIST --dont-scan URL` | Exclude a URL or pattern |

---

## 13. Lesson Summary

In this lesson, you learned how Feroxbuster can discover resources through links found in HTTP response bodies.

You covered:

- Link extraction fundamentals.
- Web spidering.
- Absolute, relative, root-relative, and protocol-relative URLs.
- The `-e` / `--extract-links` option.
- The `--dont-extract-links` option.
- The relationship between link extraction and recursion.
- Scope management.
- A practical localhost link extraction lab.

The key takeaway:

**Wordlists help you discover what you can guess. Link extraction helps you discover what the application references. Combining both gives you a broader view of web content.**

---

## 14. Next Lesson

**Lesson 19 — Request Methods, Headers, and User-Agent**

In the next lesson, you will explore HTTP request methods, custom headers, User-Agent configuration, and how these settings affect Feroxbuster requests.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
