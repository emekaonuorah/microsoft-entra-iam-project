
# Microsoft Entra ID Multifactor Authentication
Status: Completed with licensing limitation
Date completed: [confirm date]
Test user: Jax Brown
Target group: SG-Finance
Authentication method: Microsoft Authenticator
Authentication mode: Push
MFA enforcement: Security Defaults (tenant-wide)
Conditional Access: Investigated, blocked by licensing; no policy created

## 1. Project Objective

To Implement multifactor authentication to improve
the security of employee identities in the
Northgate Financial Services lab.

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
- Microsoft 365

## 5. Authentication Method Configuration

Authentication method: Microsoft Authenticator
Target group: SG-Finance
Authentication mode: Push

## 6. MFA Enforcement

- Security Defaults
- Scope: Tenant-wide

## 7. Implementation Steps

1. Enabled Microsoft Authenticator as an authentication method
2. Configured the target group as SG-Finance and authentication mode as Push.
3. Registered Microsoft authenticator  Jax Brown
4. Tested Authenticator verification during sign in
5. Confirmed that security Defaults remained enabled as  the available MFA enforcement option
6. Reviewed the Microsoft Entra sign-in logs and authetication indetails to confirm MFA Completion.
7. Configured 

## 8. Implementation Evidence

### Authenticator Policy

![Authenticator Policy](../screenshots/06-MFA-authenticator-policy.png)

### Authenticator Registration

![Authenticator Registration](../screenshots/07-mfa-setup-complete.png)

### MFA Policy

![MFA Policy](../screenshots/08-jax-authenticator-registered.png)
![MFA Policy](../screenshots/09-signin-logs.png)

## 9. Security Testing

Record actual results in the testing folder.

## 10. Troubleshooting

I could not set conditional access policy for MFA because my tenant lisencing
I had to use the Security Defaults policy instead which still worked fine but has some limitations.

## 11. Security Considerations

- Protect administrator accounts.
- Maintain emergency access arrangements.
- Register backup authentication methods.
- Avoid approving unexpected MFA requests.
- Review sign-in logs regularly.

## 12. Lessons Learned

I learned that security Defaults provides tenant-wide MFA
protection but does not support custom group-specific Conditional Access policies.

Also how to register an Authentication method (MFA) and check/inspect the administrative sign-in authentication logs
to make sure that MFA is properly assigned and working.

## 13. Conclusion

Microsoft Authenticator was successfully registered for Jax Brown, MFA sign-in succeeded, and Microsoft Entra sign-in logs confirmed MFA completion. All Four tests passed.

Conditional Access remains blocked by lab tenant licensing, so Security Defaults remains the MFA enforcement mechanism. The lab is complete as an Authenticator and Security Defaults implementation with a documented licensing limitation.
It is not a completed Conditional Access implementation.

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
