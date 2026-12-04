
# Part 01 — Basics

Welcome to the first practical lab series of **Feroxbuster Master Academy**.

This section introduces the fundamental workflow of Feroxbuster, starting with environment preparation and progressing toward file discovery and scan result analysis.

The objective is to build a solid foundation before moving into advanced enumeration techniques.

---

## Learning Objectives

By completing this section, you will learn how to:

- Prepare a local web testing environment.
- Run your first Feroxbuster scan.
- Discover web directories.
- Identify files using extension-based discovery.
- Understand HTTP response codes.
- Interpret Feroxbuster scan output.
- Verify discovered resources manually.
- Save and review scan results.

---

## Lab Structure

| Lab | Title | Description |
|---|---|---|
| 01 | [Lab Environment](01_Lab_Environment.md) | Prepare a local web server and testing environment. |
| 02 | [First Feroxbuster Scan](02_First_Feroxbuster_Scan.md) | Execute your first scan and understand the basic command structure. |
| 03 | [Basic Directory Discovery](03_Basic_Directory_Discovery.md) | Discover directories and understand basic directory enumeration. |
| 04 | [File and Extension Discovery](04_File_and_Extension_Discovery.md) | Discover files using extension-based enumeration. |
| 05 | [Reading Scan Results](05_Reading_Scan_Results.md) | Interpret HTTP responses, metadata, and scan output. |

---

## Recommended Learning Order

Complete the labs sequentially.

```text
01. Lab Environment
       |
       v
02. First Feroxbuster Scan
       |
       v
03. Basic Directory Discovery
       |
       v
04. File and Extension Discovery
       |
       v
05. Reading Scan Results
       |
       v
    Part 01 Complete
```

Each lab builds on concepts introduced in previous exercises.

---

## Requirements

Before starting, make sure you have:

- Feroxbuster installed and accessible from your terminal.
- Python 3 installed.
- A terminal environment.
- Basic familiarity with HTTP requests.
- A text editor for reviewing wordlists and results.

The practical exercises use a local web server.

### Default Lab Target

```text
http://127.0.0.1:8000
```

### Lab Directory

```text
~/feroxbuster-lab/
```

### Results Directory

```text
~/feroxbuster-lab/results/
```

---

## Practice Guidelines

Follow these guidelines throughout the lab series:

1. Execute every command yourself.
2. Observe the output instead of copying commands blindly.
3. Understand why each parameter is used.
4. Verify interesting findings manually.
5. Record important observations.
6. Experiment with different wordlists and extensions.
7. Complete the knowledge checks before moving forward.

Use only your local lab or systems for which you have explicit authorization.

---

## Completion Checklist

- [ ] Lab 01 — Lab Environment
- [ ] Lab 02 — First Feroxbuster Scan
- [ ] Lab 03 — Basic Directory Discovery
- [ ] Lab 04 — File and Extension Discovery
- [ ] Lab 05 — Reading Scan Results

---

## What's Next?

After completing Part 01, continue with:

**Part 02 — Enumeration**

You will explore more advanced discovery techniques, including:

- Wordlist enumeration
- Recursive enumeration
- Recursion depth control
- Multiple extension discovery
- Advanced target enumeration

The next section focuses on improving discovery coverage and understanding how Feroxbuster explores larger web application structures.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
