# Bitwarden vault

[← Back to README](../README.md)

Credential profiles can take their user name and password from a **self-hosted Bitwarden** server
(Bitwarden *lite* or a standard on-premises install) instead of storing them in HVCMan.

## Requirements

The official **Bitwarden CLI** (`bw`), either:

- `npm install -g @bitwarden/cli` (needs [Node.js](https://nodejs.org)), or
- the standalone `bw.exe` from Bitwarden, placed somewhere on `PATH`. On a shared server, put it in a
  machine-wide folder and everyone can use it.

HVCMan keeps its **own** CLI profile (`%LocalAppData%\HVCMan\bw`), so your own `bw` sign-in is untouched.

## Set up

1. **Vault → Vault settings…** (or click the padlock pill at the top of the sidebar).
2. Tick **Use a Bitwarden vault** and enter the server URL. If an administrator has used
   [shared setup](shared-setup.md), the URL is already filled in and locked.
3. If the server uses a self-signed or internal-CA certificate, choose it under **Trust certificate**
   (`.crt` / `.pem`).
4. Choose **Email + master password**, or **API key** (common for business accounts), then **Save & sign in…**

## Use

In **Tools → Credential profiles**, click **From vault** and pick a login item. Personal, organisation and
collection items all work. Assign the profile to VM groups or VMs like any other profile.

- The vault is **locked** when HVCMan starts. It asks for your master password the first time a connection
  needs it, then stays unlocked.
- The **padlock pill** shows Locked / **Unlocked** / Signed out. Click it to lock or unlock; right-click it to sync.
- It locks automatically when you close HVCMan, lock Windows or sign out. **Strict mode**, in Vault settings,
  locks it again after every connection.
- After unlocking, HVCMan reads the items your profiles use in one go and holds them, encrypted, in memory
  until the vault locks. Connections then don't wait on the CLI. Use **Sync** after changing a password in
  the vault.

## Security notes

- Only the vault **item ID** is saved in HVCMan's settings, never the password.
- Your master password and API secret go to `bw` through the child process's environment, never on a
  command line where other processes could read them. The unlock key exists only in memory.
- HVCMan never retries a rejected master password.
