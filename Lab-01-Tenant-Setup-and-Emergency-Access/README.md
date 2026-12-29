# Lab 01 – Microsoft Entra ID Tenant Setup and Emergency Access

## Overview

I established a dedicated Microsoft 365 Business Premium training tenant, secured my primary administrator account, and configured two cloud-only emergency access accounts. I then tested passwordless sign-in and reviewed Microsoft Entra sign-in logs.

**Date:** December 29, 2026

## Objectives

- Verify Microsoft Entra ID P1 and administrative roles.
- Configure a dedicated emergency access security group.
- Register phishing-resistant passkeys using Temporary Access Pass (TAP).
- Test sign-in and review identity activity logs.

## Environment

- Microsoft Entra admin center
- Microsoft 365 Business Premium training tenant
- Microsoft Authenticator and Windows Hello
- Dedicated lab administrator and two emergency access accounts

---

# Lab Walkthrough

## 1. Establish and secure the lab tenant

I purchased a monthly Microsoft 365 Business Premium subscription for an independent training environment. I registered multifactor authentication for my primary administrator and verified the Global Administrator role.

![Primary administrator role](images/01-primary-admin-role.jpg)

*Figure 1: Global Administrator role verified in the Microsoft 365 admin center.*

I then checked the Microsoft Entra tenant overview to verify the Entra ID P1 license.

![Microsoft Entra ID P1 license](images/02-entra-p1-license.jpg)

*Figure 2: Tenant overview confirming Microsoft Entra ID P1.*

---

## 2. Create the first emergency access account

I created a cloud-only member account reserved for emergency access, assigned the Global Administrator directory role directly, and verified its assignment.

![First emergency access administrator role](images/03-first-emergency-admin-role.jpg)

*Figure 3: Direct Global Administrator role assignment for the first emergency access account.*

---

## 3. Configure the passkey policy

I created a device-bound Windows Hello passkey profile with key restrictions and enabled self-service setup. Attestation enforcement was not enabled in this training profile.

![Windows Hello passkey profile](images/04-passkey-profile.jpg)

*Figure 4: Saved Windows Hello passkey profile with device-bound credentials.*

I created an Emergency Access Accounts security group and targeted it with the new profile, keeping the existing default passkey profile. Profiles are evaluated independently; the added profile does not override the default profile.

![Passkey policy target assignment](images/05-passkey-policy-target.jpg)

*Figure 5: Passkey policy targeting the emergency access security group.*

---

## 4. Bootstrap and register a passkey

I issued a one-time Temporary Access Pass for the first emergency account, signed in to Security Info, and registered a device-bound Windows Hello passkey. I tested signing in with my Windows Hello PIN.

![First passkey registered](images/06-first-passkey-registration.jpg)

*Figure 6: Security Info displaying the registered device-bound Windows Hello passkey.*

---

## 5. Configure the second emergency access account

I created a second cloud-only emergency access account, assigned it the Global Administrator role, and added it to the same dedicated security group.

![Second emergency administrator role](images/07-second-emergency-admin-role.jpg)

*Figure 7: Verified direct Global Administrator role for the second emergency access account.*

I issued another one-time TAP, registered the second passkey, and verified that the passkey was usable and FIDO2 was the system-preferred MFA method. The TAP was marked as used.

![Second passkey and TAP verification](images/08-second-passkey-and-used-tap.jpg)

*Figure 8: The registered passkey is usable and the one-time TAP is consumed.*

---

## 6. Validate sign-ins

I tested Windows Hello PIN authentication for both accounts and accessed the Entra admin center. Successful interactive sign-in records were visible for both users.

![Successful interactive sign-ins](images/09-successful-sign-ins.jpg)

*Figure 9: Successful sign-ins to My Signins and Azure Portal for the second emergency access account.*

The second account's detailed authentication method had not yet populated when I reviewed its latest successful sign-in. The successful events and registered passkeys are verified, but the exact FIDO2 method for that event remains a follow-up validation item.

---

## 7. Verify emergency access group membership

I verified that the dedicated security group contains two direct members, keeping the primary administrator separate from emergency access membership.

![Emergency access security group members](images/10-emergency-group-members.jpg)

*Figure 10: Two direct members in the Emergency Access Accounts group.*

---

# Key Takeaways

This lab demonstrated the difference between authentication and authorization, the purpose of emergency access accounts, group-targeted authentication policies, and how sign-in logs support identity monitoring.

**Lab limitation:** Both device-bound passkeys are stored on one training computer. This is a single point of failure and is not a production-ready emergency access design. A production deployment should use independent resilient authentication methods, secure credential handling, monitoring, and regular recovery testing.

# Skills Demonstrated

- Microsoft Entra ID tenant administration and licensing
- Multi-factor authentication and passwordless authentication
- Directory roles and cloud-only user administration
- Security group membership and authentication policy targeting
- Windows Hello, FIDO2 passkeys and Temporary Access Pass
- Sign-in log monitoring and validation

## Next Steps

Create a separate non-privileged test user, verify applicable licensing, and configure a Conditional Access policy in report-only mode. Validate the policy's scope and emergency access exclusions before considering enforcement.
