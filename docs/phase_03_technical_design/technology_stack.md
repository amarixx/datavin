
# Technology Stack Selection — Stat Thesis

## 1. Introduction

This document defines the proposed technology stack for the Stat Thesis platform.

The selected technologies must support:

- Web application development.
- Excel and SPSS dataset processing.
- Statistical computations.
- Statistical result visualization.
- Word and PDF report generation.
- User authentication and role-based access control.
- Secure data storage.
- Scalable application architecture.

## 2. Technology Selection Criteria

The technologies are evaluated based on:

1. Compatibility with statistical processing.
2. Ease of development and maintenance.
3. Security.
4. Performance.
5. Availability of libraries and documentation.
6. Integration capabilities.
7. Deployment requirements.
8. Future scalability.

## 3. Selected Technology Stack

| System Component | Selected Technology |
|---|---|
| Frontend Framework | React.js |
| Frontend Language | TypeScript |
| UI Styling | Tailwind CSS |
| Backend Framework | Django REST Framework |
| Backend Language | Python |
| Database | PostgreSQL |
| Data Processing | Pandas |
| Numerical Computing | NumPy |
| SPSS File Import | Pyreadstat |
| Excel File Processing | Pandas / OpenPyXL |
| Statistical Analysis | SciPy / Statsmodels |
| Data Visualization | Recharts |
| Word Report Generation | python-docx |
| PDF Report Generation | ReportLab |
| Background Task Processing | Celery |
| Task Broker and Cache | Redis |
| Version Control | Git / GitHub |

## 4. Frontend Technologies

### React.js

React is selected for developing the user interface.

Responsibilities:

- Creating reusable UI components.
- Building user dashboards.
- Managing interactive forms.
- Displaying statistical results.
- Managing navigation between pages.
- Communicating with backend APIs.

### TypeScript

TypeScript is selected to improve code quality and reduce type-related errors.

### Tailwind CSS

Tailwind CSS is used for:

- Responsive layouts.
- Consistent design.
- Reusable styling.
- Right-to-left interface support.
- Modern dashboard components.

## 5. Backend Technologies

### Python

Python is selected as the primary backend programming language because of its strong ecosystem for data processing and statistical computing.

### Django REST Framework

Django REST Framework is selected for building RESTful APIs.

Main responsibilities:

- User authentication.
- Role and permission management.
- Research project management.
- Dataset management.
- Statistical analysis management.
- Specialist request management.
- Report management.
- API validation and security.

## 6. Database Technology

### PostgreSQL

PostgreSQL is selected as the relational database management system.

It stores:

- User accounts.
- Roles and permissions.
- Research projects.
- Dataset metadata.
- Statistical test definitions.
- Analysis configurations.
- Analysis results.
- Reports metadata.
- Specialist requests.
- Supervisor sharing permissions.
- Feedback records.

Uploaded research files will be stored separately from relational database records.

## 7. Statistical Processing Technologies

### Pandas

Used for:

- Reading tabular datasets.
- Data cleaning.
- Missing-value inspection.
- Data transformation.
- Dataset previews.

### NumPy

Used for numerical operations and array processing.

### Pyreadstat

Used for reading supported SPSS data files, including SAV files, and retrieving variable metadata where available.

### SciPy

Used for implementing supported statistical procedures, including:

- T-tests.
- Correlation tests.
- Chi-square tests.
- Other supported statistical procedures.

### Statsmodels

Used for statistical modeling and procedures such as:

- Regression analysis.
- Analysis of variance.
- Statistical modeling.
- Model diagnostics.

The exact supported test catalog will be defined separately.

## 8. Visualization Technology

### Recharts

Recharts is selected for displaying interactive statistical charts.

Examples:

- Bar charts.
- Line charts.
- Histograms.
- Scatter plots.
- Distribution charts.

Tables will be displayed using reusable frontend components.

## 9. Report Generation Technologies

### python-docx

Used to generate editable Microsoft Word reports.

### ReportLab

Used to generate PDF reports.

Reports may contain:

- Research information.
- Statistical test descriptions.
- Statistical tables.
- Numerical results.
- Interpretation.
- Statistical warnings.
- Charts where applicable.

## 10. Background Processing

### Celery

Celery is proposed for handling long-running operations asynchronously.

Examples:

- Large dataset processing.
- Statistical analysis execution.
- Report generation.
- Background notifications.

### Redis

Redis is proposed as a task broker and optional caching service.

The background processing infrastructure can be introduced when required by workload and deployment conditions.

## 11. Authentication and Security

The application will implement:

- Secure password hashing.
- Role-Based Access Control (RBAC).
- Server-side permission validation.
- Secure authentication token handling.
- HTTPS communication.
- File upload validation.
- Private file storage.
- Input validation.
- Audit logging for sensitive operations.

Authentication tokens should be stored and transmitted securely. If browser-based JWT authentication is used, secure HttpOnly cookies and appropriate CSRF protections must be considered.

## 12. Development and Version Control

### Git

Git will be used for source code version control.

### GitHub

GitHub will be used for:

- Source code hosting.
- Documentation management.
- Collaboration.
- Commit history.
- Project version tracking.

## 13. Technology Selection Justification

The selected stack provides the following advantages:

1. Python provides a suitable ecosystem for statistical computing.
2. Django REST Framework supports structured backend development.
3. React supports interactive and reusable user interfaces.
4. PostgreSQL provides relational data management.
5. Pyreadstat supports importing SPSS data files.
6. SciPy and Statsmodels provide statistical computing capabilities.
7. Pandas and NumPy support data processing.
8. python-docx and ReportLab support report generation.
9. Celery and Redis can support asynchronous processing.

## 14. Important Technical Considerations

- Statistical procedures must be validated using reference datasets.
- Statistical assumptions must be checked where applicable.
- Numerical results must be separated from generated interpretations.
- Interpretation must be based on actual computed results.
- Unsupported statistical procedures must not be presented as available.
- Uploaded datasets must be protected against unauthorized access.
- Large statistical operations should not block normal web requests.
- Database and file backups must be implemented.

## 15. Technology Limitations and Risks

| Technology | Potential Limitation | Proposed Mitigation |
|---|---|---|
| React | Requires frontend build and maintenance | Use reusable components |
| Django | May require optimization for large workloads | Background processing |
| PostgreSQL | Requires database administration | Scheduled backups and monitoring |
| Pyreadstat | File compatibility depends on file structure | Validate imported datasets |
| SciPy | Does not cover every statistical procedure | Define a supported test catalog |
| Statsmodels | Requires correct model configuration | Validate statistical workflows |
| Redis | Requires additional infrastructure | Introduce when necessary |
| Celery | Requires task monitoring and retry handling | Implement task lifecycle management |

## 16. Conclusion

The proposed technology stack is designed to support the main functional requirements of Stat Thesis.

It provides a foundation for web development, statistical processing, data management, reporting, and secure user interaction.

The final technology versions and deployment configuration will be determined during implementation and hosting preparation.

