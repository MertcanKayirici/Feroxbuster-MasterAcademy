
# Feroxbuster Master Academy

# Course 07 — Basic Usage

## Course Information

| Field | Description |
|---|---|
| Course | Feroxbuster Master Academy |
| Module | Core Usage |
| Lesson | 07 |
| Topic | Basic Usage |
| Difficulty | Beginner |
| Estimated Time | 40–50 minutes |
| Prerequisites | Lessons 01–06 |

---

## Table of Contents

1. Introduction
2. Understanding the Command Structure
3. The Target URL Option (`-u`)
4. The Wordlist Option (`-w`)
5. Your First Feroxbuster Scan
6. Understanding Scan Output
7. Understanding Basic Command-Line Arguments
8. Combining Basic Options
9. Controlling Scan Recursion
10. Saving Scan Results
11. Practical Examples
12. Common Mistakes
13. Best Practices
14. Practical Exercises
15. Knowledge Check
16. Summary
17. Next Lesson

---

## 1. Introduction

After installing Feroxbuster, the next step is learning how to use it.

Feroxbuster is a command-line web content discovery tool that searches for resources by requesting candidate paths.

It uses wordlists to generate potential resource names and sends HTTP requests to the target.

For example, a wordlist might contain:

```text
admin
login
dashboard
backup
uploads
robots.txt
```

Feroxbuster tests these entries against the target application.

If the target is:

```text
http://127.0.0.1:8080
```

Potential requests include:

```text
http://127.0.0.1:8080/admin
http://127.0.0.1:8080/login
http://127.0.0.1:8080/dashboard
http://127.0.0.1:8080/backup
http://127.0.0.1:8080/uploads
http://127.0.0.1:8080/robots.txt
```

### Learning Objectives

By the end of this lesson, you will be able to:

- Understand the basic Feroxbuster command structure.
- Specify a target URL.
- Select a wordlist.
- Execute your first scan.
- Read and interpret scan output.
- Use basic command-line options.
- Control recursive scanning.
- Save scan results to a file.
- Combine multiple options in one command.

---

## 2. Understanding the Command Structure

A basic Feroxbuster command follows this structure:

```bash
feroxbuster [OPTIONS]
```

The most common starting command is:

```bash
feroxbuster -u TARGET -w WORDLIST
```

The components are:

| Component | Description |
|---|---|
| `feroxbuster` | Executes the tool |
| `-u` | Specifies the target URL |
| `TARGET` | The web application being tested |
| `-w` | Specifies the wordlist |
| `WORDLIST` | Contains candidate paths |

### Basic Command Example

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt
```

This command tells Feroxbuster to:

1. Start a scan.
2. Connect to `http://127.0.0.1:8080`.
3. Read candidate paths from `wordlist.txt`.
4. Send requests for those candidates.
5. Analyze the responses.
6. Display relevant results.

### Short and Long Options

Many Feroxbuster options have both short and long forms.

For example:

| Short Option | Long Option | Purpose |
|---|---|---|
| `-u` | `--url` | Target URL |
| `-w` | `--wordlist` | Wordlist |
| `-t` | `--threads` | Concurrent threads |
| `-d` | `--depth` | Recursion depth |
| `-n` | `--no-recursion` | Disable recursion |
| `-o` | `--output` | Output file |
| `-q` | `--quiet` | Hide banner and progress bars |
| `-h` | `--help` | Display help |
| `-V` | `--version` | Display version |

Short options are convenient for quick commands.

Long options can make scripts and complex commands easier to understand.

---

## 3. The Target URL Option (`-u`)

The `-u` option specifies the target URL.

It is one of the most important options in Feroxbuster.

### Syntax

```bash
feroxbuster -u TARGET_URL
```

The long form is:

```bash
feroxbuster --url TARGET_URL
```

### Example 1 — Localhost

```bash
feroxbuster -u http://127.0.0.1:8080
```

### Example 2 — Local Domain

```bash
feroxbuster -u http://example.local
```

### Example 3 — HTTPS

```bash
feroxbuster -u https://example.local
```

### Example 4 — Custom Port

```bash
feroxbuster -u http://127.0.0.1:9000
```

### Example 5 — Application Base Path

```bash
feroxbuster -u http://127.0.0.1:8080/application
```

This targets an application path rather than only the root of the web server.

### Important Considerations

Before starting a scan:

1. Confirm that the target is reachable.
2. Verify the correct protocol.
3. Check the hostname.
4. Confirm the service port.
5. Verify the application base path.
6. Make sure you have authorization to test the target.

### Test the Target Before Scanning

You can use cURL:

```bash
curl -I http://127.0.0.1:8080
```

This sends a request and displays the response headers.

You can also test connectivity using:

```bash
curl -v http://127.0.0.1:8080
```

The verbose output provides additional information about the connection and HTTP exchange.

---

## 4. The Wordlist Option (`-w`)

A wordlist is a text file containing candidate paths that Feroxbuster will test.

The `-w` option specifies which wordlist to use.

### Syntax

```bash
feroxbuster -u TARGET -w WORDLIST
```

Long form:

```bash
feroxbuster -u TARGET --wordlist WORDLIST
```

### Example

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt
```

Feroxbuster reads entries from the file and uses them as path candidates.

### Example Wordlist

Create a file named:

```text
wordlist.txt
```

Add the following entries:

```text
admin
login
dashboard
uploads
images
assets
backup
robots.txt
sitemap.xml
```

Each line represents a candidate path.

### Creating a Wordlist on Linux

Use a text editor:

```bash
nano wordlist.txt
```

Add the entries and save the file.

Alternatively, create it directly:

```bash
cat > wordlist.txt << 'EOF'
admin
login
dashboard
uploads
images
assets
backup
robots.txt
sitemap.xml
EOF
```

### Inspect the Wordlist

Display its contents:

```bash
cat wordlist.txt
```

Count the lines:

```bash
wc -l wordlist.txt
```

Display the first five entries:

```bash
head -n 5 wordlist.txt
```

### Wordlist Paths

You can provide an absolute path:

```bash
feroxbuster -u http://127.0.0.1:8080 -w /home/user/wordlists/common.txt
```

Or a relative path:

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt
```

The relative path is interpreted from the current working directory.

### Multiple Wordlists

Feroxbuster supports multiple wordlists.

Example:

```bash
feroxbuster -u http://127.0.0.1:8080 -w common.txt -w custom.txt
```

You can also provide comma-separated paths:

```bash
feroxbuster -u http://127.0.0.1:8080 -w common.txt,custom.txt
```

Entries from the supplied sources are merged and deduplicated.

---

## 5. Your First Feroxbuster Scan

Now combine the target URL and wordlist options.

For this exercise, use a local web application that you own or have permission to test.

### Step 1 — Prepare a Local Target

Make sure a web server is running locally.

For example, Python can start a simple HTTP server:

```bash
mkdir -p ~/ferox-lab
cd ~/ferox-lab

mkdir admin assets uploads
touch index.html
touch admin/login.html
touch assets/style.css
touch robots.txt

python3 -m http.server 8080
```

This starts a simple local HTTP server on port 8080.

Keep this terminal running.

### Step 2 — Create a Wordlist

Open a second terminal.

Create a working directory:

```bash
mkdir -p ~/ferox-practice
cd ~/ferox-practice
```

Create a wordlist:

```bash
cat > wordlist.txt << 'EOF'
admin
assets
uploads
login
dashboard
robots.txt
missing
EOF
```

### Step 3 — Execute Your First Scan

Run:

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt
```

Feroxbuster will test the candidate paths against your local server.

### Step 4 — Observe the Results

Depending on the server and Feroxbuster configuration, you may see results similar to:

```text
200      GET      ...  http://127.0.0.1:8080/
200      GET      ...  http://127.0.0.1:8080/robots.txt
301      GET      ...  http://127.0.0.1:8080/admin
301      GET      ...  http://127.0.0.1:8080/assets
301      GET      ...  http://127.0.0.1:8080/uploads
```

The exact output can differ depending on the Feroxbuster version, server behavior, and scan configuration.

### Step 5 — Analyze the Results

Ask yourself:

- Which paths were discovered?
- Which responses were successful?
- Which paths redirected?
- Which wordlist entries produced no useful result?
- Did the server behave differently for nonexistent paths?

### Important Note About Recursion

Feroxbuster performs recursive discovery by default.

If it discovers a directory-like path, it may start another scan beneath that location.

For example:

```text
/admin
```

May lead to additional requests such as:

```text
/admin/login
/admin/dashboard
/admin/config
```

The actual results depend on the target and wordlist.

Recursion will be covered in greater detail in Course 10.

---

## 6. Understanding Scan Output

Reading scan output is just as important as executing the command.

A simplified result may look like this:

```text
200      GET      10l      20w      350c  http://127.0.0.1:8080/robots.txt
301      GET       0l       0w        0c  http://127.0.0.1:8080/admin
403      GET       5l      12w      120c  http://127.0.0.1:8080/backup
```

The exact formatting can vary between releases.

### Common Output Fields

| Field | Description |
|---|---|
| Status | HTTP response status |
| Method | HTTP method used |
| Lines | Number of response lines |
| Words | Number of response words |
| Size | Response size in bytes |
| URL | Requested resource |

### Status

Example:

```text
200
```

Indicates that the server returned a successful response.

### Method

Example:

```text
GET
```

Indicates the HTTP method used for the request.

GET is the default method for ordinary Feroxbuster content discovery.

### Lines

Example:

```text
10l
```

Indicates the number of lines in the response body.

### Words

Example:

```text
20w
```

Indicates the number of words in the response body.

### Size

Example:

```text
350c
```

Indicates the response size in bytes.

### URL

Example:

```text
http://127.0.0.1:8080/robots.txt
```

Identifies the requested resource.

### Why These Fields Matter

Imagine these results:

```text
200  10l  20w  350c  /admin
200  10l  20w  350c  /random
```

Both paths return the same status, line count, word count, and response size.

This may indicate that the application returns a generic response for nonexistent paths.

Do not assume that every result is a genuine discovery.

Compare response behavior and investigate possible false positives.

---

## 7. Understanding Basic Command-Line Arguments

Feroxbuster provides many command-line options.

This lesson focuses on the basic options needed to start using the tool.

### 7.1 Help (`-h` / `--help`)

Displays the available options.

```bash
feroxbuster --help
```

Short form:

```bash
feroxbuster -h
```

Use this when you need to check available arguments.

### 7.2 Version (`-V` / `--version`)

Displays the installed version.

```bash
feroxbuster --version
```

Short form:

```bash
feroxbuster -V
```

### 7.3 Threads (`-t` / `--threads`)

Controls the number of concurrent threads.

Example:

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -t 20
```

This configures 20 concurrent threads.

The documented default is 50.

Higher thread counts can increase request pressure.

More threads do not always mean faster or better scans.

### 7.4 No Recursion (`-n` / `--no-recursion`)

Disables recursive scanning.

Example:

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -n
```

This scans the initial target without recursively scanning discovered paths.

### 7.5 Depth (`-d` / `--depth`)

Controls maximum recursion depth.

Example:

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -d 2
```

This limits recursion to a maximum depth of two.

The documented default depth is 4.

A depth of 0 represents unlimited recursion.

Use unlimited recursion carefully because it can significantly increase the number of requests.

### 7.6 Output (`-o` / `--output`)

Writes results to a file.

Example:

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -o results.txt
```

This is useful for:

- Reviewing results later.
- Maintaining scan records.
- Comparing multiple scans.
- Documenting authorized security assessments.

### 7.7 Quiet (`-q` / `--quiet`)

Hides the banner and progress bars.

Example:

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -q
```

Useful when you want less terminal output.

### 7.8 Silent (`--silent`)

Displays only discovered URLs, or JSON output when JSON mode is enabled, and disables normal logging.

Example:

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt --silent
```

This is useful when piping discovered URLs into other command-line tools.

### Important Difference: Quiet vs. Silent

| Option | Behavior |
|---|---|
| `-q` / `--quiet` | Hides the banner and progress bars |
| `--silent` | Restricts output to URLs or configured JSON output and disables logging |

They are not interchangeable.

---

## 8. Combining Basic Options

Real-world commands often combine multiple options.

### Example 1 — Target and Wordlist

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt
```

### Example 2 — Target, Wordlist, and Threads

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -t 20
```

### Example 3 — Disable Recursion

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -n
```

### Example 4 — Limit Recursion Depth

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -d 2
```

### Example 5 — Save Results

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -o results.txt
```

### Example 6 — Combine Several Options

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 20 \
  -d 2 \
  -o results.txt
```

This command:

1. Targets the local web server.
2. Uses `wordlist.txt`.
3. Uses 20 concurrent threads.
4. Limits recursion depth to 2.
5. Saves results to `results.txt`.

### Why Use Multiline Commands?

Multiline commands improve readability.

They are especially useful when commands contain many options.

The backslash (`\`) tells Bash that the command continues on the next line.

---

## 9. Controlling Scan Recursion

Recursion is one of Feroxbuster's most important features.

When Feroxbuster discovers a directory or endpoint, it can continue searching beneath that location.

### Example

Suppose the target contains:

```text
/
├── admin/
│   ├── login.html
│   └── settings/
├── assets/
└── uploads/
```

A recursive scan may discover nested resources.

### Disable Recursion

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -n
```

### Limit Recursion Depth

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -d 2
```

### Default Behavior

The documented default recursion depth is 4.

A depth of 0 means unlimited recursion.

### When Should You Disable Recursion?

Use `-n` when:

- You want to test only the initial target.
- You need a simple baseline scan.
- You want to reduce request volume.
- You are troubleshooting scan behavior.

### When Should You Limit Recursion?

Use `-d` when:

- You want to explore nested paths.
- You need predictable scan boundaries.
- The target contains many directories.
- You want to limit scan duration and request volume.

Recursion strategies will be explored in detail in later lessons.

---

## 10. Saving Scan Results

Saving results is important for documenting security assessments.

Use the `-o` option.

### Basic Example

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -o results.txt
```

The results are written to:

```text
results.txt
```

### Check the Output File

```bash
ls -lh results.txt
```

Display the contents:

```bash
cat results.txt
```

Read the first lines:

```bash
head results.txt
```

Search for a specific status code or path:

```bash
grep "admin" results.txt
```

### JSON Output

Feroxbuster also supports JSON output.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --json \
  -o results.json
```

JSON output is useful for:

- Automated processing.
- Integration with scripts.
- Structured reporting.
- Data analysis.

The `--json` option changes the output format. The output file should be interpreted according to that format rather than treated as ordinary plain text.

---

## 11. Practical Examples

Use only systems that you own or have explicit authorization to test.

### Example 1 — Basic Local Scan

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt
```

Objective:

- Execute a basic scan.
- Observe discovered paths.
- Identify response codes.

### Example 2 — Scan with a Smaller Thread Count

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -t 10
```

Objective:

- Reduce concurrent requests.
- Observe how the scan behaves with fewer threads.

### Example 3 — Scan Without Recursion

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -n
```

Objective:

- Compare a non-recursive scan with the default recursive behavior.

### Example 4 — Scan with Limited Recursion

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -d 2
```

Objective:

- Observe how recursion depth affects discovered resources.

### Example 5 — Save Results

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -o scan-results.txt
```

Objective:

- Save the output.
- Inspect the file.
- Identify useful findings.

### Example 6 — Quiet Scan

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -q
```

Objective:

- Reduce terminal noise.
- Observe the difference between normal and quiet output.

### Example 7 — JSON Results

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --json \
  -o scan-results.json
```

Objective:

- Generate structured results.
- Inspect the JSON file.

---

## 12. Common Mistakes

### Mistake 1 — Forgetting the Target URL

Incorrect:

```bash
feroxbuster -w wordlist.txt
```

Correct:

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt
```

The target URL is required unless another supported input method is used.

### Mistake 2 — Using an Incorrect Wordlist Path

Incorrect:

```bash
feroxbuster -u http://127.0.0.1:8080 -w missing.txt
```

If the file does not exist, the scan cannot use it.

Check:

```bash
ls -l missing.txt
```

### Mistake 3 — Confusing Relative and Absolute Paths

Relative:

```bash
-w wordlist.txt
```

Absolute:

```bash
-w /home/user/wordlists/wordlist.txt
```

Make sure you understand the current working directory.

### Mistake 4 — Using Too Many Threads

An excessively high thread count can:

- Increase server load.
- Trigger rate limiting.
- Cause connection failures.
- Make results less reliable.

Start with a moderate value.

### Mistake 5 — Ignoring Recursion

Feroxbuster uses recursive discovery by default.

If you expect only a single-level scan, use:

```bash
-n
```

### Mistake 6 — Assuming Every Result Is Valid

A discovered response may be:

- A generic error page.
- A soft 404.
- A redirect.
- A default application response.

Investigate before reporting a finding.

### Mistake 7 — Forgetting to Save Important Results

If you need to document your work, use:

```bash
-o results.txt
```

### Mistake 8 — Copying Commands Without Checking the Version

Options may change between releases.

Check:

```bash
feroxbuster --version
feroxbuster --help
```

Use the installed version's help output as the final reference.

---

## 13. Best Practices

When starting with Feroxbuster:

1. Verify the target before scanning.
2. Start with a small and understandable wordlist.
3. Use a moderate thread count.
4. Understand the default recursion behavior.
5. Use `-n` for non-recursive scans.
6. Use `-d` to control recursion depth.
7. Save important results with `-o`.
8. Compare normal and quiet output.
9. Use JSON when structured processing is needed.
10. Inspect response codes and response sizes.
11. Verify potentially interesting paths manually.
12. Keep a record of the command and configuration used.
13. Respect target authorization and scan boundaries.

### Recommended Beginner Command

For an authorized local target:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 10 \
  -d 2 \
  -o results.txt
```

This provides a manageable starting configuration.

---

## 14. Practical Exercises

Complete these exercises in your local lab.

### Exercise 1 — Run a Basic Scan

Execute:

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt
```

Record:

- Target URL.
- Wordlist name.
- Number of discovered paths.
- Interesting response codes.

### Exercise 2 — Change the Thread Count

Execute:

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -t 10
```

Compare the behavior with the default thread configuration.

### Exercise 3 — Disable Recursion

Execute:

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -n
```

Compare the results with the default scan.

### Exercise 4 — Change Recursion Depth

Execute:

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -d 1
```

Then:

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -d 2
```

Identify the differences.

### Exercise 5 — Save Results

Execute:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -o practice-results.txt
```

Inspect the output file.

### Exercise 6 — Generate JSON

Execute:

```bash
feroxbuster \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --json \
  -o practice-results.json
```

Open the JSON file and identify its structure.

### Exercise 7 — Build Your Own Command

Construct a command that:

- Targets `http://127.0.0.1:8080`.
- Uses `wordlist.txt`.
- Uses 15 threads.
- Limits recursion depth to 2.
- Saves output to `final-results.txt`.

Write the command without looking at the examples.

---

## 15. Knowledge Check

Answer the following questions.

### Question 1

Which option specifies the target URL?

A. `-w`  
B. `-u`  
C. `-t`  
D. `-o`

### Question 2

What is the purpose of a wordlist?

A. It stores HTTP response codes.  
B. It contains candidate paths to test.  
C. It configures the target's firewall.  
D. It stores authentication credentials.

### Question 3

Which option specifies a wordlist?

A. `-w`  
B. `-u`  
C. `-d`  
D. `-n`

### Question 4

Which option controls the number of concurrent threads?

A. `-o`  
B. `-t`  
C. `-q`  
D. `-V`

### Question 5

What does `-n` do?

A. Enables unlimited recursion.  
B. Disables recursive scanning.  
C. Changes the target URL.  
D. Saves scan output.

### Question 6

Which option controls recursion depth?

A. `-d`  
B. `-w`  
C. `-u`  
D. `-h`

### Question 7

Which option saves scan results to a file?

A. `-q`  
B. `-t`  
C. `-o`  
D. `-n`

### Question 8

What is the difference between `-q` and `--silent`?

A. They are exactly the same.  
B. Quiet hides the banner and progress bars; silent restricts output to URLs or JSON output.  
C. Quiet disables recursion; silent enables recursion.  
D. Quiet changes the HTTP method; silent changes the target.

### Question 9

What is the documented default recursion depth?

A. 1  
B. 2  
C. 4  
D. Unlimited

### Question 10

What does a wordlist entry such as `admin` represent?

A. A complete hostname.  
B. A candidate path.  
C. An HTTP status code.  
D. A network port.

---

## 16. Summary

In this lesson, you learned:

- The basic Feroxbuster command structure.
- How to specify a target with `-u`.
- How to specify a wordlist with `-w`.
- How to perform your first scan.
- How to interpret basic scan output.
- How to configure threads with `-t`.
- How to disable recursion with `-n`.
- How to control recursion depth with `-d`.
- How to save results with `-o`.
- The difference between quiet and silent output.
- How to generate JSON results.
- How to combine multiple command-line options.
- How to practice scanning against a local web server.

The key command to remember is:

```bash
feroxbuster -u TARGET -w WORDLIST
```

This is the foundation of most Feroxbuster scans.

---

## 17. Next Lesson

**Course 08 — Target Selection**

In the next lesson, you will learn how to select and define targets correctly.

Topics include:

- Understanding Target URLs.
- Root URL vs. Base Path.
- Domain and IP-Based Targets.
- Custom Ports.
- HTTP and HTTPS Targets.
- Virtual Hosts.
- Multiple Targets.
- Reading Targets from Standard Input.
- Defining Scan Scope.
- Target Selection Best Practices.

**Next File:** `08_Target_Selection.md`

---

**Feroxbuster Master Academy — Course 07 Complete**

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
