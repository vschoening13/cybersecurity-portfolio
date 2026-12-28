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
