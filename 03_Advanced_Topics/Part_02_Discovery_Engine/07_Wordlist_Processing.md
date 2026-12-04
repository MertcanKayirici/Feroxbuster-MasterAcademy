
# 07 — Wordlist Processing

## Introduction

Wordlists are one of the most important inputs in Feroxbuster.

A wordlist provides candidate names that Feroxbuster uses to construct HTTP requests. The quality, structure, and size of a wordlist directly influence the discovery process.

A carefully selected wordlist can identify relevant resources while avoiding unnecessary requests.

A poorly selected wordlist can generate a large amount of traffic without producing useful findings.

This lesson explores wordlist structure, candidate quality, extension handling, custom wordlists, and practical optimization techniques.

---

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain the role of wordlists in content discovery.
- Understand how wordlist entries become candidate paths.
- Select appropriate wordlists for different applications.
- Organize custom wordlists.
- Understand extension processing.
- Identify duplicate and irrelevant entries.
- Estimate the impact of wordlist size.
- Use dynamic word and extension collection.
- Build a practical wordlist optimization workflow.

---

## 1. What Is a Wordlist?

A wordlist is a text file containing candidate names.

Feroxbuster uses these candidates to construct URLs and send HTTP requests.

Example:

```text
admin
dashboard
login
uploads
backup
api
```

Save the entries in:

```text
directories.txt
```

Use the wordlist with:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./directories.txt
```

The `-w` or `--wordlist` option specifies the wordlist path.

Feroxbuster also supports a URL as the wordlist source.

### Important Principle

A wordlist does not contain confirmed resources.

It contains hypotheses that the scanner tests against the target.

---

## 2. How Wordlist Entries Become Candidate Paths

Consider the following wordlist:

```text
admin
api
uploads
dashboard
```

Target:

```text
http://127.0.0.1:8080
```

Conceptually, candidate URLs are constructed:

```text
http://127.0.0.1:8080/admin
http://127.0.0.1:8080/api
http://127.0.0.1:8080/uploads
http://127.0.0.1:8080/dashboard
```

Each candidate is requested and its response is analyzed.

### Candidate Generation Model

```text
Wordlist
   |
   v
Read Candidate
   |
   v
Construct URL
   |
   v
Send HTTP Request
   |
   v
Analyze Response
   |
   v
Apply Discovery and Filtering Rules
   |
   v
Report Relevant Findings
```

This is a conceptual workflow, not an exact internal implementation diagram.

---

## 3. Wordlist Categories

Different wordlists are designed for different discovery objectives.

### Directory Wordlists

Contain common directory names.

Example:

```text
admin
assets
uploads
images
dashboard
```

Useful for identifying application structure.

### File Wordlists

Contain likely file names.

Example:

```text
index
login
config
robots
sitemap
```

Useful when combined with relevant extensions.

### Technology-Specific Wordlists

Contain names associated with particular application technologies.

Example:

```text
swagger
graphql
actuator
wp-admin
wp-content
```

These candidates may be relevant to specific frameworks or application types.

### Backup-Oriented Wordlists

Contain common backup and temporary resource names.

Example:

```text
backup
database
config-old
archive
```

These can help identify potentially exposed backup resources.

### API-Oriented Wordlists

Contain common API routes.

Example:

```text
api
v1
v2
users
products
health
metrics
```

### Choosing a Category

| Target Type | Useful Wordlist Focus |
|---|---|
| Traditional website | Directories and files |
| PHP application | PHP-related resources |
| REST API | API routes and version names |
| Content management system | CMS-specific paths |
| Static website | Assets and static files |
| Development environment | Documentation and diagnostic endpoints |

Wordlist selection should reflect the application being assessed.

---

## 4. Wordlist Quality

A large wordlist is not automatically a good wordlist.

Consider two examples.

### Wordlist A — Unfocused

```text
admin
random
test
hello
image
backup
something
dashboard
```

### Wordlist B — Application-Oriented

```text
admin
dashboard
api
uploads
assets
login
robots
sitemap
```

Wordlist B is more focused for a typical web application.

However, neither list is universally better. The target determines which candidates are relevant.

### Quality Factors

A useful wordlist should consider:

- Relevance
- Naming conventions
- Application technology
- Resource types
- Duplicate entries
- Unnecessary candidates
- Expected file extensions

### Practical Rule

Prefer a focused wordlist that matches the target over an enormous list containing mostly irrelevant entries.

---

## 5. Wordlist Size and Scan Workload

Wordlist size has a direct impact on the number of candidate requests.

Suppose a wordlist contains:

```text
1,000 entries
```

The scanner may test approximately that many candidates for a single scan location, subject to request processing and configuration.

Now consider a larger list:

```text
100,000 entries
```

The potential workload is much higher.

### Illustrative Comparison

| Wordlist Size | Potential Candidate Volume |
|---|---:|
| 100 entries | 100 |
| 1,000 entries | 1,000 |
| 10,000 entries | 10,000 |
| 100,000 entries | 100,000 |

These are illustrative candidate counts, not guaranteed HTTP request totals.

Actual requests may be affected by:

- Recursive scanning
- Extension combinations
- Dynamic collection
- Request errors
- Scan interruptions
- Target behavior

### Recursive Workload

If several directories are discovered, the same configured wordlist may be used across additional scan locations.

Therefore, recursive scanning can increase the workload considerably.

### Optimization Principle

Start with a smaller, relevant wordlist. Expand it when the results justify additional coverage.

---

## 6. Creating Custom Wordlists

Custom wordlists are useful when the target has known naming conventions.

Create a file:

```text
custom-web.txt
```

Example content:

```text
admin
administrator
dashboard
panel
api
api-v1
uploads
downloads
assets
static
login
logout
register
profile
settings
```

Run:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./custom-web.txt
```

### Organizing Wordlists

For a larger assessment, separate wordlists by purpose.

Example structure:

```text
wordlists/
├── directories/
│   ├── common.txt
│   └── admin.txt
│
├── files/
│   ├── common-files.txt
│   └── configuration-files.txt
│
├── api/
│   └── api-routes.txt
│
└── custom/
    └── application-specific.txt
```

This structure makes wordlist selection easier to manage and document.

---

## 7. Duplicate and Irrelevant Entries

Duplicate entries can waste effort and make wordlists harder to maintain.

Example:

```text
admin
api
admin
uploads
api
dashboard
```

A cleaned version:

```text
admin
api
uploads
dashboard
```

### Linux: Remove Duplicate Lines

```bash
sort -u input.txt -o cleaned.txt
```

This sorts the entries and removes duplicate lines.

### Count Wordlist Entries

```bash
wc -l cleaned.txt
```

### Inspect the First Entries

```bash
head -n 20 cleaned.txt
```

### Inspect the Last Entries

```bash
tail -n 20 cleaned.txt
```

### Search for a Candidate

```bash
grep -n "admin" cleaned.txt
```

These commands help inspect and maintain wordlists before scanning.

---

## 8. Wordlist Ordering

Wordlist ordering can influence which candidates are tested earlier.

Consider:

```text
admin
login
dashboard
api
uploads
```

A different order may prioritize resources expected to exist on the target.

### Practical Ordering Strategy

1. Common application directories
2. Authentication-related paths
3. API routes
4. Static resource directories
5. Application-specific paths
6. Less common candidates

This is a prioritization strategy, not a guarantee that Feroxbuster will discover resources faster in every situation.

### Why Ordering Matters

When scans are interrupted or time-limited, early candidates may receive attention before later entries.

A focused ordering can therefore improve the usefulness of partial results.

---

## 9. Extension Processing

Feroxbuster supports extension-based discovery through:

```text
-x, --extensions
```

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./files.txt \
  -x php html txt
```

This adds the specified extensions to candidate URLs.

### Multiple Extension Formats

Feroxbuster supports several equivalent ways to provide extensions.

```bash
feroxbuster -u http://127.0.0.1:8080 -w ./files.txt -x php -x html
```

```bash
feroxbuster -u http://127.0.0.1:8080 -w ./files.txt -x php,html
```

```bash
feroxbuster -u http://127.0.0.1:8080 -w ./files.txt -x php html
```

### Extension File

You can also load extensions from a file.

Create:

```text
extensions.txt
```

Content:

```text
php
html
txt
json
xml
```

Use:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./files.txt \
  -x @extensions.txt
```

The `@` prefix tells Feroxbuster to read newline-separated extension values from the specified file.

### Extension Selection Principles

| Application Context | Possible Extensions |
|---|---|
| PHP application | php |
| Static website | html, htm |
| API resources | json, xml |
| Text resources | txt |
| JavaScript resources | js |
| Configuration resources | ini, conf, yaml |

Use only extensions that make sense for the authorized target.

---

## 10. Dynamic Word Collection

Feroxbuster can automatically discover important words in response content.

The option is:

```text
-g, --collect-words
```

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./common.txt \
  --collect-words
```

### What Does It Do?

The feature identifies potentially useful words in responses and adds them to the wordlist.

This can help discover resources whose names were not present in the original static list.

### Example

A response contains:

```html
<a href="/customer-portal">Customer Portal</a>
```

The term `customer-portal` may become a candidate for subsequent discovery.

### Important Distinction

Static wordlists contain predefined candidates.

Dynamic collection can expand the candidate set using information observed during scanning.

---

## 11. Dynamic Extension Collection

Feroxbuster also supports automatic extension discovery.

The option is:

```text
-E, --collect-extensions
```

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./common.txt \
  --collect-extensions
```

This feature discovers extensions and adds them to the configured extension set.

### Excluding Extensions from Collection

Use:

```text
-I, --dont-collect
```

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./common.txt \
  --collect-extensions \
  --dont-collect png jpg gif
```

The excluded extensions are ignored by the extension collection feature.

### Important Distinction

`--dont-collect` is specifically associated with extension collection.

It should not be confused with a general-purpose filter for every candidate URL.

---

## 12. Wordlist and Backup Collection

Feroxbuster can automatically request likely backup extensions for discovered URLs.

The option is:

```text
-B, --collect-backups
```

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./files.txt \
  --collect-backups
```

The documented default backup extensions include:

```text
~
.bak
.bak2
.old
.1
```

You can also provide custom backup extensions.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./files.txt \
  --collect-backups .backup .save .orig
```

This feature expands discovery around URLs that Feroxbuster has identified.

Use it responsibly and only within authorized environments.

---

## 13. Combining Wordlist Features

Feroxbuster provides composite settings that combine multiple discovery features.

### Smart Mode

```text
--smart
```

This enables:

- `--auto-tune`
- `--collect-words`
- `--collect-backups`

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./common.txt \
  --smart
```

### Thorough Mode

```text
--thorough
```

This enables the Smart settings and additionally:

- `--collect-extensions`
- `--scan-dir-listings`

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./common.txt \
  --thorough
```

### Comparison

| Feature | Smart | Thorough |
|---|---|---|
| Auto tuning | Yes | Yes |
| Word collection | Yes | Yes |
| Backup collection | Yes | Yes |
| Extension collection | No | Yes |
| Directory listing scans | No | Yes |

These composite modes can expand discovery behavior and affect the total scan workload.

---

## 14. Wordlist Optimization Workflow

A practical wordlist optimization process can follow these steps.

### Step 1 — Identify the Application

Determine the general application type.

Examples:

- Traditional website
- REST API
- PHP application
- Static web application
- Content management system

### Step 2 — Select a Relevant Wordlist

Choose candidates that match the target's structure.

### Step 3 — Inspect the Wordlist

```bash
wc -l wordlist.txt
head -n 20 wordlist.txt
```

### Step 4 — Remove Duplicate Entries

```bash
sort -u wordlist.txt -o wordlist-clean.txt
```

### Step 5 — Select Relevant Extensions

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./wordlist-clean.txt \
  -x php html txt
```

### Step 6 — Review Results

Identify:

- Useful discoveries
- Repeated responses
- Irrelevant candidates
- Potential missing naming patterns

### Step 7 — Improve the Wordlist

Add relevant candidates based on observed application behavior.

### Step 8 — Repeat with a Focused List

Compare the results with the previous scan.

---

## 15. Practical Lab

### Lab Objective

Create, inspect, optimize, and use custom wordlists with Feroxbuster.

### Environment

Use a local application:

```text
http://127.0.0.1:8080
```

### Exercise 1 — Create a Wordlist

Create:

```text
lab-wordlist.txt
```

Content:

```text
admin
dashboard
api
uploads
assets
login
config
robots
sitemap
backup
admin
api
```

### Exercise 2 — Count Entries

```bash
wc -l lab-wordlist.txt
```

Record the number of lines.

### Exercise 3 — Remove Duplicates

```bash
sort -u lab-wordlist.txt -o lab-wordlist-clean.txt
```

Compare the number of entries:

```bash
wc -l lab-wordlist-clean.txt
```

### Exercise 4 — Inspect Candidates

```bash
cat lab-wordlist-clean.txt
```

Identify candidates that are relevant to your local application.

### Exercise 5 — Run a Basic Scan

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./lab-wordlist-clean.txt
```

Record the findings.

### Exercise 6 — Add Extensions

Create:

```text
lab-extensions.txt
```

Content:

```text
php
html
txt
json
```

Run:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./lab-wordlist-clean.txt \
  -x @lab-extensions.txt
```

Compare the findings.

### Exercise 7 — Test Dynamic Collection

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./lab-wordlist-clean.txt \
  --collect-words \
  --collect-extensions
```

Observe whether the discovery process expands.

### Exercise 8 — Compare Smart and Thorough Modes

Run:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./lab-wordlist-clean.txt \
  --smart
```

Then:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w ./lab-wordlist-clean.txt \
  --thorough
```

Compare the configured features and resulting workload.

---

## 16. Common Mistakes

### Mistake 1: Assuming Larger Wordlists Are Always Better

Large lists can generate many irrelevant requests.

**Better approach:** Select candidates based on application context.

### Mistake 2: Ignoring Duplicate Entries

Duplicate entries make wordlists harder to maintain and can waste effort.

**Better approach:** Inspect and clean wordlists before use.

### Mistake 3: Using Unrelated Extensions

Unnecessary extensions increase candidate volume.

**Better approach:** Choose extensions based on the target's technology.

### Mistake 4: Confusing Static and Dynamic Collection

A static wordlist is predefined. Dynamic collection can add candidates based on observed responses.

**Better approach:** Understand which features modify discovery inputs.

### Mistake 5: Treating `--dont-collect` as a URL Exclusion

This option excludes extensions from extension collection.

**Better approach:** Use the correct URL exclusion or scope controls for scan boundaries.

### Mistake 6: Enabling Every Discovery Feature Without a Plan

Combining many features can increase workload and make results harder to interpret.

**Better approach:** Enable features according to a specific discovery objective.

---

## 17. Best Practices

- Select wordlists according to application type.
- Keep separate lists for directories, files, and APIs.
- Remove duplicates.
- Inspect wordlist contents before scanning.
- Use relevant extensions.
- Prefer focused candidate sets.
- Understand dynamic word collection.
- Understand dynamic extension collection.
- Monitor the impact of backup discovery.
- Compare Smart and Thorough modes before using them.
- Keep custom wordlists version-controlled.
- Document wordlist sources and modifications.
- Test only against authorized targets.

---

## 18. Knowledge Check

Answer these questions without looking back at the lesson.

1. What is a wordlist?
2. How do wordlist entries become candidate URLs?
3. Why is wordlist quality important?
4. What is the difference between a directory wordlist and a file wordlist?
5. How can duplicate entries be removed on Linux?
6. What does `-w` specify?
7. What does `-x` control?
8. How can Feroxbuster read extensions from a file?
9. What does `--collect-words` do?
10. What does `--collect-extensions` do?
11. What does `--dont-collect` exclude?
12. What does `--collect-backups` do?
13. Which features are enabled by `--smart`?
14. Which additional features are enabled by `--thorough`?
15. Why can large wordlists increase scan workload?

### Advanced Challenge

You are preparing a content discovery scan against an authorized local application.

You know that the application:

- Uses PHP.
- Has an API.
- Contains an administration panel.
- Serves static assets.
- Has a limited request budget.

Design a wordlist strategy.

Explain:

1. Which wordlist categories would you select?
2. Which file extensions would you include?
3. How would you remove duplicate entries?
4. How would you prioritize common paths?
5. Would you enable dynamic word collection?
6. Would you enable extension collection?
7. Would you use Smart or Thorough mode?
8. How would you keep the request workload manageable?

---

## 19. Lesson Summary

In this lesson, we examined how wordlists influence Feroxbuster's discovery process.

You learned about:

- Wordlist structure
- Candidate path generation
- Directory and file wordlists
- Technology-specific candidates
- Wordlist quality
- Duplicate removal
- Extension processing
- Dynamic word collection
- Dynamic extension collection
- Backup collection
- Smart and Thorough modes
- Wordlist optimization

The central principle is:

**A good wordlist is not necessarily the largest one. It is the one that produces relevant candidates for the target being assessed.**

Effective discovery depends on selecting, organizing, and continuously improving candidate lists.

---

## 20. References

- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster Command-Line Reference](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster Configuration File](https://epi052.github.io/feroxbuster-docs/configuration/ferox-config-toml/)
- [Feroxbuster Official Repository](https://github.com/epi052/feroxbuster)
- [SecLists — Security Assessment Wordlists](https://github.com/danielmiessler/SecLists)

---

## Next Lesson

**08 — Discovery Strategies**

In the next lesson, we will combine wordlist selection, recursive discovery, extension handling, and scan configuration into practical discovery strategies.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
