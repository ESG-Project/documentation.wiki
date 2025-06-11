[← Home](Home) / [Requirements](Requirements) / [System Use Cases](System-use-cases) / [System Use Cases Specification](System-use-cases-specification)

| **Identification** | UC02 |
| --- | --- |
| **Use case** | Maintain technicians |
| **Actors** | Administrator |
| **Stakeholders and interests** | Consulting company: Ability to maintain information about the company's technicians. |
| **Pre-conditions** | User is logged into the system as an administrator. |
| **Minimum guarantees** | System prevents duplicate records. |
| **Success guarantees** | User performs any CRUD manipulation of technicians. |
| **Business rules** | [BR01](https://github.com/ESG-Project/documentation/wiki/System-business-rule-specification-technician-crud-restriction). |

| **Main Success Scenario** |
| --- |
| 1. This use case begins when the user selects the option to list technicians; <br> 2. The system redirects to a list of registered technicians; <br> 3. The user then accesses the option to register a new technician; <br> 4. The system redirects to the technician registration form; <br> 5. The user fills in the technician's information; <br> 6. The user selects the save option; <br> 7. The system informs that the technician has been successfully registered. |

| **Extensions** |
| --- |
| **3a. Edit technician** <br> 3a1. The user then accesses the option to edit technician; <br> 3a2. The system then enables the function to make changes to the fields; <br> 3a3. The user selects the save option; <br> 3a4. The system informs that the technician has been successfully updated. |
| **3b. Delete technician** <br> 3b1. The user then accesses the option to delete technician; <br> 3b2. The system then requests confirmation of the deletion; <br> 3b3. The user selects the confirm option; <br> 3b4. The system informs that the technician has been successfully deleted. |
