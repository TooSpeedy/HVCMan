# Getting started

[← Back to README](../README.md)

## Add a host

Click **Add** at the top of the sidebar (or use the **File** menu), choose **Hyper-V host…** and enter the server's
name.

**Test connection** checks it before you save. HVCMan refreshes once when it starts and whenever you press
**F5**. It doesn't refresh in the background unless you turn that on in **Tools → Settings → General**.

## How HVCMan signs in to hosts

Choose **Use a different account** and enter `HOSTNAME\user`: a local admin or *Hyper-V Administrators* member on
the host.

Tips:

- **Workgroup hosts** must be in this PC's WinRM trusted hosts list. Run this once in an elevated PowerShell:
  `Set-Item WSMan:\localhost\Client\TrustedHosts -Value 'HV01' -Concatenate -Force`
- On a PC that isn't on a domain, HVCMan won't send your Windows sign-in to a remote host. Windows would
  send this PC's account instead, which can lock out a same-named account on the host.
- If a host rejects the password, HVCMan stops trying until you edit the sign-in or refresh again
  yourself, so it can't lock the account out.

## Connect to a VM

The **Console | RDP / SSH** switch at the top of the sidebar picks what double-click (or **Enter**) does:

| | What you get | Needs |
|---|---|---|
| **Console** | The Hyper-V console through the host (port 2179) | Nothing inside the VM; works even with no network in the guest |
| **RDP** | Remote Desktop straight to a Windows guest | Guest networking + a credential profile (or type it at the prompt) |
| **SSH** | SSH straight to a Linux guest, in a tab | Guest networking + sshd + a credential profile |

Right-click any VM → **More ways to connect** for the rest. In a session tab, the **Keys** menu sends Ctrl+Alt+Del,
Ctrl+Shift+Esc, Alt+Tab and so on. **F11** toggles full screen.

**Linux guests** report their OS and IP address to Hyper-V only when the Hyper-V KVP daemon is installed:
`linux-cloud-tools-virtual` on Ubuntu, `hyperv-daemons` on RHEL, Rocky and Alma.

## Organise the tree

Click the layout name above the tree (or **View → Organise by**):

| Layout | Shows |
|---|---|
| Clusters & hosts | Host → VM group → VM (default) |
| VM groups | Hyper-V VM groups merged across all hosts: "all the SQL VMs" |
| Physical hosts | Every Hyper-V server A–Z |
| All VMs (A–Z) | One flat list |

**Running** hides VMs that aren't running. The search box matches name, IP address, OS, group, host and
state. Selecting anything shows **tiles** above the VM list; click a tile with a pencil or key to change that
setting.

## Credentials (guest logins)

**Tools → Credentials** (or the key button) holds named guest logins, called credential profiles, such as
"Domain admin" or "ubuntu". Assign one to a VM group, including *Ungrouped*, or to a single VM, from its **Guest
credentials** tile or its right-click menu. A VM's own profile takes priority over its group's. Passwords are
encrypted for your Windows account. A profile can instead point at a [Bitwarden](bitwarden.md) login.

## Keyboard shortcuts

| Keys | |
|---|---|
| Ctrl+N | Add host |
| F5 / Ctrl+F5 | Refresh selected / refresh all |
| Ctrl+F | Search (Esc clears, ↓ jumps to results) |
| Enter | Connect |
| Ctrl+W, middle-click | Close tab |
| Ctrl+Tab / Ctrl+Shift+Tab | Next / previous tab |
| F11 | Full screen |
| Ctrl+B | Show or hide the sidebar |
| Ctrl+L | Lock / unlock the vault |
| Ctrl+Shift+P | Credentials |
| Ctrl+, | Settings |
| F1 | User guide |
