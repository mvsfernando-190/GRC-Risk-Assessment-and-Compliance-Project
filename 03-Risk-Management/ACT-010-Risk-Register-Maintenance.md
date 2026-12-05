# ACT-010 – Risk Register Development and Maintenance

## 1. Activity Information

| Field | Details |
|---|---|
| Activity ID | ACT-010 |
| Activity | Develop and Maintain the Risk Register |
| Organization | LankaCare Health Services (Fictional Healthcare Organization) |
| Date | 2026-12-05 |
| Status | Completed |
| Project Approach | Manual First – Automation Learning |

## 2. Objective

To consolidate identified information security risks, initial risk assessments, residual risk assessments and proposed treatment information into a central risk register.

## 3. Work Performed

- Reviewed the existing risk records and assessment results.
- Updated the existing Risk Register with additional treatment and residual risk fields.
- Linked risk treatment information to the Risk Treatment Plan using Excel XLOOKUP.
- Retrieved residual likelihood, impact, score and risk level from the Residual Risk Register.
- Checked the consistency of the linked records.

## 4. Risk Register Summary

| Risk ID | Risk Description | Inherent Score | Inherent Level | Residual Score | Residual Level | Treatment |
|---|---|---:|---|---:|---|---|
| RSK-001 | Phishing-related unauthorised access to patient records | 15 | High | 15 | High | Mitigate |
| RSK-002 | Ransomware affecting backup data | 12 | High | 12 | High | Mitigate |

## 5. Key Findings

- Two information security risks are currently maintained in the register.
- Both risks have High inherent and residual risk levels.
- Proposed mitigation plans have been linked to their corresponding risks.
- Residual risk ratings remain unchanged because the proposed treatments have not yet been implemented.
- Risk ownership and formal treatment approval remain pending.

## 6. Automation and Technical Learning

Excel XLOOKUP and structured table references were used to retrieve related information from the Risk Treatment Plan and Residual Risk Register.

This reduces duplicate data entry and helps maintain consistency between related GRC records.

## 7. Evidence and Outputs

| Output | Location |
|---|---|
| Consolidated Risk Register | Master GRC workbook – Risk Register worksheet |
| Risk Treatment Plan | Master GRC workbook – Risk Treatment Plan worksheet |
| Residual Risk Register | Master GRC workbook – Residual Risk Register worksheet |

## 8. Limitations

The register contains simulated project information for a fictional healthcare organization. Risk ratings, treatment decisions and evidence findings are provisional and have not been validated through a real organizational audit.

## 9. Completion Status

ACT-010 is completed. The central Risk Register now links initial assessments, residual risk results and proposed treatment information.
