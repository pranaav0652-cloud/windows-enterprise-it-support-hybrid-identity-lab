# Windows Enterprise IT Support & Hybrid Identity Home Lab

A virtualised enterprise IT environment built in VMware to practise the day-to-day work of an IT support and infrastructure team: building a domain, extending identity to Microsoft 365, securing and managing endpoints with Group Policy, running file and print services, and working user requests through a ticketing system.

Every configuration was **tested from the user's side**, with `gpresult`, real sign-ins, access-denied tests and lockout tests, not just set up on the server.

> **Note:** This is a self-built home lab for a fictional organisation, **EveningTechSchool**. All users, groups, devices and tickets are test data. It is not production infrastructure.

---

## Projects

| # | Project | What I did | Key technologies |
|---|---|---|---|
| 01 | [Active Directory & Hybrid Identity](Project-01-Active-Directory-Hybrid-Identity/) | Deployed a Windows Server 2025 domain controller, set up a Microsoft 365 tenant with a custom domain, and synced on-premises users to Entra ID with password hash sync. Onboarded department users end to end on a domain-joined Windows 11 laptop. | AD DS, DNS, Entra Connect Sync, M365 |
| 02 | [Group Policy & Domain Security](Project-02-Group-Policy-Domain-Security/) | Deployed a corporate desktop configuration by GPO and enforced password policy (12 characters, complexity, 90-day expiry) and account lockout, validated with `gpresult` and lockout/unlock testing. | Group Policy, Default Domain Policy, ADUC |
| 03 | [Enterprise File Sharing](Project-03-Enterprise-File-Sharing/) | Built departmental SMB shares secured by NTFS permissions and security groups, mapped the company drive by GPO, hid unauthorised folders with Access-Based Enumeration, and enabled Volume Shadow Copy for self-service restore. | SMB, NTFS, GPP Drive Maps, ABE, VSS |
| 04 | [Centralised Print Management](Project-04-Centralised-Print-Management/) | Set up a Windows print server with the HP Universal driver and deployed department printers through one GPO, using item-level targeting by security group. | Print Services, GPP Printers, ILT |
| 05 | [IT Support Ticket Simulation](Project-05-IT-Support-Ticket-Simulation/) | Worked a shared mailbox request in Atera from portal submission to resolution, and onboarded and offboarded a new starter across AD and Microsoft 365. | Atera, Exchange Online, M365 admin, AD |

Each project folder has its own README with implementation steps, validation, annotated screenshots and lessons learned.

---

## Selected evidence

<table>
<tr>
<td width="50%"><img src="Project-01-Active-Directory-Hybrid-Identity/The-Hybrid-Playground/23_custom_upn_synced_entra_id.png" alt="Synced users in Entra ID with custom-domain UPN"></td>
<td width="50%"><img src="Project-02-Group-Policy-Domain-Security/The-Ice-Fall-group-policy-object/43-gpresult-wallpaper-gpo-applied.png" alt="gpresult showing GPO applied to H.Harry"></td>
</tr>
<tr>
<td><b>01 · Hybrid identity:</b> on-premises users synced to Entra ID, with a routable custom-domain UPN</td>
<td><b>02 · Group Policy:</b> <code>gpresult /r</code> confirms the GPO applied to a domain user on the Windows 11 client</td>
</tr>
<tr>
<td><img src="Project-03-Enterprise-File-Sharing/The-Western-Cwm-File-Sharing/60-access-based-enumeration-verified.png" alt="ABE showing only the HR folder"></td>
<td><img src="Project-04-Centralised-Print-Management/The-South-Col-Print-Management/78-hr-printer-automatically-mapped-via-gpo.png" alt="HR printer deployed by GPO"></td>
</tr>
<tr>
<td><b>03 · Access-Based Enumeration:</b> an HR user sees only the HR folder on the GPO-mapped company drive</td>
<td><b>04 · Item-level targeting:</b> an HR user automatically receives only the HR printer from the print server</td>
</tr>
<tr>
<td colspan="2"><img src="Project-05-IT-Support-Ticket-Simulation/The-Summit-IT-Support-Ticket-Simulation/81-shared-mailbox-ticket-resolved.png" alt="Atera ticket resolved"></td>
</tr>
<tr>
<td colspan="2"><b>05 · Service desk:</b> Atera ticket resolved with a public reply to the user and an internal note recording the exact admin steps</td>
</tr>
</table>

---

## Lab architecture

```mermaid
flowchart LR
    subgraph OnPrem["On-premises (VMware, bridged network)"]
        DC["<b>SYD-DC-01</b><br/>Windows Server 2025<br/>192.168.4.100<br/>───────────<br/>AD DS · DNS<br/>File server (EveningTechSchool share)<br/>Print server<br/>Entra Connect Sync"]
        CL["<b>LAPTOP-HR-01</b><br/>Windows 11<br/>domain-joined"]
        PR["HP printer<br/>TCP/IP 192.168.1.18"]
        CL -->|"Logon · GPO · mapped drive · printers"| DC
        DC -->|"RAW 9100"| PR
    end
    subgraph Cloud["Microsoft cloud"]
        ENTRA["Microsoft Entra ID"]
        M365["Microsoft 365<br/>Exchange Online · Teams"]
        ENTRA --- M365
    end
    ATERA["Atera<br/>service desk"]
    DC -->|"Entra Connect Sync + PHS"| ENTRA
    CL -.->|"Outlook / Teams sign-in"| M365
    ATERA -.->|"Tickets"| CL
```

| Item | Value |
|---|---|
| Domain | `pranav.local` |
| Cloud / UPN domain | `pranavkarthikeyanp.store` (verified, default) |
| Organisation structure | `EveningTechSchool` OU → Admission, HR, IT, Students |
| Security groups | `Admission_Team`, `HR_Team`, `IT_Team`, `Students_Team` |
| GPOs | `deploy-wallpaper`, `Map-Network-Drive-User`, `Mapping-Printers`, Default Domain Policy |

---

## Skills demonstrated

**Service desk and ITSM**
- Ticket lifecycle in Atera: portal submission, triage (type, impact, priority), assignment, resolution
- User-facing replies and internal technician notes
- Access requests: shared mailbox Full Access and Send As

**Identity and access management**
- AD design: department OUs, role-based security groups, user attributes and manager relationships
- Hybrid identity with Entra Connect Sync and password hash sync, including a routable UPN suffix
- Microsoft 365 licensing and blocking sign-in for leavers
- Group-based access applied consistently across files, printers and mailboxes

**Windows infrastructure**
- Windows Server 2025 deployment and domain controller promotion
- Group Policy: GPO design, OU linking and inheritance, Group Policy Preferences, item-level targeting
- Domain password and account lockout policies
- SMB/NTFS permissions, Access-Based Enumeration, Volume Shadow Copy
- Windows print server and driver management

**Troubleshooting and validation**
- `gpresult`, `ping`, access-denied and lockout tests to prove configurations work
- Diagnosed an Entra Connect **password hash sync heartbeat alert** with the built-in diagnostics ([Project 01](Project-01-Active-Directory-Hybrid-Identity/))

---

## Key lessons

Some of the most useful learning came from what I'd do differently in production. Each is covered in the relevant project README:

- Use a **routable UPN suffix** before syncing users to the cloud, because `.local` can't be used for Microsoft 365 sign-in
- Point domain clients at **internal DNS only**, because a public alternate DNS can break domain logons
- Reference servers by **name, not IP** in UNC paths, so Windows uses Kerberos authentication and paths survive IP changes
- **Remove test mappings** (manual drives, direct-IP printers) once GPOs take over
- In a **hybrid** environment, offboarding starts by disabling the on-premises account

---

## Repository structure

```
windows-enterprise-it-support-hybrid-identity-lab/
├── README.md
├── Project-01-Active-Directory-Hybrid-Identity/
│   ├── README.md
│   ├── The-On-Premise-Playground/        (01–08)
│   ├── The-Cloud-Playground/             (09–13)
│   ├── The-Hybrid-Playground/            (14–23)
│   └── khumbu-base-active-directory/     (24–42)
├── Project-02-Group-Policy-Domain-Security/
│   ├── README.md
│   └── The-Ice-Fall-group-policy-object/
├── Project-03-Enterprise-File-Sharing/
│   ├── README.md
│   └── The-Western-Cwm-File-Sharing/     (49–64)
├── Project-04-Centralised-Print-Management/
│   ├── README.md
│   └── The-South-Col-Print-Management/   (65–78)
└── Project-05-IT-Support-Ticket-Simulation/
    ├── README.md
    └── The-Summit-IT-Support-Ticket-Simulation/  (79–84)
```

Screenshot folders follow an Everest route naming theme, from **Khumbu** (base camp) to **The Summit**.
