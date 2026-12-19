<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/light.svg">
  <img src="./assets/dark.svg" width="100%" alt="Robbens Petitmay — IT / IAM Professional. Focus: Entra ID, Conditional Access, Identity Governance. Certified Security+ and AZ-900; SC-300 in progress.">
</picture>

<br/>

<a href="https://linkedin.com/in/rpetitmay/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0F172A" alt="LinkedIn"/></a>
<img src="https://img.shields.io/badge/Open_to-IAM_Roles-10B981?style=for-the-badge&labelColor=0F172A" alt="Open to IAM roles"/>
<img src="https://komarev.com/ghpvc/?username=RPetitmay&style=for-the-badge&color=7C3AED&label=Profile+views" alt="Profile views"/>

</div>

<img src="./assets/divider.svg" width="100%" alt=""/>

## 👋 Hi, I'm Robbens

I'm an **IT / IAM professional** building hands-on experience with identity, access, and cloud infrastructure in Microsoft environments. Every project below is a documented, step-by-step lab.

<img src="./assets/divider.svg" width="100%" alt=""/>

## 🔐 Identity & Access Management Projects

A new hands-on lab every week, built around the work IAM analysts and engineers do day to day. Every lab is documented with four pillars:

**🧩 Real-world scenario** &nbsp;·&nbsp; **🛠️ What I built** &nbsp;·&nbsp; **📸 Screenshots** &nbsp;·&nbsp; **🔧 Troubleshooting log** (what broke and the fix)

<sub>🟢 Complete &nbsp;·&nbsp; 🟡 In Progress &nbsp;·&nbsp; ⚪ Planned</sub>

| Project | Purpose | Stack | Key Skills | Status |
|:--|:--|:--|:--|:--|
| [IAM SSO & Access Control Lab](https://github.com/RPetitmay/iam-sso-mfa-okta-lab) | Apps need single sign-on, and admins need stronger MFA than everyone else | Okta, OIDC, SAML | SSO, phishing-resistant MFA, group-based auth policies, token troubleshooting | 🟢 Complete |
| [Hybrid Identity Lifecycle Automation (AD-First JML with Okta)](https://github.com/RPetitmay/hybrid-ad-okta-jml-lab) | Manual onboarding, role changes and offboarding left stale access, so every joiner, mover and leaver now runs through one approved, verifiable workflow | Active Directory, PowerShell, Okta (AD agent), Okta API (OAuth private_key_jwt) | Joiner/Mover/Leaver lifecycle, privilege-creep prevention, AD-to-Okta provisioning, API verification | 🟢 Complete |
| **Hybrid Identity with Entra Connect** | A company with on-prem AD wants staff to use one set of credentials for Microsoft 365 | Active Directory, Entra Connect Sync, Entra ID | Directory sync, password hash sync, OU filtering, sync error fixes | ⚪ Planned · Week 1 |
| **SAML SSO for a SaaS App** | A new SaaS app's sign-in fails after go-live because of a claims mismatch | Entra ID Enterprise Apps, SAML 2.0, SAML-tracer | SAML config, claims mapping, certificate rollover, assertion debugging | ⚪ Planned · Week 2 |
| **Phishing-Resistant MFA Rollout** | After an MFA-fatigue attack, leadership wants push-only MFA replaced for high-risk users | Entra ID, Conditional Access, FIDO2 passkeys | Authentication strengths, staged rollout, break-glass accounts, sign-in log analysis | ⚪ Planned · Week 3 |
| **Just-in-Time Privileged Access** | An audit finds 9 permanent Global Admins and no approval trail | Entra PIM, Entra ID P2 | Eligible vs. active roles, approval workflows, activation auditing | ⚪ Planned · Week 5 |
| **Access Review & Audit Evidence** | Auditors need proof of who can reach the finance app and that access was re-approved | Entra ID Governance, Microsoft Graph PowerShell | Access reviews, entitlement reports, removing stale access, audit evidence | ⚪ Planned · Week 6 |
| **Compromised Account Investigation** | A user's sign-in is flagged as risky from an impossible-travel location | Entra ID Protection, Microsoft Sentinel, KQL | Risky sign-in triage, session revocation, KQL hunting, incident write-up | ⚪ Planned · Week 7 |

<img src="./assets/divider.svg" width="100%" alt=""/>

## 💻 Information Technology Projects

| Project | Purpose | Stack | Key Skills | Status |
|:--|:--|:--|:--|:--|
| [osTicket: Prerequisites & Installation](https://github.com/RPetitmay/osticket-prereqs) | Stand up a working help desk ticketing system from scratch | Azure VMs, IIS, PHP, MySQL | Web server setup, RDP, dependency installs | 🟢 Complete |
| [osTicket: Post-Install Configuration](https://github.com/RPetitmay/post-install-config) | Configure the help desk the way a real IT team would run it | osTicket | Roles, departments, teams, SLAs | 🟢 Complete |
| [osTicket: Ticket Lifecycle](https://github.com/RPetitmay/ticket-lifecycle) | Work tickets from intake to resolution under SLA | osTicket | Triage, assignment, escalation, resolution | 🟢 Complete |
| [Active Directory in Azure VMs](https://github.com/RPetitmay/configure-ad) | Build an on-prem style domain and manage users, shares and permissions | Windows Server, AD DS, DNS, PowerShell | Domain controller setup, file shares, permissions, bulk user creation | 🟢 Complete |
| [NSGs & Network Protocols](https://github.com/RPetitmay/azure-network-protocols) | Observe and control traffic between cloud VMs | Azure, Wireshark | NSG rules, SSH, RDP, DNS, ICMP inspection | 🟢 Complete |
| [Windows Backup & Restore](https://github.com/RPetitmay/windows-backup-restore) | Protect a VM and recover it after data loss | Azure Recovery Services Vault | Backup policy, restore, disaster recovery | 🟢 Complete |
| [Office 365 Troubleshooting](https://github.com/RPetitmay/office365-troubleshooting) | Resolve common end-user Microsoft 365 issues | Outlook, OneDrive, SharePoint | User support, sync and access troubleshooting | 🟢 Complete |
| [VPN Setup in Azure VMs](https://github.com/RPetitmay/vpn-setup) | Verify how a VPN changes a machine's public IP and location | Azure VMs, Proton VPN | IP and geolocation testing | 🟢 Complete |

<img src="./assets/divider.svg" width="100%" alt=""/>

## 🛠️ Engineering Stack

<div align="center">

<img src="https://img.shields.io/badge/Okta-0F172A?style=for-the-badge&logo=okta&logoColor=22D3EE" alt="Okta"/>
<img src="https://img.shields.io/badge/Microsoft_Entra_ID-0F172A?style=for-the-badge&logo=microsoft&logoColor=22D3EE" alt="Microsoft Entra ID"/>
<img src="https://img.shields.io/badge/Active_Directory-0F172A?style=for-the-badge&logo=windows&logoColor=22D3EE" alt="Active Directory"/>
<img src="https://img.shields.io/badge/SAML_2.0_%26_OIDC-0F172A?style=for-the-badge&logoColor=22D3EE" alt="SAML 2.0 and OIDC"/>
<img src="https://img.shields.io/badge/OAuth_2.0-0F172A?style=for-the-badge&logoColor=22D3EE" alt="OAuth 2.0"/>
<br/>
<img src="https://img.shields.io/badge/PowerShell-0F172A?style=for-the-badge&logo=powershell&logoColor=A78BFA" alt="PowerShell"/>
<img src="https://img.shields.io/badge/Azure-0F172A?style=for-the-badge&logo=microsoftazure&logoColor=A78BFA" alt="Azure"/>
<img src="https://img.shields.io/badge/Microsoft_365-0F172A?style=for-the-badge&logo=microsoft&logoColor=A78BFA" alt="Microsoft 365"/>
<img src="https://img.shields.io/badge/Git-0F172A?style=for-the-badge&logo=git&logoColor=A78BFA" alt="Git"/>
<img src="https://img.shields.io/badge/GitHub-0F172A?style=for-the-badge&logo=github&logoColor=A78BFA" alt="GitHub"/>
<br/>
<img src="https://img.shields.io/badge/Windows_Server-0F172A?style=for-the-badge&logo=windows&logoColor=34D399" alt="Windows Server"/>
<img src="https://img.shields.io/badge/Linux-0F172A?style=for-the-badge&logo=linux&logoColor=34D399" alt="Linux"/>
<img src="https://img.shields.io/badge/Wireshark-0F172A?style=for-the-badge&logo=wireshark&logoColor=34D399" alt="Wireshark"/>
<img src="https://img.shields.io/badge/osTicket-0F172A?style=for-the-badge" alt="osTicket"/>

</div>

<img src="./assets/divider.svg" width="100%" alt=""/>

## 🎓 Certifications

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/certs.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/certs-light.svg">
  <img src="./assets/certs.svg" width="100%" alt="Certification progress: CompTIA Security+ certified, AZ-900 certified, SC-300 in progress. Roadmap: Okta Certified Professional, MS-102, CompTIA CySA+, CISSP">
</picture>

<br/><br/>

<a href="https://www.credly.com/badges/9e258ea5-17d0-4715-892b-4c1bb109c65d"><img src="https://img.shields.io/badge/CompTIA_Security%2B-Verify-10B981?style=for-the-badge&logo=comptia&logoColor=white&labelColor=0F172A" alt="Verify CompTIA Security+"/></a>
<a href="https://learn.microsoft.com/api/credentials/share/en-us/RobbensPetitmay-5495/C0932678243F502A?sharingId=D8E37DAA0706ED03"><img src="https://img.shields.io/badge/AZ--900-Verify-10B981?style=for-the-badge&logo=microsoftazure&logoColor=white&labelColor=0F172A" alt="Verify AZ-900"/></a>
<img src="https://img.shields.io/badge/SC--300-In_Progress-F59E0B?style=for-the-badge&logo=microsoft&logoColor=white&labelColor=0F172A" alt="SC-300 — In Progress"/>

<br/><br/>

<sub><b>ROADMAP</b></sub>

<br/>

<img src="https://img.shields.io/badge/Okta_Certified_Professional-Planned-64748B?style=flat-square&logo=okta&logoColor=white&labelColor=0F172A" alt="Okta Certified Professional — Planned"/>
<img src="https://img.shields.io/badge/MS--102-Planned-64748B?style=flat-square&logo=microsoft&logoColor=white&labelColor=0F172A" alt="MS-102 — Planned"/>
<img src="https://img.shields.io/badge/CompTIA_CySA%2B-Planned-64748B?style=flat-square&logo=comptia&logoColor=white&labelColor=0F172A" alt="CompTIA CySA+ — Planned"/>
<img src="https://img.shields.io/badge/CISSP-Planned-64748B?style=flat-square&labelColor=0F172A" alt="CISSP — Planned"/>

</div>

<img src="./assets/divider.svg" width="100%" alt=""/>

## 🏅 Earned Badges

<p align="center">
  <img src="assets/earned-badges-header.svg" alt="Earned badges. Click a badge to verify it." width="100%" />
</p>

<table align="center">
  <tr>
    <td align="center" width="260">
      <a href="https://www.credly.com/badges/9e258ea5-17d0-4715-892b-4c1bb109c65d/public_url" target="_blank">
        <img src="assets/security-plus.png" alt="CompTIA Security+ certification badge" width="170" />
      </a>
      <br /><b>CompTIA Security+</b>
      <br /><sub>Click to verify</sub>
    </td>
    <td align="center" width="260">
      <a href="https://learn.microsoft.com/api/credentials/share/en-us/RobbensPetitmay-5495/C0932678243F502A?sharingId=D8E37DAA0706ED03" target="_blank">
        <img src="assets/az-900.svg" alt="Microsoft Azure Fundamentals AZ-900 certification badge" width="170" />
      </a>
      <br /><b>AZ-900 Azure Fundamentals</b>
      <br /><sub>Click to verify</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="assets/gradient-divider.svg" alt="" width="100%" />
</p>

## 🤝 Connect

<div align="center">

<a href="https://linkedin.com/in/rpetitmay/"><img src="https://img.shields.io/badge/Let's_connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Connect on LinkedIn"/></a>
<a href="https://profile.coursecareers.com/robbens.petitmay"><img src="https://img.shields.io/badge/View_my_CourseCareers_Portfolio-10B981?style=for-the-badge&logo=googlechrome&logoColor=white" alt="CourseCareers portfolio"/></a>

</div>
