# Lab 03: Active Directory

## Goal
Build a small company network, do common help desk tasks on it, then break it and fix it.

## My setup
| Computer | What it is | IP address |
|---|---|---|
| DC01 | Windows Server 2025, the domain controller for `lab.internal` | 10.0.10.10 |
| PC01 | Windows 11 Pro, a worker's computer | 10.0.10.4 |

Both are virtual machines in VirtualBox on a private network. All the users are made up.

## Steps

**1. Made the domain.** I installed Active Directory on DC01 and made a new domain called `lab.internal`.

![whoami and Get-ADDomain on DC01](01-domain-made.png)

**2. Added users and groups.** I made Sales and HR folders (OUs), users, and groups. I also moved Maria from Sales to HR and took away her old Sales access.

![HR Team members](02-hr-team.png)

**3. Set a lockout rule.** 3 wrong passwords locks the account for 10 minutes.

![Lockout policy](03-lockout-rule.png)

**4. Locked and unlocked an account.** I locked Maria out on purpose. Error 1326 means wrong password. Error 1909 means the account is locked. I found her with `Search-ADAccount -LockedOut`, unlocked her, and checked again.

![Account locked out](04-account-locked.png)

**5. Joined PC01 to the domain.** I pointed its DNS to DC01 first so it could find the domain.

![PC01 joined the domain](05-pc01-joined.png)

**6. Made a rule for HR only.** I used Group Policy to block Settings and Control Panel for HR.

![HR rule turned on](06-hr-rule.png)

## Results
- Domain users can log in on PC01, even though I never made their accounts there.
- Settings is blocked for Maria and James in HR.
- Settings still opens for Sofia in Sales, so the rule only hits HR.

## Problem I found and fixed
I changed PC01's DNS to 8.8.8.8 on purpose to see what would break.

**Problem:** Sofia couldn't log in. It said her domain isn't available.

![Sofia can't log in](07-sofia-cant-log-in.png)

**What I checked:**
1. `ping 10.0.10.10` worked, so PC01 could reach the server.
2. `nslookup lab.internal` failed, and Google's DNS was the one answering.
3. `ipconfig /all` showed the DNS server was 8.8.8.8.
4. `nslookup lab.internal 10.0.10.10` worked, so DC01 was fine.

![Wrong DNS](08-wrong-dns.png)

**Cause:** PC01 was asking Google about a private domain. Only DC01 knows `lab.internal`.

**Fix:** I set the DNS back to 10.0.10.10 and ran `ipconfig /flushdns`.

![Fixed DNS](09-fixed-dns.png)

**Result:** Sofia logged in with the same password.

![Sofia logged in](10-sofia-in.png)

## What I learned
- Active Directory needs DNS. If DNS is wrong, people can't log in, even with the right password.
- The internet can work fine while the company login is broken.
- People who already used a PC may still get in because Windows remembers them. So "it works for James" doesn't mean nothing is wrong.
- When someone changes departments, take away the old access too.
