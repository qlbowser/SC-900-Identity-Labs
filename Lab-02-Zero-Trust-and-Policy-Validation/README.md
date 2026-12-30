# Lab 02 – Zero Trust & Policy Validation

## Overview

In this lab, I used Microsoft Entra ID to configure and validate a Conditional Access policy that targets a standard employee account and excludes emergency access administrators. I tested the policy in report-only mode before enforcement, following least-privilege and Zero Trust principles.

## Objectives

- Provision a standard user and assign an Entra ID P1 license.
- Scope Conditional Access to a security group and exclude emergency access accounts.
- Require phishing-resistant authentication strength.
- Validate policy behavior using What If simulations and actual sign-in logs.

## Environment

Microsoft Entra ID | Entra ID P1 trial | Microsoft Entra admin center | Microsoft 365 admin center

## Lab Walkthrough

### 1. Standard user provisioning

I created UserC as a standard member account with no administrative roles, following the principle of least privilege.

![Standard user provisioning](images/01-UserC-Standard-User-Provisioning.jpg)

### 2. Entra ID P1 license assignment

I assigned a P1 trial license to UserC through the Microsoft 365 admin center to enable Conditional Access capabilities for the test account.

![Entra ID P1 license assignment](images/02-UserC-Entra-P1-License-Assignment.jpg)

### 3. Zero Trust security group

I created the assigned security group `CA-Zero-Trust-Test-Users` and verified UserC was its only direct member.

![Security group membership](images/03-Zero-Trust-Security-Group-Membership.jpg)

### 4. Conditional Access policy inclusion

I configured `CA-01-Zero-Trust-Phishing-Resistant-MFA` to include the test security group and target all resources.

![Test group inclusion](images/04a-Conditional-Access-Test-Group-Inclusion.jpg)

### 5. Emergency access group exclusion

I explicitly excluded the Emergency Access Accounts group to preserve emergency administrative access and reduce the risk of lockouts.

![Emergency group exclusion](images/04b-Conditional-Access-Emergency-Group-Exclusion.jpg)

### 6. Phishing-resistant authentication strength

I configured the Grant access control to require the built-in Phishing-resistant MFA authentication strength.

![Authentication strength](images/05-Phishing-Resistant-MFA-Authentication-Strength.jpg)

### 7. Report-only policy creation

I created the policy in report-only mode and verified its state. This allowed evaluation without enforcing the new requirement. Existing security defaults were not disabled.

![Report-only policy created](images/06-Conditional-Access-Policy-Report-Only.jpg)

### 8. What If validation – standard employee

I simulated a Microsoft Forms sign-in for UserC using Windows and a browser. The What If tool confirmed that the policy would apply and require phishing-resistant MFA. The simulated location used an example IP address, not my real IP address.

![UserC What If evaluation](images/07-UserC-What-If-Policy-Applies.jpg)

### 9. What If validation – emergency administrator

I repeated the same simulation for UserA. The policy did not apply because of its users and groups configuration, confirming that the emergency account was outside the intended policy scope.

![UserA What If evaluation](images/08-UserA-What-If-Policy-Exclusion.jpg)

### 10. Actual sign-in log validation

I signed in as UserC and reviewed the successful My Profile sign-in event (error code 0) in Microsoft Entra. The Report-only tab recorded **User action required** for the authentication-strength policy, meaning additional authentication would be required under enforcement. The sign-in was not blocked by this report-only policy.

![Actual sign-in report-only evaluation](images/09-UserC-Sign-In-Report-Only-Evaluation.jpg)

## Validation Results

| Test | Result |
|---|---|
| UserC — included employee | Policy applies |
| UserA — emergency administrator | Policy does not apply (users and groups) |
| UserC — actual sign-in | Successful |
| Report-only policy evaluation | User action required |

## IAM Relevance

This lab demonstrates how an IAM administrator can use targeted Conditional Access policies to verify explicitly, protect emergency access, and audit authentication requirements before enforcing them.

**Skills demonstrated:** Microsoft Entra ID, Zero Trust, least privilege, user provisioning, license assignment, security groups, Conditional Access, phishing-resistant MFA, What If analysis, and sign-in log review.

## Status

**Lab completed — policy validated in report-only mode. Live enforcement was not enabled or tested.**

*Screenshots are redacted to protect tenant and account information.*
