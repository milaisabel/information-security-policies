
# Access Control Policy

## Document Control

| Attribute | Details |
|---|---|
| Organization | Finn Technologies |
| Document ID | POL-003 |
| Version | 1.0 |
| Classification | Internal |
| Policy Owner | IT Security Manager |
| Approval Authority | Executive Management |
| Status | Draft - Educational Template |
| Review Frequency | Annually |

## 1. Purpose

This policy establishes requirements for managing identities,
authentication credentials and access permissions.
Its objective is to prevent unauthorized access to
organizational information and systems.

## 2. Scope

This policy applies to all user accounts, privileged accounts,
service accounts, third-party accounts and information systems
managed by or on behalf of Finn Technologies.

## 3. Access Control Principles

Access management shall follow:
- Least privilege
- Need-to-know
- Role-based access control
- Separation of duties
- Individual accountability
- Default denial of unauthorized access

## 4. Account Management

### 4.1 Account Provisioning

Access requests shall be documented and approved by the
relevant manager and system or asset owner.
Each user shall be assigned an individual account.
Access permissions shall reflect documented business needs.

### 4.2 Account Modification

Access permissions shall be reviewed whenever an employee
changes role, department or responsibilities.
Unnecessary permissions shall be removed promptly.

### 4.3 Account Termination

Access shall be revoked no later than the effective time
of employment or contractual termination.
High-risk or involuntary terminations shall be coordinated
with Human Resources and IT Security to prevent unauthorized
continued access.

### 4.4 Inactive Accounts

Inactive user accounts shall be reviewed regularly.
Accounts inactive for more than 45 days shall be disabled
unless a documented business justification exists.

## 5. Authentication Requirements

### 5.1 Password Security

Passwords shall:
- Meet approved minimum length requirements.
- Be screened against known compromised passwords.
- Not be shared or reused across unrelated systems.
- Be changed when compromise is suspected or confirmed.
Routine password changes shall not be required without
a security-related reason unless an applicable obligation
requires otherwise.

### 5.2 Multi-Factor Authentication

MFA shall be required for:
- Privileged accounts.
- Remote access.
- Corporate email accounts.
- Cloud administration interfaces.
- Critical business applications.
Phishing-resistant authentication methods shall be prioritized
for privileged and high-risk accounts.

## 6. Privileged Access Management

Privileged access shall be restricted to authorized personnel.
Administrative accounts shall be separate from standard
user accounts.
Privileged activities shall be logged and monitored.
Temporary administrative access shall be time-limited
where technically feasible.
Emergency access accounts shall be securely maintained,
monitored and periodically tested.

## 7. Service Accounts

Service accounts shall:
- Have an assigned owner.
- Be limited to required permissions.
- Use securely managed credentials.
- Be reviewed periodically.
- Be restricted from interactive login unless justified.

## 8. Third-Party Access

Third-party access shall be authorized, documented,
restricted to business requirements and time-limited
where appropriate.
Access shall be revoked when no longer required.

## 9. Access Reviews

| Account Type | Review Frequency |
|---|---|
| Standard user accounts | Quarterly |
| Privileged accounts | Monthly |
| Third-party accounts | Quarterly |
| Service accounts | Quarterly |
Access reviews shall be documented and unnecessary
permissions removed.

## 10. Monitoring

Authentication events, privilege changes and suspicious
access attempts shall be logged.
Relevant alerts shall be investigated by authorized
security personnel.

## 11. Responsibilities

### IT Security Manager

Maintains access control requirements and monitors
security-related access risks.

### IT Operations

Manages account provisioning, modification and termination.

### Asset Owners

Approve access to assigned systems and review permissions.

### Human Resources

Communicates employment and role changes to relevant teams.

### Users

Protect authentication credentials and report suspected
unauthorized access.

## 12. Compliance and Exceptions

Exceptions shall be documented, risk-assessed, approved
and periodically reviewed.

## 13. Review

This policy shall be reviewed annually and following
significant changes to authentication technologies,
access requirements or cybersecurity risks.

## 14. Framework Alignment

- NIST CSF 2.0: PR.AA
- ISO/IEC 27001 Annex A: 5.15, 5.16, 5.17, 5.18, 8.2, 8.3, 8.5
- CIS Controls v8.1: Controls 5 and 6
