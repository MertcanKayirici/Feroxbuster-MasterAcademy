
# Filtering Options Reference

## 1. Introduction

Feroxbuster provides several filtering options to control which HTTP responses appear in scan results.

Filtering helps reduce noise and makes potentially interesting responses easier to identify.

You can filter responses based on:

- HTTP status codes.
- Response body size.
- Word count.
- Line count.
- Regular expression matches.
- Similarity to a known response.

Filtering changes which results are displayed. It does not make an inaccessible resource accessible or prove that a hidden resource exists.

---

## 2. Status Code Filtering

Feroxbuster provides two status-code options:

| Option | Description |
|---|---|
| `-C`, `--filter-status` | Excludes specified status codes (deny-list) |
| `-s`, `--status-codes` | Includes only specified status codes (allow-list) |

### 2.1 Exclude status codes

Exclude HTTP 404 responses:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -C 404
```

Exclude multiple status codes:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -C 404,403,500
```

### 2.2 Include specific status codes

Display only HTTP 200 responses:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -s 200
```

Include multiple status codes:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -s 200,301,302
```

### 2.3 Important behavior

Since Feroxbuster 2.7.0, `--filter-status` and `--status-codes` are mutually exclusive.

If both are supplied, one is ignored. Do not rely on combining them as two independent filtering stages.

Choose the option that matches your objective:

- Use `-C` to exclude specific status codes.
- Use `-s` to allow only specific status codes.

---

## 3. Response Size Filtering

Use `-S` or `--filter-size` to exclude responses with specific body sizes.

### Example: Exclude responses of 4242 bytes

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -S 4242
```

### Example: Exclude multiple response sizes

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -S 4242,5120,8192
```

### When is size filtering useful?

Size filtering can help when:

- The application returns identical-sized error pages.
- A nonexistent path produces a consistent response.
- You have identified a known unwanted response size.

**Important:** Different resources can have identical response sizes. A size match does not prove that two responses have identical content.

---

## 4. Word Count Filtering

Use `-W` or `--filter-words` to exclude responses with specific word counts.

### Example

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -W 120
```

Exclude multiple word counts:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -W 120,150,200
```

### When is word filtering useful?

It can help identify and suppress repetitive responses that contain a consistent amount of text.

Word count alone is not a reliable content identifier. Different pages may have the same word count.

---

## 5. Line Count Filtering

Use `-N` or `--filter-lines` to exclude responses with specific line counts.

### Example

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -N 25
```

Exclude multiple line counts:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -N 25,30,35
```

### When is line filtering useful?

Line count filtering can help reduce repetitive responses, especially when an application returns a consistent error template.

However, line count can change because of formatting, compression, or dynamic content.

---

## 6. Regular Expression Filtering

Use `-X` or `--filter-regex` to exclude responses matching a regular expression.

Feroxbuster evaluates the expression against response body and header content.

### Example: Filter a known error message

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -X "Page Not Found"
```

### Example: Filter a response containing a specific phrase

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -X "The requested resource does not exist"
```

### Example: Use an anchored regular expression

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -X "^Access Denied$"
```

### Important considerations

- Test expressions against known responses before using them.
- Avoid broad patterns that may match legitimate pages.
- Remember that response headers can also match.
- Use quotation marks when the expression contains spaces or shell-special characters.

---

## 7. Similarity Filtering

Use `--filter-similar-to` to filter responses similar to a supplied reference page.

This option is particularly useful when an application returns a soft 404 page.

### Example

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --filter-similar-to http://127.0.0.1:8000/does-not-exist
```

### How it helps

Some applications return HTTP 200 even when a requested resource does not exist.

For example:

```text
/does-not-exist-123
/does-not-exist-456
/does-not-exist-789
```

All three paths might return the same generic application page.

A reference URL can help Feroxbuster identify responses that are sufficiently similar to that unwanted page.

The documented similarity comparison uses SSDeep with a 95% similarity threshold.

### Important considerations

- Select a reference URL that reliably represents an unwanted response.
- Confirm that the reference response is representative.
- Similarity filtering can hide legitimate responses that resemble the reference.
- A similarity match is not proof that two responses are identical.

---

## 8. Automatic Wildcard Filtering

Feroxbuster can automatically filter wildcard responses.

Wildcard behavior occurs when an application returns similar responses for paths that do not actually exist.

For example, a server might return HTTP 200 for every random path:

```text
/random-one
/random-two
/random-three
```

A status-code-only approach may incorrectly make these responses appear interesting.

Feroxbuster uses heuristic behavior to identify and filter wildcard responses.

### Disable automatic wildcard filtering

Use `-D` or `--dont-filter`:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --dont-filter
```

### Important distinction

`--dont-filter` disables automatic wildcard-response filtering.

It does not disable manually configured filters such as:

- `-C`
- `-S`
- `-W`
- `-N`
- `-X`
- `--filter-similar-to`

Use it when automatic wildcard filtering is producing unwanted results, but inspect the additional output carefully.

---

## 9. Unique Response Output

Use `--unique` to display only unique responses.

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --unique
```

This can help reduce repetitive output when multiple candidate paths return equivalent responses according to Feroxbuster's uniqueness handling.

It is not a replacement for selecting appropriate status-code, size, word-count, or similarity filters.

---

## 10. Combining Filters

Filters can be combined to reduce noise.

### Example: Exclude common error responses and a known response size

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -C 404 \
  -S 4242
```

### Example: Include only selected status codes and filter a known message

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -s 200,301,302 \
  -X "Page Not Found"
```

### Example: Filter a known soft 404 response

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  --filter-similar-to http://127.0.0.1:8000/does-not-exist
```

### Filter selection strategy

A practical approach is:

1. Run a small initial scan.
2. Identify repetitive or unwanted responses.
3. Compare their status codes, sizes, word counts, and line counts.
4. Select the narrowest useful filter.
5. Run the scan again.
6. Review whether legitimate results were accidentally excluded.

---

## 11. Filter Options Quick Reference

| Option | Long option | Purpose |
|---|---|---|
| `-C` | `--filter-status` | Exclude specified HTTP status codes |
| `-s` | `--status-codes` | Include only specified HTTP status codes |
| `-S` | `--filter-size` | Exclude specified response sizes |
| `-W` | `--filter-words` | Exclude specified word counts |
| `-N` | `--filter-lines` | Exclude specified line counts |
| `-X` | `--filter-regex` | Exclude responses matching a regex |
| N/A | `--filter-similar-to` | Exclude responses similar to a reference page |
| `-D` | `--dont-filter` | Disable automatic wildcard filtering |
| N/A | `--unique` | Display only unique responses |

---

## 12. Common Mistakes

| Mistake | Why it matters | Better approach |
|---|---|---|
| Filtering every 403 response | Some protected paths may be relevant findings | Review 403 responses before excluding them |
| Using only status codes | Soft 404 responses may return HTTP 200 | Compare response characteristics |
| Filtering a common response size | Legitimate pages may have the same size | Validate before applying the filter |
| Using broad regular expressions | Useful responses may be hidden | Test and narrow the expression |
| Choosing a poor similarity reference | The filter may hide unrelated responses | Use a representative unwanted page |
| Assuming `--dont-filter` disables all filters | Manual filters remain active | Understand automatic versus manual filtering |
| Combining `-C` and `-s` | They are mutually exclusive | Choose one status-code strategy |

---

## 13. Best Practices

1. Begin with minimal filtering.
2. Observe the target's normal and error responses.
3. Identify soft 404 behavior before interpreting HTTP 200 results.
4. Use response size, word count, and line count as supporting indicators.
5. Prefer narrow regular expressions.
6. Choose representative similarity reference pages.
7. Avoid filtering potentially important status codes without reviewing them.
8. Keep a record of filters used in each assessment.
9. Re-run scans when changing filters to compare results.
10. Validate important findings rather than relying on filtered output alone.

---

## 14. References

- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Command-Line Options](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Filter by Status Code](https://epi052.github.io/feroxbuster-docs/examples/filter-status/)
- [Feroxbuster GitHub Repository](https://github.com/epi052/feroxbuster)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
