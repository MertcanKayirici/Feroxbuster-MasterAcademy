
# 19. Analyzing HTTP Responses

## Introduction

Effective web content discovery requires more than identifying HTTP status codes. A response may return `200 OK` for a nonexistent resource, redirect to another endpoint, or display a custom error page.

In this lesson, we will analyze HTTP responses and learn how to distinguish meaningful discoveries from misleading results.

The objective is to understand what the server actually returns and how Feroxbuster interprets those responses.

## Learning Objectives

By the end of this lesson, you will be able to:

- Understand the structure of an HTTP response.
- Inspect response headers and bodies.
- Compare existing and nonexistent resources.
- Identify redirects and custom error pages.
- Recognize potential soft 404 responses.
- Analyze response size, word count, and line count.
- Use response characteristics to improve Feroxbuster filtering.

---

## 1. Anatomy of an HTTP Response

An HTTP response consists of three primary components:

1. Status line
2. Response headers
3. Response body

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=UTF-8
Content-Length: 1250
Server: nginx
Cache-Control: no-cache

<html>
<head>
    <title>Dashboard</title>
</head>
<body>
    <h1>Welcome</h1>
</body>
</html>
```

### 1.1 Status Line

The status line contains:

- HTTP protocol version.
- Status code.
- Status description.

Common examples:

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 301 | Moved Permanently |
| 302 | Found |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 500 | Internal Server Error |

A status code alone does not prove that a resource exists.

For example, a server may return `200 OK` for every requested path, including nonexistent ones.

This behavior is commonly associated with soft 404 responses.

### 1.2 Response Headers

Headers provide additional information about the response.

| Header | Purpose |
|---|---|
| Content-Type | Describes the response media type |
| Content-Length | Indicates the message body length when provided |
| Location | Specifies a redirect destination |
| Server | May identify server software |
| Set-Cookie | Sends cookies to the client |
| Cache-Control | Defines caching behavior |
| Content-Encoding | Indicates content encoding |
| X-Request-ID | May identify a request for tracing |
| Strict-Transport-Security | Provides an HTTPS security policy |

Headers can help identify application behavior, authentication requirements, redirects, and server configuration.

Do not assume that every server exposes all these headers.

### 1.3 Response Body

The response body contains the actual response content.

It may include:

- HTML documents.
- JSON data.
- XML documents.
- Plain text.
- Images or other binary content.
- Application error messages.

Two endpoints can return the same status code but completely different response bodies.

For this reason, response body analysis is an important part of content discovery.

---

## 2. Inspecting Responses with cURL

Before running a directory discovery scan, inspect the target manually.

Use a local application or an authorized testing environment.

### 2.1 Display Headers and Body

```bash
curl -i http://127.0.0.1:8000/
```

The `-i` option displays response headers together with the response body.

### 2.2 Display Headers Only

```bash
curl -I http://127.0.0.1:8000/
```

This sends a HEAD request.

Important: HEAD and GET requests can produce different responses depending on the application. Use GET when you need to inspect the actual response body.

### 2.3 Save Headers and Body Separately

```bash
curl -sS \
  -D headers.txt \
  -o body.txt \
  http://127.0.0.1:8000/
```

Explanation:

- `-sS`: Suppresses normal progress output while preserving errors.
- `-D`: Writes response headers to a file.
- `-o`: Writes the response body to a file.

Inspect the results:

```bash
cat headers.txt
cat body.txt
```

### 2.4 Measure the Response Body

```bash
wc -c body.txt
wc -w body.txt
wc -l body.txt
```

These commands measure:

| Command | Measurement |
|---|---|
| `wc -c` | Bytes |
| `wc -w` | Words |
| `wc -l` | Newline characters |

These measurements are useful when investigating response differences.

Remember that line count is based on newline characters, not necessarily the number of visually displayed lines.

---

## 3. Comparing Existing and Nonexistent Resources

A discovery tool needs a baseline.

Before scanning, compare a resource that should exist with a path that should not exist.

Example:

```bash
curl -sS -D existing_headers.txt \
  -o existing_body.txt \
  http://127.0.0.1:8000/

curl -sS -D missing_headers.txt \
  -o missing_body.txt \
  http://127.0.0.1:8000/this-path-should-not-exist
```

Measure both responses:

```bash
wc -c existing_body.txt missing_body.txt
wc -w existing_body.txt missing_body.txt
wc -l existing_body.txt missing_body.txt
```

Compare response bodies:

```bash
diff -u existing_body.txt missing_body.txt
```

Calculate hashes:

```bash
sha256sum existing_body.txt missing_body.txt
```

### Understanding the Results

Consider these possible observations:

| Observation | Possible Interpretation |
|---|---|
| Different status codes | Different server behavior |
| Same status, different body | Different application responses |
| Same body size | Potentially similar responses |
| Identical hashes | Identical body content |
| Different headers | Different response metadata |
| Redirect to login | Authentication may be required |

These are investigation clues, not definitive conclusions.

For example, two different pages may have the same body size. Conversely, a dynamic timestamp may cause two otherwise identical pages to have different hashes.

---

## 4. Understanding Redirect Responses

Redirects can reveal how an application handles paths.

Common redirect codes:

- `301`: Permanent redirect.
- `302`: Temporary redirect.
- `303`: See Other.
- `307`: Temporary redirect that preserves the request method.
- `308`: Permanent redirect that preserves the request method.

Inspect a redirect without following it:

```bash
curl -i http://127.0.0.1:8000/admin
```

Look for:

```http
HTTP/1.1 302 Found
Location: /login
```

Follow redirects:

```bash
curl -i -L http://127.0.0.1:8000/admin
```

The `-L` option instructs cURL to follow redirects.

### Feroxbuster Redirect Handling

Feroxbuster can follow redirects using:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -r
```

The `-r` option enables redirect following.

Compare the results with and without `-r`.

A redirect may reveal:

- Login pages.
- Canonical URL behavior.
- Trailing slash normalization.
- Authentication requirements.
- Application routing rules.

Do not automatically treat every redirect as a valid discovery.

---

## 5. Understanding Soft 404 Responses

A soft 404 occurs when an application returns a response that behaves like a missing-resource page without necessarily using HTTP status `404`.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

Response body:

```html
<html>
<head>
    <title>Page Not Found</title>
</head>
<body>
    <h1>We could not find this page.</h1>
</body>
</html>
```

The server returns `200 OK`, but the requested resource does not exist.

### Why Is This Important?

A directory discovery tool may encounter thousands of paths.

If nonexistent paths consistently return `200 OK`, status-code filtering alone may not remove the false positives.

You need to investigate additional response characteristics:

- Body size.
- Word count.
- Line count.
- Response content.
- Similarity between responses.
- Redirect behavior.

### Practical Test

Request several random paths:

```bash
curl -i http://127.0.0.1:8000/random-one
curl -i http://127.0.0.1:8000/random-two
curl -i http://127.0.0.1:8000/random-three
```

Compare their response bodies.

If the application returns the same custom error page for every nonexistent path, you have identified a potential soft 404 pattern.

---

## 6. Response Fingerprinting

Response fingerprinting means comparing response characteristics to identify patterns.

Useful characteristics include:

| Characteristic | What It Can Reveal |
|---|---|
| Status code | Application response category |
| Body size | Similar or different response content |
| Word count | Content structure |
| Line count | Text layout |
| Response headers | Server and application behavior |
| Body hash | Exact body equality |
| Redirect destination | Routing behavior |
| Content-Type | Response format |

### 6.1 Exact Body Comparison

Use:

```bash
sha256sum response_one.txt response_two.txt
```

Matching hashes indicate identical file contents.

Different hashes indicate that at least one byte differs.

### 6.2 Identify Dynamic Content

Some applications include dynamic values in responses:

- Timestamps.
- Session identifiers.
- CSRF tokens.
- Request identifiers.
- Randomized error messages.

These values can make otherwise similar pages appear different.

Example:

```html
<h1>Page Not Found</h1>
<p>Request ID: 184729</p>
```

Another request:

```html
<h1>Page Not Found</h1>
<p>Request ID: 592841</p>
```

The pages have different content, but their overall behavior may be equivalent.

Do not rely exclusively on hashes when dynamic content is present.

---

## 7. Analyzing Responses with Feroxbuster

Run a scan against an authorized local target:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt
```

Observe the reported response information.

Depending on the output format and verbosity, Feroxbuster can provide useful details such as:

- HTTP status code.
- Response size.
- Word count.
- Line count.
- Discovered URL.
- Redirect information.

The exact output can vary by version and configuration.

### 7.1 Investigate a Candidate Endpoint

Suppose Feroxbuster discovers:

```text
http://127.0.0.1:8000/admin
```

Do not immediately assume that this is a valid administrative interface.

Investigate it:

```bash
curl -i http://127.0.0.1:8000/admin
```

Then inspect:

1. Status code.
2. Response headers.
3. Response body.
4. Redirect destination.
5. Whether authentication is required.
6. Whether the response differs from a random nonexistent path.

### 7.2 Compare Response Sizes

Feroxbuster supports response-size filtering with `-S`.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -S 1250
```

This filters responses matching the specified size.

Use the response measurements from your baseline tests to determine whether a size filter is appropriate.

### 7.3 Compare Word and Line Counts

Word count filtering:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -W 250
```

Line count filtering:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt \
  -N 35
```

These are examples of individual filters. Do not copy their values without measuring your own target responses.

For more detailed filtering behavior, see:

- `10_Size_Word_and_Line_Filters.md`
- `11_Regex_and_Similarity_Filters.md`
- `12_Auto_Filtering_and_Calibration.md`

---

## 8. Practical Lab 1: Inspect an HTTP Response

### Objective

Inspect an HTTP response and identify its main components.

### Tasks

1. Start a local web application.
2. Request its homepage using cURL.
3. Save the headers and body separately.
4. Identify the status code.
5. Identify the Content-Type header.
6. Measure the response body.
7. Explain what the response tells you.

Commands:

```bash
curl -i http://127.0.0.1:8000/
```

```bash
curl -sS \
  -D headers.txt \
  -o body.txt \
  http://127.0.0.1:8000/
```

```bash
wc -c body.txt
wc -w body.txt
wc -l body.txt
```

### Expected Observations

You should be able to identify:

- The HTTP status code.
- The response headers.
- The response body.
- The body size.
- The word and line counts.

Actual values depend on your local application.

---

## 9. Practical Lab 2: Detect a Potential Soft 404

### Objective

Determine whether nonexistent paths return a consistent response.

### Tasks

Request multiple random paths:

```bash
curl -sS \
  -D missing_one_headers.txt \
  -o missing_one.txt \
  http://127.0.0.1:8000/random-one
```

```bash
curl -sS \
  -D missing_two_headers.txt \
  -o missing_two.txt \
  http://127.0.0.1:8000/random-two
```

```bash
curl -sS \
  -D missing_three_headers.txt \
  -o missing_three.txt \
  http://127.0.0.1:8000/random-three
```

Compare the files:

```bash
wc -c missing_*.txt
```

```bash
sha256sum missing_*.txt
```

```bash
diff -u missing_one.txt missing_two.txt
```

### Analysis Questions

1. Do all paths return the same status code?
2. Are their response sizes identical?
3. Are their body contents identical?
4. Does the application display a custom error page?
5. What additional test would help confirm your conclusion?

Do not conclude that a soft 404 exists based on one response alone.

---

## 10. Practical Lab 3: Compare Feroxbuster Results with cURL

### Objective

Validate a discovery result manually.

### Tasks

1. Run Feroxbuster against your local target.
2. Select one discovered endpoint.
3. Request it manually with cURL.
4. Inspect its headers and body.
5. Request a random nonexistent path.
6. Compare both responses.
7. Decide whether the discovery is meaningful.

Example scan:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w /path/to/wordlist.txt
```

Manual inspection:

```bash
curl -i http://127.0.0.1:8000/discovered-path
```

Baseline comparison:

```bash
curl -i http://127.0.0.1:8000/nonexistent-random-path
```

### Analysis Questions

- Does the discovered endpoint return a different response?
- Is the response a redirect?
- Does it require authentication?
- Is its body meaningfully different?
- Could it be a custom error response?

Document your findings rather than relying exclusively on the scanner output.

---

## 11. Common Mistakes

### Mistake 1: Trusting HTTP 200

A `200 OK` response does not guarantee that a resource exists.

**Correction:** Compare the response body with known nonexistent paths.

### Mistake 2: Using Only Status Codes

Different endpoints can return the same status code.

**Correction:** Inspect headers, body content, size, word count, and line count.

### Mistake 3: Treating Equal Sizes as Identical Responses

Two different pages can have the same number of bytes.

**Correction:** Compare their actual contents.

### Mistake 4: Treating Different Hashes as Completely Different Pages

Dynamic values can change the hash even when the underlying page is effectively the same.

**Correction:** Inspect the differences and identify dynamic fields.

### Mistake 5: Ignoring Redirects

A redirect may lead to an important application endpoint.

**Correction:** Inspect the `Location` header and compare behavior with redirect following enabled.

### Mistake 6: Applying Filters Without a Baseline

Arbitrary filters can hide valid discoveries.

**Correction:** Measure the target's responses before selecting filtering rules.

---

## 12. Best Practices

- Establish a baseline before scanning.
- Compare existing and nonexistent paths.
- Inspect response headers and bodies.
- Investigate redirects separately.
- Look for soft 404 behavior.
- Use body size, word count, and line count as supporting evidence.
- Account for dynamic response content.
- Validate interesting discoveries manually.
- Keep a record of your observations.
- Only scan systems you own or have explicit permission to test.

---

## 13. Knowledge Check

Answer the following questions without looking back at the lesson.

### Question 1

What are the three main components of an HTTP response?

### Question 2

Why is `200 OK` insufficient to confirm that a resource exists?

### Question 3

What is a soft 404?

### Question 4

Which cURL option displays response headers together with the response body?

### Question 5

What is the difference between `Content-Length` and measuring a downloaded body with `wc -c`?

### Question 6

Why might two responses with different SHA-256 hashes still represent effectively the same error page?

### Question 7

Which Feroxbuster option enables redirect following?

### Question 8

Why should you compare a discovered endpoint against a random nonexistent path?

---

## 14. Lesson Summary

In this lesson, you learned how to analyze HTTP responses instead of relying only on status codes.

Key concepts:

- HTTP response anatomy.
- Status codes and response headers.
- Response body inspection.
- cURL-based analysis.
- Response size, word count, and line count.
- Redirect handling.
- Soft 404 identification.
- Response fingerprinting.
- Manual validation of Feroxbuster discoveries.

The most important principle is:

**A scanner reports observations. You must investigate whether those observations represent meaningful resources.**

---

## 15. References

- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster Command-Line Reference](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster GitHub Repository](https://github.com/epi052/feroxbuster)
- [MDN - HTTP Messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Messages)
- [MDN - HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)

---

## Next Lesson

**20. Identifying Wildcard Responses**

In the next lesson, we will investigate wildcard responses, understand how applications respond to unpredictable paths, and learn how to recognize misleading discovery results.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
