
# Feroxbuster Master Academy

# Course 02 — Core Usage and Scanning Techniques

# Lesson 10 — Recursive Scanning

## Course Information

| Field | Details |
|---|---|
| Course | Feroxbuster Master Academy |
| Course Number | 02 |
| Lesson | 10 |
| Difficulty | Beginner |
| Topic | Recursive Scanning |
| Tool | Feroxbuster |
| Estimated Time | 35–45 minutes |

---

## 1. Introduction

Web applications rarely store all their resources directly under the root directory.

A typical application may have a structure like this:

```text
/
├── admin/
│   ├── users/
│   ├── settings/
│   └── reports/
├── api/
│   ├── v1/
│   └── v2/
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
└── uploads/
    ├── documents/
    └── profiles/
```

Discovering only the top-level directories would leave many nested resources unexplored.

This is where recursive scanning becomes useful.

Feroxbuster is designed to discover content recursively. When it finds a directory, it can start another scan inside that directory using the configured wordlist.

In this lesson, you will learn:

- What recursive scanning means.
- How recursion works in Feroxbuster.
- How discovered directories become new scan locations.
- How to control recursion depth.
- How to disable recursion.
- How recursion affects request volume.
- How to interpret recursive scan results.
- How to use recursion safely and efficiently.

---

## 2. What Is Recursive Scanning?

Recursive scanning is a process in which a tool continues searching inside directories discovered during an earlier scan.

Instead of scanning only the root URL, Feroxbuster can explore nested paths.

### 2.1 Non-Recursive Discovery

Imagine the target is:

```text
http://127.0.0.1:8000
```

Your wordlist contains:

```text
admin
api
assets
uploads
```

A non-recursive scan tests paths such as:

```text
/admin
/api
/assets
/uploads
```

It does not automatically start another directory scan inside each discovered directory.

### 2.2 Recursive Discovery

With recursive scanning enabled, discovered directories can become new scan locations.

For example:

```text
/
├── admin/
│   ├── users/
│   └── settings/
├── api/
│   └── v1/
└── uploads/
    └── documents/
```

The scanning process may look like this:

```text
Initial scan
    |
    +── /admin
    |      |
    |      +── /admin/users
    |      |
    |      +── /admin/settings
    |
    +── /api
    |      |
    |      +── /api/v1
    |
    +── /uploads
           |
           +── /uploads/documents
```

The important concept is that each discovered directory can lead to another discovery process.

### 2.3 Why Is Recursion Useful?

Recursive scanning helps you:

- Discover nested directories.
- Explore application structures.
- Identify resources that are not visible at the root level.
- Build a more complete picture of a web application.
- Reduce the need to manually specify every discovered path.

**Key takeaway:** Recursive scanning expands discovery beyond the initial target path.

---

## 3. How Feroxbuster Handles Recursion

Feroxbuster uses discovered endpoints to determine where additional scans may be useful.

A simplified process looks like this:

1. Feroxbuster starts scanning the target URL.
2. It reads entries from the wordlist.
3. It sends requests for candidate paths.
4. It evaluates HTTP responses.
5. When a suitable directory is discovered, Feroxbuster can schedule another scan inside it.
6. The process continues until the configured recursion depth is reached or no further directories are discovered.

For example:

Initial target:

```text
http://127.0.0.1:8000/
```

Discovered directory:

```text
http://127.0.0.1:8000/admin/
```

New scan location:

```text
http://127.0.0.1:8000/admin/
```

Possible new discoveries:

```text
/admin/users
/admin/settings
/admin/reports
```

The same wordlist can be used against these nested locations.

### 3.1 Important Distinction

Recursive scanning does not mean that Feroxbuster automatically knows every directory on the server.

It still depends on:

- The supplied wordlist.
- The server's responses.
- Its recursion settings.
- Its filtering and scanning behavior.

If a directory name is not discovered, its contents may remain unexplored.

---

## 4. Understanding Recursion Depth

Recursion depth controls how deeply Feroxbuster explores discovered directories.

The relevant option is:

```text
-d
```

Long form:

```text
--depth
```

Official CLI documentation defines the default recursion depth as `4`.

A depth of `0` means infinite recursion.

### 4.1 Basic Syntax

```bash
feroxbuster -u <TARGET_URL> -w <WORDLIST> -d <DEPTH>
```

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -d 2
```

This sets the maximum recursion depth to two.

### 4.2 Understanding Depth Levels

Consider this directory structure:

```text
/
└── admin/
    └── users/
        └── profiles/
            └── images/
```

Conceptually, the levels are:

| Level | Directory |
|---|---|
| Initial location | `/` |
| Depth 1 | `/admin/` |
| Depth 2 | `/admin/users/` |
| Depth 3 | `/admin/users/profiles/` |
| Depth 4 | `/admin/users/profiles/images/` |

This is a conceptual example of directory nesting.

### 4.3 Depth 1

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -d 1
```

The scan is limited to the first recursive level.

### 4.4 Depth 2

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -d 2
```

Feroxbuster can explore another nested level.

### 4.5 Depth 4

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -d 4
```

This is the documented default depth.

### 4.6 Infinite Recursion

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -d 0
```

A depth of `0` means there is no configured recursion-depth limit.

**Important:** Infinite recursion does not mean that Feroxbuster will discover every resource. Discovery still depends on responses, candidate paths, and other scan controls.

Use this setting carefully because a large application can generate substantial traffic.

---

## 5. Disabling Recursive Scanning

Sometimes you only want to discover top-level resources.

Feroxbuster provides:

```text
-n
```

Long form:

```text
--no-recursion
```

### 5.1 Basic Syntax

```bash
feroxbuster -u <TARGET_URL> -w <WORDLIST> -n
```

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -n
```

This disables recursive scanning.

### 5.2 When Should You Disable Recursion?

Disabling recursion can be useful when:

- You only need an overview of top-level paths.
- You want to perform a controlled initial scan.
- You need to reduce the total number of requests.
- You want to compare root-level results before exploring deeper.
- The target has limited resources.
- The testing scope does not include deeper paths.

### 5.3 Comparing Recursive and Non-Recursive Scans

| Configuration | Behavior |
|---|---|
| Default | Recursive scanning with default depth |
| `-d 1` | Limits recursion to depth 1 |
| `-d 2` | Limits recursion to depth 2 |
| `-d 4` | Limits recursion to depth 4 |
| `-d 0` | Infinite recursion depth |
| `-n` | Disables recursion |

Remember that `-n` and `-d` serve different purposes.

- `-n` disables recursion.
- `-d` controls the maximum recursion depth.

---

## 6. Understanding Recursive Scan Output

During a recursive scan, Feroxbuster can report discoveries from multiple directory levels.

Example output:

```text
200      GET       15l       42w      512c http://127.0.0.1:8000/admin/
200      GET       10l       28w      320c http://127.0.0.1:8000/admin/users
200      GET       12l       34w      410c http://127.0.0.1:8000/admin/settings
200      GET       20l       60w      850c http://127.0.0.1:8000/api/
200      GET       18l       50w      720c http://127.0.0.1:8000/api/v1/
```

This is illustrative output, not a guaranteed result.

### 6.1 Understanding the Paths

Consider:

```text
http://127.0.0.1:8000/admin/users
```

This indicates a discovered resource under the `/admin/` path.

Similarly:

```text
http://127.0.0.1:8000/api/v1/
```

indicates a nested resource under `/api/`.

### 6.2 Why Do Results Appear at Different Levels?

Because Feroxbuster may run multiple scans:

```text
Scan 1: /
Scan 2: /admin/
Scan 3: /api/
Scan 4: /api/v1/
```

The output can therefore contain results from different locations.

### 6.3 Do Not Assume Every Result Is Important

A discovered path does not automatically represent a vulnerability.

For example:

```text
/admin/
```

may be a normal application route.

You must inspect and understand the resource before drawing security conclusions.

---

## 7. Recursion and Wordlists

Recursive scanning uses the configured wordlist to test candidate paths in discovered directories.

Consider this wordlist:

```text
admin
api
users
settings
reports
```

Initial target:

```text
http://127.0.0.1:8000/
```

The initial scan may test:

```text
/admin
/api
/users
/settings
/reports
```

If `/admin/` is discovered, a recursive scan may test:

```text
/admin/admin
/admin/api
/admin/users
/admin/settings
/admin/reports
```

If `/api/` is discovered, another scan may test:

```text
/api/admin
/api/api
/api/users
/api/settings
/api/reports
```

This demonstrates why wordlist relevance matters.

A list containing application-specific directory names can be more useful than an unrelated list.

### 7.1 Why Recursive Scanning Can Generate Many Requests

Imagine:

- One initial scan.
- Three discovered directories.
- Each recursive scan uses a wordlist containing 1,000 entries.

The total number of candidate requests can grow quickly.

A simplified illustration:

| Scan location | Candidate entries |
|---|---:|
| `/` | 1,000 |
| `/admin/` | 1,000 |
| `/api/` | 1,000 |
| `/uploads/` | 1,000 |
| Total | 4,000 |

This is only a simplified example. Real request totals depend on discovered paths, recursion behavior, filtering, and other configuration options.

**Key takeaway:** Recursive scanning can multiply the amount of work performed by a scan.

---

## 8. Controlling Recursive Scan Scope

A recursive scan should be configured according to the testing objective.

### 8.1 Start with a Limited Depth

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -d 2
```

This provides controlled exploration without allowing unlimited recursion.

### 8.2 Perform a Non-Recursive Initial Scan

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -n
```

Review the discovered top-level paths.

Then decide whether deeper discovery is necessary.

### 8.3 Use a Relevant Wordlist

A relevant wordlist reduces unnecessary candidate requests.

For example, a directory list designed for web applications is more appropriate than a password list.

### 8.4 Limit Request Rate

Feroxbuster provides a rate-limit option:

```text
--rate-limit
```

It limits the number of requests per second per directory.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -d 2 \
  --rate-limit 10
```

This example configures a rate limit of 10 requests per second per directory.

Rate limiting is particularly useful when working with resource-constrained systems.

### 8.5 Limit Concurrent Scans

Feroxbuster also provides:

```text
-L
```

Long form:

```text
--scan-limit
```

This option limits the total number of concurrent scans.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -d 3 \
  -L 2
```

This limits concurrent scans to two.

Do not confuse this option with `--parallel`, which runs multiple Feroxbuster instances for URLs supplied through standard input.

---

## 9. Force Recursion

Feroxbuster also provides:

```text
--force-recursion
```

This option forces recursion attempts on all discovered endpoints while still respecting the configured recursion depth.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --force-recursion \
  -d 2
```

### 9.1 Why Does This Option Exist?

Feroxbuster normally uses its discovery logic to determine when recursion should be attempted.

There may be situations where you want to force recursion attempts on all discovered endpoints.

`--force-recursion` changes that behavior.

### 9.2 Important Considerations

- It does not remove the recursion-depth limit.
- It can increase the number of requests.
- It should be used only when its behavior is understood.
- It may generate additional traffic against the target.

Do not use it automatically in every scan.

---

## 10. Recursive Scanning and Link Extraction

Feroxbuster also supports extracting links from response bodies.

The relevant options are:

```text
-e
--extract-links
```

Link extraction is enabled by default according to the current CLI documentation.

To disable it:

```text
--dont-extract-links
```

### 10.1 What Is Link Extraction?

A web page may contain links such as:

```html
<a href="/admin/users">Users</a>
<a href="/reports">Reports</a>
<a href="/settings">Settings</a>
```

These links can reveal paths that may be useful during content discovery.

Link extraction and wordlist-based discovery are related but distinct mechanisms.

- Wordlist discovery tests candidate paths.
- Link extraction identifies URLs from response content.

### 10.2 Disabling Link Extraction

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --dont-extract-links
```

This disables extracting links from response bodies.

Use it when you specifically want to control that behavior.

---

## 11. Practical Lab — Building a Recursive Test Application

In this lab, you will create a small local web application to understand nested directory discovery.

### 11.1 Create the Lab Structure

Create a directory:

```bash
mkdir -p ~/feroxbuster-lab/admin/users
mkdir -p ~/feroxbuster-lab/admin/settings
mkdir -p ~/feroxbuster-lab/api/v1
mkdir -p ~/feroxbuster-lab/uploads/documents
```

The resulting structure:

```text
feroxbuster-lab/
├── admin/
│   ├── users/
│   └── settings/
├── api/
│   └── v1/
└── uploads/
    └── documents/
```

### 11.2 Add Index Files

Create an index file for each directory:

```bash
touch ~/feroxbuster-lab/index.html
touch ~/feroxbuster-lab/admin/index.html
touch ~/feroxbuster-lab/admin/users/index.html
touch ~/feroxbuster-lab/admin/settings/index.html
touch ~/feroxbuster-lab/api/index.html
touch ~/feroxbuster-lab/api/v1/index.html
touch ~/feroxbuster-lab/uploads/index.html
touch ~/feroxbuster-lab/uploads/documents/index.html
```

### 11.3 Start a Local HTTP Server

Run:

```bash
cd ~/feroxbuster-lab
python3 -m http.server 8000
```

Keep this terminal open.

The application is now available at:

```text
http://127.0.0.1:8000
```

### 11.4 Create a Lab Wordlist

Open another terminal.

Create a wordlist:

```bash
cat > ~/feroxbuster-lab/wordlist.txt << 'EOF'
admin
users
settings
api
v1
uploads
documents
EOF
```

Inspect it:

```bash
cat ~/feroxbuster-lab/wordlist.txt
```

### 11.5 Run a Non-Recursive Scan

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/wordlist.txt \
  -n
```

Observe which paths are discovered.

### 11.6 Run a Recursive Scan

Now execute:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/wordlist.txt \
  -d 3
```

Compare the results.

Questions:

1. Which nested paths were discovered?
2. How did the recursive scan differ from the non-recursive scan?
3. Which directories caused additional scans?
4. Did every directory contain another discoverable resource?
5. What happened when you changed the depth to `1`?

### 11.7 Stop the Local Server

Return to the terminal running the Python HTTP server.

Press:

```text
CTRL + C
```

This stops the local server.

---

## 12. Common Recursive Scanning Mistakes

### Mistake 1: Using Infinite Recursion Without a Reason

Potentially expensive:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w large-wordlist.txt \
  -d 0
```

Better starting point:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -d 2
```

Use infinite recursion only when the scope and resource limits justify it.

### Mistake 2: Confusing `-d` with `-n`

Incorrect assumption:

```text
-d 0 means recursion is disabled.
```

Correct understanding:

- `-d 0` means infinite recursion depth.
- `-n` disables recursive scanning.

### Mistake 3: Using an Irrelevant Wordlist

A directory scan using an unrelated wordlist can produce unnecessary requests and poor coverage.

Choose candidates relevant to the application.

### Mistake 4: Ignoring Request Volume

Recursive scans can create substantially more traffic than a single-level scan.

Use appropriate depth, rate limits, and scan limits.

### Mistake 5: Assuming Every Found Path Is a Directory

Not every discovered endpoint is necessarily a directory.

A file endpoint and a directory endpoint should not be treated as equivalent.

### Mistake 6: Ignoring Authorization Scope

A nested path may lead to a different application or service.

Do not assume that discovering a URL automatically authorizes testing every related system.

---

## 13. Knowledge Check

Answer these questions without looking at the previous sections.

**1. What is recursive scanning?**

- A) Scanning only the root URL.
- B) Repeatedly exploring discovered directories.
- C) Disabling HTTP requests.
- D) Reading a wordlist without sending requests.

**2. Which option controls maximum recursion depth?**

- A) `-w`
- B) `-t`
- C) `-d`
- D) `-o`

**3. What does `-d 0` mean?**

- A) Disable recursion.
- B) Scan only the root directory.
- C) Infinite recursion depth.
- D) Stop after zero requests.

**4. Which option disables recursive scanning?**

- A) `-n`
- B) `-d`
- C) `-H`
- D) `-k`

**5. What is the documented default recursion depth?**

- A) 1
- B) 2
- C) 4
- D) Infinite

**6. What does `--force-recursion` do?**

- A) Disables all recursion.
- B) Forces recursion attempts on all found endpoints while respecting depth.
- C) Changes the wordlist.
- D) Changes the HTTP method.

**7. Which option limits the total number of concurrent scans?**

- A) `-L`
- B) `-w`
- C) `-u`
- D) `-q`

**8. What is the difference between link extraction and wordlist discovery?**

- A) They are exactly the same.
- B) Link extraction reads URLs from response bodies, while wordlist discovery tests candidate paths.
- C) Link extraction disables recursion.
- D) Wordlist discovery only reads HTML.

---

## 14. Best Practices

1. Understand recursion before using it in a real assessment.
2. Start with a limited recursion depth.
3. Use `-n` when only top-level discovery is required.
4. Select a relevant wordlist.
5. Monitor the number of requests generated.
6. Use `--rate-limit` when traffic needs to be controlled.
7. Use `--scan-limit` when concurrent scans need to be restricted.
8. Avoid infinite recursion unless there is a clear reason.
9. Review discovered endpoints instead of assuming every result is important.
10. Understand the difference between link extraction and wordlist-based discovery.
11. Keep recursion within the authorized testing scope.
12. Record the recursion depth and relevant scan settings in your assessment notes.

---

## 15. Lesson Summary

In this lesson, you learned:

- What recursive scanning means.
- How Feroxbuster discovers nested resources.
- How recursive scans are created from discovered directories.
- How recursion depth works.
- How to use `-d` and `--depth`.
- Why `-d 0` means infinite recursion.
- How to disable recursion with `-n`.
- How `--force-recursion` changes recursion behavior.
- How link extraction differs from wordlist discovery.
- How to control scan scope and request volume.
- How to build and test a local recursive scanning lab.

### Essential Commands

**Default recursive scan:**

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt
```

**Set recursion depth to 1:**

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -d 1
```

**Set recursion depth to 2:**

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -d 2
```

**Infinite recursion depth:**

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -d 0
```

**Disable recursion:**

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt -n
```

**Force recursion:**

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --force-recursion \
  -d 2
```

**Limit requests per second per directory:**

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --rate-limit 10
```

**Limit concurrent scans:**

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -L 2
```

---

## 16. Next Lesson

**Lesson 11 — Recursion Depth and Strategies**

In the next lesson, you will learn:

- How to choose an appropriate recursion depth.
- How to plan a multi-stage discovery process.
- How to balance coverage and performance.
- How recursion depth interacts with wordlist size.
- How to control scan expansion.
- How to build practical recursion strategies for different application structures.
- How to decide when deeper scanning is worth the additional requests.

**End of Lesson 10**

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
