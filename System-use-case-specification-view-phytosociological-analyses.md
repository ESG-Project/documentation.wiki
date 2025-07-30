[← Home](Home) / [Requirements](Requirements) / [System Use Cases](System-use-cases) / [System Use Cases Specification](System-use-cases-specification)

| | |
| --- | --- |
| **Identification** | UC20 |
| **Use case** | View Phytosociological Analyses of a Project |
| **Actors** | User |
| **Stakeholders and interests** | Forest Inventory Analyst: Needs to quickly see all analyses under a project to manage their work. <br> Project Manager: Requires an overview of ongoing and completed analyses within their projects. |
| **Pre-conditions** | User is logged into the system. <br> At least one project is pre-registered in the system. |
| **Minimum guarantees** | System displays an empty list or a "No analyses found" message if no data exists or matches filters. |
| **Success guarantees** | A list of Phytosociological Analyses for the selected project is displayed, paginated and sortable. |

## Main Success Scenario
| User Action | System Response |
| --- | --- |
| 1. This use case begins when the user accesses the projects page. | 2. The system displays a list of projects. |
| 3. The user selects a project. | 4. The system displays the selected project's details. |
| 5. The user accesses the "Phytosociological Analyses" tab of the selected project. | 6. The system queries the database and retrieves the list of Phytosociological Analyses associated with that project. |
| | 7. The system displays the list of Phytosociological Analyses in a table format, including columns for Title, Description, Status, Sampled Area, and Collection Start Date. |

## Special Requirements

- **Project Filtering**: The list of analyses is always filtered by the currently selected project.
- **Displayed Columns**: List must include Title, Description, Status, Sampled Area, and Collection Start Date.
- **Sorting and Pagination**: Results must be sortable by columns and paginated.

## Related Documents
- [System Business Rule Specification: Analysis Viewing and Search (BR04)](System-business-rule-specification-analysis-viewing-search)
- [User Story: US014](US014)