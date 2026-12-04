
# Wordlist Resources

## 1. Introduction

A wordlist is a collection of candidate words, paths, filenames, or other values used during automated discovery.

In Feroxbuster, wordlists provide the candidate paths that the scanner requests from a target.

The quality of a wordlist can significantly affect discovery results.

A useful wordlist should be:

- Relevant to the target application.
- Appropriate for the assessment scope.
- Large enough to provide useful coverage.
- Small enough to avoid unnecessary requests.
- Maintained and reviewed regularly.

A larger wordlist is not automatically a better wordlist. Selection should be based on the target and assessment objectives.

---

## 2. Common Wordlist Categories

Different wordlists are designed for different discovery objectives.

| Category | Purpose | Example candidates |
|---|---|---|
| General directories | Discover common directories | `admin`, `uploads`, `assets` |
| General files | Discover common files | `robots.txt`, `index.html` |
| Technology-specific | Discover platform-related paths | `wp-admin`, `web.config` |
| Backup files | Identify backup-related filenames | `backup`, `database` |
| API endpoints | Discover API-related paths | `api`, `v1`, `users` |
| Development files | Identify development-related paths | `test`, `debug`, `staging` |
| Sensitive-path candidates | Identify potentially sensitive locations | `config`, `private`, `logs` |

These are candidate names, not proof that the corresponding resources exist or are exposed.

---

## 3. Recommended Wordlist Resources

The following projects provide useful wordlists for authorized security assessments.

### 3.1 SecLists

**Repository:** https://github.com/danielmiessler/SecLists

SecLists is a large collection of security testing wordlists.

It includes categories such as:

- Discovery
- Fuzzing
- Usernames
- Passwords
- Payloads
- Miscellaneous security testing resources

For Feroxbuster, the Discovery directory is particularly relevant.

Example repository path:

```text
SecLists/
└── Discovery/
    └── Web-Content/
```

SecLists is a useful general-purpose starting point for content discovery.

### Installation

Clone the repository:

```bash
git clone --depth 1 https://github.com/danielmiessler/SecLists.git
```

On Kali Linux, it can also be installed through the package manager:

```bash
sudo apt update
sudo apt install seclists
```

A common installation location is:

```text
/usr/share/seclists/
```

Check the directory:

```bash
ls /usr/share/seclists/Discovery/Web-Content/
```

Example Feroxbuster scan:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w /usr/share/seclists/Discovery/Web-Content/common.txt
```

### 3.2 Assetnote Wordlists

**Website:** https://wordlists.assetnote.io/

**Repository:** https://github.com/assetnote/wordlists

Assetnote provides automatically generated and manually maintained wordlists for content and subdomain discovery.

The project includes:

- Automatically generated wordlists.
- Manually generated wordlists.
- Technology-oriented datasets.
- Kiterunner-specific wordlists.
- Swagger-related datasets.

The project documents a monthly generation process for its automatically generated wordlists.

### When to use Assetnote

Assetnote wordlists can be useful when:

- General wordlists do not provide sufficient coverage.
- Technology-specific discovery is required.
- You want to compare different wordlist datasets.
- You need more specialized content-discovery candidates.

Always check the dataset description and format before using it.

### 3.3 Trickest Wordlists

**Repository:** https://github.com/trickest/wordlists

Trickest maintains a collection of security-related wordlists.

It can be useful as an additional source when building a discovery workflow.

Review the repository structure and individual list descriptions before selecting a dataset.

### 3.4 Commonspeak2

**Repository:** https://github.com/assetnote/commonspeak2

Commonspeak2 is a project that uses publicly available datasets to generate content-discovery and subdomain wordlists.

It is primarily useful for understanding how data-driven wordlist generation can complement manually curated lists.

It is not necessary to run Commonspeak2 to use the published Assetnote wordlists.

---

## 4. Choosing the Right Wordlist

Wordlist selection should be based on the target and the purpose of the scan.

| Situation | Recommended approach |
|---|---|
| Initial discovery | Start with a small general-purpose list |
| Limited results | Try a larger discovery list |
| Known application platform | Use a relevant technology-specific list |
| API assessment | Select an API-focused list |
| Backup discovery | Use a focused backup candidate list |
| Specialized application | Build a custom list from authorized application information |

### Example: General discovery

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w /usr/share/seclists/Discovery/Web-Content/common.txt
```

### Example: Technology-focused discovery

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w technology-specific.txt \
  -x php,html,txt
```

### Example: Custom wordlist

```text
admin
dashboard
uploads
assets
api
documentation
```

Save the entries in a file named:

```text
custom-wordlist.txt
```

Run Feroxbuster:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w custom-wordlist.txt
```

---

## 5. Building a Custom Wordlist

A custom wordlist can be more effective than a large generic list when it reflects the application's actual structure.

Useful sources of authorized context include:

- Publicly documented application routes.
- Application navigation.
- Technology documentation.
- Your own application's source code.
- Routes provided for an authorized lab.
- Previously discovered, in-scope directory names.

### Example

Suppose a lab application contains these sections:

```text
/dashboard
/reports
/accounts
/inventory
/settings
```

A corresponding custom wordlist could be:

```text
dashboard
reports
accounts
inventory
settings
```

This list is focused on the application's known structure.

### Remove duplicate entries

Linux:

```bash
sort -u custom-wordlist.txt -o custom-wordlist.txt
```

Count the entries:

```bash
wc -l custom-wordlist.txt
```

Inspect the first entries:

```bash
head custom-wordlist.txt
```

Inspect the final entries:

```bash
tail custom-wordlist.txt
```

**Note:** `sort -u` sorts the file and removes duplicate lines. It changes the original ordering.

---

## 6. Wordlist Size and Scan Efficiency

Wordlist size affects the number of candidate requests.

Consider the following conceptual comparison:

| Wordlist | Candidate count | Typical use |
|---|---:|---|
| Small | 100–1,000 | Initial discovery |
| Medium | 1,000–20,000 | Broader discovery |
| Large | 20,000–100,000+ | Extended discovery |

These are illustrative ranges, not official Feroxbuster categories.

Actual scan duration depends on several factors:

- Network latency.
- Server response time.
- Thread count.
- Rate limits.
- Response size.
- Number of concurrent directory scans.
- Recursion configuration.
- Filtering settings.

A large wordlist can generate substantial traffic. Increase coverage gradually and respect the target's rate limits.

---

## 7. Combining Wordlists with Extensions

Feroxbuster can combine a wordlist with extension candidates using `-x`.

Example wordlist:

```text
admin
login
config
```

Command:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w custom-wordlist.txt \
  -x php,html,txt
```

This allows the scanner to test filename candidates such as:

```text
admin.php
admin.html
admin.txt
login.php
login.html
login.txt
config.php
config.html
config.txt
```

Choose extensions that make sense for the application.

For more information, see:

`04_Common_Web_File_Extensions.md`

---

## 8. Working with Wordlists in Kali Linux

If SecLists is installed through the Kali package manager, its files are commonly available under:

```text
/usr/share/seclists/
```

Useful discovery directory:

```text
/usr/share/seclists/Discovery/Web-Content/
```

List available files:

```bash
find /usr/share/seclists/Discovery/Web-Content/ \
  -maxdepth 1 -type f
```

Search for a specific filename:

```bash
find /usr/share/seclists/Discovery/Web-Content/ \
  -type f -iname "*common*"
```

Search for files containing a keyword:

```bash
find /usr/share/seclists/Discovery/Web-Content/ \
  -type f -iname "*directory*"
```

The exact filenames available may change between repository versions and package releases.

---

## 9. Common Mistakes

| Mistake | Why it matters | Better approach |
|---|---|---|
| Always using the largest wordlist | Creates unnecessary traffic | Start with a focused list |
| Using password lists for path discovery | The content may not match the objective | Select discovery-specific lists |
| Ignoring the target technology | Generic lists may miss relevant paths | Use technology-specific candidates |
| Using outdated wordlists | Entries may be less relevant | Review maintenance and update history |
| Ignoring duplicates | Wastes candidate requests | Deduplicate custom lists |
| Combining too many lists without review | Makes results harder to interpret | Build a deliberate wordlist strategy |
| Ignoring assessment scope | May generate unauthorized traffic | Use only approved targets and datasets |

---

## 10. Best Practices

1. Start with a small, relevant wordlist.
2. Expand coverage only when necessary.
3. Prefer discovery-specific wordlists for Feroxbuster.
4. Use technology-specific lists when the application technology is reasonably established.
5. Review the source and license of downloaded wordlists.
6. Keep custom wordlists organized and version-controlled.
7. Remove duplicates from custom lists.
8. Record the wordlist name and version used in each assessment.
9. Avoid excessive request rates.
10. Use only authorized targets and follow the rules of engagement.

---

## 11. Quick Reference

| Resource | Main purpose | Link |
|---|---|---|
| SecLists | General security testing wordlists | https://github.com/danielmiessler/SecLists |
| Assetnote | Generated and curated discovery lists | https://wordlists.assetnote.io/ |
| Assetnote Repository | Wordlist source repository | https://github.com/assetnote/wordlists |
| Trickest | Security-related wordlist collection | https://github.com/trickest/wordlists |
| Commonspeak2 | Data-driven wordlist generation | https://github.com/assetnote/commonspeak2 |

---

## 12. References

- [SecLists Repository](https://github.com/danielmiessler/SecLists)
- [SecLists README](https://github.com/danielmiessler/SecLists/blob/master/README.md)
- [Assetnote Wordlists](https://wordlists.assetnote.io/)
- [Assetnote Wordlists Repository](https://github.com/assetnote/wordlists)
- [Trickest Wordlists](https://github.com/trickest/wordlists)
- [Commonspeak2](https://github.com/assetnote/commonspeak2)
- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
