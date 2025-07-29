[← Home](Home) / [Requirements](Requirements) / [Business Rules](Business-rules)

This business rule details the comprehensive display of information for an individual specimen when selected by a user.

## Rule Details

| Field | Content |
|-------|---------|
| **Identification** | BR12 |
| **Business Rule** | Specimen Details |
| **Description** | Provides a comprehensive view of all attributes of a selected specimen. |
| **Source** | System Requirements |
| **Priority** | Medium |
| **Status** | Active |

## Implementation Details
- Upon selecting a specimen from the list, the system displays all its complete details.
- Displayed attributes include: **ID**, **Plot**, **Species**, **Family**, **DBH**, **CBHs** (all recorded values), **Height**, **Basal Area**, **Registration Date**, **Coordinates** (latitude and longitude), and **Observations**.
- The details view is read-only, unless an edit action is explicitly initiated (covered by BR13).

## Related Components
- Specimen Detail View
- Data Display Panels

## History
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-07-29 | System | Initial version |

## Notes
- Critical for detailed data verification and quality assurance.
- Consolidates all relevant information about a single specimen.

## Related Documents
- [System Use Case Specification: View Specimen Details](System-use-case-specification-view-specimen-details)
- [System Interaction Diagram: Specimen Detail Display](System-interaction-diagram-specimen-detail-display)
