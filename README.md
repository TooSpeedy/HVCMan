# HVCMan — Hyper-V Connection Manager

**One window for every Hyper-V console, RDP and SSH session across your hosts and failover clusters.**

HVCMan is a lightweight Windows app for IT admins, in the spirit of RDCMan but built for Hyper-V. Point it at a
host or a cluster and it discovers every VM, then opens consoles in tabs. These are the same consoles
`vmconnect.exe` gives you, without hunting for which node a VM is on.

Connect it to your own **Bitwarden** vault and guest logins come straight from there when you connect.
Passwords never have to be saved on the PC, and the vault locks itself when you're done.

![HVCMan showing a failover cluster, its nodes and VMs](docs/images/cluster.png)

**[⬇ Download the latest release](../../releases/latest)**  ·  [Install guide](docs/install.md)  ·  [Getting started](docs/getting-started.md)

---

## Features

- **Hosts and failover clusters.** Add a cluster once and every node and VM is found automatically. Live-migrated
  VMs still connect, because the owner node is looked up at connect time.
- **Hyper-V console in tabs.** Basic or enhanced session, with Ctrl+Alt+Del and other keys, full screen, and
  several consoles open side by side.
- **Direct RDP and SSH to guests.** RDP for Windows VMs and SSH for Linux, embedded in the same tabs. The guest OS is
  detected automatically.
- **Organise your way.** By cluster and host, cluster nodes, Hyper-V VM groups, physical hosts, or a flat A–Z list.
  Search across everything.
- **Bitwarden vault integration.** Use your self-hosted Bitwarden server (lite or on-premises) as the source of
  guest credentials. Pick a vault item once and HVCMan fetches it when you connect. Personal, organisation and
  collection items all work.
  - Only the item ID is stored on the PC; the password stays in the vault.
  - The vault is locked at start-up and unlocked once when first needed. It locks again when you close HVCMan
    or lock Windows; a strict mode locks after every connection.
  - Self-signed and internal-CA servers are supported. Business accounts can sign in with an API key.
  - [More about the vault](docs/bitwarden.md)
- **Credential profiles.** Named guest logins, such as "Domain admin" or "ubuntu", assigned to a VM group or a
  single VM. Each is either linked to a vault item or saved locally, encrypted with Windows DPAPI for your
  account only.
- **Shared setup for multi-user servers.** An administrator publishes the main hosts, clusters and vault server
  once. Everyone who signs in to that PC gets them, and each person still signs in as themselves.
- **Read-only by design.** HVCMan never starts, stops or changes a VM. It's for access only.
- **Lockout-safe.** A rejected password is never retried automatically.
- **Lightweight.** About a 4 MB download, around 50 MB of memory, and no background polling. It uses only parts
  that ship with Windows: the Remote Desktop control, WinRM/CIM and OpenSSH.

| | |
|---|---|
| ![VM groups layout](docs/images/vm-groups.png) | ![Shared setup for all users](docs/images/shared-setup.png) |

## Requirements

| | |
|---|---|
| **Windows** | 64-bit Windows 10 or 11, or Windows Server (tested on Windows 11) |
| **.NET** | [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0), a free Microsoft download, installed once per PC |
| **Hyper-V hosts** | Windows Server / Hyper-V 2016 or later recommended (VM groups need 2016+), with WinRM enabled (the default) |
| **Your account** | Rights to manage Hyper-V on the hosts: local Administrators or *Hyper-V Administrators* |
| Optional | OpenSSH Client (built into Windows) for SSH; the [Bitwarden CLI](https://bitwarden.com/help/cli/) for vault credentials |

## Quick start

1. Download `HVCMan-x.y.z.zip` from [Releases](../../releases/latest).
2. Right-click the zip → **Properties** → tick **Unblock** → **OK**. Then extract it.
3. Run **`Install.cmd`**. It installs for everyone on the PC; Windows asks for admin once. Or run `Install.cmd -CurrentUser` to
   install just for you, with no admin needed.
4. Open **HVCMan** from the Start menu and click **+ Host** or **+ Cluster**.

You can also skip installing and run `HVCMan.exe` straight from the extracted folder.

## Documentation

| Guide | |
|---|---|
| [Install, upgrade, uninstall](docs/install.md) | Per-user or all-users install, silent deployment, where data is kept |
| [Getting started](docs/getting-started.md) | Adding hosts and clusters, signing in, consoles, RDP/SSH, organising, shortcuts |
| [Shared setup for multi-user servers](docs/shared-setup.md) | One host list and vault server for everyone on a PC |
| [Bitwarden vault](docs/bitwarden.md) | Using credentials from a self-hosted Bitwarden server |
| [Security and privacy](docs/security.md) | What HVCMan stores, sends and never does |
| [Troubleshooting](docs/troubleshooting.md) | Diagnostic log, common errors and fixes |
| [Changelog](CHANGELOG.md) | What's new in each release |

## Support

Found a bug or have an idea? Open an [issue](../../issues). Please attach the relevant lines from the
diagnostic log (**Tools → Open diagnostic log**) and remove any host names you'd rather not share.

## Licence

HVCMan is free to use. The source code isn't published at this time. Provided "as is", without warranty
of any kind.
