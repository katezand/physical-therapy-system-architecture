# Physical Therapy Management Tool: Software Architecture
*Software Architecture and System Design*

An architectural design study of a web-based physical therapy management system intended to centralize clinical workflows and patient rehabilitation. The proposed system follows a client-server architecture and supports patient records, appointment scheduling, exercise plan management, progress monitoring, and patient–therapist communication.

## Systen Capabilities

| User | Core capabilities |
|---|---|
| **Patient** | View appointments and assigned exercises, record progress, view analytics, message their therapist |
| **Physical Therapist** | Manage treatment records and exercise plans, monitor patient progress, message patients |
| **Clinic Staff** | Manage patient records, schedule appointments, request appointment reminders |

The system follows a client-server, web-based architecture with role-based access control, and integrates with an external database provider and notification service.

## Technical Scope

- Stakeholder analysis and requirements engineering
- Use case specifications and UML modeling
- Logical and physical architecture views
- Security and quality attribute requirements
- Architectural challenges and future work

## Repository Structure

```
physical-therapy-software-architecture/
├── docs/
│   └── Physical Therapy System Architecture.pdf   # Full technical report
├── diagrams/
│   ├── logical/
│   │   ├── logical-architecture-view1.jpg         # Subsystems and components
│   │   ├── logical-architecture-view2.jpg         # Deployment
│   │   ├── logical-architecture-view3A.jpg        # Component interfaces
│   │   └── logical-architecture-view3B.jpg        # Components assigned to nodes
│   ├── physical/
│   │   └── physical-architecture.jpg
│   ├── context-diagram.jpg
│   └── sequence-diagram.jpg
└── README.md
```

## Documentation

**[Technical Report](docs/physical-therapy-system-architecture.pdf)**

**[Architectural Diagrams](diagrams/)**

## Authorship
Ekaterina Zandian

Department of Computer Science  

California State University, Fullerton  

Fall 2026
