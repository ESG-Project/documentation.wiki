[← Home](Home) / [Requirements](Requirements) / [System Use Cases](System-use-cases) / [System Use Cases Specification](System-use-cases-specification)

| **Identification** | UC04 |
| --- | --- |
| **Use case** | Maintain projects |
| **Actors** | Administrator, Technician |
| **Stakeholders and interests** | Consulting company: Ability to maintain the projects of each client of the company. |
| **Pre-conditions** | User is logged into the system as an administrator or technician; <br> Has at least one registered client. |
| **Minimum guarantees** | System prevents duplicate records. |
| **Success guarantees** | User performs any CRUD manipulation of projects. |

| **Main Success Scenario** |
| --- |
| 1. This use case begins when the user selects the option to list projects of a client; <br> 2. The system redirects to a list of registered projects linked to the client; <br> 3. The user then accesses the option to register a new project; <br> 4. The system redirects to the project registration form; <br> 5. The user fills in the project's information; <br> 6. The user selects the save option; <br> 7. The system informs that the project has been successfully registered. |

| **Extensions** |
| --- |
| **3a. Edit project** <br> 3a1. The user then accesses the option to edit project; <br> 3a2. The system then enables the function to make changes to the fields; <br> 3a3. The user selects the save option; <br> 3a4. The system informs that the project has been successfully updated. |
| **3b. Delete project** <br> 3b1. The user then accesses the option to delete project; <br> 3b2. The system then requests confirmation of the deletion; <br> 3b3. The user selects the confirm option; <br> 3b4. The system informs that the project has been successfully deleted. |
