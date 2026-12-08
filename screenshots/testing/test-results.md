
## Microsoft Entra MFA Test Results

| Test ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| MFA-001 | Register Microsoft Authenticator | Registration successful | Authenticator registered on Jax's iPhone 13 Pro Max. | PASS |
| MFA-002 | Complete MFA sign-in | Additional authentication succeeds | Microsoft Entra recorded a successful mobile app notification and MFA completion. | PASS |
| MFA-003 | Deny MFA request | Authentication challenge rejected | Not yet tested. | PENDING |
| MFA-004 | Review sign-in logs | MFA result recorded | Authentication Details confirmed successful MFA completion. | PASS |

## Evidence

- mfa-02-jax-authenticator-registered.png
- 09-signin-logs.png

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

