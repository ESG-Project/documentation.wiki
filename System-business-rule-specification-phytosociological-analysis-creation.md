## Business Rule Specification: Phytosociological Analysis Creation

[← Home](Home) / [Requirements](Requirements) / [Business Rules](Business-rules)

This business rule defines the requirements for creating a new Phytosociological Analysis in the system.

## Rule Details

| Field | Content |
|-------|---------|
| **Identification** | BR03 |
| **Business Rule** | Phytosociological Analysis Creation |
| **Description** | Analyses must be created exclusively from an existing Project page. Mandatory fields include Title, Coordinates, Collection Start Date, Plot Data, and Form Factor. Sampled Area must be auto-calculated unless justified. |
| **Source** | Domain Expert / Reverse Engineering |
| **Priority** | High |
| **Status** | Active |

## Implementation Details
- Creation must be initiated from within a selected and existing Project
- The form must validate the presence and format of all required fields
- Sampled Area must be calculated based on Plot Data unless an exception is explicitly justified (AM = QP/AP)
- Form Factor values must be validated against standard acceptable ranges
- Prevent save if required information is missing
- Provide user feedback with validation messages

## Related Components
- Project Module
- Analysis Creation Form
- Validation Module

## History
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-07-29 | System | Initial version |

## Notes
- Ensures data quality and consistency from the point of entry
- Helps in standardized calculation of metrics in subsequent steps
- Justifications for exceptions must be documented and auditable

## Related Documents
- [System Use Case: Create Analysis](System-use-case-specification-create-phytosociological-analysis)
- [Requirements Traceability](Requirements-traceability)

---
Legenda:
- AM = Área Amostrada
- P = Quantidade de Parcelas
- AP = Área da Parcela