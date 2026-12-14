# Scoop Bucket for Hibi tools

Install [hibi-ai](https://github.com/devsepnine/hibi_ai) and [HibiScope](https://github.com/devsepnine/hibiscope) from the same bucket.

## Installation

Add this bucket:

```powershell
scoop bucket add hibi https://github.com/devsepnine/scoop-bucket
```

To install the HibiScope beta on Windows x64, run the following commands. You can also open **HibiScope** from Start after installation.

```powershell
scoop install hibi/hibiscope
hibiscope
```

To install hibi-ai, run this command.

```powershell
scoop install hibi-ai
```

## Using hibi-ai

Search for Hibi in the Windows Start menu or run:

```powershell
hibi
```

For the terminal interface, run `hibi --tui`. After a successful upgrade the installer removes older Hibi versions with matching Scoop receipts.

## Packages

- **hibi-ai** installs Claude Code and Codex CLI configurations.
- **hibiscope** captures HTTP and HTTPS traffic for debugging.

## Links

- [hibi-ai GitHub Repository](https://github.com/devsepnine/hibi_ai)
- [Scoop Package Manager](https://scoop.sh/)
