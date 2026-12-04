
# 23. TLS, Certificates, and Secure Connection Handling

## Learning Objectives

By the end of this lesson, you will be able to:

- Understand HTTPS and TLS fundamentals.
- Explain how TLS certificates establish server identity.
- Understand certificate authorities and certificate chains.
- Recognize self-signed certificates.
- Understand TLS certificate validation errors.
- Use Feroxbuster's `--insecure` option.
- Configure trusted certificates with `--server-certs`.
- Understand mutual TLS (mTLS).
- Use client certificates with `--client-cert` and `--client-key`.
- Perform HTTPS discovery against a local test server.

---

## 1. What Is HTTPS?

HTTPS stands for Hypertext Transfer Protocol Secure.

It is HTTP communication protected by TLS (Transport Layer Security).

When a client communicates with a server over ordinary HTTP, the communication is not encrypted by TLS.

Example:

```text
Client ----------------------> Server
             HTTP
```

With HTTPS, TLS protects the communication:

```text
Client ======================> Server
             HTTPS
              TLS
```

TLS provides three important security properties:

| Property | Description |
|---|---|
| Confidentiality | Protects transmitted data from being read by unauthorized parties |
| Integrity | Helps detect unauthorized modification of transmitted data |
| Authentication | Helps verify the identity of the server |

### Why Does This Matter for Feroxbuster?

Feroxbuster frequently communicates with web servers over HTTPS.

If TLS validation fails, the client may refuse to establish a connection.

This can prevent a scan from starting successfully.

Understanding TLS is therefore important when testing applications that use:

- HTTPS.
- Self-signed certificates.
- Private certificate authorities.
- Client certificate authentication.
- Burp Suite HTTPS interception.

---

## 2. Understanding TLS

TLS is a cryptographic protocol that secures communication between two endpoints.

Before encrypted application data is exchanged, the client and server perform a TLS handshake.

A simplified handshake looks like this:

```text
Client                         Server
  |                               |
  |------ ClientHello ----------->|
  |                               |
  |<----- ServerHello ------------|
  |<----- Server Certificate -----|
  |                               |
  |------ Key Exchange ---------->|
  |                               |
  |<---- Finished Message --------|
  |                               |
  |====== Encrypted Data =========|
```

This is a simplified representation. The exact handshake messages depend on the TLS version and configuration.

### 2.1 ClientHello

The client begins the handshake by sending information such as:

- Supported TLS versions.
- Supported cipher suites.
- Cryptographic capabilities.
- Extensions and other negotiation parameters.

### 2.2 ServerHello

The server responds with its selected connection parameters.

It also provides its certificate chain when certificate-based authentication is used.

### 2.3 Certificate Validation

The client checks whether the certificate can be trusted.

It may verify:

- Certificate signature.
- Certificate validity period.
- Certificate chain.
- Certificate authority trust.
- Hostname or IP address matching.
- Certificate constraints and usage.

### 2.4 Encrypted Communication

After the handshake succeeds, the client and server communicate using negotiated encryption keys.

HTTP requests and responses are then protected by TLS.

---

## 3. Understanding Digital Certificates

A digital certificate is an electronic document used to establish an identity.

A typical TLS server certificate contains information such as:

| Field | Description |
|---|---|
| Subject | Identity represented by the certificate |
| Issuer | Entity that issued the certificate |
| Valid From | Beginning of the validity period |
| Valid To | Expiration date |
| Subject Alternative Name | DNS names or IP addresses covered by the certificate |
| Public Key | Public cryptographic key |
| Signature Algorithm | Algorithm used to sign the certificate |

Example certificate information:

```text
Subject:
  CN=localhost

Issuer:
  CN=Local Test CA

Validity:
  Not Before: 2026-12-01
  Not After:  2027-12-01

Subject Alternative Name:
  DNS:localhost
  IP Address:127.0.0.1
```

This is an illustrative example.

### 3.1 Common Certificate Formats

You may encounter these file extensions:

| Extension | Typical Content |
|---|---|
| `.pem` | Base64-encoded certificate or key material |
| `.crt` | Certificate |
| `.cer` | Certificate |
| `.der` | Binary-encoded certificate |
| `.key` | Private key |
| `.p12` | PKCS#12 certificate and key container |
| `.pfx` | PKCS#12 certificate and key container |

The file extension alone does not guarantee the exact encoding or content.

For example, `.pem` files can contain certificates, private keys, or certificate chains.

Never expose private keys in a public repository.

---

## 4. Certificate Authorities (CA)

A Certificate Authority (CA) is an entity that issues and signs digital certificates.

When a client connects to an HTTPS server, it generally attempts to build a trusted certificate chain.

A simplified chain looks like this:

```text
Root CA
   |
   v
Intermediate CA
   |
   v
Server Certificate
   |
   v
HTTPS Server
```

### 4.1 Root CA

A root CA is a trust anchor.

Operating systems and applications maintain trusted root certificates.

### 4.2 Intermediate CA

An intermediate CA is authorized by another CA to issue certificates.

It helps separate the root trust authority from everyday certificate issuance.

### 4.3 Server Certificate

The server certificate identifies the server to the client.

The client checks whether the certificate chains back to a trusted authority.

### 4.4 Why Certificate Chains Matter

A server may provide a certificate that is validly signed but still fail validation if the client cannot build a trusted chain.

Possible causes include:

- Missing intermediate certificates.
- Unknown certificate authority.
- Expired certificates.
- Incorrect hostname.
- Invalid certificate signatures.

A successful TLS connection requires more than simply receiving a certificate.

---

## 5. Self-Signed Certificates

A self-signed certificate is a certificate signed by its own private key rather than by a separate trusted CA.

Self-signed certificates are common in:

- Local development environments.
- Internal testing systems.
- Private infrastructure.
- Temporary lab environments.

Example:

```text
Subject:
  CN=localhost

Issuer:
  CN=localhost
```

The subject and issuer may be identical.

### 5.1 Why Self-Signed Certificates Cause Errors

Most clients do not automatically trust an arbitrary self-signed certificate.

For example:

```text
TLS certificate validation failed
```

The certificate may be cryptographically valid, but the client does not recognize its issuer as trusted.

### Important Distinction

A self-signed certificate is not automatically insecure.

Its security depends on how it is generated, distributed, trusted, and managed.

The important issue is whether the client can verify that the certificate belongs to the intended server.

---

## 6. How Feroxbuster Handles TLS Validation

Feroxbuster validates TLS certificates by default.

When certificate validation fails, the connection may be rejected.

Feroxbuster provides options for handling certificate trust.

The two most important options are:

```bash
-k, --insecure
```

and:

```bash
--server-certs <PEM|DER>
```

These options solve different problems.

### 6.1 The `--insecure` Option

The option:

```bash
--insecure
```

disables TLS certificate validation in the Feroxbuster client.

Example:

```bash
feroxbuster \
  -u https://127.0.0.1:8443 \
  -w wordlist.txt \
  --insecure
```

Short form:

```bash
feroxbuster \
  -u https://127.0.0.1:8443 \
  -w wordlist.txt \
  -k
```

This can be useful when:

- Testing a local HTTPS server.
- Working with a self-signed certificate.
- Using a controlled HTTPS testing environment.
- Inspecting traffic through an HTTPS interception proxy.

### Security Warning

Disabling certificate validation removes an important security check.

The client no longer verifies the server certificate in the normal way.

This can expose communication to impersonation and man-in-the-middle attacks.

Do not use `--insecure` as a permanent solution for production systems.

Prefer configuring an appropriate trusted certificate.

---

## 7. Using `--server-certs`

Feroxbuster also supports:

```bash
--server-certs <PEM|DER>
```

This option adds custom root certificates for servers with certificates that are not otherwise trusted.

Unlike `--insecure`, this approach preserves certificate validation against the configured trust material.

### 7.1 Basic Example

Suppose you have a trusted local certificate file:

```text
local-ca.pem
```

You can configure Feroxbuster:

```bash
feroxbuster \
  -u https://localhost:8443 \
  -w wordlist.txt \
  --server-certs local-ca.pem
```

You can provide multiple certificate files:

```bash
feroxbuster \
  -u https://localhost:8443 \
  -w wordlist.txt \
  --server-certs root-ca.pem intermediate-ca.pem
```

The files must contain suitable certificates in PEM or DER format.

### 7.2 Comparing the Two Options

| Feature | `--insecure` | `--server-certs` |
|---|---|---|
| Disables certificate validation | Yes | No |
| Adds custom trust certificates | No | Yes |
| Suitable for controlled self-signed labs | Yes | Yes, when configured appropriately |
| Preserves certificate verification | No | Yes |
| Production default | No | Only when the custom CA is intentionally trusted |

**Best practice:** Use a trusted CA certificate whenever possible. Reserve `--insecure` for controlled testing situations where you understand the consequences.

---

## 8. Understanding Mutual TLS (mTLS)

Traditional TLS commonly authenticates the server to the client.

Mutual TLS (mTLS) adds client authentication using certificates.

In mTLS:

- The server presents its certificate.
- The client validates the server certificate.
- The server requests a client certificate.
- The client presents its certificate.
- The server validates the client certificate.

Simplified flow:

```text
Client                         Server
  |                               |
  |------ ClientHello ---------->|
  |<----- Server Certificate ----|
  |                               |
  |<----- CertificateRequest ----|
  |                               |
  |------ Client Certificate --->|
  |------ CertificateVerify ---->|
  |                               |
  |====== Secure Session ========|
```

The exact exchange depends on the TLS version and configuration.

### 8.1 Where Is mTLS Used?

mTLS is commonly used in:

- Internal enterprise APIs.
- Service-to-service communication.
- Financial infrastructure.
- Private application networks.
- Zero-trust environments.

### 8.2 Feroxbuster Client Certificate Options

Feroxbuster supports:

```bash
--client-cert <PEM>
```

and:

```bash
--client-key <PEM>
```

The first specifies a PEM-encoded client certificate.

The second specifies the corresponding private key.

Example:

```bash
feroxbuster \
  -u https://localhost:8443 \
  -w wordlist.txt \
  --client-cert client-cert.pem \
  --client-key client-key.pem
```

The client certificate and private key must correspond to each other.

The server must also be configured to request and validate client certificates.

Providing a client certificate does not automatically enable mTLS on the server.

### 8.3 Client Certificate vs Server Certificate

| Certificate | Purpose |
|---|---|
| Server certificate | Identifies the HTTPS server |
| Client certificate | Identifies the client during mutual TLS |

Do not confuse these two roles.

### Private Key Protection

A client private key is sensitive cryptographic material.

Never:

- Commit it to Git.
- Upload it to public repositories.
- Share it in screenshots.
- Include it in public logs.
- Store it in unprotected configuration files.

Use an appropriate secret-management mechanism.

---

## 9. Inspecting Certificates with OpenSSL

OpenSSL is a widely used toolkit for working with TLS and certificates.

It can help you inspect certificates and troubleshoot TLS problems.

### 9.1 Check OpenSSL Version

```bash
openssl version
```

### 9.2 Inspect a PEM Certificate

```bash
openssl x509 \
  -in certificate.pem \
  -text \
  -noout
```

This displays certificate information such as:

- Subject.
- Issuer.
- Validity dates.
- Public key information.
- Extensions.
- Subject Alternative Name.

### 9.3 Inspect a Remote HTTPS Certificate

For an authorized HTTPS endpoint:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com
```

This displays TLS connection and certificate information.

The `-servername` argument supplies the Server Name Indication (SNI) value.

SNI helps a server select the appropriate certificate when multiple HTTPS sites share an address.

### 9.4 Inspect Certificate Validity

```bash
openssl x509 \
  -in certificate.pem \
  -noout \
  -dates
```

Example output:

```text
notBefore=Dec  1 00:00:00 2026 GMT
notAfter=Dec  1 00:00:00 2027 GMT
```

### 9.5 Verify a Certificate Against a CA

```bash
openssl verify \
  -CAfile local-ca.pem \
  server-cert.pem
```

A successful verification may return:

```text
server-cert.pem: OK
```

This checks whether the certificate can be verified against the supplied CA file.

For hostname verification, additional verification options are necessary.

---

## 10. Practical Lab: Create a Local HTTPS Server

In this lab, you will create a self-signed certificate, start a local HTTPS server, and test Feroxbuster's certificate handling.

Everything runs on localhost.

### Lab Objectives

You will:

- Generate a self-signed certificate.
- Start a local HTTPS server.
- Observe a certificate validation failure.
- Use `--insecure`.
- Use `--server-certs`.
- Compare the two approaches.

### 10.1 Create the Lab Directory

```bash
mkdir ferox-tls-lab
cd ferox-tls-lab
```

### 10.2 Generate a Self-Signed Certificate

Run:

```bash
openssl req \
  -x509 \
  -newkey rsa:2048 \
  -keyout server-key.pem \
  -out server-cert.pem \
  -days 365 \
  -nodes \
  -subj "/CN=localhost" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
```

This generates:

```text
server-cert.pem
server-key.pem
```

The certificate includes:

- Common Name: localhost
- DNS SAN: localhost
- IP SAN: 127.0.0.1

The private key is unencrypted in this lab because the local Python server needs to load it directly.

Do not reuse this key outside the lab.

### 10.3 Inspect the Certificate

```bash
openssl x509 \
  -in server-cert.pem \
  -text \
  -noout
```

Locate:

```text
Subject: CN = localhost
```

and:

```text
X509v3 Subject Alternative Name:
    DNS:localhost, IP Address:127.0.0.1
```

### 10.4 Create the HTTPS Server

Create:

```text
server.py
```

Add:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
import ssl


class Handler(BaseHTTPRequestHandler):

    def do_GET(self):
        routes = {
            "/": "Local HTTPS Lab",
            "/admin": "Local admin test endpoint",
            "/api": "Local API endpoint",
            "/api/health": "Healthy"
        }

        response = routes.get(self.path)

        if response is None:
            self.send_response(404)
            self.end_headers()
            self.wfile.write(b"Not Found")
            return

        self.send_response(200)
        self.send_header("Content-Type", "text/plain")
        self.end_headers()

        self.wfile.write(response.encode("utf-8"))


server = HTTPServer(("127.0.0.1", 8443), Handler)

context = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)

context.load_cert_chain(
    certfile="server-cert.pem",
    keyfile="server-key.pem"
)

server.socket = context.wrap_socket(
    server.socket,
    server_side=True
)

print("HTTPS server running at https://localhost:8443")

server.serve_forever()
```

### 10.5 Start the Server

```bash
python3 server.py
```

Expected output:

```text
HTTPS server running at https://localhost:8443
```

Keep this terminal running.

### 10.6 Test the HTTPS Server

Open another terminal.

Run:

```bash
curl https://localhost:8443/api/health
```

Because the certificate is self-signed, the default certificate validation should fail.

Now try:

```bash
curl -k https://localhost:8443/api/health
```

Expected response:

```text
Healthy
```

The `-k` option tells curl to skip certificate verification.

This is useful for demonstrating the behavior, but it should not become your normal HTTPS configuration.

### 10.7 Create a Wordlist

Create:

```text
tls-wordlist.txt
```

Add:

```text
admin
api
api/health
login
dashboard
config
```

### 10.8 Test Feroxbuster Without Special TLS Options

Run:

```bash
feroxbuster \
  -u https://localhost:8443 \
  -w tls-wordlist.txt \
  --no-recursion
```

Observe the TLS validation error.

The server is running, but the client does not trust its certificate.

### 10.9 Test with `--insecure`

Run:

```bash
feroxbuster \
  -u https://localhost:8443 \
  -w tls-wordlist.txt \
  --no-recursion \
  --insecure
```

Feroxbuster should now be able to communicate with the local HTTPS server.

Observe the discovered paths.

### 10.10 Test with `--server-certs`

Run:

```bash
feroxbuster \
  -u https://localhost:8443 \
  -w tls-wordlist.txt \
  --no-recursion \
  --server-certs server-cert.pem
```

The certificate is now supplied as custom trust material.

Because the certificate contains `localhost` and `127.0.0.1` in its SAN extension, the hostname verification can also succeed for these addresses.

Compare this result with the `--insecure` test.

### 10.11 Compare the Results

| Test | Expected Behavior |
|---|---|
| Normal HTTPS request | Certificate validation fails |
| `--insecure` | Certificate validation is disabled |
| `--server-certs server-cert.pem` | Custom certificate is trusted |
| `curl` without `-k` | Certificate validation fails |
| `curl -k` | Request succeeds without certificate validation |

### Lab Questions

1. Why did the first Feroxbuster scan fail?
2. What changed when you used `--insecure`?
3. What changed when you used `--server-certs`?
4. Why is the SAN extension important?
5. Which approach preserves certificate validation?

---

## 11. Understanding TLS Errors

TLS errors can reveal problems with the connection configuration.

### 11.1 Unknown Certificate Authority

Possible message:

```text
certificate signed by unknown authority
```

Possible cause:

The client does not trust the certificate issuer.

Possible solution:

Provide an appropriate trusted CA using:

```bash
--server-certs local-ca.pem
```

### 11.2 Expired Certificate

Possible message:

```text
certificate has expired
```

Possible cause:

The certificate is outside its validity period.

Possible solution:

Use a properly renewed certificate.

Do not automatically bypass validation to hide an expired certificate.

### 11.3 Hostname Mismatch

Possible message:

```text
certificate is not valid for the requested host
```

Possible cause:

The hostname or IP address used in the URL does not match the certificate's Subject Alternative Name.

Possible solution:

- Use the correct hostname.
- Generate a certificate containing the required SAN.
- Verify that the certificate belongs to the intended server.

Adding a certificate to the trust store does not fix a hostname mismatch.

### 11.4 Missing Intermediate Certificate

Possible cause:

The server does not provide the required intermediate certificate chain.

Possible solution:

Configure the server to present the appropriate certificate chain.

### 11.5 TLS Version or Cipher Compatibility

A connection may fail because the client and server cannot agree on compatible TLS parameters.

Possible causes:

- Unsupported TLS version.
- Incompatible cipher suites.
- Incorrect server configuration.
- Outdated software.

Investigate the actual TLS error before changing security settings.

---

## 12. Common Mistakes

### Mistake 1: Treating `--insecure` as a Certificate Fix

It does not repair the certificate.

It disables certificate validation.

### Mistake 2: Confusing Server and Client Certificates

`--server-certs` adds trusted server certificate authorities.

`--client-cert` and `--client-key` provide client identity material for mTLS.

These options serve different purposes.

### Mistake 3: Assuming a Trusted Certificate Always Matches the Hostname

Trust and hostname verification are separate checks.

A certificate can be trusted but still be invalid for the hostname being accessed.

### Mistake 4: Ignoring Certificate Expiration

Expired certificates should be investigated and renewed when necessary.

### Mistake 5: Publishing Private Keys

A private key must remain secret.

Do not upload private keys to GitHub or include them in screenshots.

### Mistake 6: Confusing HTTPS with Authentication

HTTPS encrypts and protects communication.

It does not automatically authenticate application users.

An application can use HTTPS while still requiring separate login credentials or tokens.

---

## 13. Best Practices

1. Prefer properly trusted certificates.
2. Use `--server-certs` when a custom CA is intentionally trusted.
3. Reserve `--insecure` for controlled testing environments.
4. Verify certificate expiration dates.
5. Check Subject Alternative Name entries.
6. Understand certificate chains.
7. Keep client private keys secure.
8. Use client certificates only when the target application requires mTLS.
9. Inspect TLS errors instead of blindly bypassing them.
10. Never assume HTTPS means the application itself is secure.
11. Keep certificate files and private keys out of public repositories.
12. Document certificate configuration in your authorized testing environment.

---

## 14. Knowledge Check

Answer these questions before moving to the next lesson.

### Question 1

What are the three main security properties provided by TLS?

### Question 2

What is the purpose of a Certificate Authority?

### Question 3

Why might a self-signed certificate cause a TLS validation error?

### Question 4

What does this command do?

```bash
feroxbuster \
  -u https://localhost:8443 \
  -w wordlist.txt \
  --insecure
```

### Question 5

What is the difference between `--insecure` and `--server-certs`?

### Question 6

What is the purpose of the Subject Alternative Name (SAN) extension?

### Question 7

What is mutual TLS?

### Question 8

Which Feroxbuster options provide a client certificate and its private key?

### Question 9

Why does adding a trusted CA certificate not necessarily fix a hostname mismatch?

### Practical Challenge

Using your local TLS lab:

1. Generate a self-signed certificate.
2. Inspect its subject and SAN.
3. Start the local HTTPS server.
4. Run Feroxbuster without special certificate options.
5. Record the validation error.
6. Run Feroxbuster with `--insecure`.
7. Run Feroxbuster with `--server-certs`.
8. Compare the two successful approaches.
9. Explain why trusting a certificate is preferable to disabling validation.

Write your findings in a short Markdown report.

---

## 15. Essential Commands

| Purpose | Command |
|---|---|
| Show OpenSSL version | `openssl version` |
| Inspect a certificate | `openssl x509 -in certificate.pem -text -noout` |
| Show certificate validity | `openssl x509 -in certificate.pem -noout -dates` |
| Inspect remote TLS | `openssl s_client -connect host:443 -servername host` |
| Verify certificate against CA | `openssl verify -CAfile ca.pem server.pem` |
| Disable TLS validation | `--insecure` |
| Add custom root certificate | `--server-certs ca.pem` |
| Provide client certificate | `--client-cert client-cert.pem` |
| Provide client private key | `--client-key client-key.pem` |

---

## 16. Lesson Summary

In this lesson, you learned how HTTPS and TLS protect communication between clients and servers.

You explored:

- TLS fundamentals.
- TLS handshake.
- Digital certificates.
- Certificate authorities.
- Certificate chains.
- Self-signed certificates.
- Certificate validation.
- The `--insecure` option.
- The `--server-certs` option.
- Mutual TLS.
- The `--client-cert` and `--client-key` options.
- OpenSSL certificate inspection.
- Practical HTTPS discovery against localhost.

The most important distinction:

**`--insecure` disables certificate validation. `--server-certs` adds trusted certificate material while preserving certificate verification.**

Understanding this difference is essential when working with HTTPS applications.

---

## 17. Next Lesson

**Lesson 24 — Advanced Scanning, Performance Optimization, and Final Assessment**

In the final lesson, you will bring together the concepts covered throughout the academy.

You will learn:

- How to plan a complete discovery workflow.
- How to choose appropriate scan settings.
- How to manage threads and scan limits.
- How to use rate limiting responsibly.
- How to interpret scan results.
- How to save and organize output.
- How to avoid common scanning mistakes.
- How to complete a final practical assessment.

---

## References

- [Feroxbuster Official Command-Line Documentation](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster Official GitHub Repository](https://github.com/epi052/feroxbuster)
- [Feroxbuster Parser Source Code](https://docs.rs/feroxbuster/latest/src/feroxbuster/parser.rs.html)
- [OpenSSL Documentation](https://docs.openssl.org/)
- [OWASP Transport Layer Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)
- [RFC 8446 — The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
