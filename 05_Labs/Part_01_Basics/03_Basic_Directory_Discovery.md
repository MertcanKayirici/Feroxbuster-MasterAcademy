
# Lab 03 — Basic Directory Discovery

## 1. Lab Overview

In this lab, you will focus on discovering directories within a web application using Feroxbuster.

Directories are important discovery targets because they can contain additional pages, application functionality, static resources, and nested content.

You will use the local training environment created in Lab 01.

### Learning Objectives

By the end of this lab, you should be able to:

- Discover directories using Feroxbuster.
- Understand directory-related HTTP responses.
- Identify accessible directory paths.
- Verify discovered directories manually.
- Understand the difference between directory discovery and file discovery.
- Recognize how recursive scanning expands the discovery process.

---

## 2. Lab Environment

Start the local web server:

```bash
cd ~/feroxbuster-lab/public

python3 -m http.server 8000 --bind 127.0.0.1
```

Open a second terminal.

Verify connectivity:

```bash
curl -I http://127.0.0.1:8000
```

Your target:

```text
http://127.0.0.1:8000
```

Confirm that the following directories exist:

```text
public/
├── admin/
├── api/
├── assets/
├── backup/
├── docs/
├── internal/
└── uploads/
```

---

## 3. Understand Directory Discovery

Directory discovery involves testing candidate paths against a web server to identify accessible directories.

For example, a wordlist might contain:

```text
admin
api
backup
config
dashboard
docs
images
uploads
```

Feroxbuster constructs requests using these entries.

Example requests:

```text
http://127.0.0.1:8000/admin
http://127.0.0.1:8000/api
http://127.0.0.1:8000/backup
http://127.0.0.1:8000/docs
```

The server responds to each request.

Feroxbuster analyzes the responses and reports results according to its discovery and filtering behavior.

### Why Directories Matter

A discovered directory may contain:

- HTML pages
- API resources
- Application assets
- Documentation
- Administrative interfaces
- Additional nested directories

Discovering a directory can reveal new paths that were not included in the original wordlist.

---

## 4. Create a Directory Wordlist

Create a dedicated wordlist:

```bash
cd ~/feroxbuster-lab

cat > directory-wordlist.txt << 'EOF'
admin
api
assets
backup
docs
internal
uploads
dashboard
config
images
EOF
```

Inspect the entries:

```bash
cat directory-wordlist.txt
```

Count them:

```bash
wc -l directory-wordlist.txt
```

The wordlist contains 10 candidate directory names.

Some candidates intentionally do not exist. This helps you observe how Feroxbuster handles unsuccessful requests.

---

## 5. Run Your First Directory Discovery Scan

Execute:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/directory-wordlist.txt \
  -t 10
```

### Command Breakdown

| Argument | Description |
|---|---|
| `-u` | Specifies the target URL |
| `-w` | Specifies the wordlist |
| `-t 10` | Uses 10 concurrent threads |

Review the output.

Look for paths corresponding to the directories created in Lab 01.

Expected directory candidates include:

```text
/admin
/api
/assets
/backup
/docs
/internal
/uploads
```

The exact output depends on the server responses and active filtering settings.

---

## 6. Understand Directory HTTP Responses

A directory request can produce different HTTP status codes.

| Status Code | Meaning | Interpretation |
|---|---|---|
| 200 | OK | The server returned a successful response |
| 301 | Moved Permanently | The resource redirects to another URL |
| 302 | Found | The resource redirects temporarily |
| 403 | Forbidden | Access is denied |
| 404 | Not Found | The requested path was not found |
| 401 | Unauthorized | Authentication is required |

A directory does not always return the same status code.

For example:

```bash
curl -i http://127.0.0.1:8000/docs
```

Compare it with:

```bash
curl -i http://127.0.0.1:8000/docs/
```

The server may redirect the first request to the trailing-slash version.

### Important

A `403` response does not prove that a directory is empty or nonexistent.

Likewise, a `200` response does not automatically prove that the response represents a real directory. Always interpret results in context.

---

## 7. Verify Discovered Directories

Compare Feroxbuster results with the actual filesystem.

For example:

```bash
ls -la ~/feroxbuster-lab/public/docs/
```

Inspect the directory over HTTP:

```bash
curl -i http://127.0.0.1:8000/docs/
```

Repeat this process for other discoveries:

```bash
curl -i http://127.0.0.1:8000/admin/
curl -i http://127.0.0.1:8000/api/
curl -i http://127.0.0.1:8000/backup/
```

Record the status codes and compare them with the scan output.

This is an important habit: enumeration results should be validated rather than accepted without inspection.

---

## 8. Discover Nested Directories

The training environment contains a nested directory:

```text
public/
└── internal/
    └── reports/
        └── quarterly.html
```

A basic scan may discover `/internal`, but it may not immediately reveal `/internal/reports`.

Why?

Because the second directory is nested inside the first one.

To discover nested content, Feroxbuster can perform recursive scanning.

Run:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/directory-wordlist.txt \
  -t 10 \
  -d 2
```

### What Does `-d 2` Mean?

The `-d` option controls the maximum recursion depth.

A depth of 2 allows Feroxbuster to explore up to two recursive levels.

The exact number of discovered results depends on the wordlist and the target's directory structure.

---

## 9. Compare Non-Recursive and Recursive Scans

Run the first scan without recursion:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/directory-wordlist.txt \
  --no-recursion
```

Then run the recursive scan:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/directory-wordlist.txt \
  -d 2
```

Compare the results.

| Feature | Non-Recursive | Recursive |
|---|---|---|
| Root directory discovery | Yes | Yes |
| Nested directory discovery | No recursive expansion | Yes |
| Additional requests | Fewer | Potentially more |
| Scan complexity | Lower | Higher |

Record which additional paths appear in the recursive scan.

---

## 10. Save Directory Discovery Results

Create a results directory if it does not exist:

```bash
mkdir -p ~/feroxbuster-lab/results
```

Run the scan and save its results:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/directory-wordlist.txt \
  -t 10 \
  -d 2 \
  -o ~/feroxbuster-lab/results/directory-discovery.txt
```

Inspect the output:

```bash
cat ~/feroxbuster-lab/results/directory-discovery.txt
```

Compare it with your earlier scan.

---

## 11. Common Mistakes

| Mistake | Explanation | Solution |
|---|---|---|
| Using a file-oriented wordlist | It may contain few useful directory names | Choose a directory-focused wordlist |
| Ignoring trailing slashes | `/docs` and `/docs/` may behave differently | Inspect both URLs |
| Assuming 403 means nonexistent | Access restrictions can hide directory contents | Interpret the response carefully |
| Forgetting recursion | Nested directories may remain undiscovered | Use an appropriate recursion depth |
| Setting excessive depth | More requests may be generated | Start with a small depth |
| Ignoring false positives | Some applications return generic responses | Verify results manually |

---

## 12. Practical Tasks

Complete these tasks independently.

### Task 1 — Basic Directory Discovery

Use `directory-wordlist.txt` to discover directories on the local website.

Record at least five results.

### Task 2 — HTTP Response Comparison

Compare these requests:

```text
/docs
/docs/
/admin
/admin/
```

Record the HTTP status code for each request.

### Task 3 — Recursive Discovery

Run the scan with:

```bash
-d 2
```

Identify whether `/internal/reports` is discovered.

If it is not discovered, investigate whether the wordlist contains the required nested path candidate.

### Task 4 — Non-Recursive Comparison

Repeat the scan with:

```bash
--no-recursion
```

Compare the number and depth of discovered paths.

### Task 5 — Result Verification

Choose three discovered directories.

Verify each one using `curl` and inspect its corresponding local filesystem directory.

---

## 13. Knowledge Check

Answer these questions before continuing.

1. What is directory discovery?
2. Why are directories useful enumeration targets?
3. What is the difference between `/docs` and `/docs/`?
4. Does HTTP 403 mean that a directory does not exist?
5. What does the `-d` option control?
6. What is the difference between recursive and non-recursive scanning?
7. Why should you verify discovered directories manually?
8. Can a basic root-level scan always discover every nested resource?

---

## 14. Lab Completion Criteria

This lab is complete when:

- You have created a directory-focused wordlist.
- You have successfully scanned the local website.
- You understand common directory HTTP responses.
- You have compared URLs with and without trailing slashes.
- You have performed a recursive scan.
- You have compared recursive and non-recursive results.
- You have saved and verified your scan output.

---

## 15. Next Lab

**Lab 04 — File and Extension Discovery**

You will learn how to discover files using extensions such as `.html`, `.txt`, `.json`, and other web-related file types.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
