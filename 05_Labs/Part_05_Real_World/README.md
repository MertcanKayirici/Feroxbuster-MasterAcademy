
# Part 05 — Real-World Assessments

## Overview

This section focuses on applying Feroxbuster to realistic web application content discovery scenarios.

You will move beyond basic directory enumeration and learn how to assess different application components, including CMS platforms, API resources, authenticated areas, and larger web applications.

The labs combine practical enumeration techniques with structured assessment workflows, result verification, and evidence management.

## Learning Objectives

By completing this section, you will learn how to:

- Perform structured web application assessments.
- Discover CMS-related content and resources.
- Enumerate API endpoints and API-like resources.
- Perform authenticated content discovery.
- Assess larger web applications efficiently.
- Configure concurrency and request rate limits.
- Apply filtering and recursion strategies.
- Verify discovered resources.
- Organize scan results and assessment evidence.
- Produce a comprehensive content discovery report.

## Lab Structure

| Lab | Topic | Description |
|---|---|---|
| 22 | [Web Application Assessment](22_Web_Application_Assessment.md) | Perform a structured content discovery assessment against a web application. |
| 23 | [CMS Content Discovery](23_CMS_Content_Discovery.md) | Discover CMS-related directories, files, administrative paths, and resources. |
| 24 | [API Endpoint Discovery](24_API_Endpoint_Discovery.md) | Identify API-like paths, versioned resources, and JSON files. |
| 25 | [Authenticated Web Assessment](25_Authenticated_Web_Assessment.md) | Perform content discovery using authentication cookies and custom headers. |
| 26 | [Large Web Application Assessment](26_Large_Web_Application_Assessment.md) | Manage large assessments using specialized wordlists, concurrency, recursion, and filtering. |
| 27 | [Full Content Discovery Assessment](27_Full_Content_Discovery_Assessment.md) | Combine the techniques into a complete content discovery workflow. |

## Recommended Learning Order

Follow the labs in numerical order.

1. **Lab 22 — Web Application Assessment**

   Learn how to approach a web application assessment and identify its accessible resources.

2. **Lab 23 — CMS Content Discovery**

   Practice identifying CMS-related paths, files, and application components.

3. **Lab 24 — API Endpoint Discovery**

   Explore API-like structures, versioned resources, and JSON responses.

4. **Lab 25 — Authenticated Web Assessment**

   Learn how authentication cookies and custom headers affect content discovery.

5. **Lab 26 — Large Web Application Assessment**

   Apply controlled scanning strategies to larger application environments.

6. **Lab 27 — Full Content Discovery Assessment**

   Combine the previous techniques into a complete assessment and reporting workflow.

## Practical Environment

The exercises use the local Feroxbuster lab environment.

Main target:

```text
http://127.0.0.1:8000
```

Additional test environments:

| Environment | Target | Purpose |
|---|---|---|
| Main Web Application | `http://127.0.0.1:8000` | General web application assessment |
| Wildcard Server | `http://127.0.0.1:8001` | Wildcard response analysis |
| Header Authentication | `http://127.0.0.1:8002` | Custom header testing |
| Cookie Authentication | `http://127.0.0.1:8003` | Authenticated content discovery |
| HTTPS Server | `https://127.0.0.1:8443` | TLS and HTTPS testing |

Some environments are reused from earlier sections.

Follow each lab's setup instructions before running its exercises.

## Key Feroxbuster Features

The following options and capabilities are particularly relevant to this section:

| Feature | Purpose |
|---|---|
| `-w` | Select a wordlist |
| `-x` | Append file extensions to wordlist entries |
| `-d` | Control maximum recursion depth |
| `-t` | Configure concurrent threads |
| `-L` | Limit concurrent directory scans |
| `--rate-limit` | Limit requests per second per directory scan |
| `-b` | Send authentication cookies |
| `-H` | Send custom HTTP headers |
| `-C` | Exclude selected HTTP status codes |
| `-S` | Filter responses by size |
| `--json` | Generate newline-delimited JSON output |
| `--auto-tune` | Enable automatic request-rate tuning |
| `--auto-bail` | Stop directory scans when excessive errors occur |
| `--smart` | Enable smart scanning features |
| `--thorough` | Enable thorough scanning features |

Refer to the official documentation for complete option behavior and configuration details.

## Completion Checklist

- [ ] Complete Lab 22 — Web Application Assessment.
- [ ] Complete Lab 23 — CMS Content Discovery.
- [ ] Complete Lab 24 — API Endpoint Discovery.
- [ ] Complete Lab 25 — Authenticated Web Assessment.
- [ ] Complete Lab 26 — Large Web Application Assessment.
- [ ] Complete Lab 27 — Full Content Discovery Assessment.
- [ ] Verify discovered resources independently.
- [ ] Preserve and organize scan outputs.
- [ ] Complete the knowledge checks.
- [ ] Prepare a final content discovery assessment report.

## Expected Outcome

After completing this section, you should be able to use Feroxbuster as part of a structured web application content discovery workflow.

You should understand how to select wordlists, investigate application components, handle authenticated resources, control scan behavior, verify findings, and document assessment results.

The emphasis is on understanding the methodology rather than simply executing commands.

## Next Section

**Part 06 — CTF and Hack The Box**

The next section applies your Feroxbuster knowledge to practical CTF and Hack The Box training environments.

Topics include:

- Web enumeration fundamentals.
- Hidden content discovery.
- TryHackMe labs.
- Hack The Box web enumeration.
- CTF content discovery challenges.

---

## References

- [Feroxbuster — Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster — Command-Line Options](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster — GitHub Repository](https://github.com/epi052/feroxbuster)
- [OWASP — Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
