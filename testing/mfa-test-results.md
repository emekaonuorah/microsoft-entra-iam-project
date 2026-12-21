
## Microsoft Entra MFA Test Results

- Lab: Microsoft Entra ID MFA
- Date documented: 8 December 2026
- Test user: Jax Brown
- Group: `SG-Finance`
- Authentication method: Microsoft Authenticator
- Enforcement: Security Defaults (remained enabled)
- Conditional Access: not tested, blocked by lab tenant licensing

| Test ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| MFA-001 | Register Microsoft Authenticator | Registration successful | Authenticator registered for Jax Brown. | PASS |
| MFA-002 | Complete MFA sign-in | Additional authentication succeeds | Microsoft Entra recorded a successful mobile app notification and MFA completion. | PASS |
| MFA-003 | Deny MFA request | Authentication challenge rejected | Not yet tested. | PENDING |
| MFA-004 | Review sign-in logs | MFA result recorded | Authentication Details confirmed successful MFA completion. | PASS |

## Evidence

- [08-jax-authenticator-registered.png](../screenshots/08-jax-authenticator-registered.png)
- [09-signin-logs.png](../screenshots/09-signin-logs.png)

## Test Conclusion

Microsoft Authenticator was successfully registered
for the test user.

A Microsoft 365 sign-in was reviewed in Microsoft
Entra sign-in logs.

The authentication details confirmed that the
mobile application notification succeeded and
MFA was completed successfully.

Security Defaults remained enabled throughout
the implementation.

