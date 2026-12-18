# Windows 11 lab only

Use an isolated disposable x64 VM with no real data. The simplest pilot is a single machine with separate server and employee sessions. Avoid a network listener until security review. The package is unsigned and must not be distributed to staff. Verify the [archive digest](../README.md#download-and-verify) before extraction.

## Prerequisites

1. Install the supported .NET 10 ASP.NET Core Runtime x64. Approve and separately install a compatible signed Dokany 2.x driver from the official project on the client. Verify its signature and the Dokan.NET compatibility matrix. Do not disable Secure Boot or driver signature checking.
2. Prepare a private fixed NTFS directory for the dedicated non-admin server identity. Verify restrictive inherited ACLs on it, its parent and key ring. Keep it outside all shares. See [security operations](security.md). Use the same server account and SQI_HOME for initialization, upgrades, server and recovery. Windows DPAPI is user-scoped.
3. Configure a certificate with a private key accessible to the server account and a trusted chain for localhost. A development certificate is appropriate only in a disposable development VM. A lab using the SDK can provision a local development certificate with the normal .NET dev-certs workflow. Never override certificate errors. For a managed certificate use Kestrel's Certificates/Default configuration via a restricted configuration provider.
4. Run a maintained, updated ClamAV **clamd** on 127.0.0.1 port 3310 with INSTREAM enabled, scan limits above 8 MiB and appropriate archive/encrypted-file blocking policies. Do not expose that port to the LAN. Confirm ownership of the listening service. The protocol is local and unauthenticated. Missing or non-clean replies block uploads.

## Start from the extracted ZIP

In a private interactive PowerShell console under the server identity, from the ZIP root, set SQI_HOME to the absolute path prepared above. Without an override the default is SQI-Development under the user profile's LocalApplicationData. Do not use a redirected profile. Avoid console recording and terminal scrollback capture during enrollment.

```powershell
.\Server\SQI.FolderSecurity.Server.exe init LabAdmin
.\Server\SQI.FolderSecurity.Server.exe add-user LabEditor Employee
.\Server\SQI.FolderSecurity.Server.exe
```

Bootstrap applies migrations, prompts for a new passphrase twice and shows a private TOTP seed once. Each user must enroll a separate authenticator and enter a current code. Clear the terminal and wait for a fresh code after enrollment. Never email or log the seed. Stop the server cleanly before additional enrollment or supervised `recover NAME`. Recovery replaces password and authenticator. Validate the requester's identity independently.

Open the local HTTPS portal on localhost port 5443. Sign in as LabAdmin. Under Administration create a password-protected folder with a unique passphrase and assign LabEditor List, Export, Write and Delete for editing. Restore is separate. Grant access on every required parent. Use a different password for every folder. The admin session needs fresh MFA within five minutes of changes. No login has implicit content access.

In a separate, non-elevated Windows employee desktop, select an unused drive letter and run the following from the client package.

```powershell
.\Drive\SQI.FolderSecurity.Drive.exe https://localhost:5443 X
```

Sign in as LabEditor. Select a locked folder to unlock it, then select the available folder to mount. In File Explorer open the new X drive. Keep the console open. Use short synthetic edits and confirm versions in the portal. Close all files before pressing Q. The portal and drive have separate sessions. Use administrator End sessions to revoke both.

## Packaging and service target

The ZIP contains framework-dependent applications. The experimental WiX 5 packaging recipe and a signed MSI are outside this distribution. It does not install a driver, configure ACLs, register services or migrate data. Review licenses, separate client/server delivery, sign artifacts, verify upgrade and rollback, and rehearse uninstall in a VM. The server integrates with Windows Service lifetime, but service registration, service-account DPAPI enrollment, certificate provisioning, DNS, firewall rules, approved LAN/Tailscale listeners and service recovery remain site-specific release gates. Do not run as LocalSystem.
