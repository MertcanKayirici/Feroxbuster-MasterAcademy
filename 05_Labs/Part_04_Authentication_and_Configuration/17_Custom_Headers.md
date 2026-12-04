
# Lab 17 — Custom Headers

## 1. Lab Overview

HTTP headers provide additional information about an HTTP request or response.

Web applications frequently use request headers to:

- Identify the client.
- Determine the expected response format.
- Pass application-specific information.
- Control access to certain resources.
- Support authentication and session management.
- Handle API requests.

Feroxbuster allows you to add custom HTTP headers to requests using the `-H` option.

In this lab, you will learn how to configure custom headers, send multiple headers, and investigate how an application responds to different header values.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand HTTP request headers.
- Use the `-H` option.
- Send custom headers with Feroxbuster.
- Configure multiple request headers.
- Understand common headers such as `User-Agent` and `Accept`.
- Investigate application-specific headers.
- Recognize the relationship between custom headers and authentication.
- Validate header behavior using curl.

---

## 2. Lab Environment

For this lab, you will create a controlled HTTP application that checks for a custom request header.

The application will return different responses depending on whether the required header is present.

### 2.1 Create the Lab Directory

```bash
mkdir -p ~/feroxbuster-lab/headers
cd ~/feroxbuster-lab/headers
```

### 2.2 Create the Test Server

```bash
nano header_server.py
```

Add the following code:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer


class HeaderHandler(BaseHTTPRequestHandler):

    def do_GET(self):
        required_header = "X-Lab-Token"
        required_value = "academy-demo"

        received_value = self.headers.get(required_header)

        if received_value != required_value:
            self.send_response(403)
            self.send_header("Content-Type", "text/plain")
            self.end_headers()

            self.wfile.write(b"Access denied: required header missing.")
            return

        body = f"""
        <!DOCTYPE html>
        <html>
        <head>
            <title>Header Lab</title>
        </head>
        <body>
            <h1>Access granted</h1>
            <p>Custom header accepted.</p>
            <p>Requested path: {self.path}</p>
        </body>
        </html>
        """.encode()

        self.send_response(200)
        self.send_header("Content-Type", "text/html")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()

        self.wfile.write(body)

    def log_message(self, format, *args):
        pass


server = HTTPServer(("127.0.0.1", 8002), HeaderHandler)

print("Header test server running at http://127.0.0.1:8002")

server.serve_forever()
```

Save the file.

### 2.3 Start the Server

```bash
python3 header_server.py
```

Keep this terminal running.

### 2.4 Configure the Target

Open another terminal:

```bash
TARGET="http://127.0.0.1:8002"
```

Set the wordlist:

```bash
WORDLIST="$HOME/feroxbuster-lab/wordlists/extended-directories.txt"
```

Create the results directory:

```bash
mkdir -p ~/feroxbuster-lab/results/headers
```

---

## 3. Understanding HTTP Request Headers

An HTTP request contains several components:

- Request method.
- Request path.
- HTTP version.
- Request headers.
- Optional request body.

Example:

```http
GET /admin HTTP/1.1
Host: example.local
User-Agent: Mozilla/5.0
Accept: text/html
Connection: close
```

Each header provides information to the server.

### Common HTTP Headers

| Header | Purpose |
|---|---|
| `Host` | Identifies the target host. |
| `User-Agent` | Identifies the client software. |
| `Accept` | Specifies acceptable response media types. |
| `Authorization` | Carries authentication credentials. |
| `Cookie` | Sends stored cookies to the server. |
| `Referer` | Indicates the referring page. |
| `Origin` | Identifies the origin of a request. |
| `Content-Type` | Describes the media type of request content. |
| `Accept-Language` | Indicates preferred response languages. |

### Example

```http
GET /dashboard HTTP/1.1
Host: example.local
User-Agent: Feroxbuster
Accept: text/html
X-Environment: testing
```

The final header is application-specific.

A server can inspect `X-Environment` and decide how to handle the request.

---

## 4. Use the `-H` Option

Feroxbuster uses `-H` to add custom HTTP headers.

### Basic Syntax

```bash
feroxbuster -u TARGET -w WORDLIST -H "Header: Value"
```

### Example

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -H "X-Lab-Token: academy-demo"
```

The custom header is included in requests sent by Feroxbuster.

The test server checks this header and returns HTTP 200 when its value is correct.

Without the required header, it returns HTTP 403.

### Important

The header name and value must match the server's expected configuration.

Header names are case-insensitive according to HTTP semantics, but header values are interpreted according to the application's implementation.

---

## 5. Compare Requests With and Without Custom Headers

Before running Feroxbuster, use curl to understand the target's behavior.

### Request Without the Header

```bash
curl -i "$TARGET/"
```

Expected behavior:

```http
HTTP/1.0 403 Forbidden
```

The response body contains:

```text
Access denied: required header missing.
```

### Request With the Header

```bash
curl -i "$TARGET/" \
  -H "X-Lab-Token: academy-demo"
```

Expected behavior:

```http
HTTP/1.0 200 OK
```

The response body contains:

```text
Access granted
```

### Request With an Incorrect Value

```bash
curl -i "$TARGET/" \
  -H "X-Lab-Token: incorrect-value"
```

Expected behavior:

```http
HTTP/1.0 403 Forbidden
```

### Analysis

Compare the three requests.

Record:

- HTTP status codes.
- Response messages.
- Header values.
- Differences between successful and unsuccessful requests.

---

## 6. Run Feroxbuster Without Custom Headers

Start with a scan that does not include the required header.

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST"
```

Observe the output.

The application returns HTTP 403 because the required header is missing.

Record the results.

### Questions

- Which status code did the application return?
- Did the application allow access?
- What happened when Feroxbuster did not send the required header?

---

## 7. Run Feroxbuster With a Custom Header

Now repeat the scan with the correct header.

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -H "X-Lab-Token: academy-demo"
```

The server should now accept the header and return HTTP 200 responses.

Save the results:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -H "X-Lab-Token: academy-demo" \
  -o ~/feroxbuster-lab/results/headers/custom-header-scan.txt
```

Inspect the output:

```bash
cat ~/feroxbuster-lab/results/headers/custom-header-scan.txt
```

### Analysis

Compare this scan with the previous one.

Explain why the same wordlist can produce different results when the request headers change.

---

## 8. Send Multiple Custom Headers

An application may require multiple headers.

For example:

```http
X-Lab-Token: academy-demo
X-Environment: testing
Accept: text/html
```

Feroxbuster allows multiple `-H` options.

### Example

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -H "X-Lab-Token: academy-demo" \
  -H "X-Environment: testing" \
  -H "Accept: text/html"
```

Each `-H` option adds a header to the request configuration.

### Another Example

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -H "User-Agent: AcademyScanner/1.0" \
  -H "Accept: application/json" \
  -H "X-Environment: development"
```

### Important

Do not add unnecessary headers without understanding their purpose.

Incorrect or conflicting headers may change application behavior.

---

## 9. Customize the User-Agent Header

The `User-Agent` header identifies the client making the request.

Example:

```http
User-Agent: AcademyScanner/1.0
```

You can configure a custom User-Agent with Feroxbuster:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -H "User-Agent: AcademyScanner/1.0"
```

You can also inspect the header using curl:

```bash
curl -i "$TARGET/" \
  -H "User-Agent: AcademyScanner/1.0"
```

### Why Is This Useful?

Some applications:

- Return different content depending on the client.
- Apply client-specific policies.
- Record User-Agent information in logs.
- Use User-Agent values in application logic.

A custom User-Agent does not automatically provide authentication or bypass access controls.

---

## 10. Customize the Accept Header

The `Accept` header tells the server which response media types the client can process.

### HTML Response Preference

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -H "Accept: text/html"
```

### JSON Response Preference

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -H "Accept: application/json"
```

### Multiple Accepted Formats

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -H "Accept: text/html,application/json"
```

### Analysis

An application may return different representations depending on the `Accept` header.

Investigate the response rather than assuming that the header will always change the output.

---

## 11. Understand Application-Specific Headers

Applications sometimes use custom headers to control access or application behavior.

Examples include:

```http
X-API-Key: example-key
X-Environment: staging
X-Requested-With: XMLHttpRequest
X-Client-Version: 1.0
```

These names are illustrative.

There is no universal meaning for every header beginning with `X-`.

The application determines how custom headers are interpreted.

### Example: API Key Header

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -H "X-API-Key: YOUR_TEST_KEY"
```

This example demonstrates the request structure.

Use only credentials and API keys that you are authorized to use.

### Example: XMLHttpRequest Header

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -H "X-Requested-With: XMLHttpRequest"
```

Some applications distinguish between browser navigation and AJAX requests using this header.

However, this behavior is application-dependent.

---

## 12. Inspect Requests With curl

curl is useful for testing request headers independently of Feroxbuster.

### Display Request and Response Details

```bash
curl -v "$TARGET/" \
  -H "X-Lab-Token: academy-demo"
```

The `-v` option displays detailed connection, request, and response information.

### Display Only Response Headers

```bash
curl -s -D - -o /dev/null "$TARGET/" \
  -H "X-Lab-Token: academy-demo"
```

### Save the Response Body

```bash
curl -s "$TARGET/" \
  -H "X-Lab-Token: academy-demo" \
  -o ~/feroxbuster-lab/results/headers/response.html
```

Inspect the saved response:

```bash
cat ~/feroxbuster-lab/results/headers/response.html
```

### Why Use curl First?

Testing headers with curl helps you:

1. Confirm the target's expected behavior.
2. Verify header names and values.
3. Identify incorrect configurations.
4. Understand response changes.
5. Avoid troubleshooting Feroxbuster and the application simultaneously.

---

## 13. Practical Tasks

Complete these exercises independently.

### Task 1 — Inspect HTTP Headers

Send a request to the local server and identify the HTTP request and response components.

### Task 2 — Test the Required Header

Send a request without `X-Lab-Token`.

Record the response status.

### Task 3 — Send the Correct Header

Send:

```http
X-Lab-Token: academy-demo
```

Record the response status and content.

### Task 4 — Test an Incorrect Value

Change the header value.

Explain why the application rejects the request.

### Task 5 — Run Feroxbuster Without Headers

Run a scan without `-H`.

Save and inspect the output.

### Task 6 — Run Feroxbuster With a Custom Header

Repeat the scan using the correct header.

Compare both outputs.

### Task 7 — Send Multiple Headers

Add at least three custom headers to a Feroxbuster command.

Explain the purpose of each header.

### Task 8 — Change the User-Agent

Run a scan using a custom User-Agent.

Explain what the header communicates.

### Task 9 — Change the Accept Header

Test different accepted media types with curl.

Observe whether the application changes its response.

### Task 10 — Document Your Findings

Create a report containing:

- Target URL.
- Headers tested.
- Header values.
- Commands executed.
- HTTP status codes.
- Response differences.
- Feroxbuster scan results.
- Final working configuration.

---

## 14. Knowledge Check

Answer these questions before continuing.

1. What is an HTTP request header?
2. What does the Feroxbuster `-H` option do?
3. How can you send multiple custom headers?
4. What is the purpose of the `User-Agent` header?
5. What does the `Accept` header communicate?
6. What is the purpose of the `Authorization` header?
7. What is the difference between a request header and a response header?
8. Why might an application return HTTP 403 without a required custom header?
9. Does changing the User-Agent automatically authenticate a request?
10. Why should headers be tested with curl before running a large scan?
11. Are all headers beginning with `X-` standardized?
12. Why must custom header values be based on the target application's actual requirements?

---

## 15. Lab Completion Criteria

This lab is complete when:

- You understand HTTP request headers.
- You can use Feroxbuster's `-H` option.
- You can send multiple custom headers.
- You have tested a custom User-Agent.
- You have tested different Accept headers.
- You have inspected request behavior with curl.
- You have compared scans with and without custom headers.
- You understand how application-specific headers affect requests.
- You can document a working header configuration.

---

## 16. Next Lab

**Lab 18 — Cookie-Based Authentication**

In the next lab, you will learn how HTTP cookies are used to maintain application sessions and how to configure Feroxbuster to send cookies during content discovery.

Topics include:

- Understanding HTTP cookies.
- Session cookies.
- Cookie request headers.
- Inspecting cookies with browser developer tools.
- Sending cookies with Feroxbuster.
- Testing authenticated and unauthenticated requests.
- Understanding session expiration.
- Handling sensitive session information safely.

---

## References

- [Feroxbuster — Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster — Command Line Documentation](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [MDN — HTTP Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers)
- [MDN — HTTP Messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Messages)
- [curl — Official Documentation](https://curl.se/docs/)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
