[← Home](Home) / [Requirements](Requirements) / [System Use Cases](System-use-cases) / [System Use Cases Specification](System-use-cases-specification)

| **Identification** | UC13 |
| --- | --- |
| **Use case** | Maintain system parameters |
| **Actors** | Administrator |
| **Stakeholders and interests** | Consulting company: Ability to update and manage system parameters such as vehicle consumption, fuel price, and tax rates. |
| **Pre-conditions** | User is logged into the system as an administrator; <br> System has access to relevant data storage for parameters. |
| **Minimum guarantees** | System prevents invalid parameter entries. |
| **Success guarantees** | Administrator successfully updates and saves system parameters. |

| **Main Success Scenario** |
| --- |
| 1. This use case begins when the administrator access his profile area; <br> 2. The administrator navigates to the system parameters section; <br> 3. The system displays the current parameters (e.g., vehicle consumption, fuel price, tax rates); <br> 4. The administrator selects a parameter to update; <br> 5. The administrator enters the new value for the parameter; <br> 6. The administrator saves the updated parameter; <br> 7. The system validates the input and updates the parameter in the database; <br> 8. The system confirms the update to the administrator. |

| **Extensions** |
| --- |
| **6a. Invalid parameter value entered** <br> 6a1. The system detects the invalid value; <br> 6a2. The system displays an error message to the administrator; <br> 6a3. The administrator corrects the value and resubmits. |

| **Alternative Flows** |
| --- |
| **4a. Administrator cancels the update** <br> 4a1. The administrator cancels the action; <br> 4a2. The system returns to the parameters list without making any changes. |
