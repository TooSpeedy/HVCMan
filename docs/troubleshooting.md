# Troubleshooting

[← Back to README](../README.md)

## Diagnostic log

**Help → Open diagnostic log.** There's one file per day, kept for 14 days. Each run starts with a line
showing the HVCMan, Windows and .NET versions, whether the PC is on a domain, and the Remote Desktop and
OpenSSH versions. Errors include the full technical detail. Passwords and keys are never logged.

To also send errors to **Event Viewer** (*Windows Logs → Application*, source **HVCMan**), use
**Tools → Settings → Data & logs → Add to Event Viewer…**. The installer turns this on automatically.

## Common problems

| Symptom | Fix |
|---|---|
| HVCMan doesn't start at all | Install the [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0) |
| *"Windows protected your PC"* | The app isn't code-signed yet. Choose **More info → Run anyway** ([install guide](install.md)) |
| *Access denied* on refresh | Your account needs to be a local Administrator or in **Hyper-V Administrators** on the host. With a workgroup local admin account other than the built-in Administrator, add it to *Hyper-V Administrators* (remote UAC filters local admins). |
| Workgroup host: *not in TrustedHosts* | Elevated PowerShell: `Set-Item WSMan:\localhost\Client\TrustedHosts -Value 'HOSTNAME' -Concatenate -Force` |
| *Sign-in rejected · not retrying* | The host refused the password. Edit the host's sign-in, or refresh it yourself. HVCMan won't retry on its own, so it can't lock the account. |
| Console won't connect | Port **2179** must be reachable on the host (the Hyper-V firewall rules open it). |
| Linux VM shows no OS or IP | Install the Hyper-V KVP daemon in the guest: `linux-cloud-tools-virtual` (Ubuntu) or `hyperv-daemons` (RHEL family) |
| RDP / SSH asks *where to connect* | The guest hasn't reported an IP address. Enter one, or set it in **VM settings**. |
| SSH: *OpenSSH client isn't installed* | Settings → System → Optional features → add **OpenSSH Client** |
| Vault: *Bitwarden CLI not found* | `npm install -g @bitwarden/cli`, put `bw.exe` on `PATH`, or choose it in Vault settings → **More options** |
| Vault: certificate errors | In Vault settings → **More options**, set **Certificate to trust** to the server's `.crt` |
| HVCMan uses more resources after opening hundreds of sessions in one day | Windows' own Remote Desktop control keeps a few window handles and threads for each connection until HVCMan closes. Restart HVCMan at the end of a very heavy day. Normal use never comes close to Windows' limits. |

## Reporting a bug

Open an [issue](../../../issues) with:

- the HVCMan version (**Help → About → Copy details**);
- what you did and what happened;
- the relevant log lines. Remove host names and user names you'd rather not share.
