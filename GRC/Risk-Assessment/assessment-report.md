# GRC Security Assessment Report

## Sunshine Financial Services

### 1. Executive Summary

A simulated security assessment was conducted for Sunshine Financial Services, a fictional organization with 30 employees. The assessment focused on account management, access control, remote access security, and the use of external systems.

The assessment identified four security control deficiencies that could increase the organization's exposure to unauthorized access and potential disclosure of customer information.

The findings included:

1. Five former employees retained active Microsoft 365 accounts.
2. Twelve employees had excessive access to customer payment records.
3. Remote access to company systems was permitted without multifactor authentication (MFA).
4. Customer records were uploaded to an employee's personal cloud storage account.

These findings indicate opportunities to strengthen account lifecycle management, enforce least privilege, improve remote access security, and restrict unauthorized use of external systems.

Recommended corrective actions include implementing a formal employee offboarding process, reviewing user permissions, requiring MFA for remote access, and establishing controls for external cloud storage.

The assessment uses selected NIST SP 800-53 Rev. 5 controls to organize and evaluate the identified deficiencies. Management should oversee remediation, while the IT Department implements technical corrective actions. Findings should remain open until remediation has been tested and supporting evidence has been documented.

### 2. Assessment Scope and Methodology

#### Assessment Scope

The simulated assessment focused on selected security practices at Sunshine Financial Services, a fictional organization with 30 employees.

The review included the following areas:

- Microsoft 365 account management and employee offboarding.
- User permissions and access to customer payment records.
- Remote access security and multifactor authentication.
- Employee use of external systems and personal cloud storage.

The assessment focused on identifying weaknesses that could affect the confidentiality, integrity, and availability of organizational information.

#### Assessment Methodology

The assessment used a scenario-based review approach to identify security deficiencies and evaluate their potential impact.

The following activities were performed:

1. Reviewed simulated audit findings and identified affected assets.
2. Identified relevant threats and vulnerabilities.
3. Mapped findings to applicable NIST SP 800-53 Rev. 5 controls.
4. Evaluated potential security and business impacts.
5. Developed recommended corrective actions.
6. Identified validation steps and evidence needed to verify remediation.

**Assessment Limitation:** This was a simulated portfolio exercise. No actual Sunshine Financial Services systems, employee accounts, or customer records were accessed or tested. Findings and scenarios were developed for educational purposes.

### 3. Assessment Findings

#### Finding F-001: Active Accounts for Former Employees

- **Risk Rating:** High
- **Affected Asset:** Microsoft 365 Accounts
- **NIST Control:** AC-2 — Account Management
- **Observation:** Five former employees retained active Microsoft 365 accounts.
- **Risk:** Active accounts belonging to former employees could allow unauthorized access to company email, files, and customer information.
- **Recommendation:** Establish a formal offboarding process requiring prompt account disablement and revocation of active sessions when employment ends.
- **Validation:** Review account status and authentication logs to confirm former employee accounts are disabled and active sessions are revoked.

#### Finding F-002: Excessive Access to Customer Payment Records

**Condition:** Twelve employees had access to customer payment records beyond their documented job responsibilities.

**Criteria:** NIST SP 800-53 Rev. 5, AC-6 — Least Privilege, requires organizations to limit access to the minimum necessary to perform assigned duties.

**Cause:** User permissions may not have been consistently reviewed or adjusted when employee responsibilities changed. Further investigation is required to confirm the root cause.

**Impact:** Excessive permissions increase the risk of unauthorized viewing, modification, or disclosure of sensitive customer payment information.

**Recommendation:** Conduct a formal access review, remove unnecessary permissions, and establish periodic access recertification to ensure access remains aligned with job responsibilities.

**Validation:** Review updated permissions and test user access to confirm that only authorized employees can access customer payment records.

#### Finding F-003: Remote Access Without Multifactor Authentication

**Condition:** Remote access to company systems was permitted without requiring multifactor authentication (MFA).

**Criteria:** NIST SP 800-53 Rev. 5, AC-17 — Remote Access, addresses the security requirements for controlling and monitoring remote connections to organizational systems.

**Cause:** Remote access authentication settings may not have been configured to enforce MFA consistently. Further investigation is required to confirm the configuration gap.

**Impact:** Stolen or compromised employee credentials could be used to gain unauthorized remote access to company systems, potentially exposing sensitive business and customer information.

**Recommendation:** Require MFA for remote access and prioritize phishing-resistant authentication, such as FIDO2 security keys, where supported. Review remote access policies and authentication configurations.

**Validation:** Test remote sign-ins and review authentication logs and configuration settings to confirm that MFA is consistently enforced.

#### Finding F-004: Unauthorized Use of Personal Cloud Storage

**Condition:** An employee uploaded customer records to a personal cloud storage account that was not authorized or managed by the organization.

**Criteria:** NIST SP 800-53 Rev. 5, AC-20 — Use of External Systems, addresses organizational requirements for using external systems to access, process, or store organizational information.

**Cause:** Organizational restrictions on external cloud storage may not have been adequately communicated or technically enforced. Further investigation is required to confirm the root cause.

**Impact:** Customer information stored outside approved organizational systems could be exposed to unauthorized individuals, resulting in potential data disclosure, privacy concerns, and reputational damage.

**Recommendation:** Restrict unauthorized personal cloud storage, establish approved methods for handling and sharing customer information, and investigate the uploaded records to determine whether sensitive information was exposed.

**Validation:** Review cloud access policies, available audit logs, and data-sharing configurations. Verify that unauthorized external storage is restricted and that appropriate remediation has been completed.

**Note:** Risk ratings are preliminary judgments for this simulated exercise. A real assessment would validate them using documented likelihood, impact, existing controls, and organizational risk criteria.

### 4. Remediation Priorities and Management Action Plan

The following corrective actions are recommended to address the four identified security deficiencies. Priorities are preliminary and should be confirmed by management based on business impact, likelihood, and available resources.

| Finding | Priority | Recommended Action | Responsible Department |
|---|---|---|---|
| F-001 | High | Disable former employee accounts and revoke active sessions. Establish a formal offboarding procedure. | IT Department |
| F-002 | High | Review user permissions and remove access that is not required for assigned job responsibilities. | IT Department |
| F-003 | High | Enforce MFA for remote access and prioritize phishing-resistant authentication. | IT Department |
| F-004 | High | Restrict unauthorized personal cloud storage and investigate the handling of customer records. | IT Department and Management |

#### Management Oversight

Management is responsible for overseeing remediation efforts, assigning resources, and ensuring that identified risks are addressed within approved timeframes.

The IT Department is responsible for implementing technical corrective actions and providing evidence that security controls are operating as intended.

The GRC function is responsible for tracking findings, monitoring remediation progress, reviewing supporting evidence, and communicating unresolved risks to management.

#### Remediation Validation

Corrective actions should not be considered complete solely because a configuration change or policy update has been implemented.

Each finding must undergo validation to confirm that the corrective action addresses the identified deficiency.

Validation activities may include:

- Reviewing account status and authentication logs.
- Testing user permissions.
- Verifying MFA enforcement.
- Reviewing cloud access restrictions and available audit evidence.

Findings should remain open until remediation has been validated and supporting evidence has been documented.

If remediation deadlines are missed, the issue should be escalated to the designated risk owner for review and a revised action plan.

### 5. Conclusion

The simulated assessment identified four security control deficiencies affecting account management, access permissions, remote access security, and the handling of customer information.

The findings demonstrate the importance of maintaining accurate account inventories, enforcing least privilege, requiring strong authentication, and controlling the use of external systems.

Implementing the recommended corrective actions will help Sunshine Financial Services reduce the likelihood of unauthorized access and improve the protection of customer information.

Management should oversee remediation activities and ensure that identified risks are addressed within established timeframes. The GRC function should continue tracking findings, reviewing evidence, and validating corrective actions before closing assessment items.

This assessment demonstrates how selected NIST SP 800-53 Rev. 5 controls can be applied to identify security weaknesses, document risk, recommend corrective actions, and support ongoing security governance.

**Assessment Status:** Simulated assessment completed. Remediation recommendations documented. Technical remediation and validation have not been performed against a real environment.

### F-001: Active Accounts for Former Employees

Five former employees retained active Microsoft 365 accounts after leaving Sunshine Financial Services.
- NIST Control: AC-2 — Account Management
- Condition: Five former employees still had active Microsoft 365 accounts.
- Criteria: Accounts must be managed throughout their lifecycle, including disabling them when employees leave.
- Cause: The offboarding process may not consistently disable accounts.
- Impact: Former employees could potentially access company email, files, and customer information.
- Recommendation: Establish a formal offboarding process to promptly disable accounts and revoke active sessions.
- Validation: Review account status and authentication logs to verify accounts are disabled and sessions revoked.

#### Finding F-002: Excessive Access to Customer Payment Records

**Condition:** Twelve employees had access to customer payment records beyond their documented job responsibilities.

**Criteria:** NIST SP 800-53 Rev. 5, AC-6 — Least Privilege, requires organizations to limit access to the minimum necessary to perform assigned duties.

**Cause:** User permissions may not have been consistently reviewed or adjusted when employee responsibilities changed. Further investigation is required to confirm the root cause.

**Impact:** Excessive permissions increase the risk of unauthorized viewing, modification, or disclosure of sensitive customer payment information.

**Recommendation:** Conduct a formal access review, remove unnecessary permissions, and establish periodic access recertification to ensure access remains aligned with job responsibilities.

**Validation:** Review updated permissions and test user access to confirm that only authorized employees can access customer payment records.
