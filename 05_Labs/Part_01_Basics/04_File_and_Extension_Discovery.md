
# Lab 04 — File and Extension Discovery

## 1. Lab Overview

In this lab, you will learn how to discover files with different extensions using Feroxbuster.

Web applications often contain resources that are not immediately visible through their directory structure.

Examples include:

- HTML pages
- JSON documents
- Text files
- JavaScript files
- CSS stylesheets
- Configuration-related files
- Backup files

Feroxbuster supports extension-based discovery through the `-x` option.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand extension-based file discovery.
- Use the `-x` option.
- Enumerate multiple file extensions.
- Compare scans with and without extensions.
- Discover files inside known directories.
- Verify discovered files using HTTP requests.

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

Target:

```text
http://127.0.0.1:8000
```

Confirm that the following files exist:

```text
public/
├── index.html
├── about.html
├── contact.html
├── assets/
│   ├── style.css
│   └── app.js
├── docs/
│   ├── index.html
│   ├── getting-started.html
│   └── api.html
├── admin/
│   ├── index.html
│   └── dashboard.html
├── backup/
│   └── old-site.html
├── api/
│   └── status.json
└── uploads/
    └── sample.txt
```

---

## 3. Understand File Extension Discovery

A wordlist contains candidate names that Feroxbuster uses to construct HTTP requests.

Consider this entry:

```text
about
```

Without extension discovery, Feroxbuster tests the candidate:

```text
http://127.0.0.1:8000/about
```

However, the actual file in our lab is:

```text
about.html
```

These are different paths.

To test additional extensions, use the `-x` option.

### Basic Syntax

```bash
feroxbuster -u TARGET -w WORDLIST -x EXTENSIONS
```

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  -x html
```

Feroxbuster can now test candidates with the specified extension.

For example:

```text
about.html
contact.html
admin.html
docs.html
```

The extension is appended to the wordlist entries.

---

## 4. Create a File Discovery Wordlist

Create a dedicated wordlist:

```bash
cd ~/feroxbuster-lab

cat > file-wordlist.txt << 'EOF'
about
contact
index
getting-started
dashboard
old-site
status
sample
style
app
api
EOF
```

Inspect the wordlist:

```bash
cat file-wordlist.txt
```

Count the entries:

```bash
wc -l file-wordlist.txt
```

The list contains candidate filenames without extensions.

---

## 5. Discover HTML Files

Run Feroxbuster with the HTML extension:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/file-wordlist.txt \
  -x html
```

### What Happens?

Feroxbuster appends `.html` to each wordlist entry.

Examples:

```text
about.html
contact.html
index.html
getting-started.html
dashboard.html
old-site.html
```

Compare the discovered results with the actual files in the lab.

### Manual Verification

Check an existing file:

```bash
curl -I http://127.0.0.1:8000/about.html
```

Check a nonexistent candidate:

```bash
curl -I http://127.0.0.1:8000/dashboard.html
```

The second request should return a 404 response at the root directory because the actual dashboard file is inside `/admin/`.

This demonstrates why the correct directory context matters.

---

## 6. Discover Multiple File Extensions

Feroxbuster supports multiple extensions in a single command.

Use commas to separate extension names:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/file-wordlist.txt \
  -x html,txt,json
```

This tests candidates using:

- `.html`
- `.txt`
- `.json`

For example:

```text
about.html
about.txt
about.json

status.html
status.txt
status.json

sample.html
sample.txt
sample.json
```

The actual results depend on which files exist.

### Important

Do not include the leading dot in extension values.

Correct:

```bash
-x html,txt,json
```

Incorrect:

```bash
-x .html,.txt,.json
```

---

## 7. Discover Static Assets

The training website contains CSS and JavaScript files.

Use:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/file-wordlist.txt \
  -x css,js
```

This allows Feroxbuster to test paths such as:

```text
style.css
app.css
style.js
app.js
```

However, the actual files are located inside the `assets` directory.

To discover them, include the directory in your wordlist or scan that directory directly.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000/assets/ \
  -w ~/feroxbuster-lab/file-wordlist.txt \
  -x css,js
```

This changes the target context to the assets directory.

---

## 8. Discover Files Inside Specific Directories

You do not always need to begin at the website root.

Feroxbuster can scan a specific directory.

### Documentation Directory

```bash
feroxbuster -u http://127.0.0.1:8000/docs/ \
  -w ~/feroxbuster-lab/file-wordlist.txt \
  -x html
```

Potential discoveries include:

```text
index.html
getting-started.html
api.html
```

### Administration Directory

```bash
feroxbuster -u http://127.0.0.1:8000/admin/ \
  -w ~/feroxbuster-lab/file-wordlist.txt \
  -x html
```

Potential discoveries include:

```text
index.html
dashboard.html
```

### API Directory

```bash
feroxbuster -u http://127.0.0.1:8000/api/ \
  -w ~/feroxbuster-lab/file-wordlist.txt \
  -x json
```

Potential discovery:

```text
status.json
```

These exercises demonstrate how the target URL determines the path prefix used for discovery.

---

## 9. Compare Scans With and Without Extensions

Run a scan without extension discovery:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/file-wordlist.txt \
  --no-recursion
```

Then run the same scan with HTML discovery:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/file-wordlist.txt \
  -x html \
  --no-recursion
```

Compare the results.

| Feature | Without `-x` | With `-x html` |
|---|---|---|
| Tests extensionless candidates | Yes | Yes |
| Tests `.html` candidates | No | Yes |
| Additional requests | Fewer | More |
| Potential file discoveries | Limited | Expanded |

The exact request count depends on the wordlist, recursion, and other settings.

---

## 10. Save File Discovery Results

Create a results directory if necessary:

```bash
mkdir -p ~/feroxbuster-lab/results
```

Run an extension-based scan:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/file-wordlist.txt \
  -x html,txt,json \
  -o ~/feroxbuster-lab/results/file-discovery.txt
```

Inspect the output:

```bash
cat ~/feroxbuster-lab/results/file-discovery.txt
```

Count the output lines:

```bash
wc -l ~/feroxbuster-lab/results/file-discovery.txt
```

Keep this file for comparison with later labs.

---

## 11. Common Mistakes

| Mistake | Explanation | Solution |
|---|---|---|
| Forgetting `-x` | Only extensionless candidates are tested | Specify the required extensions |
| Adding leading dots | Extension values use names without leading dots | Use `html`, not `.html` |
| Using too many extensions | The number of generated requests increases | Select relevant extensions |
| Scanning the wrong directory | Files may exist under another path | Adjust the target URL |
| Expecting automatic PHP execution | File discovery does not execute PHP | Use an appropriate PHP-enabled lab server |
| Using an unsuitable wordlist | Candidate names do not match actual files | Select a relevant wordlist |
| Ignoring response codes | Some results may represent redirects or errors | Verify responses with `curl` |

---

## 12. Practical Tasks

Complete these tasks independently.

### Task 1 — HTML Discovery

Use:

```bash
-x html
```

Discover HTML files in the local website.

Record at least three results.

### Task 2 — Multiple Extensions

Run:

```bash
-x html,txt,json
```

Compare the output with Task 1.

### Task 3 — Asset Discovery

Scan:

```text
http://127.0.0.1:8000/assets/
```

Use:

```bash
-x css,js
```

Identify the CSS and JavaScript files.

### Task 4 — Documentation Discovery

Scan:

```text
http://127.0.0.1:8000/docs/
```

Identify the documentation files.

### Task 5 — API File Discovery

Scan:

```text
http://127.0.0.1:8000/api/
```

Use:

```bash
-x json
```

Find `status.json`.

### Task 6 — Result Comparison

Compare the results of scans with and without extensions.

Explain why the results differ.

---

## 13. Knowledge Check

Answer these questions before continuing.

1. What does the `-x` option do?
2. Why does the word `about` not automatically discover `about.html`?
3. How do you specify multiple extensions?
4. Should extension names include a leading dot?
5. How can you scan only the `/docs/` directory?
6. Why might a file remain undiscovered even when its extension is correct?
7. What is the difference between file discovery and directory discovery?
8. Why should you avoid using an unnecessarily large extension list?

---

## 14. Lab Completion Criteria

This lab is complete when:

- You understand extension-based discovery.
- You have used `-x html`.
- You have tested multiple extensions.
- You have discovered CSS and JavaScript assets.
- You have scanned specific directories.
- You have discovered the JSON API status file.
- You have saved and compared scan results.

---

## 15. Next Lab

**Lab 05 — Reading Scan Results**

You will learn how to interpret Feroxbuster output, understand response metadata, distinguish useful findings from noise, and organize discovered resources.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
