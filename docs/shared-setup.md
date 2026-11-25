# Shared setup for multi-user servers

[← Back to README](../README.md)

On a server several admins sign in to, such as a management server or an RDS host, you can give everyone the
same hosts, clusters and Bitwarden server without each person adding them by hand.

![Shared setup for all users](images/shared-setup.png)

## Set it up

1. Install HVCMan **for all users** (`Install.cmd`, the default).
2. Open HVCMan and add the hosts and clusters as normal.
3. **Tools → Shared setup for all users…**
4. Tick the hosts and clusters everyone should see. Optionally tick **Share the Bitwarden vault server**,
   enter its URL, and add its certificate if it uses a self-signed or internal CA.
5. Click **Save for everyone**. Windows asks for admin rights.

This writes `C:\ProgramData\HVCMan\shared.json`. The certificate is copied there too. The folder is locked so
only Administrators and SYSTEM can change it; everyone else can read it.

## What users get

- The shared hosts and clusters appear on their next start, marked with a **people icon**.
- They **can't rename or remove** shared entries, only choose **how they sign in** to them. On a domain the
  default, *Use my Windows sign-in*, means nothing needs setting.
- They can still add **their own** hosts. Those stay in their own settings.
- If they had already added a shared host themselves, it's merged into the shared one, keeping their sign-in
  and credential profiles.
- The vault server URL and certificate are fixed. Each person's email or API key and master password stay
  their own.

The file contains **no user names, passwords or keys**.

## Tips

- **Use full DNS names** (`hv01.corp.example.com`) rather than IP addresses or short names. Shared setup
  warns you when it spots one. Windows sign-in (Kerberos) needs the full name.
- **More than one server:** copy `shared.json`, plus the certificate if you use one, from the first server
  and install the others with `Install.cmd -SharedConfig C:\path\shared.json`.
- **Changing the list:** run Shared setup again. Users pick up the change the next time they start HVCMan.

## Tamper protection

HVCMan only trusts `shared.json` if nobody except Administrators and SYSTEM can change the file or its folder.
Otherwise any user could point everyone's sign-ins at a machine of their choosing. If the permissions are
wrong, HVCMan ignores the file and shows it as a problem in the footer. Saving from Shared setup again, or
rerunning the installer, fixes the permissions.
