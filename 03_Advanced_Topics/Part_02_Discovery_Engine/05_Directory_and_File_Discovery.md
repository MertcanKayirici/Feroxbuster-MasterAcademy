
# 05 — Directory and File Discovery

## Introduction

Directory and file discovery is the fundamental operation behind Feroxbuster.

Web applications often contain resources that are not directly linked from their public interfaces. These resources may still be accessible when their paths are requested directly.

Feroxbuster uses wordlists, candidate generation, HTTP requests, and response analysis to identify these resources.

This lesson examines how directory and file discovery works, how candidate paths are generated, and how different discovery approaches influence scan results.

---

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain directory and file discovery.
- Understand forced browsing and predictable resource locations.
- Distinguish directories from files during enumeration.
- Explain how wordlists contribute to resource discovery.
- Understand extension-based file discovery.
- Identify the role of HTTP responses in discovery.
- Recognize common discovery limitations.
- Perform controlled directory and file discovery in a local lab.

---

## 1. What Is Directory and File Discovery?

Directory and file discovery is the process of identifying accessible web resources by testing candidate paths.

Consider a web application:

```text
http://127.0.0.1:8080
```

Its public homepage may only contain links to:

```text
/
/login
/about
/contact
```

However, the application may also expose:

```text
/admin
/dashboard
/backup
/uploads
/config
```

These resources might not appear in the public navigation menu.

A content discovery tool attempts to identify such resources by requesting candidate paths.

### Common Terminology

| Term | Description |
|---|---|
| Directory Enumeration | Discovering accessible directory paths |
| File Enumeration | Discovering accessible file paths |
| Forced Browsing | Requesting resources without following application navigation |
| Content Discovery | Identifying web resources through candidate requests |
| Predictable Resource Location | Finding resources through predictable naming patterns |

Feroxbuster is designed to perform this type of discovery.

---

## 2. How Directory Discovery Works

Directory discovery begins with a target URL and a wordlist.

Example target:

```text
http://127.0.0.1:8080
```

Example wordlist:

```text
admin
dashboard
uploads
backup
api
```

Feroxbuster uses the entries to construct candidate paths.

Conceptually:

```text
Target:
http://127.0.0.1:8080

Candidates:
admin
dashboard
uploads
backup
api

Generated URLs:
http://127.0.0.1:8080/admin
http://127.0.0.1:8080/dashboard
http://127.0.0.1:8080/uploads
http://127.0.0.1:8080/backup
http://127.0.0.1:8080/api
```

The scanner requests these URLs and analyzes the responses.

### Basic Command

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/directories.txt
```

This command starts a content discovery scan using the supplied wordlist.

### Important Observation

A candidate path is not automatically a directory.

The response must be investigated to determine what the server actually provides.

---

## 3. How File Discovery Works

File discovery follows a similar process, but the candidate paths represent potential files.

Example wordlist:

```text
index
login
config
robots
sitemap
```

Possible resources include:

```text
/index.html
/login.php
/config.php
/robots.txt
/sitemap.xml
```

Some files have predictable extensions.

Feroxbuster supports extension-based discovery through the `-x` or `--extensions` option.

### Example

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/files.txt \
  -x php,txt,html
```

This configures the scanner to test the specified extensions.

The actual candidate set depends on the supplied words and Feroxbuster's URL and extension processing behavior.

### Why Extension Discovery Matters

A wordlist containing:

```text
config
backup
login
```

may not identify resources whose names include extensions unless those extensions are considered.

Examples:

```text
/config.php
/backup.txt
/login.html
```

Extension selection should be based on the application's technology and expected file types.

---

## 4. Directory vs. File Discovery

Although both processes use candidate paths, they have different objectives.

| Characteristic | Directory Discovery | File Discovery |
|---|---|---|
| Objective | Identify directory resources | Identify file resources |
| Example | `/admin/` | `/admin.php` |
| Common candidates | admin, uploads, assets | config, backup, login |
| Extensions | Not always necessary | Often useful |
| Recursive potential | Can lead to additional discovery | Usually treated as an individual resource |
| Main evidence | Response behavior and resource structure | Response behavior and content type |

### Example Web Structure

```text
/
|
+-- admin/
|   |
|   +-- users.php
|   |
|   +-- settings.php
|
+-- assets/
|   |
|   +-- css/
|   |
|   +-- images/
|
+-- login.php
|
+-- robots.txt
```

A discovery workflow may identify both directories and individual files.

The distinction becomes especially important when recursion is enabled.

---

## 5. Understanding HTTP Responses During Discovery

A candidate request produces an HTTP response or a communication error.

Different responses provide different clues.

Example:

```text
/admin       200 OK
/login.php   200 OK
/backup      403 Forbidden
/missing     404 Not Found
```

### Common Response Interpretations

| Status | Possible Interpretation |
|---|---|
| 200 | The request was successfully handled |
| 301 | The requested resource has moved permanently |
| 302 | The request is redirected |
| 401 | Authentication is required |
| 403 | Access is forbidden |
| 404 | The resource was not found |
| 405 | The requested method is not supported |
| 500 | The server encountered an error |

### Important Warning

HTTP status codes do not independently prove resource existence.

For example:

- A custom application may return `200` for nonexistent paths.
- A reverse proxy may return `403` before the request reaches the application.
- A redirect may lead to a generic login page.
- A server may use the same error template for many different paths.

Always compare the response with the application's baseline behavior.

---

## 6. Wordlists and Candidate Quality

Wordlists determine which names are tested.

A wordlist containing irrelevant entries can increase the number of requests without improving discovery.

Consider two examples.

### General Wordlist

```text
admin
login
backup
test
images
uploads
```

### Technology-Oriented Wordlist

```text
api
swagger
graphql
config
health
metrics
```

The second wordlist may be more relevant to an API-oriented application.

However, its effectiveness depends on the actual application.

### Wordlist Selection Factors

- Application type
- Programming language
- Framework
- Web server
- Naming conventions
- Expected directory structure
- File extensions

A good wordlist should reflect the target's technology and application structure.

### Example: Custom Wordlist

Create `lab-directories.txt`:

```text
admin
dashboard
api
uploads
assets
```

Run:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./lab-directories.txt
```

---

## 7. Directory Trailing Slashes

Web servers can treat paths with and without trailing slashes differently.

Examples:

```text
/admin
/admin/
```

A server may redirect one form to the other.

Example response:

```http
HTTP/1.1 301 Moved Permanently
Location: /admin/
```

Feroxbuster provides:

```text
-f, --add-slash
```

This option appends a trailing slash to each request URL.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./lab-directories.txt \
  --add-slash
```

This can be useful when testing applications that expect directory-style paths.

However, do not assume that every resource requires a trailing slash.

---

## 8. Extension-Based Discovery

Feroxbuster uses `-x` or `--extensions` to specify file extensions.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/files.txt \
  -x php,html,txt
```

### Multiple Extension Examples

A candidate such as:

```text
config
```

may be tested with extension variants such as:

```text
/config
/config.php
/config.html
/config.txt
```

The exact generated candidates depend on the tool's processing rules.

### Extension Selection

| Technology or Resource Type | Possible Extensions |
|---|---|
| PHP application | php |
| Static web content | html, htm |
| Text resources | txt |
| JavaScript resources | js |
| Stylesheets | css |
| Structured data | json, xml |
| Configuration resources | conf, ini, yaml |
| Backup resources | bak, old, backup |

These are examples, not a recommendation to test every extension against every target.

Use extensions relevant to your authorized testing environment.

---

## 9. Discovering Backup Files

Applications and deployment processes sometimes leave backup copies of files.

Examples:

```text
config.php.bak
config.php.old
database.sql
settings.ini~
```

These files can contain information that should not be publicly accessible.

Feroxbuster provides a backup collection option:

```text
-B, --collect-backups
```

It automatically requests likely backup extensions for discovered URLs.

The documented default backup extensions include:

```text
~
.bak
.bak2
.old
.1
```

### Example

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/files.txt \
  --collect-backups
```

This behavior can expand the discovery workload.

Use it only within an authorized environment and investigate any discovered backup resources carefully.

---

## 10. Link Extraction and Discovery

Feroxbuster can extract links from response bodies and make additional requests based on discovered links.

The relevant option is:

```text
-e, --extract-links
```

The documented default enables link extraction.

To disable it:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --dont-extract-links
```

### Example

Suppose a response contains:

```html
<a href="/admin">Administration</a>
<a href="/assets/">Assets</a>
<script src="/js/application.js"></script>
```

Link extraction can identify these references and contribute additional requests to the discovery workflow.

### Why Link Extraction Matters

Wordlists are not the only source of candidate resources.

Application responses may reveal paths that were not present in the original wordlist.

This creates a combination of:

- Wordlist-driven discovery
- Response-derived discovery
- Recursive discovery

These mechanisms can complement one another.

---

## 11. Dynamic Discovery Features

Feroxbuster provides options that can expand discovery based on observed responses.

### Collect Words

```text
-g, --collect-words
```

Automatically discovers important words from response content and adds them to the wordlist.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --collect-words
```

### Collect Extensions

```text
-E, --collect-extensions
```

Automatically discovers extensions and adds them to the configured extension set, subject to the `--dont-collect` exclusions.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --collect-extensions
```

### Excluding Extensions from Collection

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --collect-extensions \
  --dont-collect png jpg gif
```

This prevents the specified extensions from being collected by the extension collection feature.

### Important Distinction

Dynamic collection features expand discovery based on observed responses.

They are different from simply supplying a static wordlist or manually specifying extensions.

---

## 12. Wildcard Responses and False Positives

Some applications return similar responses for paths that do not exist.

For example:

```text
/admin       200
/dashboard   200
/random123   200
/nonexistent 200
```

All responses may use the same generic page.

This behavior is sometimes called a wildcard response.

### Why It Matters

A scanner may report many candidate paths that are not genuine resources.

Feroxbuster includes automatic wildcard response filtering.

The option:

```text
-D, --dont-filter
```

disables automatic wildcard response filtering.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlists/common.txt \
  --dont-filter
```

Use this option only when you understand why automatic filtering is unsuitable for the application.

### Investigation Strategy

1. Request a known existing path.
2. Request a known nonexistent path.
3. Compare status codes.
4. Compare response sizes.
5. Compare response content.
6. Identify application-specific error behavior.
7. Determine whether wildcard filtering is appropriate.

---

## 13. Discovery Limitations

Directory and file discovery has several limitations.

### Unknown Resource Names

A resource cannot be discovered through a wordlist if its name is not represented by the candidate generation process.

### Authentication Requirements

A protected resource may appear inaccessible without valid authentication.

### Application-Specific Routing

Modern applications may route many different paths through a single application endpoint.

### Wildcard Responses

Generic responses can make nonexistent resources appear valid.

### Rate Limiting

Applications may restrict request frequency.

### Network Restrictions

Firewalls, proxies, and network policies can prevent access to resources.

### Important Principle

A discovery tool can identify candidate resources, but it cannot guarantee that every existing resource will be found.

---

## 14. Practical Lab

### Lab Objective

Perform directory and file discovery against a local application.

### Environment

Target:

```text
http://127.0.0.1:8080
```

Create a small directory wordlist:

```text
admin
dashboard
api
uploads
assets
```

Create a file wordlist:

```text
login
config
robots
sitemap
index
```

### Exercise 1 — Directory Discovery

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./lab-directories.txt \
  --no-recursion
```

Record:

- Discovered paths
- Status codes
- Response sizes
- Redirects

### Exercise 2 — File Discovery

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./lab-files.txt \
  -x php,html,txt \
  --no-recursion
```

Compare the results with Exercise 1.

### Exercise 3 — Trailing Slash Behavior

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./lab-directories.txt \
  --add-slash \
  --no-recursion
```

Observe whether the server responds differently.

### Exercise 4 — Backup Discovery

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./lab-files.txt \
  --collect-backups \
  --no-recursion
```

Use only a local application with test resources.

### Exercise 5 — Link Extraction

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./lab-directories.txt \
  --extract-links
```

Observe whether response-derived links contribute additional discoveries.

### Exercise 6 — Compare Discovery Sources

Document the differences between:

- Original wordlist candidates
- Extension-based candidates
- Backup candidates
- Response-derived links
- Recursively discovered paths

---

## 15. Common Mistakes

### Mistake 1: Assuming Every Candidate Is a Directory

A wordlist entry is simply a candidate path.

**Better approach:** Examine the response and determine the resource behavior.

### Mistake 2: Ignoring File Extensions

A useful resource may only be discoverable through an extension.

**Better approach:** Select extensions based on the application's technology.

### Mistake 3: Using Every Possible Extension

Unnecessary extensions can dramatically increase request volume.

**Better approach:** Use a focused extension list.

### Mistake 4: Ignoring Backup Files

Backup resources may reveal important information.

**Better approach:** Understand the backup collection feature and use it in authorized assessments.

### Mistake 5: Treating Every 200 Response as a Valid Resource

Wildcard responses can create false positives.

**Better approach:** Establish a baseline and compare response characteristics.

### Mistake 6: Confusing Link Extraction with Recursion

Link extraction and recursive directory scanning are different discovery mechanisms.

**Better approach:** Understand how each mechanism contributes candidates.

### Mistake 7: Ignoring Trailing Slash Behavior

Some applications handle `/admin` and `/admin/` differently.

**Better approach:** Observe redirects and test slash behavior deliberately.

---

## 16. Best Practices

- Select wordlists relevant to the application.
- Separate directory and file discovery when analyzing results.
- Use focused extension lists.
- Investigate redirects.
- Compare wildcard and normal responses.
- Understand dynamic collection features.
- Use backup discovery responsibly.
- Consider link extraction when appropriate.
- Avoid unnecessarily large candidate sets.
- Record scan configuration and findings.
- Test only against systems you own or have explicit authorization to assess.

---

## 17. Knowledge Check

Answer these questions without looking back at the lesson.

1. What is directory discovery?
2. What is file discovery?
3. What is forced browsing?
4. Why is a wordlist important?
5. What does the `-x` option control?
6. What does `--add-slash` do?
7. What is the purpose of `--collect-backups`?
8. What does `--collect-words` do?
9. What does `--collect-extensions` do?
10. How does link extraction contribute to discovery?
11. What is a wildcard response?
12. Why can wildcard responses produce false positives?
13. What does `--dont-filter` change?
14. Why should extension selection be technology-aware?

### Advanced Challenge

You are analyzing a local web application and receive these results:

```text
/admin          200
/login.php      200
/config.php.bak 200
/random123      200
/missing        200
/uploads/       403
```

Answer:

1. Which responses require further investigation?
2. Why might `/random123` and `/missing` be false positives?
3. What could the backup file indicate?
4. Does the 403 response prove that `/uploads/` is a valid directory?
5. How would you establish the application's wildcard response behavior?
6. Which Feroxbuster discovery features could help expand the investigation?

---

## 18. Lesson Summary

In this lesson, we examined directory and file discovery in Feroxbuster.

You learned about:

- Forced browsing
- Directory enumeration
- File enumeration
- Wordlist-driven candidate generation
- Extension-based discovery
- Trailing slash behavior
- Backup file discovery
- Link extraction
- Dynamic word and extension collection
- Wildcard response filtering
- Discovery limitations

The key principle is that discovery is not limited to guessing directory names.

Feroxbuster can combine wordlists, extension variants, response-derived information, and recursive scanning to identify additional web resources.

---

## 19. References

- [Feroxbuster Official Repository](https://github.com/epi052/feroxbuster)
- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster Command-Line Reference](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster Source Code](https://github.com/epi052/feroxbuster/tree/main/src)
- [Feroxbuster CLI Reference — docs.rs](https://docs.rs/feroxbuster/latest/feroxbuster/)
- [HTTP Semantics — RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)

---

## Next Lesson

**06 — Recursive Discovery Engine**

In the next lesson, we will examine how recursive discovery works internally at a conceptual level, how discovered directories generate additional scanning work, and how recursion interacts with filtering, depth limits, and scan management.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
