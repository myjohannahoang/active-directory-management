# Active Directory Management

**Course:** COMP2150 — Network Administration  
**School:** Wentworth Institute of Technology  
**Tools:** Windows Server 2022, Windows 11 Enterprise, VMware Workstation Pro

---

## Overview

Extended the Active Directory Domain Services environment from Lab 4 with
advanced management techniques — including department-based OU structure,
shadow groups, roaming profiles, role-based file share permissions, and
multi-layered Group Policy Object configuration covering security options,
user rights assignment, and logon scripts.

---

## What I Did

**OU and Shadow Group Structure**
- Created three department OUs: `Developers`, `Sales`, and `Admins`
- Created a corresponding Global security group inside each OU
  (`developers`, `sales`, `admins`) — a "shadow group" pattern used in
  real environments so that GPOs can target OUs while file permissions
  can be managed via groups
- Created one domain user per OU (`alice` in Developers, `bob` in Sales,
  `carol` in Admins) and added each user to their department group

**Roaming Profiles**
- Created a shared folder `C:\RoamingProfiles` on the server, shared as
  `profiles`, with Full Control granted to the Domain Users group
- Configured each user's AD profile path to
  `\\server\profiles\%username%` so their desktop, documents, and
  settings follow them to any domain-joined machine they log into
- Verified roaming profile status on the client VM — confirmed alice's
  profile type showed as "Roaming" in User Accounts settings
- Tested profile portability by customizing carol's desktop background
  and saving files on the client, then logging into the server as carol
  and confirming the same settings and files were present

**Role-Based File Share Permissions (AGDLP Model)**
- Created a `SalesRecords` shared folder on the server
- Created a dedicated `Permissions` OU to store all resource access groups
- Created two Domain Local groups: `SalesRecords-FC-DL` (Full Control)
  and `SalesRecords-RO-DL` (Read Only)
- Added the `sales` global group to `SalesRecords-FC-DL` and `developers`
  to `SalesRecords-RO-DL` — implementing the AGDLP (Account → Global →
  Domain Local → Permission) access control model
- Verified permissions by logging in as each user:
  - `bob` (Sales): created folders and files successfully
  - `alice` (Developers): could read files but not create or edit
  - `carol` (Admins): received Access Denied — confirming that admin
    group membership does not grant implicit resource access in AD

**Group Policy — Security Options (Computer Policy)**
- Edited the Default Domain Policy to configure three security options:
  - Disabled "Do not display last user name" — last logged-in user now
    shown at logon screen
  - Enabled "Do not require CTRL+ALT+DEL" — streamlined logon experience
  - Disabled "Allow system to be shut down without having to log in" —
    prevents unauthenticated shutdowns from the logon screen
- Verified changes applied to the client VM after reboot — confirmed the
  logon screen showed the last user without a shutdown option

**Group Policy — User Rights Assignment**
- Modified the Default Domain Policy to restrict the "Shut down the
  system" right to the `COMP2150\admins` group only
- Verified that `alice` (non-admin) could not access shutdown options
  after logging in, while `carol` (admin) retained the ability to shut
  down

**Group Policy — Logon Script**
- Created a new GPO (`Default Admin Policy`) linked to the `Admins` OU
- Wrote a batch script (`admin_logon.bat`) containing `start powershell`
  to automatically launch PowerShell whenever an admin user logs in
- Disabled the 5-minute logon script delay in the Default Domain Policy
  to ensure the script runs immediately at login
- Verified the script executed on the client VM when logging in as carol
  — PowerShell opened automatically upon login

---

## Key Concepts Demonstrated

- **Shadow groups** — mirroring OU structure with groups to enable both
  GPO targeting (by OU) and resource permission management (by group)
- **Roaming profiles** — storing user settings and files on a server so
  the same environment follows users across all domain-joined machines
- **AGDLP access control model** — the Microsoft best-practice pattern of
  Account → Global group → Domain Local group → Permission, enabling
  scalable and maintainable access control
- **Principle of least privilege** — carol's admin group membership
  granted no implicit access to the SalesRecords share, demonstrating
  that permissions must be explicitly granted
- **GPO layering** — applying domain-wide computer policies separately
  from OU-specific user policies, understanding when each takes effect
  (boot vs. login)
- **User Rights Assignment** — restricting OS-level capabilities (like
  shutdown) to specific groups through Group Policy
- **Logon scripts via GPO** — automating administrative tasks at login
  using batch scripts deployed through Group Policy

---

## Screenshots

| # | Description |
|---|-------------|
| [Screenshot 1](screenshots/screenshot1-developers-ou.png) | Developers OU showing Alice Adams user and developers group |
| [Screenshot 2](screenshots/screenshot2-sales-ou.png) | Sales OU showing Bob Barker user and sales group |
| [Screenshot 3](screenshots/screenshot3-admins-ou.png) | Admins OU showing Carol Cage user and admins group |
| [Screenshot 4](screenshots/screenshot4-roaming-profile-alice.png) | User Accounts showing alice's profile type as Roaming |
| [Screenshot 5](screenshots/screenshot5-salesrecords-fc-permissions.png) | SalesRecords share permissions — Full Control for SalesRecords-FC-DL |
| [Screenshot 6](screenshots/screenshot6-salesrecords-ro-permissions.png) | SalesRecords share permissions — Read Only for SalesRecords-RO-DL |
| [Screenshot 7](screenshots/screenshot7-carol-access-denied.png) | Carol receiving Access Denied on SalesRecords share |
| [Screenshot 8](screenshots/screenshot8-gpo-logon-screen.png) | Client logon screen showing last user without shutdown option after GPO |
| [Screenshot 9](screenshots/screenshot9-gpo-shutdown-rights.png) | GPO User Rights Assignment showing shutdown restricted to COMP2150\admins |
| [Screenshot 10](screenshots/screenshot10-alice-no-shutdown.png) | Alice unable to access shutdown options — GPO restriction confirmed |
| [Screenshot 11](screenshots/screenshot11-carol-logon-script-powershell.png) | PowerShell auto-launched via carol's logon script upon login |
