# Employee sign-in on sites without phones

Version 1.1.0 changes account authentication for employees in the portal and drive. Staff can sign in without a personal phone. Folder assignment, independent folder passwords, parent checks and revocation still apply.

| Stored account roles | Sign-in after verifying the password |
| --- | --- |
| Employee alone or with membership groups | No authenticator code |
| Administrator or Auditor, including mixed roles | Current six-digit authenticator code |
| Missing or unexpected account role | No password-only exception |

The server loads roles from Identity. A browser field, client option, or disabled two-factor enrollment cannot give an administrator password-only access. The server records whether a session completed MFA and rechecks the policy on subsequent authentication. A password-only session ends if its account gains a role requiring MFA.

Employee creation and recovery skip authenticator enrollment. The new server ignores a legacy employee's stored authenticator during sign-in. Local recovery replaces that employee's passphrase and clears the old enrollment. Administrator and auditor recovery require enrolling an authenticator again. Keep the terminal private. If an enrollment seed was shared, use supervised recovery to replace it.

## Risk and controls

An employee account password and a folder passphrase are both knowledge factors. They do not provide MFA. Anyone who obtains the employee password can reach assigned identity-only content and can attempt to unlock other assigned folders. Use distinct passwords and restrict group membership. Require folder passwords for sensitive test scenarios. Never share an account between employees.

The application retains request throttling and first checks the employee password and suspension state. Review failed logins, revoke sessions when credentials may have been disclosed, and use the [security checklist](../security.md) before evaluating a pilot.
