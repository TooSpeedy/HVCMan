# Troubleshooting

[← Back to README](../README.md)

## Diagnostic log

**Tools → Open diagnostic log.** There's one file per day, kept for 14 days. Each run starts with a line
showing the HVCMan, Windows and .NET versions, whether the PC is on a domain, and the Remote Desktop and
OpenSSH versions. Errors include the full technical detail. Passwords and keys are never logged.

To also send errors to **Event Viewer** (*Windows Logs → Application*, source **HVCMan**), use
**Tools → Settings → Data & logs → Add to Event Viewer…**. All-users installs turn this on automatically.

## Common problems

| Symptom | Fix |
|---|---|
| HVCMan doesn't start at all | Install the [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0) |
| *"Windows protected your PC"* | The app isn't code-signed yet. Choose **More info → Run anyway**, or unblock the zip before extracting ([install guide](install.md)) |
| *Access denied* on refresh | Your account needs to be a local Administrator or in **Hyper-V Administrators** on the host. With a workgroup local admin account other than the built-in Administrator, add it to *Hyper-V Administrators* (remote UAC filters local admins). |
| Workgroup host: *not in TrustedHosts* | Elevated PowerShell: `Set-Item WSMan:\localhost\Client\TrustedHosts -Value 'HOSTNAME' -Concatenate -Force` |
| Windows sign-in fails on a domain | Use the host's **full DNS name**, not an IP address or short name. IP addresses force NTLM, which *Protected Users* can't use. |
| *Sign-in rejected · not retrying* | The host refused the password. Edit the host's sign-in, or refresh it yourself. HVCMan won't retry on its own, so it can't lock the account. |
| Console won't connect | Port **2179** must be reachable on the host (the Hyper-V firewall rules open it). For clustered VMs, every node needs it. |
| Enhanced session fails | Use **Console (basic session)** from the right-click menu. Enhanced session needs Remote Desktop services in the guest. |
| Linux VM shows no OS or IP | Install the Hyper-V KVP daemon in the guest: `linux-cloud-tools-virtual` (Ubuntu) or `hyperv-daemons` (RHEL family) |
| RDP / SSH asks *where to connect* | The guest hasn't reported an IP address. Enter one, or set it in **VM settings**. |
| SSH: *OpenSSH client isn't installed* | Settings → System → Optional features → add **OpenSSH Client** |
| Vault: *Bitwarden CLI not found* | `npm install -g @bitwarden/cli`, or put `bw.exe` on `PATH` |
| Vault: certificate errors | Set **Trust certificate** in Vault settings to the server's `.crt`, or your internal CA |
| Shared hosts don't appear | The footer shows a problem if `shared.json`'s permissions aren't admin-only. Re-save from **Tools → Shared setup**, or rerun the installer. |

## Reporting a bug

Open an [issue](../../../issues) with:

- the HVCMan version (**Help → About → Copy details**);
- what you did and what happened;
- the relevant log lines. Remove host names and user names you'd rather not share.
