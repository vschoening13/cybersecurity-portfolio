# Cybersecurity Risk Assessment

## Project Overview

This project simulates a cybersecurity risk assessment for a fictional financial services company.

## Organization

Sunshine Financial Services

- 30 employees
- Microsoft 365 cloud environment
- Company-managed laptops
- Customer financial information
- Cloud-based business applications

## What I'm Trying to Accomplish

For this project, I'm learning how to:

- Identify the important assets a company needs to protect.
- Understand common cybersecurity threats and weaknesses.
- Determine which risks could have the biggest impact on the business.
- Assign risk levels based on likelihood and impact.
- Recommend security measures to reduce those risks.
- Use the NIST Cybersecurity Framework to help guide my assessment.

## Framework

NIST Cybersecurity Framework 2.0

## Project Status

In Progress

## Disclaimer

This is a simulated educational project. No real company systems or customer information were accessed.

## Lesson 1 – Understanding Risk, Threats, and Vulnerabilities

### What I Learned

In this lesson, I learned the difference between a threat, a vulnerability, and a risk.

- **Threat:** Something that could cause harm, such as a cybercriminal.
- **Vulnerability:** A weakness an attacker could take advantage of, such as a weak employee password.
- **Risk:** The possibility that a threat could exploit a vulnerability and cause harm to the business.

### Example: Sunshine Financial Services

A weak employee password could allow a cybercriminal to access a company account and potentially obtain sensitive customer information.

An attacker could also use malicious software (malware) to collect information without the company immediately detecting it. Stolen customer information could be sold or shared online and potentially used for identity theft or fraud.

This could cause financial losses, damage the company's reputation, and make customers lose trust in the business.

### Recommended Security Controls

To reduce this risk, I would recommend:

1. Require employees to use long, unique passwords that are difficult to guess.
2. Enable multi-factor authentication (MFA) for company accounts, especially email and Microsoft 365.
3. Require password changes when there is evidence that a password has been compromised.
4. Provide employees with security awareness training.

### Understanding Preventive Controls

MFA is an example of a preventive security control. If an attacker obtains an employee's password but cannot complete the second verification step, access can be denied.

I learned that preventive controls help stop security incidents before they happen.

### What I Took Away From This Lesson

I learned that cybersecurity problems can have a much bigger impact on a business than just someone accessing a computer. A weak password could eventually lead to exposed customer information, financial losses, and damage to the company's reputation.

I also learned that GRC involves identifying risks and recommending security measures to help protect the business.

### Lesson 2 – Identifying Important Assets

I identified employee laptops as an important company asset because they can provide access to company systems and sensitive information.

If a laptop is lost or stolen, someone could potentially use it to access company accounts, email, files, or customer information.

One security measure I would recommend is having IT use remote device management to lock or wipe a missing laptop when appropriate. IT should also disable the employee's account or revoke active sessions if there is a possibility that the account has been compromised.

This helped me understand that protecting company equipment is also important for protecting the information and systems connected to it.

### Asset Ownership and Accountability

I believe the business owner should make sure there is a clear structure for protecting customer financial information. The owner cannot handle every security responsibility personally, so tasks need to be delegated to the appropriate people or departments.

For example, IT can manage technical security measures such as access controls, MFA, and device protection. Employees are responsible for following company security policies and protecting their accounts.

Management should make sure responsibilities are assigned and that someone is accountable for the overall protection of company information.

I learned that delegating responsibilities does not mean giving up accountability.

### Responding to a Lost or Stolen Company Laptop

If an employee reports that their company laptop has been stolen, IT should respond as quickly as possible.

The company should report the incident, revoke access to company accounts if necessary, and use remote device-management tools to lock or wipe the laptop when appropriate.

The company should also investigate whether sensitive customer information or other company data may have been exposed.

I learned that protecting an asset also means having a plan for what to do when that asset is lost, stolen, or compromised.

## Lesson 3 – Identifying and Prioritizing Risk

### Understanding Risk

For this exercise, I looked at three situations that could affect Sunshine Financial Services:

- An employee loses a company laptop containing customer information.
- A cybercriminal gains access to a Microsoft 365 account using a stolen password.
- A company vehicle is stolen.

I chose the lost laptop as a serious cybersecurity risk because sensitive customer information could potentially be exposed. This could lead to financial fraud, damage to the company's reputation, and financial losses for both the company and its customers.

### Risk Scoring

I used a simple scale of 1 to 3 to evaluate the risk.

**Scenario:** An employee loses a laptop containing unencrypted customer financial information.

- **Likelihood: 2 – Medium.** Employees regularly take laptops outside the office, including public places such as coffee shops. This creates opportunities for devices to be lost or stolen.
- **Impact: 3 – High.** If the laptop is stolen, someone could potentially access sensitive customer information, leading to fraud and financial or reputational damage.

**Risk Score: 2 × 3 = 6 (out of 9).**

### Risk Reduction Recommendations

Some ways the company could reduce this risk include:

- Employees should never leave company laptops unattended in public places.
- Use full-disk encryption to protect information stored on laptops.
- Require multi-factor authentication to protect company accounts.
- Give IT the ability to remotely lock or wipe lost devices.

I learned that reducing risk means looking at both the likelihood of an incident happening and the impact it could have on the business.

### How Security Controls Affect Risk Priority

At first, I considered a lost company laptop the highest risk because it could expose sensitive customer information.

After considering full-disk encryption, I realized that the stolen Microsoft 365 password could become the higher priority. An attacker with a stolen password may be able to access company email, files, and customer information stored in the cloud.

This taught me that security controls can reduce certain risks, but they do not eliminate every risk. A company needs to look at what protections are already in place before deciding which risk needs attention first.

Containment means taking immediate steps to limit damage and prevent an incident from spreading or continuing.

### Using SIEM to Detect Suspicious Activity

I learned that a SIEM (Security Information and Event Management) system helps companies monitor activity across their systems and identify suspicious behavior.

For example, if an employee normally downloads a few files each day but suddenly downloads 2,000 customer records, this could be a sign of suspicious activity.

A SIEM tool such as Splunk can collect and analyze system logs and generate alerts when activity matches configured detection rules.

This could help Sunshine Financial Services identify unusual downloads, investigate possible data theft, and respond before more information is exposed.

**What I learned:** Security teams need to monitor activity, not just protect accounts with passwords and MFA. Detecting unusual behavior is another important part of protecting company information.

### Phishing-Resistant Authentication

During this exercise, I examined how stolen employee credentials could lead to unauthorized access to Microsoft 365 and sensitive customer information.

Traditional passwords and SMS verification provide some protection, but they can still be vulnerable to phishing and other credential-based attacks.

For an organization such as Sunshine Financial Services, phishing-resistant multi-factor authentication (MFA), such as FIDO2 security keys, provides stronger protection against credential theft.

This control helps reduce the likelihood of unauthorized account access and protects sensitive customer financial information.

A successful account compromise could expose customer records and result in financial fraud, regulatory consequences, reputational damage, and loss of customer trust.

### Risk Treatment and Security Control Justification

Sunshine Financial Services should maintain phishing-resistant MFA using FIDO2 security keys rather than reverting to password-only or SMS-based authentication.

Although employees may find security keys less convenient, protecting customer financial information must remain a priority. Weakening authentication requirements could increase the likelihood of unauthorized access to company systems and sensitive customer records.

A successful account compromise could result in financial losses, regulatory consequences, reputational damage, and loss of customer trust.

Implementing FIDO2 does not eliminate the risk of account compromise, but it significantly strengthens the company's authentication security and reduces exposure to credential-based attacks.

### Risk Acceptance and Management Accountability

If management decides not to implement FIDO2 authentication, the decision should be formally documented as a risk acceptance.

The GRC analyst should communicate the potential consequences of this decision, including unauthorized account access, exposure of sensitive customer information, financial losses, and reputational damage.

Management must formally approve the risk acceptance, with a designated risk owner responsible for the decision. The risk should remain documented in the risk register and be reviewed periodically to determine whether additional security controls are necessary.

Alternative security measures, such as authenticator-based MFA, access restrictions, and SIEM monitoring, should also be considered to reduce the remaining exposure.

Risk acceptance does not eliminate the risk. It establishes that management understands and formally accepts the potential consequences.

### Risk Ownership and Approval

The IT Department is responsible for implementing and evaluating technical security controls and providing input on their effectiveness.

The GRC analyst documents the risk assessment, evaluates the remaining exposure, and communicates recommendations to management.

Management, or the formally designated risk owner, is responsible for approving risk acceptance and determining whether the residual risk falls within the organization's risk tolerance.

### Measuring Security Control Effectiveness

Security control implementation should be supported by testing and documented evidence. Employee enrollment alone does not demonstrate that FIDO2 authentication is operating effectively.

For Sunshine Financial Services, the IT Department should verify that:

- Eligible employees are enrolled in FIDO2 authentication.
- Authentication successfully requires the registered security key.
- Password-only access is restricted according to company policy.
- Authentication logs are reviewed for failures and suspicious activity.
- Exceptions and failed tests are documented and addressed.

The GRC function should review the testing results and retain evidence to support the control effectiveness assessment.

A control should not be considered effective solely because it has been deployed. Its operation and ability to meet the intended security objective must also be evaluated.

### Control Testing and Identifying Deficiencies

During a simulated control assessment, IT identified that 10 employees could access Microsoft 365 without completing the required second authentication factor.

This indicates that FIDO2 authentication is only partially effective because the control is not consistently enforced across all applicable accounts.

The finding should be documented and assigned to IT for remediation. IT should investigate the configuration or enrollment issue, correct the weakness, and retest the affected accounts.

The GRC function should track the remediation and retain testing evidence to verify that the control is operating as intended.

### Remediation Validation and Finding Closure

After IT corrects the FIDO2 enforcement issue, the control must be retested before the finding can be closed.

The GRC function should verify that all 10 previously affected accounts now require the appropriate authentication factor. Authentication logs and test results should be reviewed as evidence of remediation.

Once testing confirms that the weakness has been corrected, the control effectiveness assessment can be updated and the finding formally closed.

Remediation should be supported by evidence rather than relying solely on confirmation from the IT Department.

### Remediation Tracking and Escalation

If the IT Department fails to remediate a security control deficiency within the approved timeframe, the GRC function should document the missed deadline and escalate the issue to the designated risk owner and management.

The escalation should include the reason for the delay, the potential business impact, and the continued exposure created by the unresolved finding.

A revised remediation timeline should be established, along with any temporary security measures needed to reduce risk while the issue remains open.

Management is responsible for addressing accountability and determining whether additional action is necessary. The GRC function should continue tracking the finding until remediation has been tested and verified.

### Compensating Controls and Temporary Risk Reduction

When a required security control cannot be fully enforced immediately, an organization should implement compensating controls to reduce exposure while permanent remediation is underway.

For the simulated FIDO2 MFA deficiency, potential temporary measures include:

- Enforcing authenticator-app MFA for affected accounts until FIDO2 enrollment and enforcement are completed.
- Requiring long, unique passwords and blocking known-compromised credentials.
- Restricting access to sensitive resources and limiting user permissions based on job responsibilities.
- Increasing monitoring of authentication activity and unusual account behavior.

These measures reduce risk but do not provide the same phishing resistance as properly enforced FIDO2 authentication. The deficiency should remain open until the permanent control is implemented, tested, and verified.

### Evidence Collection and Finding Closure

Control remediation must be supported by objective evidence before a security finding can be closed. Verbal confirmation from an IT department is not sufficient to demonstrate that a security control is operating effectively.

For the simulated FIDO2 MFA finding, the GRC analyst should request and review:

- Authentication policy configuration demonstrating FIDO2 enforcement.
- User enrollment records confirming all affected accounts are enrolled.
- Authentication logs showing successful FIDO2 authentication.
- Test results demonstrating that access requirements are enforced.
- Documentation of exceptions and unresolved deficiencies.

The GRC analyst evaluates the evidence, documents the validation results, and recommends closure when the control meets its security objective. Final approval follows the organization's established finding-closure and risk-acceptance procedures.

### NIST SP 800-53 Access Control — Account Management and Least Privilege

The simulated assessment of Sunshine Financial Services identified the importance of managing employee access throughout the account lifecycle.

Account management practices should include:
- Creating accounts through an authorized process.
- Reviewing and modifying permissions when employees change roles.
- Disabling accounts promptly when employment ends.
- Revoking active sessions and reviewing associated access.
- Maintaining evidence of account changes and approvals.

The principle of least privilege (AC-6) requires users to receive only the access necessary to perform their assigned responsibilities.

For example, when an employee transfers from Finance to Marketing, access to customer payment information should be removed unless a documented business need justifies continued access.

### Access Review and Least Privilege Assessment

During a simulated access review at Sunshine Financial Services, 12 employees were identified as having permissions beyond their documented job requirements for customer payment information.

The finding represents a potential violation of the principle of least privilege (NIST SP 800-53 Rev. 5, AC-6).

Recommended actions include:

- Document affected accounts and excessive permissions.
- Assess the sensitivity of accessible information and potential business impact.
- Coordinate with IT and management to determine appropriate access levels.
- Obtain approval for permission changes.
- Retest access to verify that unnecessary permissions have been removed.
- Retain evidence of remediation and validation.

The GRC analyst documents the deficiency, evaluates risk, tracks corrective actions, and validates remediation evidence.
