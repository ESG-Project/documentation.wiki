[← Home](Home) / [Requirements](Requirements)

# Requirements Traceability

This document provides a comprehensive mapping between user stories, system use cases, and their corresponding UI prototypes using UML principles. It serves as a central reference for tracking the implementation status of each requirement and its associated artifacts.

## Overview
The traceability matrix follows UML principles to show the relationships between:
- User Stories (USxx) - Represented as Requirements
- System Use Cases (UCxx) - Represented as Use Cases
- UI Prototypes (Figma links) - Represented as Artifacts

### Relationship Types
- **Realization** (⟶): User Story is realized by Use Case
- **Implementation** (⟹): Use Case is implemented by UI Prototype
- **Dependency** (⟷): Related requirements that depend on each other

## Traceability Matrix

### User Management
| **Requirement** | **Realizes** | **Implementation** | **Dependencies** |
| --- | --- | --- | --- |
| US01 | ⟶ [UC01. Maintain user profile](System-use-case-specification-maintain-user-profile) | ⟹ [Profile page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=6-7&t=IyIQECpnJ1wAWij5-4), [Profile edit page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=6-7&t=IyIQECpnJ1wAWij5-4) | None |
| US02 | ⟶ [UC02. Maintain users](System-use-case-specification-maintain-users) | ⟹ [Users list page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=7-11&t=IyIQECpnJ1wAWij5-4), [User register page (profile)](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=7-18&t=IyIQECpnJ1wAWij5-4), [User register page (address)](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=8-21&t=IyIQECpnJ1wAWij5-4), [User edit page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=8-25&t=IyIQECpnJ1wAWij5-4) | US01 |
| US03 | ⟶ [UC03. Maintain clients](System-use-case-specification-maintain-clients) | ⟹ [Clients list page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=1-22&t=IyIQECpnJ1wAWij5-4), [Client register page (profile)](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=11-28&t=IyIQECpnJ1wAWij5-4), [Client register page (address)](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=11-31&t=IyIQECpnJ1wAWij5-4), [Client edit page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=11-31&t=IyIQECpnJ1wAWij5-4), [Client profile page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=11-37&t=IyIQECpnJ1wAWij5-4) | US01, US02 |

### Project Management
| **Requirement** | **Realizes** | **Implementation** | **Dependencies** |
| --- | --- | --- | --- |
| US04 | ⟶ [UC04. Maintain projects](System-use-case-specification-maintain-projects) | ⟹ [Projects list page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=11-37&t=IyIQECpnJ1wAWij5-4), [Project register page (id)](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=13-46&t=IyIQECpnJ1wAWij5-4), [Project register page (address)](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=13-50&t=IyIQECpnJ1wAWij5-4), [Project edit page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=13-56&t=IyIQECpnJ1wAWij5-4), [Project edit page 2](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=587-5194&t=Iw6FLEvSAdwCrM7P-4), [Project info page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=13-53&t=IyIQECpnJ1wAWij5-4) | US03 |
| US05 | ⟶ [UC05. Access project location on the map](System-use-case-specification-access-project-location-on-the-map) | ⟹ [Project geolocation](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=13-53&t=IyIQECpnJ1wAWij5-4) | US04 |

### Documental Management
| **Requirement** | **Realizes** | **Implementation** | **Dependencies** |
| --- | --- | --- | --- |
| US06 | ⟶ [UC06. Maintain environmental licenses](System-use-case-specification-maintain-environmental-licenses) | ⟹ [Licenses list page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=17-62&t=lYZrkjimAV86QQ8i-4), [Enterprises all licenses list page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=17-68&t=lYZrkjimAV86QQ8i-4), [License register page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=17-65&t=lYZrkjimAV86QQ8i-4), [License edit page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=22-4&t=lYZrkjimAV86QQ8i-4) | US04 |
| US07 | ⟶ [UC07. Maintain conditionings](System-use-case-specification-maintain-conditionings) | ⟹ [Conditionings list page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=32-8&t=lYZrkjimAV86QQ8i-4), [Conditioning due dates list page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=33-17&t=lYZrkjimAV86QQ8i-4), [Conditioning register page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=33-11&t=lYZrkjimAV86QQ8i-4), [Conditioning edit page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=33-14&t=lYZrkjimAV86QQ8i-4) | US06 |
| US08 | ⟶ [UC08. Maintain protocols](System-use-case-specification-maintain-protocols) | ⟹ [Protocols list page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=33-23&t=lYZrkjimAV86QQ8i-4), [Enterprises all protocols list page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=33-36&t=lYZrkjimAV86QQ8i-4), [Protocol register page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=33-26&t=lYZrkjimAV86QQ8i-4), [Protocol edit page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=33-29&t=lYZrkjimAV86QQ8i-4) | US04 |
| US09 | ⟶ [UC09. Maintain official letters](System-use-case-specification-maintain-official-letters) | ⟹ [Official letters list page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=33-33&t=lYZrkjimAV86QQ8i-4), [Enterprises all official letters list page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=33-39&t=lYZrkjimAV86QQ8i-4), [Official letters register page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=34-42&t=lYZrkjimAV86QQ8i-4), [Official letters edit page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=34-45&t=lYZrkjimAV86QQ8i-4) | US04 |
| US10 | ⟶ [UC10. Maintain complements](System-use-case-specification-maintain-complements) | ⟹ [Complements list page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=34-49&t=lYZrkjimAV86QQ8i-4), [Complement register page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=34-52&t=lYZrkjimAV86QQ8i-4), [Complements edit page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=600-5016&t=3FkLxyvpGOwMUgFe-4) | US09 |
| US11 | ⟶ [UC11. Receive email notification](System-use-case-specification-receive-email-alert-for-documental-expirations) | ⟹ [Notification via e-mail](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=35-62&t=lYZrkjimAV86QQ8i-4) | US06, US07, US08, US09 |
| US12 | ⟶ [UC12. Expiration summary](System-use-case-specification-expiration) | ⟹ [Expiration summary page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=645-5019&t=Y6sPI4bTeTQeGoJL-4)| US11 |

### System Administration
| **Requirement** | **Realizes** | **Implementation** | **Dependencies** |
| --- | --- | --- | --- |
| US13 | ⟶ [UC13. Maintain system parameters](System-use-case-specification-maintain-system-parameters) | ⟹ [Parameters list page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=618-5058&t=odIKFzXmuvwrW2g3-4), [Parameters register page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=618-5071&t=odIKFzXmuvwrW2g3-4), [Parameters edit page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=618-5068&t=odIKFzXmuvwrW2g3-4) | None |
| US14 | ⟶ [UC14. Maintain enterprise products](System-use-case-specification-maintain-enterprise-products) | ⟹ [Products list page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=623-5033&t=OeMBtaSr5G6yWuCu-4), [Products register page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=623-5034&t=OeMBtaSr5G6yWuCu-4), [Products edit page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=623-5036&t=OeMBtaSr5G6yWuCu-4) | US13 |
| US25 | ⟶ [UC19. Maintain enterprise product types](System-use-case-specification-maintain-enterprise-product-types) | ⟹ [Product types list page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=648-1625&t=QR4GgktS4kz0Nxye-4), [Product types register page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=648-1628&t=QR4GgktS4kz0Nxye-4), [Product types edit page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=648-1631&t=QR4GgktS4kz0Nxye-4) | None |

### Commercial Management
| **Requirement** | **Realizes** | **Implementation** | **Dependencies** |
| --- | --- | --- | --- |
| US15 | ⟶ [UC15. Maintain commercial proposals](System-use-case-specification-maintain-commercial-proposals) | ⟹ [Proposals list page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=633-5033&t=4unGkFS6t44dKSm0-4), [Proposals register objectives page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=633-5034&t=4unGkFS6t44dKSm0-4), [Proposals register investments page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=641-5016&t=4unGkFS6t44dKSm0-4), [Proposals register payment page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=641-5019&t=4unGkFS6t44dKSm0-4), [Proposals register deadlines page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=641-5022&t=4unGkFS6t44dKSm0-4), [Proposals register exclusions page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=641-5025&t=4unGkFS6t44dKSm0-4), [Proposals register documentations page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=641-5028&t=4unGkFS6t44dKSm0-4), [Proposals summary page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=641-5031&t=4unGkFS6t44dKSm0-4), [Proposals edit objectives page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=641-5034&t=4unGkFS6t44dKSm0-4), [Proposals edit investments page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=641-5037&t=4unGkFS6t44dKSm0-4), [Proposals edit payment page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=641-5040&t=4unGkFS6t44dKSm0-4), [Proposals edit deadlines page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=641-5043&t=4unGkFS6t44dKSm0-4), [Proposals edit exclusions page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=641-5046&t=4unGkFS6t44dKSm0-4), [Proposals edit documentations page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=641-5049&t=4unGkFS6t44dKSm0-4)| US03, US14 |
| US16 | ⟶ [UC16. Generate and export commercial proposal](System-use-case-specification-generate-and-export-commercial-proposal) | ⟹ [Proposal download](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=641-5052&t=4unGkFS6t44dKSm0-4) | US15 |
| US17 | ⟶ [UC17. Change proposal status](System-use-case-specification-change-proposal-status) | ⟹ [Proposal evaluation page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=644-5016&t=Y6sPI4bTeTQeGoJL-4) | US15 |

### Financial Management
| **Requirement** | **Realizes** | **Implementation** | **Dependencies** |
| --- | --- | --- | --- |
| US18 | ⟶ [UC18. Maintain financial transactions](System-use-case-specification-maintain-financial-transactions) | ⟹ [Financial management list page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=256-10981&t=Y6sPI4bTeTQeGoJL-4), [Financial management register income page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=645-5026&t=Y6sPI4bTeTQeGoJL-4), [Financial management register expenditure page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=645-5029&t=Y6sPI4bTeTQeGoJL-4), [Financial management details  and edit income page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=645-5032&t=Y6sPI4bTeTQeGoJL-4), [Financial management details and edit expenditure page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=645-5035&t=Y6sPI4bTeTQeGoJL-4) | None |

### Phytosociological Analysis
| **Requirement** | **Realizes** | **Implementation** | **Dependencies** |
| --- | --- | --- | --- |
| US25 | ⟶ [UC19. Create phytosociological analysis](System-use-case-specification-create-phytosociological-analysis) | ⟹ [Analysis creation page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=663-8246&t=kjWnKm12Jh8N61i2-4) | US04 |
| US26 | ⟶ [UC20. List analyses](System-use-case-specification-list-analyses) | ⟹ [Analysis list page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=651-59031&t=kjWnKm12Jh8N61i2-4) | US25 |
| US27 | ⟶ [UC21. Edit analysis](System-use-case-specification-edit-analysis) | ⟹ [Analysis edit page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=663-8246&t=kjWnKm12Jh8N61i2-4) | US25 |
| US28 | ⟶ [UC22. Delete analysis](System-use-case-specification-delete-analysis) | ⟹ [Analysis delete confirmation modal](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=651-59031&t=kjWnKm12Jh8N61i2-4) | US25 |
| US29 | ⟶ [UC23. Access species data section](System-use-case-specification-access-species-data-section) | ⟹ [Species data tab] | US25 |
| US30 | ⟶ [UC24. Add specimen](System-use-case-specification-add-specimen) | ⟹ [Specimen register page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=651-59738&t=kjWnKm12Jh8N61i2-4) | US29 |
| US31 | ⟶ [UC25. Maintain species list](System-use-case-specification-maintain-species-list) | ⟹ [Species list page], [Species register modal], [Species edit page] | US30 |
| US32 | ⟶ [UC26. Import specimen data](System-use-case-specification-import-specimen-data) | ⟹ [Specimen import page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=682-7034&t=kjWnKm12Jh8N61i2-4) | US29 |
| US33 | ⟶ [UC27. View specimen table](System-use-case-specification-view-specimen-table) | ⟹ [Specimen list page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=651-59496&t=kjWnKm12Jh8N61i2-4) | US29, US30 |
| US34 | ⟶ [UC28. View specimen details](System-use-case-specification-view-specimen-details) | ⟹ [Specimen details page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=651-60119&t=kjWnKm12Jh8N61i2-4) | US33 |
| US35 | ⟶ [UC29. Request specimen data change](System-use-case-specification-request-specimen-data-change) | ⟹ [Specimen edit request modal] | US34 |
| US36 | ⟶ [UC30. List specimen change requests](System-use-case-specification-list-specimen-change-requests) | ⟹ [Change requests list page] | US35 |
| US37 | ⟶ [UC31. Approve or reject specimen changes](System-use-case-specification-approve-reject-specimen-changes) | ⟹ [Change request review page] | US36 |
| US38 | ⟶ [UC32. View analysis dashboard](System-use-case-specification-view-analysis-dashboard) | ⟹ [Analysis dashboard page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=651-59133&t=kjWnKm12Jh8N61i2-4) | US25, US29 |
| US39 | ⟶ [UC33. Calculate phytosociological parameters](System-use-case-specification-calculate-phytosociological-parameters) | ⟹ [Parameters results page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=651-59133&t=kjWnKm12Jh8N61i2-4) | US30, US33 |
| US40 | ⟶ [UC34. Generate forest inventory table](System-use-case-specification-generate-forest-inventory-table) | ⟹ [Inventory table page](https://www.figma.com/design/Qe6l1gqxM0AG2xADTJZWXh/Suassu?node-id=651-59318&t=kjWnKm12Jh8N61i2-4) | US39 |
| US41 | ⟶ [UC35. View environmental impact metrics](System-use-case-specification-view-environmental-impact-metrics) | ⟹ [Environmental impact page] | US40 |
| US42 | ⟶ [UC36. Calculate compensation obligations](System-use-case-specification-calculate-compensation-obligations) | ⟹ [Compensation results page] | US41 |
| US43 | ⟶ [UC37. Export reports and data](System-use-case-specification-export-reports-and-data) | ⟹ [Export options modal], [Download page] | US40, US42 |

## UML Relationship Legend

### Realization (⟶)
- Indicates that a User Story is realized by a Use Case
- Shows the implementation relationship between requirements and use cases

### Implementation (⟹)
- Indicates that a Use Case is implemented by UI Prototypes
- Shows the concrete implementation of use cases

### Dependencies (⟷)
- Shows which requirements depend on others
- Helps identify implementation order and impact analysis

## Version Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2024-04-26 | System | Initial version |

## Notes
- Each user story is mapped to its corresponding system use case using UML realization relationships
- UI prototypes are linked where available using UML implementation relationships
- Dependencies between requirements are explicitly shown
- Missing prototypes indicate features still in development
- Regular updates are made to reflect implementation progress

## Related Documents
- [User Stories](User-stories)
- [System Use Cases](System-use-cases)
- [Business Rules](Business-rules)
- [System Use Cases Diagram](System-use-cases-diagram)