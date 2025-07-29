[← Home](Home) / [Requirements](Requirements) / [Business Rules](Business-rules)

This business rule governs how specimens are accessed and managed within a selected phytosociological analysis.

## Rule Details

| Field | Content |
|-------|---------|
| **Identification** | BR07 |
| **Business Rule** | Specimen Access and Management |
| **Description** | Specimens are only manageable when an analysis is selected and active. Access via "Species Data" tab for all operations. |
| **Source** | System Prototype |
| **Priority** | High |
| **Status** | Active |

## Implementation Details
- Access to specimen operations (view, add, edit, delete) is only enabled when an analysis is selected
- Specimens are accessed via the "Species Data" tab inside the analysis workspace
- UI disables specimen options if no analysis is selected
- Attempting direct URL access without context should redirect or block the action

## Related Components
- Species Data Tab
- Analysis Context Handler
- Navigation Guard

## History
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-07-29 | System | Initial version |

## Notes
- Prevents inconsistent specimen data unrelated to any analysis

## Related Documents
- [System Use Case Specification: Manage Specimens](System-use-case-specification-manage-specimens)
- [System Interaction Diagram: Specimen Workflow](System-interaction-diagram-specimen-workflow)