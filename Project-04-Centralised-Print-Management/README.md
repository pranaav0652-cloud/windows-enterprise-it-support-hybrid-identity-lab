# Project 04 – Centralised Print Management

Replaced per-machine printer setup with a central Windows print server. Printers are added once to `SYD-DC-01` with a shared HP driver, and each department's printer is pushed to users through Group Policy. Item-level targeting delivers it only to members of that department's security group.

---

## Objectives

- Host printers and drivers centrally on a Windows Server print server
- Share department printers from the server instead of mapping printers by IP on each client
- Deploy printers automatically through Group Policy
- Give each user only their own department's printer, based on AD group membership

---

## Environment

| Component | Configuration |
|---|---|
| Print server | `SYD-DC-01` (Windows Server 2025) with the Print Services role |
| Printer connection | Standard TCP/IP port `192.168.1.18`, RAW, port 9100 |
| Driver | HP Universal Printing PCL 6 (v61.360.1.26819) |
| Shared printers | `\\SYD-DC-01\Admission_Staff_Printer`, `\\SYD-DC-01\HR_Staff_Printer` |
| Targeting groups | `PRANAV\Admission_Team`, `PRANAV\HR_Team` |
| Client / test user | `LAPTOP-HR-01` / `PRANAV\H.Harry` (member of `HR_Team`) |

---

## Part 1 – Baseline: direct IP printing

To start, I added the printer directly on the Windows 11 client as a TCP/IP device (`192.168.1.18`, RAW port 9100) with the HP Universal Printing PCL 6 driver. This works, but every client needs its own manual setup and driver install, which is the problem a print server solves.

---

## Part 2 – Windows print server

**What I did**
- Installed the **Print Services** role on `SYD-DC-01`
- Added the HP Universal Printing PCL 6 driver to the print server
- Created two department print queues, `Admission_Staff_Printer` and `HR_Staff_Printer`, both using the HP driver
- Shared both printers so they're published from `\\SYD-DC-01`

**Validation**
- Print Management shows both queues as **Ready** on `SYD-DC-01`
- Browsing the server from the client lists both shared printers
- A shared printer connects from the client through the print server, without a manual IP setup

![Print Management showing Admission_Staff_Printer and HR_Staff_Printer Ready on SYD-DC-01](The-South-Col-Print-Management/70-printers-added-to-print-server.png)
*Both department printers hosted on SYD-DC-01 with the HP Universal PCL 6 driver.*

---

## Part 3 – GPO printer deployment with item-level targeting

**What I did**
- Created a GPO called `Mapping-Printers` with two **User Configuration → Preferences → Control Panel Settings → Printers** shared printer items:
  - `\\SYD-DC-01\Admission_Staff_Printer`
  - `\\SYD-DC-01\HR_Staff_Printer`
- Added **item-level targeting** to each item, so it applies only if the user is a member of the matching security group:

| Printer | Targeting rule |
|---|---|
| `Admission_Staff_Printer` | User is a member of `PRANAV\Admission_Team` |
| `HR_Staff_Printer` | User is a member of `PRANAV\HR_Team` |

- Linked the GPO to the `EveningTechSchool` OU. One GPO serves every department, and targeting decides who receives which printer.

![Item-level targeting for HR_Staff_Printer: user is a member of PRANAV\HR_Team](The-South-Col-Print-Management/75-hr-printer-item-level-targeting.png)
*Item-level targeting limits `HR_Staff_Printer` to members of `HR_Team`.*

**Validation**
- `gpresult /r` for `PRANAV\H.Harry` lists `Mapping-Printers` as applied
- After sign-in, Harry (HR) has **`HR_Staff_Printer on SYD-DC-01`** and does **not** receive the Admission printer

![Harry's Printers & scanners showing HR_Staff_Printer on SYD-DC-01](The-South-Col-Print-Management/78-hr-printer-automatically-mapped-via-gpo.png)
*HR user H.Harry automatically receives only the HR printer from the print server.*

---

## All screenshots

| # | Screenshot | Shows |
|---|---|---|
| 65 | [TCP/IP printer](The-South-Col-Print-Management/65-printer-tcpip-configuration.png) | Printer added on the client by IP (`192.168.1.18`) |
| 66 | [TCP/IP port](The-South-Col-Print-Management/66-printer-tcpip-port.png) | Standard TCP/IP port, RAW 9100 |
| 67 | [HP driver](The-South-Col-Print-Management/67-hp-printer-driver.png) | HP Universal Printing PCL 6 on the direct-IP printer |
| 68 | [Print Services role](The-South-Col-Print-Management/68-print-server-role-installed.png) | Print Services installed on SYD-DC-01 |
| 69 | [Server drivers](The-South-Col-Print-Management/69-hp-driver-print-server.png) | HP driver installed on the print server |
| 70 | [Printers on server](The-South-Col-Print-Management/70-printers-added-to-print-server.png) | Admission and HR queues Ready |
| 71 | [Shared printers](The-South-Col-Print-Management/71-shared-printers-from-print-server.png) | Both printers shared from the server |
| 72 | [Client connection](The-South-Col-Print-Management/72-print-server-printer-mapped-to-client.png) | Shared printer connected from the print server |
| 73 | [GPO settings](The-South-Col-Print-Management/73-gpo-shared-printers-configured.png) | `Mapping-Printers` with both shared printer items |
| 74 | [Admission targeting](The-South-Col-Print-Management/74-admission-printer-item-level-targeting.png) | Admission printer → `Admission_Team` |
| 75 | [HR targeting](The-South-Col-Print-Management/75-hr-printer-item-level-targeting.png) | HR printer → `HR_Team` |
| 76 | [GPO link](The-South-Col-Print-Management/76-mapping-printers-gpo-linked.png) | `Mapping-Printers` linked to `EveningTechSchool` |
| 77 | [gpresult](The-South-Col-Print-Management/77-mapping-printers-gpo-applied.png) | GPO applied to `PRANAV\H.Harry` |
| 78 | [Printer deployed](The-South-Col-Print-Management/78-hr-printer-automatically-mapped-via-gpo.png) | HR user receives only `HR_Staff_Printer` |

---

## Lessons learned

- **One GPO with item-level targeting scales better than one GPO per department.** Adding a department means adding a printer item and a targeting rule, not a new GPO and link.
- **A print server makes driver management central.** The HP driver is installed and updated once on `SYD-DC-01` instead of on every client.
- **Clean up test configurations.** The direct-IP printer from the baseline test is still on the client alongside the GPO-deployed printer (screenshot 78). In production, legacy printer connections would be removed, for example with a GPO "Delete" action, so users don't print to the wrong queue.

<!-- TODO (optional): validate the other side of targeting by signing in as an Admission user and showing only Admission_Staff_Printer. -->

---

## Skills demonstrated

Windows Print Services · Print Management console · TCP/IP printer ports · HP Universal Print Driver · printer sharing · Group Policy Preferences (Printers) · item-level targeting by security group · `gpresult` validation

[← Back to main README](../README.md)
