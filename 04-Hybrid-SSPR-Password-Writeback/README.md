# Lab 04 | Hybrid self-service password reset and password writeback

**Wily Perez** · Microsoft Entra ID · Entra Connect Sync · Windows Server 2022 · Windows 11

I tested whether a synchronized user could reset a forgotten password through Microsoft Entra and then sign in to a domain workstation. I checked the result in three places: the reset portal, the local directory on DC01 and the Windows session on PC01.

## Test results

| Check | Before reset | After reset |
| --- | --- | --- |
| Active Directory account | Enabled | Enabled |
| PasswordLastSet on DC01 | [Dec 25, 2026 · 8:57:21 AM](evidence/09-before.png) | [Dec 26, 2026 · 9:54:26 AM](evidence/11-after.png) |
| Windows session | — | [PC01 reported DC01 as the logon server](evidence/12-session.png) |

The timestamps are displayed in server time. They record the two password events. The elapsed time between them does not measure writeback latency.

## 1. Configure the connector

I found [password hash synchronization enabled and writeback disabled](evidence/01-baseline.png). I reviewed the AD connector account's reset permissions and selected write access for `lockoutTime` and `pwdLastSet`. In [Optional features](evidence/02-options.png), I kept password hash synchronization enabled and selected password writeback.

In Entra, I confirmed that Connect Sync reported **Set up complete** and that writeback was enabled for synchronized users. This lab used Connect Sync, so the separate Cloud Sync agent was unnecessary.

![Connect Sync status and writeback settings](evidence/03-agent.png)

## 2. Scope the reset policy

I added Marcos Fernandez and the existing SG-HR-Users group to [SG-SSPR-Users](evidence/04-group.png). This kept HR users in scope without adding Marcos to the HR group. I [saved the policy for the new group](evidence/05-policy.png) and checked the [two-method requirement](evidence/06-count.png).

[Microsoft Authenticator and SMS](evidence/07-methods.png) were enabled. The registration wizard confirmed [phone registration as method two](evidence/08-phone.png).

## 3. Compare local directory evidence

I ran the same read-only query on DC01 before and after the self-service reset.

```powershell
Get-ADUser -Identity "marcos.fernandez" -Properties PasswordLastSet |
    Format-List Name, Enabled, PasswordLastSet
```

**Before the reset**

![Original local password timestamp](evidence/09-before.png)

**Cloud confirmation**

![Microsoft confirmed the password reset](evidence/10-reset.png)

**After the reset**

![Updated local password timestamp](evidence/11-after.png)

## 4. Verify the Windows session

After the reset I checked the signed-in domain identity, workstation and logon server in Command Prompt.

```cmd
whoami
hostname
echo %LOGONSERVER%
```

![Domain user wilytech backslash marcos.fernandez on PC01 with DC01 as logon server](evidence/12-session.png)

The session output identifies the account and computers. The reset confirmation and updated AD timestamp provide the evidence for writeback. No password or verification code is included.

[Microsoft Learn · Enable password writeback](https://learn.microsoft.com/en-us/entra/identity/authentication/tutorial-enable-sspr-writeback)
