# Active Directory Home Lab

A self-built Active Directory lab environment for learning Windows Server administration, Group Policy, Linux/AD integration, and AD security fundamentals — built entirely on VMware with free evaluation software.

## Table of Contents
- [Objectives](#objectives)
- [Lab Architecture](#lab-architecture)
- [1. Network Setup](#1-network-setup)
- [2. Domain Controller Promotion](#2-domain-controller-promotion)
- [3. OU Structure](#3-ou-structure)
- [4. Users and Groups](#4-users-and-groups)
- [5. Domain-Joining Windows Clients](#5-domain-joining-windows-clients)
- [6. Domain-Joining Linux Clients](#6-domain-joining-linux-clients)
- [7. Group Policy Objects](#7-group-policy-objects)
- [8. Troubleshooting Log](#8-troubleshooting-log)
- [9. Security Testing (Kali)](#9-security-testing-kali)
- [What I Learned](#what-i-learned)
- [Next Steps](#next-steps)

---

## Objectives

This lab was built to get hands-on experience with:
- Deploying and promoting a Windows Server 2022 Domain Controller
- Designing a realistic OU, user, and group structure
- Writing, linking, scoping, and troubleshooting Group Policy Objects (GPOs)
- Joining both Windows and Linux clients to an Active Directory domain
- Diagnosing and fixing real AD/Kerberos/GPO/networking issues
- (Ongoing) Testing basic AD attack paths from an attacker's perspective using Kali Linux

## Lab Architecture

| Role | Hostname | OS | IP Address |
|---|---|---|---|
| Domain Controller | DC01 (`WIN-3P162TRDC5B`) | Windows Server 2022 Standard (Desktop Experience) | 192.168.10.10 |
| Domain Client | USER1 | Windows 11 Pro | 192.168.10.11 |
| Domain Client | USER2 | Windows 11 Pro | 192.168.10.12 |
| Linux Web Server | DEBIAN | Debian | 192.168.10.20 |
| Linux Client | LINUX (Linux Lite) | Linux Lite | 192.168.10.21 |
| Attacker Box (unjoined) | KALI | Kali Linux | 192.168.10.30 |

**Domain:** `lab.local` (NetBIOS: `LAB`)
**Network:** VMware Host-only (VMnet1), isolated from the host network, `192.168.10.0/24`
**Hypervisor:** VMware Workstation Pro (free for personal use)

![Architecture Diagram](screenshots/architecture-diagram.svg)

---

## 1. Network Setup

Built a dedicated, isolated **Host-only** virtual network (VMnet1) so lab traffic never touches the home network. DHCP was disabled on the virtual network since IPs are managed manually. Every machine's DNS points to the DC: `192.168.10.10`.

![Virtual Network Editor — VMnet1 Host-only](screenshots/vmnet-config.png)

Early IP configuration check on DC01:

![DC01 initial IP configuration](screenshots/dc01-ipconfig-early.png)

> **Note:** at this stage DNS still pointed to the loopback stub (`127.0.0.1`) — this was corrected once DNS was configured to point to itself properly after promotion (see [Troubleshooting Log](#8-troubleshooting-log)).

---

## 2. Domain Controller Promotion

Installed the AD DS role on a Windows Server 2022 VM and promoted it to a Domain Controller, creating a new forest.

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "lab.local" -DomainNetbiosName "LAB" -InstallDns:$true
```

Confirmed the domain was live and healthy:

![Get-ADDomain output](screenshots/get-addomain.png)

---

## 3. OU Structure

Designed an OU hierarchy that mirrors a small company, instead of using the default Users/Computers containers — this enables proper GPO scoping and delegation.

```
lab.local
└── Company
    ├── Users
    │   ├── IT
    │   ├── HR
    │   └── Sales
    ├── Computers
    │   ├── Workstations
    │   └── Servers
    ├── Groups
    └── Admins
```

```powershell
New-ADOrganizationalUnit -Name "Company" -Path "DC=lab,DC=local"
New-ADOrganizationalUnit -Name "Users" -Path "OU=Company,DC=lab,DC=local"
New-ADOrganizationalUnit -Name "Computers" -Path "OU=Company,DC=lab,DC=local"
New-ADOrganizationalUnit -Name "Groups" -Path "OU=Company,DC=lab,DC=local"
New-ADOrganizationalUnit -Name "Admins" -Path "OU=Company,DC=lab,DC=local"
# + IT / HR / Sales / Workstations / Servers sub-OUs
```

The structure is visible in the Group Policy Management tree (Company → Users → IT, etc.) in the GPO scope screenshot further down — see [Section 7](#7-group-policy-objects).

*(To add: a dedicated ADUC screenshot of the full OU tree — `dsa.msc` → expand `lab.local` → `Company`.)*

---

## 4. Users and Groups

Created department-based security groups and test user accounts, with each user placed in their matching OU and group.

| Group | OU | Members |
|---|---|---|
| GRP_IT | IT | jdoe, sconnor, thardy |
| GRP_HR | HR | asmith, lpark, klee |
| GRP_Sales | Sales | mross, mchen, dbrooks |

Bulk user creation via CSV import:
```powershell
$users = Import-Csv "C:\Users\Administrator\newusers.csv"
foreach ($u in $users) {
    $path = "OU=$($u.OU),OU=Users,OU=Company,DC=lab,DC=local"
    New-ADUser -Name $u.Name -SamAccountName $u.SamAccountName `
        -UserPrincipalName "$($u.SamAccountName)@lab.local" -Path $path `
        -AccountPassword (ConvertTo-SecureString "P@ssw0rd123!" -AsPlainText -Force) `
        -Enabled $true -ChangePasswordAtLogon $true
    Add-ADGroupMember -Identity $u.Group -Members $u.SamAccountName
}
```

*(To add: `Get-ADGroupMember -Identity GRP_IT` output and an ADUC view of a user's properties.)*

---

## 5. Domain-Joining Windows Clients

Joined both Windows 11 VMs to `lab.local`:
```powershell
Add-Computer -DomainName "lab.local" -Credential LAB\Administrator -Restart
```

Verified from the DC — all five machines (DC + 2 Windows clients + 2 Linux clients) registered as computer objects in their correct OUs:

![Get-ADComputer -Filter * — all joined machines](screenshots/get-adcomputer.png)

Verified from a client, logged in as a domain user:

![whoami / hostname as lab\jdoe](screenshots/client-whoami-jdoe.png)

---

## 6. Domain-Joining Linux Clients

Joined Debian (web server) and Linux Lite (desktop) to the domain using `realmd` + `sssd`, which handles the Kerberos and LDAP configuration automatically.

```bash
sudo apt install realmd sssd sssd-tools libnss-sss libpam-sss adcli krb5-user packagekit -y
sudo realm discover lab.local
sudo realm join lab.local -U administrator
sudo pam-auth-update --enable mkhomedir
```

Confirmed the realm join and Kerberos configuration:

![realm list — lab.local joined as kerberos-member](screenshots/realm-list.png)

---

## 7. Group Policy Objects

Built and tested GPOs demonstrating different GPO concepts: domain-wide policy, OU-scoped policy, account policy, and security filtering.

### GPO 1 — Login Banner (domain-wide)
Displays a warning message before the Windows login screen.
- Setting: `Computer Configuration → Security Settings → Local Policies → Security Options`
- Linked to: `Company` OU (domain-wide)

![Login banner displayed at logon](screenshots/gpo1-result-banner.png)

### GPO 2 — Custom Wallpaper (OU-scoped)
Applies a custom desktop wallpaper only to users in the **IT** OU, demonstrating OU-level targeting via Group Policy Management.
- Setting: `User Configuration → Administrative Templates → Desktop → Desktop Wallpaper`
- Linked to: `IT` OU only (link path visible below: `lab.local/Company/Users/IT`)

![GPO_IT_Wallpaper scope — linked to IT OU](screenshots/gpo2-scope.png)
![Custom wallpaper applied for an IT user](screenshots/gpo2-result-wallpaper.png)

### GPO 3 — Password & Lockout Policy (Default Domain Policy)
Strengthened the domain-wide password requirements.

| Setting | Value |
|---|---|
| Minimum password length | 10 |
| Password history | 5 |
| Maximum password age | 90 days |
| Complexity required | Enabled |

![Get-ADDefaultDomainPasswordPolicy — applied values](screenshots/gpo3-policy.png)

### GPO 4 — Block Control Panel (Security Filtering)
Blocks access to Control Panel/Settings, scoped **only** to the Sales group using security filtering (not just OU placement).
- Setting: `User Configuration → Administrative Templates → Control Panel → Prohibit access to Control Panel and PC settings`
- Linked to: `Users` OU, filtered to `GRP_Sales` only

```powershell
New-GPLink -Name "GPO_Block_ControlPanel" -Target "OU=Users,OU=Company,DC=lab,DC=local"
```

*(To add: security filtering scope screenshot, the "operation cancelled" block message for `mross`, and a `gpresult /r` showing the GPO filtered out for `jdoe`.)*

---

## 8. Troubleshooting Log

Real issues encountered and resolved during the build — documented because diagnosing problems is most of the actual job.

### Issue 1: Server 2022 install failed — "Windows cannot find the Microsoft Software License Terms"
**Cause:** VMware's "Easy Install" feature interfered with the Server ISO during setup, corrupting the install flow (the file itself was verified as a complete, correctly-sized download).
**Fix:** Recreated the VM choosing **"I will install the operating system later"**, then attached the ISO manually and booted from it directly.

![License Terms error during setup](screenshots/issue-license-terms-error.png)

### Issue 2: PowerShell `<placeholder>` syntax error
**Cause:** Ran `Remove-NetIPAddress -IPAddress <old_ip>` with the angle-bracket placeholder typed literally — PowerShell interprets `<`/`>` as redirection operators.
**Fix:** Replaced the placeholder with the real IP returned by `Get-NetIPAddress` before running the command.

![PowerShell redirection operator error](screenshots/issue-removenetip-syntax-error.png)

### Issue 3: Duplicate/stacked IP addresses on one interface
**Cause:** `New-NetIPAddress` was run multiple times on the same VM (meant for different machines), stacking three IPv4 addresses on a single interface instead of one-per-VM. A DNS server typo (`102.168.10.10` instead of `192.168.10.10`) compounded the issue.
**Fix:** Removed the extra addresses with `Remove-NetIPAddress`, corrected the DNS server with `Set-DnsClientServerAddress`, and re-verified with `Get-NetIPConfiguration` until exactly one IP remained per machine.

![Three stacked IPv4 addresses on one interface](screenshots/issue-duplicate-ip-stack.png)

### Issue 4: AD DS promotion blocked — "Certificate Server is installed"
**Cause:** Certificate Services (AD CS) was installed on the server *before* AD DS promotion. Promotion changes the machine's domain identity/SID, which would invalidate certificates already issued, so Windows blocks the operation outright.

![Certification Authority console — AD-CA installed before promotion](screenshots/certsrv-ca-installed.png)

**Fix:**
```powershell
Uninstall-WindowsFeature ADCS-Cert-Authority -Remove
Restart-Computer
# then promote
Install-ADDSForest -DomainName "lab.local" -DomainNetbiosName "LAB" -InstallDns:$true
```
**Lesson:** install order matters — AD DS should be promoted before adding dependent roles like Certificate Services.

### Issue 5: Linux DNS resolution not pointing at the DC
**Cause:** `/etc/resolv.conf` is managed by `systemd-resolved` and showed only the local stub resolver (`127.0.0.53`); hand-editing the file directly didn't persist, which blocked `realm discover` from finding `lab.local`.

![resolv.conf showing the systemd-resolved stub](screenshots/linux-resolvconf-stub.png)

**Fix:** Set DNS through `resolvectl` instead of editing the file directly:
```bash
sudo resolvectl dns ens33 192.168.10.10
sudo resolvectl domain ens33 lab.local
```
Confirmed the interface now used the DC as its DNS server:

![resolvectl status — ens33 using 192.168.10.10](screenshots/linux-resolvectl-status.png)

### Issue 6: Broken secure channel after VM cloning
**Cause:** A cloned Windows 11 VM retained its source machine's computer name and believed it was already domain-joined, but no matching computer object existed in AD — an orphaned trust relationship. This caused both `Add-Computer` and `Rename-Computer` to fail with permission/"already joined" errors.
**Fix:** Forced the machine out to a workgroup using local (not domain) credentials, then rejoined cleanly:
```powershell
Add-Computer -WorkgroupName "WORKGROUP" -Credential .\Administrator -Restart
# after reboot
Add-Computer -DomainName "lab.local" -Credential LAB\Administrator -Restart
```

![Domain credential prompt during troubleshooting](screenshots/credential-prompt.png)

### Issue 7: GPOs created but never applying
**Cause:** `gpresult /r` showed `Applied Group Policy Objects: N/A` despite GPOs existing with settings configured. Root cause: the GPOs were created via the right-click wizard but never actually **linked** to the target OU — `Get-GPInheritance` showed an empty `GpoLinks` list.
**Fix:** Linked them explicitly and made it a standing habit to verify immediately after creating any GPO:
```powershell
New-GPLink -Name "GPO_IT_Wallpaper" -Target "OU=IT,OU=Users,OU=Company,DC=lab,DC=local"
Get-GPInheritance -Target "OU=IT,OU=Users,OU=Company,DC=lab,DC=local"
```

---

## 9. Security Testing (Kali)

*(In progress)* Using Kali Linux as an external, unjoined attacker machine to test common AD attack paths against this lab — for defensive learning purposes only, against infrastructure I built and own.

Planned/completed tests:
- [ ] AD enumeration with `enum4linux-ng` / `netexec`
- [ ] BloodHound data collection and attack path mapping
- [ ] AS-REP Roasting (`GetNPUsers.py`)
- [ ] Kerberoasting (`GetUserSPNs.py`)
- [ ] Password spraying
- [ ] Reviewing the resulting Event Viewer logs on DC01 from the defender's side

---

## What I Learned

- How AD DS, DNS, and Kerberos depend on each other, and how a small DNS misconfiguration cascades into domain-join and realm-join failures
- Why role install order matters (AD CS vs AD DS promotion)
- The difference between domain-wide account policies (Default Domain Policy) and OU-scoped GPOs, and when each applies
- How security filtering changes GPO scope independently of OU structure
- How to integrate Linux clients into an AD environment using `realmd`/`sssd`, and how `systemd-resolved` changes the usual DNS troubleshooting steps
- Systematic GPO troubleshooting: link status → security filtering → permissions → `gpresult /h`
- Why VM cloning without `sysprep` causes SID/identity conflicts in a domain environment

## Next Steps

- [ ] Add a second Domain Controller (replication, FSMO roles)
- [ ] Deploy DHCP and migrate clients off static IPs
- [ ] Set up a file server with NTFS permissions and DFS
- [ ] Delegate helpdesk-level permissions (password resets only) to a non-admin group
- [ ] Enable and test the AD Recycle Bin
- [ ] Deploy LAPS for local admin password management
- [ ] Reinstall Certificate Services properly as an Enterprise CA on a dedicated member server
- [ ] Build out the Kali attack-path testing section above

---

*Built as a personal home lab for learning Windows Server administration and Active Directory. All systems are isolated, non-production, and exist solely for educational purposes.*
