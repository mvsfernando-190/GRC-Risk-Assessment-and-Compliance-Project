# Project Activity Log

## 1. Project Information

| Field | Details |
|---|---|
| Project | GRC Risk Assessment and Compliance Project |
| Organization | LankaCare Health Services (Fictional Healthcare Organization) |
| Approach | Manual First – Automation Learning |
| Project Status | In Progress |

## 2. Activity Tracker and Activity Records

| ID | Activity | Date | Status | Objective | Work Performed | Decisions and Findings | Evidence / Output | Automation Learning | Git Commit |
|---|---|---|---|---|---|---|---|---|---|
| ACT-001 | Define project scope | 2026-11-27 | Completed | Establish the purpose, boundaries and objectives of the information security risk assessment. | Created the project scope for the fictional healthcare organization, LankaCare Health Services. Defined the assessment purpose, objectives, included areas, exclusions and methodology. | The assessment will focus on patient information, access management, data protection, secure transmission, backup and recovery. Real patient data and production security testing are excluded. | `01-Project-Documentation/Project-Scope.md` | Scope definition can be standardized using templates. AI can assist with drafting, but the analyst must validate its accuracy. | `593929159d6b9939cf044866547f2471f4177296` |
| ACT-002 | Understand organizational environment and assets | 2026-11-27 | Completed | Understand the fictional LankaCare environment and identify its important information and technology assets. | Identified six initial assets; classified assets into categories; documented descriptions and information handled; added asset owner placeholders; assigned preliminary CIA ratings; configured Excel dropdown lists and formula-based Asset IDs. | Identified Patient Records, Patient Database, Hospital Management System, Employee User Accounts, Backup Data and Network Infrastructure. CIA ratings are preliminary and based on assumed healthcare business impacts. Actual asset owners and organizational details remain to be established within the fictional scenario. | `02_Asset_Management/Asset-Inventory.xlsx` | Practised Excel Tables, Data Validation dropdown lists and formula-based Asset ID generation. | `dcbb7ceb25deb99097f5685c4bce4d9f432f79fa` |
| ACT-003 | Identify risk scenarios | 2026-12-01 | Completed | Identify potential risk scenarios affecting LankaCare's important assets by examining threats, vulnerabilities and potential impacts. | Created an Excel Risk Scenario Register; identified two initial scenarios involving unauthorised access to patient records and ransomware affecting backup data; documented the related assets, threats, vulnerabilities, scenarios and potential impacts. | Identified the relationship between assets, threats, vulnerabilities, risk scenarios and potential impacts. Both scenarios are preliminary and require further validation and formal risk assessment. | `03-Risk-Management/Risk-Scenario-Register.xlsx.xlsx`| Practised Excel Tables, automatic Scenario ID generation and Data Validation for assessment status. AI-assisted suggestions were reviewed as part of the identification process. | `16951e39271c0f416451a75ce1bc002cfdc81cc3` |
| ACT-004 | Investigate existing security controls | 2026-12-02 | In Progress | Identify and investigate security controls relevant to LankaCare's initial risk scenarios. | Established the Control Assessment worksheet structure and identified six initial controls relating to phishing awareness, MFA, RBAC, backup access restrictions, recovery testing and backup protection. Defined evidence requirements and implementation status categories. | The identified controls are preliminary and have not been verified as implemented. Evidence is required before implementation status or effectiveness can be confirmed. | `04-Control-Assessment/Control-Assessment.xlsx` | Practised Excel Tables, automatic Control ID generation and Data Validation. Learned the importance of distinguishing a control's existence from its implementation and effectiveness. | `6a32120621c8af94c62f5aeae2c123b490a3bab3` |
| ACT-005 | Validate identified risks and supporting information | 2026-12-02 | In Progress | Review the initial risk scenarios and determine whether their assets, threats, vulnerabilities, scenario descriptions and potential impacts are reasonable. | Created the Risk Validation worksheet and established validation checks for the two initial risk scenarios. Documented current assumptions, evidence requirements and validation status. | The scenarios are provisionally consistent with the current Asset Inventory. Their assumptions and supporting evidence remain unverified. | `08-GRC-Registers/LankaCare-GRC-Master-Register.xlsx` and `03-Risk-Management/ACT-005-Risk-Scenario-Validation.md` | Practised Excel Tables, automatic Validation ID generation and Data Validation. Learned the difference between a plausible scenario and a validated finding supported by evidence. | `290d178214c668fa64df5658317aac7c00fc1a53` |
| ACT-006 | Establish Risk Assessment Criteria | 2026-12-02 | In Progress | Define consistent likelihood, impact and risk acceptance criteria before risk scoring. | Created five-level likelihood and impact scales, risk score bands and a 5×5 risk matrix in the GRC Master Register workbook. | Established project-defined scoring thresholds; criteria remain illustrative and require organizational approval in a real environment. | `08-GRC-Registers/LankaCare-GRC-Master-Register.xlsx`; `05-Risk-Assessment/ACT-006-Risk-Assessment-Criteria.md` | Defined a structured scoring method that can later be implemented using Excel formulas and Power BI. | `ac4e2b537c709244b5a9e794c72e925addabc7e1` |
| ACT-007 | Assess inherent risk | Not started | Not Started | | | | | | |
| ACT-008 | Assess residual risk | Not started | Not Started | | | | | | |
| ACT-009 | Determine risk treatment options | Not started | Not Started | | | | | | |
| ACT-010 | Develop and maintain the risk register | Not started | Not Started | | | | | | |
| ACT-011 | Maintain audit trail and evidence | Not started | Not Started | | | | | | |
| ACT-012 | Develop Power BI risk dashboard | Not started | Not Started | | | | | | |
| ACT-013 | Review and validate project results | Not started | Not Started | | | | | | |

## 3. Progress Notes

- Activities should only be marked as completed after the practical work has been performed and the relevant outputs documented.
- Evidence and deliverables should be maintained in their respective project folders.
- Git commit references should be recorded when the relevant changes have been committed.
- AI-generated suggestions must be distinguished from analyst-validated findings.
- Initial assessments and assumptions must be reviewed as additional information becomes available.
- Activity records should be updated as the project progresses.
