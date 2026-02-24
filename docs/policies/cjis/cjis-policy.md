# CJIS Security Policy and Procedures

**Version:** 1.0
**Effective Date:** YYYY-MM-DD
**Next Review Date:** YYYY-MM-DD
**Approval Date:** YYYY-MM-DD
**Document Owner:** <document-owner-role>
**Approved By:** <approver-role-1>; <approver-role-2>
**Classification:** Internal Use

## 1. Purpose

This policy establishes Organization Name requirements for protecting Criminal Justice Information (CJI) and Criminal History Record Information (CHRI) in alignment with FBI CJIS and FDLE requirements.

Objectives:

- Protect confidentiality, integrity, and availability of CJI/CHRI.
- Define mandatory controls for access, use, dissemination, retention, and monitoring.
- Establish clear governance roles, reporting paths, and review cadence.
- Maintain audit readiness for FDLE and FBI CJIS assessments.

## 2. Scope

This policy applies to:

- All organization personnel, contractors, vendors, volunteers, and affiliates with logical or physical access to CJI.
- All systems, applications, networks, cloud services, storage locations, and communication channels that process, store, transmit, or provide access to CJI/CHRI.
- All agency-managed and partner-managed services operating under organizational CJIS information exchange agreements.

## 3. Authority and Source References

This policy is derived from and subordinate to controlling CJIS authorities.

Primary authorities:

- FBI CJIS Security Policy (current approved version)
- FDLE CJIS Agency User Agreement and associated requirements
- FCIC/NCIC and related state/federal operational manuals

Internal source artifacts used to draft and finalize this policy:

- `<private-resources-repo>/docs/resources/CJIS/CJIS-Security-Policy-v6-0.pdf`
- `<private-resources-repo>/docs/resources/CJIS-UA-Requirements-Document-2-3.pdf`
- `<private-resources-repo>/docs/resources/CJIS/Awareness-and-Training-Policy-Template.pdf`

If this document conflicts with controlling authorities, the controlling authority prevails.

## 4. Governance and Roles

### 4.1 Leadership

- **IT Manager / Security Leadership:** Owns policy implementation and annual review.
- **CJIS Security Point of Contact (local):** Coordinates compliance activities, audits, and corrective actions.
- **Management:** Ensures mission and operational teams comply with policy.

### 4.2 Operational Roles

- **LASO/FAC-equivalent roles (where assigned):** Training oversight, access governance, and compliance tracking.
- **System Owners / Administrators:** Implement and maintain technical controls.
- **Supervisors:** Enforce completion of required training and procedures.
- **Users:** Use CJIS systems only for authorized criminal justice purposes.

### 4.3 External and Interagency Roles

- **FDLE/CSA oversight roles:** Audit, compliance validation, and sanction authority.
- **Service providers / interfacing agencies:** Must operate under documented agreements and CJIS Security Addendum requirements where applicable.

## 5. CJIS Policy Requirements

### 5.1 Information Exchange and Agreements

- CJI exchange shall occur only under documented agreements that define security responsibilities.
- Interagency, contractor, and service-provider agreements shall include CJIS security requirements and incident/reporting obligations.
- Changes to service providers or hosted services require documented risk review before implementation.

### 5.2 Authorized Use, Access Control, and Least Privilege

- Access to CJIS systems is restricted to authorized criminal justice purposes.
- Access shall be role-based, least-privilege, and approved by designated authority.
- Privileged access shall use dedicated administrative accounts and heightened controls.
- Accounts shall be provisioned, reviewed, and removed through documented lifecycle procedures.
- Misuse (sustained/confirmed) shall be documented and reported per FDLE/CJIS requirements.

### 5.3 Identification, Authentication, and Session Security

- Multi-factor authentication is required for access to CJIS-relevant systems and privileged functions.
- Legacy authentication methods without modern controls shall be blocked or explicitly risk-approved.
- Session controls (timeouts, device lock, termination) shall be enforced for CJIS access sessions.

### 5.4 Awareness, Literacy, and Role-Based Training

- Security awareness training is required before unescorted access to CJIS environments.
- Training is required at least annually and whenever major policy or threat changes occur.
- Role-based CJIS training shall be provided for personnel with specialized duties.
- Training records shall be retained in accordance with CJIS/FDLE requirements and audit expectations.

### 5.5 Audit and Accountability

- CJIS-relevant activities shall be logged, protected, and reviewed on a defined cadence.
- Audit logs must be retained for the required minimum period defined by controlling standards and agreements.
- Logging failures, anomalous events, and suspected unauthorized access must trigger response workflows.
- Dissemination of CJIS/CHRI data must maintain traceable records.

### 5.6 Configuration and Change Management

- Security-impacting changes require documented change control, testing, and approval.
- Emergency changes must be documented and reviewed after implementation.
- Baseline configuration and security setting standards shall be maintained for CJIS systems.

### 5.7 Incident Reporting and Response

- Suspected or confirmed CJIS security incidents must be reported immediately through designated channels.
- Incident response procedures shall include detection, triage, containment, eradication, recovery, and post-incident review.
- Required notifications to external oversight bodies shall follow mandated timelines.
- Evidence handling shall preserve forensic integrity and chain-of-custody requirements.

### 5.8 CJI/CHRI Handling, Dissemination, and Retention

- CJI/CHRI shall only be accessed, used, and disseminated for authorized purposes.
- CHRI retention and disposal must comply with legal and policy requirements.
- Secondary storage of CHRI outside authorized systems is prohibited unless explicitly authorized.
- Public records requests involving CJIS-regulated information require coordination with designated compliance/legal authorities.

### 5.9 Encryption and Data Protection

- CJI shall be protected in transit and at rest using approved cryptographic controls.
- Data loss prevention, classification, and access restrictions shall be implemented for CJIS-relevant content repositories.
- Unmanaged or non-compliant devices shall be restricted from CJIS content where feasible.

### 5.10 Mobile, Media, and Remote Access

- Mobile and remote access to CJI shall follow approved control requirements.
- Portable media use shall be restricted, controlled, and auditable.
- Wireless and external-system access must meet policy-defined authentication and encryption controls.

### 5.11 Vendor and Contractor Security

- Contractors with CJIS access must satisfy personnel screening, training, and contractual security obligations.
- Third-party service delivery must be monitored and reviewed for ongoing compliance.
- Contract changes impacting CJI must trigger security review.

### 5.12 Personnel and Physical Security

- Personnel with CJIS access must complete required screening and role-based authorization.
- Physical access to CJIS environments shall be controlled and monitored.
- Access termination and separation procedures shall include immediate revocation workflows.

## 6. Required Control Cadence

| Control Area | Minimum Cadence | Evidence Artifact |
| ------------ | --------------- | ----------------- |
| Access reviews (user/privileged) | Quarterly | Access review reports and approvals |
| Security awareness and CJIS training | Initial + Annual | Training completion records |
| Audit log review | Monthly | Log review checklist / ticket record |
| Policy/procedure review | Annual and post-incident | Approved revision history |
| Change control review | Per change; CAB cadence | Change requests and approvals |
| Incident response exercise | At least annual | Exercise report and lessons learned |
| Dissemination log spot-check | Periodic (manager-defined) | Audit sample and findings |

## 7. Compliance, Audits, and Enforcement

- The organization shall support routine and ad hoc compliance reviews by authorized oversight entities.
- Findings shall be documented, risk-ranked, assigned, and tracked to closure.
- Control deficiencies shall be tracked in POA&M artifacts under `docs/policies/compliance/poam.md`.
- Violations may result in access suspension, disciplinary action, or escalation per agency policy.

## 8. Exceptions and Risk Acceptance

- Exceptions to this policy require documented business justification, compensating controls, and written approval by designated leadership.
- Time-bound exceptions must include expiration date and remediation plan.
- Accepted risks shall be recorded in compliance tracking artifacts.

## 9. Related Internal Documentation

- `docs/policies/cjis/README.md`
- `docs/policies/cjis/procedures/access-control-procedure.md`
- `docs/policies/cjis/procedures/audit-and-accountability-procedure.md`
- `docs/policies/cjis/procedures/incident-response-procedure.md`
- `docs/policies/isc/dissemination-log-sop.md`
- `docs/policies/it/it-managers-handbook.md`
- `docs/policies/it/change-management-policy.md`
- `docs/technology/infrastructure/conditional-access-policies.md`
- `docs/technology/infrastructure/security-compliance-center.md`
- `docs/policies/compliance/fisma-moderate-baseline.md`
- `docs/policies/compliance/nist-csf-profile.md`
- `docs/policies/compliance/evidence-index.md`

## 10. Section-to-Control Mapping (CJIS v6.0)

The table below maps each policy section in this document to specific CJIS v6.0 policy areas and control IDs.

| This Policy Section | CJIS v6.0 Reference | Primary Control IDs |
| ------------------- | ------------------- | ------------------- |
| 5.1 Information Exchange and Agreements | Policy Area 1 (5.1.1, 5.1.2, 5.1.2.1) | CA-3 |
| 5.2 Authorized Use, Access Control, and Least Privilege | Access Control (AC) | AC-1, AC-2, AC-3, AC-6, AC-17, AC-18, AC-19, AC-20, AC-21 |
| 5.3 Identification, Authentication, and Session Security | Identification and Authentication (IA), Access Control (AC) | IA-1, IA-2, IA-5, IA-8, AC-7, AC-11, AC-12 |
| 5.4 Awareness, Literacy, and Role-Based Training | Awareness and Training (AT), Incident Response (IR) | AT-1, AT-2, AT-3, AT-4, IR-2 |
| 5.5 Audit and Accountability | Audit and Accountability (AU) | AU-1, AU-2, AU-3, AU-6, AU-9, AU-11, AU-12 |
| 5.6 Configuration and Change Management | Configuration Management (CM), Assessment/Monitoring (CA) | CM-1, CM-2, CM-3, CM-4, CM-5, CM-6, CM-8, CA-7 |
| 5.7 Incident Reporting and Response | Incident Response (IR) | IR-1, IR-2, IR-4, IR-5, IR-6, IR-8 |
| 5.8 CJI/CHRI Handling, Dissemination, and Retention | CHRI handling/dissemination requirements (Section 4.2), Media Protection (MP), Audit retention (AU) | AC-21, AU-11, MP-2, MP-4, MP-5 |
| 5.9 Encryption and Data Protection | System and Communications Protection (SC) | SC-8, SC-12, SC-13 |
| 5.10 Mobile, Media, and Remote Access | Policy Area 20 (Mobile Devices), AC, MP | AC-17, AC-18, AC-19, AC-20, MP-2, MP-4, MP-5 |
| 5.11 Vendor and Contractor Security | Policy Area 1 agreements, Personnel Security (PS) | PS-2, PS-3, PS-6 |
| 5.12 Personnel and Physical Security | Physical and Environmental Protection (PE), Personnel Security (PS) | PE-1, PE-2, PE-3, PE-6, PS-1, PS-2, PS-3, PS-4, PS-5, PS-6 |
| 6 Required Control Cadence | Assessment/Monitoring and POA&M management | CA-5, CA-7, AU-6, AT-3 |
| 7 Compliance, Audits, and Enforcement | Control assessments and monitoring | CA-2, CA-5, CA-7 |
| 8 Exceptions and Risk Acceptance | Risk and authorization governance | CA-6, RA-1, RA-2 |

## 11. Approval Record

| Approver | Role | Approval Date |
| -------- | ---- | ------------- |
| `<approver-name-1>` | `<approver-role-1>` | YYYY-MM-DD |
| `<approver-name-2>` | `<approver-role-2>` | YYYY-MM-DD |

## 12. Revision History

| Version | Date | Change Summary | Author/Owner |
| ------- | ---- | -------------- | ------------ |
| 1.0 | YYYY-MM-DD | Finalized policy with control mapping appendix and approval record | `<document-owner-role>` |
| 0.9 | YYYY-MM-DD | Initial draft replacing IRP-only stub with comprehensive CJIS policy baseline | IT Manager / CJIS Security Officer Delegate |
