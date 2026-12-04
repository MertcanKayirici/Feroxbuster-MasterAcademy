
# Lab 21 — TLS and HTTPS

## 1. Lab Overview

Modern web applications commonly use HTTPS to protect communication between clients and servers.

HTTPS uses Transport Layer Security (TLS) to provide encryption, server authentication, and message integrity.

During content discovery, Feroxbuster may encounter HTTPS targets with:

- Valid certificates.
- Self-signed certificates.
- Expired certificates.
- Certificates issued by an untrusted certificate authority.
- Hostname mismatches.

Understanding certificate validation is important when troubleshooting HTTPS scans.

In this lab, you will create a local HTTPS test server, inspect its certificate, and configure Feroxbuster to handle a self-signed certificate in a controlled environment.

### Learning Objectives

By the end of this lab, you should be able to:

- Explain the difference between HTTP and HTTPS.
- Understand the role of TLS.
- Identify common certificate validation problems.
- Generate a self-signed certificate for local testing.
- Start a local HTTPS server.
- Inspect a TLS certificate.
- Run Feroxbuster against an HTTPS target.
- Understand the `--insecure` option.
- Recognize the security risks of disabling certificate verification.

---

## 2. Lab Environment

This lab uses a local HTTPS server.

### Components

| Component | Purpose |
|---|---|
| Feroxbuster | HTTPS content discovery |
| OpenSSL | Certificate generation and inspection |
| Python | Local HTTPS server |
| curl | HTTPS connectivity testing |

### Target

```text
https://127.0.0.1:8443
```

### 2.1 Create the Lab Directory

```bash
mkdir -p ~/feroxbuster-lab/https
cd ~/feroxbuster-lab/https
```

### 2.2 Create the Web Directory

```bash
mkdir -p public
```

Create a homepage:

```bash
cat > public/index.html <<'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>HTTPS Lab</title>
</head>
<body>
    <h1>HTTPS Test Environment</h1>
    <p>This is a local HTTPS lab.</p>
</body>
</html>
EOF
```

Create additional resources:

```bash
mkdir -p public/docs public/admin public/assets
```

```bash
cat > public/docs/index.html <<'EOF'
<h1>Documentation</h1>
<p>Local HTTPS documentation page.</p>
EOF
```

```bash
cat > public/admin/index.html <<'EOF'
<h1>Admin Area</h1>
<p>Local HTTPS administration page.</p>
EOF
```

```bash
cat > public/assets/info.txt <<'EOF'
Static asset served over HTTPS.
EOF
```

---

## 3. Understand HTTP and HTTPS

### HTTP

HTTP transfers application data without providing TLS encryption.

Example:

```text
http://example.com
```

### HTTPS

HTTPS uses HTTP over a TLS-protected connection.

Example:

```text
https://example.com
```

TLS helps provide:

- **Confidentiality:** Protects transmitted data from being read by unauthorized parties.
- **Integrity:** Helps detect unauthorized modification of transmitted data.
- **Authentication:** Allows the client to verify the server's identity through certificate validation.

### Communication Flow

```text
Client
  |
  | Establish TCP connection
  v
Server
  |
  | TLS handshake
  v
Certificate validation
  |
  | Encrypted connection established
  v
HTTP request and response
```

The exact TLS handshake differs depending on the TLS version and negotiated parameters.

### Important

HTTPS does not guarantee that a website is trustworthy or free from vulnerabilities.

It protects the communication channel; it does not automatically secure the application itself.

---

## 4. Generate a Self-Signed Certificate

A self-signed certificate is signed by its own private key rather than by a publicly trusted certificate authority.

It is useful for local testing, but browsers and command-line clients generally do not trust it automatically.

### 4.1 Generate a Private Key and Certificate

From the lab directory, run:

```bash
openssl req -x509 -newkey rsa:2048 \
  -keyout server.key \
  -out server.crt \
  -days 365 \
  -nodes \
  -subj "/CN=localhost" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
```

This creates:

```text
server.key
server.crt
```

### File Purposes

| File | Purpose |
|---|---|
| `server.key` | Private key used by the server |
| `server.crt` | Self-signed server certificate |

### Security Note

The private key must remain private.

Never publish `server.key` or reuse this lab certificate for a production service.

---

## 5. Inspect the Certificate

Use OpenSSL to inspect the generated certificate:

```bash
openssl x509 -in server.crt -text -noout
```

Inspect the subject:

```bash
openssl x509 -in server.crt -noout -subject
```

Inspect the issuer:

```bash
openssl x509 -in server.crt -noout -issuer
```

Inspect the validity period:

```bash
openssl x509 -in server.crt -noout -dates
```

Inspect the Subject Alternative Name extension:

```bash
openssl x509 -in server.crt -noout -ext subjectAltName
```

### What to Observe

- Subject.
- Issuer.
- Validity period.
- Public key information.
- Subject Alternative Name.
- Certificate signature algorithm.

Because this certificate is self-signed, its issuer and subject should identify the same certificate entity.

---

## 6. Create the HTTPS Test Server

Create a Python server:

```bash
nano https_server.py
```

Add the following code:

```python
from http.server import SimpleHTTPRequestHandler, HTTPServer
import ssl
import os


HOST = "127.0.0.1"
PORT = 8443

BASE_DIR = os.path.dirname(os.path.abspath(__file__))
WEB_ROOT = os.path.join(BASE_DIR, "public")
CERT_FILE = os.path.join(BASE_DIR, "server.crt")
KEY_FILE = os.path.join(BASE_DIR, "server.key")


class QuietHandler(SimpleHTTPRequestHandler):

    def log_message(self, format, *args):
        print(format % args)


os.chdir(WEB_ROOT)

server = HTTPServer(
    (HOST, PORT),
    QuietHandler
)

context = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)

context.load_cert_chain(
    certfile=CERT_FILE,
    keyfile=KEY_FILE
)

server.socket = context.wrap_socket(
    server.socket,
    server_side=True
)

print(f"HTTPS lab running at https://{HOST}:{PORT}")

server.serve_forever()
```

Save the file.

### 6.1 Start the HTTPS Server

```bash
python3 https_server.py
```

Keep the server running.

The HTTPS service should now be available at:

```text
https://127.0.0.1:8443
```

---

## 7. Verify HTTPS Connectivity with curl

Open another terminal.

Set the target:

```bash
TARGET="https://127.0.0.1:8443"
```

Try a normal request:

```bash
curl -i "$TARGET/"
```

Because the certificate is self-signed and not trusted by default, curl will normally reject the connection.

You may see an error similar to:

```text
curl: (60) SSL certificate problem: self-signed certificate
```

The exact error message can vary by operating system and curl version.

### 7.1 Retry with Certificate Verification Disabled

For this local lab only:

```bash
curl -ik "$TARGET/"
```

The `-k` option tells curl to skip certificate verification.

You should now receive the homepage response.

### Important

Disabling certificate verification removes an important security check.

It should not be used as a routine solution for production systems.

---

## 8. Inspect the TLS Connection

Use OpenSSL to inspect the server certificate and TLS connection:

```bash
openssl s_client \
  -connect 127.0.0.1:8443 \
  -servername localhost
```

Look for:

- Certificate chain information.
- Subject.
- Issuer.
- Negotiated TLS version.
- Cipher information.
- Verification result.

The certificate is self-signed, so OpenSSL may report a verification error.

### Verify the Certificate Using the Local Certificate File

You can explicitly trust the generated certificate for this test:

```bash
openssl s_client \
  -connect 127.0.0.1:8443 \
  -servername localhost \
  -CAfile server.crt \
  -verify_return_error
```

This allows OpenSSL to verify the server certificate against the supplied certificate file.

---

## 9. Run Feroxbuster Against HTTPS

Feroxbuster can scan HTTPS targets directly.

### 9.1 Run a Normal Scan

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/basic-wordlist.txt
```

Because the server uses a self-signed certificate, certificate validation may fail.

### 9.2 Use the `--insecure` Option

Feroxbuster provides:

```text
-k, --insecure
```

This disables TLS certificate verification.

Run:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  --insecure
```

You should now be able to perform content discovery against the local HTTPS server.

### 9.3 Save the Results

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  --insecure \
  -o ~/feroxbuster-lab/results/https-scan.txt
```

Inspect the results:

```bash
cat ~/feroxbuster-lab/results/https-scan.txt
```

### Important

`--insecure` does not encrypt or decrypt traffic differently.

It changes certificate verification behavior. The connection still uses TLS.

---

## 10. Compare HTTP and HTTPS Scans

You already have an HTTP test server from earlier labs.

Run a scan against the HTTP target:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  -o ~/feroxbuster-lab/results/http-scan.txt
```

Run the HTTPS scan:

```bash
feroxbuster -u https://127.0.0.1:8443 \
  -w ~/feroxbuster-lab/basic-wordlist.txt \
  --insecure \
  -o ~/feroxbuster-lab/results/https-scan.txt
```

Compare the discovered paths:

```bash
diff -u \
  ~/feroxbuster-lab/results/http-scan.txt \
  ~/feroxbuster-lab/results/https-scan.txt
```

### Analysis

Consider:

- Are the same paths discovered?
- Do both services return the same content?
- What changes when the transport protocol changes?
- Why does the HTTPS scan require special handling for the self-signed certificate?

---

## 11. Understand Certificate Validation Problems

Common certificate problems include:

| Problem | Description |
|---|---|
| Self-signed certificate | Certificate is not signed by a trusted CA. |
| Expired certificate | Certificate validity period has ended. |
| Hostname mismatch | Certificate does not match the requested hostname or IP. |
| Untrusted CA | The certificate chain cannot be validated against trusted authorities. |
| Incomplete chain | Required intermediate certificates may be missing. |

### Hostname Validation

A certificate should contain a Subject Alternative Name (SAN) matching the hostname or IP address used by the client.

For example:

```text
https://localhost:8443
```

requires a certificate valid for `localhost`.

A request to:

```text
https://127.0.0.1:8443
```

requires a certificate valid for the IP address `127.0.0.1`.

The certificate generated in this lab includes both names.

### Important

A certificate can be trusted but still fail hostname validation.

Trust and hostname matching are separate checks.

---

## 12. Understand `--insecure` and Its Risks

The `--insecure` option is useful when testing:

- Local HTTPS services.
- Self-signed certificates.
- Controlled development environments.
- Authorized systems with known certificate issues.

However, disabling certificate verification creates risks.

An attacker capable of intercepting the connection could potentially impersonate the destination without the client detecting the certificate problem.

### Recommended Practice

Prefer the following order:

1. Verify that the target hostname is correct.
2. Inspect the certificate.
3. Check the certificate chain.
4. Use a trusted certificate where possible.
5. Configure the appropriate trust store when supported.
6. Use `--insecure` only when necessary and explicitly accepted.

Do not disable certificate verification simply to make every HTTPS scan work.

---

## 13. Practical Tasks

Complete these exercises independently.

### Task 1 — Generate a Certificate

Create a private key and self-signed certificate using OpenSSL.

### Task 2 — Inspect Certificate Details

Record the subject, issuer, validity period, and SAN entries.

### Task 3 — Start the HTTPS Server

Run the Python HTTPS server on port 8443.

### Task 4 — Test curl Without `-k`

Record the certificate validation error.

### Task 5 — Test curl With `-k`

Verify that the local HTTPS homepage becomes accessible.

### Task 6 — Inspect the TLS Connection

Use `openssl s_client` and record the negotiated TLS version.

### Task 7 — Run Feroxbuster Without `--insecure`

Record the result.

### Task 8 — Run Feroxbuster With `--insecure`

Save and inspect the scan results.

### Task 9 — Compare HTTP and HTTPS

Compare the discovered paths and explain any differences.

### Task 10 — Document Certificate Risks

Explain why disabling certificate verification should be limited to controlled testing environments.

---

## 14. Knowledge Check

Answer these questions before continuing.

1. What is the main difference between HTTP and HTTPS?
2. What does TLS provide?
3. What is a self-signed certificate?
4. What is the purpose of a private key?
5. What is the purpose of a server certificate?
6. What is the Subject Alternative Name extension?
7. Why can a self-signed certificate cause connection errors?
8. What does Feroxbuster's `--insecure` option do?
9. Does `--insecure` disable TLS encryption?
10. What is the difference between certificate trust and hostname validation?
11. Why should certificate verification remain enabled whenever possible?
12. How can OpenSSL inspect a remote TLS certificate?

---

## 15. Lab Completion Criteria

This lab is complete when:

- You understand HTTP and HTTPS.
- You understand the role of TLS.
- You have generated a self-signed certificate.
- You have inspected certificate details.
- You have started a local HTTPS server.
- You have tested HTTPS connectivity with curl.
- You have inspected the TLS connection with OpenSSL.
- You have run Feroxbuster against an HTTPS target.
- You understand the `--insecure` option.
- You can explain the risks of disabling certificate verification.

---

## 16. Next Step

**Part 04 — Authentication and Configuration is complete.**

You have covered:

- Custom request headers.
- Cookie-based authentication.
- Authenticated discovery.
- Proxy configuration.
- TLS and HTTPS.

The next section moves from isolated feature testing to realistic web application assessments.

**Next Lab:** Lab 22 — Web Application Assessment.

---

## References

- [Feroxbuster — Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster — Command Line Documentation](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [OpenSSL — Official Documentation](https://docs.openssl.org/)
- [Python — ssl Module](https://docs.python.org/3/library/ssl.html)
- [MDN — HTTPS](https://developer.mozilla.org/en-US/docs/Glossary/HTTPS)
- [OWASP — Transport Layer Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
