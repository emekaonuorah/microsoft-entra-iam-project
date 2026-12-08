
# Microsoft Entra ID Multifactor Authentication

## 1. Project Objective

To Implement multifactor authentication to improve
the security of employee identities in the
Northbridge Financial Services lab.

## 2. Business Scenario

The organisation wants to reduce the risk of
unauthorised access caused by compromised passwords.

## 3. Security Objectives

- Introduce additional authentication.
- Enable Microsoft Authenticator.
- Protect employee accounts.
- Enforce MFA through the available tenant policy.
- Validate authentication through sign-in logs.

## 4. Technologies Used

- Microsoft Entra ID
- Microsoft Authenticator
- Conditional Access (if licensed and configured)
- Microsoft 365

## 5. Authentication Method Configuration

Authentication method: Microsoft Authenticator

Target group: SG-Finance

Authentication mode: Push (where configured)

## 6. MFA Enforcement

Record which method you actually used:

- Conditional Access
OR
- Security Defaults

Policy name: CA-MFA-SG-Finance-Pilot
(if using Conditional Access)

## 7. Implementation Steps

1. Enabled Microsoft Authenticator.
2. Configured the target group.
3. Registered Jax Brown's account.
4. Tested Authenticator verification.
5. Configured the MFA enforcement policy.
6. Reviewed sign-in logs.

## 8. Implementation Evidence

### Authenticator Policy

![Authenticator Policy](../screenshots/mfa-01-authenticator-policy.png)

### Authenticator Registration

![Authenticator Registration](../screenshots/mfa-02-jax-authenticator-registered.png)

### MFA Policy

![MFA Policy](../screenshots/mfa-03-conditional-access-report-only.png)

## 9. Security Testing

Record actual results in the testing folder.

## 10. Troubleshooting

Document problems encountered and their
confirmed resolutions.

## 11. Security Considerations

- Protect administrator accounts.
- Maintain emergency access arrangements.
- Register backup authentication methods.
- Avoid approving unexpected MFA requests.
- Review sign-in logs regularly.

## 12. Lessons Learned

I learned that security Defaults provides tenant-wide MFA
protection but does not support custom
group-specific Conditional Access policies.

Also how to register an Authentication method (MFA) and check/inspect the administrative sign-in authentication logs
to make sure that MFA is properly assigned and working.

Explain what you learned from configuring,
registering and testing MFA.

## 13. Conclusion

Summarise the actual implementation and
validation results.

## 14. Licensing Limitation

Microsoft Entra Conditional Access was investigated
but could not be configured because the lab tenant
does not have the required licensing.

Security Defaults remained enabled throughout
the MFA implementation.

Microsoft Authenticator was successfully
registered for the test user.

Security Defaults provides tenant-wide MFA
protection but does not support custom
group-specific Conditional Access policies.

## 15. References

Microsoft Learn:
https://learn.microsoft.com/en-us/entra/identity/authentication/

Conditional Access:
https://learn.microsoft.com/en-us/entra/identity/conditional-access/
