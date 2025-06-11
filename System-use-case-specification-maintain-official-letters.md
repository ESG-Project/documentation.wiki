[← Home](Home) / [Requirements](Requirements) / [System Use Cases](System-use-cases) / [System Use Cases Specification](System-use-cases-specification)

| **Identification** | UC09 |
| --- | --- |
| **Use case** | Maintain official letters |
| **Actors** | Administrator, Technician |
| **Stakeholders and interests** | Consulting company: Ability to maintain the official letters of each project. |
| **Pre-conditions** | User is logged into the system as an administrator or technician; <br> Has at least one registered client; <br> Has at least one registered project. |
| **Minimum guarantees** | System prevents duplicate records. |
| **Success guarantees** | User performs any CRUD manipulation of official letters. |

| **Main Success Scenario** |
| --- |
| 1. This use case begins when the user selects the option to list official letters of a project; <br> 2. The system redirects to a list of registered official letters linked to the project; <br> 3. The user then accesses the option to register a new craft; <br> 4. The system redirects to the craft registration form; <br> 5. The user fills in the craft's information; <br> 6. The user selects the save option; <br> 7. The system informs that the craft has been successfully registered. |

| **Extensions** |
| --- |
| **3a. Edit craft** <br> 3a1. The user then accesses the option to edit craft; <br> 3a2. The system then enables the function to make changes to the fields; <br> 3a3. The user selects the save option; <br> 3a4. The system informs that the craft has been successfully updated. |
| **3b. Delete craft** <br> 3b1. The user then accesses the option to delete craft; <br> 3b2. The system then requests confirmation of the deletion; <br> 3b3. The user selects the confirm option; <br> 3b4. The system informs that the craft has been successfully deleted. |
