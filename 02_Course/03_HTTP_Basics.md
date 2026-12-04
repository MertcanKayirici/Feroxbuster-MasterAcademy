
# Feroxbuster Master Academy

# Course 03

# HTTP Basics

---

## Course Information

**Course Number:** 03

**Difficulty:** Beginner

**Estimated Reading Time:** 40–50 Minutes

**Prerequisites:** Basic understanding of URLs and web applications

**Category:** Web Fundamentals

**Primary Tool:** Feroxbuster

---

# Table of Contents

1. What is HTTP?
2. History and Evolution of HTTP
3. How HTTP Communication Works
4. Client-Server Architecture
5. HTTP Requests
6. HTTP Request Structure
7. HTTP Methods
8. HTTP Headers
9. HTTP Request Body
10. HTTP Responses
11. HTTP Response Structure
12. HTTP Status Codes
13. HTTP Response Headers
14. HTTP Response Body
15. HTTP vs HTTPS
16. HTTP Versions
17. Stateless Nature of HTTP
18. Cookies and Sessions
19. HTTP and Web Content Discovery
20. How Feroxbuster Uses HTTP
21. Practical HTTP Analysis
22. Common Mistakes
23. Best Practices
24. Summary

---

# 1. What is HTTP?

HTTP stands for **Hypertext Transfer Protocol**.

It is an application-layer protocol used for communication between clients and servers.

HTTP defines how clients request resources and how servers respond to those requests.

It is one of the fundamental technologies behind the World Wide Web.

Examples of resources transferred through HTTP include:

- HTML documents
- Images
- JavaScript files
- CSS stylesheets
- JSON data
- Videos
- Application resources
- API responses

### Simple Definition

HTTP is a communication protocol that allows a client to request information or perform operations on a server.

The server processes the request and returns an HTTP response.

### Example

When a user visits:

```text
https://example.com/
```

The browser sends an HTTP request to the web server.

The server processes the request and returns a response containing information about the requested resource.

The browser then interprets the response and displays the webpage.

### Why Is HTTP Important for Feroxbuster?

Feroxbuster communicates with web servers using HTTP or HTTPS.

During content discovery, it generates requests for potential directories and files.

The server responds to these requests with information such as:

- Status codes
- Response headers
- Response sizes
- Redirect information
- Response content

Understanding HTTP allows us to interpret these responses correctly.

---

# 2. History and Evolution of HTTP

HTTP was developed by Tim Berners-Lee and his colleagues as part of the early development of the World Wide Web.

Since its introduction, HTTP has evolved to improve communication efficiency, performance, and security.

## 2.1 HTTP/0.9

HTTP/0.9 was the earliest version of the protocol.

Characteristics:

- Very simple request structure.
- Primarily supported GET requests.
- No standard response headers.
- Designed mainly for retrieving HTML documents.

## 2.2 HTTP/1.0

HTTP/1.0 introduced additional capabilities.

Characteristics:

- HTTP headers.
- Multiple request methods.
- Status codes.
- Content types.
- More structured responses.

## 2.3 HTTP/1.1

HTTP/1.1 introduced several important improvements.

Characteristics:

- Persistent connections.
- Improved caching.
- Host header support.
- Better connection management.
- Additional request capabilities.

## 2.4 HTTP/2

HTTP/2 introduced significant performance improvements.

Characteristics:

- Binary framing.
- Multiplexing.
- Header compression.
- More efficient communication over connections.

## 2.5 HTTP/3

HTTP/3 uses QUIC as its transport protocol instead of TCP.

Characteristics:

- QUIC-based communication.
- Reduced connection establishment latency in suitable conditions.
- Improved handling of packet loss.
- TLS 1.3 integration.

### HTTP Version Comparison

| Version | Main Characteristics |
|---|---|
| HTTP/0.9 | Basic resource retrieval |
| HTTP/1.0 | Headers and status codes |
| HTTP/1.1 | Persistent connections and Host header |
| HTTP/2 | Binary framing and multiplexing |
| HTTP/3 | QUIC-based transport |

**Important:** HTTP versions differ in their transport and message encoding, but the fundamental request and response semantics remain consistent.

---

# 3. How HTTP Communication Works

HTTP follows a request-response communication model.

The client initiates communication by sending a request.

The server processes the request and returns a response.

### Basic Communication Process

```text
          CLIENT
             |
             |
             | HTTP REQUEST
             |
             v
          SERVER
             |
             |
       PROCESS REQUEST
             |
             |
             | HTTP RESPONSE
             |
             v
          CLIENT
```

### Example

A browser requests:

```text
GET /index.html HTTP/1.1
Host: example.com
```

The server may return:

```text
HTTP/1.1 200 OK
Content-Type: text/html

<html>
    <body>
        <h1>Welcome</h1>
    </body>
</html>
```

The client receives the response and processes the HTML document.

### Main Communication Components

| Component | Responsibility |
|---|---|
| Client | Sends HTTP requests |
| Server | Processes requests |
| Request | Describes the requested operation |
| Response | Communicates the result |
| Headers | Provide additional information |
| Body | Carries message content when present |

---

# 4. Client-Server Architecture

HTTP commonly operates through a client-server architecture.

## 4.1 Client

The client is the component that initiates an HTTP request.

Examples:

- Web browsers
- Mobile applications
- Command-line tools
- API clients
- Feroxbuster
- Burp Suite

## 4.2 Server

The server receives HTTP requests and generates responses.

Examples:

- Apache HTTP Server
- Nginx
- Microsoft IIS
- ASP.NET Core applications
- Node.js applications
- PHP applications

## 4.3 Example Architecture

```text
             HTTP CLIENTS
                  |
       +----------+----------+
       |          |          |
       v          v          v
    BROWSER     CURL     FEROXBUSTER
       |          |          |
       +----------+----------+
                  |
                  v
              HTTP SERVER
                  |
          +-------+-------+
          |       |       |
          v       v       v
         WEB     API    STATIC
         APP     APP    FILES
```

### Feroxbuster's Position

Feroxbuster acts as an HTTP client.

It sends requests to a specified web server and analyzes the returned responses.

It does not need to use the application's normal graphical interface.

Instead, it directly requests candidate resource paths.

---

# 5. HTTP Requests

An HTTP request is a message sent by a client to a server.

It describes the resource being requested and the operation the client wants to perform.

A request can contain:

- HTTP method
- Request target
- HTTP version
- Request headers
- Optional request body

### Example

```http
GET /admin HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
```

This request asks the server for the `/admin` resource.

### Important Request Components

| Component | Description |
|---|---|
| Method | Defines the requested operation |
| Path | Identifies the target resource |
| HTTP Version | Defines the protocol version |
| Host | Identifies the target host |
| User-Agent | Describes the client |
| Accept | Indicates acceptable response media types |

### Why Requests Matter in Content Discovery

Feroxbuster generates HTTP requests for candidate paths.

For example:

```text
/admin
/backup
/config
/uploads
/api
```

Each request allows the server to indicate how it handles that resource.

Understanding requests helps explain how Feroxbuster interacts with a web application.

---

# 6. HTTP Request Structure

An HTTP/1.1 request has a structured format.

### General Structure

```text
REQUEST LINE
HEADERS

OPTIONAL BODY
```

### Example

```http
GET /products HTTP/1.1
Host: example.com
User-Agent: Feroxbuster
Accept: */*
Connection: keep-alive

```

## 6.1 Request Line

The request line contains:

- HTTP method
- Request target
- HTTP version

Example:

```http
GET /products HTTP/1.1
```

Breakdown:

| Element | Value |
|---|---|
| Method | GET |
| Request Target | /products |
| Version | HTTP/1.1 |

## 6.2 Request Headers

Headers provide additional information about the request.

Example:

```http
Host: example.com
User-Agent: Feroxbuster
Accept: */*
```

## 6.3 Empty Line

An empty line separates the header section from the optional message body.

## 6.4 Request Body

Some HTTP methods commonly carry data in the request body.

For example, POST requests may contain form data or JSON.

Example:

```http
POST /api/login HTTP/1.1
Host: example.com
Content-Type: application/json

{
    "username": "student",
    "password": "example"
}
```

The example credentials are placeholders and must not be used as real credentials.

**Note:** The examples in this section use HTTP/1.1 textual formatting. HTTP/2 and HTTP/3 use different wire representations.

---

# 7. HTTP Methods

HTTP methods define the purpose of a request.

Different methods represent different operations against a resource.

The most commonly encountered methods include:

- GET
- HEAD
- POST
- PUT
- DELETE
- OPTIONS
- PATCH
- CONNECT
- TRACE

## 7.1 GET

GET requests a representation of a resource.

Example:

```http
GET /index.html HTTP/1.1
Host: example.com
```

Common use cases:

- Retrieving webpages.
- Downloading files.
- Requesting API data.
- Accessing application resources.

GET is the primary method commonly associated with web content discovery.

## 7.2 HEAD

HEAD works similarly to GET, but the server does not return response content.

Example:

```http
HEAD /index.html HTTP/1.1
Host: example.com
```

It can be useful when examining response headers without retrieving the complete resource representation.

## 7.3 POST

POST submits information for processing by the target resource.

Example:

```http
POST /api/users HTTP/1.1
Host: example.com
Content-Type: application/json

{
    "username": "student"
}
```

Common use cases:

- Form submissions.
- Authentication requests.
- Creating resources.
- Submitting application data.

## 7.4 PUT

PUT requests that the target resource be created or replaced with the supplied representation, according to the server's implementation.

Example:

```http
PUT /api/users/10 HTTP/1.1
Host: example.com
Content-Type: application/json

{
    "username": "updated-user"
}
```

## 7.5 DELETE

DELETE requests removal of the target resource's current association.

Example:

```http
DELETE /api/users/10 HTTP/1.1
Host: example.com
```

## 7.6 OPTIONS

OPTIONS requests information about communication options available for a resource.

Example:

```http
OPTIONS / HTTP/1.1
Host: example.com
```

A response may include:

```http
Allow: GET, HEAD, POST, OPTIONS
```

The Allow header describes methods currently supported by the resource.

## 7.7 PATCH

PATCH requests partial modification of a resource.

Example:

```http
PATCH /api/users/10 HTTP/1.1
Host: example.com
Content-Type: application/json

{
    "username": "new-name"
}
```

## 7.8 CONNECT

CONNECT establishes a tunnel to the server identified by the request target.

It is commonly associated with HTTP proxy communication.

## 7.9 TRACE

TRACE requests a message loop-back test along the communication path.

Its availability and security implications depend on server configuration.

### HTTP Method Comparison

| Method | Purpose |
|---|---|
| GET | Retrieve a resource |
| HEAD | Retrieve response metadata without content |
| POST | Submit information for processing |
| PUT | Create or replace resource state |
| DELETE | Remove resource association |
| OPTIONS | Discover communication options |
| PATCH | Partially modify a resource |
| CONNECT | Establish a tunnel |
| TRACE | Perform a message loop-back test |

### Safe and Idempotent Methods

HTTP methods also have important semantic properties.

**Safe methods** are intended to be read-only.

**Idempotent methods** have the same intended effect when the same request is performed multiple times.

| Method | Safe | Idempotent |
|---|---|---|
| GET | Yes | Yes |
| HEAD | Yes | Yes |
| OPTIONS | Yes | Yes |
| TRACE | Yes | Yes |
| PUT | No | Yes |
| DELETE | No | Yes |
| POST | No | No |
| PATCH | No | Not guaranteed |

**Important:** A method's semantic properties do not guarantee that every server implements it correctly.

### Feroxbuster Connection

Feroxbuster's normal content discovery workflow primarily uses GET requests.

Understanding other HTTP methods becomes useful when analyzing application behavior and performing additional authorized security testing.

---

# 8. HTTP Headers

HTTP headers provide additional information about requests and responses.

They communicate metadata, control information, authentication details, and content characteristics.

Headers consist of a field name and a field value.

### Example

```http
Host: example.com
User-Agent: Feroxbuster
Accept: */*
```

## 8.1 Request Headers

Request headers are sent by the client.

Common examples:

| Header | Purpose |
|---|---|
| Host | Identifies the target host in HTTP/1.1 |
| User-Agent | Identifies the client |
| Accept | Specifies acceptable media types |
| Authorization | Carries authentication credentials |
| Cookie | Sends stored cookies |
| Referer | Indicates the referring URL |
| Origin | Identifies the origin of a request |
| Content-Type | Describes request content |
| Content-Length | Indicates content length |

## 8.2 Response Headers

Response headers are sent by the server.

Common examples:

| Header | Purpose |
|---|---|
| Server | Identifies server software when disclosed |
| Content-Type | Describes response media type |
| Content-Length | Indicates content length |
| Location | Identifies a redirect target |
| Set-Cookie | Sends cookie information |
| Cache-Control | Defines caching directives |
| Allow | Lists supported methods |
| WWW-Authenticate | Describes an authentication challenge |

## 8.3 Why Headers Matter in Security Testing

Headers can reveal useful information about application behavior.

For example:

```http
Server: nginx
Content-Type: text/html
Location: /login
```

These headers may help identify:

- Server technology.
- Response format.
- Redirect behavior.
- Authentication requirements.
- Application configuration.

However, server identification headers can be modified or removed and should not be treated as definitive technology fingerprints.

## 8.4 Custom Headers with Feroxbuster

Feroxbuster supports sending custom HTTP headers.

Example:

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    -H "X-Custom-Header: Academy"
```

Multiple headers can be specified with repeated header options.

Custom headers can be useful when testing applications that require specific request metadata.

---

# 9. HTTP Request Body

The request body contains data sent from a client to a server.

It is commonly used with methods such as POST, PUT, and PATCH.

### Example: JSON Request Body

```http
POST /api/products HTTP/1.1
Host: example.com
Content-Type: application/json

{
    "name": "Keyboard",
    "price": 1200
}
```

The body contains the data submitted to the application.

## 9.1 Common Content Types

| Content-Type | Description |
|---|---|
| application/json | JSON data |
| application/x-www-form-urlencoded | URL-encoded form data |
| multipart/form-data | Multipart form submissions |
| text/plain | Plain text |
| text/html | HTML content |

## 9.2 Why Request Bodies Matter

Request bodies may contain:

- Login information.
- User input.
- Application data.
- API parameters.
- File upload content.

Feroxbuster's standard wordlist-based discovery does not require a custom request body for every candidate path.

Its main purpose is identifying resources through HTTP requests.

---

# 10. HTTP Responses

An HTTP response is the message returned by a server after processing a request.

It communicates the result of the requested operation.

A response may include:

- HTTP version.
- Status code.
- Response headers.
- Response body.

### Example

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 45

<html>
    <body>Welcome</body>
</html>
```

This response indicates that the server successfully processed the request.

## 10.1 Response Components

| Component | Description |
|---|---|
| HTTP Version | Protocol version |
| Status Code | Result of the request |
| Reason Phrase | Optional textual status description |
| Headers | Response metadata |
| Body | Returned resource content, when present |

## 10.2 Why Responses Matter in Feroxbuster

Feroxbuster examines server responses to determine which requested paths may be interesting.

For example:

```text
200 GET /admin
301 GET /uploads
403 GET /backup
404 GET /random
```

These results provide information about how the server handles each path.

The response must be interpreted in context.

---

# 11. HTTP Response Structure

An HTTP/1.1 response generally follows this structure:

```text
STATUS LINE
HEADERS

OPTIONAL BODY
```

### Example

```http
HTTP/1.1 200 OK
Server: nginx
Content-Type: text/html
Content-Length: 35

<h1>Welcome to the application</h1>
```

## 11.1 Status Line

The status line contains:

- HTTP version.
- Status code.
- Optional reason phrase.

Example:

```http
HTTP/1.1 200 OK
```

## 11.2 Response Headers

Example:

```http
Server: nginx
Content-Type: text/html
Content-Length: 35
```

These headers describe the response.

## 11.3 Empty Line

Separates response headers from response content.

## 11.4 Response Body

The body contains the returned resource representation when the response semantics allow one.

Example:

```html
<html>
    <body>
        <h1>Dashboard</h1>
    </body>
</html>
```

**Important:** Not every HTTP response contains a body. For example, responses to HEAD requests do not contain response content.

---

# 12. HTTP Status Codes

HTTP status codes communicate the result of an HTTP request.

They are three-digit numerical values.

The first digit identifies the general response category.

There are five main categories.

## 12.1 1xx - Informational

Indicates that the request was received and the communication process is continuing.

Examples:

| Code | Meaning |
|---|---|
| 100 | Continue |
| 101 | Switching Protocols |
| 103 | Early Hints |

## 12.2 2xx - Successful

Indicates that the request was successfully received and processed.

Examples:

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 202 | Accepted |
| 204 | No Content |
| 206 | Partial Content |

## 12.3 3xx - Redirection

Indicates that further action is required to complete the request.

Examples:

| Code | Meaning |
|---|---|
| 301 | Moved Permanently |
| 302 | Found |
| 303 | See Other |
| 304 | Not Modified |
| 307 | Temporary Redirect |
| 308 | Permanent Redirect |

## 12.4 4xx - Client Error

Indicates that the request cannot be fulfilled because of a problem attributed to the client request.

Examples:

| Code | Meaning |
|---|---|
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 408 | Request Timeout |
| 409 | Conflict |
| 410 | Gone |
| 429 | Too Many Requests |

## 12.5 5xx - Server Error

Indicates that the server failed to fulfill an apparently valid request.

Examples:

| Code | Meaning |
|---|---|
| 500 | Internal Server Error |
| 501 | Not Implemented |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

### Status Code Categories

```text
HTTP STATUS CODES
|
├── 1xx Informational
|
├── 2xx Successful
|
├── 3xx Redirection
|
├── 4xx Client Error
|
└── 5xx Server Error
```

### Feroxbuster and Status Codes

Status codes are among the most important pieces of information in web content discovery.

For example:

```text
200 GET /admin
301 GET /uploads
403 GET /config
404 GET /random
```

These responses provide initial clues about resource behavior.

However:

- 200 does not always mean a valid resource exists.
- 301 and 302 require redirect analysis.
- 403 may indicate a restricted resource.
- 404 may be affected by custom application behavior.
- 500 may indicate an application or server-side error.

Status codes must be interpreted together with response characteristics.

Detailed status code analysis is covered in:

`05_HTTP_Status_Codes.md`

---

# 13. HTTP Response Headers

Response headers provide information about the server's response.

They are particularly useful during reconnaissance and web application analysis.

### Example

```http
HTTP/1.1 200 OK
Server: Apache
Content-Type: text/html
Content-Length: 1500
Cache-Control: no-cache
```

## 13.1 Server

May identify the server software.

Example:

```http
Server: Apache
```

This information may assist technology identification.

## 13.2 Content-Type

Describes the media type of the returned content.

Example:

```http
Content-Type: application/json
```

## 13.3 Content-Length

Indicates the size of the message content in bytes when provided.

Example:

```http
Content-Length: 1500
```

## 13.4 Location

Identifies a URI reference associated with a redirect response.

Example:

```http
HTTP/1.1 302 Found
Location: /login
```

This indicates that the response directs the client to `/login`.

## 13.5 Set-Cookie

Allows a server to send cookie information to the client.

Example:

```http
Set-Cookie: session_id=example123; HttpOnly; Secure
```

The value is illustrative and not a real session credential.

## 13.6 Allow

Lists the methods supported by a resource.

Example:

```http
Allow: GET, HEAD, OPTIONS
```

### Why These Headers Matter

When investigating a discovered resource, response headers may help determine:

- Whether a redirect occurred.
- Which content type was returned.
- Whether cookies were set.
- Whether the server disclosed software information.
- Whether additional HTTP methods are supported.

---

# 14. HTTP Response Body

The response body contains the resource representation or other content returned by the server.

Examples include:

- HTML documents.
- JSON objects.
- XML documents.
- Images.
- Text files.
- Error pages.

### Example HTML Response

```html
<html>
    <head>
        <title>Admin Panel</title>
    </head>
    <body>
        <h1>Administration</h1>
    </body>
</html>
```

### Example JSON Response

```json
{
    "status": "success",
    "message": "Welcome"
}
```

## 14.1 Response Size

Response size can provide useful information during content discovery.

For example:

```text
/admin       2500 bytes
/backup      1500 bytes
/random      2500 bytes
```

If nonexistent paths consistently return the same response size, it may indicate a custom error page.

## 14.2 Response Similarity

Different requested paths may return identical or nearly identical content.

This can happen when an application uses:

- Custom 404 pages.
- Single-page application routing.
- Wildcard responses.
- Generic error handlers.

Response size, word count, line count, and content analysis can help distinguish these cases.

This becomes particularly important when learning Feroxbuster filtering.

---

# 15. HTTP vs HTTPS

HTTP and HTTPS are both used for web communication.

The main difference is that HTTPS protects HTTP communication using TLS.

## 15.1 HTTP

HTTP does not inherently provide transport encryption.

Example:

```text
http://example.com
```

Data transmitted without additional protection can potentially be observed or modified by an attacker positioned on the communication path.

## 15.2 HTTPS

HTTPS is HTTP communication protected using TLS.

Example:

```text
https://example.com
```

TLS provides:

- Encryption.
- Integrity protection.
- Server authentication through certificates.
- Optional client authentication.

## 15.3 Comparison

| Feature | HTTP | HTTPS |
|---|---|---|
| TLS protection | No | Yes |
| Encryption | Not provided by HTTP itself | Yes |
| Integrity protection | Not provided by HTTP itself | Yes |
| Certificate-based server authentication | No | Yes |
| Common port | 80 | 443 |

## 15.4 Feroxbuster with HTTPS

Feroxbuster supports HTTPS targets.

Example:

```bash
feroxbuster \
    -u https://example.com
```

For local training environments with self-signed certificates, TLS verification settings may need special consideration.

Certificate verification should remain enabled during normal security assessments.

**Important:** HTTPS protects communication in transit. It does not automatically make the web application secure.

---

# 16. HTTP Versions

HTTP has evolved through several protocol versions.

Understanding the differences helps explain how modern web applications communicate.

## 16.1 HTTP/1.1

HTTP/1.1 uses a textual message format and supports persistent connections.

Example request:

```http
GET / HTTP/1.1
Host: example.com
```

## 16.2 HTTP/2

HTTP/2 introduces binary framing and multiplexing.

Multiple streams can be managed over a single connection.

It also uses HPACK header compression.

## 16.3 HTTP/3

HTTP/3 uses QUIC instead of TCP.

It uses QPACK for header compression and incorporates TLS 1.3 into the QUIC transport.

### Why This Matters

The protocol version can affect:

- Connection management.
- Request concurrency.
- Header representation.
- Network performance.
- Compatibility with intermediaries.

However, the fundamental meaning of HTTP methods, status codes, and headers remains based on HTTP semantics.

---

# 17. Stateless Nature of HTTP

HTTP is fundamentally a stateless protocol.

This means that each request is interpreted independently at the protocol level.

The server does not automatically remember previous requests simply because they came from the same client.

### Example

A client sends:

```http
GET / HTTP/1.1
Host: example.com
```

Then it sends:

```http
GET /dashboard HTTP/1.1
Host: example.com
```

HTTP itself does not automatically associate these two requests with the same authenticated user.

Applications implement additional mechanisms to maintain state.

Common mechanisms include:

- Cookies.
- Session identifiers.
- Authentication tokens.
- Server-side session storage.

### Why Is This Important?

Some web application resources require authentication.

Without the appropriate session or authentication information, a request may return:

```text
401 Unauthorized
```

or:

```text
403 Forbidden
```

Understanding stateless communication is essential when investigating authenticated application areas.

---

# 18. Cookies and Sessions

Cookies and sessions are commonly used to maintain application state.

## 18.1 Cookies

A cookie is data stored by a client and sent with subsequent matching requests according to its attributes and scope.

Example response:

```http
HTTP/1.1 200 OK
Set-Cookie: session_id=example123; HttpOnly; Secure
```

The client may subsequently send:

```http
GET /dashboard HTTP/1.1
Host: example.com
Cookie: session_id=example123
```

## 18.2 Sessions

A session is an application-level mechanism used to associate multiple requests with a particular client or authenticated user.

A session identifier is often stored in a cookie.

The server uses that identifier to retrieve the corresponding session state.

## 18.3 Authentication Headers

Applications may also use token-based authentication.

Example:

```http
Authorization: Bearer <TOKEN>
```

The token is sent as part of the request headers.

## 18.4 Feroxbuster Authentication Support

Feroxbuster can send custom headers and cookies during discovery.

Example:

```bash
feroxbuster \
    -u http://127.0.0.1:8080 \
    -H "Authorization: Bearer <TOKEN>"
```

This can be useful when authorized testing requires access to authenticated application resources.

Protect authentication tokens and never publish real credentials in course examples or scan reports.

Detailed authentication configuration is covered in:

`18_Authentication_Headers_and_Cookies.md`

---

# 19. HTTP and Web Content Discovery

HTTP is the foundation of automated web content discovery.

Feroxbuster uses HTTP communication to test potential resource paths.

Consider the following wordlist:

```text
admin
backup
config
dashboard
uploads
```

Feroxbuster combines these entries with the target URL.

Generated candidate URLs:

```text
http://127.0.0.1:8080/admin
http://127.0.0.1:8080/backup
http://127.0.0.1:8080/config
http://127.0.0.1:8080/dashboard
http://127.0.0.1:8080/uploads
```

Each candidate is requested from the server.

The server returns HTTP responses.

Feroxbuster then evaluates the responses according to its scanning and filtering configuration.

### Example Response Analysis

| Requested Path | Response | Initial Observation |
|---|---|---|
| `/admin` | 200 | Successful response |
| `/backup` | 403 | Access denied |
| `/config` | 404 | Resource not found response |
| `/dashboard` | 302 | Redirect response |
| `/uploads` | 301 | Permanent redirect |

The findings can be investigated further.

### Important Relationship

```text
WORDLIST
   |
   v
GENERATED URL
   |
   v
HTTP REQUEST
   |
   v
WEB SERVER
   |
   v
HTTP RESPONSE
   |
   v
RESPONSE ANALYSIS
   |
   v
RESOURCE DISCOVERY
```

Without HTTP request-response communication, Feroxbuster could not perform its primary discovery function.

---

# 20. How Feroxbuster Uses HTTP

Feroxbuster operates as an HTTP client and automates the resource discovery process.

Its workflow can be understood through several stages.

## 20.1 Target Configuration

The user specifies the target URL.

```bash
feroxbuster -u http://127.0.0.1:8080
```

## 20.2 Request Generation

Candidate paths are generated from the wordlist.

Example:

```text
/admin
/backup
/config
```

## 20.3 HTTP Request Execution

Feroxbuster sends requests to the target server.

The default discovery workflow primarily uses GET requests.

## 20.4 Response Collection

The server returns responses containing information such as:

- Status code.
- Response headers.
- Response content.
- Response size.
- Redirect information.

## 20.5 Response Evaluation

Feroxbuster evaluates responses according to the configured scanning and filtering behavior.

## 20.6 Recursive Discovery

When eligible directories are discovered, Feroxbuster can initiate additional scans.

## 20.7 Result Presentation

The findings are displayed in the terminal or saved to an output file.

### Complete Workflow

```text
             TARGET URL
                  |
                  v
            LOAD WORDLIST
                  |
                  v
          GENERATE CANDIDATE PATHS
                  |
                  v
           CREATE HTTP REQUESTS
                  |
                  v
            SEND HTTP REQUESTS
                  |
                  v
            RECEIVE RESPONSES
                  |
                  v
            ANALYZE HTTP DATA
                  |
          +-------+-------+
          |               |
          v               v
      FILTERING       DISCOVERY
          |               |
          +-------+-------+
                  |
                  v
          RECURSIVE SCANNING
                  |
                  v
           DISPLAY RESULTS
```

---

# 21. Practical HTTP Analysis

In this section, we will inspect HTTP communication using command-line tools.

All examples use a local application.

## 21.1 Inspect an HTTP Response

Execute:

```bash
curl -I http://127.0.0.1:8080
```

The `-I` option sends a HEAD request and displays response headers.

Example output:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1024
Server: nginx
```

Observe:

- Status code.
- Content type.
- Content length.
- Server information.

## 21.2 Retrieve a Complete Response

Execute:

```bash
curl -i http://127.0.0.1:8080
```

The `-i` option includes response headers in the output.

Unlike `-I`, this performs a GET request.

## 21.3 Display Detailed Communication Information

Execute:

```bash
curl -v http://127.0.0.1:8080
```

Verbose mode provides additional information about the request and connection.

It is useful for understanding:

- Connection establishment.
- Request headers.
- Response headers.
- Protocol behavior.
- Connection errors.

## 21.4 Inspect a Specific Resource

Execute:

```bash
curl -i http://127.0.0.1:8080/admin
```

Observe the returned status code and response content.

## 21.5 Follow Redirects

Execute:

```bash
curl -L -i http://127.0.0.1:8080
```

The `-L` option instructs curl to follow redirects.

Compare the response with the previous request.

## 21.6 Send a Custom Header

Execute:

```bash
curl \
    -H "X-Custom-Header: Academy" \
    http://127.0.0.1:8080
```

This sends a custom HTTP header.

## 21.7 Inspect HTTP Methods

Execute:

```bash
curl -X OPTIONS -i http://127.0.0.1:8080
```

Observe whether the server returns an Allow header.

**Note:** Server behavior and supported methods depend on application configuration.

---

# 22. Common Mistakes

Understanding HTTP requires careful interpretation of requests and responses.

The following mistakes are common among beginners.

## 22.1 Assuming Every 200 Response Is Valid

A server may return a generic page with status code 200 for nonexistent paths.

Always compare response behavior.

## 22.2 Confusing 401 and 403

401 indicates that valid authentication credentials are missing or not accepted.

403 indicates that the server understood the request but refuses to fulfill it.

These responses are not interchangeable.

## 22.3 Ignoring Redirects

A 301 or 302 response may reveal additional application behavior.

Always examine the Location header when investigating redirects.

## 22.4 Assuming HTTPS Means Secure Application

HTTPS protects communication in transit.

It does not prevent vulnerabilities such as:

- SQL injection.
- Cross-site scripting.
- Broken access control.
- Authentication flaws.
- Insecure application logic.

## 22.5 Confusing Headers and Body

Headers provide message metadata and control information.

The body carries message content when present.

They serve different purposes.

## 22.6 Ignoring Cookies

Cookies may contain session identifiers and other application state information.

They can influence whether a resource is accessible.

## 22.7 Treating Status Codes as Definitive Proof

A status code alone cannot always establish whether a resource exists.

Additional response analysis is necessary.

---

# 23. Best Practices

Follow these practices when analyzing HTTP communication.

### Request Analysis

- Identify the HTTP method.
- Examine the target URL.
- Review request headers.
- Understand authentication requirements.
- Inspect request bodies when relevant.

### Response Analysis

- Examine the status code.
- Review response headers.
- Inspect redirect destinations.
- Compare response sizes.
- Analyze response content.
- Identify unusual server behavior.

### Security Testing

- Use authorized targets.
- Protect session cookies and tokens.
- Avoid sending unnecessary state-changing requests.
- Monitor server responses.
- Validate discoveries before reporting.
- Document important observations.

### Feroxbuster Usage

- Understand the target application.
- Use appropriate wordlists.
- Monitor HTTP response behavior.
- Investigate unexpected status codes.
- Understand filtering before applying it.
- Control request volume.
- Validate potentially interesting resources.

---

# 24. Summary

HTTP is the communication protocol that allows clients and servers to exchange requests and responses.

It is fundamental to understanding web application behavior and automated content discovery.

In this lesson, we covered:

- HTTP fundamentals.
- The evolution of HTTP.
- Client-server communication.
- HTTP request structure.
- HTTP methods.
- Request headers.
- Request bodies.
- HTTP response structure.
- Status codes.
- Response headers.
- Response bodies.
- HTTP and HTTPS.
- HTTP versions.
- Stateless communication.
- Cookies and sessions.
- Feroxbuster's HTTP communication workflow.
- Practical HTTP analysis using curl.

### Key Takeaways

✓ HTTP is an application-layer protocol.

✓ HTTP follows a request-response communication model.

✓ Feroxbuster acts as an HTTP client.

✓ GET is the primary method used in its standard discovery workflow.

✓ Headers provide additional request and response information.

✓ Response bodies contain returned resource content when present.

✓ Status codes describe the result of HTTP requests.

✓ HTTPS protects HTTP communication using TLS.

✓ HTTP is fundamentally stateless.

✓ Cookies and sessions help applications maintain state.

✓ Response analysis is essential for accurate content discovery.

✓ HTTP knowledge is necessary for effective Feroxbuster usage.

---

# What's Next?

In the next lesson, we will explore URLs, paths, and endpoints.

You will learn:

- What a URL is.
- URL structure and components.
- Schemes and hosts.
- Ports and paths.
- Query parameters.
- URL fragments.
- Directories and nested paths.
- The difference between files and endpoints.
- URL normalization.
- How Feroxbuster constructs candidate URLs.
- Common URL-related mistakes during content discovery.

**Next Lesson:** `04_URLs_Paths_and_Endpoints.md`

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Improve
</p>
