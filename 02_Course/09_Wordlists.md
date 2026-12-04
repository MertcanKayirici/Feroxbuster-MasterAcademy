
# Feroxbuster Master Academy

# Course 02 — Core Usage and Scanning Techniques

# Lesson 09 — Wordlists

## Course Information

| Field | Details |
|---|---|
| Course | Feroxbuster Master Academy |
| Course Number | 02 |
| Lesson | 09 |
| Difficulty | Beginner |
| Topic | Wordlists |
| Tool | Feroxbuster |
| Estimated Time | 35–45 minutes |

---

## 1. Introduction

Wordlists are one of the most important components of content discovery.

Feroxbuster uses wordlists to generate requests for potential directories and files on a web server.

For example, a wordlist might contain:

```text
admin
login
dashboard
uploads
config
backup
api
robots.txt
sitemap.xml
```

Feroxbuster takes these entries and tests whether the corresponding resources are accessible on the target.

If the target is:

```text
http://127.0.0.1:8000
```

Feroxbuster may generate requests such as:

```text
http://127.0.0.1:8000/admin
http://127.0.0.1:8000/login
http://127.0.0.1:8000/dashboard
http://127.0.0.1:8000/uploads
```

The objective is to discover resources that are not necessarily linked from the application's visible pages.

In this lesson, you will learn:

- What wordlists are.
- How wordlists work with Feroxbuster.
- The differences between common wordlist types.
- How to install and use SecLists.
- How to select an appropriate wordlist.
- How to create your own wordlists.
- How wordlist size affects scan performance.
- How to organize wordlists for practical assessments.

---

## 2. What Is a Wordlist?

A wordlist is a text file containing a collection of candidate values.

In web content discovery, these values usually represent:

- Directory names.
- File names.
- Application endpoints.
- Administrative paths.
- Configuration files.
- Backup file names.
- API resources.

A simple wordlist might look like this:

```text
admin
administrator
login
logout
dashboard
panel
config
backup
uploads
images
```

Each line represents a candidate path.

### 2.1 How Feroxbuster Uses Wordlists

Consider this command:

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt
```

The process can be simplified into these steps:

1. Feroxbuster reads entries from the wordlist.
2. It combines each entry with the target URL.
3. It sends HTTP requests.
4. It receives server responses.
5. It evaluates the responses.
6. It displays potential discoveries.

Conceptual example:

| Wordlist entry | Generated path |
|---|---|
| `admin` | `/admin` |
| `login` | `/login` |
| `dashboard` | `/dashboard` |
| `uploads` | `/uploads` |
| `config` | `/config` |

The server determines whether each requested resource exists and how it responds.

### 2.2 Wordlists Do Not Guarantee Discovery

A wordlist only tests the candidate values it contains.

If a web application uses an unusual directory name that is not included in the wordlist, Feroxbuster may never discover it through that particular scan.

For example:

```text
internal-control-center
```

If this path is missing from your wordlist, Feroxbuster will not test it unless another discovery mechanism identifies it.

**Key takeaway:** Wordlist quality and relevance directly influence discovery results.

---

## 3. Wordlist Structure and File Formats

Most wordlists used with Feroxbuster are plain-text files.

A typical wordlist contains one candidate per line.

Example:

```text
admin
login
api
uploads
backup
```

### 3.1 Inspecting a Wordlist

On Linux or WSL, you can use common terminal commands.

Display the contents:

```bash
cat wordlist.txt
```

Display the first 10 entries:

```bash
head -n 10 wordlist.txt
```

Display the last 10 entries:

```bash
tail -n 10 wordlist.txt
```

Count the number of lines:

```bash
wc -l wordlist.txt
```

Search for a specific entry:

```bash
grep -n "admin" wordlist.txt
```

Display line numbers:

```bash
nl -ba wordlist.txt
```

These commands help you understand the contents of a wordlist before using it.

### 3.2 Why Inspect Wordlists?

Before running a scan, you should know:

- What types of paths are included.
- Whether the list contains duplicates.
- Whether the entries are relevant to the application.
- Whether the file is empty or malformed.
- Whether the list is unnecessarily large.

A wordlist should be selected intentionally rather than used blindly.

---

## 4. Types of Wordlists

Different wordlists serve different purposes.

Choosing the correct type can improve discovery efficiency.

### 4.1 General-Purpose Wordlists

General-purpose wordlists contain common directory and file names.

Example entries:

```text
admin
login
images
uploads
css
js
backup
config
```

They are useful when you do not have much information about the target application.

Example command:

```bash
feroxbuster -u http://127.0.0.1:8000 -w common.txt
```

Typical use cases:

- Initial content discovery.
- Basic web application assessment.
- Discovering common directories.
- Identifying frequently used application paths.

### 4.2 Directory-Focused Wordlists

Directory-focused wordlists primarily contain directory names.

Example:

```text
admin
dashboard
uploads
images
assets
backup
private
storage
```

These are useful when your primary objective is discovering directory structures.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 -w directories.txt
```

### 4.3 File-Focused Wordlists

File-focused wordlists contain potential file names.

Example:

```text
index.php
login.php
config.php
robots.txt
sitemap.xml
readme.txt
backup.zip
```

They can help identify specific files that may not appear in directory-focused lists.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 -w files.txt
```

### 4.4 Technology-Specific Wordlists

Some wordlists are designed around particular technologies or application platforms.

Examples include:

| Technology | Possible file extensions |
|---|---|
| PHP | `.php`, `.phtml` |
| ASP.NET | `.aspx`, `.ashx`, `.asmx` |
| Java | `.jsp`, `.jspx` |
| Static websites | `.html`, `.htm` |

A technology-specific wordlist can be useful when the application stack is already known.

However, do not assume that a server uses a particular technology based only on its appearance.

### 4.5 Custom Wordlists

Custom wordlists are created for a specific application or testing objective.

They can contain:

- Application-specific terminology.
- Known directory names.
- Product or module names.
- Features identified during manual browsing.
- Paths discovered during previous authorized testing.

Example:

```text
employees
departments
inventory
reports
invoices
customers
```

A custom list can be more relevant than a large generic list when the application's structure is understood.

---

## 5. SecLists

SecLists is a widely used collection of wordlists for security testing.

It contains resources for several types of security assessments, including:

- Web content discovery.
- DNS enumeration.
- Password testing.
- Username discovery.
- Fuzzing.
- Various application testing scenarios.

Repository:

https://github.com/danielmiessler/SecLists

### 5.1 Why Use SecLists?

SecLists provides organized collections of candidate values.

Instead of creating every wordlist manually, you can select an existing list that matches your testing objective.

For Feroxbuster, one of the most relevant directories is:

```text
SecLists/Discovery/Web-Content/
```

This directory contains wordlists specifically intended for web content discovery.

### 5.2 Important Web Content Wordlists

Some commonly encountered files include:

| Wordlist | General purpose |
|---|---|
| `common.txt` | Common web paths |
| `raft-small-directories.txt` | Smaller directory-focused list |
| `raft-medium-directories.txt` | Medium-sized directory-focused list |
| `raft-large-directories.txt` | Larger directory-focused list |
| `raft-small-files.txt` | Smaller file-focused list |
| `raft-medium-files.txt` | Medium-sized file-focused list |
| `raft-large-files.txt` | Larger file-focused list |
| `directory-list-2.3-medium.txt` | Directory discovery |
| `directory-list-2.3-small.txt` | Smaller directory discovery |

The exact contents and entry counts depend on the version of the collection.

Always inspect the list before using it.

### 5.3 Installing SecLists on Kali Linux

On Kali Linux:

```bash
sudo apt update
sudo apt install seclists
```

After installation, a common location is:

```text
/usr/share/seclists/
```

Inspect the web content directory:

```bash
ls /usr/share/seclists/Discovery/Web-Content/
```

Find a specific wordlist:

```bash
find /usr/share/seclists/Discovery/Web-Content/ -name "common.txt"
```

### 5.4 Installing SecLists on Ubuntu or WSL

If the package is available in your configured repositories:

```bash
sudo apt update
sudo apt install seclists
```

If it is unavailable, you can clone the official repository:

```bash
git clone https://github.com/danielmiessler/SecLists.git
```

The repository will be downloaded into a directory named:

```text
SecLists/
```

You can inspect the web content wordlists:

```bash
ls SecLists/Discovery/Web-Content/
```

### 5.5 Verify the Wordlist Path

Before running Feroxbuster, verify that the selected file exists.

Example:

```bash
ls -l /usr/share/seclists/Discovery/Web-Content/common.txt
```

You can also inspect the file:

```bash
head -n 20 /usr/share/seclists/Discovery/Web-Content/common.txt
```

If the file does not exist at the specified location, Feroxbuster cannot use it.

---

## 6. Using Wordlists with Feroxbuster

The `-w` or `--wordlist` option specifies the wordlist.

Basic syntax:

```bash
feroxbuster -u <TARGET_URL> -w <WORDLIST_PATH>
```

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w /usr/share/seclists/Discovery/Web-Content/common.txt
```

Explanation:

| Argument | Purpose |
|---|---|
| `-u` | Specifies the target URL |
| `-w` | Specifies the wordlist path |
| `common.txt` | Candidate paths used during discovery |

### 6.1 Using a Relative Path

If your wordlist is in the current directory:

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt
```

### 6.2 Using an Absolute Path

You can specify the complete path:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w /home/user/wordlists/custom.txt
```

Absolute paths are useful when your wordlists are stored in a dedicated directory.

### 6.3 Checking the Selected Wordlist

You can verify the file before scanning:

```bash
test -f wordlist.txt && echo "Wordlist exists"
```

To check whether it is readable:

```bash
test -r wordlist.txt && echo "Wordlist is readable"
```

These checks help prevent basic file-path errors.

---

## 7. Wordlist Size and Scan Performance

Wordlist size has a direct impact on the number of candidate requests.

Consider these hypothetical wordlists:

| Wordlist | Entries |
|---|---:|
| Small | 500 |
| Medium | 10,000 |
| Large | 100,000 |
| Very large | 1,000,000 |

These numbers are illustrative, not fixed SecLists sizes.

### 7.1 Small Wordlists

Advantages:

- Faster initial scans.
- Lower request volume.
- Easier result analysis.
- Useful for common paths.

Disadvantages:

- May miss uncommon resources.
- Limited coverage.
- Less useful for deep application-specific discovery.

### 7.2 Medium Wordlists

Advantages:

- Broader coverage.
- Reasonable balance between scan time and discovery.
- Useful for many general-purpose assessments.

Disadvantages:

- More requests than small lists.
- May contain irrelevant entries.

### 7.3 Large Wordlists

Advantages:

- More candidate paths.
- Greater potential coverage.
- Useful during deeper assessments.

Disadvantages:

- Higher request volume.
- Longer scan duration.
- More output to analyze.
- Greater risk of unnecessary traffic.

### 7.4 Why Bigger Is Not Always Better

A large wordlist does not guarantee better results.

Imagine an application that only uses these paths:

```text
admin
login
dashboard
reports
```

A carefully selected small list may identify all four resources.

A much larger wordlist might generate thousands of additional requests without discovering anything useful.

**Best practice:** Start with a relevant, manageable wordlist. Increase coverage only when the assessment requires it.

---

## 8. Creating Custom Wordlists

You do not always need an existing wordlist.

Creating a custom list can be useful when you understand the application's structure.

### 8.1 Create a Wordlist

Create a directory for your personal wordlists:

```bash
mkdir -p ~/wordlists
```

Create a new file:

```bash
nano ~/wordlists/custom-web.txt
```

Add the following entries:

```text
admin
dashboard
login
logout
users
reports
settings
uploads
api
backup
```

Save the file.

### 8.2 Inspect Your Custom Wordlist

Display its contents:

```bash
cat ~/wordlists/custom-web.txt
```

Count the entries:

```bash
wc -l ~/wordlists/custom-web.txt
```

### 8.3 Use the Custom Wordlist

Run Feroxbuster against your authorized local application:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/wordlists/custom-web.txt
```

### 8.4 Build a Wordlist from Known Application Features

Suppose you are testing your own inventory management application.

You already know that it contains these modules:

```text
Products
Categories
Suppliers
Stock
Reports
Users
```

You can create a small candidate list based on those concepts:

```text
products
categories
suppliers
stock
reports
users
```

This is an example of using application knowledge to build a relevant wordlist.

The candidate names are hypotheses, not proof that the corresponding endpoints exist.

---

## 9. Cleaning and Optimizing Wordlists

A wordlist may contain duplicate entries, blank lines, or irrelevant values.

Cleaning it can improve organization and reduce unnecessary testing.

### 9.1 Remove Duplicate Lines

Use:

```bash
sort wordlist.txt | uniq
```

This sorts the entries and removes adjacent duplicates.

To save the result:

```bash
sort -u wordlist.txt -o cleaned-wordlist.txt
```

### 9.2 Remove Empty Lines

Use:

```bash
sed '/^[[:space:]]*$/d' wordlist.txt > cleaned-wordlist.txt
```

This removes blank or whitespace-only lines.

### 9.3 Count Unique Entries

Use:

```bash
sort -u wordlist.txt | wc -l
```

### 9.4 Compare Original and Cleaned Lists

Count the original entries:

```bash
wc -l wordlist.txt
```

Count the cleaned entries:

```bash
wc -l cleaned-wordlist.txt
```

This helps you understand how much duplication or empty content was present.

### 9.5 Preserve the Original

Do not overwrite an original third-party wordlist unless you intentionally want to modify it.

A better structure is:

```text
wordlists/
├── original/
│   └── common.txt
├── custom/
│   └── application-paths.txt
└── processed/
    └── common-cleaned.txt
```

This makes your wordlist collection easier to maintain.

---

## 10. Selecting the Right Wordlist

The best wordlist depends on the objective of the assessment.

Use the following decision process.

### 10.1 Initial Discovery

When you know very little about the application:

- Start with a general-purpose wordlist.
- Keep the initial scan manageable.
- Review the discovered paths.
- Use the results to guide further testing.

### 10.2 Directory Discovery

When you primarily want to identify directories:

- Choose a directory-focused wordlist.
- Consider the size of the target application.
- Review the results before expanding the scan.

### 10.3 File Discovery

When you are interested in files:

- Choose a file-focused wordlist.
- Consider the application's known technology.
- Use appropriate file extensions in a later lesson.

### 10.4 Application-Specific Discovery

When you understand the application:

- Create a custom wordlist.
- Include terminology relevant to its features.
- Use known module names as candidate paths.
- Avoid unrelated entries.

### 10.5 A Practical Selection Table

| Situation | Suggested approach |
|---|---|
| Unknown application | General-purpose wordlist |
| Directory-focused assessment | Directory wordlist |
| File-focused assessment | File wordlist |
| Known application stack | Technology-relevant candidates |
| Known application modules | Custom wordlist |
| Deeper authorized assessment | Larger, relevant wordlist |

These are starting points, not universal rules. The appropriate selection depends on the application's structure and the testing constraints.

---

## 11. Common Wordlist Mistakes

### Mistake 1: Using the Wrong File Path

Incorrect:

```bash
feroxbuster -u http://127.0.0.1:8000 -w /wrong/path/common.txt
```

The file does not exist at the specified location.

Correct:

```bash
ls /usr/share/seclists/Discovery/Web-Content/common.txt
```

Then use the verified path.

### Mistake 2: Assuming Every Wordlist Is Suitable

A password wordlist is not automatically appropriate for web content discovery.

Choose a list based on its actual contents and intended purpose.

### Mistake 3: Starting with an Extremely Large Wordlist

Large lists can generate unnecessary traffic and make results harder to analyze.

Start with a smaller relevant list.

### Mistake 4: Ignoring Duplicate Entries

Duplicates can cause repeated candidate requests and unnecessary work.

Clean custom wordlists when appropriate.

### Mistake 5: Ignoring Technology Differences

An application built with ASP.NET may use different file extensions and naming conventions from a PHP application.

Consider the known technology when selecting candidate paths.

### Mistake 6: Treating Wordlist Entries as Confirmed Resources

A wordlist entry is only a candidate.

For example:

```text
admin
```

does not prove that an `/admin` endpoint exists.

Only the server's response provides evidence about the requested path.

---

## 12. Practical Exercises

All exercises must be performed against your own local application or an explicitly authorized lab.

### Exercise 1 — Inspect a Wordlist

Find an installed wordlist.

For example:

```bash
ls /usr/share/seclists/Discovery/Web-Content/
```

Then inspect a selected file:

```bash
head -n 20 /usr/share/seclists/Discovery/Web-Content/common.txt
```

Answer:

1. What is a wordlist?
2. What does each line represent?
3. Why should you inspect a wordlist before using it?

### Exercise 2 — Count Entries

Use:

```bash
wc -l /usr/share/seclists/Discovery/Web-Content/common.txt
```

Answer:

1. What does `wc -l` do?
2. Why is the entry count relevant?
3. Does a larger entry count automatically mean better results?

### Exercise 3 — Run a Small Wordlist

Create:

```text
small.txt
```

Add:

```text
admin
login
dashboard
uploads
api
```

Run:

```bash
feroxbuster -u http://127.0.0.1:8000 -w small.txt
```

Answer:

1. How many candidate entries are in the list?
2. Which paths were discovered?
3. Did every candidate return the same HTTP status code?

### Exercise 4 — Create a Custom Wordlist

Imagine you are testing your own inventory management application.

Create a wordlist containing:

```text
products
categories
suppliers
reports
users
settings
```

Save it as:

```text
inventory-wordlist.txt
```

Use it with Feroxbuster against your local lab.

Answer:

1. Why is this list more relevant to an inventory application than an unrelated generic list?
2. What other application-specific names could you add?
3. How would you decide whether to expand the list?

### Exercise 5 — Clean a Wordlist

Create a file containing duplicates and blank lines:

```text
admin

login
admin
dashboard

api
login
```

Clean it with:

```bash
sort -u wordlist.txt -o cleaned-wordlist.txt
```

Inspect the result:

```bash
cat cleaned-wordlist.txt
```

Answer:

1. Which entries were duplicated?
2. What does `sort -u` do?
3. Why should you preserve the original wordlist?

---

## 13. Knowledge Check

Answer the following questions without looking at the previous sections.

**1. What is a wordlist?**

- A) A list of HTTP response codes.
- B) A collection of candidate values.
- C) A network interface configuration.
- D) A Feroxbuster output file.

**2. Which option specifies a wordlist in Feroxbuster?**

- A) `-u`
- B) `-t`
- C) `-w`
- D) `-o`

**3. What is SecLists?**

- A) A web server.
- B) A collection of security testing wordlists.
- C) A Linux package manager.
- D) A directory scanning protocol.

**4. Which directory contains SecLists web content wordlists?**

- A) `Discovery/Web-Content/`
- B) `Discovery/Passwords/`
- C) `Documentation/`
- D) `Tools/Network/`

**5. Why might a smaller wordlist be preferable?**

- A) It always finds more resources.
- B) It eliminates the need for HTTP requests.
- C) It can reduce unnecessary requests and make results easier to analyze.
- D) It disables recursion automatically.

**6. Which command counts the number of lines in a wordlist?**

- A) `grep -n`
- B) `wc -l`
- C) `head -n`
- D) `cat -n`

**7. What does `sort -u` do?**

- A) Removes duplicate entries while sorting.
- B) Deletes all directories.
- C) Starts a Feroxbuster scan.
- D) Converts a file into JSON.

**8. What is the primary advantage of a custom wordlist?**

- A) It automatically bypasses authentication.
- B) It guarantees successful discovery.
- C) It can contain candidates relevant to a specific application.
- D) It prevents the server from logging requests.

---

## 14. Best Practices

1. Select wordlists according to the testing objective.
2. Start with a manageable list before increasing coverage.
3. Inspect wordlist contents before running a scan.
4. Verify file paths and read permissions.
5. Prefer relevant candidates over unnecessarily large collections.
6. Use custom wordlists when you understand the application's structure.
7. Remove duplicates from custom lists when appropriate.
8. Preserve original third-party wordlists.
9. Organize wordlists by purpose and source.
10. Record which wordlist was used during an assessment.
11. Consider the target's technology when selecting candidate paths.
12. Respect authorized scope and request-rate restrictions.

---

## 15. Lesson Summary

In this lesson, you learned:

- What wordlists are.
- How Feroxbuster uses candidate paths.
- How to inspect text-based wordlists.
- The differences between general-purpose, directory-focused, file-focused, technology-specific, and custom wordlists.
- What SecLists is and how to install it.
- How to use the `-w` argument.
- How wordlist size affects scan performance.
- How to create and clean custom wordlists.
- How to select an appropriate wordlist for an assessment.
- Common wordlist mistakes and best practices.

### Essential Commands

**Use a wordlist:**

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt
```

**Inspect the first entries:**

```bash
head -n 20 wordlist.txt
```

**Count entries:**

```bash
wc -l wordlist.txt
```

**Find a specific entry:**

```bash
grep -n "admin" wordlist.txt
```

**Remove duplicate entries:**

```bash
sort -u wordlist.txt -o cleaned-wordlist.txt
```

**Install SecLists on supported Kali/Ubuntu repositories:**

```bash
sudo apt update
sudo apt install seclists
```

**Inspect SecLists web content wordlists:**

```bash
ls /usr/share/seclists/Discovery/Web-Content/
```

---

## 16. Next Lesson

**Lesson 10 — Recursive Scanning**

In the next lesson, you will learn:

- What recursive scanning means.
- How Feroxbuster discovers nested directories.
- How discovered directories become new scan locations.
- How recursion affects request volume.
- How to understand recursive scan output.
- When recursive scanning is useful.
- When recursion should be limited or disabled.

**End of Lesson 09**

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
