# Task 5: Multi-Factor Sign-In Policy and Rollout

# Four-Week MFA Rollout Plan

## 1. Preparation before rollout

Before activating the policy:

- Replay the policy against all four weeks of historical sign-in records (2–29 November 2026).
- Review every sign-in that would be blocked and identify legitimate employees who may lose access.
- Check service accounts, emergency-admin access and written exceptions.
- Enrol IT and Finance employees in passkeys or security keys.
- Provide security keys to employees who do not have smartphones or share computers.
- Train supervisors and help desk staff.
- Test the account recovery process for employees who have lost or replaced their phones.

Do not activate enforcement until the historical review and preparation are complete.

## 2. Four-week rollout schedule

### Week 1 – IT and Finance pilot

**Who starts:** A small pilot group from IT and Finance.

- Enrol users in passkeys or security keys.
- Test sign-ins on managed and unmanaged devices.
- Initially observe policy decisions without blocking users (shadow mode).
- Check whether employees can access Finance System, Admin Portal and VPN.
- Monitor sign-in failures and help desk requests.

**Move forward when:** Pilot users can sign in successfully, critical applications work, and identified problems have been resolved.

### Week 2 – Complete IT and Finance rollout

**Who starts:** Remaining IT and Finance employees.

- Activate MFA enforcement for these departments.
- Require phishing-resistant methods such as passkeys or security keys.
- Provide security keys to employees who cannot use smartphone-based methods.
- Monitor failed sign-ins and investigate unexpected blocks.
- Keep the help desk available during shift changes.

**Move forward when:** IT and Finance access is stable and no unresolved critical access problems remain.

### Week 3 – Depot and counter staff pilot

**Who starts:** A small group of bus drivers and counter staff from selected depots.

- Enrol staff using methods suitable for their devices.
- Provide security keys where necessary.
- Test sign-ins on shared computers.
- Explain how to sign in and report a lost phone.
- Monitor problems during morning, evening and night shifts.

**Move forward when:** Staff can complete sign-in without sharing accounts or security credentials, and the help desk can resolve problems.

### Week 4 – Remaining employees

**Who starts:** Remaining departments and employees.

- Complete MFA enrolment.
- Activate the approved policy in stages.
- Confirm that employees without smartphones have working alternatives.
- Monitor sign-in activity and help desk requests.
- Review the rollout results with the security lead.

**Completion condition:** All employees have an approved second step, critical accounts are protected, and unresolved access issues have been addressed.

## 3. Stop conditions

Pause the current rollout wave if any of the following happens:

1. A legitimate employee is unexpectedly blocked from an important work application.
2. Two or more confirmed legitimate users are blocked within one hour.
3. A critical service account or emergency-admin account stops working.
4. The help desk receives more requests than it can safely handle.
5. Shared-computer users cannot complete the second step.
6. A security or recovery problem suggests that an attacker could gain access.

The rollout must not continue until the cause is investigated and the security lead approves the next step.

## 4. Rollback plan

If serious problems occur:

- Pause enforcement for the affected rollout group.
- Restore the previous approved sign-in policy for that group temporarily, with additional monitoring.
- Keep emergency-admin and service-account access under controlled protection.
- Investigate the cause and correct the configuration.
- Help affected employees enrol in a suitable second step.
- Test the correction before restarting the rollout.
- Record the incident and obtain security lead approval.

Do not create permanent exceptions just to avoid solving enrolment or access problems.

## 5. Monitoring and responsibility

| Responsible person/team | Responsibility |
|---|---|
| Security lead | Approves rollout and decisions to stop or restart |
| IT team | Configures MFA and monitors sign-in activity |
| Finance manager | Confirms Finance staff are enrolled |
| Depot supervisors | Help staff complete enrolment |
| Help desk | Handles sign-in problems and lost-phone requests |
| Employees | Protect passwords and second-step credentials |

## 6. Final success criteria

The rollout is considered successful when:

- All employees have a usable second-step method.
- Finance and IT use phishing-resistant authentication.
- Shared-computer and no-smartphone users can sign in.
- No critical service or emergency account is disrupted.
- Lost-phone recovery follows the approved identity-check process.
- The security lead reviews and approves the final rollout.

**Conclusion:** MFA should be introduced gradually, starting with IT and Finance, followed by depot and counter staff, and then the remaining employees. Monitoring, employee support and rollback procedures will reduce the risk of business disruption.
