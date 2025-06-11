[← Home](Home) / [Requirements](Requirements) / [System Use Cases](System-use-cases) / [System Use Cases Specification](System-use-cases-specification)

|     |     |
| --- | --- |
| **Identification** | UC13 |
| **Use case** | Maintain system parameters |
| **Actors** | Administrator |
| **Stakeholders and interests** | Consulting company: Ability to update and manage system parameters such as vehicle consumption, fuel price, and tax rates. |
| **Pre-conditions** | User is logged into the system as an administrator; <br> System has access to relevant data storage for parameters. |
| **Minimum guarantees** | System prevents invalid parameter entries. |
| **Success guarantees** | Administrator successfully updates and saves system parameters. |

## Main Success Scenario
| User Action | System Response |
| --- | --- |
| 1. This use case begins when the administrator accesses their profile area | 2. The system displays the administrator's profile options |
| 3. The administrator navigates to the system parameters section | 4. The system displays the current parameters (e.g., vehicle consumption, fuel price, tax rates) |
| 5. The administrator selects a parameter to update | 6. The system displays the parameter's current value in an editable form |
| 7. The administrator enters the new value for the parameter | 8. The system validates the input |
| 9. The administrator saves the updated parameter | 10. The system validates the value and updates the parameter in the database |
| | 11. The system confirms the update to the administrator |

### Extensions
#### **7a Invalid parameter value entered**
| User Action | System Response |
| --- | --- |
| | 1. The system detects an invalid value |
| | 2. The system displays an error message to the administrator |
| 3. The administrator corrects the value and resubmits | 4. The system validates the corrected value |

#### **9a Parameter update requires system restart**
| User Action | System Response |
| --- | --- |
| | 1. The system detects that the parameter change requires a system restart |
| | 2. The system displays a warning message to the administrator |
| 3. The administrator confirms the update | 4. The system schedules the parameter update for the next system restart |
| | 5. The system notifies the administrator about the scheduled update |

### Alternative Flows
#### **5a Administrator cancels the update**
| User Action | System Response |
| --- | --- |
| 1. The administrator cancels the action | 2. The system returns to the parameters list without making any changes |

#### **9a.1 Administrator cancels system restart**
| User Action | System Response |
| --- | --- |
| 1. The administrator cancels the system restart | 2. The system cancels the scheduled parameter update |
| | 3. The system returns to the parameters list |

### Special Requirements

- **Parameter Types**: The system must support different types of parameters (numeric, text, boolean, etc.).
- **Value Validation**: Each parameter must have specific validation rules based on its type and purpose.
- **Access Control**: Only administrators can modify system parameters.
- **Audit Trail**: The system must maintain a history of all parameter changes with timestamp and user information.
- **Default Values**: The system must maintain default values for all parameters.
- **Parameter Groups**: Parameters must be organized into logical groups for easier management.
- **Change Impact**: The system must indicate which parameters require a system restart to take effect.
- **Backup**: The system must create a backup of parameter values before any changes.
- **Export/Import**: The system must support exporting and importing parameter configurations.
- **Parameter Dependencies**: The system must handle dependencies between parameters.
- **Change Notifications**: The system must notify relevant users about critical parameter changes.
- **Parameter Documentation**: Each parameter must have associated documentation explaining its purpose and usage.
