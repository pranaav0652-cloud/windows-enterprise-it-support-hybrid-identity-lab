# Project 01 – Active Directory & Hybrid Identity

Built the identity foundation for a fictional organisation, **EveningTechSchool**: an on-premises Windows Server 2025 domain controller, a Microsoft 365 tenant with a verified custom domain, and hybrid identity through Microsoft Entra Connect Sync. The project finishes with an end-to-end onboarding scenario, where department users are created in Active Directory, synced to the cloud, licensed, and signed in on a domain-joined Windows 11 laptop.

---

## Objectives

- Deploy a domain controller providing AD DS and DNS for `pranav.local`
- Set up a Microsoft 365 tenant with a verified custom domain (`pranavkarthikeyanp.store`)
- Synchronise on-premises identities to Microsoft Entra ID with password hash synchronisation
- Give synced users a routable UPN so they sign in with their organisation email address
- Onboard department users and a Windows 11 endpoint end to end

---

## Environment

| Component | Configuration |
|---|---|
| Domain controller | `SYD-DC-01`, Windows Server 2025 Standard (Evaluation), 2 vCPU, 4 GB RAM, 60 GB disk |
| DC network | Static IP `192.168.4.100/22`, gateway `192.168.4.1`, VMware bridged adapter |
| Server roles | AD DS, DNS, File and Storage Services |
| Domain | `pranav.local` |
| Client | `LAPTOP-HR-01`, Windows 11, 4 vCPU, 6 GB RAM, 64 GB disk, TPM |
| Cloud | Microsoft 365 Business Standard (trial, 25 licences), Microsoft Entra ID Free |
| Custom domain | `pranavkarthikeyanp.store` (default domain) |
| Hybrid identity | Microsoft Entra Connect Sync on `SYD-DC-01`, password hash synchronisation enabled |

---

## Lab sections

The work was completed in four stages. Screenshots are numbered in the order they were taken.

| Stage | Folder | Screenshots |
|---|---|---|
| 1. On-premises foundation | [The-On-Premise-Playground](The-On-Premise-Playground/) | 01–08 |
| 2. Cloud tenant | [The-Cloud-Playground](The-Cloud-Playground/) | 09–13 |
| 3. Hybrid identity | [The-Hybrid-Playground](The-Hybrid-Playground/) | 14–23 |
| 4. End-to-end department onboarding | [khumbu-base-active-directory](khumbu-base-active-directory/) | 24–42 |

---

## Stage 1 – On-premises foundation

**What I did**
- Created the domain controller VM in VMware and installed Windows Server 2025
- Renamed the server to `SYD-DC-01` and assigned the static IP `192.168.4.100`
- Installed Windows updates
- Installed the AD DS and DNS roles and promoted the server to a domain controller for a new forest, `pranav.local`

**Validation:** Server Manager shows the server as a member of `pranav.local`, with the AD DS and DNS roles installed and the Domain firewall profile active.

![Server Manager showing SYD-DC-01 in the pranav.local domain](The-On-Premise-Playground/06-domain-controller-local-server.png)
*SYD-DC-01 promoted to a domain controller for `pranav.local`, with the static IP `192.168.4.100`.*

<details>
<summary>All Stage 1 screenshots</summary>

| # | Screenshot | Shows |
|---|---|---|
| 01 | [VM configuration](The-On-Premise-Playground/01_windows-server-vm-configuration.png) | DC VM hardware: 4 GB RAM, 2 vCPU, 60 GB disk, bridged network |
| 02 | [Server Manager](The-On-Premise-Playground/02-windows-server-2025-installed.png) | Fresh install with no roles yet |
| 03 | [Local server](The-On-Premise-Playground/03-server-local-configuration.png) | Hostname `SYD-DC-01`, static IP, Windows Server 2025 Standard Evaluation |
| 04 | [hostname / ipconfig](The-On-Premise-Playground/04-hostname-static-ip-verification.png) | Hostname and IPv4 settings checked from the command line |
| 05 | [Windows Update](The-On-Premise-Playground/05-windows-server-updated.png) | Server fully patched |
| 06 | [Domain controller](The-On-Premise-Playground/06-domain-controller-local-server.png) | Server joined to `pranav.local` |
| 07 | [ADUC](The-On-Premise-Playground/07-active-directory-domain-created.png) | New `pranav.local` domain with default containers |
| 08 | [Roles installed](The-On-Premise-Playground/08-ad-ds-role-installed.png) | AD DS, DNS and File and Storage Services roles |

</details>

---

## Stage 2 – Cloud tenant

**What I did**
- Set up a Microsoft 365 Business Standard trial tenant (25 licences), which includes Microsoft Entra ID Free
- Disabled recurring billing so the trial would not convert into a paid subscription
- Added and verified the custom domain `pranavkarthikeyanp.store` and set it as the default domain

**Validation:** The domain shows as **Healthy** and **Default** in the admin center, and new user accounts can be created on it.

![Microsoft 365 Domains page showing pranavkarthikeyanp.store as Healthy and Default](The-Cloud-Playground/12-custom-domain-connected.png)
*Custom domain verified and set as the tenant default.*

<details>
<summary>All Stage 2 screenshots</summary>

| # | Screenshot | Shows |
|---|---|---|
| 09 | [Admin center](The-Cloud-Playground/09-microsoft-365-admin-center.png) | Microsoft 365 admin center home |
| 10 | [Subscriptions](The-Cloud-Playground/10-m365-business-standard-subscription.png) | Business Standard (25 licences) and Entra ID Free active |
| 11 | [Billing](The-Cloud-Playground/11-recurring-billing-disabled.png) | Trial set to expire without converting to paid |
| 12 | [Domains](The-Cloud-Playground/12-custom-domain-connected.png) | `pranavkarthikeyanp.store` Healthy and Default |
| 13 | [Add user](The-Cloud-Playground/13-custom-domain-user-account.png) | Custom domain selectable when creating users |

</details>

---

## Stage 3 – Hybrid identity

**What I did**
- Installed Microsoft Entra Connect Sync on `SYD-DC-01` with password hash synchronisation (PHS)
- Synced the test users `john smith` and `Sam` from the `pranav` OU to Entra ID
- Found that synced users received `@pranav2506.onmicrosoft.com` UPNs. The on-premises suffix `pranav.local` is not internet-routable, so it can't be used for cloud sign-in.
- Fixed this by adding `pranavkarthikeyanp.store` as an alternative UPN suffix in Active Directory Domains and Trusts, then assigning it to the user `Tom`
- Ran a manual delta sync (`Start-ADSyncSyncCycle -PolicyType Delta`) and confirmed Tom appeared in Entra ID as `Tom@pranavkarthikeyanp.store`

**Validation:** Entra ID shows synced users with **On-premises sync enabled = Yes**, and Tom's UPN matches the verified custom domain.

![Entra ID users list showing Tom synced with the custom domain UPN](The-Hybrid-Playground/23_custom_upn_synced_entra_id.png)
*Tom synced from on-premises AD with a routable custom-domain UPN (`Tom@pranavkarthikeyanp.store`).*

### Troubleshooting: Password hash sync heartbeat alert

| | |
|---|---|
| **Symptom** | Microsoft Entra ID sent a critical alert for `SYD-DC-01`: *"Password Hash Synchronization heartbeat was skipped in last 120 minutes."* |
| **Impact** | Password changes made on-premises would not reach Entra ID. |
| **Diagnosis** | Ran the password hash synchronisation diagnostics from the Entra Connect Sync troubleshooting tools. |
| **Result** | Diagnostics confirmed that PHS was enabled in the cloud and on the `pranav.local` connector, that a recent heartbeat was detected, that passwords synced successfully from the directory partition, and that the domain was reachable. |

<!-- TODO: add the root cause and fix in one line (e.g. what had stopped the heartbeat). Only include it if you know it. -->

![Password hash sync diagnostics showing successful heartbeat and domain reachable](The-Hybrid-Playground/19_password_hash_sync_diagnostics_success.png)
*PHS diagnostics after the alert: heartbeat detected and password sync successful.*

<details>
<summary>All Stage 3 screenshots</summary>

| # | Screenshot | Shows |
|---|---|---|
| 14 | [Connect Sync status](The-Hybrid-Playground/14-entra-connect-sync-enabled.png) | Sync enabled, PHS enabled, last sync under 1 hour |
| 15 | [On-prem users](The-Hybrid-Playground/15-on-prem-ad-users-before-sync.png) | Test users in the `pranav` OU |
| 16 | [Synced users](The-Hybrid-Playground/16-synced-users-microsoft-entra-id.png) | Users in Entra ID with On-premises sync = Yes |
| 17 | [Delta sync](The-Hybrid-Playground/17-manual-entra-connect-delta-sync.png) | Manual delta sync completed |
| 18 | [PHS alert](The-Hybrid-Playground/18_password_hash_sync_alert.png) | Entra ID heartbeat alert email |
| 19 | [PHS diagnostics](The-Hybrid-Playground/19_password_hash_sync_diagnostics_success.png) | Diagnostics confirming PHS health |
| 20 | [UPN suffix](The-Hybrid-Playground/20_custom_upn_suffix_configured.png) | `pranavkarthikeyanp.store` added as an alternative UPN suffix |
| 21 | [User UPN](The-Hybrid-Playground/21_user_custom_upn.png) | Tom's logon name set to the custom suffix |
| 22 | [Delta sync](The-Hybrid-Playground/22_upn_delta_sync_success.png) | Sync after the UPN change |
| 23 | [Custom UPN in Entra ID](The-Hybrid-Playground/23_custom_upn_synced_entra_id.png) | Tom synced as `Tom@pranavkarthikeyanp.store` |

</details>

---

## Stage 4 – End-to-end department onboarding

This stage pulls the earlier stages together into the kind of onboarding a service desk performs: departments, users and groups are created in Active Directory, synced and licensed in Microsoft 365, and a user signs in on a managed Windows 11 device.

**Active Directory structure**
- Created the `EveningTechSchool` OU with four department OUs: Admission, HR, IT and Students
- Created one user and one security group per department (`Admission_Team`, `HR_Team`, `IT_Team`, `Students_Team`) and added each user to their department group
- Set each user's UPN to the custom domain, filled in job title, department and company attributes, and required a password change at first logon

**Cloud provisioning**
- Ran a delta sync and confirmed all four department users appeared in Microsoft 365 with custom-domain UPNs
- Assigned Microsoft 365 Business Standard licences

**Endpoint**
- Built the `LAPTOP-HR-01` Windows 11 VM and pointed its DNS at the domain controller
- Confirmed name resolution and connectivity to the domain (`ping pranav.local` → `192.168.4.100`)
- Joined the laptop to `pranav.local` and moved its computer object into a dedicated `EveningTechSchool/Computers` OU
- Signed in as the domain user `PRANAV\H.Harry` and set up Outlook and Teams with his Microsoft 365 account

![ADUC showing department OUs, each with a user and security group](khumbu-base-active-directory/25_departmental_users_and_security_groups.png)
*Department OUs, each with a user and a role-based security group.*

![Microsoft 365 admin center showing department users with custom-domain UPNs and Business Standard licences](khumbu-base-active-directory/30_synced_departmental_users_m365.png)
*Department users synced to Microsoft 365 with custom-domain UPNs and Business Standard licences.*

![Windows 11 Settings showing PRANAV\H.Harry signed in with his Microsoft 365 UPN](khumbu-base-active-directory/40_domain_user_harry_signed_in.png)
*Domain user `PRANAV\H.Harry` signed in on the domain-joined laptop.*

<details>
<summary>All Stage 4 screenshots</summary>

| # | Screenshot | Shows |
|---|---|---|
| 24 | [OU structure](khumbu-base-active-directory/24_khumbu_ou_structure.png) | `EveningTechSchool` OU with four department OUs |
| 25 | [Users and groups](khumbu-base-active-directory/25_departmental_users_and_security_groups.png) | One user and one security group per department |
| 26 | [UPN configuration](khumbu-base-active-directory/26_user_custom_upn_configuration.png) | Custom-domain UPN; password change required at next logon |
| 27 | [Organisation attributes](khumbu-base-active-directory/27_user_organization_information.png) | Job title, department, company |
| 28 | [Group membership](khumbu-base-active-directory/28_security_group_membership.png) | User added to `Admission_Team` |
| 29 | [Delta sync](khumbu-base-active-directory/29_entra_delta_sync_success.png) | Manual delta sync completed |
| 30 | [Users in M365](khumbu-base-active-directory/30_synced_departmental_users_m365.png) | Department users with custom-domain UPNs and licences |
| 31 | [Licence](khumbu-base-active-directory/31_m365_business_standard_license.png) | Business Standard licence assigned |
| 32 | [Client VM](khumbu-base-active-directory/32_windows11_vm_configuration.png) | `LAPTOP-HR-01` hardware, including TPM |
| 35 | [Client ready](khumbu-base-active-directory/35_windows11_device_ready.png) | Windows 11 desktop |
| 36 | [Client DNS](khumbu-base-active-directory/36_windows11_dns_configuration.png) | Preferred DNS set to the DC (see Lessons learned) |
| 37 | [DNS connectivity](khumbu-base-active-directory/37_domain_dns_connectivity.png) | `pranav.local` resolves to `192.168.4.100` |
| 38 | [Domain join](khumbu-base-active-directory/38_windows11_domain_joined.png) | `LAPTOP-HR-01` is a member of `pranav.local` |
| 39 | [Computer object](khumbu-base-active-directory/39_domain_joined_computer_in_ad.png) | Computer in the `EveningTechSchool/Computers` OU |
| 40 | [User sign-in](khumbu-base-active-directory/40_domain_user_harry_signed_in.png) | `PRANAV\H.Harry` signed in |
| 41 | [Outlook](khumbu-base-active-directory/41_outlook_configured_harry.png) | Outlook set up for Harry's mailbox |
| 42 | [Teams](khumbu-base-active-directory/42_teams_configured_harry.png) | Harry signed in to Teams |

</details>

---

## Lessons learned

- **Non-routable UPN suffixes block cloud sign-in.** Users with `pranav.local` UPNs synced with `onmicrosoft.com` addresses instead. Adding a verified, routable UPN suffix before syncing users avoids having to fix them afterwards.
- **Domain clients should only use internal DNS.** The client was set up with the DC as preferred DNS and `8.8.8.8` as alternate. If the client falls back to a public resolver, it can't resolve `pranav.local`, which can cause domain logon and Group Policy failures. The correct setup is internal DNS only, with the DC forwarding external queries.
- **Hybrid sync health needs monitoring.** Entra ID alerts on missed password hash sync heartbeats, and the built-in diagnostics are the fastest way to confirm whether sync is healthy.

### Lab simplifications

These choices suit a single-host lab but would differ in production:
- Entra Connect Sync runs on the domain controller rather than a dedicated member server.
- There is a single domain controller, with no redundancy.
- Microsoft 365 runs on a trial subscription.

---

## Skills demonstrated

Windows Server 2025 deployment · AD DS and DNS · domain controller promotion · OU design · role-based security groups · user attribute management · UPN suffix configuration · Microsoft 365 tenant and domain administration · licence assignment · Microsoft Entra Connect Sync · password hash synchronisation · sync troubleshooting · Windows 11 domain join · endpoint DNS configuration

[← Back to main README](../README.md)
