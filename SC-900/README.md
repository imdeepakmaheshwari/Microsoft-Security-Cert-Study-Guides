# SC-900 Study Guide 2026: Microsoft Security, Compliance, and Identity Fundamentals

**Certification:** Microsoft Certified: Security, Compliance, and Identity Fundamentals
**Outline checked:** 1 December 2026, against the skills measured **as of October 21, 2026**
**Passing score:** 700 / 1000

[← All guides](../README.md)

---

## 1. Skills measured (official weightings)

| Domain | Weight |
|---|---|
| Describe the concepts of security, compliance, and identity | 10–15% |
| Describe the capabilities of Microsoft Entra | 25–30% |
| Describe the capabilities of Microsoft security solutions | 35–40% |
| Describe the capabilities of Microsoft compliance solutions | 20–25% |

**What changed on October 21, 2026:** *minor* changes to "Describe function and identity types of Microsoft Entra ID" and "Describe threat protection with Microsoft Defender XDR". Domains and weightings stayed the same.

### Topics inside each domain

**Concepts**: shared responsibility, defense-in-depth, Zero Trust, encryption and hashing, GRC; identity as the primary perimeter, authentication vs authorization, identity providers, directory services and Active Directory, federation

**Microsoft Entra**: Entra ID and identity types (including workload identities), hybrid identity; authentication methods, MFA, password protection; Conditional Access, Entra roles and RBAC; ID Governance, access reviews, Privileged Identity Management (PIM), ID Protection

**Security solutions**: Azure DDoS Protection, Azure Firewall, WAF, VNet segmentation, NSGs, Azure Bastion, Key Vault; Defender for Cloud and CSPM; Microsoft Sentinel (SIEM + SOAR); Defender XDR, Defender for Office 365 / Endpoint / Cloud Apps / Identity, Defender Vulnerability Management, Threat Intelligence, the Defender portal

**Compliance solutions**: Service Trust Portal and privacy principles; Purview portal, Compliance Manager and compliance score; data classification, Content explorer and Activity explorer, sensitivity labels, DLP, records management, retention; insider risk, eDiscovery, audit

Source: [Official SC-900 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-900)

---

## 2. Common exam traps

### Network protection: which service?

| Need | Service |
|---|---|
| Allow or deny traffic to a subnet or VM by IP, port and protocol | **Network security group (NSG)** |
| Central, stateful, managed firewall for a whole virtual network | **Azure Firewall** |
| Protect web apps from common exploits such as SQL injection and XSS | **Web Application Firewall (WAF)** |
| Absorb volumetric flooding attacks | **Azure DDoS Protection** |
| RDP/SSH to VMs without public IPs | **Azure Bastion** |
| Store and control access to secrets, keys and certificates | **Azure Key Vault** |

### Identity: which Entra feature?

| Need | Feature |
|---|---|
| "If the user is outside the office network, require MFA" | **Conditional Access** |
| Give admins a role only when needed, for a limited time, with approval | **Privileged Identity Management (PIM)** |
| Regularly confirm people still need group or app access | **Access reviews** |
| Detect leaked credentials and risky sign-ins | **ID Protection** |

### Security vs compliance tools

| | Measures | Where |
|---|---|---|
| **Secure Score** | Security posture | Defender portal / Defender for Cloud |
| **Compliance score** | Progress on recommended improvement actions for compliance controls | Compliance Manager (Purview) |

**Defender for Cloud** = cloud security posture (CSPM) and workload protection.
**Microsoft Sentinel** = cloud-native **SIEM and SOAR**.
**Defender XDR** = coordinated protection across endpoints, identities, email and cloud apps.

---

## 3. Five original practice questions

### Question 1: Shared responsibility
A company moves its email to Microsoft 365, a SaaS service. Which responsibility **always stays with the customer**?

- A. Physical security of the datacenter
- B. Patching the operating system of the mail servers
- C. **Information and data**
- D. Network controls inside Microsoft's datacenter

<details><summary>Answer and explanation</summary>

**Correct: C.** In every deployment type (on-premises, IaaS, PaaS, SaaS), the customer is always responsible for their **information and data**, the **devices** that access it, and **accounts and identities**.

- **A, B, D** are wrong: in SaaS, the cloud provider manages the physical datacenter, the operating systems and the network infrastructure.

📘 [Shared responsibility in the cloud](https://learn.microsoft.com/azure/security/fundamentals/shared-responsibility)
</details>

### Question 2: Requiring MFA by location
You must require MFA **only** when users sign in from outside the corporate network. What should you use?

- A. Security defaults
- B. **Microsoft Entra Conditional Access**
- C. Privileged Identity Management
- D. Access reviews

<details><summary>Answer and explanation</summary>

**Correct: B.** Conditional Access policies are "if-then" rules. They evaluate signals such as user, location, device and application, then grant access, block it, or require MFA.

- **A** is wrong: security defaults are a fixed baseline that can't be customised by location.
- **C** is wrong: PIM manages just-in-time privileged role activation.
- **D** is wrong: access reviews re-certify who should keep access. They don't control sign-in conditions.

📘 [What is Conditional Access?](https://learn.microsoft.com/entra/identity/conditional-access/overview)
</details>

### Question 3: Just-in-time admin access
Your security team wants Global Administrator rights to be **activated only when needed**, for a limited time and with approval. Which capability meets this?

- A. Microsoft Entra ID Protection
- B. Conditional Access
- C. **Microsoft Entra Privileged Identity Management (PIM)**
- D. Azure Key Vault

<details><summary>Answer and explanation</summary>

**Correct: C.** PIM provides just-in-time, time-bound and approval-based activation of privileged roles, with audit history.

- **A** is wrong: ID Protection detects identity risk, such as risky sign-ins and leaked credentials.
- **B** is wrong: Conditional Access controls the conditions for signing in, not role activation.
- **D** is wrong: Key Vault stores secrets, keys and certificates.

📘 [What is Microsoft Entra Privileged Identity Management?](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/pim-configure)
</details>

### Question 4: SIEM and SOAR
Which Microsoft service is a cloud-native solution that provides **both SIEM and SOAR**?

- A. Microsoft Defender for Cloud
- B. **Microsoft Sentinel**
- C. Microsoft Purview Compliance Manager
- D. Azure Firewall

<details><summary>Answer and explanation</summary>

**Correct: B.** Microsoft Sentinel collects and analyses security data (SIEM) and automates responses with playbooks (SOAR).

- **A** is wrong: Defender for Cloud handles posture management (CSPM) and workload protection.
- **C** is wrong: Compliance Manager tracks compliance improvement actions.
- **D** is wrong: Azure Firewall filters network traffic.

📘 [What is Microsoft Sentinel?](https://learn.microsoft.com/azure/sentinel/overview)
</details>

### Question 5: Compliance score
Your manager reads a compliance score of 78% in Compliance Manager as "we are 78% compliant with GDPR." What does the score actually measure?

- A. The percentage of GDPR articles your organisation legally meets
- B. Your Microsoft Secure Score, converted to compliance terms
- C. **Your progress in completing recommended improvement actions for the controls being assessed**
- D. The share of documents that have a sensitivity label

<details><summary>Answer and explanation</summary>

**Correct: C.** Compliance score reflects your progress on recommended improvement actions for compliance controls. It helps you prioritise work, but it isn't an absolute measure of compliance with any regulation.

- **A** is wrong: the score doesn't certify legal compliance.
- **B** is wrong: Secure Score is a separate security-posture measure.
- **D** is wrong: label coverage is reported through data classification tools, not compliance score.

📘 [Compliance Manager scoring](https://learn.microsoft.com/purview/compliance-manager-scoring) · [Compliance Manager FAQ](https://learn.microsoft.com/purview/compliance-manager-faq)
</details>

---

## 4. Free official resources

- [SC-900 exam page and learning paths](https://learn.microsoft.com/en-us/credentials/certifications/exams/sc-900/)
- [Official study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-900)
- [Exam sandbox](https://aka.ms/examdemo)

## 5. Want more practice?

The full **SC-900 Practice Tests 2026 | Always Updated + Case Studies** on Udemy has 5 timed exams of 70 questions each, with explanations for every option and Microsoft Learn links. It's updated within days of each official outline change.

👉 [SC-900 practice tests on Udemy](https://www.udemy.com/course/sc-900-practice-tests-2026-always-updated-case-studies/?referralCode=085ECDFD76145CDAECAE)

*Disclosure: I'm the author of that course. Everything in this guide is free and complete on its own.*
