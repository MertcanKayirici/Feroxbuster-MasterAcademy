
# Lab 05 — Reading Scan Results

## 1. Lab Overview

Running a Feroxbuster scan is only the first step of content discovery.

The next step is understanding the results.

A scan may return directories, files, redirects, forbidden resources, and responses that require further investigation. Being able to interpret these findings is essential for an effective web assessment.

In this lab, you will learn how to read Feroxbuster output, interpret HTTP status codes, understand response metadata, and verify discovered resources.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand the structure of Feroxbuster output.
- Interpret common HTTP status codes.
- Recognize file and directory discoveries.
- Understand response size, word count, and line count.
- Identify potentially interesting results.
- Verify findings manually.
- Save and organize scan results.

---

## 2. Lab Environment

Start the local web server:

```bash
cd ~/feroxbuster-lab/public

python3 -m http.server 8000 --bind 127.0.0.1
```

Open a second terminal and verify the target:

```bash
curl -I http://127.0.0.1:8000
```

Target:

```text
http://127.0.0.1:8000
```

Use the wordlist created in the previous labs:

```text
~/feroxbuster-lab/basic-wordlist.txt
```

---

## 3. Run Your First Results Analysis Scan

Execute a basic scan:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/basic-wordlist.txt
```

Observe the output.

A typical result line may look similar to:

```text
200      GET       12l       35w      450c http://127.0.0.1:8000/about.html
```

The exact values depend on the response returned by the server.

The output contains several important pieces of information.

| Field | Meaning |
|---|---|
| `200` | HTTP response status code |
| `GET` | HTTP request method |
| `12l` | Number of response lines |
| `35w` | Number of response words |
| `450c` | Response size in bytes |
| URL | Discovered resource |

These values help you understand what Feroxbuster found.

---

## 4. Understand HTTP Status Codes

HTTP status codes describe the result of an HTTP request.

Feroxbuster uses these responses to help identify accessible resources.

### Common Status Codes

| Status Code | Meaning | Interpretation |
|---|---|---|
| `200` | OK | The request succeeded |
| `204` | No Content | The request succeeded without a response body |
| `301` | Moved Permanently | The resource has a permanent redirect |
| `302` | Found | The resource has a temporary redirect |
| `307` | Temporary Redirect | The request is temporarily redirected |
| `308` | Permanent Redirect | The request is permanently redirected |
| `400` | Bad Request | The server rejected the request |
| `401` | Unauthorized | Authentication is required |
| `403` | Forbidden | Access is denied |
| `404` | Not Found | The requested resource was not found |
| `405` | Method Not Allowed | The HTTP method is not supported |
| `500` | Internal Server Error | The server encountered an error |

### Important Observations

A `200` response usually indicates that a resource was successfully returned.

A `301` or `302` response may indicate that a resource exists but redirects elsewhere.

A `403` response can be interesting because the server may recognize the requested path while denying access.

A `401` response may indicate an authentication-protected resource.

A `404` response generally indicates that the requested resource was not found.

However, status codes alone do not establish whether a resource is important or sensitive.

Always investigate the context.

---

## 5. Understand Response Metadata

Feroxbuster provides additional response information.

Consider this example:

```text
200      GET       12l       35w      450c http://127.0.0.1:8000/about.html
```

### Lines (`l`)

The line count indicates how many lines are present in the response body.

Example:

```text
12l
```

This means the response contains 12 lines.

### Words (`w`)

The word count indicates how many words are present in the response body.

Example:

```text
35w
```

This means the response contains 35 words.

### Content Size (`c`)

The content size represents the response body size in bytes.

Example:

```text
450c
```

This means the response body contains 450 bytes.

### Why Does This Matter?

Response metadata helps you compare resources.

For example:

| Resource | Status | Size |
|---|---:|---:|
| `/about.html` | 200 | 450 bytes |
| `/contact.html` | 200 | 620 bytes |
| `/admin/` | 403 | 180 bytes |

A larger response does not automatically mean that a resource is more important.

However, differences in response size, word count, and line count can help identify unusual responses.

---

## 6. Investigate Interesting Results

Not every discovered resource has the same significance.

Consider these hypothetical findings:

```text
200  http://127.0.0.1:8000/about.html
200  http://127.0.0.1:8000/contact.html
301  http://127.0.0.1:8000/docs
403  http://127.0.0.1:8000/admin/
404  http://127.0.0.1:8000/unknown
```

You should investigate each result rather than immediately drawing conclusions.

### Example 1 — Successful Response

```bash
curl -i http://127.0.0.1:8000/about.html
```

Inspect:

- HTTP status code.
- Response headers.
- Response body.
- Content type.

### Example 2 — Redirect

```bash
curl -I http://127.0.0.1:8000/docs
```

Inspect the response headers for:

```text
Location:
```

This header indicates the redirect destination when one is supplied.

You can follow redirects with:

```bash
curl -L -I http://127.0.0.1:8000/docs
```

### Example 3 — Forbidden Response

```bash
curl -i http://127.0.0.1:8000/admin/
```

Inspect the response.

A `403` response does not prove that the directory contains sensitive information. It only indicates that the server denied the request.

---

## 7. Verify Discovered Resources Manually

Automated discovery should be followed by manual verification.

Use `curl` to inspect a resource:

```bash
curl -i http://127.0.0.1:8000/about.html
```

Display only the response headers:

```bash
curl -I http://127.0.0.1:8000/about.html
```

Display the response body:

```bash
curl -s http://127.0.0.1:8000/about.html
```

Follow redirects:

```bash
curl -L -i http://127.0.0.1:8000/docs
```

Check a JSON resource:

```bash
curl -i http://127.0.0.1:8000/api/status.json
```

### Verification Checklist

For each interesting result, ask:

1. Does the resource respond?
2. What status code does it return?
3. Does it redirect?
4. What content type does it return?
5. Does the response contain useful information?
6. Does the resource require authentication?
7. Is the result relevant to the assessment?

---

## 8. Save and Organize Scan Results

Create a results directory:

```bash
mkdir -p ~/feroxbuster-lab/results
```

Run a scan and save the output:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  -o ~/feroxbuster-lab/results/basic-scan.txt
```

Inspect the saved results:

```bash
cat ~/feroxbuster-lab/results/basic-scan.txt
```

Search for successful responses:

```bash
grep -E '^[[:space:]]*200' \
  ~/feroxbuster-lab/results/basic-scan.txt
```

Search for forbidden responses:

```bash
grep -E '^[[:space:]]*403' \
  ~/feroxbuster-lab/results/basic-scan.txt
```

Search for redirects:

```bash
grep -E '^[[:space:]]*30[1278]' \
  ~/feroxbuster-lab/results/basic-scan.txt
```

These commands provide a simple way to review saved output.

The exact formatting of output can vary between Feroxbuster versions and output modes. If a pattern does not match your output, inspect the file first and adapt the expression.

---

## 9. JSON Output

Feroxbuster can produce newline-delimited JSON output using `--json`.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  --json \
  -o ~/feroxbuster-lab/results/basic-scan.json
```

Inspect the output:

```bash
cat ~/feroxbuster-lab/results/basic-scan.json
```

JSON output is useful when you want to process scan results with scripts or other tools.

### Important

Feroxbuster's JSON output uses NDJSON (newline-delimited JSON).

Each line is a separate JSON object rather than one large JSON array.

For example, a file may contain multiple JSON objects on separate lines.

You can inspect individual records with:

```bash
head -n 5 ~/feroxbuster-lab/results/basic-scan.json
```

---

## 10. Common Analysis Mistakes

| Mistake | Why It Is a Problem | Better Approach |
|---|---|---|
| Treating every `200` as important | A successful response may contain ordinary content | Inspect the response body |
| Ignoring `403` responses | Potentially relevant paths may be overlooked | Verify the resource and its context |
| Assuming redirects are failures | Redirects may reveal useful paths | Inspect the `Location` header |
| Trusting status codes alone | Status codes do not explain the full response | Examine headers and body |
| Ignoring response size | Unusual responses may be missed | Compare metadata |
| Skipping manual verification | Automated results can be misleading | Confirm findings with `curl` |
| Losing scan output | Results become difficult to reproduce | Save output files consistently |

---

## 11. Practical Tasks

Complete the following exercises using your local lab.

### Task 1 — Identify Successful Responses

Run a basic scan.

Record at least three resources that return successful responses.

### Task 2 — Analyze Response Metadata

Choose two discovered files.

Compare:

- Status code
- Response size
- Word count
- Line count

Explain the differences.

### Task 3 — Verify a JSON Resource

Inspect:

```text
/api/status.json
```

Use `curl` to examine its headers and response body.

### Task 4 — Inspect a Directory

Inspect:

```text
/docs/
```

Determine whether the directory returns a successful response or redirects.

### Task 5 — Save Scan Results

Save a scan to:

```text
~/feroxbuster-lab/results/analysis-scan.txt
```

Use `grep` to extract selected status codes.

### Task 6 — Generate JSON Output

Run a scan with `--json`.

Inspect the first five lines and explain why the output is newline-delimited JSON.

---

## 12. Knowledge Check

Answer these questions before continuing.

1. What information does a typical Feroxbuster result line contain?
2. What does HTTP status code `200` indicate?
3. Why might a `403` response be worth investigating?
4. What is the purpose of the `Location` response header?
5. What do `l`, `w`, and `c` represent?
6. Why should you manually verify discovered resources?
7. How can you save scan output to a file?
8. What is the difference between regular output and `--json` output?
9. What does NDJSON mean?
10. Why should you avoid judging a resource only by its HTTP status code?

---

## 13. Lab Completion Criteria

This lab is complete when:

- You can interpret a standard Feroxbuster result line.
- You understand common HTTP status codes.
- You can interpret response metadata.
- You can investigate redirects and forbidden responses.
- You can verify discovered resources using `curl`.
- You can save and review scan output.
- You understand the purpose of NDJSON output.

---

## 14. Part 01 Completion

You have completed the **Basics** lab series.

You should now understand:

- Lab environment preparation.
- Your first Feroxbuster scan.
- Basic directory discovery.
- File and extension discovery.
- Scan result interpretation.

### Next Part

**Part 02 — Enumeration**

You will move beyond basic discovery and explore wordlists, recursion, depth control, multiple extensions, and more advanced target enumeration.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
