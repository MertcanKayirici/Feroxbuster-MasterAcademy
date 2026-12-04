
# Lab 24 — API Endpoint Discovery

## 1. Lab Overview

Modern web applications frequently communicate through Application Programming Interfaces (APIs).

APIs allow frontend applications, mobile applications, and external services to exchange data with backend systems.

During a web content discovery assessment, identifying API-related paths can reveal:

- API entry points.
- Versioned endpoints.
- JSON resources.
- Documentation pages.
- Health and status endpoints.
- Publicly accessible API routes.
- Additional application structure.

Feroxbuster can help discover these resources by sending requests to candidate paths generated from wordlists.

In this lab, you will build a small API-like environment and use Feroxbuster to discover its endpoints.

### Learning Objectives

By the end of this lab, you should be able to:

- Understand common API directory structures.
- Recognize REST API naming conventions.
- Create API-oriented wordlists.
- Discover versioned API paths.
- Enumerate JSON resources.
- Use extension discovery for API-related files.
- Investigate API response behavior.
- Understand the limitations of static content discovery.
- Document API discovery findings.

---

## 2. Understanding API Structures

APIs can use different architectural styles and URL structures.

A common REST-style API might expose endpoints such as:

```text
/api/
/api/v1/
/api/v1/users/
/api/v1/products/
/api/v1/orders/
/api/v1/auth/
/api/v2/
```

Other common API-related paths include:

```text
/api/docs/
/api/swagger/
/swagger/
/swagger-ui/
/openapi.json
/health
/status
```

These paths are examples of common conventions, not universal requirements.

An application may use completely different naming conventions.

### 2.1 Common HTTP Methods

REST APIs commonly use HTTP methods to describe the intended operation.

| Method | Typical Purpose |
|---|---|
| GET | Retrieve a resource. |
| POST | Submit data or create a resource. |
| PUT | Replace a resource. |
| PATCH | Partially update a resource. |
| DELETE | Delete a resource. |

Feroxbuster primarily performs content discovery through HTTP requests. Discovering a path does not automatically test every HTTP method or establish what operations that endpoint supports.

### 2.2 API Response Types

APIs commonly return JSON:

```json
{
  "status": "ok",
  "service": "demo-api",
  "version": "1.0"
}
```

However, a response's content type and body should be inspected before classifying a discovered resource as an API endpoint.

---

## 3. Prepare the Lab Environment

We will extend the existing local web application.

### 3.1 Define the API Directory

```bash
mkdir -p ~/feroxbuster-lab/public/api/v1/users
mkdir -p ~/feroxbuster-lab/public/api/v1/products
mkdir -p ~/feroxbuster-lab/public/api/v1/auth
mkdir -p ~/feroxbuster-lab/public/api/v2
mkdir -p ~/feroxbuster-lab/public/api/docs
```

### 3.2 Create Sample JSON Resources

Create an API status resource:

```bash
cat > ~/feroxbuster-lab/public/api/status.json <<'EOF'
{
  "status": "ok",
  "service": "feroxbuster-lab-api",
  "version": "1.0"
}
EOF
```

Create a version information resource:

```bash
cat > ~/feroxbuster-lab/public/api/v1/version.json <<'EOF'
{
  "api_version": "v1",
  "status": "active"
}
EOF
```

Create a sample users resource:

```bash
cat > ~/feroxbuster-lab/public/api/v1/users/list.json <<'EOF'
{
  "users": [
    {
      "id": 1,
      "username": "demo-user"
    },
    {
      "id": 2,
      "username": "test-user"
    }
  ]
}
EOF
```

Create a sample products resource:

```bash
cat > ~/feroxbuster-lab/public/api/v1/products/list.json <<'EOF'
{
  "products": [
    {
      "id": 101,
      "name": "Demo Product"
    },
    {
      "id": 102,
      "name": "Test Product"
    }
  ]
}
EOF
```

Create a sample API documentation resource:

```bash
cat > ~/feroxbuster-lab/public/api/docs/index.html <<'EOF'
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>API Documentation</title>
</head>
<body>
    <h1>Demo API Documentation</h1>
    <p>Local API discovery training resource.</p>
</body>
</html>
EOF
```

Create a health resource:

```bash
cat > ~/feroxbuster-lab/public/api/health.json <<'EOF'
{
  "status": "healthy"
}
EOF
```

### 3.3 Verify the Structure

```bash
find ~/feroxbuster-lab/public/api -type f
```

Expected structure:

```text
api/
├── status.json
├── health.json
├── v1/
│   ├── version.json
│   ├── users/
│   │   └── list.json
│   ├── products/
│   │   └── list.json
│   └── auth/
├── v2/
└── docs/
    └── index.html
```

This is a static API-like environment.

The JSON files simulate API responses, but the environment does not implement a dynamic REST API or process API operations.

---

## 4. Define the Target

The local application is available at:

```text
http://127.0.0.1:8000
```

Our API base path is:

```text
http://127.0.0.1:8000/api
```

Define the target:

```bash
TARGET="http://127.0.0.1:8000"
API_TARGET="$TARGET/api"
RESULTS="$HOME/feroxbuster-lab/results/api-discovery"
```

Create the results directory:

```bash
mkdir -p "$RESULTS"
```

Verify the API status resource:

```bash
curl -i "$API_TARGET/status.json"
```

Inspect its content:

```bash
curl -s "$API_TARGET/status.json" | python3 -m json.tool
```

A valid JSON response confirms that the sample resource is accessible.

---

## 5. Create an API-Oriented Wordlist

A specialized wordlist can improve discovery when the target is known to expose API-related functionality.

Create a dedicated directory:

```bash
mkdir -p ~/feroxbuster-lab/wordlists/api
```

Create the main API wordlist:

```bash
cat > ~/feroxbuster-lab/wordlists/api/endpoints.txt <<'EOF'
api
v1
v2
users
products
orders
auth
login
register
logout
profile
account
status
health
version
docs
swagger
swagger-ui
openapi
EOF
```

Inspect the wordlist:

```bash
cat ~/feroxbuster-lab/wordlists/api/endpoints.txt
```

Count its entries:

```bash
wc -l ~/feroxbuster-lab/wordlists/api/endpoints.txt
```

### Why Use an API-Oriented Wordlist?

A generic directory wordlist may not contain API-specific naming conventions.

An API-oriented wordlist focuses on likely resources such as:

- API version directories.
- Resource names.
- Authentication routes.
- Documentation paths.
- Health endpoints.
- Status resources.

Wordlist selection should be based on the application's context.

---

## 6. Stage 1 — Initial API Discovery

Run Feroxbuster against the main application.

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/api/endpoints.txt \
  -o "$RESULTS/01-initial-api-discovery.txt"
```

Inspect the results:

```bash
cat "$RESULTS/01-initial-api-discovery.txt"
```

### What to Look For

Pay attention to paths such as:

```text
/api/
/api/v1/
/api/v2/
/api/docs/
/api/status.json
```

Remember that Feroxbuster discovers candidate paths using the supplied wordlist and its recursive behavior.

It does not automatically understand the application's API architecture.

### Analysis

Record:

1. Which API-related paths were discovered?
2. Which paths returned successful responses?
3. Which paths returned redirects or errors?
4. Did the scan identify nested resources?
5. Were there paths that required a more specialized wordlist?

---

## 7. Stage 2 — Enumerate API Versions

Many applications maintain versioned API routes.

For example:

```text
/api/v1/
/api/v2/
/api/v3/
```

Versioning allows an application to introduce changes while maintaining compatibility with older clients.

Create a version-oriented wordlist:

```bash
cat > ~/feroxbuster-lab/wordlists/api/versions.txt <<'EOF'
v1
v2
v3
v4
version
versions
api-v1
api-v2
EOF
```

Run the scan against the API directory:

```bash
feroxbuster -u "$API_TARGET" \
  -w ~/feroxbuster-lab/wordlists/api/versions.txt \
  -o "$RESULTS/02-api-versions.txt"
```

Inspect the output:

```bash
cat "$RESULTS/02-api-versions.txt"
```

### Analysis

Answer these questions:

1. Which API version directories were discovered?
2. Did every candidate version exist?
3. Why might an application maintain multiple API versions?
4. Does discovering a version directory reveal the complete API specification?

---

## 8. Stage 3 — Discover API Resources

REST-style APIs commonly organize resources around entities.

Examples:

```text
/api/v1/users/
/api/v1/products/
/api/v1/orders/
/api/v1/accounts/
```

Create a resource-oriented wordlist:

```bash
cat > ~/feroxbuster-lab/wordlists/api/resources.txt <<'EOF'
users
products
orders
accounts
customers
payments
categories
reports
settings
notifications
EOF
```

Run Feroxbuster against the versioned API directory:

```bash
feroxbuster -u "$API_TARGET/v1" \
  -w ~/feroxbuster-lab/wordlists/api/resources.txt \
  -o "$RESULTS/03-api-resources.txt"
```

Inspect the results:

```bash
cat "$RESULTS/03-api-resources.txt"
```

### What to Investigate

Look for:

- Resource directories.
- Nested endpoints.
- JSON files.
- Unexpectedly accessible paths.
- Similar response behavior across different candidates.

### Important

Discovering `/users/` does not reveal which HTTP methods are supported.

It also does not prove that user data can be accessed without authentication.

Those questions require separate testing.

---

## 9. Stage 4 — Discover JSON Resources

JSON files are common in API-based applications.

Create a file-oriented wordlist:

```bash
cat > ~/feroxbuster-lab/wordlists/api/json-files.txt <<'EOF'
status
health
version
users
products
orders
list
config
openapi
swagger
EOF
```

Run Feroxbuster with the JSON extension:

```bash
feroxbuster -u "$API_TARGET" \
  -w ~/feroxbuster-lab/wordlists/api/json-files.txt \
  -x json \
  -o "$RESULTS/04-json-discovery.txt"
```

Inspect the results:

```bash
cat "$RESULTS/04-json-discovery.txt"
```

### Understand Extension Discovery

The `-x` option appends extensions to wordlist entries.

For example:

```text
status
```

can generate:

```text
/status.json
```

However, this does not discover arbitrary JSON filenames absent from the wordlist.

A suitable wordlist is essential.

### Analysis

1. Which JSON resources were discovered?
2. Which resources returned valid JSON?
3. Did the scan discover resources in nested directories?
4. Why might a JSON response not necessarily be an API endpoint?

---

## 10. Stage 5 — Recursive API Enumeration

API resources may be organized into nested paths.

For example:

```text
/api/v1/users/
/api/v1/products/
/api/v1/orders/
```

Use recursive enumeration:

```bash
feroxbuster -u "$API_TARGET" \
  -w ~/feroxbuster-lab/wordlists/api/endpoints.txt \
  -d 3 \
  -x json \
  -o "$RESULTS/05-recursive-api-discovery.txt"
```

Inspect the output:

```bash
cat "$RESULTS/05-recursive-api-discovery.txt"
```

### Why Is Recursion Useful?

A scan may discover a resource directory without identifying all of its nested resources.

Recursive enumeration can continue discovery below directories that Feroxbuster identifies.

### Analysis

Record:

- Newly discovered nested paths.
- JSON resources.
- Maximum recursion depth.
- Interesting responses.
- Any limitations caused by the wordlist.

Do not assume that recursion guarantees complete API coverage.

---

## 11. Stage 6 — Discover API Documentation

API documentation can provide useful information about an application's structure.

Common documentation-related paths include:

```text
/api/docs/
/swagger/
/swagger-ui/
/openapi.json
/swagger.json
```

Create a documentation wordlist:

```bash
cat > ~/feroxbuster-lab/wordlists/api/documentation.txt <<'EOF'
docs
documentation
swagger
swagger-ui
swagger.json
openapi
openapi.json
api-docs
EOF
```

Run a focused scan:

```bash
feroxbuster -u "$TARGET" \
  -w ~/feroxbuster-lab/wordlists/api/documentation.txt \
  -o "$RESULTS/06-api-documentation.txt"
```

Inspect the results:

```bash
cat "$RESULTS/06-api-documentation.txt"
```

### Analysis

Answer:

1. Which documentation paths were discovered?
2. Were any documentation resources accessible?
3. What information might API documentation expose?
4. Why should documentation exposure be evaluated in application context?

An API documentation page is not automatically a vulnerability. Its exposure must be evaluated against the application's intended access policy.

---

## 12. Stage 7 — Inspect API Responses

Automated discovery identifies candidate paths.

Manual inspection helps determine what those paths actually return.

### Inspect the Status Resource

```bash
curl -i "$API_TARGET/status.json"
```

### Inspect the Health Resource

```bash
curl -i "$API_TARGET/health.json"
```

### Inspect the Version Resource

```bash
curl -i "$API_TARGET/v1/version.json"
```

### Inspect the Users Resource

```bash
curl -i "$API_TARGET/v1/users/list.json"
```

### Inspect the Products Resource

```bash
curl -i "$API_TARGET/v1/products/list.json"
```

### Inspect Response Headers

```bash
curl -s -D - -o /dev/null "$API_TARGET/status.json"
```

Look for headers such as:

```text
HTTP/1.0 200 OK
Content-Type: application/json
Content-Length: ...
```

The exact headers depend on the server.

### Validate JSON

Use Python to validate a response:

```bash
curl -s "$API_TARGET/status.json" | python3 -m json.tool
```

If the response is not valid JSON, investigate the actual response body before classifying the resource.

---

## 13. Stage 8 — Understand API Discovery Limitations

Feroxbuster is a content discovery tool, not a complete API security testing framework.

It does not automatically:

- Understand API business logic.
- Discover every dynamically generated route.
- Enumerate every supported HTTP method.
- Determine whether an endpoint requires authentication.
- Test authorization rules.
- Validate API input handling.
- Identify all API vulnerabilities.
- Generate a complete OpenAPI specification.

### Common API Discovery Challenges

**Dynamic Endpoints**

Some API routes are generated dynamically and cannot be discovered using static wordlists alone.

**Authentication Requirements**

An endpoint may exist but require a valid token or session.

**Versioned APIs**

Different versions may expose different routes and behavior.

**HTTP Method Differences**

An endpoint may respond differently to GET, POST, PUT, PATCH, or DELETE.

**Rate Limiting**

An application may restrict repeated requests.

**Generic Responses**

An application may return similar responses for existing and nonexistent paths.

**Incomplete Wordlists**

A wordlist cannot discover candidate paths that it does not contain.

Understanding these limitations prevents incorrect conclusions.

---

## 14. Stage 9 — Organize API Discovery Results

Your results directory should contain files similar to:

```text
api-discovery/
├── 01-initial-api-discovery.txt
├── 02-api-versions.txt
├── 03-api-resources.txt
├── 04-json-discovery.txt
├── 05-recursive-api-discovery.txt
└── 06-api-documentation.txt
```

List the generated files:

```bash
find "$RESULTS" -maxdepth 1 -type f -print
```

Check their sizes:

```bash
du -h "$RESULTS"/*
```

### Recommended Finding Table

| Path | Status | Content Type | Observation |
|---|---|---|---|
| `/api/status.json` | | | |
| `/api/health.json` | | | |
| `/api/v1/version.json` | | | |
| `/api/v1/users/list.json` | | | |
| `/api/v1/products/list.json` | | | |

Fill in the actual values from your test results.

Do not copy expected values without verifying the responses.

---

## 15. Practical Assessment Tasks

Complete these tasks independently.

### Task 1 — Prepare the API Environment

Create the directory structure and sample JSON resources.

Verify that the local web server can serve them.

### Task 2 — Build an API Wordlist

Create a wordlist containing at least 20 API-related candidates.

Organize the entries into logical categories.

### Task 3 — Perform Initial Discovery

Run Feroxbuster against the main application.

Identify API-related paths.

### Task 4 — Enumerate API Versions

Create a version-specific wordlist.

Discover the available version paths.

### Task 5 — Discover API Resources

Enumerate users, products, orders, and other resource candidates.

Record the discovered paths.

### Task 6 — Discover JSON Files

Use `-x json` with an appropriate wordlist.

Compare the results with your initial discovery scan.

### Task 7 — Perform Recursive Enumeration

Run a recursive scan with a maximum depth of three.

Identify nested API resources.

### Task 8 — Discover Documentation

Search for documentation-related paths.

Inspect any discovered resources.

### Task 9 — Verify Responses

Use curl to inspect at least five resources.

Record status codes, content types, and response bodies.

### Task 10 — Write an API Discovery Report

Your report should include:

- Target information.
- API structure.
- Discovered versions.
- Discovered resources.
- JSON response observations.
- Documentation paths.
- Commands used.
- Limitations.
- Conclusion.

---

## 16. Knowledge Check

Answer these questions before continuing.

1. What is an API?
2. What is a REST-style API?
3. What is the purpose of API versioning?
4. Name five common API-related paths.
5. What is the difference between an API resource and an API version?
6. Why are API-oriented wordlists useful?
7. What does the `-x json` option do?
8. Why is recursive enumeration useful for API discovery?
9. Does discovering an API endpoint reveal its supported HTTP methods?
10. Why should API responses be inspected manually?
11. What is the purpose of an OpenAPI specification?
12. Why might an API endpoint require authentication?
13. What can cause false positives during API discovery?
14. Can Feroxbuster automatically identify API business logic vulnerabilities?
15. What information should be included in an API discovery report?

---

## 17. Lab Completion Criteria

This lab is complete when:

- You understand common API URL structures.
- You have created the local API-like environment.
- You have built an API-oriented wordlist.
- You have discovered API-related paths.
- You have enumerated API versions.
- You have discovered resource directories.
- You have identified JSON resources.
- You have performed recursive enumeration.
- You have investigated documentation paths.
- You have manually inspected API responses.
- You understand the limitations of Feroxbuster for API assessment.
- You have produced a structured API discovery report.

---

## 18. Next Lab

**Lab 25 — Authenticated Web Assessment**

In the next lab, you will combine authentication techniques with a structured web content discovery workflow.

Topics include:

- Understanding authenticated application areas.
- Obtaining session cookies from a controlled login flow.
- Passing cookies to Feroxbuster.
- Discovering protected resources.
- Comparing authenticated and unauthenticated results.
- Identifying authentication-related scan limitations.
- Protecting session credentials.
- Documenting authenticated discovery results.

---

## References

- [Feroxbuster — Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster — GitHub Repository](https://github.com/epi052/feroxbuster)
- [OWASP — Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP — Web Service Testing](https://owasp.org/www-project-web-security-testing-guide/)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [MDN — HTTP Request Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)
- [curl — Official Documentation](https://curl.se/docs/)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
