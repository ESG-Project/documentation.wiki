[← Home](Home) / [Requirements](Requirements) / [Business Rules](Business-rules)

This business rule defines the deletion constraints for a phytosociological analysis.

## Rule Details

| Field | Content |
|-------|---------|
| **Identification** | BR06 |
| **Business Rule** | Phytosociological Analysis Deletion |
| **Description** | Deletion of an analysis is irreversible and requires explicit confirmation. |
| **Source** | Stakeholder Interview |
| **Priority** | Medium |
| **Status** | Active |

## Implementation Details
- Deletion is only available for analyses not yet used in reports or calculations
- System prompts user with confirmation dialog: "Are you sure you want to permanently delete this analysis?"
- Deletion is logged with user ID, date, and analysis title

## Related Components
- Delete Button with Modal Dialog
- Logging System
- Analysis Status Checker

## History
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-07-29 | System | Initial version |

## Notes
- Deleted analyses cannot be recovered
- Admins may restrict deletion to certain roles

## Related Documents
- [System Use Case Specification: Delete Analysis](System-use-case-specification-delete-analysis)
- [System Interaction Diagram: Delete Workflow](System-interaction-diagram-delete-analysis)