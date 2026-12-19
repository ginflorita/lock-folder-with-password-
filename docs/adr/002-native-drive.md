# ADR 002 · Native editing is mandatory

Supersedes ADR 001 as the primary employee workflow. The owner requires editing through Explorer. Existing SMB users may share a Windows identity. Per-user access to ordinary SMB alone cannot also enforce an independent password per folder and login session.

Adopt the blueprint's Option B for lab evaluation. The .NET Windows client uses Dokan.NET 2.3.0.3 with the separately installed, signed Dokany 2.x filesystem driver. This uses the .NET callback interface in place of the blueprint's illustrative WinFsp library. Verify compatible versions, signatures, support lifecycle and redistribution licenses before distribution. No custom driver or change to SMB authentication is involved.

The non-elevated Employee window and optional drive console use named Identity credentials and the [role-specific sign-in policy](003-employee-login.md). Each acquires a distinct server grant for each required ancestor and the selected folder. One flat directory is presented under a free drive letter. Restrict the mount to the current Windows session and check the caller SID on create/open. Any software running as the user can access mounted content. Protect and lock client desktops. Never share a Windows desktop login.

The client reads metadata at mount, buffers open files in memory, and commits at flush or cleanup. Writes always require the observed revision. Renaming a temporary file over a target checks both revisions inside one database transaction, retains target history and soft-deletes the source. A stale version must surface a conflict. The client checks online access during callbacks and polls for revocation. A poll does not refresh the grant. No offline mode is supported.

## Remaining design risks

The directory snapshot can be stale until remount. Concurrent editing is optimistic, with no distributed Office leases. Cross-folder moves, nested mount traversal, custom timestamp/attribute operations and alternate data streams are unsupported. A close-time failure can occur after a program has reported success. Unsaved memory buffers may be lost on crash, disconnection, expiration or forced unmount. OS caches, paging, indexing, Office recovery files and exported copies may outlive access. Measure and address these issues before any real pilot. If the driver or Office workflow fails qualification, stop rollout. The browser alone does not meet the native editing requirement.
