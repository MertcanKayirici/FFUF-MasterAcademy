# 03 — FFUF Installation

> Learn how to install FFUF across different operating systems, configure the execution environment, verify the installation, and prepare FFUF for practical web fuzzing exercises.

---

## 1. Introduction

FFUF is an open-source web fuzzer written in the Go programming language.

Before using FFUF, it is necessary to prepare an environment in which the tool can be executed reliably.

FFUF supports several installation methods, including:

- Precompiled binaries.
- Go package installation.
- Linux package managers.
- Windows package managers.
- macOS Homebrew.
- Building directly from source code.

This lesson explains each installation method and provides verification procedures.

By the end of this lesson, you should be able to install FFUF, configure its execution path, verify the installed version, and troubleshoot common installation problems.

### Learning Objectives

- Understand FFUF installation requirements.
- Understand the relationship between FFUF and Go.
- Install FFUF on Linux.
- Install FFUF on Kali Linux.
- Install FFUF on Debian and Ubuntu.
- Install FFUF on Windows.
- Install FFUF on macOS.
- Install FFUF using Go.
- Build FFUF from source.
- Configure PATH.
- Verify the installation.
- Troubleshoot common problems.

---

## 2. Installation Requirements

FFUF is implemented in Go.

The installation requirements depend on the selected installation method.

### 2.1 System Requirements

| Requirement | Description |
|---|---|
| Operating System | Linux, Windows, or macOS |
| Architecture | Depends on the selected binary |
| Go | Go 1.20 or newer for current FFUF source installation |
| Internet Connection | Required for downloading packages or source code |
| Terminal | Required for command-line execution |
| Permissions | Required for installing software in the selected location |

**Important:** A precompiled binary does not require a separate Go installation.

Go is required when installing FFUF through Go or compiling it from source.

### 2.2 Supported Installation Environments

Common environments include:

| Environment | Installation Method |
|---|---|
| Kali Linux | APT |
| Debian | APT |
| Ubuntu | APT or Go |
| Windows | Winget, Scoop, or binary |
| macOS | Homebrew or binary |
| Linux (General) | Go or precompiled binary |

---

## 3. Understanding Go

Go is an open-source programming language developed by Google.

It is designed for simplicity, efficiency, concurrency, and reliable software development.

FFUF is written in Go, which means its source code is compiled into an executable binary.

### 3.1 Why Does FFUF Use Go?

Go provides several characteristics that are useful for network-oriented tools:

- Efficient execution.
- Built-in concurrency support.
- Goroutines for concurrent tasks.
- Standard networking libraries.
- Cross-platform compilation.
- Convenient dependency management.
- Static compilation options.

These characteristics make Go suitable for developing tools that perform many network requests.

### 3.2 Go Installation Directories

Go uses several environment variables.

| Variable | Purpose |
|---|---|
| `GOROOT` | Go installation directory. |
| `GOPATH` | Workspace and module-related directory. |
| `GOBIN` | Destination for installed Go executables. |
| `PATH` | Directories searched by the operating system for executable commands. |

You can inspect these values using:

```bash
go env
```

Individual values can be inspected with:

```bash
go env GOROOT
go env GOPATH
go env GOBIN
```

### 3.3 Where Does Go Install Executables?

By default, Go installs executable programs into:

Linux/macOS:

```text
$HOME/go/bin
```

Windows:

```text
%USERPROFILE%\go\bin
```

If `GOBIN` is explicitly configured, Go uses that directory instead.

The installation directory must be included in PATH if you want to execute FFUF from any working directory.

---

## 4. Installing FFUF on Kali Linux

Kali Linux provides FFUF through its official package repositories.

This is one of the simplest installation methods.

### 4.1 Update Package Information

Open a terminal and execute:

```bash
sudo apt update
```

This refreshes the local package information.

### 4.2 Install FFUF

Execute:

```bash
sudo apt install ffuf
```

APT downloads and installs FFUF along with its required package dependencies.

### 4.3 Verify Installation

Execute:

```bash
ffuf -V
```

The command should display the installed FFUF version.

You can also inspect the available command-line options:

```bash
ffuf -h
```

### 4.4 Check the Executable Location

Execute:

```bash
which ffuf
```

This identifies the executable location resolved by the current shell.

Alternatively:

```bash
command -v ffuf
```

### 4.5 Installation Summary

```bash
sudo apt update
sudo apt install ffuf
ffuf -V
ffuf -h
```

**Note:** The version available through APT may differ from the latest upstream release.

---

## 5. Installing FFUF on Debian and Ubuntu

Debian-based distributions can also provide FFUF through APT.

### 5.1 Update Package Information

```bash
sudo apt update
```

### 5.2 Install FFUF

```bash
sudo apt install ffuf
```

### 5.3 Verify Installation

```bash
ffuf -V
```

### 5.4 Check Package Information

```bash
apt show ffuf
```

This displays information about the package available through the configured repositories.

### 5.5 Alternative Installation

If the repository version is not suitable for your requirements, you can install FFUF using Go or a precompiled binary.

These methods are covered later in this lesson.

---

## 6. Installing FFUF on Windows

Windows supports several installation methods.

The official FFUF project documents installation through Winget, Scoop, and precompiled binaries.

### 6.1 Method 1 — Winget

Winget is Microsoft's Windows Package Manager.

Open PowerShell or Windows Terminal.

Execute:

```powershell
winget install ffuf.ffuf
```

Follow any installation prompts.

Verify the installation:

```powershell
ffuf -V
```

Check executable resolution:

```powershell
where.exe ffuf
```

### 6.2 Method 2 — Scoop

Scoop is a command-line installer for Windows applications.

If Scoop is already installed, execute:

```powershell
scoop install ffuf
```

Verify:

```powershell
ffuf -V
```

### 6.3 Method 3 — Precompiled Binary

FFUF provides precompiled releases for supported platforms.

Installation procedure:

1. Open the official FFUF GitHub repository.
2. Navigate to Releases.
3. Select the appropriate Windows release.
4. Download the archive matching your architecture.
5. Extract the archive.
6. Locate the FFUF executable.
7. Place it in a suitable directory.
8. Add that directory to PATH if necessary.

Official repository:

https://github.com/ffuf/ffuf

Official releases:

https://github.com/ffuf/ffuf/releases

### 6.4 Verify Installation

Open a new PowerShell session.

Execute:

```powershell
ffuf -V
```

Then:

```powershell
ffuf -h
```

If Windows cannot locate the executable, inspect PATH configuration.

---

## 7. Installing FFUF on macOS

macOS supports installation through Homebrew or precompiled binaries.

### 7.1 Homebrew Installation

If Homebrew is installed, execute:

```bash
brew install ffuf
```

### 7.2 Verify Installation

```bash
ffuf -V
```

Check the executable location:

```bash
which ffuf
```

### 7.3 Update FFUF

To update an installation managed by Homebrew:

```bash
brew update
brew upgrade ffuf
```

---

## 8. Installing FFUF Using Go

Installing FFUF through Go is useful when you want to install the current upstream version independently of your operating system's package repositories.

### 8.1 Check Go Installation

Execute:

```bash
go version
```

Example output:

```text
go version go1.24.0 linux/amd64
```

The version above is illustrative.

The current FFUF project requires Go 1.20 or newer.

If Go is not installed, download it from:

https://go.dev/dl/

Follow the official installation instructions for your operating system.

### 8.2 Install FFUF

Execute:

```bash
go install github.com/ffuf/ffuf/v2@latest
```

Go downloads the FFUF source code and its dependencies, compiles the executable, and installs it into the configured Go binary directory.

### 8.3 Verify Installation

Execute:

```bash
ffuf -V
```

If the command is not recognized, FFUF may have been installed successfully but its executable directory is not included in PATH.

This problem is addressed in the PATH configuration section.

### 8.4 Update FFUF

The same installation command can be used to install the latest available version again:

```bash
go install github.com/ffuf/ffuf/v2@latest
```

---

## 9. Building FFUF from Source

Building from source allows you to obtain the code directly from the official repository and compile it locally.

This method is useful for development, source inspection, and understanding how FFUF is implemented.

### 9.1 Install Git and Go

Ensure that both Git and Go are installed.

Check:

```bash
git --version
go version
```

### 9.2 Clone the Official Repository

Execute:

```bash
git clone https://github.com/ffuf/ffuf
```

### 9.3 Enter the Repository

```bash
cd ffuf
```

### 9.4 Build FFUF

Execute:

```bash
go build
```

Go compiles the project and creates an executable in the current directory.

On Linux and macOS, the executable is normally named:

```text
ffuf
```

On Windows, it is:

```text
ffuf.exe
```

### 9.5 Execute the Locally Built Binary

Linux/macOS:

```bash
./ffuf -V
```

Windows PowerShell:

```powershell
.\ffuf.exe -V
```

### 9.6 Important Build Information

A locally compiled binary may display build information such as:

```text
dev
```

or a Git-based build identifier.

A locally built binary should not automatically be treated as an official tagged release.

The official release binaries are available through the project's Releases page.

---

## 10. Configuring PATH

PATH is an environment variable containing directories that the operating system searches when executing commands.

If FFUF is installed but its directory is missing from PATH, the operating system may report that the command cannot be found.

### 10.1 Linux PATH Configuration

First, identify the Go binary directory:

```bash
go env GOPATH
```

The default is generally:

```text
/home/username/go
```

The executable directory is:

```text
/home/username/go/bin
```

Add the directory to PATH for the current terminal:

```bash
export PATH="$PATH:$(go env GOPATH)/bin"
```

To make the configuration persistent in Bash:

```bash
echo 'export PATH="$PATH:$(go env GOPATH)/bin"' >> ~/.bashrc
```

Reload the configuration:

```bash
source ~/.bashrc
```

### 10.2 Zsh Configuration

For Zsh users:

```bash
echo 'export PATH="$PATH:$(go env GOPATH)/bin"' >> ~/.zshrc
```

Reload:

```bash
source ~/.zshrc
```

### 10.3 Windows PATH Configuration

If FFUF is installed manually or through Go, its executable directory may need to be added to Windows PATH.

For a default Go installation, the directory is commonly:

```text
%USERPROFILE%\go\bin
```

Configuration procedure:

1. Open Windows Settings.
2. Search for Environment Variables.
3. Select Edit the system environment variables.
4. Open Environment Variables.
5. Select the appropriate user or system PATH variable.
6. Select Edit.
7. Add the FFUF executable directory.
8. Save the changes.
9. Open a new terminal.

Verify:

```powershell
ffuf -V
```

### 10.4 Verify PATH

Linux/macOS:

```bash
echo "$PATH"
```

Windows PowerShell:

```powershell
$env:Path
```

### 10.5 Common PATH Problem

Incorrect configuration:

```text
/home/username/go
```

Correct configuration:

```text
/home/username/go/bin
```

The executable is stored in the `bin` directory, not directly in the Go workspace directory.

---

## 11. Verifying the FFUF Installation

After installation, several checks should be performed.

### 11.1 Version Check

```bash
ffuf -V
```

This displays the installed version.

### 11.2 Help Menu

```bash
ffuf -h
```

This displays available options and usage information.

### 11.3 Executable Location

Linux/macOS:

```bash
which ffuf
```

Windows:

```powershell
where.exe ffuf
```

### 11.4 Go Environment Check

If FFUF was installed through Go:

```bash
go env GOPATH
go env GOBIN
```

### 11.5 Installation Verification Checklist

| Check | Expected Result |
|---|---|
| FFUF version | Version information displayed. |
| Help menu | Usage information displayed. |
| Executable lookup | FFUF executable location returned. |
| PATH | Installation directory included. |
| Go environment | Correct Go configuration when applicable. |

---

## 12. Understanding FFUF Command Availability

Successfully installing FFUF does not necessarily mean that every terminal can immediately execute it.

The command must be accessible through the current environment.

### 12.1 Command Not Found

Example:

```text
ffuf: command not found
```

Possible causes:

- FFUF is not installed.
- The executable is missing.
- The executable directory is not in PATH.
- The terminal has not loaded updated environment variables.

### 12.2 Windows Command Not Recognized

Example:

```text
'ffuf' is not recognized as an internal or external command
```

Possible causes:

- Installation did not complete.
- PATH is incorrect.
- The executable was extracted into another directory.
- The terminal was opened before PATH was updated.

### 12.3 Incorrect Executable Permissions

On Linux/macOS, a manually downloaded binary may not have execution permissions.

Inspect permissions:

```bash
ls -l ffuf
```

If necessary, grant execution permission:

```bash
chmod +x ffuf
```

Execute:

```bash
./ffuf -V
```

### 12.4 Architecture Mismatch

A binary compiled for one architecture may not run on another.

Examples:

- Linux AMD64 binary on an ARM64 system.
- Windows executable on Linux without a compatible execution environment.
- macOS binary on an incompatible architecture.

Always select a release that matches the target operating system and architecture.

---

## 13. Installation Troubleshooting

The following table covers common installation problems.

| Problem | Possible Cause | Solution |
|---|---|---|
| `ffuf: command not found` | Missing PATH entry | Configure PATH. |
| `go: command not found` | Go not installed or missing PATH | Install Go and configure PATH. |
| Permission denied | Missing execution permission | Use `chmod +x` where appropriate. |
| Installation fails | Network or repository problem | Check connectivity and package repositories. |
| Outdated version | Older package repository | Use an official release or Go installation. |
| Wrong architecture | Incompatible binary | Download the correct architecture. |
| Command not recognized on Windows | PATH not updated | Reopen terminal and inspect PATH. |
| Go version error | Go version below requirement | Install Go 1.20 or newer. |
| Binary cannot execute | Corrupted or incompatible download | Download the correct official release. |

### 13.1 Checking the Official Repository

When installation problems occur, inspect the official project resources:

- Repository: https://github.com/ffuf/ffuf
- Releases: https://github.com/ffuf/ffuf/releases
- Go installation: https://go.dev/doc/install

Avoid downloading executables from unknown third-party sources.

---

## 14. Installation Method Comparison

Different installation methods have different advantages.

| Method | Advantages | Considerations |
|---|---|---|
| APT | Simple package management | Repository version may be older. |
| Winget | Convenient Windows installation | Requires supported package manager. |
| Scoop | Convenient Windows package management | Requires Scoop. |
| Homebrew | Convenient macOS installation | Requires Homebrew. |
| Go Install | Direct installation from upstream source | Requires Go and PATH configuration. |
| Precompiled Binary | Does not require Go | Architecture compatibility matters. |
| Build from Source | Useful for development and inspection | Requires Git and Go. |

### Recommended Learning Approach

For this academy:

- Kali Linux users can begin with APT.
- Windows users can use Winget.
- macOS users can use Homebrew.
- Users who want to work with the FFUF source code can use Go installation or source compilation.

The important requirement is that FFUF works correctly in the terminal before proceeding to the practical labs.

---

## 15. Security and Operational Considerations

Installing FFUF is only the first step toward using it responsibly.

Consider the following practices:

- Download FFUF from its official repository or trusted package manager.
- Verify that downloaded binaries match the intended operating system and architecture.
- Keep FFUF updated.
- Avoid running unknown binaries with elevated privileges.
- Use a controlled lab environment for learning.
- Do not test third-party systems without explicit authorization.
- Understand the impact of automated HTTP requests.
- Avoid unnecessary network traffic during installation verification.

FFUF does not require administrator privileges for ordinary execution against authorized web targets.

---

## 16. Practical Exercise

**Exercise: Install and Verify FFUF**

Install FFUF using the appropriate method for your operating system.

Complete the following tasks:

### Task 1 — Check the Environment

Execute:

```bash
go version
```

If Go is not installed, determine whether your selected installation method requires it.

### Task 2 — Install FFUF

Use one of the installation methods explained in this lesson.

### Task 3 — Verify the Version

```bash
ffuf -V
```

### Task 4 — Inspect Available Options

```bash
ffuf -h
```

### Task 5 — Locate the Executable

Linux/macOS:

```bash
which ffuf
```

Windows:

```powershell
where.exe ffuf
```

### Task 6 — Inspect the Go Environment

If you used Go:

```bash
go env GOPATH
go env GOBIN
```

### Task 7 — Document Your Installation

Complete the following table:

| Item | Your Result |
|---|---|
| Operating System | |
| Architecture | |
| Installation Method | |
| Go Version | |
| FFUF Version | |
| Executable Location | |
| PATH Configured | |
| Installation Successful | |

---

## 17. Knowledge Check

Answer the following questions without referring to the lesson.

1. Which programming language is FFUF written in?
2. What is the minimum Go version required by the current FFUF project?
3. Does installing FFUF through a precompiled binary require Go?
4. Which command installs FFUF through APT?
5. Which command installs FFUF through Go?
6. What is the purpose of `GOROOT`?
7. What is the purpose of `GOPATH`?
8. What is the purpose of `GOBIN`?
9. Why might FFUF be installed successfully but still produce a command-not-found error?
10. What does PATH control?
11. Which command displays the FFUF version?
12. How can you locate the FFUF executable on Linux?
13. What is the purpose of `go build`?
14. Why is architecture compatibility important when downloading binaries?
15. What is the difference between installing a precompiled binary and building from source?

---

## 18. Key Takeaways

- FFUF is written in Go.
- The current FFUF project requires Go 1.20 or newer when installing or building from source.
- Precompiled binaries can be executed without separately installing Go.
- Linux users can install FFUF through APT.
- Windows users can use Winget, Scoop, or precompiled binaries.
- macOS users can use Homebrew.
- Go installation uses `go install`.
- Source compilation uses `go build`.
- PATH determines where the operating system searches for executable commands.
- Successful installation should always be followed by verification.
- The official FFUF repository is the primary source for installation instructions and releases.

---

## 19. Further Reading

Official resources:

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [FFUF Releases](https://github.com/ffuf/ffuf/releases)
- [Go — Download and Install](https://go.dev/doc/install)
- [Go — Managing Installations](https://go.dev/doc/manage-install)
- [Go — Command Documentation](https://pkg.go.dev/cmd/go)
- [Kali Linux — FFUF Package](https://www.kali.org/tools/ffuf/)

---

## Next Lesson

**04 — FFUF Architecture**

In the next lesson, we will examine the internal architecture of FFUF, its major components, request-processing workflow, concurrency model, input handling, and response analysis mechanisms.

We will move beyond installation and begin understanding how FFUF operates internally.

---

**FFUF Master Academy**

**02_Course | Lesson 03 — FFUF Installation**