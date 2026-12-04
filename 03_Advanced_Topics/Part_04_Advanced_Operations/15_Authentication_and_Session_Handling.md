
# 15. Authentication and Session Handling

## Introduction

Modern web applications frequently restrict access to resources behind authentication mechanisms.

A directory or file may exist on a server but remain inaccessible to unauthenticated users.

Feroxbuster supports authenticated scanning by allowing custom HTTP headers, cookies, query parameters, and request templates.

Understanding these mechanisms is essential when performing authorized security assessments against applications that require a valid session.

This lesson explores how to configure authentication-related requests and how to recognize common session-handling problems.

## Learning Objectives

By the end of this lesson, you will be able to:

- Understand authentication and session-based access.
- Pass authentication headers to Feroxbuster.
- Use cookies to maintain an authenticated session.
- Work with bearer tokens and API keys.
- Understand request files and custom HTTP requests.
- Recognize session expiration and authentication failures.
- Troubleshoot authenticated scanning.

---

## 1. Understanding Authentication

Authentication is the process of verifying a user's identity.

Common authentication mechanisms include:

| Mechanism | Description |
|---|---|
| Session Cookies | Browser or client stores a session identifier |
| Bearer Tokens | Token is sent through the Authorization header |
| Basic Authentication | Username and password are encoded in an HTTP header |
| API Keys | A key identifies or authorizes a client |
| Client Certificates | TLS client authentication using certificates |

Feroxbuster does not automatically log in to an application through every possible authentication workflow.

Instead, you can provide the necessary request information using its supported options.

### Authentication vs. Authorization

These concepts are different:

- **Authentication:** Who are you?
- **Authorization:** What are you allowed to access?

A successful login does not necessarily mean that every endpoint is accessible.

---

## 2. Custom HTTP Headers

The `-H` or `--headers` option allows you to specify HTTP headers used in requests.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -H "X-API-Key: lab-example-key"
```

This example sends an API key through a custom HTTP header.

### Multiple Headers

You can specify multiple headers:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -H "Accept: application/json" \
  -H "X-API-Key: lab-example-key" \
  -H "X-Client: security-assessment"
```

### Authorization Header

Many applications use the `Authorization` header.

For example, a bearer token:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -H "Authorization: Bearer YOUR_TOKEN"
```

The token must be valid for the target application.

An invalid or expired token may cause the server to return an authentication error.

---

## 3. Cookie-Based Authentication

Cookies are frequently used to maintain authenticated sessions.

After a successful login, an application may issue a session cookie.

Example:

```http
Set-Cookie: session_id=example-session-value; HttpOnly; Secure
```

The client sends the cookie in subsequent requests:

```http
Cookie: session_id=example-session-value
```

Feroxbuster supports cookies through `-b` or `--cookies`.

### Basic Cookie Example

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -b "session_id=example-session-value"
```

### Multiple Cookies

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -b "session_id=example-session-value" \
  -b "theme=dark"
```

Cookies can be useful when scanning applications that require an authenticated session.

### Important Consideration

A cookie is not necessarily permanent.

It may become invalid because of:

- Session expiration.
- Logout.
- Server-side session invalidation.
- Password changes.
- Session rotation.
- Security policy enforcement.

A scan that starts with a valid cookie may later encounter authentication failures.

---

## 4. Bearer Tokens and API Authentication

REST APIs commonly use bearer tokens.

Example HTTP request:

```http
GET /api/profile HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer example-token
Accept: application/json
```

The equivalent Feroxbuster configuration:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -H "Authorization: Bearer example-token" \
  -H "Accept: application/json"
```

### Token-Based Authentication Problems

Possible problems include:

| Problem | Possible result |
|---|---|
| Expired token | 401 Unauthorized |
| Invalid token | 401 Unauthorized |
| Insufficient permissions | 403 Forbidden |
| Missing authorization header | Authentication failure |
| Incorrect token format | Authentication failure |

Do not assume every 401 or 403 response means the resource does not exist.

The server may be denying access to an existing endpoint.

---

## 5. Basic Authentication

HTTP Basic Authentication sends credentials through the `Authorization` header.

Example:

```http
Authorization: Basic dXNlcjpwYXNzd29yZA==
```

The value is Base64-encoded credentials.

Base64 is an encoding format, not encryption.

Feroxbuster does not require a dedicated username/password option for this workflow. You can provide the required header directly.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -H "Authorization: Basic BASE64_ENCODED_CREDENTIALS"
```

Only use credentials belonging to an authorized test account.

For real applications, use HTTPS to protect credentials in transit.

---

## 6. Request Files

Feroxbuster supports `--request-file`, which allows a raw HTTP request file to be used as a template for requests.

This can be useful when you need more control over request construction.

Example request file:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: Feroxbuster-Lab
Accept: */*
X-API-Key: lab-example-key
```

Run:

```bash
feroxbuster \
  --request-file request.txt \
  -w wordlist.txt
```

The request file is useful when the target requires a specific request structure.

### When to Use It

Consider a request file when:

- The application requires custom headers.
- You need a specific HTTP request template.
- The target uses a non-standard request configuration.
- You want to reproduce a request captured during authorized testing.

### Important

A request file is a request template. It does not automatically perform an interactive login or refresh an expired session.

---

## 7. Query Parameters and Authentication

Some applications use query parameters for tokens or access keys.

Feroxbuster supports the `-Q` or `--query` option.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -Q "token=example-token"
```

Multiple query parameters:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -Q "token=example-token" \
  -Q "client=lab"
```

Query parameters are not the preferred place for sensitive credentials because URLs may be recorded in logs, browser history, and monitoring systems.

Use the authentication mechanism required by the application.

---

## 8. Session Expiration and Authentication Failures

A session may be valid at the beginning of a scan but invalid later.

Consider this example:

```text
Request 1  -> 200 OK
Request 2  -> 200 OK
Request 3  -> 200 OK
Request 4  -> 401 Unauthorized
Request 5  -> 401 Unauthorized
```

This pattern may indicate that the session expired or was invalidated.

### Common Symptoms

- Unexpected 401 responses.
- Unexpected 403 responses.
- Redirects to a login page.
- Identical response sizes for many endpoints.
- Authentication pages appearing as discovery results.
- Different behavior between browser and scanner.

### Troubleshooting Process

1. Verify that the original login session is valid.
2. Inspect the request headers.
3. Check whether the required cookies are present.
4. Compare the scanner request with a known successful request.
5. Inspect redirects and response bodies.
6. Verify whether the application requires additional headers.
7. Confirm whether the session has expired.

Do not treat every authentication failure as a filtering problem.

---

## 9. Working with Burp Suite

Burp Suite can help inspect and reproduce authenticated HTTP requests.

A practical workflow:

1. Log in to your authorized test application.
2. Capture a successful request in Burp Suite.
3. Inspect its headers and cookies.
4. Identify the authentication mechanism.
5. Reproduce the required request information in Feroxbuster.
6. Compare the responses.

### Example: Using a Captured Cookie

Suppose Burp captures:

```http
GET /dashboard HTTP/1.1
Host: 127.0.0.1:8000
Cookie: session_id=lab-session
Accept: text/html
```

Configure Feroxbuster:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -b "session_id=lab-session" \
  -H "Accept: text/html"
```

### Burp Proxy Integration

Feroxbuster can send requests through Burp Suite:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --proxy http://127.0.0.1:8080
```

For a convenient Burp configuration, Feroxbuster also provides:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --burp
```

The `--burp` option configures the proxy as `http://127.0.0.1:8080` and enables insecure TLS certificate validation.

Use this only in an appropriate testing environment.

---

## 10. Authentication and HTTP Methods

Some applications expose resources through methods other than GET.

Feroxbuster supports custom HTTP methods through `-m` or `--methods`.

Example:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -m GET POST
```

You can combine this with authentication headers:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -m GET POST \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### POST Requests

Feroxbuster supports request bodies through `--data`.

For JSON data:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --data-json '{"mode":"lab"}'
```

For URL-encoded data:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --data-urlencoded "mode=lab"
```

These composite options configure the appropriate POST method and Content-Type header.

Use request bodies only when they are appropriate for the authorized application and the intended test.

---

## 11. Common Mistakes

### Mistake 1: Using an Expired Cookie

An expired cookie may cause the scanner to receive login pages instead of protected resources.

**Better approach:** Verify the session before scanning.

### Mistake 2: Forgetting the Authorization Header

A token may be valid but never reach the application.

**Better approach:** Compare the scanner request with a known successful request.

### Mistake 3: Confusing 401 and 403

These status codes represent different access conditions.

**Better approach:** Inspect the response body and application behavior.

### Mistake 4: Assuming Feroxbuster Performs Login Automatically

Supplying a cookie or token does not implement a complete login workflow.

**Better approach:** Obtain valid authentication data through the authorized application's login process.

### Mistake 5: Exposing Credentials

Putting real credentials directly into shell commands may expose them through shell history or process inspection.

**Better approach:** Use dedicated test credentials and appropriate secret-handling practices. Avoid committing tokens or cookies to Git repositories.

### Mistake 6: Ignoring Redirects

An authenticated request may redirect to a login page.

**Better approach:** Inspect redirect behavior and test with `-r` when following redirects is appropriate.

---

## 12. Best Practices

1. Use dedicated test accounts.
2. Verify authentication before starting a large scan.
3. Prefer HTTPS for transmitting credentials.
4. Avoid committing tokens and cookies to source control.
5. Use `-H` for custom headers.
6. Use `-b` for cookies.
7. Use `--request-file` when a request template is necessary.
8. Inspect 401 and 403 responses instead of automatically discarding them.
9. Monitor session expiration during long scans.
10. Use Burp Suite to compare successful and unsuccessful requests.
11. Follow the application's authentication and authorization policies.
12. Keep authentication data out of screenshots and public reports.

---

## 13. Practical Labs

Perform these exercises using a local application that you own or have explicit permission to test.

### Lab 1: Custom Header Authentication

Create or use a local endpoint that expects an API key in a custom header.

Run a scan without the header:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt
```

Then provide the expected header:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -H "X-API-Key: lab-example-key"
```

Compare the results.

**Question:** What changed after providing the required header?

### Lab 2: Cookie Authentication

Use a local application with session-based authentication.

First, obtain a valid test session through the normal login process.

Then run:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -b "session_id=lab-session"
```

Compare the results with an unauthenticated scan.

**Question:** Why might the same endpoint return different responses depending on the cookie?

### Lab 3: Bearer Token Authentication

Configure a local API to require a bearer token.

Run:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -H "Authorization: Bearer lab-token"
```

Then test with an invalid token.

**Question:** What response differences can you observe?

### Lab 4: Burp Request Analysis

1. Open your local test application.
2. Capture an authenticated request in Burp Suite.
3. Inspect its headers and cookies.
4. Reproduce the relevant request configuration in Feroxbuster.
5. Compare the responses.

**Question:** Which request details were necessary to reproduce the authenticated behavior?

---

## 14. Knowledge Check

1. What is the difference between authentication and authorization?
2. Which option sends custom HTTP headers?
3. Which option sends cookies?
4. How can you provide a bearer token?
5. What is the purpose of `--request-file`?
6. Does providing a cookie automatically implement a login workflow?
7. What can an unexpected 401 response indicate?
8. Why might a valid session stop working during a scan?
9. What does the `--burp` option configure?
10. Why should authentication data never be committed to a public repository?

---

## 15. Lesson Summary

In this lesson, you explored authenticated directory and file discovery with Feroxbuster.

Key concepts:

- `-H` sends custom HTTP headers.
- `-b` sends cookies.
- Bearer tokens can be supplied through the Authorization header.
- `--request-file` provides a raw HTTP request template.
- `-Q` adds query parameters.
- `-m` configures HTTP methods.
- `--data-json` and `--data-urlencoded` configure POST request bodies and their Content-Type.
- `--proxy` and `--burp` support proxy integration.
- Session expiration can cause authentication failures during scanning.

The important lesson is that authenticated scanning depends on reproducing the application's required request context accurately.

---

## References

- [Feroxbuster Command-Line Documentation](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster GitHub Repository](https://github.com/epi052/feroxbuster)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)

---

## Next Lesson

**16. Proxy and Network Integration**

You will learn how to route Feroxbuster traffic through proxies, integrate it with network inspection tools, and understand the role of proxy-based traffic analysis.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
