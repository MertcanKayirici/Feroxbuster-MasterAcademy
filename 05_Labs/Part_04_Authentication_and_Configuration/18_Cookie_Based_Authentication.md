
# Lab 18 — Cookie-Based Authentication

## 1. Lab Overview

Many web applications use cookies to maintain authenticated sessions.

After a user successfully logs in, the server may issue a session cookie. The browser sends this cookie with subsequent requests, allowing the application to recognize the authenticated user.

During web content discovery, some resources may only be accessible to authenticated users.

Feroxbuster supports sending cookies with requests through the `-b` or `--cookies` option.

In this lab, you will learn how cookies work, how to inspect them, and how to configure Feroxbuster to send session cookies during authorized content discovery.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand HTTP cookies.
- Explain session-based authentication.
- Identify session cookies.
- Inspect cookies using browser developer tools.
- Send cookies using curl.
- Configure Feroxbuster with `-b`.
- Send multiple cookies.
- Compare authenticated and unauthenticated responses.
- Recognize expired or invalid sessions.
- Handle session credentials securely.

---

## 2. Lab Environment

You will create a local application that simulates cookie-based authentication.

The application will provide:

- A public homepage.
- A login endpoint.
- A protected dashboard.
- A protected admin directory.
- A session cookie.
- A logout endpoint.

Only requests containing a valid session cookie will be able to access protected resources.

### 2.1 Create the Lab Directory

```bash
mkdir -p ~/feroxbuster-lab/cookies
cd ~/feroxbuster-lab/cookies
```

### 2.2 Create the Test Application

```bash
nano cookie_server.py
```

Add the following code:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
from http.cookies import SimpleCookie
from urllib.parse import parse_qs
from html import escape
import secrets


SESSIONS = {}

USERNAME = "academy"
PASSWORD = "academy-demo"


class CookieHandler(BaseHTTPRequestHandler):

    def get_session(self):
        cookie_header = self.headers.get("Cookie", "")

        cookies = SimpleCookie()
        cookies.load(cookie_header)

        session_cookie = cookies.get("LABSESSID")

        if not session_cookie:
            return None

        return SESSIONS.get(session_cookie.value)

    def send_page(self, status, title, content, headers=None):
        body = f"""
        <!DOCTYPE html>
        <html>
        <head>
            <title>{escape(title)}</title>
        </head>
        <body>
            <h1>{escape(title)}</h1>
            {content}
        </body>
        </html>
        """.encode()

        self.send_response(status)
        self.send_header("Content-Type", "text/html")
        self.send_header("Content-Length", str(len(body)))

        if headers:
            for name, value in headers:
                self.send_header(name, value)

        self.end_headers()
        self.wfile.write(body)

    def do_GET(self):

        if self.path == "/":
            self.send_page(
                200,
                "Cookie Authentication Lab",
                """
                <p>Public homepage.</p>
                <p>Login is required to access protected resources.</p>
                <a href="/login">Login</a>
                """
            )
            return

        if self.path == "/login":
            self.send_page(
                200,
                "Login",
                """
                <p>Use POST /login to authenticate.</p>
                """
            )
            return

        if self.path == "/logout":
            session = self.get_session()

            if session:
                cookie_header = self.headers.get("Cookie", "")
                cookies = SimpleCookie()
                cookies.load(cookie_header)

                session_cookie = cookies.get("LABSESSID")

                if session_cookie:
                    SESSIONS.pop(session_cookie.value, None)

            self.send_page(
                200,
                "Logged Out",
                "<p>Your session has ended.</p>",
                [
                    (
                        "Set-Cookie",
                        "LABSESSID=; Path=/; HttpOnly; SameSite=Lax; Max-Age=0"
                    )
                ]
            )
            return

        if self.path == "/dashboard":
            if not self.get_session():
                self.send_page(
                    401,
                    "Unauthorized",
                    "<p>Authentication required.</p>"
                )
                return

            self.send_page(
                200,
                "Dashboard",
                """
                <p>Welcome to the protected dashboard.</p>
                <a href="/logout">Logout</a>
                """
            )
            return

        if self.path == "/admin":
            if not self.get_session():
                self.send_page(
                    401,
                    "Unauthorized",
                    "<p>Authentication required.</p>"
                )
                return

            self.send_page(
                200,
                "Admin Panel",
                "<p>Protected administration resource.</p>"
            )
            return

        if self.path == "/profile":
            if not self.get_session():
                self.send_page(
                    401,
                    "Unauthorized",
                    "<p>Authentication required.</p>"
                )
                return

            self.send_page(
                200,
                "User Profile",
                "<p>Protected user profile.</p>"
            )
            return

        self.send_page(
            404,
            "Not Found",
            "<p>The requested resource does not exist.</p>"
        )

    def do_POST(self):

        if self.path != "/login":
            self.send_page(
                404,
                "Not Found",
                "<p>Endpoint not found.</p>"
            )
            return

        content_length = int(
            self.headers.get("Content-Length", 0)
        )

        request_body = self.rfile.read(content_length).decode()

        form_data = parse_qs(request_body)

        username = form_data.get("username", [""])[0]
        password = form_data.get("password", [""])[0]

        if username != USERNAME or password != PASSWORD:
            self.send_page(
                401,
                "Login Failed",
                "<p>Invalid username or password.</p>"
            )
            return

        session_id = secrets.token_urlsafe(32)

        SESSIONS[session_id] = username

        self.send_page(
            200,
            "Login Successful",
            "<p>Authentication successful.</p>",
            [
                (
                    "Set-Cookie",
                    f"LABSESSID={session_id}; Path=/; HttpOnly; SameSite=Lax"
                )
            ]
        )

    def log_message(self, format, *args):
        pass


server = HTTPServer(("127.0.0.1", 8003), CookieHandler)

print("Cookie authentication lab running at http://127.0.0.1:8003")

server.serve_forever()
```

Save the file.

### 2.3 Start the Application

```bash
python3 cookie_server.py
```

Keep the server running.

### 2.4 Configure the Target

Open another terminal:

```bash
TARGET="http://127.0.0.1:8003"
```

Set the wordlist:

```bash
WORDLIST="$HOME/feroxbuster-lab/wordlists/extended-directories.txt"
```

Create the results directory:

```bash
mkdir -p ~/feroxbuster-lab/results/cookies
```

---

## 3. Understanding HTTP Cookies

Cookies are small pieces of data stored by a browser and associated with a website.

Servers commonly use cookies for:

- Session management.
- Authentication.
- User preferences.
- Application state.
- Tracking and analytics.

A server can send a cookie through the `Set-Cookie` response header.

Example:

```http
HTTP/1.1 200 OK
Set-Cookie: LABSESSID=abc123; Path=/; HttpOnly; SameSite=Lax
```

The browser can then send that cookie in subsequent requests:

```http
GET /dashboard HTTP/1.1
Host: example.local
Cookie: LABSESSID=abc123
```

The server can use the cookie value to identify the session.

### Important Cookie Attributes

| Attribute | Purpose |
|---|---|
| `Expires` | Defines an expiration date. |
| `Max-Age` | Defines the cookie lifetime in seconds. |
| `Domain` | Defines the domain for which the cookie is valid. |
| `Path` | Defines the URL path scope. |
| `Secure` | Restricts transmission to secure connections. |
| `HttpOnly` | Prevents JavaScript access through `document.cookie`. |
| `SameSite` | Controls cross-site cookie sending behavior. |

### Important

A session cookie is not necessarily the same thing as a username or password.

It is usually a token that allows the server to associate requests with an existing session.

Treat session cookies as sensitive credentials.

---

## 4. Understand the Authentication Flow

The test application uses a simple session-based authentication process.

### Authentication Sequence

1. The client sends login credentials.
2. The server validates the credentials.
3. The server creates a session.
4. The server sends a session cookie.
5. The client stores the cookie.
6. The client sends the cookie with subsequent requests.
7. The server validates the session.
8. Protected resources become accessible.

### Example Flow

```text
Client
  |
  | POST /login
  | username=academy
  | password=academy-demo
  |
  v
Application
  |
  | Validate credentials
  | Create session
  |
  v
Set-Cookie: LABSESSID=<session-id>
  |
  v
Client
  |
  | GET /dashboard
  | Cookie: LABSESSID=<session-id>
  |
  v
Application
  |
  | Validate session
  |
  v
HTTP 200 OK
```

---

## 5. Test Unauthenticated Access

Before logging in, inspect the protected dashboard.

```bash
curl -i "$TARGET/dashboard"
```

Expected response:

```http
HTTP/1.0 401 Unauthorized
```

Inspect another protected resource:

```bash
curl -i "$TARGET/admin"
```

Expected response:

```http
HTTP/1.0 401 Unauthorized
```

The application denies access because no valid session cookie was provided.

### Test the Public Homepage

```bash
curl -i "$TARGET/"
```

The homepage should return HTTP 200 without authentication.

### Analysis

Record:

- Public resource status.
- Protected resource status.
- Response messages.
- Why the application treats these requests differently.

---

## 6. Authenticate Using curl

The application accepts the following test credentials:

```text
Username: academy
Password: academy-demo
```

These credentials are intentionally created for this local lab.

### Send the Login Request

```bash
curl -i -X POST "$TARGET/login" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data "username=academy&password=academy-demo"
```

Inspect the response.

You should find a `Set-Cookie` header containing a session identifier.

Example:

```http
Set-Cookie: LABSESSID=example-session-value; Path=/; HttpOnly; SameSite=Lax
```

The actual session value will be randomly generated.

### Important

Do not copy the example session value.

Use the cookie returned by your own application.

---

## 7. Store the Session Cookie

You can use curl's cookie jar to save cookies automatically.

### Save Cookies to a File

```bash
curl -i -c ~/feroxbuster-lab/results/cookies/cookies.txt \
  -X POST "$TARGET/login" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data "username=academy&password=academy-demo"
```

The `-c` option tells curl to write received cookies to a cookie jar.

Inspect the file:

```bash
cat ~/feroxbuster-lab/results/cookies/cookies.txt
```

The file should contain the session cookie.

### Reuse the Cookie Jar

```bash
curl -i \
  -b ~/feroxbuster-lab/results/cookies/cookies.txt \
  "$TARGET/dashboard"
```

The request should now return HTTP 200.

### Inspect Another Protected Resource

```bash
curl -i \
  -b ~/feroxbuster-lab/results/cookies/cookies.txt \
  "$TARGET/admin"
```

### Important

The cookie jar contains a sensitive session credential.

Do not commit it to GitHub or share it publicly.

---

## 8. Understand Feroxbuster Cookie Configuration

Feroxbuster supports cookies through:

```text
-b, --cookies
```

The option allows you to specify cookies that should be included in requests.

### Basic Syntax

```bash
feroxbuster -u TARGET -w WORDLIST -b "COOKIE_NAME=COOKIE_VALUE"
```

### Example

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -b "LABSESSID=YOUR_SESSION_ID"
```

Replace `YOUR_SESSION_ID` with the session value issued by your local application.

Feroxbuster will send the configured cookie with its requests.

### Alternative Long Option

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  --cookies "LABSESSID=YOUR_SESSION_ID"
```

Both forms configure cookies.

---

## 9. Run an Unauthenticated Feroxbuster Scan

First, run Feroxbuster without a session cookie.

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -o ~/feroxbuster-lab/results/cookies/unauthenticated.txt
```

Inspect the output:

```bash
cat ~/feroxbuster-lab/results/cookies/unauthenticated.txt
```

The protected endpoints should return HTTP 401.

Record the results.

---

## 10. Run an Authenticated Feroxbuster Scan

Now authenticate using the session cookie.

Use the cookie value obtained in Section 6 or Section 7.

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -b "LABSESSID=YOUR_SESSION_ID" \
  -o ~/feroxbuster-lab/results/cookies/authenticated.txt
```

Inspect the results:

```bash
cat ~/feroxbuster-lab/results/cookies/authenticated.txt
```

The protected resources should now be accessible.

### Compare Both Scans

| Scan | Authentication | Expected Behavior |
|---|---|---|
| Unauthenticated | No cookie | Protected resources return 401. |
| Authenticated | Valid cookie | Protected resources return 200. |

### Analysis

Explain why authentication changes the results of content discovery.

---

## 11. Send Multiple Cookies

Some applications use more than one cookie.

Example:

```http
Cookie: LABSESSID=abc123; theme=dark
```

Feroxbuster supports multiple cookie values.

Example:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -b "LABSESSID=YOUR_SESSION_ID" \
  -b "theme=dark"
```

You can also provide multiple cookie pairs in one cookie argument:

```bash
feroxbuster -u "$TARGET" \
  -w "$WORDLIST" \
  -b "LABSESSID=YOUR_SESSION_ID; theme=dark"
```

Use the cookie format expected by the target application.

### Important

Do not assume that every application requires multiple cookies.

Only include cookies that are relevant to the authorized assessment.

---

## 12. Cookie Expiration and Invalid Sessions

Session cookies can become invalid for several reasons:

- The user logs out.
- The session expires.
- The server invalidates the session.
- The session identifier changes.
- The application restarts and loses in-memory session data.

The test application stores sessions in memory.

Restarting the Python server clears its session dictionary, invalidating previously issued session cookies.

### Test an Invalid Cookie

```bash
curl -i "$TARGET/dashboard" \
  -H "Cookie: LABSESSID=invalid-session"
```

Expected response:

```http
HTTP/1.0 401 Unauthorized
```

### Test an Expired or Revoked Session

Use the logout endpoint:

```bash
curl -i \
  -b ~/feroxbuster-lab/results/cookies/cookies.txt \
  "$TARGET/logout"
```

The application removes the session and expires the cookie.

Now try accessing the dashboard again:

```bash
curl -i \
  -b ~/feroxbuster-lab/results/cookies/cookies.txt \
  "$TARGET/dashboard"
```

The application should deny access.

### Analysis

Explain why an authenticated scan can unexpectedly start returning HTTP 401 responses.

---

## 13. Inspect Cookies in Browser Developer Tools

Cookies can also be inspected through browser developer tools.

### Procedure

1. Open the local application in your browser.
2. Navigate to:

   ```text
   http://127.0.0.1:8003
   ```

3. Open Developer Tools.
4. Navigate to the Network tab.
5. Submit the login request using an HTTP client or an appropriate test form.
6. Select the login request.
7. Inspect the response headers.
8. Find the `Set-Cookie` header.

You can also inspect stored cookies through the browser's Application or Storage panel.

### What to Look For

- Cookie name.
- Cookie value.
- Domain.
- Path.
- Expiration.
- Secure attribute.
- HttpOnly attribute.
- SameSite attribute.

### Important

A browser may restrict JavaScript access to cookies marked `HttpOnly`.

This is expected behavior and does not prevent the browser from sending those cookies with applicable requests.

---

## 14. Handle Session Cookies Securely

Session cookies can provide access to authenticated accounts.

Treat them like passwords or access tokens.

### Security Recommendations

- Never commit real session cookies to GitHub.
- Do not include session values in public screenshots.
- Do not share authenticated cookies with unauthorized users.
- Avoid storing session values in shell history.
- Use dedicated test accounts.
- Revoke sessions after testing.
- Keep cookie files out of repository commits.

### Add Cookie Files to `.gitignore`

If your lab repository contains local cookie files, add an appropriate rule:

```gitignore
# Session and authentication data
cookies.txt
*.cookies
*.cookie
```

Review your repository before pushing changes.

---

## 15. Practical Tasks

Complete these exercises independently.

### Task 1 — Inspect Unauthenticated Access

Request `/dashboard` without a cookie.

Record the HTTP status.

### Task 2 — Authenticate with curl

Submit the test credentials.

Identify the `Set-Cookie` response header.

### Task 3 — Save the Cookie

Use curl's cookie jar to save the session.

Inspect the resulting file.

### Task 4 — Reuse the Cookie

Access `/dashboard` using the saved cookie jar.

Explain the change in response.

### Task 5 — Run an Unauthenticated Scan

Run Feroxbuster without cookies.

Save the results.

### Task 6 — Run an Authenticated Scan

Run Feroxbuster with the valid session cookie.

Compare the results.

### Task 7 — Test an Invalid Cookie

Send an incorrect session identifier.

Record the response.

### Task 8 — Test Session Revocation

Log out and attempt to access a protected resource again.

Explain what happened.

### Task 9 — Test Multiple Cookies

Configure an additional test cookie and send both cookies with Feroxbuster.

### Task 10 — Document Your Findings

Create a report containing:

- Target URL.
- Authentication method.
- Test credentials used.
- Cookie name.
- Cookie storage method.
- Unauthenticated scan results.
- Authenticated scan results.
- Invalid session observations.
- Logout observations.
- Final Feroxbuster command.

Do not include actual session values in the report.

---

## 16. Knowledge Check

Answer these questions before continuing.

1. What is an HTTP cookie?
2. What is a session cookie?
3. What is the purpose of the `Set-Cookie` header?
4. What does the `Cookie` request header do?
5. What is the difference between `HttpOnly` and `Secure`?
6. What does the `SameSite` attribute control?
7. What does Feroxbuster's `-b` option do?
8. What is the difference between `-b` and `--cookies`?
9. Why can an unauthenticated scan miss protected resources?
10. Why can an authenticated scan return HTTP 401 unexpectedly?
11. How can curl save and reuse cookies?
12. Why should session cookies never be committed to a public repository?
13. What happens when a session is revoked?
14. Why is a dedicated test account useful during an assessment?

---

## 17. Lab Completion Criteria

This lab is complete when:

- You understand HTTP cookie behavior.
- You can explain session-based authentication.
- You have authenticated with curl.
- You have inspected a `Set-Cookie` response header.
- You have saved and reused a cookie jar.
- You have configured Feroxbuster with `-b`.
- You have performed authenticated and unauthenticated scans.
- You have tested invalid and revoked sessions.
- You understand the security implications of session cookies.
- You can configure cookie-based discovery independently.

---

## 18. Next Lab

**Lab 19 — Authenticated Discovery**

In the next lab, you will combine authentication techniques and content discovery into a more realistic assessment workflow.

Topics include:

- Understanding authenticated application areas.
- Establishing an authenticated session.
- Inspecting protected endpoints.
- Using authenticated requests with Feroxbuster.
- Identifying access-control differences.
- Comparing public and protected resources.
- Investigating session-dependent responses.
- Documenting authenticated discovery results.

---

## References

- [Feroxbuster — Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster — Command Line Documentation](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [MDN — HTTP Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)
- [MDN — Set-Cookie Header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)
- [curl — HTTP Cookies](https://curl.se/docs/http-cookies.html)
- [OWASP — Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
