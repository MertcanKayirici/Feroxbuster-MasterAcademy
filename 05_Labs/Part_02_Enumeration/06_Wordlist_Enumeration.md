
# Lab 06 — Wordlist Enumeration

## 1. Lab Overview

Wordlists are one of the most important components of content discovery.

Feroxbuster uses wordlists to generate candidate paths and send HTTP requests to the target web server.

The quality and structure of a wordlist directly affect discovery coverage.

In this lab, you will learn how to:

- Understand how wordlists work.
- Create custom wordlists.
- Use different wordlists with Feroxbuster.
- Compare small and large wordlists.
- Understand wordlist coverage and limitations.
- Organize candidate paths for more effective enumeration.

### Learning Objectives

By the end of this lab, you should be able to:

- Explain the role of a wordlist in Feroxbuster.
- Create and inspect custom wordlists.
- Select suitable wordlists for different targets.
- Use wordlists containing directory and file candidates.
- Identify limitations caused by incomplete wordlists.
- Save and compare enumeration results.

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

Verify connectivity:

```bash
curl -I "$TARGET"
```

The lab target is:

```text
http://127.0.0.1:8000
```

Use only this local environment for the exercises.

---

## 3. Understanding Wordlists

A wordlist is a text file containing candidate names or paths.

Feroxbuster reads entries from the wordlist and uses them to construct requests.

For example, consider this wordlist:

```text
admin
backup
config
dashboard
docs
images
uploads
```

When used against the target, Feroxbuster tests candidate paths such as:

```text
/admin
/backup
/config
/dashboard
/docs
/images
/uploads
```

The server responds to these requests with HTTP status codes and response data.

Feroxbuster analyzes the responses and displays the findings according to its filtering and reporting configuration.

### Important Concept

Feroxbuster does not automatically know which directories exist.

It tests the candidates provided by the wordlist and discovers resources that produce relevant responses.

If a path is not represented in the wordlist or generated through another discovery mechanism, it may remain undiscovered.

---

## 4. Create a Custom Wordlist

Create a dedicated directory for wordlist exercises:

```bash
mkdir -p ~/feroxbuster-lab/wordlists
```

Create a custom wordlist:

```bash
cat > ~/feroxbuster-lab/wordlists/directories.txt << 'EOF'
admin
assets
backup
docs
internal
uploads
api
config
dashboard
images
EOF
```

Inspect the file:

```bash
cat ~/feroxbuster-lab/wordlists/directories.txt
```

Count its entries:

```bash
wc -l ~/feroxbuster-lab/wordlists/directories.txt
```

Display the first five entries:

```bash
head -n 5 ~/feroxbuster-lab/wordlists/directories.txt
```

Display the last five entries:

```bash
tail -n 5 ~/feroxbuster-lab/wordlists/directories.txt
```

You now have a small custom wordlist containing directory candidates.

---

## 5. Run Enumeration with Your Custom Wordlist

Execute:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/directories.txt
```

Observe the results.

Compare the discovered paths with the directory structure of the local website.

Expected directory candidates include:

```text
/admin
/assets
/backup
/docs
/internal
/uploads
/api
```

Not every candidate is expected to produce a successful response.

For example, `config` and `images` are included in the wordlist but may not exist in the lab.

### Verify a Discovered Directory

Use:

```bash
curl -I "$TARGET/docs/"
```

You can also inspect the directory response:

```bash
curl -i "$TARGET/docs/"
```

Compare the manual response with Feroxbuster's findings.

---

## 6. Build a More Comprehensive Wordlist

A larger wordlist can contain more candidate paths.

Create another wordlist:

```bash
cat > ~/feroxbuster-lab/wordlists/extended-directories.txt << 'EOF'
admin
administrator
assets
api
backup
backups
config
configuration
dashboard
data
docs
documentation
files
images
internal
logs
media
private
public
reports
static
storage
test
tmp
uploads
users
EOF
```

Inspect the number of entries:

```bash
wc -l ~/feroxbuster-lab/wordlists/extended-directories.txt
```

Run the scan:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/extended-directories.txt
```

Compare the results with the previous scan.

### Observation

A larger wordlist can improve the number of tested candidates, but it also increases the number of requests.

A larger wordlist does not guarantee better results.

The effectiveness of a wordlist depends on whether its entries match the naming conventions and structure of the target application.

---

## 7. Use a Wordlist Containing File Candidates

Directory discovery and file discovery often require different candidate names.

Create a file-oriented wordlist:

```bash
cat > ~/feroxbuster-lab/wordlists/files.txt << 'EOF'
index
about
contact
dashboard
getting-started
old-site
sample
status
quarterly
EOF
```

Run Feroxbuster with HTML extensions:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/files.txt \
  -x html
```

Now test multiple extensions:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/files.txt \
  -x html,txt,json
```

The extension option adds the specified extensions to candidate entries.

For example:

```text
about.html
about.txt
about.json
status.html
status.txt
status.json
```

Remember that files inside nested directories require the correct path context or an enumeration process that discovers those directories.

---

## 8. Use Wordlists with Nested Paths

A wordlist can contain path components rather than only individual directory names.

For example:

```text
docs
docs/api
docs/getting-started
admin
admin/dashboard
internal/reports
internal/reports/quarterly
```

Create a nested-path wordlist:

```bash
cat > ~/feroxbuster-lab/wordlists/nested-paths.txt << 'EOF'
docs
docs/api
docs/getting-started
admin
admin/dashboard
internal
internal/reports
internal/reports/quarterly
assets
assets/style
assets/app
api
api/status
EOF
```

Run the scan:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/nested-paths.txt \
  -x html,json,css,js
```

### Why Use Nested Paths?

Some resources are located several levels below the website root.

For example:

```text
/internal/reports/quarterly.html
```

A wordlist containing only:

```text
internal
reports
quarterly
```

does not directly represent the complete nested path.

The candidate:

```text
internal/reports/quarterly
```

provides a more specific path for testing.

Another approach is to discover parent directories and use recursive enumeration. You will explore recursion in the next lab.

---

## 9. Compare Wordlist Strategies

Different wordlists serve different purposes.

| Wordlist Type | Typical Entries | Main Purpose |
|---|---|---|
| Small custom list | Common directory names | Basic discovery |
| Extended directory list | More directory candidates | Broader directory enumeration |
| File-oriented list | Page and file names | File discovery |
| Extension-oriented list | Base names combined with extensions | Extension-based discovery |
| Nested-path list | Paths containing multiple segments | Targeting known path structures |

### Choosing the Right Wordlist

Before selecting a wordlist, consider:

1. What type of application are you testing?
2. Are you looking for directories or files?
3. Do you know anything about the application's structure?
4. Are there likely technology-specific paths?
5. How much request traffic is appropriate for the assessment?

A focused wordlist can be more useful than a very large generic list.

---

## 10. Save and Compare Enumeration Results

Create a results directory:

```bash
mkdir -p ~/feroxbuster-lab/results
```

Run the small wordlist scan:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/directories.txt \
  -o ~/feroxbuster-lab/results/small-wordlist.txt
```

Run the extended wordlist scan:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/extended-directories.txt \
  -o ~/feroxbuster-lab/results/extended-wordlist.txt
```

Compare the output files:

```bash
diff -u \
  ~/feroxbuster-lab/results/small-wordlist.txt \
  ~/feroxbuster-lab/results/extended-wordlist.txt
```

Inspect the saved results individually:

```bash
cat ~/feroxbuster-lab/results/small-wordlist.txt
```

```bash
cat ~/feroxbuster-lab/results/extended-wordlist.txt
```

### Analysis Questions

- Which scan tested more candidates?
- Did the extended wordlist discover additional resources?
- Were there candidates that returned no useful results?
- Did the larger wordlist provide meaningful additional coverage?

---

## 11. Common Wordlist Mistakes

| Mistake | Explanation | Better Approach |
|---|---|---|
| Using an unrelated wordlist | Candidate names may not match the application | Select a relevant wordlist |
| Using only a very small list | Many possible paths are never tested | Expand the list when justified |
| Using an unnecessarily large list | More requests and longer scans | Start with focused candidates |
| Ignoring nested paths | Deep resources may not be represented | Use nested candidates or recursion |
| Mixing directory and file candidates without a plan | Results can become harder to interpret | Organize wordlists by purpose |
| Assuming every candidate exists | Wordlists contain guesses, not confirmed paths | Verify responses |
| Reusing outdated wordlists | Important application-specific names may be missing | Maintain and review custom lists |

---

## 12. Practical Tasks

Complete these exercises independently.

### Task 1 — Create a Directory Wordlist

Create a wordlist containing at least 15 directory candidates.

Save it as:

```text
~/feroxbuster-lab/wordlists/my-directories.txt
```

Run a scan using your wordlist.

Record the discovered directories.

### Task 2 — Create a File Wordlist

Create a wordlist containing at least 10 file candidates.

Save it as:

```text
~/feroxbuster-lab/wordlists/my-files.txt
```

Run the scan with:

```bash
-x html,txt,json
```

Record the discovered files.

### Task 3 — Compare Wordlist Sizes

Run two scans:

- One with a small wordlist.
- One with an extended wordlist.

Compare the output and explain the differences.

### Task 4 — Discover Nested Resources

Create a wordlist containing:

```text
docs/api
admin/dashboard
internal/reports/quarterly
```

Use it to test nested paths.

Verify the results manually.

### Task 5 — Build a Target-Specific Wordlist

Create a wordlist specifically for the provided local website.

Include:

- Directory names.
- Documentation-related names.
- Administrative names.
- API-related names.
- File candidates.

Explain why your candidates are relevant to this target.

### Task 6 — Document Your Findings

Create a short report containing:

- Wordlist filename.
- Number of entries.
- Feroxbuster command.
- Discovered resources.
- Interesting response codes.
- Observations.

---

## 13. Knowledge Check

Answer these questions before continuing.

1. What is a wordlist?
2. How does Feroxbuster use wordlist entries?
3. Why does wordlist quality matter?
4. What is the difference between a directory-oriented and file-oriented wordlist?
5. Why might a large wordlist produce more requests without significantly improving discovery?
6. What is a nested path?
7. How can you compare the results of two wordlists?
8. Why should wordlists be selected according to the target application?
9. Does a wordlist guarantee that every resource will be discovered?
10. What are the advantages of maintaining custom wordlists?

---

## 14. Lab Completion Criteria

This lab is complete when:

- You understand how Feroxbuster uses wordlists.
- You have created a custom directory wordlist.
- You have created a file-oriented wordlist.
- You have tested a larger wordlist.
- You have tested nested path candidates.
- You have compared scan results.
- You have documented your findings.

---

## 15. Next Lab

**Lab 07 — Recursive Enumeration**

You will learn how Feroxbuster discovers resources inside directories it has already identified.

Topics include:

- Understanding recursive enumeration.
- Enabling and disabling recursion.
- Following discovered directories.
- Understanding recursive scan behavior.
- Comparing recursive and non-recursive results.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
