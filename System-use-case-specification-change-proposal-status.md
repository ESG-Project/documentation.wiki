[← Home](Home) / [Requirements](Requirements) / [System Use Cases](System-use-cases) / [System Use Cases Specification](System-use-cases-specification)

| **Identification** | UC17 |
| --- | --- |
| **Use case** | Change proposal status |
| **Actors** | Administrator, Technician |
| **Stakeholders and interests** | Consulting company: Ability to manage the status of commercial proposals effectively. |
| **Pre-conditions** | User is logged into the system as an administrator or technician; <br> System has access to the list of commercial proposals. |
| **Minimum guarantees** | System updates the proposal status without errors. |
| **Success guarantees** | User successfully changes the proposal status to "APPROVED" or "REFUSED", and appropriate actions are taken based on the status change. |

| **Main Success Scenario** |
| --- |
| 1. This use case begins when the user navigates to the list of commercial proposals; <br> 2. The system displays the list of commercial proposals with their current statuses; <br> 3. The user clicks the button to change the status of a proposal to "APPROVED" or "REFUSED"; <br> 4. The system sends a PUT request with the new status value; <br> 5. The system updates the proposal status in the database. |

| **Extensions** |
| --- |
| **5a. Invalid status change** <br> 5a1. The system detects an error in the status change; <br> 5a2. The system displays an error message to the user. |
| **5b. Status changed to "REFUSED"** <br> 5b1. The system provides an option to duplicate all proposal data into a new, editable proposal; <br> 5b2. The user confirms the duplication; <br> 5b3. The system creates a new proposal with the duplicated data. |
| **5c. Status changed to "APPROVED"** <br> 5c1. The system asks the user if they want to link the proposal to an existing project or create a new one; <br> 5c2. If the user chooses to create a new project, the system creates a new project using the proposal data; <br> 5c3. If the user chooses to link to an existing project, the system links the proposal data to the selected project; <br> 5c4. The system returns the new or existing project data in the status change response; <br> 5c5. The system displays the project data in a modal to the user; <br> 5c6. The user is asked if they want to navigate to the newly created or updated project page; <br> 5c7. If the user confirms, the system navigates to the new or updated project page. |

| **Alternative Flows** |
| --- |
| **3a. User cancels the status change** <br> 3a1. The user cancels the action; <br> 3a2. The system returns to the proposals list without making any changes. |

| **Special Requirements** |
| --- |
| **Status Change Button**: There must be a button in the proposals list to change the status to "APPROVED" or "REFUSED". |
| **Non-Editable Proposals**: Once the status is altered, the proposal must no longer be editable. |
| **Duplication Option**: For refused proposals, provide an option to duplicate all the proposal data into a new, editable proposal. |
| **Project Creation or Linking**: For accepted proposals, the system must ask if the user wants to link the proposal to an existing project or create a new project. |
| **Navigation Prompt**: Ask the user if they want to navigate to the newly created or updated project page after a proposal is accepted. |
