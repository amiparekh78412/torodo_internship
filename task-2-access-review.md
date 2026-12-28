# Task 2: Quarterly User Access Review

## 1. Executive Summary

A quarterly user access review was conducted for Ghatpath Coach Lines using the supplied HR roster, contractor register, account exports and service-account register.

The review focused on identifying accounts that may retain access after employment or contract expiry, dormant accounts, unmatched identities and service accounts that are not properly registered.

The review was performed against the policy and review date of **30 November 2026**.

The certificate-level review described in File 1 was completed. The expanded review described in File 2 was partially completed, with additional system-level checks still outstanding.

## 2. Review Scope and Methodology

The following activities were completed:

- Reviewed the access-review policy and recorded the relevant rules and account status definitions.
- Prepared an employee master register and resolved duplicate employee IDs using the latest join date.
- Prepared a contractor master register and identified expired and valid contractor records.
- Compared Directory accounts against employee and contractor records.
- Reviewed enabled Directory accounts belonging to former employees and expired contractors.
- Checked Directory account activity against the AR-5 dormant-account criteria.
- Compared Directory service accounts against the Service Register and checked their registered owners against the employee register.
- Recorded unmatched user accounts for further investigation.

The review date was 30 November 2026. Contractor access was treated as expired only when the access end date was before the review date.

## 3. Employee and Contractor Register Results

The employee register contained 210 unique employee records after resolving the duplicate employee ID according to the latest join-date rule.

| Employee status | Records |
|---|---:|
| Active | 185 |
| Left | 25 |
| Total | 210 |

The contractor register contained 14 records.

| Contractor status | Records |
|---|---:|
| Valid | 11 |
| Expired | 3 |
| Total | 14 |

## 4. Findings Identified

### 4.1 Former employee access — AR-1

Two enabled Directory accounts were identified as belonging to employees whose current HR status was Left.

**Recommended action:** Disable the accounts and investigate whether any access occurred after the employees' exit dates.

The earlier certificate-level review also identified enabled VPN access associated with former employees. These accounts should be reconciled with the final identity mapping before closure.

### 4.2 Expired contractor access — AR-3

One enabled Directory account was identified as belonging to an expired contractor.

**Recommended action:** Disable the account and investigate activity after the contractor's access expiry date.

The certificate-level review also identified an enabled VPN account associated with an expired contractor.

### 4.3 Dormant accounts — AR-5

Six enabled person accounts met the dormant-account criteria:

- No activity since 1 September 2026 00:00 IST; or
- Never used and created before 31 October 2026.

**Recommended action:** Confirm account ownership and business need. Disable accounts that are no longer required, following the appropriate approval process.

### 4.4 Unmatched Directory accounts — AR-6

Thirteen user accounts could not be matched to the employee or contractor records using the available identity information.

**Recommended action:** Investigate account ownership and obtain confirmation of authorization before retaining access.

### 4.5 Service accounts — AR-7 and AR-8

Four Directory service accounts were reviewed against the Service Register.

- Three accounts were found in the Service Register.
- The owners of those three registered accounts were found in the employee register.
- One account was not found in the Service Register.

**Recommended action:** Investigate the unregistered service account, confirm its purpose and authorization, and update the Service Register if it is legitimate.

## 5. Certificate-Level Review Results

The File 1 review identified access concerns involving:

- Former employees with enabled Directory or VPN access.
- An expired contractor with enabled VPN access.

The findings and recommended actions were recorded in the certificate-level review deliverable.

## 6. Outstanding Review Activities

The expanded File 2 review still requires completion of the following activities:

1. Booking Console account review.
2. Finance account review.
3. Complete VPN account review and identity matching.
4. VPN session review for post-exit or post-expiry activity under AR-2.
5. Role and excessive-access review under AR-4.
6. Complete unmatched-account review across all systems under AR-6.
7. Segregation of Duties checks under SOD-1 to SOD-4.
8. Full service-account review across all systems, including AR-7 and AR-8.
9. Final evidence reconciliation and validation of the complete findings register.

These activities have not been represented as completed in this report.

## 7. Recommendations

- Disable confirmed unauthorized accounts belonging to former employees and expired contractors.
- Investigate dormant accounts and confirm whether access is still required.
- Investigate unmatched accounts and obtain verified ownership.
- Register and document all authorized service accounts.
- Verify service-account owners and periodically review their access.
- Complete the outstanding system and segregation-of-duties checks before final sign-off.
- Maintain evidence of approvals, remediation and access changes.

## 8. Conclusion

The completed portion of the review identified access-control concerns involving former employees, an expired contractor, dormant accounts, unmatched user accounts and an unregistered service account.

These findings require investigation and appropriate remediation by the responsible access-management team.

The certificate-level review is complete. The expanded quarterly review remains partially complete until the outstanding system-level, activity and segregation-of-duties checks have been performed and documented.

**Review status: Partially complete — pending remaining File 2 checks.**

**Review date:** 30 November 2026  
**Organization:** Ghatpath Coach Lines  
**Task:** Task 2 — Quarterly User Access Review
