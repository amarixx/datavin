# Phase 2 — System Analysis and Design

**Project Name:** Stat Thesis

**Project Type:** Web-Based Statistical Analysis and Thesis Support Platform

**Phase:** 02 — Analysis and Design

**Status:** In Progress

## 1. Introduction

The purpose of Phase 2 is to analyze the system structure, identify user interactions, model the main application workflows, define the system architecture, and design the initial database structure.

This phase is based on the requirements and user stories defined in Phase 1.

## 2. Phase 2 Objectives

The main objectives are:

1. Identify system actors and their interactions with the application.
2. Create Use Case Diagrams.
3. Model the main system workflows using Activity Diagrams.
4. Define the initial system architecture.
5. Identify database entities, attributes, and relationships.
6. Establish a foundation for the implementation and development phases.

## 3. Main System Actors

The system contains four primary actors:

| Actor | Description |
|---|---|
| Student | Uploads datasets, performs statistical analyses, views results, and downloads reports. |
| Thesis Supervisor | Reviews reports shared by students. |
| Statistical Specialist | Handles assigned statistical analysis requests. |
| Administrator | Manages users, roles, requests, and statistical test definitions. |

## 4. Phase 2 Deliverables

| ID | Deliverable | Description |
|---|---|---|
| D2-01 | Use Case Diagram | Identifies actors and their interactions with the system. |
| D2-02 | Activity Diagrams | Models the main workflows and decision processes. |
| D2-03 | System Diagram | Describes the system architecture and its components. |
| D2-04 | Initial ERD | Defines database entities, attributes, and relationships. |

## 5. Main System Workflows

The platform supports two primary statistical analysis workflows:

### 5.1 Automated Statistical Analysis

Students upload Excel or SPSS datasets, select a supported statistical test, provide the required information, execute the analysis, review the results, and export reports.

### 5.2 Specialist-Assisted Analysis

Students submit statistical analysis requests. Administrators assign requests to specialists, and specialists perform the analysis and submit the final deliverables.

### 5.3 Supervisor Review

Students can share selected reports with their thesis supervisors. Supervisors can access authorized reports and review their contents.

## 6. System Architecture Overview

The proposed system consists of:

- Frontend Web Application
- Backend Application and API
- Authentication and Authorization Module
- Research Project Management Module
- Dataset Management Module
- Statistical Analysis Engine
- Report Generation Module
- Specialist Request Management Module
- Database
- Private File Storage

The final technology stack and implementation details will be determined during technical design.

## 7. Database Overview

The initial database design includes the following main entities:

- Users
- Roles
- UserRoles
- ResearchProjects
- Datasets
- StatisticalTests
- Analyses
- AnalysisResults
- Reports
- SpecialistRequests
- RequestStatusHistory
- SupervisorShares
- Feedback

## 8. Documents

| File | Description |
|---|---|
| use-case.md | Use Case Analysis and Actor Interactions |
| activity-diagrams.md | Main Activity Diagrams |
| system-diagram.md | System Architecture and Component Relationships |
| erd.md | Initial Entity Relationship Diagram |

## 9. Phase 2 Completion Checklist

- [ ] Use Case Diagram completed.
- [ ] All primary actors identified.
- [ ] Main Activity Diagrams completed.
- [ ] System Architecture Diagram completed.
- [ ] Initial ERD completed.
- [ ] Relationships and access boundaries reviewed.
- [ ] All documentation committed to GitHub.

## 10. Conclusion

Phase 2 establishes the analytical and structural foundation of Stat Thesis.

The outputs of this phase will be used in subsequent system design, database implementation, frontend development, backend development, and testing activities.
