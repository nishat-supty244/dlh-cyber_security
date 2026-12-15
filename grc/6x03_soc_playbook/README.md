# Learning Objectives

This project focuses on building a Python-based security automation pipeline that enriches Indicators of Compromise (IOCs), manages security cases, and automates alert-handling workflows in a healthcare environment.

The following questions and answers explain what you will learn and achieve throughout this project.

## 1. Technical Learning Objectives

### Q1. How can we automatically enrich an Indicator of Compromise (IOC)?

**Answer:**

By developing a Python module that:
- Automatically detects IOC types, such as IP addresses, domains, and file hashes.
- Queries a local threat intelligence feed.
- Performs DNS resolution and IP classification using only Python's standard library.
- Calculates a risk score and produces a structured enrichment verdict.

### Q2. How can we manage security incidents and investigation cases programmatically?

**Answer:**

By implementing a SQLite-backed case management system with a normalized database schema that supports:
- Creating security cases.
- Appending investigation notes.
- Tracking case statuses.
- Linking multiple IOCs to relevant cases.

### Q3. How can we automate security alert-handling workflows?

**Answer:**

By developing two executable Python automation playbooks that:
- Import the IOC enrichment and case management modules.
- Apply predefined decision logic based on enrichment verdicts.
- Determine appropriate case creation and handling actions.
- Generate structured case outputs with complete audit logs.

### Q4. How do we verify that the automation pipeline works correctly?

**Answer:**

By performing end-to-end integration testing against five provided alert scenarios and verifying that each playbook produces the expected:
- Enrichment verdict.
- Case severity.
- Automated action.
- Case output and audit log.

## 2. Conceptual Learning Objectives

### Q5. Which security operations are safe to automate, and which require human approval?

**Answer:**

IOC enrichment and information gathering are generally safe to automate because they do not directly affect production systems.

Response actions, such as blocking IP addresses, disabling accounts, or isolating systems, require measured false-positive rates, appropriate safeguards, and human oversight.

### Q6. Why is alert deduplication important before integrating alerts with a ticketing system?

**Answer:**

Without deduplication, every incoming alert could generate a separate ticket, even when multiple alerts relate to the same incident.

At high alert volumes, this can create ticket storms, overwhelm security analysts, and increase investigation time.

Deduplication helps identify repeated alerts and group related activity into manageable security cases.

### Q7. What is TTL-based caching, and why is it important in an IOC enrichment pipeline?

**Answer:**

Time-to-Live (TTL) caching temporarily stores previously retrieved enrichment results for a defined period.

It helps to:
- Avoid repeatedly querying the same IOC.
- Reduce unnecessary API requests.
- Prevent API rate-limit issues.
- Improve enrichment performance.
- Reduce dependency on external threat intelligence services.

## 3. Transversal Learning Objectives

### Q8. How can we evaluate the business value of security automation?

**Answer:**

By producing a concise automation strategy document (2–3 pages) that:
- Quantifies the current manual effort required to process security alerts.
- Estimates the time saved through automation.
- Calculates potential automation Return on Investment (ROI).
- Identifies implementation costs and operational considerations.

### Q9. What are the risks of over-automating security operations in a healthcare environment?

**Answer:**

Over-automation can introduce serious operational and security risks, particularly in healthcare, where systems and patient data must remain available and protected.

Key risks include:
- False positives triggering unnecessary response actions.
- Legitimate users or systems being incorrectly blocked.
- Disruption of critical healthcare services.
- Incorrect automated decisions affecting incident handling.
- Reduced human oversight and accountability.

The automation strategy must balance efficiency with patient safety, system availability, human approval, and operational accountability.

---

## Expected Outcome

By completing this project, you should be able to build a working Python-based security automation pipeline that enriches IOCs, manages investigation cases, processes alerts through automated playbooks, and maintains an auditable record of its decisions.

You should also understand where automation adds value, where human intervention remains essential, and how to introduce automation responsibly in a healthcare security environment.
