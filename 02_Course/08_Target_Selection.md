
# Feroxbuster Master Academy

# Course 02 — Core Usage and Scanning Techniques

# Lesson 08 — Target Selection

## Course Information

| Field | Details |
|---|---|
| Course | Feroxbuster Master Academy |
| Course Number | 02 |
| Lesson | 08 |
| Difficulty | Beginner |
| Topic | Target Selection |
| Tool | Feroxbuster |
| Estimated Time | 30–40 minutes |

---

## 1. Introduction

Before running a directory or file discovery scan, you must define the correct target.

Target selection determines:

- Which website or server Feroxbuster will scan.
- Which URL path will be used as the starting point.
- Which protocol and port will receive requests.
- Whether the scan covers a website's root directory or a specific application path.
- Whether one or multiple targets will be scanned.

An incorrect target can produce incomplete results, scan an unintended application, or generate unnecessary traffic.

In this lesson, you will learn how to select targets accurately and control the scope of your scans.

> **Important:** Only scan systems you own or have explicit authorization to test. All practical exercises in this academy should use your local lab or an authorized testing environment.

---

## 2. Understanding Target URLs

Feroxbuster uses the `-u` or `--url` option to specify a target.

Basic syntax:

```bash
feroxbuster -u <TARGET_URL> -w <WORDLIST>
```

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt
```

In this example:

| Component | Description |
|---|---|
| `feroxbuster` | Executes the tool |
| `-u` | Specifies the target URL |
| `http://` | Defines the protocol |
| `127.0.0.1` | Specifies the target host |
| `:8000` | Specifies the port |
| `-w` | Specifies the wordlist |

The target URL tells Feroxbuster where to begin sending HTTP requests.

### 2.1 URL Structure

A typical URL consists of several components:

```text
https://example.com:8443/admin/
```

| Component | Value | Purpose |
|---|---|---|
| Scheme | `https` | Communication protocol |
| Host | `example.com` | Target hostname |
| Port | `8443` | Destination service port |
| Path | `/admin/` | Starting application path |

Not every URL needs to specify a port. Standard HTTP and HTTPS ports are generally implied when omitted.

---

## 3. Root URL vs. Base Path

One of the most important target-selection decisions is choosing between a website's root URL and a specific application path.

### 3.1 Root URL

A root URL points to the beginning of a website.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000/ -w wordlist.txt
```

Conceptually, Feroxbuster starts discovering content under:

```text
http://127.0.0.1:8000/
```

Potential discoveries might include:

```text
/admin
/login
/api
/uploads
/dashboard
```

### 3.2 Base Path

A base path points to a specific directory or application section.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000/admin/ -w wordlist.txt
```

The scan now begins under:

```text
http://127.0.0.1:8000/admin/
```

Potential discoveries might include:

```text
/admin/users
/admin/settings
/admin/logs
/admin/reports
```

### 3.3 Comparing Root and Base Path

| Target | Starting location |
|---|---|
| `http://127.0.0.1:8000/` | Website root |
| `http://127.0.0.1:8000/admin/` | Admin application |
| `http://127.0.0.1:8000/api/` | API path |
| `http://127.0.0.1:8000/uploads/` | Upload directory |

**Key takeaway:** The selected URL determines the starting location of the content discovery process.

---

## 4. Domain-Based Targets

Web applications are commonly accessed through domain names.

Example:

```bash
feroxbuster -u https://example.com -w wordlist.txt
```

Here, `example.com` is the target hostname.

A domain name is resolved to an IP address through DNS before the HTTP connection is established.

### 4.1 Why Domain Names Matter

A server can host multiple websites.

For example:

```text
example.com
admin.example.com
api.example.com
dev.example.com
```

These hostnames may point to the same IP address while serving different applications.

Therefore, scanning an IP address does not necessarily produce the same results as scanning the corresponding domain name.

### 4.2 Subdomain as a Target

If you are authorized to test a specific subdomain, specify it directly:

```bash
feroxbuster -u https://admin.example.com -w wordlist.txt
```

This targets the application associated with `admin.example.com`.

Do not assume that permission to test one hostname automatically includes every other hostname belonging to the same organization.

---

## 5. IP-Based Targets

You can also specify an IP address directly.

Example:

```bash
feroxbuster -u http://192.0.2.10 -w wordlist.txt
```

The IP address identifies the destination host.

### 5.1 Localhost

For local testing, `127.0.0.1` refers to the loopback interface.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt
```

This is useful when testing a web application running on your own machine.

### 5.2 Private IP Addresses

Private IP ranges commonly used in internal networks include:

| Range | Address space |
|---|---|
| `10.0.0.0/8` | Private network |
| `172.16.0.0/12` | Private network |
| `192.168.0.0/16` | Private network |

Example:

```bash
feroxbuster -u http://192.168.1.100 -w wordlist.txt
```

Only use this against systems within your authorized testing scope.

### 5.3 IPv6 Targets

IPv6 addresses must be enclosed in square brackets when used in URLs.

Example:

```bash
feroxbuster -u http://[::1] -w wordlist.txt
```

For an IPv6 address with a custom port:

```bash
feroxbuster -u http://[::1]:8000 -w wordlist.txt
```

Without square brackets, the colons in an IPv6 address can make the URL ambiguous.

---

## 6. Custom Ports

Web applications do not always use standard HTTP and HTTPS ports.

Common ports include:

| Port | Common service |
|---|---|
| `80` | HTTP |
| `443` | HTTPS |
| `8000` | Alternative HTTP service |
| `8080` | Alternative HTTP service |
| `8443` | Alternative HTTPS service |
| `3000` | Frequently used by development servers |
| `5000` | Frequently used by development applications |

Example:

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt
```

The port is part of the target URL.

### 6.1 Why Port Selection Matters

Consider these two targets:

```text
http://127.0.0.1:8000
http://127.0.0.1:8080
```

Although both use the same host, they may represent completely different applications.

If the application is running on port `8080`, scanning port `8000` will not scan that application.

Always verify the correct service port before beginning a scan.

---

## 7. HTTP and HTTPS Targets

Feroxbuster supports both HTTP and HTTPS URLs.

### 7.1 HTTP

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt
```

HTTP sends requests without transport-layer encryption.

### 7.2 HTTPS

Example:

```bash
feroxbuster -u https://example.com -w wordlist.txt
```

HTTPS uses TLS to protect communication between the client and server.

### 7.3 Certificate Validation

During HTTPS scans, certificate validation can affect whether a connection succeeds.

For an authorized lab using a self-signed certificate, Feroxbuster provides:

```bash
feroxbuster -u https://127.0.0.1:8443 -k -w wordlist.txt
```

The `-k` / `--insecure` option disables TLS certificate validation.

**Security note:** Disabling certificate validation should not be your default. Use it only when you understand why validation is failing and the target is within your authorized testing environment.

---

## 8. Virtual Hosts

A single web server can host multiple applications using virtual hosting.

For example:

```text
192.0.2.10
    |
    +--- example.com
    |
    +--- admin.example.com
    |
    +--- api.example.com
```

All three hostnames may resolve to the same IP address.

However, the server can return different content depending on the requested hostname.

### 8.1 Host Header

HTTP requests commonly contain a `Host` header:

```http
GET / HTTP/1.1
Host: admin.example.com
```

The server can use this header to determine which website should handle the request.

### 8.2 Specifying a Host Header

Feroxbuster supports custom HTTP headers using `-H`.

Example:

```bash
feroxbuster -u http://192.0.2.10 -H "Host: admin.example.com" -w wordlist.txt
```

This sends requests to the specified IP while providing the requested hostname through the HTTP header.

### 8.3 When Is This Useful?

This technique can be useful when:

- Testing an authorized virtual-host configuration.
- Accessing an application through a known hostname.
- Working in a lab where DNS records are not configured.
- Investigating differences between hostname-based and IP-based responses.

Remember that the URL hostname and HTTP `Host` header are related but distinct parts of an HTTP request.

---

## 9. Multiple Targets

Feroxbuster supports reading multiple target URLs from standard input.

This is useful when you have a list of authorized targets.

### 9.1 Preparing a Target List

Create a file named:

```text
targets.txt
```

Example contents:

```text
http://127.0.0.1:8000
http://127.0.0.1:8080
http://127.0.0.1:3000
```

Each line contains one target URL.

### 9.2 Reading Targets from STDIN

Use `--stdin` to read URLs from standard input.

```bash
cat targets.txt | feroxbuster --stdin -w wordlist.txt
```

Explanation:

| Component | Purpose |
|---|---|
| `cat targets.txt` | Prints the target list |
| `|` | Sends output to another command |
| `--stdin` | Tells Feroxbuster to read target URLs from standard input |
| `-w wordlist.txt` | Specifies the wordlist |

### 9.3 Using a Different Input Command

You can also provide URLs through another command:

```bash
printf '%s\n' \
  "http://127.0.0.1:8000" \
  "http://127.0.0.1:8080" \
  | feroxbuster --stdin -w wordlist.txt
```

This example generates the URLs directly instead of reading them from a file.

### 9.4 Parallel Scanning

Feroxbuster also provides the `--parallel` option for running multiple scan instances when URLs are supplied through standard input.

Example:

```bash
cat targets.txt | feroxbuster --stdin --parallel 2 -w wordlist.txt
```

This requests two parallel scan instances.

Parallel scanning can increase resource consumption and the number of simultaneous requests. Use conservative values and respect the limits of your authorized environment.

---

## 10. Defining Scan Scope

Selecting a target is not only about specifying a URL. It is also about defining what you are allowed to test.

A scan scope should identify:

1. Authorized hostnames.
2. Authorized IP addresses.
3. Allowed ports.
4. Permitted application paths.
5. Testing restrictions.
6. Request-rate or time limitations.

### 10.1 Example Scope

Imagine you have permission to test this local application:

```text
http://127.0.0.1:8000
```

The authorized scope is:

```text
Host: 127.0.0.1
Port: 8000
Protocol: HTTP
Application: Local test application
```

An appropriate command would be:

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt
```

### 10.2 Out-of-Scope Targets

Suppose the authorization only covers:

```text
http://127.0.0.1:8000
```

It does not automatically authorize testing:

```text
http://127.0.0.1:8080
https://example.com
http://192.168.1.100
```

Even if these targets are accessible, they are not automatically part of the approved scope.

### 10.3 Scope Checklist

Before starting a scan:

- [ ] Is the target explicitly authorized?
- [ ] Is the hostname or IP address correct?
- [ ] Is the port correct?
- [ ] Is the protocol correct?
- [ ] Is the starting path correct?
- [ ] Are there any testing restrictions?
- [ ] Is the scan configuration appropriate for the environment?

---

## 11. Common Target Selection Mistakes

### Mistake 1: Forgetting the Protocol

Incorrect:

```bash
feroxbuster -u example.com -w wordlist.txt
```

Correct:

```bash
feroxbuster -u https://example.com -w wordlist.txt
```

Always provide a complete URL with the appropriate scheme.

### Mistake 2: Using the Wrong Port

Incorrect target:

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt
```

When the application actually runs on port `8080`.

Correct:

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt
```

### Mistake 3: Scanning the Wrong Application Path

You intend to inspect an admin application but scan only the website root.

Root:

```bash
feroxbuster -u http://127.0.0.1:8000/ -w wordlist.txt
```

Specific application path:

```bash
feroxbuster -u http://127.0.0.1:8000/admin/ -w wordlist.txt
```

Choose the appropriate starting path for your objective.

### Mistake 4: Confusing an IP Address with a Hostname

These targets may return different applications:

```bash
feroxbuster -u http://192.0.2.10 -w wordlist.txt
```

```bash
feroxbuster -u http://example.com -w wordlist.txt
```

The hostname can influence virtual-host routing.

### Mistake 5: Forgetting `--stdin`

Incorrect:

```bash
cat targets.txt | feroxbuster -w wordlist.txt
```

Correct:

```bash
cat targets.txt | feroxbuster --stdin -w wordlist.txt
```

When supplying targets through standard input, explicitly enable `--stdin`.

### Mistake 6: Ignoring the Authorized Scope

A reachable target is not necessarily an authorized target.

Always verify the testing scope before sending requests.

---

## 12. Practical Exercises

All exercises below use local or explicitly authorized systems.

### Exercise 1 — Basic Target Selection

Run Feroxbuster against a local application on port `8000`.

Requirements:

- Target: `http://127.0.0.1:8000`
- Wordlist: Your selected wordlist.
- Use the `-u` argument.

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt
```

Questions:

1. What does `-u` represent?
2. What does `127.0.0.1` represent?
3. What does `8000` represent?
4. Which part identifies the protocol?

### Exercise 2 — Root vs. Base Path

Compare these targets:

```text
http://127.0.0.1:8000/
http://127.0.0.1:8000/admin/
```

Questions:

1. What is the difference between these URLs?
2. Where does each scan begin?
3. Why might scanning a specific application path be useful?

### Exercise 3 — Custom Port

Assume your local application runs on port `8080`.

Write the correct Feroxbuster command using:

- Target: `http://127.0.0.1:8080`
- Wordlist: `wordlist.txt`

Expected command structure:

```bash
feroxbuster -u <TARGET> -w <WORDLIST>
```

### Exercise 4 — Multiple Targets

Create a `targets.txt` file containing:

```text
http://127.0.0.1:8000
http://127.0.0.1:8080
```

Write a command that reads these URLs through standard input.

Hint:

```bash
cat targets.txt | feroxbuster --stdin ...
```

### Exercise 5 — Host Header

Assume an authorized lab server is available at:

```text
192.0.2.10
```

The application you are testing uses:

```text
admin.example.com
```

Write a command that:

1. Uses the IP address as the target.
2. Sends `Host: admin.example.com`.
3. Uses `wordlist.txt`.

---

## 13. Knowledge Check

Answer these questions without looking at the previous sections.

**1. Which option specifies a target URL?**

- A) `-w`
- B) `-u`
- C) `-t`
- D) `-o`

**2. What does `127.0.0.1` represent?**

- A) Public DNS server
- B) Loopback address
- C) HTTP port
- D) Wordlist location

**3. What is the purpose of `--stdin`?**

- A) Read target URLs from standard input
- B) Read HTTP responses from a file
- C) Disable recursion
- D) Change the HTTP method

**4. Which URL starts scanning from the admin path?**

- A) `http://127.0.0.1:8000/`
- B) `http://127.0.0.1:8000/admin/`
- C) `http://127.0.0.1:8000/api/`
- D) `http://127.0.0.1:8000/login/`

**5. Why might a hostname and an IP address return different content?**

- A) Wordlist size
- B) Virtual hosting
- C) Thread count
- D) Output format

**6. Which option allows you to provide a custom HTTP header?**

- A) `-H`
- B) `-w`
- C) `-d`
- D) `-o`

---

## 14. Best Practices

1. Always verify the target URL before scanning.
2. Specify the correct protocol and port.
3. Choose the starting path according to your testing objective.
4. Understand the difference between an IP address and a hostname.
5. Use `--stdin` when reading multiple targets from standard input.
6. Keep target lists organized and remove unintended entries.
7. Verify authorization for every target.
8. Avoid unnecessary parallel scans against sensitive or resource-constrained systems.
9. Document the target and scope used for each assessment.
10. Start with a small, controlled scan before increasing its scope.

---

## 15. Lesson Summary

In this lesson, you learned:

- How Feroxbuster identifies target URLs.
- How URL components work.
- The difference between root URLs and base paths.
- How to scan domain-based and IP-based targets.
- How to specify custom ports.
- How to work with HTTP and HTTPS.
- How virtual hosting and HTTP Host headers affect target selection.
- How to provide multiple targets through standard input.
- How to define an authorized scan scope.
- How to avoid common target-selection mistakes.

The most important command patterns from this lesson are:

**Single target:**

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt
```

**Specific application path:**

```bash
feroxbuster -u http://127.0.0.1:8000/admin/ -w wordlist.txt
```

**Custom Host header:**

```bash
feroxbuster -u http://192.0.2.10 -H "Host: admin.example.com" -w wordlist.txt
```

**Multiple targets:**

```bash
cat targets.txt | feroxbuster --stdin -w wordlist.txt
```

---

## 16. Next Lesson

**Lesson 09 — Wordlists**

In the next lesson, you will learn:

- What wordlists are.
- How directory and file wordlists work.
- Where to find common wordlists.
- How to use SecLists.
- How wordlist quality affects discovery results.
- How to select an appropriate wordlist for different applications.
- How to avoid unnecessarily large wordlists.

**End of Lesson 08**

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
