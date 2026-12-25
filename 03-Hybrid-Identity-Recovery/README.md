# Lab 03 | Hybrid identity troubleshooting and user recovery

**Wily Perez** · Windows Server 2022 · Active Directory Domain Services · Microsoft Entra Connect Sync · PowerShell

I recovered a test user in Microsoft Entra ID by moving the existing Active Directory account into a synchronized organizational unit (OU). I kept the test OU excluded and verified the result in the cloud.

## Incident timeline

| Stage | Observation | Evidence |
| --- | --- | --- |
| Setup | I created Non-Synced-Users alongside Hybrid-Users. Marcos Fernandez was enabled in the new OU. | [Directory tree](evidence/01-ou.png) · [Local query](evidence/02-local.png) |
| Unexpected result | Marcos appeared in Entra with on-premises sync enabled. | [Initial search](evidence/03-sync.png) |
| Diagnosis | Both OUs were selected in the connector. The OU name alone had no effect on synchronization. | [Filter settings](evidence/04-filter.png) |
| Controlled exclusion | After excluding the test OU, I found zero active matches and located Marcos in Deleted users. | [Empty search](evidence/05-missing.png) · [Soft deletion](evidence/06-deleted.png) |
| Recovery | The local account was still enabled. I moved it into Hybrid-Users and requested a delta cycle. | [PowerShell output](evidence/07-move.png) |
| Validation | All users returned one match for Marcos with On-premises sync set to Yes. | [Final search](evidence/08-return.png) |

## How I isolated the cause

The first search contradicted my prediction. I checked the connector before changing the user. The checkboxes explained why the new account synchronized. Excluding the OU then reproduced the missing-user incident. The local query and the cloud deletion record helped distinguish a change in sync scope from deletion in Active Directory.

![Both OUs selected before the exclusion](evidence/04-filter.png)

## Recovery on DC01

These commands record the lab sequence. Before moving an account in another environment, confirm the target OU, its policies and the intended synchronization scope.

```powershell
Get-ADUser -Identity "marcos.fernandez" |
    Format-List Name, Enabled, DistinguishedName

Get-ADUser -Identity "marcos.fernandez" |
    Move-ADObject -TargetPath "OU=Hybrid-Users,DC=ad,DC=wilytech,DC=test"

Get-ADUser -Identity "marcos.fernandez" |
    Format-List Name, Enabled, DistinguishedName

Start-ADSyncSyncCycle -PolicyType Delta
```

![The distinguished name changes while Enabled stays True](evidence/07-move.png)

## Closure

PowerShell confirmed that the sync request was accepted. I used the final directory search to verify that the user was visible again. I did not compare cloud object IDs or capture a second Deleted users search after recovery.

![Marcos Fernandez back in All users with on-premises sync enabled](evidence/08-return.png)

**Prevention:** Check the actual OU selections when creating a new OU. Review the objects that would leave scope before applying a filter change.

[Microsoft Learn — Configure filtering in Microsoft Entra Connect Sync](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-sync-configure-filtering)
