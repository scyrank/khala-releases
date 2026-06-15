# Khala Releases

This public repository contains release packages and notes for Khala.

The source repository is private. This repository is intended for users who only need to download and run the published Windows tray entry point.

## Current Release

- Product: Khala
- Component: KhalaTray
- Version: `0.1.0`
- Package: [`releases/v0.1.0/KhalaTray.zip`](releases/v0.1.0/KhalaTray.zip)
- SHA256: [`releases/v0.1.0/KhalaTray.zip.sha256`](releases/v0.1.0/KhalaTray.zip.sha256)

## Install

1. Download `KhalaTray.zip`.
2. Extract it to a local folder, such as `D:\Tools\KhalaTray`.
3. Run `KhalaTray.exe`.
4. Use the tray menu `Diagnostics > Run Doctor` or run:

```powershell
.\KhalaTray.exe --doctor --json
```

## Verify

```powershell
Get-FileHash .\KhalaTray.zip -Algorithm SHA256
Get-Content .\KhalaTray.zip.sha256
```

The hash from `Get-FileHash` should match the value in `KhalaTray.zip.sha256`.

## Version

After extracting, run:

```powershell
.\KhalaTray.exe --version --json
```

Expected version for this release:

```json
{
  "product": "Khala",
  "component": "KhalaTray",
  "version": "0.1.0"
}
```

## Privacy

Release packages should not contain local runtime files such as `KhalaTray.ini`, logs, event logs, or IPC tokens.

