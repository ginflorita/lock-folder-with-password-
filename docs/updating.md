# Update an existing SQI lab in place

For Windows x64, .NET 10, a full extracted lab with Server, Employee, Drive and Provisioning, and a private local folder at **D:\SQI-Windows-Lab**. The release currently available through this updater is 1.3.0 → 1.4.0. A 1.4.0 installation only checks the published update list until a newer compatible patch is released.

## One-time setup

1. Check that D:\SQI-Windows-Lab\Server\SQI.FolderSecurity.Server.exe exists. If you extracted into an extra subfolder, skip the updater until you have the expected layout. Use a private fixed drive and a normal Windows user with write access.
2. [Save Update-SQI.exe](https://github.com/ginflorita/lock-folder-with-password-/raw/refs/heads/main/artifacts/Update-SQI.exe) in the lab folder once. Keep the file for future checks. The updater is a separate console application. It never installs a service or schedules background access.
3. Check the SHA-256 value with the command below. The executable is an unsigned Windows lab build. Respect Windows security warnings and your organization's software policy.

~~~powershell
Get-FileHash -LiteralPath 'D:\SQI-Windows-Lab\Update-SQI.exe' -Algorithm SHA256
~~~

Expected for Update-SQI 1.0.0

~~~text
6dc1b32e4b675083ae7d006ccb64555ec0f9d48c8b61ab0c8abba14fedd737fd
~~~

## Whenever an update is ready

1. Save and close files, disconnect drives, exit Employee and stop the SQI server with Ctrl+C. Keep an [offline backup](backup-restore.md) of your data and keys before applying changes.
2. Double-click **Update-SQI.exe** without elevation. Review the path and versions. Press **Y** to apply the offered patch or **N** to cancel. If several releases are available, repeat until current.
3. After a successful update start **Server\SQI.FolderSecurity.Server.exe** as the same Windows user with the same settings. Refresh https://localhost:5443. An already linked owner can skip setup.

The updater requires GitHub access while checking and downloading changes. It checks a small signed list first and downloads a patch only after confirmation. The 1.3.0 to 1.4.0 patch contains 28 changed files (about 648 KiB). The updater contacts only the project's public update feed on raw.githubusercontent.com and sends no local files or credentials. It never runs the downloaded application. A separate employee PC needs its own update.

## Safety and recovery

The updater verifies an ECDSA signature on the published list with an embedded public key. Each patch is identified by its SHA-256 hash. It only applies files from a built-in list of application and documentation paths. It checks the original contents of files being replaced. It leaves Employee\server.txt, Server\web.config, local data, keys, and unrelated files alone. It does not modify network settings or permissions. Use a folder inaccessible to untrusted users. Never grant wider write permissions to make the updater work.

The updater stores the previous copies of replaced program files under **SQI-Backup-…\previous** inside the lab folder. These are partial application backups. They contain neither the database nor a complete installation. A handled failure during replacement triggers an attempt to restore the originals. A power loss or interruption could leave a mixed version. If rollback is incomplete, keep the server stopped and restore a known good complete application release in a fresh private folder. Keep the same approved configuration and data directory. Do not run setup again to fix a patch error.

If a file is locked, save your work and close all SQI applications. If a check reports a changed local file, keep a copy and review the customization before deciding how to proceed. If the signature or hash fails, leave the existing installation unchanged and contact IT. An unsupported version, new file layout or future signing key change may require a new updater or full package. No remote editing access is enabled.

## Validation

The update engine was tested on Linux with isolated copies of the two published Windows archives. Fourteen checks covered signature failure, corrupt downloads, file locks, path restrictions, local modifications, rollback, backup contents, preservation of custom settings and dummy data, repeat attempts, and matching the new release byte for byte. The Windows x64 console executable was cross-built. A Windows lab test is still needed for process detection, locks, NTFS replacement and rollback. Use dummy files only.
