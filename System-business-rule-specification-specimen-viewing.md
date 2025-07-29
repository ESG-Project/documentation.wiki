[← Home](Home) / [Requirements](Requirements) / [Business Rules](Business-rules)

This business rule defines how users can view registered specimens in a table format, providing sorting, pagination, and search functionalities.

## Rule Details

| Field | Content |
|-------|---------|
| **Identification** | BR11 |
| **Business Rule** | Specimen Viewing |
| **Description** | Displays specimen data in a sortable, paginated table by analysis, with search capabilities. |
| **Source** | System Requirements |
| **Priority** | Medium |
| **Status** | Active |

## Implementation Details
- A table displays specimen data for the selected analysis, including columns for **Plot**, **Species**, **Family**, **DBH**, **Height**, **Basal Area**, and **Registration Date**.
- Users can **sort** the table by any column.
- The table supports **pagination** for efficient viewing of large datasets.
- A **search functionality** allows filtering specimens by **Species**, **Family**, or **Plot**.

## Related Components
- Specimen List Table
- Pagination Control
- Sortable Column Headers
- Search Input Field

## History
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-07-29 | System | Initial version |

## Notes
- Provides an overview of recorded data, aiding in data verification.
- Enhances data accessibility and navigability for users.

## Related Documents
- [System Use Case Specification: View Specimen List](System-use-case-specification-view-specimen-list)
- [System Interaction Diagram: Specimen List Display](System-interaction-diagram-specimen-list-display)
