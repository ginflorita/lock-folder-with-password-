# Migration hold

No automatic source migration, ACL changes, share removal or production cutover is implemented. The direct editing requirement makes actual Windows and Office qualification a prerequisite. There is no fallback to making protected content accessible on ordinary SMB.

## Synthetic discovery

1. On an isolated Windows VM, prepare a dummy source and a separate pre-secured empty private root. Run the ZIP's `scripts/Preflight.ps1` with -PrivateRoot and -SyntheticSource. This reports sensitive ACL and share information. Keep output private. A report is never an approval. Verify hidden and administrative aliases, volume mounts, hard links, alternate streams and effective access manually.
2. Run `Provisioning\SQI.FolderSecurity.Provisioning.exe plan $SyntheticSource` on an offline local synthetic tree. The read-only scan returns relative paths, sizes, hashes and quota hints. It does not freeze files or account for retained versions. Do not use on an untrusted writable tree or on live records. Reject unsupported names, empty-folder loss and collisions before any future import.
3. In the lab create a folder policy without public permissions, assign synthetic users and copy dummy files via the approved upload path. Compare manifest counts and SHA-256 hashes, restore a second copy privately and test Office editing.

## Before considering a real pilot

Require the acceptance checks in the [validation record](test-matrix.md) and sections 12–14 of the ZIP's `docs/blueprint.md`. Obtain the specific OS build, identity model, folder list, paths, ACLs, volume and share inventory, expected file sizes, traffic, user count, retention, downtime and owner approvals. Develop a separately reviewed migration executor with a resumable journal and explicit confirmation. Schedule maintenance, stop writes with authorization, reconcile changes, verify ACLs and secure every original copy and alias before access. A shortcut must contain no credentials.

On failure keep the service closed, preserve evidence and new edits and recover only to verified private storage. Never restore plaintext to a public location by default. Production requires IT signoff and a separate deployment decision.
