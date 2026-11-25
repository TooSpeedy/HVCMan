# Install, upgrade and uninstall

HVCMan ships as a zip with the program and a small installer written in Windows PowerShell. No third-party
installer is involved. [← Back to README](../README.md)

## 1. Prerequisite: .NET 10 Desktop Runtime

HVCMan needs Microsoft's **.NET 10 Desktop Runtime (x64)** once per PC. The installer checks for it and tells
you if it's missing. Any of these work:

- Download it from <https://dotnet.microsoft.com/download/dotnet/10.0> → *.NET Desktop Runtime* → *Windows x64*
- Or run: `winget install Microsoft.DotNet.DesktopRuntime.10`
- Or let the installer run a copy you downloaded: `Install.cmd -RuntimeInstaller C:\path\windowsdesktop-runtime-10.x.x-win-x64.exe`

After that, Windows Update / WSUS keeps it patched.

## 2. Download and unblock

1. Download `HVCMan-x.y.z.zip` from the [latest release](../../../releases/latest).
2. Optional: check the file is intact. Compare its SHA-256 with the one in the release notes:
   ```powershell
   Get-FileHash .\HVCMan-1.0.0.zip -Algorithm SHA256
   ```
3. Right-click the zip → **Properties** → tick **Unblock** → **OK**, then **Extract All**.
   Unblocking stops Windows marking every extracted file as "downloaded from the internet".

> HVCMan isn't code-signed yet, so SmartScreen may say *"Windows protected your PC"* the first time.
> Choose **More info → Run anyway**. Unblocking the zip first usually avoids this.

## 3. Install

Open the extracted folder and run **`Install.cmd`** (double-click, or from a terminal to add options).

| | All users (default) | Just me (`-CurrentUser`) |
|---|---|---|
| Admin rights | Yes, Windows asks once | No |
| Program folder | `C:\Program Files\HVCMan` | `%LocalAppData%\Programs\HVCMan` |
| Start menu shortcut | For everyone | For you |
| Listed in Settings → Apps | Yes | Yes |
| Errors also go to Event Viewer | Yes (source *HVCMan*) | No (log file only) |

Options:

| Option | What it does |
|---|---|
| `-CurrentUser` | Install just for you, without admin rights |
| `-DesktopShortcut` | Also add a desktop shortcut |
| `-InstallDir <path>` | Install somewhere else |
| `-RuntimeInstaller <path>` | Install the .NET runtime silently from a downloaded copy if it's missing |
| `-SharedConfig <path>` | Apply a [shared setup](shared-setup.md) file for everyone on this PC (all-users installs) |
| `-CloseRunning` | Upgrade even if people have HVCMan open (it's closed for them) |

Example: `Install.cmd -DesktopShortcut`

**No install at all:** `HVCMan.exe` also runs straight from the extracted folder, which is handy for trying it out.

## Where things are kept

Each Windows user has their own settings. Nothing is shared between users unless an administrator uses
[shared setup](shared-setup.md).

| What | Where |
|---|---|
| Hosts, settings, credential profiles | `%AppData%\HVCMan\data.json`. Passwords are encrypted for that Windows user only. |
| Diagnostic log | `%LocalAppData%\HVCMan\logs` (or a `logs` folder next to `HVCMan.exe` when run from a folder you own) |
| Bitwarden CLI profile | `%LocalAppData%\HVCMan\bw` |
| Shared setup (optional) | `C:\ProgramData\HVCMan\shared.json` |

## Upgrade

Download the new release, extract it, and run `Install.cmd` again with the same options. Settings are kept.
If someone has HVCMan open, the installer stops and lists who, so you can ask them to close it. Or add
`-CloseRunning` to close it for them.

## Uninstall

**Settings → Apps → Installed apps → HVCMan → Uninstall**, or run `Uninstall-HVCMan.ps1` from the install
folder. Each user's own settings are kept in case you reinstall. Run `Uninstall-HVCMan.ps1 -RemoveMyData` to
delete *your* settings too.

## Deploying to many PCs

The installer runs unattended, so it works from Intune, Configuration Manager, Group Policy startup
scripts or any remote-execution tool:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Install-HVCMan.ps1 -RuntimeInstaller .\windowsdesktop-runtime-10.x.x-win-x64.exe -SharedConfig .\shared.json
```

Uninstall silently with `Uninstall-HVCMan.ps1 -Quiet`.

**Application control (AppLocker / WDAC):** the default AppLocker rules already allow `C:\Program Files`. With a
stricter policy, allow `C:\Program Files\HVCMan\HVCMan.exe` by path or hash.
