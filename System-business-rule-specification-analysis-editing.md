[← Home](Home) / [Requirements](Requirements) / [Business Rules](Business-rules)

This business rule defines the conditions under which a phytosociological analysis can be edited.

## Rule Details

| Field | Content |
|-------|---------|
| **Identification** | BR05 |
| **Business Rule** | Phytosociological Analysis Editing |
| **Description** | Allows editing of fields such as Title, Description, Dates, and Plot Data. Validations from creation are reapplied. |
| **Source** | System Requirements |
| **Priority** | Medium |
| **Status** | Active |

## Implementation Details
- Edit button only visible to authorized users
- Editable fields: Title, Description, Collection Dates, Plot Data, Form Factor
- Validations enforced: required fields, format, range checks
- Auto-calculation logic re-triggered when relevant fields change
- Changes logged for audit purposes

## Related Components
- Analysis Edit Form
- Validation Engine
- Audit Logger

## History
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-07-29 | System | Initial version |

## Notes
- Editing is disabled once the analysis is locked or used in compensation

## Related Documents
- [System Use Case Specification: Edit Analysis](System-use-case-specification-edit-analysis)
- [System Interaction Diagram: Modify Analysis](System-interaction-diagram-edit-analysis)