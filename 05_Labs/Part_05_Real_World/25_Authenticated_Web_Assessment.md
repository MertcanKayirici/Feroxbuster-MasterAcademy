
# Lab 25 — Authenticated Web Assessment

## 1. Lab Overview

Modern web applications often contain resources that are accessible only to authenticated users.

Public content discovery may reveal the application's visible structure, but protected areas can remain undiscovered without a valid session.

Feroxbuster supports authenticated content discovery through cookies and custom request headers.

In this lab, you will use the cookie-based authentication environment created in Lab 18 to compare unauthenticated and authenticated discovery results.

You will learn how to obtain a session cookie, pass it to Feroxbuster, enumerate protected resources, and document the differences between authenticated and unauthenticated scans.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand authenticated web content discovery.
- Explain the role of session cookies.
- Obtain a session cookie from a controlled login flow.
- Pass cookies to Feroxbuster.
- Discover protected application resources.
- Compare authenticated and unauthenticated scan results.
- Recognize expired or invalid sessions.
- Protect authentication credentials.
- Document authenticated assessment findings.

---

## 2. Understanding Authenticated Discovery

A web application may expose different resources depending on whether a request contains a valid authentication session.

Consider this simplified application:

```text
Public Resources
    |
    +-- /
    |
    +-- /login
    |
    +-- /about

Protected Resources
    |
    +-- /dashboard
    |
    +-- /admin
    |
    +-- /profile
```

An unauthenticated request may receive an HTTP 401 or 403 response when accessing protected resources.

Alternatively, the application may redirect the visitor to a login page.

After successful authentication, the server may issue a session cookie.

The browser sends that cookie with subsequent requests so the application can identify the authenticated session.

### 2.1 Cookie Authentication

A simplified authentication flow:

```text
Client
  |
  | POST /login
  | Credentials
  v
Web Application
  |
  | Validate credentials
  |
  | Set-Cookie: LABSESSID=...
  v
Client
  |
  | GET /dashboard
  | Cookie: LABSESSID=...
  v
Protected Resource
```

### 2.2 Cookie Header vs Set-Cookie Header

These headers have different purposes.

**Set-Cookie**

Sent by the server to establish or update a cookie.

```http
Set-Cookie: LABSESSID=example-session-value; HttpOnly
```

**Cookie**

Sent by the client in subsequent requests.

```http
Cookie: LABSESSID=example-session-value
```

Feroxbuster needs the client-side cookie value when using cookie-based authentication.

---

## 3. Prepare the Lab Environment

This lab uses the authentication server introduced in Lab 18.

### 3.1 Start the Authentication Server

Open a terminal:

```bash
cd ~/feroxbuster-lab/cookies
python3 cookie_server.py
```

Keep the server running.

### 3.2 Define the Target

Open another terminal:

```bash
TARGET="http://127.0.0.1:8003"
RESULTS="$HOME/feroxbuster-lab/results/authenticated-assessment"
```

Create the results directory:

```bash
mkdir -p "$RESULTS"
```

### 3.3 Verify the Server

Check the login endpoint:

```bash
curl -i "$TARGET/login"
```

The exact response depends on the lab server implementation.

Review the existing `cookie_server.py` source to confirm its login request format and expected parameters before submitting credentials.

### 3.4 Review the Protected Resources

The lab server provides these protected endpoints:

```text
/dashboard
/admin
/profile
```

The session cookie is:

```text
LABSESSID
```

The lab credentials are:

```text
Username: academy
Password: academy-demo
```

These credentials are intended only for this local training environment.

---

## 4. Stage 1 — Perform Unauthenticated Discovery

Before authenticating, establish a baseline.

Create a wordlist:

```bash
cat > ~/feroxbuster-lab/wordlists/authenticated.txt <<'EOF'
login
dashboard
admin
profile
logout
settings
account
reports
EOF
```

Run Feroxbuster without authentication:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/authenticated.txt \
  -o "$RESULTS/01-unauthenticated.txt"
```

Inspect the results:

```bash
cat "$RESULTS/01-unauthenticated.txt"
```

### What to Observe

Pay attention to:

- HTTP status codes.
- Redirect responses.
- Protected endpoint behavior.
- Response sizes.
- Differences between public and protected paths.

A protected endpoint may return:

```text
401 Unauthorized
```

or:

```text
403 Forbidden
```

It may also redirect to a login page.

The exact behavior depends on the application's authentication implementation.

### Analysis

Record the results for:

```text
/dashboard
/admin
/profile
```

Do not assume that every endpoint will return the same response.

---

## 5. Stage 2 — Authenticate to the Application

You must obtain a valid session before performing authenticated discovery.

### 5.1 Understand the Login Request

Inspect the lab server implementation:

```bash
cd ~/feroxbuster-lab/cookies
cat cookie_server.py
```

Locate:

- The `/login` route.
- The expected HTTP method.
- The credential parameter names.
- The session creation logic.
- The `Set-Cookie` response header.

This is important because login parameter names are application-specific.

### 5.2 Submit the Login Request

Use the parameter names and request format confirmed from `cookie_server.py`.

The following is a template. Replace the placeholders with the actual parameter names used by the lab server:

```bash
curl -i -c "$RESULTS/session-cookies.txt" \
  -X POST "$TARGET/login" \
  -d "<USERNAME_FIELD>=academy&<PASSWORD_FIELD>=academy-demo"
```

The `-c` option tells curl to save cookies received from the server.

Inspect the response.

A successful login should establish a session and return a session cookie.

### 5.3 Inspect the Cookie Jar

```bash
cat "$RESULTS/session-cookies.txt"
```

Look for the cookie named:

```text
LABSESSID
```

The file may contain session information that grants access to protected resources.

Treat it as sensitive.

Do not upload it to GitHub or share it publicly.

---

## 6. Stage 3 — Verify the Authenticated Session

Before running Feroxbuster, verify that the session works.

Use curl with the saved cookie jar:

```bash
curl -i -b "$RESULTS/session-cookies.txt" \
  "$TARGET/dashboard"
```

Test the other protected resources:

```bash
curl -i -b "$RESULTS/session-cookies.txt" \
  "$TARGET/admin"
```

```bash
curl -i -b "$RESULTS/session-cookies.txt" \
  "$TARGET/profile"
```

### Expected Behavior

A valid session should allow access according to the lab application's authentication rules.

If the request still returns an authentication error, investigate:

- Whether login succeeded.
- Whether the cookie was saved.
- Whether the cookie name is correct.
- Whether the session has expired.
- Whether the endpoint requires additional headers.

### Important

A successful login does not guarantee that every authenticated endpoint is accessible.

Authentication and authorization are separate concepts.

A user can be authenticated but still lack permission to access a particular resource.

---

## 7. Stage 4 — Pass Cookies to Feroxbuster

Feroxbuster supports cookie-based authentication through:

```text
-b
```

or:

```text
--cookies
```

The option accepts cookie data in request-header format.

Example:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/authenticated.txt \
  -b "LABSESSID=SESSION_VALUE" \
  -o "$RESULTS/02-authenticated.txt"
```

Replace `SESSION_VALUE` with the valid session value obtained from the local lab server.

### Alternative: Use the Cookie Jar with curl

Feroxbuster's `-b` option accepts cookie data directly. It does not consume curl's cookie-jar file as a cookie-jar input.

If you use curl to manage the session, extract the cookie value from the file and pass it to Feroxbuster.

For this lab, use:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/authenticated.txt \
  -b "LABSESSID=SESSION_VALUE"
```

### Important

Do not place real session values directly into:

- GitHub repositories.
- Public screenshots.
- Shared terminal logs.
- Documentation examples.
- Committed shell scripts.

Use placeholders in documentation.

---

## 8. Stage 5 — Compare Authenticated and Unauthenticated Results

You now have two result files:

```text
01-unauthenticated.txt
02-authenticated.txt
```

Compare them:

```bash
diff -u \
  "$RESULTS/01-unauthenticated.txt" \
  "$RESULTS/02-authenticated.txt"
```

### What to Investigate

Look for differences in:

- HTTP status codes.
- Discovered resources.
- Response sizes.
- Redirect behavior.
- Access to protected endpoints.

An authenticated scan may reveal resources that were inaccessible during the unauthenticated scan.

However, authentication does not guarantee that every protected resource will be discovered.

Discovery still depends on the wordlist, recursion behavior, application responses, and other scan settings.

### Example Comparison

| Endpoint | Unauthenticated | Authenticated |
|---|---|---|
| `/dashboard` | Access restricted | Accessible |
| `/admin` | Access restricted | Depends on authorization |
| `/profile` | Access restricted | Accessible |
| `/login` | Public | Public or session-dependent |

These are illustrative outcomes. Record the actual behavior of your lab server.

---

## 9. Stage 6 — Investigate Authentication Failures

Authenticated discovery may fail for several reasons.

### Invalid Session

The cookie may contain an incorrect or expired value.

### Missing Cookie

Feroxbuster may not be sending the cookie.

### Incorrect Cookie Name

The application may expect a different cookie name.

### Additional Authentication Requirements

Some applications require:

- CSRF tokens.
- Additional request headers.
- Multiple cookies.
- Specific request parameters.

### Authorization Restrictions

A valid session may not have sufficient permissions for every endpoint.

### Redirects

An application may redirect unauthenticated requests to a login page.

Use curl to inspect redirect behavior:

```bash
curl -i "$TARGET/dashboard"
```

Follow redirects when appropriate:

```bash
curl -i -L "$TARGET/dashboard"
```

For authenticated testing:

```bash
curl -i -L \
  -b "$RESULTS/session-cookies.txt" \
  "$TARGET/dashboard"
```

Do not assume that a redirect means the requested resource does not exist.

---

## 10. Stage 7 — Use a More Focused Authenticated Wordlist

A larger wordlist is not always necessary.

Create a focused wordlist for authenticated application areas:

```bash
cat > ~/feroxbuster-lab/wordlists/authenticated-resources.txt <<'EOF'
dashboard
admin
profile
account
settings
reports
notifications
preferences
logout
EOF
```

Run a focused scan:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/authenticated-resources.txt \
  -b "LABSESSID=SESSION_VALUE" \
  -o "$RESULTS/03-authenticated-focused.txt"
```

Replace the placeholder with the current valid session value.

### Why Use a Focused Wordlist?

A focused wordlist can:

- Reduce unnecessary requests.
- Improve assessment organization.
- Target application-specific functionality.
- Make results easier to review.

Choose candidates based on the application's known structure and the authorized assessment scope.

---

## 11. Stage 8 — Recursive Authenticated Discovery

Protected areas may contain nested resources.

For example:

```text
/dashboard/
/dashboard/reports/
/dashboard/settings/
/admin/
/admin/users/
/admin/logs/
```

Create a nested-resource wordlist:

```bash
cat > ~/feroxbuster-lab/wordlists/authenticated-nested.txt <<'EOF'
dashboard
reports
settings
users
logs
profile
account
notifications
EOF
```

Run recursive discovery:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/authenticated-nested.txt \
  -b "LABSESSID=SESSION_VALUE" \
  -d 3 \
  -o "$RESULTS/04-authenticated-recursive.txt"
```

### Analysis

Record:

- Newly discovered nested paths.
- Protected resources.
- Response differences.
- Any authentication failures.
- The effect of recursion depth.

Remember that recursion follows discovered directories. It cannot guarantee discovery of every application route.

---

## 12. Stage 9 — Protect Session Credentials

Session cookies can provide access to authenticated resources.

Anyone who obtains a valid session cookie may be able to act as the associated user until the session expires or is invalidated.

### Security Rules

- Never commit session cookies.
- Do not include real session values in screenshots.
- Do not publish authentication logs containing tokens.
- Use dedicated lab accounts.
- Avoid sharing authenticated scan output publicly without reviewing it.
- Invalidate sessions when the exercise is complete.

### Add Sensitive Files to `.gitignore`

If your results are stored inside a Git repository, add appropriate exclusions:

```gitignore
# Authentication artifacts
session-cookies.txt
*.cookie
*.cookies

# Sensitive scan output
authenticated-*.txt
```

Adjust the patterns to your repository structure.

Do not rely only on `.gitignore` if a sensitive file has already been committed.

### Remove the Lab Session

The local authentication server provides a logout endpoint:

```bash
curl -i -b "$RESULTS/session-cookies.txt" \
  "$TARGET/logout"
```

The exact logout behavior depends on the lab server implementation.

You can also restart the lab server to clear its in-memory sessions.

Afterward, remove the local cookie file:

```bash
rm -f "$RESULTS/session-cookies.txt"
```

---

## 13. Stage 10 — Organize Assessment Results

Your results directory should contain files similar to:

```text
authenticated-assessment/
├── 01-unauthenticated.txt
├── 02-authenticated.txt
├── 03-authenticated-focused.txt
└── 04-authenticated-recursive.txt
```

List the results:

```bash
find "$RESULTS" -maxdepth 1 -type f -print
```

Compare output sizes:

```bash
du -h "$RESULTS"/*
```

### Recommended Comparison Table

| Endpoint | Unauthenticated Status | Authenticated Status | Observation |
|---|---|---|---|
| `/dashboard` | | | |
| `/admin` | | | |
| `/profile` | | | |
| `/settings` | | | |

Fill in the actual values obtained from your scans.

Do not assume that every authenticated endpoint should return HTTP 200.

---

## 14. Practical Assessment Tasks

Complete these tasks independently.

### Task 1 — Start the Authentication Server

Start the cookie authentication server from Lab 18.

Verify that it is reachable.

### Task 2 — Build an Authentication Wordlist

Create a wordlist containing at least ten candidate application paths.

Separate public and protected candidates.

### Task 3 — Perform Unauthenticated Discovery

Run Feroxbuster without cookies.

Record the results for `/dashboard`, `/admin`, and `/profile`.

### Task 4 — Authenticate

Inspect the login implementation.

Submit the correct credentials and obtain a session cookie.

### Task 5 — Verify the Session

Use curl to access the protected endpoints.

Record the actual responses.

### Task 6 — Perform Authenticated Discovery

Pass the session cookie to Feroxbuster using `-b`.

Save the results separately.

### Task 7 — Compare Results

Use `diff` to compare authenticated and unauthenticated scans.

Explain the differences.

### Task 8 — Perform Recursive Discovery

Run an authenticated recursive scan with a maximum depth of three.

Identify additional resources.

### Task 9 — Investigate Failures

Test an invalid or missing session in the controlled lab.

Observe how the application responds.

### Task 10 — Protect Credentials

Verify that session files are excluded from version control.

Invalidate the session and remove local cookie artifacts.

### Task 11 — Write an Assessment Report

Document:

- Authentication method.
- Session cookie name.
- Unauthenticated findings.
- Authenticated findings.
- Response differences.
- Scan configuration.
- Authentication limitations.
- Credential handling precautions.

Never include the actual session value in the report.

---

## 15. Knowledge Check

Answer these questions before continuing.

1. What is authenticated content discovery?
2. What is the purpose of a session cookie?
3. What is the difference between `Set-Cookie` and `Cookie`?
4. Which Feroxbuster option passes cookies?
5. Why should an unauthenticated baseline be collected?
6. How can you verify that a session cookie is valid?
7. Why might a valid session still receive HTTP 403?
8. What is the difference between authentication and authorization?
9. Why might an authenticated scan still miss resources?
10. Why should authenticated and unauthenticated results be stored separately?
11. What is the purpose of recursive authenticated discovery?
12. Why should session cookies never be committed to GitHub?
13. What is the purpose of a logout endpoint?
14. Why might an application require additional authentication headers?
15. What information should be included in an authenticated assessment report?

---

## 16. Lab Completion Criteria

This lab is complete when:

- You understand cookie-based authentication.
- You have started the local authentication server.
- You have performed an unauthenticated baseline scan.
- You have obtained a valid session cookie.
- You have verified the authenticated session.
- You have passed cookies to Feroxbuster.
- You have discovered protected resources.
- You have compared authenticated and unauthenticated results.
- You have performed recursive authenticated discovery.
- You have investigated authentication failures.
- You have protected and invalidated session credentials.
- You have produced a structured assessment report.

---

## 17. Next Lab

**Lab 26 — Large Web Application Assessment**

In the next lab, you will investigate content discovery against a larger web application.

Topics include:

- Planning large-scale content discovery.
- Selecting and organizing wordlists.
- Controlling concurrency.
- Managing request rates.
- Using recursion carefully.
- Handling response noise.
- Organizing multiple scan results.
- Monitoring scan performance.
- Reducing unnecessary requests.
- Documenting large assessment workflows.

---

## References

- [Feroxbuster — Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster — Command-Line Options](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster — GitHub Repository](https://github.com/epi052/feroxbuster)
- [OWASP — Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP — Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [curl — HTTP Cookies](https://curl.se/docs/http-cookies.html)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
