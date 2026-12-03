# ACT-008 – Control Evidence Review and Residual Risk Assessment

## 1. Activity Information

| Field | Details |
|---|---|
| Activity ID | ACT-008 |
| Project | LankaCare Health Services – GRC Risk Assessment |
| Activity Name | Control Evidence Review and Residual Risk Assessment |
| Framework Reference | ISO/IEC 27001:2022 – Risk Assessment and Risk Treatment |
| Activity Status | Completed |
| Assessment Type | Initial Residual Risk Assessment |
| Assessment Approach | Manual assessment supported by Microsoft Excel |
| Evidence Type | Simulated evidence |
| Date | 04 December 2026 |

## 2. Objective

The objective of this activity was to evaluate the effectiveness of identified security controls using available simulated evidence, identify implementation gaps and determine the residual risk levels for the previously identified risk scenarios.

This activity builds upon the initial risk assessment completed in ACT-007.

The assessment focused on determining whether the identified controls provide sufficient protection against the risks affecting LankaCare's patient records and backup infrastructure.

## 3. Scope

The assessment covered two previously identified risk scenarios:

- RSK-001 – Unauthorised access to patient records through compromised credentials following a phishing attack.
- RSK-002 – Ransomware compromising backup data due to insufficient backup protection.

Six security controls were reviewed across these two scenarios.

The assessment included:

- Review of simulated control evidence.
- Identification of control implementation gaps.
- Evaluation of control effectiveness.
- Assessment of residual likelihood and impact.
- Calculation of residual risk scores.
- Classification of residual risks using the established risk criteria.

## 4. Control Evidence Review

Simulated evidence was used to represent the type of documentation and technical information that might be reviewed during a real GRC assessment.

The findings do not represent evidence collected from an actual organisation.

### 4.1 Control Assessment Findings

| Control ID | Control Name | Implementation Status | Control Effectiveness |
|---|---|---|---|
| CTRL-001 | Phishing Awareness Training | Partially Implemented | Low |
| CTRL-002 | Multi-Factor Authentication | Partially Implemented | Moderate |
| CTRL-003 | Role-Based Access Control | Partially Implemented | Moderate |
| CTRL-004 | Backup Access Restrictions | Partially Implemented | Moderate |
| CTRL-005 | Backup Recovery Testing | Partially Implemented | Moderate |
| CTRL-006 | Backup Protection | Partially Implemented | Low |

### 4.2 Identified Control Gaps

| Control ID | Simulated Evidence Finding | Identified Gap |
|---|---|---|
| CTRL-001 | Training records show that some employees completed phishing awareness training. | Complete staff coverage and phishing simulation results were not demonstrated. |
| CTRL-002 | MFA is enabled for administrative accounts. | MFA enforcement for all accounts accessing patient records was not confirmed. |
| CTRL-003 | User roles exist for different hospital departments. | Periodic access reviews and removal of unnecessary privileges were not demonstrated. |
| CTRL-004 | Backup server access is restricted to selected administrator accounts. | Access review records and monitoring evidence were incomplete. |
| CTRL-005 | Backup restoration testing has been performed. | Achievement of the required Recovery Time Objective (RTO) was not confirmed. |
| CTRL-006 | Backup access restrictions and retention settings exist. | Immutable backup protection was not confirmed. |

## 5. Control Effectiveness Assessment

Control effectiveness was evaluated based on the simulated evidence findings and the gaps identified during the review.

The effectiveness ratings represent provisional assessment judgements.

### 5.1 Effectiveness Assessment

**CTRL-001 – Phishing Awareness Training**

Effectiveness: Low

Only some employees were shown to have completed phishing awareness training. Complete employee coverage and phishing simulation results were not demonstrated.

The available simulated evidence was insufficient to establish that the control effectively reduces phishing-related risks across the organisation.

**CTRL-002 – Multi-Factor Authentication**

Effectiveness: Moderate

MFA was shown to be enabled for administrative accounts. However, enforcement across all accounts accessing patient records was not confirmed.

The control provides some protection against credential-based attacks, but its overall coverage remains uncertain.

**CTRL-003 – Role-Based Access Control**

Effectiveness: Moderate

Department-based user roles were identified. However, periodic access reviews and the removal of unnecessary privileges were not demonstrated.

The control provides a foundation for restricting access, but ongoing access governance requires improvement.

**CTRL-004 – Backup Access Restrictions**

Effectiveness: Moderate

Backup server access was restricted to selected administrator accounts. However, access review records and monitoring evidence were incomplete.

The control provides some protection against unauthorised access, but its effectiveness requires further verification.

**CTRL-005 – Backup Recovery Testing**

Effectiveness: Moderate

Backup restoration testing had been performed. However, achievement of the required Recovery Time Objective was not confirmed.

The available findings indicate that recovery testing exists, but recovery capability has not been fully demonstrated.

**CTRL-006 – Backup Protection**

Effectiveness: Low

Backup access restrictions and retention settings were identified. However, immutable backup protection was not confirmed.

Without confirmation of immutability or equivalent protection against modification and deletion, backup copies may remain exposed to ransomware-related threats.

## 6. Residual Risk Assessment

Residual risk was assessed after considering the combined effect of the relevant security controls.

The assessment used the likelihood and impact criteria established in ACT-006.

### 6.1 Risk Assessment Results

| Risk ID | Risk Scenario | Inherent Likelihood | Inherent Impact | Inherent Score | Residual Likelihood | Residual Impact | Residual Score | Residual Level |
|---|---|---:|---:|---:|---:|---:|---:|---|
| RSK-001 | Phishing-related compromise of patient records | 3 | 5 | 15 | 3 | 5 | 15 | High |
| RSK-002 | Ransomware compromising backup data | 3 | 4 | 12 | 3 | 4 | 12 | High |

### 6.2 RSK-001 – Patient Records

Related controls:

- CTRL-001 – Phishing Awareness Training
- CTRL-002 – Multi-Factor Authentication
- CTRL-003 – Role-Based Access Control

Residual Likelihood: 3 – Possible

The likelihood remains Possible because phishing awareness training coverage is incomplete and MFA enforcement across all accounts accessing patient records has not been confirmed.

Residual Impact: 5 – Severe

The potential impact remains Severe because successful compromise could expose, modify or delete sensitive patient information.

Residual Risk Score:

3 × 5 = 15

Residual Risk Level: High

Assessment conclusion:

The existing controls provide some protection against phishing-related attacks and unauthorised access. However, the identified gaps prevent a justified reduction in the residual risk rating.

### 6.3 RSK-002 – Backup Data

Related controls:

- CTRL-004 – Backup Access Restrictions
- CTRL-005 – Backup Recovery Testing
- CTRL-006 – Backup Protection

Residual Likelihood: 3 – Possible

The likelihood remains Possible because immutable backup protection has not been confirmed, and existing access restrictions and recovery testing have not been fully demonstrated.

Residual Impact: 4 – Major

The potential impact remains Major because ransomware compromising backup copies could prevent recovery and cause significant disruption to hospital services.

Residual Risk Score:

3 × 4 = 12

Residual Risk Level: High

Assessment conclusion:

Existing backup access restrictions and restoration testing provide some protection. However, the absence of confirmed immutable backup protection and unverified recovery performance mean the residual risk remains High.

## 7. Risk Comparison

The comparison between inherent and residual risk demonstrates that neither risk received a lower rating following the control assessment.

| Risk ID | Inherent Risk Level | Residual Risk Level | Change |
|---|---|---|---|
| RSK-001 | High | High | No reduction |
| RSK-002 | High | High | No reduction |

The unchanged risk levels reflect the limitations identified during the simulated evidence review.

Although some security controls were found to be partially implemented, their effectiveness was not sufficient to justify reducing the likelihood or impact ratings.

This does not mean the controls provide no protection. It indicates that the available assessment findings do not support a lower residual risk rating.

## 8. Assessment Methodology

The following process was followed:

1. Identified the security controls associated with each risk scenario.
2. Reviewed the simulated evidence findings for each control.
3. Identified implementation gaps and outstanding evidence requirements.
4. Assigned provisional control effectiveness ratings.
5. Considered the combined effectiveness of the related controls for each risk.
6. Assigned residual likelihood and impact ratings.
7. Calculated residual risk scores using the established scoring methodology.
8. Classified residual risks using the risk bands defined in ACT-006.

The residual risk score was calculated using:

**Residual Risk Score = Residual Likelihood × Residual Impact**

The risk classification followed the project-defined risk bands:

| Score | Risk Level |
|---|---|
| 1–4 | Low |
| 5–9 | Moderate |
| 10–16 | High |
| 17–25 | Critical |

## 9. Limitations and Assumptions

This assessment was conducted using a fictional healthcare organisation and simulated evidence.

The following limitations apply:

- No actual organisational security policies or technical configurations were inspected.
- No real employee training records or phishing simulation results were collected.
- MFA configurations and user access permissions were not independently verified.
- Backup server configurations and access logs were not inspected.
- Backup restoration performance was not independently tested.
- Immutable backup protection was not technically verified.
- Control effectiveness and residual risk ratings represent provisional assessment judgements.

Consequently, the findings should not be interpreted as verified audit conclusions or evidence of actual organisational compliance.

A real-world assessment would require evidence collection, validation, stakeholder discussions and appropriate technical testing.

## 10. Recommendations

Based on the identified gaps, the following improvements are recommended:

| Control ID | Recommended Improvement |
|---|---|
| CTRL-001 | Establish complete employee phishing awareness training coverage and conduct periodic phishing simulations. |
| CTRL-002 | Verify and enforce MFA across all accounts accessing patient records and other critical systems. |
| CTRL-003 | Conduct periodic user access reviews and remove unnecessary permissions. |
| CTRL-004 | Strengthen backup administrator access reviews and monitoring. |
| CTRL-005 | Conduct documented backup restoration tests and verify achievement of the defined RTO. |
| CTRL-006 | Evaluate and implement immutable or equivalent protected backup storage to improve ransomware resilience. |

These recommendations should be considered during the subsequent risk treatment activity.

## 11. Conclusion

ACT-008 completed the simulated control evidence review and initial residual risk assessment for LankaCare Health Services.

Six security controls were evaluated, and implementation gaps were identified across phishing awareness, MFA coverage, access governance, backup access restrictions, recovery testing and backup protection.

Both assessed risks remain classified as High:

- RSK-001 – Patient Records: Residual Score 15 (High).
- RSK-002 – Backup Data: Residual Score 12 (High).

The assessment demonstrates that partially implemented controls do not automatically result in reduced residual risk.

Further control improvements and evidence verification are required before a reduction in the assessed risk levels can be justified.

The identified gaps and recommendations will provide input for the subsequent risk treatment activity.

---

**Activity Status: Completed**

**Evidence and Supporting Workbooks:**
- Asset Inventory Register
- Risk Scenario Register
- Control Assessment Register
- Control Evidence Review
- Risk Assessment Register
- Risk Assessment Criteria
- Residual Risk Register
