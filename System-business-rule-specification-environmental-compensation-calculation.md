[← Home](Home) / [Requirements](Requirements) / [Business Rules](Business-rules)

This business rule specifies the comprehensive calculation and display of environmental compensation and mandatory forest replacement obligations based on project data and specific state legislation.

## Rule Details

| Field | Content |
|-------|---------|
| **Identification** | BR19 |
| **Business Rule** | Environmental Compensation Calculation |
| **Description** | Calculates financial and/or area-based compensation based on entered and derived data. Includes state-level rule support. |
| **Source** | System Requirements |
| **Priority** | High |
| **Status** | Active |

## Implementation Details
- **Pre-condition:** The associated phytosociological analysis must have specimen data entered and basic calculations (Density, Dominance, Frequency, Volume) processed. Intervention (suppression) areas must be defined in the system.
- This rule orchestrates the sub-rules related to input, calculation logic, display, and error handling for environmental compensation.

## Related Components
- Environmental Compensation Calculator Module
- Legislation Database/Rule Engine
- Data Input Forms
- Graphing and Reporting Modules
- Notification System

## History
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-07-29 | System | Initial version |
| 1.1 | 2025-07-30 | Gemini | Refactored into sub-rules for clarity. |

## Notes
- Serves as the high-level definition for all environmental compensation functionalities.

## Related Documents
- [System Use Case Specification: Calculate Environmental Compensation](System-use-case-specification-calculate-environmental-compensation)
- [System Interaction Diagram: Compensation Calculation Workflow](System-interaction-diagram-compensation-calculation-workflow)
