[← Home](Home) / [Requirements](Requirements) / [Business Rules](Business-rules)

This business rule defines the functionality for users to export and share project reports, tables, and graphs in various standard formats.

## Rule Details

| Field | Content |
|-------|---------|
| **Identification** | BR20 |
| **Business Rule** | Report Export |
| **Description** | Allows users to export project reports, tables, and graphs in various formats (PDF, CSV, JPEG, PNG, ZIP). |
| **Source** | System Requirements |
| **Priority** | High |
| **Status** | Active |

## Implementation Details
- The system supports exporting reports and tables in **PDF**, **CSV**, **PNG**, or **JPEG** formats.
- All generated graphs (including those from the Environmental Impact section) can be exported as image files (**JPEG** or **PNG**).
- An option is provided to **download a .zip file containing all analysis data**, offering a complete data package.
- Export options are conveniently accessible within their respective data viewing sections (e.g., "General" tab, "Forest Inventory" tab, "Environmental Impact" tab).

## Related Components
- Export Module
- Report Generator
- Image Renderer
- File Compressor

## History
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-07-29 | System | Initial version |

## Notes
- Facilitates effective collaboration and sharing of project data with stakeholders.
- Ensures data accessibility and usability in external tools.

## Related Documents
- [System Use Case Specification: Export Reports](System-use-case-specification-export-reports)
- [System Interaction Diagram: Export Workflow](System-interaction-diagram-export-workflow)