[← Home](Home) / [Requirements](Requirements) / [System Use Cases](System-use-cases) / [System Use Cases Specification](System-use-cases-specification)

| **Identification** | UC18 |
| --- | --- |
| **Use case** | Maintain financial transactions |
| **Actors** | Finance Manager |
| **Stakeholders and interests** | Consulting company: Ability to record and manage financial transactions such as receivables, received payments, and expenses. |
| **Pre-conditions** | User is logged into the system as a finance manager; <br> System has access to relevant financial data storage. |
| **Minimum guarantees** | System prevents invalid financial entries. |
| **Success guarantees** | User successfully manages financial transactions in the system. |

| **Main Success Scenario** |
| --- |
| 1. This use case begins when the user navigates to the financial transactions management section; <br> 2. The system displays a list of current financial transactions; <br> 3. The user selects to create, read, update, or delete a financial transaction; <br> 4. The user enters or modifies the financial transaction details (e.g., amount, date, type of transaction); <br> 5. The user saves the transaction; <br> 6. The system validates the input and saves the transaction details in the database; <br> 7. The system confirms the transaction has been saved successfully. |

| **Extensions** |
| --- |
| **4a. Invalid financial transaction details entered** <br> 4a1. The system detects the invalid details; <br> 4a2. The system displays an error message to the user; <br> 4a3. The user corrects the details and resubmits. |

| **Alternative Flows** |
| --- |
| **3a. User cancels the action** <br> 3a1. The user cancels the action; <br> 3a2. The system returns to the financial transactions list without making any changes. |

| **Special Requirements** |
| --- |
| **Transaction Types**: The system must support different types of transactions (e.g., receivables, received payments, expenses). |
| **Validation**: The system must validate financial transaction details to ensure accuracy. |
