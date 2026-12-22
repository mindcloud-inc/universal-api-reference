# <img src="https://images.mindcloud.co/apps/icons/gas-mc-app-icon-1_1781300135664.png" alt="Grand Avenue Software logo" width="28" height="28"> Grand Avenue Software: Universal API

Purpose-built eQMS for medical device and life science teams.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/grandAvenueSoftware/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 78
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://grandavenue.com/our-products/solution-suite/connector/
- **Vendor API docs:** https://eval.grandavenue.com/Ann/Connector/Help/ConnectorHelp.htm

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Activity Log Entry](actions/get-activity-log-entry.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grandAvenueSoftware/actions/get-activity-log-entry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

## Actions (78)

### Activity Log Entries

| Action | Operation | Description |
| --- | --- | --- |
| [Get Activity Log Entry](actions/get-activity-log-entry.md) | read | Retrieves an activity log entry from Grand Avenue Software by ID. |
| [List Activity Log Entries](actions/list-activity-log-entries.md) | read | Retrieves activity log entries from Grand Avenue Software. |

### Assessment Results

| Action | Operation | Description |
| --- | --- | --- |
| [Get Assessment Result](actions/get-assessment-result.md) | read | Retrieves an assessment result from Grand Avenue Software by ID. |
| [List Assessment Results](actions/list-assessment-results.md) | read | Retrieves assessment results from Grand Avenue Software. |

### Associated Parts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Associated Part](actions/get-associated-part.md) | read | Retrieves an associated part from Grand Avenue Software by ID. |
| [Get Associated Part related Process Item](actions/get-associated-part-process-item.md) | read | Retrieves an associated part's related process item from Grand Avenue Software. |
| [List Associated Parts](actions/list-associated-parts.md) | read | Retrieves associated parts from Grand Avenue Software. |

### Audit Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Audit Report](actions/get-audit-report.md) | read | Retrieves an audit report from Grand Avenue Software by ID. |
| [List Audit Reports](actions/list-audit-reports.md) | read | Retrieves audit reports from Grand Avenue Software. |

### Capa

| Action | Operation | Description |
| --- | --- | --- |
| [Get Capa Action](actions/get-capa-action.md) | read | Retrieves a CAPA action from Grand Avenue Software by ID. |
| [Get Capa Correction](actions/get-capa-correction.md) | read | Retrieves a CAPA correction from Grand Avenue Software by ID. |
| [Get Capa Request](actions/get-capa-request.md) | read | Retrieves a CAPA request from Grand Avenue Software by ID. |
| [Get Capa Root Cause](actions/get-capa-root-cause.md) | read | Retrieves a CAPA root cause from Grand Avenue Software by ID. |
| [List Capa Actions](actions/list-capa-actions.md) | read | Retrieves CAPA actions from Grand Avenue Software. |
| [List Capa Corrections](actions/list-capa-corrections.md) | read | Retrieves CAPA corrections from Grand Avenue Software. |
| [List Capa Requests](actions/list-capa-requests.md) | read | Retrieves CAPA requests from Grand Avenue Software. |
| [List Capa Root Causes](actions/list-capa-root-causes.md) | read | Retrieves CAPA root causes from Grand Avenue Software. |

### Change Requests

| Action | Operation | Description |
| --- | --- | --- |
| [Get Change Request](actions/get-change-request.md) | read | Retrieves a change request from Grand Avenue Software by ID. |
| [List Change Requests](actions/list-change-requests.md) | read | Retrieves change requests from Grand Avenue Software. |

### Complaints

| Action | Operation | Description |
| --- | --- | --- |
| [Get Complaint](actions/get-complaint.md) | read | Retrieves a complaint from Grand Avenue Software by ID. |
| [List Complaints](actions/list-complaints.md) | read | Retrieves complaints from Grand Avenue Software. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Grand Avenue Software by ID. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Grand Avenue Software. |

### Departments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Department](actions/get-department.md) | read | Retrieves a department from Grand Avenue Software by ID. |
| [List Departments](actions/list-departments.md) | read | Retrieves departments from Grand Avenue Software. |

### Design Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Design Project](actions/get-design-project.md) | read | Retrieves a design project from Grand Avenue Software by ID. |
| [List Design Projects](actions/list-design-projects.md) | read | Retrieves design projects from Grand Avenue Software. |

### Deviation Requests

| Action | Operation | Description |
| --- | --- | --- |
| [Get Deviation Request](actions/get-deviation-request.md) | read | Retrieves a deviation request from Grand Avenue Software by ID. |
| [List Deviation Requests](actions/list-deviation-requests.md) | read | Retrieves deviation requests from Grand Avenue Software. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document](actions/get-document.md) | read | Retrieves a document from Grand Avenue Software by ID. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from Grand Avenue Software. |

### Equipment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Equipment](actions/get-equipment.md) | read | Retrieves equipment from Grand Avenue Software by ID. |
| [Get Equipment Activity Entity Schedule](actions/get-equipment-activity-entity-schedule.md) | read | Retrieves an equipment activity entity schedule from Grand Avenue Software by ID. |
| [Get Equipment Activity Record](actions/get-equipment-activity-record.md) | read | Retrieves an equipment activity record from Grand Avenue Software by ID. |
| [List Equipment](actions/list-equipment.md) | read | Retrieves equipment from Grand Avenue Software. |
| [List Equipment Activity Entity Schedules](actions/list-equipment-activity-entity-schedules.md) | read | Retrieves equipment activity entity schedules from Grand Avenue Software. |
| [List Equipment Activity Records](actions/list-equipment-activity-records.md) | read | Retrieves equipment activity records from Grand Avenue Software. |

### Issues

| Action | Operation | Description |
| --- | --- | --- |
| [Get Issue](actions/get-issue.md) | read | Retrieves an issue from Grand Avenue Software by ID. |
| [List Issues](actions/list-issues.md) | read | Retrieves issues from Grand Avenue Software. |

### Ncm Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ncm Report](actions/get-ncm-report.md) | read | Retrieves an NCM report from Grand Avenue Software by ID. |
| [Get Ncm Report Entry](actions/get-ncm-report-entry.md) | read | Retrieves an NCM report entry from Grand Avenue Software by ID. |
| [List Ncm Report Entries](actions/list-ncm-report-entries.md) | read | Retrieves NCM report entries from Grand Avenue Software. |
| [List Ncm Reports](actions/list-ncm-reports.md) | read | Retrieves NCM reports from Grand Avenue Software. |

### Parts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Part](actions/get-part.md) | read | Retrieves a part from Grand Avenue Software by ID. |
| [List Parts](actions/list-parts.md) | read | Retrieves parts from Grand Avenue Software. |

### Process Impacts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Process Impact](actions/get-process-impact.md) | read | Retrieves a process impact from Grand Avenue Software by ID. |
| [Get Process Impact Process Item](actions/get-process-impact-process-item.md) | read | Retrieves a process impact's related process item from Grand Avenue Software. |
| [List Process Impacts](actions/list-process-impacts.md) | read | Retrieves process impacts from Grand Avenue Software. |

### Reporting Zones

| Action | Operation | Description |
| --- | --- | --- |
| [Get Reporting Zone](actions/get-reporting-zone.md) | read | Retrieves a reporting zone from Grand Avenue Software by ID. |
| [List Reporting Zones](actions/list-reporting-zones.md) | read | Retrieves reporting zones from Grand Avenue Software. |

### Requirements

| Action | Operation | Description |
| --- | --- | --- |
| [Get Requirement Collection](actions/get-requirement-collection.md) | read | Retrieves a requirement collection from Grand Avenue Software by ID. |
| [Get Requirement Design Input](actions/get-requirement-design-input.md) | read | Retrieves a requirement design input from Grand Avenue Software by ID. |
| [Get Requirement Design Output](actions/get-requirement-design-output.md) | read | Retrieves a requirement design output from Grand Avenue Software by ID. |
| [Get Requirement User Need](actions/get-requirement-user-need.md) | read | Retrieves a requirement user need from Grand Avenue Software by ID. |
| [Get Requirement Validation Result](actions/get-requirement-validation-result.md) | read | Retrieves a requirement validation result from Grand Avenue Software by ID. |
| [Get Requirement Verification Result](actions/get-requirement-verification-result.md) | read | Retrieves a requirement verification result from Grand Avenue Software by ID. |
| [List Requirement Collections](actions/list-requirement-collections.md) | read | Retrieves requirement collections from Grand Avenue Software. |
| [List Requirement Design Inputs](actions/list-requirement-design-inputs.md) | read | Retrieves requirement design inputs from Grand Avenue Software. |
| [List Requirement Design Outputs](actions/list-requirement-design-outputs.md) | read | Retrieves requirement design outputs from Grand Avenue Software. |
| [List Requirement User Needs](actions/list-requirement-user-needs.md) | read | Retrieves requirement user needs from Grand Avenue Software. |
| [List Requirement Validation Results](actions/list-requirement-validation-results.md) | read | Retrieves requirement validation results from Grand Avenue Software. |
| [List Requirement Verification Results](actions/list-requirement-verification-results.md) | read | Retrieves requirement verification results from Grand Avenue Software. |

### Risk Analyses

| Action | Operation | Description |
| --- | --- | --- |
| [Get Risk Analysis](actions/get-risk-analysis.md) | read | Retrieves a risk analysis from Grand Avenue Software by ID. |
| [Get Risk Analysis Failure Mode](actions/get-risk-analysis-failure-mode.md) | read | Retrieves a risk analysis failure mode from Grand Avenue Software by ID. |
| [List Risk Analyses](actions/list-risk-analyses.md) | read | Retrieves risk analyses from Grand Avenue Software. |
| [List Risk Analysis Failure Modes](actions/list-risk-analysis-failure-modes.md) | read | Retrieves risk analysis failure modes from Grand Avenue Software. |

### Suppliers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Supplier](actions/get-supplier.md) | read | Retrieves a supplier from Grand Avenue Software by ID. |
| [Get Supplier Corrective Action Request](actions/get-supplier-corrective-action-request.md) | read | Retrieves a supplier corrective action request from Grand Avenue Software by ID. |
| [Get Supplier Evaluation](actions/get-supplier-evaluation.md) | read | Retrieves a supplier evaluation from Grand Avenue Software by ID. |
| [List Supplier Corrective Action Requests](actions/list-supplier-corrective-action-requests.md) | read | Retrieves supplier corrective action requests from Grand Avenue Software. |
| [List Supplier Evaluations](actions/list-supplier-evaluations.md) | read | Retrieves supplier evaluations from Grand Avenue Software. |
| [List Suppliers](actions/list-suppliers.md) | read | Retrieves suppliers from Grand Avenue Software. |

### Task Assignments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task Assignment](actions/get-task-assignment.md) | read | Retrieves a task assignment from Grand Avenue Software by ID. |
| [List Task Assignments](actions/list-task-assignments.md) | read | Retrieves task assignments from Grand Avenue Software. |

### Training Records

| Action | Operation | Description |
| --- | --- | --- |
| [Get Training Record](actions/get-training-record.md) | read | Retrieves a training record from Grand Avenue Software by ID. |
| [List Training Records](actions/list-training-records.md) | read | Retrieves training records from Grand Avenue Software. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from Grand Avenue Software by ID. |
| [List Users](actions/list-users.md) | read | Retrieves users from Grand Avenue Software. |

