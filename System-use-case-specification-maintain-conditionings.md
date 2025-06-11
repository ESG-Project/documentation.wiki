[← Home](Home) / [Requirements](Requirements) / [System Use Cases](System-use-cases) / [System Use Cases Specification](System-use-cases-specification)

| **Identification** | UC07 |
| --- | --- |
| **Use case** | Maintain conditionings |
| **Actors** | Administrator, Technician |
| **Stakeholders and interests** | Consulting company: Ability to maintain the conditionings of each license. |
| **Pre-conditionings** | User is logged into the system as an administrator or technician; <br> Has at least one registered client; <br> Has at least one registered project; <br> Has at least one registered environmental license. |
| **Minimum guarantees** | System prevents duplicate records. |
| **Success guarantees** | User performs any CRUD manipulation of conditionings. |

| **Main Success Scenario** |
| --- |
| 1. This use case begins when the user selects the option to list conditionings of a license; <br> 2. The system redirects to a list of registered conditionings linked to the license; <br> 3. The user then accesses the option to register a new conditioning; <br> 4. The system redirects to the conditioning registration form; <br> 5. The user fills in the conditioning's information; <br> 6. The user selects the save option; <br> 7. The system informs that the conditioning has been successfully registered; <br> 8. The system generates a list with the expected expiration dates for the conditioning. |

| **Extensions** |
| --- |
| **3a. Edit conditioning** <br> 3a1. The user then accesses the option to edit conditioning; <br> 3a2. The system then enables the function to make changes to the fields; <br> 3a3. The user selects the save option; <br> 3a4. The system informs that the conditioning has been successfully updated; <br> 3a5. Returns to step 8 of the main success scenario. |
| **3b. Delete conditioning** <br> 3b1. The user then accesses the option to delete conditioning; <br> 3b2. The system then requests confirmation of the deletion; <br> 3b3. The user selects the confirm option; <br> 3b4. The system informs that the conditioning has been successfully deleted. |
