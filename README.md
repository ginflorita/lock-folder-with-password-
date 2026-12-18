# SQI Folder Security

SQI Folder Security is a Windows 11 x64 lab prototype for opening protected folders in File Explorer. Employees sign in with a username and passphrase, then unlock an assigned folder with its own passphrase. Administrators and auditors also enter an authenticator code. The client mounts that folder as a drive in the current Windows session. Administrators manage access and review activity in a browser.

**[Download the Windows lab ZIP · 7.1 MiB](https://github.com/ginflorita/lock-folder-with-password-/raw/refs/heads/main/artifacts/SQI-Windows-Lab.zip)** · [Setup guide](docs/deployment.md) · [Versions](docs/versions.md) · [Test results](docs/test-matrix.md)

> [!WARNING]
> **Use dummy files in an isolated VM.** This unsigned build has yet to pass Windows driver and Microsoft Office testing. An editor can report a successful save before the server accepts the new version. Verify each change in the portal before closing the drive.

## Upgrading from 1.0.0

**Version 1.1.0 removes the authenticator requirement for employees.** Close files and unmount drives, stop the old server and make an [offline backup](docs/backup-restore.md). Extract the new ZIP into a fresh folder. Use the updated Server and Drive together, under the same Windows accounts as before. Keep the server’s existing `SQI_HOME` setting or the same default profile. **Skip initialization for an existing installation.** Existing employees can sign in immediately with their passphrases. See the [sign-in policy](docs/adr/003-employee-login.md).

## What the app protects

SQI stores uploaded files and their versions in a private database. It leaves existing Windows network shares and their permissions unchanged. **Creating a folder here does not protect an existing shared folder.** Anyone with access to the original network copy can still open it.

- **Employees** can use a drive letter or the browser to work with assigned files. Unlocking one session leaves other sessions locked, even for the same account.
- **Administrators** can create folders, assign users and groups, rotate passwords, suspend accounts and revoke sessions. They need explicit file permissions to read content.
- **Folder managers** can rotate an assigned folder's password after unlocking it. **Auditors** can review the latest 100 events without automatic file access.
- **Version history** keeps earlier revisions and deleted files. A stale edit returns a conflict. Reload and compare versions before retrying.

## Download and verify

1. [Open the ZIP on GitHub](artifacts/SQI-Windows-Lab.zip) and select **Download raw file**, or use the direct link above. The ZIP contains three programs, documentation and two PowerShell scripts.
2. In PowerShell, from the download directory, check the SHA-256 digest. Stop if it differs from the value below.
3. Select **Extract All** in File Explorer. Keep each executable with its accompanying files. The package has no automatic installer.

```powershell
Get-FileHash .\SQI-Windows-Lab.zip -Algorithm SHA256
```

```text
9274f7e5cd4293d7f16a4ad506aff967a9a8964fd27737dff16812f3b3de27a3
```

The digest identifies this 1.1.0 lab ZIP. It cannot establish publisher identity.

## Versions and requirements

| Component | Version or requirement |
| --- | --- |
| SQI Server, Drive and Provisioning | **1.1.0** in the application manifests. Lab status, unsigned |
| Target | Windows 11 x64, `win-x64`, framework-dependent |
| Runtime | [ASP.NET Core Runtime 10 x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) for the server and .NET Runtime 10 x64 for the client. Use a supported security patch |
| Build and test environment | .NET SDK 10.0.405, runtime 10.0.16, Debian 13 x64 |
| File Explorer integration | DokanNet 2.3.0.3 bundled. Separately install an approved, compatible signed [Dokany 2.x driver](https://github.com/dokan-dev/dokany/releases) |
| Identity and database | ASP.NET Core Identity EF stores and EF Core SQLite 10.0.16 |
| Authentication | Otp.NET 1.4.1, Sodium.Core 1.4.1, libsodium 1.0.22 |
| Upload screening | A current [ClamAV](https://docs.clamav.net/) installation with updated signatures and local `clamd` |
| Optional tools | GnuPG for encrypted snapshots and PowerShell 7 for the drive test |

See the [complete dependency inventory](docs/versions.md) for all packages declared by the three programs. This repository currently distributes the compiled ZIP and documentation. The SDK and build tools are listed for traceability.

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

Run the first two executable commands once. Each account needs a unique passphrase of at least 15 characters. Employee setup ends after the passphrase. Administrators and auditors must also enroll an authenticator. Keep the enrollment seed private and wait for a fresh code before signing in. On subsequent starts, set the same `SQI_HOME` and run the server executable without arguments.

### 3. Give the editor access

Open `https://localhost:5443` in a browser on the VM. Stop if the certificate is untrusted. Expand **Administrator or auditor sign-in**, enter your current code, sign in as **LabAdmin** and open **Administration**.

1. Create an empty password-protected folder named `LabFiles`. Give it a unique passphrase of at least 15 characters.
2. Expand the folder under **Folder policies**. Select **LabEditor** and grant **List**, **Export**, **Write** and **Delete** for the edit-and-replace test. Select **Replace permissions**. **Restore** is a separate permission.
3. For nested folders, grant the necessary access on every parent as well. Sign in again if the five-minute window for policy changes expires.

### 4. Mount the drive and verify a save

In the employee's non-elevated Windows session, open PowerShell in the extracted folder. Substitute a free drive letter for `X` if needed.

```powershell
.\Drive\SQI.FolderSecurity.Drive.exe https://localhost:5443 X
```

Sign in as **LabEditor** with just the username and passphrase. For an administrator or auditor drive session, append `--mfa` after the drive letter and supply the code when prompted. Select **LabFiles** to unlock it, then select it again to mount it. Keep the console open. Create a small text file in `X:\`, save it, then check the new version in the portal using a separate sign-in and unlock. Close all files before pressing **Q** in the drive console. Remount and verify the contents.

## Limits and troubleshooting

| Symptom or limit | What to check |
| --- | --- |
| Login fails immediately after enrollment | Wait for the next authenticator code and check clock synchronization. Each code can be used once |
| Folder missing or locked | Check user or group assignments and unlock each required ancestor in the same session |
| Drive cannot mount | Check the signed driver, trusted certificate, free drive letter, non-elevated session and both List and Export permissions |
| Upload blocked | Check the scanner, filename and size. The server requires a clean scan and limits files to 8 MiB |
| Storage full | The 1 GiB quota includes earlier versions and deleted files. There is no automatic purge |
| Conflict or stale listing | Verify the server version and remount after closing files. Do not overwrite a newer revision |
| Access expires | Folder grants last 15 minutes idle or 60 minutes total. Login sessions last 30 minutes idle or 8 hours total. Server restart ends sessions |

Each drive shows one flat folder. Offline editing, cross-folder moves and simultaneous Office coauthoring are unsupported. Locking cannot recall downloads, cached copies or local recovery files. The app has no automatic migration or production rollout procedure.

## Verification and operations

The recorded Release build had **0 errors and 0 warnings**. **19 tests passed, 2 Windows tests were skipped and 0 failed** on Linux. The integration tests simulated a temporary-file replacement through the server API using a test scanner. Actual Windows mounting, Word and Excel saves, real antivirus behavior, SMB isolation, multi-user load and signed installation remain open checks.

| Guide | Use it for |
| --- | --- |
| [Architecture](docs/architecture.md) and [drive design](docs/adr/002-native-drive.md) | Session isolation, policy inheritance and save behavior |
| [Security operations](docs/security.md) and [threat model](docs/threat-model.md) | Storage permissions, client caches, key handling and audit limitations |
| [Backup and restore](docs/backup-restore.md) | Offline GnuPG snapshots, integrity checks and Windows DPAPI recovery constraints |
| [Migration runbook](docs/migration-runbook.md) | Read-only inventory and checks required before considering a pilot |
| [Validation record](docs/test-matrix.md) | Tests run and remaining Windows acceptance criteria |
