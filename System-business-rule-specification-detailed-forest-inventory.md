[← Home](Home) / [Requirements](Requirements) / [Business Rules](Business-rules)

This business rule defines the generation and display of a detailed forest inventory table, including both raw and aggregated statistical data for an analysis.

## Rule Details

| Field | Content |
|-------|---------|
| **Identification** | BR17 |
| **Business Rule** | Detailed Forest Inventory |
| **Description** | Generates a complete forest inventory table with raw specimen data and aggregated statistics, offering customization and filtering. |
| **Source** | System Requirements |
| **Priority** | High |
| **Status** | Active |

## Implementation Details
- The **"Forest Inventory" tab** allows users to generate and view a comprehensive table of the forest inventory.
- The table displays **raw data for each specimen** (including Height (m), DBH (cm), Individual Volume (m³), and Individual Basal Area (m²)).
- **Aggregated statistics by species** are included: Mean, Standard Deviation, and Variance for DBH, Height, and Basal Area.
- **General sample inventory statistics** for the analysis are also displayed: Sampling Error (for Density, Basal Area, Volume), Significance Level, Coefficient of Variation (CV), and Confidence Interval (CI).
- **Intermediate calculations** such as DBH (m), DBH² (m), Individual Basal Area (IBA) or Total IBA, and Form Factor can be displayed or used as a basis for columns.
- Users have the option to **customize which columns to display** for relevant information.
- The table is **paginable** and supports **advanced filters** (e.g., by species, by plot, by DBH/Height range, by volume range).

## Related Components
- Forest Inventory Report Generator
- Data Aggregation Module
- Table Display Component
- Filtering and Pagination Controls

## History
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-07-29 | System | Initial version |

## Notes
- Essential for validating data quality and ensuring the robustness of the survey.
- Provides all necessary information for final technical reports.

## Related Documents
- [System Use Case Specification: Generate Forest Inventory](System-use-case-specification-generate-forest-inventory)
- [System Interaction Diagram: Inventory Data Flow](System-interaction-diagram-inventory-data-flow)
