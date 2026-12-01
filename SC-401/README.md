# SC-401 Study Guide 2026: Administering Information Security in Microsoft 365

**Certification:** Microsoft Certified: Information Security Administrator Associate
**Outline checked:** 1 December 2026, against the skills measured **as of October 28, 2026**
**Passing score:** 700 / 1000

[← All guides](../README.md)

---

## 1. Skills measured (official weightings)

| Domain | Weight |
|---|---|
| Implement information protection | 30–35% |
| Implement data loss prevention and retention | 30–35% |
| Manage risks, alerts, and activities | 30–35% |

**What changed on October 28, 2026:** Microsoft lists a *minor* change to "Implement and manage sensitivity labels in Purview". The three domains and their weightings did not change.

### Topics inside each domain

**Implement information protection**
- Data classification: sensitive info types (built-in and custom), document fingerprinting, exact data match (EDM), trainable classifiers, Content explorer and Data explorer, OCR
- Sensitivity labels: roles, labels for items and containers, protection and content marking, publishing and auto-labeling policies, labels for Teams / Microsoft 365 Groups / SharePoint sites / Power BI, labels via Defender for Cloud Apps
- Windows, file shares and Exchange: Purview Information Protection client and scanner, Purview Message Encryption and Advanced Message Encryption

**Implement data loss prevention and retention**
- DLP policies: design, roles, creation, Adaptive Protection, policy and rule precedence, Defender for Cloud Apps file policies
- Endpoint DLP: device requirements, advanced rules, settings, just-in-time protection, monitoring
- Retention: retention labels and policies, adaptive scopes, auto-apply, policy precedence and Policy lookup, recovering retained content

**Manage risks, alerts, and activities**
- Insider Risk Management: roles, connectors, Defender for Endpoint integration, indicators, templates, policies, forensic evidence, Adaptive Protection risk levels, alerts, cases, notice templates
- Alerts and activities: Audit (Premium) licensing, audit search, audit retention policies, Activity explorer, DLP alerts, Defender XDR, Defender for Cloud Apps alerts, eDiscovery searches
- Protecting data used by AI services: Purview and Microsoft 365 controls for AI, DSPM for AI prerequisites, roles, policies and monitoring

Source: [Official SC-401 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-401)

---

## 2. Common exam traps

### Which classification method?

| You need to detect… | Use | Not |
|---|---|---|
| Values that follow a pattern (e.g., an ID format with a checksum) | Built-in or custom **sensitive info type** | EDM (overkill) |
| *Exact* values from your own database (customer IDs, employee records) with few false positives | **Exact data match (EDM)** SIT | Regex-only custom SIT |
| Documents based on a standard form or template (e.g., a patent or HR form) | **Document fingerprinting** | Trainable classifier |
| Content by *type or meaning* (contracts, résumés, source code) | **Trainable classifier** | Sensitive info type |

### Sensitivity labels vs retention labels

| | Sensitivity label | Retention label |
|---|---|---|
| Purpose | Classify and **protect** (encryption, marking) | **Retain and/or delete** for a set period |
| Travels with the file? | Yes, stored in the file's metadata | Applies within Microsoft 365 locations |
| Per item | One sensitivity label | One retention label |
| On containers (Teams, groups, sites) | Controls privacy, external access, sharing and unmanaged-device access; does **not** label the files inside | n/a |

### Retention: what wins?

Microsoft's [principles of retention](https://learn.microsoft.com/purview/retention#the-principles-of-retention-or-what-takes-precedence), in order:
1. **Retention wins over deletion.**
2. **The longest retention period wins.**
3. **Explicit wins over implicit for deletions.** A retention label's delete action beats any retention policy's. Among policies, a scoped policy beats an org-wide one.
4. **The shortest deletion period wins.**

An eDiscovery hold always retains, whatever the policies say.

### Audit (Standard) vs Audit (Premium)

| | Standard | Premium |
|---|---|---|
| Default retention | 180 days | 1 year for Entra ID, Exchange, OneDrive and SharePoint records (users with the right licence) |
| Custom audit retention policies | No | Yes, up to 1 year, or 10 years with the add-on licence |
| Intelligent insights (e.g., `MailItemsAccessed`) | No | Yes |

A new audit retention policy is **not retroactive**.

### DLP rule precedence

When content matches several rules, the **highest-priority rule with the most restrictive action** is enforced. All matches are still recorded in audit logs and reports. Only that rule's policy tip is shown.

---

## 3. Five original practice questions

### Question 1: DLP rule precedence
A DLP policy for SharePoint has three rules. A document matches all three:
- Rule 1: notify the user
- Rule 2: restrict access, allow user override
- Rule 3: restrict access, no user override

What happens?

- A. All three rules' actions are combined and the user can override
- B. Rule 1 applies because it was created first
- C. **Rule 3 applies: access is restricted and the user can't override**
- D. Rule 2 applies because override rules always take priority

<details><summary>Answer and explanation</summary>

**Correct: C.** For hosted locations (Exchange, SharePoint, OneDrive), when content matches several rules, the first evaluated rule with the **most restrictive** action is enforced. Here that is Rule 3 (restrict, no override). Matches for all rules still appear in audit logs and DLP reports.

- **A** is wrong: only the most restrictive rule's actions are applied, not a merge.
- **B** is wrong: priority decides the evaluation order, but the most restrictive matching action wins.
- **D** is wrong: "no override" is more restrictive than "allow override".

📘 [DLP policy reference: rule priority](https://learn.microsoft.com/purview/dlp-policy-reference#the-priority-by-which-rules-are-evaluated-and-applied)
</details>

### Question 2: Principles of retention
An item has three retention settings, all counting from the date the item was created:
- Retention policy: delete only, after 5 years
- Retention policy: retain for 3 years, then delete
- Retention label: retain only, for 7 years

When is the item permanently deleted?

- A. After 3 years
- B. After 5 years
- C. **After 7 years**
- D. Never, because a retain-only label stops deletion

<details><summary>Answer and explanation</summary>

**Correct: C.** Retention wins over deletion, and the longest retention period wins (7 years from the label). When that period ends, the item is permanently deleted by the delete actions from the retention policies.

- **A / B** are wrong: deletion is suspended while any retention period is still running.
- **D** is wrong: a retain-only label has no delete action of its own, but it doesn't cancel the policies' delete actions. They apply once retention ends.

📘 [Principles of retention](https://learn.microsoft.com/purview/retention#the-principles-of-retention-or-what-takes-precedence)
</details>

### Question 3: Audit record availability
Your users have Microsoft 365 E3 licences (no E5, no add-ons). Investigators ask for a user's SharePoint file activity from **nine months ago**. Today you create a custom audit log retention policy for one year. What can investigators find?

- A. The nine-month-old records, because the new policy extends them
- B. **Nothing from nine months ago. Those records were kept for 180 days, and new policies aren't retroactive**
- C. The records, but only through an eDiscovery (Premium) review set
- D. The records, after running `Set-AdminAuditLogConfig` to re-enable ingestion

<details><summary>Answer and explanation</summary>

**Correct: B.** Records for users without E5 (or the matching add-on) are retained for 180 days. Audit log retention policies are an Audit (Premium) feature, and changes don't affect records already committed.

- **A** is wrong: retention changes apply to new records, not old ones.
- **C** is wrong: eDiscovery searches content, not expired audit records.
- **D** is wrong: that cmdlet turns audit ingestion on or off; it doesn't restore anything.

📘 [Manage audit log retention policies](https://learn.microsoft.com/purview/audit-log-retention-policies) · [Auditing solutions overview](https://learn.microsoft.com/purview/audit-solutions-overview)
</details>

### Question 4: Choosing a classifier
A bank wants DLP to detect its **actual** customer account numbers, exported from its CRM database. A regex-based custom sensitive info type causes many false positives on random 10-digit numbers. What should you use?

- A. A trainable classifier trained on account statements
- B. Document fingerprinting of an account-opening form
- C. **An exact data match (EDM) based sensitive info type**
- D. A keyword dictionary of the bank's branch names

<details><summary>Answer and explanation</summary>

**Correct: C.** EDM matches content against the exact values in your own sensitive-data table, so only real account numbers trigger a match. That cuts false positives from pattern matching.

- **A** is wrong: trainable classifiers recognise categories of content, not specific values.
- **B** is wrong: fingerprinting detects documents based on a form or template, not individual values in any document.
- **D** is wrong: branch names don't identify account numbers.

📘 [Learn about exact data match based sensitive information types](https://learn.microsoft.com/purview/sit-learn-about-exact-data-match-based-sits)
</details>

### Question 5: Container labels
You publish a sensitivity label configured for **groups and sites** and apply it to a Microsoft Teams team. Which result should you expect?

- A. Every file in the team's SharePoint site is labeled and encrypted
- B. **The team's privacy and external access settings follow the label's configuration**
- C. Chat messages in the team are encrypted
- D. The label is applied to all emails sent to the team's Microsoft 365 group

<details><summary>Answer and explanation</summary>

**Correct: B.** On containers, sensitivity labels control settings such as privacy (public/private), external user access, external sharing from SharePoint, and access from unmanaged devices. They don't classify or encrypt the content inside the container.

- **A** is wrong: container labels don't label the files inside. Labeling documents is a separate configuration.
- **C** and **D** are wrong: container labels don't encrypt Teams chats or label emails.

📘 [Use sensitivity labels to protect content in Microsoft Teams, Microsoft 365 Groups, and SharePoint sites](https://learn.microsoft.com/purview/sensitivity-labels-teams-groups-sites)
</details>

---

## 4. Free official resources

- [SC-401 exam page and learning paths](https://learn.microsoft.com/en-us/credentials/certifications/exams/sc-401/)
- [Official study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-401)
- [Microsoft Purview documentation](https://learn.microsoft.com/purview/)
- [Exam sandbox](https://aka.ms/examdemo)

## 5. Want more practice?

The full **SC-401 Practice Tests 2026 | Always Updated + Case Studies** on Udemy has 5 timed exams with explanations for every option and Microsoft Learn links. It's updated within days of each official outline change.

👉 [SC-401 practice tests on Udemy](https://www.udemy.com/course/sc-401-practice-tests-2026-always-updated-case-studies/?referralCode=F9BA921FE4FE6524B2DE)

*Disclosure: I'm the author of that course. Everything in this guide is free and complete on its own.*
