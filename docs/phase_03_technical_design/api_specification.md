
# API Specification — Stat Thesis

## 1. Introduction

This document defines the initial REST API specification for the Stat Thesis platform.

The API provides communication between the frontend application and backend services.

The system supports four primary user roles:

- Student
- Thesis Supervisor
- Statistical Specialist
- Administrator

## 2. API General Information

| Property | Value |
|---|---|
| API Style | REST |
| Data Format | JSON |
| Authentication | Token-based |
| Communication | HTTPS |
| API Version | v1 |
| Base URL | /api/v1 |

All protected endpoints require authentication and server-side authorization.

## 3. Authentication APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /auth/register | Register a student |
| POST | /auth/login | Authenticate a user |
| POST | /auth/logout | End the current session |
| POST | /auth/refresh | Refresh authentication token |
| GET | /auth/me | Retrieve current user information |
| POST | /auth/forgot-password | Request password recovery |
| POST | /auth/reset-password | Reset account password |

## 4. User Management APIs

| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | /users/me | View own profile | All authenticated users |
| PATCH | /users/me | Update own profile | All authenticated users |
| GET | /users | List users | Administrator |
| GET | /users/{id} | View user details | Administrator |
| PATCH | /users/{id}/status | Activate or deactivate account | Administrator |
| PUT | /users/{id}/roles | Assign user roles | Administrator |

## 5. Research Project APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /projects | Create research project |
| GET | /projects | List accessible projects |
| GET | /projects/{id} | Retrieve project details |
| PATCH | /projects/{id} | Update project |
| DELETE | /projects/{id} | Archive or delete project |

Access must be restricted to the project owner and explicitly authorized users.

## 6. Dataset Management APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /projects/{id}/datasets | Upload Excel or SPSS dataset |
| GET | /projects/{id}/datasets | List project datasets |
| GET | /datasets/{id} | Retrieve dataset metadata |
| GET | /datasets/{id}/preview | Preview dataset |
| GET | /datasets/{id}/variables | Retrieve detected variables |
| POST | /datasets/{id}/validate | Validate dataset |
| DELETE | /datasets/{id} | Remove dataset when permitted |

### Supported File Formats

- XLSX
- XLS
- SAV (SPSS)

### Dataset Upload Requirements

- Validate file extension and actual file content.
- Enforce configurable upload size limits.
- Reject corrupted or unsupported files.
- Store uploaded files in private storage.
- Preserve the original uploaded file.
- Associate datasets with their research projects.

## 7. Statistical Test APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /statistical-tests | List supported tests |
| GET | /statistical-tests/{id} | Retrieve test details |
| GET | /statistical-tests/{id}/requirements | Retrieve required inputs |
| GET | /statistical-tests/{id}/assumptions | Retrieve statistical assumptions |

Only active and supported statistical tests can be selected.

## 8. Statistical Analysis APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /analyses | Create an analysis |
| GET | /analyses | List accessible analyses |
| GET | /analyses/{id} | Retrieve analysis details |
| POST | /analyses/{id}/execute | Execute statistical analysis |
| GET | /analyses/{id}/status | Retrieve execution status |
| GET | /analyses/{id}/results | Retrieve numerical results |
| GET | /analyses/{id}/interpretation | Retrieve interpretation |
| POST | /analyses/{id}/cancel | Cancel an eligible analysis |

### Analysis Execution Input

The request may contain:

- Dataset identifier
- Statistical test identifier
- Selected variable identifiers
- Analysis configuration
- Study design information

### Analysis Execution Output

The response may contain:

- Analysis identifier
- Execution status
- Numerical results
- Statistical tables
- Assumption-checking information
- Warnings and limitations
- Interpretation

The system must distinguish numerical results from generated explanations.

## 9. Report Management APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /reports/generate | Generate a report |
| GET | /reports | List accessible reports |
| GET | /reports/{id} | Retrieve report metadata |
| GET | /reports/{id}/download | Download report |
| DELETE | /reports/{id} | Delete report when permitted |

### Supported Report Formats

- DOCX
- PDF

Reports can originate from automated analyses or specialist-assisted requests.

## 10. Specialist Request APIs

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | /specialist-requests | Create request | Student |
| GET | /specialist-requests | List authorized requests | Role-dependent |
| GET | /specialist-requests/{id} | View request details | Authorized users |
| PATCH | /specialist-requests/{id} | Update eligible request information | Student / Administrator |
| POST | /specialist-requests/{id}/assign | Assign specialist | Administrator |
| PATCH | /specialist-requests/{id}/status | Update request status | Authorized specialist / Administrator |
| POST | /specialist-requests/{id}/deliverables | Upload deliverables | Assigned specialist |
| GET | /specialist-requests/{id}/history | Retrieve status history | Authorized users |

### Request Status Values

- Submitted
- Assigned
- In Progress
- Requires Attention
- Completed
- Rejected
- Cancelled

All status transitions must be validated and recorded.

## 11. Supervisor Sharing APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /reports/{id}/shares | Share report with supervisor |
| GET | /supervisor/shared-reports | List reports shared with supervisor |
| GET | /shares/{id} | Retrieve sharing information |
| DELETE | /shares/{id} | Revoke report access |
| POST | /shares/{id}/feedback | Submit supervisor feedback |
| GET | /shares/{id}/feedback | Retrieve feedback |

The supervisor must have an active sharing permission to access a report.

## 12. Administration APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /admin/dashboard | Retrieve administration statistics |
| GET | /admin/users | Manage user accounts |
| GET | /admin/specialist-requests | Review specialist requests |
| GET | /admin/specialists | List specialists |
| POST | /admin/specialist-requests/{id}/assign | Assign a specialist |
| GET | /admin/statistical-tests | Manage test catalog |
| POST | /admin/statistical-tests | Add statistical test |
| PATCH | /admin/statistical-tests/{id} | Update statistical test |
| PATCH | /admin/statistical-tests/{id}/status | Activate or deactivate test |

## 13. Standard Response Structure

### Successful Response

```json
{
  "success": true,
  "message": "Operation completed successfully",
  "data": {},
  "meta": null
}
```

### Error Response

```json
{
  "success": false,
  "message": "Request validation failed",
  "errors": [
    {
      "field": "dataset_id",
      "code": "INVALID_DATASET",
      "message": "The selected dataset is not valid."
    }
  ]
}
```

## 14. HTTP Status Codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 202 | Accepted for processing |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 413 | Payload Too Large |
| 422 | Unprocessable Entity |
| 429 | Too Many Requests |
| 500 | Internal Server Error |

## 15. Security Requirements

1. Protected endpoints require valid authentication.
2. Role-based access control must be enforced on the server.
3. Users must not access other users' private datasets.
4. Supervisors must only access actively shared reports.
5. Specialists must only access requests assigned to them.
6. Administrators must have controlled administrative privileges.
7. File upload endpoints must validate uploaded content.
8. Sensitive data must not be exposed in error messages.
9. API requests must be transmitted over HTTPS.
10. Important operations must be logged for auditing.
11. Authentication tokens must be handled securely.
12. Rate limiting must protect sensitive endpoints.

## 16. API Implementation Notes

- All endpoints use the `/api/v1` prefix.
- JSON is the default request and response format.
- File uploads use multipart/form-data.
- Long-running statistical analyses should support asynchronous execution.
- Analysis execution status must be available through a separate endpoint.
- Pagination and filtering should be supported for large collections.
- Access permissions must be checked for every protected resource.

## 17. Design Assumptions

This specification defines the initial API contract.

The final request schemas, validation rules, authentication mechanism, and implementation details will be refined during backend development.

The API design does not imply that every endpoint has already been implemented.

## 18. Conclusion

The API specification defines the communication contract between the Stat Thesis frontend and backend.

It provides a structured foundation for implementing authentication, research project management, dataset processing, statistical analysis, reporting, specialist services, and supervisor interactions.
```


بعد از ثبت این فایل، سراغ انتخاب فناوری‌ها می‌رویم. در آن مرحله باید با توجه به نیاز پردازش فایل‌های SPSS، محاسبات آماری، تولید Word و PDF و هزینه میزبانی، فناوری مناسب را انتخاب کنیم؛ نه اینکه صرفاً ابزارهای محبوب را انتخاب کنیم.
