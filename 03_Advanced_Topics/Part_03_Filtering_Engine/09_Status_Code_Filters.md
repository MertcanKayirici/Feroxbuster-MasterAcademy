
# 09 — Status Code Filters

## Introduction

HTTP status codes are one of the most important signals in web content discovery.

When Feroxbuster requests a candidate URL, the server returns an HTTP response. The response status code helps describe how the server handled the request.

However, a large discovery scan can produce thousands of responses.

Some responses may be useful, while others may be irrelevant to the assessment.

Feroxbuster provides status code filtering and allow-listing options to control which responses appear in scan results.

This lesson explains HTTP status codes, Feroxbuster's status code configuration, and practical filtering strategies.

---

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain the role of HTTP status codes in content discovery.
- Understand common response status codes.
- Configure status code allow-lists.
- Exclude specific status codes.
- Understand the difference between filtering and allow-listing.
- Investigate redirects and forbidden resources.
- Identify wildcard response behavior.
- Build practical status code filtering configurations.

---

## 1. What Are HTTP Status Codes?

An HTTP status code is a three-digit number returned by a server.

It indicates the result of processing an HTTP request.

Status codes are divided into five major categories.

| Category | Range | Meaning |
|---|---|---|
| Informational | 100–199 | Request processing information |
| Successful | 200–299 | Request successfully handled |
| Redirection | 300–399 | Further action or redirection |
| Client Error | 400–499 | Problem with the request |
| Server Error | 500–599 | Server encountered an error |

During content discovery, status codes provide useful information about how an application responds to candidate paths.

---

## 2. Common Status Codes in Content Discovery

### 200 — OK

The server successfully handled the request.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

Possible interpretation:

```text
/admin
```

The application returned a successful response.

However, a `200` response does not automatically prove that the requested resource exists.

Some applications return generic pages for nonexistent paths.

### 301 — Moved Permanently

The requested resource has been permanently redirected.

Example:

```http
HTTP/1.1 301 Moved Permanently
Location: /admin/
```

This may indicate that the server expects a trailing slash.

### 302 — Found

The server temporarily redirects the request.

Example:

```http
HTTP/1.1 302 Found
Location: /login
```

Possible interpretations include:

- Authentication redirection
- Application routing
- Temporary resource relocation

### 401 — Unauthorized

The request lacks valid authentication credentials.

Example:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Basic realm="Restricted"
```

This may indicate a protected resource.

### 403 — Forbidden

The server refuses to fulfill the request.

Example:

```http
HTTP/1.1 403 Forbidden
```

A `403` response can be interesting because the server may be refusing access to an existing resource.

However, it does not independently prove that the resource exists.

### 404 — Not Found

The server indicates that the requested resource was not found.

Example:

```http
HTTP/1.1 404 Not Found
```

This is commonly used as a baseline response during content discovery.

### 500 — Internal Server Error

The server encountered an unexpected condition.

Example:

```http
HTTP/1.1 500 Internal Server Error
```

Repeated server errors may indicate application instability or unusual request handling.

Investigate these responses carefully rather than treating them as successful discoveries.

---

## 3. How Feroxbuster Handles Status Codes

Feroxbuster provides two important options:

```text
-C, --filter-status <STATUS_CODE>...
-S, --status-codes <STATUS_CODE>...
```

These options serve different purposes.

### Filter Status Codes

The `-C` option excludes specified status codes from normal result output.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  -C 404
```

This filters responses with status code `404`.

### Status Code Allow-List

The `-S` option configures the status codes to include.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  -S 200 301 302 403
```

This configures Feroxbuster to include the specified status codes.

### Important Distinction

| Option | Behavior |
|---|---|
| `-C` | Excludes specified status codes |
| `-S` | Includes specified status codes |

Do not confuse an exclusion filter with an allow-list.

---

## 4. Filtering 404 Responses

A common discovery configuration excludes `404` responses.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  --filter-status 404
```

### Why Filter 404?

A large wordlist may contain many nonexistent paths.

For example:

```text
/admin       200
/api         200
/dashboard   403
/random123   404
/missing     404
```

Filtering `404` reduces irrelevant output.

### Important Consideration

Some applications use unusual response behavior.

A nonexistent path might return:

```text
200 OK
```

A valid but restricted resource might return:

```text
403 Forbidden
```

Therefore, status code filtering should be based on observed application behavior.

---

## 5. Allow-Listing Interesting Status Codes

Sometimes you want to focus on a specific group of responses.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  --status-codes 200 301 302 401 403
```

This configuration includes responses with the specified status codes.

### Why Include These Codes?

| Status | Reason to Investigate |
|---|---|
| 200 | Successful response |
| 301 | Permanent redirect |
| 302 | Temporary redirect |
| 401 | Authentication requirement |
| 403 | Access restriction |

These responses can provide useful clues during authorized assessments.

### Example Result Set

```text
200  /admin
301  /assets
302  /dashboard
401  /api/private
403  /backup
```

Each result should be investigated in context.

---

## 6. Understanding Redirect Responses

Redirects can reveal application structure and routing behavior.

Example:

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:8080
```

Response:

```http
HTTP/1.1 301 Moved Permanently
Location: /admin/
```

The server redirects the request to a normalized path.

### Common Redirect Scenarios

- Directory paths redirect to trailing-slash versions.
- Unauthenticated users redirect to login pages.
- Applications redirect HTTP traffic to HTTPS.
- Legacy paths redirect to newer endpoints.

### Investigation

When you find a redirect, examine:

- Status code
- Location header
- Redirect destination
- Whether the destination is in scope
- Whether authentication is required

A redirect is useful evidence, but it does not automatically establish that the final destination is accessible.

---

## 7. Understanding 401 and 403 Responses

Authentication-related responses are particularly important during web discovery.

### 401 — Authentication Required

Example:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Basic realm="Administration"
```

This response may indicate an authentication-protected resource.

### 403 — Access Forbidden

Example:

```http
HTTP/1.1 403 Forbidden
```

Possible causes include:

- Access control rules
- IP restrictions
- Web application firewall rules
- Directory permissions
- Authentication or authorization policies

### Important Principle

Do not automatically classify every `401` or `403` as a valid hidden directory.

Compare the response with the application's normal behavior.

---

## 8. Wildcard Responses and Status Code Filtering

A wildcard response occurs when an application returns similar responses for many nonexistent paths.

Example:

```text
/admin       200
/dashboard   200
/random123   200
/missing     200
```

A status-code-only filter cannot reliably distinguish valid resources from nonexistent paths when they all return the same status.

### Why This Matters

Filtering by status code alone may leave many false positives.

### Investigation Strategy

1. Request a known existing path.
2. Request a random nonexistent path.
3. Compare status codes.
4. Compare response sizes.
5. Compare response content.
6. Examine redirect behavior.
7. Select additional filtering techniques when necessary.

Status code filtering is only one part of response analysis.

---

## 9. Combining Status Code Filtering with Other Options

Status code filtering can be combined with other Feroxbuster options.

### Example 1 — Exclude 404

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  -C 404
```

### Example 2 — Include Selected Responses

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  -S 200 301 302 403
```

### Example 3 — Combine Status and Size Filtering

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  -C 404 \
  --filter-size 1234
```

The size value is illustrative. Determine the appropriate value from actual response measurements.

### Example 4 — Save Results

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist.txt \
  -C 404 \
  --json \
  -o ./results/status-filtered.json
```

JSON output uses newline-delimited JSON (NDJSON).

---

## 10. Practical Lab

### Lab Objective

Understand how different HTTP status codes affect Feroxbuster results.

### Environment

Use a local web application that you own or have permission to test.

Target:

```text
http://127.0.0.1:8080
```

Create:

```text
status-lab.txt
```

Example content:

```text
admin
dashboard
api
login
uploads
assets
missing
random123
```

### Exercise 1 — Baseline Scan

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./status-lab.txt \
  --no-recursion
```

Record the status codes.

### Exercise 2 — Filter 404

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./status-lab.txt \
  --no-recursion \
  -C 404
```

Compare the results.

### Exercise 3 — Allow-List Selected Codes

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./status-lab.txt \
  --no-recursion \
  -S 200 301 302 401 403
```

Record which responses remain.

### Exercise 4 — Investigate Redirects

Identify any `301` or `302` responses.

Record:

```text
Requested Path:
Status Code:
Location Header:
Redirect Destination:
```

### Exercise 5 — Investigate Forbidden Responses

Identify any `401` or `403` responses.

Record:

```text
Requested Path:
Status Code:
Possible Explanation:
Additional Validation Required:
```

### Exercise 6 — Compare Filtering Strategies

Create a table:

| Scan | Configuration | Findings |
|---|---|---|
| Baseline | No custom status filter | |
| Filtered | `-C 404` | |
| Allow-list | `-S 200 301 302 401 403` | |

Explain how each configuration changed the output.

---

## 11. Common Mistakes

### Mistake 1: Treating 200 as Proof of Existence

A generic application page may return `200` for nonexistent paths.

**Better approach:** Compare response content and establish a baseline.

### Mistake 2: Ignoring 403 Responses

A forbidden response may deserve investigation.

**Better approach:** Determine why access was denied.

### Mistake 3: Filtering Every Error Code

Some error responses provide useful information.

**Better approach:** Filter according to the assessment objective.

### Mistake 4: Confusing `-C` and `-S`

These options perform different operations.

**Better approach:** Remember that `-C` excludes and `-S` includes status codes.

### Mistake 5: Ignoring Redirect Destinations

A redirect may reveal an authentication endpoint or normalized path.

**Better approach:** Inspect the `Location` header.

### Mistake 6: Assuming Status Codes Are Universal Evidence

Different applications can handle missing and restricted resources differently.

**Better approach:** Analyze application-specific response behavior.

---

## 12. Best Practices

- Establish a baseline before applying filters.
- Understand the application's normal status codes.
- Investigate redirects.
- Do not automatically discard `401` or `403`.
- Use allow-lists when the assessment requires focused output.
- Use exclusion filters to remove known irrelevant responses.
- Combine status filtering with response size or content analysis when necessary.
- Investigate wildcard responses.
- Save scan configurations and results.
- Test only against authorized targets.

---

## 13. Knowledge Check

Answer these questions without looking back at the lesson.

1. What are HTTP status codes?
2. What is the difference between the 2xx and 3xx categories?
3. What does `200 OK` indicate?
4. What does `301` indicate?
5. What is the difference between `401` and `403`?
6. What does `404` indicate?
7. What does the `-C` option do?
8. What does the `-S` option do?
9. What is the difference between filtering and allow-listing?
10. Why should redirects be investigated?
11. Why can a wildcard response create false positives?
12. Why is status code filtering alone sometimes insufficient?

### Advanced Challenge

A local application produces the following results:

```text
200  /admin
200  /random123
301  /assets
302  /dashboard
401  /api/private
403  /backup
404  /missing
```

Answer:

1. Which responses would you investigate first?
2. Why should `/random123` be treated carefully?
3. What information would you collect from `/assets`?
4. What could the `/dashboard` redirect indicate?
5. What is the difference between the `/api/private` and `/backup` responses?
6. Which status code would you initially consider filtering?
7. Why should you establish a baseline before deciding?
8. How would you determine whether `/admin` is a genuine resource?

---

## 14. Lesson Summary

In this lesson, we examined HTTP status code filtering in Feroxbuster.

You learned about:

- HTTP status code categories
- Common responses during content discovery
- Status code exclusion
- Status code allow-listing
- Redirect analysis
- Authentication-related responses
- Forbidden resources
- Wildcard response behavior
- Combining status filters with other options

The central principle is:

**A status code is evidence about how the server handled a request, not definitive proof that a resource exists.**

Effective filtering requires understanding the target application's normal response behavior.

---

## 15. References

- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster Command-Line Reference](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster Official Repository](https://github.com/epi052/feroxbuster)
- [HTTP Semantics — RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)
- [HTTP Status Codes — MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)

---

## Next Lesson

**10 — Size, Word, and Line Filters**

In the next lesson, we will examine how Feroxbuster filters responses using their content size, word count, and line count.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
