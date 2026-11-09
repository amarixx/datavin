# User Stories — Stat Thesis

## 1. Purpose and Format

This document describes the main user needs from the perspective of each application role.

Story format:

As a [role], I want [capability], so that [benefit].

Each story has a unique ID, priority, and acceptance criteria.

Acceptance criteria define observable behavior that can be checked during implementation and testing.

## 2. Student User Stories

### US-STU-01 — Register an Account

**Priority:** Must Have

As a student, I want to create an account, so that I can manage my research projects and analyses.

**Acceptance Criteria**

- The system accepts the required registration information.
- The system validates required fields and rejects invalid or duplicate account identifiers.
- The system does not store passwords in plain text.
- On successful registration, the student can sign in.

### US-STU-02 — Sign In

**Priority:** Must Have

As a student, I want to sign in securely, so that I can access my private workspace.

**Acceptance Criteria**

- Valid credentials allow access.
- Invalid credentials produce a safe, understandable error.
- A signed-in user can sign out.
- A user cannot access another student's private records by changing a URL or identifier.

### US-STU-03 — Create a Research Project

**Priority:** Must Have

As a student, I want to create a research project, so that I can organize datasets, analyses, and reports for my thesis.

**Acceptance Criteria**

- The student can enter a project title and basic research information.
- The project is associated with the signed-in student.
- The student can view their own project list.
- Other students cannot view the project.

### US-STU-04 — Upload a Dataset

**Priority:** Must Have

As a student, I want to upload an Excel or SPSS dataset, so that I can analyze my research data.

**Acceptance Criteria**

- The system accepts only the file formats approved for the MVP.
- The system validates file type, size, and readability.
- The system displays a clear message if the file is invalid or unsupported.
- A successful upload is associated with the student's selected project.
- The file is not publicly accessible.

### US-STU-05 — Review Variables

**Priority:** Must Have

As a student, I want to review the variables detected in my dataset, so that I can select the correct variables for an analysis.

**Acceptance Criteria**

- The system displays available variable names.
- Where possible, the system displays basic metadata such as data type and missing-value count.
- The system does not silently change the original uploaded dataset.
- Unreadable or unsupported variable structures are reported.

### US-STU-06 — Select a Statistical Test

**Priority:** Must Have

As a student, I want to select a supported statistical test and provide the required analysis information, so that the system can run an appropriate procedure.

**Acceptance Criteria**

- The system displays the available MVP tests and a short description of each.
- The system requests the variables and study-design details required by the selected test.
- The system prevents execution when required inputs are missing or incompatible.
- The system displays relevant assumptions and limitations.

### US-STU-07 — View Statistical Results

**Priority:** Must Have

As a student, I want to view the results and statistical tables, so that I can understand the output of my analysis.

**Acceptance Criteria**

- The result identifies the test that was run.
- The result includes the relevant statistics and sample information.
- P-values and other statistics are displayed with appropriate precision.
- The system displays warnings when data or assumptions may affect interpretation.
- The result is linked to the correct project and dataset.

### US-STU-08 — Read an Interpretation

**Priority:** Must Have

As a student, I want an explanation of the statistical output, so that I can understand what the results indicate.

**Acceptance Criteria**

- The interpretation is based on the actual computed output.
- The explanation distinguishes statistical significance from practical or substantive importance.
- The system does not claim causation from a correlation result.
- Limitations and warnings are visible.
- The interpretation is presented as decision support, not as a substitute for academic judgment.

### US-STU-09 — Export a Report

**Priority:** Must Have

As a student, I want to export my analysis as a Word or PDF report, so that I can use the results in my thesis workflow.

**Acceptance Criteria**

- The student can select Word or PDF.
- The report includes project context, dataset/analysis identification, test name, tables, and interpretation.
- The exported file is readable and its tables are not clipped.
- Only users with permission can download the report.

### US-STU-10 — Submit a Specialist Request

**Priority:** Must Have

As a student, I want to submit a request for specialist statistical analysis, so that I can receive help when automated analysis is insufficient.

**Acceptance Criteria**

- The student can describe the research question and required assistance.
- The student can attach or select a dataset.
- The system validates required request information.
- A request ID and initial status are created.
- The request is visible to the student who submitted it.

### US-STU-11 — Track a Specialist Request

**Priority:** Must Have

As a student, I want to track the status of my specialist request, so that I know whether it is submitted, assigned, in progress, or completed.

**Acceptance Criteria**

- The student can see the current status of each own request.
- Status changes are reflected in the request record.
- The student can access delivered files when the request is completed.
- The student cannot view another student's request.

### US-STU-12 — Share a Report with a Supervisor

**Priority:** Must Have

As a student, I want to share a selected report with my supervisor, so that the supervisor can review my analysis.

**Acceptance Criteria**

- The student can identify the intended supervisor.
- Sharing applies only to the selected report or explicitly selected project material.
- The supervisor can access the shared material.
- The student can see which material has been shared.
- Access can be revoked if the sharing workflow supports revocation.

## 3. Supervisor User Stories

### US-SUP-01 — View Shared Reports

**Priority:** Must Have

As a thesis supervisor, I want to view reports shared with me, so that I can review the student's statistical analysis.

**Acceptance Criteria**

- The supervisor must be authenticated.
- Only reports explicitly shared with that supervisor are visible.
- The report shows the test name and relevant statistical output.
- The supervisor cannot access unrelated student projects or private files.

### US-SUP-02 — Provide Feedback

**Priority:** Should Have

As a thesis supervisor, I want to leave feedback on a shared report, so that the student can address my comments.

**Acceptance Criteria**

- Feedback is associated with the relevant shared report.
- The student can view feedback from the authorized supervisor.
- Feedback history identifies its author and date.

## 4. Statistical Specialist User Stories

### US-SPE-01 — View Assigned Requests

**Priority:** Must Have

As a statistical specialist, I want to view requests assigned to me, so that I can manage the work I am responsible for.

**Acceptance Criteria**

- The specialist sees only requests assigned to their account.
- Each request displays its research question, status, and available attachments.
- The specialist cannot access unrelated student projects.

### US-SPE-02 — Update Request Progress

**Priority:** Must Have

As a statistical specialist, I want to update the status of an assigned request, so that the student and administrator can follow its progress.

**Acceptance Criteria**

- The specialist can select only permitted status transitions.
- Each status change is recorded with its date and responsible user.
- The updated status is visible to authorized users.

### US-SPE-03 — Submit Analysis Deliverables

**Priority:** Must Have

As a statistical specialist, I want to submit analysis results and report files, so that the student can receive the completed service.

**Acceptance Criteria**

- The specialist can attach the agreed deliverables to the assigned request.
- The system validates supported file types.
- The student who owns the request can access the deliverables.
- The system records the delivery date and specialist identity.

## 5. Administrator User Stories

### US-ADM-01 — Manage User Accounts and Roles

**Priority:** Must Have

As an administrator, I want to manage user accounts and roles, so that platform access remains organized and controlled.

**Acceptance Criteria**

- The administrator can view and update permitted account information.
- Role changes are restricted to authorized administrators.
- Important role changes are recorded.
- Users cannot grant themselves higher privileges.

### US-ADM-02 — Assign Specialist Requests

**Priority:** Must Have

As an administrator, I want to assign submitted requests to specialists, so that each request has a responsible person.

**Acceptance Criteria**

- The administrator can view unassigned requests.
- The administrator can assign a request to an active specialist.
- The assigned specialist can see the request.
- The student can see the request's assignment/status information where appropriate.

### US-ADM-03 — Manage the Statistical Test Catalog

**Priority:** Should Have

As an administrator, I want to manage which statistical tests are available, so that the platform can present an approved and maintainable catalog.

**Acceptance Criteria**

- Only authorized administrators can change catalog availability.
- Each test has a name, description, and required-input definition.
- Changes do not silently alter previously generated reports.

## 6. Story Priority Summary

| Priority | Story IDs |
|---|---|
| Must Have | US-STU-01 to US-STU-12, US-SUP-01, US-SPE-01 to US-SPE-03, US-ADM-01, US-ADM-02 |
| Should Have | US-SUP-02, US-ADM-03 |
| Could Have | Additional stories to be defined after MVP review |

## 7. Notes

- Story priorities are initial and should be confirmed by the project team.
- A user story may be split into smaller implementation tasks during development.
- Acceptance criteria should be converted into test cases during the testing phase.
- Statistical correctness must be validated independently of interface behavior.
