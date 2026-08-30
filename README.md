# Friday Agent

**Friday** is a Windows desktop AI agent built to make capable models and agent tools easier to use from one focused workspace.

Friday combines provider connections, free-first model routing, workspaces, tools, skills, memory, and long-running agent tasks behind a single desktop interface.

## Highlights

- **Friday Auto** selects available free routes and keeps a fallback chain for new sessions.
- **Provider accounts** can be connected from the app instead of manually switching between models.
- **Agent tools and skills** support coding, files, terminals, browsing, research, automation, and more.
- **Persistent sessions and workspaces** help you continue real projects instead of starting over each time.
- **English and Arabic interface options** are included.
- Every user connects and uses their own provider capacity independently.

## Download for Windows

Open the [Releases](https://github.com/ibrahim119-IN/friday-releases/releases) page and download:

`Friday-Setup-1.0.0.exe`

The current build supports Windows x64. An internet connection is required during setup so Friday can download its verified runtime package.

## Install

1. Download `Friday-Setup-1.0.0.exe` from this repository's Releases page.
2. Optionally verify the SHA-256 checksum using `SHA256SUMS.txt` from the same release.
3. Run Friday Setup and complete the guided installation.
4. Open Friday, then use **Settings > Providers** to connect the accounts you want Friday Auto to use.

Friday Setup verifies the pinned release manifest, archive size, and SHA-256 digest before installing the runtime.

## Windows security notice

The first public preview is not yet Authenticode-signed, so Microsoft Defender SmartScreen may display an **Unknown publisher** warning. Download Friday only from this repository and verify its SHA-256 checksum before running it.

For `Friday-Setup-1.0.0.exe`, the expected SHA-256 is:

```text
28ec45acad96c724773ef323263704c33176a540ab2d4d100c48e82124902756
```

PowerShell verification:

```powershell
(Get-FileHash .\Friday-Setup-1.0.0.exe -Algorithm SHA256).Hash
```

## Distribution

This is the official binary-only distribution repository for Friday Agent by **eXtremeMindWorks**. It intentionally does not contain the private source code.

## Support

Use [GitHub Issues](https://github.com/ibrahim119-IN/friday-releases/issues) for installation problems and reproducible application bugs. Never include passwords, API keys, access tokens, or private project files in a report.