# Validation record

Debian 13 x64, SDK 10.0.405, .NET 10.0.16. Local Release results for the lab revision follow. See the [version inventory](versions.md). The source test projects are separate from the binary distribution.

| Check | Result |
| --- | --- |
| Locked restore with NuGetAuditMode=all | Passed for ten projects |
| Release build | 0 warnings, 0 errors |
| dotnet test -c Release --no-build | 1 unit and 46 integration cases passed, 2 Windows cases skipped, 0 failed |
| Dependency report including transitive packages | No known vulnerable packages reported by the configured NuGet source |
| Empty and upgraded SQLite databases | Verified passwordless owner creation, removal of previous password and authenticator records, same-owner setup, rejection of account substitution and suspended owner |
| Windows sign-in through the ASP.NET test server | Simulated Windows identities and endpoints. Correct user accepted, incorrect SID, remote request, missing antiforgery token, password-based admin login and remote admin cookie denied |
| Kestrel with temporary certificate and synthetic database on Linux | Verified HTTPS login page without authenticator fields, Windows sign-in endpoint unavailable and anonymous drive denied |
| Drive protocol through the ASP.NET test server | Employee sign-in, locked access denial, grant, list, Lock all, re-unlock, read, temporary replacement, revision conflict and revocation passed |
| Folder access editor | Verified role labels, help for six permissions, saved choices, success feedback, refusal of invalid or stale updates and explicit removal |
| Headless Chromium with synthetic, server-rendered pages and their CSP | Checked sign-in, accounts, empty and saved permission editors across seven viewport widths from 320 to 1366 pixels. Exercised presets, search, reset, settings, removal dialog, keyboard help and Escape. Simulated touch verified tooltip dismissal, checkbox isolation and password protection after canceling a new folder |
| Version and policy checks | Scanner rejection rollback, uploads, delete, restore, lock, expiry, logout, membership, parent revision, restart isolation and access separation passed |
| Previous 1.0.0 synthetic dry run and offline GnuPG exercise | Manifest matched the fixture. Restored account database and key files matched originals byte for byte |
| Release cross-publish | Windows x64 Server, Employee, Drive and Provisioning compiled. Binaries are unsigned |

Tests include local address checks, client URL validation, role combinations and termination of an employee session after promotion. The file workflow uses a test scanner that permits one synthetic payload. The simulated replacement uses HTTP requests, not an installed driver. The backup exercise used a synthetic account database without file editions. Test runner emitted a fallback temporary artifacts directory notice. CI definitions are present but remote CI has not run.

## Required Windows tests before any rollout

Run Set up LabAdmin.cmd under a dedicated, non-elevated Windows identity in a clean VM and on a backed-up lab upgrade. Verify Negotiate in Edge, wrong-account refusal, LAN denial, owner logout, fresh sign-in, employee provisioning, recovery and restart. Verify that a Windows authentication failure leaves the portal locked. The command file and Windows security provider could not run on Linux.

Verify native hover tips, keyboard and screen reader behavior on Windows. Exercise the Employee window, desktop shortcut, address display, password entry, nested folders, read-only access, automatic Explorer launch and free-letter selection. Try multiple mounts, expiry, Lock all, logout, loss of connectivity, blocked saves, window close and a missing driver. Verify cookie isolation across accounts and check that stale mounts disappear. These tests require Windows.

1. In a clean Windows 11 VM record build, licensing, filesystem, driver, scanner, runtime and Office versions. Run the two Windows inventory tests. Verify signed driver provenance, service identity, certificate chain, signing, installer lifecycle, restart and uninstall with preserved restricted data.
2. Run the ZIP's `scripts/Test-ExplorerDrive.ps1` with PowerShell 7 on a new empty lab mount only. Check file versions from an independent session. Remount and confirm byte-for-byte persistence. Perform real Word and Excel open, edit, Save, Save As, lock file, temporary rename, overwrite and multi-writer conflicts. Check user-visible failures, cache cleanup, revision integrity, latency and potential data loss under quota, disconnection, forced unmount and reboot.
3. Test two ordinary PCs including identical SMB credentials. Confirm no access via UNC, parent, alternate share or direct ID before, during and after unlock. Confirm unauthorized writes, moves and deletion are denied. Recheck printer and public folder behavior. Test an unapproved network device and an approved Tailscale device.
4. Confirm actual clamd rejection and outage, invalid TLS, concurrent guessing, CSRF, grant replay, directory manipulation, suspended users, mid-stream revocation and recovery of versioned content. Measure throughput and errors under 15–20 concurrent users. Confirm audit retention, restore on approved hardware and rollback.
5. Resolve all critical/high findings, complete the blueprint acceptance matrix, security assessment and signed pilot approval. No production readiness claim until those checks pass.
