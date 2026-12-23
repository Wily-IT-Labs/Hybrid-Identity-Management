# Lab 01 — Hybrid user lifecycle

[Portfolio overview](../README.md) · [Offboarding checklist](verification.md)

I used a Windows Server 2022 domain controller in VMware and a separate Windows 11 workstation to test how changes in Active Directory reach Microsoft Entra ID. The screenshots below are excerpts from the lab. I cropped out tenant sign-in addresses and directory identifiers.

## 1. Provision a test identity

I created Daniel Ramirez in the Hybrid-Users OU on DC01. I selected Password Hash Synchronization and scoped the connector to this OU to keep other departments outside the pilot.

![Password Hash Synchronization selection](evidence/01-phs.png)
![Only Hybrid-Users selected](evidence/02-ou.png)
![Setup succeeded and initial synchronization started](evidence/03-installed.png)

## 2. Verify access and handle a password reset

I registered Microsoft Authenticator and opened My Account as Daniel.

![Authenticator enrollment confirmation](evidence/04-mfa.png)
![Signed-in profile](evidence/05-login.png)

**Simulated ticket 1060** — I reset Daniel’s password in AD and confirmed in a fresh browser session that the new password worked in the cloud. The screenshot records the local reset. The second sign-in was verified manually.

![AD password reset confirmation](evidence/06-reset.png)

## 3. Verify a profile change

I updated the job title, company and department on DC01 and requested a delta cycle.

~~~powershell
Import-Module ADSync
Start-ADSyncSyncCycle -PolicyType Delta
~~~

![Delta cycle request accepted](evidence/07-delta.png)

I checked the destination separately. Entra showed IT Support Specialist, WilyTech and Information Technology. On-premises sync was enabled. This capture predates offboarding.

![Cloud profile and sync status](evidence/08-profile.png)

## 4. Disable access and review the result

**Simulated ticket 1061** — I disabled the test account, checked its local state and requested a second delta cycle.

~~~powershell
Disable-ADAccount -Identity daniel.ramirez
Get-ADUser daniel.ramirez | Select-Object Name, Enabled
Start-ADSyncSyncCycle -PolicyType Delta
~~~

![Enabled is False on DC01](evidence/09-disable.png)

I revoked sign-in sessions in Entra and tested a fresh sign-in.

![Session revocation confirmed](evidence/10-revoke.webp)
![Microsoft reports the account is locked](evidence/11-denied.png)

**Result** — Microsoft denied the sign-in. The message alone does not establish why. The [verification record](verification.md) lists the two cloud checks needed to confirm the cause.
