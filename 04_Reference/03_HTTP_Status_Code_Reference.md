
# 03. HTTP Status Code Reference

## Introduction

HTTP status codes describe the result of an HTTP request.

During content discovery, Feroxbuster uses HTTP responses to help identify potentially interesting resources.

Understanding status codes is essential for:

- Interpreting discovery results.
- Identifying accessible resources.
- Recognizing authentication requirements.
- Investigating redirects.
- Identifying server-side errors.
- Configuring status-code filters.
- Distinguishing potential discoveries from false positives.

This document is a practical reference for common HTTP status codes encountered during web content discovery.

---

## 1. HTTP Status Code Classes

HTTP status codes are divided into five major classes.

| Class | Category | Description |
|---|---|---|
| 1xx | Informational | Request received; processing continues |
| 2xx | Success | Request successfully processed |
| 3xx | Redirection | Further action is required |
| 4xx | Client Error | Request cannot be fulfilled |
| 5xx | Server Error | Server failed to fulfill a valid request |

The first digit identifies the response class.

For example:

- `200` belongs to the 2xx class.
- `301` belongs to the 3xx class.
- `403` belongs to the 4xx class.
- `500` belongs to the 5xx class.

---

## 2. 1xx — Informational Responses

Informational responses indicate that the request has been received and processing is continuing.

These are interim responses rather than the final result of the request.

| Code | Name | Description |
|---|---|---|
| 100 | Continue | Server received the initial request information |
| 101 | Switching Protocols | Server agrees to switch protocols |
| 102 | Processing | Server is processing the request |
| 103 | Early Hints | Provides preliminary response information |

### Discovery Context

Informational responses are not normally the primary results of a content discovery scan.

The final response should be examined to understand whether the requested resource was successfully processed.

### Example

```bash
curl -i http://127.0.0.1:8000/
```

Inspect the complete HTTP response rather than assuming an interim response represents the final outcome.

---

## 3. 2xx — Successful Responses

Successful responses indicate that the request was successfully received, understood, and accepted.

These responses are often interesting during content discovery.

| Code | Name | Description | Discovery Relevance |
|---|---|---|---|
| 200 | OK | Request succeeded | Potential accessible resource |
| 201 | Created | Resource created successfully | May indicate a resource-creation operation |
| 202 | Accepted | Request accepted for processing | Processing may continue asynchronously |
| 203 | Non-Authoritative Information | Response metadata may differ from the origin server's information | Inspect response source |
| 204 | No Content | Request succeeded without response content | Resource or endpoint may exist |
| 205 | Reset Content | Client should reset the document view | Application behavior may be relevant |
| 206 | Partial Content | Partial representation returned | Often associated with range requests |
| 207 | Multi-Status | Multiple resource statuses returned | Common in WebDAV environments |
| 208 | Already Reported | Resource already reported in a multi-status response | WebDAV-related |
| 226 | IM Used | Instance manipulation was applied | Specialized HTTP behavior |

### Important Codes

#### 200 OK

The request succeeded.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

A `200` response is often a useful discovery candidate.

However, it does not automatically prove that the requested path represents a real application resource.

Some applications return the same homepage or fallback page for nonexistent paths.

This behavior is commonly associated with soft 404 responses.

#### 201 Created

The request resulted in the creation of a resource.

During discovery, inspect the request method and application behavior before interpreting this response.

#### 204 No Content

The request succeeded, but the response does not contain content.

Do not automatically classify a `204` response as an error.

#### 206 Partial Content

The server returned part of a resource representation.

Inspect the `Content-Range` header when investigating this response.

### Discovery Example

```bash
curl -i http://127.0.0.1:8000/dashboard
```

Inspect:

- Status code.
- Response headers.
- Content-Type.
- Response body.
- Redirect behavior.

---

## 4. 3xx — Redirection Responses

Redirection responses indicate that additional action may be required to complete the request.

They are important during directory and file discovery because applications frequently redirect users to canonical paths or authentication pages.

| Code | Name | Description |
|---|---|---|
| 300 | Multiple Choices | Multiple representations are available |
| 301 | Moved Permanently | Resource has a permanent redirect |
| 302 | Found | Temporary redirect |
| 303 | See Other | Redirect to another resource, commonly using GET |
| 304 | Not Modified | Cached representation may be reused |
| 305 | Use Proxy | Obsolete status code |
| 306 | Unused | Reserved and unused |
| 307 | Temporary Redirect | Temporary redirect preserving the request method |
| 308 | Permanent Redirect | Permanent redirect preserving the request method |

### Important Codes

#### 301 Moved Permanently

The resource has a permanent redirect.

Example:

```http
HTTP/1.1 301 Moved Permanently
Location: /new-location/
```

Inspect the `Location` header.

#### 302 Found

The resource temporarily redirects to another location.

Common examples include:

- Login pages.
- Canonical URLs.
- Application routing.
- Temporary application redirects.

#### 307 Temporary Redirect

The redirect preserves the original HTTP method.

#### 308 Permanent Redirect

The redirect is permanent and preserves the original HTTP method.

### Inspect Redirects with cURL

Display response headers:

```bash
curl -I http://127.0.0.1:8000/old-path
```

Follow redirects:

```bash
curl -i -L http://127.0.0.1:8000/old-path
```

### Feroxbuster Redirect Handling

Follow redirects:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -r
```

### Discovery Considerations

A redirect does not necessarily indicate a valid application feature.

Investigate:

- The original URL.
- The redirect destination.
- The redirect status code.
- The final response.
- Whether nonexistent paths redirect in the same way.

---

## 5. 4xx — Client Error Responses

Client error responses indicate that the request could not be fulfilled.

These responses are particularly important during content discovery.

| Code | Name | Description |
|---|---|---|
| 400 | Bad Request | Request contains invalid syntax or cannot be processed |
| 401 | Unauthorized | Valid authentication credentials are missing or invalid |
| 402 | Payment Required | Reserved for future use |
| 403 | Forbidden | Server refuses to fulfill the request |
| 404 | Not Found | Resource was not found |
| 405 | Method Not Allowed | HTTP method is not supported for the resource |
| 406 | Not Acceptable | No acceptable response representation is available |
| 407 | Proxy Authentication Required | Proxy authentication is required |
| 408 | Request Timeout | Server did not receive the complete request in time |
| 409 | Conflict | Request conflicts with the current resource state |
| 410 | Gone | Resource is no longer available |
| 411 | Length Required | Content-Length is required |
| 412 | Precondition Failed | Request precondition was not satisfied |
| 413 | Content Too Large | Request content exceeds the server's limit |
| 414 | URI Too Long | Request URI is too long |
| 415 | Unsupported Media Type | Request media type is unsupported |
| 416 | Range Not Satisfiable | Requested range cannot be satisfied |
| 417 | Expectation Failed | Request expectation could not be met |
| 421 | Misdirected Request | Request was directed to an inappropriate server |
| 422 | Unprocessable Content | Request content cannot be processed |
| 423 | Locked | Resource is locked |
| 424 | Failed Dependency | Request failed because of a dependent operation |
| 425 | Too Early | Server is unwilling to process a potentially replayable request |
| 426 | Upgrade Required | Client must use a different protocol |
| 428 | Precondition Required | Request must be conditional |
| 429 | Too Many Requests | Client sent too many requests |
| 431 | Request Header Fields Too Large | Request headers exceed server limits |
| 451 | Unavailable For Legal Reasons | Resource unavailable for legal reasons |

### Important Discovery Codes

#### 400 Bad Request

The server cannot process the request because of a request problem.

Possible reasons:

- Invalid request syntax.
- Missing required parameters.
- Invalid headers.
- Application-specific validation.

Do not assume the endpoint is nonexistent.

#### 401 Unauthorized

The requested resource requires valid authentication credentials or the supplied credentials are unacceptable.

Example:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer
```

Inspect the `WWW-Authenticate` header when present.

A `401` response may indicate an authentication-protected resource.

#### 403 Forbidden

The server refuses to fulfill the request.

Possible explanations include:

- Access-control restrictions.
- Insufficient permissions.
- Server configuration.
- Application authorization rules.
- Security middleware.

A `403` response does not prove that the requested path exists.

Compare it with responses to known and nonexistent paths.

#### 404 Not Found

The server did not find a current representation of the requested resource.

This is one of the most common responses during content discovery.

However, applications may also return custom error pages or soft 404 responses with different status codes.

#### 405 Method Not Allowed

The requested resource does not support the HTTP method used.

Inspect the `Allow` response header when present.

Example:

```http
HTTP/1.1 405 Method Not Allowed
Allow: GET, HEAD
```

#### 410 Gone

The resource is no longer available and the condition is likely permanent.

Unlike a typical `404`, a `410` explicitly communicates that the resource is known to be gone.

#### 429 Too Many Requests

The server is rate-limiting requests.

This response is particularly relevant when configuring scanning performance.

Possible investigation steps:

- Reduce thread count.
- Reduce request rate.
- Increase delays between requests where appropriate.
- Review `Retry-After` when present.
- Stop the scan if the target is experiencing problems.

Do not attempt to bypass rate limits.

### Inspect a 403 Response

```bash
curl -i http://127.0.0.1:8000/admin
```

### Inspect a 401 Response

```bash
curl -i http://127.0.0.1:8000/private
```

### Inspect a 429 Response

```bash
curl -i http://127.0.0.1:8000/api/resource
```

---

## 6. 5xx — Server Error Responses

Server error responses indicate that the server failed to fulfill an apparently valid request.

| Code | Name | Description |
|---|---|---|
| 500 | Internal Server Error | Unexpected server-side error |
| 501 | Not Implemented | Server does not support the requested functionality |
| 502 | Bad Gateway | Gateway received an invalid upstream response |
| 503 | Service Unavailable | Server temporarily cannot handle the request |
| 504 | Gateway Timeout | Gateway did not receive an upstream response in time |
| 505 | HTTP Version Not Supported | Server does not support the HTTP version |
| 506 | Variant Also Negotiates | Content negotiation configuration error |
| 507 | Insufficient Storage | Server cannot store the required representation |
| 508 | Loop Detected | Infinite loop detected while processing a request |
| 510 | Not Extended | Obsolete extension-related status code |
| 511 | Network Authentication Required | Network authentication is required |

### Important Codes

#### 500 Internal Server Error

The server encountered an unexpected condition.

Possible causes:

- Application exceptions.
- Database failures.
- Incorrect server configuration.
- Unhandled application errors.

A `500` response may reveal an application behavior worth documenting, but it is not automatically proof of a vulnerability.

#### 502 Bad Gateway

A gateway or proxy received an invalid response from an upstream server.

Possible causes:

- Upstream application unavailable.
- Reverse proxy problems.
- Network communication failures.

#### 503 Service Unavailable

The server is temporarily unable to handle the request.

Inspect:

- `Retry-After`, if present.
- Application availability.
- Server health.
- Request volume.

#### 504 Gateway Timeout

A gateway did not receive a timely response from an upstream server.

Possible causes:

- Slow backend processing.
- Network problems.
- Upstream service failure.

### Discovery Considerations

Repeated 5xx responses may indicate that the target is experiencing problems.

When these responses increase:

1. Stop or reduce scanning activity.
2. Check whether the application is still healthy.
3. Inspect diagnostic logs if available.
4. Confirm that the failures are reproducible.
5. Document the observed behavior.

---

## 7. Status Codes Commonly Observed in Content Discovery

The following codes are particularly useful to recognize during Feroxbuster assessments.

| Status | Typical Interpretation | Recommended Action |
|---|---|---|
| 200 | Successful response | Inspect response content |
| 201 | Resource created | Review method and application behavior |
| 204 | Successful response without body | Inspect headers and endpoint behavior |
| 301 | Permanent redirect | Inspect Location |
| 302 | Temporary redirect | Inspect redirect destination |
| 307 | Temporary method-preserving redirect | Inspect redirect chain |
| 308 | Permanent method-preserving redirect | Inspect redirect chain |
| 400 | Request rejected | Review request format |
| 401 | Authentication required or invalid | Inspect authentication behavior |
| 403 | Access refused | Compare against baseline |
| 404 | Resource not found | Investigate wildcard behavior |
| 405 | Method not allowed | Inspect Allow header |
| 410 | Resource gone | Record the response |
| 429 | Rate limited | Reduce scanning activity |
| 500 | Internal application error | Investigate safely |
| 502 | Gateway error | Check upstream availability |
| 503 | Service unavailable | Reduce or stop scanning |
| 504 | Gateway timeout | Investigate network and backend behavior |

---

## 8. Using Status Codes with Feroxbuster

Feroxbuster provides options for including or excluding HTTP status codes.

### Allow-List with `-s`

Include only selected status codes.

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -s 200 301 302 403
```

### Deny-List with `-C`

Exclude selected status codes.

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w common.txt \
  -C 404
```

### Important Rule

`-s` and `-C` are mutually exclusive.

Use either an allow-list or a deny-list.

Do not combine them in the same command.

### Filtering Strategy

Do not automatically exclude every error response.

For example:

- `401` may identify an authentication-protected endpoint.
- `403` may indicate an access-control restriction.
- `405` may reveal method-specific behavior.
- `429` may indicate rate limiting.
- `500` may reveal an application error worth investigating.

Filtering should be based on the assessment objective and observed behavior.

---

## 9. Identifying Soft 404 Responses

A soft 404 occurs when an application indicates that a resource is missing without necessarily returning the expected `404` status code.

For example, a nonexistent path may return:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

The response body may contain:

```text
The requested page could not be found.
```

### Step 1: Request a Known Resource

```bash
curl -i http://127.0.0.1:8000/
```

### Step 2: Request a Random Path

```bash
curl -i http://127.0.0.1:8000/random-missing-928374
```

### Step 3: Compare Responses

```bash
curl -sS \
  -o known.body \
  http://127.0.0.1:8000/
```

```bash
curl -sS \
  -o missing.body \
  http://127.0.0.1:8000/random-missing-928374
```

Compare response sizes:

```bash
wc -c known.body missing.body
```

Compare response content:

```bash
diff -u known.body missing.body
```

### Interpretation

A matching status code does not necessarily mean that two resources behave identically.

Compare:

- Response body.
- Response size.
- Response headers.
- Redirect destination.
- Application-specific content.

---

## 10. Manual HTTP Status Inspection

Use cURL to investigate individual responses.

### Display Response Headers

```bash
curl -I http://127.0.0.1:8000/
```

### Display Headers and Body

```bash
curl -i http://127.0.0.1:8000/
```

### Follow Redirects

```bash
curl -i -L http://127.0.0.1:8000/old-path
```

### Display Only the HTTP Status Code

```bash
curl -sS \
  -o /dev/null \
  -w "%{http_code}\n" \
  http://127.0.0.1:8000/
```

### Display Status Code and Response Time

```bash
curl -sS \
  -o /dev/null \
  -w "Status: %{http_code}\nTime: %{time_total}s\n" \
  http://127.0.0.1:8000/
```

---

## 11. Common Interpretation Mistakes

| Mistake | Why It Is Incorrect | Better Approach |
|---|---|---|
| Treating every 200 as a valid resource | Soft 404 responses may return 200 | Compare response content |
| Treating every 403 as a confirmed directory | Access rules can produce misleading responses | Compare with random paths |
| Ignoring 401 responses | Protected resources may be discovered | Record authentication behavior |
| Ignoring redirects | Redirects may reveal application routing | Inspect Location headers |
| Treating 404 as definitive proof of absence | Applications can implement custom error behavior | Compare baseline responses |
| Ignoring 429 responses | Continued scanning can increase service impact | Reduce request activity |
| Treating every 500 as a vulnerability | Server errors have many possible causes | Investigate and validate |
| Filtering all error codes | Potentially useful discoveries may disappear | Filter based on evidence |

---

## 12. Best Practices

- Understand the five HTTP status-code classes.
- Pay particular attention to 200, 301, 302, 401, 403, 404, 405, 429, and 5xx responses.
- Inspect response headers and bodies.
- Compare discovered paths against random nonexistent paths.
- Investigate redirect destinations.
- Treat authentication responses as useful evidence.
- Reduce scanning activity when rate limiting or service errors occur.
- Do not infer vulnerabilities from status codes alone.
- Use Feroxbuster filters only after establishing a response baseline.
- Consult the official HTTP status-code registry for less common codes.

---

## 13. Quick Reference Table

| Code | Meaning |
|---|---|
| 100 | Continue |
| 101 | Switching Protocols |
| 102 | Processing |
| 103 | Early Hints |
| 200 | OK |
| 201 | Created |
| 202 | Accepted |
| 204 | No Content |
| 206 | Partial Content |
| 301 | Moved Permanently |
| 302 | Found |
| 303 | See Other |
| 304 | Not Modified |
| 307 | Temporary Redirect |
| 308 | Permanent Redirect |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 408 | Request Timeout |
| 409 | Conflict |
| 410 | Gone |
| 413 | Content Too Large |
| 414 | URI Too Long |
| 415 | Unsupported Media Type |
| 416 | Range Not Satisfiable |
| 418 | Unused |
| 421 | Misdirected Request |
| 422 | Unprocessable Content |
| 423 | Locked |
| 424 | Failed Dependency |
| 425 | Too Early |
| 426 | Upgrade Required |
| 428 | Precondition Required |
| 429 | Too Many Requests |
| 431 | Request Header Fields Too Large |
| 451 | Unavailable For Legal Reasons |
| 500 | Internal Server Error |
| 501 | Not Implemented |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |
| 505 | HTTP Version Not Supported |
| 506 | Variant Also Negotiates |
| 507 | Insufficient Storage |
| 508 | Loop Detected |
| 511 | Network Authentication Required |

---

## References

- [IANA — HTTP Status Code Registry](https://www.iana.org/assignments/http-status-codes)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
- [MDN — HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [cURL Documentation](https://curl.se/docs/)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
