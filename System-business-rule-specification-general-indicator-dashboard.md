[← Home](Home) / [Requirements](Requirements) / [Business Rules](Business-rules)

This business rule specifies the functionality and content of the general indicator dashboard for phytosociological analyses.

## Rule Details

| Field | Content |
|-------|---------|
| **Identification** | BR16 |
| **Business Rule** | General Indicator Dashboard |
| **Description** | Displays a consolidated dashboard of key phytosociological indicators, updated in real-time, for selected analyses. |
| **Source** | System Requirements |
| **Priority** | High |
| **Status** | Active |

## Implementation Details
- The **"General" tab** displays a consolidated dashboard with key indicators and a summary of the selected phytosociological analysis.
- This panel is only accessible if the selected analysis has **specimen data entered** and **basic calculations** (Density, Dominance, Frequency, Volume) have been processed.
- **Displayed Analysis Registration Data:** Name, Coordinates, Date, Description, Observations.
- **Displayed Analysis Indicators:** Total Number of Individuals, Number of Species, Density (ind/ha), Basal Area (m²/ha), Volume (m³/ha), Replacement Volume (m³), Number of Plots, Sampled Area (ha), Collector's Curve, Shannon Index (H’), Simpson Index (D), Pielou's Equitability Index (J’).
- All indicators are **clickable** for potential drill-down or further details (if applicable).
- The dashboard is **updated in real-time** as new specimen data is added or altered, or calculations are processed.
- **Graphs presented** include:
    - **Phytosociological Parameters Graph:** Displays Absolute Dominance (DA), Relative Dominance (DR), Absolute Frequency (FA), Relative Frequency (FR), Absolute Dominance (DoA), Relative Dominance (DoR), Cover Value Index (IVC), and Importance Value Index (IVI).
    - **Collector's Curve Graph:** Displays Number of species (Y-axis) against Sampled area (m²) based on plots.

## Related Components
- General Dashboard Module
- Real-time Data Processor
- Graphing Library
- Analysis Data Store

## History
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-07-29 | System | Initial version |

## Notes
- Provides a quick executive overview for preliminary decision-making.
- Enables users to track the progress and key metrics of their forest inventories.

## Related Documents
- [System Use Case Specification: View Analysis Dashboard](System-use-case-specification-view-analysis-dashboard)
- [System Interaction Diagram: Dashboard Data Flow](System-interaction-diagram-dashboard-data-flow)
