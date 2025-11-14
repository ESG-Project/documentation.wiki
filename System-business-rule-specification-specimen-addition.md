[← Home](Home) / [Requirements](Requirements) / [Business Rules](Business-rules)

This business rule defines the requirements for adding new specimens, including data fields, auto-calculations, and validations.

## Rule Details

| Field | Content |
|-------|---------|
| **Identification** | BR08 |
| **Business Rule** | Specimen Addition |
| **Description** | Specifies mandatory and optional fields for new specimen entries, including automatic calculations for DBH and Basal Area, and real-time species autocomplete. |
| **Source** | System Requirements |
| **Priority** | High |
| **Status** | Active |

## Implementation Details
- Mandatory fields for new specimens: Species, Plot (number or "Isolated"), Height (m), and at least one CBH (cm) value (up to 6 possible).
- Optional fields: Family (auto-populated, editable if species not found), Category (Exotic, Invasive Exotic, Protected by Law) and Observations (free text).
- Real-time autocomplete for Species search by cache.
- **Validations:** Height and CBH values must be greater than 0; CBH must have between 1 and 6 values.
- **Automatic Calculations:** DBH (Diameter at Breast Height)(cm)(CAPm/PI) and Basal Area (m²) are calculated by the system based on entered data.
- Data validation occurs upon submission, and the operation can be canceled at any time.

## Related Components
- Specimen Data Entry Form
- Species Autocomplete Service
- Calculation Engine
- Data Validation Module

## History
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-07-29 | System | Initial version |

## Notes
- Ensures data consistency and reduces manual calculation errors.
- Flexibility for field data collection variations (multiple CBH measurements).

## Related Documents
- [System Use Case Specification: Add Specimen](System-use-case-specification-add-specimen)
- [System Interaction Diagram: Specimen Data Entry](System-interaction-diagram-specimen-data-entry)

### Notes:
- The DBH is in cm; to calculate the basal area in m², you must convert DBH(cm) to DBH(m) => DBH(m) = DBH(cm)/100
- The basal area is calculated using the formula: G = (π . DBH²)/4

Label 
- CBH = CAP
- DBH = DAP
- G = Basal Area