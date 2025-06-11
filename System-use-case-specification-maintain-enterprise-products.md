[← Home](Home) / [Requirements](Requirements) / [System Use Cases](System-use-cases) / [System Use Cases Specification](System-use-cases-specification)

| **Identification** | UC14 |
| --- | --- |
| **Use case** | Maintain offered products |
| **Actors** | Administrator |
| **Stakeholders and interests** | Consulting company: Ability to create, read, update, and delete the products offered by the company for commercial proposal preparation. |
| **Pre-conditions** | User is logged into the system as an administrator; <br> System has access to relevant product data storage. |
| **Minimum guarantees** | System prevents invalid product entries. |
| **Success guarantees** | Administrator successfully manages product information. |

| **Main Success Scenario** |
| --- |
| 1. This use case begins when the administrator access his profile area; <br> 2. The administrator navigates to the products management section; <br> 3. The system displays the list of current products offered by the company; <br> 4. The administrator selects to create, read, update, or delete a product; <br> 5. The administrator enters or modifies the product details (e.g., name, type, value, deliverable); <br> 6. The administrator saves the changes; <br> 7. The system validates the input and updates the product information in the database; <br> 8. The system confirms the changes to the administrator. |

| **Extensions** |
| --- |
| **5a. Invalid product details entered** <br> 5a1. The system detects the invalid details; <br> 5a2. The system displays an error message to the administrator; <br> 5a3. The administrator corrects the details and resubmits. |

| **Alternative Flows** |
| --- |
| **4a. Administrator cancels the action** <br> 4a1. The administrator cancels the action; <br> 4a2. The system returns to the products list without making any changes. |
