
# Feroxbuster Master Academy

# Course 01

# Introduction to Feroxbuster

---

## Course Information

**Course Number:** 01

**Difficulty:** Beginner

**Estimated Reading Time:** 30–45 Minutes

**Prerequisites:** None

**Category:** Web Content Discovery

**Tool:** Feroxbuster

---

# Table of Contents

1. What is Feroxbuster?
2. History and Background
3. Why Learn Feroxbuster?
4. Key Features
5. Common Use Cases
6. How Feroxbuster Works
7. Feroxbuster Architecture
8. Installing Feroxbuster
9. Running Your First Scan
10. Understanding the Output
11. Legal and Ethical Considerations
12. Summary

---

# 1. What is Feroxbuster?

Feroxbuster is an open-source web content discovery tool written in Rust.

It is designed to identify directories, files, and other resources that are not directly referenced by a web application but may still be accessible through HTTP requests.

Feroxbuster uses wordlists and automated HTTP requests to discover hidden or unlinked web resources.

It is commonly used during:

- Web application penetration testing
- Security assessments
- Web server enumeration
- Attack surface discovery
- Bug bounty research
- CTF competitions
- Authorized security testing

Feroxbuster is particularly known for its recursive scanning capability, which allows it to automatically discover additional content inside previously identified directories.

---

## Simple Definition

Think of Feroxbuster as an automated investigator searching through a web application's structure.

A normal visitor can only discover resources that are linked or otherwise exposed through the application.

However, a web server may contain additional directories and files that are not visible through normal navigation.

Feroxbuster helps identify these resources by systematically testing possible paths.

For example, a web application might expose:

```text
http://127.0.0.1:8080/
```

A normal visitor may only see:

```text
/
|
├── index.html
|
└── about.html
```

However, additional resources may exist:

```text
/
|
├── index.html
|
├── about.html
|
├── admin/
|
├── backup/
|
├── uploads/
|
└── config/
```

Feroxbuster can help discover these additional paths using a wordlist.

**Important:** Discovering a resource does not automatically mean that it is vulnerable. Each finding must be investigated and validated.

---

## What Does the Name Feroxbuster Mean?

The name Feroxbuster comes from the word **Ferox**, which is associated with Ferric Oxide.

Ferric Oxide is commonly known as rust.

The project creator explained that the name Rustbuster was already taken, so Feroxbuster was selected as an alternative.

Interestingly, the tool itself is also written in Rust.

---

# 2. History and Background

Feroxbuster was created by **Ben Risher**, known online as `epi052`.

The project was developed to provide a fast and practical approach to forced browsing and web content discovery.

Written in Rust, Feroxbuster uses concurrent HTTP requests and recursive enumeration to efficiently identify resources within web applications.

Over time, it developed into a widely used tool in web application penetration testing and security research.

### Important Project Characteristics

- Open-source development
- Written in Rust
- Command-line interface
- Recursive content discovery
- Wordlist-based enumeration
- Concurrent HTTP requests
- Configurable filtering
- Structured output and reporting

### Project Repository

Official GitHub repository:

https://github.com/epi052/feroxbuster

Official documentation:

https://epi052.github.io/feroxbuster-docs/

---

# 3. Why Learn Feroxbuster?

Understanding the structure of a web application is an important part of security testing.

Applications frequently contain resources that are not linked from their main pages.

These resources may include:

- Administrative interfaces
- Backup directories
- Configuration files
- Development endpoints
- Uploaded files
- Old application versions
- Internal documentation
- API endpoints

Feroxbuster helps security professionals identify these resources systematically.

### Who Uses Feroxbuster?

Feroxbuster is useful for:

- Penetration Testers
- Web Application Security Analysts
- Bug Bounty Hunters
- Red Team Operators
- Security Researchers
- Application Security Engineers
- Cybersecurity Students

### Why Is It Important?

Learning Feroxbuster helps you understand:

1. How web applications expose resources.
2. How directory and file enumeration works.
3. How wordlists influence discovery.
4. How HTTP responses can reveal application behavior.
5. How recursive scanning expands the discovery process.
6. How filtering improves enumeration accuracy.
7. How discovered resources contribute to attack surface analysis.

Feroxbuster is not simply a tool for finding directories.

It is part of a broader web application reconnaissance methodology.

---

# 4. Key Features

Feroxbuster provides several capabilities that make it useful for web content discovery.

## 4.1 Recursive Scanning

Recursive scanning is one of Feroxbuster's most important features.

When a directory is discovered, Feroxbuster can automatically start another scan against that directory.

Example:

```text
/
|
├── admin/
|   |
|   ├── login/
|   |
|   └── dashboard/
|
├── uploads/
|   |
|   └── documents/
|
└── assets/
    |
    ├── css/
    |
    └── js/
```

Instead of manually scanning every discovered directory, Feroxbuster can continue the discovery process automatically.

---

## 4.2 Wordlist-Based Discovery

Feroxbuster uses wordlists containing potential directory and file names.

Example wordlist:

```text
admin
backup
config
dashboard
login
uploads
images
api
```

The tool combines these words with the target URL to generate HTTP requests.

Example:

```text
http://127.0.0.1:8080/admin
http://127.0.0.1:8080/backup
http://127.0.0.1:8080/config
http://127.0.0.1:8080/dashboard
http://127.0.0.1:8080/login
```

---

## 4.3 Concurrent Requests

Feroxbuster can perform multiple HTTP requests concurrently.

This improves discovery performance by allowing multiple paths to be tested without waiting for every request to finish individually.

The number of concurrent threads can be configured according to the target environment.

---

## 4.4 File Extension Discovery

Feroxbuster can append extensions to wordlist entries.

For example:

```bash
feroxbuster -u http://127.0.0.1:8080 -x php,html,txt
```

This allows the tool to test resources such as:

```text
admin.php
admin.html
admin.txt

config.php
config.html
config.txt
```

---

## 4.5 HTTP Response Filtering

Feroxbuster provides filtering options for HTTP responses.

These include:

- HTTP status code filtering
- Response size filtering
- Word count filtering
- Line count filtering
- Regular expression filtering
- Similar response filtering

These features help reduce irrelevant results and identify potentially interesting resources.

---

## 4.6 Authentication Support

Feroxbuster can send custom HTTP headers and cookies.

This allows testing of authenticated application areas when valid credentials and authorization have been provided.

Example:

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    -H "Authorization: Bearer <TOKEN>"
```

---

## 4.7 Proxy Integration

Feroxbuster supports HTTP proxies.

This allows its requests to be inspected through tools such as Burp Suite.

Example:

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    --proxy http://127.0.0.1:8081
```

---

## 4.8 Output and Reporting

Feroxbuster can save scan results to files.

It also supports JSON output, making it possible to process results using scripts and other tools.

Example:

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    --json \
    -o results.json
```

---

# 5. Common Use Cases

Feroxbuster can be used in different stages of an authorized web application security assessment.

## 5.1 Directory Enumeration

Identifying directories that are not directly linked from the application.

Example:

```text
/
|
├── admin/
|
├── backup/
|
├── api/
|
└── uploads/
```

## 5.2 File Enumeration

Discovering potentially accessible files.

Example:

```text
/
|
├── config.php
|
├── robots.txt
|
├── sitemap.xml
|
└── backup.zip
```

## 5.3 Administrative Interface Discovery

Identifying administrative paths that may require additional authentication.

Example:

```text
/admin
/admin/login
/administrator
/dashboard
```

## 5.4 Backup Resource Discovery

Searching for backup-related resources.

Example:

```text
/config.php.bak
/database.sql
/backup.zip
/old/
```

## 5.5 API Endpoint Discovery

Identifying API-related paths.

Example:

```text
/api
/api/v1
/api/users
/api/admin
```

## 5.6 Recursive Application Mapping

Building a deeper picture of an application's directory structure by following discovered directories.

## 5.7 CTF and Training Environments

Feroxbuster is frequently useful in authorized practice environments such as:

- Hack The Box
- TryHackMe
- Local vulnerable web applications
- Custom penetration testing labs

---

# 6. How Feroxbuster Works

Understanding how Feroxbuster operates is essential before using advanced scanning options.

The basic process involves several stages.

## 6.1 Target Selection

The user specifies the web application to scan.

Example:

```bash
feroxbuster -u http://127.0.0.1:8080
```

## 6.2 Wordlist Loading

Feroxbuster loads a wordlist containing potential resource names.

Example:

```text
admin
backup
config
login
uploads
```

## 6.3 Request Generation

The tool combines wordlist entries with the target URL.

Example:

```text
http://127.0.0.1:8080/admin
http://127.0.0.1:8080/backup
http://127.0.0.1:8080/config
```

## 6.4 HTTP Requests

Feroxbuster sends HTTP requests to the generated URLs.

The web server processes each request and returns an HTTP response.

## 6.5 Response Analysis

Feroxbuster examines response information such as:

- HTTP status code
- Response size
- Word count
- Line count
- Response content
- Redirect behavior

## 6.6 Recursive Discovery

When eligible directories or endpoints are discovered, Feroxbuster can initiate additional scans.

## 6.7 Result Presentation

Discovered resources are displayed in the terminal and can also be saved to output files.

---

## Feroxbuster Workflow Diagram

```text
             TARGET URL
                 |
                 v
          LOAD WORDLIST
                 |
                 v
         GENERATE URL PATHS
                 |
                 v
           SEND HTTP REQUESTS
                 |
                 v
          RECEIVE RESPONSES
                 |
                 v
          ANALYZE RESPONSES
                 |
          +------+------+
          |             |
          v             v
     NO FINDING     RESOURCE FOUND
                        |
                        v
                 CHECK RECURSION
                        |
                 +------+------+
                 |             |
                 v             v
             CONTINUE       STOP
              SCAN          SCAN
                 |
                 v
             SAVE RESULTS
                 |
                 v
             FINAL OUTPUT
```

---

# 7. Feroxbuster Architecture

Feroxbuster is written in Rust and designed around concurrent web requests and recursive content discovery.

At a conceptual level, its operation can be divided into several components.

## 7.1 Target Configuration

Defines the target URL and request scope.

Responsibilities:

- Target URL configuration
- Multiple target handling
- Request template configuration
- Scope configuration

## 7.2 Wordlist Processing

Handles the input words used to generate potential resource paths.

Responsibilities:

- Loading wordlists
- Processing entries
- Handling multiple wordlists
- Removing duplicate entries
- Collecting additional words when enabled

## 7.3 HTTP Client

Responsible for communicating with the target web server.

Responsibilities:

- Sending HTTP requests
- Handling HTTP responses
- Configuring headers
- Managing cookies
- Supporting proxy connections
- Handling TLS configuration

## 7.4 Scanning Engine

Coordinates the discovery process.

Responsibilities:

- Concurrent request execution
- Directory scanning
- Recursive scanning
- Scan depth management
- Request rate control

## 7.5 Response Filtering

Processes HTTP responses and determines which results should be displayed.

Responsibilities:

- Status code filtering
- Response size filtering
- Word count filtering
- Line count filtering
- Regex-based filtering
- Wildcard response filtering

## 7.6 Output and State Management

Handles the presentation and preservation of scan information.

Responsibilities:

- Terminal output
- JSON output
- File-based reporting
- Debug logging
- Scan state management
- Scan resumption

---

## Simplified Architecture Diagram

```text
             USER CONFIGURATION
                     |
                     v
              TARGET MANAGER
                     |
                     v
              WORDLIST ENGINE
                     |
                     v
              SCANNING ENGINE
                     |
                     v
                HTTP CLIENT
                     |
                     v
                WEB SERVER
                     |
                     v
              HTTP RESPONSES
                     |
                     v
              RESPONSE FILTER
                     |
              +------+------+
              |             |
              v             v
         DISCOVERED      FILTERED
          RESOURCES      RESPONSES
              |
              v
        RECURSION ENGINE
              |
              v
         OUTPUT MANAGER
              |
              v
          SCAN RESULTS
```

**Note:** This diagram represents a conceptual workflow for learning purposes. It is not a literal representation of the internal Rust module hierarchy.

---

# 8. Installing Feroxbuster

Feroxbuster supports several installation methods depending on the operating system.

Common installation environments include:

- Kali Linux
- Debian-based Linux distributions
- Ubuntu
- Arch Linux
- Windows
- macOS

For Kali Linux, the package manager provides a straightforward installation method.

## Kali Linux / Debian

Update package information:

```bash
sudo apt update
```

Install Feroxbuster:

```bash
sudo apt install feroxbuster
```

Verify installation:

```bash
feroxbuster --version
```

Display available options:

```bash
feroxbuster --help
```

## Verify the Installation

A successful installation should allow the executable to display its version and help information.

Example:

```bash
feroxbuster --version
```

Expected output format:

```text
feroxbuster X.Y.Z
```

The exact version depends on the installed package.

**Note:** Detailed installation instructions, platform-specific methods, and update procedures are covered in:

`06_Installing_Feroxbuster.md`

Official installation documentation:

https://epi052.github.io/feroxbuster-docs/installation/

---

# 9. Running Your First Scan

Now that we understand what Feroxbuster does, we can perform a basic scan.

For this example, we will use a local web application.

## Step 1: Identify the Target

Our example target is:

```text
http://127.0.0.1:8080
```

The address `127.0.0.1` refers to the local machine.

Port `8080` is used as the example web server port.

## Step 2: Run a Basic Scan

Execute:

```bash
feroxbuster -u http://127.0.0.1:8080
```

The `-u` option specifies the target URL.

Feroxbuster will use its configured wordlist and scanning settings.

## Step 3: Observe the Results

Example output:

```text
200      GET      120l      350w      2500c  http://127.0.0.1:8080/
200      GET       25l       60w       500c  http://127.0.0.1:8080/admin
301      GET        0l        0w         0c  http://127.0.0.1:8080/uploads
403      GET        5l       10w       120c  http://127.0.0.1:8080/config
```

This is illustrative output. Actual results depend on the target, wordlist, version, and server responses.

## Step 4: Analyze the Results

Consider the following findings:

| Resource | Status | Initial Interpretation |
|---|---|---|
| `/` | 200 | The root resource responded successfully. |
| `/admin` | 200 | An accessible response was received. |
| `/uploads` | 301 | The server returned a redirect. |
| `/config` | 403 | The server denied access. |

These findings provide information about the application's exposed resources.

However, each resource must be investigated further.

## Step 5: Save the Results

You can save the output to a file:

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    -o first-scan.txt
```

This creates a file containing the scan output.

---

# 10. Understanding the Output

Understanding scan results is just as important as executing the scan.

Feroxbuster displays information about discovered resources and their HTTP responses.

A simplified output line may look like this:

```text
200 GET 25l 60w 500c http://127.0.0.1:8080/admin
```

The fields provide information about the response.

| Field | Meaning |
|---|---|
| `200` | HTTP status code |
| `GET` | HTTP request method |
| `25l` | Number of response lines |
| `60w` | Number of response words |
| `500c` | Response size in characters/bytes as reported |
| URL | Discovered resource address |

The exact formatting can vary between versions and output modes.

## Important HTTP Responses

### 200 OK

The server successfully processed the request.

This may indicate an accessible resource.

### 301 Moved Permanently

The server returned a permanent redirect.

The destination should be investigated.

### 302 Found

The server returned a temporary redirect.

This may indicate login redirection or application routing.

### 403 Forbidden

The server refused access to the requested resource.

The resource may exist even though access is restricted.

### 404 Not Found

The server indicated that the requested resource could not be found.

### Important Observation

HTTP status codes should not be interpreted in isolation.

A 200 response does not necessarily indicate a valid resource, and a 403 response should not automatically be discarded.

Web applications may also return custom error pages with unusual status codes.

---

# 11. Legal and Ethical Considerations

Feroxbuster can generate a large number of HTTP requests against a web application.

Therefore, it must be used responsibly.

## 11.1 Obtain Authorization

Only scan systems that you own or have explicit permission to assess.

Examples of appropriate environments:

- Your own local web applications
- Authorized company testing environments
- CTF platforms
- Training laboratories
- Explicitly approved penetration testing targets

## 11.2 Respect the Assessment Scope

Do not scan unrelated domains or infrastructure.

Stay within the agreed target boundaries.

## 11.3 Avoid Excessive Request Volume

High concurrency and aggressive scanning can affect server performance.

Use appropriate thread counts and rate limits.

## 11.4 Protect Sensitive Information

Discovered resources may contain:

- Credentials
- Session tokens
- Internal configuration
- Personal information
- Application source code

Do not disclose or distribute sensitive information.

## 11.5 Document Findings

Record important discoveries and preserve relevant evidence.

## 11.6 Follow Responsible Disclosure

If an authorized assessment reveals a vulnerability, report it through the appropriate security reporting process.

### Ethical Usage Checklist

- Obtain permission before scanning.
- Define the authorized scope.
- Use controlled scanning settings.
- Avoid unnecessary service disruption.
- Protect collected information.
- Validate findings responsibly.
- Document relevant observations.
- Follow applicable laws and engagement rules.

---

# 12. Summary

Feroxbuster is a fast, recursive web content discovery tool written in Rust.

It helps security professionals identify directories, files, and endpoints that may not be directly referenced by a web application.

Throughout this lesson, we covered:

- What Feroxbuster is
- Its background and purpose
- Why it is useful in cybersecurity
- Its key features
- Common use cases
- How wordlist-based discovery works
- Recursive scanning
- Its conceptual architecture
- Installation overview
- Running a basic scan
- Understanding HTTP responses
- Legal and ethical considerations

Feroxbuster is an important tool for understanding the exposed attack surface of web applications.

However, effective usage requires more than running a command.

A security professional must understand HTTP behavior, select appropriate wordlists, configure scanning parameters, analyze responses, and validate discoveries.

---

# Key Takeaways

✓ Feroxbuster is written in Rust.

✓ It is designed for forced browsing and web content discovery.

✓ It uses wordlists to discover unlinked resources.

✓ Recursive scanning is one of its defining features.

✓ It supports concurrent HTTP requests.

✓ HTTP response analysis is essential.

✓ Filtering helps reduce irrelevant results.

✓ Discovered resources must be validated.

✓ Responsible and authorized testing is mandatory.

---

# What's Next?

In the next lesson, we will explore the fundamentals of web content discovery.

You will learn:

- What web content discovery means.
- What forced browsing is.
- How directory enumeration works.
- How file enumeration works.
- Why hidden resources matter.
- How content discovery contributes to attack surface mapping.
- How Feroxbuster fits into a web penetration testing workflow.

**Next Lesson:** `02_Web_Content_Discovery.md`

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Improve
</p>
