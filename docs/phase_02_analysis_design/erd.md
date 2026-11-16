# Initial Entity Relationship Diagram (ERD) — Stat Thesis

## 1. Introduction

This document presents the initial database design of the Stat Thesis platform.

The purpose of this design is to identify the main entities, their attributes, primary keys, foreign keys, and relationships.

The database supports four main user roles:

- Student
- Thesis Supervisor
- Statistical Specialist
- Administrator

## 2. Database Design Objectives

The database must support:

1. User account and role management.
2. Research project management.
3. Excel and SPSS dataset management.
4. Statistical test definitions.
5. Automated statistical analyses.
6. Statistical results and tables.
7. Word and PDF report management.
8. Specialist analysis requests.
9. Request assignment and status tracking.
10. Supervisor report sharing.
11. Supervisor feedback.

## 3. Main Database Entities

| Entity | Description |
|---|---|
| Users | Stores user account information |
| Roles | Stores available user roles |
| UserRoles | Associates users with roles |
| ResearchProjects | Stores student research projects |
| Datasets | Stores uploaded dataset metadata |
| StatisticalTests | Stores supported statistical tests |
| Analyses | Stores statistical analysis records |
| AnalysisResults | Stores statistical outputs and tables |
| Reports | Stores generated report metadata |
| SpecialistRequests | Stores specialist analysis requests |
| RequestStatusHistory | Stores request status changes |
| SupervisorShares | Stores report-sharing permissions |
| Feedback | Stores supervisor feedback |

## 4. Entity Attributes

### 4.1 Users

| Attribute | Data Type | Description |
|---|---|---|
| user_id | BIGINT | Primary Key |
| full_name | VARCHAR(150) | User's full name |
| email | VARCHAR(255) | Unique email address |
| password_hash | VARCHAR(255) | Hashed password |
| is_active | BOOLEAN | Account status |
| created_at | TIMESTAMP | Account creation date |
| updated_at | TIMESTAMP | Last update date |

### 4.2 Roles

| Attribute | Data Type | Description |
|---|---|---|
| role_id | INT | Primary Key |
| role_name | VARCHAR(50) | Unique role name |
| description | TEXT | Role description |

Initial roles:

- Student
- Supervisor
- Specialist
- Administrator

### 4.3 UserRoles

| Attribute | Data Type | Description |
|---|---|---|
| user_id | BIGINT | Foreign Key |
| role_id | INT | Foreign Key |
| assigned_at | TIMESTAMP | Assignment date |

Primary Key: (user_id, role_id)

This entity allows a user to have one or more assigned roles when authorized.

### 4.4 ResearchProjects

| Attribute | Data Type | Description |
|---|---|---|
| project_id | BIGINT | Primary Key |
| student_id | BIGINT | Foreign Key to Users |
| title | VARCHAR(255) | Research project title |
| research_question | TEXT | Research question |
| description | TEXT | Project description |
| created_at | TIMESTAMP | Creation date |
| updated_at | TIMESTAMP | Last update date |

### 4.5 Datasets

| Attribute | Data Type | Description |
|---|---|---|
| dataset_id | BIGINT | Primary Key |
| project_id | BIGINT | Foreign Key |
| uploaded_by | BIGINT | Foreign Key to Users |
| file_name | VARCHAR(255) | Original file name |
| file_path | TEXT | Private storage location |
| file_format | VARCHAR(20) | XLSX or SAV |
| file_size | BIGINT | File size in bytes |
| variable_count | INT | Number of detected variables |
| row_count | BIGINT | Number of observations |
| uploaded_at | TIMESTAMP | Upload date |

### 4.6 StatisticalTests

| Attribute | Data Type | Description |
|---|---|---|
| test_id | INT | Primary Key |
| test_name | VARCHAR(150) | Statistical test name |
| description | TEXT | Test description |
| required_inputs | TEXT | Required variables and inputs |
| assumptions | TEXT | Statistical assumptions |
| is_active | BOOLEAN | Availability status |

Examples:

- Descriptive Statistics
- Independent Samples T-Test
- Paired Samples T-Test
- Pearson Correlation
- Spearman Correlation
- Chi-Square Test
- One-Way ANOVA

### 4.7 Analyses

| Attribute | Data Type | Description |
|---|---|---|
| analysis_id | BIGINT | Primary Key |
| project_id | BIGINT | Foreign Key |
| dataset_id | BIGINT | Foreign Key |
| test_id | INT | Foreign Key |
| created_by | BIGINT | Foreign Key to Users |
| analysis_title | VARCHAR(255) | Analysis title |
| configuration | JSON | Analysis parameters |
| status | VARCHAR(30) | Analysis status |
| warnings | TEXT | Statistical warnings |
| created_at | TIMESTAMP | Analysis creation date |
| completed_at | TIMESTAMP | Completion date |

### 4.8 AnalysisResults

| Attribute | Data Type | Description |
|---|---|---|
| result_id | BIGINT | Primary Key |
| analysis_id | BIGINT | Foreign Key |
| result_type | VARCHAR(50) | Result category |
| result_data | JSON | Numerical results and table data |
| interpretation | TEXT | Result interpretation |
| created_at | TIMESTAMP | Creation date |

### 4.9 Reports

| Attribute | Data Type | Description |
|---|---|---|
| report_id | BIGINT | Primary Key |
| project_id | BIGINT | Foreign Key |
| analysis_id | BIGINT | Optional Foreign Key |
| specialist_request_id | BIGINT | Optional Foreign Key |
| created_by | BIGINT | Foreign Key to Users |
| report_title | VARCHAR(255) | Report title |
| file_format | VARCHAR(20) | DOCX or PDF |
| file_path | TEXT | Private storage location |
| created_at | TIMESTAMP | Report creation date |

A report can be generated from an automated analysis or submitted as a specialist deliverable.

At least one of analysis_id or specialist_request_id must be provided.

### 4.10 SpecialistRequests

| Attribute | Data Type | Description |
|---|---|---|
| request_id | BIGINT | Primary Key |
| student_id | BIGINT | Foreign Key to Users |
| project_id | BIGINT | Foreign Key |
| dataset_id | BIGINT | Foreign Key |
| assigned_specialist_id | BIGINT | Optional Foreign Key to Users |
| research_question | TEXT | Research question |
| request_description | TEXT | Required statistical assistance |
| status | VARCHAR(30) | Request status |
| created_at | TIMESTAMP | Submission date |
| updated_at | TIMESTAMP | Last update date |
| completed_at | TIMESTAMP | Completion date |

### 4.11 RequestStatusHistory

| Attribute | Data Type | Description |
|---|---|---|
| history_id | BIGINT | Primary Key |
| request_id | BIGINT | Foreign Key |
| changed_by | BIGINT | Foreign Key to Users |
| old_status | VARCHAR(30) | Previous status |
| new_status | VARCHAR(30) | New status |
| change_note | TEXT | Change description |
| changed_at | TIMESTAMP | Change date |

### 4.12 SupervisorShares

| Attribute | Data Type | Description |
|---|---|---|
| share_id | BIGINT | Primary Key |
| report_id | BIGINT | Foreign Key |
| student_id | BIGINT | Foreign Key to Users |
| supervisor_id | BIGINT | Foreign Key to Users |
| shared_at | TIMESTAMP | Sharing date |
| revoked_at | TIMESTAMP | Revocation date, if applicable |

### 4.13 Feedback

| Attribute | Data Type | Description |
|---|---|---|
| feedback_id | BIGINT | Primary Key |
| share_id | BIGINT | Foreign Key |
| author_id | BIGINT | Foreign Key to Users |
| feedback_text | TEXT | Feedback content |
| created_at | TIMESTAMP | Feedback date |

## 5. Entity Relationship Diagram

```mermaid
erDiagram

    USERS {
        BIGINT user_id PK
        VARCHAR full_name
        VARCHAR email UK
        VARCHAR password_hash
        BOOLEAN is_active
        TIMESTAMP created_at
    }

    ROLES {
        INT role_id PK
        VARCHAR role_name UK
        TEXT description
    }

    USER_ROLES {
        BIGINT user_id PK, FK
        INT role_id PK, FK
        TIMESTAMP assigned_at
    }

    RESEARCH_PROJECTS {
        BIGINT project_id PK
        BIGINT student_id FK
        VARCHAR title
        TEXT research_question
        TEXT description
        TIMESTAMP created_at
    }

    DATASETS {
        BIGINT dataset_id PK
        BIGINT project_id FK
        BIGINT uploaded_by FK
        VARCHAR file_name
        TEXT file_path
        VARCHAR file_format
        BIGINT file_size
        INT variable_count
        BIGINT row_count
    }

    STATISTICAL_TESTS {
        INT test_id PK
        VARCHAR test_name
        TEXT description
        TEXT required_inputs
        TEXT assumptions
        BOOLEAN is_active
    }

    ANALYSES {
        BIGINT analysis_id PK
        BIGINT project_id FK
        BIGINT dataset_id FK
        INT test_id FK
        BIGINT created_by FK
        VARCHAR analysis_title
        JSON configuration
        VARCHAR status
        TEXT warnings
        TIMESTAMP created_at
    }

    ANALYSIS_RESULTS {
        BIGINT result_id PK
        BIGINT analysis_id FK
        VARCHAR result_type
        JSON result_data
        TEXT interpretation
        TIMESTAMP created_at
    }

    REPORTS {
        BIGINT report_id PK
        BIGINT project_id FK
        BIGINT analysis_id FK
        BIGINT specialist_request_id FK
        BIGINT created_by FK
        VARCHAR report_title
        VARCHAR file_format
        TEXT file_path
        TIMESTAMP created_at
    }

    SPECIALIST_REQUESTS {
        BIGINT request_id PK
        BIGINT student_id FK
        BIGINT project_id FK
        BIGINT dataset_id FK
        BIGINT assigned_specialist_id FK
        TEXT research_question
        TEXT request_description
        VARCHAR status
        TIMESTAMP created_at
    }

    REQUEST_STATUS_HISTORY {
        BIGINT history_id PK
        BIGINT request_id FK
        BIGINT changed_by FK
        VARCHAR old_status
        VARCHAR new_status
        TEXT change_note
        TIMESTAMP changed_at
    }

    SUPERVISOR_SHARES {
        BIGINT share_id PK
        BIGINT report_id FK
        BIGINT student_id FK
        BIGINT supervisor_id FK
        TIMESTAMP shared_at
        TIMESTAMP revoked_at
    }

    FEEDBACK {
        BIGINT feedback_id PK
        BIGINT share_id FK
        BIGINT author_id FK
        TEXT feedback_text
        TIMESTAMP created_at
    }

    USERS ||--o{ USER_ROLES : has
    ROLES ||--o{ USER_ROLES : assigned_to

    USERS ||--o{ RESEARCH_PROJECTS : owns
    USERS ||--o{ DATASETS : uploads
    RESEARCH_PROJECTS ||--o{ DATASETS : contains

    RESEARCH_PROJECTS ||--o{ ANALYSES : includes
    DATASETS ||--o{ ANALYSES : analyzed_in
    STATISTICAL_TESTS ||--o{ ANALYSES : uses
    USERS ||--o{ ANALYSES : creates

    ANALYSES ||--o{ ANALYSIS_RESULTS : produces

    RESEARCH_PROJECTS ||--o{ REPORTS : contains
    USERS ||--o{ REPORTS : creates
    ANALYSES o|--o{ REPORTS : generates

    USERS ||--o{ SPECIALIST_REQUESTS : submits
    RESEARCH_PROJECTS ||--o{ SPECIALIST_REQUESTS : relates_to
    DATASETS ||--o{ SPECIALIST_REQUESTS : attached_to
    USERS o|--o{ SPECIALIST_REQUESTS : assigned_to

    SPECIALIST_REQUESTS ||--o{ REQUEST_STATUS_HISTORY : has
    USERS ||--o{ REQUEST_STATUS_HISTORY : changes

    REPORTS ||--o{ SUPERVISOR_SHARES : shared_through
    USERS ||--o{ SUPERVISOR_SHARES : shares_as_student
    USERS ||--o{ SUPERVISOR_SHARES : receives_as_supervisor

    SUPERVISOR_SHARES ||--o{ FEEDBACK : receives
    USERS ||--o{ FEEDBACK : writes
