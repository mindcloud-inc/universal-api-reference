# <img src="https://images.mindcloud.co/apps/icons/go-canvas_1793296209949.png" alt="GoCanvas logo" width="28" height="28"> GoCanvas: Universal API

Manage users, department memberships, form assignments, and reference data in GoCanvas.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/goCanvas/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 85
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.gocanvas.com
- **Vendor API docs:** https://api.gocanvas.com/api/v3/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (85)

### Available Task

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Tasks](actions/list-available-tasks.md) | read |  |

### Binary Upload Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Binary Upload Statuses](actions/list-binary-upload-statuses.md) | read |  |

### Cloud Save

| Action | Operation | Description |
| --- | --- | --- |
| [List Cloud Saves](actions/list-cloud-saves.md) | read |  |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [List Child Companies](actions/list-child-companies.md) | read |  |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Child Company](actions/create-child-company.md) | create |  |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create |  |
| [Delete Customer](actions/delete-customer.md) | delete |  |
| [List Customers](actions/list-customers.md) | read |  |
| [Retrieve Customer](actions/retrieve-customer.md) | read |  |
| [Update Customer](actions/update-customer.md) | update |  |

### Departments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Department](actions/create-department.md) | create |  |
| [List Departments](actions/list-departments.md) | read |  |
| [List Form Shared Departments](actions/list-form-shared-departments.md) | read |  |
| [Share Form with Departments](actions/share-form-with-departments.md) | create |  |

### Dispatch

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dispatch](actions/create-dispatch.md) | create |  |
| [Delete Dispatch](actions/delete-dispatch.md) | delete |  |
| [List Dispatches](actions/list-dispatches.md) | read |  |
| [Mark Dispatch as Received](actions/mark-dispatch-as-received.md) | update |  |
| [Retrieve Dispatch](actions/retrieve-dispatch.md) | read |  |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Form](actions/delete-form.md) | delete |  |
| [List Forms](actions/list-forms.md) | read |  |
| [Retrieve Basic Form PDF](actions/retrieve-basic-form-pdf.md) | read |  |
| [Retrieve Form](actions/retrieve-form.md) | read |  |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Form to Group](actions/assign-form-to-group.md) | create |  |
| [Assign User to Group](actions/assign-user-to-group.md) | create |  |
| [Create Group](actions/create-group.md) | create |  |
| [Delete Group](actions/delete-group.md) | delete |  |
| [List Groups](actions/list-groups.md) | read |  |
| [Remove Form from Group](actions/remove-form-from-group.md) | delete |  |
| [Remove User from Group](actions/remove-user-from-group.md) | delete |  |
| [Retrieve Group](actions/retrieve-group.md) | read |  |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [List Sites](actions/list-sites.md) | read |  |
| [List Tracker Locations](actions/list-tracker-locations.md) | read |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Project](actions/retrieve-project.md) | read |  |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create |  |
| [Delete Project](actions/delete-project.md) | delete |  |
| [List Projects](actions/list-projects.md) | read |  |
| [Update Project](actions/update-project.md) | update |  |

### Reference Data

| Action | Operation | Description |
| --- | --- | --- |
| [Create Reference Data](actions/create-reference-data.md) | create |  |
| [List Reference Data](actions/list-reference-data.md) | read |  |
| [Retrieve Reference Data](actions/retrieve-reference-data.md) | read |  |
| [Update Reference Data](actions/update-reference-data.md) | update |  |

### Reference Image

| Action | Operation | Description |
| --- | --- | --- |
| [List Reference Images](actions/list-reference-images.md) | read |  |
| [Retrieve Multiple Reference Images](actions/retrieve-multiple-reference-images.md) | read |  |
| [Retrieve Reference Image](actions/retrieve-reference-image.md) | read |  |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Submission Report PDF](actions/generate-submission-report-pdf.md) | read |  |
| [List Form Reports](actions/list-form-reports.md) | read |  |
| [Retrieve Form Report](actions/retrieve-form-report.md) | read |  |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Create Site](actions/create-site.md) | create |  |
| [Delete Site](actions/delete-site.md) | delete |  |
| [Retrieve Site](actions/retrieve-site.md) | read |  |
| [Update Site](actions/update-site.md) | update |  |

### Submission

| Action | Operation | Description |
| --- | --- | --- |
| [Create Submission](actions/create-submission.md) | create |  |
| [Delete Submission](actions/delete-submission.md) | delete |  |
| [List Submissions](actions/list-submissions.md) | read |  |
| [Replace Submission](actions/replace-submission.md) | update |  |
| [Retrieve Default Submission PDF](actions/retrieve-default-submission-pdf.md) | read |  |
| [Retrieve Standard Submission PDF](actions/retrieve-standard-submission-pdf.md) | read |  |
| [Retrieve Submission](actions/retrieve-submission.md) | read |  |
| [Update Submission](actions/update-submission.md) | update |  |

### Submission Revision

| Action | Operation | Description |
| --- | --- | --- |
| [List Submission Revisions](actions/list-submission-revisions.md) | read |  |

### Submission Value

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Submission Value](actions/delete-submission-value.md) | delete |  |
| [Retrieve Submission Value](actions/retrieve-submission-value.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Add User to Department](actions/add-user-to-department.md) | create |  |
| [Assign User to Form](actions/assign-user-to-form.md) | create |  |
| [Change User Password](actions/change-user-password.md) | update |  |
| [Create User](actions/create-user.md) | create |  |
| [Get Current User](actions/get-current-user.md) | read |  |
| [Get Current User Capabilities](actions/get-current-user-capabilities.md) | read |  |
| [List Department Users](actions/list-department-users.md) | read |  |
| [List Form Users](actions/list-form-users.md) | read |  |
| [List Users](actions/list-users.md) | read |  |
| [Retrieve User](actions/retrieve-user.md) | read |  |
| [Unassign User from Form](actions/unassign-user-from-form.md) | delete |  |
| [Update User](actions/update-user.md) | update |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete Webhook](actions/delete-webhook.md) | delete |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |
| [Retrieve Webhook](actions/retrieve-webhook.md) | read |  |
| [Test Webhook](actions/test-webhook.md) | create |  |
| [Update Webhook](actions/update-webhook.md) | update |  |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Workflow](actions/retrieve-workflow.md) | read |  |

### Workflow Submission

| Action | Operation | Description |
| --- | --- | --- |
| [List Workflow History](actions/list-workflow-history.md) | read |  |
| [List Workflow Submissions](actions/list-workflow-submissions.md) | read |  |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [List Workflows](actions/list-workflows.md) | read |  |

