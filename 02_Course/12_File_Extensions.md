
# 12. File Extensions

## 1. Introduction

Web applications often expose resources with different file extensions. A directory may contain HTML pages, JavaScript files, configuration files, documents, or server-side application files.

Directory discovery alone may not identify these resources.

For example, a wordlist containing:

```text
admin
login
config
backup
```

may discover:

```text
/admin
/login
/config
/backup
```

However, the application might expose:

```text
/admin.php
/login.html
/config.php
/backup.zip
```

Feroxbuster supports extension-based discovery through the `-x` or `--extensions` option.

This lesson covers how to use extensions effectively, select appropriate extensions, and understand their impact on scan size.

> **Important:** Only scan systems you own or have explicit permission to test. The labs in this lesson use a local environment.

---

## 2. Understanding File Extensions

A file extension is the suffix that follows the final dot in a filename.

Examples:

| File | Extension | Common Purpose |
|---|---|---|
| `index.html` | `.html` | HTML document |
| `login.php` | `.php` | PHP application |
| `app.js` | `.js` | JavaScript |
| `style.css` | `.css` | Stylesheet |
| `report.pdf` | `.pdf` | PDF document |
| `config.json` | `.json` | JSON data |
| `web.config` | `.config` | Application configuration |
| `index.jsp` | `.jsp` | Java Server Pages |
| `default.aspx` | `.aspx` | ASP.NET Web Forms |

Extensions can provide useful clues about an application's structure and technologies.

However, an extension does not prove which technology is running on the server. Applications can use URL rewriting, custom routing, or static file handling.

---

## 3. The -x Option

Feroxbuster uses `-x` or `--extensions` to append extensions to words from a wordlist.

Basic syntax:

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -x php
```

For each word, Feroxbuster also checks the corresponding `.php` candidate.

For example, a wordlist containing:

```text
admin
login
config
```

can generate candidates such as:

```text
/admin
/admin.php
/login
/login.php
/config
/config.php
```

The extension is appended to the word. It does not replace the original word.

### 3.1 Multiple Extensions

You can specify multiple extensions in several ways.

Using repeated flags:

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -x php -x html
```

Using comma-separated values:

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -x php,html,txt
```

Using space-separated values:

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -x php html txt
```

All three approaches are supported.

Feroxbuster also supports combining these formats.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt \
  -x pdf -x js,html -x php txt json
```

This adds the following extensions:

- `.pdf`
- `.js`
- `.html`
- `.php`
- `.txt`
- `.json`

**Tip:** You normally provide the extension without the leading dot.

---

## 4. Understanding Candidate Expansion

Extensions increase the number of candidate URLs generated from a wordlist.

Consider this wordlist:

```text
admin
login
config
backup
```

Without extensions, there are four basic candidates:

```text
/admin
/login
/config
/backup
```

With three extensions:

```bash
-x php,html,txt
```

Feroxbuster can also test extension-based candidates:

```text
/admin.php
/admin.html
/admin.txt

/login.php
/login.html
/login.txt

/config.php
/config.html
/config.txt

/backup.php
/backup.html
/backup.txt
```

The actual number of requests can increase significantly when extensions are combined with recursion and larger wordlists.

A simplified estimate:

\[
N \approx W \times (1 + E)
\]

Where:

- \(N\) = candidate count
- \(W\) = number of words
- \(E\) = number of extensions

For example:

- 1,000 words
- 5 extensions

\[
N \approx 1000 \times 6 = 6000
\]

This is a simplified estimate, not a guarantee of the exact number of HTTP requests. Recursion, filtering, errors, and other scan behavior can change the final count.

---

## 5. Choosing Extensions Strategically

Do not automatically use every extension you know.

Choose extensions based on available evidence and the application's likely structure.

### 5.1 PHP Applications

Potential extensions:

```text
php
html
txt
json
```

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -x php,html,txt,json
```

### 5.2 ASP.NET Applications

Potential extensions:

```text
aspx
ashx
asmx
config
```

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -x aspx,ashx,asmx,config
```

### 5.3 Java Applications

Potential extensions:

```text
jsp
jspx
html
json
```

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -x jsp,jspx,html,json
```

### 5.4 Static Web Applications

Potential extensions:

```text
html
js
css
json
xml
```

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -x html,js,css,json,xml
```

These are starting points, not mandatory extension lists. Select extensions according to the target's observed behavior and your authorized testing scope.

---

## 6. Extensions and Recursive Scanning

Extensions can be combined with recursive discovery.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -x php,html,txt \
  -d 2
```

This enables extension-based candidate discovery while allowing recursion up to the configured depth.

For a controlled, non-recursive scan:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -x php,html,txt \
  -n
```

Remember:

- `-x` adds extension-based candidates.
- `-d` controls recursion depth.
- `-n` disables recursive scanning.

These options serve different purposes.

### Practical Consideration

Combining a large wordlist, many extensions, and deep recursion can produce a substantial number of requests.

Start with a small, focused extension list. Expand it only when the results justify doing so.

---

## 7. Extension Discovery and Backup Extensions

Feroxbuster provides additional options related to extensions.

These options are different from manually specifying `-x`.

### 7.1 Dynamic Extension Collection

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -E
```

`-E` or `--collect-extensions` attempts to discover extensions dynamically and add them to the extension list.

This is different from manually supplying extensions through `-x`.

### 7.2 Backup Extension Collection

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -B
```

`-B` or `--collect-backups` automatically requests likely backup extensions for discovered URLs.

The documented default backup extensions are:

```text
~
.bak
.bak2
.old
.1
```

### 7.3 Important Differences

| Option | Purpose |
|---|---|
| `-x` | Manually specify extensions to search |
| `-E` | Dynamically discover extensions |
| `-B` | Request likely backup extensions for found URLs |

Do not confuse these options. They perform different tasks.

---

## 8. Local Lab: Extension Discovery

In this lab, you will create a local web directory containing files with different extensions.

### Step 1: Create the Lab Directory

```bash
mkdir -p ~/feroxbuster-labs/extensions
cd ~/feroxbuster-labs/extensions
```

### Step 2: Create Test Files

```bash
touch index.html
touch login.html
touch admin.php
touch config.php
touch report.pdf
touch app.js
touch style.css
touch data.json
```

The directory should contain:

```text
extensions/
├── index.html
├── login.html
├── admin.php
├── config.php
├── report.pdf
├── app.js
├── style.css
└── data.json
```

These are empty demonstration files. The PHP files will not execute through Python's basic HTTP server.

### Step 3: Start a Local HTTP Server

```bash
python3 -m http.server 8000
```

Keep this terminal running.

### Step 4: Create a Wordlist

Open another terminal:

```bash
cd ~/feroxbuster-labs/extensions
```

Create `wordlist.txt`:

```text
index
login
admin
config
report
app
style
data
```

### Step 5: Run Without Extensions

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -n
```

Observe the results.

### Step 6: Run With Extensions

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -x html,php,pdf,js,css,json \
  -n
```

Compare the results with the previous scan.

You should now be able to discover files such as:

```text
/index.html
/login.html
/admin.php
/config.php
/report.pdf
/app.js
/style.css
/data.json
```

The server returns these files as static content. It does not execute PHP.

### Step 7: Experiment With a Smaller Extension Set

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -x html,js \
  -n
```

Compare the results and request volume.

### Lab Questions

1. Which files were discovered without specifying extensions?
2. Which additional files appeared after using `-x`?
3. Why did the PHP files appear even though Python does not execute PHP?
4. What happens to the number of candidates when you add more extensions?
5. When would a smaller extension list be preferable?

---

## 9. Common Mistakes

### Mistake 1: Using Too Many Extensions

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w huge-wordlist.txt \
  -x php,html,txt,json,xml,js,css,pdf,zip,bak,old
```

A large extension list can increase scan volume without necessarily improving useful coverage.

**Better approach:** Begin with extensions supported by your observations.

### Mistake 2: Assuming an Extension Proves a Technology

Finding `login.php` does not prove that the server executes PHP.

A server may return the file as static content, rewrite the URL, or handle it through another mechanism.

**Better approach:** Treat extensions as clues, not definitive technology identification.

### Mistake 3: Confusing Extensions With Backup Discovery

`-x bak` manually adds `.bak` to candidates.

`-B` enables Feroxbuster's backup-extension collection behavior.

They are not interchangeable.

### Mistake 4: Ignoring Request Volume

Adding extensions increases candidate expansion.

**Better approach:** Use a focused wordlist, a limited extension set, and appropriate recursion depth.

---

## 10. Best Practices

1. Identify likely technologies before selecting extensions.
2. Start with a small extension list.
3. Use multiple extensions only when justified.
4. Consider the request volume before enabling recursion.
5. Compare scans with and without extensions.
6. Treat discovered extensions as clues rather than proof.
7. Understand the differences between `-x`, `-E`, and `-B`.
8. Perform scans only within authorized scope.
9. Keep useful output files for later analysis.
10. Validate interesting findings manually.

---

## 11. Knowledge Check

**Question 1:** Which option enables manual extension discovery?

A. `-d`

B. `-x`

C. `-t`

D. `-n`

**Question 2:** What does this command do?

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -x php,html
```

A. Searches only PHP files.

B. Searches only HTML files.

C. Adds both PHP and HTML extension candidates.

D. Disables recursion.

**Question 3:** What is the purpose of `-E`?

A. Disable extensions.

B. Dynamically collect extensions.

C. Export scan results.

D. Enable infinite recursion.

**Question 4:** What does `-B` do?

A. Collects likely backup extensions.

B. Changes the HTTP method.

C. Disables filtering.

D. Limits recursion depth.

**Question 5:** Does discovering `admin.php` prove that PHP is running on the server?

A. Yes.

B. No.

---

## 12. Essential Commands

| Command | Description |
|---|---|
| `-x php` | Search using PHP extensions |
| `-x php,html` | Search using multiple extensions |
| `-x php -x html` | Specify extensions through repeated flags |
| `--extensions` | Long form of `-x` |
| `-E` | Dynamically collect extensions |
| `-B` | Collect likely backup extensions |
| `-n` | Disable recursion |
| `-d 2` | Set recursion depth to 2 |

### Reference Command

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -x php,html,txt \
  -d 2 \
  -t 20 \
  -o extension-results.txt
```

---

## 13. Lesson Summary

In this lesson, you learned:

- What file extensions are.
- Why extension-based discovery matters.
- How to use `-x` and `--extensions`.
- How to specify multiple extensions.
- How extensions increase candidate expansion.
- How to select extensions based on application clues.
- How extensions interact with recursive scanning.
- The differences between `-x`, `-E`, and `-B`.
- How to perform a local extension-discovery lab.

The key lesson is that effective discovery is not about testing every possible extension. It is about choosing relevant extensions and controlling scan volume.

---

## 14. Next Lesson

**Lesson 13 — Status Code Filtering**

In the next lesson, you will learn how to interpret HTTP status codes and control which responses Feroxbuster displays.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
