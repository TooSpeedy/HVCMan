# Changelog

## 1.0.0

First public release.

- Hyper-V hosts and failover clusters, with automatic discovery of nodes, VMs and VM groups
- Hyper-V console (basic and enhanced session) in tabs, with a Keys menu and full screen
- Direct RDP (Windows guests) and SSH (Linux guests), embedded in tabs
- Five tree layouts: clusters & hosts, clusters & nodes, VM groups, physical hosts, all VMs
- Bitwarden vault integration: guest logins fetched from your self-hosted Bitwarden server when you connect
- Credential profiles for guest logins, linked to the vault or encrypted locally with Windows DPAPI
- Shared setup: one host list and vault server for everyone on a multi-user server
- PowerShell installer: all users or just me, silent deployment, Settings → Apps uninstall
- Diagnostic log and optional Event Viewer logging
