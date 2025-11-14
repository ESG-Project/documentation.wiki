[← Home](Home) / [Requirements](Requirements) / [Business Rules](Business-rules)

This business rule defines the structure, behavior, and displayed content of the **Species Data** view within a phytosociological analysis.  
All values shown in the prototype are **mock data** and do not represent real measurements.

## Rule Details

| Field | Content |
|-------|---------|
| **Identification** | BR18 |
| **Business Rule** | Species Data View |
| **Description** | Displays and manages the list of recorded specimens, allowing filtering, editing, and deletion of entries. |
| **Source** | System Requirements |
| **Priority** | Medium |
| **Status** | Active |

## Implementation Details

- The **“Dados das Espécies”** tab displays all specimens registered in the selected analysis.
- A **search bar** is provided at the top of the view for filtering by:
  - Species name  
  - Plot/parcel  
  - Category  
  - CAP médio  
  - Height (m)
- A button **“Adicionar Espécime”** opens the specimen creation form.

### **Specimens Table**
A paginated and sortable table is displayed with the following columns:

| Column | Description |
|--------|-------------|
| **Parcela (Isolada)** | The plot or isolated sampling unit where the specimen was recorded |
| **Espécie** | Botanical species name |
| **Categoria** | Classification category (e.g., regenerante, juvenil, adulto) |
| **Altura (m)** | Height of the specimen |
| **CAP Médio (cm)** | Mean circumference at breast height calculated from CAP1..CAP6 |
| **Actions** | Edit (✏️), Delete (🗑️), and View Details (➡️) |

Additional table behaviors:
- Sorting per column (ascending/descending)
- Pagination (default: 10 items per page)
- Real-time filtering as the user types

### **Actions**
- **Edit (✏️):** Opens the specimen editing form populated with the current data.
- **Delete (🗑️):** Removes the specimen after user confirmation.
- **View / Details (➡️):** Opens a panel or page showing the complete specimen data.

## Related Components
- Specimen Management Module  
- Species Data Table Component  
- Filtering and Pagination Controls  
- Specimen Creation and Editing Forms  

## History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-07-29 | System | Initial version |

## Notes
- All content in prototypes is illustrative and not based on real ecological calculations.  
- This view focuses solely on **raw specimen records**, not on aggregated phytosociological indicators.  
- Calculations such as CAP Médio, Área Basal, or DBH may be precomputed by the system depending on the specimen registration logic.

## Related Documents
- [System Use Case Specification: Manage Specimens](System-use-case-specification-manage-specimens)  
- [System Interaction Diagram: Specimen Data Flow](System-interaction-diagram-specimen-data-flow)
