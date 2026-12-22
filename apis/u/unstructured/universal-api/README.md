# <img src="https://images.mindcloud.co/apps/icons/unstructured_1776196625158.png" alt="Unstructured logo" width="28" height="28"> Unstructured: Universal API

Unstructured document ingestion and workflow API for templates, source connectors, destination connectors, workflows, and jobs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/unstructured/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 49
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://unstructured.io
- **Vendor API docs:** https://docs.unstructured.io/api-reference/quickstart

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Templates](actions/list-templates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unstructured/actions/list-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (49)

### Channels

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workflow Channel](actions/create-workflow-channel.md) | create | Creates a workflow notification channel in Unstructured. |
| [Create Workspace Notification Channel](actions/create-workspace-notification-channel.md) | create | Creates a workspace notification channel in Unstructured. |
| [Delete Workflow Channel](actions/delete-workflow-channel.md) | delete | Deletes a workflow notification channel from Unstructured. |
| [Delete Workspace Notification Channel](actions/delete-workspace-notification-channel.md) | delete | Deletes a workspace notification channel from Unstructured. |
| [Get Workflow Channel](actions/get-workflow-channel.md) | read | Retrieves a workflow notification channel from Unstructured. |
| [Get Workspace Notification Channel](actions/get-workspace-notification-channel.md) | read | Retrieves a workspace notification channel from Unstructured. |
| [List Workflow Channels](actions/list-workflow-channels.md) | read | Retrieves workflow notification channels from Unstructured. |
| [List Workspace Notification Channels](actions/list-workspace-notification-channels.md) | read | Retrieves workspace notification channels from Unstructured. |
| [Update Workflow Channel](actions/update-workflow-channel.md) | update | Updates a workflow notification channel in Unstructured. |
| [Update Workspace Notification Channel](actions/update-workspace-notification-channel.md) | update | Updates a workspace notification channel in Unstructured. |
| [Verify Workflow Channel](actions/verify-workflow-channel.md) | update | Verifies a workflow notification channel in Unstructured. |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Create Destination Connection Check](actions/create-destination-connection-check.md) | create | Creates a destination connection check in Unstructured. |
| [Create Destination Connector](actions/create-destination-connector.md) | create | Creates a destination connector in Unstructured. |
| [Create Source Connection Check](actions/create-source-connection-check.md) | create | Creates a source connection check in Unstructured. |
| [Create Source Connector](actions/create-source-connector.md) | create | Creates a source connector in Unstructured. |
| [Delete Destination Connector](actions/delete-destination-connector.md) | delete | Deletes a destination connector from Unstructured. |
| [Delete Source Connector](actions/delete-source-connector.md) | delete | Deletes a source connector from Unstructured. |
| [Get Destination Connection Check](actions/get-destination-connection-check.md) | read | Retrieves a destination connection check from Unstructured. |
| [Get Destination Connector](actions/get-destination-connector.md) | read | Retrieves a destination connector from Unstructured. |
| [Get Source Connection Check](actions/get-source-connection-check.md) | read | Retrieves a source connection check from Unstructured. |
| [Get Source Connector](actions/get-source-connector.md) | read | Retrieves a source connector from Unstructured. |
| [List Destination Connectors](actions/list-destination-connectors.md) | read | Retrieves a list of destination connectors from Unstructured. |
| [List Source Connectors](actions/list-source-connectors.md) | read | Retrieves a list of source connectors from Unstructured. |
| [Update Destination Connector](actions/update-destination-connector.md) | update | Updates a destination connector in Unstructured. |
| [Update Source Connector](actions/update-source-connector.md) | update | Updates a source connector in Unstructured. |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [Get Notification](actions/get-notification.md) | read | Retrieves a notification from Unstructured. |
| [Get Unread Notification Count](actions/get-unread-notification-count.md) | read | Retrieves the unread notification count from Unstructured. |
| [List Notifications](actions/list-notifications.md) | read | Retrieves notifications from Unstructured. |
| [Mark Notifications As Read](actions/mark-notifications-as-read.md) | update | Marks notifications as read in Unstructured. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read | Retrieves a template from Unstructured. |
| [List Templates](actions/list-templates.md) | read | Retrieves a list of templates from Unstructured. |

### Workflow Notification Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workflow Notification Channel](actions/create-workflow-notification-channel.md) | create | Creates a workflow notification channel in Unstructured. |
| [Delete Workflow Notification Channel](actions/delete-workflow-notification-channel.md) | delete | Deletes a workflow notification channel from Unstructured. |
| [Get Workflow Notification Channel](actions/get-workflow-notification-channel.md) | read | Retrieves a workflow notification channel from Unstructured. |
| [List Workflow Notification Channels](actions/list-workflow-notification-channels.md) | read | Retrieves workflow notification channels from Unstructured. |
| [Update Workflow Notification Channel](actions/update-workflow-notification-channel.md) | update | Updates a workflow notification channel in Unstructured. |

### Workflow Runs

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Job](actions/cancel-job.md) | update | Cancels a job in Unstructured. |
| [Create On-Demand Job](actions/create-on-demand-job.md) | create | Creates an on-demand job in Unstructured. |
| [Download Job Output](actions/download-job-output.md) | read | Downloads job output from Unstructured. |
| [Get Failed Files](actions/get-failed-files.md) | read | Retrieves failed files for a job from Unstructured. |
| [Get Job](actions/get-job.md) | read | Retrieves a job from Unstructured. |
| [Get Job Details](actions/get-job-details.md) | read | Retrieves job details from Unstructured. |
| [List Jobs](actions/list-jobs.md) | read | Retrieves a list of jobs from Unstructured. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workflow](actions/create-workflow.md) | create | Creates a workflow in Unstructured. |
| [Delete Workflow](actions/delete-workflow.md) | delete | Deletes a workflow from Unstructured. |
| [Get Workflow](actions/get-workflow.md) | read | Retrieves a workflow from Unstructured. |
| [List Workflows](actions/list-workflows.md) | read | Retrieves a list of workflows from Unstructured. |
| [Run Workflow](actions/run-workflow.md) | update | Runs a workflow in Unstructured. |
| [Update Workflow](actions/update-workflow.md) | update | Updates a workflow in Unstructured. |

