
# Lab 20 — Proxy Configuration

## 1. Lab Overview

An HTTP proxy acts as an intermediary between a client and a destination server.

During web application assessments, proxies are useful for inspecting HTTP requests and responses, troubleshooting application behavior, and understanding how automated tools communicate with a target.

Feroxbuster can route requests through an HTTP proxy. This makes it possible to inspect its traffic using tools such as Burp Suite.

In this lab, you will configure a local proxy, route Feroxbuster traffic through it, and inspect the requests generated during content discovery.

### Learning Objectives

By the end of this lab, you should be able to:

- Explain how HTTP proxies work.
- Understand forward proxies in web testing.
- Configure Feroxbuster to use a proxy.
- Route requests through Burp Suite.
- Inspect Feroxbuster traffic.
- Understand the difference between a normal proxy and a replay proxy.
- Troubleshoot proxy connectivity.
- Recognize the security implications of proxy configuration.

---

## 2. Lab Environment

This lab uses a local web server and Burp Suite.

### Components

| Component | Purpose |
|---|---|
| Feroxbuster | Content discovery |
| Burp Suite | HTTP proxy and traffic inspection |
| Python HTTP Server | Local target |
| Browser | Optional proxy interface testing |

### Target

```text
http://127.0.0.1:8000
```

This is the local website created in the earlier labs.

### 2.1 Start the Local Web Server

Open a terminal:

```bash
cd ~/feroxbuster-lab/public
python3 -m http.server 8000 --bind 127.0.0.1
```

Keep the server running.

### 2.2 Verify the Target

Open another terminal:

```bash
curl -i http://127.0.0.1:8000/
```

You should receive an HTTP response from the local server.

### 2.3 Start Burp Suite

1. Open Burp Suite.
2. Select **Proxy**.
3. Open **Proxy settings**.
4. Find the proxy listener configuration.
5. Verify that a listener is running on:

   ```text
   127.0.0.1:8080
   ```

6. If necessary, create a listener using that address and port.

Keep Burp Suite running.

---

## 3. Understand HTTP Proxies

A proxy receives a request from a client and forwards it to another server.

Without a proxy, the communication path is:

```text
Feroxbuster
     |
     | HTTP Request
     v
Target Web Server
     |
     | HTTP Response
     v
Feroxbuster
```

With a proxy, the communication path becomes:

```text
Feroxbuster
     |
     | HTTP Request
     v
HTTP Proxy
     |
     | Forwarded Request
     v
Target Web Server
     |
     | HTTP Response
     v
HTTP Proxy
     |
     | Forwarded Response
     v
Feroxbuster
```

The proxy provides an inspection point between Feroxbuster and the target.

### Why Use a Proxy?

Proxies are useful for:

- Inspecting HTTP requests.
- Examining response headers.
- Reviewing response bodies.
- Understanding redirects.
- Troubleshooting authentication.
- Investigating unexpected responses.
- Observing how automated tools interact with an application.

### Important

A proxy does not automatically make a scan authenticated or authorized.

Authentication must still be configured separately when required.

---

## 4. Configure Feroxbuster with a Proxy

Feroxbuster supports proxy configuration through:

```text
--proxy <PROXY>
```

### Basic Syntax

```bash
feroxbuster -u TARGET \
  -w WORDLIST \
  --proxy PROXY_URL
```

### Example

Route a scan through Burp Suite:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  --proxy http://127.0.0.1:8080
```

Feroxbuster sends its requests through the configured proxy.

### Important

The proxy URL must match the listener address and port configured in Burp Suite.

If Burp Suite is listening on another port, update the command accordingly.

---

## 5. Inspect Requests in Burp Suite

After starting the Feroxbuster scan:

1. Return to Burp Suite.
2. Open **Proxy → Intercept**.
3. Observe the incoming request.
4. If interception is enabled, the request may pause until you forward it.
5. Select **Forward** to allow the request to continue.
6. Open **Proxy → HTTP history** to review captured traffic.

You may see requests similar to:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: feroxbuster/...
```

The exact headers can vary by Feroxbuster version and configuration.

### What to Inspect

Pay attention to:

- HTTP method.
- Requested path.
- Host header.
- User-Agent.
- Response status.
- Response headers.
- Response body.
- Redirect behavior.

### Tip

For a large scan, Burp Suite can collect many requests quickly.

Use HTTP history and filters to focus on relevant traffic rather than manually inspecting every request.

---

## 6. Use Burp Suite HTTP History

HTTP history allows you to review requests and responses that passed through the proxy.

### Procedure

1. Run a short Feroxbuster scan.
2. Open **Proxy → HTTP history**.
3. Locate requests sent to `127.0.0.1:8000`.
4. Select an individual request.
5. Inspect the request and response panels.
6. Compare different discovered paths.

### Example Requests

```http
GET /about.html HTTP/1.1
Host: 127.0.0.1:8000
```

```http
GET /docs/ HTTP/1.1
Host: 127.0.0.1:8000
```

```http
GET /admin/ HTTP/1.1
Host: 127.0.0.1:8000
```

The actual requests depend on the wordlist and scan configuration.

### Analysis

Identify at least three requests generated by Feroxbuster.

For each request, record:

- Requested path.
- HTTP response status.
- Response size.
- Any interesting response headers.

---

## 7. Use Feroxbuster's Burp Shortcut

Feroxbuster also provides a Burp-specific option:

```text
--burp
```

This option configures the proxy as:

```text
http://127.0.0.1:8080
```

It also enables insecure TLS certificate handling.

### Example

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  --burp
```

This is a convenient shortcut when Burp Suite uses its default local listener.

### Important

The `--burp` option is not simply another name for `--proxy`.

It also changes TLS certificate verification behavior.

Use it only when you understand and accept that behavior in your testing environment.

---

## 8. Configure an Alternative Proxy

You can use `--proxy` with another compatible HTTP proxy.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  --proxy http://127.0.0.1:8888
```

The proxy must be running and listening on the specified address and port.

### Verify the Proxy Listener

On Linux, you can inspect listening TCP ports:

```bash
ss -lnt
```

Look for the configured proxy port.

### Troubleshooting

If Feroxbuster cannot connect to the proxy, check:

- Is the proxy process running?
- Is the listener enabled?
- Is the IP address correct?
- Is the port correct?
- Is the proxy configured to accept local connections?
- Is another application already using the port?

---

## 9. Understand the Replay Proxy

Feroxbuster also supports:

```text
--replay-proxy
```

A replay proxy is different from the normal proxy option.

### Normal Proxy

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  --proxy http://127.0.0.1:8080
```

The normal proxy routes the scan's requests through the configured proxy.

### Replay Proxy

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  --replay-proxy http://127.0.0.1:8080
```

The replay proxy receives only requests that pass Feroxbuster's filtering process.

This is useful when you want to forward selected findings to another tool for closer inspection.

### Replay Status Codes

You can control which response status codes are sent to the replay proxy with:

```text
--replay-codes
```

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  --replay-proxy http://127.0.0.1:8080 \
  --replay-codes 200,301,302
```

This example forwards matching responses according to the configured replay status codes.

### Comparison

| Option | Behavior |
|---|---|
| `--proxy` | Routes scan requests through a proxy. |
| `--burp` | Uses the default Burp proxy configuration and insecure TLS handling. |
| `--replay-proxy` | Sends selected, unfiltered requests to a proxy. |
| `--replay-codes` | Controls status codes eligible for replay. |

---

## 10. Proxy Configuration with Authentication

Proxy authentication and target application authentication are separate concepts.

### Target Authentication

Target authentication provides access to protected application resources.

Examples:

- Session cookies.
- Authorization headers.
- Application-specific tokens.

### Proxy Authentication

Proxy authentication controls whether a client is allowed to use the proxy itself.

A proxy may require credentials before forwarding requests.

Do not assume that a target application's cookie authenticates you to the proxy.

Likewise, proxy credentials do not authenticate you to the target application.

If your proxy requires authentication, consult its documentation and the Feroxbuster version's supported proxy configuration.

---

## 11. Troubleshoot Common Proxy Problems

### Problem 1 — Connection Refused

Example:

```text
Connection refused
```

Possible causes:

- Burp Suite is not running.
- The proxy listener is disabled.
- The configured port is incorrect.
- The listener is bound to another interface.

Check the listener:

```bash
ss -lnt
```

### Problem 2 — No Requests Appear in Burp Suite

Possible causes:

- Feroxbuster is not using the proxy.
- The proxy address is incorrect.
- The scan has not started successfully.
- Burp Suite is filtering the displayed traffic.

Verify the Feroxbuster command and inspect Burp Suite's HTTP history.

### Problem 3 — Requests Are Stuck

If interception is enabled, requests may wait for manual forwarding.

Open the Intercept tab and forward the pending requests, or disable interception while continuing to collect traffic in HTTP history.

### Problem 4 — HTTPS Certificate Errors

HTTPS interception can involve certificates generated by the proxy.

A client that does not trust the proxy's certificate may reject the connection.

Feroxbuster's `--insecure` option disables TLS certificate verification.

Use it only in a controlled testing environment.

### Problem 5 — Slow Scans

A proxy can add latency and become a bottleneck.

Consider:

- Reducing the thread count.
- Using a smaller wordlist.
- Disabling unnecessary interception.
- Inspecting only relevant requests.
- Checking the proxy's resource usage.

---

## 12. Practical Tasks

Complete these exercises independently.

### Task 1 — Verify the Proxy

Start Burp Suite and confirm that its listener is available on `127.0.0.1:8080`.

### Task 2 — Verify the Target

Start the local Python web server and request its homepage.

### Task 3 — Run a Direct Scan

Run a short Feroxbuster scan without a proxy.

Save the output.

### Task 4 — Run a Proxied Scan

Repeat the scan using:

```text
--proxy http://127.0.0.1:8080
```

### Task 5 — Inspect HTTP History

Find at least three requests generated by Feroxbuster.

Record their paths and response codes.

### Task 6 — Test the Burp Shortcut

Repeat the scan using:

```text
--burp
```

Observe how traffic appears in Burp Suite.

### Task 7 — Test Replay Proxy

Run a scan using:

```text
--replay-proxy
```

Compare the requests visible in Burp Suite with those from a normal proxy scan.

### Task 8 — Test Replay Status Codes

Use:

```text
--replay-codes 200,301,302
```

Observe which responses are forwarded.

### Task 9 — Investigate a Proxy Error

Stop Burp Suite and attempt a proxied scan.

Record the error.

Restart Burp Suite and verify that the scan works again.

### Task 10 — Document Your Findings

Create a report containing:

- Target URL.
- Proxy address.
- Feroxbuster command.
- Number of requests inspected.
- Example request and response.
- Normal proxy observations.
- Replay proxy observations.
- Troubleshooting results.

---

## 13. Knowledge Check

Answer these questions before continuing.

1. What is an HTTP proxy?
2. How does a proxy change the communication path?
3. Why are proxies useful during web application assessments?
4. What does Feroxbuster's `--proxy` option do?
5. What does the `--burp` option configure?
6. Why does `--burp` also affect TLS verification?
7. What is the difference between `--proxy` and `--replay-proxy`?
8. What does `--replay-codes` control?
9. Why might requests not appear in Burp Suite?
10. What happens when Burp Suite interception is enabled?
11. What is the difference between proxy authentication and target authentication?
12. Why should TLS verification not be disabled unnecessarily?

---

## 14. Lab Completion Criteria

This lab is complete when:

- You understand the role of an HTTP proxy.
- You have configured Burp Suite.
- You have routed Feroxbuster traffic through a proxy.
- You have inspected HTTP requests and responses.
- You understand the `--burp` shortcut.
- You understand replay proxy behavior.
- You have tested replay status codes.
- You can troubleshoot basic proxy connectivity problems.
- You can explain the difference between proxy and target authentication.

---

## 15. Next Lab

**Lab 21 — TLS and HTTPS**

In the next lab, you will explore how Feroxbuster interacts with HTTPS targets.

Topics include:

- Understanding TLS.
- HTTP versus HTTPS.
- TLS certificate validation.
- Self-signed certificates.
- Certificate verification errors.
- The `--insecure` option.
- HTTPS discovery through a local test environment.
- Secure assessment practices.

---

## References

- [Feroxbuster — Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster — Command Line Documentation](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Burp Suite Documentation — Proxy](https://portswigger.net/burp/documentation/desktop/tools/proxy)
- [MDN — Proxy Servers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Proxy_servers_and_tunneling)
- [OWASP — Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
