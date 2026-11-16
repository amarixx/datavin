
# Technical Architecture — Stat Thesis

## 1. Introduction

This document describes the technical architecture of the Stat Thesis platform.

The architecture defines the software components, communication mechanisms, processing workflows, data storage, and security boundaries.

The system is designed as a layered web application supporting automated statistical analysis and specialist-assisted statistical services.

## 2. Architecture Objectives

The main objectives are:

1. Separate frontend and backend responsibilities.
2. Support secure communication through REST APIs.
3. Support Excel and SPSS dataset processing.
4. Execute statistical procedures reliably.
5. Support asynchronous processing of long-running tasks.
6. Generate Word and PDF reports.
7. Support four user roles.
8. Protect research datasets and generated reports.
9. Allow future system expansion.

## 3. Selected Architecture Style

The proposed architecture follows a layered architecture with modular backend components.

The initial implementation will use a modular monolithic backend rather than independently deployed microservices.

This approach reduces deployment complexity while keeping the system components logically separated.

## 4. High-Level Technical Architecture

### Architecture Diagram

```mermaid
flowchart TB

    subgraph USERS["User Layer"]
        ST["Student"]
        SU["Supervisor"]
        SP["Statistical Specialist"]
        AD["Administrator"]
    end

    subgraph FRONTEND["Presentation Layer"]
        REACT["React.js + TypeScript"]
        UI["Role-Based User Interfaces"]
        CHARTS["Recharts"]
    end

    subgraph BACKEND["Application Layer - Django REST Framework"]
        API["REST API"]
        AUTH["Authentication and Authorization"]
        PROJECT["Project Management"]
        DATASET["Dataset Management"]
        ANALYSIS["Analysis Management"]
        REQUEST["Specialist Request Management"]
        REPORT["Report Management"]
        SHARE["Report Sharing"]
        ADMIN["Administration"]
    end

    subgraph PROCESSING["Statistical Processing Layer"]
        IMPORT["Excel / SPSS Import"]
        VALIDATION["Data Validation"]
        ENGINE["Statistical Engine"]
        INTERPRET["Result Interpretation"]
        DOC["Word / PDF Generator"]
    end

    subgraph ASYNC["Background Processing"]
        CELERY["Celery Workers"]
        REDIS["Redis"]
    end

    subgraph STORAGE["Storage Layer"]
        DB[("PostgreSQL")]
        FILES[("Private File Storage")]
    end

    ST --> REACT
    SU --> REACT
    SP --> REACT
    AD --> REACT

    REACT --> UI
    UI --> API
    API --> AUTH

    API --> PROJECT
    API --> DATASET
    API --> ANALYSIS
    API --> REQUEST
    API --> REPORT
    API --> SHARE
    API --> ADMIN

    DATASET --> IMPORT
    IMPORT --> VALIDATION
    VALIDATION --> ENGINE
    ANALYSIS --> ENGINE
    ENGINE --> INTERPRET
    REPORT --> DOC

    ANALYSIS --> REDIS
    REPORT --> REDIS
    REQUEST --> REDIS
    REDIS --> CELERY

    CELERY --> ENGINE
    CELERY --> DOC

    AUTH --> DB
    PROJECT --> DB
    DATASET --> DB
    ANALYSIS --> DB
    REQUEST --> DB
    REPORT --> DB
    SHARE --> DB
    ADMIN --> DB

    DATASET --> FILES
    DOC --> FILES
    REQUEST --> FILES

    CHARTS --> REACT
```

## 5. Architecture Layers

### 5.1 Presentation Layer

Technology:
- React.js
- TypeScript
- Tailwind CSS
- Recharts

Responsibilities:

- Display public website pages.
- Provide authentication interfaces.
- Display role-based dashboards.
- Allow students to manage research projects.
- Provide dataset upload interfaces.
- Display statistical results and tables.
- Display statistical charts.
- Provide report download interfaces.
- Allow supervisors to review shared reports.
- Allow specialists to manage assigned requests.
- Allow administrators to manage the platform.

The frontend communicates with the backend through REST APIs.

### 5.2 Application Layer

Technology:
- Python
- Django
- Django REST Framework

The application layer manages business logic and access permissions.

#### Authentication Module

Responsibilities:

- User registration.
- Login and logout.
- Password recovery.
- Authentication token handling.
- Session and access management.

#### Authorization Module

Responsibilities:

- Role-based access control.
- Resource ownership validation.
- Supervisor sharing permission validation.
- Specialist assignment validation.
- Administrative permission validation.

#### Research Project Module

Responsibilities:

- Project creation.
- Project updates.
- Project retrieval.
- Dataset association.
- Analysis association.

#### Dataset Management Module

Responsibilities:

- File upload.
- File metadata management.
- Dataset validation.
- Variable information retrieval.
- Dataset preview.
- Private file storage management.

#### Statistical Analysis Module

Responsibilities:

- Analysis configuration.
- Statistical test selection.
- Input validation.
- Analysis execution coordination.
- Results storage.
- Analysis status management.

#### Specialist Request Module

Responsibilities:

- Request registration.
- Request assignment.
- Request status management.
- Specialist deliverable management.
- Request history tracking.

#### Report Management Module

Responsibilities:

- Word report generation.
- PDF report generation.
- Report storage.
- Report download permissions.

#### Supervisor Sharing Module

Responsibilities:

- Report sharing.
- Access permission management.
- Permission revocation.
- Feedback management.

### 5.3 Statistical Processing Layer

Technology:

- Pandas
- NumPy
- Pyreadstat
- SciPy
- Statsmodels

This layer processes datasets and performs statistical procedures.

#### File Import Component

Supported formats:

- XLSX
- XLS
- SAV

Responsibilities:

- Read uploaded files.
- Extract dataset information.
- Retrieve variable metadata where available.
- Identify data types.
- Detect import errors.

#### Data Validation Component

Responsibilities:

- Check dataset structure.
- Identify missing values.
- Validate variable types.
- Check analysis-specific input requirements.
- Identify incompatible variables.
- Provide validation warnings.

#### Statistical Engine

Responsibilities:

- Execute supported statistical tests.
- Calculate numerical statistics.
- Generate p-values and confidence intervals where applicable.
- Check applicable statistical assumptions.
- Generate structured numerical outputs.

Statistical procedures must be implemented and validated individually.

#### Result Interpretation Component

Responsibilities:

- Generate explanations from computed statistical results.
- Explain statistical significance where appropriate.
- Describe relevant statistical measures.
- Report warnings and limitations.
- Avoid unsupported conclusions.

Generated interpretations must remain distinguishable from numerical outputs.

### 5.4 Background Processing Layer

Technology:
- Celery
- Redis

Background processing is used for operations that may take considerable time.

Examples:

- Large dataset processing.
- Statistical analysis execution.
- Report generation.
- Specialist-related background notifications.

The backend submits eligible tasks to Redis.

Celery workers retrieve and execute the tasks.

The frontend retrieves task status through the backend API.

Task states may include:

- Pending
- Processing
- Completed
- Failed
- Cancelled

The system must support error reporting and controlled retries.

### 5.5 Data Storage Layer

Technology:
- PostgreSQL
- Private File Storage

#### PostgreSQL

Stores structured application information:

- Users.
- Roles and permissions.
- Research projects.
- Dataset metadata.
- Statistical test definitions.
- Analysis records.
- Analysis results.
- Reports metadata.
- Specialist requests.
- Request status history.
- Supervisor sharing permissions.
- Feedback.

#### Private File Storage

Stores:

- Uploaded Excel files.
- Uploaded SPSS files.
- Generated Word reports.
- Generated PDF reports.
- Specialist deliverables.

The database stores file metadata and references rather than storing large uploaded files directly.

## 6. Main System Workflows

### 6.1 Automated Statistical Analysis Workflow

1. Student signs in.
2. Student selects a research project.
3. Student uploads an Excel or SPSS dataset.
4. Backend validates the uploaded file.
5. Dataset importer reads the file.
6. Dataset metadata is stored.
7. Student selects a statistical test.
8. Backend validates the selected variables and analysis configuration.
9. Statistical analysis task is submitted for execution.
10. Celery worker executes the statistical procedure.
11. Numerical results are stored in PostgreSQL.
12. Interpretation is generated from actual results.
13. Student views the results and tables.
14. Student requests Word or PDF report generation.
15. Generated report is stored privately.
16. Student downloads the report.

### 6.2 Specialist-Assisted Analysis Workflow

1. Student submits a specialist request.
2. Backend validates and stores the request.
3. Administrator reviews the request.
4. Administrator assigns a specialist.
5. Specialist accesses the assigned request.
6. Specialist reviews the research question and dataset.
7. Specialist performs statistical analysis.
8. Specialist uploads deliverables.
9. Backend stores the deliverables.
10. Request status is updated.
11. Student receives access to the completed deliverables.

### 6.3 Supervisor Report Review Workflow

1. Student selects a report.
2. Student shares the report with a supervisor.
3. Backend records the sharing permission.
4. Supervisor signs in.
5. Backend validates the supervisor's permission.
6. Supervisor views the shared report.
7. Supervisor may submit feedback.
8. Backend stores feedback.
9. Student can access the feedback.

## 7. API Communication

The frontend communicates with the backend through REST APIs.

General API prefix:

`/api/v1`

Communication format:

- JSON for standard requests and responses.
- Multipart/form-data for file uploads.
- Secure file download responses for generated documents.

All protected API operations require server-side authentication and authorization.

## 8. Security Architecture

The system must implement the following security controls:

### Authentication

- Secure password hashing.
- Protected authentication endpoints.
- Secure token handling.
- Password recovery controls.

### Authorization

- Role-Based Access Control.
- Resource ownership verification.
- Supervisor report access verification.
- Specialist assignment verification.
- Administrative permission restrictions.

### File Security

- File extension and content validation.
- Upload size restrictions.
- Private file storage.
- Secure download authorization.
- Protection against unauthorized file access.

### Data Security

- HTTPS communication.
- Input validation.
- Database access restrictions.
- Secure configuration management.
- Audit logging.
- Regular backups.

## 9. Error Handling

The architecture must support consistent error handling.

Examples:

| Error | System Response |
|---|---|
| Invalid authentication | Return 401 |
| Insufficient permission | Return 403 |
| Missing resource | Return 404 |
| Invalid dataset | Return validation error |
| Unsupported file format | Reject upload |
| Statistical execution failure | Mark analysis as Failed |
| Report generation failure | Mark report task as Failed |
| Background task failure | Record error and apply retry policy where appropriate |

Sensitive internal information must not be exposed to users.

## 10. Deployment Architecture

The initial deployment environment may contain:

- Web server.
- Frontend static assets.
- Django application server.
- PostgreSQL database.
- Redis service.
- Celery worker processes.
- Private file storage.

The deployment topology will be finalized in the Hosting Plan document.

## 11. Scalability and Maintainability

The system is initially designed as a modular monolith.

Future improvements may include:

- Independent scaling of statistical workers.
- Separate file storage infrastructure.
- Database performance optimization.
- Background task monitoring.
- API version management.
- Additional statistical procedures.
- Additional user roles and permissions.

Microservices are not required for the initial implementation.

## 12. Architecture Decisions

| Decision | Selected Approach | Reason |
|---|---|---|
| Frontend | React | Interactive user interface |
| Backend | Django REST Framework | Structured application services |
| Architecture | Modular Monolith | Lower initial complexity |
| API Style | REST | Clear frontend-backend communication |
| Database | PostgreSQL | Relational data management |
| Statistical Processing | Python Libraries | Statistical computing support |
| Background Tasks | Celery and Redis | Non-blocking long-running operations |
| File Storage | Private Storage | Research data protection |
| Visualization | Recharts | Interactive charts |

## 13. Technical Risks

| Risk | Mitigation |
|---|---|
| Large dataset uploads | Upload limits and validation |
| Long analysis execution | Background processing |
| Statistical inaccuracies | Reference dataset testing |
| Unauthorized report access | Server-side permission checks |
| File processing errors | Validation and controlled error handling |
| Worker failures | Task monitoring and retry policies |
| Data loss | Database and file backups |

## 14. Conclusion

The proposed technical architecture defines the main components and communication flows of Stat Thesis.

It provides a structured foundation for implementing the frontend, backend, statistical engine, database, background processing, and report generation services.

The architecture is designed to support the initial project scope while allowing future expansion.
```

