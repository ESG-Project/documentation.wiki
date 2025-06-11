[← Home](Home) / [Requirements](Requirements) / [System Use Cases](System-use-cases) / [System Use Cases Specification](System-use-cases-specification)

| **Identification** | UC11 |
| --- | --- |
| **Use case** | Receive email alert for documental expirations |
| **Actors** | Administrator, Technician |
| **Stakeholders and interests** | Consulting company: Ability to receive notifications about pending and upcoming expirations. |
| **Pre-conditions** | User has a role as an administrator or technician; <br> Has at least one registered client; <br> Has at least one registered project; <br> Has at least one registered license or craft. |
| **Minimum guarantees** | System sends an email. |
| **Success guarantees** | User receives an email containing the expiration information. |

| **Main Success Scenario** |
| --- |
| 1. This use case begins when the system identifies the time of day corresponding to the activation trigger of the script; <br> 2. The system fetches the expiration data of all licenses, conditions, crafts, and protocols of each company; <br> 3. The system formats an email organizing the expirations; <br> 4. The system sends the email to the registered emails to receive them; <br> 5. The user receives the email with the expiration information. |
