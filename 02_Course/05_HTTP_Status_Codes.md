
# Feroxbuster Master Academy

# Course 05 — HTTP Status Codes

## Course Information

| Field | Description |
|---|---|
| Course | Feroxbuster Master Academy |
| Module | Web Fundamentals |
| Lesson | 05 |
| Topic | HTTP Status Codes |
| Difficulty | Beginner |
| Estimated Time | 35–45 minutes |
| Prerequisites | Lessons 01–04 |

---

## Table of Contents

1. Introduction
2. What Are HTTP Status Codes?
3. Status Code Categories
4. 1xx — Informational Responses
5. 2xx — Successful Responses
6. 3xx — Redirection Responses
7. 4xx — Client Error Responses
8. 5xx — Server Error Responses
9. Important Status Codes in Content Discovery
10. Status Codes and Feroxbuster
11. Understanding False Positives
12. Status Code Filtering
13. Practical Examples
14. Common Mistakes
15. Best Practices
16. Knowledge Check
17. Summary
18. Next Lesson

---

## 1. Introduction

HTTP status codes are numerical values returned by a web server to indicate the result of an HTTP request.

When Feroxbuster tests a candidate path, the server responds with an HTTP status code.

For example:

```text
200 OK
301 Moved Permanently
403 Forbidden
404 Not Found
500 Internal Server Error
```

These responses help determine how the server handled the requested resource.

Understanding status codes is essential because discovering a path does not automatically mean that the resource is accessible or useful.

For example:

- `200` may indicate an accessible resource.
- `301` may indicate that the resource redirects elsewhere.
- `403` may indicate that access is restricted.
- `404` may indicate that the resource was not found.
- `500` may indicate an application or server-side error.

In this lesson, you will learn how to interpret these responses during content discovery.

---

## 2. What Are HTTP Status Codes?

An HTTP status code is a three-digit number included in an HTTP response.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1250

<!DOCTYPE html>
<html>
<head>
    <title>Example</title>
</head>
<body>
    <h1>Welcome</h1>
</body>
</html>
```

The status line contains:

```text
HTTP/1.1 200 OK
```

Its components are:

| Component | Value | Meaning |
|---|---|---|
| HTTP Version | `HTTP/1.1` | Protocol version |
| Status Code | `200` | Response classification |
| Reason Phrase | `OK` | Human-readable description |

The reason phrase is descriptive text. The numerical status code is the important machine-readable value.

### Why Status Codes Matter

During content discovery, status codes help you distinguish between different server responses.

Consider these requests:

```text
GET /admin
GET /login
GET /backup
GET /does-not-exist
```

The server might respond:

```text
/admin              → 200
/login              → 200
/backup             → 403
/does-not-exist     → 404
```

This provides useful information about the application.

However, status codes must be interpreted together with other response characteristics, such as:

- Response size.
- Redirect destination.
- Response headers.
- Response body.
- Response behavior across different paths.

---

## 3. Status Code Categories

HTTP status codes are divided into five major categories.

| Category | Range | Description |
|---|---|---|
| 1xx | 100–199 | Informational |
| 2xx | 200–299 | Successful |
| 3xx | 300–399 | Redirection |
| 4xx | 400–499 | Client Error |
| 5xx | 500–599 | Server Error |

### Quick Overview

```text
1xx → The request is being processed or additional action is expected.
2xx → The request was successfully received and handled.
3xx → Additional action is needed, commonly a redirect.
4xx → The request has a client-side problem or cannot be fulfilled.
5xx → The server failed to fulfill an apparently valid request.
```

### Important

A status code does not always tell the complete story.

For example, a `200 OK` response can contain an error page. Similarly, a `403 Forbidden` response may reveal that a path exists but access is restricted.

Always investigate the response context.

---

## 4. 1xx — Informational Responses

Informational responses indicate that the request has been received and the process is continuing.

These responses are not commonly the final result displayed during ordinary content discovery.

### Common 1xx Status Codes

| Code | Name | Description |
|---|---|---|
| 100 | Continue | The server received the initial request information. |
| 101 | Switching Protocols | The server agrees to switch protocols. |
| 102 | Processing | The server is processing the request. |
| 103 | Early Hints | The server sends preliminary response information. |

### 100 Continue

The client can send a request with an `Expect: 100-continue` header.

The server may respond with:

```http
HTTP/1.1 100 Continue
```

This indicates that the client can continue sending the request body.

### 101 Switching Protocols

This response indicates that the server agrees to switch to another protocol.

For example, it can be used during a WebSocket handshake.

### Relevance to Feroxbuster

Informational responses are generally not the primary focus when analyzing discovered paths.

For content discovery, successful, redirect, client-error, and server-error responses are usually more important.

---

## 5. 2xx — Successful Responses

2xx status codes indicate that the request was successfully received, understood, and handled.

These responses are important during content discovery because they may indicate accessible resources.

### Common 2xx Status Codes

| Code | Name | Description |
|---|---|---|
| 200 | OK | The request succeeded. |
| 201 | Created | A resource was successfully created. |
| 202 | Accepted | The request was accepted for processing. |
| 204 | No Content | The request succeeded without response content. |
| 206 | Partial Content | The server returned part of a resource. |

### 200 OK

This is one of the most commonly encountered responses.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 850
```

Possible interpretation:

```text
The server successfully returned a response for the requested path.
```

During content discovery, a `200` response may indicate:

- An existing page.
- An accessible directory index.
- An API response.
- A login page.
- A custom application response.

However, `200` does not guarantee that the requested resource is meaningful.

Some applications return the same `200 OK` page for every unknown path. This behavior is commonly called a soft 404.

### 201 Created

Indicates that a request successfully created a resource.

Example:

```http
HTTP/1.1 201 Created
Content-Type: application/json
```

This response is more commonly associated with operations that create resources, such as API requests.

### 202 Accepted

Indicates that the request was accepted for processing, but processing may not have completed.

### 204 No Content

Indicates that the request succeeded but the response contains no content.

This is useful to recognize because an empty response is not necessarily an error.

### 206 Partial Content

Indicates that the server returned only part of a resource, often in response to a range request.

### Relevance to Feroxbuster

When Feroxbuster discovers a path returning `200`, inspect the response rather than immediately treating it as an important finding.

Ask:

1. Does the path return meaningful content?
2. Is the response different from a nonexistent path?
3. Does the response contain useful application information?
4. Does the path redirect or require authentication?
5. Is the response a soft 404?

---

## 6. 3xx — Redirection Responses

3xx status codes indicate that additional action is required to complete the request.

In web applications, this commonly means that the client should access another URL.

### Common 3xx Status Codes

| Code | Name | Description |
|---|---|---|
| 300 | Multiple Choices | Multiple representations are available. |
| 301 | Moved Permanently | The resource has a permanent new location. |
| 302 | Found | The resource is temporarily available at another location. |
| 303 | See Other | The client should retrieve another resource. |
| 304 | Not Modified | The cached representation can be reused. |
| 307 | Temporary Redirect | Temporary redirect preserving the request method. |
| 308 | Permanent Redirect | Permanent redirect preserving the request method. |

### 301 Moved Permanently

Example:

```http
HTTP/1.1 301 Moved Permanently
Location: https://example.com/admin/
```

The server indicates that the resource has moved permanently.

### 302 Found

Example:

```http
HTTP/1.1 302 Found
Location: /login
```

This commonly appears when an application redirects unauthenticated users to a login page.

### 303 See Other

The client is directed to retrieve another resource, commonly using a GET request.

### 304 Not Modified

This response is related to caching.

It indicates that the client's cached representation can be reused.

### 307 Temporary Redirect

Unlike 302, a 307 redirect preserves the original request method.

### 308 Permanent Redirect

A 308 redirect indicates a permanent move and preserves the request method.

### Why Redirects Matter in Content Discovery

Imagine Feroxbuster discovers:

```text
/admin
```

The server responds:

```http
HTTP/1.1 302 Found
Location: /login
```

This tells you that the application is redirecting requests to a login page.

The discovered path may still be important even though it does not directly return the expected content.

### Important Response Header

The `Location` header identifies the redirect destination.

Example:

```http
Location: https://example.com/dashboard/
```

When analyzing a redirect, inspect:

- The original requested path.
- The status code.
- The `Location` header.
- The final destination.
- Whether the redirect is internal or external.

---

## 7. 4xx — Client Error Responses

4xx status codes indicate that the server cannot or will not fulfill the request because of a client-side issue or a restriction.

These responses are particularly interesting during web content discovery.

### Common 4xx Status Codes

| Code | Name | Description |
|---|---|---|
| 400 | Bad Request | The request is malformed or invalid. |
| 401 | Unauthorized | Authentication is required or has failed. |
| 403 | Forbidden | The server refuses to fulfill the request. |
| 404 | Not Found | The requested resource was not found. |
| 405 | Method Not Allowed | The request method is not supported for the resource. |
| 408 | Request Timeout | The server did not receive the request in time. |
| 409 | Conflict | The request conflicts with the current resource state. |
| 410 | Gone | The resource is no longer available. |
| 413 | Content Too Large | The request content exceeds the server's limit. |
| 414 | URI Too Long | The request URI is too long. |
| 415 | Unsupported Media Type | The request media type is unsupported. |
| 429 | Too Many Requests | The client has sent too many requests. |

### 400 Bad Request

Example:

```http
HTTP/1.1 400 Bad Request
```

Possible causes include:

- Invalid request syntax.
- Malformed headers.
- Invalid request parameters.
- Request formatting problems.

### 401 Unauthorized

Despite its name, this response indicates that valid authentication credentials are missing or not accepted.

Example:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Basic realm="Restricted Area"
```

The `WWW-Authenticate` header may describe the authentication mechanism.

### 403 Forbidden

This is an especially important status code during content discovery.

Example:

```http
HTTP/1.1 403 Forbidden
Content-Type: text/html
```

It indicates that the server refuses to fulfill the request.

Possible reasons include:

- Insufficient permissions.
- Access restrictions.
- IP-based filtering.
- Directory access restrictions.
- Application-level authorization rules.

### Does 403 Mean the Resource Exists?

Not necessarily.

A `403` response can suggest that a path is recognized but access is restricted.

However, servers and security systems can return `403` for nonexistent paths as well.

Therefore, verify the behavior before drawing conclusions.

### 404 Not Found

Example:

```http
HTTP/1.1 404 Not Found
```

This indicates that the server did not find the requested resource.

In content discovery, `404` is commonly used to distinguish nonexistent paths from potentially interesting responses.

However, applications can implement custom error handling that changes this behavior.

### 405 Method Not Allowed

Example:

```http
HTTP/1.1 405 Method Not Allowed
Allow: GET, HEAD
```

The resource does not support the request method used.

The `Allow` header may indicate which methods are supported.

### 410 Gone

This response indicates that the resource is no longer available and that the condition is likely permanent.

### 429 Too Many Requests

This response indicates that the client has sent too many requests within a given period.

It is particularly relevant when configuring automated scanning tools.

The server may include:

```http
Retry-After: 60
```

This indicates a suggested waiting period before another request.

### Relevance to Feroxbuster

During scanning, pay attention to:

- `401` responses that suggest authentication requirements.
- `403` responses that may indicate restricted paths.
- `404` responses used for nonexistent resources.
- `429` responses indicating rate limiting.
- `405` responses that reveal method restrictions.

Do not assume that every 4xx response represents an uninteresting result.

---

## 8. 5xx — Server Error Responses

5xx status codes indicate that the server failed to fulfill a request that appeared valid.

These responses can reveal application problems or infrastructure issues.

### Common 5xx Status Codes

| Code | Name | Description |
|---|---|---|
| 500 | Internal Server Error | An unexpected server-side error occurred. |
| 501 | Not Implemented | The server does not support the required functionality. |
| 502 | Bad Gateway | A gateway received an invalid response from an upstream server. |
| 503 | Service Unavailable | The server is temporarily unable to handle the request. |
| 504 | Gateway Timeout | A gateway did not receive a timely upstream response. |
| 505 | HTTP Version Not Supported | The server does not support the HTTP version used. |

### 500 Internal Server Error

Example:

```http
HTTP/1.1 500 Internal Server Error
```

Possible causes include:

- Application exceptions.
- Database failures.
- Invalid application configuration.
- Unexpected server-side conditions.

### 502 Bad Gateway

A gateway or proxy received an invalid response from an upstream server.

### 503 Service Unavailable

The server is temporarily unable to handle the request.

Possible causes include:

- Maintenance.
- Overloaded infrastructure.
- Temporary service failures.

### 504 Gateway Timeout

A gateway or proxy did not receive a timely response from an upstream service.

### Relevance to Feroxbuster

If a scan produces many 5xx responses, investigate whether:

- The application is unstable.
- The server is overloaded.
- The target is rate-limiting or blocking requests.
- A reverse proxy is failing.
- The tested paths trigger application errors.

Do not automatically interpret every 5xx response as a discovered resource.

---

## 9. Important Status Codes in Content Discovery

The following codes are particularly important when analyzing Feroxbuster results.

| Status Code | Typical Interpretation | Investigation Priority |
|---|---|---|
| 200 | Successful response | High |
| 201 | Resource created | Context-dependent |
| 204 | Successful response without content | Context-dependent |
| 301 | Permanent redirect | High |
| 302 | Temporary redirect | High |
| 307 | Temporary redirect | High |
| 308 | Permanent redirect | High |
| 401 | Authentication required or failed | High |
| 403 | Access forbidden | High |
| 404 | Resource not found | Usually low |
| 405 | Method not allowed | Context-dependent |
| 410 | Resource gone | Context-dependent |
| 429 | Too many requests | High |
| 500 | Internal server error | Investigate |
| 502 | Bad gateway | Investigate |
| 503 | Service unavailable | Investigate |
| 504 | Gateway timeout | Investigate |

### Important Interpretation Rule

There is no universal rule that says a particular status code is always good or bad.

The meaning depends on the application and its response behavior.

For example:

```text
/admin       → 403
/not-found   → 403
```

If both paths return identical responses, the `403` result may not provide evidence that `/admin` exists.

Response comparison is essential.

---

## 10. Status Codes and Feroxbuster

Feroxbuster sends HTTP requests and evaluates the responses it receives.

The resulting output contains information that helps identify discovered resources.

A simplified example:

```text
200      GET      12l      40w      450c  http://127.0.0.1:8080/login
301      GET       0l       0w        0c  http://127.0.0.1:8080/admin
403      GET       5l      12w      120c  http://127.0.0.1:8080/backup
404      GET       1l       2w       30c  http://127.0.0.1:8080/random
```

The exact output format can vary by version and configuration.

### Understanding the Output

| Field | Meaning |
|---|---|
| Status | HTTP response status code |
| Method | HTTP request method |
| Lines | Number of response lines |
| Words | Number of response words |
| Size | Response size |
| URL | Requested resource URL |

### Example Analysis

Consider:

```text
200  http://127.0.0.1:8080/login
```

Possible interpretation:

The login path returned a successful response.

Next:

```text
301  http://127.0.0.1:8080/admin
```

Possible interpretation:

The admin path redirected the client.

Next:

```text
403  http://127.0.0.1:8080/backup
```

Possible interpretation:

The server refused the request.

Each result should be investigated using its response details.

### Status Code Filtering

Feroxbuster provides options to control which HTTP status codes are included or excluded.

Two relevant options are:

| Option | Purpose |
|---|---|
| `-s` | Include selected status codes. |
| `-C` | Exclude selected status codes. |

Examples:

Include only selected status codes:

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -s 200,301,403
```

Exclude a status code:

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -C 404
```

Exclude multiple status codes:

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -C 404,500
```

**Important:** Filtering changes which results are displayed. It does not change the underlying meaning of the server responses.

The exact filtering behavior and defaults should be checked against the installed Feroxbuster version.

---

## 11. Understanding False Positives

A false positive occurs when a scan result appears meaningful but does not represent a genuinely discovered resource.

Status codes alone are not enough to identify every valid resource.

### Example: Soft 404

Imagine requesting:

```text
http://127.0.0.1:8080/random-path
```

The server returns:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

But the response body contains:

```html
<h1>Page Not Found</h1>
```

This is an example of a soft 404.

The server returned `200 OK` even though the requested resource does not exist.

### Example: Generic Forbidden Response

Consider:

```text
/admin
```

Response:

```http
HTTP/1.1 403 Forbidden
Content-Length: 120
```

Now request:

```text
/random-path
```

Response:

```http
HTTP/1.1 403 Forbidden
Content-Length: 120
```

If both responses have identical bodies and headers, the server may be returning a generic forbidden response.

This means that the `/admin` result should not automatically be treated as a confirmed discovery.

### Example: Generic Redirect

A server may redirect every unknown path to:

```text
/login
```

For example:

```text
/random-path → 302 /login
/admin       → 302 /login
/backup      → 302 /login
```

These results need further investigation.

### How to Investigate

Compare:

1. Status codes.
2. Response sizes.
3. Response bodies.
4. Redirect destinations.
5. Response headers.
6. Behavior of known-valid paths.
7. Behavior of known-invalid paths.

The objective is to distinguish real application behavior from generic server responses.

---

## 12. Status Code Filtering

Filtering is useful when a scan produces too many results.

For example, if the target returns hundreds of `404` responses, excluding them can make the output easier to review.

### Include Selected Status Codes

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -s 200,301,302
```

This configures the scan to include the selected status codes.

### Exclude Selected Status Codes

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -C 404
```

This excludes responses with the specified status code.

### When Should You Filter?

Consider filtering when:

- The target produces many uninteresting responses.
- You want to focus on a specific response category.
- You are investigating a known application behavior.
- You need more manageable scan output.

### When Should You Avoid Filtering?

Avoid aggressive filtering when:

- You do not understand the target's response behavior.
- You have not checked how nonexistent paths respond.
- You might hide useful `401` or `403` results.
- You are investigating an unstable application.
- You have not established a baseline response.

### Recommended Workflow

1. Perform an initial scan with minimal filtering.
2. Observe the common response codes.
3. Test a known-invalid path.
4. Compare the invalid-path response with discovered results.
5. Identify generic responses.
6. Apply filters only after understanding the baseline.

This reduces the risk of hiding useful findings.

---

## 13. Practical Examples

Only use these examples against local applications or systems you are explicitly authorized to test.

### Example 1 — Inspect a Status Code with cURL

```bash
curl -I http://127.0.0.1:8080/
```

The `-I` option requests response headers without downloading the normal response body.

Inspect the status line:

```http
HTTP/1.1 200 OK
```

### Example 2 — Inspect a Nonexistent Path

```bash
curl -I http://127.0.0.1:8080/this-path-should-not-exist
```

Observe:

- The status code.
- The response headers.
- Whether the server redirects.
- Whether the server returns a generic error response.

This establishes a baseline for nonexistent paths.

### Example 3 — Inspect Redirects

```bash
curl -I http://127.0.0.1:8080/admin
```

Look for:

```http
HTTP/1.1 302 Found
Location: /login
```

Follow the redirect:

```bash
curl -IL http://127.0.0.1:8080/admin
```

### Example 4 — Include Specific Status Codes

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -s 200,301,403
```

Review the included results.

### Example 5 — Exclude 404 Responses

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -C 404
```

Compare the output with an unfiltered scan.

### Example 6 — Compare Two Paths

Request a known application path:

```bash
curl -i http://127.0.0.1:8080/login
```

Request a random path:

```bash
curl -i http://127.0.0.1:8080/random-path-12345
```

Compare:

- Status codes.
- Content lengths.
- Response bodies.
- Headers.

Determine whether the application returns meaningful responses or generic error pages.

---

## 14. Common Mistakes

### Mistake 1 — Assuming 200 Always Means a Valid Resource

A `200 OK` response may contain an error page or a soft 404.

Always inspect the response body.

### Mistake 2 — Ignoring 403 Responses

A `403 Forbidden` response may be useful.

It can indicate an access restriction or reveal application behavior.

Do not automatically discard every `403`.

### Mistake 3 — Assuming 404 Always Means the Resource Does Not Exist

Applications may use custom routing and error handling.

A server may return `404` for resources that exist but are intentionally hidden.

Interpret the response in context.

### Mistake 4 — Treating Every Redirect as an Unimportant Result

A redirect can reveal:

- Authentication requirements.
- Canonical paths.
- Application routing behavior.
- Alternative resource locations.

Inspect the `Location` header.

### Mistake 5 — Ignoring 429 Responses

A `429 Too Many Requests` response can indicate rate limiting.

Continuing aggressively may make the scan less reliable and negatively affect the target.

### Mistake 6 — Filtering Too Early

If you exclude too many status codes before understanding the target, you may hide useful findings.

Establish a baseline first.

### Mistake 7 — Assuming Status Codes Have Universal Meaning

Applications can implement unusual response behavior.

Always compare responses rather than relying on status codes alone.

---

## 15. Best Practices

When interpreting HTTP status codes during content discovery:

1. Understand the five status code categories.
2. Pay particular attention to `200`, `301`, `302`, `401`, `403`, `404`, and `429`.
3. Inspect redirect destinations.
4. Compare discovered paths with known-invalid paths.
5. Check response size and body content.
6. Identify soft 404 behavior.
7. Avoid discarding potentially useful `401` and `403` responses.
8. Establish a response baseline before applying filters.
9. Monitor `429` responses and reduce scan pressure when necessary.
10. Investigate unexpected 5xx responses.
11. Use filtering to improve readability, not to replace analysis.
12. Document meaningful findings with their response characteristics.

---

## 16. Knowledge Check

Answer the following questions to test your understanding.

### Question 1

What does HTTP status code `200` normally indicate?

A. The resource was not found.  
B. The request succeeded.  
C. Authentication is required.  
D. The server encountered an error.

### Question 2

Which status code commonly indicates a permanent redirect?

A. 200  
B. 301  
C. 403  
D. 500

### Question 3

What does `403 Forbidden` indicate?

A. The server refuses to fulfill the request.  
B. The server successfully created a resource.  
C. The resource has moved permanently.  
D. The request timed out.

### Question 4

What does `429 Too Many Requests` indicate?

A. The resource is missing.  
B. The server has received too many requests.  
C. The application returned valid content.  
D. The server changed its protocol.

### Question 5

What is a soft 404?

A. A redirect to HTTPS.  
B. A successful response containing a not-found page.  
C. A server-side database error.  
D. An authentication challenge.

### Question 6

Which HTTP response header identifies a redirect destination?

A. Content-Type  
B. Content-Length  
C. Location  
D. User-Agent

### Question 7

Which Feroxbuster option is used to include selected status codes?

A. `-C`  
B. `-s`  
C. `-x`  
D. `-w`

### Question 8

Which Feroxbuster option is used to exclude selected status codes?

A. `-C`  
B. `-s`  
C. `-u`  
D. `-r`

### Question 9

Why should you test a random nonexistent path before applying status code filters?

A. To discover the server's operating system.  
B. To establish how the application responds to invalid paths.  
C. To change the HTTP protocol version.  
D. To disable redirects.

### Question 10

Should every `403` response be considered proof that a resource exists?

A. Yes  
B. No

---

## 17. Summary

In this lesson, you learned:

- What HTTP status codes represent.
- The five HTTP status code categories.
- How informational responses work.
- The meaning of common successful responses.
- How redirects work and why the `Location` header matters.
- How to interpret client and server errors.
- Why `401`, `403`, `404`, and `429` are important during content discovery.
- How Feroxbuster displays and filters status codes.
- How soft 404 responses can create false positives.
- Why response comparison is essential.
- How to establish a baseline before filtering scan results.

The most important lesson is that a status code is evidence about how a server handled a request, not a complete description of the resource.

---

## 18. Next Lesson

**Course 06 — Installing Feroxbuster**

In the next lesson, you will learn how to install Feroxbuster and prepare your environment.

Topics include:

- System Requirements
- Installing Feroxbuster on Linux
- Installing Feroxbuster on Windows
- Using WSL
- Installing with Cargo
- Verifying the Installation
- Checking the Installed Version
- Updating Feroxbuster
- Troubleshooting Installation Problems

**Next File:** `06_Installing_Feroxbuster.md`

---

**Feroxbuster Master Academy — Course 05 Complete**

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
