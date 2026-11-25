# Security and privacy

[← Back to README](../README.md)

## What HVCMan does, and doesn't do

- **Read-only.** HVCMan only runs WMI/CIM *queries* against Hyper-V. It never calls a method, so it can't
  start, stop, save, move or change a VM, host or cluster.
- **No telemetry, no update checks, no accounts.** HVCMan connects only to the hosts and clusters you add,
  the VMs you open, and your Bitwarden server if you set one up.
- **No background polling.** It refreshes once at start-up and when you ask (F5).
- **Lockout-safe.** A rejected password is never retried automatically, cluster nodes aren't tried one after
  another with the same bad password, and HVCMan never falls back to another sign-in method.
- **No guest credentials to hosts.** Guest (VM) logins are only ever sent to that VM, for RDP or SSH, never
  to a Hyper-V host.

## What it stores

| Data | Where | Protection |
|---|---|---|
| Hosts, settings, profiles | `%AppData%\HVCMan\data.json` | Your Windows profile |
| Saved passwords, API secret | Inside `data.json` | Encrypted with Windows DPAPI for your Windows account only. A copy taken to another user or PC can't be decrypted. |
| Bitwarden items | Not stored. Only the item ID is. | Read from the vault when needed and held in memory until the vault locks |
| Diagnostic log | `%LocalAppData%\HVCMan\logs` | Never contains passwords, keys or vault secrets; kept 14 days |
| Shared setup | `C:\ProgramData\HVCMan\shared.json` | Contains no credentials; only Administrators can change it |

On a server where many people are local administrators, any administrator can in principle get at another
user's DPAPI-protected data. That's how Windows works. There, prefer **Use my Windows sign-in** (nothing
stored) for hosts and the **Bitwarden vault** for guest credentials.

## Built from Windows parts

HVCMan uses only components that ship with Windows or .NET:

- the Remote Desktop ActiveX control (`mstscax.dll`) for consoles and RDP;
- WinRM/CIM (`mi.dll`) for discovery;
- DPAPI for encryption;
- OpenSSH (`ssh.exe`) for SSH;
- Windows PowerShell for the installer.

The only optional external tool is the Bitwarden CLI.

## Reporting a security issue

Please don't open a public issue for security problems. Use GitHub's **Report a vulnerability** button
on the repository's *Security* tab instead.
