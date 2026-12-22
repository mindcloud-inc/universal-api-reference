# <img src="https://images.mindcloud.co/apps/icons/clappia_1774981917205.png" alt="Clappia logo" width="28" height="28"> Clappia: Universal API

Create forms, workflows, dashboards, and business apps with Clappia

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/clappia/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.clappia.com
- **Vendor API docs:** https://developer.clappia.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workplace Users](actions/list-workplace-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clappia/actions/list-workplace-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### App

| Action | Operation | Description |
| --- | --- | --- |
| [Get App Definition](actions/get-app-definition.md) | read | Retrieves app definition details from Clappia. |
| [List User Apps by Email](actions/list-user-apps-by-email.md) | read | Retrieves user apps from Clappia by email address. |
| [List User Apps by Phone](actions/list-user-apps-by-phone.md) | read | Retrieves user apps from Clappia by phone number. |
| [List Workplace Apps](actions/list-workplace-apps.md) | read | Retrieves workplace app records from Clappia. |
| [Update App Metadata](actions/update-app-metadata.md) | update | Updates existing app metadata in Clappia. |

### App Field

| Action | Operation | Description |
| --- | --- | --- |
| [Add Field](actions/add-field.md) | create | Creates a new app field in Clappia. |
| [Reorder Field](actions/reorder-field.md) | update | Updates app field order in Clappia. |
| [Update Field](actions/update-field.md) | update | Updates an existing app field in Clappia. |

### App Section

| Action | Operation | Description |
| --- | --- | --- |
| [Add Section](actions/add-section.md) | create | Creates a new app section in Clappia. |
| [Reorder Section](actions/reorder-section.md) | update | Updates app section order in Clappia. |

### App User

| Action | Operation | Description |
| --- | --- | --- |
| [Add User to App](actions/add-user-to-app.md) | create | Creates a new app user membership in Clappia. |

### App Version

| Action | Operation | Description |
| --- | --- | --- |
| [Create App Version](actions/create-app-version.md) | create | Creates a new app version in Clappia. |
| [List App Versions](actions/list-app-versions.md) | read | Retrieves app version records from Clappia. |
| [Update App Live Version](actions/update-app-live-version.md) | update | Updates the live app version in Clappia. |
| [Update App Version](actions/update-app-version.md) | update | Updates an existing app version in Clappia. |

### Chart

| Action | Operation | Description |
| --- | --- | --- |
| [Add Chart](actions/add-chart.md) | create | Creates a new chart in Clappia. |
| [List Charts](actions/list-charts.md) | read | Retrieves app chart records from Clappia. |
| [Reorder Chart](actions/reorder-chart.md) | update | Updates chart display order in Clappia. |
| [Update Chart](actions/update-chart.md) | update | Updates an existing chart in Clappia. |

### Page Break

| Action | Operation | Description |
| --- | --- | --- |
| [Add Page Break](actions/add-page-break.md) | create | Creates a new page break in Clappia. |
| [Update Page Break](actions/update-page-break.md) | update | Updates an existing page break in Clappia. |

### Submission

| Action | Operation | Description |
| --- | --- | --- |
| [Create Submission](actions/create-submission.md) | create | Creates a new submission in Clappia. |
| [Get Submission](actions/get-submission.md) | read | Retrieves a submission record from Clappia. |
| [Search Submissions](actions/search-submissions.md) | read | Finds submissions in Clappia by search criteria. |
| [Update Submission](actions/update-submission.md) | update | Updates an existing submission in Clappia. |
| [Update Submission Owners](actions/update-submission-owners.md) | update | Updates submission owners for an existing Clappia submission. |
| [Update Submission Status](actions/update-submission-status.md) | update | Updates an existing submission status in Clappia. |

### Submission Aggregation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Submissions Aggregation](actions/get-submissions-aggregation.md) | read | Retrieves submission aggregation results from Clappia. |

### Submission Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Submissions Count](actions/get-submissions-count.md) | read | Retrieves the matching submissions count from Clappia. |

### Submission Export

| Action | Operation | Description |
| --- | --- | --- |
| [Get Submissions Excel](actions/get-submissions-excel.md) | read | Retrieves a submissions export file from Clappia. |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Get App Workflow](actions/get-app-workflow.md) | read | Retrieves app workflow details from Clappia. |

### Workflow Step

| Action | Operation | Description |
| --- | --- | --- |
| [Add Workflow Step](actions/add-workflow-step.md) | create | Creates a new workflow step in Clappia. |
| [Reorder Workflow Step](actions/reorder-workflow-step.md) | update | Updates workflow step order in Clappia. |
| [Update Workflow Step](actions/update-workflow-step.md) | update | Updates an existing workflow step in Clappia. |

### Workplace User

| Action | Operation | Description |
| --- | --- | --- |
| [Add User to Workplace](actions/add-user-to-workplace.md) | create | Creates a new workplace user in Clappia. |
| [List Workplace Users](actions/list-workplace-users.md) | read | Retrieves workplace users from your Clappia workplace. |
| [Update Workplace User Attributes](actions/update-workplace-user-attributes.md) | update | Updates workplace user attributes in Clappia. |
| [Update Workplace User Details](actions/update-workplace-user-details.md) | update | Updates workplace user details in Clappia. |
| [Update Workplace User Groups](actions/update-workplace-user-groups.md) | update | Updates workplace user groups in Clappia. |
| [Update Workplace User Role](actions/update-workplace-user-role.md) | update | Updates workplace user role assignments in Clappia. |

