# Threat model

Protect file bytes, names, versions, identity records, verifier hashes, sessions, audit history and recovery copies. Treat LAN, VPN, browser inputs and shared SMB identities as untrusted. The Windows host, service and recovery administrators form the trusted computing base.

| Attack | Required controls before release |
| --- | --- |
| Employee guesses IDs or reuses a colleague's unlock | Check object and ancestor policy on every operation, bind grants to session, invalidate stale revisions and avoid metadata disclosure |
| Network interception, CSRF or password guessing | Trusted TLS, secure cookies, antiforgery checks, bounded sessions, local Windows owner verification, five-minute freshness checks, throttling and redacted audit events |
| Direct UNC access or path escape | Verify all share aliases and inherited ACLs, use server-generated storage names and reject traversal, streams, links and reparse escapes |
| Malicious upload, concurrent overwrite or interruption | Restrict sizes, quarantine pending scan, stage privately, compare versions, commit atomically and reconcile orphaned data |
| Stolen disk, ransomware or backup exposure | Encrypt host and isolated backups, restrict keys and rehearse consistent restoration of files, SQLite and policies |

A compromised host administrator can bypass app controls. Authorized downloads can be copied. Log exports without file contents or secrets. The lab has no production approval. Review [security operations](security.md) for remaining controls.

## Native boundary

The mounted drive makes decrypted content available to processes in the authorized user's session. Driver and Windows cache behavior, local malware, crash dumps, temporary files, indexing, autosave, displaced application handles, journal recovery and endpoint backups all require additional review. Explicit server revocation cannot retrieve decrypted copies. A signing or driver supply-chain compromise can defeat the client boundary. Review the client and server independently before allowing company data.
