
# Authentication and Headers

## 1. Introduction

Some web applications require authentication before users can access protected resources.

Feroxbuster supports several ways to send authentication-related information with HTTP requests, including:

- Custom HTTP headers.
- Authentication tokens.
- Session cookies.
- URL query parameters.
- Raw HTTP request templates.
- Client certificates for mutual TLS (mTLS).

These options allow Feroxbuster to perform content discovery within an authenticated application.

**Important:** Feroxbuster is a content discovery tool, not a browser automation framework. It does not automatically perform interactive login workflows or manage browser sessions.

Use only accounts, credentials, and systems you are explicitly authorized to assess.

---

## 2. Custom HTTP Headers

Use `-H` or `--headers` to attach custom HTTP headers to requests.

### Basic syntax

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -H "Header-Name: Header-Value"
```

### Example: Set the User-Agent header

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -H "User-Agent: AuthorizedSecurityTest/1.0"
```

### Example: Send multiple headers

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -H "Accept: application/json" \
  -H "X-Assessment: authorized-lab"
```

### Common HTTP headers

| Header | Purpose |
|---|---|
| `Authorization` | Carries authentication credentials or tokens |
| `Cookie` | Sends session or application cookies |
| `User-Agent` | Identifies the HTTP client |
| `Accept` | Specifies acceptable response media types |
| `Content-Type` | Identifies the request body media type |
| `Referer` | Identifies the referring URL |
| `Origin` | Identifies the request origin |
| `X-Requested-With` | Commonly used to identify AJAX requests |
| `X-CSRF-Token` | May carry a CSRF protection token |

Header requirements depend on the target application.

---

## 3. Bearer Token Authentication

Many APIs use Bearer tokens in the `Authorization` header.

### Example

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -H "Authorization: Bearer YOUR_TOKEN"
```

Replace `YOUR_TOKEN` with a valid token from an authorized test account.

### Multiple headers with a Bearer token

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Accept: application/json"
```

### Important considerations

- Tokens may expire.
- Some applications require additional headers.
- A token may be restricted to specific API scopes.
- A successful HTTP response does not necessarily mean the token has full access.
- Never publish real tokens in repositories, screenshots, or scan logs.

---

## 4. Basic Authentication

HTTP Basic Authentication commonly uses the `Authorization` header.

The credentials are represented using Base64 encoding.

Base64 is encoding, not encryption. Basic Authentication should be protected by HTTPS.

### Generate a Basic Authentication value

For a controlled test account on Linux:

```bash
printf '%s' 'testuser:testpassword' | base64
```

Example output:

```text
dGVzdHVzZXI6dGVzdHBhc3N3b3Jk
```

### Send the Authorization header

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -H "Authorization: Basic dGVzdHVzZXI6dGVzdHBhc3N3b3Jk"
```

The encoded value above is only an illustrative example.

### Security considerations

- Do not use real production credentials in command examples.
- Avoid putting sensitive values in shared terminal histories.
- Prefer HTTPS for authentication traffic.
- Use dedicated test accounts with limited permissions.

**Note:** Feroxbuster does not provide a separate interactive username/password login prompt through these options. Authentication information is supplied as part of the HTTP request.

---

## 5. Session Cookie Authentication

Some applications use session cookies to identify authenticated users.

Use `-b` or `--cookies` to send cookies with requests.

### Basic syntax

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -b "session=YOUR_SESSION_VALUE"
```

### Send multiple cookies

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -b "session=SESSION_VALUE" \
  -b "theme=dark"
```

### Alternative: Use the Cookie header

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -H "Cookie: session=SESSION_VALUE; theme=dark"
```

Use either the cookie option or a custom Cookie header as appropriate.

### Common cookie names

| Cookie name | Possible purpose |
|---|---|
| `session` | Application session |
| `sessionid` | Session identifier |
| `JSESSIONID` | Common Java application session cookie |
| `PHPSESSID` | Common PHP session identifier |
| `ASP.NET_SessionId` | ASP.NET session identifier |
| `auth` | Application-specific authentication |
| `token` | Application-specific token |

Cookie names vary between applications. Their presence does not prove that a user is authenticated.

### Important considerations

- Session cookies can expire or be invalidated.
- Some applications rotate session identifiers.
- Authentication may require additional CSRF or application-specific headers.
- Never share real session values.

---

## 6. Query Parameters

Some applications accept authentication or API tokens through URL query parameters.

Use `-Q` or `--query` to add query parameters.

### Example

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -Q "token=TEST_TOKEN"
```

### Multiple query parameters

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -Q "token=TEST_TOKEN" \
  -Q "version=v1"
```

### Security considerations

Query parameters may be recorded in:

- Server access logs.
- Proxy logs.
- Browser history.
- Monitoring systems.
- Other diagnostic records.

Avoid putting real secrets in URLs whenever a safer authentication mechanism is available.

---

## 7. Raw HTTP Request Templates

Use `--request-file` to provide a raw HTTP request file as a template for Feroxbuster requests.

This is useful when an application requires a specific combination of headers or request details.

### Example request file

Create a file named:

`authenticated-request.txt`

Example contents:

```http
GET / HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer TEST_TOKEN
Accept: application/json
X-Assessment: authorized-lab
```

### Run Feroxbuster with the request file

```bash
feroxbuster \
  --request-file authenticated-request.txt \
  -w common.txt
```

The request file supplies the request template. Feroxbuster uses it as the basis for requests during the scan.

### When is this useful?

- When multiple headers are required.
- When reproducing a captured HTTP request.
- When an application requires a specific request structure.
- When managing request details in a separate file.

### Important considerations

- Use a valid HTTP request format.
- Keep the request template aligned with the intended target.
- Do not place real credentials in a public repository.
- Protect request files containing session data or tokens.
- Review the request file before sharing scan artifacts.

---

## 8. Mutual TLS Authentication

Some services require a client certificate in addition to normal TLS server verification.

This is known as mutual TLS (mTLS).

Feroxbuster supports:

| Option | Purpose |
|---|---|
| `--client-cert` | Supplies a PEM-encoded client certificate |
| `--client-key` | Supplies a PEM-encoded private key |
| `--server-certs` | Adds custom trusted server certificates |
| `-k`, `--insecure` | Disables TLS certificate validation |

### Example: Client certificate authentication

```bash
feroxbuster -u https://127.0.0.1:8443 \
  -w common.txt \
  --client-cert client-cert.pem \
  --client-key client-key.pem
```

### Example: Trust a custom server certificate

```bash
feroxbuster -u https://127.0.0.1:8443 \
  -w common.txt \
  --server-certs server-ca.pem
```

### Important distinction

Client certificates and server certificates serve different purposes:

- A client certificate identifies the client to the server.
- A server certificate allows the client to verify the server's identity.
- A private key must remain confidential.

### About `--insecure`

```bash
feroxbuster -u https://127.0.0.1:8443 \
  -w common.txt \
  --insecure
```

`--insecure` disables TLS certificate validation.

It does not provide authentication and does not replace a valid client certificate.

Use it only when the assessment environment requires it and the risks are understood.

---

## 9. HTTP Methods and Request Bodies

Authentication-related endpoints and APIs may require methods other than GET.

Use `-m` or `--methods` to select HTTP methods.

### Example: Specify POST

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -m POST
```

### Example: Send a JSON request body

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --data-json '{"test":true}'
```

`--data-json` automatically sets:

- The HTTP method to POST.
- `Content-Type: application/json`.
- The supplied request body.

### Example: Send URL-encoded data

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --data-urlencoded "test=value"
```

`--data-urlencoded` automatically sets:

- The HTTP method to POST.
- `Content-Type: application/x-www-form-urlencoded`.
- The supplied request body.

**Important:** These options send the same configured body during the scan. They do not automatically create unique login credentials or execute an interactive authentication workflow for every candidate path.

---

## 10. Authentication and Redirects

Authenticated applications may redirect users to a login page when a session is invalid.

Use `-r` or `--redirects` to allow Feroxbuster to follow redirects.

### Example

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -b "session=TEST_SESSION" \
  --redirects
```

### Without redirect following

Feroxbuster reports the response received from the requested URL without following the redirect.

### With redirect following

The HTTP client follows redirects according to its redirect handling behavior.

### Important considerations

- A redirect to `/login` may indicate an invalid or insufficient session.
- Redirect following can change the final response observed.
- Review redirect behavior before applying status-code filters.
- Do not assume that a redirect means a resource does not exist.

---

## 11. Authentication Troubleshooting

| Symptom | Possible explanation | Recommended check |
|---|---|---|
| HTTP 401 | Missing or invalid authentication | Verify the Authorization header |
| HTTP 403 | Authenticated identity lacks permission, or access is restricted | Check account permissions and application policy |
| Redirect to login | Session may be missing or expired | Verify the session cookie |
| HTTP 200 login page | Application may return a login page instead of an error | Compare response content and redirects |
| API returns unexpected format | Required headers may be missing | Review Accept and Content-Type |
| mTLS handshake failure | Certificate or key configuration may be incorrect | Verify certificate and key pairing |
| Authentication works in browser but not Feroxbuster | Browser may send additional cookies or headers | Compare authorized request details |

### Diagnostic approach

1. Identify the authentication mechanism.
2. Obtain a valid test session or credential through the approved process.
3. Reproduce the required request details.
4. Test the request against a known authorized endpoint.
5. Compare the response with an unauthenticated request.
6. Start the content discovery scan only after confirming the expected authentication behavior.

---

## 12. Common Mistakes

| Mistake | Why it matters | Better approach |
|---|---|---|
| Assuming Feroxbuster performs browser login | It does not automate interactive login workflows | Supply valid request headers or cookies |
| Using an expired session | Protected resources may remain inaccessible | Obtain a fresh authorized session |
| Confusing `-b` and `-H` | They are different ways to supply cookie information | Use the appropriate option |
| Sending a token in the wrong format | The server may reject the Authorization header | Follow the application's authentication scheme |
| Forgetting required headers | The application may return unexpected responses | Reproduce the required request |
| Using `--insecure` as authentication | It only disables TLS certificate validation | Configure the actual authentication mechanism |
| Publishing credentials in request files | Secrets may become publicly accessible | Protect and exclude sensitive files |
| Assuming HTTP 403 means the path is nonexistent | Access may be restricted | Record and interpret the response carefully |

---

## 13. Best Practices

1. Use dedicated, least-privilege test accounts.
2. Confirm authentication before starting a large scan.
3. Prefer HTTPS when transmitting credentials.
4. Use `-H` for custom authentication headers.
5. Use `-b` for session cookies.
6. Use `--request-file` when a reusable request template is appropriate.
7. Use mTLS options only when the target requires client certificates.
8. Avoid placing secrets in shell history or public files.
9. Keep authentication artifacts outside version-controlled repositories.
10. Follow the engagement's authorization and data-handling requirements.

---

## 14. Quick Reference

| Requirement | Option |
|---|---|
| Custom HTTP header | `-H`, `--headers` |
| Session cookie | `-b`, `--cookies` |
| URL query parameter | `-Q`, `--query` |
| Raw HTTP request template | `--request-file` |
| HTTP method | `-m`, `--methods` |
| Request body | `--data` |
| JSON request body | `--data-json` |
| URL-encoded request body | `--data-urlencoded` |
| Client certificate | `--client-cert` |
| Client private key | `--client-key` |
| Custom trusted server certificate | `--server-certs` |
| Disable TLS validation | `-k`, `--insecure` |
| Follow redirects | `-r`, `--redirects` |

---

## 15. References

- [Feroxbuster Command-Line Documentation](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster Configuration File](https://epi052.github.io/feroxbuster-docs/configuration/ferox-config-toml/)
- [Feroxbuster GitHub Repository](https://github.com/epi052/feroxbuster)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 6750 — OAuth 2.0 Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750)
- [RFC 7617 — HTTP Basic Authentication](https://www.rfc-editor.org/rfc/rfc7617)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
