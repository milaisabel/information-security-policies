
# Cybersecurity Incident Response Plan

## Document Control

| Attribute | Details |
|---|---|
| Organization | Finn Technologies |
| Document ID | PLN-001 |
| Version | 1.0 |
| Classification | Internal |
| Document Owner | IT Security Manager |
| Approval Authority | Executive Management |
| Status | Draft - Educational Template |
| Review Frequency | Annually |

## 1. Purpose

This plan establishes a structured approach to identifying,
managing and recovering from cybersecurity incidents.
Its objectives are to:
- Minimize operational and financial damage.
- Protect organizational and customer information.
- Coordinate incident response activities.
- Preserve relevant evidence.
- Support applicable notification obligations.
- Restore normal business operations securely.
- Identify opportunities for continuous improvement.

## 2. Scope

This plan applies to cybersecurity incidents affecting
organizational systems, information assets, employees,
customers and third-party services.
Examples include:
- Ransomware infections
- Personal data breaches
- Credential compromise
- Phishing attacks
- Unauthorized system access
- Denial-of-service attacks
- Cloud security incidents
- Third-party security breaches

## 3. Incident Response Team

| Role | Responsibility |
|---|---|
| Incident Response Coordinator | Coordinates response activities |
| IT Security Team | Investigates and analyzes incidents |
| IT Operations | Implements technical response and recovery |
| Privacy Lead | Coordinates personal data breach assessment |
| Legal and Compliance | Evaluates legal and regulatory obligations |
| Communications Lead | Coordinates authorized communications |
| Executive Management | Provides strategic decisions and resources |
Contact information and escalation channels shall be
maintained in a separate restricted contact directory.

## 4. Incident Severity Classification

| Severity | Description | Internal Escalation Target |
|---|---|---|
| SEV-1 Critical | Major disruption or significant data compromise | Immediately |
| SEV-2 High | Serious incident with substantial potential impact | Within 1 hour |
| SEV-3 Medium | Limited incident requiring investigation | Within 4 hours |
| SEV-4 Low | Minor security event with limited impact | Within 1 business day |
These are internal escalation targets and do not replace
statutory reporting deadlines.

## 5. Incident Response Process

### 5.1 Preparation

The organization shall maintain:
- Incident response procedures.
- Security monitoring capabilities.
- Current contact and escalation information.
- Appropriate investigation resources.
- Backup and recovery arrangements.
- Incident response training.

### 5.2 Detection and Analysis

Suspected incidents shall be reported through approved channels.
The Incident Response Team shall:
1. Record the initial report.
2. Validate whether a cybersecurity incident has occurred.
3. Identify affected systems and information.
4. Assess the potential business impact.
5. Assign an initial severity classification.
6. Escalate the incident according to its severity.
Severity shall be reassessed as additional information
becomes available.

### 5.3 Containment

Authorized personnel shall implement appropriate measures
to limit the spread and impact of the incident.
Containment measures may include:
- Isolating affected systems.
- Disabling compromised accounts.
- Revoking affected authentication credentials.
- Restricting malicious network activity.
- Temporarily suspending affected services.
Containment decisions shall consider business impact,
evidence preservation and the risk of further compromise.

### 5.4 Eradication

The Incident Response Team shall identify and address
the underlying cause of the incident.
Activities may include:
- Removing malicious software.
- Remediating exploited vulnerabilities.
- Correcting insecure configurations.
- Rotating compromised credentials.
- Reviewing related systems for compromise.

### 5.5 Recovery

Affected systems shall be restored through authorized
recovery procedures.
Before returning systems to production, the organization shall:
- Verify system and backup integrity.
- Confirm remediation of identified security weaknesses.
- Validate critical business functionality.
- Obtain appropriate recovery authorization.
- Monitor for recurring malicious activity.

### 5.6 Post-Incident Review

Following significant incidents, the organization shall
conduct a documented review addressing:
- Incident timeline.
- Root cause.
- Business and security impact.
- Effectiveness of response activities.
- Identified control weaknesses.
- Lessons learned.
- Corrective actions and assigned owners.
Corrective actions shall be tracked to completion.

## 6. Incident Reporting and Notification

### 6.1 Internal Reporting

Employees shall report actual or suspected cybersecurity
incidents immediately through approved reporting channels.
Employees shall not independently investigate incidents
or delete potentially relevant evidence.

### 6.2 GDPR Notification

Where an incident involves personal data, the Privacy Lead
shall coordinate an assessment of the breach.
Under GDPR Article 33, the controller shall notify the
competent supervisory authority without undue delay and,
where feasible, within 72 hours of becoming aware of a
personal data breach, unless the breach is unlikely to
result in a risk to individuals' rights and freedoms.
Where a breach is likely to result in a high risk to
individuals' rights and freedoms, affected individuals
shall be informed without undue delay, subject to the
exceptions established in GDPR Article 34.
Where acting as a processor, the organization shall notify
the relevant controller without undue delay after becoming
aware of a personal data breach.
All personal data breaches shall be documented.

### 6.3 Other Regulatory Notifications

Legal and Compliance shall assess applicable contractual,
sector-specific and regulatory notification obligations.
Where DORA applies, relevant ICT-related incidents shall
be classified and reported in accordance with applicable
DORA requirements and reporting deadlines.

## 7. Evidence Preservation

Relevant evidence shall be collected and preserved by
authorized personnel.
Evidence handling shall include:
- Documenting collection dates and responsible personnel.
- Protecting evidence against unauthorized modification.
- Maintaining appropriate chain-of-custody records.
- Restricting access to authorized individuals.
- Following applicable legal and retention requirements.

## 8. Communication

External communications shall be coordinated by authorized
management, legal and communications personnel.
Employees shall not disclose incident information externally
unless authorized or legally required.

## 9. Incident Documentation Template

| Field | Details |
|---|---|
| Incident ID | |
| Date and time detected | |
| Date and time of awareness | |
| Reported by | |
| Incident description | |
| Severity | |
| Affected assets | |
| Business impact | |
| Personal data affected | |
| Containment actions | |
| Eradication actions | |
| Recovery actions | |
| Notification decisions | |
| Evidence collected | |
| Root cause | |
| Lessons learned | |
| Assigned corrective actions | |
| Incident closure approval | |

## 10. Testing and Maintenance

Incident response procedures shall be tested through
tabletop exercises at least annually.
The plan shall be reviewed following significant incidents,
exercises and relevant organisational or regulatory changes.

## 11. Framework Alignment

- NIST CSF 2.0: DE.AE, RS.MA, RS.AN, RS.CO, RS.MI, RC.RP
- ISO/IEC 27001 Annex A: 5.24 through 5.28
- CIS Controls v8.1: Control 17
- GDPR: Articles 33 and 34
