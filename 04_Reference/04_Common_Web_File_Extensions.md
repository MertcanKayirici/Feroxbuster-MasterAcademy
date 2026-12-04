
# Common Web File Extensions

## 1. Introduction

File extensions are useful clues during web content discovery. They help identify potential files associated with web applications, static resources, configuration data, backups, and other content.

However, an extension is only a hint. It does not prove:

- Which technology is running on the server.
- What the file contains.
- Whether the file is publicly accessible.
- Whether the file exposes sensitive information.
- Whether a security vulnerability exists.

Use extensions as discovery candidates, then validate findings within the authorized assessment scope.

---

## 2. Using Extensions with Feroxbuster

Feroxbuster supports the `-x` / `--extensions` option to append extensions to discovered words.

### Basic syntax

```bash
feroxbuster -u http://127.0.0.1:8000 -w common.txt -x php,html,txt
```

For example, if the wordlist contains:

```text
admin
login
config
```

The extension option can generate candidates such as:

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

The exact requests depend on the supplied wordlist and scan configuration.

### Multiple extensions

```bash
feroxbuster -u http://127.0.0.1:8000 -w common.txt -x php,html,js,json
```

### Important distinction

The extension option helps generate filename candidates. It does not:

- Parse the contents of discovered files.
- Identify the server-side language with certainty.
- Automatically discover every possible extension.
- Guarantee that a generated filename exists.

---

## 3. Common Web Document Extensions

These extensions are commonly associated with web pages and server-side application files.

| Extension | Common association |
|---|---|
| `.html` | HTML documents |
| `.htm` | HTML documents |
| `.xhtml` | XHTML documents |
| `.shtml` | Server Side Includes |
| `.asp` | Classic ASP |
| `.aspx` | ASP.NET Web Forms |
| `.jsp` | JavaServer Pages |
| `.jspx` | JSP XML syntax |
| `.php` | PHP applications |
| `.phtml` | PHP-related templates |
| `.cfm` | ColdFusion pages |
| `.cgi` | Common Gateway Interface scripts |
| `.pl` | Perl scripts |
| `.py` | Python-related files |
| `.rb` | Ruby-related files |

### Example

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -x php,aspx,jsp
```

**Note:** These extensions do not prove that the corresponding runtime is installed. Applications can use custom routes, reverse proxies, rewritten URLs, or arbitrary file extensions.

---

## 4. Static Assets and Data Files

Static resources and structured data files may also appear during content discovery.

| Extension | Common association |
|---|---|
| `.css` | Stylesheets |
| `.js` | JavaScript |
| `.mjs` | JavaScript modules |
| `.map` | Source maps |
| `.json` | JSON data |
| `.xml` | XML documents |
| `.txt` | Plain-text files |
| `.csv` | Comma-separated data |
| `.pdf` | PDF documents |
| `.svg` | Scalable Vector Graphics |

### Example

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -x js,json,xml,txt
```

### Source maps

A `.map` file may contain mappings between generated JavaScript and original source files.

Its presence does not automatically mean that source code or secrets are exposed. Review findings only when permitted by the assessment scope.

---

## 5. Image and Media Extensions

These extensions are commonly associated with images, audio, and video resources.

| Extension | Common association |
|---|---|
| `.png` | PNG image |
| `.jpg` | JPEG image |
| `.jpeg` | JPEG image |
| `.gif` | GIF image |
| `.webp` | WebP image |
| `.ico` | Icon file |
| `.mp4` | MP4 video |
| `.webm` | WebM video |
| `.mp3` | MP3 audio |
| `.wav` | WAV audio |

### Example

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -x png,jpg,svg,webp
```

Media extensions are usually more useful when investigating asset directories, upload paths, and static resource locations.

---

## 6. Archives and Backup Extensions

Backup files and archives may contain older application files or copies of data.

| Extension | Common association |
|---|---|
| `.zip` | ZIP archive |
| `.tar` | TAR archive |
| `.gz` | Gzip-compressed file |
| `.tgz` | Gzip-compressed TAR archive |
| `.7z` | 7-Zip archive |
| `.rar` | RAR archive |
| `.bak` | Backup file |
| `.old` | Older file copy |
| `.orig` | Original file copy |
| `.backup` | Backup file |
| `.save` | Saved copy |
| `.swp` | Editor swap file |
| `.tmp` | Temporary file |

### Example

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -x bak,old,orig,backup
```

### Assessment considerations

A backup-related filename may indicate:

- An old application file.
- A temporary copy.
- A deployment artifact.
- A backup created by an editor or administrator.

Do not assume that a backup contains sensitive information merely because of its extension.

---

## 7. Configuration and Database Extensions

Configuration and database-related extensions deserve particular attention during authorized security assessments.

| Extension | Common association |
|---|---|
| `.conf` | Configuration file |
| `.config` | Application configuration |
| `.ini` | Initialization settings |
| `.env` | Environment variables |
| `.yaml` | YAML configuration or data |
| `.yml` | YAML configuration or data |
| `.toml` | TOML configuration |
| `.xml` | XML configuration or data |
| `.json` | JSON configuration or data |
| `.sql` | SQL scripts or database dumps |
| `.db` | Database file |
| `.sqlite` | SQLite database |

### Example

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -x config,ini,yaml,yml,json
```

### Important security note

Configuration and database files can contain sensitive information, but their extensions alone do not establish exposure.

During an assessment:

- Follow the written scope and rules of engagement.
- Do not download or inspect sensitive data unless explicitly authorized.
- Do not attempt to extract credentials or database contents.
- Record permitted discovery metadata and report potentially sensitive paths responsibly.

---

## 8. Certificate and Key Extensions

Certificate and key-related files may be associated with TLS configuration and cryptographic material.

| Extension | Common association |
|---|---|
| `.pem` | PEM-encoded certificate or key material |
| `.crt` | Certificate |
| `.cer` | Certificate |
| `.key` | Private or public key material |
| `.p12` | PKCS#12 container |
| `.pfx` | PKCS#12 container |
| `.pub` | Public key |

### Security considerations

These files require special care.

A filename or extension does not establish whether a file contains a private key, public key, certificate, or unrelated data.

Do not retrieve, expose, or use cryptographic secrets. If a potentially sensitive path is discovered, follow the engagement's reporting procedure and avoid accessing its contents without explicit authorization.

---

## 9. Platform-Specific Extensions

Certain extensions are commonly associated with particular application platforms.

### WordPress and PHP

| Extension | Common association |
|---|---|
| `.php` | PHP application files |
| `.phtml` | PHP-related templates |
| `.xml` | XML resources and feeds |
| `.json` | API responses or structured data |

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -x php,phtml,json
```

### ASP.NET

| Extension | Common association |
|---|---|
| `.aspx` | ASP.NET Web Forms |
| `.ascx` | ASP.NET user control |
| `.ashx` | ASP.NET HTTP handler |
| `.asmx` | ASP.NET web service |
| `.config` | Configuration file |
| `.cshtml` | Razor view |
| `.vbhtml` | Razor view using Visual Basic |

Example:

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -x aspx,ashx,asmx,config
```

### Java Applications

| Extension | Common association |
|---|---|
| `.jsp` | JavaServer Pages |
| `.jspx` | JSP XML syntax |
| `.war` | Web application archive |
| `.jar` | Java archive |
| `.properties` | Java properties configuration |

### Python Applications

| Extension | Common association |
|---|---|
| `.py` | Python source file |
| `.pyc` | Compiled Python bytecode |
| `.json` | Structured data |
| `.yaml` | YAML configuration or data |

### Node.js Applications

| Extension | Common association |
|---|---|
| `.js` | JavaScript |
| `.mjs` | JavaScript module |
| `.cjs` | CommonJS module |
| `.json` | JSON data or package metadata |

### Ruby Applications

| Extension | Common association |
|---|---|
| `.rb` | Ruby source file |
| `.erb` | Embedded Ruby template |
| `.yml` | YAML configuration or data |

**Remember:** Platform-specific extensions are discovery hints, not reliable technology fingerprints.

---

## 10. Practical Extension Profiles

Using focused extension groups makes scans easier to interpret.

### Profile A: Common server-side files

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -x php,aspx,jsp
```

### Profile B: Configuration-related candidates

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -x conf,config,ini,yaml,yml
```

### Profile C: Backup-related candidates

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -x bak,old,orig,backup
```

### Profile D: Static and structured resources

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -x js,json,xml,txt,map
```

### Profile E: ASP.NET-focused candidates

```bash
feroxbuster -u http://127.0.0.1:8000 \
  -w common.txt \
  -x aspx,ashx,asmx,ascx,config
```

All examples use a localhost target. Replace it only with a system you own or are explicitly authorized to assess.

---

## 11. Common Mistakes

| Mistake | Why it matters | Better approach |
|---|---|---|
| Using every extension in one scan | Creates unnecessary requests and noise | Use focused extension groups |
| Assuming an extension proves the technology | Extensions can be arbitrary or rewritten | Validate with additional evidence |
| Treating every discovered file as sensitive | Extensions do not establish file contents | Assess the path and permitted metadata |
| Ignoring backups | Backup-related names may be useful discovery candidates | Include a focused backup pass |
| Repeating extensions without a reason | Can increase scan volume without improving coverage | Select extensions based on the assessment |
| Accessing sensitive files without permission | May violate scope and expose confidential data | Follow the rules of engagement |

---

## 12. Best Practices

1. Start with common web document extensions.
2. Select extensions based on the application's observed technology and assessment scope.
3. Use separate scans for server-side files, static assets, and backup candidates.
4. Keep wordlists and extension groups manageable.
5. Validate discovered paths using authorized methods.
6. Do not equate an HTTP response with proof of meaningful file content.
7. Avoid retrieving sensitive configuration, database, certificate, or key material without explicit authorization.
8. Document the exact command and relevant scan settings for reproducibility.

---

## 13. Quick Reference

| Discovery goal | Suggested extensions |
|---|---|
| General web pages | `html,htm,txt` |
| PHP applications | `php,phtml` |
| ASP.NET applications | `aspx,ashx,asmx,config` |
| Java applications | `jsp,jspx,properties` |
| Static resources | `css,js,mjs,map` |
| Structured data | `json,xml,csv` |
| Backup candidates | `bak,old,orig,backup` |
| Configuration candidates | `conf,config,ini,yaml,yml,toml` |
| Database-related candidates | `sql,db,sqlite` |
| Media resources | `png,jpg,svg,mp4,mp3` |

---

## 14. References

- [Feroxbuster Official Documentation](https://epi052.github.io/feroxbuster-docs/)
- [Feroxbuster Command-Line Options](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster GitHub Repository](https://github.com/epi052/feroxbuster)
- [MDN Web Docs — MIME Types](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/MIME_types)

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
