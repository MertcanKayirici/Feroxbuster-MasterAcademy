
# Lab 01 — Feroxbuster Lab Environment

## 1. Lab Overview

Before running practical Feroxbuster exercises, we need a controlled web application environment.

In this lab, you will build a small local website containing:

- Public web pages
- Nested directories
- HTML and PHP-like files
- Static assets
- A documentation section
- A simulated administration area
- Several intentionally discoverable paths

The environment will run on your local machine. No external target is required.

### Learning Objectives

By the end of this lab, you should be able to:

- Prepare a local web discovery environment.
- Understand the directory structure of a test application.
- Start and stop a local HTTP server.
- Verify HTTP connectivity.
- Identify the target URL and port.
- Prepare a repeatable environment for later exercises.

---

## 2. Requirements

Make sure the following tools are available:

| Tool | Purpose |
|---|---|
| Feroxbuster | Content discovery |
| Python 3 | Local HTTP server |
| Terminal | Execute commands |
| Text editor | Create and inspect test files |
| curl | Verify HTTP responses |

### Verify Your Installation

Check Python:

```bash
python3 --version
```

Check Feroxbuster:

```bash
feroxbuster --version
```

Check curl:

```bash
curl --version
```

If a command is unavailable, install or configure the missing tool before continuing.

---

## 3. Create the Lab Directory

Create a dedicated directory for the exercise:

```bash
mkdir -p ~/feroxbuster-lab
cd ~/feroxbuster-lab
```

Create the website structure:

```bash
mkdir -p public/assets
mkdir -p public/docs
mkdir -p public/admin
mkdir -p public/backup
mkdir -p public/api
mkdir -p public/uploads
mkdir -p public/internal/reports
```

The resulting directory structure will look like this:

```text
feroxbuster-lab/
└── public/
    ├── index.html
    ├── about.html
    ├── contact.html
    ├── assets/
    │   ├── style.css
    │   └── app.js
    ├── docs/
    │   ├── index.html
    │   ├── getting-started.html
    │   └── api.html
    ├── admin/
    │   ├── index.html
    │   └── dashboard.html
    ├── backup/
    │   └── old-site.html
    ├── api/
    │   └── status.json
    ├── uploads/
    │   └── sample.txt
    └── internal/
        └── reports/
            └── quarterly.html
```

This structure intentionally contains multiple levels of directories so that later labs can demonstrate recursive discovery.

---

## 4. Create the Test Website

### 4.1 Main Page

Create `public/index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Feroxbuster Training Lab</title>
    <link rel="stylesheet" href="/assets/style.css">
</head>
<body>
    <h1>Feroxbuster Training Lab</h1>
    <p>Welcome to the local content discovery environment.</p>

    <nav>
        <a href="/about.html">About</a>
        <a href="/contact.html">Contact</a>
        <a href="/docs/">Documentation</a>
    </nav>
</body>
</html>
```

### 4.2 Additional Public Pages

Create `public/about.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>About</title>
</head>
<body>
    <h1>About This Lab</h1>
    <p>This is a controlled web discovery environment.</p>
</body>
</html>
```

Create `public/contact.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Contact</title>
</head>
<body>
    <h1>Contact</h1>
    <p>Training environment contact page.</p>
</body>
</html>
```

### 4.3 Documentation Pages

Create `public/docs/index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Documentation</title>
</head>
<body>
    <h1>Documentation</h1>
    <p>Documentation index for the training application.</p>
</body>
</html>
```

Create `public/docs/getting-started.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Getting Started</title>
</head>
<body>
    <h1>Getting Started</h1>
    <p>Introduction to the training application.</p>
</body>
</html>
```

Create `public/docs/api.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>API Documentation</title>
</head>
<body>
    <h1>API Documentation</h1>
    <p>Local API documentation page.</p>
</body>
</html>
```

### 4.4 Administration Pages

Create `public/admin/index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Admin</title>
</head>
<body>
    <h1>Administration Area</h1>
    <p>Simulated administration page.</p>
</body>
</html>
```

Create `public/admin/dashboard.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Dashboard</title>
</head>
<body>
    <h1>Admin Dashboard</h1>
    <p>Simulated dashboard page.</p>
</body>
</html>
```

### 4.5 Additional Discovery Targets

Create `public/backup/old-site.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Old Website</title>
</head>
<body>
    <h1>Archived Website</h1>
    <p>Example backup directory content.</p>
</body>
</html>
```

Create `public/api/status.json`:

```json
{
    "application": "Feroxbuster Training Lab",
    "status": "online",
    "environment": "local"
}
```

Create `public/uploads/sample.txt`:

```text
This is a sample text file for Feroxbuster discovery exercises.
```

Create `public/internal/reports/quarterly.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Quarterly Report</title>
</head>
<body>
    <h1>Internal Training Report</h1>
    <p>Example nested resource for recursive discovery.</p>
</body>
</html>
```

### 4.6 Static Assets

Create `public/assets/style.css`:

```css
body {
    font-family: Arial, sans-serif;
    margin: 40px;
}

h1 {
    color: #333;
}
```

Create `public/assets/app.js`:

```javascript
console.log("Feroxbuster Training Lab");
```

---

## 5. Verify the Directory Structure

Run:

```bash
find public -type f | sort
```

Count the files:

```bash
find public -type f | wc -l
```

You should have 13 files.

Check the directory structure:

```bash
find public -type d | sort
```

If the expected files are missing, create them before starting the server.

---

## 6. Start the Local Web Server

Navigate to the project directory:

```bash
cd ~/feroxbuster-lab/public
```

Start Python's built-in HTTP server:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Expected output:

```text
Serving HTTP on 127.0.0.1 port 8000
```

Your local target is:

```text
http://127.0.0.1:8000
```

Keep this terminal open while performing the exercises.

### Important

Python's built-in HTTP server serves static files.

It does not execute PHP, authenticate users, or behave like a production web application.

Files ending in `.php` will not execute PHP code in this environment.

---

## 7. Verify HTTP Connectivity

Open a second terminal.

Check the main page:

```bash
curl -I http://127.0.0.1:8000/
```

Check an existing page:

```bash
curl -i http://127.0.0.1:8000/about.html
```

Check a nested resource:

```bash
curl -i http://127.0.0.1:8000/docs/getting-started.html
```

Check a nonexistent resource:

```bash
curl -i http://127.0.0.1:8000/does-not-exist
```

Observe the HTTP status codes.

| Request | Expected Result |
|---|---|
| `/` | 200 OK |
| `/about.html` | 200 OK |
| `/docs/` | 200 OK |
| `/docs/getting-started.html` | 200 OK |
| `/api/status.json` | 200 OK |
| `/does-not-exist` | 404 Not Found |

Understanding these responses will be important in the filtering exercises.

---

## 8. Verify the Target in a Browser

Open the following address:

```text
http://127.0.0.1:8000
```

You should see the Feroxbuster Training Lab homepage.

Try opening these resources manually:

```text
http://127.0.0.1:8000/docs/
http://127.0.0.1:8000/admin/
http://127.0.0.1:8000/api/status.json
http://127.0.0.1:8000/internal/reports/quarterly.html
```

These URLs are known in advance because we created the files ourselves.

Later, you will use Feroxbuster to discover them without manually browsing to each location.

---

## 9. Stop the Web Server

Return to the terminal running the Python server.

Press:

```text
CTRL + C
```

The server should stop.

You can start it again whenever you need the lab environment.

---

## 10. Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| Port 8000 is already in use | Another process is using the port | Use another available port |
| Connection refused | Server is not running | Start the Python server |
| 404 response for an expected file | Incorrect file path | Inspect the directory structure |
| Permission denied | Insufficient file permissions | Check file and directory permissions |
| Homepage does not load | Incorrect working directory | Start the server inside `public/` |
| Feroxbuster cannot connect | Incorrect target URL | Verify the server address and port |

### Use Another Port

If port 8000 is unavailable:

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

Your new target becomes:

```text
http://127.0.0.1:8080
```

Use the updated URL in subsequent exercises.

---

## 11. Lab Checklist

Complete the following tasks before moving to the next lab.

- [ ] Verify Python 3 installation.
- [ ] Verify Feroxbuster installation.
- [ ] Create the `feroxbuster-lab` directory.
- [ ] Create the website directory structure.
- [ ] Create all 13 test files.
- [ ] Start the local HTTP server.
- [ ] Open the homepage in a browser.
- [ ] Verify existing resources with `curl`.
- [ ] Verify a nonexistent resource returns 404.
- [ ] Stop and restart the server successfully.

---

## 12. Knowledge Check

Answer these questions before continuing.

1. What is the purpose of creating a local lab environment?
2. Which command starts the Python HTTP server on port 8000?
3. What is the difference between `127.0.0.1` and an externally hosted target?
4. What HTTP status code should an existing HTML file return?
5. Why does Python's built-in HTTP server not execute PHP files?
6. Which directory contains the nested quarterly report?
7. Why should you verify connectivity before running Feroxbuster?

---

## 13. Completion Criteria

This lab is complete when:

- The local web server starts successfully.
- The homepage is accessible.
- The expected files return successful HTTP responses.
- A nonexistent resource returns a 404 response.
- You understand the directory structure and target URL.

The environment created here will be reused throughout the Basic Labs and selected exercises in later sections.

---

## 14. Next Lab

**Lab 02 — First Feroxbuster Scan**

You will run your first Feroxbuster scan against the local training website and learn how to interpret the initial discovery results.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
