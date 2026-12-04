
# Lab 23 — CMS Content Discovery

## 1. Lab Overview

Content Management Systems (CMS) provide functionality for creating, managing, and publishing website content.

Popular CMS platforms include:

- WordPress
- Joomla
- Drupal
- Magento

CMS applications often use recognizable directory structures, administrative endpoints, themes, plugins, and content upload locations.

Feroxbuster can help discover these resources through directory and file enumeration.

In this lab, you will simulate a CMS-like application locally and use Feroxbuster to discover its publicly accessible content.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand common CMS directory structures.
- Recognize common CMS-related paths.
- Create a controlled CMS-like lab environment.
- Build a CMS-oriented wordlist.
- Discover administrative and content directories.
- Enumerate themes, plugins, and uploaded content.
- Identify potentially interesting exposed resources.
- Understand the limitations of CMS content discovery.

---

## 2. CMS Directory Structures

Different CMS platforms use different directory structures.

Understanding these structures helps you create more effective wordlists.

### WordPress

Common WordPress paths include:

```text
/wp-admin/
/wp-content/
/wp-content/themes/
/wp-content/plugins/
/wp-content/uploads/
/wp-includes/
/wp-login.php
/xmlrpc.php
```

### Joomla

Common Joomla paths include:

```text
/administrator/
/components/
/modules/
/plugins/
/templates/
/media/
/configuration.php
```

### Drupal

Common Drupal paths include:

```text
/core/
/modules/
/sites/
/sites/default/
/sites/default/files/
/themes/
/user/login
```

### Important

These paths are examples of common CMS conventions.

Their presence does not prove that a particular CMS is installed.

Likewise, a missing path does not prove that the application does not use that CMS. Paths may be customized, restricted, or absent in a particular installation.

---

## 3. Prepare the Lab Environment

We will use the existing local web server:

```text
http://127.0.0.1:8000
```

The objective is to create a small CMS-like directory structure inside the existing lab website.

### 3.1 Create the CMS Lab Structure

Open a terminal:

```bash
mkdir -p ~/feroxbuster-lab/public/cms-demo/wp-admin
mkdir -p ~/feroxbuster-lab/public/cms-demo/wp-content/themes
mkdir -p ~/feroxbuster-lab/public/cms-demo/wp-content/plugins
mkdir -p ~/feroxbuster-lab/public/cms-demo/wp-content/uploads
mkdir -p ~/feroxbuster-lab/public/cms-demo/wp-includes
```

Create sample files:

```bash
touch ~/feroxbuster-lab/public/cms-demo/wp-login.php
touch ~/feroxbuster-lab/public/cms-demo/wp-admin/admin.php
touch ~/feroxbuster-lab/public/cms-demo/wp-content/themes/theme-info.txt
touch ~/feroxbuster-lab/public/cms-demo/wp-content/plugins/plugin-info.txt
touch ~/feroxbuster-lab/public/cms-demo/wp-content/uploads/readme.txt
touch ~/feroxbuster-lab/public/cms-demo/wp-includes/version.txt
```

Create a homepage:

```bash
cat > ~/feroxbuster-lab/public/cms-demo/index.html <<'EOF'
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>CMS Demo</title>
</head>
<body>
    <h1>CMS Discovery Lab</h1>
    <p>Local test application for Feroxbuster.</p>
</body>
</html>
EOF
```

### 3.2 Verify the Structure

```bash
find ~/feroxbuster-lab/public/cms-demo -type f
```

Expected structure:

```text
cms-demo/
├── index.html
├── wp-login.php
├── wp-admin/
│   └── admin.php
├── wp-content/
│   ├── themes/
│   │   └── theme-info.txt
│   ├── plugins/
│   │   └── plugin-info.txt
│   └── uploads/
│       └── readme.txt
└── wp-includes/
    └── version.txt
```

This is a simulated CMS structure, not a real WordPress installation.

The sample files are static placeholders. They do not implement WordPress functionality or authentication.

---

## 4. Define the Target

Our simulated CMS is located at:

```text
http://127.0.0.1:8000/cms-demo/
```

Define the target variable:

```bash
TARGET="http://127.0.0.1:8000/cms-demo"
```

Verify connectivity:

```bash
curl -i "$TARGET/"
```

Check a known CMS-style path:

```bash
curl -i "$TARGET/wp-login.php"
```

A successful HTTP response confirms that the sample resource is reachable.

It does not indicate that WordPress is actually installed.

---

## 5. Create a CMS-Oriented Wordlist

A CMS-oriented wordlist contains paths commonly associated with CMS platforms.

Create a dedicated wordlist:

```bash
mkdir -p ~/feroxbuster-lab/wordlists/cms
```

Create the WordPress-oriented wordlist:

```bash
cat > ~/feroxbuster-lab/wordlists/cms/wordpress.txt <<'EOF'
wp-admin
wp-login.php
wp-content
wp-includes
wp-content/themes
wp-content/plugins
wp-content/uploads
wp-admin/admin.php
xmlrpc.php
readme.html
license.txt
EOF
```

Inspect the wordlist:

```bash
cat ~/feroxbuster-lab/wordlists/cms/wordpress.txt
```

Count its entries:

```bash
wc -l ~/feroxbuster-lab/wordlists/cms/wordpress.txt
```

### Why Use a CMS-Oriented Wordlist?

A generic wordlist may contain many paths unrelated to the target application.

A CMS-oriented wordlist focuses on paths that are more likely to exist in a CMS environment.

However, wordlist selection should always reflect the target's technology and assessment scope.

---

## 6. Stage 1 — Initial CMS Discovery

Run Feroxbuster against the simulated CMS.

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/cms/wordpress.txt \
  -o ~/feroxbuster-lab/results/07-cms-initial.txt
```

Inspect the results:

```bash
cat ~/feroxbuster-lab/results/07-cms-initial.txt
```

### What to Look For

Pay attention to:

```text
/wp-admin/
/wp-login.php
/wp-content/
/wp-includes/
/wp-content/themes/
/wp-content/plugins/
```

Record:

- Discovered path.
- HTTP status code.
- Response size.
- Resource type.
- Whether the resource is accessible.

### Analysis

Answer the following questions:

1. Which CMS-style paths were discovered?
2. Which paths returned successful responses?
3. Were any paths missing?
4. Does the discovery prove that WordPress is installed?

Remember that the environment is simulated.

---

## 7. Stage 2 — Discover Administrative Paths

Administrative interfaces are important components of many CMS applications.

For WordPress, common administrative paths include:

```text
/wp-admin/
/wp-login.php
```

Run a focused scan:

```bash
cat > ~/feroxbuster-lab/wordlists/cms/admin.txt <<'EOF'
wp-admin
wp-admin/admin.php
wp-login.php
administrator
admin
login
EOF
```

Execute:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/cms/admin.txt \
  -o ~/feroxbuster-lab/results/08-cms-admin.txt
```

Inspect the output:

```bash
cat ~/feroxbuster-lab/results/08-cms-admin.txt
```

### Important Security Considerations

Discovering an administrative endpoint does not mean that authentication can be bypassed.

A login page may be publicly accessible by design.

During an assessment, distinguish between:

- Administrative endpoint discovery.
- Authentication requirements.
- Authorization weaknesses.
- Actual security vulnerabilities.

These are different findings and require different verification methods.

---

## 8. Stage 3 — Discover Themes and Plugins

CMS platforms frequently organize themes and plugins into dedicated directories.

WordPress commonly uses:

```text
/wp-content/themes/
/wp-content/plugins/
```

Create a focused wordlist:

```bash
cat > ~/feroxbuster-lab/wordlists/cms/extensions.txt <<'EOF'
wp-content
wp-content/themes
wp-content/plugins
wp-content/uploads
wp-content/themes/theme-info.txt
wp-content/plugins/plugin-info.txt
EOF
```

Run the scan:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/cms/extensions.txt \
  -o ~/feroxbuster-lab/results/09-cms-components.txt
```

Inspect the results:

```bash
cat ~/feroxbuster-lab/results/09-cms-components.txt
```

### What Can These Directories Reveal?

Depending on the CMS configuration, accessible resources may reveal:

- Theme-related files.
- Plugin-related files.
- Uploaded documents.
- Static assets.
- Publicly accessible component resources.

### Important

Finding a theme or plugin directory does not establish that its contents are vulnerable.

A security assessment must verify the actual resource and its security impact.

---

## 9. Stage 4 — Recursive CMS Enumeration

CMS applications may contain nested directories and files.

Use recursive enumeration to investigate discovered paths.

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/cms/wordpress.txt \
  -d 3 \
  -o ~/feroxbuster-lab/results/10-cms-recursive.txt
```

Inspect the results:

```bash
cat ~/feroxbuster-lab/results/10-cms-recursive.txt
```

### Why Is Recursion Useful?

Consider this structure:

```text
/wp-content/
/wp-content/themes/
/wp-content/plugins/
/wp-content/uploads/
```

Discovering `/wp-content/` is only the beginning.

Recursive enumeration can help identify additional paths below discovered directories.

### Analysis

1. Which nested paths were discovered?
2. Did recursion reveal files that were not visible in the initial scan?
3. How did the maximum depth affect the scan?
4. Would increasing recursion depth necessarily improve the assessment?

---

## 10. Stage 5 — Discover Files Using Extensions

CMS applications may contain files with several extensions.

Examples include:

```text
.php
.html
.txt
.json
.css
.js
```

Create a file-oriented wordlist:

```bash
cat > ~/feroxbuster-lab/wordlists/cms/files.txt <<'EOF'
wp-login
readme
license
version
theme-info
plugin-info
EOF
```

Run Feroxbuster:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/cms/files.txt \
  -x php,html,txt,json \
  -o ~/feroxbuster-lab/results/11-cms-files.txt
```

Inspect the output:

```bash
cat ~/feroxbuster-lab/results/11-cms-files.txt
```

### Understand the Limitations

The `-x` option appends extensions to entries in the supplied wordlist.

For example:

```text
wp-login
```

may generate candidates such as:

```text
/wp-login.php
/wp-login.html
/wp-login.txt
```

It does not discover arbitrary filenames that are absent from the wordlist.

A useful file-discovery strategy combines:

- CMS-specific filenames.
- Relevant extensions.
- Known application structure.
- Recursive enumeration.

---

## 11. Stage 6 — Inspect Interesting Resources

Automated discovery should be followed by manual verification.

Inspect the simulated login endpoint:

```bash
curl -i "$TARGET/wp-login.php"
```

Inspect the administrative resource:

```bash
curl -i "$TARGET/wp-admin/admin.php"
```

Inspect the theme resource:

```bash
curl -i "$TARGET/wp-content/themes/theme-info.txt"
```

Inspect the plugin resource:

```bash
curl -i "$TARGET/wp-content/plugins/plugin-info.txt"
```

Inspect the upload resource:

```bash
curl -i "$TARGET/wp-content/uploads/readme.txt"
```

### What Should You Record?

For each resource, document:

- HTTP status.
- Content type.
- Response body.
- Accessibility.
- Whether the resource is expected to be public.
- Any relevant security observation.

Do not infer application functionality from a filename alone.

---

## 12. Stage 7 — Compare Generic and CMS-Specific Wordlists

A generic wordlist and a CMS-specific wordlist serve different purposes.

### Generic Wordlist

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/directories.txt \
  -o ~/feroxbuster-lab/results/12-generic.txt
```

### CMS-Specific Wordlist

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/cms/wordpress.txt \
  -o ~/feroxbuster-lab/results/12-cms-specific.txt
```

Compare the outputs.

| Comparison | Generic Wordlist | CMS-Specific Wordlist |
|---|---|---|
| Main purpose | General path discovery | CMS-oriented discovery |
| Coverage | Broad | Technology-focused |
| Candidate paths | General application paths | CMS conventions |
| Efficiency | Depends on list size and target | Depends on CMS relevance |
| Limitations | May miss CMS-specific paths | May miss customized paths |

### Analysis

Answer these questions:

1. Which wordlist discovered more relevant resources?
2. Which produced more unnecessary requests?
3. Did the CMS-specific wordlist discover paths the generic list missed?
4. Why should wordlist selection depend on application context?

---

## 13. CMS Discovery Limitations

Feroxbuster is a content discovery tool.

It does not automatically:

- Confirm the CMS platform.
- Identify every installed plugin.
- Determine whether a plugin is vulnerable.
- Authenticate to administrative panels.
- Exploit discovered endpoints.
- Understand application authorization rules.
- Guarantee complete coverage.

### Common Challenges

**Custom Paths**

Administrators may change default CMS paths.

**Access Restrictions**

Authentication or access controls may prevent resource discovery.

**Custom Error Pages**

Applications may return similar responses for existing and nonexistent resources.

**Incomplete Wordlists**

A wordlist cannot discover candidates that it does not contain.

**Dynamic Routing**

Some CMS applications generate routes dynamically rather than exposing physical files.

**False Positives**

A response may appear interesting but actually be a generic application response.

Understanding these limitations is essential for interpreting results correctly.

---

## 14. Practical Assessment Tasks

Complete these tasks independently.

### Task 1 — Prepare the CMS Environment

Create the simulated CMS directory structure.

Verify that all expected files and directories exist.

### Task 2 — Build a WordPress Wordlist

Create a wordlist containing at least 15 CMS-related paths.

Explain why you selected each category of paths.

### Task 3 — Perform Initial Discovery

Run a CMS-oriented scan.

Record all discovered resources.

### Task 4 — Enumerate Administrative Paths

Create a separate wordlist for administrative endpoints.

Compare its results with the initial scan.

### Task 5 — Discover Themes and Plugins

Enumerate the simulated theme and plugin directories.

Record accessible resources.

### Task 6 — Perform Recursive Enumeration

Run a recursive scan with a maximum depth of three.

Identify newly discovered nested paths.

### Task 7 — Perform File Discovery

Use the `-x` option with a suitable file-oriented wordlist.

Compare the results with your directory scan.

### Task 8 — Compare Wordlists

Run a generic scan and a CMS-specific scan.

Document the differences.

### Task 9 — Verify Findings

Use curl to inspect at least five discovered resources.

Record status codes and content types.

### Task 10 — Write an Assessment Report

Create a report containing:

- Assessment scope.
- Target information.
- Wordlist selection.
- Commands used.
- Discovered resources.
- Manual verification.
- Limitations.
- Conclusion.

---

## 15. Knowledge Check

Answer these questions before continuing.

1. What is a Content Management System?
2. Name four popular CMS platforms.
3. What is the purpose of `/wp-content/` in WordPress?
4. Which directory commonly contains WordPress plugins?
5. Which path is commonly associated with WordPress administration?
6. Why are CMS-specific wordlists useful?
7. Does discovering `/wp-login.php` prove that WordPress is installed?
8. Why should administrative endpoint discovery not be confused with authentication bypass?
9. How can recursion help discover CMS resources?
10. What does the `-x` option do?
11. Why might a CMS use customized directory paths?
12. What can cause false positives during CMS content discovery?
13. Can Feroxbuster determine whether a discovered plugin is vulnerable?
14. Why is manual verification necessary?
15. What information should be included in a CMS discovery report?

---

## 16. Lab Completion Criteria

This lab is complete when:

- You have created the simulated CMS environment.
- You understand common CMS directory conventions.
- You have created a CMS-oriented wordlist.
- You have discovered administrative paths.
- You have enumerated themes and plugins.
- You have performed recursive enumeration.
- You have performed file discovery using extensions.
- You have compared generic and CMS-specific wordlists.
- You have manually verified interesting resources.
- You have documented the limitations of your assessment.
- You have produced a structured CMS discovery report.

---

## 17. Next Lab

**Lab 24 — API Endpoint Discovery**

In the next lab, you will use Feroxbuster to discover API-related paths and resources.

Topics include:

- Understanding common API structures.
- Discovering REST API endpoints.
- Identifying versioned API paths.
- Enumerating JSON resources.
- Using extension-based discovery.
- Investigating API response behavior.
- Understanding authentication boundaries.
- Documenting API content discovery results.

---

## References

- [Feroxbuster — Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster — GitHub Repository](https://github.com/epi052/feroxbuster)
- [WordPress — Developer Resources](https://developer.wordpress.org/)
- [Joomla — Official Documentation](https://docs.joomla.org/)
- [Drupal — Official Documentation](https://www.drupal.org/docs)
- [OWASP — Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
