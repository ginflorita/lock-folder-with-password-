# Windows 11 lab only

Use an isolated disposable x64 VM with no real data. The simplest pilot is a single machine with separate server and employee sessions. Avoid a network listener until security review. The package is unsigned and must not be distributed to staff. Verify the [archive digest](../README.md#download-and-verify) before extraction.

## Prerequisites

1. Install the supported .NET 10 ASP.NET Core Runtime x64 on the server and .NET 10 Desktop Runtime x64 on the employee PC. Approve and separately install a compatible signed Dokany 2.x driver from the official project on the client. Verify its signature and the Dokan.NET compatibility matrix. Do not disable Secure Boot or driver signature checking.
2. Prepare a private fixed NTFS directory for the dedicated non-admin server identity. Verify restrictive inherited ACLs on it, its parent and key ring. Keep it outside all shares. See [security operations](security.md). Use the same server account and SQI_HOME for initialization, upgrades, server and recovery. Windows DPAPI is user-scoped.
3. Configure a certificate with a private key accessible to the server account and a trusted chain for localhost. A development certificate is appropriate only in a disposable development VM. A lab using the SDK can provision a local development certificate with the normal .NET dev-certs workflow. Never override certificate errors. For a managed certificate use Kestrel's Certificates/Default configuration via a restricted configuration provider.
4. Run a maintained, updated ClamAV **clamd** on 127.0.0.1 port 3310 with INSTREAM enabled, scan limits above 8 MiB and appropriate archive/encrypted-file blocking policies. Do not expose that port to the LAN. Confirm ownership of the listening service. The protocol is local and unauthenticated. Missing or non-clean replies block uploads.

## Update an existing 1.3.0 lab

Save and close files, disconnect drives and stop the previous server with Ctrl+C. Make an [offline backup](backup-restore.md). Extract 1.4.0 into a new folder. Leave the existing database and keys in their original location. Keep the same SQI_HOME setting, linked Windows identity and trusted certificate. Retain any approved network settings and update the new client's server.txt when needed. Start Server\SQI.FolderSecurity.Server.exe directly. No new enrollment is needed. Refresh the portal and check for **Folder access**. JavaScript is needed for the access editor, help controls and dialogs.

## Link the local Windows owner

Finish prerequisites before starting. The lab assumes one private, interactive Windows account on the server. Protect the application and database from other Windows users. Any user able to operate the owner's unlocked Windows session can administer SQI. Do not deploy this build on a live file server.

1. Close files, unmount drives and stop previous server or enrollment windows with Ctrl+C. Make an [offline backup](backup-restore.md) of any existing database and key ring. Download and extract 1.4.0 in a fresh directory.
2. Keep the same Windows identity, certificate and SQI_HOME setting. The default location is %LOCALAPPDATA%\SQI-Development. For the default LabAdmin setup double-click **Set up LabAdmin.cmd** at the package root, verify the account and path, then press **Y**. This runs init and starts the server. Leave it open.
3. Alternatively, run the following manual commands in a regular PowerShell window at the package root. For an existing administrator named differently, substitute that account's SQI name. This path also supports custom SQI_HOME settings. Preserve your existing setting before each command.

~~~powershell
.\Server\SQI.FolderSecurity.Server.exe init LabAdmin
.\Server\SQI.FolderSecurity.Server.exe
~~~

On an empty or partially initialized lab database, setup creates a passwordless owner. On an existing database, it links the named active administrator, removes that account's old SQI password and clears the previous SQI authenticator records. Employee and auditor passphrases remain. Repeating init with the same linked name and Windows account is safe. A different owner, employee, suspended administrator or unknown name on an existing installation is rejected. Do not overwrite files or delete a database to resolve a sign-in failure.

Open https://localhost:5443 in Edge on the server and select **Open administration with Windows**. A Windows prompt depends on browser and domain policy. Never enter Windows credentials into the SQI employee form. Cancel unexpected prompts. Check local certificate trust and the configured browser policy with IT if sign-in fails. Do not bypass a warning or weaken Windows authentication policies. Sign out and use Windows again for high-risk changes after five minutes. Subsequent starts require only the server executable with the original account and settings.

## Provision employees or auditors

Stop the server first. From the package root use the linked owner account. Run only the commands you need.

~~~powershell
.\Server\SQI.FolderSecurity.Server.exe add-user LabEditor Employee
.\Server\SQI.FolderSecurity.Server.exe add-user LabReviewer Auditor
.\Server\SQI.FolderSecurity.Server.exe recover LabEditor
~~~

Each command prompts twice for a unique passphrase of at least 15 characters. Confirm the person's identity before recovery. The recover command works only for employee and auditor passwords. Owner access depends on Windows, including its recovery procedures. Restart the server after account changes.

In Administration create a password-protected folder with a unique passphrase and assign LabEditor List, Export, Write and Delete for the edit-and-replace test. Restore is separate. Grant access on all required parents. Administrator access alone does not reveal file contents.

## Employee window

On the same machine use the default https://localhost:5443 in Employee\server.txt. For a different machine, follow [network setup](network.md). Keep the application directory and configuration under IT control. Verify the displayed address. From a standard desktop, double-click **Employee\SQI.FolderSecurity.Employee.exe**. No employee console or authenticator is needed. Use LabEditor and its account passphrase. Select **Unlock** and supply the separate LabFiles passphrase. File Explorer should open the new drive automatically. For a nested folder, unlock each parent first. **Refresh** updates available folders. Remount a drive to obtain a fresh file listing.

Keep the window open. Save small test documents and independently verify the resulting version in the portal. If a save fails or a drive disconnects, preserve the editor session and contact IT. Close documents before **Lock all**, **Sign out** or closing the window. A failure to confirm logout requires administrator session revocation. Ordinary unprotected folders remain available after locking when permissions allow. The portal and other app instances have separate sessions.

## Optional console drive

In a separate, non-elevated Windows employee desktop, select an unused drive letter and run the following from the client package.

```powershell
.\Drive\SQI.FolderSecurity.Drive.exe https://localhost:5443 X
```

Sign in as LabEditor using only the username and password. The administrator uses the local browser only. Select a locked folder to unlock it, then select the available folder to mount. In File Explorer open the new X drive. Keep the console open. Use short synthetic edits and confirm versions in the portal. Close all files before pressing Q. The portal and drive have separate sessions. Use administrator End sessions to revoke both.

## Packaging and service target

The ZIP contains framework-dependent applications. The experimental WiX 5 packaging recipe and a signed MSI are outside this distribution. It does not install a driver, configure ACLs, register services or migrate data. Review licenses, separate client/server delivery, sign artifacts, verify upgrade and rollback, and rehearse uninstall in a VM. The server integrates with Windows Service lifetime, but service registration, service-account DPAPI enrollment, certificate provisioning, DNS, firewall rules, approved LAN/Tailscale listeners and service recovery remain site-specific release gates. Do not run as LocalSystem.
