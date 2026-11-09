# Project Overview — Stat Thesis

## 1. Project Information

| Item | Description |
|---|---|
| Project Name | Stat Thesis |
| Product Type | Web-Based Statistical Analysis and Thesis Support Platform |
| Primary Domain | Academic Research and Statistical Analysis |
| Target Users | Students, Thesis Supervisors, Statistical Specialists, and Administrators |
| Input Data Formats | Excel Workbooks and SPSS Data Files |
| Main Outputs | Statistical Tables, Results, Interpretations, and Word/PDF Reports |
| Product Model | Hybrid: Automated Analysis and Specialist-Assisted Analysis |

## 2. Problem Statement

Students conducting academic research often need to prepare, clean, analyze, interpret, and report quantitative data.

They may have difficulty selecting an appropriate statistical test, checking its assumptions, interpreting statistical output, or preparing tables in a format suitable for a thesis.

Obtaining assistance from a statistical specialist can also involve fragmented communication and a lack of visibility into request status and deliverables.

The project aims to provide a unified web-based environment in which students can upload research data, perform supported statistical analyses, obtain understandable results, and request specialist assistance when necessary.

## 3. Product Vision

Stat Thesis will provide an accessible and organized workflow for thesis-related statistical analysis.

It will combine self-service statistical tools with a managed specialist-service workflow, while allowing students to share selected reports with their thesis supervisors.

The platform is intended to support academic work. It does not replace the researcher's responsibility, the supervisor's academic judgment, or professional statistical review where required.

## 4. Project Goals

1. Allow students to upload supported Excel and SPSS data files.
2. Help students select from a defined catalog of statistical tests.
3. Execute supported analyses and present results in readable tables.
4. Provide explanations of statistical results and relevant assumptions.
5. Allow students to export analysis reports in Word and PDF formats.
6. Allow students to submit requests for specialist statistical analysis.
7. Allow specialists to review and complete assigned analysis requests.
8. Allow students to share selected reports with their supervisors.
9. Protect research data and restrict access according to user roles.

## 5. Intended Users

### 5.1 Student

The primary user of the platform.

A student can:

- Create an account and sign in.
- Create and manage research projects.
- Upload Excel or SPSS datasets.
- Select statistical tests.
- Run supported statistical analyses.
- View statistical results and tables.
- Read interpretations of statistical outputs.
- Export reports in Word and PDF formats.
- Submit requests for specialist analysis.
- Share selected reports with a thesis supervisor.

### 5.2 Thesis Supervisor

A supervisor can view projects, analysis summaries, and reports explicitly shared with them by students.

The supervisor may provide feedback if that capability is included in the approved implementation scope.

### 5.3 Statistical Specialist

A specialist can:

- View requests assigned to them.
- Review research questions and uploaded datasets.
- Perform or verify the requested statistical analysis.
- Update the status of assigned requests.
- Submit statistical results and reports to students.

### 5.4 Platform Administrator

An administrator manages:

- User accounts and roles.
- Specialist assignments.
- Supported statistical analysis options.
- Platform-level settings.
- Request status and operational issues.

Administrative access to research data must be limited to what is necessary for support, security, or service operation and should be auditable.

## 6. High-Level User Workflows

### Workflow A — Automated Statistical Analysis

1. The student signs in.
2. The student creates or opens a research project.
3. The student uploads an Excel or SPSS dataset.
4. The system checks the file type, structure, and basic data validity.
5. The student identifies variables and selects a supported statistical test.
6. The system checks required inputs and applicable assumptions where possible.
7. The system runs the analysis.
8. The student reviews statistical tables, results, and warnings.
9. The system provides an interpretation of the results.
10. The student exports the report as a Word or PDF file.
11. If needed, the student shares the report with the supervisor.

### Workflow B — Specialist-Assisted Analysis

1. The student creates an analysis request.
2. The student describes the research question and required assistance.
3. The student attaches the relevant dataset and supporting information.
4. The system records the request and its status.
5. An administrator assigns the request to a specialist.
6. The specialist reviews the request and performs the agreed analysis.
7. The specialist uploads results and a report.
8. The student receives the deliverables.
9. The student may share the report with the supervisor.

## 7. Project Scope

### 7.1 In Scope for the Initial Product

- User registration and sign-in.
- Role-based access for students, supervisors, specialists, and administrators.
- Student research project management.
- Upload and validation of supported Excel and SPSS data files.
- A limited catalog of statistical tests.
- Guided test selection based on variable information and analysis context.
- Automated statistical results and tables for supported tests.
- Explanatory interpretation of results.
- Word and PDF report export.
- Specialist analysis request submission.
- Specialist request assignment and status tracking.
- Specialist delivery of analysis results.
- Student-controlled sharing of reports with supervisors.

### 7.2 Out of Scope for the Initial MVP

- A full replacement for IBM SPSS Statistics.
- Support for every statistical method or SPSS feature.
- Payment gateway and automated billing.
- Live video consultation or real-time chat.
- Native Android or iOS applications.
- Advanced AI-generated thesis writing.
- Public sharing of datasets or reports.
- Guaranteed approval of an analysis by a university or supervisor.

## 8. Initial Success Criteria

The initial product will be considered successful when:

1. A student can create an account and access a personal workspace.
2. A student can upload a supported dataset and receive clear validation feedback.
3. A student can run at least the agreed initial set of statistical analyses.
4. Results are presented in readable tables with the test name and relevant statistics.
5. The system explains the results without presenting unsupported conclusions.
6. A student can export a report in Word and PDF formats.
7. A student can submit a specialist request and track its status.
8. A specialist can access assigned requests and submit deliverables.
9. A supervisor can access only the material explicitly shared with them.
10. Unauthorized users cannot access another user's projects or files.

## 9. Assumptions and Constraints

- The project is developed as a web application.
- Excel and SPSS file support initially refers to importing `.xlsx` and `.sav` files.
- Exact supported file versions and file-size limits will be decided during technical design.
- The statistical computation engine has not yet been selected.
- Direct use of IBM SPSS Statistics, including licensing and server-side execution requirements, must be evaluated separately.
- The first release will support a limited test catalog rather than every possible statistical procedure.
- Statistical methods, assumptions, and interpretation templates require review by a qualified statistical specialist.
- Users are responsible for having the right to upload and share their research data.

## 10. Key Risks

| Risk | Initial Mitigation |
|---|---|
| Incorrect test selection | Guided selection, input checks, warnings, and specialist review option |
| Incorrect interpretation | Display underlying statistics and assumptions; use reviewed interpretation templates |
| Invalid or poorly structured data | File validation and clear error messages |
| Exposure of confidential research data | Role-based access, private file storage, and controlled sharing |
| Scope becoming too large | Keep the first release limited to the approved MVP |
| Unclear SPSS engine requirements | Evaluate the computation approach during technical design |

## 11. Glossary

| Term | Meaning |
|---|---|
| Dataset | A structured collection of research observations and variables |
| SPSS File | A data file commonly using the `.sav` extension |
| Statistical Test | A procedure used to analyze data and answer a research question |
| Assumption | A condition that may need to hold for a statistical method to be appropriate |
| MVP | Minimum Viable Product: the smallest useful release that supports the main user need |
| Specialist Request | A request submitted by a student for human statistical analysis or review |
| Supervisor Sharing | Student-authorized access to selected reports or project information |
