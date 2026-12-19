# Windows 11 lab only

Use an isolated disposable x64 VM with no real data. The simplest pilot is a single machine with separate server and employee sessions. Avoid a network listener until security review. The package is unsigned and must not be distributed to staff. Verify the [archive digest](../README.md#download-and-verify) before extraction.

## Prerequisites

1. Install the supported .NET 10 ASP.NET Core Runtime x64 on the server and .NET 10 Desktop Runtime x64 on the employee PC. Approve and separately install a compatible signed Dokany 2.x driver from the official project on the client. Verify its signature and the Dokan.NET compatibility matrix. Do not disable Secure Boot or driver signature checking.
2. Prepare a private fixed NTFS directory for the dedicated non-admin server identity. Verify restrictive inherited ACLs on it, its parent and key ring. Keep it outside all shares. See [security operations](security.md). Use the same server account and SQI_HOME for initialization, upgrades, server and recovery. Windows DPAPI is user-scoped.
3. Configure a certificate with a private key accessible to the server account and a trusted chain for localhost. A development certificate is appropriate only in a disposable development VM. A lab using the SDK can provision a local development certificate with the normal .NET dev-certs workflow. Never override certificate errors. For a managed certificate use Kestrel's Certificates/Default configuration via a restricted configuration provider.
4. Run a maintained, updated ClamAV **clamd** on 127.0.0.1 port 3310 with INSTREAM enabled, scan limits above 8 MiB and appropriate archive/encrypted-file blocking policies. Do not expose that port to the LAN. Confirm ownership of the listening service. The protocol is local and unauthenticated. Missing or non-clean replies block uploads.

## Upgrade an existing lab

1. Close files and unmount drives. Stop the old server using Ctrl+C and take an [offline backup](backup-restore.md).
2. Extract 1.2.0 into a new folder. Replace both the server and client applications. Keep the same server account and data location. If you previously used the default, leave `SQI_HOME` unset under that Windows account.
3. Skip `init` and skip creating accounts that already exist. To add a new employee, run the `add-user` command below with a unique name while the server is stopped.
4. Start the updated server. A 1.0.0 employee can sign in with their existing passphrase and no code. Administrator and auditor enrollments continue to work. Review the [role rules](adr/003-employee-login.md).
5. If an administrator enrollment key was disclosed, stop the server and run `.\Server\SQI.FolderSecurity.Server.exe recover LabAdmin` under the same server account. Set a new passphrase, enroll the replacement authenticator privately and use a fresh code after restarting.

## Start from the extracted ZIP

In a private interactive PowerShell console under the server identity, from the ZIP root, set SQI_HOME to the absolute path prepared above. Without an override the default is SQI-Development under the user profile's LocalApplicationData. Do not use a redirected profile. Avoid console recording and terminal scrollback capture during enrollment.

```powershell
.\Server\SQI.FolderSecurity.Server.exe init LabAdmin
.\Server\SQI.FolderSecurity.Server.exe add-user LabEditor Employee
.\Server\SQI.FolderSecurity.Server.exe
```

Bootstrap applies migrations and prompts for a new passphrase twice. The initial administrator also receives a private TOTP setup key. Only administrators and auditors enroll an authenticator. Employee creation and recovery use the passphrase alone. Clear the terminal and wait for a fresh code after enrollment. Never email or log the seed. Stop the server cleanly before additional enrollment or supervised `recover NAME`. Recovery resets the password and replaces privileged MFA enrollment or clears legacy employee enrollment. Validate the requester's identity independently.

Open the local HTTPS portal on localhost port 5443. Expand **Administrator or auditor sign-in** and use a fresh code to sign in as LabAdmin. Under Administration create a password-protected folder with a unique passphrase and assign LabEditor List, Export, Write and Delete for editing. Restore is separate. Grant access on every required parent. Use a different password for every folder. The admin session needs fresh MFA within five minutes of changes. No login has implicit content access.

## Employee window

On the same machine use the default https://localhost:5443 in Employee\server.txt. For a different machine, follow [network setup](network.md). Keep the application directory and configuration under IT control. Verify the displayed address. From a standard desktop, double-click **Employee\SQI.FolderSecurity.Employee.exe**. No employee console or authenticator is needed. Use LabEditor and its account passphrase. Select **Unlock** and supply the separate LabFiles passphrase. File Explorer should open the new drive automatically. For a nested folder, unlock each parent first. **Refresh** updates available folders. Remount a drive to obtain a fresh file listing.

Keep the window open. Save small test documents and independently verify the resulting version in the portal. If a save fails or a drive disconnects, preserve the editor session and contact IT. Close documents before **Lock all**, **Sign out** or closing the window. A failure to confirm logout requires administrator session revocation. Ordinary unprotected folders remain available after locking when permissions allow. The portal and other app instances have separate sessions.

## Optional console drive

In a separate, non-elevated Windows employee desktop, select an unused drive letter and run the following from the client package.

```powershell
.\Drive\SQI.FolderSecurity.Drive.exe https://localhost:5443 X
```

Sign in as LabEditor using only the username and password. To mount a drive as an administrator or auditor, append `--mfa` after the drive letter. Select a locked folder to unlock it, then select the available folder to mount. In File Explorer open the new X drive. Keep the console open. Use short synthetic edits and confirm versions in the portal. Close all files before pressing Q. The portal and drive have separate sessions. Use administrator End sessions to revoke both.

## Packaging and service target

The ZIP contains framework-dependent applications. The experimental WiX 5 packaging recipe and a signed MSI are outside this distribution. It does not install a driver, configure ACLs, register services or migrate data. Review licenses, separate client/server delivery, sign artifacts, verify upgrade and rollback, and rehearse uninstall in a VM. The server integrates with Windows Service lifetime, but service registration, service-account DPAPI enrollment, certificate provisioning, DNS, firewall rules, approved LAN/Tailscale listeners and service recovery remain site-specific release gates. Do not run as LocalSystem.
