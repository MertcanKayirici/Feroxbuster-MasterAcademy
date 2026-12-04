
# Feroxbuster Master Academy

# Course 06 — Installing Feroxbuster

## Course Information

| Field | Description |
|---|---|
| Course | Feroxbuster Master Academy |
| Module | Installation and Environment Setup |
| Lesson | 06 |
| Topic | Installing Feroxbuster |
| Difficulty | Beginner |
| Estimated Time | 35–45 minutes |
| Prerequisites | Lessons 01–05 |

---

## Table of Contents

1. Introduction
2. System Requirements
3. Installation Methods
4. Installing on Linux
5. Installing on Kali Linux
6. Installing on Ubuntu and WSL
7. Installing on Windows
8. Installing with Cargo
9. Verifying the Installation
10. Understanding PATH
11. Checking the Installed Version
12. Updating Feroxbuster
13. Uninstalling Feroxbuster
14. Troubleshooting Installation Problems
15. Security and Installation Best Practices
16. Practical Exercises
17. Knowledge Check
18. Summary
19. Next Lesson

---

## 1. Introduction

Before using Feroxbuster, you need a working installation.

Feroxbuster is an open-source web content discovery tool written in Rust.

It is available for multiple operating systems, including:

- Linux
- Windows
- macOS
- ARM-based systems

There are several ways to install it:

- Official installation script.
- Linux package managers.
- Windows package managers.
- Precompiled release binaries.
- Rust Cargo package manager.

The appropriate method depends on your operating system and environment.

### Learning Objectives

By the end of this lesson, you will be able to:

- Identify the appropriate installation method.
- Install Feroxbuster on Linux.
- Install Feroxbuster on Kali Linux.
- Install Feroxbuster on Ubuntu and WSL.
- Install Feroxbuster on Windows.
- Understand the role of Cargo.
- Verify that the installation works.
- Check the installed version.
- Update and uninstall Feroxbuster.
- Troubleshoot common installation problems.

---

## 2. System Requirements

Feroxbuster does not require an especially powerful computer.

It is a command-line application designed to run on different platforms.

### Basic Requirements

| Requirement | Description |
|---|---|
| Operating System | Linux, Windows, or macOS |
| Architecture | Supported x86_64, ARM, and other release targets |
| Memory | Depends on scan configuration and workload |
| Network | Required to communicate with remote web targets |
| Terminal | Bash, PowerShell, or another compatible shell |
| Permissions | Required permissions for the chosen installation directory |

### Recommended Environment

For this academy, a Linux environment is recommended.

Suitable options include:

- Ubuntu
- Kali Linux
- Debian
- Ubuntu through WSL
- Other compatible Linux distributions

### Why Linux?

Many penetration testing and security tools are commonly used on Linux.

Linux also provides convenient access to:

- Shell scripting.
- Package managers.
- Networking utilities.
- Wordlists.
- Other security tools.

However, Feroxbuster is not limited to Linux.

Windows users can run it directly through PowerShell.

---

## 3. Installation Methods

Before installing Feroxbuster, understand the available installation methods.

| Method | Platform | Description |
|---|---|---|
| Official install script | Linux, macOS | Downloads and installs a suitable release |
| APT | Debian-based Linux | Installs through package repositories |
| Winget | Windows | Uses the Windows Package Manager |
| Chocolatey | Windows | Uses the Chocolatey package manager |
| Release binary | Linux, Windows, macOS | Installs a precompiled executable |
| Cargo | Multiple platforms | Installs from the Rust package ecosystem |

### Which Method Should You Choose?

For most users:

- Kali Linux: APT is a convenient option.
- Ubuntu/WSL: Official installation script or a suitable package repository.
- Windows: Winget or the official release binary.
- Developers: Cargo can be useful when working with Rust tooling.

### Important Security Notice

Download Feroxbuster only from official sources.

Official project resources:

- GitHub Repository: https://github.com/epi052/feroxbuster
- Official Documentation: https://epi052.github.io/feroxbuster-docs/
- Official Releases: https://github.com/epi052/feroxbuster/releases

The project explicitly warns that `feroxbuster.com` is not affiliated with the official open-source project.

Do not download executable files from unofficial websites.

---

## 4. Installing on Linux

The official project provides an installation script for Linux and macOS.

This method can automatically download a suitable release for the platform.

### Step 1 — Open a Terminal

Open your Linux terminal.

Check your operating system:

```bash
cat /etc/os-release
```

Check your architecture:

```bash
uname -m
```

Common architecture outputs include:

```text
x86_64
aarch64
```

### Step 2 — Install Feroxbuster

The official installation script can install Feroxbuster into a specified directory.

Example:

```bash
curl -sL https://raw.githubusercontent.com/epi052/feroxbuster/main/install-nix.sh | bash -s "$HOME/.local/bin"
```

This command:

1. Downloads the official installation script.
2. Passes it to Bash.
3. Specifies `$HOME/.local/bin` as the installation directory.

### Step 3 — Check the Installation

```bash
feroxbuster -V
```

If the executable is available through PATH, the version should be displayed.

### Alternative — Install in the Current Directory

The official script can also install the executable in the current working directory:

```bash
curl -sL https://raw.githubusercontent.com/epi052/feroxbuster/main/install-nix.sh | bash
```

This is useful when you want to keep the executable in a specific working directory.

### Important

Executing a downloaded script directly is convenient, but it means running code received from the network.

For a security-conscious workflow, download and inspect the script before executing it.

Download:

```bash
curl -fsSL https://raw.githubusercontent.com/epi052/feroxbuster/main/install-nix.sh -o install-nix.sh
```

Inspect:

```bash
less install-nix.sh
```

Execute after reviewing:

```bash
bash install-nix.sh "$HOME/.local/bin"
```

---

## 5. Installing on Kali Linux

Kali Linux is commonly used for penetration testing and security research.

Feroxbuster can be installed through APT when the package is available in the configured repositories.

### Step 1 — Update Package Information

```bash
sudo apt update
```

This refreshes the local package index.

### Step 2 — Install Feroxbuster

```bash
sudo apt install -y feroxbuster
```

### Step 3 — Verify the Installation

```bash
feroxbuster -V
```

### Step 4 — Check the Executable Location

```bash
which feroxbuster
```

Example output:

```text
/usr/bin/feroxbuster
```

### Step 5 — Display Help

```bash
feroxbuster --help
```

This displays available command-line options.

### Check the Package Information

```bash
apt show feroxbuster
```

You can use this command to inspect package metadata, including its version and repository information.

### Important

Package repositories may not always provide the newest upstream release.

If you need a specific version or a newer release, compare the installed package version with the official GitHub releases.

---

## 6. Installing on Ubuntu and WSL

Windows Subsystem for Linux (WSL) allows you to run a Linux environment directly within Windows.

If you use Ubuntu through WSL, you can install Feroxbuster using the same Linux installation methods.

### Step 1 — Open Ubuntu WSL

Open your Ubuntu terminal.

Check the environment:

```bash
uname -a
```

Check the distribution:

```bash
cat /etc/os-release
```

### Step 2 — Update Ubuntu

```bash
sudo apt update
sudo apt upgrade -y
```

### Step 3 — Install Required Utilities

The official installation script requires `curl`.

Install it if necessary:

```bash
sudo apt install -y curl
```

### Step 4 — Create a Local Binary Directory

A user-owned binary directory is useful for command-line applications.

```bash
mkdir -p "$HOME/.local/bin"
```

### Step 5 — Install Feroxbuster

```bash
curl -sL https://raw.githubusercontent.com/epi052/feroxbuster/main/install-nix.sh | bash -s "$HOME/.local/bin"
```

### Step 6 — Configure PATH

Check whether the directory is already included:

```bash
echo "$PATH"
```

If `$HOME/.local/bin` is missing, add it to your Bash configuration:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
```

Reload the configuration:

```bash
source ~/.bashrc
```

### Step 7 — Verify the Installation

```bash
feroxbuster -V
```

Check the executable location:

```bash
which feroxbuster
```

Expected location:

```text
/home/your-user/.local/bin/feroxbuster
```

The username and path will differ on your system.

### WSL-Specific Notes

When using WSL:

- Run Linux commands inside the Ubuntu terminal.
- Do not confuse Windows PATH entries with Linux PATH entries.
- Keep Linux command-line tools in the Linux environment when possible.
- Make sure the installation directory is included in PATH.
- Use the Linux executable rather than a Windows executable inside the Linux environment.

### Testing from WSL

Once installation is complete:

```bash
feroxbuster --help
```

If the help output appears, the command is available.

---

## 7. Installing on Windows

Feroxbuster can also run directly on Windows.

There are several installation options.

### Method 1 — Windows Package Manager (Winget)

Open PowerShell.

Install Feroxbuster:

```powershell
winget install epi052.feroxbuster
```

After installation, open a new PowerShell session if necessary.

Verify:

```powershell
feroxbuster -V
```

### Method 2 — Chocolatey

If Chocolatey is already installed, execute:

```powershell
choco install feroxbuster
```

Verify:

```powershell
feroxbuster -V
```

### Method 3 — Official Windows Release Binary

You can download the precompiled Windows executable from the official GitHub releases.

Official releases:

https://github.com/epi052/feroxbuster/releases

For a 64-bit Windows system, PowerShell can download the latest Windows release:

```powershell
Invoke-WebRequest `
  https://github.com/epi052/feroxbuster/releases/latest/download/x86_64-windows-feroxbuster.exe.zip `
  -OutFile feroxbuster.zip
```

Extract the archive:

```powershell
Expand-Archive .\feroxbuster.zip -DestinationPath .\feroxbuster
```

Run the executable:

```powershell
.\feroxbuster\feroxbuster.exe -V
```

### Optional — Add to PATH

If you want to execute Feroxbuster from any PowerShell directory:

1. Move the executable into a dedicated tools directory.
2. Add that directory to the Windows PATH environment variable.
3. Open a new PowerShell session.
4. Execute:

```powershell
feroxbuster -V
```

### Windows vs. WSL

| Feature | Native Windows | WSL Ubuntu |
|---|---|---|
| Shell | PowerShell | Bash |
| Executable | `.exe` | Linux binary |
| Package Manager | Winget / Chocolatey | APT |
| PATH | Windows PATH | Linux PATH |
| Installation Scripts | PowerShell-compatible | Bash-compatible |

Choose one environment and keep its installation and configuration consistent.

---

## 8. Installing with Cargo

Cargo is the package manager and build tool used by the Rust programming language.

Feroxbuster is written in Rust, so it can also be installed through Cargo.

### Step 1 — Install Rust

Use the official Rust installation instructions:

https://www.rust-lang.org/tools/install

On Linux and macOS, Rustup is commonly used to install the Rust toolchain.

After installation, verify:

```bash
rustc --version
```

Check Cargo:

```bash
cargo --version
```

### Step 2 — Install Feroxbuster

```bash
cargo install feroxbuster --locked
```

The command:

- Downloads the crate and its dependencies.
- Builds the application.
- Installs the executable in Cargo's binary directory.

### Step 3 — Check Cargo's Binary Directory

The default Cargo binary directory is:

```text
~/.cargo/bin
```

Check whether it is in PATH:

```bash
echo "$PATH"
```

If necessary, add it:

```bash
echo 'export PATH="$HOME/.cargo/bin:$PATH"' >> ~/.bashrc
```

Reload:

```bash
source ~/.bashrc
```

### Step 4 — Verify

```bash
feroxbuster -V
```

### When Should You Use Cargo?

Cargo is useful when:

- You already work with Rust.
- You prefer installing Rust-based tools through Cargo.
- You need to build the application locally.
- You understand Rust toolchain and dependency management.

For most beginners, a precompiled release is simpler and faster.

---

## 9. Verifying the Installation

Installing a program is only the first step.

You should confirm that the executable works correctly.

### Verification 1 — Check the Version

```bash
feroxbuster -V
```

This displays the installed version.

### Verification 2 — Display Help

```bash
feroxbuster --help
```

If the command works, you should see the available options.

### Verification 3 — Locate the Executable

Linux:

```bash
which feroxbuster
```

Alternative:

```bash
command -v feroxbuster
```

Windows PowerShell:

```powershell
Get-Command feroxbuster
```

### Verification 4 — Check File Permissions

On Linux:

```bash
ls -l "$(command -v feroxbuster)"
```

The executable should have execute permissions.

### Verification 5 — Check the Exit Status

Linux:

```bash
feroxbuster -V
echo $?
```

A successful command normally returns:

```text
0
```

The exit status helps determine whether a command completed successfully.

### Verification Checklist

- [ ] Feroxbuster is installed.
- [ ] The executable can be located.
- [ ] The version command works.
- [ ] The help command works.
- [ ] The executable has appropriate permissions.
- [ ] PATH is configured correctly.

---

## 10. Understanding PATH

PATH is an environment variable that tells the operating system where to search for executable programs.

When you enter:

```bash
feroxbuster -V
```

Your shell searches the directories listed in PATH.

### Display PATH

```bash
echo "$PATH"
```

Example:

```text
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/home/user/.local/bin
```

### What Happens If PATH Is Incorrect?

Imagine Feroxbuster is installed at:

```text
/home/user/.local/bin/feroxbuster
```

But the directory is not included in PATH.

You may receive:

```text
feroxbuster: command not found
```

The executable may exist, but the shell cannot find it by name.

### Run Using the Full Path

You can test it directly:

```bash
"$HOME/.local/bin/feroxbuster" -V
```

If this works, the installation may be correct and only PATH needs adjustment.

### Add a Directory to PATH

For Bash:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

To make the change persistent:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
```

Reload:

```bash
source ~/.bashrc
```

---

## 11. Checking the Installed Version

Version information is important when using security tools.

Different versions may introduce:

- New command-line options.
- Bug fixes.
- Performance improvements.
- Behavior changes.
- Security fixes.

### Check the Version

```bash
feroxbuster -V
```

### Check the Help Output

```bash
feroxbuster --help
```

The help output shows the options supported by the installed version.

### Compare with Official Releases

Visit:

https://github.com/epi052/feroxbuster/releases

Compare your installed version with the latest official release.

### Why Version Awareness Matters

Imagine you are following a tutorial that uses an option unavailable in your installed version.

The command may fail even if the tutorial itself is correct for another release.

Before troubleshooting a command, check:

1. Your installed version.
2. The documentation version.
3. Whether the option exists in your release.
4. Whether the command syntax has changed.

---

## 12. Updating Feroxbuster

Keeping Feroxbuster updated helps you benefit from bug fixes and improvements.

### Method 1 — Built-in Update Option

Recent Feroxbuster versions provide an update option.

```bash
feroxbuster --update
```

This attempts to update the executable using the project's update mechanism.

Check the installed version afterward:

```bash
feroxbuster -V
```

### Method 2 — APT

If Feroxbuster was installed through APT:

```bash
sudo apt update
sudo apt upgrade feroxbuster
```

### Method 3 — Winget

If installed through Winget:

```powershell
winget upgrade epi052.feroxbuster
```

### Method 4 — Chocolatey

If installed through Chocolatey:

```powershell
choco upgrade feroxbuster
```

### Method 5 — Cargo

If installed through Cargo:

```bash
cargo install feroxbuster --locked --force
```

### Important

Use the same installation method when updating the tool.

For example, if you installed Feroxbuster through APT, prefer updating it through APT.

Mixing installation methods can create multiple copies of the executable in different directories.

---

## 13. Uninstalling Feroxbuster

The removal process depends on the installation method.

### APT

```bash
sudo apt remove feroxbuster
```

To remove associated package configuration files as well:

```bash
sudo apt purge feroxbuster
```

### Cargo

```bash
cargo uninstall feroxbuster
```

### Winget

```powershell
winget uninstall epi052.feroxbuster
```

### Chocolatey

```powershell
choco uninstall feroxbuster
```

### Manually Installed Binary

If you installed the executable manually, remove the binary from its installation directory.

Example:

```bash
rm "$HOME/.local/bin/feroxbuster"
```

Only remove the file after verifying that the path points to the intended executable.

### Verify Removal

```bash
command -v feroxbuster
```

If the executable is no longer available through PATH, the command should not return its previous location.

---

## 14. Troubleshooting Installation Problems

Installation problems can occur because of missing dependencies, PATH configuration, permissions, or network issues.

### Problem 1 — Command Not Found

Error:

```text
feroxbuster: command not found
```

Possible causes:

- Feroxbuster is not installed.
- The installation directory is missing from PATH.
- The terminal has not loaded the updated environment.

Solutions:

```bash
command -v feroxbuster
```

Check the installation directory:

```bash
ls -la "$HOME/.local/bin"
```

Temporarily update PATH:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

### Problem 2 — Permission Denied

Error:

```text
Permission denied
```

Check permissions:

```bash
ls -l /path/to/feroxbuster
```

If the executable bit is missing:

```bash
chmod +x /path/to/feroxbuster
```

Use the actual executable path instead of the example path.

### Problem 3 — Installation Script Cannot Download Files

Possible causes:

- No internet connection.
- DNS resolution problems.
- GitHub access restrictions.
- TLS or certificate problems.

Check connectivity:

```bash
curl -I https://github.com
```

Check DNS:

```bash
getent hosts github.com
```

### Problem 4 — Wrong Architecture

An executable built for a different architecture may fail to run.

Check your architecture:

```bash
uname -m
```

Download a release that matches your operating system and architecture.

### Problem 5 — Old Version Is Still Running

You may have multiple installations.

Find the executable:

```bash
which -a feroxbuster
```

Inspect the first result:

```bash
command -v feroxbuster
```

Check all listed copies and determine which one appears first in PATH.

### Problem 6 — Cargo Installation Fails

Possible causes:

- Rust is not installed.
- Cargo is missing from PATH.
- Dependencies are unavailable.
- Compilation fails.

Check:

```bash
rustc --version
cargo --version
```

Review the complete error output before attempting another installation.

### Problem 7 — WSL Cannot Find the Executable

Check:

```bash
echo "$PATH"
```

Check:

```bash
ls -la "$HOME/.local/bin"
```

Reload Bash:

```bash
source ~/.bashrc
```

If the problem persists, open a new WSL terminal.

### Troubleshooting Workflow

1. Identify the exact error.
2. Check whether the executable exists.
3. Check the executable permissions.
4. Inspect PATH.
5. Verify operating system and architecture.
6. Check the installation method.
7. Review the official documentation.
8. Retry only after identifying the likely cause.

---

## 15. Security and Installation Best Practices

When installing security tools, the source of the executable matters.

Follow these practices:

1. Download Feroxbuster from official project resources.
2. Avoid unofficial download websites.
3. Prefer official package repositories when appropriate.
4. Check release information before installing a binary.
5. Verify release checksums when available.
6. Understand what an installation script executes.
7. Avoid running downloaded scripts blindly with elevated privileges.
8. Keep track of how the tool was installed.
9. Avoid unnecessary duplicate installations.
10. Check the installed version before following tutorials.
11. Update the tool using its original installation method.
12. Keep your Linux environment and packages maintained.

### Why Check Checksums?

A checksum is a value calculated from a file.

It can help verify that a downloaded file matches the expected release artifact.

For example, official GitHub release pages may provide SHA-256 checksums.

Linux example:

```bash
sha256sum feroxbuster.zip
```

PowerShell example:

```powershell
Get-FileHash .\feroxbuster.zip -Algorithm SHA256
```

Compare the calculated value with the checksum published by the official release.

A matching checksum helps verify file integrity, although it does not independently prove that the original publisher or release is trustworthy.

---

## 16. Practical Exercises

Perform these exercises in your own Linux or WSL environment.

### Exercise 1 — Identify Your Environment

Execute:

```bash
uname -a
```

Then:

```bash
cat /etc/os-release
```

Record:

- Operating system.
- Distribution.
- Kernel information.
- Architecture.

### Exercise 2 — Install Feroxbuster

Use the official Linux installation method:

```bash
curl -sL https://raw.githubusercontent.com/epi052/feroxbuster/main/install-nix.sh | bash -s "$HOME/.local/bin"
```

If the directory is not in PATH:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

### Exercise 3 — Verify the Installation

Run:

```bash
feroxbuster -V
```

Then:

```bash
feroxbuster --help
```

Record the version displayed.

### Exercise 4 — Locate the Executable

Run:

```bash
which feroxbuster
```

Then:

```bash
ls -l "$(which feroxbuster)"
```

Identify:

- The executable location.
- Its permissions.
- Whether it is accessible through PATH.

### Exercise 5 — Inspect Installation Directories

Run:

```bash
echo "$PATH"
```

Determine whether these directories are included:

```text
/usr/local/bin
/usr/bin
/home/your-user/.local/bin
```

Your actual PATH may differ.

### Exercise 6 — Compare Installation Versions

Open the official releases page:

https://github.com/epi052/feroxbuster/releases

Compare the latest published release with your installed version.

Do not update immediately if you are working in an environment that requires a specific pinned version.

---

## 17. Knowledge Check

Answer these questions to verify your understanding.

### Question 1

Which programming language is Feroxbuster written in?

A. Python  
B. Go  
C. Rust  
D. Java  

### Question 2

Which command installs Feroxbuster through APT?

A. `sudo apt install feroxbuster`  
B. `pip install feroxbuster`  
C. `npm install feroxbuster`  
D. `go install feroxbuster`  

### Question 3

What is Cargo?

A. A Linux firewall  
B. Rust's package manager and build tool  
C. A web server  
D. A network scanner  

### Question 4

Which command displays the installed Feroxbuster version?

A. `feroxbuster --scan`  
B. `feroxbuster -V`  
C. `feroxbuster --install`  
D. `feroxbuster -u`  

### Question 5

What is the purpose of PATH?

A. It stores HTTP response codes.  
B. It defines directories searched for executable programs.  
C. It configures DNS servers.  
D. It controls network ports.  

### Question 6

Which command displays the current Linux architecture?

A. `uname -m`  
B. `pwd`  
C. `whoami`  
D. `ls -la`  

### Question 7

Which command checks where an executable is located?

A. `mkdir`  
B. `which`  
C. `touch`  
D. `grep`  

### Question 8

What should you do if Feroxbuster is installed but the shell cannot find it?

A. Reinstall the operating system.  
B. Check the executable location and PATH.  
C. Change the target URL.  
D. Disable the firewall permanently.  

### Question 9

Which command installs Feroxbuster through Cargo?

A. `cargo install feroxbuster --locked`  
B. `cargo update feroxbuster`  
C. `rustc install feroxbuster`  
D. `pip install feroxbuster`  

### Question 10

Why should you download Feroxbuster from official sources?

A. To guarantee faster scans.  
B. To reduce the risk of downloading modified or malicious binaries.  
C. To avoid using a terminal.  
D. To bypass authentication.

---

## 18. Summary

In this lesson, you learned:

- The basic system requirements for Feroxbuster.
- The available installation methods.
- How to install Feroxbuster on Linux.
- How to install it through APT on Kali Linux.
- How to install it in Ubuntu and WSL.
- How to install it on Windows through Winget and Chocolatey.
- How to download official Windows binaries.
- How to install Feroxbuster through Cargo.
- How to verify an installation.
- How PATH works.
- How to check and update the installed version.
- How to uninstall Feroxbuster.
- How to troubleshoot common installation problems.
- Why official downloads and checksum verification matter.

A successful installation is not just about downloading an executable.

You should also understand where it is installed, how your shell locates it, and which version you are using.

---

## 19. Next Lesson

**Course 07 — Basic Usage**

In the next lesson, you will execute your first Feroxbuster scans and learn the fundamental command structure.

Topics include:

- Understanding the Command Structure.
- The `-u` Option.
- The `-w` Option.
- Your First Scan.
- Reading Basic Scan Output.
- Understanding Command-Line Arguments.
- Combining Basic Options.
- Practical Scanning Exercises.

**Next File:** `07_Basic_Usage.md`

---

**Feroxbuster Master Academy — Course 06 Complete**

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
