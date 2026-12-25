# Lab 02 | Hybrid security groups and SharePoint access

**Wily Perez** · Windows Server 2022 · Active Directory · Microsoft Entra Connect Sync · SharePoint Online

I simulated an employee transferring out of HR. I removed Sofia Rodriguez from one on-premises security group and verified that she lost access to the HR folder while her account remained active. The folder permission stayed assigned to the group.

## Access tests

| Stage | What changed | What I observed |
| --- | --- | --- |
| [Baseline](evidence/06-before.png) | Sofia already belonged to the synced group. The group had no folder grant. | SharePoint prompted for access. |
| [Provisioning](evidence/07-grant.png) | I granted the group **Can view** on HR-Confidential. | Sofia [opened the folder](evidence/08-folder.png) and [read a test document](evidence/09-view.png). |
| [Transfer](evidence/10-remove.png) | I removed Sofia from the local group and requested a delta sync. | Entra reported [zero direct members](evidence/11-empty.png). SharePoint [denied access again](evidence/12-after.png). |

## 1. Establish group membership

On DC01 I configured [a global security group](evidence/01-group.png) in the Hybrid-Users OU, added Sofia through Active Directory Users and Computers, and checked membership in Windows PowerShell.

```powershell
Get-ADGroupMember -Identity "GG_HR_SharePoint_Read"
Start-ADSyncSyncCycle -PolicyType Delta
```

The [local check](evidence/02-local.png) returned Sofia. The sync command returned Success, which confirmed that the request was accepted. I verified the result separately in [Entra direct members](evidence/03-members.png) and assigned [Microsoft 365 Business Premium](evidence/04-license.png).

## 2. Test folder access

I reviewed the [existing groups](evidence/05-permissions.png) on HR Department / Documents / HR-Confidential and tested the folder URL before granting access. This separated group membership from the permission that SharePoint evaluates.

![Initial access prompt](evidence/06-before.png)

I granted Can view directly to GG_HR_SharePoint_Read. I used the same folder URL as Sofia and opened a document containing fictional salary data. Word displayed Viewing with editing controls disabled. I did not record a separate failed save attempt.

![Word for the web in Viewing mode](evidence/09-view.png)

## 3. Remove access and verify the result

I confirmed the removal prompt on DC01. The membership query returned no entries. I left the account, license and SharePoint grant in place.

```powershell
Remove-ADGroupMember -Identity "GG_HR_SharePoint_Read" -Members "sofia.rodriguez"
Get-ADGroupMember -Identity "GG_HR_SharePoint_Read"
Start-ADSyncSyncCycle -PolicyType Delta
```

![Entra group overview showing zero direct members](evidence/11-empty.png)

I checked the folder again as Sofia. The denial below completed the test. An empty group alone would have left open the possibility of access through another group or a direct grant.

![SharePoint denying the test account access after removal](evidence/12-after.png)

Screenshots are excerpts from a training environment. Selected directory identifiers and sign-in details are masked.
