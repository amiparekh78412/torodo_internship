# Task 3: Threat Hunt in DNS Logs

## 1. Objective

The objective of this investigation was to analyse DNS logs, identify unusual DNS activity, compare observed domains against approved services, and investigate activity that may require further security review.

## 2. Data Overview

Two DNS log sources were analysed:

- `dns-hq.jsonl.gz`
- `dns-depots.log.gz`

**Investigation period:** 16 November 2026 – 22 November 2026

| Description | Count |
|---|---:|
| HQ DNS records | 82,834 |
| Depot DNS records | 37,828 |
| Total DNS records | 120,662 |
| Damaged HQ records | 3 |
| Damaged depot records | 2 |
| Total damaged records | 5 |

## 3. Initial DNS Analysis

The initial analysis identified the most frequently queried domains and devices.

### DNS response summary

| Record type | Response | Count |
|---|---|---:|
| A | NOERROR | 96,546 |
| A | NXDOMAIN | 6,475 |
| AAAA | NOERROR | 4,367 |
| SRV | NOERROR | 3,210 |
| TXT | NOERROR | 10,064 |

### Top queried domains

| Domain | Query count |
|---|---:|
| ghatpath.example | 24,670 |
| gcl.internal | 22,003 |
| fastcdn.example | 17,483 |
| avshield.example | 10,333 |
| officecloud.example | 8,646 |
| jobsbatmya360.example | 4,232 |
| typeface.example | 3,706 |
| gaonportal.example | 2,000 |
| osvendor.example | 1,564 |
| cdn-mirror-sync.example | 1,564 |
| browsercorp.example | 1,549 |
| camvault.example | 1,456 |
| hoteltools.example | 1,352 |
| osupdates.example | 1,115 |
| cloudsync-backup.example | 1,063 |
| lodgestore.example | 991 |
| rasoi-club.example | 782 |
| sahyapay.example | 744 |
| yogakatta.example | 661 |
| paysetu.example | 600 |

## 4. Known Services Review

The observed domains were compared against `network/known_services.csv`.

Several frequently queried domains matched documented business services, including the organisation's website, internal DNS, CDN, antivirus, office applications, and operating-system services.

The following nine domains were not listed in the known-services inventory:

- jobsbatmya360.example
- gaonportal.example
- cdn-mirror-sync.example
- hoteltools.example
- cloudsync-backup.example
- lodgestore.example
- rasoi-club.example
- sahyapay.example
- yogakatta.example

An unknown domain was treated as an investigation candidate, not automatically classified as malicious.

## 5. Investigation and Validation

### Payment service investigation

The domain `sahyapay.example` was observed on the two booking servers.

A payment-related change entry was found in the change log. Its details explicitly mentioned the domain, and its date fell within the investigation period.

**Assessment:** Explained by a documented payment integration change. It was not treated as a confirmed malicious finding.

### Backup-like DNS activity

The domain `cloudsync-backup.example` was observed from `HQ-SRV-RPT01`.

Investigation observations:

- 1,063 DNS queries were associated with one client combination.
- Activity occurred on 21 November 2026, approximately between 01:11 and 02:35 IST.
- The domain was not present in the known-services inventory.
- No matching backup-related or reporting-server change entry was found.
- The documented backup service, `vaultbox.example`, is assigned to `HQ-SRV-FILE01`, not `HQ-SRV-RPT01`.

**Assessment:** Unexplained DNS activity requiring further investigation.

## 6. Finding: Unrecognised Backup-Like DNS Activity

During the DNS investigation period of 16–22 November 2026, `cloudsync-backup.example` was observed in DNS queries from `HQ-SRV-RPT01`.

The server generated 1,063 queries associated with this domain.

The activity was concentrated on 21 November 2026, approximately between 01:11 and 02:35 IST.

The domain was not listed in the organisation's `known_services.csv`.

No related approved backup change was identified in `change_log.csv`.

The documented backup service, `vaultbox.example`, is assigned to `HQ-SRV-FILE01`, rather than `HQ-SRV-RPT01`.

This activity is unexplained and requires verification by the IT team to determine whether an authorised application or an unauthorised service generated the DNS requests.

### Recommended next actions

1. Ask the system owner to confirm whether any approved application uses this domain.
2. Review scheduled tasks and installed backup or synchronisation software on the reporting server.
3. Examine endpoint and network security telemetry for the relevant period.
4. Check whether the DNS activity corresponds to an authorised application or an unexpected process.
5. Escalate for further investigation if no legitimate business explanation is identified.

## 7. Conclusion

The investigation analysed 120,662 DNS records from HQ and depot sources.

Known services were reviewed and compared with observed DNS activity.

A payment-related domain was explained by a documented change.

One unexplained backup-like DNS activity was identified on the reporting server and documented for further investigation.

The investigation did not establish confirmed malware or data exfiltration. Additional validation by the IT team is recommended.
