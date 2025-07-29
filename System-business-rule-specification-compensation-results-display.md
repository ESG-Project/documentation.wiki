[← Home](Home) / [Requirements](Requirements) / [Business Rules](Business-rules)

This business rule defines how the calculated environmental compensation results and associated graphical representations are displayed to the user.

## Rule Details

| Field | Content |
|-------|---------|
| **Identification** | BR19.3 |
| **Business Rule** | Display of Compensation Results |
| **Description** | Displays compensation summaries and multiple graph types including bar, donut, stacked bar, radar. |
| **Source** | System Requirements (RN017.3) |
| **Priority** | Medium |
| **Status** | Active |

## Implementation Details
- **Compensation Summary:** Displays Total Financial Compensation (R$), Total Native Seedlings for RFO (units), Total Area for Equivalent Area Compensation (ha).
- **Detailed Seedling Compensation (RFO):** Provides a breakdown of seedlings by suppression type and indicates "abated" seedlings from preserved areas.
- **Graph: "Composition of Mandatory Forest Replacement (RFO) in Seedlings" (Bar Chart).**
- **Detailed Equivalent Area Compensation:** Shows Required Equivalent Area (ha) and Remaining Area for Compensation (ha).
- **Graph: "Proportion of Suppressed Areas by Successional Stage" (Pie or Donut Chart).**
- **Conditional Graph: "Environmental Compensation Balance by Area" (Stacked or Grouped Bar Chart)** if area abatement applies.
- **Calculation Details (if applicable for CA = VR x GI):** Displays Reference Value (VR), calculated Impact Degree (GI) with sub-indices (ISB, CAP, IUC) breakdown.
- **Conditional Graph: "Composition of the Environmental Impact Degree (GI)" (Radar or Web Chart)** if detailed GI calculation is used.
- **Recommendations and Additional Measures:** Provides text-based recommendations (e.g., Plant Transplant Plan, Eradication of Invasive Exotic Species Plan, Monitoring Requirements, Destination of Suppressed Material, Suggestions for Compensatory Planting Areas).
- **Legal Notices:** Includes a disclaimer that the calculation is an estimate.

## Related Components
- Environmental Impact Display Interface
- Charting Library
- Reporting Module

## History
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-07-30 | Gemini | Initial version (extracted from BR19) |

## Notes
- Provides a clear and visual overview of compensation obligations for planning and reporting.

## Related Documents
- [System Interaction Diagram: Compensation Results Display](System-interaction-diagram-compensation-results-display)
