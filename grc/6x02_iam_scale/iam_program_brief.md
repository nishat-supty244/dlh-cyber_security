
# Identity Program Brief for Dr. Morales

**To:** Dr. Elena Morales, CISO  
**For:** Board Risk Committee — January 2027  
**Subject:** MedDefense Identity Security Posture Following the Incident

## Identity Posture Summary

The IAM audit identified **4 Critical and 3 High identity findings**. The cloud security assessment identified an additional **2 Critical and 4 High findings**.

The most serious risks include unnecessary privileged access, service accounts with Domain Admin permissions, missing MFA, excessive AWS permissions, and public access to clinical backup data.

**Current position:** The audits are complete, and remediation recommendations have been prepared. However, production implementation and successful validation have not yet been evidenced. These findings must therefore remain open until corrective actions are verified.

## Connection to the Incident

The IAM audit identified accounts that match the identity attack path observed during the previous incident:

**Workstation compromise → Credential extraction → Service account credential discovered → Domain Admin membership → Lateral movement and administrative actions.**

The following accounts represent significant concerns:

- **IAM-CRIT-01 — `svc_backup`:** Enabled service account with Domain Admin membership.
- **IAM-CRIT-02 — `svc_epic_int`:** Enabled service account with no identified current function and Domain Admin membership.
- **IAM-CRIT-03 — `svc_helpdesk`:** Enabled service account with Domain Admin membership.
- **IAM-CRIT-04 — `t.morrison`:** Former contractor account still enabled, without MFA, and retaining Domain Admin and Server Admin membership.

These findings demonstrate that powerful access remains available beyond clear business requirements, creating a credible risk of repeating the previous lateral-movement path.

## What Has Been Completed

- Completed an IAM account inventory and identified privileged, inactive, departed-user and service-account risks.
- Produced an IAM audit report with supporting evidence, severity ratings and remediation recommendations.
- Prepared corrected least-privilege policy designs for SIEM access, EHR backups and emergency administration.
- Completed a cloud security assessment covering root account protection, public S3 access, administrator roles, logging and backup permissions.

*Note: These are completed assessment and design activities. Production remediation has not yet been confirmed.*

## What Must Be Completed Before the Next Board Meeting

1. **Remove unnecessary privileged access — Owner: IAM Manager — Target: 22 December 2026.** Disable departed and obsolete accounts, remove unnecessary Domain Admin permissions from service accounts, and verify all remaining privileged access. Address IAM-CRIT-01 to IAM-CRIT-04.

2. **Strengthen identity protection — Owner: IAM Manager — Target: 29 December 2026.** Enforce MFA for all privileged and console accounts, review long-lived access keys, and document successful access tests. Address IAM-002 and IAM-003.

3. **Contain critical cloud exposures — Owner: Cloud Security Lead — Target: 18 December 2026.** Remove public access to the clinical backup bucket, secure the AWS root account, and preserve access logs for investigation. Address AWS-001 and AWS-006.

## What Requires Board Authorization or Budget

- Approve dedicated funding for Privileged Access Management (PAM), enabling administrators to receive elevated access only when required rather than keeping permanent administrator permissions.
- Allocate resources for centralized identity monitoring, credential lifecycle management and regular access reviews.
- Authorize immediate removal of unnecessary privileged access, including legacy, vendor and service-account permissions, with documented exceptions where clinical operations require them.

## Board Resolution Requested

The Board Risk Committee is requested to approve the **MedDefense Identity Security Improvement Programme**, authorize immediate remediation of Critical identity and cloud exposures, and allocate funding for privileged-access management and identity monitoring.

Management will provide monthly progress reports covering:

- Findings remediated and independently verified.
- Outstanding risks and overdue actions.
- Approved exceptions and their business justification.
- Accountable owners and remediation deadlines.

**Message to the Board:** We have identified the specific identity weaknesses that created a credible path for lateral movement during the previous incident. We have completed the assessments and prepared corrective controls. Our immediate priority is to implement and verify those controls so that MedDefense can demonstrate measurable improvements in its identity security posture.
