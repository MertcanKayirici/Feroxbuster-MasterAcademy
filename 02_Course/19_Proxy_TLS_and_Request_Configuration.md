
# Lesson 19 — Request Methods, Headers, and User-Agent

## 1. Learning Objectives

By the end of this lesson, you will be able to:

- Understand HTTP request methods.
- Explain why GET is the default method in Feroxbuster.
- Use different HTTP methods with `-m` / `--methods`.
- Customize request headers with `-H` / `--headers`.
- Configure a custom User-Agent.
- Use a random User-Agent.
- Understand cookies and authentication headers.
- Inspect outgoing requests using a local HTTP server.
- Recognize the security implications of modifying request behavior.

---

## 2. Understanding HTTP Requests

An HTTP request is a message sent by a client to a server to request a resource or perform an operation.

Example:

```http
GET /products HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: feroxbuster/2.14.0
Accept: */*
```

This request contains several important components:

| Component | Description |
|---|---|
| Method | Defines the requested operation |
| Path | Identifies the requested resource |
| HTTP Version | Specifies the HTTP protocol version |
| Host | Identifies the target host |
| User-Agent | Identifies the client software |
| Accept | Describes acceptable response formats |

Feroxbuster constructs HTTP requests for each candidate path generated during content discovery.

Understanding these requests helps you interpret server behavior and troubleshoot unexpected results.

---

## 3. HTTP Request Methods

HTTP methods describe the intended operation of a request.

The most common methods are:

| Method | Purpose |
|---|---|
| GET | Retrieve a resource |
| HEAD | Retrieve response headers without the response body |
| POST | Submit data to a resource |
| PUT | Create or replace a resource |
| PATCH | Partially modify a resource |
| DELETE | Request deletion of a resource |
| OPTIONS | Discover communication options supported by a resource |

### 3.1 GET

GET is the default HTTP method used by Feroxbuster.

Example:

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:8000
```

GET is appropriate for ordinary content discovery because it requests resources without intentionally submitting application data.

### 3.2 HEAD

HEAD requests the headers that would be returned for a corresponding GET request, without requesting the response body.

Example:

```http
HEAD /admin HTTP/1.1
Host: 127.0.0.1:8000
```

This can be useful when you want to inspect response metadata.

However, some applications handle HEAD differently from GET or do not support it correctly.

### 3.3 POST

POST submits data to a server.

Example:

```http
POST /login HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/x-www-form-urlencoded

username=test&password=test
```

POST requests can trigger application logic or modify server-side state.

Do not use POST against systems unless the test is explicitly authorized and its potential effects are understood.

### 3.4 PUT, PATCH, and DELETE

These methods can modify or remove resources.

Examples:

```http
PUT /documents/1 HTTP/1.1
```

```http
PATCH /documents/1 HTTP/1.1
```

```http
DELETE /documents/1 HTTP/1.1
```

They are not ordinary directory-discovery operations.

Use them only in controlled environments where you understand the application behavior.

### 3.5 OPTIONS

OPTIONS asks the server about communication options available for a resource.

Example:

```http
OPTIONS / HTTP/1.1
Host: 127.0.0.1:8000
```

A server may return an `Allow` header:

```http
Allow: GET, HEAD, POST, OPTIONS
```

This can provide information about supported methods, but it does not prove that every listed method is accessible or functional on every endpoint.

---

## 4. Selecting HTTP Methods in Feroxbuster

Feroxbuster uses `-m` / `--methods` to specify HTTP request methods.

### Default Behavior

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt
```

The default method is:

```text
GET
```

### Use HEAD

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -m HEAD
```

### Use OPTIONS

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -m OPTIONS
```

### Use Multiple Methods

Feroxbuster accepts multiple HTTP methods:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -m GET HEAD OPTIONS
```

You can also use the long form:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --methods GET HEAD OPTIONS
```

### Important Considerations

Different methods can produce different responses.

For example:

```text
GET  /admin → 200
HEAD /admin → 200
POST /admin → 405
```

This does not necessarily mean that the endpoint is vulnerable.

A `405 Method Not Allowed` response indicates that the server does not allow the requested method for that resource.

**Best practice:** Begin with GET for ordinary content discovery. Use other methods only when they are relevant to an authorized assessment.

---

## 5. Understanding HTTP Headers

HTTP headers provide additional information about a request or response.

Example:

```http
GET /dashboard HTTP/1.1
Host: example.test
User-Agent: feroxbuster/2.14.0
Accept: text/html
Authorization: Bearer example-token
```

Headers can influence:

- Authentication.
- Content negotiation.
- Application behavior.
- Session handling.
- Client identification.
- API responses.

### Common Request Headers

| Header | Purpose |
|---|---|
| Host | Identifies the target host |
| User-Agent | Identifies the client |
| Accept | Specifies acceptable response formats |
| Content-Type | Describes the request body format |
| Authorization | Carries authentication credentials |
| Cookie | Sends application cookies |
| Referer | Identifies the referring URL |
| Origin | Identifies the origin of a request |

### Inspect Headers with cURL

```bash
curl -i http://127.0.0.1:8000/
```

Display a custom request header:

```bash
curl -i \
  -H "Accept: application/json" \
  http://127.0.0.1:8000/
```

The `-H` option in cURL is different from the `-H` option in Feroxbuster, although both are used to supply headers.

---

## 6. Custom Headers in Feroxbuster

Feroxbuster supports custom headers using `-H` / `--headers`.

### Basic Example

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -H "Accept: application/json"
```

This adds the following header to requests:

```http
Accept: application/json
```

### Multiple Headers

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -H "Accept: application/json" \
  -H "X-Lab-Client: Feroxbuster"
```

Multiple headers can be specified using repeated options.

### Why Are Custom Headers Useful?

Consider an application that returns different content based on the `Accept` header.

Without a custom header:

```http
Accept: */*
```

With a custom header:

```http
Accept: application/json
```

The server may return different representations of the same resource.

Custom headers can also be necessary when testing an API or an authenticated application.

### Important

Custom headers are sent with requests generated by the scan.

Avoid placing sensitive credentials in commands that may be saved in shell history, logs, screenshots, or shared output.

---

## 7. Understanding the User-Agent

The User-Agent is an HTTP request header that identifies the client software.

Example:

```http
User-Agent: feroxbuster/2.14.0
```

Web servers and applications may use this value for:

- Logging.
- Analytics.
- Client-specific behavior.
- Compatibility handling.
- Automated traffic identification.

### Default User-Agent

Feroxbuster uses a version-specific default User-Agent.

For example:

```text
feroxbuster/2.14.0
```

The exact version string depends on the installed release.

### Set a Custom User-Agent

Use `-a` / `--user-agent`:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -a "Mozilla/5.0 LabBrowser"
```

Long form:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --user-agent "Mozilla/5.0 LabBrowser"
```

The resulting request includes:

```http
User-Agent: Mozilla/5.0 LabBrowser
```

### Why Change the User-Agent?

A controlled test may require a specific client identifier.

For example:

- Comparing server responses for different clients.
- Reproducing an application behavior.
- Testing a User-Agent-dependent response.
- Matching an approved test configuration.

Changing the User-Agent does not make traffic invisible or guarantee that a server will accept it.

---

## 8. Random User-Agent

Feroxbuster also provides `-A` / `--random-agent`.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -A
```

This enables random User-Agent selection.

### Custom vs. Random User-Agent

| Feature | Custom User-Agent | Random User-Agent |
|---|---|---|
| Option | `-a` | `-A` |
| Value | User-provided string | Randomly selected value |
| Behavior | Predictable | Varies |
| Typical use | Reproducible testing | Testing client-dependent behavior |

For repeatable experiments, a fixed User-Agent is usually easier to analyze.

Do not use randomization as a substitute for authorization or responsible request management.

---

## 9. Cookies and Session Handling

Cookies allow web applications to maintain state between requests.

Example:

```http
Cookie: session_id=example-session
```

A session cookie may be required to access authenticated resources.

Feroxbuster supports cookies through `-b` / `--cookies`.

### Example

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -b "session_id=lab-session"
```

### Multiple Cookies

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -b "session_id=lab-session" \
  -b "theme=dark"
```

### Why Are Cookies Important?

Consider an application with two access levels:

```text
Unauthenticated user → Login page
Authenticated user   → Dashboard
```

Without a valid session cookie, the scanner may only discover publicly accessible content.

With an authorized session cookie, the application may return authenticated content.

### Security Note

Use only session cookies that belong to your own test account or that you are explicitly authorized to use.

Never publish live session tokens in GitHub repositories, screenshots, or shared logs.

---

## 10. Authorization Headers

Some APIs use bearer tokens for authentication.

Example:

```http
Authorization: Bearer example-token
```

You can supply this header to Feroxbuster:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -H "Authorization: Bearer example-token"
```

The token in this example is a placeholder.

### Why Is This Useful?

Authenticated content discovery may reveal resources that are not available to unauthenticated users.

However, authorization credentials should be handled carefully.

- Use a dedicated test account.
- Prefer short-lived test credentials.
- Do not commit tokens to source control.
- Avoid exposing credentials in terminal recordings.
- Revoke temporary credentials after testing.

---

## 11. Practical Lab — Inspect HTTP Requests Locally

In this lab, you will create a Python server that displays incoming request information.

All requests will remain on localhost.

### Step 1 — Create the Server

Create a file named:

```text
request_lab.py
```

Add the following code:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer


class RequestLabHandler(BaseHTTPRequestHandler):

    def do_GET(self):
        self.display_request()

    def do_HEAD(self):
        self.display_request()

    def do_OPTIONS(self):
        self.display_request()

    def display_request(self):
        print("\n========== INCOMING REQUEST ==========")
        print("Method:", self.command)
        print("Path:", self.path)

        print("\nHeaders:")

        for name, value in self.headers.items():
            print(f"{name}: {value}")

        print("======================================\n")

        self.send_response(200)
        self.send_header("Content-Type", "text/plain")
        self.send_header("Allow", "GET, HEAD, OPTIONS")
        self.end_headers()

        if self.command != "HEAD":
            self.wfile.write(
                b"Request received successfully."
            )


server = HTTPServer(
    ("127.0.0.1", 8000),
    RequestLabHandler
)

print("Request Lab running at http://127.0.0.1:8000")

server.serve_forever()
```

### Step 2 — Start the Server

```bash
python request_lab.py
```

Expected output:

```text
Request Lab running at http://127.0.0.1:8000
```

### Step 3 — Create a Wordlist

Create `request-words.txt`:

```text
index
admin
dashboard
login
```

### Step 4 — Test the Default GET Method

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w request-words.txt \
  -n
```

Inspect the Python server terminal.

You should see incoming GET requests.

### Step 5 — Test HEAD

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w request-words.txt \
  -m HEAD \
  -n
```

Observe the request method printed by the server.

### Step 6 — Test OPTIONS

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w request-words.txt \
  -m OPTIONS \
  -n
```

Observe the method and the `Allow` response header.

### Step 7 — Add Custom Headers

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w request-words.txt \
  -H "X-Lab-Client: Feroxbuster" \
  -H "Accept: application/json" \
  -n
```

Inspect the Python terminal.

Find these headers:

```http
X-Lab-Client: Feroxbuster
Accept: application/json
```

### Step 8 — Change the User-Agent

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w request-words.txt \
  -a "Feroxbuster-Learning-Lab" \
  -n
```

Find the following header in the server output:

```http
User-Agent: Feroxbuster-Learning-Lab
```

### Step 9 — Test a Cookie

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w request-words.txt \
  -b "session_id=local-test-session" \
  -n
```

Inspect the Cookie header.

### Step 10 — Clean Up

Stop the Python server:

```text
CTRL + C
```

---

## 12. Common Mistakes

### Mistake 1 — Assuming GET Is the Only Supported Method

Feroxbuster supports multiple HTTP methods.

**Better approach:** Use `-m` when another method is relevant to your authorized test.

### Mistake 2 — Assuming HEAD Always Behaves Like GET

Some applications handle HEAD differently or do not support it.

**Better approach:** Compare responses and verify behavior.

### Mistake 3 — Sending Unnecessary Custom Headers

Extra headers can change application behavior and make results harder to interpret.

**Better approach:** Add only headers that are relevant to the test.

### Mistake 4 — Confusing `-a` and `-A`

These options have different purposes:

- `-a`: custom User-Agent.
- `-A`: random User-Agent.

### Mistake 5 — Forgetting Authentication Context

An authenticated session may expose different resources from an unauthenticated session.

**Better approach:** Record which authentication context was used for each scan.

### Mistake 6 — Exposing Credentials

Tokens and cookies may provide access to private resources.

**Better approach:** Use placeholders in documentation and protect real credentials.

---

## 13. Best Practices

- Use GET as the starting method for ordinary content discovery.
- Use alternative methods only when relevant and authorized.
- Understand the impact of methods that modify server-side state.
- Keep custom headers minimal and intentional.
- Use a fixed User-Agent when reproducibility matters.
- Use random User-Agent behavior only when the test requires it.
- Protect authentication tokens and session cookies.
- Compare authenticated and unauthenticated responses when authorized.
- Inspect actual outgoing requests during troubleshooting.
- Document the method, headers, and authentication context used in each scan.

---

## 14. Knowledge Check

Answer these questions without looking back at the lesson.

1. What is an HTTP request method?
2. Which HTTP method does Feroxbuster use by default?
3. What is the difference between GET and HEAD?
4. What does HTTP 405 mean?
5. Which option selects HTTP methods in Feroxbuster?
6. How can you provide multiple HTTP methods?
7. Which option adds custom headers?
8. What is the purpose of the User-Agent header?
9. What is the difference between `-a` and `-A`?
10. Which option supplies cookies?
11. How can you supply an Authorization bearer token?
12. Why should authentication credentials never be committed to GitHub?
13. Why can different HTTP methods return different results?
14. Why is it important to inspect outgoing requests during troubleshooting?

---

## 15. Essential Commands

| Command | Purpose |
|---|---|
| `feroxbuster -u URL -w WORDLIST` | Use the default GET method |
| `feroxbuster -u URL -w WORDLIST -m HEAD` | Send HEAD requests |
| `feroxbuster -u URL -w WORDLIST -m OPTIONS` | Send OPTIONS requests |
| `feroxbuster -u URL -w WORDLIST -m GET HEAD` | Use multiple HTTP methods |
| `feroxbuster -u URL -w WORDLIST -H "Header: value"` | Add a custom header |
| `feroxbuster -u URL -w WORDLIST -a "CustomAgent"` | Set a custom User-Agent |
| `feroxbuster -u URL -w WORDLIST -A` | Use a random User-Agent |
| `feroxbuster -u URL -w WORDLIST -b "session=value"` | Add a cookie |
| `feroxbuster -u URL -w WORDLIST -H "Authorization: Bearer TOKEN"` | Add an authorization header |

---

## 16. Lesson Summary

In this lesson, you learned how to customize HTTP requests in Feroxbuster.

You covered:

- HTTP request methods.
- GET, HEAD, POST, PUT, PATCH, DELETE, and OPTIONS.
- The `-m` / `--methods` option.
- Custom headers with `-H` / `--headers`.
- User-Agent configuration with `-a` / `--user-agent`.
- Random User-Agent selection with `-A` / `--random-agent`.
- Cookies with `-b` / `--cookies`.
- Authorization headers.
- A practical localhost request inspection lab.

The key takeaway:

**A content discovery result depends not only on the requested path, but also on how the HTTP request is constructed.**

---

## 17. Next Lesson

**Lesson 20 — Authentication, Cookies, and Session-Based Scanning**

In the next lesson, you will explore authenticated content discovery, session handling, cookie behavior, and how access control affects scan results.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
