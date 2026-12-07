
# Security Group Management in Microsoft Entra ID

## 1. Objective

To create and manage department-based security groups
within Microsoft Entra ID to support centralised
access management.

## 2. Business Scenario

Northgate Financial Services requires a structured
approach to managing employee access across its
IT, HR, Finance and Sales departments.

## 3. Why Is This Important?

Security groups allow organisations to manage access
for multiple users rather than assigning permissions
to each employee individually.

This supports:

- Centralised access management
- Least-privilege access
- Employee onboarding and offboarding
- Reduced administrative workload
- Consistent security policy assignment

## 4. Security Group Configuration

| Group Name | Group Type | Membership |
|---|---|---|
| SG-IT | Security | Assigned |
| SG-HR | Security | Assigned |
| SG-Finance | Security | Assigned |
| SG-Sales | Security | Assigned |

## 5. Implementation Steps

1. Sign in to Microsoft Entra admin centre.
2. Navigate to Groups and select All groups.
3. Select New group.
4. Select Security as the group type.
5. Enter the group name and description.
6. Select Assigned as the membership type.
7. Assign a group owner.
8. Create the group.
9. Repeat for the remaining departments.

## 6. Screenshot: Created Security Groups

![Security Groups](../screenshots/03-creating-security-groups.png)

The screenshot provides evidence of the
department-based security groups.

## 7. Group Membership Management

The following membership assignments are planned and were successfully executed:

| Employee | Department | Security Group |
|---|---|---|
| Jax Brown | Finance | SG-Finance |
| Alex Morgan | IT | SG-IT |
| Sarah Wilson | HR | SG-HR |
| James Taylor | Sales | SG-Sales |

### Adding Members

1. Navigate to All groups.
2. Select the appropriate security group.
3. Select Members.
4. Click Add members.
5. Search for the employee.
6. Select and add the employee.

### Screenshot: Finance Group Membership

![Finance Members](../screenshots/04-finance-group-members.png)

## 8. Removing Group Members

1. Open the SG-Finance security group.
2. Navigate to Members.
3. Select Jax Brown.
4. Click Remove.
5. Verify that the employee is no longer listed.
6. Restore the intended membership after testing.

### Screenshot: Member Removal

![Member Removed](../screenshots/05-finance-member-removed.png)

## 9. Security Testing

| Test ID | Expected Result | Actual Result | Status |
|---|---|---|---|
| SG-001 | Four groups exist | All four groups appeared in the Entra groups list | Pass|
| SG-002 | Jax is in SG-Finance | Jax Brown appeared in SG-Finance members | Pass |
| SG-003 | Jax is not in SG-HR | Jax Brown was not found in SG-HR members  | Pass |
| SG-004 | Jax is removed from SG-Finance | Jax Brown was removed and no longer appeared in the membership list | Pass |

## Test Environment

Microsoft Entra ID admin centre.

## 10. Problems Encountered

N/A

## 11. Security Considerations

- Group membership should follow business requirements.
- Group owners should be accountable for membership.
- Administrative privileges should not be assigned
  unnecessarily.
- Group membership should be reviewed regularly.
- Departing employees should be removed from
  relevant security groups.

## 12. Limitations

Creating security groups does not automatically
grant or restrict access to applications.

Resource and security policy assignments will
be implemented in later phases of this project.

## 13. Lessons Learned

I learned how to create groups, assign this groups owners and members as well as remove
members from a group. 
I also learned that we have different types of security groups (assigned, dynamic user, dynamic device) and 
when they are used. 

Describe what you learned from creating groups,
assigning members and removing members.

## 14. References

Microsoft Learn:
https://learn.microsoft.com/en-us/entra/fundamentals/how-to-manage-groups
