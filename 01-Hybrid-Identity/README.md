# Hybrid identity and user lifecycle management

**Wily Perez • Windows Server 2022 home lab • Microsoft Entra Connect Sync**

I provisioned one test user from Active Directory, validated a password reset in the cloud, and tested access removal. The final sign-in failed. The exact rejection reason remains open pending a sign-in log review.

## Design

I configured Connect Sync on DC01 in a VMware lab. I scoped synchronization to the Hybrid-Users organizational unit, used the tenant suffix for the user's sign-in name, and kept password writeback off. Connect selected ms-DS-ConsistencyGuid as the source anchor.

## Results

| Test | Evidence and outcome |
|---|---|
| Onboarding | The test account appeared in Entra with On-premises sync enabled set to Yes. I registered Microsoft Authenticator and signed in to My Account. |
| Password reset · simulated ticket 1060 | I reset the password in Active Directory and signed in to My Account with the new password. |
| Profile update | After a delta cycle, Entra displayed IT Support Specialist, Information Technology and WilyTech. |
| Offboarding · simulated ticket 1061 | PowerShell returned Enabled = False in AD. Entra confirmed session revocation. A fresh cloud sign-in showed “Your account has been locked.” |

## How I verified changes

A successful delta request confirms the scheduler accepted the request. I checked the resulting user properties in Entra separately. Password hash synchronization runs on its own schedule.

~~~powershell
Import-Module ADSync
Start-ADSyncSyncCycle -PolicyType Delta
~~~

For the offboarding exercise I disabled the lab account in AD, checked its state and requested another delta cycle. The following example uses a placeholder for the lab username.

~~~powershell
$labUser = '<test-sAMAccountName>'
Disable-ADAccount -Identity $labUser
Get-ADUser -Identity $labUser | Select-Object Name, Enabled
Start-ADSyncSyncCycle -PolicyType Delta
~~~

[Review the ticket evidence and remaining checks](verification.md)
