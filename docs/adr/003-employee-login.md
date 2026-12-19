# Windows owner and employee sign-in in 1.3.0

The owner requested phone-free administration without a separate SQI super-administrator password. SQI uses Windows Integrated Authentication for one administrator, replacing the earlier app-based authenticator requirement. Employees and auditors still need named SQI accounts. This reduces protection against stolen auditor passwords and makes the Windows owner session security-critical.

| Role | Sign-in | Access boundary |
| --- | --- | --- |
| Administrator | Open administration with Windows | Linked Windows identity on the host at https://localhost:5443 |
| Employee | SQI username and passphrase | Explicit folder assignments and any separate folder passphrase |
| Auditor | SQI username and passphrase | Audit view plus any explicitly assigned folder rights |
| Unrecognized, missing or multiple account roles | Denied | Membership groups do not grant a login role |

## Trust boundary

Run setup from a restricted, local Windows profile. An administrator who controls the database or host is already trusted. The first offline setup binds the Windows security identifier to a passwordless Identity account through an external login record. It never uses a browser-supplied account name to select the administrator. Protect the directory before the first link. The upgrade clears legacy authenticator fields in the live account table. Earlier backups and SQLite journals may retain old data. Upgrade only after assessing the [backup requirements](../backup-restore.md).

A local HTTPS form posts an antiforgery token. Windows Negotiate must verify the linked Windows identity, which must also match the account running the server. The connection must have both a loopback peer and local interface, and the host must be localhost on port 5443. The LAN interface cannot initiate Windows sign-in or accept an administrator cookie. Forwarded client address headers confer no access. Do not proxy the local endpoint. Protect all other localhost applications on the server. Cookies are scoped to a host and may be sent to other ports.

The Windows user needs an active linked administrator account. Password-based sign-in cannot grant administration. Role changes end mismatched sessions. Changing sensitive settings requires a sign-in within five minutes. A signed-in administrator must still receive file permissions and unlock protected folders to read documents. Lock the Windows desktop when unattended and protect the Windows account with organizational controls.

## Limits

One owner per database. Additional legacy administrators cannot sign in as administrators. Existing employees and auditors retain their passwords. Review legacy auditor passwords and rotate them before use. Owner reassignment and cross-machine recovery require a separate reviewed process. Do not upgrade if you require several administrators, unattended service identities distinct from the operator, or remote administration. Browser prompts and Windows security policy can prevent automatic sign-in. Validate on an isolated Windows VM.
