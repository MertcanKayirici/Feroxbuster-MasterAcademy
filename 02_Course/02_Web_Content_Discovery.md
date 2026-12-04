
# Feroxbuster Master Academy

# Course 02

# Web Content Discovery

---

## Course Information

**Course Number:** 02

**Difficulty:** Beginner

**Estimated Reading Time:** 35–45 Minutes

**Prerequisites:** Basic understanding of HTTP and URLs

**Category:** Web Application Reconnaissance

**Primary Tool:** Feroxbuster

---

# Table of Contents

1. What is Web Content Discovery?
2. Why Is Content Discovery Important?
3. Understanding Web Application Structure
4. What is Forced Browsing?
5. Directory Enumeration
6. File Enumeration
7. Resource Enumeration
8. Hidden and Unlinked Resources
9. Attack Surface Discovery
10. Wordlist-Based Discovery
11. How Feroxbuster Performs Content Discovery
12. Content Discovery Workflow
13. Practical Example
14. Common Mistakes
15. Best Practices
16. Summary

---

# 1. What is Web Content Discovery?

Web Content Discovery is the process of identifying directories, files, endpoints, and other resources exposed by a web application.

Not every resource hosted by a web server is necessarily visible through the application's navigation.

Some resources may exist without being linked from the homepage or other publicly accessible pages.

Content discovery helps security professionals identify these resources and understand the structure of a web application.

### Example

Consider a web application:

```text
http://127.0.0.1:8080
```

A visitor may only see:

```text
/
|
├── index.html
|
├── about.html
|
└── contact.html
```

However, the application may contain additional resources:

```text
/
|
├── index.html
|
├── about.html
|
├── contact.html
|
├── admin/
|
├── backup/
|
├── uploads/
|
├── api/
|
└── config/
```

Some of these resources may not be linked anywhere on the website.

Web Content Discovery attempts to identify such resources systematically.

### Main Objectives

- Discover hidden directories.
- Identify accessible files.
- Find unlinked application resources.
- Identify administrative interfaces.
- Discover API-related paths.
- Understand application structure.
- Expand the known attack surface.

**Important:** A discovered path is an observation, not automatically a security vulnerability.

---

# 2. Why Is Content Discovery Important?

A web application may expose more functionality than what is immediately visible through its user interface.

For example, an application may have:

- Administrative interfaces.
- Development endpoints.
- Backup files.
- Old application versions.
- Internal documentation.
- API routes.
- Uploaded resources.
- Configuration-related files.

If these resources are not identified, they may be excluded from further security testing.

Content discovery helps build a more complete understanding of the application's exposed resources.

## 2.1 Identifying Forgotten Resources

Developers may leave old files or directories on production servers.

Examples:

```text
/old/
/backup/
/archive/
/test/
/development/
```

These resources may reveal outdated application functionality or unnecessary exposure.

## 2.2 Discovering Administrative Interfaces

Administrative functionality may exist at paths that are not linked from the homepage.

Examples:

```text
/admin
/administrator
/admin/login
/dashboard
```

Discovering an administrative interface does not imply that authentication can be bypassed.

It simply identifies a resource that should be examined further.

## 2.3 Finding Sensitive File Exposure

Certain files should not be publicly accessible.

Examples:

```text
/config.php.bak
/database.sql
/backup.zip
/.env
```

If such resources are accessible, they may expose sensitive information.

## 2.4 Understanding Application Functionality

Discovering API routes and additional application paths helps security professionals understand how the application is organized.

---

# 3. Understanding Web Application Structure

Before performing content discovery, it is important to understand how web resources are organized.

A web application may contain several types of resources.

## 3.1 Root Directory

The root URL is the primary entry point of a web application.

Example:

```text
https://example.com/
```

It commonly serves the homepage or application entry point.

## 3.2 Directories

Directories organize application resources.

Examples:

```text
/admin/
/assets/
/images/
/uploads/
/api/
```

## 3.3 Files

Files provide specific content or functionality.

Examples:

```text
/index.html
/login.php
/robots.txt
/sitemap.xml
/config.php
```

## 3.4 Endpoints

Endpoints are application routes that provide functionality or data.

Examples:

```text
/api/users
/api/products
/api/auth/login
/api/v1/orders
```

An endpoint does not necessarily correspond to a physical file or directory on the server.

Modern web applications frequently use routing systems that map URLs to application handlers.

## 3.5 Example Application Structure

```text
WEB APPLICATION
|
├── Public Pages
|   |
|   ├── /
|   ├── /about
|   └── /contact
|
├── Authentication
|   |
|   ├── /login
|   ├── /register
|   └── /logout
|
├── Administration
|   |
|   ├── /admin
|   └── /dashboard
|
├── API
|   |
|   ├── /api/users
|   ├── /api/products
|   └── /api/orders
|
└── Static Resources
    |
    ├── /assets
    ├── /images
    └── /uploads
```

This structure is an illustrative example, not a requirement for every web application.

---

# 4. What is Forced Browsing?

Forced Browsing is a technique used to identify resources that are not directly referenced by a web application's navigation but may still be accessible.

It involves attempting to access predictable or known resource paths.

The process can be performed manually or through automated tools.

Feroxbuster is specifically designed to perform Forced Browsing.

## 4.1 How Forced Browsing Works

Suppose a website contains:

```text
https://example.com/
```

The homepage does not provide a link to an administrative interface.

However, an administrative resource may exist at:

```text
https://example.com/admin
```

A tester can request this path directly.

If the resource exists and is accessible, the server may return a response indicating that the resource is present.

## 4.2 Manual Forced Browsing

A tester can manually request predictable paths.

Example:

```text
/admin
/administrator
/backup
/uploads
/api
```

This method is useful for understanding application behavior but becomes inefficient when many possible paths must be examined.

## 4.3 Automated Forced Browsing

Automated tools use wordlists to generate and request potential paths.

For example:

```text
admin
backup
dashboard
login
uploads
```

The tool generates requests such as:

```text
https://example.com/admin
https://example.com/backup
https://example.com/dashboard
https://example.com/login
https://example.com/uploads
```

The responses are then analyzed to identify potentially interesting resources.

## 4.4 Important Characteristics

Forced Browsing:

- Does not require normal application navigation.
- Can identify unlinked resources.
- Can use predictable resource names.
- Can be automated through wordlists.
- Can reveal forgotten or exposed resources.
- Does not automatically exploit discovered resources.

**Security Note:** Forced Browsing must only be performed against systems for which explicit authorization exists.

---

# 5. Directory Enumeration

Directory Enumeration is the process of identifying directories available within a web application.

Directories may contain application functionality, static resources, uploaded files, or other content.

### Example

A website may contain the following directories:

```text
/
|
├── admin/
|
├── assets/
|
├── backup/
|
├── images/
|
├── uploads/
|
└── api/
```

Some directories may be visible through application links, while others may be unlinked.

## 5.1 Why Enumerate Directories?

Directory enumeration helps identify:

- Administrative areas.
- Upload locations.
- Application modules.
- Backup locations.
- API structures.
- Development directories.
- Static resource locations.

## 5.2 Directory Enumeration with Feroxbuster

Example using a local training application:

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    -w /path/to/wordlist.txt
```

Explanation:

| Option | Description |
|---|---|
| `-u` | Specifies the target URL |
| `-w` | Specifies the wordlist |

Feroxbuster tests paths generated from the supplied wordlist.

Example potential discoveries:

```text
200      http://127.0.0.1:8080/admin
301      http://127.0.0.1:8080/uploads
403      http://127.0.0.1:8080/backup
```

The status codes are illustrative.

## 5.3 Directory Enumeration Does Not Equal Access

A directory may exist without allowing public access.

For example:

```text
403 Forbidden
```

may indicate that access is restricted.

The response should be investigated rather than immediately classified as a vulnerability.

---

# 6. File Enumeration

File Enumeration focuses on identifying specific files exposed by a web application.

Unlike directory enumeration, the objective is to discover individual resources.

### Example

```text
/
|
├── robots.txt
|
├── sitemap.xml
|
├── config.php
|
├── backup.zip
|
├── database.sql
|
└── login.php
```

## 6.1 Common File Categories

### Configuration Files

```text
config.php
settings.php
.env
web.config
```

### Backup Files

```text
backup.zip
database.sql
config.php.bak
index.php.old
```

### Documentation Files

```text
README.md
CHANGELOG.md
LICENSE
```

### Application Files

```text
index.php
login.php
register.php
dashboard.php
```

### Discovery Example

A tester can search for file extensions:

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    -w /path/to/wordlist.txt \
    -x php,html,txt
```

The `-x` option specifies extensions to append to wordlist entries.

For example, the tool may test:

```text
admin.php
admin.html
admin.txt

config.php
config.html
config.txt
```

## 6.2 Why File Enumeration Matters

File enumeration can identify:

- Unnecessary exposed files.
- Backup artifacts.
- Old application resources.
- Public documentation.
- Potential information disclosure.
- Additional application entry points.

**Important:** A filename containing words such as `config` or `backup` does not prove that sensitive information is exposed. The actual response and access permissions must be evaluated.

---

# 7. Resource Enumeration

Resource Enumeration is a broader concept that includes identifying different resources within an application.

These resources may include:

- Directories.
- Files.
- Application endpoints.
- Administrative interfaces.
- API routes.
- Static resources.

Directory Enumeration and File Enumeration are both forms of resource enumeration.

## 7.1 Example

Consider:

```text
https://example.com/
```

Potential discovered resources:

```text
/admin
/admin/login
/uploads
/robots.txt
/sitemap.xml
/api/users
/api/products
```

These paths may represent different application components.

## 7.2 Why Is It Important?

Resource enumeration helps build a map of the application's accessible functionality.

It also provides useful information for subsequent security testing.

For example:

- Authentication testing may examine login endpoints.
- Authorization testing may examine protected application resources.
- Information disclosure testing may examine exposed files.
- API security testing may examine discovered API routes.

Resource discovery is therefore an important information-gathering activity.

---

# 8. Hidden and Unlinked Resources

A hidden or unlinked resource is a resource that is not directly referenced by the application's normal navigation.

However, it may still be accessible through a direct URL.

### Example

The homepage contains:

```text
https://example.com/
```

The visible navigation provides:

```text
Home
About
Contact
```

However, additional resources may exist:

```text
/admin
/backup
/internal
/dev
```

These paths are not necessarily secret.

They are simply not linked through the visible application interface.

## 8.1 Why Do Unlinked Resources Exist?

Common reasons include:

- Forgotten development directories.
- Old application versions.
- Administrative functionality.
- Temporary files.
- Legacy application components.
- Resources used by internal workflows.
- Incomplete deployment cleanup.

## 8.2 Hidden Does Not Mean Protected

Removing a link from a website does not provide access control.

A resource that is not linked may still be directly accessible.

Security controls must be implemented on the server side.

For example:

An administrative page should enforce proper authentication and authorization regardless of whether its URL is publicly known.

## 8.3 Important Distinction

| Concept | Meaning |
|---|---|
| Hidden Resource | Not easily visible through normal navigation |
| Unlinked Resource | Not referenced by application links |
| Restricted Resource | Access is controlled |
| Public Resource | Accessible without authentication |
| Vulnerable Resource | Contains a security weakness |

These terms should not be treated as interchangeable.

---

# 9. Attack Surface Discovery

An Attack Surface represents the collection of entry points and exposed components through which an application or system can be interacted with.

In web application security, the attack surface may include:

- Public web pages.
- Authentication endpoints.
- Administrative interfaces.
- API routes.
- File upload functionality.
- Exposed directories.
- Application services.
- External integrations.

Content discovery contributes to identifying this attack surface.

## 9.1 Example

A web application initially appears to contain only:

```text
/
```

After discovery, the following resources are identified:

```text
/
├── /login
├── /register
├── /admin
├── /uploads
├── /api
├── /api/users
└── /api/products
```

The tester now has a more complete understanding of the application's exposed entry points.

## 9.2 Why Attack Surface Discovery Matters

It helps security professionals:

1. Identify additional application functionality.
2. Understand available entry points.
3. Identify resources requiring access-control testing.
4. Locate exposed files and directories.
5. Plan subsequent testing activities.
6. Reduce the likelihood of overlooking important resources.

## 9.3 Content Discovery Is Only One Part

Attack surface discovery is broader than directory and file enumeration.

It may also involve:

- Subdomain enumeration.
- DNS investigation.
- Virtual host discovery.
- Port scanning.
- Technology fingerprinting.
- JavaScript analysis.
- API discovery.
- Historical URL collection.

Feroxbuster primarily contributes to web content discovery within a specified target.

It does not replace these other reconnaissance activities.

---

# 10. Wordlist-Based Discovery

Wordlists are collections of potential resource names used during automated content discovery.

They provide the candidate paths that Feroxbuster tests against a target.

### Example Wordlist

```text
admin
administrator
backup
config
dashboard
login
uploads
images
api
robots.txt
```

Feroxbuster combines these entries with the target URL.

### Generated Requests

```text
http://127.0.0.1:8080/admin
http://127.0.0.1:8080/administrator
http://127.0.0.1:8080/backup
http://127.0.0.1:8080/config
http://127.0.0.1:8080/dashboard
http://127.0.0.1:8080/login
```

## 10.1 Wordlist Quality

A good wordlist should be relevant to the target application.

For example:

A PHP-based application may benefit from testing PHP-related filenames.

An application exposing an API may benefit from API-specific endpoint names.

## 10.2 Wordlist Sources

SecLists is a widely used collection of security testing wordlists.

Repository:

https://github.com/danielmiessler/SecLists

Web content discovery directory:

https://github.com/danielmiessler/SecLists/tree/master/Discovery/Web-Content

## 10.3 Wordlist Selection Considerations

Consider:

- Target technology.
- Application type.
- Expected resource naming conventions.
- File extensions.
- Testing scope.
- Request volume.
- Available time.

A larger wordlist is not automatically better.

Relevant wordlists often provide more useful results with fewer unnecessary requests.

---

# 11. How Feroxbuster Performs Content Discovery

Feroxbuster automates the process of testing potential web resource paths.

Its general workflow consists of several stages.

## Stage 1: Target Configuration

The user specifies the target URL.

```bash
feroxbuster -u http://127.0.0.1:8080
```

## Stage 2: Wordlist Processing

The tool loads the configured wordlist.

```text
admin
backup
config
login
uploads
```

## Stage 3: Request Generation

Potential URLs are generated.

```text
http://127.0.0.1:8080/admin
http://127.0.0.1:8080/backup
http://127.0.0.1:8080/config
```

## Stage 4: HTTP Communication

Requests are sent to the web server.

## Stage 5: Response Analysis

The server responses are examined.

Information may include:

- HTTP status codes.
- Response size.
- Word count.
- Line count.
- Redirects.
- Response content.

## Stage 6: Resource Discovery

Potentially interesting resources are displayed.

## Stage 7: Recursive Discovery

When eligible directories are found, Feroxbuster may continue scanning within them.

## Stage 8: Result Collection

The discovered resources are displayed or saved for further analysis.

---

## Content Discovery Workflow

```text
             TARGET APPLICATION
                      |
                      v
               TARGET SELECTION
                      |
                      v
                LOAD WORDLIST
                      |
                      v
              GENERATE RESOURCE PATHS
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
                      v
              IDENTIFY RESOURCES
                      |
             +--------+--------+
             |                 |
             v                 v
       DIRECTORY FOUND    FILE/ENDPOINT FOUND
             |                 |
             v                 v
        RECURSIVE SCAN     RECORD RESULT
             |                 |
             +--------+--------+
                      |
                      v
               ANALYZE FINDINGS
                      |
                      v
                DOCUMENT RESULTS
```

---

# 12. Content Discovery Workflow

A structured discovery process helps reduce unnecessary requests and improves the quality of findings.

## Step 1: Understand the Target

Identify:

- Target URL.
- Application type.
- Authorized scope.
- Available HTTP services.
- Known application functionality.

## Step 2: Review Publicly Available Information

Examine resources such as:

```text
/robots.txt
/sitemap.xml
```

These may reveal useful paths.

However, they do not necessarily represent the complete application structure.

## Step 3: Select an Appropriate Wordlist

Choose a wordlist based on the application and assessment objectives.

## Step 4: Perform Initial Discovery

Run a controlled content discovery scan.

## Step 5: Analyze Responses

Examine:

- Status codes.
- Response sizes.
- Redirect behavior.
- Interesting filenames.
- Discovered directories.

## Step 6: Investigate Findings

Determine whether discovered resources are:

- Publicly accessible.
- Authentication-protected.
- Restricted.
- Redirected.
- Non-existent.
- Potentially sensitive.

## Step 7: Continue Discovery

If additional directories are identified, investigate them through authorized recursive scanning.

## Step 8: Document Findings

Record relevant resources and their behavior.

---

# 13. Practical Example

In this section, we will perform a basic content discovery exercise against a local training application.

**Environment:** Local testing machine

**Target:** `http://127.0.0.1:8080`

**Wordlist:** A locally available web content wordlist

**Authorization:** Local environment owned or controlled by the student.

## 13.1 Verify the Target

Confirm that your local web application is running.

```bash
curl -I http://127.0.0.1:8080
```

This sends an HTTP HEAD request and displays response headers.

## 13.2 Create a Small Wordlist

Create a file:

```bash
nano discovery.txt
```

Add:

```text
admin
backup
login
uploads
api
robots.txt
sitemap.xml
```

Save the file.

## 13.3 Run Feroxbuster

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    -w discovery.txt \
    -t 10
```

The `-t` option controls the number of concurrent threads.

We are deliberately using a modest value for this local exercise.

## 13.4 Observe the Results

Example:

```text
200      GET  http://127.0.0.1:8080/
200      GET  http://127.0.0.1:8080/login
301      GET  http://127.0.0.1:8080/uploads
403      GET  http://127.0.0.1:8080/admin
```

These results are illustrative.

Your actual results depend on the local application's configuration.

## 13.5 Interpret the Results

| Resource | Observation |
|---|---|
| `/` | Root application resource |
| `/login` | Login-related resource |
| `/uploads` | Redirect response |
| `/admin` | Access denied response |

## 13.6 Record the Findings

For each interesting result, record:

- Discovered URL.
- HTTP status code.
- Response behavior.
- Resource category.
- Additional investigation required.

The purpose is to understand what was discovered, not simply to collect URLs.

---

# 14. Common Mistakes

Beginners frequently make mistakes when performing web content discovery.

## 14.1 Treating Every 200 Response as a Finding

A web application may return the same response for nonexistent paths.

This behavior is sometimes associated with wildcard responses or custom error handling.

A 200 status code does not automatically prove that a valid resource exists.

## 14.2 Ignoring 403 Responses

A 403 response may indicate that a resource exists but access is restricted.

Do not automatically discard these results.

## 14.3 Using Inappropriate Wordlists

A wordlist designed for a different application type may generate many irrelevant requests.

Select wordlists based on the target.

## 14.4 Running Excessively Aggressive Scans

High concurrency can overload a server or interfere with application availability.

Use appropriate scanning limits.

## 14.5 Confusing Discovery with Exploitation

Finding an administrative interface does not mean that it can be compromised.

Discovery and vulnerability validation are separate activities.

## 14.6 Ignoring Application Context

A discovered path should be interpreted within the context of the application.

For example, `/api/users` may be a legitimate public API endpoint.

Its existence alone is not a vulnerability.

---

# 15. Best Practices

Follow these practices when performing content discovery.

### Before Scanning

- Confirm authorization.
- Verify the assessment scope.
- Understand the target application.
- Select a relevant wordlist.
- Identify appropriate scanning limits.

### During Scanning

- Monitor HTTP responses.
- Pay attention to redirects.
- Review restricted resources.
- Avoid unnecessary request volume.
- Investigate unexpected response patterns.

### After Scanning

- Validate interesting findings.
- Distinguish actual resources from false positives.
- Record relevant evidence.
- Protect sensitive information.
- Document the results.

### Professional Approach

Content discovery should be systematic rather than random.

A good security assessment combines automated discovery with manual investigation and application knowledge.

---

# 16. Summary

Web Content Discovery is an important part of web application reconnaissance.

It involves identifying directories, files, endpoints, and other resources that may be accessible through a web application.

In this lesson, we covered:

- The definition and purpose of Web Content Discovery.
- Why content discovery matters.
- Web application resource structures.
- Forced Browsing.
- Directory Enumeration.
- File Enumeration.
- Resource Enumeration.
- Hidden and unlinked resources.
- Attack Surface Discovery.
- Wordlist-based discovery.
- Feroxbuster's discovery workflow.
- Practical scanning examples.
- Common mistakes and best practices.

### Key Takeaways

✓ Web Content Discovery identifies application resources.

✓ Forced Browsing searches for unlinked but potentially accessible resources.

✓ Directory Enumeration identifies directories.

✓ File Enumeration identifies individual files.

✓ Resource Enumeration is a broader discovery concept.

✓ Hidden resources are not necessarily protected resources.

✓ Wordlists provide candidate resource names.

✓ Feroxbuster automates forced browsing.

✓ HTTP responses require careful interpretation.

✓ Discovery does not automatically indicate a vulnerability.

✓ Authorization is mandatory.

---

# What's Next?

In the next lesson, we will study HTTP fundamentals.

You will learn:

- What HTTP is.
- How HTTP communication works.
- HTTP requests and responses.
- Request methods.
- Request headers.
- Response headers.
- Request and response bodies.
- The relationship between HTTP and Feroxbuster.

**Next Lesson:** `03_HTTP_Basics.md`

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Improve
</p>
