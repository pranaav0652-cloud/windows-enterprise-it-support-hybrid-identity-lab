# Project 03 – Enterprise File Sharing

Built a departmental file server for EveningTechSchool on `SYD-DC-01`. Access is controlled by Active Directory security groups through NTFS permissions, the company drive is mapped automatically by Group Policy, Access-Based Enumeration hides folders users can't open, and Volume Shadow Copy lets users restore earlier versions of files themselves.

---

## Objectives

- Give each department a private folder on a central file share
- Control access with security groups rather than individual user accounts
- Map the company drive automatically for every user, with no manual setup
- Hide folders that a user has no permission to open
- Let users recover earlier versions of files without raising a ticket

---

## Environment

| Component | Configuration |
|---|---|
| File server | `SYD-DC-01` (Windows Server 2025) |
| Data volume | Dedicated `DATA (U:)` volume, 2 GB |
| Share | `\\SYD-DC-01\EveningTechSchool` → `U:\EveningTechSchool` |
| Department folders | `Admission`, `HR`, `IT`, `Students` |
| Access groups | `Admission_Team`, `HR_Team`, `IT_Team`, `Students_Team` |
| Client / test user | `LAPTOP-HR-01` / `PRANAV\H.Harry` (member of `HR_Team`) |

---

## Part 1 – Share and permissions

**What I did**
- Added a separate data volume (`U:`) so shared data is kept off the system drive
- Created the `EveningTechSchool` folder with one subfolder per department, and shared it as `\\SYD-DC-01\EveningTechSchool`
- Set **share permissions** broadly (`Authenticated Users` – Change) and controlled real access with **NTFS permissions** on each department folder
- On each department folder, disabled inheritance and granted only `Administrators` and `SYSTEM` (Full control) plus the department's group (Modify). For example, the HR folder grants `HR_Team` Modify access.

| Layer | Principal | Access |
|---|---|---|
| Share (`EveningTechSchool`) | Authenticated Users | Change |
| NTFS (`HR` folder) | Administrators, SYSTEM | Full control |
| NTFS (`HR` folder) | `PRANAV\HR_Team` | Modify |

**Validation:** Opening another department's folder (`Admission`) as a user outside that department fails with *"You do not have permission to access…"*.

![HR folder NTFS permissions with HR_Team Modify and inheritance disabled](The-Western-Cwm-File-Sharing/51-hr-team-ntfs-permissions.png)
*HR folder NTFS permissions: inheritance disabled and access limited to `HR_Team` plus administrators.*

---

## Part 2 – GPO drive mapping

**What I did**
- First mapped the share by hand on the client to confirm it was reachable
- Created a GPO called `Map-Network-Drive-User` using **User Configuration → Preferences → Windows Settings → Drive Maps**: it maps `U:` to the share, labelled `Company-Drive`, with reconnect enabled
- Linked the GPO to the `EveningTechSchool` OU so every department user receives the drive

**Validation**
- `gpresult /r` for `PRANAV\H.Harry` lists `Map-Network-Drive-User` as an applied GPO
- `Company-Drive (U:)` appears automatically in File Explorer after sign-in

![gpresult showing Map-Network-Drive-User applied to H.Harry](The-Western-Cwm-File-Sharing/57-drive-map-gpo-applied.png)
*`gpresult /r` confirms the drive-mapping GPO applied to H.Harry.*

---

## Part 3 – Access-Based Enumeration

**What I did:** Enabled Access-Based Enumeration (ABE) on the `EveningTechSchool` share in Server Manager.

**Validation:** Through `Company-Drive (U:)`, an HR user sees **only the `HR` folder**. The Admission, IT and Students folders are hidden, not just blocked.

![Company-Drive showing only the HR folder to an HR user](The-Western-Cwm-File-Sharing/60-access-based-enumeration-verified.png)
*With ABE enabled, the HR user sees only the folder they can access.*

---

## Part 4 – Volume Shadow Copy

**What I did**
- Enabled Shadow Copies on the `U:` data volume
- Set a weekday schedule (07:00, Monday–Friday) and took an initial shadow copy manually

**Validation:** The mapped drive shows the shadow copy under **Previous Versions** on the client, so users can restore files themselves. The HR folder was then restored from the previous version.

<!-- TODO: confirm what was deleted or changed before the restore in screenshot 64, e.g. "deleted test1.txt and restored it". -->

![Previous Versions tab on Company-Drive showing an available shadow copy](The-Western-Cwm-File-Sharing/63-previous-version-available.png)
*The shadow copy is available to the user through Previous Versions on the mapped drive.*

---

## All screenshots

| # | Screenshot | Shows |
|---|---|---|
| 49 | [Data volume](The-Western-Cwm-File-Sharing/49-data-drive-mounted.png) | Dedicated `DATA (U:)` volume on the server |
| 50 | [Folder structure](The-Western-Cwm-File-Sharing/50-departmental-folder-structure.png) | Admission, HR, IT and Students folders |
| 51 | [NTFS permissions](The-Western-Cwm-File-Sharing/51-hr-team-ntfs-permissions.png) | `HR_Team` Modify, inheritance disabled |
| 52 | [Share permissions](The-Western-Cwm-File-Sharing/52-eveningtechschool-share-permissions.png) | `\\SYD-DC-01\EveningTechSchool`: Authenticated Users – Change |
| 53 | [Access denied](The-Western-Cwm-File-Sharing/53-unauthorized-department-access-denied.png) | Access to the `Admission` folder refused |
| 54 | [Manual mapping](The-Western-Cwm-File-Sharing/54-manual-network-drive-mapped.png) | Share mapped by hand as `W:` |
| 55 | [Drive Maps preference](The-Western-Cwm-File-Sharing/55-gpo-company-drive-configuration.png) | `U:` → share, label `Company-Drive`, reconnect |
| 56 | [GPO link](The-Western-Cwm-File-Sharing/56-drive-map-gpo-linked.png) | `Map-Network-Drive-User` linked to `EveningTechSchool` |
| 57 | [gpresult](The-Western-Cwm-File-Sharing/57-drive-map-gpo-applied.png) | GPO applied to `PRANAV\H.Harry` |
| 58 | [Drive mapped](The-Western-Cwm-File-Sharing/58-company-drive-automatically-mapped.png) | `Company-Drive (U:)` mapped automatically |
| 59 | [ABE enabled](The-Western-Cwm-File-Sharing/59-access-based-enumeration-enabled.png) | Access-Based Enumeration ticked on the share |
| 60 | [ABE verified](The-Western-Cwm-File-Sharing/60-access-based-enumeration-verified.png) | HR user sees only the `HR` folder |
| 61 | [Shadow copies](The-Western-Cwm-File-Sharing/61-shadow-copy-enabled.png) | Shadow copies enabled on `U:` with a copy taken |
| 62 | [Schedule](The-Western-Cwm-File-Sharing/62-shadow-copy-schedule-configured.png) | 07:00 Monday–Friday |
| 63 | [Previous Versions](The-Western-Cwm-File-Sharing/63-previous-version-available.png) | Shadow copy visible from the client |
| 64 | [Files recovered](The-Western-Cwm-File-Sharing/64-files-recovered-using-shadow-copy.png) | HR folder contents after the restore |

---

## Lessons learned

- **Keep share permissions broad and NTFS permissions specific.** The most restrictive of the two applies, so managing access in one place (NTFS) makes it easier to understand and audit.
- **Assign permissions to groups, not users.** Onboarding or moving a user becomes a group membership change, with no edits to folder permissions.
- **Remove manual mappings once a GPO takes over.** The manual `W:` mapping from testing stayed alongside the GPO's `U:` drive, so the user saw the same share twice (screenshot 58).
- **Use the server name, not its IP address, in UNC paths.** The drive map and testing used `\\192.168.4.100\…`. Connecting by IP makes Windows use NTLM instead of Kerberos authentication, and the path breaks if the server's address changes. `\\SYD-DC-01.pranav.local\EveningTechSchool` is the better choice.
- **Shadow copies aren't backups.** They're stored on the same volume, so they protect against accidental deletion or overwriting, not disk failure.

---

## Skills demonstrated

SMB file sharing · NTFS vs share permissions · disabling inheritance · group-based access control · least privilege · GPO drive mapping (Group Policy Preferences) · `gpresult` validation · Access-Based Enumeration · Volume Shadow Copy and Previous Versions · self-service file recovery

[← Back to main README](../README.md)
