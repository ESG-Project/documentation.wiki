[← Home](Home) / [Requirements](Requirements) / [System Use Cases](System-use-cases) / [System Use Cases Specification](System-use-cases-specification)

| **Identification** | UC03 |
| --- | --- |
| **Use case** | Maintain clients |
| **Actors** | Administrator, Technician |
| **Stakeholders and interests** | Consulting company: Ability to maintain information about the company's clients. |
| **Pre-conditions** | User is logged into the system as an administrator or technician. |
| **Minimum guarantees** | System prevents duplicate records. |
| **Success guarantees** | User performs any CRUD manipulation of clients. |

| **Main Success Scenario** |
| --- |
| 1. This use case begins when the user selects the option to list clients; <br> 2. The system redirects to a list of registered clients; <br> 3. The user then accesses the option to register a new client; <br> 4. The system redirects to the client registration form; <br> 5. The user fills in the client's information; <br> 6. The user selects the save option; <br> 7. The system informs that the client has been successfully registered. |

| **Extensions** |
| --- |
| **3a. Edit client** <br> 3a1. The user then accesses the option to edit client; <br> 3a2. The system then enables the function to make changes to the fields; <br> 3a3. The user selects the save option; <br> 3a4. The system informs that the client has been successfully updated. |
| **3b. Delete client** <br> 3b1. The user then accesses the option to delete client; <br> 3b2. The system then requests confirmation of the deletion; <br> 3b3. The user selects the confirm option; <br> 3b4. The system informs that the client has been successfully deleted. |
