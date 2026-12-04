
# 22. Proxy Integration and Request Inspection

## Learning Objectives

By the end of this lesson, you will be able to:

- Understand how HTTP proxies work.
- Configure Burp Suite as a proxy for Feroxbuster.
- Use `--proxy` and `--burp`.
- Understand the difference between a regular proxy and a replay proxy.
- Inspect HTTP requests and responses in Burp Suite.
- Analyze request methods, headers, cookies, and response codes.
- Troubleshoot common proxy integration problems.
- Perform a controlled proxy-based scanning exercise against a local application.

---

## 1. What Is an HTTP Proxy?

An HTTP proxy is an intermediary between a client and a server.

Normally, an application communicates directly with a web server:

```text
Feroxbuster
     |
     v
Web Server
```

When a proxy is configured, the communication path changes:

```text
Feroxbuster
     |
     v
HTTP Proxy
     |
     v
Web Server
```

The proxy receives requests from Feroxbuster and forwards them to the target server.

It can also receive server responses and forward them back to Feroxbuster.

This allows you to inspect communication between the client and server.

### Why Use a Proxy?

A proxy is useful when you need to:

- Inspect HTTP requests.
- Examine response headers.
- Analyze cookies and authentication.
- Understand redirects.
- Troubleshoot unexpected responses.
- Investigate application behavior.
- Observe requests generated during content discovery.

A proxy does not automatically make a scan more accurate. It provides visibility into the HTTP communication.

---

## 2. Understanding Burp Suite

[Burp Suite](https://portswigger.net/burp) is a web application security testing platform.

It includes several tools for inspecting and analyzing HTTP traffic.

Important Burp components include:

| Component | Purpose |
|---|---|
| Proxy | Intercepts and records HTTP traffic |
| HTTP history | Displays previously observed requests and responses |
| Repeater | Allows manual modification and resending of requests |
| Intruder | Automates customized request attacks and testing |
| Decoder | Encodes and decodes data |
| Comparer | Compares requests and responses |
| Logger | Provides additional traffic visibility |

For this lesson, the most important components are:

- Proxy
- HTTP history
- Repeater

### 2.1 Burp Proxy

Burp Proxy acts as an intermediary between your testing tool and the target application.

When Feroxbuster sends a request through Burp, the request can appear in Burp's HTTP history.

Example:

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: feroxbuster/2.14.0
Accept: */*
```

You can inspect:

- HTTP method.
- Requested path.
- Headers.
- Cookies.
- Query parameters.
- Response status.
- Response headers.
- Response body.

This information helps explain what happened during a scan.

### 2.2 HTTP History

HTTP history stores requests and responses observed by Burp Proxy.

You can use it to:

1. Select a request.
2. Inspect the request headers.
3. Inspect the response.
4. Identify redirects.
5. Compare different requests.
6. Send a request to Repeater for further analysis.

HTTP history is particularly useful when Feroxbuster produces unexpected results.

---

## 3. Understanding Proxy Listeners

A proxy listener is the network address and port where a proxy accepts connections.

Burp Suite commonly uses:

```text
127.0.0.1:8080
```

This means:

| Component | Value |
|---|---|
| IP address | `127.0.0.1` |
| Port | `8080` |
| Protocol | HTTP |

The address `127.0.0.1` refers to the local machine.

### 3.1 Check Burp Proxy Listener

In Burp Suite:

1. Open Burp Suite.
2. Navigate to **Proxy**.
3. Open **Proxy settings**.
4. Find the **Proxy listeners** section.
5. Verify that a listener is running on `127.0.0.1:8080`.

Your configuration should resemble:

```text
Proxy Listener

Interface: 127.0.0.1:8080
Running: Yes
```

The exact interface may differ depending on your configuration.

### Important

The listener must be running before Feroxbuster can communicate through it.

If the listener is disabled or configured on another port, the proxy connection may fail.

---

## 4. Configuring Feroxbuster to Use a Proxy

Feroxbuster provides the following option:

```bash
-p, --proxy <PROXY>
```

It supports proxy URLs such as:

```text
http://host:port
https://host:port
socks5://host:port
socks5h://host:port
```

### 4.1 Basic Proxy Configuration

Example using a local Burp listener:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --proxy http://127.0.0.1:8080
```

The traffic follows this path:

```text
Feroxbuster
     |
     | HTTP request
     v
Burp Suite
     |
     | Forwarded request
     v
Local API Server
     |
     | HTTP response
     v
Burp Suite
     |
     | Forwarded response
     v
Feroxbuster
```

Open Burp's HTTP history to inspect the requests.

### 4.2 Using the Short Option

The same configuration can be written using `-p`:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -p http://127.0.0.1:8080
```

Both options configure the regular request proxy.

---

## 5. Using the `--burp` Shortcut

Feroxbuster provides a dedicated shortcut:

```bash
--burp
```

It configures:

```text
--proxy http://127.0.0.1:8080
--insecure
```

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --burp
```

This is equivalent to:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --proxy http://127.0.0.1:8080 \
  --insecure
```

### Why Does `--burp` Enable `--insecure`?

When inspecting HTTPS traffic, Burp may present a certificate generated by its own certificate authority.

Feroxbuster may not trust that certificate automatically.

The `--insecure` option disables TLS certificate validation for the client connection.

This allows the connection to work in common Burp testing configurations.

However, disabling certificate validation weakens TLS security.

**Use this only in controlled testing environments.**

Do not use it as a general solution for production connections.

### 5.1 `--burp` vs `--proxy`

| Option | Behavior |
|---|---|
| `--proxy` | Uses the specified proxy |
| `--burp` | Uses Burp at `127.0.0.1:8080` and enables insecure TLS |
| `--insecure` | Disables TLS certificate validation |

Important:

`--burp` cannot be combined with an independently specified `--proxy` or `--insecure` option because the shortcut already configures them.

---

## 6. Understanding HTTPS Proxying

HTTP and HTTPS proxying have an important difference.

With HTTPS, the client normally establishes a secure TLS connection with the destination server.

When an intercepting proxy is involved, the proxy can inspect HTTPS traffic by acting as a TLS intermediary.

A simplified representation:

```text
Feroxbuster
     |
     | TLS connection
     v
Burp Suite
     |
     | TLS connection
     v
HTTPS Server
```

Burp uses its own certificate authority to generate certificates for intercepted HTTPS sites.

### 6.1 Burp CA Certificate

For browser-based testing, Burp's CA certificate can be installed and trusted in the browser.

This allows the browser to trust certificates generated by Burp.

For Feroxbuster, you have two common approaches:

1. Use `--burp` or `--insecure` in an isolated testing environment.
2. Configure a trusted certificate using Feroxbuster's certificate options when appropriate.

Feroxbuster also supports:

```bash
--server-certs <PEM|DER>
```

This option allows you to provide custom root certificates for servers with certificates that are not otherwise trusted.

Do not confuse trusting Burp's CA with disabling certificate validation. They are different approaches.

---

## 7. Understanding Replay Proxies

Feroxbuster supports another proxy-related feature:

```bash
-P, --replay-proxy <REPLAY_PROXY>
```

A replay proxy works differently from the regular proxy.

### Regular Proxy

```text
Feroxbuster
     |
     v
Proxy
     |
     v
Target
```

All applicable scan requests pass through the configured proxy.

### Replay Proxy

```text
                 +------------------+
                 |                  |
                 v                  |
Feroxbuster --> Target              |
     |                              |
     | Unfiltered response          |
     v                              |
Replay Proxy <----------------------+
```

The replay proxy receives only requests that meet the replay conditions.

This is useful when you want to send interesting results to another inspection tool without routing every scan request through it.

### 7.1 Configure a Replay Proxy

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --replay-proxy http://127.0.0.1:8080
```

### 7.2 Replay Status Codes

Feroxbuster also provides:

```bash
-R, --replay-codes <REPLAY_CODE>
```

This controls which status codes are sent through the replay proxy.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --replay-proxy http://127.0.0.1:8080 \
  --replay-codes 200 301 302
```

This example forwards matching responses to the replay proxy.

By default, the replay codes follow the configured status-code values.

### 7.3 Regular Proxy vs Replay Proxy

| Feature | Regular Proxy | Replay Proxy |
|---|---|---|
| Option | `-p` / `--proxy` | `-P` / `--replay-proxy` |
| Traffic | All scan requests | Only qualifying requests |
| Main purpose | Inspect general traffic | Forward interesting findings |
| Status filtering | Not its defining purpose | Supports `--replay-codes` |

Do not confuse these two options.

---

## 8. Inspecting Requests in Burp Suite

Once Feroxbuster is configured to use Burp, you can inspect the generated requests.

### 8.1 Example Request

Suppose Feroxbuster requests:

```text
http://127.0.0.1:8000/api/v1/products
```

Burp may show:

```http
GET /api/v1/products HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: feroxbuster/2.14.0
Accept: */*
```

Let's examine the important fields.

| Field | Meaning |
|---|---|
| GET | HTTP method |
| `/api/v1/products` | Requested path |
| Host | Destination host |
| User-Agent | Client identification |
| Accept | Accepted response formats |

### 8.2 Inspecting Request Headers

Headers provide additional information about a request.

Examples:

```http
Accept: application/json
Authorization: Bearer example-token
Content-Type: application/json
User-Agent: feroxbuster/2.14.0
```

You can configure custom headers in Feroxbuster:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -H 'Accept: application/json' \
  -H 'X-Test-Environment: local'
```

Burp allows you to verify whether these headers are actually being sent.

### 8.3 Inspecting Cookies

Cookies can maintain application sessions.

Example:

```http
Cookie: session=local-test-session
```

Feroxbuster can send cookies with:

```bash
-b, --cookies
```

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -b 'session=local-test-session' \
  --proxy http://127.0.0.1:8080
```

Burp lets you verify that the cookie appears in the request.

Never expose real session cookies in screenshots, public repositories, or shared logs.

---

## 9. Inspecting Responses

Requests are only half of the communication.

You should also examine the server responses.

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 42
```

Response body:

```json
{
  "status": "success",
  "message": "Products returned"
}
```

Important response details:

| Field | What to Inspect |
|---|---|
| Status code | Whether the request succeeded |
| Content-Type | Response format |
| Content-Length | Response size |
| Location | Redirect destination |
| Set-Cookie | Session changes |
| Server | Server identification, if disclosed |
| Body | Actual returned content |

### 9.1 Why Response Inspection Matters

Consider two requests:

Request A:

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:8000
```

Response A:

```http
HTTP/1.1 403 Forbidden
```

Request B:

```http
GET /missing HTTP/1.1
Host: 127.0.0.1:8000
```

Response B:

```http
HTTP/1.1 404 Not Found
```

These responses are different.

The first suggests access is forbidden. The second indicates the requested resource was not found.

Burp allows you to inspect the complete response rather than relying only on Feroxbuster's terminal output.

---

## 10. Using Burp Repeater

Burp Repeater allows you to modify and resend an individual HTTP request.

A typical workflow:

1. Open Burp HTTP history.
2. Select a request generated by Feroxbuster.
3. Send it to Repeater.
4. Open the Repeater tab.
5. Modify a request parameter or header.
6. Send the request.
7. Inspect the response.

Example original request:

```http
GET /api/v1/products?page=1 HTTP/1.1
Host: 127.0.0.1:8000
```

Modified request:

```http
GET /api/v1/products?page=2 HTTP/1.1
Host: 127.0.0.1:8000
```

You can compare the responses to understand whether the application behaves differently.

### Important Distinction

Feroxbuster is designed for automated content discovery.

Burp Repeater is designed for manual request analysis.

They complement each other:

```text
Feroxbuster
     |
     | Discovers paths
     v
Burp Proxy
     |
     | Records requests
     v
Burp Repeater
     |
     | Manual testing
     v
Response Analysis
```

---

## 11. Practical Lab: Feroxbuster + Burp Suite

In this lab, you will route Feroxbuster traffic through Burp and inspect the resulting requests.

### Lab Requirements

- Feroxbuster installed.
- Burp Suite installed.
- Python 3 installed.
- A local HTTP server.
- A wordlist.

All testing will be performed against localhost.

### 11.1 Start the Local API Server

You can reuse the Python API server from Lesson 21.

Start it:

```bash
python3 server.py
```

The server should be available at:

```text
http://127.0.0.1:8000
```

Verify it:

```bash
curl http://127.0.0.1:8000/api/health
```

Expected response:

```json
{
  "status": "healthy"
}
```

### 11.2 Start Burp Suite

Open Burp Suite.

Navigate to:

```text
Proxy > Proxy settings
```

Verify that the listener is running at:

```text
127.0.0.1:8080
```

For this lab, configure Burp Proxy interception to **off**.

This allows Feroxbuster to continue scanning without waiting for manual approval of each request.

Burp will still record the traffic in HTTP history.

### 11.3 Create a Wordlist

Create `proxy-wordlist.txt`:

```text
api
api/v1
api/v1/products
api/v1/users
api/v1/search
api/health
admin
docs
swagger
```

### 11.4 Run Feroxbuster Through Burp

Execute:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w proxy-wordlist.txt \
  --no-recursion \
  --proxy http://127.0.0.1:8080
```

Alternatively:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w proxy-wordlist.txt \
  --no-recursion \
  --burp
```

Both configurations use the default local Burp listener.

### 11.5 Inspect HTTP History

In Burp Suite:

1. Open **Proxy**.
2. Select **HTTP history**.
3. Locate the requests generated by Feroxbuster.
4. Select a request.
5. Inspect the request tab.
6. Inspect the response tab.

You should be able to identify:

- Requested path.
- HTTP method.
- Host header.
- User-Agent.
- Response status.
- Content-Type.
- Response body.

### 11.6 Inspect a Query Parameter

Run:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w proxy-wordlist.txt \
  --no-recursion \
  -Q page=2 \
  -Q limit=5 \
  --proxy http://127.0.0.1:8080
```

In Burp, inspect the request URL.

You should see the query parameters included in the request.

### 11.7 Inspect Custom Headers

Run:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w proxy-wordlist.txt \
  --no-recursion \
  -H 'Accept: application/json' \
  -H 'X-Test-Environment: local' \
  --proxy http://127.0.0.1:8080
```

Inspect the request headers in Burp.

Verify that both custom headers are present.

### 11.8 Compare Requests in Repeater

1. Select a request from HTTP history.
2. Send it to Repeater.
3. Change a query parameter.
4. Send the modified request.
5. Compare the response.

For example, change:

```text
?page=1
```

to:

```text
?page=3
```

Observe how the local API responds.

### 11.9 Record Your Findings

Create a small report:

| Test | Expected Observation |
|---|---|
| Basic proxy scan | Requests appear in HTTP history |
| Query parameter scan | Query parameters appear in the URL |
| Custom header scan | Custom headers appear in the request |
| Repeater test | Modified requests produce inspectable responses |

The goal is to connect Feroxbuster's scan output with the actual HTTP communication.

---

## 12. Troubleshooting Common Proxy Problems

### Problem 1: Connection Refused

Example:

```text
Connection refused
```

Possible causes:

- Burp is not running.
- Proxy listener is disabled.
- Incorrect proxy port.
- Incorrect listener address.

Check:

```text
127.0.0.1:8080
```

Verify the listener configuration.

### Problem 2: Feroxbuster Hangs

Possible cause:

Burp Proxy interception is enabled.

When interception is enabled, Burp may pause requests until you manually forward them.

Solution:

Turn interception off:

```text
Proxy > Intercept > Intercept is off
```

### Problem 3: HTTPS Certificate Errors

Possible cause:

Feroxbuster does not trust the certificate presented during HTTPS interception.

Possible solutions:

- Configure a trusted certificate.
- Use `--server-certs` with an appropriate CA certificate.
- Use `--insecure` only in a controlled testing environment.

### Problem 4: Requests Do Not Appear in HTTP History

Check:

1. Is Feroxbuster using the correct proxy address?
2. Is the Burp listener running?
3. Is the scan actually generating requests?
4. Are you viewing the correct HTTP history?
5. Is another proxy configuration interfering?

### Problem 5: Localhost Traffic Is Not Reaching the Target

Check the proxy and target addresses separately.

For this lab:

```text
Target: 127.0.0.1:8000
Proxy:  127.0.0.1:8080
```

The target and proxy use different ports.

If Feroxbuster runs inside WSL while Burp runs on Windows, `127.0.0.1` may not refer to the same network namespace in every configuration.

In that situation, verify the WSL-to-Windows networking configuration and use an address reachable from the Feroxbuster environment.

---

## 13. Common Mistakes

### Mistake 1: Confusing Regular Proxy and Replay Proxy

Incorrect assumption:

```bash
-P http://127.0.0.1:8080
```

is equivalent to:

```bash
-p http://127.0.0.1:8080
```

They are not equivalent.

- `-p` routes normal scan traffic through a proxy.
- `-P` forwards qualifying requests through a replay proxy.

### Mistake 2: Leaving Interception Enabled

When Burp pauses every request, Feroxbuster may appear to stop.

Disable interception when you want automated scanning to continue.

### Mistake 3: Using the Wrong Port

A proxy listener may use port 8081 or another custom port.

Always check the actual listener configuration.

### Mistake 4: Disabling TLS Validation Everywhere

Using `--insecure` permanently is not a good security practice.

Only use it when the testing environment requires it.

### Mistake 5: Assuming Burp Changes Feroxbuster's Findings

Burp is an inspection layer.

It does not automatically improve wordlists, discover hidden paths, or fix incorrect scan settings.

### Mistake 6: Ignoring Response Bodies

A status code alone may not explain application behavior.

Inspect the response headers and body to understand what happened.

---

## 14. Best Practices

1. Verify the proxy listener before starting a scan.
2. Use a local lab to learn proxy integration.
3. Keep Burp interception disabled during automated scans unless manual interception is intentional.
4. Use HTTP history to inspect generated requests.
5. Use Repeater for controlled manual testing.
6. Understand the difference between `--proxy` and `--replay-proxy`.
7. Verify the actual HTTP method and headers.
8. Inspect response bodies when status codes are ambiguous.
9. Protect session cookies and authentication tokens.
10. Avoid disabling TLS validation outside controlled testing.
11. Keep scan scope limited to authorized targets.
12. Document unexpected responses instead of immediately assuming a vulnerability exists.

---

## 15. Knowledge Check

Answer these questions before moving to the next lesson.

### Question 1

What is the main purpose of an HTTP proxy?

### Question 2

Which Feroxbuster option configures a regular proxy?

A. `-P`

B. `-p`

C. `-Q`

D. `-H`

### Question 3

What does `--burp` configure?

### Question 4

What is the difference between:

```bash
--proxy http://127.0.0.1:8080
```

and:

```bash
--replay-proxy http://127.0.0.1:8080
```

### Question 5

Why might Feroxbuster appear to hang when Burp Proxy interception is enabled?

### Question 6

What information can you inspect in Burp HTTP history?

### Question 7

What is the purpose of Burp Repeater?

### Question 8

Why should `--insecure` not be used as a general production configuration?

### Practical Challenge

Complete the following tasks:

1. Start the local API server.
2. Start Burp Suite.
3. Verify the proxy listener.
4. Route Feroxbuster through Burp.
5. Locate the generated requests in HTTP history.
6. Identify the User-Agent header.
7. Identify the response status of `/api/health`.
8. Send one request to Repeater.
9. Modify a query parameter.
10. Compare the original and modified responses.

Write a short report explaining what you observed.

---

## 16. Essential Commands

| Purpose | Command |
|---|---|
| Configure a proxy | `-p http://127.0.0.1:8080` |
| Configure a proxy using long option | `--proxy http://127.0.0.1:8080` |
| Use Burp shortcut | `--burp` |
| Disable TLS validation | `--insecure` |
| Configure replay proxy | `-P http://127.0.0.1:8080` |
| Configure replay status codes | `-R 200 301 302` |
| Add a custom header | `-H 'Accept: application/json'` |
| Add a custom User-Agent | `-a 'My-Test-Agent'` |

---

## 17. Lesson Summary

In this lesson, you learned how to integrate Feroxbuster with an HTTP proxy.

You explored:

- HTTP proxy fundamentals.
- Burp Suite Proxy.
- Proxy listeners.
- The `-p` / `--proxy` option.
- The `--burp` shortcut.
- HTTPS interception and certificate validation.
- Replay proxies.
- The `-P` / `--replay-proxy` option.
- Replay status codes.
- Request and response inspection.
- Burp HTTP history.
- Burp Repeater.
- Proxy troubleshooting.

The most important distinction:

**Feroxbuster discovers resources. Burp Suite helps you inspect the HTTP communication generated during that process.**

Learning to use both tools together gives you a clearer understanding of how web applications respond to automated discovery requests.

---

## 18. Next Lesson

**Lesson 23 — TLS, Certificates, and Secure Connection Handling**

In the next lesson, you will learn:

- How HTTPS and TLS work.
- How certificates are validated.
- What self-signed certificates are.
- How Feroxbuster handles certificate validation.
- The purpose of `--insecure`.
- The use of `--server-certs`.
- How to troubleshoot TLS-related connection errors.

---

## References

- [Feroxbuster Official Command-Line Documentation](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster Official GitHub Repository](https://github.com/epi052/feroxbuster)
- [Feroxbuster README — Proxy Examples](https://github.com/epi052/feroxbuster/blob/main/README.md)
- [PortSwigger — Burp Suite Documentation](https://portswigger.net/burp/documentation)
- [PortSwigger — Burp Proxy](https://portswigger.net/burp/documentation/desktop/tools/proxy)
- [PortSwigger — Burp Repeater](https://portswigger.net/burp/documentation/desktop/tools/repeater)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
