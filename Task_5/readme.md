# Task 5: Multi-Factor Sign-In Policy and Rollout

**Organisation:** Ghatpath Coach Lines (fictional training organisation)  
**Dataset period:** 2–29 November 2026  
**Dataset:** `sign_ins.csv`, `people.csv`, `travel.csv`, `exceptions.csv`, `second_step_options.csv`

> All organisations, people, accounts, events and addresses in this exercise are synthetic training data.

## 1. Understand the sign-in policy

The draft policy has seven rules. They are evaluated from top to bottom, and the first matching rule decides the result.

```mermaid
flowchart TD
 A[New sign-in] --> B{emergency-admin?}
 B -- Yes --> C[ALLOW and alert]
 B -- No --> D{Service account?}
 D -- Yes --> E{Own registered address?}
 E -- No --> Z[BLOCK]
 E -- Yes --> F{Modern protocol?}
 F -- Yes --> G[ALLOW]
 F -- No --> H{Valid written old-protocol exception?}
 H -- Yes --> G
 H -- No --> Z
 D -- No --> I{Old Mail protocol without valid exception?}
 I -- Yes --> Z
 I -- No --> J{Outside India without matching approved travel?}
 J -- Yes --> Z
 J -- No --> K{10+ previous failed tries in 10 minutes and unmanaged device?}
 K -- Yes --> Z
 K -- No --> L{High-security app?}
 L -- Yes --> M{Passkey or password+app?}
 M -- No --> Z
 M -- Yes --> N{Managed device?}
 N -- Yes --> G
 N -- No --> O[ASK for second step]
 L -- No --> P{Passkey or password+app?}
 P -- Yes --> G
 P -- No --> Q{Password+SMS?}
 Q -- Yes --> R{Managed device?}
 R -- Yes --> G
 R -- No --> O
 Q -- No --> O
```

**Interpretation used:** A valid written exception is valid through its listed end date, inclusive. For the service-account rule, an old protocol is allowed only while the service account's written exception is valid; a wrong service address is still blocked. For the failed-attempt rule, the replay counts failed records for the same account in the preceding ten minutes, excluding the current record. The policy is evaluated on both successful and failed historical records.

## 2. Sign-in data overview

The file contains **10,362 sign-in records** from **2 to 29 November 2026**.

### By method

| Method | Records |
|---|---:|
| Password only | 5,546 |
| Password + SMS | 3,198 |
| Password + app | 1,296 |
| Passkey | 322 |
| **Total** | **10,362** |

### By application

| Application | Records |
|---|---:|
| Mail | 4,141 |
| Roster | 2,178 |
| Booking Console | 1,623 |
| Bus Tracking | 1,202 |
| VPN | 825 |
| Finance System | 221 |
| Admin Portal | 172 |
| **Total** | **10,362** |

### By country

| Country value in log | Records |
|---|---:|
| India | 9,696 |
| Other | 651 |
| Nepal | 8 |
| Singapore | 7 |
| **Total** | **10,362** |

Password-only sign-ins are the largest method group. Mail and Roster are the most frequently used applications. Most records are from India, but the foreign-country records require checking against the approved travel list.

## 3. Foreign sign-ins and travel review

The approved travel file contains two entries:

- **GCL172:** Nepal, 16–20 November 2026.
- **GCL166:** Singapore, 23–27 November 2026.

There are **666 records from outside India**. Fifteen match the two approved travel entries (8 Nepal and 7 Singapore). The remaining **651 records** are labelled `Other` and do not match an approved trip. These unapproved records involve **40 staff accounts**:

`GCL007, GCL015, GCL017, GCL033, GCL036, GCL037, GCL041, GCL048, GCL049, GCL054, GCL055, GCL067, GCL075, GCL078, GCL080, GCL086, GCL087, GCL097, GCL103, GCL109, GCL112, GCL125, GCL129, GCL130, GCL132, GCL135, GCL140, GCL162, GCL163, GCL164, GCL167, GCL168, GCL173, GCL174, GCL179, GCL180, GCL181, GCL183, GCL184, GCL190`.

Of the 651 unapproved foreign records, **650 failed and one succeeded**. The successful record belongs to **GCL183** on 24 November, from `Other`. This is a suspicious successful sign-in and should be investigated as a possible account compromise. A country label alone is not proof of an attack, so the account owner and access should be verified.

## 4. Investigation: night of 24 November

For the burst between **01:30:00 and 03:53:51 on 24 November 2026**, the log contains **962 records involving 41 accounts**: 40 staff accounts and one service account. There were **960 failed records and two successful records**.

- **GCL140:** 336 attempts, all failed. The records use an unknown, unmanaged device and password-only Mail sign-ins. The source country is mostly recorded as `Other`, with some India-labelled attempts. Once ten previous failed attempts fall within the preceding ten-minute window, the unmanaged-device rule blocks the applicable attempts.
- **GCL183:** 17 attempts: 16 failed and one successful. The successful Mail sign-in at **03:15:04** used password only from an unknown, unmanaged device and was labelled `Other`. The foreign-country rule blocks it because there is no matching approved trip.
- **svc-backup:** one successful service sign-in at 02:01 from its registered address `203.0.113.10`, using a modern protocol. This matches the service-account rule and is allowed.
- The other 38 staff accounts each had 16 failed attempts in this time window.

**Recommended response:** Treat GCL183 as a suspected compromise: contact the account owner through a trusted channel, suspend or restrict the account while investigating, revoke active sessions, reset credentials after identity verification, and review mailbox activity and related access. Investigate GCL140's repeated attempts and check whether any legitimate user was affected. Preserve the sign-in records and alert the security lead. Do not assume the service-account success is malicious; confirm that it matches the expected backup job.

## 5. People and second-step choices

The people file has **208 accounts**: 204 people, three service accounts and one emergency account. The 204 people are grouped without overlap as follows:

| Group | People | Recommended second step | Reason |
|---|---:|---|---|
| Smartphone available and does not use a shared computer | 143 | Passkey on own phone | Free, phishing-resistant, and suitable for personal-device use. |
| Uses a shared computer (including people without smartphones) | 39 | Security key | Works on shared computers, does not depend on a smartphone and cannot be tricked out of the person. |
| No smartphone and does not use a shared computer | 22 | Security key | Works without a smartphone and provides phishing-resistant authentication. |
| **Total** | **204** | | |

There are **34 people without a smartphone**, **39 who use a shared computer**, and **12 people in both categories**. The 12 people are included in the shared-computer group, not counted twice.

**Estimated one-time key cost:** 61 security keys × ₹1,900 = **₹1,15,900**. The 143 passkeys have no per-person cost in the supplied options. This estimate excludes replacement keys and administration. Finance and IT should use passkeys or security keys, not SMS or code-app methods, because the supplied options identify passkeys and security keys as methods that cannot be tricked out of a person.

## 6. Five-sentence policy and 20 manual decisions

### Policy in five sentences

1. The emergency-admin account is always allowed, and every use must raise an alert.
2. Service accounts are allowed only from their registered addresses with modern protocols, except that an old protocol is allowed until the end date of a valid written exception.
3. Old Mail protocols without a valid exception, foreign sign-ins without an approved matching trip, and unmanaged sign-ins following ten or more failed attempts in the previous ten minutes are blocked.
4. Finance System, Admin Portal and VPN allow password plus app or passkey on managed devices, ask for a second step for those methods on unmanaged devices, and block weaker methods.
5. Normal applications allow passkey or password plus app, allow password plus SMS on managed devices, ask for a second step for password plus SMS on unmanaged devices, and ask for a second step for password-only sign-ins.

### Twenty actual sign-in records

The following are actual rows from the supplied `sign_ins.csv`, evaluated in chronological order with the rules above. The `result` column is the historical result; the decision column is the policy replay decision.

| # | Date/time (2026) | Account | App / method | Key condition | Historical result | Policy decision |
|---:|---|---|---|---|---|---|
| 1 | Nov 12 22:05 | emergency-admin | Admin Portal / password | Emergency account | success | **ALLOW** |
| 2 | Nov 2 02:01 | svc-backup | Admin Portal / password | Registered address, modern protocol | success | **ALLOW** |
| 3 | Nov 19 03:12 | svc-backup | Admin Portal / password | Wrong service address | success | **BLOCK** |
| 4 | Nov 2 11:06 | svc-scanner | Mail / password | Old protocol; exception still valid | success | **ALLOW** |
| 5 | Nov 21 11:42 | svc-scanner | Mail / password | Old protocol; exception expired | success | **BLOCK** |
| 6 | Nov 2 08:41 | GCL088 | Mail / password | Old protocol; exception expired 31 Oct | success | **BLOCK** |
| 7 | Nov 24 03:15:04 | GCL183 | Mail / password | Unapproved foreign country | success | **BLOCK** |
| 8 | Nov 24 01:34:30 | GCL140 | Mail / password | 10+ previous failures; unmanaged | failed | **BLOCK** |
| 9 | Nov 2 09:06:25 | GCL198 | Admin Portal / password+app | Managed device | success | **ALLOW** |
| 10 | Nov 2 09:10:02 | GCL153 | VPN / password+sms | High-security app; weak method | success | **BLOCK** |
| 11 | Nov 2 09:27:33 | GCL159 | VPN / passkey | Managed device | success | **ALLOW** |
| 12 | Nov 16 09:12:41 | GCL172 | VPN / password | Approved Nepal trip; weak method for VPN | success | **BLOCK** |
| 13 | Nov 23 13:02:46 | GCL166 | Mail / password+sms | Approved Singapore trip; unmanaged | success | **ASK** |
| 14 | Nov 3 09:21:21 | GCL126 | Mail / passkey | Normal application | success | **ALLOW** |
| 15 | Nov 2 06:10:58 | GCL142 | Mail / password+app | Normal application | success | **ALLOW** |
| 16 | Nov 2 06:04:48 | GCL141 | Bus Tracking / password+sms | Managed shared computer | success | **ALLOW** |
| 17 | Nov 2 06:02:22 | GCL104 | Roster / password+sms | Unmanaged device | success | **ASK** |
| 18 | Nov 2 06:02:11 | GCL080 | Mail / password | Password only | success | **ASK** |
| 19 | Nov 2 06:12:36 | GCL092 | Roster / password | Password only | failed | **ASK** |
| 20 | Nov 2 06:02:26 | GCL111 | Mail / password+sms | Unmanaged device | success | **ASK** |

**Was a normal worker blocked by mistake?** GCL088 is a clear access-disruption risk: the exception for an old phone ended on 31 October, but old-protocol Mail records continued in November. The policy correctly blocks the expired exception, but the employee needs the old phone/client upgraded before enforcement. Other blocks on high-security applications are intentional policy outcomes when a weaker method is used; they can still disrupt legitimate work if stronger methods are not enrolled first.

### Four-week replay totals

Replaying all 10,362 records chronologically gives:

| Policy decision | Records | Share |
|---|---:|---:|
| Allow | 3,351 | 32.3% |
| Ask | 5,617 | 54.2% |
| Block | 1,394 | 13.5% |
| **Total** | **10,362** | **100%** |

Decision counts by rule:

| First matching rule | Allow | Ask | Block |
|---|---:|---:|---:|
| Rule 1: emergency-admin | 1 | 0 | 0 |
| Rule 2: service accounts | 131 | 0 | 10 |
| Rule 3: old Mail protocol without valid exception | 0 | 0 | 28 |
| Rule 4: foreign country without approved travel | 0 | 0 | 651 |
| Rule 5: failed-attempt threshold on unmanaged device | 0 | 0 | 112 |
| Rule 6: high-security applications | 595 | 0 | 593 |
| Rule 7: normal applications | 2,624 | 5,617 | 0 |
| **Total** | **3,351** | **5,617** | **1,394** |

The replay would block **1,384 sign-in records belonging to 69 unique staff accounts**, plus ten service-account records. The 69 staff accounts by department are: Depots 17, Call centre 11, Head office 38, Finance 2 and IT 1. These are policy blocks, not necessarily 69 confirmed malicious users. They include expected blocks for weak authentication and unapproved locations; access must be checked with the employees before activation.

## 7. One-page staff help guide

### Staff Guide: Keeping Your Account Safe

**What is changing?** Ghatpath Coach Lines is making sign-in safer. After entering your password, you may also need a second step to prove that it is really you. This may be a passkey on your phone or a security key given to you by the company.

**How do I sign in?**
1. Open the company application you need.
2. Enter your own username and password.
3. Follow the instruction on the screen.
4. Use your passkey or security key when asked.
5. Continue when the sign-in is approved.

**What if I lose my phone?**
1. Tell your supervisor or the help desk immediately.
2. Ask them to block the lost phone's sign-in method.
3. Do not use another worker's account.
4. The help desk must verify your identity through the company's approved process and a trusted contact route. It must not use your date of birth or employee number as proof.
5. After verification, the help desk can help you set up a new phone or another approved method.

**What if I cannot sign in?** Check your username and follow the screen instructions. If your phone or security key is not working, contact your supervisor or help desk. Do not keep retrying after access is blocked, and never share your password, one-time code or recovery details.

**Remember:** Keep your password private, never approve a sign-in you did not start, do not share your security key, and report a lost phone immediately. Use only your own account.

## 8. Four-week rollout plan

Before enforcement, replay the four weeks of historical sign-ins, review blocked staff records, resolve the old Mail client and service-account issues, and ensure every employee has a usable second step. Do not activate the policy for everyone on the first morning.

| Week | Who starts | Activities and entry/exit checks |
|---|---|---|
| 1 | Small IT and Finance pilot | Enrol passkeys/security keys; run in observation or shadow mode first; test Finance System, Admin Portal and VPN. Proceed only when access and recovery tests work and pilot issues are fixed. |
| 2 | Remaining IT and Finance | Enforce the approved strong method in stages; monitor denied sign-ins and help-desk load. Proceed when no unresolved critical access issue remains. |
| 3 | Small depot and counter-staff pilot, including night shifts | Test shared computers, security keys, shift changes and lost-phone support. Proceed when staff can sign in without sharing accounts and the help desk can support them. |
| 4 | Remaining employees and departments | Complete enrolment and activate enforcement in controlled waves; monitor all shifts and review results with the security lead. |

### Stop conditions

Pause the current wave if a legitimate employee is unexpectedly blocked from a critical application; multiple legitimate users are blocked in a short period; a service or emergency account fails; shared-computer users cannot complete the second step; the help desk cannot handle the request volume; or a recovery/security issue is found. Investigate the cause and obtain security-lead approval before continuing.

### Rollback and support

Pause enforcement for the affected group and temporarily restore the previous approved sign-in process only under security-lead control and extra monitoring. Keep emergency and service accounts protected. Fix the configuration or enrolment issue, test the correction, and then restart the wave with approval. Staff should have help-desk support during morning, evening and night shifts. Supervisors coordinate enrolment; IT configures and monitors MFA; the security lead approves the rollout and any pause or restart.

## Conclusion

The historical replay shows that the draft would block 1,394 records and ask for a second step on 5,617. It also highlights a successful suspicious foreign sign-in for GCL183, repeated failed activity against GCL140, an expired old-Mail exception for GCL088 and service-account exceptions that need attention. The policy should be introduced only after employee enrolment, client upgrades, service-account checks and recovery support are ready. A phased rollout with clear stop and rollback conditions reduces the risk of disrupting bus, depot and office operations.
