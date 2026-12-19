# Windows lab version inventory

[Back to the README](../README.md) · [Windows ZIP](../artifacts/SQI-Windows-Lab.zip)

**1.4.0 · Current unsigned Windows x64 lab build.** New folder permission editor, account and group views, help for mouse, keyboard and touch, explicit access removal and employee app tooltips. Windows account linking and the database schema remain unchanged from 1.3.0.

**1.3.0 · Previous lab build.** Commit 2ebb8b2 had ZIP SHA-256 1c157ad61f62c2e5f4944f60ee0d225458f0eb548dd0f035ba578639d83eccf8. One Windows owner replaces the previous administrator passphrase and app authenticator. Initial setup binds the owner locally, including upgrades from 1.2.0. Employees and auditors use SQI passwords. Setup updates the account records in the existing schema. Back up before upgrading. See [deployment](deployment.md) and [access rules](adr/003-employee-login.md).

**1.2.0 · Previous lab build.** Commit e73a548 had ZIP SHA-256 b6b9d356ebbf18c2d5f978f3d11a0748b35b58ab56ceedf6b6e5d530d8947469. Adds a WPF employee app with automatic drive selection, File Explorer launch, Lock all and sign-out. Optional network settings restrict a second HTTPS listener to specific client IP addresses. Upgrade the server and clients together. The database schema is unchanged. See [network configuration](network.md) and [Windows validation](test-matrix.md).

**1.1.0 · Previous lab build.** Commit `db0be64` contained ZIP SHA-256 `9274f7e5cd4293d7f16a4ad506aff967a9a8964fd27737dff16812f3b3de27a3`. Employees use their username and passphrase in both clients. Administrator and auditor MFA remains mandatory. Replace both the server and client during upgrade. No database schema change is required. See the [role rules](adr/003-employee-login.md).

**1.0.0 · Previous lab build.** Commit `6b46468` required an authenticator for all roles. The original ZIP had SHA-256 `7845d148be702333aa4f44517a861ce8fdbbffbc8e8c7c93a7a6799f7ea62aec`.

## Separate update tool

[Update-SQI 1.0.0](updating.md) is a standalone, framework-dependent Windows x64 console executable for .NET 10. It is distributed separately from the four application programs. The first compatible patch updates 1.3.0 to 1.4.0. The existing full release ZIPs are unchanged.

## Runtime and build record

- The four `*.runtimeconfig.json` files specify Microsoft.NETCore.App 10.0.0. Employee also requests Microsoft.WindowsDesktop.App 10.0.0. The server requests Microsoft.AspNetCore.App 10.0.0. These are runtime baselines. Install a supported 10.0.x servicing patch.
- The 1.4.0 build used .NET SDK 10.0.405, runtime 10.0.16 and Release configuration. The projects target .NET 10 and the drive and employee clients target .NET 10 for Windows.
- Build and test package pins include EF Core Design and ASP.NET Core MVC Testing 10.0.16, Microsoft.NET.Test.Sdk 17.14.1, xUnit 2.9.3 and xunit.runner.visualstudio 3.1.5.
- The driver, malware engine, signature database, GnuPG and Windows OS build belong to the host. Exact versions were not established for a Windows pilot. Record them separately before testing.

## Application and library versions

Each column reflects the entries in that program's `SQI.FolderSecurity.<program>.deps.json` inside the ZIP. An em dash means that manifest omits the package. The SQLitePCLRaw version identifies the NuGet package. Check the native SQLite engine separately when auditing the deployed host.

| Package | Version | Server | Employee | Drive | Provisioning |
| --- | --- | :---: | :---: | :---: | :---: |
| `SQI.FolderSecurity.Application` | 1.4.0 | Yes | Yes | Yes | Yes |
| `SQI.FolderSecurity.Domain` | 1.4.0 | Yes | Yes | Yes | Yes |
| `SQI.FolderSecurity.Drive` | 1.4.0 | — | — | Yes | — |
| `SQI.FolderSecurity.Employee` | 1.4.0 | — | Yes | — | — |
| `SQI.FolderSecurity.Infrastructure` | 1.4.0 | Yes | — | — | Yes |
| `SQI.FolderSecurity.Provisioning` | 1.4.0 | — | — | — | Yes |
| `SQI.FolderSecurity.Server` | 1.4.0 | Yes | — | — | — |
| `DokanNet` | 2.3.0.3 | — | Yes | Yes | — |
| `libsodium` | 1.0.22 | Yes | — | — | — |
| `LTRData.Extensions.Native` | 1.0.19 | — | Yes | Yes | — |
| `LTRData.Extensions` | 1.0.19 | — | Yes | Yes | — |
| `Microsoft.AspNetCore.Authentication.Negotiate` | 10.0.16 | Yes | — | — | — |
| `Microsoft.AspNetCore.Cryptography.Internal` | 10.0.16 | — | — | — | Yes |
| `Microsoft.AspNetCore.Cryptography.KeyDerivation` | 10.0.16 | — | — | — | Yes |
| `Microsoft.AspNetCore.Identity.EntityFrameworkCore` | 10.0.16 | Yes | — | — | Yes |
| `Microsoft.Bcl.AsyncInterfaces` | 9.0.10 | — | Yes | Yes | — |
| `Microsoft.Data.Sqlite.Core` | 10.0.16 | Yes | — | — | Yes |
| `Microsoft.EntityFrameworkCore.Abstractions` | 10.0.16 | Yes | — | — | Yes |
| `Microsoft.EntityFrameworkCore.Relational` | 10.0.16 | Yes | — | — | Yes |
| `Microsoft.EntityFrameworkCore.Sqlite.Core` | 10.0.16 | Yes | — | — | Yes |
| `Microsoft.EntityFrameworkCore.Sqlite` | 10.0.16 | Yes | — | — | Yes |
| `Microsoft.EntityFrameworkCore` | 10.0.16 | Yes | — | — | Yes |
| `Microsoft.Extensions.Caching.Abstractions` | 10.0.16 | — | — | — | Yes |
| `Microsoft.Extensions.Caching.Memory` | 10.0.16 | — | — | — | Yes |
| `Microsoft.Extensions.Configuration.Abstractions` | 10.0.16 | — | — | — | Yes |
| `Microsoft.Extensions.Configuration.Binder` | 10.0.16 | — | — | — | Yes |
| `Microsoft.Extensions.Configuration` | 10.0.16 | — | — | — | Yes |
| `Microsoft.Extensions.DependencyInjection.Abstractions` | 10.0.16 | — | — | — | Yes |
| `Microsoft.Extensions.DependencyInjection` | 10.0.16 | — | — | — | Yes |
| `Microsoft.Extensions.DependencyModel` | 10.0.16 | Yes | — | — | Yes |
| `Microsoft.Extensions.Diagnostics.Abstractions` | 10.0.16 | — | — | — | Yes |
| `Microsoft.Extensions.Diagnostics` | 10.0.16 | — | — | — | Yes |
| `Microsoft.Extensions.Hosting.WindowsServices` | 10.0.16 | Yes | — | — | — |
| `Microsoft.Extensions.Identity.Core` | 10.0.16 | — | — | — | Yes |
| `Microsoft.Extensions.Identity.Stores` | 10.0.16 | — | — | — | Yes |
| `Microsoft.Extensions.Logging.Abstractions` | 10.0.16 | — | — | — | Yes |
| `Microsoft.Extensions.Logging` | 10.0.16 | — | — | — | Yes |
| `Microsoft.Extensions.Options.ConfigurationExtensions` | 10.0.16 | — | — | — | Yes |
| `Microsoft.Extensions.Options` | 10.0.16 | — | — | — | Yes |
| `Microsoft.Extensions.Primitives` | 10.0.16 | — | — | — | Yes |
| `Sodium.Core` | 1.4.1 | Yes | — | — | — |
| `SQLitePCLRaw.bundle_e_sqlite3` | 2.1.14 | Yes | — | — | Yes |
| `SQLitePCLRaw.core` | 2.1.14 | Yes | — | — | Yes |
| `SQLitePCLRaw.lib.e_sqlite3` | 2.1.14 | Yes | — | — | Yes |
| `SQLitePCLRaw.provider.e_sqlite3` | 2.1.14 | Yes | — | — | Yes |
| `System.DirectoryServices.Protocols` | 10.0.16 | Yes | — | — | — |
| `System.ServiceProcess.ServiceController` | 10.0.16 | Yes | — | — | — |
