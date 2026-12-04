
# 03 — Request Response Lifecycle

## Introduction

Every Feroxbuster scan involves communication between the scanning tool and a target web server.

Understanding the HTTP request-response lifecycle is essential for interpreting scan results, diagnosing unexpected behavior, and identifying resources accurately.

In this lesson, we will follow a candidate URL from request preparation through HTTP communication, response processing, and result evaluation.

The focus is not simply on HTTP syntax. We will examine how each stage contributes to the overall content discovery workflow.

---

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain the HTTP request-response lifecycle.
- Understand how Feroxbuster prepares requests.
- Identify important HTTP request components.
- Explain how a web server processes incoming requests.
- Interpret HTTP response components.
- Understand redirects, cookies, and response headers.
- Recognize common network and HTTP errors.
- Analyze the relationship between HTTP responses and Feroxbuster findings.

---

## 1. Understanding the Request-Response Model

HTTP follows a request-response communication model.

A client sends a request to a server, and the server returns a response.

In a Feroxbuster scan:

- Feroxbuster acts as the HTTP client.
- The target web application acts as the HTTP server.
- Candidate paths become request destinations.
- Server responses provide information about those paths.

### Basic Communication Flow

```text
+----------------------+
|     Feroxbuster      |
|      HTTP Client     |
+----------------------+
           |
           | HTTP Request
           v
+----------------------+
|    Web Application   |
|      HTTP Server     |
+----------------------+
           |
           | HTTP Response
           v
+----------------------+
| Response Processing  |
|   and Evaluation     |
+----------------------+
```

This model is the foundation of web content discovery.

---

## 2. Lifecycle Overview

A candidate request can be understood through the following stages:

1. Candidate URL selection
2. Request preparation
3. HTTP request transmission
4. Server-side request processing
5. HTTP response generation
6. Response reception
7. Response analysis
8. Filtering and result handling

### Complete Lifecycle

```text
       Candidate Path
             |
             v
      URL Construction
             |
             v
      Request Preparation
             |
             v
      HTTP Transmission
             |
             v
       Web Server
             |
             v
    Application Processing
             |
             v
      Response Generation
             |
             v
     Response Reception
             |
             v
      Response Analysis
             |
             v
      Filtering / Evaluation
             |
             v
       Result Handling
```

This is a conceptual workflow. Actual execution may involve asynchronous operations and concurrent requests.

---

## 3. Stage One — Candidate URL Selection

The lifecycle begins with a candidate path.

Suppose the wordlist contains:

```text
admin
login
backup
dashboard
```

The configured target is:

```text
http://127.0.0.1:8080
```

Feroxbuster uses the target and candidate entries to construct URLs.

Examples:

```text
http://127.0.0.1:8080/admin
http://127.0.0.1:8080/login
http://127.0.0.1:8080/backup
http://127.0.0.1:8080/dashboard
```

Each candidate represents a possible resource to investigate.

### Important Considerations

Candidate URL construction can be influenced by:

- Target base path
- Wordlist entries
- File extensions
- URL encoding
- Trailing slash behavior
- Recursion
- Request configuration

An incorrectly configured target can produce unexpected request destinations.

---

## 4. Stage Two — Request Preparation

After selecting a candidate URL, Feroxbuster prepares an HTTP request.

An HTTP request contains several important components:

- Request method
- Request target
- HTTP version
- Headers
- Optional request body

### Example HTTP Request

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:8080
User-Agent: feroxbuster
Accept: */*
Connection: keep-alive
```

This is an illustrative HTTP request. Actual headers and protocol behavior depend on the HTTP client configuration and implementation version.

### Request Method

The method indicates the intended operation.

Common HTTP methods include:

| Method | Purpose |
|---|---|
| GET | Retrieve a resource |
| HEAD | Retrieve response metadata without the normal response body |
| POST | Submit data |
| PUT | Create or replace a resource |
| DELETE | Request resource deletion |
| PATCH | Partially modify a resource |

Feroxbuster supports request configuration options, but a content discovery scan should use methods appropriate to the authorized testing environment.

### Inspecting Available Options

```bash
feroxbuster --help
```

Consult the official command-line reference for the supported method and request configuration options of your installed version.

---

## 5. Stage Three — HTTP Headers

Headers provide additional information about the request.

They can influence how the application processes incoming traffic.

### Common Request Headers

| Header | Purpose |
|---|---|
| Host | Identifies the target host |
| User-Agent | Identifies the client |
| Accept | Describes acceptable response formats |
| Authorization | Provides authentication credentials |
| Cookie | Sends stored session or application data |
| Content-Type | Describes the request body format |

### Custom Header Example

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  -H "X-Lab-Environment: training"
```

This adds a custom header to the outgoing requests.

### Why Headers Matter

Consider an application that behaves differently depending on a request header.

For example:

```http
X-Lab-Environment: training
```

The application may use this header to identify a specific testing environment.

Headers can therefore affect the responses observed during content discovery.

---

## 6. Stage Four — Authentication and Cookies

Some web applications require authentication before allowing access to particular resources.

A request without authentication may receive:

```http
HTTP/1.1 401 Unauthorized
```

A request with valid authentication may receive:

```http
HTTP/1.1 200 OK
```

### Cookie Example

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  -b "session=training-session"
```

### Authorization Header Example

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  -H "Authorization: Bearer YOUR_AUTHORIZED_TOKEN"
```

Use only credentials issued for your own application or authorized lab.

### Important Distinction

Authentication and authorization are different concepts.

- Authentication determines who the user is.
- Authorization determines what the user is allowed to access.

A valid session does not automatically grant access to every resource.

---

## 7. Stage Five — HTTP Transmission

Once the request is prepared, the HTTP client transmits it to the target.

For an HTTP URL:

```text
http://127.0.0.1:8080/admin
```

The client establishes the required network connection and sends the HTTP request.

For HTTPS:

```text
https://127.0.0.1:8443/admin
```

The communication also involves TLS.

### Network-Level Considerations

Request transmission can be affected by:

- DNS resolution
- TCP connection establishment
- Network latency
- Connection timeouts
- TLS negotiation
- Proxy configuration
- Firewall rules

These operations occur below the application-level HTTP request-response model.

### Important Concept

An HTTP request can fail before the application returns an HTTP response.

For example, a connection refusal is not an HTTP status code.

---

## 8. Stage Six — Server-Side Request Processing

After receiving a request, the web server processes it.

A simplified server-side workflow:

```text
       Incoming Request
              |
              v
      Request Validation
              |
              v
       Routing Resolution
              |
              v
      Authentication Check
              |
              v
      Authorization Check
              |
              v
      Application Logic
              |
              v
      Response Generation
```

The exact processing order depends on the web server and application architecture.

### Example

A request arrives:

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:8080
```

The application may:

1. Receive the request.
2. Match `/admin` against its routing configuration.
3. Check whether authentication is required.
4. Evaluate the user's permissions.
5. Generate an appropriate response.

Possible outcomes include:

- Resource returned successfully.
- Authentication required.
- Access denied.
- Resource not found.
- Internal application error.

### Important Observation

The same URL can return different responses depending on:

- Authentication state
- User permissions
- Cookies
- Request headers
- Application state
- Server configuration

This is why request context matters during enumeration.

---

## 9. Stage Seven — HTTP Response Generation

After processing the request, the server generates an HTTP response.

An HTTP response contains:

1. Status line
2. Response headers
3. Optional response body

### Example Response

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1250

<html>
<head>
    <title>Admin Panel</title>
</head>
<body>
    <h1>Administration</h1>
</body>
</html>
```

### Response Components

| Component | Description |
|---|---|
| Status Code | Indicates the response status |
| Content-Type | Describes the response media type |
| Content-Length | Indicates the message body length when provided |
| Location | Commonly identifies a redirect destination |
| Set-Cookie | Requests that the client store a cookie |
| Response Body | Contains returned application content |

These components help describe the server's behavior.

---

## 10. Stage Eight — HTTP Status Codes

Status codes are one of the most visible indicators during a Feroxbuster scan.

They are divided into five major categories.

| Range | Category | Meaning |
|---|---|---|
| 1xx | Informational | Request processing information |
| 2xx | Success | Request was successfully received and processed |
| 3xx | Redirection | Further action is needed to complete the request |
| 4xx | Client Error | Request-related error |
| 5xx | Server Error | Server encountered an error |

### Common Examples

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 301 | Moved Permanently |
| 302 | Found |
| 304 | Not Modified |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |

### Important Warning

A status code does not independently prove that a resource exists.

For example:

- A custom error page can return `200 OK`.
- An application can return `403 Forbidden` for several different reasons.
- A redirect can lead to a login page.
- A proxy can generate an error response before the request reaches the application.

Always interpret status codes in context.

---

## 11. Stage Nine — Redirect Handling

A redirect tells the client that the requested resource is associated with another location or that another request should be made.

Example:

```http
HTTP/1.1 302 Found
Location: /login
```

The client may follow the redirect depending on its configuration.

### Redirect Example

Original request:

```text
http://127.0.0.1:8080/admin
```

Server response:

```http
HTTP/1.1 302 Found
Location: /login
```

Redirect destination:

```text
http://127.0.0.1:8080/login
```

### Why Redirects Matter

Redirects can indicate:

- Authentication requirements
- Canonical URL behavior
- HTTP-to-HTTPS transitions
- Application routing
- Resource relocation

A redirect should be investigated rather than automatically classified as a successful discovery.

---

## 12. Stage Ten — Response Reception and Analysis

Once the response reaches the HTTP client, Feroxbuster can analyze its characteristics.

Important response attributes include:

- Status code
- Response size
- Word count
- Line count
- Response headers
- Redirect information

Example:

```text
URL: http://127.0.0.1:8080/admin
Status: 200
Size: 1450
Words: 120
Lines: 45
```

### Comparing Responses

Consider:

```text
/admin       200  1450 bytes
/login       200  2100 bytes
/missing     404  1450 bytes
```

The matching response sizes of `/admin` and `/missing` may indicate that the application uses a shared response template.

However, response size alone is not enough to establish that two responses are identical.

Additional investigation may be necessary.

---

## 13. Stage Eleven — Filtering and Result Handling

After response analysis, configured filtering rules can exclude responses from the displayed findings.

### Status Code Filter

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  -C 404
```

### Size Filter

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --filter-size 1450
```

### Word Filter

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --filter-words 120
```

### Line Filter

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --filter-lines 45
```

### Filtering Principles

- Establish baseline behavior first.
- Avoid assuming that every 404 is irrelevant.
- Compare multiple response characteristics.
- Investigate unusual responses.
- Avoid aggressive filtering without evidence.

---

## 14. Network Errors vs HTTP Errors

It is important to distinguish errors generated during network communication from HTTP responses generated by a server.

### HTTP Error

Example:

```http
HTTP/1.1 403 Forbidden
```

The client received an HTTP response.

### Network Error

Example:

```text
Connection refused
```

The client could not establish the required connection.

### Comparison

| Error | HTTP Response Received? | Possible Cause |
|---|---|---|
| 403 Forbidden | Yes | Access denied |
| 404 Not Found | Yes | Resource not found |
| 500 Internal Server Error | Yes | Server-side failure |
| Connection refused | No | No accepting service |
| DNS resolution failure | No | Hostname resolution problem |
| Connection timeout | Not necessarily | Connection or response timeout |
| TLS verification failure | No usable HTTP response | Certificate validation problem |

Understanding this distinction prevents incorrect conclusions during scanning.

---

## 15. Practical Lab

### Lab Objective

Observe the complete HTTP request-response lifecycle using a local web application.

### Requirements

- A local web application.
- Feroxbuster installed.
- A small test wordlist.
- Optional: Burp Suite Community Edition for request inspection.

Target:

```text
http://127.0.0.1:8080
```

### Exercise 1 — Perform a Baseline Scan

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/lab.txt \
  --no-recursion
```

Record:

- Requested paths
- Status codes
- Response sizes
- Redirects
- Errors

### Exercise 2 — Add a Custom Header

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/lab.txt \
  -H "X-Lab-Environment: training" \
  --no-recursion
```

Compare the results with the baseline scan.

Determine whether the application responds differently when the custom header is present.

### Exercise 3 — Add a Cookie

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/lab.txt \
  -b "session=training-session" \
  --no-recursion
```

Use a valid test session belonging to your local application.

Observe whether authentication changes the responses.

### Exercise 4 — Inspect HTTP Communication

If Burp Suite is available:

1. Configure your local testing environment to use the proxy.
2. Configure Feroxbuster to use the authorized local proxy.
3. Start a small scan.
4. Inspect the HTTP requests.
5. Examine the returned responses.
6. Compare the observed traffic with Feroxbuster's output.

Example proxy option:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/lab.txt \
  --proxy http://127.0.0.1:8081 \
  --no-recursion
```

Ensure the proxy is listening at the specified local address.

### Exercise 5 — Document One Complete Lifecycle

Choose one candidate path and document:

```text
Candidate:
Constructed URL:
Request Method:
Request Headers:
HTTP Response:
Status Code:
Response Size:
Filtering Decision:
Final Result:
```

Explain each stage in your own words.

---

## 16. Common Mistakes

### Mistake 1: Confusing Network Errors with HTTP Status Codes

A connection timeout is not an HTTP 408 response.

**Better approach:** Identify whether an HTTP response was actually received.

### Mistake 2: Treating Redirects as Final Resource Findings

A redirect may lead to a login page or another generic endpoint.

**Better approach:** Inspect the redirect destination and application behavior.

### Mistake 3: Ignoring Request Headers

Headers can influence authentication, routing, and content negotiation.

**Better approach:** Record relevant request configuration during testing.

### Mistake 4: Assuming a 200 Response Means a Valid Resource

Applications can return generic pages with status 200.

**Better approach:** Compare response characteristics and investigate the content.

### Mistake 5: Applying Filters Without a Baseline

Incorrect filters can hide useful responses.

**Better approach:** Establish normal response behavior before filtering.

### Mistake 6: Ignoring TLS and Proxy Problems

A scan can fail before HTTP communication reaches the application.

**Better approach:** Test connectivity, proxy configuration, and certificate validation independently.

---

## 17. Best Practices

- Understand the request-response model before interpreting results.
- Keep a record of request configuration.
- Establish baseline responses.
- Compare status codes and response characteristics.
- Investigate redirects.
- Distinguish network errors from HTTP errors.
- Use valid test credentials only.
- Inspect traffic through a local proxy when useful.
- Avoid aggressive filtering until response behavior is understood.
- Perform testing only in authorized environments.

---

## 18. Knowledge Check

Answer these questions without looking back at the lesson.

1. What is the HTTP request-response model?
2. Which components make up an HTTP request?
3. What is the purpose of the Host header?
4. How do authentication and authorization differ?
5. What happens during server-side request processing?
6. What are the three main components of an HTTP response?
7. Why should a redirect be investigated?
8. What is the difference between an HTTP error and a network error?
9. Why is a `200 OK` response not sufficient proof of a valid resource?
10. How can a local proxy help analyze Feroxbuster traffic?

### Advanced Challenge

A local application returns the following results:

```text
/admin       302 -> /login
/login       200
/backup      403
/missing     404
```

Answer:

1. Which paths should be investigated further?
2. What might the redirect from `/admin` indicate?
3. Does the 403 response prove that `/backup` exists?
4. What additional request information would help explain the results?
5. How would you distinguish an authentication issue from a missing resource?

---

## 19. Lesson Summary

In this lesson, we examined the complete HTTP request-response lifecycle.

You learned how:

- Candidate URLs are selected.
- HTTP requests are prepared.
- Headers and cookies influence requests.
- Requests are transmitted to a server.
- Applications process incoming requests.
- HTTP responses are generated.
- Status codes and redirects communicate server behavior.
- Feroxbuster analyzes response characteristics.
- Filtering influences the resulting findings.
- Network failures differ from HTTP errors.

The key principle is that a scan result is the outcome of an entire communication process.

Understanding that process makes it easier to distinguish genuine discoveries from misleading responses and technical failures.

---

## 20. References

- [Feroxbuster Official Repository](https://github.com/epi052/feroxbuster)
- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster Command-Line Reference](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [HTTP Semantics — RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)
- [HTTP/1.1 — RFC 9112](https://www.rfc-editor.org/rfc/rfc9112)
- [HTTP/2 — RFC 9113](https://www.rfc-editor.org/rfc/rfc9113)
- [HTTP/3 — RFC 9114](https://www.rfc-editor.org/rfc/rfc9114)
- [TLS 1.3 — RFC 8446](https://www.rfc-editor.org/rfc/rfc8446)

---

## Next Lesson

**04 — Concurrent Scanning Model**

In the next lesson, we will examine how concurrent scanning works, how parallel request processing affects performance, and how Feroxbuster's concurrency-related options influence scanning behavior.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
