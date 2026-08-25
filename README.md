# Disaster Relief Supply & Volunteer Coordinator

## Requirements Engineering & UML Use-Case Modelling

### 1. Project Overview

The Disaster Relief Supply & Volunteer Coordinator is an emergency disaster management platform designed to support the coordination of shelter supply requirements, relief volunteers, and disaster relief deliveries.

The system helps disaster managers identify shelter supply needs, check available supplies, prioritize requests, assign volunteers, and monitor relief operations. Relief volunteers can view their assigned tasks, update task status, and report delivery issues.

### 2. Problem Statement

During disaster situations, timely coordination of supplies and volunteers is critical. Manual management of shelter requisitions, volunteer assignments, and relief deliveries can lead to delays, insufficient supplies, and difficulty tracking operations.

This system provides a structured approach for managing these activities through a centralized disaster relief coordination platform.

### 3. Objectives

- Manage shelter supply requisitions.
- Check availability of required relief supplies.
- Prioritize supply requests based on urgency.
- Assign volunteers to relief tasks.
- Track relief deliveries.
- Monitor ongoing relief operations.
- Allow volunteers to view and update assigned tasks.
- Report issues related to relief deliveries.

### 4. Actors

#### Disaster Manager
The Disaster Manager is responsible for managing shelter supply requisitions, prioritizing requests, assigning volunteers, and monitoring relief operations.

#### Relief Volunteer
The Relief Volunteer can view assigned tasks, update task status, track assigned relief activities, and report delivery issues.

### 5. Functional Requirements

The system shall:

1. Allow the Disaster Manager to manage shelter supply requisitions.
2. Check available supplies for requested items.
3. Prioritize supply requests based on disaster needs.
4. Allow volunteers to be assigned to relief tasks.
5. Track relief deliveries.
6. Monitor relief operations.
7. Allow volunteers to view assigned tasks.
8. Allow volunteers to update task status.
9. Allow delivery issues to be reported.

### 6. Non-Functional Requirements

- **Performance:** The disaster mapping and coordination system should operate efficiently even under limited network bandwidth and simulated peak loads.
- **Security:** The system should protect disaster-related information and follow appropriate security standards.

### 7. UML Use-Case Model

The UML Use-Case Diagram represents the interactions between the Disaster Manager, Relief Volunteer, and the Disaster Relief Supply & Volunteer Coordinator system.

The model includes:

- Manage Shelter Supply Requisition
- Prioritize Supply Requests
- Check Available Supplies
- Assign Volunteers
- Track Relief Deliveries
- Monitor Relief Operations
- View Assigned Tasks
- Update Task Status
- Report Delivery Issue

The diagram also demonstrates:

- `<<include>>` relationship between **Manage Shelter Supply Requisition** and **Check Available Supplies**
- `<<extend>>` relationship between **Report Delivery Issue** and **Track Relief Deliveries**

### 8. Deliverables

| Deliverable | File |
|---|---|
| Requirements Table | `Disaster_Relief_Requirements_Table.png` |
| UML Use-Case Diagram | `UML_Use_Case_Diagram.pdf` |
| Use-Case Specification | `Use_Case_Specification.png` |

### 9. Use-Case Specification

The detailed use-case specification focuses on:

**Manage Shelter Supply Requisitions**

It includes:

- Preconditions
- Postconditions
- Main Success Scenario
- Alternate Flow
- Business Rules
- Use-case relationships

### 10. Technologies / Tools

- UML
- Lucidchart
- GitHub
- Requirements Engineering techniques

### 11. Project Category

**Sustainability & Green Tech**

### 12. Conclusion

The proposed system provides a structured model for coordinating disaster relief supplies and volunteers. By organizing supply requisitions, volunteer assignments, delivery tracking, and issue reporting, the system can support faster and more reliable disaster relief operations.
