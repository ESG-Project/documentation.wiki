[← Home](Home) / [Requirements](Requirements) / [System Use Cases](System-use-cases) / [System Use Cases Specification](System-use-cases-specification)

|     |     |
| --- | --- |
| **Identification** | UC02 |
| **Use case** | Maintain users|
| **Actors** | Administrator |
| **Stakeholders and interests** | Consulting company: Ability to maintain information about the company's users. |
| **Pre-conditions** | User is logged into the system as an administrator. |
| **Minimum guarantees** | System prevents duplicate records. |
| **Success guarantees** | User performs any CRUD manipulation of users. |
| **Business rules** | [BR01](https://github.com/ESG-Project/documentation/wiki/System-business-rule-specification-technician-crud-restriction). |

## Main Success Scenario
| User Action | System Response |
| --- | --- |
| 1. This use case begins when the user selects the option to list users | 2. The system displays the list of registered users|
| 3. The user accesses the option to register a new technician (e.g financial, techinician or administrator)| 4. The system displays the user registration form |
| 5. The user fills in the user's information | 6. The system validates the input |
| 7. The user selects the save option | 8. The system validates all information and saves the user data |
| | 9. The system confirms the successful registration of the user|

### Alternative Flows
#### **2a Invalid user information**
| User Action | System Response |
| --- | --- |
| | 1. The system detects invalid or missing information |
| | 2. The system displays an error message to the user |
| 3. The user corrects the information and resubmits | 4. The system validates the corrected information and returns to step 6 of the Main Success Scenario |

#### **3a Edit user**
| User Action | System Response |
| --- | --- |
| 1. The user accesses the option to edit a user| 2. The system displays the user information in an editable form |
| 3. The user modifies the user's information | 4. The system validates the changes |
| 5. The user selects the save option | 6. The system validates all information and updates the user data |
| | 7. The system confirms the successful update of the user|

#### **3b Delete user**
| User Action | System Response |
| --- | --- |
| 1. The user accesses the option to delete a user| 2. The system displays a confirmation dialog |
| 3. The user confirms the deletion | 4. The system verifies if the user can be deleted |
| | 5. The system removes the user data |
| | 6. The system confirms the successful deletion of the user|

#### **3b.4a User cannot be deleted**
| User Action | System Response |
| --- | --- |
| | 1. The system detects that the user has associated records (e.g., projects, tasks) |
| | 2. The system displays an error message explaining why the user cannot be deleted |
| | 3. The system returns to the user list |

#### **3c User cancels the action**
| User Action | System Response |
| --- | --- |
| 1. The user cancels the action | 2. The system returns to the user list without making any changes |

## Special Requirements

- **User Information**: Must include name, contact information, specialization, certifications, and other relevant professional details.
- **Duplicate Prevention**: The system must check for existing users with similar information before saving.
- **Data Validation**: All user information must be validated according to business rules.
- **Access Control**: Only administrators can modify user information.
- **Audit Trail**: The system must maintain a history of all changes made to user records.
- **Soft Delete**: When a user is deleted, their information should be archived rather than permanently removed.
- **Search Functionality**: The system must provide search and filter capabilities for the user list.
- **Export Option**: The system must allow exporting user information to common formats (e.g., PDF, Excel).
- **Certification Tracking**: The system must track user certifications and their expiration dates.
- **Availability Management**: The system must track user availability and workload.
- **Role Assignment**: The system must support assigning specific roles and responsibilities to users.
