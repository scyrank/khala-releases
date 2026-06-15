# KhalaTray 0.1.0

This is the first public package for KhalaTray, the Windows tray entry point for Khala.

## Download

- `KhalaTray.zip`
- `KhalaTray.zip.sha256`

## Verify

```powershell
Get-FileHash .\KhalaTray.zip -Algorithm SHA256
Get-Content .\KhalaTray.zip.sha256
```

Expected SHA256:

```text
04B7071424E10BB29B7FF35F1A9BB1BB2025C46B164F201993B842A2363AFE82
```

## Notes

- The package should not include local runtime files such as `KhalaTray.ini`, `KhalaTray.log`, `KhalaTray.events.jsonl`, or `KhalaTray.ipc-token`.
- Run `KhalaTray.exe --version --json` after extracting to confirm the installed version.

