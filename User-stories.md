[← Home](Home) / [Requirements](Requirements)

This document contains all user stories for the Suassu environmental management system. The stories are organized by module and include their classification (MVP, Product, Evolution, Incremental) and current implementation status.

## User Story Template and Approach

Each user story follows the standard format:
```
As a [role], I want to [action] so that [benefit]
```

### Template Components:
- **Role**: Defines who wants the feature (e.g., technician, admin, finance manager)
- **Action**: Describes what the user wants to do
- **Benefit**: Explains why the user wants this feature (implicit in our stories)

### Status Tracking:
- **Completed**: Feature is implemented and in production
- **Pending**: Feature is planned but not yet implemented

---

# User Stories by Module

## User Management

| **ID** | **User Story** | **Status** | **Classification** |
|---|---|---|---|
| US01 | As a user, I want to access and maintain my profile. | Completed | MVP |
| US02 | As an admin, I want to maintain users in my company. | Completed | MVP |
| US03 | As a technician, I want to maintain clients in my company. | Completed | MVP |

## Project Management

| **ID** | **User Story** | **Status** | **Classification** |
|---|---|---|---|
| US04 | As a technician, I want to maintain projects for each client in my company. | Completed | MVP |
| US05 | As a technician, I want to maintain the map location for each project. | Completed | MVP |

## Documental Management

| **ID** | **User Story** | **Status** | **Classification** |
|---|---|---|---|
| US06 | As a technician, I want to maintain environmental licenses for each project. | Completed | MVP |
| US07 | As a technician, I want to maintain conditions for each license. | Completed | MVP |
| US08 | As a technician, I want to maintain protocols for each project. | Completed | MVP |
| US09 | As a technician, I want to maintain official letters for each project. | Completed | MVP |
| US10 | As a technician, I want to maintain complements for each official letter. | Completed | MVP |
| US11 | As a technician, I want to receive email notifications about upcoming and pending deadlines related to my company's projects. | Completed | MVP |
| US12 | As a technician, I want to view a summary of upcoming and pending deadlines in the system. | Completed | Product |

## System Administration
| **ID** | **User Story** | **Status** | **Classification** |
|---|---|---|---|
| US13 | As an admin, I want to maintain system parameters (e.g., vehicle fuel consumption, gasoline price, tax rate). | Completed | Product |
| US14 | As an admin, I want to maintain products offered by the company for commercial proposal completion. | Completed | Product |
| US25 | As an admin, I want to maintain product types offered by the company for commercial proposal completion. | Completed | Product |


## Commercial Management

| **ID** | **User Story** | **Status** | **Classification** |
|---|---|---|---|
| US15 | As a technician, I want to maintain commercial proposals for each client. | Completed | Product |
| US16 | As a technician, I want to generate a commercial proposal document for each proposal to be sent to the client. | Completed | Product |
| US17 | As a technician, I want to mark commercial proposals as accepted or rejected. | Completed | Product |

## Financial Management

| **ID** | **User Story** | **Status** | **Classification** |
|---|---|---|---|
| US18 | As a finance manager, I want to maintain financial transactions in the system (e.g., receivables, received amounts, and expenses). | Pending | Product |
| US19 | As a finance manager, I want to view a summary of current month's financial information. | Pending | Product |
| US20 | As a finance manager, I want to view a calendar with scheduled transactions for each day of the month. | Pending | Product |
| US21 | As a finance manager, I want to view a list of all company projects. | Pending | Product |
| US22 | As a finance manager, I want to access financial information for a specific project. | Pending | Product |
| US23 | As a finance manager, I want to generate financial transactions for each accepted commercial proposal. | Pending | Product |

## Dashboard & Analytics

| **ID** | **User Story** | **Status** | **Classification** |
|---|---|---|---|
| US24 | As a technician, I want to view a dashboard with general statistical data about projects. | Pending | Incremental |

## Phytosociological Analysis

| **ID** | **User Story** | **Status** | **Classification** |
|---|---|---|---|
| USXX | As a technician, I want to perform phytosociological analysis for each project. | Pending | Product |

## Unspecified Epics

| **User Story** | **Status** | **Classification** |
|---|---|---|
| As a technician, I want to maintain feasibility studies for each project. | Pending | Evolution |
| As a technician, I want to maintain forest management for each project. | Pending | Evolution |
| As a technician, I want to maintain flora survey and monitoring for each project. | Pending | Evolution |
| As a technician, I want to maintain fauna survey and monitoring for each project. | Pending | Evolution |
| As a technician, I want to maintain documents for each project through links to an external public repository. | Pending | Evolution |
| As a technician, I want to maintain photographic records for each project. | Pending | Evolution |
| As a technician, I want to maintain Waste Transport Manifest (MTR) for each project. | Pending | Evolution |
| As a technician, I want to maintain topography for each project. | Pending | Evolution |
| As **a** technician, I want to maintain inspections for each project. | Pending | Evolution |
| As a technician, I want to exchange messages through the system. | Pending | Evolution |

---

## Related Documents
- [System Use Cases](System-use-cases)
- [Business Rules](Business-rules)
- [Requirements Traceability](Requirements-traceability)