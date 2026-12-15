# Project 07 – Microsoft Entra ID Privileged Identity Management (PIM)

## Project Overview

This hands-on Identity and Access Management (IAM) project demonstrates the implementation, configuration, testing, and auditing of Microsoft Entra ID Privileged Identity Management (PIM) within a personal Microsoft Entra ID lab environment.

The objective was to implement temporary administrative access while reducing standing privileges and enforcing security controls aligned with Least Privilege, Role-Based Access Control (RBAC), Separation of Duties (SoD), and Just-in-Time (JIT) access.

## Technologies Used

- Microsoft Entra ID
- Microsoft Entra ID P2
- Privileged Identity Management (PIM)
- Multi-Factor Authentication (MFA)
- Microsoft Entra Administrative Roles
- Microsoft Entra Audit Logs

## Lab Environment

| Account | Responsibility |
|---|---|
| IAM Lab Administrator | PIM configuration and activation approval |
| Daniel Carter | Service Desk Analyst requesting temporary privileged access |
| Taylor Brooks | Standard test user for administrative permission validation |

Separate requester and approver accounts were used to simulate an enterprise approval workflow.

## PIM Configuration

| Configuration | Setting |
|---|---|
| Administrative role | Authentication Administrator |
| Assignment type | Eligible |
| Assignment scope | Default Directory |
| Assignment start | December 14, 2026 |
| Assignment expiration | January 14, 2027 |
| Maximum activation duration | 1 hour |
| MFA required | Yes |
| Business justification required | Yes |
| Approval required | Yes |
| Designated approver | IAM Lab Administrator |
| Ticket information required | No |

## Implementation Process

1. Created a test Service Desk Analyst account.
2. Assigned a Microsoft Entra ID P2 license.
3. Located Privileged Identity Management within Microsoft Entra ID.
4. Selected Authentication Administrator based on job responsibilities and Least Privilege.
5. Configured a time-bound eligible role assignment.
6. Configured MFA, justification, approval, and activation duration requirements.
7. Designated a separate administrator account as the approver.
8. Submitted an activation request from the eligible user account.
9. Reviewed and approved the activation request.
10. Verified the temporary active role assignment.
11. Validated administrative permissions through functional testing.
12. Reviewed audit records.
13. Tested automatic expiration and manual deactivation.

## Privileged Access Workflow

Eligible Role Assignment → Activation Request → MFA Requirement → Business Justification → Administrator Approval → Temporary Privileged Access → Expiration or Manual Deactivation

## Security Principles Demonstrated

### Least Privilege

Authentication Administrator was selected instead of Global Administrator because the test user's responsibilities involved routine authentication support.

### Role-Based Access Control (RBAC)

Administrative permissions were assigned based on the Service Desk Analyst's job responsibilities.

### Separation of Duties (SoD)

Separate accounts were used to simulate independent privileged access requests and approvals.

### Just-in-Time (JIT) Access

Administrative privileges were activated temporarily for a maximum of one hour instead of being permanently assigned.

### Accountability and Auditing

PIM assignment records, activation requests, approval information, and Microsoft Entra audit logs were reviewed to establish an administrative audit trail.

## Troubleshooting and Resolution

During functional testing, a password reset was denied after the initial privileged role activation expired.

A second activation was requested and approved. However, the password reset initially continued to fail despite successful role activation.

### Investigation

- Verified the PIM activation status.
- Reviewed the role activation timestamp.
- Confirmed the assigned administrative role.
- Investigated the existing authentication session.

### Resolution

The test user signed out and signed back into Microsoft Entra ID to refresh the authentication session.

Following the session refresh, the password reset completed successfully.

No additional administrative roles were assigned, preserving the principle of Least Privilege.

The results were consistent with the existing session not recognizing the newly activated privileges.

## Functional Testing Results

| Test | Result |
|---|---|
| Time-bound eligible assignment | Passed |
| Activation request submission | Passed |
| Approval requirement enforcement | Passed |
| Temporary role activation | Passed |
| Automatic activation expiration | Passed |
| Access denial following expiration | Passed |
| Eligibility retained after expiration | Passed |
| Session refresh troubleshooting | Resolved |
| Password reset during active assignment | Passed |
| Successful password reset audit verification | Passed |
| Manual role deactivation | Passed |
| Final active assignment removal | Passed |
| Same-session password reset following manual deactivation | Access Denied |
| Same-session privilege removal validation | Passed |

## Audit Verification

A successful administrative password reset was verified through Microsoft Entra audit logs.

| Audit attribute | Result |
|---|---|
| Activity | Reset password (by admin) |
| Category | UserManagement |
| Initiated by | Daniel Carter |
| Target | Taylor Brooks |
| Date | December 15, 2026 |
| Time | 10:53:27 AM |
| Status | Success |

## Key Lessons Learned

- Eligible assignments do not provide immediate administrative privileges.
- Active assignments provide temporary administrative permissions.
- Privileged role activation and eligibility have separate expiration periods.
- Authentication Administrator and Privileged Authentication Administrator have different permission boundaries.
- Separate requester and approver accounts demonstrate the concept of Separation of Duties.
- Authentication session refreshes can resolve authorization issues following role activation.
- Audit logs provide accountability for privileged administrative actions.
- Troubleshooting should be performed before granting additional privileges.
- Privilege removal should be validated through functional testing within an existing authenticated session, not solely by verifying role assignment removal.

## Project Evidence

Screenshots document the configuration, role assignments, activation requests, approval workflow, troubleshooting, functional testing, audit verification, and privilege removal.

Sensitive information, including tenant identifiers, IP addresses, object IDs, and temporary passwords, should be redacted before publication.

## Additional Security Validation – Same-Session Privilege Removal

Following feedback from an IAM professional on LinkedIn, additional testing was performed to validate privilege removal within an existing authenticated session.

### Test Scenario

- Manually deactivated Daniel Carter's Authentication Administrator role.
- Maintained Daniel's existing authenticated session.
- Attempted to reset Taylor Brooks's password without signing out and signing back in.

### Test Results

| Validation | Result |
|---|---|
| Manual PIM deactivation | Successful |
| Existing session maintained | Yes |
| Password reset after deactivation | Access Denied |
| Additional privileges retained for tested operation | No |
| Overall test result | PASS |

The password reset attempt was denied due to insufficient administrative privileges, confirming that the removed privileges were no longer usable for the tested operation within the existing session.

Exact privilege revocation latency was not measured.

This additional validation reinforces Just-in-Time access, Least Privilege, and effective privilege removal.

### Screenshot Evidence

![Post-Deactivation Same-Session Access Denied](Project7-28-PIM-Post-Deactivation-Same-Session-Access-Denied.png)


## Conclusion

This project successfully demonstrated the privileged access lifecycle using Microsoft Entra ID Privileged Identity Management, from initial eligibility through activation, approval, administrative testing, auditing, expiration, and manual deactivation.

The project strengthened my practical understanding of privileged access management, identity governance, administrative role boundaries, and secure authorization troubleshooting.

Additional testing confirmed that manually deactivated administrative privileges were no longer usable for the tested password reset operation within an existing authenticated session, without requiring the user to sign out and sign back in.

**Project completed:** December 15, 2026

**Environment:** Personal Microsoft Entra ID Lab

**Certification:** CompTIA Security+ (SY0-701)
