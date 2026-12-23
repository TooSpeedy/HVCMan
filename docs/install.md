# Install, upgrade and uninstall

HVCMan comes as a standard Windows installer (`.msi`). [← Back to README](../README.md)

## 1. Prerequisite: .NET 10 Desktop Runtime

HVCMan needs Microsoft's **.NET 10 Desktop Runtime (x64)** once per PC. The installer checks for it and tells
you if it's missing. Either of these works:

- Download it from <https://dotnet.microsoft.com/download/dotnet/10.0> → *.NET Desktop Runtime* → *Windows x64*
- Or run: `winget install Microsoft.DotNet.DesktopRuntime.10`

After that, Windows Update / WSUS keeps it patched.

## 2. Install

1. Download `HVCMan-x.y.z.msi` from the [latest release](../../../releases/latest).
2. Run it and follow the steps. If .NET is missing, it offers Microsoft's download page.
3. Windows asks for admin rights once. HVCMan is installed for everyone on the PC, in `C:\Program Files\HVCMan`,
   with a Start menu shortcut.

> HVCMan isn't code-signed yet, so SmartScreen may say *"Windows protected your PC"* the first time.
> Choose **More info → Run anyway**.

Optional: check the file is intact. Compare its SHA-256 with the one in the release notes:

```powershell
Get-FileHash .\HVCMan-1.0.0.msi -Algorithm SHA256
```

## Where things are kept

Each Windows user has their own settings.

| What | Where |
|---|---|
| Hosts, settings, credential profiles | `%AppData%\HVCMan\data.json`. Passwords are encrypted for that Windows user only. |
| Diagnostic log | `%LocalAppData%\HVCMan\logs` |
| Bitwarden CLI profile | `%LocalAppData%\HVCMan\bw` |

## Upgrade

Close HVCMan and run the new installer. It replaces the old version and keeps your settings.

## Uninstall

**Settings → Apps → Installed apps → HVCMan → Uninstall**. HVCMan then shows where your own data is kept (your
hosts, settings, credential profiles and saved passwords), with a button to open each folder so you can back it up.
Choose **Keep my data** to pick up where you left off if you reinstall, or **Delete my data** to remove it. Only your
own data is affected: other people's settings on the same PC stay in their profiles.
