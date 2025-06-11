[← Home](Home) / [Requirements](Requirements) / [System Use Cases](System-use-cases) / [System Use Cases Specification](System-use-cases-specification)

| **Identification** | UC10 |
| --- | --- |
| **Use case** | Maintain complements |
| **Actors** | Administrator, Technician |
| **Stakeholders and interests** | Consulting company: Ability to maintain the complements of each letter. |
| **Pre-conditions** | User is logged into the system as an administrator or technician; <br> Has at least one registered client; <br> Has at least one registered project; <br> Has at least one registered letter. |
| **Minimum guarantees** | System prevents duplicate records. |
| **Success guarantees** | User performs any CRUD manipulation of complements. |

| **Main Success Scenario** |
| --- |
| 1. This use case begins when the user selects the option to list complements of a letter; <br> 2. The system redirects to a list of registered complements linked to the letter; <br> 3. The user then accesses the option to register a new complement; <br> 4. The system redirects to the complement registration form; <br> 5. The user fills in the complement's information; <br> 6. The user selects the save option; <br> 7. The system informs that the complement has been successfully registered. |

| **Extensions** |
| --- |
| **3a. Edit complement** <br> 3a1. The user then accesses the option to edit complement; <br> 3a2. The system then enables the function to make changes to the fields; <br> 3a3. The user selects the save option; <br> 3a4. The system informs that the complement has been successfully updated. |
| **3b. Delete complement** <br> 3b1. The user then accesses the option to delete complement; <br> 3b2. The system then requests confirmation of the deletion; <br> 3b3. The user selects the confirm option; <br> 3b4. The system informs that the complement has been successfully deleted. |
