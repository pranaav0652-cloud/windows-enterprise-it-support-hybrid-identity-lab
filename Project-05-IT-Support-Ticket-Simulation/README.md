# Project 05 – IT Support Ticket Simulation

Ran realistic service desk work for EveningTechSchool through **Atera**, a PSA/RMM ticketing platform. A user raised a ticket through the self-service portal, the request was triaged, fulfilled in Exchange Online, documented and resolved. A new starter was then onboarded and offboarded across Active Directory and Microsoft 365.

---

## Objectives

- Work a service request through its full lifecycle in a real ticketing tool
- Fulfil an access request with least-privilege Exchange Online permissions
- Record work clearly for the user (public reply) and for other technicians (internal note)
- Onboard a new user across on-premises AD and Microsoft 365, then cut off their access when they leave

---

## Environment

| Component | Configuration |
|---|---|
| Ticketing (PSA) | Atera, with the customer site `EveningTechSchool` |
| Requester | Harry H (`h.harry@pranavkarthikeyanp.store`), HR Officer, using the Atera service portal |
| Technician | Atera technician account |
| Shared mailbox | `HR@pranavkarthikeyanp.store` (unlicensed shared mailbox) |
| New starter | Andrew Smith (`S.Andrew@pranavkarthikeyanp.store`), Junior HR Officer |
| Admin tools | Exchange admin center, Microsoft 365 admin center, Active Directory Users and Computers |

---

## Service desk concepts applied

Before the practical work, I covered the fundamentals of IT service management: incidents vs service requests vs problems vs changes, the ticket lifecycle (Open → Assigned → In Progress → Resolved → Closed), priority levels (P1–P3) and SLAs, and how to collect troubleshooting evidence and write clear ticket notes. The scenarios below apply these in Atera.

---

## Scenario 1 – Shared mailbox access request

**Ticket #3 – "Request for shared mailbox access"**

| Stage | What happened |
|---|---|
| **Logged** | Harry submitted a ticket through the Atera service portal asking for access to the `HR@` shared mailbox, including Send As, with his manager's approval attached |
| **Triaged** | Classified as **Type: Request**, **Impact: Minor**, **Priority: Low**: a standard access request with no outage |
| **Assigned** | Assigned to a technician |
| **Fulfilled** | In the Exchange admin center, granted `H.Harry` **Full Access** (open the mailbox) and **Send As** (send as `HR@`) on the shared mailbox |
| **Documented** | Public reply confirming access to the user, plus an **internal note** listing the exact admin steps for other technicians |
| **Resolved** | Ticket set to **Resolved** |

![Atera ticket #3 resolved with public reply and internal note](The-Summit-IT-Support-Ticket-Simulation/81-shared-mailbox-ticket-resolved.png)
*Ticket #3: public reply to the user, internal technician note with the steps taken, and status Resolved.*

<table>
<tr>
<td><img src="The-Summit-IT-Support-Ticket-Simulation/80-part-1-full-access-permission.png" alt="Full Access delegation for H.Harry"></td>
<td><img src="The-Summit-IT-Support-Ticket-Simulation/80-part-2-send-as-permission.png" alt="Send As delegation for H.Harry"></td>
</tr>
<tr>
<td align="center"><em>Full Access granted</em></td>
<td align="center"><em>Send As granted</em></td>
</tr>
</table>

---

## Scenario 2 – New starter onboarding and offboarding

**Onboarding: Andrew Smith, Junior HR Officer**
- Created the account in the `EveningTechSchool/HR Department` OU in Active Directory
- Filled in job title, department and company, and set **Harry H** as his manager
- Added him to the `HR_Team` security group, which gives him HR file share access and the HR printer from Projects 03 and 04
- Assigned a **Microsoft 365 Business Standard** licence

![Andrew Smith's AD Organization tab with job title, department, company and manager](The-Summit-IT-Support-Ticket-Simulation/82-part-1-andrew-smith-ad-user-properties.png)
*New starter set up in AD with organisational attributes and a manager relationship.*

**Offboarding: access cut-off**
- Blocked Andrew's Microsoft 365 sign-in so he can no longer access cloud services

![Andrew Smith's Microsoft 365 account showing Sign-in blocked](The-Summit-IT-Support-Ticket-Simulation/84-andrew-smith-m365-sign-in-blocked.png)
*Microsoft 365 sign-in blocked as the first offboarding step.*

> **Scope note:** The evidence shows the sign-in block only. A full offboarding would also include disabling the on-premises AD account, revoking active sessions, removing licences and group memberships, and converting or delegating the mailbox. Those steps aren't shown here.

---

## All screenshots

| # | Screenshot | Shows |
|---|---|---|
| 79 | [Ticket submitted](The-Summit-IT-Support-Ticket-Simulation/79-shared-mailbox-access-ticket.png) | Harry raises a shared mailbox request in the Atera portal (Low / Minor / Request) |
| 80-1 | [Full Access](The-Summit-IT-Support-Ticket-Simulation/80-part-1-full-access-permission.png) | `H.Harry` granted Full Access to the shared mailbox |
| 80-2 | [Send As](The-Summit-IT-Support-Ticket-Simulation/80-part-2-send-as-permission.png) | `H.Harry` granted Send As |
| 81 | [Ticket resolved](The-Summit-IT-Support-Ticket-Simulation/81-shared-mailbox-ticket-resolved.png) | Public reply, internal note, status Resolved |
| 82-1 | [AD properties](The-Summit-IT-Support-Ticket-Simulation/82-part-1-andrew-smith-ad-user-properties.png) | Andrew Smith's job title, department, company and manager |
| 82-2 | [Group membership](The-Summit-IT-Support-Ticket-Simulation/82-part-2-andrew-smith-hr-team-membership.png) | Andrew added to `HR_Team` |
| 83 | [Licence](The-Summit-IT-Support-Ticket-Simulation/83-andrew-smith-m365-license-assigned.png) | Business Standard licence assigned; `HR@` shared mailbox unlicensed |
| 84 | [Sign-in blocked](The-Summit-IT-Support-Ticket-Simulation/84-andrew-smith-m365-sign-in-blocked.png) | Andrew's Microsoft 365 sign-in blocked |

---

## Lessons learned

- **Grant Full Access and Send As separately.** Full Access lets a user open a mailbox but not send as it. Matching the permission to what was actually requested keeps access to the minimum needed.
- **Shared mailboxes don't need a licence** (within the standard size limit), which is why `HR@` shows as unlicensed (screenshot 83).
- **Write ticket notes for two audiences.** The public reply tells the user what changed. The internal note gives the next technician the exact steps, which makes the fix repeatable and auditable.
- **Group membership does a lot of onboarding work.** Adding Andrew to `HR_Team` gave him department file and printer access through the existing group-based design, with no per-user configuration.
- **In a hybrid environment, offboarding starts on-premises.** For a user synced from AD, disabling the AD account and letting it sync is the reliable way to block access. Changes made only in the cloud can conflict with what's synced from AD.

<!-- TODO: confirm whether Andrew Smith was created in AD and synced to Microsoft 365, or created separately in the cloud. This affects how the sign-in block is described. -->

---

## Skills demonstrated

Atera PSA ticketing · service request lifecycle · triage (type, impact, priority) · user communication and internal documentation · Exchange Online shared mailbox delegation (Full Access, Send As) · user onboarding in AD (attributes, manager, OU placement) · group-based access · Microsoft 365 licence assignment · account access restriction

[← Back to main README](../README.md)
