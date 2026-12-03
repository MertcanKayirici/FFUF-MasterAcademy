# FFUF Installation

## 1. Overview

FFUF (Fuzz Faster U Fool) is a fast web fuzzer written in Go. It is designed to automate HTTP request fuzzing and help identify directories, files, virtual hosts, parameters, and other web application resources.

Before starting the practical exercises in this academy, FFUF must be installed and accessible from the command line.

This lab covers:

- Understanding FFUF installation requirements.
- Installing FFUF on Linux.
- Installing FFUF on Windows.
- Installing FFUF on macOS.
- Installing FFUF using Go.
- Configuring the executable path.
- Verifying the installation.
- Troubleshooting common installation problems.

---

## 2. Installation Requirements

FFUF is written in Go and requires Go 1.20 or later when installing from source using the Go installation method.

However, installing a prebuilt release binary does not require a separate Go installation.

### 2.1 Requirements by Installation Method

| Installation Method | Go Required? | Platform |
|---|---|---|
| Prebuilt binary | No | Linux, Windows, macOS |
| Go installation | Yes | Linux, Windows, macOS |
| Homebrew | No separate Go installation required | macOS |
| Winget | No separate Go installation required | Windows |
| Scoop | No separate Go installation required | Windows |

### 2.2 Check Your Operating System

Linux:

```bash
uname -a
```

macOS:

```bash
sw_vers
```

Windows PowerShell:

```powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion
```

---

## 3. Installing FFUF on Linux

There are multiple ways to install FFUF on Linux.

### Method 1 — Install Using Go

This method is useful when Go is already installed.

Check the Go version:

```bash
go version
```

The installed version should be Go 1.20 or later.

Install FFUF:

```bash
go install github.com/ffuf/ffuf/v2@latest
```

Go installs the executable into its binary directory, normally:

```text
~/go/bin/
```

Check whether the executable exists:

```bash
ls ~/go/bin/ffuf
```

Run FFUF directly:

```bash
~/go/bin/ffuf -V
```

#### Configure PATH

If the `ffuf` command is not recognized, add the Go binary directory to your `PATH`.

For Bash:

```bash
echo 'export PATH="$PATH:$(go env GOPATH)/bin"' >> ~/.bashrc
```

Reload the shell configuration:

```bash
source ~/.bashrc
```

Verify:

```bash
ffuf -V
```

For Zsh, add the same PATH configuration to:

```text
~/.zshrc
```

Then reload:

```bash
source ~/.zshrc
```

**Note:** The Go executable directory may differ if `GOPATH` has been customized. Use `go env GOPATH` to identify the correct location.

### Method 2 — Install Using a Prebuilt Binary

The official FFUF GitHub Releases page provides precompiled binaries.

1. Open the official releases page.
2. Select the appropriate Linux archive for your CPU architecture.
3. Download the archive.
4. Extract its contents.
5. Make the executable accessible from your `PATH`.

Official releases:

https://github.com/ffuf/ffuf/releases

Example for a Linux AMD64 archive:

```bash
tar -xzf ffuf_2.3.0_linux_amd64.tar.gz
```

Make the executable runnable:

```bash
chmod +x ffuf
```

Run it:

```bash
./ffuf -V
```

To make FFUF accessible system-wide:

```bash
sudo install -m 755 ffuf /usr/local/bin/ffuf
```

Verify:

```bash
ffuf -V
```

**Important:** The archive filename above is an example for a specific release and architecture. Select the matching asset from the official releases page rather than assuming every system uses AMD64.

### Method 3 — Install Using a Package Manager

Some Linux distributions provide FFUF through their package repositories.

For Debian-based systems, check package availability:

```bash
apt search ffuf
```

If the package is available:

```bash
sudo apt update
sudo apt install ffuf
```

Package repository versions may differ from the latest upstream release. Check the installed version after installation.

---

## 4. Installing FFUF on Windows

Windows users can install FFUF through package managers, Go, or a prebuilt executable.

### Method 1 — Install Using Winget

Winget is available on supported Windows systems.

Open PowerShell and execute:

```powershell
winget install ffuf.ffuf
```

After installation, open a new terminal and verify:

```powershell
ffuf -V
```

If the command is not recognized immediately, restart the terminal session and check the executable's installation path.

### Method 2 — Install Using Scoop

If Scoop is installed:

```powershell
scoop install ffuf
```

Verify:

```powershell
ffuf -V
```

Scoop manages the application installation and exposes its executable through its configured command path.

### Method 3 — Install Using Go

First, install Go 1.20 or later.

Check the installed version:

```powershell
go version
```

Install FFUF:

```powershell
go install github.com/ffuf/ffuf/v2@latest
```

The executable is normally installed in:

```text
%USERPROFILE%\go\bin
```

Test the executable directly:

```powershell
& "$env:USERPROFILE\go\bin\ffuf.exe" -V
```

#### Configure Windows PATH

If the `ffuf` command is not recognized, add the Go binary directory to the user PATH.

Open PowerShell:

```powershell
$GoBin = Join-Path (go env GOPATH) "bin"
```

Add it to the current user's PATH:

```powershell
$CurrentPath = [Environment]::GetEnvironmentVariable("Path", "User")

if (($CurrentPath -split ';') -notcontains $GoBin) {
    [Environment]::SetEnvironmentVariable(
        "Path",
        "$CurrentPath;$GoBin",
        "User"
    )
}
```

Close and reopen PowerShell.

Verify:

```powershell
ffuf -V
```

**Note:** Updating the user PATH does not necessarily update already-open terminal sessions. Start a new terminal after changing environment variables.

### Method 4 — Install a Prebuilt Windows Binary

1. Open the official FFUF Releases page.
2. Download the Windows archive matching your system architecture.
3. Extract the archive.
4. Locate `ffuf.exe`.
5. Run it from the extracted directory or add its directory to PATH.

Example:

```powershell
.\ffuf.exe -V
```

Official releases:

https://github.com/ffuf/ffuf/releases

---

## 5. Installing FFUF on macOS

macOS users can install FFUF using Homebrew or a prebuilt binary.

### Method 1 — Install Using Homebrew

Check whether Homebrew is installed:

```bash
brew --version
```

Install FFUF:

```bash
brew install ffuf
```

Verify:

```bash
ffuf -V
```

Homebrew manages the installation and executable path.

### Method 2 — Install Using Go

Check the Go version:

```bash
go version
```

Install FFUF:

```bash
go install github.com/ffuf/ffuf/v2@latest
```

If necessary, add the Go binary directory to your shell configuration:

```bash
echo 'export PATH="$PATH:$(go env GOPATH)/bin"' >> ~/.zshrc
```

Reload:

```bash
source ~/.zshrc
```

Verify:

```bash
ffuf -V
```

### Method 3 — Install a Prebuilt Binary

Download the appropriate macOS archive from:

https://github.com/ffuf/ffuf/releases

Extract the archive and make the executable available from your PATH.

Example:

```bash
tar -xzf ffuf_2.3.0_macOS_arm64.tar.gz
```

Then:

```bash
chmod +x ffuf
./ffuf -V
```

**Architecture note:** Apple Silicon and Intel-based Macs require different binaries. Select the correct architecture from the release assets.

---

## 6. Installing FFUF Using Go

The Go installation method is available across supported operating systems.

It is particularly useful for developers and users who want to install or update FFUF through the Go toolchain.

### 6.1 Install Go

Download Go from:

https://go.dev/dl/

Follow the installation instructions for your operating system.

Verify:

```bash
go version
```

### 6.2 Install FFUF

Execute:

```bash
go install github.com/ffuf/ffuf/v2@latest
```

This command downloads and builds the FFUF package.

### 6.3 Verify the Executable Location

Check the Go workspace:

```bash
go env GOPATH
```

Check the binary directory:

```bash
go env GOBIN
```

If `GOBIN` is empty, Go normally installs executable programs into:

```text
$(go env GOPATH)/bin
```

### 6.4 Update FFUF

The same installation command can be used to update FFUF:

```bash
go install github.com/ffuf/ffuf/v2@latest
```

**Important:** This installs the latest available version rather than pinning the installation to a particular release.

---

## 7. Verifying the Installation

After installation, verify that FFUF is working correctly.

### 7.1 Check the Version

```bash
ffuf -V
```

This displays the installed FFUF version.

### 7.2 Display the Help Menu

```bash
ffuf -h
```

The help output displays available options and command-line arguments.

### 7.3 Locate the Executable

Linux/macOS:

```bash
which ffuf
```

Alternatively:

```bash
command -v ffuf
```

Windows PowerShell:

```powershell
Get-Command ffuf
```

These commands help identify which executable will be launched when the `ffuf` command is entered.

### 7.4 Verify the Installation Using a Local Target

If the local training server from `01_Lab_Environment.md` is running, execute:

```bash
ffuf \
  -w ../wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

The path to the wordlist should be adjusted according to the current working directory.

This test verifies that FFUF can:

1. Start successfully.
2. Read a wordlist.
3. Construct HTTP requests.
4. Connect to the local training server.
5. Process HTTP responses.

A successful installation does not guarantee that the target is configured correctly. If the test fails, inspect the server and wordlist paths separately.

---

## 8. Understanding FFUF Version Information

FFUF displays version information through:

```bash
ffuf -V
```

There are two important distinctions:

| Build Type | Description |
|---|---|
| Official release binary | Built and published through the project's release process. |
| Local source build | Built from a source checkout and may display a Git-based version identifier. |

A local build may display a value similar to:

```text
git-<date>-<commit>
```

This does not necessarily indicate an installation problem.

The FFUF project distinguishes official versioned release binaries from locally compiled development builds.

For reproducible academy exercises, record the FFUF version used during testing.

---

## 9. Troubleshooting

### Problem 1 — `ffuf: command not found`

**Possible causes:**

- FFUF is not installed.
- The executable directory is missing from PATH.
- The terminal was not restarted after modifying PATH.

**Solution:**

Check whether the executable exists.

Linux/macOS:

```bash
ls "$(go env GOPATH)/bin/ffuf"
```

Windows:

```powershell
Get-ChildItem "$(go env GOPATH)\bin\ffuf.exe"
```

If the executable exists, configure PATH correctly and open a new terminal.

### Problem 2 — `go: command not found`

**Possible cause:** Go is not installed or its executable directory is missing from PATH.

**Solution:**

1. Install Go from the official website.
2. Open a new terminal.
3. Run:

```bash
go version
```

### Problem 3 — Go Version Is Too Old

**Possible cause:** The installed Go version does not satisfy FFUF's minimum requirement.

**Solution:**

Install Go 1.20 or later.

Check again:

```bash
go version
```

### Problem 4 — Permission Denied

Example:

```text
permission denied
```

**Possible cause:** The executable does not have permission to run.

**Solution on Linux/macOS:**

```bash
chmod +x ffuf
```

Run it again:

```bash
./ffuf -V
```

### Problem 5 — Windows Does Not Recognize `ffuf.exe`

**Possible causes:**

- The executable directory is not in PATH.
- The terminal was opened before PATH was updated.
- FFUF was installed in a different location.

**Solution:**

Locate the executable:

```powershell
Get-Command ffuf -ErrorAction SilentlyContinue
```

Check the Go binary directory:

```powershell
go env GOPATH
```

If necessary, execute the binary using its full path.

### Problem 6 — Architecture Mismatch

**Possible cause:** The downloaded binary does not match the operating system or CPU architecture.

**Solution:**

Check the system architecture.

Linux:

```bash
uname -m
```

macOS:

```bash
uname -m
```

Windows:

```powershell
$env:PROCESSOR_ARCHITECTURE
```

Download the matching release asset.

### Problem 7 — Installation Succeeds but FFUF Does Not Run

**Possible causes:**

- An incomplete archive extraction.
- An incorrect executable path.
- A corrupted download.
- An incompatible binary.

**Solution:**

1. Download the archive again from the official release page.
2. Verify that the correct operating system and architecture were selected.
3. Extract the archive completely.
4. Test the executable directly.
5. Check the official release information if the problem persists.

---

## 10. Installation Method Comparison

| Method | Advantages | Considerations |
|---|---|---|
| Go | Easy installation and updates | Requires Go 1.20+ |
| Prebuilt binary | No Go installation required | Requires correct architecture |
| Homebrew | Convenient macOS installation | Requires Homebrew |
| Winget | Convenient Windows installation | Requires supported Winget setup |
| Scoop | Convenient Windows installation | Requires Scoop |
| Linux package manager | Simple package management | Repository version may differ from upstream |

### Recommended Approach

- **Linux:** Go installation or official prebuilt binary.
- **Windows:** Winget, Scoop, or official prebuilt binary.
- **macOS:** Homebrew or official prebuilt binary.

The choice depends on the operating system and the user's existing development environment.

---

## 11. Lab Exercises

### Exercise 1 — Identify the Go Version

Execute:

```bash
go version
```

Questions:

1. Is Go installed?
2. Which version is installed?
3. Does it meet FFUF's minimum Go requirement?

### Exercise 2 — Install FFUF

Choose an appropriate installation method for your operating system.

Install FFUF and verify that the executable is accessible from the terminal.

### Exercise 3 — Verify FFUF

Execute:

```bash
ffuf -V
```

Then:

```bash
ffuf -h
```

Questions:

1. What version is installed?
2. What information does the help menu display?
3. Can the terminal locate the FFUF executable?

### Exercise 4 — Locate the Executable

Linux/macOS:

```bash
which ffuf
```

Windows:

```powershell
Get-Command ffuf
```

Questions:

1. Where is FFUF installed?
2. Is its directory included in PATH?
3. What happens if you execute FFUF using its full path?

### Exercise 5 — Test the Local Training Server

Start the server from the previous lab.

Execute:

```bash
ffuf \
  -w ../wordlists/directories.txt \
  -u http://127.0.0.1:8000/FUZZ
```

Questions:

1. Does FFUF connect to the server?
2. Does it process the wordlist?
3. Which HTTP responses are displayed?
4. Does the output indicate that the installation is working?

---

## 12. Completion Checklist

- [ ] Identified the operating system and architecture.
- [ ] Understood FFUF installation requirements.
- [ ] Installed FFUF using an appropriate method.
- [ ] Verified the installed version.
- [ ] Displayed the FFUF help menu.
- [ ] Located the FFUF executable.
- [ ] Configured PATH if necessary.
- [ ] Understood common installation errors.
- [ ] Successfully executed FFUF against the local training server.

---

## 13. Related Labs

| File | Description |
|---|---|
| `01_Lab_Environment.md` | Understanding and preparing the local lab environment. |
| `03_First_Fuzzing_Request.md` | Sending the first FFUF fuzzing request. |
| `04_Basic_Directory_Fuzzing.md` | Performing basic directory discovery. |

---

## 14. Official Resources

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Official Releases](https://github.com/ffuf/ffuf/releases)
- [Go Official Website](https://go.dev/)
- [Go Installation Guide](https://go.dev/doc/install)
- [Homebrew Documentation](https://docs.brew.sh/)
- [Winget Documentation](https://learn.microsoft.com/en-us/windows/package-manager/winget/)
- [Scoop Documentation](https://scoop.sh/)

---

<p align="center">
  <strong>FFUF Master Academy</strong><br>
  FFUF Installation<br>
  Learn • Practice • Understand
</p>