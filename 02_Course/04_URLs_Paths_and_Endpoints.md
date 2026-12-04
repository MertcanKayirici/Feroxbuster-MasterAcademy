
# Feroxbuster Master Academy

# Course 04 — URLs, Paths, and Endpoints

## Course Information

| Field | Description |
|---|---|
| Course | Feroxbuster Master Academy |
| Module | Web Fundamentals |
| Lesson | 04 |
| Topic | URLs, Paths, and Endpoints |
| Difficulty | Beginner |
| Estimated Time | 30–40 minutes |
| Prerequisites | Lessons 01–03 |

---

## Table of Contents

1. Introduction
2. What Is a URL?
3. Anatomy of a URL
4. Scheme and Protocol
5. Hostname and IP Address
6. Ports
7. Paths and Directories
8. Files and Extensions
9. Query Parameters
10. URL Fragments
11. Endpoints
12. URL Encoding
13. URL Normalization
14. How Feroxbuster Uses URLs and Paths
15. Practical Examples
16. Common Mistakes
17. Best Practices
18. Knowledge Check
19. Summary
20. Next Lesson

---

## 1. Introduction

URLs are fundamental to understanding how web applications are structured and how content discovery tools operate.

When using Feroxbuster, you provide a target URL. The tool then discovers additional paths and resources by testing different wordlist entries against that target.

To understand these scans correctly, you need to know:

- How URLs are structured.
- How domains and ports identify web servers.
- How paths represent resources.
- How directories differ from files.
- How query parameters work.
- How URL encoding affects requests.
- How Feroxbuster constructs candidate URLs.

This lesson focuses on the URL structure behind web content discovery.

---

## 2. What Is a URL?

URL stands for **Uniform Resource Locator**.

A URL is an address that identifies where a resource can be accessed.

For example:

```text
https://example.com/products/index.php?id=25
```

This URL identifies a resource on a web server.

A browser or HTTP client uses the URL to determine:

1. Which protocol to use.
2. Which server to contact.
3. Which port to connect to.
4. Which resource path to request.
5. Which optional parameters to include.

### Why URLs Matter in Content Discovery

Feroxbuster discovers resources by requesting candidate paths.

For example, given:

```text
https://example.com/
```

A wordlist might contain:

```text
admin
login
dashboard
uploads
backup
```

Feroxbuster can test candidate paths such as:

```text
https://example.com/admin
https://example.com/login
https://example.com/dashboard
https://example.com/uploads
https://example.com/backup
```

Understanding how these URLs are constructed helps you interpret scan results.

---

## 3. Anatomy of a URL

A URL can contain several components.

Consider this example:

```text
https://shop.example.com:8443/products/item.php?id=25&category=books#details
```

Its components are:

| Component | Value | Description |
|---|---|---|
| Scheme | `https` | Communication protocol |
| Hostname | `shop.example.com` | Server hostname |
| Port | `8443` | Server connection port |
| Path | `/products/item.php` | Requested resource path |
| Query | `id=25&category=books` | Additional request parameters |
| Fragment | `details` | Client-side reference |

A simplified URL structure looks like this:

```text
scheme://hostname:port/path?query#fragment
```

Not every URL contains all these components.

For example:

```text
https://example.com/
```

This URL contains a scheme, hostname, and path, but no explicitly written port, query, or fragment.

---

## 4. Scheme and Protocol

The scheme specifies how a client should access a resource.

Common schemes include:

| Scheme | Description |
|---|---|
| `http` | Hypertext Transfer Protocol |
| `https` | HTTP secured using TLS |
| `ftp` | File Transfer Protocol |
| `file` | Local file resource |

For web content discovery, the most relevant schemes are HTTP and HTTPS.

### HTTP Example

```text
http://example.com/
```

The client communicates with the server using HTTP.

### HTTPS Example

```text
https://example.com/
```

The connection uses TLS to protect communication.

### Default Ports

HTTP and HTTPS have commonly associated default ports:

| Scheme | Default Port |
|---|---:|
| HTTP | 80 |
| HTTPS | 443 |

When the default port is used, it is normally omitted from the URL.

These URLs typically refer to the same origin:

```text
http://example.com/
http://example.com:80/
```

Likewise:

```text
https://example.com/
https://example.com:443/
```

### Important Note

HTTP and HTTPS are not interchangeable in every situation.

A server may:

- Accept HTTP but redirect to HTTPS.
- Accept HTTPS but reject HTTP.
- Expose different services on different ports.
- Require valid TLS configuration.

When scanning an authorized target, use the correct scheme and endpoint.

---

## 5. Hostname and IP Address

The hostname identifies the server that the client wants to contact.

Example:

```text
https://example.com/
```

Hostname:

```text
example.com
```

A hostname is normally resolved to an IP address using DNS.

Example:

```text
example.com → 203.0.113.10
```

The IP address identifies the network destination.

### Hostname vs. IP Address

These URLs may reach the same server:

```text
https://example.com/
https://203.0.113.10/
```

However, they are not always equivalent.

Web servers can host multiple websites on the same IP address.

They use the HTTP `Host` header to determine which website should handle a request.

For example:

```http
GET /admin HTTP/1.1
Host: example.com
```

The server may respond differently depending on the hostname.

### Virtual Hosting

Virtual hosting allows multiple websites to operate on the same server or IP address.

Example:

```text
example.com
admin.example.com
dev.example.com
shop.example.com
```

All these hostnames may resolve to the same IP address while serving different applications.

### Why This Matters for Feroxbuster

The hostname is part of the target context.

If you scan an IP address instead of the intended hostname, you may receive:

- A default website.
- A different virtual host.
- A generic server response.
- An unexpected redirect.

Always verify the intended hostname before scanning.

---

## 6. Ports

A port identifies a particular service endpoint on a host.

A server can expose multiple services through different ports.

Common examples:

| Port | Common Service |
|---:|---|
| 21 | FTP |
| 22 | SSH |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 8080 | Alternative HTTP |
| 8443 | Alternative HTTPS |

These are common associations, not guarantees about what is running on a port.

### URL Examples

HTTP on port 80:

```text
http://example.com:80/
```

HTTP on port 8080:

```text
http://example.com:8080/
```

HTTPS on port 443:

```text
https://example.com:443/
```

HTTPS on port 8443:

```text
https://example.com:8443/
```

### Feroxbuster Target Examples

A basic target:

```bash
feroxbuster -u http://127.0.0.1
```

A target using a custom port:

```bash
feroxbuster -u http://127.0.0.1:8080
```

An HTTPS target using a custom port:

```bash
feroxbuster -u https://127.0.0.1:8443
```

### Important

A service running on port 8080 is not automatically an HTTP service.

Confirm that the target is actually serving HTTP before using Feroxbuster.

---

## 7. Paths and Directories

The path identifies a resource or location within a web server.

Consider:

```text
https://example.com/admin/users
```

The path is:

```text
/admin/users
```

Paths commonly represent:

- Directories.
- Application routes.
- Files.
- API resources.
- Administrative interfaces.

### Directory-Like Paths

Examples:

```text
/admin/
/dashboard/
/uploads/
/images/
/backup/
```

These paths may represent directories or application routes.

### Nested Paths

Web applications frequently organize resources hierarchically.

Example:

```text
/
├── admin/
│   ├── users/
│   ├── settings/
│   └── reports/
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
├── api/
│   ├── users/
│   └── products/
└── uploads/
```

A nested resource might have this URL:

```text
https://example.com/admin/users/
```

### Trailing Slash

Compare:

```text
https://example.com/admin
https://example.com/admin/
```

These URLs are not guaranteed to behave identically.

A web server or application may:

- Redirect one version to the other.
- Return different responses.
- Treat both as equivalent.
- Handle them using different routing rules.

Do not assume that adding or removing a trailing slash always produces the same result.

---

## 8. Files and Extensions

A path may identify a file.

Examples:

```text
/index.html
/login.php
/config.json
/robots.txt
/sitemap.xml
```

The extension often provides a clue about the resource type.

| Extension | Common Usage |
|---|---|
| `.html` | HTML document |
| `.php` | PHP application file |
| `.asp` | Classic ASP |
| `.aspx` | ASP.NET Web Forms |
| `.jsp` | Java Server Pages |
| `.js` | JavaScript |
| `.css` | Stylesheet |
| `.json` | JSON data |
| `.xml` | XML document |
| `.txt` | Plain text |

### Important Distinction

A file extension does not guarantee the underlying technology.

For example:

```text
https://example.com/login.php
```

does not prove that the server uses PHP.

A server can rewrite URLs, hide extensions, or serve dynamic content through different routes.

### Extension Discovery

Feroxbuster supports extension-based scanning.

Example:

```bash
feroxbuster -u http://127.0.0.1 -w wordlist.txt -x php,html,txt
```

If the wordlist contains:

```text
admin
login
config
```

Extension-based candidates can include:

```text
/admin.php
/admin.html
/admin.txt

/login.php
/login.html
/login.txt

/config.php
/config.html
/config.txt
```

This can help discover resources that are not represented by extensionless paths.

Use extensions that make sense for the target application.

---

## 9. Query Parameters

Query parameters provide additional information to a web application.

They begin with a question mark (`?`) and are commonly represented as key-value pairs.

Example:

```text
https://example.com/products?id=25
```

Query string:

```text
id=25
```

A URL can contain multiple parameters:

```text
https://example.com/search?q=feroxbuster&page=2
```

Parameters:

| Key | Value |
|---|---|
| `q` | `feroxbuster` |
| `page` | `2` |

Multiple parameters are separated by an ampersand (`&`).

### Common Query Parameter Examples

```text
/products?id=25
/search?q=admin
/users?page=3
/download?file=report.pdf
/api/users?limit=10&offset=20
```

### Query Parameters and Content Discovery

Feroxbuster primarily focuses on discovering paths and resources.

For example, it may discover:

```text
/api/users
```

That does not automatically mean it has discovered every possible query parameter or parameter value supported by the endpoint.

Path discovery and parameter testing are different activities.

A discovered endpoint may require additional investigation using appropriate tools and authorized testing techniques.

---

## 10. URL Fragments

A fragment is the portion of a URL that begins with `#`.

Example:

```text
https://example.com/documentation#installation
```

Fragment:

```text
installation
```

Fragments are commonly used to identify a section within a page.

Another example:

```text
https://example.com/tutorial#step-3
```

### Important Behavior

The fragment is generally processed by the client, such as a web browser.

It is not normally included in the HTTP request sent to the server.

For example:

```text
https://example.com/page#section
```

The browser typically requests:

```http
GET /page HTTP/1.1
Host: example.com
```

The fragment `#section` is not sent as part of the HTTP request target.

### Why This Matters

When analyzing web requests, distinguish between:

- The complete URL displayed in the browser.
- The request target actually sent to the server.

This prevents confusion when comparing browser URLs with HTTP traffic.

---

## 11. Endpoints

An endpoint is a specific address or route through which an application exposes a resource or operation.

Examples:

```text
/login
/logout
/admin
/api/users
/api/products
/api/orders
```

Endpoints are especially important in modern web applications and APIs.

### Web Page Endpoints

Examples:

```text
/dashboard
/profile
/settings
```

These may return HTML pages or application responses.

### API Endpoints

Examples:

```text
/api/users
/api/products
/api/orders/15
```

These commonly return structured data such as JSON.

Example response:

```json
{
  "id": 15,
  "name": "Example Product",
  "price": 49.99
}
```

### Endpoint vs. File

Not every endpoint corresponds to a physical file.

For example:

```text
https://example.com/api/users
```

The application may generate this response dynamically.

There may be no physical `users` file or directory on the server.

This distinction is important because modern frameworks often use routing systems.

### Common Endpoint Categories

| Category | Examples |
|---|---|
| Authentication | `/login`, `/logout` |
| Administration | `/admin`, `/dashboard` |
| User management | `/users`, `/profile` |
| API | `/api/users`, `/api/products` |
| Documentation | `/docs`, `/swagger` |
| Static resources | `/assets`, `/images` |
| File handling | `/uploads`, `/download` |

These are examples of common application structures, not guaranteed paths.

---

## 12. URL Encoding

URLs cannot represent every character directly in every context.

URL encoding represents certain characters using percent-encoded values.

The format is:

```text
%XX
```

Where `XX` represents the hexadecimal value of a byte.

### Common Encoded Characters

| Character | Encoded Value |
|---|---|
| Space | `%20` |
| `/` | `%2F` |
| `?` | `%3F` |
| `#` | `%23` |
| `&` | `%26` |
| `=` | `%3D` |
| `%` | `%25` |

Example:

Original value:

```text
hello world
```

Encoded value:

```text
hello%20world
```

Example URL:

```text
https://example.com/search?q=hello%20world
```

### Why Encoding Matters

Encoding can affect how servers and applications interpret a request.

For example:

```text
/files/my%20document.pdf
```

The encoded space represents a space character in the resource name.

Different components of a URL have different encoding rules. Do not assume that every reserved character should be encoded or decoded in exactly the same way everywhere.

### Content Discovery Considerations

When investigating discovered paths:

- Pay attention to encoded characters.
- Distinguish encoded separators from actual path separators.
- Avoid manually changing URLs without understanding the result.
- Compare the requested path with the server's response.

---

## 13. URL Normalization

URL normalization refers to transforming a URL into a consistent representation.

Different URL representations can sometimes refer to equivalent resources.

Examples include:

```text
https://example.com
https://example.com/
```

Or:

```text
https://example.com:443/
https://example.com/
```

Other normalization-related considerations include:

- Scheme and hostname casing.
- Default ports.
- Dot segments in paths.
- Percent-encoding.
- Trailing slashes.
- Redirect behavior.

### Path Examples

Consider:

```text
https://example.com/a/../admin
```

A URL processing component may resolve the dot segment and produce:

```text
https://example.com/admin
```

However, actual request handling can depend on the client, proxy, web server, and application.

### Why Normalization Matters

When comparing scan results, you may encounter:

- Redirects to normalized paths.
- Duplicate-looking resources.
- Different trailing-slash behavior.
- Encoded and unencoded representations.

Do not automatically treat similar-looking URLs as identical.

Inspect the actual request and response behavior.

---

## 14. How Feroxbuster Uses URLs and Paths

Feroxbuster is a content discovery tool.

It receives a target URL and uses wordlist entries to construct candidate paths.

### Basic Example

```bash
feroxbuster -u http://127.0.0.1 -w wordlist.txt
```

Assume the wordlist contains:

```text
admin
login
dashboard
uploads
```

The tool can construct requests for:

```text
http://127.0.0.1/admin
http://127.0.0.1/login
http://127.0.0.1/dashboard
http://127.0.0.1/uploads
```

### Target with a Base Path

Consider:

```bash
feroxbuster -u http://127.0.0.1/application -w wordlist.txt
```

The supplied target contains a base path.

Candidate paths are constructed relative to the target context.

For example, entries may be tested under:

```text
http://127.0.0.1/application/
```

Always inspect the resulting URLs to understand exactly which part of the application is being scanned.

### Recursive Discovery

Suppose Feroxbuster discovers:

```text
http://127.0.0.1/admin/
```

When recursion is enabled, it can continue discovering content beneath that path.

Potential candidates include:

```text
http://127.0.0.1/admin/users
http://127.0.0.1/admin/settings
http://127.0.0.1/admin/reports
```

This allows the tool to explore nested application structures.

Recursion behavior and configuration will be covered in detail in later lessons.

### Extension-Based Discovery

Command:

```bash
feroxbuster -u http://127.0.0.1 -w wordlist.txt -x php,html
```

Potential candidates include:

```text
/admin.php
/admin.html
/login.php
/login.html
/dashboard.php
/dashboard.html
```

### Important Concept

A wordlist entry is not necessarily a complete URL.

It is often a path candidate that Feroxbuster combines with the supplied target.

Understanding this relationship is essential for interpreting scan output.

---

## 15. Practical Examples

All examples in this section use local or documentation-style targets.

Only perform content discovery against systems you own or have explicit permission to test.

### Example 1 — Identify URL Components

Analyze:

```text
https://portal.example.com:8443/admin/users.php?id=10
```

Expected breakdown:

| Component | Value |
|---|---|
| Scheme | `https` |
| Hostname | `portal.example.com` |
| Port | `8443` |
| Path | `/admin/users.php` |
| Query | `id=10` |

### Example 2 — Scan a Local Web Application

Start with:

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt
```

Identify:

- The scheme.
- The hostname.
- The port.
- The target path.
- The wordlist being used.

### Example 3 — Scan a Specific Application Path

```bash
feroxbuster -u http://127.0.0.1:8080/app -w wordlist.txt
```

Observe the generated request paths and determine whether the scan is operating under the intended application path.

### Example 4 — Discover Common File Extensions

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt -x php,html,txt
```

Compare the discovered resources with and without extension-based scanning.

### Example 5 — Inspect a URL with cURL

Use cURL to inspect the response headers of a local target:

```bash
curl -I http://127.0.0.1:8080/
```

Request a specific path:

```bash
curl -I http://127.0.0.1:8080/admin
```

Follow redirects:

```bash
curl -IL http://127.0.0.1:8080/admin
```

This helps you understand how the server responds to different paths.

---

## 16. Common Mistakes

### Mistake 1 — Confusing the Hostname with the Path

Incorrect interpretation:

```text
https://example.com/admin
```

Hostname:

```text
example.com/admin
```

Correct interpretation:

Hostname:

```text
example.com
```

Path:

```text
/admin
```

### Mistake 2 — Forgetting the Port

These targets may reach different services:

```text
http://example.com/
http://example.com:8080/
```

Always verify the intended service port.

### Mistake 3 — Assuming Every Path Is a Directory

A path such as:

```text
/api/users
```

may be a dynamically generated endpoint rather than a physical directory.

### Mistake 4 — Assuming Every Endpoint Is a File

Modern applications frequently use routing systems.

A URL does not need to map directly to a file on disk.

### Mistake 5 — Ignoring Trailing Slashes

These paths may produce different behavior:

```text
/admin
/admin/
```

Inspect redirects and responses instead of assuming they are equivalent.

### Mistake 6 — Confusing Query Parameters with Paths

Compare:

```text
/products?id=25
```

Path:

```text
/products
```

Query:

```text
id=25
```

The query parameter is not part of the path.

### Mistake 7 — Treating URL Fragments as Server Paths

Example:

```text
https://example.com/docs#installation
```

The fragment is generally handled by the client and is not sent in the HTTP request.

### Mistake 8 — Assuming an Extension Identifies the Backend

A `.php` extension does not conclusively prove that the application uses PHP.

Extensions are clues, not proof.

---

## 17. Best Practices

When working with URLs and Feroxbuster:

1. Verify the target scheme before scanning.
2. Confirm the hostname and intended virtual host.
3. Check the correct service port.
4. Understand whether the target contains a base path.
5. Distinguish paths from query parameters.
6. Understand the difference between files and application routes.
7. Pay attention to trailing slashes and redirects.
8. Consider relevant file extensions when configuring scans.
9. Inspect encoded paths carefully.
10. Compare actual request URLs with server responses.
11. Avoid making assumptions based only on URL appearance.
12. Perform testing only within authorized environments.

---

## 18. Knowledge Check

Answer these questions to verify your understanding.

### Question 1

Analyze the following URL:

```text
https://api.example.com:8443/v1/users?page=2
```

What is the port?

A. 443  
B. 8443  
C. 8080  
D. 80

### Question 2

Which part of this URL represents the path?

```text
https://example.com/admin/login?id=5
```

A. `example.com`  
B. `/admin/login`  
C. `id=5`  
D. `https`

### Question 3

What character introduces query parameters?

A. `#`  
B. `/`  
C. `?`  
D. `&`

### Question 4

Does every endpoint correspond to a physical file?

A. Yes  
B. No

### Question 5

Which part of a URL is generally not sent in an HTTP request?

A. Hostname  
B. Path  
C. Query string  
D. Fragment

### Question 6

What is the purpose of URL encoding?

A. Encrypting all HTTP traffic  
B. Representing characters using encoded forms  
C. Changing the server port  
D. Resolving DNS records

### Question 7

What does the following command do?

```bash
feroxbuster -u http://127.0.0.1:8080 -w wordlist.txt
```

A. Starts an HTTP server  
B. Scans candidate paths using a wordlist  
C. Changes the server port  
D. Creates a DNS record

---

## 19. Summary

In this lesson, you learned:

- What a URL is and how it is structured.
- The roles of schemes, hostnames, and ports.
- How paths represent web resources.
- The difference between directories, files, and endpoints.
- How query parameters and fragments work.
- What URL encoding and normalization mean.
- How Feroxbuster constructs candidate paths.
- How base paths and extensions affect content discovery.
- Common URL-related mistakes and best practices.

Understanding URL structure is essential for effective web content discovery.

Before scanning a target, you should be able to identify exactly which server, service, and application path you are testing.

---

## 20. Next Lesson

**Course 05 — HTTP Status Codes**

In the next lesson, you will learn how HTTP response status codes work and why they are important when interpreting Feroxbuster results.

Topics include:

- 1xx Informational Responses
- 2xx Successful Responses
- 3xx Redirection Responses
- 4xx Client Error Responses
- 5xx Server Error Responses
- Common Status Codes in Content Discovery
- How Feroxbuster Interprets HTTP Responses
- Status Code Filtering Fundamentals

**Next File:** `05_HTTP_Status_Codes.md`

---

**Feroxbuster Master Academy — Course 04 Complete**

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
