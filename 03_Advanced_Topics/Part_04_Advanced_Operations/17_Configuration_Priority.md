
# 17. Configuration Priority

## Introduction

Feroxbuster provides several ways to configure its behavior.

You can use:

- Built-in default values.
- A configuration file named `ferox-config.toml`.
- Command-line arguments.

Understanding how these settings interact is important because a configuration file may silently affect a scan even when you do not explicitly specify an option in your command.

This lesson explores configuration locations, precedence rules, TOML syntax, and practical configuration management.

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain Feroxbuster's configuration hierarchy.
- Identify where Feroxbuster searches for configuration files.
- Understand configuration precedence.
- Create and edit a `ferox-config.toml` file.
- Configure common scanning options through TOML.
- Override configuration values from the command line.
- Troubleshoot unexpected configuration behavior.

---

## 1. Configuration Hierarchy

Feroxbuster combines configuration values from multiple sources.

The order is:

```text
1. Built-in Defaults
        |
        v
2. Configuration Files
        |
        v
3. Command-Line Arguments
        |
        v
4. Final Configuration
```

Each layer can override values from the previous layer.

### Example

Imagine the following settings:

| Configuration source | Threads |
|---|---:|
| Built-in default | 50 |
| Configuration file | 20 |
| Command line | 10 |

The final value is:

```text
threads = 10
```

Why?

Because command-line arguments have the highest priority.

### Configuration Priority Rule

**Command-line arguments override configuration-file values, and configuration-file values override built-in defaults.**

This rule is fundamental to understanding Feroxbuster behavior.

---

## 2. Configuration File Locations

Feroxbuster searches for a file named:

```text
ferox-config.toml
```

The documented search locations are:

| Priority | Location | Scope |
|---|---|---|
| 1 | `/etc/feroxbuster/` | Global |
| 2 | `CONFIG_DIR/feroxbuster/` | Per-user |
| 3 | Directory containing the Feroxbuster executable | Per-user |
| 4 | Current working directory | Per-target |

If multiple valid configuration files are found, each subsequent file overrides values defined by earlier files.

Therefore, the current working directory configuration can override settings from the earlier locations.

### Linux Configuration Directory

On Linux, `CONFIG_DIR` is determined using:

1. `$XDG_CONFIG_HOME`, if defined.
2. Otherwise, `$HOME/.config`.

Example:

```text
/home/user/.config/feroxbuster/ferox-config.toml
```

### Windows Configuration Directory

On Windows, the configuration directory is based on:

```text
%APPDATA%\feroxbuster\
```

The exact location depends on the user's Windows profile.

### Important

Configuration files are optional.

If no configuration file is found, Feroxbuster uses its built-in defaults and command-line arguments.

---

## 3. Understanding TOML

Feroxbuster uses TOML for its configuration file.

TOML stands for:

**Tom's Obvious, Minimal Language**

It is a human-readable configuration format.

Example:

```toml
threads = 20
timeout = 10
quiet = true
```

### Basic TOML Data Types

| Type | Example |
|---|---|
| String | `wordlist = "wordlist.txt"` |
| Integer | `threads = 20` |
| Boolean | `quiet = true` |
| Array | `methods = ["GET", "POST"]` |

Strings use quotation marks.

Boolean values use:

```toml
true
false
```

Arrays use square brackets.

---

## 4. Creating a Configuration File

Create a file named:

```text
ferox-config.toml
```

For example, inside your current working directory:

```text
project/
├── ferox-config.toml
└── wordlist.txt
```

Add the following configuration:

```toml
threads = 10
timeout = 7
depth = 2
quiet = true
```

These settings configure:

- 10 threads.
- A 7-second timeout.
- A recursion depth of 2.
- Quiet output mode.

Run Feroxbuster normally:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt
```

The configuration file can provide these settings without requiring you to repeat them in every command.

---

## 5. Configuring Common Options

You do not need to specify every available option.

Only define the values you want to change.

### Wordlist

```toml
wordlist = "/path/to/wordlist.txt"
```

### Threads and Timeout

```toml
threads = 10
timeout = 7
```

### Recursion

```toml
depth = 2
no_recursion = false
```

### HTTP Methods

```toml
methods = ["GET", "POST"]
```

### Proxy

```toml
proxy = "http://127.0.0.1:8080"
```

### Output

```toml
output = "results.txt"
```

### Filtering

```toml
status_codes = [200, 301, 302, 403]
filter_size = [1234]
```

### Automatic Tuning

```toml
auto_tune = true
auto_bail = true
```

These examples demonstrate the TOML configuration format. Make sure the values match your installed Feroxbuster version and testing requirements.

---

## 6. Configuring HTTP Headers

Feroxbuster supports headers in the configuration file.

You can use an inline table:

```toml
headers = {
    "Accept" = "application/json",
    "X-Client" = "Feroxbuster-Lab"
}
```

Or use a dedicated TOML table:

```toml
[headers]
Accept = "application/json"
X-Client = "Feroxbuster-Lab"
```

Both approaches configure custom HTTP headers.

### Important

Do not place real passwords, API keys, or session tokens in configuration files that may be committed to a public repository.

Use dedicated test credentials and protect sensitive configuration files.

---

## 7. Configuration Files Override Defaults

Consider the built-in thread default:

```text
threads = 50
```

Now create a configuration file:

```toml
threads = 15
```

Run:

```bash
feroxbuster -u http://127.0.0.1:8000 -w wordlist.txt
```

The configuration file overrides the built-in default.

The effective thread value becomes:

```text
15
```

You do not need to provide `-t` because the configuration file already defines the value.

---

## 8. Command-Line Arguments Override Configuration

Now imagine that your configuration file contains:

```toml
threads = 15
timeout = 10
depth = 2
```

You execute:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -t 5
```

The final configuration is conceptually:

| Option | Config file | Command line | Effective value |
|---|---:|---:|---:|
| Threads | 15 | 5 | 5 |
| Timeout | 10 | Not specified | 10 |
| Depth | 2 | Not specified | 2 |

Only the explicitly overridden setting changes.

The other configuration-file values remain active.

### Practical Rule

Use configuration files for persistent preferences.

Use command-line arguments for temporary changes.

---

## 9. Configuration Conflicts

Unexpected behavior can occur when multiple configuration files define the same option.

Consider:

```text
/etc/feroxbuster/ferox-config.toml
```

```toml
threads = 50
```

User configuration:

```text
~/.config/feroxbuster/ferox-config.toml
```

```toml
threads = 20
```

Current working directory configuration:

```text
./ferox-config.toml
```

```toml
threads = 10
```

The resulting value is:

```text
threads = 10
```

The current working directory configuration is processed later and overrides the earlier value.

### Why This Matters

You may run the same command from two different directories and obtain different configurations.

This is especially important when:

- Working with multiple projects.
- Running automated scripts.
- Using different testing environments.
- Sharing commands with teammates.

Always consider the current working directory when troubleshooting unexpected settings.

---

## 10. Configuration Management Strategies

There are several practical ways to organize configuration.

### Strategy A: Global Configuration

Use a global configuration when you want consistent defaults across users or system-wide workflows.

Example location:

```text
/etc/feroxbuster/ferox-config.toml
```

### Strategy B: User Configuration

Use a per-user configuration for personal preferences.

Example:

```text
~/.config/feroxbuster/ferox-config.toml
```

### Strategy C: Project-Specific Configuration

Use a configuration file inside a project directory.

Example:

```text
security-lab/
├── ferox-config.toml
├── wordlist.txt
└── notes.md
```

This is useful when a specific lab requires its own settings.

Be careful when sharing project configurations: remove secrets and environment-specific paths before publishing.

### Recommended Approach

For personal workflows:

- Keep general preferences in the user configuration.
- Keep temporary changes in command-line arguments.
- Use project-specific configuration only when the project genuinely needs different defaults.

---

## 11. Troubleshooting Configuration Problems

### Problem 1: Unexpected Thread Count

Possible causes:

- A configuration file defines `threads`.
- Another configuration file overrides it.
- A command-line argument specifies a different value.

**Solution:**

Inspect all relevant configuration locations and check the command being executed.

### Problem 2: Wrong Wordlist

Possible causes:

- A configuration file defines another wordlist.
- A relative path resolves differently from the current directory.
- The configured file does not exist.

**Solution:**

Use an absolute path when appropriate and verify that the wordlist exists.

### Problem 3: Unexpected Proxy Usage

Possible causes:

- A global configuration defines a proxy.
- A user configuration defines a proxy.
- A project configuration overrides another setting.

**Solution:**

Inspect the configuration hierarchy and verify the effective proxy setting.

### Problem 4: Invalid TOML

Possible causes:

- Missing quotation marks.
- Incorrect array syntax.
- Invalid key names.
- Incorrect table formatting.

Incorrect:

```toml
threads = "10
quiet = yes
```

Correct:

```toml
threads = 10
quiet = true
```

### Problem 5: Different Results Between Directories

Possible cause:

A different `ferox-config.toml` is being loaded from the current working directory.

**Solution:**

Inspect the configuration files in the directories from which you launch Feroxbuster.

---

## 12. Common Mistakes

### Mistake 1: Assuming CLI and TOML Have Equal Priority

Command-line arguments have higher priority.

**Better approach:** Use CLI arguments for temporary overrides.

### Mistake 2: Forgetting the Current Working Directory

A project-specific configuration can change behavior unexpectedly.

**Better approach:** Check the working directory before running a scan.

### Mistake 3: Defining Every Option

Large configuration files become difficult to maintain.

**Better approach:** Only define values that differ from your preferred defaults.

### Mistake 4: Using Incorrect TOML Types

For example, an integer should not be written as a string unless the setting expects a string.

**Better approach:** Follow the expected type of each configuration field.

### Mistake 5: Publishing Sensitive Configuration

Cookies, API keys, and tokens can expose application access.

**Better approach:** Keep secrets out of public repositories.

### Mistake 6: Assuming Configuration Files Are Automatically Shared

A teammate may not have the same local configuration.

**Better approach:** Document required settings and provide safe project-specific examples.

---

## 13. Best Practices

1. Understand the default → config file → command-line precedence.
2. Use the documented configuration search locations.
3. Keep personal and project-specific settings separate.
4. Define only options that need customization.
5. Use absolute paths when relative paths could be ambiguous.
6. Validate TOML syntax carefully.
7. Avoid storing real credentials in shared configuration files.
8. Check the current working directory when behavior changes unexpectedly.
9. Use command-line arguments for temporary overrides.
10. Document project-specific configuration requirements.
11. Review configuration changes before running scans against sensitive targets.

---

## 14. Practical Labs

### Lab 1: Create a Basic Configuration

Create:

```text
ferox-config.toml
```

Add:

```toml
threads = 10
timeout = 7
depth = 2
quiet = true
```

Run a scan against your local lab:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt
```

**Question:** Which settings came from the configuration file?

### Lab 2: Override a Configuration Value

Keep this configuration:

```toml
threads = 10
```

Run:

```bash
feroxbuster \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -t 3
```

**Question:** Which thread value takes priority?

### Lab 3: Test Project-Specific Configuration

Create two directories:

```text
lab-a/
├── ferox-config.toml
└── wordlist.txt

lab-b/
├── ferox-config.toml
└── wordlist.txt
```

In `lab-a/ferox-config.toml`:

```toml
threads = 5
```

In `lab-b/ferox-config.toml`:

```toml
threads = 15
```

Run the same Feroxbuster command from each directory.

**Question:** Why can the same command use different thread values?

### Lab 4: Configuration Conflict

Define different values for `timeout` in two configuration locations that you control.

Run Feroxbuster and observe which configuration takes precedence.

Then add a command-line timeout argument.

**Question:** What is the final precedence order?

---

## 15. Knowledge Check

1. What are the three main configuration sources?
2. Which configuration source has the highest priority?
3. What is the name of Feroxbuster's configuration file?
4. What format does Feroxbuster use for its configuration?
5. What happens when multiple valid configuration files are found?
6. Why can running Feroxbuster from another directory change its behavior?
7. How can you temporarily override a configured thread count?
8. Why are absolute paths useful in configuration files?
9. What is the purpose of project-specific configuration?
10. Why should secrets not be committed to a public configuration file?

---

## 16. Lesson Summary

In this lesson, you learned how Feroxbuster combines configuration values.

Key concepts:

- Built-in defaults provide the initial configuration.
- `ferox-config.toml` can override built-in defaults.
- Multiple configuration files are processed in a documented order.
- Later configuration files override earlier ones.
- Command-line arguments have the highest priority.
- TOML supports strings, numbers, booleans, arrays, and tables.
- Project-specific configuration can change behavior based on the current working directory.
- Sensitive credentials should not be published in configuration files.

Understanding configuration priority makes Feroxbuster behavior more predictable and helps prevent mistakes during security assessments.

---

## References

- [Feroxbuster Configuration File Documentation](https://epi052.github.io/feroxbuster-docs/configuration/ferox-config-toml/)
- [Feroxbuster Command-Line Documentation](https://epi052.github.io/feroxbuster-docs/configuration/command-line/)
- [Feroxbuster Configuration Structure](https://docs.rs/feroxbuster/latest/feroxbuster/config/struct.Configuration.html)
- [TOML Official Website](https://toml.io/en/)

---

## Next Lesson

**18. Advanced Troubleshooting**

You will learn how to investigate complex scanning problems, diagnose unexpected responses, analyze errors, and improve the reliability of Feroxbuster scans.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
