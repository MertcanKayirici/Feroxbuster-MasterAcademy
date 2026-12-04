
# Lab 02 — First Feroxbuster Scan

## 1. Lab Overview

In this lab, you will perform your first content discovery scan using Feroxbuster.

You will scan the local training website created in Lab 01 and learn how Feroxbuster identifies accessible files and directories.

This is your first practical exercise using Feroxbuster against a running web application.

### Learning Objectives

By the end of this lab, you should be able to:

- Execute a basic Feroxbuster scan.
- Specify a target URL.
- Select a wordlist.
- Understand the scan configuration displayed in the terminal.
- Interpret discovered HTTP responses.
- Save scan results to a file.
- Identify the difference between discovered and undiscovered resources.

---

## 2. Lab Environment Verification

Before starting, make sure the local web server is running.

Open your first terminal:

```bash
cd ~/feroxbuster-lab/public

python3 -m http.server 8000 --bind 127.0.0.1
```

Expected output:

```text
Serving HTTP on 127.0.0.1 port 8000
```

Open a second terminal and verify connectivity:

```bash
curl -I http://127.0.0.1:8000
```

You should receive a successful HTTP response.

### Verify Feroxbuster

```bash
feroxbuster --version
```

If both the web server and Feroxbuster are working, continue to the next section.

---

## 3. Choose a Wordlist

Feroxbuster uses wordlists to generate candidate paths.

For this lab, use a small wordlist so that the scan finishes quickly and its output remains easy to understand.

If SecLists is installed:

```bash
/usr/share/seclists/Discovery/Web-Content/common.txt
```

Verify the file:

```bash
ls -l /usr/share/seclists/Discovery/Web-Content/common.txt
```

If the file is unavailable, create a dedicated training wordlist.

### Create a Custom Wordlist

```bash
cd ~/feroxbuster-lab

cat > basic-wordlist.txt << 'EOF'
about
contact
admin
docs
backup
api
uploads
internal
assets
index
dashboard
getting-started
status
EOF
```

Inspect the wordlist:

```bash
cat basic-wordlist.txt
```

Count its entries:

```bash
wc -l basic-wordlist.txt
```

Expected result:

```text
13 basic-wordlist.txt
```

This wordlist contains paths that correspond to resources created in Lab 01.

---

## 4. Run Your First Scan

Execute the following command:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/basic-wordlist.txt
```

### Command Breakdown

| Argument | Description |
|---|---|
| `feroxbuster` | Starts the tool |
| `-u` | Specifies the target URL |
| `http://127.0.0.1:8000` | Local training website |
| `-w` | Specifies the wordlist |
| `basic-wordlist.txt` | Candidate paths to test |

Feroxbuster combines the target URL with each wordlist entry and sends HTTP requests.

For example:

```text
http://127.0.0.1:8000/admin
http://127.0.0.1:8000/docs
http://127.0.0.1:8000/backup
http://127.0.0.1:8000/api
```

The server responds to each request, and Feroxbuster reports responses that match its discovery and filtering behavior.

---

## 5. Understand the Initial Output

When Feroxbuster starts, it displays information about the current scan.

Typical configuration information includes:

| Field | Meaning |
|---|---|
| Target URL | Website being scanned |
| Threads | Number of concurrent request threads |
| Wordlist | Wordlist being used |
| Status Codes | HTTP response codes included |
| Timeout | Maximum time allowed for a request |
| User-Agent | HTTP User-Agent value |
| Recursion Depth | Maximum recursive scanning depth |
| Extract Links | Whether links are extracted from responses |

The exact display may differ between Feroxbuster versions and configuration files.

### Example Result Format

A typical result line looks like this:

```text
200      GET      12l      35w      450c  http://127.0.0.1:8000/about
```

The fields represent:

| Field | Meaning |
|---|---|
| `200` | HTTP status code |
| `GET` | HTTP method |
| `12l` | Response line count |
| `35w` | Response word count |
| `450c` | Response size in bytes |
| URL | Discovered resource |

The numbers above are illustrative. Actual values depend on the response content.

---

## 6. Identify Discovered Resources

Compare the results with the files and directories created in Lab 01.

Expected discoveries may include:

| Candidate | Expected Behavior |
|---|---|
| `/about` | May return 404 because only `about.html` exists |
| `/contact` | May return 404 because only `contact.html` exists |
| `/admin` | Directory may be discovered |
| `/docs` | Directory may be discovered |
| `/backup` | Directory may be discovered |
| `/api` | Directory may be discovered |
| `/uploads` | Directory may be discovered |
| `/internal` | Directory may be discovered |
| `/assets` | Directory may be discovered |

**Important:** Feroxbuster does not automatically append `.html` to every wordlist entry.

For example:

```text
about
```

and:

```text
about.html
```

are different candidate paths.

You will explore extension discovery in Lab 04.

---

## 7. Run a Scan With a Controlled Thread Count

Feroxbuster supports thread configuration through `-t`.

For this lab, use a smaller thread count:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  -t 10
```

This sets the number of concurrent threads to 10.

### Why Control Threads?

Thread count affects how many requests Feroxbuster can process concurrently.

Higher concurrency may:

- Increase scanning speed.
- Increase resource consumption.
- Increase pressure on the target.
- Produce more concurrent network activity.

For training environments, a moderate thread count is sufficient.

---

## 8. Save Scan Results

Feroxbuster can save results to an output file using `-o`.

Run:

```bash
mkdir -p ~/feroxbuster-lab/results

feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  -t 10 \
  -o ~/feroxbuster-lab/results/first-scan.txt
```

Inspect the saved results:

```bash
cat ~/feroxbuster-lab/results/first-scan.txt
```

Count the result lines:

```bash
wc -l ~/feroxbuster-lab/results/first-scan.txt
```

The output file is useful when you need to review findings after the scan has finished.

---

## 9. Compare Results With the Actual Website

A useful part of enumeration is verifying discoveries.

For example, if Feroxbuster reports:

```text
http://127.0.0.1:8000/docs
```

Check the corresponding directory:

```bash
ls -la ~/feroxbuster-lab/public/docs/
```

Inspect the HTTP response:

```bash
curl -i http://127.0.0.1:8000/docs/
```

Compare the result with the actual directory structure.

This helps you understand the difference between:

- A candidate path generated by a wordlist.
- A resource that actually exists.
- An HTTP response that confirms a resource is accessible.

---

## 10. Common Mistakes

| Mistake | Explanation | Solution |
|---|---|---|
| Server is not running | Feroxbuster cannot connect | Start the Python server |
| Incorrect target port | Requests go to the wrong port | Verify the server URL |
| Incorrect wordlist path | The scan cannot read the file | Check the path with `ls` |
| Expecting `.html` discovery | The wordlist contains only extensionless entries | Use an extension-aware wordlist |
| Misinterpreting 404 responses | A candidate path is not necessarily an existing resource | Verify paths with `curl` |
| Using too many threads | Unnecessary load on the lab server | Reduce `-t` |
| Forgetting output location | Results may be difficult to retrieve later | Use an explicit `-o` path |

---

## 11. Practical Tasks

Complete these tasks independently.

### Task 1 — Basic Discovery

Run a scan against:

```text
http://127.0.0.1:8000
```

Use your custom wordlist.

Record at least three discovered paths.

### Task 2 — Thread Configuration

Repeat the scan with:

```bash
-t 5
```

Observe the configuration displayed by Feroxbuster.

### Task 3 — Save Results

Save the scan output to:

```text
~/feroxbuster-lab/results/task-03.txt
```

Verify that the file exists.

### Task 4 — Manual Verification

Choose three discovered paths.

Verify each one with `curl`.

Compare the HTTP response codes with the Feroxbuster output.

### Task 5 — Wordlist Modification

Add the following entries to your wordlist:

```text
internal/reports
docs/getting-started.html
admin/dashboard.html
api/status.json
```

Run another scan and compare the results.

---

## 12. Knowledge Check

Answer these questions before continuing.

1. What does the `-u` option specify?
2. What is the purpose of the `-w` option?
3. What happens when a wordlist contains `about` but the actual resource is `about.html`?
4. What does the `200` HTTP status code generally indicate?
5. What does `-t 10` control?
6. Which option saves scan results to a file?
7. Why should discovered paths be verified manually?
8. What is the difference between a candidate path and a confirmed accessible resource?

---

## 13. Lab Completion Criteria

This lab is complete when:

- You have successfully run a Feroxbuster scan.
- You understand the target and wordlist arguments.
- You can identify the important fields in the scan output.
- You have changed the thread count.
- You have saved results to a file.
- You have manually verified discovered resources.

---

## 14. Next Lab

**Lab 03 — Basic Directory Discovery**

You will focus on identifying directories, understanding directory responses, and recognizing how Feroxbuster discovers nested website content.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
