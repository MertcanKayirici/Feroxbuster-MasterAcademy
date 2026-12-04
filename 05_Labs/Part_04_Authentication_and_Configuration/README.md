
# Part 04 — Authentication and Configuration

## Overview

This section focuses on configuring Feroxbuster for authenticated web content discovery and understanding how it interacts with HTTP proxies and HTTPS targets.

In real-world assessments, discovering content often requires more than a basic directory scan. Applications may restrict access to authenticated users, require custom request headers, or operate behind HTTPS and proxy infrastructure.

These labs introduce the configuration techniques needed to handle those scenarios.

## Learning Objectives

By completing this section, you will learn how to:

- Configure custom HTTP request headers.
- Understand cookie-based authentication.
- Perform authenticated content discovery.
- Route Feroxbuster traffic through HTTP proxies.
- Integrate Feroxbuster with Burp Suite.
- Understand normal proxy and replay proxy behavior.
- Work with HTTPS targets.
- Inspect TLS certificates.
- Handle self-signed certificates in controlled environments.
- Understand the security implications of authentication and TLS configuration.

## Lab Structure

| Lab | Topic | Description |
|---|---|---|
| 17 | Custom Headers | Configure custom HTTP headers and inspect header-dependent responses. |
| 18 | Cookie-Based Authentication | Authenticate using session cookies and perform protected content discovery. |
| 19 | Authenticated Discovery | Compare authenticated and unauthenticated enumeration results. |
| 20 | Proxy Configuration | Route Feroxbuster traffic through proxies and inspect requests using Burp Suite. |
| 21 | TLS and HTTPS | Understand TLS certificates and perform HTTPS content discovery. |

## Labs

### Lab 17 — Custom Headers

**File:** [`17_Custom_Headers.md`](17_Custom_Headers.md)

Learn how to:

- Understand HTTP request headers.
- Configure custom headers using `-H`.
- Send authorization-related headers.
- Test header-dependent endpoints.
- Inspect HTTP responses.
- Troubleshoot incorrect header configurations.

### Lab 18 — Cookie-Based Authentication

**File:** [`18_Cookie_Based_Authentication.md`](18_Cookie_Based_Authentication.md)

Learn how to:

- Understand HTTP cookies.
- Identify session cookies.
- Authenticate using curl.
- Save and reuse cookies.
- Configure Feroxbuster using `-b`.
- Perform authenticated discovery.
- Test invalid and revoked sessions.
- Handle session credentials securely.

### Lab 19 — Authenticated Discovery

**File:** [`19_Authenticated_Discovery.md`](19_Authenticated_Discovery.md)

Learn how to:

- Identify public and protected resources.
- Establish authenticated sessions.
- Perform unauthenticated discovery.
- Perform authenticated discovery.
- Compare scan results.
- Investigate authentication-related HTTP responses.
- Identify session-dependent resources.
- Document authenticated discovery findings.

### Lab 20 — Proxy Configuration

**File:** [`20_Proxy_Configuration.md`](20_Proxy_Configuration.md)

Learn how to:

- Understand HTTP proxies.
- Configure Feroxbuster with `--proxy`.
- Integrate Feroxbuster with Burp Suite.
- Inspect HTTP requests and responses.
- Use the `--burp` shortcut.
- Understand `--replay-proxy`.
- Configure replay status codes.
- Troubleshoot proxy connectivity.

### Lab 21 — TLS and HTTPS

**File:** [`21_TLS_and_HTTPS.md`](21_TLS_and_HTTPS.md)

Learn how to:

- Understand HTTP versus HTTPS.
- Explore TLS fundamentals.
- Generate self-signed certificates.
- Inspect certificates using OpenSSL.
- Create a local HTTPS server.
- Run Feroxbuster against HTTPS targets.
- Use `--insecure` when appropriate.
- Understand certificate validation risks.

## Recommended Learning Order

Follow the labs sequentially.

```text
17. Custom Headers
        |
        v
18. Cookie-Based Authentication
        |
        v
19. Authenticated Discovery
        |
        v
20. Proxy Configuration
        |
        v
21. TLS and HTTPS
        |
        v
Part 04 Completed
```

Each lab builds on concepts introduced in earlier exercises.

## Practice Environment

The labs use controlled local environments.

| Environment | Address | Purpose |
|---|---|---|
| Main HTTP Lab | `http://127.0.0.1:8000` | Basic HTTP testing |
| Header Lab | `http://127.0.0.1:8002` | Custom header authentication |
| Cookie Lab | `http://127.0.0.1:8003` | Session-based authentication |
| HTTPS Lab | `https://127.0.0.1:8443` | TLS and certificate testing |
| Burp Suite Proxy | `http://127.0.0.1:8080` | HTTP traffic inspection |

These environments are intended for local practice.

## Completion Checklist

- [ ] Lab 17 — Custom Headers
- [ ] Lab 18 — Cookie-Based Authentication
- [ ] Lab 19 — Authenticated Discovery
- [ ] Lab 20 — Proxy Configuration
- [ ] Lab 21 — TLS and HTTPS

## Section Completion

After completing Part 04, you should be able to configure Feroxbuster for more realistic web application discovery scenarios involving authentication, request customization, proxies, and HTTPS.

The next section moves beyond isolated configuration exercises and focuses on applying Feroxbuster during realistic web application assessments.

**Next Section:** [Part 05 — Real World](../Part_05_Real_World/README.md)

---

## References

- [Feroxbuster — Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster — GitHub Repository](https://github.com/epi052/feroxbuster)
- [Burp Suite Documentation](https://portswigger.net/burp/documentation)
- [OWASP — Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP — Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [OWASP — Transport Layer Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
