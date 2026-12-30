# Task 4: SBOM Vulnerability Triage Tool

**Internship:** Torodo Cybersecurity Internship  
**Student:** Ami Parekh  
**Project:** Software Bill of Materials (SBOM) Vulnerability Triage Tool  
**Technology:** Python 3.12  
**Project Type:** Cybersecurity / Software Supply Chain Security

---

## 1. Project Overview

The SBOM Vulnerability Triage Tool is a Python-based security assessment project developed as part of Task 4 of the Torodo cybersecurity internship.

The main objective was to analyse Software Bill of Materials (SBOM) files, identify vulnerable software components, correlate them with security advisories, prioritise security risks and generate actionable remediation recommendations.

An SBOM provides an inventory of software components used by an application. Analysing this inventory against vulnerability information helps security teams understand which applications may be affected by known vulnerabilities and which components should be updated first.

All datasets used in this project are fictional training data supplied for the internship exercise. The project operates locally and does not perform vulnerability checks against real external systems.

## 2. Project Objectives

The main objectives were:

- Load and analyse SBOM files from multiple applications.
- Identify software components and their installed versions.
- Load and process OPA and SEC vulnerability advisory feeds.
- Normalise advisory identifiers and group related aliases.
- Compare software versions across different ecosystems.
- Identify vulnerable components using affected-version information.
- Consider active exploitation and proof-of-concept availability.
- Validate Vulnerability Exploitability eXchange (VEX) statements.
- Prioritise findings according to risk, exposure and application criticality.
- Recommend safe upgrade versions where available.
- Review existing vulnerability tickets and determine their status.
- Generate structured reports for remediation and management review.

## 3. Tools and Technologies Used

| Tool / Technology | Purpose |
|---|---|
| Python 3.12 | Main programming language |
| JSON | SBOM and advisory data processing |
| CSV | Asset, ticket and release data processing |
| pytest | Automated testing |
| PowerShell | Running commands and checking outputs |
| Git and GitHub | Version control and project submission |
| CycloneDX | SBOM input format |
| CVSS | Vulnerability severity assessment |
| VEX | Vulnerability applicability assessment |

## 4. Project Implementation

### 4.1 SBOM Processing

The tool reads CycloneDX JSON SBOM files and extracts component information, including:

- Component name
- Installed version
- Package URL (PURL)
- BOM reference

The tool processes six application SBOMs and identifies components across the supplied datasets.

### 4.2 Advisory Feed Processing

Two advisory sources were integrated:

- OPA advisory feed
- SEC advisory feed

The tool loads advisory records, processes identifiers and aliases, handles withdrawn advisories and groups related advisory records.

The input contained 181 OPA advisory records and 17 SEC advisory records, making 198 records in total.

### 4.3 Version Comparison

Version comparison logic was implemented to support different software ecosystems.

The implementation includes:

- Semantic version comparison
- Python package version comparison
- Debian version comparison
- Pre-release detection
- Package-name normalisation

This helps the tool determine whether an installed component falls within an advisory's affected-version information.

### 4.4 Vulnerability Identification

The tool compares installed SBOM components with the loaded advisory information.

It checks:

- Ecosystem compatibility
- Package-name matching
- Exact affected versions
- Introduced and fixed version ranges
- Last affected versions
- Withdrawn advisory status

Matching components are recorded as vulnerability findings.

### 4.5 Exploitation and Risk Prioritisation

The tool considers exploitation information and proof-of-concept maturity when prioritising findings.

It also considers:

- Application internet or partner exposure
- Vulnerability severity
- Application criticality
- Existing vulnerability tickets

Findings are assigned priority levels from P1 to P4, helping teams focus on the most urgent remediation work.

### 4.6 VEX Validation

VEX statements are reviewed to determine whether a vulnerability genuinely affects a component.

The tool checks the application, component, installed version, advisory identifier, statement status and justification.

Invalid or unsupported not-affected statements are not accepted as valid reasons to suppress findings.

### 4.7 Ticket and Upgrade Management

The tool reviews existing vulnerability tickets and determines whether they should be:

- Created as new tickets
- Kept as existing tickets
- Reopened
- Treated as active risk exceptions
- Marked as expired exceptions
- Closed when justified by the available evidence

It also evaluates available release versions and recommends a safe upgrade target when one can be identified.

## 5. Results and Findings

The completed pipeline processed the supplied training dataset successfully.

### 5.1 Overall Results

| Metric | Result |
|---|---:|
| Applications processed | 6 |
| Total components | 315 |
| OPA advisory records | 181 |
| SEC advisory records | 17 |
| Total advisory records loaded | 198 |
| Total vulnerability findings | 105 |
| Withdrawn advisories skipped | 13 |
| Components without versions | 2 |
| Valid not-affected VEX decisions | 2 |
| Invalid VEX statements | 1 |
| Overdue findings | 7 |
| Tickets recommended for closure | 4 |

### 5.2 Priority Distribution

The tool generated the following priority distribution:

| Priority | Findings |
|---|---:|
| P1 | 7 |
| P2 | 30 |
| P3 | 49 |
| P4 | 17 |
| **Total** | **105** |

P1 findings require the most urgent attention, followed by P2, P3 and P4 findings.

### 5.3 Findings by Application

| Application | Findings |
|---|---:|
| booking-web | 27 |
| booking-api | 14 |
| payments-adapter | 14 |
| kiosk-firmware | 20 |
| depot-sync | 17 |
| ops-dashboard | 11 |
| **Total** | **105** |

### 5.4 Important Security Observations

The assessment identified several important remediation situations:

1. Seven P1 findings required urgent attention.
2. Some findings were associated with active exploitation information.
3. One invalid VEX statement was not accepted as a valid not-affected decision.
4. Two components had missing version information, which affects the accuracy of vulnerability assessment.
5. Four existing tickets were identified for closure based on the available evidence.
6. Some vulnerable components did not have a safe upgrade target in the supplied release data.

For components without a safe upgrade target, further vendor investigation, isolation or compensating mitigation may be required.

## 6. Generated Output Files

The tool generates the following output files in the `out/` directory:

| Output File | Description |
|---|---|
| `findings.csv` | Identified vulnerability findings |
| `tickets_to_close.csv` | Tickets recommended for closure |
| `upgrade_plan.csv` | Component upgrade recommendations |
| `summary.json` | Overall assessment summary and statistics |

These files help security teams review findings, assign remediation responsibilities and track recommended actions.

## 7. Testing and Validation

Automated tests were created using pytest to verify the main functions of the vulnerability-triage pipeline.

Testing covered:

- Version comparison
- Affected-version detection
- Exploitation assessment
- Risk prioritisation
- Ticket decisions
- VEX validation
- Upgrade-target selection

**Test result: 42 tests passed.**

The generated output files were also checked using the supplied output validation script.

**Output validation result: 17 checks passed, 0 failed.**

Commands used:

```powershell
python -m pytest starter/tests/ -v
```

```powershell
python starter/triage.py --kit . --out out
```

```powershell
python tools/check_outputs.py --out out
```

## 8. Challenges Faced and Solutions

### Challenge 1: Version Comparison

Different ecosystems use different version formats. A single comparison method was not sufficient.

**Solution:** Implemented separate comparison handling for semantic versions, Python package versions and Debian versions.

### Challenge 2: Package URL Parsing

Some package URLs contained encoded versions and additional qualifiers.

**Solution:** Improved PURL parsing to decode version information and handle qualifiers and fragments correctly.

### Challenge 3: CVSS Calculation

An initial CVSS calculation produced a slightly different score from the expected result due to rounding behaviour.

**Solution:** Corrected the calculation and rounding logic using Python's Decimal functionality.

### Challenge 4: Vulnerability Validation

Some VEX statements contained unsupported or incomplete justifications.

**Solution:** Added validation rules so that only accepted justifications can result in a not-affected decision.

### Challenge 5: Pipeline Testing

During development, some test cases and input structures required corrections.

**Solution:** Updated the test fixtures, corrected the implementation and repeatedly executed the automated test suite until all 42 tests passed.

## 9. Learning Outcomes

Through this project, I gained practical knowledge of:

- Software Bill of Materials and software supply-chain security.
- Vulnerability advisory feeds and CVE-related information.
- CVSS-based vulnerability severity assessment.
- Version comparison across software ecosystems.
- VEX statements and vulnerability applicability.
- Python programming and modular code development.
- Automated testing using pytest.
- Vulnerability prioritisation and remediation planning.
- CSV and JSON data processing.
- Technical documentation and GitHub project management.

The project helped me understand how security teams can automate parts of vulnerability management and make remediation decisions based on evidence.

## 10. Conclusion

The SBOM Vulnerability Triage Tool successfully processes the supplied training datasets, identifies vulnerability findings, assigns risk priorities and generates remediation-related outputs.

The project demonstrated how SBOM information, advisory feeds, version comparison, exploitation intelligence and VEX validation can be combined into a structured vulnerability-management workflow.

The final pipeline processed six applications and 315 components, generated 105 findings, passed 42 automated tests and passed all 17 output validation checks.

This project strengthened my Python programming, vulnerability assessment, software supply-chain security and testing skills.

## 11. Project Files

The complete project includes:

- `starter/` – Main Python tool and supporting modules
- `starter/tests/` – Automated test cases
- `tools/` – Output validation utility
- `sboms/` – Application SBOM input files
- `advisories/` – Vulnerability advisory feeds
- `vex/` – VEX statements
- `tickets/` – Existing vulnerability ticket data
- `registry/` – Software release information
- `out/` – Generated assessment results
- `assets.csv` – Application asset information
- `REMEDIATION-PLAN.md` – Detailed remediation plan
- `EXEC-SUMMARY.md` – Executive summary
- `DESIGN.md` – Technical design document

## 12. Project Repository

**GitHub Repository:**  
https://github.com/amiparekh78412/torodo_internship

**Task 4 Folder:**  
[Add the final public Task 4 folder link after uploading this project.]

---

**Internship:** Torodo Cybersecurity Internship  
**Project Title:** Task 4: SBOM Vulnerability Triage Tool  
**Student:** Ami Parekh

**Note:** This project was completed using the fictional datasets provided for the internship training exercise. AI assistance was used for explanations and debugging guidance; the implementation and results should be reviewed and understood by the student before submission.
