
# Lesson 20 — Authentication, Cookies, and Session-Based Scanning

## 1. Learning Objectives

By the end of this lesson, you will be able to:

- Understand authentication and session management.
- Explain the difference between authentication and authorization.
- Understand how cookies maintain authenticated sessions.
- Use Feroxbuster to send authenticated requests.
- Configure session cookies with `-b` / `--cookies`.
- Pass authentication tokens through custom headers.
- Recognize session expiration and authentication failures.
- Compare authenticated and unauthenticated content discovery.
- Build a local authentication lab to inspect session-based requests.

---

## 2. Authentication vs. Authorization

Authentication and authorization are related but different concepts.

### Authentication

Authentication answers:

**Who are you?**

An application may authenticate a user using:

- Username and password.
- Session cookies.
- Bearer tokens.
- API keys.
- Multi-factor authentication.

Example:

```text
Username: testuser
Password: ********
```

After successful authentication, the application may create a session for the user.

### Authorization

Authorization answers:

**What are you allowed to access?**

For example:

| User Role | Permissions |
|---|---|
| Guest | Public pages |
| User | Dashboard and profile |
| Moderator | User management |
| Administrator | Administrative functions |

A user can be successfully authenticated but still lack permission to access a particular resource.

### Why Does This Matter for Feroxbuster?

Imagine the following application:

```text
Unauthenticated request:

GET /dashboard → 302 Redirect to /login

Authenticated request:

GET /dashboard → 200 OK
```

The same endpoint produces different responses depending on the authentication context.

If you scan without valid credentials, you may only discover publicly accessible content.

---

## 3. Understanding Web Sessions

A session allows an application to recognize a user across multiple HTTP requests.

HTTP itself is stateless: each request is independent unless the application uses a mechanism to associate requests with the same user.

A common solution is session-based authentication.

### Typical Session Workflow

```text
1. User submits login credentials
              |
              v
2. Server validates credentials
              |
              v
3. Server creates a session
              |
              v
4. Server sends a session cookie
              |
              v
5. Browser stores the cookie
              |
              v
6. Browser sends cookie with future requests
              |
              v
7. Server identifies the session
              |
              v
8. Application returns authorized content
```

### Example Login Response

```http
HTTP/1.1 200 OK
Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Lax
```

The browser stores the cookie.

Subsequent requests may contain:

```http
GET /dashboard HTTP/1.1
Host: example.test
Cookie: session_id=abc123
```

The server uses the session identifier to associate the request with an authenticated user.

### Important Cookie Attributes

| Attribute | Purpose |
|---|---|
| HttpOnly | Prevents JavaScript from reading the cookie |
| Secure | Restricts cookie transmission to secure connections |
| SameSite | Controls cross-site cookie sending behavior |
| Path | Limits the URL paths for which the cookie is sent |
| Domain | Controls which hosts can receive the cookie |
| Expires / Max-Age | Controls cookie lifetime |

These attributes are important when evaluating session security.

---

## 4. Session Cookies and Feroxbuster

Feroxbuster can send cookies with its HTTP requests.

The relevant options are:

| Option | Description |
|---|---|
| `-b` | Short form for cookies |
| `--cookies` | Long form for cookies |

### Basic Example

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -b "session_id=local-test-session"
```

Feroxbuster sends the cookie with its requests.

Equivalent long form:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --cookies "session_id=local-test-session"
```

### Multiple Cookies

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -b "session_id=local-test-session" \
  -b "theme=dark"
```

Multiple cookie values can be supplied.

Feroxbuster also accepts multiple cookie pairs separated by semicolons:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -b "session_id=local-test-session; theme=dark"
```

### What Does Feroxbuster Do With These Cookies?

It includes the supplied cookie values in requests.

For example:

```http
GET /dashboard HTTP/1.1
Host: 127.0.0.1:8000
Cookie: session_id=local-test-session
```

**Important:** Feroxbuster does not log into the application automatically just because you provide a cookie option.

You must obtain a valid session through an authorized authentication process.

---

## 5. Authentication Through Custom Headers

Not every application uses session cookies.

Many APIs use bearer tokens.

Example:

```http
GET /api/users HTTP/1.1
Host: api.example.test
Authorization: Bearer example-token
```

You can supply this header using `-H`.

### Example

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -H "Authorization: Bearer local-test-token"
```

The request includes:

```http
Authorization: Bearer local-test-token
```

### API Key Example

Some applications use a custom API key header:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -H "X-API-Key: local-test-key"
```

### Cookie vs. Bearer Token

| Feature | Session Cookie | Bearer Token |
|---|---|---|
| Common use | Browser-based applications | APIs and web services |
| Header | `Cookie` | `Authorization` |
| Example | `session_id=abc123` | `Bearer token123` |
| Validation | Server-side session lookup is common | Token validation |
| Expiration | Session or cookie expiration | Token expiration or revocation |

Both mechanisms can provide authenticated access.

The implementation details depend on the application.

---

## 6. Authentication State and Response Differences

When testing authenticated applications, response differences are important.

Consider these examples:

### Unauthenticated Request

```http
GET /admin HTTP/1.1
Host: example.test
```

Response:

```http
HTTP/1.1 302 Found
Location: /login
```

### Authenticated Request

```http
GET /admin HTTP/1.1
Host: example.test
Cookie: session_id=valid-session
```

Response:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

The second request may expose administrative content.

### Common Authentication-Related Responses

| Status Code | Possible Meaning |
|---|---|
| 200 | Request succeeded; does not necessarily prove authorization |
| 302 | Redirect to login or another destination |
| 401 | Authentication is required or credentials are invalid |
| 403 | Request is understood but access is forbidden |
| 404 | Resource does not exist or is intentionally concealed |
| 419 | Some frameworks use this for expired sessions or CSRF-related failures |

Do not interpret status codes in isolation.

Applications can implement authentication and access control differently.

### A Critical Distinction

A `200 OK` response does not automatically mean the user has access to the intended resource.

Some applications return a login page with status `200`.

Always inspect:

- Response body.
- Redirect destination.
- Page title.
- Authentication indicators.
- Expected resource content.

---

## 7. Session Expiration

Sessions usually have a limited lifetime.

A session may become invalid because:

- The user logged out.
- The session expired.
- The server invalidated it.
- The application rotated the session identifier.
- The account was disabled.
- The session was revoked.

### Example

Initially:

```text
Cookie: session_id=valid-session
Response: 200 OK
```

After expiration:

```text
Cookie: session_id=expired-session
Response: 302 Redirect to /login
```

This can affect a long-running content discovery scan.

### How to Recognize Session Expiration

Look for:

- A sudden increase in redirects to login pages.
- Repeated `401` or `403` responses.
- Login page content appearing where application content was expected.
- A change in response size.
- A change in response body.

### Best Practice

Before interpreting scan results, verify that the session is still valid.

If the session expires during testing, do not treat subsequent responses as reliable authenticated results.

---

## 8. Authenticated and Unauthenticated Scanning

Comparing both authentication states can reveal differences in application exposure.

### Unauthenticated Scan

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -n
```

### Authenticated Scan

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -b "session_id=local-test-session" \
  -n
```

### Comparison

| Resource | Unauthenticated | Authenticated |
|---|---|---|
| `/` | 200 | 200 |
| `/login` | 200 | 200 |
| `/dashboard` | 302 | 200 |
| `/profile` | 302 | 200 |
| `/admin` | 403 | 403 |

This is an illustrative example.

Your results will depend on the application's access-control implementation.

### Why Compare Both?

You can identify:

- Publicly accessible resources.
- Authenticated-only resources.
- Role-restricted endpoints.
- Unexpectedly accessible pages.
- Different application behavior based on session state.

---

## 9. Practical Lab — Build a Session-Based Application

In this lab, you will create a local Python server that distinguishes between authenticated and unauthenticated requests.

The lab uses a fixed session value for learning purposes. It is not production authentication.

All requests remain on localhost.

### Step 1 — Create the Server

Create a file named:

```text
session_lab.py
```

Add the following code:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
from http.cookies import SimpleCookie

VALID_SESSION = "local-test-session"


class SessionLabHandler(BaseHTTPRequestHandler):

    def get_session(self):
        cookie_header = self.headers.get("Cookie", "")

        cookies = SimpleCookie()
        cookies.load(cookie_header)

        if "session_id" not in cookies:
            return None

        return cookies["session_id"].value

    def send_text(self, status, message, headers=None):
        self.send_response(status)

        self.send_header(
            "Content-Type",
            "text/plain; charset=utf-8"
        )

        if headers:
            for name, value in headers.items():
                self.send_header(name, value)

        self.end_headers()
        self.wfile.write(message.encode("utf-8"))

    def do_GET(self):

        session = self.get_session()
        authenticated = session == VALID_SESSION

        print("\n========== REQUEST ==========")
        print("Path:", self.path)
        print("Cookie:", self.headers.get("Cookie"))
        print("Authenticated:", authenticated)
        print("=============================\n")

        if self.path == "/":
            self.send_text(
                200,
                "Public homepage"
            )

        elif self.path == "/login":
            self.send_text(
                200,
                "Login page - use the local test session for this lab"
            )

        elif self.path == "/dashboard":

            if authenticated:
                self.send_text(
                    200,
                    "Authenticated dashboard"
                )
            else:
                self.send_text(
                    302,
                    "Authentication required",
                    {"Location": "/login"}
                )

        elif self.path == "/profile":

            if authenticated:
                self.send_text(
                    200,
                    "Authenticated user profile"
                )
            else:
                self.send_text(
                    302,
                    "Authentication required",
                    {"Location": "/login"}
                )

        elif self.path == "/admin":

            if authenticated:
                self.send_text(
                    403,
                    "Administrator role required"
                )
            else:
                self.send_text(
                    302,
                    "Authentication required",
                    {"Location": "/login"}
                )

        else:
            self.send_text(
                404,
                "Not Found"
            )


server = HTTPServer(
    ("127.0.0.1", 8000),
    SessionLabHandler
)

print("Session Lab running at http://127.0.0.1:8000")

server.serve_forever()
```

### Step 2 — Start the Server

```bash
python session_lab.py
```

Expected output:

```text
Session Lab running at http://127.0.0.1:8000
```

### Step 3 — Test Without Authentication

Open another terminal.

Run:

```bash
curl -i http://127.0.0.1:8000/dashboard
```

Expected response:

```http
HTTP/1.0 302 Found
Location: /login
```

The server redirects unauthenticated requests.

### Step 4 — Test With an Invalid Session

```bash
curl -i \
  -H "Cookie: session_id=invalid-session" \
  http://127.0.0.1:8000/dashboard
```

The request should still be redirected to the login page.

### Step 5 — Test With a Valid Session

```bash
curl -i \
  -H "Cookie: session_id=local-test-session" \
  http://127.0.0.1:8000/dashboard
```

Expected response:

```http
HTTP/1.0 200 OK
```

Response body:

```text
Authenticated dashboard
```

### Step 6 — Create a Wordlist

Create `session-words.txt`:

```text
index
login
dashboard
profile
admin
```

### Step 7 — Run an Unauthenticated Scan

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w session-words.txt \
  -n
```

Record the results.

### Step 8 — Run an Authenticated Scan

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w session-words.txt \
  -b "session_id=local-test-session" \
  -n
```

Compare the results.

### Step 9 — Inspect the Server Logs

Look at the Python server terminal.

You should see:

- Requested paths.
- Cookie values.
- Authentication state.

This demonstrates how the same URL can produce different responses depending on the supplied session.

### Step 10 — Clean Up

Stop the server:

```text
CTRL + C
```

---

## 10. Common Mistakes

### Mistake 1 — Assuming Feroxbuster Performs Login Automatically

Supplying `-b` does not authenticate a user by itself.

**Better approach:** Obtain a valid session through the application's authorized login process.

### Mistake 2 — Using an Expired Session

An expired cookie may cause the application to return login pages instead of protected content.

**Better approach:** Verify session validity before starting a scan.

### Mistake 3 — Treating Every 200 Response as Authenticated Access

Some applications return login pages with status `200`.

**Better approach:** Inspect the response body and confirm the expected content.

### Mistake 4 — Confusing Authentication With Authorization

A valid session does not necessarily grant administrative permissions.

**Better approach:** Consider the user's role and permissions.

### Mistake 5 — Exposing Session Cookies

Session cookies can provide access to private accounts.

**Better approach:** Use dedicated test accounts and never publish real cookies.

### Mistake 6 — Assuming a Session Will Remain Valid Throughout a Scan

Sessions can expire or be revoked.

**Better approach:** Monitor responses and verify the authentication state during long-running scans.

---

## 11. Best Practices

- Use dedicated test accounts.
- Obtain session cookies through authorized authentication.
- Verify session validity before scanning.
- Compare authenticated and unauthenticated results.
- Inspect response bodies instead of relying only on status codes.
- Understand the difference between authentication and authorization.
- Use `-b` for session cookies.
- Use `-H` for bearer tokens and other authentication headers.
- Protect cookies and tokens from shell history and shared logs.
- Never commit real credentials to Git repositories.
- Revoke temporary test credentials after completing the assessment.
- Keep testing within explicitly authorized systems and accounts.

---

## 12. Knowledge Check

Answer these questions without looking back at the lesson.

1. What is the difference between authentication and authorization?
2. Why do web applications use sessions?
3. How does a browser send a session identifier to a server?
4. What is the purpose of the `HttpOnly` cookie attribute?
5. Which Feroxbuster option sends cookies?
6. How can you provide multiple cookie values?
7. How can you send a bearer token?
8. What is the difference between a session cookie and a bearer token?
9. Why might an authenticated endpoint return a 302 response?
10. Does a 200 response always prove that authentication succeeded?
11. What happens when a session expires?
12. Why should authenticated and unauthenticated scans be compared?
13. Can an authenticated user still receive a 403 response? Why?
14. Why should session cookies never be committed to GitHub?

---

## 13. Essential Commands

| Command | Purpose |
|---|---|
| `feroxbuster -u URL -w WORDLIST` | Run without an explicitly supplied session |
| `feroxbuster -u URL -w WORDLIST -b "session=value"` | Send a session cookie |
| `feroxbuster -u URL -w WORDLIST --cookies "session=value"` | Send cookies using the long option |
| `feroxbuster -u URL -w WORDLIST -b "session=value; theme=dark"` | Send multiple cookie pairs |
| `feroxbuster -u URL -w WORDLIST -H "Authorization: Bearer TOKEN"` | Send an authentication token |
| `curl -i URL` | Inspect the unauthenticated response |
| `curl -i -H "Cookie: session=value" URL` | Inspect a cookie-authenticated response |

---

## 14. Lesson Summary

In this lesson, you learned how authentication and session state affect content discovery.

You covered:

- Authentication and authorization.
- HTTP sessions.
- Session cookies and cookie attributes.
- Cookie configuration with `-b` / `--cookies`.
- Bearer tokens and custom authentication headers.
- Authentication-related HTTP responses.
- Session expiration.
- Authenticated versus unauthenticated scanning.
- A practical localhost session-based scanning lab.

The key takeaway:

**A content discovery scan only shows what the application exposes to the authentication context used by the requests.**

---

## 15. Next Lesson

**Lesson 21 — Request Bodies, Query Parameters, and API Discovery**

In the next lesson, you will explore request bodies, query parameters, and how Feroxbuster can send additional data when testing authorized web applications and APIs.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
