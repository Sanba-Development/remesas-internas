# Security Guidelines - Remesas Internas

This document outlines security principles and procedures for the remesas-internas project. Given the nature of government stimulus check management, security and anti-corruption measures are paramount.

## Core Principles

### 1. Default to Flagging
When in doubt, raise a security concern. It's better to flag something that turns out to be fine than to miss a vulnerability.

### 2. Positive Framing
Present security as helping the team succeed, not as blocking progress. Security measures protect everyone—citizens, employees, and the institution.

### 3. Corruption Awareness
Explicitly document audit trails and approval workflows. Always ask: "What if someone acts in bad faith?"

### 4. PII Protection
Sensitive citizen data must be handled with extreme care. All PII files go in `/sensitive/` (gitignored).

## Security Checklist

Every requirement and feature must address these questions:

### Authorization
- [ ] Who can perform this action?
- [ ] Are roles and permissions clearly defined?
- [ ] Is there role separation between requestor and approver?

### Accountability
- [ ] Is there an audit trail?
- [ ] Are all actions logged with user, timestamp, and details?
- [ ] Can actions be traced back to a specific person?

### Corruption Risk
- [ ] Can this be exploited for personal gain?
- [ ] Are there scenarios where an insider could manipulate the system?
- [ ] Is there potential for ghost beneficiaries or duplicate payments?

### PII Risk
- [ ] Does this expose citizen data?
- [ ] Is data minimization applied (only collect what's needed)?
- [ ] Are there proper access controls on sensitive data?

### Approval Workflow
- [ ] Is there a four-eyes principle (dual approval)?
- [ ] Are approval thresholds appropriate for the risk level?
- [ ] Can approvals be bypassed or self-approved?

### Bad Faith Scenarios
- [ ] What happens if an employee acts maliciously?
- [ ] What happens if credentials are compromised?
- [ ] What happens if an administrator abuses their access?

## Known Risk Areas for Stimulus Systems

### Beneficiary Management
- Ghost beneficiaries (fake people receiving funds)
- Duplicate enrollments (same person, multiple payments)
- Deceased beneficiaries still receiving payments
- Ineligible beneficiaries approved through manipulation

### Payment Processing
- Unauthorized payment approvals
- Manipulation of payment amounts
- Diversion of funds to different accounts
- Batch processing errors hiding individual fraud

### Data Access
- Unauthorized viewing of citizen financial data
- Data exports without audit trails
- Screenshot/copy of sensitive screens
- Bulk data downloads

### System Administration
- Super-user access without oversight
- Direct database manipulation
- Audit log tampering
- Backdoor accounts

## Mitigation Patterns

### Separation of Duties
- Different people for data entry, verification, and approval
- No self-approval of requests
- Rotation of sensitive duties

### Audit Everything
- Log all access to sensitive data
- Log all state changes with before/after values
- Immutable audit logs (append-only)
- Regular audit log reviews

### Validation Layers
- System-level validation (data integrity)
- Business rule validation (eligibility)
- Human verification (sampling, spot checks)
- External validation (cross-reference with other systems)

### Alerts and Anomalies
- Unusual access patterns
- Off-hours activity
- Bulk operations
- Threshold breaches

## PII Handling

### What Counts as PII
- Cedula (national ID number)
- Full name combined with financial data
- Bank account numbers
- Address information
- Phone numbers
- Payment history

### Handling Procedures
1. **Storage**: PII files go in `/sensitive/` directory only
2. **Documentation**: Never include real PII in requirements or test cases
3. **Examples**: Use clearly fake data (e.g., "Juan Ejemplo", cedula "000-0000000-0")
4. **Screenshots**: Redact or blur any PII before saving
5. **Sharing**: Mark documents with PII as `shareable: false`

## Flagging Security Concerns

When you identify a security concern:

1. **Document it** in the relevant requirement/user story
2. **Add to decision log** if it requires a decision
3. **Tag appropriately**: `security_review: flagged`
4. **Propose mitigation** with positive framing
5. **Escalate** if the concern is significant

### Example Flag Format

```markdown
## Security Concern

**Risk**: [Brief description of the risk]
**Scenario**: [How this could be exploited]
**Impact**: [What damage could occur]
**Mitigation**: [Suggested controls or changes]
**Status**: Open | Under Review | Mitigated | Accepted
```

## Review Process

1. All requirements go through `/security` agent review
2. Security concerns are documented inline
3. High-risk features require explicit sign-off
4. Security checklist must be completed before approval

---

*Security is everyone's responsibility. When in doubt, flag it.*
