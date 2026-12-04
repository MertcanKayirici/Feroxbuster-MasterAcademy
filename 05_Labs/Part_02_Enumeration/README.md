
# Part 02 — Enumeration

## Overview

Enumeration is one of the most important stages of web content discovery.

After learning the basic Feroxbuster workflow, it is time to explore how wordlists, recursion, depth control, and file extensions work together.

In this section, you will perform progressively more advanced enumeration tasks against a controlled local web application.

The objective is to develop a structured approach to discovering directories and files while understanding how scan configuration affects coverage and request volume.

---

## Learning Objectives

By completing this section, you will be able to:

- Select appropriate wordlists for different enumeration objectives.
- Perform wordlist-based content discovery.
- Understand recursive directory enumeration.
- Control recursion depth.
- Discover files using multiple extensions.
- Combine wordlists, extensions, and recursion.
- Perform targeted enumeration against discovered directories.
- Organize and verify enumeration results.
- Build a repeatable enumeration workflow.

---

## Lab Environment

All practical exercises use the local web application created in Part 01.

**Target URL:**

```text
http://127.0.0.1:8000
```

**Lab directory:**

```text
~/feroxbuster-lab/
```

**Start the local web server:**

```bash
cd ~/feroxbuster-lab/public

python3 -m http.server 8000 --bind 127.0.0.1
```

Keep the server running while completing the exercises.

---

## Labs

| Lab | Title | Description |
|---|---|---|
| 06 | Wordlist Enumeration | Explore custom wordlists and their impact on content discovery. |
| 07 | Recursive Enumeration | Discover nested directories using recursive scanning. |
| 08 | Depth Control | Control how deeply Feroxbuster explores directory structures. |
| 09 | Multiple Extensions | Discover files using multiple file extensions. |
| 10 | Advanced Target Enumeration | Combine enumeration techniques into a structured workflow. |

---

## Recommended Learning Order

Complete the labs sequentially.

### Stage 1 — Wordlist Enumeration

**Lab 06: Wordlist Enumeration**

Learn how to use different wordlists and understand how wordlist quality affects discovery results.

### Stage 2 — Recursive Enumeration

**Lab 07: Recursive Enumeration**

Learn how Feroxbuster automatically explores discovered directories.

### Stage 3 — Recursion Depth

**Lab 08: Depth Control**

Understand how to limit recursive scanning and manage enumeration scope.

### Stage 4 — Multiple Extensions

**Lab 09: Multiple Extensions**

Discover different file types by combining multiple extensions with wordlist entries.

### Stage 5 — Advanced Enumeration

**Lab 10: Advanced Target Enumeration**

Combine the techniques learned in previous labs to build a structured enumeration workflow.

---

## Key Commands Reference

| Command | Purpose |
|---|---|
| `-w` | Specify a wordlist. |
| `-x` | Test additional file extensions. |
| `-d` | Set maximum recursion depth. |
| `--no-recursion` | Disable recursive scanning. |
| `-t` | Configure the number of threads. |
| `-o` | Save scan results to an output file. |
| `-u` | Specify the target URL. |

### Example — Combined Enumeration

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w ~/feroxbuster-lab/wordlists/extended-directories.txt \
  -x html,txt,json \
  -d 2 \
  -o ~/feroxbuster-lab/results/enumeration-results.txt
```

This command combines:

- A custom wordlist.
- Multiple file extensions.
- Recursive directory discovery.
- A maximum recursion depth of 2.
- Persistent output.

---

## Practical Recommendations

1. Start with a suitable wordlist instead of immediately using the largest available list.
2. Use recursion when nested directories are relevant to the assessment.
3. Control recursion depth to manage scan scope.
4. Select extensions based on the technologies and resources you are investigating.
5. Investigate interesting directories separately.
6. Save results so that different scan configurations can be compared.
7. Verify important findings with tools such as `curl`.
8. Perform enumeration only against systems you own or have explicit authorization to assess.

---

## Section Completion Checklist

- [ ] Completed Lab 06 — Wordlist Enumeration.
- [ ] Completed Lab 07 — Recursive Enumeration.
- [ ] Completed Lab 08 — Depth Control.
- [ ] Completed Lab 09 — Multiple Extensions.
- [ ] Completed Lab 10 — Advanced Target Enumeration.
- [ ] Compared different wordlists.
- [ ] Tested recursive enumeration.
- [ ] Compared different recursion depths.
- [ ] Tested multiple file extensions.
- [ ] Performed targeted enumeration.
- [ ] Saved and reviewed scan results.
- [ ] Verified discovered resources manually.

---

## Next Section

**Part 03 — Filtering**

In the next section, you will learn how to analyze Feroxbuster responses and reduce irrelevant results.

Topics include:

- HTTP status code filtering.
- Response size filtering.
- Word and line count filtering.
- Regular expression filtering.
- Wildcard response handling.
- Combined filtering techniques.

**Next Lab:** `11_Status_Code_Filtering.md`

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
