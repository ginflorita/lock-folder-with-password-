# Offline recovery rehearsal

Use the Provisioning executable in the extracted [lab ZIP](../artifacts/SQI-Windows-Lab.zip). Require a trusted GnuPG executable on PATH and an approved, independently verified encryption recipient with a full 40-character fingerprint. Keep the recovery private key separate and test its availability. Do not send passwords or keys in chat or command arguments.

1. Unmount clients after checking for unsaved edits. Stop the host cleanly. Verify there are no writers, remaining journals or recovery operations. Keep the underlying volume encrypted.
2. Supply approved paths in a restricted console. Choose a fresh output file outside the database directory. Never direct backups to a public share.
3. Restore only a trusted snapshot into a **new** local directory beneath an existing restricted parent. Authenticate the source and independently verify the archive hash or signature. Recipient encryption alone does not identify the sender.

```powershell
.\Provisioning\SQI.FolderSecurity.Provisioning.exe backup $PrivateRoot $NewArchive $VerifiedRecipientFingerprint
.\Provisioning\SQI.FolderSecurity.Provisioning.exe restore $NewArchive $NewPrivateDirectory
```

The backup takes an exclusive instance lease and encrypts the offline database and data-protection XML keys. Restore accepts only those entries and checks SQLite integrity, foreign keys and file version digests before renaming the staging directory. A failure may leave a private staging directory containing plaintext. Restrict and dispose of it under the approved recovery procedure.

Recheck the restored directory's ACLs before startup. Restore TLS material and the DPAPI profile separately. Validate the linked owner SID, Windows authentication, local key ring and employee access. The archive alone is insufficient for cross-machine DPAPI recovery. Reconcile account suspensions, owner bindings, folder policies, edits and logs made after the snapshot. Keep service access restricted until verified. Never switch to a restored database or roll back a live system automatically.

Maintain independent encrypted copies with at least one offline or immutable copy. Obtain approved retention, recovery objectives and scheduled restore tests before use.
