[← Home](Home) / [Requirements](Requirements) / [Business Rules](Business-rules)

This business rule defines how users can search for and view phytosociological analyses.

## Rule Details

| Field | Content |
|-------|---------|
| **Identification** | BR04 |
| **Business Rule** | Analysis Viewing and Search |
| **Description** | Users can view analyses filtered by project, sorted and paginated. Search by Title or Description. Display message when no result is found. |
| **Source** | System Requirements |
| **Priority** | Medium |
| **Status** | Active |

## Implementation Details
- Users can filter analyses by associated project
- The list is paginated with sorting by Title or Date
- Free-text search enabled for Title and Description
- A message "No analyses found" is displayed when results are empty
- UI provides consistent layout across filters and results

## Related Components
- Analysis List Page
- Search and Filter Components
- Project Context Manager

## History
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-07-29 | System | Initial version |

## Notes
- Enhances usability and navigation
- Supports both exact and partial search queries

## Related Documents
- [System Use Case Specification: Search Analysis](System-use-case-specification-search-phytosociological-analysis)
- [System Interaction Diagram: Search and Display Analysis](System-interaction-diagram-search-analysis)

---
