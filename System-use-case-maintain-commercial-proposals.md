| **Identification** | UC15 |
| --- | --- |
| **Use case** | Maintain commercial proposals for each client |
| **Actor** | Administrator, Technician |
| **Stakeholders and interests** | Consulting company: Ability to create, read, update, and delete detailed commercial proposals for each client. |
| **Pre-conditions** | User is logged into the system as an administrator or technician; <br> System has access to relevant client and proposal data storage. |
| **Minimum guarantees** | System prevents invalid proposal entries. |
| **Success guarantees** | User successfully manages comprehensive commercial proposals for clients. |

| **Main Success Scenario** |
| --- |
| 1. This use case begins when the user selects a client to manage proposals; <br> 2. The system displays the list of commercial proposals for the selected client; <br> 3. The user selects to create a new proposal; <br> 4. The user enters the general information of the proposal (e.g., title); <br> 5. The user fills in the list of objectives; <br> 6. The user specifies the list of investments by selecting products offered by the company and defining a value for each product; <br> 7. The user defines the payment terms, including down payment, installment options, or a customized payment plan; <br> 8. The user sets the timelines for the start and end of activities for each deliverable product; <br> 9. The user adds a descriptive text about exclusions; <br> 10. The user lists documentation items; <br> 11. The user saves the proposal; <br> 12. The system validates the input and saves the proposal details in the database; <br> 13. The system generates a commercial proposal document for export; <br> 14. The system confirms the creation of the proposal to the user. |

| **Extensions** |
| --- |
| **7a. Invalid proposal details entered** <br> 7a1. The system detects the invalid details; <br> 7a2. The system displays an error message to the user; <br> 7a3. The user corrects the details and resubmits. |

| **Alternative Flows** |
| --- |
| **6a. User cancels the action** <br> 6a1. The user cancels the action; <br> 6a2. The system returns to the proposals list without making any changes. |

| **Special Requirements** |
| --- |
| **Investment List**: Products must be selected from those registered by the administrator, with the option to define a value for each selected product. |
| **Payment Terms**: Must include options for down payment, installment plans, or customized payment methods. |
| **Timelines**: Must specify start and end dates for activities related to deliverable products. |
| **Proposal Document**: The system must generate a comprehensive commercial proposal document for export. |
| **Form Continuation**: The user can exit the form at any point and must be able to return to the step where they left off. |
