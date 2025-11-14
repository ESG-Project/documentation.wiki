[← Home](Home) / [Requirements](Requirements) / [Business Rules](Business-rules)

# BR11 – Specimen Viewing

This business rule defines how users can view registered specimens in a table format, providing sorting, pagination, and search functionalities.

---

## Rule Details

| Field | Content |
|-------|---------|
| **Identification** | BR11 |
| **Business Rule** | Specimen Viewing |
| **Description** | Displays specimen data in a sortable, paginated table by analysis, with search capabilities. |
| **Source** | System Requirements |
| **Priority** | Medium |
| **Status** | Active |

---

## Implementation Details
- A table displays specimen data for the selected analysis, including columns for **Plot**, **Species**, **Family**, **DBH**, **Height**, **Basal Area**, and **Registration Date**.
- Users can **sort** the table by any column.
- The table supports **pagination** for efficient viewing of large datasets.
- A **search functionality** allows filtering specimens by **Species**, **Family**, or **Plot**.
- **DBH (Diameter at Breast Height)** is stored in **centimeters**.
- **Basal Area** must be **automatically calculated** by the system according to the formulas in the Calculation Rules section.

---

## 📐 Calculation Rules

### CR11.1 – DBH Conversion
DBH is recorded in **centimeters**, but the basal area calculation requires DBH in **meters**.
- DBH(m) = DBH(cm) / 100

Basal area (**G**) must be calculated in **square meters (m²)** using the following formula:
- G = (π × DBH(m)²) / 4

Where:  
- **DBH(cm)** = Diameter at Breast Height (in centimeters)  
- **DBH(m)** = DBH converted to meters  
- **G** = Basal Area (m²)  
- π ≈ 3.1416

---

## Related Components
- Specimen List Table  
- Pagination Control  
- Sortable Column Headers  
- Search Input Field  

---

## History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-07-29 | System | Initial version |
| 1.1 | 2025-11-14 | ChatGPT | Added calculation rules for DBH conversion and basal area |

---

## Notes
- Provides an overview of recorded data, aiding in data verification.  
- Basal Area is **system-calculated**, ensuring consistency.  
- Enhances data accessibility and navigability for users.


