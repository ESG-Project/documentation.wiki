[← Home](Home) / [Requirements](Requirements) / [System Use Cases](System-use-cases) / [System Use Cases Specification](System-use-cases-specification)

|     |     |
| --- | --- |
| **Identification** | UC18 |
| **Use case** | Maintain financial transactions |
| **Actors** | Finance Manager |
| **Stakeholders and interests** | Consulting company: Ability to record and manage financial transactions such as receivables, received payments, and expenses. |
| **Pre-conditions** | User is logged into the system as a finance manager; <br> System has access to relevant financial data storage. |
| **Minimum guarantees** | System prevents invalid financial entries. |
| **Success guarantees** | User successfully manages financial transactions in the system. |

## Main Success Scenario
| User Action | System Response |
| --- | --- |
| 1. This use case begins when the user navigates to the financial transactions management section | 2. The system displays a list of current financial transactions |
| 3. The user selects to create a new financial transaction | 4. The system displays the transaction registration form |
| 5. The user enters the financial transaction details (e.g., amount, date, type of transaction) | 6. The system validates the input |
| 7. The user saves the transaction | 8. The system validates all information and saves the transaction details in the database |
| | 9. The system confirms the transaction has been saved successfully |

### Extensions
#### **5a Invalid financial transaction details**
| User Action | System Response |
| --- | --- |
| | 1. The system detects invalid or missing information |
| | 2. The system displays an error message to the user |
| 3. The user corrects the information and resubmits | 4. The system validates the corrected information |

#### **3a Edit transaction**
| User Action | System Response |
| --- | --- |
| 1. The user selects to edit an existing transaction | 2. The system displays the transaction information in an editable form |
| 3. The user modifies the transaction details | 4. The system validates the changes |
| 5. The user saves the changes | 6. The system validates all information and updates the transaction data |
| | 7. The system confirms the successful update of the transaction |

#### **3b Delete transaction**
| User Action | System Response |
| --- | --- |
| 1. The user selects to delete a transaction | 2. The system displays a confirmation dialog |
| 3. The user confirms the deletion | 4. The system verifies if the transaction can be deleted |
| | 5. The system removes the transaction data |
| | 6. The system confirms the successful deletion of the transaction |

### Alternative Flows
#### **3c User cancels the action**
| User Action | System Response |
| --- | --- |
| 1. The user cancels the action | 2. The system returns to the transactions list without making any changes |

#### **3b.1 Transaction cannot be deleted**
| User Action | System Response |
| --- | --- |
| | 1. The system detects that the transaction has associated records (e.g., receipts, invoices) |
| | 2. The system displays an error message explaining why the transaction cannot be deleted |
| | 3. The system returns to the transactions list |

### Special Requirements

- **Transaction Types**: The system must support different types of transactions (e.g., receivables, received payments, expenses).
- **Data Validation**: All financial transaction details must be validated according to business rules.
- **Access Control**: Only finance managers can modify financial transaction information.
- **Audit Trail**: The system must maintain a detailed history of all changes made to financial records.
- **Soft Delete**: When a transaction is deleted, its information should be archived rather than permanently removed.
- **Search Functionality**: The system must provide advanced search and filter capabilities for the transactions list.
- **Export Option**: The system must allow exporting financial data to common formats (e.g., PDF, Excel).
- **Status Management**: The system must support different transaction statuses (e.g., Pending, Completed, Cancelled).
- **Currency Support**: The system must support multiple currencies and exchange rates.
- **Tax Calculation**: The system must automatically calculate applicable taxes based on transaction type.
- **Receipt Generation**: The system must support generating receipts for transactions.
- **Invoice Integration**: The system must integrate with invoice management.
- **Bank Reconciliation**: The system must support bank statement reconciliation.
- **Financial Reports**: The system must generate various financial reports (e.g., income statement, balance sheet).
- **Budget Tracking**: The system must track transactions against budget allocations.
- **Payment Methods**: The system must support various payment methods (e.g., cash, bank transfer, credit card).
- **Document Management**: The system must support attaching and managing related financial documents.
- **Notification System**: The system must notify relevant users about important financial transactions.
