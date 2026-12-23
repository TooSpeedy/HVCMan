# HVCMan — Hyper-V Connection Manager

**One window for the Hyper-V consoles, RDP and SSH sessions on your hosts.**

HVCMan is a lightweight Windows app for IT admins, in the spirit of RDCMan but built for Hyper-V. Point it at a
Hyper-V host and it lists every VM, then opens consoles in tabs. These are the same consoles `vmconnect.exe`
gives you.

Connect it to your own self-hosted **Bitwarden** vault and guest logins come straight from there when you connect.
Passwords never have to be saved on the PC, and the vault locks itself when you're done.

![HVCMan showing a failover cluster, its nodes and VMs](docs/images/cluster.png)

**[⬇ Download the latest release](../../releases/latest)**  ·  [Install guide](docs/install.md)  ·  [Getting started](docs/getting-started.md)

---

## Features

- **All your hosts in one place.** Add a Hyper-V host once and every VM on it is found automatically.
- **Hyper-V console in tabs.** With Ctrl+Alt+Del and other keys, full screen, and consoles you can pop out into
  their own window.
- **Direct RDP and SSH to guests.** RDP for Windows VMs and SSH for Linux, embedded in the same tabs. The guest OS is
  detected automatically.
- **Organise your way.** By host, by Hyper-V VM group, or as a flat A–Z list. Search across everything.
- **Bitwarden vault integration.** Use guest logins from your self-hosted Bitwarden server. Search the vault, pick
  a login once, and HVCMan fetches it when you connect.
  - Only the item ID is stored on the PC; the password stays in the vault.
  - The vault is locked at start-up and unlocked once when first needed. It locks again when you close HVCMan
    or lock Windows, and can lock after every connection.
  - Sign in with your email and master password. Self-signed certificates are supported.
  - [More about the vault](docs/bitwarden.md)
- **Credential profiles.** Named guest logins, such as "Domain admin" or "ubuntu", assigned to a VM group or a
  single VM. Each is either linked to a vault item or saved locally, encrypted with Windows DPAPI for your
  account only.
- **Read-only by design.** HVCMan never starts, stops or changes a VM. It's for access only.
- **Lockout-safe.** A rejected password is never retried automatically.
- **Lightweight.** About a 2 MB download, around 50 MB of memory, and no background refresh unless you turn it on. It uses only parts
  that ship with Windows: the Remote Desktop control, WinRM/CIM and OpenSSH.

| | |
|---|---|
| ![VM groups layout](docs/images/vm-groups.png) | ![A selected VM](docs/images/vm.png) |
| ![Credentials window](docs/images/credentials.png) | ![Built-in user guide](docs/images/user-guide.png) |

## Requirements

| | |
|---|---|
| **Windows** | 64-bit Windows 11 |
| **.NET** | [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0), a free Microsoft download, installed once per PC |
| **Hyper-V hosts** | Windows Server with Hyper-V and WinRM enabled (the default). VM groups need 2016 or later |
| **Your account** | Rights to manage Hyper-V on the hosts: local Administrators or *Hyper-V Administrators* |
| Optional | OpenSSH Client (built into Windows) for SSH; the [Bitwarden CLI](https://bitwarden.com/help/cli/) for vault credentials |

## Quick start

1. Download `HVCMan-x.y.z.msi` from [Releases](../../releases/latest).
2. Run it and follow the steps. It installs for everyone on the PC; Windows asks for admin once.
3. Open **HVCMan** from the Start menu and click **Add** to add a host.

More detail: [install guide](docs/install.md).

## Documentation

| Guide | |
|---|---|
| [Install, upgrade, uninstall](docs/install.md) | Installing, upgrading, where data is kept |
| [Getting started](docs/getting-started.md) | Adding hosts, signing in, consoles, RDP/SSH, organising, shortcuts |
| [Bitwarden vault](docs/bitwarden.md) | Using logins from your self-hosted Bitwarden server |
| [Security and privacy](docs/security.md) | What HVCMan stores, sends and never does |
| [Troubleshooting](docs/troubleshooting.md) | Diagnostic log, common errors and fixes |
| [Changelog](CHANGELOG.md) | What's new in each release |

## Support

Found a bug or have an idea? Open an [issue](../../issues). Please attach the relevant lines from the
diagnostic log (**Help → Open diagnostic log**) and remove any host names you'd rather not share.

## Licence

HVCMan is free to use. The source code isn't published at this time. Provided "as is", without warranty
of any kind.
