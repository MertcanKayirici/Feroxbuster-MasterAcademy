
# Lab 29 — Hidden Content Discovery

## Objective

Learn how to discover hidden files, directories, backup artifacts, and potentially exposed resources during a CTF-style web enumeration exercise using Feroxbuster.

By the end of this lab, you should be able to:

- Identify hidden directories and files.
- Use targeted wordlists to discover content.
- Combine directory recursion with extension discovery.
- Recognize backup and configuration artifacts.
- Interpret findings and determine which paths deserve further investigation.

> **Scope:** Perform this lab only against the local training environment or systems for which you have explicit authorization.

---

## 1. Lab Environment

This lab uses the local web server created in Part 01.

Target:

```text
http://127.0.0.1:8000
```

Website root:

```text
~/feroxbuster-lab/public
```

Start the server:

```bash
cd ~/feroxbuster-lab/public
python3 -m http.server 8000 --bind 127.0.0.1
```

Keep the server running in a separate terminal.

Verify connectivity:

```bash
curl -I http://127.0.0.1:8000
```

Expected result:

```text
HTTP/1.0 200 OK
```

---

## 2. Understanding Hidden Web Content

Web applications can expose resources that are not linked from their main pages.

Examples include:

| Resource | Example |
|---|---|
| Administrative directories | `/admin/` |
| Backup directories | `/backup/` |
| Documentation | `/docs/` |
| Internal resources | `/internal/` |
| Configuration files | `config.php.bak` |
| Development artifacts | `debug.txt` |
| Old application files | `old-site.html` |

A resource does not need to appear in the website navigation to be accessible through HTTP.

Feroxbuster discovers candidate paths by requesting entries from a wordlist and analyzing the responses.

It does not automatically know which files exist.

---

## 3. Inspect the Existing Lab Structure

Before scanning, inspect the local website:

```bash
find ~/feroxbuster-lab/public -type f
```

Review the directory structure:

```bash
find ~/feroxbuster-lab/public -type d
```

The existing environment includes paths such as:

```text
public/
├── index.html
├── about.html
├── contact.html
├── docs/
├── admin/
├── backup/
├── api/
├── uploads/
└── internal/
    └── reports/
```

These directories provide realistic examples of content that may not be immediately visible from the homepage.

---

## 4. Basic Hidden Directory Discovery

Start with a general wordlist:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/basic-wordlist.txt
```

Review the discovered paths.

Look for directories that may contain additional resources:

```text
/admin/
/backup/
/docs/
/uploads/
/internal/
```

The exact results depend on the wordlist and the current lab structure.

### Exercise

1. Run the scan.
2. Identify all discovered directories.
3. Record their HTTP status codes.
4. Determine which directories might contain sensitive or interesting content.

---

## 5. Targeted Hidden Directory Discovery

A general wordlist may not contain every useful candidate.

For a more focused scan, create a dedicated wordlist:

```bash
mkdir -p ~/feroxbuster-lab/wordlists/ctf
```

Create the file:

```bash
nano ~/feroxbuster-lab/wordlists/ctf/hidden-directories.txt
```

Add:

```text
admin
administrator
backup
backups
old
archive
dev
development
internal
private
secret
staging
test
uploads
config
logs
```

Save the file.

Run Feroxbuster:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/wordlists/ctf/hidden-directories.txt
```

### Why use targeted wordlists?

Targeted wordlists can reduce unnecessary requests and focus enumeration on paths relevant to the assessment.

However, a targeted wordlist can also miss resources that are not represented by its entries.

---

## 6. Discovering Hidden Files

Directories are only one part of content discovery.

Files may also be exposed directly under the web root or inside discovered directories.

Create a file-focused wordlist:

```bash
nano ~/feroxbuster-lab/wordlists/ctf/hidden-files.txt
```

Add:

```text
index
readme
README
config
configuration
settings
backup
database
db
debug
error
install
license
robots
sitemap
status
version
web.config
.htaccess
.env
```

Run the scan with common extensions:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/wordlists/ctf/hidden-files.txt \
  -x html,txt,json,xml,bak
```

Remember:

- `-x` appends extensions to wordlist entries.
- Extension discovery does not generate arbitrary filenames.
- Candidate names must exist in the wordlist or be discovered through recursion.

For example, a wordlist entry named `config` combined with `-x bak` can produce a request for:

```text
/config.bak
```

It will not automatically discover every possible backup filename.

---

## 7. Discovering Backup Artifacts

Backup files can expose older versions of application resources.

Common naming patterns include:

```text
index.html.bak
config.php.old
database.sql
backup.zip
site.tar.gz
application.conf.backup
```

Create a backup-focused wordlist:

```bash
nano ~/feroxbuster-lab/wordlists/ctf/backup-files.txt
```

Add:

```text
index.html.bak
index.html.old
index.php.bak
config.php.bak
config.php.old
database.sql
backup.zip
site.zip
backup.tar
backup.tar.gz
old-site.html
```

Run:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/wordlists/ctf/backup-files.txt
```

### Important observation

A successful HTTP response does not automatically mean that a file contains sensitive information.

After discovering a candidate:

1. Record its URL and status code.
2. Inspect its response headers.
3. Review its content when authorized.
4. Determine whether it is a real application resource or a generic server response.

Never download or expose sensitive information from systems without authorization.

---

## 8. Recursive Hidden Content Discovery

A hidden directory may contain additional files and subdirectories.

Use recursive enumeration:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/wordlists/ctf/hidden-directories.txt \
  -d 3
```

The `-d` option controls the maximum recursion depth.

For example:

```text
/admin/
/admin/dashboard.html
/internal/
/internal/reports/
/internal/reports/quarterly.html
```

The exact discovery depends on the wordlist and the server response.

### Exercise

Find the deepest accessible directory discovered by your scan.

Record:

- The directory path.
- Its parent directory.
- The discovered files.
- The recursion depth at which it appeared.

---

## 9. Combining Directory and File Discovery

A more complete scan can combine a focused wordlist, extension discovery, and recursion:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/wordlists/ctf/hidden-files.txt \
  -x html,txt,json,bak \
  -d 3 \
  -t 20
```

This configuration:

- Uses a targeted candidate list.
- Tests common file extensions.
- Recursively explores discovered directories.
- Uses 20 threads.

Thread count should be appropriate for the target and the lab environment.

A higher thread count is not automatically better.

---

## 10. Inspecting Interesting Results

When a potentially interesting path appears, inspect it individually.

Example:

```bash
curl -i http://127.0.0.1:8000/backup/old-site.html
```

Inspect only the response headers:

```bash
curl -I http://127.0.0.1:8000/backup/old-site.html
```

Inspect a JSON resource:

```bash
curl -i http://127.0.0.1:8000/api/status.json
```

Pay attention to:

- HTTP status code.
- Content-Type.
- Content-Length.
- Redirect behavior.
- Response body.
- Whether the resource reveals additional paths.

A discovered URL is a lead, not a confirmed vulnerability.

---

## 11. Saving and Reviewing Scan Results

Save the scan output:

```bash
mkdir -p ~/feroxbuster-lab/results
```

Run:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/wordlists/ctf/hidden-directories.txt \
  -d 3 \
  -o ~/feroxbuster-lab/results/hidden-content.txt
```

Review the results:

```bash
cat ~/feroxbuster-lab/results/hidden-content.txt
```

Search for interesting paths:

```bash
grep -Ei 'admin|backup|internal|config|secret|private' \
  ~/feroxbuster-lab/results/hidden-content.txt
```

This helps narrow the output to paths that deserve manual investigation.

---

## 12. CTF-Style Investigation Workflow

Use the following workflow when approaching an authorized CTF target:

### Step 1 — Initial discovery

Identify accessible directories and files using a general wordlist.

### Step 2 — Targeted enumeration

Use wordlists focused on administrative paths, backups, configuration artifacts, and application-specific resources.

### Step 3 — Recursive discovery

Explore discovered directories to identify nested resources.

### Step 4 — Extension discovery

Test relevant extensions based on the technologies and files suggested by the target.

### Step 5 — Manual verification

Inspect interesting responses with tools such as `curl` or Burp Suite.

### Step 6 — Document findings

Record the paths, status codes, response characteristics, and relevant observations.

Do not treat every discovered path as a security issue. Validate findings before drawing conclusions.

---

## 13. Practical Challenges

Complete these challenges using the local lab environment.

### Challenge 1 — Directory Discovery

Discover the following directories without manually entering their paths into the target URL:

```text
/admin/
/backup/
/docs/
/uploads/
```

### Challenge 2 — Nested Content

Find:

```text
/internal/reports/quarterly.html
```

Use recursive enumeration.

### Challenge 3 — File Discovery

Create a custom wordlist and discover:

```text
/api/status.json
/docs/getting-started.html
```

### Challenge 4 — Backup Investigation

Use a targeted wordlist to discover:

```text
/backup/old-site.html
```

Inspect its response.

### Challenge 5 — Result Analysis

Save your scan results and identify:

- The number of discovered paths.
- The number of discovered directories.
- The number of discovered files.
- Three paths that deserve further investigation.

---

## 14. Knowledge Check

Answer the following questions:

1. Why can hidden directories remain accessible even when they are not linked from the homepage?
2. Does Feroxbuster automatically discover arbitrary filenames?
3. What does the `-x` option do?
4. What is the purpose of the `-d` option?
5. Why are backup files interesting during a security assessment?
6. Why should a discovered HTTP 200 response be manually inspected?
7. What is the difference between a general wordlist and a targeted wordlist?
8. Why should scan results be documented?

---

## 15. Completion Checklist

- [ ] Inspected the local lab directory structure.
- [ ] Performed basic hidden directory discovery.
- [ ] Created a targeted directory wordlist.
- [ ] Created a file-focused wordlist.
- [ ] Tested backup filename candidates.
- [ ] Performed recursive enumeration.
- [ ] Combined extensions and recursion.
- [ ] Inspected interesting responses manually.
- [ ] Saved and reviewed scan results.
- [ ] Completed the practical challenges.
- [ ] Answered the knowledge check.

---

## Key Takeaways

- Hidden content discovery is an important part of web enumeration.
- Wordlist quality directly affects discovery coverage.
- Recursive scanning helps identify nested resources.
- Extension discovery tests candidate filenames; it does not invent arbitrary names.
- Backup artifacts may reveal outdated or sensitive application resources.
- HTTP status codes alone are not enough to establish whether a resource is meaningful.
- Manual verification and clear documentation are essential.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
