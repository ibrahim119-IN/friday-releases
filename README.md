# Friday Agent

**Friday** is a Windows desktop AI agent that brings capable models, tools,
skills, memory, and long-running work into one focused workspace.

Friday is built by **eXtremeMindWorks** as a free community project. Each user
connects and uses their own provider accounts and capacity independently.

## What you get

- **Friday Auto** selects available free routes and keeps a fallback chain for
  new sessions.
- **One-click provider connections** reduce manual model and key switching.
- **Agent tools and skills** support coding, files, terminals, browsing,
  research, automation, and more.
- **Persistent sessions and workspaces** let you continue real projects.
- **English and Arabic** interface options are included.

## Download for Windows

Open the [Friday 1.0.0 release](https://github.com/ibrahim119-IN/friday-releases/releases/tag/v1.0.0)
and download `Friday-Setup-1.0.0.exe`.

Current requirements:

- Windows 10 or Windows 11, x64
- Internet access during the first setup

## Install

1. Download `Friday-Setup-1.0.0.exe` from this repository's Releases page.
2. Optionally verify its SHA-256 using `SHA256SUMS.txt` from the same release.
3. Run Friday Setup and select **Install**.
4. Open Friday and connect the providers you want to use.

Setup checks the computer before downloading anything:

- Existing WebView2 and Git Bash installations are reused.
- A missing WebView2 runtime or Git Bash is installed automatically.
- The Friday runtime, dependency installers, and release manifest are checked
  against their exact published sizes and SHA-256 digests.

The SHA-256 for `Friday-Setup-1.0.0.exe` is:

```text
d01b072181960304135f937949ee6e6a061220f1a1c24f8b029129121377ad67
```

PowerShell verification:

```powershell
(Get-FileHash .\Friday-Setup-1.0.0.exe -Algorithm SHA256).Hash
```

## Windows security notice

This public preview is not yet Authenticode-signed. Microsoft Defender
SmartScreen may therefore show an **Unknown publisher** warning. Download
Friday only from this repository and compare the SHA-256 before running it.

## About GitHub's “Source code” links

GitHub automatically adds `Source code (zip)` and `Source code (tar.gz)` to
every tagged release. For this binary-distribution repository those archives
contain only this public README and repository metadata. They do **not** contain
Friday Agent's private application source code.

## Distribution and support

This is the official binary-only distribution repository for Friday Agent by
**eXtremeMindWorks**. Use [GitHub Issues](https://github.com/ibrahim119-IN/friday-releases/issues)
for installation problems and reproducible application bugs. Never include
passwords, API keys, access tokens, or private project files in a report.
