# Bitwarden vault

[← Back to README](../README.md)

Guest logins can come from your self-hosted **Bitwarden** server instead of being stored in HVCMan.

## Requirements

The official **Bitwarden CLI** (`bw`). Either kind works:

- the standalone `bw.exe` from Bitwarden, placed somewhere on `PATH`; or
- `npm install -g @bitwarden/cli` (needs [Node.js](https://nodejs.org)).

HVCMan finds it by itself. To choose one yourself, use **Bitwarden program (bw)** under **More options** in
Vault settings.

HVCMan keeps its **own** CLI profile (`%LocalAppData%\HVCMan\bw`), so your own `bw` sign-in is untouched.

## Set up

1. **Tools → Settings → Credentials → Vault settings…** (or click the padlock at the top of the sidebar).
2. Tick **Use a Bitwarden vault**, choose **Self-hosted** and enter your server's address. It must start with
   `https://`, because your passwords travel to it.
3. Choose **Email and master password**, enter your email, then click **Save & sign in…**

**More options** has a certificate to trust, for servers with a self-signed certificate, and whether to lock the
vault again after every connection.

## Use

In **Tools → Credentials**, click **From vault**, type part of a name, user name or web address, and press
**Enter**. Pick a login, then assign it to VM groups or VMs like any other.

- The vault is **locked** when HVCMan starts. It asks for your master password the first time a connection
  needs it, then stays unlocked.
- The **padlock** shows whether the vault is locked, unlocked or signed out. Click it to lock or unlock;
  right-click it for more.
- It locks when you close HVCMan, lock Windows or sign out. It can also lock when not used for a while
  (**Tools → Settings → Credentials**).
- HVCMan never loads the whole vault. It fetches a login the first time you connect with it, then holds it,
  encrypted, in memory until the vault locks.
- Changed a password in Bitwarden? Click **Tools → Sync vault**.

## Security notes

- Only the vault **item ID** is saved in HVCMan's settings, never the password.
- Your master password goes to `bw` through the child process's environment, never on a
  command line where other processes could read it. The unlock key exists only in memory.
- Searching asks the CLI for matching items only. HVCMan keeps their names, not their passwords.
- HVCMan never retries a rejected master password.
