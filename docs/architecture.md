# Architecture

The [native drive](adr/002-native-drive.md) and Razor Pages portal use the same HTTPS process. Each login has an independent cookie and a random 256-bit session identifier. Process-local session records expire after 30 minutes idle or eight hours total. Restart closes all sessions. A filesystem lease prevents two server instances opening the same local root.

- Domain defines filename rules and drive contracts. Application provides the authenticated drive HTTP client. The original phase-one scope comparison is illustrative only. Runtime authorization is in Server/Access.cs.
- Infrastructure provides Identity and EF Core migrations. Named accounts and group roles map to explicit folder assignments with foreign keys. Membership is additive within a folder. Content rights intersect across ancestors, each of which requires List and any configured unlock. Management is local. Administrators have policy authority and can change assignments, with no automatic file access. Auditors can inspect security events.
- Server validates live accounts and security stamps. Password grants are scoped to login, folder and revision. Permissions are recomputed online. Grant inactivity and absolute limits are 15 and 60 minutes. Policy changes clear password grants globally as a conservative default. User suspension, group changes and session revocation terminate the affected user's logins.
- The [Windows owner](adr/003-employee-login.md) signs in locally using Negotiate. The portal handles assignments, groups, suspension, audit, rotation and file operations. User enrollment and recovery require a trusted local console. High-risk actions require a login less than five minutes old. Only administrators can change memberships. Managers with a valid grant can rotate their assigned folder secret.
- Server/Files.cs uses an 8 MiB per-file cap and a 1 GiB aggregate version quota. A private SQLite database stores all versions, including deleted content, as blobs. A single transaction covers metadata, SHA-256 digest, bytes and the success audit event. This deliberately replaces a multi-file staging journal. Uploads are memory-buffered, scanned by local clamd and committed only after a clean result. Downloads verify integrity and recheck permissions between 64 KiB writes. No browser static file root maps to storage.
- Provisioning performs offline planning and encrypted backup/restore. Existing shares remain outside the project. The server is single-host and uses loopback HTTPS by default.

## Portal interaction

Razor renders the access editor with server-provided role labels, direct assignments and the current policy revision. A local script with a per-response content security policy nonce manages dialogs, tooltips and form state. The browser sends explicit permission flags on save. The server checks authorization and freshness, rejects stale submitted policy revisions and requires a separate removal action. The UI never grants access on selection alone. Direct assignment summaries exclude group and parent effects.

## Windows employee application

The WPF client and optional drive console share the Dokan adapter. The GUI creates one cookie container per login and a separate drive client for each mounted folder. Access checks run on drive operations and periodically while mounted. Polling does not extend idle timeouts. Access loss disconnects the affected drive. Lock all clears protected folder grants for this login. Sign-out ends the session and discards local cookies. A separate [network listener](network.md) requires an explicit interface, client list and TLS certificate.

## Limitations

The write gate serializes logins and mutations including scans. A slow scan can temporarily block other changes. There is no automatic purge or account deletion. Quota includes historical versions. Display names use a restricted ASCII subset up to 120 characters, and folder names are globally unique. Monitor free space and backup growth. Simultaneous use by 15–20 clients is unproven. Do not place the database on a mapped drive, synced folder or SMB volume.
