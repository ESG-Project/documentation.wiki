[← Home](Home) / [Requirements](Requirements) / [Business Rules](Business-rules)

This business rule specifies the functionality for administrators and moderators to review and manage submitted specimen data change requests.

## Rule Details

| Field | Content |
|-------|---------|
| **Identification** | BR14 |
| **Business Rule** | Request Analysis (Admin/Moderator) |
| **Description** | Provides administrators/moderators with a list of specimen change requests with filtering options for review. |
| **Source** | System Requirements |
| **Priority** | High |
| **Status** | Active |

## Implementation Details
- Administrators and moderators have access to a dedicated list displaying all specimen change requests.
- The list includes: **Request ID**, **Specimen ID**, **Current Data**, **Proposed Data**, **Requesting User**, **Date of Request**, **Status**, and **Comment**.
- **Filtering options** are available by: **status** (e.g., Pending, Approved, Rejected), **requesting user**, and **associated analysis**.
- The list is sortable by relevant columns (e.g., Date, Status).

## Related Components
- Administrator/Moderator Dashboard
- Change Request List View
- Filtering and Sorting Controls

## History
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-07-29 | System | Initial version |

## Notes
- Facilitates efficient review and decision-making on data changes.
- Centralizes oversight of data integrity.

## Related Documents
- [System Use Case Specification: Review Change Requests](System-use-case-specification-review-change-requests)
- [System Interaction Diagram: Admin Review Workflow](System-interaction-diagram-admin-review-workflow)
