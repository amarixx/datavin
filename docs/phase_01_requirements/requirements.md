# Initial System Requirements — Stat Thesis

## 1. Purpose

This document defines the initial functional and non-functional requirements for Stat Thesis.

It provides a baseline for the analysis and design phase.

Requirements may be refined after stakeholder review and technical feasibility analysis.

## 2. Requirement Conventions

- FR = Functional Requirement.
- NFR = Non-Functional Requirement.
- Must = Required for the MVP.
- Should = Desirable but not essential for the MVP.

Each requirement should be verifiable through inspection, demonstration, or testing.

## 3. Functional Requirements

### 3.1 Account and Access Management

| ID | Requirement | Priority |
|---|---|---|
| FR-001 | The system shall allow users to register and sign in using approved credentials. | Must |
| FR-002 | The system shall support the roles Student, Supervisor, Statistical Specialist, and Administrator. | Must |
| FR-003 | The system shall enforce role-based authorization for protected pages, records, and actions. | Must |
| FR-004 | The system shall allow an authenticated user to sign out. | Must |

### 3.2 Research Project Management

| ID | Requirement | Priority |
|---|---|---|
| FR-005 | The system shall allow a student to create and view their own research projects. | Must |
| FR-006 | The system shall associate each project, dataset, analysis, report, and specialist request with the appropriate owner and project where applicable. | Must |
| FR-007 | The system shall prevent a student from accessing another student's private project records. | Must |

### 3.3 Dataset Upload and Validation

| ID | Requirement | Priority |
|---|---|---|
| FR-008 | The system shall accept the approved Excel and SPSS file formats for the MVP. | Must |
| FR-009 | The system shall validate file extension, size, readability, and basic data structure before analysis. | Must |
| FR-010 | The system shall display a clear validation result when a file is accepted or rejected. | Must |
| FR-011 | The system shall display detected variable names and available basic metadata needed for analysis selection. | Must |
| FR-012 | The system shall preserve the uploaded original file and shall not silently overwrite it during analysis. | Must |

### 3.4 Statistical Analysis

| ID | Requirement | Priority |
|---|---|---|
| FR-013 | The system shall display the statistical procedures approved for the MVP. | Must |
| FR-014 | The system shall collect the variables and study-design information required by the selected procedure. | Must |
| FR-015 | The system shall check required inputs and known compatibility conditions before executing an analysis. | Must |
| FR-016 | The system shall execute the supported statistical procedures using the computation approach selected during technical design. | Must |
| FR-017 | The system shall display the test name, relevant statistics, sample information, and applicable p-values in the result. | Must |
| FR-018 | The system shall display warnings when required assumptions cannot be checked, appear not to hold, or are not supported by the available data. | Must |
| FR-019 | The system should provide guided test suggestions based on the research question, variable types, and study design. | Should |

### 3.5 Interpretation and Reporting

| ID | Requirement | Priority |
|---|---|---|
| FR-020 | The system shall provide an explanation linked to the computed statistical output. | Must |
| FR-021 | The system shall distinguish statistical significance from effect size or practical importance where relevant. | Must |
| FR-022 | The system shall avoid presenting unsupported causal conclusions from non-causal analyses. | Must |
| FR-023 | The system shall allow an authorized student to export an analysis report in Word format. | Must |
| FR-024 | The system shall allow an authorized student to export an analysis report in PDF format. | Must |
| FR-025 | The exported report shall include the analysis identification, test name, relevant results, tables, interpretation, and warnings where applicable. | Must |

### 3.6 Specialist-Assisted Analysis

| ID | Requirement | Priority |
|---|---|---|
| FR-026 | The system shall allow a student to submit a specialist analysis request with a research question and required supporting information. | Must |
| FR-027 | The system shall allow the student to attach or select a dataset for the request. | Must |
| FR-028 | The system shall assign a unique identifier and initial status to each submitted request. | Must |
| FR-029 | The system shall allow an administrator to assign a request to an active specialist. | Must |
| FR-030 | The system shall allow an assigned specialist to view the request and its authorized attachments. | Must |
| FR-031 | The system shall allow an assigned specialist to update permitted request statuses. | Must |
| FR-032 | The system shall allow an assigned specialist to submit deliverables for the request. | Must |
| FR-033 | The system shall allow the student who submitted the request to view its status and access delivered files. | Must |

### 3.7 Supervisor Sharing

| ID | Requirement | Priority |
|---|---|---|
| FR-034 | The system shall allow a student to share a selected report with a designated supervisor. | Must |
| FR-035 | The system shall allow a supervisor to view only reports or project materials explicitly shared with them. | Must |
| FR-036 | The system should allow a student to revoke a previous sharing permission. | Should |
| FR-037 | The system should allow a supervisor to leave feedback on a shared report. | Should |

### 3.8 Administration

| ID | Requirement | Priority |
|---|---|---|
| FR-038 | The system shall allow an administrator to manage user accounts and role assignments. | Must |
| FR-039 | The system shall allow an administrator to view and assign specialist requests. | Must |
| FR-040 | The system should allow an administrator to manage the availability and definitions of supported statistical tests. | Should |
| FR-041 | The system shall record important security-sensitive actions, such as role changes and access-sharing changes. | Must |

## 4. Non-Functional Requirements

The numeric targets below are initial project targets.

They must be checked against the selected hosting environment, dataset limits, and implementation constraints during technical design.

| ID | Category | Requirement | Priority |
|---|---|---|---|
| NFR-001 | Security | Passwords shall never be stored in plain text; an appropriate password-hashing mechanism shall be used. | Must |
| NFR-002 | Authorization | Every protected server-side operation shall verify the user's identity and permission; hiding a button alone is insufficient. | Must |
| NFR-003 | Privacy | Uploaded datasets and reports shall be private by default and accessible only to authorized users. | Must |
| NFR-004 | Transport Security | Production traffic shall use HTTPS. | Must |
| NFR-005 | File Safety | Uploaded files shall be checked and stored outside public web access; unsafe or unsupported files shall be rejected. | Must |
| NFR-006 | Data Integrity | The system shall preserve the original uploaded dataset and associate each analysis with the relevant dataset version. | Must |
| NFR-007 | Usability | Main workflows shall provide clear labels, validation messages, and understandable error messages. | Must |
| NFR-008 | Compatibility | The web interface shall support current versions of commonly used desktop and mobile browsers selected by the team. | Must |
| NFR-009 | Responsive Design | Core pages shall remain usable on common mobile and desktop screen sizes. | Must |
| NFR-010 | Performance | For a dataset within the agreed MVP size limit, ordinary page interactions should generally complete within 3 seconds under the agreed test conditions. Long-running analyses may use a visible processing state. | Should |
| NFR-011 | Reliability | The system shall show a clear failure state if upload, analysis, or report generation fails, without falsely reporting success. | Must |
| NFR-012 | Recoverability | The deployment plan shall define database and file backup procedures and a restoration approach. | Should |
| NFR-013 | Maintainability | The application shall separate interface, business logic, data access, and statistical computation responsibilities. | Should |
| NFR-014 | Auditability | Important changes to roles, assignments, and sharing permissions shall be traceable. | Must |
| NFR-015 | Statistical Transparency | Results shall identify the procedure used and show relevant statistics, assumptions, and warnings. | Must |
| NFR-016 | Export Quality | Word and PDF reports shall preserve readable headings, tables, numeric values, and Persian/English text where supported. | Must |

## 5. Data and Privacy Requirements

1. Research datasets may contain personal or sensitive information. The platform must treat uploaded files as private.

2. The system should collect only the information needed to provide the requested service.

3. Access to a dataset must be limited to its owner and explicitly authorized users, including a specialist assigned to the related request where applicable.

4. A supervisor must not receive access to a dataset or report unless the student has explicitly shared it or the project has an approved authorization rule.

5. Administrative access to file contents should be exceptional, limited, and auditable.

6. Data-retention periods, deletion requests, and backup retention must be decided before production deployment.

7. Users should be warned not to upload data they are not authorized to process or share.

## 6. Statistical Integrity Requirements

1. The platform shall not imply that every statistical test is suitable for every dataset.

2. The system shall request the context needed to determine whether a procedure is appropriate.

3. The system shall distinguish computed values from explanatory text.

4. The system shall display relevant assumptions and warnings.

5. The system shall not interpret a non-significant result as proof that no effect exists.

6. The system shall not infer causation from correlation alone.

7. The supported test catalog and interpretation rules shall be reviewed by a qualified statistical specialist.

8. Reports shall identify the procedure used and, where feasible, the computation-engine/version information needed for reproducibility.

## 7. Constraints and Dependencies

- The exact statistical computation engine is not selected in Phase 1.
- Reading `.sav` files does not automatically provide IBM SPSS Statistics execution.
- Direct SPSS integration requires a separate technical and licensing feasibility review.
- Supported Excel workbook structures, file size limits, missing-value conventions, and encoding rules must be specified in technical design.
- Word/PDF export libraries and Persian font support must be tested before the report format is finalized.
- The initial statistical test catalog must be approved before implementation.

## 8. Open Requirements Questions

1. What maximum file size should the MVP accept?
2. Will Excel `.xls` be supported, or only `.xlsx`?
3. Will CSV be accepted as an additional input format?
4. Which exact SPSS `.sav` versions and metadata features must be supported?
5. Which computation engine will be used, and is direct IBM SPSS integration required?
6. Which statistical tests are mandatory for the course demonstration?
7. Will report templates be Persian, English, or bilingual?
8. What is the expected workflow for supervisor invitations and report sharing?
9. How long should uploaded datasets and generated reports be retained?
10. Is specialist assignment manual by an administrator for the MVP?

## 9. Traceability

The functional requirements are linked to user stories as follows:

| Requirement Group | Related User Stories |
|---|---|
| FR-001–FR-004 | US-STU-01, US-STU-02, US-ADM-01 |
| FR-005–FR-007 | US-STU-03 |
| FR-008–FR-012 | US-STU-04, US-STU-05 |
| FR-013–FR-019 | US-STU-06, US-STU-07 |
| FR-020–FR-025 | US-STU-08, US-STU-09 |
| FR-026–FR-033 | US-STU-10, US-STU-11, US-SPE-01, US-SPE-02, US-SPE-03, US-ADM-02 |
| FR-034–FR-037 | US-STU-12, US-SUP-01, US-SUP-02 |
| FR-038–FR-041 | US-ADM-01, US-ADM-02, US-ADM-03 |
