# ACT-009 – Risk Treatment Planning

## 1. Activity Information

| Field | Details |
|---|---|
| Activity ID | ACT-009 |
| Activity | Risk Treatment Planning |
| Organization | LankaCare Health Services (Fictional Healthcare Organization) |
| Date | 2026-12-04 |
| Status | Completed – Planning Stage |
| Project Approach | Manual First – Automation Learning |

## 2. Objective

The objective of this activity was to determine appropriate risk treatment options for the identified information security risks, define proposed treatment actions, assign responsible roles, and identify relevant ISO/IEC 27001:2022 Annex A controls.

## 3. Work Performed

The following activities were completed:

- Reviewed the two identified risks and their residual risk levels.
- Selected risk mitigation as the treatment option for both risks.
- Defined proposed security controls and treatment actions.
- Identified responsible organizational roles and treatment priorities.
- Established proposed target residual risk levels.
- Identified relevant ISO/IEC 27001:2022 Annex A controls.
- Developed a preliminary Statement of Applicability (SoA).
- Created a Risk Control Mapping table to link risks, treatment plans and Annex A controls.
- Created a Control Annex A Mapping table to link existing internal controls with relevant Annex A controls.

## 4. Risk Treatment Decisions

| Treatment ID | Risk ID | Current Risk Level | Treatment Option | Proposed Control | Expected Residual Level |
|---|---|---|---|---|---|
| TRT-001 | RSK-001 | High | Mitigate | Multi-Factor Authentication (MFA) | Moderate |
| TRT-002 | RSK-002 | High | Mitigate | Immutable Backup Protection | Moderate |

The expected residual levels represent treatment targets. They have not been achieved or verified.

## 5. Proposed Treatment Actions

### TRT-001 – Patient Record Access Risk

- Enforce MFA for all accounts accessing patient records.
- Conduct regular phishing awareness training.
- Perform periodic user access reviews.

Responsible role: IT Security Manager.

### TRT-002 – Backup Protection Risk

- Implement immutable backup storage.
- Restrict backup administration privileges.
- Monitor backup access.
- Conduct scheduled backup restoration tests.

Responsible role: IT Infrastructure Manager.

## 6. Annex A Control Selection

The following controls from ISO/IEC 27001:2022 Annex A were identified as relevant to the proposed treatments:

**TRT-001:**
- A.5.15 – Access control
- A.5.17 – Authentication information
- A.5.18 – Access rights
- A.6.3 – Information security awareness, education and training
- A.8.5 – Secure authentication
- A.8.16 – Monitoring activities

**TRT-002:**
- A.5.30 – ICT readiness for business continuity
- A.8.2 – Privileged access rights
- A.8.13 – Information backup
- A.8.15 – Logging
- A.8.16 – Monitoring activities

The Statement of Applicability records each unique selected control once. The mapping register maintains the relationships between controls, risks and treatment plans.

These selections are preliminary project decisions and require further review against organizational requirements.

## 7. Key Findings and Decisions

- Both identified risks currently have a High residual risk level.
- Risk mitigation was selected as the preferred treatment option for both risks.
- MFA and immutable backup protection were identified as the primary proposed controls.
- Additional supporting controls were identified to address access management, awareness, backup protection, monitoring and recovery.
- Risk ownership and formal approval remain pending.
- Proposed treatment actions have not yet been implemented.
- Annex A implementation statuses remain preliminary and are based on simulated project findings.

## 8. Evidence and Outputs

| Output | Location |
|---|---|
| Risk Treatment Plan | Master GRC workbook – Risk Treatment Plan |
| Statement of Applicability | Master GRC workbook – Statement of Applicability |
| Risk Control Mapping | Master GRC workbook – Risk Control Mapping |
| Control Annex A Mapping | Master GRC workbook – Control Annex A Mapping |
| Annex A Catalogue | Master GRC workbook – Annex A Catalogue |

## 9. Limitations

This activity was conducted using a fictional healthcare organization and simulated assessment information. No actual organizational approvals, control implementations or audit evidence were obtained.

The proposed treatment plans and Annex A mappings should therefore be considered preliminary.

## 10. Completion Status

ACT-009 is completed at the risk treatment planning stage. Formal risk owner approval, treatment implementation and subsequent verification remain outstanding.

The next activity will focus on maintaining and consolidating the GRC risk management records.
