# Validation record

Debian 13 x64, SDK 10.0.405, .NET 10.0.16. Local Release results for the lab revision follow. See the [version inventory](versions.md). The source test projects are separate from the binary distribution.

| Check | Result |
| --- | --- |
| Locked restore with NuGetAuditMode=all | Passed for ten projects |
| Release build | 0 warnings, 0 errors |
| dotnet test -c Release --no-build | 1 unit and 35 integration cases passed, 2 Windows cases skipped, 0 failed |
| Dependency report including transitive packages | No known vulnerable packages reported by the configured NuGet source |
| Interactive console exercise with disposable credentials | Verified administrator bootstrap and recovery, auditor enrollment, and employee setup and recovery without a code |
| Kestrel with disposable certificate and verified local trust | Signed in over HTTPS as a recovered employee with a blank code. Verified anonymous denial through the integration host |
| HTTPS listener on two local interfaces in Linux | Verified localhost, employee sign-in via the approved private source, and rejection before HTTP from an unlisted source. Separate Windows PCs and Tailscale remain untested |
| Drive protocol through the ASP.NET test server | Employee sign-in without a code, administrator denial without MFA, locked access denial, grant, list, Lock all, re-unlock, read, temporary replacement, revision conflict and revocation passed |
| Version and policy checks | Scanner rejection rollback, uploads, delete, restore, lock, expiry, logout, membership, parent revision, restart isolation and access separation passed |
| Previous 1.0.0 synthetic dry run and offline GnuPG exercise | Manifest matched the fixture. Restored account database and key files matched originals byte for byte |
| Release cross-publish | Windows x64 Server, Employee, Drive and Provisioning compiled. Binaries are unsigned |

Seventeen cases cover network policy and client URL parsing. The integration count also includes eight filename cases and eight role combinations. Tests also cover an existing employee with a stored authenticator, MFA replay and termination of an employee session after promotion. The file workflow uses a test scanner that permits one synthetic payload. The simulated replacement uses HTTP requests, not an installed driver. The backup exercise used a synthetic account database without file editions. Test runner emitted a fallback temporary artifacts directory notice. CI definitions are present but remote CI has not run.

## Required Windows tests before any rollout

Exercise the Employee window, desktop shortcut, address display, password entry, nested folders, read-only access, automatic Explorer launch and free-letter selection. Try multiple mounts, expiry, Lock all, logout, loss of connectivity, blocked saves, window close and a missing driver. Verify cookie isolation across accounts and check that stale mounts disappear. These tests require Windows.

1. In a clean Windows 11 VM record build, licensing, filesystem, driver, scanner, runtime and Office versions. Run the two Windows inventory tests. Verify signed driver provenance, service identity, certificate chain, signing, installer lifecycle, restart and uninstall with preserved restricted data.
2. Run the ZIP's `scripts/Test-ExplorerDrive.ps1` with PowerShell 7 on a new empty lab mount only. Check file versions from an independent session. Remount and confirm byte-for-byte persistence. Perform real Word and Excel open, edit, Save, Save As, lock file, temporary rename, overwrite and multi-writer conflicts. Check user-visible failures, cache cleanup, revision integrity, latency and potential data loss under quota, disconnection, forced unmount and reboot.
3. Test two ordinary PCs including identical SMB credentials. Confirm no access via UNC, parent, alternate share or direct ID before, during and after unlock. Confirm unauthorized writes, moves and deletion are denied. Recheck printer and public folder behavior. Test an unapproved network device and an approved Tailscale device.
4. Confirm actual clamd rejection and outage, invalid TLS, concurrent guessing, CSRF, grant replay, directory manipulation, suspended users, mid-stream revocation and recovery of versioned content. Measure throughput and errors under 15–20 concurrent users. Confirm audit retention, restore on approved hardware and rollback.
5. Resolve all critical/high findings, complete the blueprint acceptance matrix, security assessment and signed pilot approval. No production readiness claim until those checks pass.
