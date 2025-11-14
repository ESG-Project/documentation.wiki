[← Home](Home) / [Requirements](Requirements) / [Business Rules](Business-rules)

# BR12 – Specimen Details

This business rule details the comprehensive display of information for an individual specimen when selected by a user.

---

## Rule Details

| Field | Content |
|-------|---------|
| **Identification** | BR12 |
| **Business Rule** | Specimen Details |
| **Description** | Provides a comprehensive view of all attributes of a selected specimen. |
| **Source** | System Requirements |
| **Priority** | Medium |
| **Status** | Active |

---

## Implementation Details
- When the user selects a specimen from the Specimen List (BR11), the system displays a **read-only detailed view** of all data associated with that specimen.
- Displayed attributes include:
  - **ID**
  - **Plot**
  - **Species**
  - **Family**
  - **CAP1…CAP6** (raw circumference inputs)
  - **ABI** (Individual Basal Area, computed from CAP1…CAP6)
  - **CAP Mean** (computed)
  - **DBH (DAP)** in cm and m (computed)
  - **Basal Area (G)** in m² (computed)
  - **Height**
  - **Volume** and **Volume³** (computed)
  - **Registration Date**
  - **Observations**
- All computed attributes follow the formulas defined in **BR11 – Calculation Rules**.
- The view is **read-only**, unless the user initiates an edit operation (see BR13).

---

## Related Components
- Specimen Detail View  
- Data Display Panels  

---

## History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-07-29 | System | Initial version |

---

## Notes
- Ensures full transparency of all measurement inputs (CAP1…CAP6) and derived metrics.
- Supports verification, validation, and auditing of specimen records.
- Computed attributes (ABI, CAP Mean, DBH, Basal Area, Volume) are **never manually entered**, ensuring data consistency.

---

## Related Documents
- [System Use Case Specification: View Specimen Details](System-use-case-specification-view-specimen-details)
- [System Interaction Diagram: Specimen Detail Display](System-interaction-diagram-specimen-detail-display)
