[← Home](Home) / [Requirements](Requirements) / [System Use Cases](System-use-cases) / [System Use Cases Specification](System-use-cases-specification)

| **Identification** | UC16 |
| --- | --- |
| **Use case** | Generate and export commercial proposal |
| **Actors** | Administrator, Technician |
| **Stakeholders and interests** | Consulting company: Ability to generate a comprehensive commercial proposal document and export it for sharing with clients. |
| **Pre-conditions** | User is logged into the system as an administrator or technician; <br> System has access to the saved proposal details in the database. |
| **Minimum guarantees** | System generates a proposal document without errors. |
| **Success guarantees** | User successfully generates and exports a commercial proposal document. |

| **Main Success Scenario** |
| --- |
| 1. This use case begins when the user selects a completed proposal to generate the document; <br> 2. The system retrieves the details of the selected proposal from the database; <br> 3. The system compiles the proposal details into a comprehensive document format (e.g., PDF, DOCX); <br> 4. The system provides an option for the user to download or export the generated document; <br> 5. The user downloads or exports the proposal document; <br> 6. The system confirms the successful generation and export of the document to the user. |

| **Extensions** |
| --- |
| **3a. Error during document generation** <br> 3a1. The system detects an error in generating the document; <br> 3a2. The system displays an error message to the user; <br> 3a3. The user retries the generation process. |

| **Alternative Flows** |
| --- |
| **5a. User cancels the export action** <br> 5a1. The user cancels the export action; <br> 5a2. The system returns to the proposal details page without generating the document. |

| **Special Requirements** |
| --- |
| **Document Format**: The system must support export in common formats (e.g., PDF, DOCX). |
| **Proposal Details**: The document must include all relevant details of the proposal, formatted clearly and professionally. |
