
# MedDefense IAM Audit Report

**Classification:** Confidential  
**Audit date:** 15 December 2026  
**Prepared by:** Nishat Sultana Supty  
**Reviewed by:** James Chen, SOC Lead  


---

## Executive Summary

The IAM audit identified significant identity and access management weaknesses across MedDefense Health Systems. The most serious issues involve active accounts with Domain Admin privileges that are no longer required, accounts belonging to former personnel, dormant privileged accounts without multi-factor authentication (MFA), and service accounts with administrative access beyond their documented functions. These conditions create opportunities for unauthorized access, privilege escalation, and lateral movement across the organization's environment.

The most critical findings concern three service accounts: `svc_epic_int`, `svc_helpdesk`, and `svc_backup`. All three have active accounts with Domain Admin membership. The Epic integration account has not logged in for 1,156 days and has no identified current business function. The helpdesk automation account and backup service account also retain Domain Admin privileges despite having specific operational purposes. An additional critical concern is `t.morrison`, an active account belonging to a contractor whose contract ended on 1 September 2025. It retains both Domain Admin and Server Admin membership and has no MFA.

These findings directly resemble the identity weaknesses involved in the previous Cobalt Strike incident. The documented incident path was workstation compromise, credential extraction, discovery of a service account credential, Domain Admin membership, and subsequent lateral movement and administrative actions. MedDefense currently has several identities with similar characteristics, including `svc_epic_int`, `svc_helpdesk`, and `svc_backup`. This audit turns those known weaknesses into specific remediation priorities: remove unnecessary administrative memberships, disable obsolete accounts, enforce stronger authentication, and validate service-account permissions before they can be used as paths to domain compromise.

---

## Audit Scope and Methodology

### Audit Scope

The audit reviewed the supplied MedDefense account inventory, focusing on:

- Human user accounts and service accounts.
- Account enablement and last-login information.
- MFA enrollment status.
- Membership in privileged groups.
- Account descriptions and documented business functions.
- Former employees and contractors.
- Dormant or potentially obsolete accounts.
- Service accounts with Domain Admin or Server Admin membership.

The audit specifically considered the following privileged groups:

- Domain Admins
- Server Admins

It also considered the previous Cobalt Strike incident identity path to identify current accounts that could create a similar attack opportunity.

### Out of Scope

The following areas could not be independently verified from the supplied evidence:

- Actual Active Directory permissions and nested group memberships.
- Service account passwords, password rotation, and credential storage.
- Service principal names and Kerberos configuration.
- AWS IAM roles and cloud permissions.
- Endpoint security configuration.
- Live authentication and access logs.
- Whether individual administrators have formally approved access requests.
- Actual application dependencies for the service accounts.

The audit script (`audit_iam.py`) and generated findings file (`iam_findings.json`) were not available. Findings in this report were therefore derived manually from the supplied account inventory and severity model. The report should be reconciled with the script output before being treated as a final automated audit result.

### Severity Classification

The supplied MedDefense IAM Severity Model was used to classify findings.

| Severity | Meaning |
|---|---|
| Critical | Direct domain takeover opportunity, broad ePHI access, privileged persistence, or a condition resembling the previous incident path. |
| High | A strong attack path requiring one additional condition, such as a dormant privileged account or privileged account without MFA. |
| Medium | Meaningful exposure or control weakness that could support an attack, such as a service account with Server Admin access or an enabled account belonging to a former employee. |
| Low | Security hygiene issue unlikely to independently enable a major incident. |

Severity was assigned based on the account's privileges, enablement state, last login, MFA status, documented purpose, and relationship to the previous incident path.

The severity reflects the potential organizational impact, not proof that an account has already been compromised.

---

## Findings Summary Table

| Finding ID | Account | Category | Severity | Status |
|---|---|---|---|---|
| IAM-001 | svc_epic_int | Obsolete service account with Domain Admin | Critical | Open |
| IAM-002 | svc_helpdesk | Service account with Domain Admin | Critical | Open |
| IAM-003 | svc_backup | Service account with Domain Admin | Critical | Open |
| IAM-004 | t.morrison | Former contractor with Domain Admin and Server Admin | Critical | Open |
| IAM-005 | admin.legacy | Dormant legacy Domain Admin without MFA | Critical | Open |
| IAM-006 | j.yamamoto | Transferred employee retaining Domain Admin and Server Admin | Critical | Open |
| IAM-007 | k.nguyen | User without MFA and repeated phishing simulation failures | Medium | Open |
| IAM-008 | l.okafor | Enabled account belonging to a former employee | Medium | Open |
| IAM-009 | b.carter | Disabled account retaining Server Admin membership | Medium | Open |
| IAM-010 | svc_monitoring | Service account with Server Admin membership | Medium | Open |

---

## Detailed Findings

### IAM-001: Obsolete Epic Integration Service Account with Domain Admin Privileges

**Account:** `svc_epic_int`  
**Severity:** Critical  
**Check:** Service account privilege review  
**Evidence:** `accounts.csv`, data row 13.

- Account type: Service account.
- Enabled: TRUE.
- Last login: 1,156 days ago.
- MFA: N/A.
- Privileged group: Domain Admins.
- Department: Clinical Systems.
- Description: Post-EHR-migration service account; no current function identified.

**Risk:**

The account is still enabled and has Domain Admin privileges despite having no identified current business function. Its last recorded login was more than three years ago.

If its credentials were discovered or compromised, an attacker could potentially use the account to obtain domain-level administrative access, access sensitive systems, create additional privileged accounts, and move laterally through the environment.

Because this account is associated with the clinical systems environment, unauthorized access could also threaten the confidentiality and availability of systems supporting patient care. Potential exposure of electronic protected health information (ePHI) could create HIPAA compliance and breach-response consequences.

This account closely resembles the service-account stage of the previous Cobalt Strike incident path.

**Remediation:**

1. Immediately verify with the Clinical Systems and application owners whether the account has any remaining dependencies.
2. Review authentication logs, service configurations, scheduled tasks, and application integrations for recent or historical use.
3. If no valid dependency exists, disable `svc_epic_int`.
4. Remove `svc_epic_int` from the Domain Admins group.
5. Search for stored credentials and references to this account in scripts, scheduled tasks, and application configurations.
6. If the account is confirmed obsolete, remove it following the organization's account-retention and change-management process.
7. Review domain authentication logs for suspicious activity associated with the account.
8. Document the owner approval and verification results.

**Owner:** Active Directory Administrator and Clinical Systems Owner  
**Target completion:** Immediate

---

### IAM-002: Helpdesk Automation Service Account with Domain Admin Privileges

**Account:** `svc_helpdesk`  
**Severity:** Critical  
**Check:** Service account privilege review  
**Evidence:** `accounts.csv`, data row 14.

- Account type: Service account.
- Enabled: TRUE.
- Last login: 0 days ago.
- MFA: N/A.
- Privileged group: Domain Admins.
- Department: IT.
- Description: Ticket routing automation; Domain Admin granted by vendor during installation; review later.

**Risk:**

The account performs helpdesk ticket-routing automation but has Domain Admin privileges. This creates a direct privilege-escalation opportunity if the automation system, its host, or its credentials are compromised.

An attacker gaining access to this service account could potentially obtain administrative control over the domain and move from a compromised endpoint into other systems.

This is particularly concerning because the previous Cobalt Strike incident involved discovery of a service account credential followed by Domain Admin access and lateral movement.

The current configuration therefore represents a repeatable organizational risk rather than a theoretical security concern.

**Remediation:**

1. Contact the helpdesk application owner and identify all operations performed by `svc_helpdesk`.
2. Document the specific permissions required for ticket routing.
3. Create or assign a dedicated least-privilege group, such as `Helpdesk-Automation`, with only the permissions required by the automation.
4. Remove `svc_helpdesk` from Domain Admins.
5. Assign the service account only the permissions required by its documented function.
6. Test ticket creation, routing, assignment, and notification workflows after the permission change.
7. Confirm that helpdesk automation continues to operate successfully.
8. Review authentication logs and document the verification results.

**Owner:** IT Infrastructure Manager and Helpdesk Application Owner  
**Target completion:** Immediate

---

### IAM-003: Backup Service Account with Domain Admin Privileges

**Account:** `svc_backup`  
**Severity:** Critical  
**Check:** Service account privilege review  
**Evidence:** `accounts.csv`, data row 12.

- Account type: Service account.
- Enabled: TRUE.
- Last login: 1 day ago.
- MFA: N/A.
- Privileged group: Domain Admins.
- Department: IT.
- Description: Nightly backup automation; Domain Admin granted per legacy configuration.

**Risk:**

The backup service account is actively used but has Domain Admin privileges because of a legacy configuration.

Backup systems are particularly sensitive because they may contain copies of critical clinical and administrative information. If the backup service account or backup infrastructure is compromised, an attacker could potentially access backup data, interfere with recovery operations, or use its administrative privileges to move laterally.

Loss or manipulation of backups could affect MedDefense's ability to recover clinical systems following a ransomware incident or other disruption.

The account also resembles the service-account privilege path involved in the previous Cobalt Strike incident.

**Remediation:**

1. Identify the backup software, backup servers, scheduled tasks, and resources accessed by `svc_backup`.
2. Document the exact permissions required for backup creation, restoration, and monitoring.
3. Create a dedicated backup security group with only the necessary permissions.
4. Remove `svc_backup` from Domain Admins.
5. Grant the account access only to the required backup servers, directories, and storage resources.
6. Confirm that backup creation and restoration operations work after the change.
7. Perform a test restoration to verify that backup integrity and recovery procedures remain functional.
8. Review service-account credential storage and implement an approved credential rotation process.
9. Record the test results and obtain approval from the backup service owner.

**Owner:** Backup Administrator and IT Infrastructure Manager  
**Target completion:** Immediate

---

### IAM-004: Former Contractor Account Retaining Domain Admin and Server Admin Access

**Account:** `t.morrison`  
**Severity:** Critical  
**Check:** Dormant and former personnel privileged account review  
**Evidence:** `accounts.csv`, data row 7.

- Account type: User.
- Department: IT Contractors.
- Enabled: TRUE.
- Last login: 248 days ago.
- MFA: FALSE.
- Privileged groups: Domain Admins; Server Admins.
- Description: Contract ended 2025-09-01.

**Risk:**

The contractor's engagement ended on 1 September 2025, but the account remains enabled and retains both Domain Admin and Server Admin privileges.

The account has not logged in for 248 days and has no MFA enrollment. This creates a serious risk of unauthorized use if the credentials remain valid or have been exposed.

An attacker obtaining access could potentially administer the domain and servers, access sensitive information, and establish persistence.

Because the account has both domain-level and server-level privileges, the potential impact includes disruption of systems supporting clinical operations and exposure of ePHI.

**Remediation:**

1. Confirm the contractor's termination date with Human Resources and the contract owner.
2. Immediately disable `t.morrison`.
3. Remove the account from Domain Admins and Server Admins.
4. Revoke active sessions, authentication tokens, VPN access, and other associated access where applicable.
5. Review authentication logs for activity after the contract termination date.
6. Check whether the account owns scheduled tasks, services, scripts, or other operational dependencies.
7. Transfer any legitimate ownership to an approved internal account.
8. Preserve relevant audit evidence and document the offboarding verification.

**Owner:** Identity and Access Management Administrator and HR  
**Target completion:** Immediate

---

### IAM-005: Dormant Legacy Administrator Account Without MFA

**Account:** `admin.legacy`  
**Severity:** Critical  
**Check:** Legacy and dormant privileged account review  
**Evidence:** `accounts.csv`, data row 6.

- Account type: User.
- Department: IT.
- Enabled: TRUE.
- Last login: 187 days ago.
- MFA: FALSE.
- Privileged group: Domain Admins.
- Description: Created for EHR migration 2021; migration complete.

**Risk:**

The account was created for the EHR migration in 2021, but the migration is complete and the account remains enabled with Domain Admin privileges.

Its inactivity and lack of MFA make it an attractive target for unauthorized access. If compromised, it could provide an attacker with domain-level privileges and a means of maintaining persistence.

The account is particularly concerning because it is a legacy identity associated with a completed project rather than a documented ongoing operational requirement.

**Remediation:**

1. Confirm with the EHR application owner that the migration account is no longer required.
2. Review application configurations, scheduled tasks, and authentication logs for remaining dependencies.
3. Disable `admin.legacy` after confirming that no legitimate dependency remains.
4. Remove it from Domain Admins.
5. Revoke any active sessions and associated access.
6. Review authentication logs for suspicious activity during the period of inactivity.
7. Remove the account through the approved identity lifecycle process once retention and dependency checks are complete.
8. Record the approval and closure evidence.

**Owner:** Active Directory Administrator and EHR Application Owner  
**Target completion:** Immediate

---

### IAM-006: Transferred Employee Retaining Domain Admin and Server Admin Privileges

**Account:** `j.yamamoto`  
**Severity:** Critical  
**Check:** Privileged access review following departmental transfer  
**Evidence:** `accounts.csv`, data row 17.

- Account type: User.
- Department: Finance.
- Enabled: TRUE.
- Last login: 312 days ago.
- MFA: FALSE.
- Privileged groups: Domain Admins; Server Admins.
- Description: Transferred from IT to Finance in February 2024; elevated rights not removed.

**Risk:**

The employee moved from IT to Finance, but the account retains Domain Admin and Server Admin privileges.

The account has not logged in for 312 days and does not have MFA enrollment. Its current department and documented role do not establish a business requirement for these administrative privileges.

If the account were compromised, an attacker could potentially gain control of domain and server resources unrelated to the employee's current responsibilities.

This represents a failure of access reviews during employee transfers and creates a privileged identity that could support lateral movement.

**Remediation:**

1. Confirm the employee's current Finance responsibilities with the department manager.
2. Obtain confirmation from the IT manager that administrative privileges are no longer required.
3. Remove `j.yamamoto` from Domain Admins and Server Admins.
4. Assign only the Finance permissions required for the employee's current responsibilities.
5. Review the account's authentication history and investigate unusual activity.
6. Require MFA for any remaining access that warrants privileged authentication controls.
7. Document the access review and approval.
8. Include departmental transfers in the regular access-review process.

**Owner:** IAM Administrator and Finance Department Manager  
**Target completion:** Immediate

---

### IAM-007: User Without MFA and Repeated Phishing Simulation Failures

**Account:** `k.nguyen`  
**Severity:** Medium  
**Check:** MFA enrollment and user authentication risk review  
**Evidence:** `accounts.csv`, data row 9.

- Account type: User.
- Department: Radiology.
- Enabled: TRUE.
- Last login: 1 day ago.
- MFA: FALSE.
- Groups: Epic Users; PACS Users.
- Description: Three phishing simulation failures in 90 days.

**Risk:**

The account is actively used and has access to Epic and PACS systems. It does not have MFA enrollment and the inventory records three phishing simulation failures within 90 days.

A successful phishing attack could expose the user's credentials and potentially allow unauthorized access to clinical applications and sensitive patient information.

The combination of clinical-system access, absent MFA, and repeated phishing simulation failures increases the likelihood and potential impact of credential compromise.

**Remediation:**

1. Enroll `k.nguyen` in the organization's approved MFA solution.
2. Confirm successful MFA authentication before closing the finding.
3. Provide targeted phishing-awareness training.
4. Review the user's recent authentication history for suspicious sign-ins.
5. Confirm that Epic and PACS access remains limited to the user's Radiology responsibilities.
6. Document MFA enrollment and training completion.

**Owner:** IAM Administrator and Radiology Department Manager  
**Target completion:** 7 days

---

### IAM-008: Enabled Account Belonging to a Former Employee

**Account:** `l.okafor`  
**Severity:** Medium  
**Check:** Employee offboarding and account lifecycle review  
**Evidence:** `accounts.csv`, data row 10.

- Account type: User.
- Department: Finance.
- Enabled: TRUE.
- Last login: 142 days ago.
- MFA: FALSE.
- Group: Finance Users.
- Description: Left organization per HR 2025-11-28.

**Risk:**

Human Resources records indicate that the employee left the organization on 28 November 2025, but the account remains enabled.

Although the account does not have Domain Admin or Server Admin membership, it retains access to the Finance Users group.

If the credentials remain valid or have been compromised, an unauthorized person could potentially access Finance resources and information.

The finding indicates that the offboarding process did not fully disable the user's access.

**Remediation:**

1. Confirm the employee's departure with Human Resources.
2. Immediately disable `l.okafor`.
3. Revoke active sessions, authentication tokens, VPN access, and other associated access.
4. Remove the account from Finance Users and any other assigned groups.
5. Review sign-in activity after the recorded departure date.
6. Transfer ownership of any business data or resources to an approved Finance employee.
7. Document completion of the offboarding actions.

**Owner:** IAM Administrator and HR  
**Target completion:** 7 days

---

### IAM-009: Disabled Account Retaining Server Admin Membership

**Account:** `b.carter`  
**Severity:** Medium  
**Check:** Disabled account and privileged group membership review  
**Evidence:** `accounts.csv`, data row 11.

- Account type: User.
- Department: IT.
- Enabled: FALSE.
- Last login: 224 days ago.
- MFA: TRUE.
- Privileged groups: Server Admins; Helpdesk.
- Description: Account disabled; group memberships not removed at offboarding.

**Risk:**

The account is disabled, which reduces the immediate risk of authentication using the account. However, it still retains Server Admin and Helpdesk group memberships.

Leaving privileged memberships attached to disabled accounts creates unnecessary access-management risk. If the account is accidentally re-enabled or restored without reviewing its permissions, the old administrative privileges could become available again.

This also indicates that the offboarding process does not consistently remove group memberships.

**Remediation:**

1. Confirm that `b.carter` no longer requires access.
2. Remove the account from Server Admins and Helpdesk.
3. Confirm that the account remains disabled.
4. Review any associated administrative ownership or scheduled tasks.
5. Verify that no other disabled accounts retain unnecessary privileged memberships.
6. Update the offboarding checklist to require privileged group removal.
7. Document the group-membership review.

**Owner:** Active Directory Administrator  
**Target completion:** 7 days

---

### IAM-010: Monitoring Service Account with Server Admin Privileges

**Account:** `svc_monitoring`  
**Severity:** Medium  
**Check:** Service account privilege review  
**Evidence:** `accounts.csv`, data row 15.

- Account type: Service account.
- Department: IT.
- Enabled: TRUE.
- Last login: 0 days ago.
- MFA: N/A.
- Privileged group: Server Admins.
- Description: Prometheus metrics collection.

**Risk:**

The account is used for Prometheus metrics collection but has Server Admin membership.

Metrics collection generally requires access to monitoring endpoints and telemetry data, not unrestricted server administration. If the monitoring agent or its credentials were compromised, the attacker could potentially use the account to perform unauthorized administrative actions on servers.

Monitoring infrastructure may also provide visibility into other systems, making it a useful target for attackers.

**Remediation:**

1. Identify the servers, monitoring endpoints, and metrics accessed by `svc_monitoring`.
2. Document the permissions required for Prometheus collection.
3. Create a dedicated monitoring group with only the required read and monitoring permissions.
4. Remove `svc_monitoring` from Server Admins.
5. Assign the account only the required access to monitoring endpoints and telemetry sources.
6. Test Prometheus collection and alerting after the permission change.
7. Confirm that metrics collection continues to function.
8. Document the test results and approval from the monitoring service owner.

**Owner:** Monitoring Platform Administrator and IT Infrastructure Manager  
**Target completion:** 7 days

---

## MFA Coverage Analysis

MFA coverage was calculated using human user accounts with membership in either Domain Admins or Server Admins.

Service accounts were excluded from the human MFA calculation because their inventory status is recorded as N/A. They require separate controls, such as managed credentials, restricted permissions, and appropriate authentication mechanisms.

### Privileged Human Account MFA Coverage

| Metric | Count |
|---|---:|
| Privileged human accounts | 10 |
| Privileged human accounts with MFA | 7 |
| Privileged human accounts without MFA | 3 |
| MFA coverage | 70% |
| Accounts without MFA | 30% |

**Privileged accounts without MFA:**

- `admin.legacy` — Domain Admins.
- `t.morrison` — Domain Admins and Server Admins.
- `j.yamamoto` — Domain Admins and Server Admins.

All three accounts have additional risk factors, including inactivity, obsolete business purposes, former employment, or departmental transfer.

### HIPAA Considerations

HIPAA Security Rule §164.312(d), Person or Entity Authentication, requires procedures to verify that a person or entity seeking access to electronic protected health information is the one claimed.

HIPAA §164.312(a)(2)(i) also requires unique user identification.

These provisions should not be interpreted as stating that MFA is explicitly mandated by §164.312(d) in every circumstance. However, MFA is an important security control for reducing the risk of compromised credentials, particularly for privileged accounts and identities with access to clinical systems.

**Recommendation:**

1. Prioritize MFA enrollment for all privileged human accounts.
2. Disable obsolete privileged accounts rather than simply enrolling them in MFA.
3. Require MFA for administrative access and remote access according to MedDefense security policy.
4. Review service-account authentication separately and implement approved non-human identity controls.
5. Maintain evidence of MFA enrollment and authentication testing.

---

## Service Account Risk Summary

The inventory contains five service accounts. Four have membership in Domain Admins or Server Admins.

| Account | Privileged Group | Documented Function | Assessment | Recommendation |
|---|---|---|---|---|
| svc_backup | Domain Admins | Nightly backup automation | Function documented; privilege excessive | Remove Domain Admins and grant only backup-related permissions. |
| svc_epic_int | Domain Admins | No current function identified | Obsolete or unused account; critical risk | Validate dependencies, disable, and remove Domain Admin membership. |
| svc_helpdesk | Domain Admins | Ticket routing automation | Function documented; privilege excessive | Remove Domain Admins and test helpdesk automation with limited permissions. |
| svc_monitoring | Server Admins | Prometheus metrics collection | Function documented; privilege excessive | Replace Server Admin membership with monitoring-specific permissions. |
| svc_av_mgmt | Workstation Admins | EDR agent management | Function documented; privileged group not included in this audit's Domain Admin/Server Admin focus | Validate workstation-management permissions and confirm they are limited to EDR requirements. |

### Service Account Priorities

**Highest priority:**

- `svc_epic_int`: No current function identified, 1,156 days since last login, Domain Admin membership.
- `svc_helpdesk`: Active automation account with Domain Admin membership.
- `svc_backup`: Active backup account with Domain Admin membership.

**Additional priority:**

- `svc_monitoring`: Active monitoring account with Server Admin membership.

All service accounts should have:

- A named business and technical owner.
- A documented purpose.
- Least-privilege group membership.
- Managed credentials and an approved rotation process.
- Monitoring of authentication and administrative activity.
- A regular access review.

---

## Remediation Roadmap

The roadmap prioritizes actions based on the possibility of domain compromise, the previous incident path, and potential impact on clinical operations.

| Priority | Action | Owner Role | Target | Success Criterion |
|---|---|---|---|---|
| P1 | Disable former contractor account `t.morrison`; remove Domain Admin and Server Admin memberships. | IAM Administrator / HR | Immediate | Account disabled, memberships removed, access revoked, logs reviewed. |
| P1 | Validate and disable obsolete `svc_epic_int`; remove Domain Admin membership. | Active Directory Administrator / Clinical Systems Owner | Immediate | No unnecessary access remains; dependencies and logs reviewed. |
| P1 | Remove Domain Admin from `svc_helpdesk`; assign least-privilege permissions. | IT Infrastructure Manager / Helpdesk Owner | Immediate | Ticket routing works successfully without Domain Admin membership. |
| P1 | Remove Domain Admin from `svc_backup`; implement backup-specific permissions. | Backup Administrator | Immediate | Backup and restoration tests succeed with reduced permissions. |
| P1 | Review and disable obsolete `admin.legacy`; remove Domain Admin membership. | Active Directory Administrator / EHR Owner | Immediate | No active dependency; account disabled and privileged access removed. |
| P1 | Remove Domain Admin and Server Admin from `j.yamamoto`; validate current Finance access. | IAM Administrator / Finance Manager | Immediate | Only approved Finance permissions remain. |
| P2 | Enroll `k.nguyen` in MFA and provide targeted phishing training. | IAM Administrator / Radiology Manager | 7 days | MFA authentication succeeds and training is completed. |
| P2 | Disable former employee account `l.okafor` and revoke remaining access. | IAM Administrator / HR | 7 days | Account disabled, groups and sessions reviewed, offboarding documented. |
| P2 | Remove Server Admin and Helpdesk memberships from `b.carter`. | Active Directory Administrator | 7 days | Disabled account has no unnecessary privileged group memberships. |
| P2 | Remove Server Admin from `svc_monitoring`; test Prometheus collection. | Monitoring Administrator | 7 days | Metrics collection and alerting work with limited permissions. |
| P3 | Review all privileged human accounts and document business justification. | IAM Manager / Department Managers | 30 days | Every privileged membership has an approved owner and documented reason. |
| P3 | Review all service accounts and establish ownership, purpose, and credential controls. | IAM Manager / Application Owners | 30 days | Service account register completed and approved. |
| P3 | Implement periodic privileged access and offboarding reviews. | IT Security Manager / HR | 30 days | Review procedure documented, assigned, and operating. |

### Priority Definitions

- **P1 – Immediate:** Direct or closely related risk of domain compromise, privileged persistence, or disruption to critical systems.
- **P2 – 7 days:** Significant access-control weaknesses requiring prompt correction.
- **P3 – 30 days:** Governance and preventive improvements needed to reduce future identity risks.

---

## Appendix: Audit Script

### Source Evidence

The following files were identified as the intended audit evidence:

| File | Purpose | Availability |
|---|---|---|
| `accounts.csv` | Account inventory, enablement, MFA, group memberships, and account descriptions | Supplied |
| `audit_iam.py` | Script used to evaluate IAM risks | Not available |
| `iam_findings.json` | Machine-generated audit findings | Not available |
| `/opt/meddefense/materials/iam_audit/severity_model.md` | Severity classification model | Supplied as text |
| `/opt/meddefense/materials/iam_audit/incident_identity_path.md` | Previous Cobalt Strike incident identity path | Supplied as text |

### Audit Evidence and Limitations

This report was prepared from the supplied account inventory and the two reference documents.

The audit script and generated JSON findings were not available during report preparation. Consequently:

- Findings were derived manually from the supplied account records.
- Account evidence references the corresponding data row in `accounts.csv`, excluding the header.
- Severity ratings follow the supplied severity model.
- MFA coverage was calculated from the privileged human accounts in the inventory.
- The previous incident path was taken from the supplied incident identity reference.
- Findings must be reconciled with `iam_findings.json` when that file becomes available.

### Conclusion

The audit identifies several high-impact identity weaknesses that require immediate attention. The most important actions are to remove unnecessary Domain Admin privileges from service accounts, disable obsolete and former personnel accounts, and correct privileged access retained after departmental transfers.

These actions directly address the identity weaknesses associated with the previous Cobalt Strike incident. MedDefense should prioritize the P1 remediation actions, validate that clinical and operational services continue to function, and retain evidence of every access change and verification.

The CISO should receive a remediation status update after the immediate actions have been completed.
