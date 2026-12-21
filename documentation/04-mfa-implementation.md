# Microsoft Entra ID Multifactor Authentication

**Status:** Completed with licensing limitation  
**Date documented:** 8 December 2026  
**Test user:** Jax Brown  
**Target group:** `SG-Finance`  
**Authentication method:** Microsoft Authenticator  
**Authentication mode:** Push  
**MFA enforcement:** Security Defaults (tenant-wide)  
**Conditional Access:** Investigated, blocked by licensing; no policy created

## 1. Objective

To implement multifactor authentication (MFA) for a test user in the Northgate Financial Services lab, register Microsoft Authenticator, and validate the result through Microsoft Entra sign-in logs.

## 2. Business Scenario

Northgate Financial Services is a fictional company used for this lab. The organisation wants to reduce the risk of unauthorised access caused by compromised passwords. MFA adds a second verification step so that a stolen password alone is not enough to sign in.

This lab tested one Finance user. It does not claim that every employee account was registered or tested.

## 3. Starting State

- Jax Brown already existed as a Finance test user and was a member of `SG-Finance`, as documented in the earlier user provisioning and security groups labs.
- Security Defaults was enabled in the lab tenant and remained enabled throughout this implementation.
- Microsoft Entra Conditional Access could not be configured because the lab tenant does not have the required licensing.
- No Conditional Access policy was created in this lab.

## 4. Technologies Used

- Microsoft Entra ID
- Microsoft Authenticator
- Microsoft 365

## 5. Configuration

### Authentication method policy

- **Authentication method:** Microsoft Authenticator
- **Target group:** `SG-Finance`
- **Authentication mode:** Push

This controls which users can use Microsoft Authenticator as an authentication method. It is not, by itself, the MFA enforcement policy.

### MFA enforcement

- **Enforcement mechanism:** Security Defaults
- **Scope:** Tenant-wide

Security Defaults remained enabled throughout the implementation. It provides baseline tenant-wide MFA protection, but it does not provide the custom, group-specific targeting available through Conditional Access. In particular, Security Defaults was not targeted only at `SG-Finance`; that group was the target for the Authenticator authentication method configuration, while enforcement came from Security Defaults.

## 6. Implementation Steps

1. Enabled Microsoft Authenticator as an authentication method.
2. Configured the target group as `SG-Finance` and the authentication mode as Push.
3. Registered Microsoft Authenticator for Jax Brown.
4. Tested Authenticator verification during sign-in.
5. Confirmed Security Defaults remained enabled as the available MFA enforcement mechanism.
6. Reviewed the Microsoft Entra sign-in logs and authentication details to confirm MFA completion.

Conditional Access was investigated as the enforcement option, but it could not be configured because of the lab tenant licensing. No Conditional Access policy was created, and Security Defaults was not disabled.

## 7. Evidence

### Microsoft Authenticator authentication method policy

![Microsoft Authenticator authentication method policy](../screenshots/06-MFA-authenticator-policy.png)

This screenshot records the Microsoft Authenticator authentication method policy configuration.

### Authenticator registration completed

![Authenticator registration completed](../screenshots/07-mfa-setup-complete.png)

This screenshot records that Authenticator registration was completed for the test user.

### Authenticator registered for Jax Brown

![Authenticator registered for Jax Brown](../screenshots/08-jax-authenticator-registered.png)

This screenshot records Microsoft Authenticator registered against Jax Brown's account.

### Sign-in log evidence

![Microsoft Entra sign-in logs showing MFA completion](../screenshots/09-signin-logs.png)

This screenshot records the sign-in log evidence reviewed after the MFA sign-in test.

## 8. Security Testing

| Test ID | Test scenario | Expected result | Actual result | Status |
|---|---|---|---|---|
| MFA-001 | Register Microsoft Authenticator | Registration successful | Authenticator registered for Jax Brown. | PASS |
| MFA-002 | Complete MFA sign-in | Additional authentication succeeds | Microsoft Entra recorded a successful mobile app notification and MFA completion. | PASS |
| MFA-003 | Deny MFA request | Authentication challenge rejected | Not yet tested. | PENDING |
| MFA-004 | Review sign-in logs | MFA result recorded | Authentication Details confirmed successful MFA completion. | PASS |

A Microsoft 365 sign-in was reviewed in the Microsoft Entra sign-in logs. The authentication details confirmed that the mobile application notification succeeded and MFA was completed successfully.

Full test record: [MFA test results](../testing/mfa-test-results.md).

## 9. Problems Encountered and Licensing Limitation

Microsoft Entra Conditional Access was investigated but could not be configured because the lab tenant does not have the required licensing. Conditional Access requires Microsoft Entra ID P1 licensing or a plan that includes it.

Security Defaults was therefore used as the available enforcement mechanism and remained enabled throughout the implementation. This kept baseline MFA protection in place, but with limitations: Security Defaults is tenant-wide and does not support custom group-specific Conditional Access policies.

This was treated as a documented licensing blocker, not as a completed Conditional Access implementation.

## 10. Security Considerations

- Protect administrator accounts with MFA.
- Maintain emergency access arrangements and keep them out of policies that could block sign-in.
- Register backup authentication methods where appropriate.
- Do not approve unexpected MFA requests.
- Review sign-in logs regularly for failed or unusual authentication activity.

These are design considerations for the lab. This document only evidences Authenticator registration, MFA sign-in, and sign-in log review for Jax Brown.

## 11. Limitations

- Only one test user, Jax Brown, was tested.
- MFA-003, denying an MFA request, is still pending.
- No Conditional Access policy was created because of licensing.
- Group-specific MFA enforcement was not achieved; Security Defaults enforcement is tenant-wide.
- No phishing-resistant authentication method was tested.
- Backup authentication method registration was not evidenced in this lab.
- Administrator and emergency-access account behaviour was not tested.
- Legacy authentication blocking was not separately evidenced in this lab.
- Authentication strengths were not configured.

## 12. Lessons Learned

- Security Defaults provides tenant-wide baseline MFA protection, but it does not support custom group-specific Conditional Access policies.
- The authentication method policy and the enforcement mechanism are different things: targeting `SG-Finance` for Microsoft Authenticator is not the same as enforcing MFA only for that group.
- Registering an authentication method is only part of the work. The sign-in logs and authentication details are needed to prove that MFA was actually completed.
- A licensing blocker should be documented honestly, with the protection that remains in place, rather than presented as a completed implementation.

## 13. Conclusion

Microsoft Authenticator was successfully registered for Jax Brown, MFA sign-in succeeded, and Microsoft Entra sign-in logs confirmed MFA completion. Three of the four tests passed; the deny-request test is still pending.

Conditional Access remains blocked by lab tenant licensing, so Security Defaults remains the MFA enforcement mechanism. The lab is complete as an Authenticator and Security Defaults implementation with a documented licensing limitation. It is not a completed Conditional Access implementation.

## 14. Next Steps

- Complete MFA-003: deny an MFA request and record the result in the sign-in logs.
- Check whether an Entra ID P1 trial or other suitable licence is available for the lab tenant.
- If licensing becomes available, design a Conditional Access MFA policy, start in report-only mode, exclude emergency access, test with a pilot group, and only then consider enforcement.
- Document administrator and emergency-access arrangements separately.
- Test authentication strengths or phishing-resistant methods in a later lab.

## 15. References

- Microsoft Learn, Configure Security Defaults for Microsoft Entra ID: https://learn.microsoft.com/en-gb/entra/fundamentals/security-defaults
- Microsoft Learn, Microsoft Entra licensing (including Conditional Access requiring Microsoft Entra ID P1): https://learn.microsoft.com/en-gb/entra/fundamentals/licensing
- Microsoft Learn, Sign-in event details for Microsoft Entra multifactor authentication: https://learn.microsoft.com/en-gb/entra/identity/authentication/howto-mfa-reporting
- Microsoft Learn, Microsoft Authenticator authentication method: https://learn.microsoft.com/en-gb/entra/identity/authentication/concept-authentication-authenticator-app
