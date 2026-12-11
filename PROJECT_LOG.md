# LankaCare GRC Project – Activity Log

This document records the objectives, activities, findings, observations, tools, deliverables and progress of the LankaCare Health Services GRC Risk Assessment and Compliance Project.

## 1. Project Activity Register

| Activity ID | Activity | Objective | Work Performed | Findings / Outcomes | Issues / Observations | Tools / Automation | Deliverables | Status | Date |
|---|---|---|---|---|---|---|---|---|---|
| ACT-001 | Project Scope Definition | Establish project direction and boundaries. | Defined the fictional organisation, objectives, scope, focus areas and exclusions. | Established a healthcare-focused GRC case study. | Fictional environment; no real patient information or production infrastructure. | Markdown, Git, GitHub; manual documentation. | `01-Project-Documentation/Project-Scope.md` | Completed | 2026-12-01 |
| ACT-002 | Asset Identification | Identify and document organisational information assets. | Created an asset inventory and documented asset details and proposed owners. | Established an asset inventory for subsequent risk identification. | Asset ownership and classification are illustrative and require real-world validation. | Excel tables and manual data entry. | `02_Asset_Management/Asset-Inventory.xlsx` | Completed | 2026-12-02 |
| ACT-003 | Risk Scenario Identification | Identify potential information security risks. | Documented risk scenarios involving patient information, access management, backups, network infrastructure and employee information. | Established risk scenarios linked to organisational assets. | Scenarios require organisational validation before real-world application. | Excel tables and manual risk documentation. | `03-Risk-Management/Risk-Scenario-Register.xlsx` | Completed | 2026-12-02 |
| ACT-004 | Control Identification | Identify controls addressing documented risks. | Developed an internal security control register covering authentication, access management, backup protection, awareness and network security. | Established an internal control catalogue for subsequent assessment and mapping. | Control identification does not establish implementation or operating effectiveness. | Excel tables and manual control documentation. | `04-Control-Assessment/Control-Assessment.xlsx` | Completed | 2026-12-03 |
| ACT-005 | Risk Scenario Validation | Review the relevance and consistency of identified risk scenarios. | Reviewed scenarios against the project scope, organisational assets and healthcare context. | Established a reviewed scenario register for risk assessment. | Validation is based on the fictional case study. | Excel and Markdown; manual review. | `03-Risk-Management/ACT-005-Risk-Scenario-Validation.md` | Completed | 2026-12-03 |
| ACT-006 | Risk Assessment Criteria | Establish a consistent risk evaluation methodology. | Defined likelihood, impact, scoring methodology and risk classification thresholds. | Established a structured likelihood-impact assessment model. | Scoring criteria are project-defined and would require organisational approval in practice. | Excel scoring matrix, threshold tables and formulas. | `05-Risk-Assessment/ACT-006-Risk-Assessment-Criteria.md` | Completed | 2026-12-03 |
| ACT-007 | Initial Risk Assessment | Evaluate inherent risk exposure. | Applied likelihood and impact criteria to identified risks before considering controls. | Established inherent risk scores and severity classifications. | Ratings are based on fictional scenario assumptions. | Excel risk registers and formula-based calculations. | `05-Risk-Assessment/ACT-007-Initial-Risk-Assessment.md` | Completed | 2026-12-04 |
| ACT-008 | Residual Risk Assessment | Evaluate risk remaining after considering controls. | Documented control-level residual assessments and consolidated risk-level residual information. | Established residual likelihood, impact, scores and classifications for assessed risks. | Some residual risks remained High; control effectiveness has not been independently verified. | Excel residual risk registers and formula-based calculations. | `05-Risk-Assessment/ACT-008-Residual-Risk-Assessment.md` | Completed | 2026-12-04 |
| ACT-009 | Risk Treatment and ISO Mapping | Document risk treatment and ISO control alignment. | Developed treatment plans and mapped internal controls to relevant ISO/IEC 27001:2022 Annex A references. | Established treatment records, control mappings and SoA-related documentation. | Proposed treatments do not automatically indicate completed remediation; applicability requires justification. | Excel tables, formulas and lookup-based mappings. | `06-Risk-Treatment/ACT-009-Risk-Treatment-Plan.md` | Completed | 2026-12-04 |
| ACT-010 | Risk Register Maintenance | Maintain consistent and consolidated risk information. | Updated the risk register and relationships between risks, scenarios, assets, controls and treatments. | Established a consolidated GRC register supporting assessment and reporting. | Identifier consistency and relationships require continued maintenance. | Excel structured tables, formulas and lookup-based relationships. | `03-Risk-Management/ACT-010-Risk-Register-Maintenance.md`; `08-GRC-Registers/LankaCare-GRC-Master-Register.xlsx` | Completed | 2026-12-05 |
| ACT-011 | Audit Trail and Evidence Management | Establish evidence documentation and project activity traceability. | Developed audit trail records and illustrative evidence records associated with security controls. | Established evidence documentation and audit trail records. | Evidence is simulated or illustrative and has not been independently verified. | Excel evidence registers and audit trail tables; manual documentation. | `07-Audit-Trail/ACT-011-Audit-Trail-and-Evidence-Management.md` | Completed | 2026-12-05 |
| ACT-012 | Power BI Dashboard Development | Present GRC assessment information through interactive reporting. | Connected project data, developed four dashboard pages, created DAX measures, configured visualisations and implemented page navigation. | Developed executive overview, control gap analysis, risk analysis and remediation reporting pages. | Visual interactions and heatmap formatting required troubleshooting. Dashboard accuracy depends on underlying register data. | Power BI Desktop, DAX, Excel and Git. | `09-PowerBI-Dashboard/ACT-012-Power-BI-Dashboard-Development.md`; PBIX and four screenshots. | Completed | 2026-12-11 |
| ACT-013 | Project Review and Validation | Review documentation, registers and reporting consistency. | Prepared an internal review covering project documentation, GRC registers, evidence records and dashboard deliverables. | Established a project review record and identified consistency and evidence validation as improvement areas. | Actual register-to-dashboard consistency checks still require confirmation. Not an independent audit or formal ISO conformity assessment. | Excel, Power BI, Markdown and Git; manual review. | `09-PowerBI-Dashboard/ACT-013-Project-Review-and-Validation.md` | Pending Verification | 2026-12-11 |

---

## 2. Git Commit History

| Activity ID | Git Commit Reference |
|---|---|
| ACT-001 | `593929159d6b9939cf044866547f2471f4177296` |
| ACT-002 | `dcbb7ceb25deb99097f5685c4bce4d9f432f79fa` |
| ACT-003 | `16951e39271c0f416451a75ce1bc002cfdc81cc3` |
| ACT-004 | `6a32120621c8af94c62f5aeae2c123b490a3bab3` |
| ACT-005 | `290d178214c668fa64df5658317aac7c00fc1a53` |
| ACT-006 | `ac4e2b537c709244b5a9e794c72e925addabc7e1` |
| ACT-007 | `d6012e6a664aefdb2052232cde47c32a155e952a` |
| ACT-008 | `0a4611d7a465c514c2fa78dac74e884921f427d1` |
| ACT-009 | `2ceb7aa5f2971eba9ebe5b392be6cc02a50aedcf` |
| ACT-010 | `e00e24982a2a0b6c6a801abcec9ba8d93cea54c2` |
| ACT-011 | `52c885abe9368297ce091d892b8603988501dcc4` |
| ACT-012 | `5e4fe85aa6c5016a2872dd58db595c04d57af2ff` |
| ACT-013 | `5e4fe85aa6c5016a2872dd58db595c04d57af2ff` |

*ACT-012 and ACT-013 were included in the same commit.*

---

## 3. Project Tools and Automation Summary

| Tool / Technology | Application |
|---|---|
| Microsoft Excel | Asset inventory, risk registers, control assessment, evidence documentation and treatment planning. |
| Excel Formulas | Risk score calculations, structured calculations and lookup-based relationships. |
| Microsoft Power BI | Interactive GRC reporting and visual analysis. |
| DAX | Dashboard measures and calculations. |
| Git | Version control and change tracking. |
| GitHub | Repository hosting and project portfolio management. |
| Markdown | Project documentation and activity records. |
| ISO/IEC 27001:2022 | Information security management and Annex A control reference. |

**Automation Approach:** Manual First – Automation Learning. GRC documentation and register maintenance are primarily manual, supported by selected Excel formulas and Power BI DAX measures. Full GRC workflow automation has not been implemented.

---

## 4. Overall Project Status

The project has progressed through planning, asset identification, risk identification, risk assessment, control evaluation, risk treatment, evidence documentation and Power BI reporting.

Current deliverables include structured Excel GRC registers, supporting Markdown documentation and a four-page interactive Power BI dashboard.

---

## 5. Outstanding Improvements

| Area | Planned Improvement |
|---|---|
| Evidence Management | Practise collecting, reviewing and validating realistic security control evidence. |
| Control Assessment | Improve assessment of control design, implementation and operating effectiveness. |
| Risk Management | Refine risk ownership, treatment progress and residual risk justification. |
| ISO/IEC 27001 | Improve understanding of control applicability, SoA decisions and audit requirements. |
| Power BI | Further improve dashboard usability and analytical reporting. |
| Automation | Explore GRC automation platforms and advanced reporting workflows. |
| Documentation | Improve consistency and traceability across project records. |

---

## 6. Project Limitations

LankaCare Health Services is a fictional organisation developed for educational and professional portfolio purposes.

All organisational information, risk scenarios, assessments and evidence records are illustrative. They do not represent an independently verified security assessment, actual organisational audit or formal ISO/IEC 27001 certification.

The project demonstrates practical learning in GRC documentation, risk management, control assessment, evidence management and reporting.
