[← Home](Home) / [Requirements](Requirements) / [Business Rules](Business-rules)

This business rule defines the content, behavior, and structure of the **Forest Inventory** view within a phytosociological analysis.  
All values shown in the prototype are **mock data** and must not be interpreted as real analytical results.

## Rule Details

| Field | Content |
|-------|---------|
| **Identification** | BR17 |
| **Business Rule** | Forest Inventory View |
| **Description** | Displays raw specimen data and summary inventory indicators, including volume, basal area, density, and dataset-level metrics. |
| **Source** | System Requirements |
| **Priority** | Medium |
| **Status** | Active |

## Implementation Details

- The **"Inventário Florestal" tab** provides a structured view of the forest inventory for the selected analysis.
- A **horizontal bar chart** displays the main inventory indicators for the analysis:
  - **Volume (m³/ha)**
  - **Área Basal (m²/ha)**
  - **Densidade (ind/ha)**
- A set of **summary indicator cards** displays key metrics:
  - Número de indivíduos  
  - Número de espécies  
  - DAP Médio (cm)  
  - Altura Média (m)  
  - Densidade (ind/ha)  
  - Volume Total (mst ou m³)
- A **paginated and sortable table** displays individual specimen data, including:
  - ID  
  - Espécie  
  - Volume Ind. (m³)  
  - Parcela  
  - DAP (cm)  
  - Altura (m)  
  - Área Basal (m²)  
  - Desvio Padrão (se aplicável por espécie)
- A **search bar** allows filtering by species, plot, ID, DBH, height, or volume.
- Edit (✏️) and delete (🗑️) actions are available for each specimen.
- All indicators update automatically when specimen data is inserted, edited, or deleted.

## Related Components

- Inventory Calculation Module  
- Forest Inventory Table Component  
- Specimen Data Store  
- Chart Rendering Engine  
- Filtering and Pagination Controls

## History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-07-29 | System | Initial version |

## Notes

- All displayed values in the prototype are placeholders and must not be treated as real results.  
- This view focuses on **raw specimen-level data** and **basic inventory metrics**.  
- Advanced statistical indicators (sampling error, variance, CV, CI) are **not part of this screen** and may be implemented in a separate reporting feature.

## Related Documents

- [System Use Case Specification: View Forest Inventory](System-use-case-specification-view-forest-inventory)  
- [System Interaction Diagram: Inventory Data Flow](System-interaction-diagram-inventory-data-flow)
