# Connecting a second lab PC

The default server listens on https://localhost:5443 only. Leave that setting for a single VM. On another PC, localhost means that PC. The employee app needs a trusted address for the machine running SQI.

## Before enabling any network access

Use an isolated lab with dummy accounts and files. Have IT approve the server interface, stable client addresses, DNS, certificate, firewall policy and endpoint controls. Do not expose the service on the public internet. The additional listener serves employee and auditor access. Windows owner sign-in and owner sessions require the local server address https://localhost:5443. IP filtering cannot identify a user and clients behind a shared NAT may appear identical. Avoid proxies and port forwarding. Keep TCP 3310, the database, keys and backups private on the server.

1. Use a private IPv4 server address on the intended adapter. Supply each allowed client source IPv4 address explicitly. Supported ranges are 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 and 100.64.0.0/10. Individual addresses only. No subnet entries or wildcards. For Tailscale, also restrict access in the tailnet policy and verify the observed peer address.
2. Use a dedicated test DNS name resolving to that server address. Provision a trusted internal server TLS certificate with the matching subject, server authentication usage, private key and DNS subject alternative names for the test name and localhost if using both. Both listeners use the same certificate. Give the server identity access to the private key. The example assumes a unique matching certificate in that identity's CurrentUser personal store. Trust the issuing CA on each test machine through the approved IT process. A localhost development certificate alone cannot identify a remote server.
3. Confirm that the network firewall permits only approved clients on TCP 5443. The app makes no firewall changes. Finish [account setup](deployment.md) and stop the old server before changing listeners.

## Start the server

In a new, standard PowerShell window under the same server identity, open the extracted package folder. Retain the original data location, including SQI_HOME if set. Replace every example address and name below with IT-approved values.

~~~powershell
$env:SQI_LAN_IP = '192.168.50.10'
$env:SQI_CLIENT_IPS = '192.168.50.21,192.168.50.22'
$env:Kestrel__Certificates__Default__Subject = 'files.lab.example'
$env:Kestrel__Certificates__Default__Store = 'My'
$env:Kestrel__Certificates__Default__Location = 'CurrentUser'
.\Server\SQI.FolderSecurity.Server.exe
~~~

These settings apply to this shell and its child processes. The app adds one HTTPS listener on the selected address. Invalid or incomplete address lists and absent certificate configuration prevent startup. The socket filter uses the direct peer address before the TLS handshake. Forwarding headers cannot add a client. Certificate trust, hostname matching, network boundaries and device identity still require independent checks.

## Prepare the employee PC

IT should keep the entire Employee directory together, in a location employees can read and execute but cannot modify. Protect the shortcut target and server.txt from substitution. Set Employee\server.txt to one line with the approved URL, for example **https://files.lab.example:5443**. Use plain UTF-8 text without quotes, credentials or extra paths. Restart the app after a configuration change. Check the address displayed in the window before entering any passphrase.

From an approved machine verify the portal opens without certificate warnings and then test the Employee app. An unlisted machine must fail to reach the sign-in page. Test revocation and loss of connectivity with disposable files before proceeding. Check the same access cases after changes to DHCP, VPN, DNS or certificate settings. Never bypass a certificate warning.

To return to local use, close all files and clients, stop the server with Ctrl+C, and close the temporary shell. Start in a clean shell without the optional network and certificate variables, with the original data location and trusted localhost certificate. Restore the local client URL and verify remote connections fail.
