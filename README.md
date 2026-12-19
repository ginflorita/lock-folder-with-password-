# SQI Folder Security

SQI Folder Security is a Windows 11 x64 lab prototype for opening protected folders in File Explorer. Employees sign in with a username and passphrase, then unlock an assigned folder with its own passphrase. The administrator uses the Windows account linked locally on the server. SQI has no administrator password or authenticator prompt. Auditors use a username and passphrase. The client mounts that folder as a drive in the current Windows session. Administrators manage access and review activity in a browser.

**[Download the Windows lab ZIP · 7.5 MiB](https://github.com/ginflorita/lock-folder-with-password-/raw/refs/heads/main/artifacts/SQI-Windows-Lab.zip)** · [Setup guide](docs/deployment.md) · [Versions](docs/versions.md) · [Test results](docs/test-matrix.md)

> [!WARNING]
> **Use dummy files in an isolated VM.** This unsigned build has yet to pass Windows driver and Microsoft Office testing. An editor can report a successful save before the server accepts the new version. Verify each change in the portal before closing the drive.

## Already installed at D:\SQI-Windows-Lab?

[Download Update-SQI.exe once](https://github.com/ginflorita/lock-folder-with-password-/raw/refs/heads/main/artifacts/Update-SQI.exe) and follow the [in-place update guide](docs/updating.md). Double-click the updater to check for compatible patches. It offers the changed files for 1.3.0 → 1.4.0 and skips the patch download when current. Save work, stop SQI and back up your data before applying updates. Keep your existing Windows owner and data folder.

## New in 1.4.0

**Already using 1.3.0?** Save and close all documents, disconnect drives, stop the server with Ctrl+C and take an [offline backup](docs/backup-restore.md). Extract this ZIP into a fresh folder. Keep your Windows account, data location, HTTPS settings and approved client address. Start the new **Server\SQI.FolderSecurity.Server.exe** directly. Skip LabAdmin setup for an already linked owner. Open https://localhost:5443 and sign in with Windows. This update requires no database schema changes.

- **Administration → Folder access** lets you search folders, select an account or group, and review its saved permissions. Your own account is marked **Administrator (you)**. The Windows owner still needs explicit file access.
- **Hover, tap or tab to a ? button** for help. Press Escape to dismiss a tooltip. Employee app controls also include hover tips.
- **View only** selects List and Export, including downloads. **Edit files** also selects Write. These presets replace the checkboxes on screen. Review the selections and choose **Save permissions** to apply them. Delete, Restore and Manage must be selected separately.
- **Reset** returns to the saved selection. **Clear** only clears the editor. Removing a direct assignment requires **Remove access** and confirmation. Other permissions from groups can still apply. Saving a folder policy locks all protected folders for everybody. Ask users to save their work first.
- **Accounts & groups** shows roles, memberships and employee setup instructions. Changing group membership signs that account out.

![Example folder access editor with the Export tooltip open](docs/folder-access.png)

## Start the employee app

1. Have IT start the **1.4.0 Server** and assign a test folder. See [first setup](#first-run-on-one-windows-vm) or [a second PC](docs/network.md).
2. Open the extracted **Employee** folder and double-click **SQI.FolderSecurity.Employee.exe** as a standard Windows user. Check the server address shown at the top.
3. Sign in with your employee username and account passphrase. Choose **Unlock** and enter the separate folder passphrase. File Explorer opens automatically if you have drive access. Keep SQI open while you work.
4. Save and verify your changes, close documents, then choose **Lock all** or **Sign out**. These controls affect this app session only.

For a desktop shortcut, right-click the employee executable, choose **Show more options → Send to → Desktop (create shortcut)**. Leave the program files together.

## Set up LabAdmin or upgrade from 1.2.0 and earlier

1. Close any old enrollment prompt with **Ctrl+C**. Stop the old lab server and make an [offline backup](docs/backup-restore.md) before upgrading. Extract 1.4.0 to a new directory. Use the same private Windows identity and data directory. See [Windows prerequisites](docs/deployment.md).
2. For the default lab setup, double-click **Set up LabAdmin.cmd** on the server. Check the displayed account and folder. Press **Y** only if they are correct. Setup links LabAdmin and starts the server. Leave the window open.
3. From that Windows account open **https://localhost:5443** on the server and select **Open administration with Windows**. Use the regular username fields only for employees and auditors. Windows or the browser may request Windows credentials.
4. For later starts use **Server\SQI.FolderSecurity.Server.exe** with the same Windows account, data location and certificate. Use the [manual commands](docs/deployment.md) for a custom owner name or data location.

The first link retires the selected administrator's old SQI password and clears legacy SQI authenticator records. This change affects the account database. Preserve the pre-upgrade backup for rollback. Only one Windows owner is supported. Review the [role rules](docs/adr/003-employee-login.md) before upgrading. Never share that Windows account with employees.

## What the app protects

SQI stores uploaded files and their versions in a private database. It leaves existing Windows network shares and their permissions unchanged. **Creating a folder here does not protect an existing shared folder.** Anyone with access to the original network copy can still open it.

- **Employees** can use a drive letter or the browser to work with assigned files. Unlocking one session leaves other sessions locked, even for the same account.
- **Administrators** can create folders, assign users and groups, rotate passwords, suspend accounts and revoke sessions. They need explicit file permissions to read content.
- **Folder managers** can rotate an assigned folder's password after unlocking it. **Auditors** can review the latest 100 events without automatic file access.
- **Version history** keeps earlier revisions and deleted files. A stale edit returns a conflict. Reload and compare versions before retrying.

## Download and verify

1. [Open the ZIP on GitHub](artifacts/SQI-Windows-Lab.zip) and select **Download raw file**, or use the direct link above. The ZIP contains four programs, documentation, a Windows setup command file and two PowerShell scripts.
2. In PowerShell, from the download directory, check the SHA-256 digest. Stop if it differs from the value below.
3. Select **Extract All** in File Explorer. Keep each executable with its accompanying files. The package has no automatic installer.

```powershell
Get-FileHash .\SQI-Windows-Lab.zip -Algorithm SHA256
```

```text
f4c60142893bc786c38d79a1e96985df09bf4c3db42bc6b7a4a1bc751e71949d
```

The digest identifies this 1.4.0 lab ZIP. It cannot establish publisher identity.

## Versions and requirements

| Component | Version or requirement |
| --- | --- |
| SQI Server, Employee, Drive and Provisioning | **1.4.0** in the application manifests. Lab status, unsigned |
| Target | Windows 11 x64, `win-x64`, framework-dependent |
| Runtime | [ASP.NET Core Runtime 10 x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) for the server and .NET **Desktop Runtime 10 x64** for Employee. Use a supported security patch |
| Build and test environment | .NET SDK 10.0.405, runtime 10.0.16, Debian 13 x64 |
| File Explorer integration | DokanNet 2.3.0.3 bundled. Separately install an approved, compatible signed [Dokany 2.x driver](https://github.com/dokan-dev/dokany/releases) |
| Identity and database | ASP.NET Core Identity EF stores and EF Core SQLite 10.0.16 |
| Authentication | ASP.NET Core Negotiate 10.0.16, Sodium.Core 1.4.1, libsodium 1.0.22 |
| Upload screening | A current [ClamAV](https://docs.clamav.net/) installation with updated signatures and local `clamd` |
| Optional tools | GnuPG for encrypted snapshots and PowerShell 7 for the drive test |

See the [complete dependency inventory](docs/versions.md) for all packages declared by the four programs. This repository currently distributes the compiled ZIP and documentation. The SDK and build tools are listed for traceability.

## First run on one Windows VM

### 1. Prepare the machine

Follow the [Windows setup guide](docs/deployment.md) before running the programs. Use separate standard Windows accounts for the server and employee. Prepare a restricted, local NTFS directory outside all shares. Configure a trusted HTTPS certificate for `localhost` under the server account. Configure ClamAV for INSTREAM on `127.0.0.1:3310` with scan limits above 8 MiB. Keep both services local.

### 2. Enroll the accounts and start the server

Open a private PowerShell console in the extracted folder as the server account. Use the same data directory and Windows identity on every startup. The example prompts for the absolute path of the directory you secured in step 1.

```powershell
$env:SQI_HOME = Read-Host 'Private NTFS directory'
.\Server\SQI.FolderSecurity.Server.exe init LabAdmin
.\Server\SQI.FolderSecurity.Server.exe add-user LabEditor Employee
.\Server\SQI.FolderSecurity.Server.exe
```

These are the manual equivalents of setup plus creation of a test employee. Run init once when setting up or upgrading. Only add a new employee if the name is unused. The employee needs a unique passphrase of at least 15 characters. Stop the server before provisioning accounts.

### 3. Give the editor access

Open https://localhost:5443 on the server. Stop if the certificate is untrusted. Select **Open administration with Windows**.

1. Select **New folder** and create an empty password-protected folder named `LabFiles`. Give it a unique passphrase of at least 15 characters.
2. In **Folder access**, choose **LabFiles**. Select **LabEditor** and grant **List**, **Export**, **Write** and **Delete** for the edit-and-replace test. Select **Save permissions**. **Restore** is a separate permission.
3. For nested folders, grant the necessary access on every parent as well. Sign in again if the five-minute window for policy changes expires.

### 4. Mount the drive and verify a save

In a separate, non-elevated Windows desktop session, follow [the employee steps](#start-the-employee-app) as **LabEditor**. Choose **LabFiles**. The app picks a free drive letter starting with X. A folder with List permission alone can reveal permitted children after unlocking. Drive access also requires Export.

Create a small text file on the drive. Save and verify the latest version in the portal with a separate sign-in and unlock. Close the file, lock the drive and reopen it to check persistence. The [setup guide](docs/deployment.md) also covers the optional console drive client.

## Limits and troubleshooting

| Symptom or limit | What to check |
| --- | --- |
| Admin sign-in unavailable | Use the linked Windows account on the server, HTTPS localhost port 5443 and a browser that supports Windows Integrated Authentication |
| Folder missing or locked | Check user or group assignments and unlock each required ancestor in the same session |
| Drive cannot mount | Check the signed driver, trusted certificate, free drive letter, non-elevated session and both List and Export permissions |
| Upload blocked | Check the scanner, filename and size. The server requires a clean scan and limits files to 8 MiB |
| Storage full | The 1 GiB quota includes earlier versions and deleted files. There is no automatic purge |
| Conflict or stale listing | Verify the server version and remount after closing files. Do not overwrite a newer revision |
| Access expires | Folder grants last 15 minutes idle or 60 minutes total. Login sessions last 30 minutes idle or 8 hours total. Server restart ends sessions |

Each drive shows one flat folder. Offline editing, cross-folder moves and simultaneous Office coauthoring are unsupported. Locking cannot recall downloads, cached copies or local recovery files. The app has no automatic migration or production rollout procedure.

## Verification and operations

The recorded Release build had **0 errors and 0 warnings**. **47 tests passed, 2 Windows tests were skipped and 0 failed** on Linux. The integration tests simulated a temporary-file replacement through the server API using a test scanner. Windows sign-in used a test identity. Real Windows Integrated Authentication, the setup command file, desktop UI, actual Windows mounting, Word and Excel saves, real antivirus behavior, SMB isolation, multi-user load and signed installation remain open checks.

| Guide | Use it for |
| --- | --- |
| [Second PC setup](docs/network.md) | Private listener, trusted certificate and server.txt configuration |
| [Architecture](docs/architecture.md) and [drive design](docs/adr/002-native-drive.md) | Session isolation, policy inheritance and save behavior |
| [Security operations](docs/security.md) and [threat model](docs/threat-model.md) | Storage permissions, client caches, key handling and audit limitations |
| [Backup and restore](docs/backup-restore.md) | Offline GnuPG snapshots, integrity checks and Windows DPAPI recovery constraints |
| [Migration runbook](docs/migration-runbook.md) | Read-only inventory and checks required before considering a pilot |
| [Validation record](docs/test-matrix.md) | Tests run and remaining Windows acceptance criteria |
