# Stakeholder Analysis — Stat Thesis

## 1. Purpose

This document identifies the people and groups that affect, use, or are affected by Stat Thesis.

It also defines the initial responsibilities and access boundaries of the four main application roles.

## 2. Stakeholder Register

| Stakeholder | Interest / Need | Influence | Main Responsibility |
|---|---|---|---|
| Student / Researcher | Analyze thesis data, understand results, obtain reports, and request expert help | High | Owns the research project and controls sharing |
| Thesis Supervisor | Review relevant analysis and support academic supervision | Medium–High | Reviews only the material shared by the student |
| Statistical Specialist | Receive clear requests and datasets, perform or verify analysis | High | Handles assigned requests and provides deliverables |
| Platform Administrator | Keep the platform secure, available, and organized | High | Manages accounts, roles, assignments, and settings |
| Development Team | Deliver a usable, secure, and maintainable application | High | Analysis, design, implementation, testing, and documentation |
| University / Academic Institution | Academic integrity and responsible handling of research data | Medium | May define requirements that users must follow |

## 3. Application Roles and Responsibilities

### 3.1 Student

**Primary Goals**

- Create and manage a research/thesis project.
- Upload Excel and SPSS datasets.
- Review file validation feedback.
- Select a supported statistical test.
- View statistical results, tables, and interpretations.
- Export reports in Word or PDF.
- Submit specialist analysis requests.
- Track request status and receive deliverables.
- Share selected reports with a supervisor.
- Revoke sharing access where supported.

**Initial Access Boundaries**

- Can view and manage their own projects and files.
- Can view results and requests associated with their own account.
- Cannot view another student's private project or dataset.
- Controls which supervisor can access shared reports.

### 3.2 Thesis Supervisor

**Primary Goals**

- Review reports and analysis results shared by a student.
- Understand which test was used and what the reported statistics mean.
- Provide academic feedback if feedback functionality is included.

**Initial Access Boundaries**

- Can view only projects or reports explicitly shared with them.
- Cannot browse all student projects.
- Cannot change a student's dataset or run analyses on the student's behalf in the MVP unless explicitly authorized.
- Cannot access specialist-only internal notes.

### 3.3 Statistical Specialist

**Primary Goals**

- Review assigned analysis requests.
- Understand the research question, variables, and requested method.
- Access the dataset and supporting information for assigned requests.
- Record progress and submit results or reports.

**Initial Access Boundaries**

- Can view only requests assigned to them.
- Can access only files attached to those requests.
- Cannot access unrelated student projects.
- Cannot manage platform accounts or system-wide settings.

### 3.4 Platform Administrator

**Primary Goals**

- Manage user accounts and role assignments.
- Assign specialist requests.
- Maintain the supported test catalog and platform settings.
- Monitor request status and operational issues.

**Initial Access Boundaries**

- Can manage platform-level records and assignments.
- Sensitive access to research files should be restricted to an operational need and logged.
- Administrative privileges must not be treated as permission to share student data externally.

## 4. Permission Matrix

Legend:

- **Own:** User's own records.
- **Assigned:** Assigned records only.
- **Shared:** Explicitly shared records.
- **Manage:** Platform administration.

| Capability | Student | Supervisor | Specialist | Admin |
|---|---|---|---|---|
| Manage own profile | Yes | Yes | Yes | Yes |
| Create a research project | Yes | No | No | Support only |
| Upload a dataset | Own | No | Assigned request, if needed | Restricted support only |
| Run automated analysis | Own | No in MVP | Assigned request, if enabled | No routine use |
| View analysis results | Own | Shared | Assigned | Restricted support only |
| Export reports | Own | Shared | Assigned deliverables | Restricted support only |
| Submit specialist request | Yes | No | No | No |
| View specialist requests | Own | Shared status only, if shared | Assigned | Manage |
| Update assigned request | No | No | Assigned | Manage / reassign |
| Share report with supervisor | Own | No | No | No routine use |
| Manage users and roles | No | No | No | Yes |
| Manage platform settings | No | No | No | Yes |

## 5. Stakeholder Expectations

- Students expect a clear workflow, understandable results, reliable file handling, and confidentiality.
- Supervisors expect reports to identify the analysis method and show enough statistical detail for review.
- Specialists expect complete requests, usable datasets, and a clear assignment/status workflow.
- Administrators expect manageable user and request records, traceable actions, and operational visibility.
- The development team needs stable requirements, clear priorities, and agreed acceptance criteria.

## 6. Communication and Feedback

For the initial project:

- Requirements and scope changes should be recorded in the repository.
- Questions about statistical methods should be reviewed by a qualified statistics specialist.
- Feedback from student and supervisor representatives should be collected before finalizing the interface.
- Access-control decisions should be reviewed before implementation and again during testing.

## 7. Open Questions for Later Phases

1. Can a supervisor be invited by email, selected from registered users, or both?
2. Can supervisors leave comments, or is the MVP limited to viewing shared reports?
3. Who assigns specialist requests: an administrator, an automatic queue, or the student?
4. Can a specialist request clarification from the student, and through which channel?
5. What data-retention and deletion period should apply to uploaded datasets?
