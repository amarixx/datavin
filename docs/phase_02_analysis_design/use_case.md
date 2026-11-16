# Use Case Analysis — Stat Thesis

## 1. Introduction

This document describes the use cases of the Stat Thesis platform.

The purpose is to identify the interactions between system actors and the main functionalities of the application.

## 2. System Actors

The system contains four primary actors:

1. Student
2. Thesis Supervisor
3. Statistical Specialist
4. Administrator

## 3. Actor Descriptions

### Student
The primary user who uploads datasets, performs statistical analyses, views results, exports reports, and submits specialist requests.

### Thesis Supervisor
A user who reviews reports and analysis results explicitly shared by students.

### Statistical Specialist
A user responsible for reviewing assigned requests, performing statistical analysis, and delivering reports.

### Administrator
A user responsible for managing accounts, roles, specialist assignments, and statistical test definitions.

## 4. Main Use Cases

| ID | Use Case | Primary Actor |
|---|---|---|
| UC-01 | Register Account | Student |
| UC-02 | Sign In / Sign Out | All Users |
| UC-03 | Manage Research Projects | Student |
| UC-04 | Upload Dataset | Student |
| UC-05 | Validate Dataset | System |
| UC-06 | Review Variables | Student |
| UC-07 | Select Statistical Test | Student |
| UC-08 | Run Automated Analysis | Student |
| UC-09 | View Statistical Results | Student |
| UC-10 | View Interpretation | Student |
| UC-11 | Export Word/PDF Report | Student |
| UC-12 | Submit Specialist Request | Student |
| UC-13 | Track Request Status | Student |
| UC-14 | Share Report | Student |
| UC-15 | View Shared Reports | Supervisor |
| UC-16 | Provide Feedback | Supervisor |
| UC-17 | View Assigned Requests | Specialist |
| UC-18 | Perform Specialist Analysis | Specialist |
| UC-19 | Update Request Status | Specialist |
| UC-20 | Submit Analysis Deliverables | Specialist |
| UC-21 | Manage User Accounts | Administrator |
| UC-22 | Manage Roles and Permissions | Administrator |
| UC-23 | Assign Requests | Administrator |
| UC-24 | Manage Statistical Test Catalog | Administrator |

## 5. Use Case Relationships

### Include Relationships

- Upload Dataset includes Validate Dataset.
- Run Automated Analysis includes Validate Analysis Inputs.
- Run Automated Analysis includes Execute Statistical Procedure.
- Export Report includes Generate Report.
- Perform Specialist Analysis includes Review Assigned Request.

### Extend Relationships

- Provide Feedback extends View Shared Reports.
- Guided Test Recommendation extends Select Statistical Test.
- Request Clarification extends Review Assigned Request.

## 6. Main Use Case Descriptions

### UC-04: Upload Dataset

**Primary Actor:** Student

**Preconditions:**
- The student is authenticated.
- A research project exists.

**Main Flow:**
1. The student opens the dataset upload page.
2. The student selects an Excel or SPSS file.
3. The system receives the file.
4. The system validates the file format and structure.
5. The system stores the file securely.
6. The system displays the upload result.

**Alternative Flow:**
- If the file is invalid, the system displays an error.
- The student can select another file.

**Postconditions:**
- A valid dataset is associated with the research project.

### UC-08: Run Automated Analysis

**Primary Actor:** Student

**Preconditions:**
- The student is authenticated.
- A valid dataset has been uploaded.
- Required variables and analysis information are available.

**Main Flow:**
1. The student opens the analysis section.
2. The student selects a statistical test.
3. The student identifies the required variables.
4. The system validates the analysis inputs.
5. The system executes the statistical procedure.
6. The system generates statistical results.
7. The system generates an interpretation.
8. The results become available to the student.

**Alternative Flow:**
- If required inputs are missing, the system requests additional information.
- If the analysis cannot be executed, the system displays an appropriate error.
- If assumptions cannot be verified, the system displays a warning.

**Postconditions:**
- The analysis and its results are stored and associated with the project and dataset.

### UC-12: Submit Specialist Request

**Primary Actor:** Student

**Preconditions:**
- The student is authenticated.
- A research project exists.

**Main Flow:**
1. The student opens the specialist request section.
2. The student enters the research question.
3. The student describes the required statistical assistance.
4. The student attaches or selects a dataset.
5. The system validates the submitted information.
6. The system creates a specialist request.
7. The system assigns a unique request identifier.
8. The request receives an initial status.

**Postconditions:**
- The request is registered and available for administrator review.

### UC-15: View Shared Reports

**Primary Actor:** Thesis Supervisor

**Preconditions:**
- The supervisor is authenticated.
- A student has shared a report with the supervisor.

**Main Flow:**
1. The supervisor opens the shared reports section.
2. The system retrieves authorized reports.
3. The supervisor selects a report.
4. The system displays the report.
5. The supervisor reviews the statistical results.

**Alternative Flow:**
- If no reports have been shared, the system displays an appropriate message.
- If access has been revoked, the report is no longer available.

**Postconditions:**
- The supervisor has viewed only authorized material.

### UC-18: Perform Specialist Analysis

**Primary Actor:** Statistical Specialist

**Preconditions:**
- The specialist is authenticated.
- A request has been assigned to the specialist.

**Main Flow:**
1. The specialist opens the assigned requests section.
2. The specialist selects a request.
3. The specialist reviews the research question and dataset.
4. The specialist performs the required statistical analysis.
5. The specialist prepares the results.
6. The specialist uploads the deliverables.
7. The system records the submission.

**Postconditions:**
- Analysis deliverables are available to the authorized student.

### UC-23: Assign Specialist Request

**Primary Actor:** Administrator

**Preconditions:**
- The administrator is authenticated.
- An unassigned request exists.
- At least one active specialist exists.

**Main Flow:**
1. The administrator opens the request management section.
2. The administrator selects an unassigned request.
3. The administrator reviews its information.
4. The administrator selects an available specialist.
5. The system assigns the request.
6. The system updates the request status.

**Postconditions:**
- The request is assigned to a specialist.

## 7. Assumptions and Constraints

- All protected actions require authentication.
- Access permissions are enforced on the server.
- Students can access only their own private projects.
- Supervisors can access only explicitly shared reports.
- Specialists can access only assigned requests.
- Statistical analysis is limited to the supported test catalog.
- Administrative access to sensitive research data is restricted and auditable.

## 8. Conclusion

The Use Case Analysis identifies the main interactions between the four system actors and the Stat Thesis platform.

These use cases provide the foundation for Activity Diagrams, System Architecture, and Entity Relationship Design in the next steps.
