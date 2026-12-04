
# Part 03 — Filtering

## Overview

Welcome to **Part 03 — Filtering** of Feroxbuster Master Academy.

During web content discovery, not every HTTP response represents a meaningful resource.

Applications may return:

- Repeated HTTP status codes.
- Generic error pages.
- Soft 404 responses.
- Similar response bodies.
- Identical response sizes.
- Unwanted application messages.
- Wildcard responses.

Filtering helps reduce irrelevant results and makes content discovery more efficient.

In this section, you will learn how to analyze HTTP responses and apply Feroxbuster's filtering capabilities to identify potentially meaningful resources.

---

## Learning Objectives

By completing this section, you will be able to:

- Filter responses by HTTP status code.
- Filter responses by response body size.
- Filter responses by word count.
- Filter responses by line count.
- Use regular expressions to filter response content.
- Identify wildcard response behavior.
- Understand automatic wildcard filtering.
- Combine multiple filtering techniques.
- Recognize false positives and false negatives.
- Build a repeatable filtering workflow.

---

## Labs

| Lab | Title | Description |
|---|---|---|
| 11 | [Status Code Filtering](11_Status_Code_Filtering.md) | Filter HTTP responses using status codes. |
| 12 | [Response Size Filtering](12_Response_Size_Filtering.md) | Identify and filter responses based on body size. |
| 13 | [Word and Line Filtering](13_Word_and_Line_Filtering.md) | Filter responses using word and line counts. |
| 14 | [Regex Filtering](14_Regex_Filtering.md) | Use regular expressions to identify unwanted response patterns. |
| 15 | [Wildcard Response Handling](15_Wildcard_Response_Handling.md) | Investigate wildcard responses and automatic filtering. |
| 16 | [Combined Filtering](16_Combined_Filtering.md) | Combine filtering techniques into a practical configuration. |

---

## Required Environment

Before starting this section, make sure you have:

- Feroxbuster installed and accessible from the terminal.
- A working local web server.
- The lab environment created in Part 01.
- The wordlists created throughout previous labs.
- Basic knowledge of HTTP status codes.
- Basic terminal and command-line experience.

### Target Environment

The main target used throughout the labs is:

```text
http://127.0.0.1:8000
```

The wildcard test environment introduced in Lab 15 uses:

```text
http://127.0.0.1:8001
```

### Start the Main Lab Server

```bash
cd ~/feroxbuster-lab/public

python3 -m http.server 8000 --bind 127.0.0.1
```

### Start the Wildcard Test Server

```bash
cd ~/feroxbuster-lab/wildcard

python3 wildcard_server.py
```

Keep each server running in a separate terminal.

---

## Important Feroxbuster Filtering Options

| Option | Description |
|---|---|
| `-s` | Include selected HTTP status codes. |
| `-C` | Exclude selected HTTP status codes. |
| `-S` | Filter by response body size. |
| `-W` | Filter by response word count. |
| `-N` | Filter by response line count. |
| `-X` | Filter using a regular expression. |
| `--filter-similar-to` | Filter responses based on similarity to a reference response. |
| `--dont-filter` | Disable automatic wildcard response filtering. |

### Important Notes

- `-s` and `-C` cannot be used together.
- Response size, word count, line count, and regex filters examine different response characteristics.
- `--dont-filter` disables automatic wildcard filtering, not manually configured filters.
- Aggressive filtering can remove legitimate resources.
- Always inspect suspicious results manually.

---

## Recommended Learning Workflow

Follow this sequence throughout Part 03:

1. Run an unfiltered baseline scan.
2. Inspect known existing resources.
3. Inspect nonexistent resources.
4. Identify repeated response characteristics.
5. Test individual filtering options.
6. Compare filtered and unfiltered results.
7. Combine validated filters.
8. Investigate possible false positives.
9. Investigate possible false negatives.
10. Document your final configuration.

Do not combine every available filter immediately.

Understanding why a response is being filtered is more important than simply reducing the number of results.

---

## Practical Exercises

By the end of this section, you should have completed the following practical exercises:

- [ ] Perform status code filtering.
- [ ] Measure response body sizes.
- [ ] Apply word count filtering.
- [ ] Apply line count filtering.
- [ ] Create and test regex patterns.
- [ ] Identify wildcard responses.
- [ ] Compare automatic and disabled wildcard filtering.
- [ ] Investigate false positives.
- [ ] Investigate false negatives.
- [ ] Build a combined filtering configuration.
- [ ] Document the results of your experiments.

---

## Knowledge and Skills Checklist

Use this checklist to evaluate your understanding.

- [ ] I understand how HTTP status code filtering works.
- [ ] I can distinguish status code inclusion from exclusion.
- [ ] I understand response size filtering.
- [ ] I understand word and line count filtering.
- [ ] I can create basic regular expressions.
- [ ] I understand wildcard response behavior.
- [ ] I can investigate soft 404 responses.
- [ ] I understand automatic wildcard filtering.
- [ ] I know when to use `--dont-filter`.
- [ ] I can combine multiple filtering options.
- [ ] I understand false positives and false negatives.
- [ ] I can manually validate suspicious discoveries.

---

## Completion Criteria

Part 03 is complete when you can independently analyze HTTP responses, select appropriate filtering techniques, and explain why each filter is included in your Feroxbuster command.

You should be able to distinguish meaningful discoveries from generic application responses without relying entirely on automatic filtering.

---

## Next Section

**Part 04 — Authentication and Configuration**

In the next section, you will learn how to configure Feroxbuster requests for applications that require additional headers, cookies, authentication, proxy settings, and HTTPS connections.

### Upcoming Labs

| Lab | Title |
|---|---|
| 17 | Custom Headers |
| 18 | Cookie-Based Authentication |
| 19 | Authenticated Discovery |
| 20 | Proxy Configuration |
| 21 | TLS and HTTPS |

---

## References

- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster Command Line Documentation](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster GitHub Repository](https://github.com/epi052/feroxbuster)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
