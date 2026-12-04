
# Lab 09 — Multiple Extensions

## 1. Lab Overview

Web applications can contain different types of files, including HTML pages, configuration-related resources, scripts, stylesheets, and structured data files.

Searching for only one extension may leave other resources undiscovered.

Feroxbuster provides the `-x` option to test multiple extensions during content discovery.

In this lab, you will explore how extension lists work, compare different extension combinations, and understand how extension selection affects scan coverage and request volume.

### Learning Objectives

By the end of this lab, you should be able to:

- Use the `-x` option with multiple extensions.
- Understand how extensions are appended to wordlist entries.
- Select extensions based on the target application.
- Combine extension discovery with recursion.
- Compare scans using different extension lists.
- Understand the impact of extension count on request volume.
- Verify discovered files manually.

---

## 2. Lab Environment

Start the local web server:

```bash
cd ~/feroxbuster-lab/public

python3 -m http.server 8000 --bind 127.0.0.1
```

Open a second terminal.

Set the target:

```bash
TARGET="http://127.0.0.1:8000"
```

Set the wordlist:

```bash
WORDLIST="$HOME/feroxbuster-lab/wordlists/files.txt"
```

Verify connectivity:

```bash
curl -I "$TARGET"
```

Create the results directory:

```bash
mkdir -p ~/feroxbuster-lab/results
```

---

## 3. Understanding Multiple Extensions

The `-x` option tells Feroxbuster which file extensions to append to wordlist entries.

### Basic Syntax

```bash
feroxbuster -u TARGET -w WORDLIST -x EXTENSION1,EXTENSION2
```

Example:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -x html,txt
```

For a wordlist entry such as:

```text
about
```

Feroxbuster can test candidates such as:

```text
about.html
about.txt
```

For another entry:

```text
status
```

It can test:

```text
status.html
status.txt
```

The extension list is applied to the wordlist candidates.

### Important

Extension discovery does not automatically identify every possible filename.

The base filename must be represented by a wordlist entry, and the resulting path must be reachable from the scan target.

---

## 4. Discover HTML and Text Files

Start with two common extensions:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -x html,txt
```

Observe the results.

The local lab contains HTML and text resources, including:

```text
/about.html
/contact.html
/uploads/sample.txt
```

However, the text file is inside the `uploads` directory.

To investigate it directly, scan that directory:

```bash
feroxbuster -u "$TARGET/uploads/" \
  -w "$WORDLIST" \
  -x txt
```

### Manual Verification

Verify the HTML file:

```bash
curl -I "$TARGET/about.html"
```

Verify the text file:

```bash
curl -I "$TARGET/uploads/sample.txt"
```

Compare the HTTP responses with the Feroxbuster findings.

---

## 5. Discover JSON Resources

JSON files are commonly used for API responses and structured application data.

Run:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -x json
```

The local lab contains:

```text
/api/status.json
```

Because this resource is inside the `api` directory, scan that directory directly:

```bash
feroxbuster -u "$TARGET/api/" \
  -w "$WORDLIST" \
  -x json
```

Verify the resource:

```bash
curl -i "$TARGET/api/status.json"
```

Inspect the response body.

You should be able to identify the JSON content returned by the local server.

---

## 6. Discover CSS and JavaScript Files

Static web applications commonly use CSS and JavaScript files.

Run a scan against the assets directory:

```bash
feroxbuster -u "$TARGET/assets/" \
  -w "$WORDLIST" \
  -x css,js
```

The local lab contains:

```text
/assets/style.css
/assets/app.js
```

Verify both resources:

```bash
curl -I "$TARGET/assets/style.css"
```

```bash
curl -I "$TARGET/assets/app.js"
```

### Why Scan Specific Directories?

The actual files are located inside `/assets/`.

Scanning the website root with a wordlist containing `style` and `app` does not automatically generate the paths:

```text
/assets/style.css
/assets/app.js
```

You must either:

- Scan the assets directory directly.
- Discover the assets directory and allow recursive enumeration to explore it.
- Include the complete nested paths in a suitable wordlist.

---

## 7. Combine Multiple Extensions

You can combine several extensions in one command.

Example:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -x html,txt,json,css,js
```

This instructs Feroxbuster to test candidates using all five extensions.

For a wordlist entry named:

```text
status
```

The generated candidates may include:

```text
status.html
status.txt
status.json
status.css
status.js
```

For a wordlist entry named:

```text
about
```

The candidates may include:

```text
about.html
about.txt
about.json
about.css
about.js
```

### Practical Consideration

A larger extension list increases the number of candidate requests.

For this reason, select extensions according to the application and the assessment objective.

---

## 8. Combine Multiple Extensions with Recursion

You can combine extension discovery with recursive enumeration.

Run:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/recursive.txt \
  -x html,txt,json,css,js \
  -d 2
```

This configuration combines:

- A custom wordlist.
- Multiple file extensions.
- Recursive directory discovery.
- A maximum recursion depth of 2.

Feroxbuster can discover directories and continue scanning them according to the recursion configuration.

### Important

Extension discovery and recursion solve different problems:

| Feature | Purpose |
|---|---|
| `-x` | Tests additional file extensions |
| `-d` | Controls maximum recursion depth |
| `--no-recursion` | Disables recursive scanning |
| `-w` | Specifies the candidate wordlist |

Combining these options can improve coverage, but it can also increase request volume.

---

## 9. Compare Extension Combinations

Run three scans using different extension configurations.

### Scan 1 — HTML Only

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -x html \
  -o ~/feroxbuster-lab/results/extensions-html.txt
```

### Scan 2 — HTML and Text

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -x html,txt \
  -o ~/feroxbuster-lab/results/extensions-html-txt.txt
```

### Scan 3 — Multiple Extensions

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -x html,txt,json,css,js \
  -o ~/feroxbuster-lab/results/extensions-all.txt
```

Inspect the saved results:

```bash
cat ~/feroxbuster-lab/results/extensions-html.txt
```

```bash
cat ~/feroxbuster-lab/results/extensions-html-txt.txt
```

```bash
cat ~/feroxbuster-lab/results/extensions-all.txt
```

Compare the results:

```bash
diff -u \
  ~/feroxbuster-lab/results/extensions-html.txt \
  ~/feroxbuster-lab/results/extensions-html-txt.txt
```

Then compare:

```bash
diff -u \
  ~/feroxbuster-lab/results/extensions-html-txt.txt \
  ~/feroxbuster-lab/results/extensions-all.txt
```

### Analysis

Record:

- Which extensions produced additional discoveries?
- Which files were found?
- Did the additional extensions produce useful results?
- Did the larger extension list increase the scan workload?

---

## 10. Choosing Extensions for Different Applications

Different applications may use different file types.

The following table provides examples of extensions you may encounter.

| Extension | Typical Usage |
|---|---|
| `html` | Web pages |
| `htm` | Alternative HTML page extension |
| `php` | PHP application files |
| `asp` | Classic ASP applications |
| `aspx` | ASP.NET Web Forms applications |
| `js` | JavaScript files |
| `css` | Stylesheets |
| `json` | Structured data and API responses |
| `xml` | XML documents |
| `txt` | Plain-text resources |
| `bak` | Backup-related files |
| `old` | Old or archived files |

These extensions are examples, not a universal checklist.

### Selecting Relevant Extensions

Consider the following questions:

1. What technology does the application appear to use?
2. Which file types are relevant to the assessment?
3. Are there signs of an API or static frontend?
4. Is the target likely to contain backup files?
5. Would additional extensions provide meaningful coverage?

Do not assume that every application uses every extension.

---

## 11. Understand Request Volume

The number of extension candidates affects the total workload.

Consider a simplified example:

```text
Wordlist entries: 100
Extensions: 5
```

The extension-based candidate combinations alone can produce approximately:

```text
100 × 5 = 500
```

This is a simplified estimate of extension-generated candidates, not a guarantee of the total HTTP request count.

Additional factors can affect the actual number of requests, including:

- Directory candidates.
- Recursive scans.
- Redirect handling.
- Duplicate candidates.
- Filtering behavior.
- Other scan configuration options.

### Practical Recommendation

Start with a focused extension list.

Expand it when the application structure or assessment findings justify additional file types.

---

## 12. Common Multiple Extension Mistakes

| Mistake | Explanation | Better Approach |
|---|---|---|
| Using only one extension | Other file types may remain undiscovered | Select relevant additional extensions |
| Adding leading dots | Extension values should not include leading dots | Use `html,txt,json` |
| Using unrelated extensions | Creates unnecessary candidate requests | Match extensions to the application |
| Forgetting the directory context | Files may be located under nested paths | Scan the correct directory |
| Assuming extensions discover unknown filenames | The base candidate still needs to be generated | Improve the wordlist |
| Combining too many options immediately | Makes results harder to analyze | Test configurations incrementally |
| Ignoring request volume | Larger combinations increase workload | Use focused extension lists |

---

## 13. Practical Tasks

Complete these exercises independently.

### Task 1 — HTML and Text Discovery

Run a scan using:

```bash
-x html,txt
```

Record the discovered resources.

### Task 2 — JSON Discovery

Scan:

```text
/api/
```

Use:

```bash
-x json
```

Find and verify `status.json`.

### Task 3 — Static Asset Discovery

Scan:

```text
/assets/
```

Use:

```bash
-x css,js
```

Identify the stylesheet and JavaScript file.

### Task 4 — Combine Five Extensions

Run:

```bash
-x html,txt,json,css,js
```

Compare the results with Task 1.

### Task 5 — Combine Extensions and Recursion

Run a scan with:

```bash
-x html,txt,json,css,js
-d 2
```

Identify resources discovered in nested directories.

### Task 6 — Design an Extension List

Imagine you are assessing an authorized ASP.NET web application.

Choose a relevant set of extensions and explain why each one belongs in your list.

Do not assume that every listed extension will exist on the target.

### Task 7 — Document Your Findings

Create a report containing:

- Target URL.
- Wordlist filename.
- Extensions tested.
- Discovered resources.
- Differences between extension configurations.
- Observations about request volume.

---

## 14. Knowledge Check

Answer these questions before continuing.

1. What does the `-x` option do?
2. How do you specify multiple extensions?
3. Should extension values include a leading dot?
4. Why might scanning the website root fail to discover files inside `/assets/`?
5. How can you combine multiple extensions with recursive enumeration?
6. Why does adding more extensions increase scan workload?
7. What is the difference between extension discovery and recursion?
8. Why should extension selection depend on the target application?
9. Does adding an extension guarantee that a file will be discovered?
10. How would you investigate a JSON file located inside a nested API directory?

---

## 15. Lab Completion Criteria

This lab is complete when:

- You understand multiple extension discovery.
- You have tested HTML and text files.
- You have discovered a JSON resource.
- You have discovered CSS and JavaScript assets.
- You have combined multiple extensions in one scan.
- You have combined extension discovery with recursion.
- You have compared different extension configurations.
- You understand how extension count affects request volume.

---

## 16. Next Lab

**Lab 10 — Advanced Target Enumeration**

You will combine the enumeration techniques learned so far and apply them to more complex target structures.

Topics include:

- Combining wordlists and extensions.
- Recursive target enumeration.
- Selecting appropriate scan configurations.
- Organizing discovery workflows.
- Analyzing findings from combined scans.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
