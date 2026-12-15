# Project 02 – Group Policy & Domain Security

Used Group Policy to centrally manage the `pranav.local` domain: a user-configuration GPO deploys a standard corporate desktop wallpaper to every EveningTechSchool user, and the domain password and account lockout policies enforce baseline account security. Each policy was checked on the domain-joined Windows 11 client. Lockout was tested end to end, from triggering it to unlocking the account in Active Directory.

---

## Objectives

- Deploy a consistent corporate desktop configuration through Group Policy instead of configuring each machine by hand
- Enforce domain-wide password requirements
- Protect accounts against password guessing with an account lockout policy
- Prove each policy takes effect on a real domain endpoint and user

---

## Environment

| Component | Configuration |
|---|---|
| Domain controller | `SYD-DC-01.pranav.local` (Windows Server 2025) |
| Client | `LAPTOP-HR-01` (Windows 11, domain-joined) |
| Test user | `PRANAV\H.Harry` in `OU=HR Department,OU=EveningTechSchool` |
| Management tools | Group Policy Management Console, Group Policy Management Editor, Active Directory Users and Computers, `gpresult` |

---

## Part 1 – Corporate desktop wallpaper GPO

**What I did**
- Created a GPO called `deploy-wallpaper`
- Configured **User Configuration → Administrative Templates → Desktop → Desktop → Desktop Wallpaper**: Enabled, with the image loaded from a network share (`\\192.168.4.100\Shared\…`) and the style set to *Fill*
- Linked the GPO to the `EveningTechSchool` OU. All four department OUs (Admission, HR, IT, Students) inherit it, so one link covers every department user.

**Validation**
- Signed in to `LAPTOP-HR-01` as `PRANAV\H.Harry` and confirmed the corporate wallpaper was applied
- Ran `gpresult /r`, which confirms `deploy-wallpaper` was applied to Harry's account (in the HR Department OU) from `SYD-DC-01.pranav.local`

![gpresult /r output for PRANAV\H.Harry showing deploy-wallpaper applied](The-Ice-Fall-group-policy-object/43-gpresult-wallpaper-gpo-applied.png)
*`gpresult /r` on LAPTOP-HR-01 confirms the `deploy-wallpaper` GPO applied to H.Harry from the domain controller.*

---

## Part 2 – Domain password policy

**What I did:** Configured the password policy in the **Default Domain Policy**, so it applies to every domain account.

| Setting | Value |
|---|---|
| Minimum password length | 12 characters |
| Password must meet complexity requirements | Enabled |
| Maximum password age | 90 days |
| Minimum password age | 1 day |
| Enforce password history | 24 passwords remembered |
| Store passwords using reversible encryption | Disabled |

![Default Domain Policy password settings](The-Ice-Fall-group-policy-object/48-password-security-policy-configured.png)
*Password policy in the Default Domain Policy: 12-character minimum, complexity, 90-day maximum age, 24-password history.*

---

## Part 3 – Account lockout policy and recovery

**What I did:** Configured the account lockout policy.

| Setting | Value |
|---|---|
| Account lockout threshold | 2 invalid logon attempts |
| Account lockout duration | 10 minutes |
| Reset account lockout counter after | 10 minutes |
| Allow Administrator account lockout | Enabled |

> The threshold of **2 attempts** was set deliberately low so lockout was quick to trigger during testing. Production environments typically allow more attempts, to balance security against accidental lockouts and help desk load.

**Testing and recovery**
1. Entered incorrect passwords for `Harry H` at the Windows 11 sign-in screen until the account locked
2. Confirmed in Active Directory Users and Computers that the account showed as locked out on the domain controller
3. Unlocked the account from the **Account** tab, which is the standard service desk fix for a locked-out user

![Windows 11 sign-in screen showing Harry H's account is locked out](The-Ice-Fall-group-policy-object/45-account-lockout-triggered.png)
*Lockout triggered at the Windows 11 sign-in screen after repeated failed attempts.*

![ADUC showing the account locked out on the domain controller](The-Ice-Fall-group-policy-object/46-account-lockout-verified-active-directory.png)
*The locked state is visible in Active Directory, ready to be unlocked by an administrator.*

---

## All screenshots

| # | Screenshot | Shows |
|---|---|---|
| 39 | [GPO created](The-Ice-Fall-group-policy-object/39-deploy-wallpaper-gpo-created.png) | `deploy-wallpaper` GPO in Group Policy Objects |
| 40 | [Wallpaper setting](The-Ice-Fall-group-policy-object/40-desktop-wallpaper-policy-configured.png) | Desktop Wallpaper policy enabled with a UNC path and Fill style |
| 41 | [GPO link](The-Ice-Fall-group-policy-object/41-wallpaper-gpo-linked-to-ou.png) | GPO linked to the `EveningTechSchool` OU, link enabled |
| 42 | [Wallpaper on client](The-Ice-Fall-group-policy-object/42-corporate-wallpaper-deployed.png) | Corporate wallpaper displayed on the Windows 11 desktop |
| 43 | [gpresult](The-Ice-Fall-group-policy-object/43-gpresult-wallpaper-gpo-applied.png) | GPO applied to `PRANAV\H.Harry` on `LAPTOP-HR-01` |
| 44 | [Lockout policy](The-Ice-Fall-group-policy-object/44-account-lockout-policy-configured.png) | Lockout threshold, duration and reset counter |
| 45 | [Lockout triggered](The-Ice-Fall-group-policy-object/45-account-lockout-triggered.png) | "Account is currently locked out" at sign-in |
| 46 | [Lockout in AD](The-Ice-Fall-group-policy-object/46-account-lockout-verified-active-directory.png) | Account shown as locked out in ADUC |
| 47 | [Unlock](The-Ice-Fall-group-policy-object/47-unlock-domain-user-account.png) | Unlock account selected for Harry H |
| 48 | [Password policy](The-Ice-Fall-group-policy-object/48-password-security-policy-configured.png) | Default Domain Policy password settings |

---

## Lessons learned

- **Link at the parent OU and let inheritance do the work.** Linking `deploy-wallpaper` once at `EveningTechSchool` covered all four departments, without four separate links to maintain.
- **Password and lockout policies belong at the domain level.** For domain accounts they take effect from a GPO linked to the domain, such as the Default Domain Policy, not from a GPO linked to an OU.
- **`gpresult` is the quickest way to confirm a policy applied.** It shows which GPOs reached the user, where they came from and which were filtered out, which is more reliable than checking visually.

<!-- TODO (optional): add a lockout-recovery step showing Harry signing in successfully after the unlock, if you have that screenshot. -->

---

## Skills demonstrated

Group Policy Management Console · GPO creation and linking · OU-based policy inheritance · user configuration administrative templates · Default Domain Policy · password policy · account lockout policy · `gpresult` validation · locked-account troubleshooting and recovery in ADUC

[← Back to main README](../README.md)
