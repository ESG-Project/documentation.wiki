[← Home](Home) / [Requirements](Requirements) / [System Use Cases](System-use-cases) / [System Use Cases Specification](System-use-cases-specification)

| | |
| --- | --- |
| **Identification** | UC36 |
| **Use case** | Access Environmental Impact Assessment Section |
| **Actors** | User |
| **Stakeholders and interests** | Environmental Planner: Needs to assess the potential impact of vegetation removal and plan mitigation measures. |
| **Pre-conditions** | The user is in an active Phytosociological Analysis. <br> Inventory data for the analysis is available and processed (UC25, UC33, UC34, UC35 have been completed). |
| **Minimum guarantees** | System indicates if data is insufficient for dashboard display. |
| **Success guarantees** | The interface for the "Environmental Impact Assessment" section is displayed for the selected Analysis, pre-loaded with key estimated data. |

## Main Success Scenario
| User Action | System Response |
| --- | --- |
| 1. This use case begins when the user, from the Phytosociological Analysis overview, selects the "Environmental Impact" option/tab. | 2. The system verifies that the analysis has processed inventory data. |
| | 3. The system loads and displays the interface for environmental impact assessment and planning, pre-loading relevant analysis data, including Estimated Total Volume (m³) and Total Density (ind/ha). |
| 4. The user can select different cubing models (regional models). | 5. The system adjusts the volume and density estimations based on the selected cubing model. |

## Special Requirements

- **Availability**: The "Environmental Impact" tab must be active only with processed data.
- **Displayed Indicators**: Must display Estimated Total Volume (m³) and Total Density (ind/ha).
- **Cubing Model Selection**: Allows selection of various regional cubing models.

## Related Documents
- [System Business Rule Specification: Volume and Density Estimated (BR18)](System-business-rule-specification-volume-density-estimated)
- [User Story: US028](US028)