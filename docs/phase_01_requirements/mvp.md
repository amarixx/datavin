# MVP Definition and Feature Prioritization — Stat Thesis

## 1. MVP Objective

The MVP is the smallest useful version of Stat Thesis that demonstrates both core service paths:

1. A student can perform a supported statistical analysis independently.
2. A student can submit a request for specialist-assisted analysis and receive the resulting deliverables.

The MVP must also provide role-based access and allow a student to share selected reports with a supervisor.

## 2. Prioritization Method

| Priority | Meaning |
|---|---|
| Must Have | Required for the MVP to deliver its main value |
| Should Have | Valuable and desirable, but the MVP can operate without it |
| Could Have | Optional improvement if time and resources allow |
| Won't Have (this release) | Explicitly excluded from the initial release |

## 3. Must-Have Features

| ID | Feature | Description | Primary User |
|---|---|---|---|
| MVP-01 | Account access | Registration, sign-in, and sign-out | All roles |
| MVP-02 | Role-based access | Enforce permissions for student, supervisor, specialist, and admin | All roles |
| MVP-03 | Research project management | Create and view a student's own research projects | Student |
| MVP-04 | Dataset upload | Upload supported Excel (.xlsx) and SPSS (.sav) files | Student |
| MVP-05 | File validation | Check file extension, size, readability, and basic structure | Student |
| MVP-06 | Variable review | Display variable names and basic information needed for analysis selection | Student |
| MVP-07 | Initial test catalog | Present a limited list of supported statistical tests and their required inputs | Student |
| MVP-08 | Analysis execution | Run the agreed initial set of supported statistical procedures | Student |
| MVP-09 | Results and tables | Display test name, relevant statistics, sample size, p-value where applicable, and other required outputs | Student |
| MVP-10 | Interpretation | Provide an explanation of the results and show warnings or unmet assumptions | Student |
| MVP-11 | Report export | Generate a report in Word and PDF formats | Student |
| MVP-12 | Specialist request | Submit a request with research question, requested service, and supporting dataset | Student |
| MVP-13 | Request assignment and status | Allow an administrator to assign a request and track its status | Admin, Specialist, Student |
| MVP-14 | Specialist delivery | Allow an assigned specialist to submit results and report files | Specialist |
| MVP-15 | Supervisor sharing | Allow a student to share a selected report with a designated supervisor | Student, Supervisor |

## 4. Initial Statistical Test Catalog

The MVP should not claim to support every SPSS procedure.

The following is a proposed limited catalog and must be validated by a qualified statistics specialist before implementation.

### 4.1 Proposed Must-Have Procedures

- Descriptive statistics: frequency, percentage, mean, median, standard deviation, minimum, and maximum, as appropriate to variable type.
- Normality assessment: an agreed normality test and/or graphical summaries, with clear limitations.
- Independent-samples t-test.
- Paired-samples t-test.
- Pearson or Spearman correlation, selected according to variable type and assumptions.
- Chi-square test of independence, where applicable.

### 4.2 Candidate Should-Have Procedures

- One-way ANOVA.
- Mann–Whitney U test.
- Wilcoxon signed-rank test.
- Kruskal–Wallis test.
- Additional post-hoc comparisons and effect-size measures.

**Important:**

The system must not select a test from variable names alone.

Test suitability depends on:

- Research question.
- Variable measurement level.
- Study design.
- Independence or paired structure.
- Sample characteristics.
- Relevant statistical assumptions.

The application should request the necessary context and show limitations or warnings.

## 5. Should-Have Features

| ID | Feature | Description |
|---|---|---|
| MVP-S01 | Guided test recommendation | Suggest possible tests using the research question, variable types, and study design |
| MVP-S02 | Supervisor comments | Allow a supervisor to comment on a shared report |
| MVP-S03 | Request clarification | Allow a specialist to ask for missing information |
| MVP-S04 | Analysis history | Show previous analyses for a project |
| MVP-S05 | Report templates | Offer thesis-oriented report layouts |
| MVP-S06 | Notifications | Notify users when request status or deliverables change |

## 6. Could-Have Features

- Dashboard with analysis and request summaries.
- Additional chart types and customizable chart formatting.
- Multiple languages for the interface.
- Version comparison between analysis reports.
- More advanced data-cleaning assistance.
- Downloadable analysis syntax or reproducibility notes, if supported by the selected computation engine.

## 7. Won't-Have Features in the Initial Release

- Full feature parity with IBM SPSS Statistics.
- Support for every statistical test, model, or SPSS file feature.
- Payment gateway, invoicing, and automated refunds.
- Live video sessions and real-time chat.
- Native Android or iOS applications.
- AI-generated thesis chapters or fabricated research findings.
- Public datasets, public report links, or social features.
- Automatic guarantee that a method is accepted by a supervisor or university.

## 8. MVP End-to-End Acceptance Scenarios

### Scenario A — Automated Analysis

**Given:** A signed-in student with a valid research project.

**When:** The student uploads a supported dataset, provides the required variable and study-design information, selects a supported test, and runs the analysis.

**Then:**

- The system validates the input.
- The system executes the statistical procedure.
- The system displays the results and relevant warnings.
- The student can export the report to Word and PDF.

### Scenario B — Specialist-Assisted Analysis

**Given:** A signed-in student with a research project.

**When:** The student submits a specialist request with the required research context and dataset.

**Then:**

- The system creates a trackable request.
- An administrator can assign it to a specialist.
- The assigned specialist can access the request.
- The specialist can submit deliverables.
- The student can access the completed deliverables.

### Scenario C — Supervisor Review

**Given:** A report owned by a student.

**When:** The student explicitly shares that report with a supervisor.

**Then:**

- The supervisor can view the shared report.
- The supervisor cannot access unrelated projects or files.
- The student can identify which report has been shared.

## 9. MVP Release Gate

The MVP is ready for review when:

- All Must-Have features are implemented or any agreed exclusions are documented.
- The three end-to-end scenarios above can be demonstrated.
- Role and file-access restrictions pass tests.
- The initial statistical catalog and interpretation rules have been reviewed.
- Word and PDF exports are readable and contain the analysis context and results.
- Known limitations are documented.
