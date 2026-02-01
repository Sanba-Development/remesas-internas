---
id: SEC-000
title: "Security Checklist for [Feature/Requirement]"
status: pending | in_review | passed | flagged
shareable: true
sensitivity: internal
author: erick | gabriella
created: YYYY-MM-DD
updated: YYYY-MM-DD
related: []  # REQ-xxx, US-xxx this checklist covers
reviewer: ""
review_date: YYYY-MM-DD
---

# Security Checklist: [Feature/Requirement Name]

## Feature Summary

Brief description of the feature being reviewed.

---

## 1. Authorization

### 1.1 Access Control
- [ ] **Who can perform this action?**
  - Roles:
  - Permissions required:

- [ ] **Is there role separation?**
  - Requestor role:
  - Approver role:
  - Executor role:

- [ ] **Are permissions least-privilege?**
  - Notes:

### 1.2 Authentication
- [ ] **Is user identity verified?**
- [ ] **Is session management secure?**

**Authorization Notes**:

---

## 2. Accountability (Audit Trail)

### 2.1 Logging
- [ ] **Is there an audit trail?**
  - What is logged:

- [ ] **Are all actions logged with:**
  - [ ] User ID
  - [ ] Timestamp
  - [ ] Action performed
  - [ ] Before/after values (for changes)
  - [ ] IP address/session info

- [ ] **Are logs immutable (append-only)?**

### 2.2 Traceability
- [ ] **Can actions be traced to a specific person?**
- [ ] **Is there a chain of custody for approvals?**

**Accountability Notes**:

---

## 3. Corruption Risk

### 3.1 Insider Threat
- [ ] **Can this be exploited for personal gain?**
  - Scenario:
  - Mitigation:

- [ ] **Can an employee manipulate the system?**
  - Scenario:
  - Mitigation:

### 3.2 Fraud Scenarios
- [ ] **Ghost beneficiaries possible?**
- [ ] **Duplicate payments possible?**
- [ ] **Fund diversion possible?**
- [ ] **Data manipulation possible?**

### 3.3 Controls
- [ ] **Separation of duties implemented?**
- [ ] **Dual approval required for sensitive actions?**
- [ ] **Anomaly detection in place?**

**Corruption Risk Notes**:

---

## 4. PII Risk

### 4.1 Data Exposure
- [ ] **Does this expose citizen data?**
  - Data types:

- [ ] **Is data minimization applied?**
  - Only necessary data collected: Yes/No

- [ ] **Are there proper access controls?**
  - Who can view:
  - Who can export:

### 4.2 Data Handling
- [ ] **Is PII encrypted at rest?**
- [ ] **Is PII encrypted in transit?**
- [ ] **Is PII masked in logs/displays?**
- [ ] **Is there a data retention policy?**

**PII Risk Notes**:

---

## 5. Approval Workflow

### 5.1 Four-Eyes Principle
- [ ] **Is dual approval required?**
  - For what actions:
  - Approval levels:

- [ ] **Can approvals be bypassed?**
  - Emergency process documented: Yes/No

- [ ] **Is self-approval prevented?**

### 5.2 Approval Thresholds
- [ ] **Are thresholds appropriate for risk level?**
  - Low risk:
  - Medium risk:
  - High risk:

**Approval Workflow Notes**:

---

## 6. Bad Faith Scenarios

### 6.1 Malicious Employee
- [ ] **What if an employee acts maliciously?**
  - Scenario:
  - Detection:
  - Mitigation:

### 6.2 Credential Compromise
- [ ] **What if credentials are stolen?**
  - Impact:
  - Detection:
  - Mitigation:

### 6.3 Administrator Abuse
- [ ] **What if an admin abuses access?**
  - Scenario:
  - Detection:
  - Mitigation:

**Bad Faith Notes**:

---

## Summary

### Risk Level
- [ ] Low
- [ ] Medium
- [ ] High
- [ ] Critical

### Overall Status
- [ ] **PASSED** - No significant security concerns
- [ ] **PASSED WITH NOTES** - Minor concerns documented
- [ ] **FLAGGED** - Requires attention before proceeding
- [ ] **BLOCKED** - Cannot proceed without resolution

### Findings

| # | Finding | Severity | Recommendation | Status |
|---|---------|----------|----------------|--------|
| 1 |         | Low/Med/High/Crit |          | Open/Resolved |

### Required Mitigations

1.

### Accepted Risks

1.

---

## Sign-off

| Role | Name | Date | Decision |
|------|------|------|----------|
| Security Reviewer | | | |
| BA | | | |
| PM | | | |

## Change History

| Date | Author | Change |
|------|--------|--------|
|      |        | Initial review |
